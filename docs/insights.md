# ccx Insights — usage, cost and savings

Insights reports who uses a CocoIndex Code Plus deployment, what its model calls
cost, and what caching saved. It's **off by default**. When enabled, the two
existing services collect the numbers and store them in one Postgres schema;
you don't deploy another component.

Nothing leaves your deployment. There is no telemetry endpoint, no vendor
callback, and no aggregate we receive.

**Contents**

- [Turning it on](#turning-it-on)
- [Who can see what](#who-can-see-what)
- [The web UI (`ccx ui`)](#the-web-ui-ccx-ui)
- [The terminal (`ccx usage`)](#the-terminal-ccx-usage)
- [Reports you can e-mail](#reports-you-can-e-mail)
- [Rates: units in, currency out](#rates-units-in-currency-out)
- [SQL views for BI and Grafana](#sql-views-for-bi-and-grafana)
- [How much storage it needs](#how-much-storage-it-needs)
- [Reading the numbers honestly](#reading-the-numbers-honestly)

## Turning it on

One switch wires both workloads — developers running `ccx` configure nothing:

```yaml
usageAnalytics:
  enabled: true
```

It changes nothing about how the indexer runs: each repository's refresh
records its own *cycle* — one repository's refresh that did work.

The query server creates the analytics schema at startup, and the indexer
writes its own tables into it. Both use the role setup required for every
deployment. Run these two statements once as the database admin, substituting
your role names for the chart's defaults: `cocoindex_server` for the query
server and `cocoindex` for the indexer
([deploy.md § Production Postgres](deploy.md#production-postgres-cloud-sql--external)):

```sql
GRANT CREATE ON DATABASE <db> TO cocoindex_server;
GRANT cocoindex_server TO cocoindex;
```

The bundled Postgres has them from its first init and re-applies them before
every upgrade, so there is no first-init caveat either.

**Enabled but unprovisioned fails startup, loudly.** That is deliberate: an
analytics feature that silently collected nothing would be discovered weeks
later, from an empty dashboard. The error prints the two statements with your
real database and role names, so the fix is a copy-paste rather than a
diagnosis.

Analytics history lives in its own schema and **survives an index rebuild** —
dropping and re-indexing your repositories does not reset your usage history.

## Who can see what

Access has two levels:

| Surface | Who |
|---|---|
| Per-repository usage, cost and savings | any authenticated caller, for the repositories they can already query |
| Organization-wide totals, error triage, identity drill-down | callers holding the **`ccx.usage.read`** entitlement |

`ccx.usage.read` is **additive**: it grants the organization-wide views and
takes nothing away. A developer without it keeps the ordinary search surface
and their own repositories' figures.

Grant it the same way as `ccx.read` — see [sso.md](sso.md). For a service
account (a BI job, a scheduled report), add it to the API key record:

```yaml
auth:
  apiKeys:
    - id: reporting
      secretHash: sha256:…
      label: quarterly reporting job
      entitlements: [ccx.usage.read]
```

## The web UI (`ccx ui`)

```bash
ccx ui
```

This serves the dashboard on a loopback port and opens it. The page reads the
same API everything else does; your CLI proxies those reads with your stored
token, so **the token never reaches the page** and the query server needs no
browser-session or CORS surface. The credential is looked up on every read,
so a login that ages while the page is open is refreshed in place. If it
expires outright, the page says so: run `ccx login` in any terminal and
reload — the running `ccx ui` picks the new login up without a restart.

The link `ccx ui` prints carries a one-time session secret — open that link
rather than typing the bare address, and don't share it: it is what stops
another process on your machine from driving the proxy. `--no-open` prints
the URL instead of launching a browser.

Four views: **Overview** (usage, savings, cost and health), **Repositories**
(per repository, no entitlement needed), **Indexing** (cycles, freshness,
footprint), and **Queries & agents** (operations, latency, agent reuse,
`ccx show`, errors).

**The Overview has no single headline number.** It is three groups of equal
tiles. *Usage*: active developers, queries, agent queries (ccx ask).
*Savings*: four figures in their own units, never added together — model
cost saved (ccx ask + indexing), agent cost served from cache (ccx ask; the
agent part of that saving as a share), agent time saved (ccx ask cache), and
potential tokens saved (ccx show) — each with a caption that says what it
counts. *Cost and
health*: estimated model cost (ccx ask + indexing), error rate, index
footprint.

**Each cost and savings figure names its scope in its label.** ccx measures
its own model calls and its own answer cache, so the figures cover only
those parts:

- **ccx ask** is the agent behind `ccx ask`: an agent query is one
  `ccx ask` run, and its agent cost is that agent's model calls. Queries
  your coding agent sends to search, grep or show are counted under
  *Queries*, not here.
- **ccx ask + indexing** is the agent model behind `ccx ask` and the
  embeddings the indexer computes. Your coding agent's own model calls are
  not in it.
- **ccx ask cache** is the waiting the answer cache removed from `ccx ask`.
- **What an agent saves by searching with ccx** instead of reading files is
  not measured. The one part counted is the text `ccx show` folds out,
  labelled potential.

**Agent cost served from cache** is the share of the agent model cost with
no cache that reuse saved: saved ÷ (spent + saved), at your rate sheet. It
counts every kind of reuse (whole answers, subquery answers and replayed
turns) weighted by what that work would have cost. Its caption gives the
whole-answer hit rate: the agent queries answered entirely from the cache. A
query that ran live but replayed most of its turns is a miss there and still
counts toward the share.

**Potential tokens saved** is the text `ccx show` folded out of its output
— the bodies an outline left out of a file, in estimated tokens. An agent can
still ask for that text, so the saving is potential, and it is never added to
the two measured savings. Queries & agents shows what produced it: the show
requests, the tokens sent and folded per day, the folded share, the requests
per view (an expanded view or a line range folds nothing, so their share says
how often agents needed the full text), and the folded tokens priced once at
the coding agent's input rate, labelled as potential.

Each detail view is a superset of the Overview for its subject: the same
headline figures, plus the day-by-day series and the breakdowns behind them.
A number on the Overview can always be followed to the day it happened on —
Queries & agents splits requests per day by operation and by client, agent
queries into answered live and served from cache, wait time into spent and
saved, and errors per day by code, and counts the follow-ups — questions
that continued a stored answer; Indexing splits the work into what was
embedded and what re-indexing every change from scratch would have embedded
on top of it. A re-walk — an upgrade or a setting change made the indexer
visit every file again — moves no branch, so it adds no saving.

**CLI versions in use** (Queries & agents, beside the client-error rate)
is the platform team's view of who still has to upgrade: requests per `ccx`
version, each marked current, **behind** the server's release, or
**refused** — older than the oldest release the server still accepts, so
every request it sent failed with `client_too_old`
([rollout.md](rollout.md)). The subtitle names the server's release, the
floor, and the share of CLI requests from versions behind it.

**Repositories** gives each repository you can read its own row: queries,
developers, agent queries, estimated model cost and what reuse saved (both
ccx ask + indexing, as on the Overview),
**agent time saved** (the waiting the answer cache removed for queries
naming that repository) and **potential tokens saved**, the text `ccx show`
folded on that repository's files. A small time figure reads in minutes, so
a few minutes saved shows as minutes rather than `0.0 h`. A `ccx show` on a
file outside any indexed repository counts only in the organization's total,
so the tokens column can sum to less than the Overview's tile. Each row also
names the commit the index is at:

- **Commit** is the default branch at the commit indexed for it, or the
  first ref when the default branch is not indexed, with `+N` for the
  repository's other refs.
- **Refs** counts the refs the index holds, read as you look (not a daily
  sample).
- **Freshness** means no known unfinished work older than the threshold.
  It does not mean "at your latest commit": the indexer only sees a push at
  its next poll, and the table's caption says when that last poll was.

Clicking a row opens that repository on its own: its figures, the
operations it served, its days (queries, agent queries live vs cached,
agent time saved, chunks embedded, `ccx show` tokens sent vs folded) and its
refs right now. Each ref the
index holds is listed at the commit indexed for it, plus any the indexer is
still working on or failed to index. Each has its own freshness and a
*Head* column: the newer head the indexer has seen and how long ago, or
"at head as of the last poll".
The address bar carries the selection, so a link to a repository's detail
reopens it.

**Indexing** ends with a freshness table: one row per repository you can
read that the indexer has reported on, named `<owner>/<repo>`, with the
branch or tag whose unfinished work sets the lag, the folded state, the lag
and the error streak. Clicking a row opens that repository's drill-down,
where every ref has its own freshness. Repositories the indexer reports on
that are not listed (ones you cannot read, or ones the index does not hold
yet because their first pass is pending or failed) appear as a count under
the table, never by name.

## The terminal (`ccx usage`)

```bash
ccx usage                     # your repositories — no entitlement needed
ccx usage repo <owner>/<repo> # one repository in detail — no entitlement needed
ccx usage overview            # organization headline figures
ccx usage indexing            # cycles, freshness, footprint
ccx usage queries             # operations, latency, agent reuse, errors
```

`--range 7d|30d|90d` picks the window (default `30d`). `--json` prints the API
response verbatim, which is the supported shape for scripting — the table
layout is not.

Bare `ccx usage` prints the Repositories table — agent time saved and the
*Commit* column included — with a total line under it and the time of the
indexer's last poll.

`ccx usage repo` is the web UI's drill-down in a terminal: the repository's
figures, its indexed refs with their commits and heads, the operations it
served, then a row per day, with the day's agent time saved. It needs no
entitlement, for the same reason the table does not — these are statistics
about repositories you can already query.

`ccx usage indexing` ends with the repositories you can read that are not
fresh, each named `<owner>/<repo>` with the ref behind its lag, its state,
lag and error streak, and the count of reported repositories not listed;
`--json` carries every listed repository's row, fresh ones included.

Running an organization-wide subcommand without the entitlement tells you so
and points at the per-repository view, rather than failing opaquely.

## Reports you can e-mail

```bash
ccx usage --report insights-q3.html --range 90d
```

One self-contained HTML file: no network access when opened, no external
assets, the data embedded. It renders with the same code as the web UI. It
holds one window of figures, so its Repositories rows do not open — the
drill-down is a live read, and the report says so where the click would be.

**What a report deliberately does not contain**: principal labels (who ran
what) and correlation ids (the handles for pulling one request's logs). A
report carries aggregate counts only, so forwarding it does not forward the
means to identify a person or to look up an individual request. Sections the
person generating it could not see are simply absent.

Whoever runs it needs `ccx.usage.read` for the organization-wide sections;
without it the report still contains their repositories. Scheduling is yours —
cron, CI, whatever you already run.

## Rates: units in, currency out

**Dollar figures are never stored.** The database holds tokens, chunks,
requests and milliseconds; a rate sheet turns them into currency when a page
is rendered. Prices change and contracts differ, so a stored dollar figure
would be wrong the day after it was written — while the units stay true.

Without a rate sheet, every surface labels its figures **illustrative**.

```yaml
usageAnalytics:
  rates:
    currency: USD
    embedding_per_mtok: 0.13
    agent_input_per_mtok: 3.00
    agent_output_per_mtok: 15.00
    tokens_per_chunk: 260     # only for an estimated day with nothing measured
                              # to derive it from (see below)
    chars_per_token: 3.5      # turns ccx show's character counts into tokens
    coding_agent_input_per_mtok: 3.00   # what the agent running ccx show pays;
                                        # prices the potential figure only
```

Every key is optional; unset ones keep the built-in illustrative value. The
sheet is validated at startup, so a typo or a non-positive number fails there
rather than rendering a nonsense figure. It is read at startup only, so a
change to it restarts the query server on the next `helm upgrade`. Set `embedding_per_mtok` to your
embedding model's price per million tokens: the illustrative 0.13 is a large
model's list price, and a small one costs several times less.

**A daily budget needs the two agent prices.** `agentQuery.dailyBudget`
([deploy.md](deploy.md#daily-budget)) is priced from this sheet:

- **`agent_input_per_mtok` and `agent_output_per_mtok` are then required.**
  The illustrative values never price a budget; the chart refuses to render
  one without both keys, and the query server refuses to start.
- **The sheet does not need Insights.** It is written and read whenever
  `usageAnalytics.rates` is set, with `usageAnalytics.enabled` true or
  false.

Only consumption the product metered is priced — agent tokens and embedding
work. **Compute and storage are your cloud bill** and have no keys here:

- the server cannot count its own vCPUs or see a price, and a figure built
  from guessed parameters would only bury the measured ones;
- cost tiles are labelled for what they price (*model cost*, *embedding
  cost*, *agent cost*), never as total cost of ownership;
- the index footprint is shown in bytes.

## SQL views for BI and Grafana

The schema exposes a set of views as its **stable surface**. Read those views;
the underlying tables can change shape between releases.

| View | Grain |
|---|---|
| `v_requests_daily` | day × route × operation × client × status × error code |
| `v_repo_activity_daily` | day × repository × operation |
| `v_agent_daily` | day × repository, plus the organization row |
| `v_show_daily` | day × repository, plus the organization row: `ccx show` requests by view, lines and characters sent and folded |
| `v_indexing_daily` | day × repository, plus the deployment row with cycle stats |
| `v_footprint_daily` | day × grain × group |
| `v_error_codes_daily` | day × error code × status |
| `v_usage_status` | one row: freshness of the numbers themselves |
| `v_freshness_current` | one row per repository: is the index keeping up |

Three rules the views follow:

1. **Columns are only ever added**, never repurposed. A dashboard built today
   keeps working.
2. **Units are in the names** (`_ms`, `_bytes`, `_tokens`) so a chart legend
   cannot misdescribe what it plots.
3. **Organization rows are marked, not implied.** They carry
   `is_org_total = true` and a `NULL` repo_key. This matters: per-repository
   *counts* deliberately overlap, because one request naming three
   repositories counts once for each. **Summing per-repository rows does not
   give you an organization total** — filter `WHERE repo_key IS NOT NULL` for
   per-repository work, and read the marked row for the total.

To give a BI tool read access:

```sql
CREATE ROLE bi_reader LOGIN PASSWORD '…';
GRANT USAGE ON SCHEMA ccx_usage TO bi_reader;
GRANT SELECT ON ALL TABLES IN SCHEMA ccx_usage TO bi_reader;
```

> **Granting the BI role is granting organization-wide read.** It is the same
> decision as handing out the `ccx.usage.read` entitlement, made in a
> different place, and it deserves the same owner's approval. If you want the
> role limited to the stable surface, grant `SELECT` on the individual views
> instead of `ALL TABLES`.

Identity-grain tables have **no views**: BI gets counts, never who. If you
grant `ALL TABLES` those underlying tables are reachable — grant per-view if
that matters to you.

Re-running an upgrade preserves your grants. If a view's shape changes in a
pre-release build the service recreates it and logs that the grants went with
it — re-apply them.

## How much storage it needs

Raw request events are ~99% of the total, so one number drives everything:

> **≈ 50 MB per weekday-active developer**, at the 90-day default retention.

A 50-developer deployment lands near **3 GB**; 1,000 developers near
**50–60 GB**. Measured at 241 bytes per event including indexes.

The two knobs that matter are both linear: request volume and
`retention.rawDays`. Halving the raw horizon halves the total. Rollups
(400-day default) and the indexer's own rows are megabytes, not gigabytes —
the indexer records *cycles that did work*, not every poll.

The schema's own size shows up in the Indexing view's footprint under the
group `usage`, so the cost of analytics is visible inside analytics. It lives
in the target database beside the index, in its own schema.

## Reading the numbers honestly

Every surface carries its own caveats rather than presenting partial data as
settled:

- **Partial days** are named. Today is always partial.
- **Comparisons are suppressed** until there is a comparable prior period, so
  a new deployment shows no misleading "+900%".
- **A share changes in points.** A percentage (agent cost served from cache,
  the error rate) compares in percentage points from where it was, such as
  "▼ 9 pts from 19%", not as a relative change of a percentage.
- **Unknown is not zero.** Token totals exclude queries whose provider
  returned no count, and say how many. Time-saved excludes cache hits with no
  stored duration, and says how many. Under the Repositories table, the note
  counts the repositories that had such hits.
- **An agent query is one that ran.** A request refused before it started,
  because its caller was at a concurrency cap or over its rate limit, counts
  as a request and an error, not as an agent query.
- **Per-repository savings add up; per-repository counts overlap.** A query
  that names several repositories splits its cost and its agent time saved
  evenly among them, so those columns sum to the organization's totals.
  Counts (queries, agent queries, hits without a stored duration) count
  in full on every repository the query named.
- **Savings are measured, not modelled.** "Cost saved" values reuse at what
  producing the same result again would have cost. "Agent time saved" is wall
  time on both sides of the subtraction — the stored original's duration less
  what serving from cache actually took. There is no productivity multiplier
  anywhere, and the figure is a lower bound by construction.
- **Potential is labelled potential.** "Potential tokens saved" counts what
  `ccx show` folded out of its output; whether the agent would have read that
  text, and whether it asked for it later, is not measured. The figure is
  kept in tokens beside the dollar savings, never added to them, and its
  one dollar form is labelled with the rate it used.
- **Embedding savings count whole trees.** For every change, *chunks
  reused* is the whole tree of each branch or tag that changed, less what
  the pass embedded — what re-indexing on every change would have cost. A
  file shared by two paths counts twice, as a from-scratch index would embed
  it. A pass that moved no branch (an upgrade's re-walk, a changed setting)
  reuses nothing, whatever it read again.
- **Embedding figures are measured tokens.** The indexer counts the tokens
  of every chunk it embeds and of every whole tree with `cl100k_base`, the
  tokenizer OpenAI's `text-embedding-3` models bill in: for those models it
  is the billed count, for other providers an estimate. The Indexing view
  shows the tokens beside the two cost tiles.
- **Days before v0.1.81 are estimated, and say so.** Those days were
  recorded before the indexer measured tokens. Each repository's figure is
  sized from its first measured pass, scaled by the index size recorded that
  day, and never below what the old counter saw. The window note names those
  days; on the charts their bars are dashed and lighter, and their values
  read "≈". An estimated day shows the same figure every time you look.
- **Rates are labelled** as illustrative until you configure them.
- **Cost means model cost.** Agent and embedding model calls at your rates;
  compute and storage are not priced, they are on your cloud bill.
- **Collection has a start date.** There is no backfill. A range that reaches
  before the day analytics was enabled says *data since* that day, and the
  daily charts begin there: earlier days are absent, not zero, while a quiet
  day after it is a zero. The indexing view keys on the day the indexer's
  half was enabled, which can differ.

If a number looks wrong, `v_usage_status` reports how fresh the aggregates
are and whether anything is still pending or was dropped under load.
