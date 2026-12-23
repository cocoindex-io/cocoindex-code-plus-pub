# Upgrading CocoIndex Code Plus

How to move a deployment from one release to the next. This page is the
place to check before every upgrade: releases that need anything beyond the
upgrade command have an entry below, newest first.

## The normal upgrade

Every release ships as a new chart version with matching images. The upgrade
is one command, and the index is never rebuilt by an upgrade:

```bash
helm upgrade ccx oci://ghcr.io/cocoindex-io/charts/cocoindex-code-plus \
  --version <X.Y.Z> -n ccx -f values-secret.yaml
```

Release name, namespace, and values file are the quickstart's; substitute yours.
Both workloads roll. The singleton indexer restarts once (indexing pauses for
the restart; the query server keeps serving), so pin `<X.Y.Z>` deliberately.
`helm rollback` works as usual.

Versioning is lockstep: the chart, the images, and the `ccx` CLI share one
version number. Upgrade the CLI alongside the server
([cli.md](cli.md) has the details and the symptoms of a CLI that is too
old). From 0.1.60 on the CLI tells its users itself: after the server
upgrade, the next command of an older CLI prints the upgrade command, so no
announcement is needed for the CLI. From 0.1.82 on that line names the exact
command for your server's release, coding agents run it with the developer's
approval, and the server refuses a CLI older than the oldest it still speaks
to. [rollout.md](rollout.md) covers keeping a whole team current.

## Reading the entries

- **An entry is written for the release right before it.** When you skip
  releases, apply the entries you skipped from oldest to newest.
- **A release without an entry needs nothing but the command above.**
- Each entry opens with a bulleted summary of the release, then says what
  changed, what to do (before or after the command), how to verify, and what
  is optional.

## v0.1.93

- `agentQuery.dailyBudget` caps what a day of agentic queries spends on the model; `usageAnalytics.rates` is no longer ignored while usage analytics is off.
- `agentQuery.cache.schema` is renamed to `agentQuery.schema`; the chart refuses the old value.
- `queryServer.ingress.sslPolicy` attaches a GCP SSL policy to the GKE load balancer, so it can refuse TLS below 1.2.
- The first pass redoes nothing.

Two things can be required. **If your values set `usageAnalytics.rates`
while `usageAnalytics.enabled` is `false`, check those rates before you
upgrade**: the query server now reads them, and an unknown key or a number
that is not positive stops the new pods from starting
([below](#a-daily-budget-for-agentic-queries-the-rates-are-read-with-usage-analytics-off-too)).
**If your values set `agentQuery.cache.schema`, move its name to
`agentQuery.schema` in the `helm upgrade` that brings this release**: the
chart refuses to render the old value, and the query server refuses the old
variable `CCX_AGENT_QUERY_CACHE_DB_SCHEMA`
([below](#agentquerycacheschema-is-renamed-to-agentqueryschema)). The first
indexing pass after the upgrade redoes nothing. From this release a change to
`usageAnalytics.rates` restarts the query server. A daily budget and an SSL
policy ([below](#an-ssl-policy-for-the-gke-load-balancer)) are optional and
off by default; with a budget set, a script that reads error codes can get
`agent_query_over_budget` (`HTTP 503`, with a `Retry-After`) once the day
has spent it. Upgrade the CLI with the server, as always.

### A daily budget for agentic queries; the rates are read with usage analytics off too

- **What changed.**
  - **A new, optional value: `agentQuery.dailyBudget`.** It is the amount
    one UTC day of agentic queries may spend on the completion model, in
    the rate sheet's currency. Once the day has spent it, new agentic
    queries get `HTTP 503` with the new code `agent_query_over_budget` and
    a `Retry-After` that runs to the next UTC midnight; search and every
    other operation keep working. Unset, the default, nothing changes. A
    budget requires `usageAnalytics.rates.agent_input_per_mtok` and
    `agent_output_per_mtok`: the chart refuses to render without them.
    With a budget the query server creates one table, `model_budget_day`,
    in the schema `agentQuery.schema` names, with the answer cache on or
    off.
  - **The chart now always passes `usageAnalytics.rates` to the query
    server.** Until this release it ignored the rates unless
    `usageAnalytics.enabled` was `true`. The budget is priced from them,
    and a deployment may set a budget without usage analytics.
  - **A change to `usageAnalytics.rates` now restarts the query server**
    on `helm upgrade`. Until this release the pods kept the rates they had
    read at startup until something else restarted them.
- **What to do.** Nothing, unless your values set `usageAnalytics.rates`
  while `usageAnalytics.enabled` is `false`. The query server then reads
  those rates for the first time and checks them at startup. Rates with an
  unknown key, or with a number that is not positive, stop the new pods
  from starting, with a message that names the key. Before you upgrade,
  check the rates against the keys in the Insights guide's
  [Rates](insights.md#rates-units-in-currency-out) section, or remove them.
  To set a budget, see the deploy guide's
  [Daily budget](deploy.md#daily-budget) section.
- **Verify.** With `rates` set, the query server's ConfigMap carries
  `CCX_USAGE_RATES_FILE` and the pod starts. With a budget set, the query
  server logs `agentic query daily budget: <amount> <currency> a UTC day`
  at startup.

### `agentQuery.cache.schema` is renamed to `agentQuery.schema`

- **What changed.** The schema the query server owns for the agentic query
  holds the answer cache's tables and, with a daily budget, the budget's
  table. The value that names it therefore moved out of `cache`:
  `agentQuery.cache.schema` is now `agentQuery.schema`. The default is still
  `ccx_agentic`, and no table moves.
  - **The chart refuses to render** while `agentQuery.cache.schema` is set,
    whatever its value, with a message that names `agentQuery.schema`.
  - **The variable changed with it,** from `CCX_AGENT_QUERY_CACHE_DB_SCHEMA`
    to `CCX_AGENT_QUERY_DB_SCHEMA`. The query server refuses to start while
    the old variable is set, and so do the answer cache's `gc`, `purge` and
    `backfill` commands.
- **What to do.** Nothing, unless your values set `agentQuery.cache.schema`.
  Then set `agentQuery.schema` to the same name and remove
  `agentQuery.cache.schema`, in the same `helm upgrade` that brings this
  release. Do not apply the new values to the previous chart: it does not
  read `agentQuery.schema`, so the query server would start on
  `ccx_agentic`.

  ```yaml
  agentQuery:
    schema: other_schema   # the name you had under cache.schema
    cache:
      enabled: true
  ```

  If you set `CCX_AGENT_QUERY_CACHE_DB_SCHEMA` yourself, in
  `queryServer.extraEnv` or in a deployment without the chart, rename it to
  `CCX_AGENT_QUERY_DB_SCHEMA` in the same step.
- **Verify.** Where the answer cache is on or a daily budget is set, the
  query server's ConfigMap carries `CCX_AGENT_QUERY_DB_SCHEMA` with your
  schema's name, and the pod starts. Stored answers and the day's total are
  where they were.

### An SSL policy for the GKE load balancer

- **What changed.** A new, optional value: `queryServer.ingress.sslPolicy`.
  It names a Compute Engine SSL policy, and on `className: gce` the chart
  renders a `FrontendConfig` carrying it plus the Ingress annotation that
  attaches it. Unset, the default, nothing changes: the load balancer keeps
  GCP's default profile, which accepts TLS 1.0 and CBC cipher suites. With
  any other `className` the chart refuses to render the value, because GKE's
  internal load balancer and other ingress controllers would ignore it.
- **What to do.** Nothing is required. To refuse old TLS versions, create a
  policy once per project, then set the value and upgrade:

  ```bash
  gcloud compute ssl-policies create ccx-restricted-tls --global \
    --profile RESTRICTED --min-tls-version 1.2
  ```

  ```yaml
  queryServer:
    ingress:
      sslPolicy: ccx-restricted-tls
  ```

  If your values already attach a FrontendConfig of your own through
  `queryServer.ingress.annotations`, keep it and add `sslPolicy` to it
  instead: the chart refuses both at once.
- **Verify.** A TLS 1.1 handshake fails and a TLS 1.2 one succeeds. OpenSSL 3
  needs `@SECLEVEL=0` to offer TLS 1.1 at all:

  ```bash
  openssl s_client -connect ccx.example.com:443 -servername ccx.example.com \
    -tls1_1 -cipher 'DEFAULT@SECLEVEL=0' </dev/null   # handshake failure
  openssl s_client -connect ccx.example.com:443 -servername ccx.example.com \
    -tls1_2 </dev/null                                 # connects
  ```

## v0.1.92

- The query server and the indexer check the database's pgvector on every connection and refuse one that cannot serve the index (`pgvector_unavailable`).
- The first pass redoes nothing.

Before the upgrade, compare the pgvector installed on your database server
with the version your database's `vector` extension records
([below](#a-pgvector-that-cannot-serve-the-index-is-named-not-a-500)). When
the server's is 0.7.0 or newer and not older than the extension's, which is
the normal state, nothing is required. When it is older, this release's
query server and indexer refuse to start, also on a deployment whose
semantic search works today. The first indexing pass after the upgrade redoes
nothing. Upgrade the CLI with the server, as always.

### A pgvector that cannot serve the index is named, not a 500

- **What changed.** The index stores its embeddings as `halfvec`, so ccx
  needs pgvector 0.7.0 or newer. It also needs the pgvector installed on the
  database server to be no older than the version the database's `vector`
  extension records. The query server and the indexer now check both on
  every database connection.
  - At startup, a failed check stops either component, and the log names the
    versions found and the fix.
  - On a running query server, each affected request answers `HTTP 503` with
    error code `pgvector_unavailable` and the same reason, where it used to
    answer `HTTP 500`. The CLI prints `[pgvector_unavailable] …`.
- **What to do.** Before the upgrade, run the two statements under *Verify*.
  - When the server's version is 0.7.0 or newer and not older than the
    extension's, do nothing.
  - Otherwise, first install pgvector at the extension's version or newer on
    the database server, and keep a distribution package from replacing a
    newer build, as the deploy guide's
    [pgvector version](deploy.md#pgvector-version) section describes. The
    check compares versions, so it also refuses a database where the
    server's pgvector is older than the extension's but semantic search
    still works.
- **Verify.** In the target database, `SELECT default_version FROM
  pg_available_extensions WHERE name = 'vector'` is not older than `SELECT
  extversion FROM pg_extension WHERE extname = 'vector'`, and the query server
  starts.

## v0.1.91

- The indexer's memory no longer steps up after large symbol steps (cocoindex-plus 1.4.1).
- The first pass redoes nothing.

Nothing is required, and the first indexing pass after the upgrade redoes
nothing. The memory the indexer keeps after a heap trim stays level after
large symbol steps instead of stepping up with each one; if you set
`COCOINDEX_PG_POOL_MAX_SIZE` to contain that growth, remove it after the
upgrade ([below](#the-indexers-memory-no-longer-steps-up-after-large-symbol-steps)).
Upgrade the CLI with the server, as always.

### The indexer's memory no longer steps up after large symbol steps

- **What changed.** The indexer keeps its own bookkeeping in Postgres over a
  pool of 64 connections, and each connection kept a buffer as large as the
  biggest write it had ever carried. A symbol step that resolves tens of
  thousands of modules writes hundreds of MiB at once, so after each large
  step the memory left after a heap trim rose, about 0.1 GiB per 10,000
  modules resolved, until most connections held such a buffer. This release
  writes in pieces of at most 1 MiB and closes a connection that carried a
  larger one, so each connection keeps about 2 MiB (cocoindex-plus 1.4.1).
  The first pass after the upgrade redoes nothing.
- **What to do.** Nothing. If you set `COCOINDEX_PG_POOL_MAX_SIZE` through
  `indexer.extraEnv` to contain this growth, remove it after the upgrade:
  the indexing engine's write-heavy passes are limited by a pool smaller
  than its default of 64.
- **Verify.** The figure in the indexer's `No repo refresh in flight; heap
  trimmed from … to …` lines stays level after large symbol steps
  (`symbol graph: … resolved N of M modules`) instead of stepping up.

## v0.1.90

- The indexer's memory no longer climbs from one repository refresh to the next (cocoindex-plus 1.4.0).
- The first pass redoes nothing.

Nothing is required, and the first indexing pass after the upgrade redoes
nothing. The indexer's memory stays level from one repository refresh to the
next instead of rising until the indexer reaches its limit and restarts
([below](#the-indexers-memory-no-longer-climbs-between-refreshes)). Upgrade
the CLI with the server, as always.

### The indexer's memory no longer climbs between refreshes

- **What changed.** Up to the previous release the indexing engine kept
  every table handler a repository refresh built, about 160 KB per refresh,
  for as long as the indexer ran. Memory therefore rose at a steady rate
  after the catch-up: with about 350 repositories on the default
  five-minute interval, about 0.5 GiB an hour, until the indexer reached
  its memory limit and restarted. The engine also kept an entry for every
  chunk, file and symbol node it had ever indexed, so the floor after a
  pass that re-read many files (a first index, or an upgrade that
  re-extracts a language) stayed raised by roughly 15 to 20 KB per file it
  re-read. This release frees both (cocoindex-plus 1.4.0). The first pass
  after the upgrade redoes nothing.
- **What to do.** Nothing. If you raised `indexer.resources.limits.memory`
  or scheduled restarts to work around the climb, you can undo that once
  the indexer has run a few hours on this release: size the limit against
  [Indexer memory sizing](deploy.md#indexer-memory-sizing) instead.
- **Verify.** The memory figure at the end of each `Repo refresh finished`
  line in the indexer's log stays level from hour to hour once the indexer
  has caught up, instead of rising.

## v0.1.89

- On GitHub.com the indexer also needs egress to `github.com`: it lists branches and tags with one git request (cocoindex-plus 1.3.0).
- `ccx defs` and `ccx refs` resolve more C, C++, Objective-C, Python, C# and Rust (cocoindex-plus 1.3.0).
- The first pass re-reads those languages' files once.
- C# parses with a newer grammar and `ccx show` outlines expression-bodied members, more macro-headed C and C++ reads structurally, and chunks keep whole syntax nodes (cocoindex-plus 1.3.0).
- The first pass re-embeds a few percent of C-family and C# chunks.
- The answer cache garbage-collects itself (30-day horizon, stale results).
- The indexer's progress output has a new format, printed every 10 s off a terminal (cocoindex-plus 1.3.0).
- `ccx ask --no-cache` keeps one question out of the answer cache.
- `queryServer.searchHnswEfSearch` sets pgvector's `hnsw.ef_search` for semantic search.

One thing can be required: **if your indexer's egress is allowlisted by
hostname and it indexes GitHub.com repositories, allow `github.com` beside
`api.github.com` before you upgrade**
([below](#the-indexer-lists-branches-and-tags-from-the-git-endpoint)). The
first indexing pass after the upgrade re-reads and re-extracts every C, C++,
Objective-C, Python, C# and Rust file once
([below](#more-references-resolve-in-six-languages)) and re-embeds only the
chunks whose text the new parse or splitter changes: several percent of the
C-family and C# chunks, almost none of Python and Rust
([below](#c-c-and-c-parse-better-and-chunks-keep-whole-syntax-nodes)); other
files are not re-read. With the answer cache on, its schema moves to
contract 7 at startup and keeps every stored answer, and from a day after
the upgrade a daily pass removes answers neither created nor served in 30
days ([below](#the-answer-cache-garbage-collects-itself)). A log query that
reads the indexer's `[Stats` blocks reads the new rows
([below](#the-indexers-progress-output-has-a-new-format)), and a script that
reads `usage.not_stored_reasons` accepts `caller_opted_out`
([below](#a-caller-can-keep-one-question-out-of-the-answer-cache)). Upgrade
the CLI with the server, as always.

### The indexer lists branches and tags from the git endpoint

- **What changed.** The indexer lists a repository's branches and tags with
  one git protocol request to the repository's git endpoint instead of paging
  the REST API (cocoindex-plus 1.3.0). A branch or tag pushed or deleted
  while a listing ran could make another ref appear twice or go missing;
  now each listing reads the repository's refs once. On GitHub.com that
  endpoint is `github.com`, not `api.github.com`. On GitHub Enterprise
  Server and GitLab it is the host the API is on already. No new token
  scope or App permission is needed.
- **What to do.** If your indexer's egress is allowlisted by hostname and
  indexes GitHub.com repositories, allow `github.com` as well as
  `api.github.com` before you upgrade (the
  [network egress list](security.md#network-egress--the-complete-list)
  names both).
  Without it, each repository's refresh fails at its listing and the
  repository keeps the index it had; nothing is deleted. Nothing to do
  otherwise.
- **Verify.** The indexer's log shows each repository's refresh finishing
  (`Repo refresh finished`) after the upgrade, and `ccx repos` lists the
  refs it indexed before.

### More references resolve in six languages

- **What changed.** The symbol index (cocoindex-plus 1.3.0) resolves more
  of what `ccx defs` and `ccx refs` answer:
  - **C and C++**: calls inside an `#if` branch of a function body;
    `&Class::method` inside the class's own members; calls through a
    range-`for` variable (`for (const Node *child : …) child->f()`); a
    namespace alias; an anonymous struct or union's fields; a statement
    macro on a line of its own no longer hides its function; names used in
    a `#define` body are references; a function-pointer `typedef` names a
    type. More macros in declaration heads are read past, so classes such
    as Godot's `GDScriptParser` keep their members.
  - **Python**: calls through values (`x = functools.partial(…)`, then
    `x(…)`); property reads and writes resolve to the getter;
    `typing.overload` calls to the implementation; `super()` in a class with
    one base to that base; Cython `cdef`/`cpdef` functions and `cdef class`
    are definitions; PEP 695 `type Pair[T] = …` is named `Pair`.
  - **C#**: C# 14 extension-block members are definitions; `[Foo]` resolves
    to `FooAttribute`; the references of `Provider` include
    `_host.Provider.Get()` even when `_host` does not resolve.
  - **Rust**: the names inside a qualified path nested in another (a
    trait's associated type reached through a second trait) are
    references, and `Timer` in
    `Timer::from_seconds(..)` is listed even when `Timer` comes from a crate
    the index does not hold.
  - **Every language**: an identifier longer than 512 bytes, such as a
    generated class name, drops only that definition or reference instead
    of the file's whole symbol set.
- **Expected after the upgrade.** The first indexer pass re-reads (from the
  read cache) and re-extracts the C, C++, Objective-C, Python, C# and Rust
  files of every repository and re-runs the directories holding them; other
  files are not re-read. Every ref reads its tree once and re-resolves its
  modules of those languages once. A TypeScript/JavaScript, Java, Go or
  Kotlin file whose symbols were dropped for a long identifier gets them
  when it next changes. This change re-embeds nothing; the parse-and-chunks
  entry says which chunks re-embed.
- **Verify.** `ccx refs <file> <Class>.<method> --role call` on a C++
  repository lists a call made inside an `#if` branch, or through a
  range-`for` variable, as resolved rather than `name_only`.

### C#, C and C++ parse better, and chunks keep whole syntax nodes

- **What changed.** The parse and the chunker underneath `ccx search`,
  `ccx show` and `ccx grep` changed (cocoindex-plus 1.3.0):
  - **C#** parses with a newer grammar that reads far fewer files as errors;
    a file that splits an argument, parameter or base list with
    `#if … #endif` can read worse than before. An expression-bodied method,
    constructor, operator or local function that spans lines
    (`int F() => …`) is a row of its own in a `ccx show` outline, and a
    collapsed type's member list names it. It numbers among its overloads,
    so a path such as `Worker.Work` can become `Worker.Work#1`.
  - **C, C++ and Objective-C**: more attribute-like macros in declaration
    heads are read past (`_FORCE_INLINE_ T *operator->() const;`, a
    namespace-opening macro such as `JPH_NAMESPACE_BEGIN`), so more files
    outline and chunk by structure instead of being shown whole.
  - **Chunks**: when a function or section is too big for one chunk, the
    split keeps a syntax node that fits whole and a header (`def f(x):`,
    `if x {`, a Markdown heading) with its body.
- **Expected after the upgrade.** `ccx show` and `ccx grep` change as soon
  as the query server runs the new release. The first indexer pass
  re-chunks the C, C++, Objective-C, Python, C# and Rust files it re-reads
  for the symbol changes, and re-embeds only the chunks whose text changed.
  Measured on public repositories: about 8–18% of C and C++ chunks, 4% of
  C#, and well under 1% of Python and Rust. Other files keep their chunks
  until they change; a changed Markdown file can re-embed a few more chunks
  than the edit touched, once.
- **Verify.** `ccx show <file>.cs` on a class with a multi-line
  `=>` method lists that method as its own row.

### The answer cache garbage-collects itself

- **What changed.** With `agentQuery.cache.enabled`, the query server now runs
  a daily garbage-collection pass over the answer cache (`ccx_agentic`). It
  removes stored answers whose source tree no indexed ref holds any longer,
  and everything neither created nor served within the retention horizon:
  `agentQuery.cache.retentionDays`, default `30`. `0` is that rule at zero
  days; a negative value turns garbage collection off, which is the behaviour
  before this release. An answer served from the cache is touched once a day,
  so a follow-up on an answer you were just given keeps working. The cache
  schema moves to contract 7 in place at startup (two new tables, one column,
  one foreign key); every stored answer is kept.
- **What to do.** Nothing. Set `retentionDays: -1` before upgrading if you
  want no eviction at all. The first pass runs a day after the upgrade and
  proceeds in budgeted slices, so a large cache takes a few wakes to catch
  up; a rollout held paused for more than a day across that first pass can
  leave a follow-up written by an old replica unable to continue later
  (`parent_not_found`), the one accepted gap. To free a whole epoch at once
  after a logic-version bump, run
  `python -m cocoindex_code_plus.query_server.agentic.cache.gc --retire-logic-version <v>`
  on a query-server pod once the rollout is complete; `--dry-run` previews a
  pass.
- **Verify.** `SELECT started_at, completed_at, counts FROM ccx_agentic.gc_status;`
  shows the last pass and what it removed; the query server logs one
  `garbage collection: removed …` line per completed pass.

### The indexer's progress output has a new format

- **What changed.** The progress blocks the indexer prints to its log
  (cocoindex-plus 1.3.0) open with a status line and list one row per
  component, the failures under their component:

  ```text
  ✓ repo acme/api (github:github.com:6105490) · Done in 2m 27s
    ✓ process_git_ref          1 added
    ✓ declare_chunk_embedding  14125 added · 126 reprocessed · 1021 unchanged
  ```

  A block that has not finished says `Running…` or, in the daemon,
  `Catching up…`; a repository's refresh ends with `Stopped after …` there.
  Off a terminal (`kubectl logs`) a block prints at most every 10 seconds,
  down from every second. The `[Stats: …]` headers, the `N total` counts
  and the `⏳ Elapsed:` lines are gone. The indexer's own log lines
  (`Repo refresh finished`, `component build failed`) do not change.
- **What to do.** A log query or script that reads the old `[Stats` blocks
  reads the new rows instead: the counts are the same, `failed` replaces
  `errors`, and a component's total is the sum of its outcomes.
- **Verify.** `kubectl logs` on the indexer shows each repository's block
  ending its refresh with `Done in` or `Stopped after`.

### A caller can keep one question out of the answer cache

- **What changed.** `ccx ask --no-cache` asks the server to read nothing from
  its answer cache for that question and to store nothing of it: not the
  question, not the answer, not the investigation. The API field is
  `cache: "skip"` on `POST /code/v0/query` (default `"use"`), and the MCP tool
  `ask_codebase` takes the same `cache` argument. Such an answer has no
  `answer_id` and cannot be followed up; `--parent` with `--no-cache` is
  refused. `usage.not_stored_reasons` has a new value, `caller_opted_out`.
  The audit event of every `ask` request gains `cache_skipped`, true for a
  request that opted out.
- **What to do.** Nothing. A script that reads `not_stored_reasons` should
  accept the new value. Use the flag for a question whose text should not be
  served to other callers; it is investigated afresh every time, so it costs
  what a first ask costs.
- **Verify.** `ccx ask "<question>" --no-cache --stats` prints
  `answer not stored (caller_opted_out)` and no `follow-up:` line.

### A chart value for the semantic search's `hnsw.ef_search`

- **What changed.** `queryServer.searchHnswEfSearch` (default `100`) sets
  pgvector's `hnsw.ef_search` for semantic search: how many candidates the
  vector index keeps while it walks its graph. It was fixed at 100 before, so
  the default changes nothing. The value is an integer from 1 to 1000; the
  query server refuses to start on any other value and names the setting.
- **What to do.** Nothing. Raise it (for example to `200`) if semantic
  searches leave out chunks that clearly answer the query. A larger list
  costs index-scan time roughly in proportion. A search whose `--path` or
  `--lang` filters select at most 2,000 chunks is ranked exactly and is not
  affected.
- **Verify.** The query-server pod's environment holds the value:
  `kubectl -n ccx exec deploy/ccx-cocoindex-code-plus-query-server -- printenv CCX_SERVER_SEARCH_HNSW_EF_SEARCH`
  (substitute your namespace and release name).

## v0.1.88

- `ccx show` outlines C++ classes behind export macros and structural grep matches them (cocoindex-plus 1.2.2).
- C++ calls through casts and smart pointers resolve.
- `ccx show` says why a file was shown whole, the REST and MCP `show` response's `structural` flag becomes `degraded`, and a `ccx` older than this release is refused.
- The first pass re-extracts every C, C++ and Objective-C file once and re-embeds only the chunks the recovery changes.

Nothing is required. The first indexing pass after the upgrade re-reads and
re-extracts every C, C++ and Objective-C file once and re-embeds only the
chunks whose text the macro recovery changes
([below](#ccx-show-outlines-macro-headed-c)); nothing outside the C family
is re-read. A script or agent that reads the `structural` flag of the REST
or MCP `show` response reads `degraded` instead, and a `ccx` older than
v0.1.88 is refused with `HTTP 426` until it is upgraded
([below](#ccx-show-names-why-a-file-was-shown-whole)). Upgrade the CLI with
the server, as always.

### `ccx show` outlines macro-headed C++

- **What changed.** C, C++ and Objective-C sources now parse through the
  macro recovery the symbol pack already used: attribute macros in
  declaration heads (`class EXPORT_COREMODULE Renderer : public
  Unity::Component { … }`), split `#if` headers and Objective-C header
  idioms. The chunker, `ccx show` and structural grep read that recovered
  tree, as the symbol index already did. `ccx show PATH` on such a header
  outlines the class with its members as soon as the query server runs the
  new wheel, and `PATH:LINE` on a member selects it under its class head;
  before, the whole file printed with a degraded note.
  `ccx grep 'class \NAME : public \BASE' -l c++` matches macro-headed
  classes. A masked macro is whitespace to the matcher: a pattern spelling
  it matches only where a `#define` names it, and the identifier is no
  longer among the file's grep terms (`ccx grep --text` reads the raw text
  and is unaffected). A header whose only macro use is before a return type
  (`EXPORT_COREMODULE T* f(…);`, no class head) stays degraded, and
  `ccx show` now says the parser could not read its top level.
- **Expected after the upgrade.** `ccx show` and `ccx grep` change at once.
  The first indexer pass re-reads and re-extracts every C, C++ and
  Objective-C file once (the C-family pack's extraction version moved,
  shared with the casts entry) and re-derives their chunks from the
  recovered tree: files with a macro-headed class or a split `#if` header,
  and Objective-C-looking headers, get new chunk text and re-embed those
  chunks; every other C-family file re-chunks to the same text and re-embeds
  nothing. Nothing outside the C family is re-read.
- **Verify.** `ccx show <header>` on a class behind an export macro prints
  the outline and no `showing the file` note;
  `ccx grep 'class \NAME : public \BASE' -l c++` lists it.

### C++ calls through casts and smart pointers resolve

- **What changed.** The C++ symbol pack (cocoindex-plus 1.2.2) types a
  cast's result, so the call after a `static_cast` (or any keyword cast, or
  a C-style `(T*)p`) resolves to the method instead of ending `name_only`;
  `*p` and `&p` read as `p`; a `const`-led template argument (a `PPtr` of a
  `const AudioSource`) resolves; a class or function template's parameters
  are recorded on the class or function it heads (`ccx defs` shows
  `Holder<T>`); and a member lookup that misses on a class continues through
  its `operator->`, then unary `operator*`, so a call through a smart
  pointer such as `PPtr<T> p; p->m()` resolves. `ccx refs … --role call` on
  such a method lists these sites as resolved.
- **Expected after the upgrade.** The first indexer pass re-reads (from the
  read cache) and re-extracts the C, C++ and Objective-C files of every
  repository and re-runs the directories holding them; other files are not
  re-read. Each ref holding C-family files re-resolves its C-family modules
  once and reuses the rest. This change re-embeds nothing; the macro-recovery
  entry says which chunks re-embed.
- **Verify.** `ccx refs <header> <Class>.<method> --role call` on a C++
  repository lists a call through a `static_cast` or through a smart-pointer
  field as resolved rather than `name_only`.

### `ccx show` names why a file was shown whole

- **What changed.** A file `ccx show` could not outline used to get one
  note, `no structure for this language, showing the file`, also when the
  language is supported and the parser could not read the file's top level
  (a C++ class head behind an export macro, before this release's engine
  fix). The server knew the reason and now sends it: the `structural`
  boolean of `POST /code/v0/show` and of the MCP `show_code` result is
  replaced by `degraded`, `null` when the file outlined, else
  `unsupported-language` or `parse-error`. The CLI keeps the language note
  for the first and prints, for the second, `the parser could not read this
  file's top level, showing the file whole; ccx show -s NAME still renders
  one definition.`
- **What to do.** A script or agent that read `structural` from the REST or
  MCP response reads `degraded` instead: `structural: true` is
  `degraded: null`. An older `ccx` requires the removed field, so the
  compatibility floor moves to v0.1.88: a `ccx` older than it is
  refused with `HTTP 426` naming the install command, as the floor has
  worked since 0.1.82, and a CI job or script pinned to an older `ccx`
  moves its pin to this release. The CLI's own upgrade notice tells
  developers.
- **Verify.** `curl <publicUrl>/health` shows `min_cli_version` `0.1.88`; `ccx show notes.unknownext` on any text file prints
  `no structure for this language, showing the file`; a `show_code` result
  carries `degraded` and no `structural` key.

## v0.1.87

- The indexer keeps refreshing a repository renamed or transferred on GitHub (cocoindex-plus 1.2.1).
- The first pass redoes nothing.

Nothing is required, and the first indexing pass after the upgrade redoes
nothing. The indexer keeps refreshing a repository that was renamed or
transferred on GitHub
([below](#a-renamed-repository-keeps-refreshing)). Upgrade the CLI with the
server, as always.

### A renamed repository keeps refreshing

- **What changed.** The indexer's GitHub connector (cocoindex-plus 1.2.1)
  follows the `301` GitHub answers at a renamed or transferred repository's
  old name. A config entry whose repository was renamed used to fail its
  refresh on every interval, and the index kept the last rows it had; it now
  refreshes as before. The stored name stays the entry's until you update
  the entry (v0.1.86's note says how); the query server already serves the
  repository under its current name.
- **Expected after the upgrade.** Nothing is re-read, re-extracted or
  re-embedded: the release moves no extraction, resolver or chunking
  version. A repository whose refresh was failing on a rename picks up the
  commits it missed at its next refresh.
- **Verify.** The indexer log no longer shows `component build failed` for
  the renamed repository, and `Repo refresh finished` names it.

## v0.1.86

- A renamed or transferred GitHub repository keeps serving instead of failing every `ccx repos` with a 503.
- A stored name another repository has taken is denied as `alias_reclaimed`.

Nothing is required. Two changes affect scripts that read `ccx` output: a
renamed or transferred repository no longer fails `ccx repos` with a `503`,
and a stored name another repository has taken is denied as
`alias_reclaimed`, a new value in the audit stream's `reason` and the
walk's `denied_by_reason`
([below](#a-renamed-or-transferred-repository-is-served-not-an-outage)).
Upgrade the CLI with the server, as always.

### A renamed or transferred repository is served, not an outage

- **What changed.**
  - **`ccx repos` lists the rest, and the renamed repository too.** A
    repository renamed on GitHub, transferred to another org in
    `approvedOrgs`, or whose org was renamed, used to make every
    `ccx repos` fail with `HTTP 503 … (repo_unverified) … (repo id
    mismatch)` for every user, and the Insights views answer `500`, until an
    operator updated the config repo. The check now resolves the stored name
    through GitHub's redirect table and verifies the repository by its
    immutable id: it serves under its current name on GitHub, listed by
    `ccx repos` under the stored name until the config entry is updated. A
    private repository transferred to an org outside `approvedOrgs` is
    denied as `repo_gone`, like one removed from the App's installation.
  - **A reused name is a new denial.** A stored name that a different
    repository has since taken is denied as `alias_reclaimed` — the indexed
    repository is never served under it and the other repository is never
    evaluated. The audit stream's `reason` and the walk's `denied_by_reason`
    gain this value; `repo_gone` now also covers a private repository moved
    outside `approvedOrgs`.
  - **The Insights views answer `503`, not `500`.** `/usage/v0/indexing`,
    `/usage/v0/repos` and `/usage/v0/repos/{repo}` relay the listing walk's
    `503` with its reason (and the index-not-ready `503`) instead of a
    `500`.
- **What to do.** Nothing. For a renamed repository you want listed and
  addressable by its new name: remove its config entry, wait one refresh
  interval, then add it under the new name (this drops and re-walks the
  repository; embeddings are shared by content). For an `alias_reclaimed`
  repository: remove the entry, and add the indexed repository under its
  current name if you still want it.
- **Scripts.** A script that treated a `503` from `ccx repos` as "retry"
  sees a `200` page instead; one that named a renamed repository sees it
  answer `200` (or `404` for a reclaimed name) instead of `503`. A SIEM rule
  over `repo_decision` events: `outcome: deny` now also carries `reason:
  alias_reclaimed`; `reason: repo_unverified` no longer names a rename.
- **During the rolling update.** Old replicas still answer `503` on a
  renamed repository until the rollout completes; `ccx repos` may flap
  between `503` and `200` for that window.
- **Verify.** `ccx repos` succeeds with a renamed repository in the index;
  the query server log holds no `repo id mismatch` line, and for a reused
  name holds `… denied as alias_reclaimed`.

## v0.1.85

- A repository the GitHub App no longer covers is left out of `ccx repos` and answers 404 to commands naming it, instead of failing every `ccx repos` with a 503.
- The 503s that remain name the repository and the reason.

Nothing is required. One change affects scripts that read `ccx repos`:
a repository the GitHub App no longer covers no longer fails the listing
with a `503`; the page omits it, and a command naming it answers `404`
([below](#a-repository-the-app-no-longer-covers-is-denied-not-an-outage)).
Upgrade the CLI with the server, as always.

### A repository the App no longer covers is denied, not an outage

- **What changed.**
  - **`ccx repos` lists the rest.** A repository removed from the GitHub
    App's installation, or deleted, used to make every `ccx repos` fail with
    `HTTP 503 … (no installation) …`, for every user, until an operator
    removed it from the config repo. It is now a definite denial: `ccx repos`
    leaves it out, a command naming it answers `404`, and the audit stream
    records the denial as `repo_gone` (the walk's terminal event counts it
    under `denied_by_reason`). A public repository outside the installation
    still serves.
  - **The 503 that remains names its cause.** `authorization check failed
    (<reason>): <instance>: <owner>/<name> …` — the reason is the audit
    vocabulary entry (`repo_unverified`, `mapping_config_error`, …) and the
    repository is named. Over MCP the error carries `reason` in its fields,
    and its text says a retry does not help unless the reason is a provider
    throttle or outage.
- **What to do.** Nothing. For a repository that is now denied: drop it from
  the config repo, or add it back to the App's installation. The query
  server logs a warning naming it either way.
- **Scripts.** A script that treated a 503 from `ccx repos` as "retry" sees
  a `200` page without that repository instead; one that named the
  repository sees `404` instead of `503`.
- **Verify.** `ccx repos` succeeds with such a repository in the index; the
  query server log holds a warning that names the repository and says
  `denied as repo_gone`.

## v0.1.84

- `ccx defs` and `ccx refs` resolve much more Rust, across a workspace's crates, and TypeScript/JavaScript generics.
- The first pass re-reads Rust, TypeScript/JavaScript, Go and C# files and the files no language claims once.
- `ccx defs` and `ccx refs` resolve more C#: generics by arity, `partial` types, extension methods.
- The first pass re-reads C# files once and re-embeds the chunks of files with a file-scoped namespace.

Nothing is required. The first indexing pass after the upgrade re-reads
the Rust, TypeScript/JavaScript, Go and C# files of every repository once,
with the files no language claims
([below](#more-symbols-resolve-in-rust-typescriptjavascript-and-c)), and
re-embeds only the chunks of C# files that declare a file-scoped namespace
([below](#c-resolves-generics-partial-types-and-extension-methods)). A Rust
repository whose `included_patterns` lists only source files can add
`**/Cargo.toml` so its crates resolve into one another
([below](#more-symbols-resolve-in-rust-typescriptjavascript-and-c)). Upgrade
the CLI with the server, as always.

### More symbols resolve in Rust, TypeScript/JavaScript and C#

- **What changed.**
  - **Rust follows a workspace's crates.** A `Cargo.toml` is read for its
    workspace members, library root and dependencies, so
    `use other_crate::Item` resolves to the item in that crate. Paths
    through the standard library's types (`Option`, `Vec`, `Arc` and the
    like), `crate::`, `self::` and `super::` paths, and qualified-path calls
    such as `<Type>::f()`, the trait-qualified form included, resolve.
    Values get their type from struct literals, derives, `Self` results,
    tuple `let`s, closure parameters and `impl` blocks in other files. A
    file that makes a qualified-path call no longer drops out of the symbol
    graph.
  - **TypeScript/JavaScript.** A type parameter's name no longer resolves to
    an unrelated definition of the same name, and members reached through a
    generic type resolve.
  - **C#.** A list pattern that starts with a bare slice
    (`xs is [.., Token { … } last]`) no longer hides the enclosing namespace and
    class.
  - **Go** resolves as before; its files are re-read once.
  - **`--lang c-sharp`** selects C#, like `--lang c#` and `--lang cs`.
  - **A `Cargo.toml` stays TOML for search.** Its chunks, grep terms and
    `--lang toml` results are unchanged.
- **Expected after the upgrade.** The first pass re-reads and re-extracts
  the Rust, TypeScript/JavaScript, Go and C# files of every repository,
  reads every indexed `Cargo.toml` into the symbol graph, and re-reads the
  files no language claims (documentation, configuration, data). It reads
  them from the index's own copy of each file, not from the code host, and
  re-runs the directories holding them. Python, C/C++/Objective-C, Java and Kotlin files
  are not re-read, and only the C# change re-embeds anything
  ([below](#c-resolves-generics-partial-types-and-extension-methods)).
  Every branch or tag then resolves its symbols once more; `ccx defs` and
  `ccx refs` answer from the current index until its pass completes.
- **Optional: index the manifests of a Rust repository with file patterns.**
  A repository whose `included_patterns` lists only source files (such as
  `["**/*.rs"]`) leaves its `Cargo.toml` files out of the index, so its
  crates do not resolve into one another. Add `"**/Cargo.toml"` to its
  `included_patterns` to bring them in; they are then searchable as TOML
  too. A repository without `included_patterns` indexes them already.
- **Verify.** The first pass's stats lines report `File.accept: … N
  reprocessed` for those files, while `_cached_blob` reports only
  `unchanged` and `declare_chunk_embedding` re-embeds only the C# chunks
  named below. After it, `ccx refs` on an item one crate of a Rust
  workspace exports lists its uses in the crates that depend on it.

### C# resolves generics, `partial` types and extension methods

- **What changed.**
  - **`Foo` and `Foo<T>` are two types.** A name written with type
    arguments (`Foo<int>`) resolves to the generic type, a bare `Foo` to the
    non-generic one; before, both answered `ambiguous`. Both still share one
    qualified name, `csharp:App.Foo`, so `ccx refs csharp:App.Foo` lists the
    uses of both.
  - **Same-name types merge only when they are `partial`.** Two
    non-`partial` types of one name and namespace (two projects'
    `Shared.Util`, the `#if` and `#else` variants of one declaration) are two
    definitions, so a use of the name answers `ambiguous` instead of picking
    one.
  - **More uses resolve.** Extension methods (`w.Twice(4)`) resolve through
    the namespaces and `using` directives the call site sees; a simple name
    inside a type reaches its static members; type arguments in a call
    (`Get<Repo>()`) and a `params T[]` parameter's type are references.
  - **An explicit interface implementation** (`void IWorker.Work()`) is
    listed under the interface's name, `IWorker.Work`, no longer as an
    overload of the type's own `Work`.
  - **A file-scoped namespace (`namespace App;`) frames the file.** Search
    results from such a file show the `namespace App;` line above the
    match. `ccx show` frames a definition there with the namespace line and
    names it with the namespace in its header (`class App.Repo`, `method
    App.Repo.Find`), as under `namespace App { … }`, and `ccx show -s Repo`
    renders it from the working tree by structure; before, it printed a "no
    match by structure" note and showed the indexed definition.
- **Expected after the upgrade.** The first pass re-reads and re-extracts
  the C# files of every repository, from the index's own copy of each file,
  not from the code host, and re-runs the directories holding them; this
  change re-reads no other file. The chunks of C# files that declare a file-scoped
  namespace are embedded again, since their text now carries the namespace
  line; nothing else is re-embedded. Every branch or tag holding C#
  resolves its C# symbols once more; `ccx defs` and `ccx refs` answer from
  the current index until its pass completes. `ccx show` changes as soon as
  the server is upgraded.
- **Verify.** The first pass's stats lines report `File.accept: … N
  reprocessed` for the C# files. After it, `ccx refs` on a generic C# type
  lists the uses written with its type arguments.

## v0.1.83

- `ccx refs` finds names used inside Python f-strings and JavaScript/TypeScript template literals, and C/C++ classes and functions symbol extraction missed.
- The first pass re-reads Python, TypeScript/JavaScript and C/C++ files once.
- A language filter takes a language's aliases, and an unknown language name is an error.
- A `--path` or `ccx find-files` pattern with no wildcard selects that directory's subtree.
- A repository's first pass no longer delays the other repositories' refreshes.

Nothing is required. The first indexing pass after the upgrade re-reads
the Python, TypeScript/JavaScript and C/C++ files of every repository once
([below](#symbol-fixes-for-python-typescriptjavascript-and-cc)). Two changes
affect scripts and agents that read `ccx` output: a language filter takes a
language's aliases and refuses a name no language has
([below](#a-language-filter-takes-aliases-an-unknown-name-is-refused)), and a
path with no wildcard selects a directory
([below](#a-path-with-no-wildcard-selects-a-directory)). Upgrade the CLI with
the server, as always.

### Symbol fixes for Python, TypeScript/JavaScript and C/C++

- **What changed.** Three language extractors find symbols they missed:
  - **Python and TypeScript/JavaScript.** A name used inside an f-string's
    `{…}` or an untagged template literal's `${…}` is a reference. Before,
    `ccx refs` answered `No references.` for a name whose only uses sat
    there, which reads as dead code.
  - **C, C++ and Objective-C.** A class whose head puts an attribute before
    a macro (`class [[nodiscard]] EXPORT_MACRO Name { … }`) is indexed with
    its members. A function whose `#if` branches each open their own
    `if (…) {` header for one shared block keeps its definition, and the
    definitions after it no longer get an invented owner.
- **Expected after the upgrade.** The first pass re-reads and re-extracts
  the Python, TypeScript/JavaScript and C/C++/Objective-C files of every
  repository, from the index's own copy of each file (v0.1.74), not from the
  code host, and re-runs the directories holding them. Other files are not
  re-read, and nothing is re-embedded. Each branch or tag holding those
  languages then resolves their symbols once more; `ccx defs` and `ccx refs`
  answer from the current index until its pass completes.
- **Verify.** The first pass's stats lines report `File.accept: … N
  reprocessed` for each repository's files in those languages, while
  `_cached_blob` and `declare_chunk_embedding` report only `unchanged`.
  After it, `ccx refs NAME` lists the f-string uses of a name used inside
  one.

### A language filter takes aliases; an unknown name is refused

- **What changed.** `--lang c++`, `--lang C#`, `-l ts` and `--lang Python`
  select the files of the language they name. Every value resolves through
  the language registry the indexer names files with: a name, an alias or
  an extension, in any letter case. Before, only the stored name (`cpp`,
  `csharp`, `typescript`) matched, and any other spelling matched nothing.
  The rule is the same for `ccx search`, `ccx defs` and both `ccx grep`
  modes, over REST and MCP, and for the tools `ccx ask` uses.
- **Scripts.** A name no language has is now an error that names it
  (`HTTP 400`, a non-zero exit from `ccx`), where before it returned an
  empty page. A query server running without `COCOINDEX_PLUS_LICENSE_KEY`
  only lowercases the names, as before.
- **Verify.** `ccx search parse --lang c++` returns the same files as
  `--lang cpp`, and `ccx search parse --lang nosuchlang` fails naming
  `nosuchlang`.

### A path with no wildcard selects a directory

- **What changed.** `--path src/io` on `ccx search`, `ccx grep` (both
  modes) and `ccx defs`, and `ccx find-files src/io`, select everything
  below `src/io`. The match stops at a `/`, so `src/iox.py` stays out. A
  trailing `/` is dropped, and a file's path still selects that file. Before,
  a pattern with no `*`, `?` or `[` had to equal a whole file path, so a
  directory selected nothing. The same rule applies over MCP and to the
  tools `ccx ask` uses. Patterns with a wildcard match as before.
- **What to do.** Nothing. A script that wrote `'src/io*'` to reach a
  directory also matched sibling directories such as `src/iox/`; `src/io`
  now selects the directory alone.
- **Verify.** `ccx find-files src/io` lists the files below `src/io`.

### A first pass no longer holds back other repositories

- **What changed.** While one repository runs a long first pass (a newly
  added repository, or a pass that re-reads a language), the other
  repositories keep refreshing on their own clocks. The indexer's work
  slots and its files-in-flight places go to the waiting repository that
  holds the fewest. Before, a refresh waited behind the files the first pass
  had already queued: one deployment measured 297 s for a refresh behind a
  large first pass. With the default sizing the wait is now about a second,
  and the first pass takes no longer.
- **What to do.** Nothing; no setting changed.

## v0.1.82

- The server refuses CLIs older than 0.1.70 and names the upgrade.
- Each repository refreshes on its own clock, so a slow one holds back no other.
- A path-filtered search no longer fails after 10 s, `*.ext` filters are index-served, a short page says so.
- CLI failures print on stderr.
- `ccx show` rejects a line past the end and renders a member, not its whole type.
- Fewer large files are skipped as minified.

One thing can be required: **if your values set `indexer.cycleSeconds`,
remove it before you upgrade** — the chart now refuses it
([below](#each-repository-refreshes-on-its-own-clock)). Nothing is
re-indexed; the indexer's first start builds one new index. Upgrade the CLI
with the server, as always. Three changes affect scripts and agents that read
`ccx` output; a fourth indexes large files the old rule skipped, as each one
changes. With the answer cache on, the paraphrase links made before this
release are dropped at the first start ([below](#answer-cache-a-stricter-paraphrase-check));
every stored answer stays. The server now refuses `ccx` CLIs older than 0.1.70
([below](#the-server-refuses-a-cli-it-no-longer-speaks-to)).

### The server refuses a CLI it no longer speaks to

- **What changed.** Each release now names the oldest `ccx` it still speaks
  to — 0.1.70 for this one, the release where grep's paging changed shape —
  and refuses anything older with `HTTP 426`, naming the command that
  installs this release. `/health`, the OAuth metadata and `/openapi.json`
  stay open to it. MCP clients are not affected. A CLI older than the server
  but above the floor keeps working and is told to upgrade, as before; the
  line now names the exact command, pinned to this release, and the agent
  skill tells coding agents to run it with the developer's approval.
- **What to do.** Nothing, unless your developers install `ccx` from a
  private package index: then set `queryServer.cli.installCommand` to the
  command that installs a release there, so every upgrade line names it —
  `{version}` becomes the release:

  ```yaml
  queryServer:
    cli:
      installCommand: "uv tool install --index-url https://pypi.corp.example/simple 'cocoindex-code-plus=={version}'"
  ```

  Keep credentials out of it: `/health` serves it to anyone, and the server
  refuses to start on a URL with one. To move your team faster than the
  release does, set `queryServer.cli.minVersion` to a release no newer than
  this one; it can only raise the floor. Both are optional.
- **Pinned CLIs.** A CI job or script pinned below 0.1.70 fails with
  `HTTP 426` after this upgrade; move the pin to this release.
- **Verify.** `curl <publicUrl>/health` names `min_cli_version` (and your
  `cli_install_command`, when set). Insights' *Queries & agents* view shows
  which CLI versions are behind or refused
  ([insights.md](insights.md#the-web-ui-ccx-ui)).

### Answer cache: a stricter paraphrase check

- **What changed.** The check that decides whether a new question is the
  same as a stored one was too loose: it served the stored answer to
  questions that added a length limit, an output format, a citation rule, a
  narrower scope or a different component — about half of such near misses
  in a replay of 45. It now lists every difference it finds and reuses the
  stored answer only when there is none; a near miss gets its own
  investigation with the near answer as a starting point. The check runs at
  a `low` reasoning effort of its own (`agentQuery.selectorReasoningEffort`
  to change it) and adds about half a second to a new question that has
  similar stored ones.
- **What to do.** Nothing, unless your model rejects function tools at any
  reasoning effort but `none` (the reason `reasoningEffort: none` is set):
  then set `agentQuery.selectorReasoningEffort: none` too, or every
  paraphrase check fails and each new question is stored as its own,
  with a `agentic alignment selector call failed` warning per question.
  `gpt-5.6-terra` accepted the check at `low` on 2026-10-28, so it needs
  nothing. At the first start the query server drops the
  paraphrase links the old check made (the cache's schema marker moves from
  5 to 6) and keeps every stored answer: a question that was linked to
  another is simply judged again the next time it is asked.
- **Verify.** The query server log shows `answer cache schema 'ccx_agentic'
  brought forward in place from contract 5 to 6` once.

### Each repository refreshes on its own clock

- **What changed.** The indexer refreshed every repository in one pass,
  every `indexer.cycleSeconds` while the answer cache or Insights was on. A
  pass ended only when its slowest repository did, so a large repository's
  first index, or a refresh that kept failing, held back every other
  repository's updates and its answer-cache confirmations for as long as it
  ran. Now each repository refreshes `indexer.repoRefreshIntervalSeconds`
  (default 300) after its own previous refresh ends, and confirms its own
  branches and tags for the answer cache as it finishes.
- **What to do.** Remove `indexer.cycleSeconds` from your values if it is
  there, whatever its value: `helm upgrade` fails with `indexer.cycleSeconds
  was removed` until you do, and an indexer started with
  `CCX_INDEXER_CYCLE_SECONDS` exits naming the replacement. To change how
  often each repository refreshes, set `indexer.repoRefreshIntervalSeconds`.
- **The answer cache and Insights no longer change how the indexer runs.**
  A failing repository no longer withholds the other repositories' answer
  cache confirmations; only its own branches and tags that did not finish
  stay unconfirmed.
- **New log lines.** `Cycle finished; attested N ref(s)` is gone. Each
  refresh logs `Repo refresh started: …` and `Repo refresh finished: …;
  attested N ref(s); memory …`, and the indexer logs `Every repo finished its
  first refresh` once after it starts — the moment the whole index is known
  current. A log alert or script that matched `Cycle finished` should match
  `Repo refresh finished` instead.
- **Insights counts each repository's refreshes.** A cycle on the Indexing
  view is now one repository's refresh that did work, so *Cycles* reads
  higher and cycle durations shorter than on the days before the upgrade,
  which counted passes over every repository. The analytics tables grow in
  place at startup (one new table, one new column) and keep every collected
  row.
- **Metrics export.** The run-level series (`cocoindex_run_last_ready_time_seconds`,
  `cocoindex_runs_total` and the dashboard's *Time since last ready*)
  record the indexer's first readiness and then hold. An alert on
  `cocoindex_run_last_ready_time_seconds` would fire on a healthy indexer;
  alert per repository on `process_git_ref` runs instead
  ([deploy.md § Alerting](deploy.md#alerting)).
- **Verify.** After the upgrade the indexer log shows `Repo refresh
  finished` lines for each repository and, once the slowest one is done,
  `Every repo finished its first refresh`.

### Semantic search with a path filter

- **What changed.** The 10 s statement budget of v0.1.77 is gone: a search
  is bounded by the request deadline (`queryServer.requestDeadlineSeconds`)
  only, and `503 statement_budget_exceeded` no longer exists. The budget
  failed correct searches on every retry when a `--path` filter matched few
  chunks far from the query on a large repository: the vector scan then
  visits its whole candidate cap (20 000), seconds of page reads on a
  partition larger than the database's cache.
- **`*.ext` filters are index-served.** A glob with a literal suffix
  (`--path '*.tsx'`, `--path 'src/*/*_test.go'`) is sized off a new
  `reverse(filename)` index, like a glob with a literal prefix is off the
  filename index. When the filter selects at most 2 000 chunks, every
  matching chunk is ranked exactly, in milliseconds, whatever the query;
  a broader filter is applied to the vector scan's candidates as before. A
  glob with a wildcard at both ends (`*config*`) cannot be sized and always
  goes to the vector scan.
- **A short page says so.** When a filtered search returns fewer rows than
  `-k` because the vector scan stopped at its candidate cap, the response
  carries a `warnings` entry starting `short page:` (the CLI prints it as a
  `warning:` line on stderr; MCP returns it in `warnings`) that names the
  fix: a narrower `--path` or a `--lang`. Before, the page was silently
  short.
- **Expected after the upgrade.** The indexer's first start creates
  `chunk_member_repo_filename_suffix` on every repository's partition, a
  btree about two thirds the size of the filename index, built in the time
  one `CREATE INDEX` takes on that many rows; queries keep answering
  meanwhile, indexing waits for it. Until it
  exists, a `*.ext` search is correct but sizes its filter by a sequential
  scan of that repository's `chunk_member` rows.
- **Verify.** `ccx search "texture streaming" --path '*.tsx' --stats` on a
  large repository prints a `sql` figure in the milliseconds, and `\d+
  ccx.chunk_member` on the database (substitute your target schema) lists
  `chunk_member_repo_filename_suffix`.

### CLI failures print on stderr

- **What changed.** A failing `ccx` command prints its error, and the hints
  after it (the `ccx repos` pointer, the version-skew note), on stderr.
  Before, they went to stdout. Exit codes do not change.
- **Results stay on stdout.** Rows a command printed before a failure stay
  there: `ccx repos` keeps the pages it read, then prints the failure and
  its resume command on stderr.
- **What to do.** A script that reads a `ccx` error message from stdout
  reads stderr instead.

### `ccx show` targets

- **A line past the end of the file is an error.** `ccx show
  src/app.py:500` on a 320-line file exits 1 with `src/app.py: line 500 is
  past the end of the file (320 lines)`. A line window that starts past the
  end is the same error. REST answers 400, and the MCP `show_code` tool
  answers a tool error. Before, the command showed the file's outline, or
  an empty window, with exit 0.
- **A line on a member renders that member.** A line on a field, a
  constant, a property, a type alias, an expression-bodied method, or a C#
  event, indexer, operator or delegate renders that member under its type.
  Before, it rendered the whole type.
- **Kotlin outlines fold.** A Kotlin outline now collapses its classes and
  functions, and a line in a Kotlin function renders that function.

### Fewer large files are skipped as minified

- **What changed.** A file over 1 MiB was skipped as minified when its
  lines averaged over 110 bytes, or one of them passed 10 000 bytes,
  whatever its type. That left out text listings (one API signature per
  line, as in Roslyn's `PublicAPI.Shipped.txt`), test tables, and
  hand-written code with long lines. Now a file over 1 MiB is minified only
  when the indexer recognizes its type and it holds under one line per KiB,
  a mean line over 1 KiB: the shape of a bundle such as `jquery.min.js`. A
  file whose type the indexer does not recognize is never judged minified;
  it keeps its text for `read-file`, `show` and `grep --text`, as every
  large file of that kind does
  ([deploy.md § File size limits](deploy.md#file-size-limits)).
- **Expected after the upgrade.** Nothing is re-indexed, and no file the
  old rule indexed is skipped now. A file the old rule skipped is indexed
  when its content next changes; until then, `ccx read-file` on it still
  answers that it looks minified.
- **Verify.** After such a file changes, `ccx find-files --not-indexed` no
  longer lists it, and `ccx read-file` prints it.

## v0.1.81

- Embedding savings count whole trees, priced in measured tokens.
- The first indexing pass re-walks every repository once from the index's own copy.

Nothing is required. Read on to know what the first indexing pass does and
why the Insights embedding figures change.

### Embedding savings count whole trees

- **What changed.** *Saved by embedding reuse* now counts, for every
  change, the whole tree of each branch or tag that changed, less what the
  pass embedded — what re-indexing on every change would have cost. Before,
  it counted only the unchanged parts of the files that changed, which
  undercounted it many times over on a repository with many files.
- **Priced in measured tokens.** Embedding cost and saving are now the tokens
  the indexer counts (`cl100k_base`, which OpenAI's `text-embedding-3` models
  bill in), not chunks times an assumed 260 tokens per chunk.
- **Expected after the upgrade.** Insights shows a larger embedding saving
  and an embedding cost close to your provider's bill; the Indexing view
  shows *Tokens embedded* and *Tokens reused*. Days recorded before the
  upgrade are estimated from each repository's size at the time and
  labelled: the window note names them, and their bars are dashed and
  lighter ([insights.md](insights.md)).
- **The analytics tables grow in place.** Both writers add their new columns
  at startup and keep every collected row. The query server then rebuilds
  the days within the raw-event horizon once, newest first, one day every
  30 seconds; a day shows as partial until it is rebuilt (about 45 minutes
  for the oldest of 90 days).
- **Optional.** Set `usageAnalytics.rates.embedding_per_mtok` to your
  embedding model's price per million tokens; the illustrative default is
  0.13.

### The first pass after the upgrade re-walks every repository once

- **What changed.** The walk now records each folder's embedding tokens, so
  a folder no pass needs to read again still reports its whole cost.
- **Expected after the upgrade.** Recording them changes the walk's memo
  identity once, so the first pass re-walks every repository. It reads every
  file from the index's own copy (v0.1.74), not from the code host, re-embeds
  nothing and re-resolves no symbol: it is bound by parsing, and queries keep
  answering from the current index meanwhile. That pass adds no saving,
  since it moves no branch.
- **Verify.** The first pass's stats lines report `File.accept: … N
  reprocessed` for every repository, while `_cached_blob`, `_cached_tree` and
  `declare_chunk_embedding` report only `unchanged`. After it, `ccx usage
  indexing` prints *Tokens embedded* and *Tokens reused*.

## v0.1.77

- Semantic search answers in milliseconds of database time.
- Search pages may change slightly.
- Three new chart values.

Nothing is required. Read on if you tune the bundled Postgres, run an
external database, or compare search results across releases.

**What changed.** The semantic-search statement now fences its vector scan so
PostgreSQL can only answer it from the HNSW index, runs with PostgreSQL's JIT
off, and fails after 10 s (`503 statement_budget_exceeded`) instead of
spending the whole request deadline on a wrong plan. The query vector of a
repeated query is reused for 10 minutes, and the server no longer holds a
database connection during the embedding call. `ccx search --stats` prints
where a search's time went.

**Search pages may change slightly.** The HNSW scan now considers 100
candidates instead of pgvector's 40 (`hnsw.ef_search`). The page is closer
to the exact nearest neighbours: on the reference index the first ten were
90 % of the exact first ten before and all of it after. A deployment whose
database had been taking the slow plan was returning the exact page already
and sees no change in content, only in time.

**Three new chart values**, all with defaults that need no action:

- `database.bundled.jit` (default `false`): the bundled Postgres runs with
  `jit=off`. On an external database set `jit=off` on the instance; the
  server pins it per search statement regardless.
- `database.bundled.maxConnections` (default `200`, PostgreSQL's own default
  was 100): the indexer holds up to ~70 slots and each query-server replica up
  to `queryServer.dbPoolMaxSize`. On an external database check
  `max_connections` covers indexer + replicas × pool.
- `queryServer.dbPoolMaxSize` (default `32`): the query server's pool size,
  up from asyncpg's 10.

**Verify.** `ccx search deadline --stats` prints a `sql` figure in the single
milliseconds warm and `embed … (hit)` on an immediate repeat; the bundled
Postgres pod's args show `jit=off` and `max_connections=200`.

## v0.1.76

- Source files up to 4 MiB are indexed, every skipped file says why.
- `ccx show PATH` without a flag never reads the index.

Nothing is required: upgrade normally, and upgrade the `ccx` CLI with it.
Read on to know what the first indexing pass after the upgrade does and
which files it adds, to keep the old 1 MiB behaviour, or if a script or an
agent prompt of yours relies on `ccx show PATH` rendering a file that is not
in the working tree.

### Files over 1 MiB are indexed

- **What changed.** The largest file the indexer stores was 1 MiB of decoded
  text, which is also the largest window `ccx read-file` returns; the two
  were one setting, and a repository's biggest hand-written source files
  (1.2 MB, 30 000 lines) were missing from `defs`, `refs`, `grep` and
  `search`. The default `max_file_size` is now **4 MiB** and the ceiling
  **8 MiB** (`read-file` reads a large file in windows, as before). A file
  over 1 MiB is indexed only when it looks hand-written: the indexer skips
  files the repository's `.gitattributes` marks `linguist-generated` or
  `linguist-vendored`, files under vendored directories, lockfiles,
  generated-file names, files with a generated-code header in their first
  2 KiB, and minified files, and it does not embed a large file whose type it
  does not recognize ([deploy.md § File size limits](deploy.md#file-size-limits)).
- **Every skipped file says why.** `ccx read-file` on a file the indexer
  skipped answers the reason (over the limit, generated, vendored, binary,
  Git LFS pointer) instead of a generic sentence; `ccx find-files
  --not-indexed` lists a ref's skipped files with reasons; an empty `grep`,
  `defs`, `refs` or `search` over a ref with skipped files prints one
  warning saying how many, so an agent never reads an empty answer as proof
  of absence. The indexer's walk log line carries the same counts.
- **Expected after the upgrade.** The first pass re-walks every repository
  once, from the index's own copy of each file: every file is parsed again,
  symbols are re-extracted and reused where unchanged, and the files the new
  limit admits are fetched from the code host, embedded and indexed. Expect
  that pass to take about as long as the pass after v0.1.74 did, plus the
  new files' embeddings. Memory: the files in progress now hold at most
  `indexer.maxBytesInFlight` of source together (64 MiB) and large files are
  parsed in a narrower lane, so the indexer's peak rises by at most about
  650 MiB on a repository with several files near 4 MiB
  ([deploy.md § Indexer memory sizing](deploy.md#indexer-memory-sizing)).
- **To keep the old behaviour**, set `indexer.largeFiles: none` (or
  `large_files: none` per repo): files over 1 MiB stay out of the index, and
  the pass still records why. `indexer.maxFileSizeBytes: 1048576` has the
  same effect by size.
- **Verify.** After the first pass, `ccx find-files --not-indexed` in an
  indexed checkout lists the files the index skipped with their reasons;
  `ccx read-file <path>` on a file between 1 and 4 MiB prints it; the indexer log
  shows `walk: … finished …; N files not indexed (…); M large files indexed
  (…)` once per repository.

### `ccx show PATH` without a flag never reads the index

- **What changed.** `ccx show PATH[:LINE]` with no `--git-ref` or `--repo`
  reads your working tree only. Before, a path not on disk, or a file over
  the 8 MiB request bound, fell back to the indexed copy with a stderr note;
  on a branch that rendered the default branch's copy of a file the branch
  had deleted or renamed. Now the command exits 1 with one line naming the
  flag to pass — inside an indexed checkout, `--git-ref <ref>` with the ref
  and commit it would read. `--git-ref` and `--repo` read the index as
  before, and `ccx show -s NAME` still renders an indexed definition, with a
  note, when the working tree lacks its file.
- **What to do.** Where a script shows a file it does not have on disk, add
  `--git-ref <ref>` (or `--repo <owner>/<repo>`); the error line prints the
  exact flag.
- **Verify.** `ccx show no/such/file.py` in an indexed checkout exits 1 and
  prints `pass --git-ref <ref> to read the indexed copy`; with `--git-ref`
  the same path reads the index, or says the ref lacks it.

## v0.1.74

- The Claude Code plugin installs as `ccx@ccx`.
- The internal state database works behind a connection pooler.
- One full indexing pass, then language-pack updates re-read one language.

Nothing is required for most deployments. Read on if your rollout doc or
your managed Claude Code settings install the `ccx` plugin, if the
indexer reaches its internal state database through a connection pooler,
or to know what the first indexing pass after this upgrade does; the walk's
read cache and the per-language resolver version, also below, need nothing
from you.

### The first pass after the upgrade re-reads every repository once

- **What changed.** The indexer now remembers, per file, which language's
  symbol extractor produced its entry. From this release on, an engine
  release that changes one language's extractor re-reads only that
  language's files and the directories holding them; every other file and
  subtree is reused. The v0.1.73 pass that re-read every repository for a
  Rust change was the last of its kind.
- **Expected after the upgrade.** Recording that dependency changes the
  indexer's memo identity for the tree walk once, so the first pass re-reads
  every file of every repository from the code host and re-extracts
  symbols. Nothing is re-embedded, no symbol is re-resolved, and queries keep
  answering from the current index until each repository's pass completes.
  Expect the pass to take about as long as the initial pass did, less
  whatever the walk's read cache (also new in this release) already holds.
- **Verify.** The indexer log of the first pass reports `File.accept: … N
  reprocessed` for every repository and `declare_chunk_embedding: … unchanged`;
  the next pass reports `Dir.accept: 1 unchanged` per repository and visits
  no file.

### A re-walk reads files from the index, not from the code host

Nothing to do. Read on if an upgrade or a setting change has ever cost you a
first pass as long as the initial index.

- **What changed.** The indexer keeps a copy of every indexed file's bytes,
  and of every directory listing, beside the index (in its internal schema),
  keyed by the file's content hash and kept exactly as long as some indexed
  branch or tag holds the file. A pass that has to visit every file again — a
  changed `max_file_size`, the symbol index turned on or off, an upgrade
  that changes a language pack or which files are skipped
  ([What a settings change redoes](deploy.md#what-a-settings-change-redoes))
  — now reads those files from the database instead of the code host, so
  such a pass is bound by parsing, not by the code host's rate limit.
  Nothing changes for an ordinary pass: a file the indexer has not seen is
  read from the code host as before, and nothing is re-embedded in either
  case.
- **Expected after the upgrade.** The copies are made as files are read, so
  the first pass after this upgrade (which re-reads every repository for the
  reason above) still reads every file from the code host, as before, and
  stores the copies. Every re-walk after it, whatever its cause, reads from
  the database.
- **Storage.** About the size of the index's file contents again (the
  `file_body` table), a few percent of the whole index, in the indexer's
  internal schema. `ccx usage` and the Insights *Indexing* view count it in
  the index footprint.
- **Verify.** On a re-walk, the indexer's per-repository stats lines show
  `_cached_blob: N total | N unchanged` and `_cached_tree: … unchanged`, and
  `walk: <owner>/<repo> <ref> at <commit> finished in …s` lines report seconds,
  not minutes, per branch.

### A resolver change confined to one language re-resolves that language only

Nothing to do.

- **What changed.** The symbol resolver's version is kept per language. From
  now on an engine release that changes resolution for one language makes
  the first pass re-resolve that language's files only; refs without such
  files read their symbol tree and reuse everything. Upgrade notes say which
  languages a pass re-resolves. A change for every language still
  re-resolves every module, as before.
- **Expected after the upgrade.** Each ref's symbol step reads its tree once
  and reuses every module (the indexer logs `reused all N modules`). Nothing
  is re-resolved, nothing is re-read from the code host and nothing is
  re-embedded.

### The plugin installs as `ccx@ccx`

- **What changed.** The plugin marketplace in
  `cocoindex-io/cocoindex-code-plus-pub` is named `ccx`. It was `cocoindex`,
  which the CocoIndex library's own marketplace also uses, and Claude Code
  refuses a second marketplace of the same name. The rename is live in the
  repository from 2026-10-23, ahead of this release; the add command is
  unchanged.
- **What to change.** A rollout doc that says
  `/plugin install ccx@cocoindex` fails at that step for a new user: change
  it to `/plugin install ccx@ccx`. Managed settings that declare the
  marketplace under `extraKnownMarketplaces` as `cocoindex`, or enable
  `ccx@cocoindex` under `enabledPlugins`, change the key to `ccx` and the id
  to `ccx@ccx`.
- **Developers who installed `ccx@cocoindex`** keep receiving updates under
  the old name. From this release on, the plugin's hook tells each of them
  once a day, as a warning in the session, to move with three commands —
  [cli.md → For agents & automation](cli.md#for-agents--automation), under
  "Installed as `ccx@cocoindex`?".
- **Verify.** In Claude Code, `/plugin` → **Installed** lists `ccx@ccx`.

### The internal state database behind a connection pooler

This applies if the indexer reaches its internal state database
(`CCX_INTERNAL_DB_URL`) through a connection pooler: PgBouncer, a
provider's pooled connection string, or Cloud SQL Managed Connection
Pooling. A direct connection is not affected, and neither is the Cloud SQL
Auth Proxy on an instance without Managed Connection Pooling.

- **What changed.** The engine keeps the indexer's internal state in
  `CCX_INTERNAL_DB_SCHEMA` (default `ccx_internal`). It used to select that
  schema with a connection startup parameter (`search_path`), which a
  default PgBouncer refuses: the indexer failed at startup with
  `unsupported startup parameter in options: search_path`. From
  cocoindex-plus 1.0.62 the engine writes the schema into every table name
  and sends no startup parameter, so the internal database works behind a
  pooler, in session or transaction pooling.
- **Before you upgrade, if a pooler was already in front of the internal
  database.** A PgBouncer with `ignore_startup_parameters = options`, or
  with `track_extra_parameters = search_path` against Postgres 17 or
  earlier, accepted the parameter and dropped it, so the internal state went
  to the `public` schema instead. Check where it is:

  ```sql
  SELECT schemaname FROM pg_tables WHERE tablename = 'cocoindex_meta';
  ```

  `ccx_internal` (or your `CCX_INTERNAL_DB_SCHEMA`) needs nothing. `public`
  means the state must move before the new release starts. Otherwise the
  indexer starts over in the empty schema: its first pass is a
  bootstrap-scale run, embeddings included, and the old state stays unused.
  Stop the indexer, move the tables, then upgrade. Don't start the old
  release in between: it would find nothing in `public` and start over
  there.

  ```bash
  kubectl -n ccx scale deploy/ccx-cocoindex-code-plus-indexer --replicas=0
  ```

  Then, as the indexer's role (it owns the tables; adjust `ccx_internal` if
  you overrode `CCX_INTERNAL_DB_SCHEMA`), move the tables `cocoindex_meta`
  lists, then `cocoindex_meta` itself. Other tables in `public` stay:

  ```sql
  BEGIN;
  DO $$ DECLARE t text; BEGIN
    FOR t IN SELECT c.tablename FROM pg_tables c
             JOIN public.cocoindex_meta m ON m.key LIKE 'app:%'
              AND starts_with(c.tablename, 'app_' || (m.value->>'table_prefix') || '__')
             WHERE c.schemaname = 'public' LOOP
      EXECUTE format('ALTER TABLE public.%I SET SCHEMA ccx_internal', t);
    END LOOP;
  END $$;
  ALTER TABLE public.cocoindex_meta SET SCHEMA ccx_internal;
  COMMIT;
  ```

  Run the upgrade command, then start the indexer again (a no-op if the
  upgrade already did):

  ```bash
  kubectl -n ccx scale deploy/ccx-cocoindex-code-plus-indexer --replicas=1
  ```

- **Cloud SQL Managed Connection Pooling.** In its default transaction mode,
  set the pooler's `max_prepared_statements` flag above 0, or switch the
  pool to session mode. The engine uses prepared statements, and the default
  of 0 makes them fail under load (`prepared statement "s10" does not
  exist`). PgBouncer has them on by default since 1.24.
- **Verify.** The query above returns your `CCX_INTERNAL_DB_SCHEMA`, and the
  first indexer pass after the upgrade takes about as long as a normal pass,
  not as long as the initial one.

## v0.1.73

- `ccx grep --text -U`: a match may span lines.
- `text_grep` matches carry `end_line`.

Nothing is required: upgrade normally, and upgrade the `ccx` CLI with it.
Read on if a script or an MCP client of yours reads `text_grep` matches.

- **What changed.** `ccx grep --text -U` / `--multiline` is ripgrep's `-U`:
  the pattern may match across lines (`^` / `$` still mean line bounds and
  `.` still stops at a newline, while `\s`, `[^;]` and `\n` cross one) so
  `\)\s*\{` finds a brace on the next line. The REST body and the MCP tool
  `text_grep` take `multiline` (default `false`, the behaviour so far), and
  every match now carries `end_line` beside `line`: equal to `line` without
  `multiline`; with it, the match covers `line`..`end_line` and `text` is
  those lines joined by newlines. The CLI prints each covered line with its
  own number.
- **Verify.** `ccx grep --text -U '\)\s*\{' -l c++ -k 3` on a repository in
  the brace-on-its-own-line style prints two-line matches; the same command
  without `-U` prints only same-line braces.
- **Expected after the upgrade.** Two one-time costs on the first pass.
  Every repository is walked again (every file re-read from the code host,
  nothing re-embedded) because Rust symbol extraction changed (`#[path =
  "x.rs"] mod foo;` now names the file the attribute gives); on a large
  installation that walk is hours. And every ref's symbol step resolves every
  module again, because the resolver's behavior changed for Rust: an
  `impl Foo` written apart from `struct Foo` now reaches `Foo`'s members, and
  `super::` inside a `#[path]` file climbs to the declaring module. That step
  takes about as long as it did on the initial pass. `ccx defs` / `ccx refs`
  on Rust code answer from the old resolution until the pass ends.
- **Rust fixes in the engine.** A structural `ccx grep` pattern like
  `SessionView { \* }` matches struct expressions and patterns, and no longer
  matches an impl or struct declaration or a function's return type. In
  `ccx show`, a position inside a value or a body block opens the nearest
  enclosing declaration.
- **The license check reuses its cached answer for a day.** A standard
  license is still validated against `api.keygen.sh` at a container's first
  start, but a process that restarts within 24 hours on a host that keeps its
  disk no longer sends a request. Nothing changes for a cluster whose
  containers start empty. `COCOINDEX_PLUS_LICENSE_REVALIDATE_AFTER` (seconds;
  `0` restores a request at every start) tunes it — [License key](deploy.md#license-key).
- **Structural `ccx grep` is faster, and its parallelism follows the query
  server's CPUs.** The server parses candidate files on one thread per CPU
  the container may use (its cgroup limit, else the node's count; before, a
  flat eight), and reads the next batch of files while the current one is
  being parsed. A pattern whose only literal is a keyword (`catch (\_ \_) { }`,
  `for (int \_ = 0; \_ < \_; \_++) { delete \_; }`) no longer parses every
  file of the language: a file without the keyword is skipped before the
  parse. **What to check:** a `queryServer.resources.limits.cpu` of `1`
  now means one parse thread; give the query server the CPUs you want a
  large grep to use (4 to 8 on a monorepo). `CCX_GREP_PARSE_THREADS` through
  `queryServer.extraEnv` caps the threads below the limit when the server
  shares its CPUs — [Query server CPU](deploy.md#query-server-cpu).

## v0.1.71

- text_grep: the index lookup is bounded, so a case-insensitive pattern of common words can no longer spend the whole deadline before the scan.

Nothing is required: upgrade normally. Read on if `ccx grep --text` on a
large repository answered `503 Request deadline exceeded` or a warning
ending in `after 0 files` whose cursor made no progress.

- **What changed.** The lookup that asks the text search index which files
  hold the pattern's literals now runs under a budget (a fifth of the time
  left, at most 10 s). When every literal is in most files, the lookup gives
  up and the scan takes over with the rest of the deadline, returns its
  matches so far and a cursor that makes progress. A warning names the
  abandoned lookup. A scan that could scan nothing in the time left now says
  that a retry with its cursor repeats the same work, and names the levers
  (`--path`, a rarer literal, `-s`) instead of advising a retry.
- **The scan itself is several times faster.** Each file is searched once as
  a whole before its lines are visited, so files without a match (nearly all
  of them, for most patterns) cost one search instead of one per line. A
  full scan of a large repository that took a minute takes seconds; the
  deadline stop and the cursor still cover what does not fit.
- **The pattern is read in ripgrep's dialect.** `ccx grep --text` now matches
  with the same regex engine `rg` uses: everything `rg` accepts works as
  there, and the engine never backtracks catastrophically. POSIX classes
  (`[[:alpha:]]`), `\z` and Unicode classes (`\p{Greek}`) work now; `\Z`
  does not (write `\z`). A pattern with a lookaround or a backreference still
  works, matched by the previous engine with a warning that it is slower.
- **Verify.** `ccx grep --text 'return.*null.*delete.*cast.*assert' --path '*' -k 5`
  on a large repository returns inside the deadline with a cursor, and the
  same command with that `--cursor` scans further.

## v0.1.70

- Grep pages by cursor in a shuffled scan order.
- A scan the deadline would end returns its matches so far.
- `ccx repos` batches GitHub permission checks.

Nothing is required in the deployment: upgrade normally, and upgrade the
`ccx` CLI with it. Read on if a script or an MCP client of yours pages
`ccx grep`, `code_grep` or `text_grep` results, or if `ccx repos` and the
Insights views are slow under `authz.mode: codeHostMirrored` on GitHub.

### What changed

- **Paging is by cursor.** `--offset` is gone from `ccx grep` (both modes);
  the CLI prints `… continue with --cursor <c>` on stderr when a scan stopped
  short, and the same command with that `--cursor` resumes it. The REST
  bodies and MCP tools `code_grep` / `text_grep` take `cursor` instead of
  `offset` and answer `next_cursor` (`null` once the ref is scanned). A
  request body still carrying `offset` is refused with `400`, not ignored.
- **Matches come in a fixed shuffled order** (files by a hash of the path,
  lines in file order), not by path. A page is a sample of the ref; sort the
  output yourself when you want path order.
- **A grep that cannot finish inside the server's deadline answers with its
  matches so far**, a `next_cursor` and a `warnings` entry naming the levers
  (a `--path` glob, a rarer literal, `-s`), instead of a `503`. `text_grep`
  responses gain `warnings` (`code_grep` already had it).
- **`-i` / `-s`** are new short forms of `--case insensitive` / `sensitive`
  on `ccx grep --text`.
- **Inside `ccx ask`, one grep tool call scans for at most 30 s**
  (`agentQuery.grepCallBudgetSeconds`; see [deploy.md](deploy.md#agentic-query))
  and then returns its matches so far with a cursor; the agent continues or
  narrows. Before, such a call could run until the whole query's deadline.
- **`ccx repos` under `codeHostMirrored` on GitHub settles most permission
  checks in its batched lookup, and the lookups run in parallel.** When the
  authz App's installation grants **Organization → Members: Read-only**,
  one GraphQL request per 32 repositories answers the caller's permission
  on each, up to 8 requests in flight per installation with every installation
  at once, so a cold walk takes a few round trips instead of one per
  repository or one per batch; public repositories cost nothing either way.
  Without the grant the walk still batches the repository facts (one
  permission call per private repository remains) and the query server logs
  one warning per installation naming the grant.
  [deploy.md § App permissions](deploy.md#app-permissions) has the details;
  the Insights views that list repositories share the walk and speed up with
  it.
- **`authz.listReposCheckConcurrency` now bounds per-repo calls, not
  checks.** A walk dispatches a whole page of checks at once; the value
  (default 10) is how many per-repo provider calls (refusals, and private
  repositories under an installation without the grant) run at a time.
  Batched lookups are outside it. A value you raised to speed up the walk
  can go back to the default.
- **Every audit line carries `provider_calls`, `provider_ms` and
  `provider_busy_ms`**: how many code-host calls the request made, their
  summed duration, and the wall time at least one was in flight. A slow
  request shows at a glance whether it waited on the code host, and whether
  in series or in parallel ([security.md](security.md#logging--audit)).

### What to do

- Scripts that page `ccx grep` with `--offset`: read the cursor from the
  stderr note (or `next_cursor` from the API) and pass it back.
- Agents using the MCP tools pick the change up from the tool descriptions;
  the published skill is updated with this release.
- Optional, GitHub `codeHostMirrored` deployments: grant the authz App
  **Organization → Members: Read-only** on each approved org (org-level SAML
  mapping already requires it) and approve the updated permission on the
  installation. No restart is needed: the next token mint sees the grant.

### Verify

`ccx grep --text 'return' -k 5 --path '*'` on a large repository returns in
about a second with a `… more matches; continue with --cursor …` line.

## v0.1.60

- Objective-C symbols.
- The indexer no longer reuses config-walk cache entries from before v0.1.54.

Nothing is required: upgrade normally, and upgrade the `ccx` CLI with it
(an older one looks up an Objective-C method's name as a qualified name and
finds nothing). The first indexer pass after the upgrade walks every
repository again and resolves every symbol again. Read on if your indexer
crash-loops on v0.1.59 with `KeyError: 'fields'`, or if your deployment was
first installed before v0.1.54.

### Objective-C symbols

- **`ccx defs` / `ccx refs` and the MCP `find_definitions` /
  `find_references` tools cover Objective-C**: `.m` files, and `.h` headers
  written in Objective-C. Objective-C++ (`.mm`) is not covered yet.
- **Names share C/C++'s `cpp:` tag**, since Objective-C code calls the C
  functions its headers declare. A class's `@interface`, `@implementation`
  and categories are one class.
- **A method is named by its full selector**, and that is the name to look
  up: `ccx defs formatCents:withSymbol:` finds
  `cpp:Wallet.formatCents:withSymbol:`. `formatCents` alone finds nothing.
- **C/C++ lookups are more accurate.** A class forward-declared in several
  headers answers once, and a method a class inherits resolves to the
  base's out-of-line definition, not only to its declaration in the header.

### The config read on deployments installed before v0.1.54

On a deployment installed before v0.1.54 whose config files had not changed
since, v0.1.59 could crash the indexer at every start:

```
  File ".../cocoindex_code_plus/indexer/config.py", in parse_repo_configs
    cfg = entry["fields"]
KeyError: 'fields'
```

preceded by `Dir.accept: 1 total | 1 unchanged`. The indexer caches the
result of reading the config repository, so an unchanged config costs no
code-host API calls per refresh. v0.1.59 changed what that read produces,
and a cache entry stored by a release older than v0.1.54 was reused as if it
were current. v0.1.60 caches only each config file's text, keyed by its git
blob, and parses every file afresh on each refresh, so a cached entry can
never disagree with the running release again.

### The first pass after the upgrade

- **It walks every repository again.** It reads every file from the code
  host and parses it again, symbol extraction included, so Objective-C files
  gain their symbols. The pass takes longer than a usual one and uses more
  code-host API quota
  ([What a settings change redoes](deploy.md#what-a-settings-change-redoes)).
  Nothing is re-embedded.
- **Every ref's symbol step resolves every module again**, because the
  resolver's behavior changed; that step takes about as long as it did on
  the initial pass.
- **It re-reads the config files once** (a handful of API calls) and
  discards the old config cache entries.

### Upgrade

1. Upgrade the release with the command above, `--version 0.1.60`, and the
   `ccx` CLI with it. No database or values change.
2. If the indexer is crash-looping on v0.1.59 and you cannot upgrade yet,
   change the content of every file in the config directory (a comment line
   is enough): the indexer starts on the next refresh.

### Verify

The indexer's first startup logs the config read with `Dir.accept: …
reprocessed` instead of `unchanged`, and the pass proceeds. `ccx status`
reports the server healthy as before.

In a repository with Objective-C code, `ccx defs <ClassName>` returns a
`cpp:` qualified name with an `.m` or `.h` path once that repository's pass
completes; each ref's symbol step logs `resolving N of N modules` on that
pass.

## v0.1.59

- Config files reject unknown fields.
- Groups share fields across entries.
- Per-key agentic concurrency.
- Plain-text grep.
- Java, Go and Kotlin symbols.

Nothing is required for a config repo whose entries carry only documented
fields: upgrade normally, and upgrade the `ccx` CLI with it. The first
indexer pass after the upgrade walks every repository again and resolves
every symbol again. Read on if a config file might carry a field the indexer
does not define, because that file now fails; if an API key runs many
agentic queries at once; or if Insights' agentic query counts for recent
days change after the upgrade. Optional: give the database the `pg_trgm`
extension and `ccx grep --text` gets an index.

### What changed

- **`ccx grep --text` searches the text of every file.** A regular
  expression, or a plain word, matched line by line against every file in
  the ref (comments, docs, config and languages the structural grep cannot
  parse included) with no `-l` to pass; smart case by default, `-w` for
  whole words, one `path:line:text` line per match. The MCP server offers it
  as `text_grep`, and `ccx ask` uses the same tool
  ([cli.md → usage examples](cli.md#use)).
- **A trigram index speeds up `ccx grep --text`** when the database has the
  `pg_trgm` extension: the indexer builds it over every indexed file's text
  at the end of its next pass, and a pattern with a distinctive literal then
  reads only the files holding it instead of scanning the ref. The bundled
  Postgres gets the extension on a fresh volume; an external database or an
  existing bundled volume gets it with one statement, after which the
  indexer needs a restart —
  [deploy.md → Text search index](deploy.md#text-search-index). Without the
  extension nothing changes except a startup log line naming the statement.
- **Java, Go and Kotlin symbols.** `ccx defs` / `ccx refs` and the MCP
  `find_definitions` / `find_references` tools cover `.java`, `.go` (with
  `go.mod`) and `.kt` files. Their qualified names open with `java:`, `go:`
  and `kotlin:`; a Go name carries its package directory
  (`go:internal/store:Store.Fetch`).
- **C# lookups are more accurate.** A name declared in an enclosing
  namespace now wins over one a `using` directive brings in at the same
  level, and `this.member` resolves to the enclosing type's member.

- **An unknown field in a config entry is an error.** A config file with a
  field the indexer does not know (a typo such as `excluded_pattern`, or a
  field of your own) now fails the config refresh for that config repo,
  naming the file and the entry, where it used to be ignored. Indexing of
  already configured repos continues; adding, removing and changing repos
  pauses until the field is removed. Before upgrading, check each config
  file against the field table in
  [deploy.md → Index config repo](deploy.md#index-config-repo).
- **An invalid `included_patterns` / `excluded_patterns` value is an error
  at the config file.** Each must be a list of glob strings, and a glob that
  does not compile now fails the config refresh naming the repo, instead of
  failing that repo's own refresh mid-index.
- **Groups.** An entry with a `repos` key is a group whose other fields are
  inherited by the entries under it; `excluded_patterns` accumulate, every
  other field is overridden by the nearer value. A fleet-wide exclude list
  is written once per file —
  [deploy.md → Groups](deploy.md#groups-write-shared-fields-once).
- **The per-caller concurrency cap is a setting.**
  `agentQuery.maxConcurrentRequestsPerPrincipal` (default 2, as before) is
  how many agentic queries one caller may run at once on one pod, and an
  `auth.apiKeys` record can set its own —
  [deploy.md → Concurrency](deploy.md#concurrency). Neither may exceed
  `agentQuery.maxConcurrentRequests`; the query server refuses to start
  otherwise.
- **A busy refusal states its wait.** The `HTTP 503` `agent_query_busy`
  response carries `Retry-After` (`agentQuery.busyRetryAfterSeconds`,
  default 10), and the MCP tool error carries `retry_after_seconds`.
  `ccx ask` prints it.
- **A busy refusal no longer spends a rate-limit token.**
  `rateLimit.agentQuery` now counts only the queries the concurrency caps
  admit. A caller that starts more queries at once than its cap gets
  `agent_query_busy` for the excess, where it used to get `HTTP 429` once
  its burst ran out, and retrying on the stated wait costs it nothing.
- **Insights counts the agentic queries that ran.** A request refused at
  admission, busy or rate-limited, still counts as a request and an error,
  and no longer as an agentic query. After the upgrade, the days still
  within `usageAnalytics.retention.rawDays` (default 90) are recomputed in
  the background, one day about every 30 seconds; those days show as
  partial until rebuilt, and period comparisons stay hidden meanwhile.
  Their agentic query counts drop by the busy refusals they included;
  older days keep their counts.

### The first pass after the upgrade

- **It walks every repository again.** It reads every file from the code
  host and parses it again, symbol extraction included, so Java, Go and
  Kotlin files gain their symbols. The pass takes longer than a usual one
  and uses more code-host API quota
  ([What a settings change redoes](deploy.md#what-a-settings-change-redoes)).
  Nothing is re-embedded.
- **Every ref's symbol step resolves every module again**, because the
  resolver's behavior changed for every language; that step takes about as
  long as it did on the initial pass.
- **With `pg_trgm` installed, the pass ends by building the text search
  index**: about 100 seconds per gigabyte of indexed text, and about 8% of
  that text's size in disk.

### During the rollout

Old and new pods each apply their own rules, so a refusal on an old pod
still spends a rate-limit token until the rollout completes. Set a key's
own cap in a later `helm upgrade`, after this one completes: a query-server
pod of the previous release that restarts mid-rollout would refuse an auth
configuration carrying it.

### Rolling back

A query server rolled back to v0.1.58 refuses to start while any
`auth.apiKeys` record carries an `agentQuery` block; remove those blocks
first. Insights then recomputes the recent days again under the previous
counting.

### Verify

After the upgrade, the indexer's next config refresh logs no
`config refresh cycle failed` line; one that does names the file and the
field to fix.

Start three `ccx ask` questions at once under one caller with the default
cap: two answer, and the third fails at once with
`[agent_query_busy] … (retry in 10s)`.

`ccx grep --text 'TODO' --path 'docs/*'` prints matching lines from
Markdown files. With `pg_trgm` installed, the indexer's startup log has no
`pg_trgm extension not installed` line, and after its pass the database has
an index named `file_body_body_trgm` in the index schema (`ccx` by default).
In a repository with Java, Go or Kotlin code, `ccx defs
<ClassName>` returns a `java:` / `go:` / `kotlin:` qualified name once that
repository's pass completes; each ref's symbol step logs `resolving N of N
modules` on that pass.


## v0.1.58

- Follow-up questions continue a stored answer.

Nothing is required: upgrade normally, and upgrade the `ccx` CLI with it.
The answer cache and usage analytics both upgrade in place on the first
start, with everything stored kept. Read on if a client of the agentic query
REST API sends fields the server does not define, or if you run several
query-server replicas and want to know what a follow-up does mid-rollout.

### What changed

- **A stored answer can be continued.** An answer the cache stored now
  carries an `answer_id`, which `ccx ask` prints on stderr as the follow-up
  command, `follow-up: ccx ask --parent <answer-id> "<question>"`. `ccx ask --parent <answer-id> "<follow-up>"` and the `parent`
  parameter of the `ask_codebase` MCP tool answer a follow-up with the
  earlier investigation's evidence in context; a forced answer names its
  continuation, and an answer may be a clarifying question to reply to the
  same way — [cli.md → Follow-ups](cli.md#follow-ups---parent).
- **The answer cache keeps what the agent observed.** Each stored
  investigation step now also stores what its tool call returned, when that
  is 32 KiB or smaller, so a follow-up loads the transcript instead of
  re-running it; a larger result, or any result after the code changed, is
  re-run to verify. The cache's schema contract is now `5`: the new columns
  and tables are added at the first start, and stored answers stay. An
  answer made before the upgrade is still served from the cache, but it has
  no answer id and cannot be continued; the first answer made after the
  upgrade can.
- **Usage analytics count follow-ups.** The new column is added on the
  first start, with your history kept, and the agentic day rollups are
  recomputed; `ccx usage queries --json` gains `agent.follow_ups`, and
  Insights shows it as a tile.
- **The agentic query REST request rejects fields it does not define.**
  `POST /code/v0/query` fails with `HTTP 400` on an unknown field, where it
  used to ignore it; the `ask_codebase` MCP tool still ignores an argument
  it does not define. A `ccx` CLI of this release sends none.

### During the rollout

While old and new query-server pods serve side by side, a follow-up can land
on an old one, which still requires `repos` and ignores `parent`. A follow-up
without `repos` (`ccx ask --parent` without `--repo`) fails there with a
plain `HTTP 400`: retry shortly. One that carries `repos` (`--repo`, or the
MCP `repos` argument) is answered by it as a fresh question in that scope,
with no `answer_id` in the reply; the CLI reports that as a wire-model
mismatch. The window closes with the rollout.

### Rolling back

With the answer cache on, a query server rolled back to v0.1.57 refuses to
start: that release does not know the cache's new shape. Roll forward, or —
to run v0.1.57 anyway — start the cache over with the command in
[deploy.md → Answer cache](deploy.md#answer-cache-optional). From this
release on, the query server migrates its own cache tables at startup, so
later upgrades need no such step.

### Verify

`ccx ask --stats` on a question reports `answer stored` and prints a
`follow-up:` command after the answer; running that command with the
question `"say that again in one line"` answers from the stored
investigation.

## v0.1.57

- Insights names repositories in the freshness table.
- Rust and C/C++ symbols are more accurate.
- Nix files are parsed.

Nothing is required — upgrade normally, and upgrade the `ccx` CLI with it.
The first indexer pass after the upgrade walks every repository again;
only `.nix` files are re-embedded. Read on if a script parses
`ccx usage indexing --json` or `ccx usage repos --json`.

### What changed

- **The Indexing view's freshness table names repositories, and lists only
  the ones you can read.** Each row is the repository's `<owner>/<repo>`,
  with the branch or tag whose unfinished work sets the lag beside the
  state, and a click opens the repository's drill-down. Before, the table
  listed every repository by a key such as `github:github.com:1146989733`,
  which nobody can read, to every holder of the usage entitlement. It now
  follows the same per-repository authorization as the Repositories table;
  repositories the indexer reports on that are not listed (ones you cannot
  read, or ones the index does not hold yet because their first pass is
  pending or failed) are a count under the table. `ccx usage indexing`
  prints the same names, the same *REF* column and the same count.
- **`ccx usage indexing --json` carries `freshness` as a list**, plus
  `freshness_withheld`. `freshness` was an object keyed by repository key;
  it is now one row per listed repository, sorted by name, each with
  `repo_key`, `repo`, `instance` and the pill under `freshness`;
  `freshness_withheld` is the count above. A repository's pill (in this
  list and on the Repositories rows) gains `git_ref`: the ref behind its
  pending head, `null` when nothing is pending.
- **Repositories rows no longer carry `removed`.** The rows of
  `ccx usage repos --json` and the drill-down are always repositories the
  index holds (they are the ones you can list), so the flag was never true;
  the *removed* badge is gone with it.
- **Rust and C/C++ symbols are extracted more accurately.** `ccx defs` and
  `ccx refs` find more definitions and fewer name-only matches:
  - **Rust:** a variable's use refers to the binding in force where it is
    written. A shadowing `let text = text.copy();` no longer leaves later
    `text.…` calls as name-only matches, and in `let parser = parser();`
    the call finds the function. Calls inside a match arm's guard
    (`Some(s) if s.is_empty() =>`) are indexed.
  - **C and C++:** `struct point { int x; } origin;` gives `origin` the
    type `struct point`, so `origin.x` finds the field.
- **Nix files are parsed.** `.nix` files are chunked along their syntax,
  and `ccx grep -l nix` searches them.

### The first pass after the upgrade

- **It walks every repository again.** It reads every file from the code
  host and parses it again, symbol extraction included. The pass takes
  longer than a usual one and uses more code-host API quota
  ([What a settings change redoes](deploy.md#what-a-settings-change-redoes)).
- **Only `.nix` files are re-embedded**, because their chunks change.
- **It resolves again only the symbols the change reaches**: the Rust and
  C/C++ files, and the files whose lookups read them. Other files' symbols
  are reused.

### How to verify

- Each ref's symbol step in that pass logs `resolving N of M modules (…),
  reusing K`, with N covering the ref's Rust and C/C++ files.
- `ccx grep 'pkgs.\X' -l nix` returns matches in a repository with `.nix`
  files once its pass completes.

## v0.1.56

- The indexer reads at most about 1,000 files ahead.
- Symbol lookups are more accurate.

Nothing is required — upgrade normally. The first indexer pass after the
upgrade walks every repository again and resolves every ref's symbols
again; nothing is re-embedded. Read on if an indexer ran out of memory while
walking a new repository or branch, or if you size the indexer's memory.

### What changed

- **The walk no longer reads a whole ref ahead.** The indexer reads files
  from the code host far faster than it embeds them. Earlier releases kept
  every file read ahead in memory until its turn came, so a first pass (a
  new repository, a branch newly added to a large one, or the re-walk an
  upgrade triggers) could hold the ref's whole new content, and an
  embedding provider that rate-limited the indexer made it do so. A file is
  now read only once the indexing engine has room for it, so at most about
  1,000 files wait their turn at once.
  - Measured on an 8,900-file TypeScript repository: at most 746 files
    waited instead of 7,412, and the pass peaked at 0.8 GiB instead of
    0.9 GiB.
  - Embedding starts sooner (after 22 s instead of 2 minutes on that
    repository), and the pass as a whole took 5% longer.
- **Symbols are extracted and resolved more accurately.** `ccx defs` and
  `ccx refs` find more definitions and fewer name-only matches:
  - **Python:** an annotated `*items: int` or `**options: str` is a rest
    parameter. A reassignment such as `text = text.copy()` no longer leaves
    that call, and every later `text.…` call, as a name-only match. A
    module that imports its own name (`from pkg.table import Table as
    Table`) no longer turns every import of that name into one.
  - **C and C++:** `typedef struct tag { … } tag_t;` defines `struct tag`
    and its members. `int app::helper() {}` defines a function of
    namespace `app`, not a method. `extern int counter;` and an in-class
    `static int count;` are declarations, so references go to the
    definition. `using Base::count;` in a class exposes the base class's
    member. `struct point p;` gives `p` the type `struct point`. A variadic
    `...` parameter accepts extra arguments.
  - **C/C++, C# and TypeScript:** a call to an overloaded function is
    typed by the overload its arguments select, and left untyped when they
    select none, instead of by every overload.
  - **C#:** a parameter with a default value (`int c = 0`) is optional, so
    a call that leaves it out matches.
  - **Rust:** `use super::…` and `use self::…` inside an inline `mod` (such
    as `mod tests`) name the module the path climbs to.
  - **TypeScript:** member access through an alias of a union
    (`type Shape = Circle | Square`) resolves per member, as through the
    written union.

### The first pass after the upgrade

- **It walks every repository again.** It reads every file from the code
  host and parses it again, symbol extraction included. Nothing is
  re-embedded. The pass takes longer than a
  usual one and uses more code-host API quota
  ([What a settings change redoes](deploy.md#what-a-settings-change-redoes)).
- **It resolves every ref's symbol graph again.** The cost is one symbol
  step per ref ([Indexer memory sizing](deploy.md#indexer-memory-sizing)).

### What to do (optional)

- **You raised the indexer's memory limit after it was OOM-killed walking
  a new repository or branch:** the walk's backlog is now bounded. Check the
  limit against [Indexer memory sizing](deploy.md#indexer-memory-sizing)
  before lowering it; the symbol step's peak is unchanged.

### How to verify

- During a first pass, the indexer's minute line, `indexer memory: … N
  files waiting their turn`, stays below about 1,000.
- Each ref's symbol step in that pass logs `resolving N of N modules (…),
  reusing 0`: every file's symbols are resolved again, and only the files
  whose symbols changed are written.

## v0.1.55

- Indexed refs and their commits are shown wherever repositories are listed.
- Symbol steps run one at a time.
- The indexer logs its memory.
- Agentic questions take an effort level.

**If agentic query is enabled, raise the ingress timeout and move two values
before upgrading** — the chart refuses to render otherwise. Nothing else is
required: upgrade normally, and upgrade the `ccx` CLI with it. Usage
analytics needs nothing: the new columns are added on the first start, with
your history kept.
Read on if a BI role reads the `v_repo_activity_daily` view, if a script
parses `ccx repos` output, if you run several large repositories on one
indexer, or if you size the indexer's memory.

### What changed

- **`ccx repos` prints every ref a repository is indexed at, with its
  commit**, as a fourth tab-separated column after the default branch:
  comma-separated `<ref>@<commit>` entries, the commit cut to 12 hex
  characters, capped at ten with a `+N more` tail (`ccx git-refs` still
  prints the full set with full shas). The MCP `list_repos` tool carries
  the same list as `git_refs`, each entry an object with `git_ref` and
  `commit_sha`. Before, a repository indexed at several branches or tags
  looked identical to one indexed at its default branch alone, and no
  listing said which commit the index was at.
- **Insights reads ref counts from the index as you look.** The *Refs*
  column of the Repositories table (in the web UI and, new, in
  `ccx usage repos`) is a live read. It was sampled once a day, so a ref
  added in the morning showed up the next day, and a repository indexed
  after the day's sample showed `0`. A repository's drill-down (the web UI
  and `ccx usage repo`) now lists each indexed ref with the commit indexed
  for it and its own freshness.
- **Insights names the commit behind every freshness pill.** The
  Repositories table has a *Commit* column: the default branch at its
  indexed commit, or the first ref when the default branch is not indexed,
  with `+N` for the other refs. A drill-down ref that is behind shows the
  newer head the indexer has seen and how long ago; one that is caught up
  says so as of the indexer's last poll, which the table and the drill-down
  both name.
- **The `v_repo_activity_daily` view no longer has an `indexed_refs`
  column**, and the analytics table behind it (`repo_profile`) is no longer
  written with one. The query server recreates the view on its first start
  after the upgrade, which drops any grants made on that view.

- **One ref's symbol step at a time.** The symbol steps of different
  repositories no longer overlap: a ref whose step is due while another's
  runs waits, logs that it waits, and starts when the other finishes. The
  indexer's memory peak for the step is one ref's, not a sum over
  repositories ([deploy.md § Indexer memory sizing](deploy.md#indexer-memory-sizing)).
  `indexer.symbolIndex.maxConcurrentResolves` (default 1) lets more run at
  once, with the memory to match.
- **The indexer logs its memory**, once a minute while it has work in
  progress and every ten minutes while idle, counting the files the walk
  has read ahead apart from the files in progress. Each ref's walk, each
  symbol step's boundaries and each pass's last line end with the same
  figure. Include those lines when you report an OOM kill
  ([deploy.md § Indexer memory sizing](deploy.md#indexer-memory-sizing)
  has the command).
- **The sizing guide covers new refs.** A branch or tag added to an indexed
  repository is a first pass of its new content, the refs of one repository
  walk one at a time, and `indexer.maxFilesInFlight` bounds the files in
  progress, not the files read ahead of them.

- **Agentic questions take an effort level** — `low`, `medium`, or `high`,
  named with `ccx ask --effort` or the MCP tool's `effort`. A table under
  `agentQuery.effort` sets each level's turns and deadline
  ([deploy.md § Effort levels](deploy.md#effort-levels)).
  It replaces `agentQuery.maxTurns` and `agentQuery.requestDeadlineSeconds`.
  The defaults are 10 / 30 / 60 turns and 300 / 600 / 1200 s; `medium`, the
  default level, matches the old defaults. A helper sub-investigation now
  runs one level below its caller instead of with half the turns.
- **A forced answer says so.** When the agent runs out of turns or context
  before it is done, the answer ends with what it could not verify, the
  response's new `completion` field reads `forced_turns` or
  `forced_context`, and `ccx ask` prints a note on stderr. Insights counts
  forced answers apart from complete ones.
- **The usage-analytics tables gain the columns behind those counts on the
  first start**, keeping your collected history — the first release to
  upgrade the analytics schema in place, which is how analytics schema
  changes work from here on ([deploy.md § How the analytics schema
  evolves](deploy.md#how-the-analytics-schema-evolves)).

### What to do

- **If `agentQuery.enabled` is true**, before upgrading:
  - raise `queryServer.ingress.timeoutSeconds` to clear the largest effort
    deadline plus 5 s (**1230** for the defaults, up from 630) or lower
    `agentQuery.effort.high.deadlineSeconds`;
  - move a tuned `agentQuery.maxTurns` to `agentQuery.effort.medium.turns`,
    and a tuned `agentQuery.requestDeadlineSeconds` to
    `agentQuery.effort.medium.deadlineSeconds`. The chart refuses to render
    while either old key is set, and names the replacement.
- If a BI role reads `v_repo_activity_daily`, re-apply its grant after the
  upgrade (the schema-wide statement from [Insights](insights.md#sql-views-for-bi-and-grafana)
  works too):

  ```sql
  GRANT SELECT ON ccx_usage.v_repo_activity_daily TO bi_reader;
  ```

  A report that read `indexed_refs` from the view should read the index's
  own `ccx.git_ref_roots` instead (one row per repository and ref) — the
  live source the dashboards now use.
- Scripts that split `ccx repos` output on tabs keep working — the column
  is appended — but a ref to pass to `--git-ref` is the part of each entry
  before `@`. Take the full ref set from `ccx git-refs`, since the listing
  caps it at ten per row.
- If you had raised `indexer.resources.limits.memory` to fit several
  repositories' symbol steps at once, size for the largest ref instead
  ([deploy.md § Indexer memory sizing](deploy.md#indexer-memory-sizing)).

### What to do (optional)

An analytics schema created before this release keeps the unused
`repo_profile.indexed_refs` column: nothing writes or reads it any more, so
it holds whatever the last daily sample wrote. Drop it if you like:

```sql
ALTER TABLE ccx_usage.repo_profile DROP COLUMN IF EXISTS indexed_refs;
```

### How to verify

- `ccx repos` prints four columns, and a repository indexed at several refs
  lists them in the last one, each with the commit `ccx git-refs` shows for
  it.
- In `ccx ui`, open a repository under Repositories: an **Indexed refs**
  card lists its refs, and the *Refs* column follows a newly indexed ref on
  the next reload rather than the next day. The table's *Commit* column
  matches the drill-down's commit for the same ref.
- `\d ccx_usage.v_repo_activity_daily` shows no `indexed_refs` column.

## v0.1.54

- Symbols are resolved and written per file, in one step.
- The symbol tables are rebuilt.
- Git LFS files are skipped.

Nothing is required — upgrade normally. The first indexer pass after the
upgrade walks every repository again and builds every ref's symbol graph
again, into new tables; nothing is re-embedded. Until a ref's symbol step has
run in that pass, `ccx defs` and `ccx refs` note that the ref's symbol index
isn't built yet. Read on if a large repository's symbol step ran out of memory
or held a pass for long, if anything of yours reads the symbol tables by name,
or if you exclude file types to keep Git LFS pointers out of the index.

### What changed

- **A pass resolves and writes only the files whose symbols may have
  changed.** After a change, the indexer resolves the changed files and the
  files whose symbols depend on them, reuses the rest, and writes only the
  files whose symbol rows came out different. Before, every pass after a
  change resolved the ref's whole symbol graph, and every symbol row of the
  ref went through the indexer's bookkeeping again, changed or not.
  Measured on an 8,900-file TypeScript repository holding 800,000 symbol
  rows: after a one-commit change the pass resolved 5 files, took 12 s and
  peaked at 0.8 GiB; a pass like it used to take about 40 s and peak at
  1.7 GiB. After 25 commits it resolved 886 files.
- **Reused symbols are checked once a day.** A file whose symbols have been
  reused for a day is resolved again on the next pass after a change to its
  repository. If its symbols come out different, the indexer logs an ERROR
  naming the files and writes the right ones; please report it. The
  optional `indexer.symbolIndex.reuseMaxAgeSeconds` (default `86400`) sets
  the interval, and `0` turns reuse off
  ([Symbol index](deploy.md#symbol-index)).
- **A ref's symbol graph changes in one step.** Everything a pass changes
  for a ref is written in one transaction. `ccx defs` and `ccx refs` never
  answer from a half-written graph, and a killed pass leaves the previous
  graph or the new one, whole
  ([Interrupted passes](deploy.md#interrupted-passes-and-cleanup)).
- **A first pass needs less memory for the symbol graph.** On the same
  repository the first pass peaked at 1.6 GiB instead of 2.2 GiB, and its
  symbol step, write included, took 1 minute instead of 2.
  [Indexer memory sizing](deploy.md#indexer-memory-sizing) has the new
  figures.
- **Deleting a ref's symbol rows is one quick step.** A ref that goes over a
  symbol cap, a ref removed from the index config, and every ref once the
  symbol index is turned off lose their symbol rows in one transaction:
  about 2 seconds for the 800,000 rows above. Before, the indexer cleared its
  bookkeeping for them row by row, which ran for hours on millions of rows.
- **The symbol tables have new names.** `symbol_module_roots`,
  `symbol_definition`, `symbol_reference` and `symbol_name_sites` are now
  `symbol_coverage`, `symbol_definitions`, `symbol_references` and
  `symbol_name_only_sites`. The first pass after the upgrade creates the new
  tables and drops the old ones.
- **Symbols are extracted and resolved more accurately.** `ccx defs` and
  `ccx refs` find more definitions and fewer wrong ones:
  - **C and C++:** `class MYLIB_API Widget : public Base { … };`, a class
    declared with an export macro, defines `Widget` and its members; the
    macro used to be read as the class name, so `ccx defs Widget` found
    only forward declarations. `void MYLIB_API f(int);` declares a
    function. `class ui::Widget { … };`, written outside namespace `ui`,
    defines `ui::Widget`.
  - **TypeScript/JavaScript and Rust:** a name reached through a directory
    resolves only where the language finds it. `pkg.mod.f()` through
    `import * as pkg from "./pkg"` when `pkg/` has no `index` file, and
    `a::b::f()` when `a.rs` declares no `mod b;`, are name-only matches
    instead of resolving to the directory's file of that name.
  - **Rust:** in `src/a/b.rs`, `use super::x;` and `use super::*;` find the
    items of `src/a.rs`.
- **Git LFS files are no longer indexed as their pointers.** The git blob of
  an LFS-tracked file is a short text pointer, not the file. Earlier releases
  stored and embedded that pointer as the file's contents; the indexer now
  skips it, as it skips binary files
  ([File size limits](deploy.md#file-size-limits)).
- **The symbol step's log lines changed.** The step logs `checking N
  modules`, then `resolving K of N modules (…), reusing M`, or `reused all
  N modules` when it resolves none. Its totals line gains a `check` phase,
  `rows declared` reads `rows compared`, and a `wrote` line follows the
  totals when a file's symbol rows changed
  ([Symbol index](deploy.md#symbol-index)). A write that stops advancing
  for 10 minutes logs a WARNING, `No rows have been written for … in the
  symbol write of …`.

### The first pass after the upgrade

- **It walks every repository again.** It reads every file from the code
  host and parses it again, symbol extraction included, and drops the
  contents of the LFS pointers it indexed before. Nothing is re-embedded. The
  pass takes longer than a usual one and uses more code-host API quota
  ([What a settings change redoes](deploy.md#what-a-settings-change-redoes)).
- **It resolves every ref's symbol graph again and writes it to the new
  tables.** The cost is one symbol step per ref
  ([Indexer memory sizing](deploy.md#indexer-memory-sizing)).
- **It drops the old tables and clears the indexer's bookkeeping for their
  rows.** For the repository above this took 44 s: 11 s to write the
  800,000 rows to the new tables, most of the rest to clear the bookkeeping
  of the old ones.
- **`ccx defs` and `ccx refs` follow it ref by ref.** A ref's symbol index
  reads as not built until its symbol step has run, and answers from its full
  graph after that. For a few seconds while the two workloads roll, the two
  commands can answer `503`. Search, grep and file reads are unaffected
  throughout.
- **`helm rollback` works, and rebuilds again.** The previous release drops
  the new tables and builds the old ones from scratch, the way this upgrade
  builds the new ones.

### What to do (optional)

- **You set `indexer.symbolIndex.maxFilesPerGitRef` low to get a large
  repository's symbol step through:** check that repository against
  [Indexer memory sizing](deploy.md#indexer-memory-sizing) and consider
  raising the cap back. A ref past the cap has no symbol graph.
- **You read the symbol tables by name** (a dashboard, a grant, a backup
  filter): switch to the new names. Nothing in the chart, the CLI or the API
  refers to them.
- **You exclude file types to keep Git LFS pointers out of the index:** you
  can remove those `excluded_patterns`.

### How to verify

- The indexer log shows, for each ref the first pass resolves, `symbol
  graph: <repo-uid> <ref> wrote N modules (…) and removed 0 in …s`, with N
  the ref's source files.
- `ccx defs <function-name>`, for a function you know in that repository,
  answers once the repository's `wrote` line is logged.
- On the passes after it, a repository's step logs `resolving K of N
  modules (…), reusing M`, with K the files that changed and the files
  whose symbols depend on them.
- `ccx read-file <path>`, for a file you know is stored in Git LFS, reports
  that the path was not found once its repository's first pass completes.

## v0.1.53

- Removing a large component commits in seconds.
- Symbol names are corrected.

Nothing is required — upgrade normally. The first indexer pass after the
upgrade resolves every ref's symbols again; no file is walked, extracted or
embedded again. Read on if the indexer sat in a long `idle in transaction`
commit after you lowered `indexer.symbolIndex.maxFilesPerGitRef`.

### What changed

- **A commit that removes a large component no longer takes hours.**
  Lowering `indexer.symbolIndex.maxFilesPerGitRef` below a ref's size skips
  that ref's symbol step, and the pass then removes the symbol rows it had
  declared. The Postgres commit checked each of those rows with its own
  query inside one transaction: about 600 a second, so a million rows took
  nearly 18 minutes and seven million would take about 3 hours, and a restart rolled
  all of it back. The commit now reads them in bulk. In the library's
  measurements a million rows take 7 s and seven million take 52 s.
- **Symbol resolution is corrected in two cases.** In TypeScript and
  JavaScript, a binding made inside an arrow function or IIFE
  (`const { X } = require("./b")`) no longer replaces the module's own `X`
  for `export { X } from "./a"` or for the module's other mentions of `X`;
  it applies inside the function only. In a repository mixing languages, a
  lookup stays inside the looking-up file's language: a C++ and a C#
  `namespace app` are no longer one namespace, and a `.ts` file in a Python
  namespace package no longer turns `pkg.mod.f()` into a name-only match.

### What to do

- **Stuck commit:** upgrade and restart the indexer. A commit already
  running does not speed up, and the restart rolls it back; the next pass
  removes the component in bulk.
- **Expected after the upgrade:** the first pass re-resolves every ref, so
  its symbol step runs once more over every repository with symbols enabled.
  Rows for the cases above change; everything else is identical.

## v0.1.52

- The symbol step reports progress and is bounded.
- C/C++ symbols resolve in seconds.

Nothing is required — upgrade normally. The first indexer pass after the
upgrade extracts symbols again from every Python, TypeScript/JavaScript and
C/C++ file and resolves every ref again; nothing is re-embedded. Read on if a
repository's symbol step has run for hours, or if you lowered
`indexer.symbolIndex.maxFilesPerGitRef` to get past one.

### What changed

- **One ref's symbol step can no longer hold every repository.** A ref's
  symbol resolve still running `indexer.symbolIndex.resolveTimeoutSeconds`
  (new; default 1800, 30 minutes) after it starts is cancelled; time spent
  waiting behind another repository's resolve does not count. That ref's pass fails with a
  `component build failed` ERROR saying `symbol resolution was cancelled at
  the 30-minute bound (CCX_SYMBOL_RESOLVE_TIMEOUT_SECONDS)`, keeps answering
  from its last completed pass, and is retried on the next one. Before, such
  a ref held the whole pass for as long as its resolve ran, hours on some
  C/C++ code, and no other repository updated meanwhile. See
  [Symbol index](deploy.md#symbol-index).
- **A long symbol step reports its progress.** Each ref's symbol step logs
  when its tree is read and how many modules it will resolve, a line a minute
  while it runs, and its totals. When it stops advancing for 10 minutes, the
  indexer logs a WARNING, `No module has finished resolving for … in the
  symbol step of …`, every 10 minutes while that lasts.
- **C/C++ symbols resolve in seconds, not hours.** Resolution scanned a
  namespace's members and a scope's entries again for every reference. In
  the library's benchmarks, LLVM's `llvm/lib` (3,954 files) resolved in 15 s
  instead of 205 s, and code shaped like the reports that ran for hours
  finished in seconds.
- **Symbol resolution uses every CPU.** A ref's modules resolve in parallel,
  on as many threads as the indexer's CPU limit allows.
- **Large deletions no longer stall a pass.** A pass deletes superseded rows
  in batches of thousands, and Postgres took about a minute to plan each
  batch, so a pass deleting a large repository's grep index ran for over an
  hour. Each batch now plans in under a second.
- **The symbol step needs less memory.** The indexer keeps the symbol rows
  it has resolved in a compact form until it writes them. In the library's
  measurement, the first pass over an 8,900-file TypeScript repository peaked
  at 3.1 GiB instead of 4.5 GiB;
  [Indexer memory sizing](deploy.md#indexer-memory-sizing) keeps the older,
  larger figures until they are re-measured.
- **`ccx defs` and `ccx refs` resolve more names.** Among them: names
  re-exported through `from .x import *` and `export * from` barrels; names
  qualified with a C++ namespace that many files reopen (every `llvm::` name
  in LLVM was unresolved); every signature of a large overload set; and
  TypeScript/JavaScript object-literal shorthand properties. A bare name in a
  method no longer resolves to a member of its own class, which Python and
  TypeScript/JavaScript do not do either.
- **The first indexer pass after the upgrade re-walks every repository.**
  Symbol extraction changed for Python, TypeScript/JavaScript and C/C++, so
  every such file is extracted again and every ref resolved again; nothing is
  re-embedded. That pass takes longer than a normal one and has first-pass
  memory needs, each repository's symbol step included.

### What to do (optional)

- **Check the indexer's memory limit against
  [Indexer memory sizing](deploy.md#indexer-memory-sizing) before upgrading.**
  The first pass after the upgrade re-walks every repository. If you raised
  the limit to get a large repository through an earlier first pass, keep it
  for this one.
- **You lowered `indexer.symbolIndex.maxFilesPerGitRef` to get past a symbol
  step that never finished:** C/C++ resolution is now fast, so consider
  raising it back. A ref still past the cap has no symbol graph.
- **A ref's pass fails at the bound every pass** (the `cancelled at the …
  bound` error): its search, grep and symbols stay at its last completed
  pass. Raise `resolveTimeoutSeconds`, or set `maxFilesPerGitRef` below that
  repository's file count to skip its symbol graph, and report it — a
  healthy resolve takes seconds to minutes.

### How to verify

- The indexer log shows, for each ref the first pass resolves,
  `symbol graph: <repo-uid> <ref> read … parsed_module rows in … rounds in
  …; resolving … modules`, and later `symbol graph: <repo-uid> <ref>
  resolved … modules → …`.

## v0.1.51

- `/mcp` answers in place.
- Rollouts stop failing requests.
- Large first passes fit in memory.

Nothing is required — upgrade normally. Read on if you pointed MCP clients
at `/mcp/` to work around a redirect, if a proxy on the query-server pod's
own loopback (a service-mesh sidecar) receives its traffic, if requests
still fail while pods roll, if you run agentic query with the answer cache,
or if you raised the indexer's memory or excluded files to get a large
repository indexed. The first indexer pass after the upgrade re-reads every
repository once (nothing is re-embedded); see *What changed*.

### What changed

- **`/mcp` no longer redirects.** 0.1.50 answered `<publicUrl>/mcp` with a
  `307` to `http://<host>/mcp/`: behind a TLS-terminating ingress the
  server sees plain HTTP and built the redirect from that. A client that
  followed it either dropped its bearer token and got `401`, or sent the
  token over plain HTTP. Now `/mcp` and `/mcp/` are the same endpoint,
  answered in place, so clients pointed at `/mcp/` keep working. No route
  redirects any more: a stray trailing slash on a REST path is a `404`.
  In Insights, the redirect used to count as a separate MCP request; it no
  longer does.
- **Rollouts no longer fail requests.** A query-server pod keeps serving for
  `queryServer.shutdownDelaySeconds` (default 10) after it is marked for
  deletion, so the ingress stops routing to it first, and its termination
  grace period now lets every in-flight request finish — see
  [Rollouts and pod shutdown](deploy.md#rollouts-and-pod-shutdown).
- **Forwarded headers never rewrite a request.** The server takes a
  request's client address and scheme from the connection itself. Before, a
  request arriving from the pod's loopback had both rewritten from
  `X-Forwarded-For` / `X-Forwarded-Proto` ahead of your
  `rateLimit.clientIpStrategy`.
- **The grep matcher loads when the pod starts.** A missing or rejected
  license key is logged as a warning at startup instead of at the first
  `ccx grep`, and grep keeps answering `503` with that reason until the pod
  restarts. If the license check cannot reach `api.keygen.sh`, the pod takes
  up to about 5 s longer to start, instead of every request stalling for
  that long at the first grep.
- **The first requests after a restart no longer fail with `503
  authn_unavailable`.** A request that arrived while the server was fetching
  the IdP's signing keys was judged against the empty key cache instead of
  waiting for the fetch; the same race could answer `401` during a key
  rotation. Requests now wait for the fetch in flight.
- **The answer cache serves answers made under turn pressure.** An answer
  whose investigation ran into its last few turns (or used a helper
  sub-investigation that did) was stored but could never be served, so
  repeating a deep question reran it in full every time. Answers stored
  before the upgrade stay unused; the next ask of each question stores a
  servable one.
- **Each answer says whether it was stored.** `ccx ask --stats` ends with
  `answer stored` or `answer not stored (<reasons>)`, and `--json` and the
  audit event carry `result_stored` and `not_stored_reasons` —
  [deploy.md → Answer cache](deploy.md#answer-cache-optional) lists the
  reasons. `ccx ask` from this release needs a server from this release.
- **`agentQuery.maxTurns`** sets the main agent's turn budget (default 30;
  helper sub-investigations get half). The query server also logs a startup
  warning when LiteLLM will drop your `agentQuery.reasoningEffort` for the
  configured model.
- **A large repository's first pass fits in memory.** The indexer works on
  at most `indexer.maxFilesInFlight` files at once (new; default 256) and
  frees each file's parse before it waits on its embeddings. Before, every
  file of the repository was in progress at once: with the symbol index off,
  a repository with 80 MiB of source peaked above 5 GiB, and now peaks at
  0.9 GiB. With it on, the symbol step at the end of the pass can need more;
  [Indexer memory sizing](deploy.md#indexer-memory-sizing) has both budgets.
- **A long token no longer fails the whole ref.** Grep indexes a file's
  identifiers and words, and a few constructs are indexed as one token: a
  shell heredoc body, a C macro body, JSX text. A token that did not compress
  under Postgres's 2,704-byte index limit failed its file, its folder and the
  whole ref on every pass, logging `index row size … exceeds btree version 4
  maximum 2704`. Tokens over 512 bytes are now left out of the grep index.
- **The indexer reports a stalled pass.** When files are in progress and none
  has finished for 10 minutes, the indexer logs a WARNING,
  `No file has finished processing for …`, naming the oldest files in
  progress and what each is waiting on. It repeats every 10 minutes while
  the stall lasts.
- **Symbol extraction no longer hangs on long call chains, and deep nesting
  no longer crashes the indexer.** In TypeScript/JavaScript, C/C++ and C#,
  each call of a chain like `a.b().c()` is walked once: before, extraction
  time doubled with every call, and a chain of 30 calls took minutes. A file
  nested more than 2,000 levels deep, or one whose extraction would exceed a
  fixed work budget, now gets no symbols (search and grep still cover it)
  instead of stalling or crashing the indexer. TypeScript/JavaScript and C#
  results also lose spurious entries: duplicate definitions inside chained
  callbacks and stray member-access entries in C# initializers.
- **The first indexer pass after the upgrade re-reads every repository.**
  Symbol extraction changed, so every file is extracted again; nothing is
  re-embedded. That pass takes longer than a normal one and has first-pass
  memory needs, each repository's symbol step included.

### What to do (optional)

- **A service-mesh sidecar receives the query server's traffic** (requests
  arrive from the pod's loopback): the sidecar is now the peer the server
  sees. Set `rateLimit.clientIpStrategy: trustedChain` and add the address
  the sidecar connects from to `rateLimit.trustedProxyCidrs`; otherwise every
  client shares the sidecar's rate-limit bucket.
- **Requests still fail or stall while pods roll:** your load balancer needs
  longer to drop a pod. Raise `queryServer.shutdownDelaySeconds` and re-check.
- **Answers keep reporting `answer not stored (unattested_read)`:** they
  overlapped an indexer pass. See
  [deploy.md → Answer cache](deploy.md#answer-cache-optional) for how to read
  your pass time and when a longer `indexer.cycleSeconds` helps.
- **You excluded files to get a repository indexed**, such as shell scripts
  whose heredocs failed with the `index row size` error: remove those
  `excluded_patterns` entries. The files index now.
- **Check the indexer's memory limit against
  [Indexer memory sizing](deploy.md#indexer-memory-sizing) before upgrading.**
  The first pass after the upgrade re-reads every repository and ends with
  each one's symbol step. If you raised the limit to get a large repository
  through an earlier first pass, keep it until you have compared.

### How to verify

- MCP answers in place: step 4 of [Verify the install](deploy.md#verify-the-install)
  prints `200`.
- The pod has the delay and the grace period:
  `kubectl -n ccx get deploy ccx-cocoindex-code-plus-query-server -o jsonpath='{.spec.template.spec.terminationGracePeriodSeconds}'`
  prints `80` (`600` with agentic query enabled). The quickstart's release
  and namespace; substitute yours.
- After the first pass that follows the upgrade, the indexer log has no
  `exceeds btree version 4 maximum 2704` error.

## v0.1.50

- Enterprise lookup: `membersOnly` dropped.

Applies if any instance maps identities through the **enterprise lookup**
(github.com enterprise-level, or GHES with `enterpriseSlug`). Nothing is
required — upgrade normally.

### What changed

The enterprise lookup's `externalIdentities` query no longer sends
`membersOnly: true`. At the enterprise scope that flag does not mean "has
org membership": on GHES it filters to enterprise **administrators**
(observed on a 3.21 instance: 7 of 3,448 identities survived it), so with
0.1.49 every ordinary engineer on such an instance resolved as unmapped (public repos only) while the startup probe, which never sent the flag,
passed. Matching is as strict as before: the byte-exact join on
`samlIdentity.nameId` **or** `scimIdentity.username`, plus the linked-user
requirement — and per-repo permission checks still gate all access, so
dropping the flag grants nothing by itself. The **org-level** SAML lookup
is unchanged (its `membersOnly` has the documented org-membership meaning
and is field-verified).

The [enterprise pre-flight query](deploy.md#pre-flight-check) is updated to
match; if you saved a copy that carries `membersOnly: true`, re-run it
without the flag.

### How to verify

A linked engineer's private-repo search returns results, and the audit
stream's `denied_by_reason` no longer counts the whole population under
`unmapped` on the enterprise-lookup instance.

## v0.1.49

- GHES mirrored mapping: the enterprise lookup route.

Applies if a GHES instance runs `codeHostMirrored`. Nothing is required —
existing routes behave exactly as before; this release adds a route.

### What changed

A GHES `authz.codeHosts` entry can now set `enterpriseSlug` next to its
`identityMappingCredential`, selecting the **enterprise lookup** (the same
`enterprise(slug:) … externalIdentities` query the github.com enterprise row
uses — GHES runs SAML/SCIM at the enterprise scope) instead of the SCIM
route. Its PAT needs **`read:enterprise` only** — read-only, no
`ghesScimPatAccepted` attestation — and its join accepts either stored
linkage field (`samlIdentity.nameId` or `scimIdentity.username`)
byte-for-byte.

One skew note: `enterpriseSlug` on a GHES entry was previously accepted
but never read — if yours already carries it, this upgrade activates the
enterprise lookup on that instance (checked at startup by the mapping
probe); remove the field to stay on SCIM.

Do this if you use the SCIM route and your IdP provisions the SCIM
`userName` as the work email: that route resolves the `userName` as the
GHES login, which 404s there, and every caller unmaps ([deploy.md → GHES:
instance-wide SAML](deploy.md#ghes-instance-wide-saml) has the full
explanation and the two-step pre-flight that now catches it).

### What to do (optional — only to adopt the route)

1. Mint an enterprise-owner classic PAT with `read:enterprise` and put it in
   the mapping-credential Secret (replacing the `scim:enterprise` one).
2. On the GHES entry: add `enterpriseSlug: <slug>` (the enterprise settings
   URL carries it) and drop `attestations.ghesScimPatAccepted` if no other
   instance still uses the SCIM route.
3. Run the enterprise pre-flight query
   ([deploy.md → Pre-flight check](deploy.md#pre-flight-check)) for a
   test user, then upgrade and watch the mapping probe line at startup.

### How to verify

`ccx repos` as a mapped engineer lists their private repos; the audit
stream's `reason: unmapped` entries for known-linked engineers disappear.

## v0.1.48

- Python qualified names lose a stray directory prefix.

Applies when upgrading from v0.1.47 or earlier. It matters if you use
`ccx defs` / `ccx refs` on Python code; nothing is needed before the upgrade.

### What changed

v0.1.41 gave Python qualified names their package's full import path, and in
some repositories it overshot: a name could open with a directory that is not
part of the import path, most often `src.`. A function in
`python/common/src/mypkg/settings.py`, imported as `mypkg.settings`, was named
`python:src.mypkg.settings.load_env` instead of
`python:mypkg.settings.load_env`.

The trigger was an import through a directory without an `__init__.py`,
typically a test fixture doing `from src.app import …`. The indexer then took
every directory holding a `src/` for a source root. It now does so only for a
directory with the same name as the one holding the fixture's `src/`.

- **Names are corrected** where the triggering import names a module inside
  the directory: `from src.app import …`, `import src.app`. An import of the
  directory itself (`from src import app`, `import src`) still adds the
  prefix in this release.
- **Pieces of one package without an `__init__.py`, under differently named
  directories** (`tools/mypkg/` beside `src/mypkg/`), are joined only when some
  file imports the package itself: `import mypkg` or `from mypkg import …`.
  Where the repository imports only modules inside one piece
  (`from mypkg.settings import …`), the other piece is no longer joined:
  - its qualified names lose the package part (`python:mypkg.tool.run`
    becomes `python:tool.run`);
  - a relative import between the pieces is no longer resolved, so exact
    targets (`PATH ENTITY_ID` or a qualified name) stop listing that use, and
    only `ccx refs <function-name>` shows it, as a `~name` row.
- As in v0.1.41, the two-token `PATH ENTITY_ID` target that `ccx defs` prints
  under each row keeps its spelling.

### Upgrade

1. **Upgrade the release** with the command above, `--version 0.1.48`.

2. **Let the indexer finish one full cycle.** It re-resolves the symbol
   references of every indexed branch and tag, which is what applies the fix
   to already-indexed repos. No file is parsed again and nothing is
   re-embedded, so the cycle is shorter than v0.1.41's and costs nothing with
   your model provider. Queries keep working while it runs; until a branch or
   tag has been re-resolved, `ccx defs` and `ccx refs` can still show its old
   spellings.

3. **Update saved qualified-name queries**, if you have any — scripts, agent
   prompts, or bookmarks that pass a Python qualified name to
   `ccx defs --qualified-name` or `ccx refs <qualified-name>`. Both changes
   above can rename a symbol; run `ccx defs <base-name>` to read the current
   spelling.

### Verify

Once the indexer has completed a cycle, pick a Python function in a package
under a `src/` directory, one your code imports as `mypkg.…`, and check its
headline:

```bash
ccx defs <function-name>
```

The qualified name starts `python:mypkg.`. A module your code imports through
`src` itself, such as a fixture imported as `src.app`, keeps `src.`: that is
its import path.

## v0.1.45

- `ccx query` is now `ccx ask`.
- Log severity means something.

Applies when upgrading from v0.1.44 or earlier, to every deployment. Nothing
to do at upgrade time; read the first part if anyone types or scripts the
question command, the second if anything of yours reads the pod logs.

### The question command is renamed

- **`ccx query` is now `ccx ask`**, and the MCP tool `query_codebase` is now
  `ask_codebase`. Flags, output, scoping, and the REST endpoint
  (`POST /code/v0/query`) are unchanged, and there is no alias: the old
  spellings are gone.
- **Why**: coding agents choose between the subcommands on what the verbs
  mean, and "query" reads as a synonym of "search" — so question-shaped
  requests were being routed to `ccx search`. `ask` is the verb other coding tools already use for question → answer.
- **What to do**: update any script, alias, or agent instruction that types
  `ccx query`, and reinstall the CLI (`uv tool install -U
  cocoindex-code-plus`) so `ccx ask` exists. MCP clients rediscover the tool
  list on connect and need no change, but a repo instruction line or prompt
  that names `query_codebase` should be updated. An older CLI keeps working
  against the new server — the REST contract did not change.

### What changed in the logs

- **Routine lines now go to standard output**, warnings and errors to standard
  error. Everything but the HTTP access log used to go to standard error, and a
  log collector that reads severity from the stream (Cloud Logging, most
  Kubernetes log agents) stamped the lot `ERROR`: a successful request's audit
  event arrived at the same severity as a crash, so `severity>=ERROR` matched
  the whole log.
- **The audit stream moved with it**, to standard output. Its content, logger
  name (`cocoindex_code_plus.audit`), and one-JSON-object-per-line shape are
  unchanged.
- **The HTTP access log stays on standard output but changes shape**: it now
  carries the same prefix as every other line — a timestamp, the level, and the
  logger name (`<ts> INFO uvicorn.access: … "GET /health HTTP/1.1" 200`) —
  where it read `INFO:     … "GET /health HTTP/1.1" 200 OK` before. It gains
  the timestamp it never had, and loses the trailing status phrase.

### What to do about the logs

Check anything that consumes the logs, and adjust it once:

1. **SIEM / audit ingestion** that selects the standard-error stream now finds
   nothing; point it at standard output (selecting by the logger name keeps
   working either way).
2. **Alerts on `severity>=ERROR`** were matching every request and are worth
   re-reading now that they mean what they say — a rule written to tolerate the
   old volume (a high threshold, a mute) will hide real errors.
3. **Log-based metrics or dashboards** built on the old access-line format need
   their pattern updated.

### Verify

After the upgrade, in your log store:

```bash
gcloud logging read 'resource.labels.namespace_name="ccx" AND severity>=ERROR' --freshness=1h
```

A healthy deployment returns nothing, while a query for `severity=INFO` shows
the audit events and access lines. Adjust the query to your log store; the
principle is that a served request is no longer an error.

## v0.1.44

- Insights prices model calls only.

Applies when upgrading from v0.1.43 or earlier, to every deployment with
Insights enabled. The one step below is needed only if you configured a rate
sheet (`usageAnalytics.rates`).

### What changed

- **Compute and storage are no longer priced.** Cost figures are now
  **model cost** — agent and embedding model calls at your rates. The
  illustrative defaults priced infrastructure too, so every deployment's cost
  figures drop, rate sheet or not; the old figure was mostly a flat per-day
  estimate built from parameters the server cannot verify.
- **Tiles are named for what they price**: *Estimated model cost* on the
  overview and per repository, *Estimated embedding cost* on the indexing
  view, *Estimated agent cost* on the queries view. The index footprint is
  still shown, in bytes.
- **Daily charts start on the day analytics was enabled.** Every view says
  *data since* that day when it falls inside the range, and a quiet day after
  it is a zero, so charts over one window share an axis.
- **Four rate-sheet keys are gone**: `vcpu_hour`, `indexer_vcpus`,
  `query_server_vcpus`, and `storage_gb_month`. The server validates the sheet
  at startup and refuses unknown keys, so a values file that still sets any of
  them stops the query server from starting after the upgrade.

### Upgrade

1. **Remove those keys** from `usageAnalytics.rates` in your values file, if
   present. The remaining keys are unchanged.
2. **Upgrade the release** with the command above, `--version 0.1.44`.

### Verify

```bash
ccx usage overview --range 30d
```

The tile reads *Estimated model cost*. If the range reaches before the day
analytics was enabled, a *data since* note follows the window line.

## v0.1.41

- The symbol index finds more references, and Python names change shape.

Applies when upgrading from v0.1.40 or earlier.

### What changed

Two fixes to how `ccx defs` / `ccx refs` read Python and, for the second one,
every supported language:

- **Python source roots are now inferred from the repo.** Previously a
  relative import only resolved inside the file's own directory and an
  absolute import only from the repo root, so a package split across several
  source roots (`python/*/src/<pkg>/`, the `src/` layout, one repo holding
  several installable distributions) did not resolve across them. The
  indexer now infers the roots from the tree and the repo's own imports
  (package markers, and the directories an absolute import actually resolves
  under). No configuration; nothing to set.
- **Calls inside an unreadable receiver are indexed.** A call written inside
  an expression the indexer cannot type (`(base_url or settings.url()).rstrip()`,
  `items[0].run()`, `handlers[key]()`) was dropped entirely, so those call
  sites appeared in **no** `ccx refs` output at all. They are now indexed in
  Python, TypeScript/JavaScript, C/C++, and C#.

The visible effect is that `ccx refs` returns call sites it used to miss, with
nothing needed from you.

**Python qualified names change spelling** where a package sits under a source
root: `python:mypkg.settings.server_url` where the old index said
`python:settings.server_url`. This affects `ccx defs --qualified-name` and
`ccx refs <qualified-name>`. The two-token `PATH ENTITY_ID` target form that
`ccx defs` prints under each row is **unaffected** — if you copy targets from
`defs` output rather than composing names by hand, nothing changes for you.

### Upgrade

1. **Upgrade the release** with the command above, `--version 0.1.41`.

2. **Let the indexer finish one full cycle.** This release re-extracts every
   file and rebuilds every ref's symbol graph — that is what applies the fixes
   to already-indexed repos, and it happens automatically on the first cycle.
   Expect that cycle to take noticeably longer than a normal one, roughly in
   proportion to how much code you index. Nothing else re-runs: file contents,
   chunks, and embeddings are content-addressed and are reused untouched, so
   there is no re-embedding cost and no new spend with your model provider.

   Queries keep working throughout. Each ref's old symbol rows serve until its
   new ones are ready, then swap.

3. **Update saved qualified-name queries**, if you have any — scripts, agent
   prompts, or bookmarks that pass `--qualified-name` for a Python symbol. Run
   `ccx defs <base-name>` to read the current spelling.

### Verify

Once the indexer has completed a cycle, pick a Python symbol your code calls
from inside a parenthesized or conditional expression and confirm the call
site now appears:

```bash
ccx refs <function-name> --role call
```

Check stderr for the coverage note as usual. To confirm the new name shape:

```bash
ccx defs <function-name>
```

The headline's qualified name now carries the package's full import path.

## v0.1.39

- One owner per database schema.

Applies when upgrading from v0.1.38 or earlier.

### What changed

Every database schema now has exactly one owning role. When you enable the
answer cache or usage analytics, the query server's role creates and owns
their schemas (`ccx_agentic`, `ccx_usage`) at startup, and the indexer's
writer role inherits from it through Postgres role membership, so it builds
its own tables inside those schemas with no further grant. There is no
per-feature provisioning SQL any more. The whole setup, for both features and
any future one, is two statements run once as the database admin:

```sql
GRANT CREATE ON DATABASE <db> TO cocoindex_server;  -- it creates the schemas it owns
GRANT cocoindex_server TO cocoindex;                -- the indexer inherits them
```

Two smaller changes ride along:

- The values keys `usageAnalytics.url`, `usageAnalytics.existingSecret`, and
  `agentQuery.cache.url` are gone. Both features live in the target database.
  Helm ignores unknown keys silently, so remove them if you had set them.
- The guides now show the chart's default role names in every statement:
  `cocoindex_server` for the query server's role (it was `ccx_query`) and
  `cocoindex` for the indexer's. Your own roles keep whatever names they
  have; renaming is optional (below).

If you already run the answer cache with a pre-created `ccx_agentic`, nothing
changes for it.

### Upgrade

The upgrade itself changes nothing in your database. The two statements are
preparation: with them in place, turning on the answer cache or usage
analytics later is a values change and a rollout.

1. **Upgrade the release** with the command above, `--version 0.1.39`. Both
   workloads come back with the database privileges they have today; nothing
   in this step depends on the statements.

2. **Run the one-time role setup, before or after, as the database admin.**

   ```sql
   GRANT CREATE ON DATABASE <db> TO cocoindex_server;
   GRANT cocoindex_server TO cocoindex;
   ```

   The statements use the chart's default role names — `cocoindex_server`
   for the role the query server connects as, `cocoindex` for the role the
   indexer connects as; substitute the names in your DSNs. If the query
   server connects with the writer's credential, run only the first
   statement, granting that role. On Cloud SQL, a role created
   with `gcloud sql users create` still needs
   `REVOKE cloudsqlsuperuser FROM cocoindex_server;`, as
   [deploy.md](deploy.md#production-postgres-cloud-sql--external) describes.

   Prefer the chart to run them? Put an admin DSN in a Secret under the key
   `CCX_ADMIN_DB_URL` and set `database.provisioning.adminExistingSecret`. A
   Helm hook then applies both statements before every install and upgrade,
   reading the role names from your workload DSNs, which must be
   `existingSecret`s.

3. **Verify.**

   ```sql
   SELECT has_database_privilege('cocoindex_server', '<db>', 'CREATE') AS creates_schemas,
          pg_has_role('cocoindex', 'cocoindex_server', 'MEMBER') AS writer_inherits;
   ```

   Expect `creates_schemas = t` and `writer_inherits = t`. That is the whole
   precondition for either feature.

### Optional: rename the query server's role to `cocoindex_server`

Cosmetic, to match the guides. The DSN carries the role name, so the rename
and the credential update are one operation: do it in one sitting, after the
upgrade has finished, and never while a rollout is in progress, because every
pod that starts in between fails to authenticate.

```sql
ALTER ROLE ccx_query RENAME TO cocoindex_server;   -- ccx_query: the previous example name
```

Then, immediately, put the new username into the query server's DSN Secret
and restart the query server so it picks the Secret up. SCRAM passwords
survive a rename (the default on Postgres 14 and later, and on Cloud SQL), so
the password itself does not change. If the query server then fails on every
restart with `password authentication failed for user "ccx_query"`, the
Secret still carries the old name: Postgres reports an unknown role as a
password failure.

### When you enable the answer cache or usage analytics later

Startup is the loud moment: a component that lacks a privilege fails to start
and prints the exact statement to run, with your real database and role
names, rather than degrading silently.

| The log says | It means | Do |
|---|---|---|
| query server: `cannot create schema "…": it lacks CREATE on database "…"` | the first statement is missing | run it as printed |
| indexer: `can see schema "…" (owned by "…") but cannot build in it` | the second statement is missing | run it as printed |
| indexer: `schema "…" does not exist after waiting 300s` | no query server with analytics on and the same schema name is running against this database, or it could not create the schema | check the query server's own log and its `usageAnalytics` settings |

With analytics on, the indexer needs a running query server: the query server
creates the analytics schema, and the indexer waits up to five minutes for it
before failing. A standalone `ccx-indexer --once` run with
`CCX_USAGE_ANALYTICS_ENABLED=true` and no query server does the same.

### Bundled Postgres (evaluation installs)

Nothing to run: a Helm hook applies the two statements to the bundled
database before every upgrade. A volume created before v0.1.39 still holds
the query server's role under its old name, `ccx_query`, so set
`database.bundled.queryUsername: ccx_query` in your values or recreate the
volume.
