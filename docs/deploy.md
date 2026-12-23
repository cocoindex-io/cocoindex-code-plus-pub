# Deploying CocoIndex Code Plus (Helm)

Self-host the backend (the indexer and query server) on Kubernetes with the
`cocoindex-code-plus` Helm chart. For instructions on querying an existing
deployment, see [cli.md](cli.md). New to the product? The
[overview](overview.md) explains its parts and the concepts this guide
assumes.

## What gets deployed

- **Indexer** — a singleton worker that watches your repos and writes a vector
  index **and a symbol graph** (symbol definitions/references — see
  [Symbol index](#symbol-index) below) into Postgres.
- **Query server** — a stateless FastAPI service; scales horizontally. It serves
  semantic search, AST grep, symbol definitions/references, file reads, repo
  metadata, an optional [agentic query](#agentic-query) endpoint, and an **MCP**
  endpoint for coding agents (the full surface is in [cli.md](cli.md)).

**Both workloads need a CocoIndex Plus license** at runtime — the query server's
`grep` needs it too, not just the indexer.
- **Postgres + pgvector** — the index store. The chart can run a **bundled**
  Postgres for a quick test, or point at an **external** one (Cloud SQL, …) for
  production.

## Access: authentication & authorization

The query server is the only surface your engineers, CI jobs, and AI agents
talk to, and it answers two independent questions on every request:

- **Authentication — who is calling?** Set by `auth.mode`. In either real mode a
  missing or invalid credential is a `401` on every route returning code or index
  data, REST and MCP alike; only the dev-only `none` serves anonymous callers.
- **Authorization — what may they see?** Set by `authz.mode`. The default grants
  every authenticated caller the whole index; the alternative mirrors each
  person's real code-host permissions.

Separate knobs, with a coupling worth knowing up front: mirrored authorization
needs real per-person identities, so it requires `oidc`.

### Which credential, for whom

Callers authenticate with one of three things: a
**shared API token** (one string you invent; every caller presents it), an **API
key record** (a `ccxk_<id>_<secret>` key — labelled, individually revocable,
scoped), or **SSO through your company IdP** (`ccx login`). You never weigh all
three at once — two facts decide it. CI jobs and headless agents cannot sign in
interactively, so they carry one of the two static kinds (an MCP client that
supports OAuth can instead sign in through the human driving it —
[cli.md](cli.md)). And a shared secret is fine while you evaluate, but has a
ceiling once a real team depends on the deployment. Find your row in the
decision table:

| Your deployment | Humans | CI & agents | What you set |
|---|---|---|---|
| **Evaluating, or a small trusted team** (the default) | shared token | the same shared token | `secrets.apiTokens` — the [quickstart](#quickstart-bundled-postgres-api-key-auth) does exactly this |
| **Attributable keys, no IdP yet** | a key record each | a key record each | `auth.apiKeys`, `secrets.apiTokens` empty — [minting](#minting-a-key-record) |
| **Production, on your company IdP** | `ccx login` | key records | `auth.mode: oidc` + `auth.oidc` + `queryServer.publicUrl`, plus records — [setup](#sso-login-oidc) |
| **… plus per-person repo permissions** | `ccx login` | key records (own scope) | add `authz.mode: codeHostMirrored` + attestations + a permission-check credential — [setup](#code-host-mirrored-authorization) |

**Why two static kinds?** The server resolves every shared token, including
distinct strings in the rotation set, to one identity. The audit log cannot
tell callers apart, and all callers share one rate-limit bucket (limits run
with defaults on every deployment). Unless you allocate a string per caller
and track who holds which, revoking one caller means rotating all of them.

Key records identify callers individually. The audit log shows each record's
id; each record has its own rate limit and repo scope, and you can revoke it
by deleting it. Your values store a `sha256:` hash rather than the secret.
Humans get the same per-person properties from SSO, with offboarding through
your IdP. A production deployment therefore uses records for machines; without
an IdP, records can also serve individual people until SSO is available.

The chart never mixes the two static credential kinds. Configure anything
beyond the shared token and a non-empty `secrets.apiTokens` becomes a rendering
error; the lane rule below lists the exact triggers.

**Authentication reference — `auth.mode`**

| Mode | What callers present | Notes |
|---|---|---|
| `apiKey` **(default)** | the shared token, **or** key records — never both | the server accepts a **set** of shared tokens, so rotation needs no downtime — procedure and one `existingSecret` caveat in [Operate](#operate) |
| `oidc` | a JWT from your IdP via `ccx login`; key records auto-enable alongside for machines (no extra switch) | needs your IdP to act as the **authorization server** — mint JWT access tokens for a dedicated audience. Not every product can: [sso.md's provider matrix](sso.md#which-recipe-applies-to-you) says which role yours plays and which recipe applies (login-only providers get an authorization server composed in front — same sign-in screen). Server-side setup: [SSO login (OIDC)](#sso-login-oidc) |
| `none` | nothing | local development only; warns loudly, never expose it |

**Authorization reference — `authz.mode`**

| Mode | What a caller sees |
|---|---|
| `indexScope` **(default)** | everything indexed. Your [index config repo](#index-config-repo) is the access-control authority — committing a repo to it *is* the access decision, so gate that repo accordingly |
| `codeHostMirrored` | only the repos that person can read on the code host; anything else is indistinguishable from a repo that does not exist. Requires `auth.mode: oidc` — see [Code-host-mirrored authorization](#code-host-mirrored-authorization) |

API-key records are deliberately never mirrored (a key has no code-host
identity) so each record's own `scope` governs it, and CI keeps working.

### The lane rule

Two config lanes, never blended — which one you're on decides
how you supply caller credentials:

- **The env lane** — `auth.mode` alone (`apiKey` or `none`) plus the bare
  `secrets.apiTokens`. The default, and what the quickstart below uses.
- **The file lane** — set anything richer (`mode: oidc`, an `auth.oidc` block,
  any `auth.apiKeys` record, or any value under the **top-level** `authz:` /
  `audit:` / `rateLimit:` blocks) and the chart renders the *whole* auth policy
  into one mounted config file. There, **`secrets.apiTokens` must be empty** (rendering fails otherwise) and `auth.apiKeys` records replace it. (The
  per-instance `codeHosts.<instance>.rateLimit` is an unrelated setting, a
  code-host API budget, and does **not** switch lanes.)
- **File-lane consequence — rate limiting must know your ingress.** The chart
  derives the client-IP extraction strategy from
  `queryServer.ingress.className`: automatic for `gce` (including the trusted
  GCLB ranges); `gce-internal` and `nginx` require
  `rateLimit.trustedProxyCidrs` (your proxy-only subnet / the actual ingress
  peer CIDRs); any other class needs `rateLimit.clientIpStrategy` set
  explicitly, or rendering fails.

The shared API token is therefore the **default, not a requirement** — every
decision-table shape except the shared-token row runs without one.

**Unauthenticated routes** (`GET`/`HEAD` only, none returning index data), if
you're writing a WAF rule or an allowlist: `/health`, `/openapi.json` (rationale
in [Verify the install](#verify-the-install)), and (under `oidc` only)
`/.well-known/oauth-protected-resource/mcp`, the discovery document an MCP client
reads *before* it has a credential. Swagger/ReDoc are not served at all.

## Prerequisites

- A Kubernetes cluster + `kubectl` and `helm` (v3.8+ for OCI).
- **Access to the images** — the private images `ghcr.io/cocoindex-io/ccx-{indexer,query-server}`
  (granted on request — typically a **pull token** we issue), or
  [relocate them into your own registry](#air-gapped--relocate-images). (The
  [Helm chart itself](https://github.com/orgs/cocoindex-io/packages/container/package/charts%2Fcocoindex-code-plus)
  is public.)
- A **CocoIndex Plus license key** (we issue it; **both** workloads need it — the
  query server's `grep` does too, though it only checks on the first `grep`
  call, not at boot). It is a long string beginning `key/`, validated against
  `api.keygen.sh` — so the cluster needs outbound HTTPS to that host, or an
  [offline-entitled license](#license-key) if it has no internet access.
- An **embedding-provider API key** — any
  [LiteLLM-supported model](https://docs.litellm.ai/docs/embedding/supported_embedding)
  (`OPENAI_API_KEY` for the default OpenAI model, or another provider's key).
- **A credential for callers to present to the query server.** In the chart's
  default `apiKey` mode that is an **API token you invent** — unlike the license
  and pull token above, we don't issue this one. An SSO deployment drops the
  shared token and authenticates people through your IdP instead (machines still
  carry a key record); key records can also stand alone, with no IdP. Which one
  you want changes what else you need, so decide before writing values:
  [Access](#access-authentication--authorization).
- **Source access** to the repos you index. Every code-host **instance** you
  index from — github.com, a GitHub Enterprise Server, gitlab.com, a
  self-managed GitLab — is one entry in the chart's **`codeHosts`** map,
  carrying the instance's `baseUrl`, its indexer credential as a **reference
  to a Secret you create**, and that instance's **config repo**
  ([format](#index-config-repo)) listing the repos to index there. A GitHub
  instance authenticates with a **GitHub App** — needs **Repository →
  Contents: Read-only** (Metadata: Read is automatic), must be **installed on
  the config repo and every repo you index** — via its **App ID** + a Secret
  holding the **PEM private key**. Two things that regularly trip people up:
  **creating an App does not install it** — installation is a separate step
  (App settings → *Install App*), and a created-but-uninstalled App looks
  complete on its settings page while the indexer gets 404s on every repo;
  and the install scope matters — **All repositories** means adding a repo
  later is just a config-repo commit, while **Only select repositories**
  additionally requires granting each new repo to the installation. A GitLab instance authenticates with a
  **token** (**read access**: `read_api` / `read_repository` on the same
  repos) held in a Secret. One deployment can span several instances at once.
- For production: an **external Postgres with pgvector 0.7.0 or newer** (0.8.0
  or newer recommended; e.g. Cloud SQL — enable the `vector` extension). See
  [pgvector version](#pgvector-version).

### Getting access

CocoIndex issues you two things when you are onboarded. Your CocoIndex
representative provides both; contact them to get set up.

- **The CocoIndex Plus license key** (`COCOINDEX_PLUS_LICENSE_KEY`, the
  environment variable both workloads read it from): a long string beginning
  `key/`. Where it goes: [License key](#license-key).
- **Image pull access**: a revocable **pull token** (GitHub-account read
  grants are possible case-by-case). The pull token is the whole credential:
  registry auth is HTTP Basic, so a username field must be *present*, but
  GHCR identifies you by the token alone — pair it with any non-empty
  username (convention: `ccx-pull`). Where it goes: the pull secret in the
  [quickstart](#quickstart-bundled-postgres-api-key-auth).

Nothing else is gated. The Helm **chart is public**: released `<X.Y.Z>`
versions are listed on its
[GHCR package page](https://github.com/orgs/cocoindex-io/packages/container/package/charts%2Fcocoindex-code-plus),
and `helm show values …` works with no login.

**Credentials at a glance** — every secret this deployment can require, and which
component holds it. The bottom four apply only if you enable that feature.

| Credential | Comes from | Held by → presented to | Enables |
|---|---|---|---|
| **CocoIndex Plus license key** | **we issue it** | indexer + query server → `api.keygen.sh` | running the software |
| **Image pull token** | **we issue it** | your cluster → GHCR | pulling the private images |
| **API token** | **you invent it** | CLI / CI / agents → query server | every query — see [Access](#access-authentication--authorization) |
| **API key record** `ccxk_<id>_<secret>` | you mint it; values keep only the hash | CI / agents (every caller, when no IdP) → query server | same, but attributable and revocable |
| **Embedding-provider key** | your model provider | indexer + query server → the provider | computing embeddings |
| **Code-host credential** — GitHub App id + PEM, or GitLab token | you create it at your code host | indexer → code host | reading the repos you index |
| **Postgres URLs** (passwords inline) — a writer and an internal DSN, plus an optional read-only one for the query server | you | both workloads → your database | the index store |
| *(agentic query)* **Completion-model key** | your model provider | **query server only** → the provider | `ccx ask` |
| *(`oidc`)* **IdP registrations** — an API/resource id and a public CLI client id | your IdP admin — recipes in [sso.md](sso.md) | `ccx login` → your IdP → query server | engineers signing in |
| *(`codeHostMirrored`)* **Permission-check credential** | you create it at your code host | **query server** → code host | checking each caller's repo access |
| *(`codeHostMirrored`, some topologies)* **Identity-mapping credential** — an enterprise PAT on the GitHub topologies that need one; on GitLab the admin `permissionCredential` token doubles for the lookup | you create it at your code host | **query server** → code host | joining an IdP identity to a code-host account |

Two that are genuinely easy to conflate:

- The **license key is issued to you** and validated against our service; the
  **API token is one you make up**, checked only by your own query server. Neither
  is the **pull token**, which your cluster uses solely to fetch images.
- The **indexer's** code-host credential reads repo *content*. The **query
  server's** permission-check credential (mirrored mode only) reads only
  *permissions*. By default they are the same GitHub App; see
  [Code-host-mirrored authorization](#code-host-mirrored-authorization) for when
  to split them.

### How credentials are referenced

Anything the chart never inlines is named as
`{ name, key }`, where `key` defaults to `private-key.pem` for App private keys,
`token` for tokens and PATs, `ca.crt` for CA bundles, and `hmac-key` for the
audit HMAC key. Every inline secret
group also accepts an `existingSecret` instead (see
[Chart configuration](#chart-configuration)); inside those, the data keys are
`COCOINDEX_PLUS_LICENSE_KEY` for the license and `CCX_API_TOKEN` for the API
tokens.

## Quickstart (bundled Postgres, API-key auth)

**First, create your [index config repo](#index-config-repo)** and point your
`codeHosts` entry's `configRepo` at it (below) — the indexer polls it on
startup and indexes nothing until it lists repos.

This path takes the chart's default access model, `apiKey` + `indexScope`
([Access](#access-authentication--authorization)): `secrets.apiTokens` below is a
shared API token **you invent here**, your engineers put it in `CCX_API_TOKEN`
([cli.md](cli.md)), and anyone holding it can search **everything you index**.
For company-IdP sign-in instead, read
[SSO login (OIDC)](#sso-login-oidc) before writing values.

Put your values in a gitignored `values-secret.yaml`:

```yaml
# values-secret.yaml — do not commit
imagePullSecrets: [{ name: ghcr-pull }]  # references the pull secret created below
embedding:
  model: text-embedding-3-small        # any LiteLLM model — pin one deliberately (see note below)
  secretEnv: { OPENAI_API_KEY: sk-REPLACE_ME }  # or COHERE_API_KEY / GEMINI_API_KEY / …
secrets:
  # Every placeholder in this block MUST be substituted — the embedding key
  # above included. The chart refuses to render while any of them still looks
  # like one. These two are opposites: the license key is the long `key/…`
  # string your rep ISSUED you; the API token is a strong secret you MAKE UP.
  cocoindexPlus: { licenseKey: "<your-license-key>" }
  # The bearer token every caller sends to the query server. A string, not a
  # list — it may pack several tokens (space/comma/newline-separated) so you can
  # rotate; a caller sends one of them. Generate one, don't hand-pick it:
  #   python3 -c 'import secrets; print(secrets.token_urlsafe(32))'
  apiTokens:     { tokens: "<your-token>" }
codeHosts:
  github.com:                          # one entry per code-host instance; the map key is the instance's identity
    provider: github
    baseUrl: https://github.com        # for GHES / self-managed GitLab: the instance root, e.g. https://github.example.com
    indexer:
      appId: "123456"
      privateKeySecret: { name: ccx-github-app }   # Secret created below; key defaults to private-key.pem
    configRepo: { owner: your-org, name: index-configs, gitRef: main, dir: configs }
```

Code-host credentials are **never inlined in values** — each `codeHosts` entry
*references* a Secret you create (a GitLab entry uses
`indexer: { tokenSecret: { name: … } }` instead of an App; a private-CA
instance adds `caBundleSecret`). The Helm **chart is public** — no login to
install it. The **images are private**, so the cluster needs a pull secret
built from the pull token (and its paired username) your rep issues:

```bash
# Namespace + a docker-registry secret so the cluster can pull the images
# (referenced by imagePullSecrets in values-secret.yaml above):
kubectl create namespace ccx
kubectl -n ccx create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io --docker-username=ccx-pull --docker-password=<pull-token>
  # any non-empty username works — GHCR identifies you by the token
# The GitHub App's private key, referenced by codeHosts.github.com above:
kubectl -n ccx create secret generic ccx-github-app \
  --from-file=private-key.pem=/path/to/github-app.private-key.pem
```

Install and verify:

```bash
helm install ccx oci://ghcr.io/cocoindex-io/charts/cocoindex-code-plus \
  --version <X.Y.Z> -n ccx -f values-secret.yaml

helm test ccx -n ccx                                   # GET /health
kubectl -n ccx port-forward svc/ccx-cocoindex-code-plus-query-server 8080:8080
# then, from a workstation (see cli.md):
CCX_SERVER_URL=http://127.0.0.1:8080 CCX_API_TOKEN=<your-token> ccx search "rate limiter"
```

The install NOTES print the exact service name + port-forward command.

## Index config repo

You choose which repositories to index in **config repos** you own. The
default layout has one config repo per code-host instance: each `codeHosts`
entry names its own (`configRepo: { owner, name, gitRef, dir }`; set in
[Chart configuration](#chart-configuration)). That repo lists the repositories
to index **from that instance**, so its maintainers control what gets indexed.
For one repo governing every instance, see [Central config repo](#central-config-repo).

The indexer reads **every config file** (`*.yaml`, `*.yml`, `*.json`) under
`dir` at `gitRef`, **recursively**, concatenates them, and re-polls on
`indexer.repoRefreshIntervalSeconds`. Add or drop repositories by committing
to the config repo; no redeploy is needed.

**Where to put the files — `configRepo.dir` is optional and defaults to the
repo root.** Two supported layouts:

- **A dedicated config repo** — leave `dir` unset and put the config files at
  the root.
- **A subfolder of a repo that has other content** — set `dir` (e.g.
  `dir: ccx-config`), which scopes the scan to that subtree.

Pick deliberately, because the scan takes **every** file with one of those
extensions under `dir`: at the root of a repo that also holds tooling files,
something like `.pre-commit-config.yaml`, `docker-compose.yml`,
`.github/workflows/ci.yml`, or `package.json` would be parsed as index config.
A file that doesn't parse makes the config refresh **fail closed** — the
indexer keeps the previously configured repo set and logs the error rather
than indexing a wrong set (one bad file pauses config changes for **all**
config repos until it's fixed; indexing of already-configured repos
continues) — so the symptom is "my config edits stopped taking effect", not
an outage or data loss. Use `dir` whenever the repo isn't dedicated.

Each file is a **list** of repo entries — or of
[groups](#groups-write-shared-fields-once) of them — written in YAML:

```yaml
# configs/acme.yaml — add as many config files as you like; they're merged
- repo_owner: acme
  repo_name: backend
  branches: main # regex over branch names (whole-name match)
  included_patterns: ["**/*.py", "**/*.md"]
  excluded_patterns: ["**/tests/**"]
  max_file_size: 262144 # bytes; skip files larger than 256 KiB

- repo_owner: acme
  repo_name: frontend
  branches: main|release/.* # main + every release/* branch
  tags: 'v\d+\.\d+' # and every vN.N tag

# GitLab subgroup namespace is preserved (in a GitLab instance's config repo)
- repo_owner: group/subgroup
  repo_name: service
  branches: main

- repo_owner: acme
  repo_name: legacy
  branches: main
  to_delete: true # drops this repo's rows from the index
```

**JSON keeps working.** All three extensions go through the same YAML parser,
and YAML is a superset of JSON — an existing `.json` config repo needs no
change, and those files can even take `#` comments and trailing commas without
being renamed. The one exception: YAML forbids tabs for indentation, so
**tab-indented** JSON has to be re-indented with spaces. A file that is empty,
or whose entries are all commented out, declares no repos rather than
erroring.

| Field | Req? | Meaning |
|---|---|---|
| `repo_owner` | **yes** | org / user (GitLab: full subgroup namespace, `/` kept) |
| `repo_name` | **yes** | repository name. Any case works for owner and name: users reach the repo whichever case their clone or `--repo` uses, and the spelling here is the one `ccx repos` shows |
| `branches` / `tags` | **one required** | **regex** ([`re.fullmatch`](https://docs.python.org/3/library/re.html#re.fullmatch)) selecting refs to index — a plain `"main"` matches exactly that ref; the repo is indexed at every matched ref |
| `included_patterns` / `excluded_patterns` | default: all files | file globs (e.g. `**/*.py`) to include / exclude |
| `max_file_size` | default: `indexer.maxFileSizeBytes`, else 4 MiB | **bytes**; files whose contents exceed it aren't indexed. Set it per repo to skip big blobs you'd rather not pay to embed. Wins over the chart-wide default. **Max 8 MiB** — a larger value is rejected at parse time (see below) |
| `large_files` | default: `indexer.largeFiles`, else `source` | what to do with files over 1 MiB: `source` indexes the ones that look hand-written, `all` every file up to `max_file_size`, `none` skips them all (see [File size limits](#file-size-limits)). Wins over the chart-wide default |
| `to_delete` | default `false` | `true` removes the repo's rows on the next poll |
| `code_host` | central config repos only | which `codeHosts` instance the repo lives on — see [Central config repo](#central-config-repo) |
| `repos` | — | makes the item a **group**: a list of entries (or groups) that inherit the item's other fields — see [Groups](#groups-write-shared-fields-once) |

An entry's **provider and instance come from the config repo that declares
it**, through the `codeHosts` entry that owns the repo. Entries carry neither:
setting `provider` or `instance` is rejected. In a central config repo,
`code_host` selects the instance instead.

Config parsing fails before indexing for a bad regex, an entry missing both
`branches` and `tags`, an unknown field (such as the typo `excluded_pattern`),
an `included_patterns` / `excluded_patterns` value that isn't a list of glob
strings, or a glob that doesn't compile. Each error names the file and entry
position (`configs/acme.yaml: entry #1 > repos entry #3`); a value inherited
from a group is one level up that path.

### Groups: write shared fields once

An item with a `repos` key is a **group**. Its other fields are inherited by
every entry (or group) listed under it, so a fleet-wide exclude list, or a
`branches: main`, is written once per file instead of once per entry:

```yaml
# configs/acme.yaml
- excluded_patterns:
    - "**/{vendor,vendors,Vendor,Vendors,node_modules}/**"
    - "**/{.env,.env.local,.env.*.local}"
  repos:
    - repo_owner: acme
      branches: main
      repos:
        - repo_name: backend
        - repo_name: payments
          excluded_patterns: ["!**/vendor/acme-internal/**"] # kept; the rest of vendor/ is still dropped
    - repo_owner: acme-web
      excluded_patterns: ["**/dist/**"]
      repos:
        - repo_name: site
          branches: main|release/.*
```

The rules:

- **The nearer value wins** for every inherited field except
  `excluded_patterns`, which **accumulate**: an entry's effective list is the
  group's patterns followed by its own. A path matched by any `!` pattern is
  indexed, whichever exclude matched it, so an entry takes a path back with
  `!`. There is no un-setting an inherited value (`null` is the same as
  leaving the field out); set another value instead.
- **After inheritance an entry needs `repo_owner`, `repo_name`, and
  `branches` or `tags`.** Everything else is optional, as before. A file
  without any `repos` key is a plain list of entries, exactly as above.
- **A group does not span files.** With several config files, repeat the
  fleet group in each.
- **Every field inherits**, including `to_delete`: a group with
  `to_delete: true` drops every repo under it.
- **A change takes effect on the next poll**, with no redeploy. Each repo
  whose effective patterns changed is walked again once, and files that are
  now excluded leave the index.

Two facts about exclude patterns, worth knowing when writing a fleet list:

- `**/node_modules/**` excludes every file beneath the directory, at any
  depth, and `!` works anywhere under it. The directory is still listed by
  the walk, but no file content is fetched, so nothing is embedded or stored.
- `**/node_modules` with no suffix also prunes the directory from the walk,
  which is cheapest, but a `!` with wildcards cannot reach inside a pruned
  directory. Prefer the `/**` form in a fleet list; add the bare form only for
  trees nobody will take back.

### File size limits

Every repo has a maximum indexed file size. It defaults to **4 MiB** of
decoded text and has a hard ceiling of **8 MiB** (the largest file `ccx show`
renders): `max_file_size` above the ceiling is **rejected** at config-parse
time rather than quietly clamped. A file under the limit is indexed whole,
however many lines it has; `ccx read-file` reads it in windows of 5 000 lines
and 1 MiB. Lower the limit (per repo, or fleet-wide via
`indexer.maxFileSizeBytes`) when a repo carries big blobs you don't want to
spend embedding budget on. On GitHub the oversized file is skipped **before it
is downloaded**, so the saving covers API quota as well as embedding and
storage.

**Files over 1 MiB are indexed only when they look hand-written.** A file that
large is usually generated, vendored or minified, and size alone cannot tell a
30 000-line source file from a protobuf output. Before it indexes a file over
1 MiB, the indexer checks that none of these holds:

- the repo's root `.gitattributes` marks it `linguist-generated` or
  `linguist-vendored`;
- it sits under a vendored directory (`vendor/`, `third_party/`,
  `node_modules/`, `dist/`, …), is a lockfile (`package-lock.json`,
  `Cargo.lock`, `yarn.lock`, …) or has a generated-file name (`*.min.js`,
  `*.pb.go`, `*_pb2.py`, `*.generated.*`, …);
- its first 2 KiB carry a generated-code header (`DO NOT EDIT`,
  `@generated`, `Code generated by`, …);
- it is minified: the indexer recognizes its type (`.js`, `.css`, `.json`,
  `.cs`, …) and it holds under one line per KiB, a mean line over 1 KiB.
  Long lines alone do not count, and a file whose type the indexer does not
  recognize (a `.txt` listing) is never judged minified.

A large file whose type the indexer does not recognize (a text listing, a
dump) keeps its text for `read-file`, `show` and `grep --text` but is not
embedded for search. The policy is `large_files` per repo,
`indexer.largeFiles` fleet-wide:

| `large_files` | Files over 1 MiB |
|---|---|
| `source` (default) | indexed when they look hand-written, by the rules above |
| `all` | every file up to `max_file_size` is indexed like a small one — for a hand-written file the rules reject (a `DO NOT EDIT` warning in a top-of-file comment, say) |
| `none` | never indexed — the behaviour of releases before 0.1.76 |

Three behaviors worth knowing, shared with `included_patterns` /
`excluded_patterns` and with binary and Git LFS files:

- **Skipped files still appear in file listings.** The index mirrors each
  ref's full tree, so `ccx find-files` / the `find_files` tool still show the
  file — only its *contents* are missing. Reading one says **why**: `ccx
  read-file` on a skipped file answers `is not indexed: 9,437,184 bytes (9.0
  MiB), over this repo's 4,194,304-byte limit (max_file_size); read it from
  your checkout`, or names the rule that classified it as generated. `ccx
  find-files --not-indexed` lists every such file of a ref with its reason.
- **Searches say when a ref has skipped files.** An empty `ccx grep`, `defs`,
  `refs` or `search` over a ref with skipped files, or one whose `--path`
  names a skipped file, prints one warning saying how many files are not
  indexed and why, so an empty answer is never mistaken for proof of
  absence. The indexer's log line for each walk carries the same counts.
- **Changing the limit or the policy takes effect on the next poll.**
  Lowering the limit drops the now-oversized files' contents from the index;
  raising it indexes them. No reindex or restart is needed, but the repo is
  re-walked: the next pass parses every file again, reading each from the
  index's own copy rather than the code host, and embeds only the files the
  new setting admits. Changing `indexer.maxFileSizeBytes` or
  `indexer.largeFiles` re-walks every repo that doesn't set its own value.
  See [What a settings change redoes](#what-a-settings-change-redoes).

Two kinds of file are never indexed, at any size:

- **Binary files** — images, archives, compiled artifacts.
- **Files stored in [Git LFS](https://git-lfs.com).** The git blob of an
  LFS-tracked file is a short text pointer to the file, not the file. The
  indexer recognizes the pointer by its format and skips it; it does not
  download the file from LFS storage. You don't need `excluded_patterns` to
  keep LFS pointers out of the index.

## Central config repo

If your organization prefers **one config repo governing every code host**,
mark one instance's config repo `scope: central`:

```yaml
codeHosts:
  github.com:
    provider: github
    baseUrl: https://github.com
    indexer: { appId: "12345", privateKeySecret: { name: ccx-github-app } }
    configRepo:
      owner: acme
      name: index-configs
      dir: configs
      scope: central # ← this repo's entries may name ANY instance below
  ghes:
    provider: github
    baseUrl: https://ghes.example.com
    indexer: { appId: "7", privateKeySecret: { name: ccx-ghes-app } }
    # no configRepo — an index target only, declared from the central repo
```

Entries in a central config repo pick their instance with **`code_host`**,
whose value is a **`codeHosts` map key** (not a URL). An entry without
`code_host` belongs to the instance hosting the config repo, so naming it
explicitly everywhere keeps a central repo uniform:

```yaml
- repo_owner: acme
  repo_name: backend
  branches: main
  code_host: github.com

- repo_owner: infra
  repo_name: deploy-tools
  branches: main
  code_host: ghes
```

Notes:

- **Governance:** whoever can merge to the central config repo controls what
  gets indexed (and thus what becomes searchable) across **every** instance
  its entries name. That is the point of the layout; set `scope: central`
  only when that review model is what you want. (With per-instance repos,
  each instance's owners govern only their own exposure.)
- **Credentials are unchanged:** the central repo's host only needs read
  access to that one repo; each instance's own `indexer` credential still
  reads the repos it indexes.
- **Mixing is fine:** some instances can keep their own (default,
  instance-scoped) config repos alongside a central one. A repo declared by
  **two** config repos is an error — the indexer pauses config changes and
  logs both declaring repos until you remove one.
- **Moving an entry between config repos** (e.g. migrating to a central
  repo): remove it from the old repo, wait one poll cycle, then add it to the
  new one. Adding before removing trips the duplicate error above (nothing
  breaks — config changes just pause until it's resolved); the brief absence
  re-indexes that repo, which is much cheaper than a cold index thanks to
  warm caches.
- An instance-scoped config repo (the default) **rejects** `code_host` — the
  error points at the `scope: central` setting.
- `code_host` is set once per [group](#groups-write-shared-fields-once) when
  every repo under it lives on the same instance.

## Chart configuration

These are the **Helm chart** values (which repos to index lives separately, in the
[index config repo](#index-config-repo) above). Set them inline (above) or via
`--set`; the chart's `values.yaml` documents every field
(`helm show values oci://ghcr.io/cocoindex-io/charts/cocoindex-code-plus --version <X.Y.Z>`).
The **Req?** column says what you must supply: **yes** = no workable default,
provide it; **default** = sensible default, leave alone unless noted;
**if prod** / **optional** = only for that path.

| Area | Keys | Req? | Notes |
|---|---|---|---|
| **License** | `secrets.cocoindexPlus.{licenseKey,existingSecret}` | **yes** | runtime license, wired to both workloads — see [License key](#license-key) |
| **Embedding** | `embedding.secretEnv` / `existingSecret`, `embedding.model`, `embedding.env` | **yes** (credential) | `model` defaults to `text-embedding-3-small`; the provider key has no default. **Pin the model version and keep it fixed:** query vectors are only comparable to index vectors from the same model, so changing `embedding.model` (or pointing at an endpoint that swaps models underneath) requires a full reindex — treat a model change as a deliberate operation: update the value, then rebuild the index |
| **API tokens** | `secrets.apiTokens.{tokens,existingSecret}` | **env lane only** | the shared API token the server accepts and the CLI sends. Required on the **env lane** (`auth.mode: apiKey` with nothing richer set) — empty there means every request is rejected. **Must be empty on the file lane** ([The lane rule](#the-lane-rule)), where rendering fails otherwise and `auth.apiKeys` records replace it. See [Access](#access-authentication--authorization) |
| **Code hosts** | `codeHosts.<instance>.{provider,baseUrl,indexer,configRepo,caBundleSecret,rateLimit}` | **yes** | one entry per code-host instance (github.com, GHES, gitlab.com, self-managed GitLab — a deployment can span several). `indexer` holds the credential as a **Secret reference** (`appId` + `privateKeySecret` for GitHub; `tokenSecret` for GitLab); `configRepo` names that instance's [index config repo](#index-config-repo) (optional if a [central config repo](#central-config-repo) declares this instance's repos; `scope: central` marks the central one); `caBundleSecret` supplies a private/corporate CA (PEM); `rateLimit` overrides the per-instance API budget. The **map key is the instance's frozen identity** — part of every repo's index identity, so renaming it means a full reindex; `baseUrl` is the mutable connection address |
| **Extra env** | `indexer.extraEnv`, `queryServer.extraEnv` | optional | verbatim `EnvVar` entries (`name` with `value` or `valueFrom`) appended to the container's env — for overriding what the image pins, such as the allocator's `MALLOC_ARENA_MAX` while measuring memory ([Indexer memory sizing](#indexer-memory-sizing)); a product setting has its own value |
| **Local config lane** | `localConfig.{checkout,gitRef,dir}` + `indexer.{extraVolumes,extraVolumeMounts}` | optional | config for locally-mounted (`local_path`) repos, read from an operator-mounted checkout; omit unless you index local checkouts |
| **Images** | `images.{indexer,queryServer}.{repository,tag,pullPolicy}`, `imagePullSecrets` | default | default to the published GHCR images at the chart version; override `repository` for a [mirror](#air-gapped--relocate-images) |
| **Auth** (who may call) | `auth.mode` (`apiKey` / `oidc` / `none` dev), `auth.apiKeys`, `auth.oidc` | default (`apiKey`) | never expose with `none`; `oidc` = company-IdP SSO for engineers; `auth.apiKeys` = attributable, individually revocable key records — usable **with or without** `oidc`, and distinct from the shared `secrets.apiTokens` above. See [Access](#access-authentication--authorization), [SSO login (OIDC)](#sso-login-oidc), and [sso.md](sso.md) for provider recipes |
| **Authz** (what they see) | `authz.mode` (`indexScope` / `codeHostMirrored`), `authz.attestations`, `authz.codeHosts.<instance>.{identityMapping,mappingClaim,permissionCredential,identityMappingCredential,approvedOrgs}` | default (`indexScope`) | `indexScope` = every authenticated caller reads everything indexed; `codeHostMirrored` mirrors each signed-in engineer's real code-host permissions and requires `auth.mode: oidc`, operator attestations, and **an `authz.codeHosts` block for every registry instance** (`identityMapping: publicOnly` declares one with no linkage to mirror). The credentials here are **Secret references projected into the query server only** — separate from the indexer's, though the same GitHub App by default. See [Code-host-mirrored authorization](#code-host-mirrored-authorization) |
| **Audit** (what the log keeps) | `audit.{freeText,hmacKeySecret,logResultPaths}` | default (`freeText: redact`) | the field policy of the query server's audit stream. `freeText` covers all caller free text (queries, grep patterns, path globs, paths, symbol names): `redact` (default), `hmac` (keyed digests; requires `hmacKeySecret`) or `plain` (development only). `logResultPaths` (default `false`) adds result-derived paths and refs. Any value here moves auth onto the [file lane](#the-lane-rule). Details: [security.md](security.md#caller-free-text-is-redacted-by-default) |
| **Database** | `database.bundled.enabled`, `database.{target,internal}.{url,existingSecret,schema}`, `database.provisioning.adminExistingSecret` | default (bundled) / **if prod** | bundled Postgres for test; external (Cloud SQL) for prod, with a one-time role setup you run once or hand to the chart via `provisioning.adminExistingSecret` — see [Production Postgres](#production-postgres-cloud-sql--external) |
| **DB memory** | `database.bundled.{sharedBuffers,effectiveCacheSize,shmSize}` | default (1GB / 2GB / 256Mi) | size `sharedBuffers` ≈ your vector-index set so searches stay in memory — see [Postgres memory sizing](#postgres-memory-sizing) |
| **DB slow-statement plans** | `database.bundled.autoExplainMinDuration` | default (`5s`) | plans of statements slower than this go to the Postgres log (`auto_explain`, plan only); `""` disables — see [Postgres memory sizing](#postgres-memory-sizing) |
| **DB JIT and slots** | `database.bundled.{jit,maxConnections}` | default (`false` / `200`) | the bundled Postgres runs with `jit=off` (PostgreSQL's JIT cost every semantic search 20–700 ms of compilation for a six-row plan) and 200 connection slots: the indexer holds up to ~70, each query-server replica up to `queryServer.dbPoolMaxSize`. On an external database set `jit=off` and `max_connections` on the instance |
| **Query-server pool** | `queryServer.dbPoolMaxSize` | default (`32`) | Postgres connections one query-server pod may hold; a search holds one only for its statements, never during the embedding call. Keep it at or above a quarter of `maxConcurrentRequests` (the server warns below that) |
| **Search recall** | `queryServer.searchHnswEfSearch` | default (`100`) | pgvector's `hnsw.ef_search` for semantic search: how many candidates the vector index keeps while it walks its graph. An integer from 1 to 1000; the query server refuses to start on any other value, naming this setting. A larger list finds nearest chunks a smaller one can miss, for index-scan time roughly in proportion. Raise it (for example to `200`) if searches leave out chunks that clearly answer the query. A search whose `--path` or `--lang` filters select at most 2,000 chunks is ranked exactly and does not use it |
| **Query server** | `queryServer.{replicaCount,service,ingress,publicUrl,mcpExtraAllowedOrigins,shutdownDelaySeconds,autoscaling,resources}` | default | scaling + exposure (ingress off by default); `publicUrl` = the deployment's public origin — see [Exposing the query server](#exposing-the-query-server) for the `/mcp` Origin rules; `shutdownDelaySeconds` (default 10) = how long a pod keeps serving after it is marked for deletion — see [Rollouts and pod shutdown](#rollouts-and-pod-shutdown) |
| **CLI policy** | `queryServer.cli.{minVersion,installCommand}` | optional | what the server tells developers' `ccx` about upgrading: `minVersion` raises the oldest CLI it accepts (older ones get `HTTP 426` naming the upgrade; it can only raise the release's own floor), `installCommand` is the command every upgrade line names, `{version}` filled in — set it when developers install from a private package index. See [rollout.md](rollout.md) |
| **Refresh** | `indexer.refreshIntervalSeconds`, `indexer.repoRefreshIntervalSeconds` | default (300s) | poll cadences |
| **File size** | `indexer.maxFileSizeBytes` | default (4 MiB) | largest file to index, in bytes, for repos that don't set their own `max_file_size`. The ceiling is 8 MiB — a larger value is rejected at startup. See [File size limits](#file-size-limits) |
| **Large files** | `indexer.largeFiles` | default (`source`) | files over 1 MiB: `source` indexes the ones that look hand-written, `all` every file up to the size limit, `none` skips them all, for repos that don't set their own `large_files`. See [File size limits](#file-size-limits) |
| **Files in flight** | `indexer.maxFilesInFlight`, `indexer.maxBytesInFlight` | default (256 files, 64 MiB) | how many files, and how many bytes of source, the indexer works on at once, from parsing until their last chunk is embedded. Lower them if a first pass runs out of memory — see [Indexer memory sizing](#indexer-memory-sizing) |
| **Symbol index** | `indexer.symbolIndex.{enabled,maxFilesPerGitRef,maxIrBytesPerGitRef,resolveTimeoutSeconds,reuseMaxAgeSeconds,maxConcurrentResolves}` | default (on; 50 000 files / 1 GiB per ref; 30 min per resolve; files re-checked daily; one symbol step at a time) | the graph behind `ccx defs`/`refs`. Unset keys use the indexer's own defaults. **`enabled: false` reclaims the storage rather than pausing** — re-enabling re-extracts everything; see [Symbol index](#symbol-index) |
| **Timeouts & load** | `queryServer.{requestDeadlineSeconds,maxConcurrentRequests}`, `queryServer.ingress.timeoutSeconds` | default (60 / 64 / 75) | the server's per-request deadline and admission cap, and the ingress budget — see [Timeout chain](#timeout-chain) |
| **Agentic query** | `agentQuery.{enabled,model,reasoningEffort,selectorReasoningEffort,effort.*,contextWindowTokens,maxOutputTokens,maxConcurrentRequests,maxConcurrentRequestsPerPrincipal,busyRetryAfterSeconds,maxConcurrentModelCalls,modelCallTimeoutSeconds,grepCallBudgetSeconds,dailyBudget,secretEnv,existingSecret,schema,cache.*}` | default (**off**) | `ccx ask` / MCP `ask_codebase`. **Enabling sends questions and read source snippets to your model provider** — `model` is then required, and some models need `reasoningEffort` set to use tools at all. Requires a larger `queryServer.ingress.timeoutSeconds` (the chart enforces it). See [Agentic query](#agentic-query) |

### Secrets: inline or existingSecret

Every secret group accepts an
`existingSecret` (name a pre-created k8s Secret — e.g. from your secret manager via
External Secrets/CSI) instead of an inline value. Prefer that in production.

### License key

The key your rep issues is a long string beginning `key/`. Set it as
`secrets.cocoindexPlus.licenseKey`, or hand the chart a Secret you created with
`existingSecret` (data key `COCOINDEX_PLUS_LICENSE_KEY`).

**The license is validated against `api.keygen.sh`** (at startup in the
indexer, and on the first `grep` call in the query server) so the cluster
needs outbound HTTPS to that host. Allow it in your egress policy alongside your
code host and embedding provider. If your deployment cannot reach the internet
at all, ask us for an **offline-entitled license** — it is a different license
issued for exactly that case, and it validates without any network access.

**How often.** The engine keeps the signed answer on the container's local
disk and reuses it for 24 hours, so a process that restarts within a day on
a host that keeps its filesystem makes no request. A Kubernetes container
starts with an empty filesystem, so in a cluster each container start still
validates once; a running pod never re-validates. To change the interval, set
`COCOINDEX_PLUS_LICENSE_REVALIDATE_AFTER` (seconds; `0` validates at every
start) through `indexer.extraEnv` and `queryServer.extraEnv`. The trade-off
is how quickly a license we suspend or revoke stops working on a host that
has already validated it: at most the interval.

**Keep it on one line.** The key is a single unbreakable token, so a YAML form
that wraps it (`|-`, `>-`) puts a newline or a space *inside* the value and
breaks it. Whitespace around the key is trimmed, so a trailing newline (from
`kubectl create secret generic --from-file`, say) is fine.

**If the indexer exits at startup with a license error**, check the value that
actually reached the container rather than the one in your values file. A bad
license fails the two workloads *differently*: the indexer dies at startup, while
the query server starts fine and fails later, when a `grep` query needs the
licensed engine — so check it there too (swap `-indexer` for `-query-server`):

```bash
kubectl -n ccx exec deploy/ccx-cocoindex-code-plus-indexer -- \
  sh -c 'printf "[%s] %s chars\n" "$(printf %.4s "$COCOINDEX_PLUS_LICENSE_KEY")" "${#COCOINDEX_PLUS_LICENSE_KEY}"'
```

That reveals only the first four characters and the length — enough to identify
a bad value without exposing a good one. Expect `[key/]` and a few hundred
characters; `[<you]` or `[REPL]` means a quickstart placeholder was never
substituted, and a much shorter length means a truncated copy.

An error saying the key does not *exist* means the license service did not
recognize the value sent to it. If the check above looks right, send us exactly
that line and we will check the issuance. An error about reaching
`api.keygen.sh` is an egress problem, not a key problem.

### Production Postgres (Cloud SQL / external)

Disable the bundled DB and point at your own (with `pgvector` enabled). There are
two logical DBs: **target** holds the vector index; **internal** holds CocoIndex's
own bookkeeping state. They can share one Postgres instance via separate schemas
(`ccx` / `ccx_internal`) — but the single `ccx-db` secret must then hold **both**
keys (`CCX_TARGET_DB_URL` **and** `CCX_INTERNAL_DB_URL`):

```yaml
database:
  bundled: { enabled: false }
  target:   { existingSecret: ccx-db }   # key CCX_TARGET_DB_URL (full URL incl. password)
  internal: { existingSecret: ccx-db }   # key CCX_INTERNAL_DB_URL
```

**Give the query server its own role** (recommended for production): the
indexer needs the writer credential; the query server reads the index and
writes only the schemas it owns (the agentic query's, and usage analytics'),
never the index. Name roles after what connects — `cocoindex_server` is the
chart's bundled default and the name in the example. Create it with read on
everything:

```sql
CREATE ROLE cocoindex_server LOGIN PASSWORD '…';
GRANT pg_read_all_data TO cocoindex_server;   -- covers current and future tables
```

and point `database.target.queryUrl` (or `queryExistingSecret`, key
`CCX_TARGET_DB_URL`) at its DSN. Left unconfigured on an external DB, the
query server falls back to the writer credential. Also run
`CREATE EXTENSION pg_prewarm;` and `CREATE EXTENSION pg_trgm;` at
provisioning (see [Postgres memory sizing](#postgres-memory-sizing) and
[Text search index](#text-search-index)).

**Then run the one-time role setup** — two statements, once, as the database
admin. They are everything a deployment ever needs in the database beyond the
roles themselves: every schema a feature adds (the agentic query's, and usage
analytics') is created at startup by the component that owns it. Here and in
every other guide, the statements use the chart's default role names —
`cocoindex_server` for the role the query server connects as (created
above) and `cocoindex` for the role the indexer connects as — and `<db>`
for your database; substitute your own names:

```sql
GRANT CREATE ON DATABASE <db> TO cocoindex_server;  -- it creates the schemas it owns
GRANT cocoindex_server TO cocoindex;                -- the indexer inherits them
```

The query server owns and creates the schemas it writes; the indexer, a
member of the query role, writes its own tables into them; and the query role
never gains write on the index schemas. A component that starts without these
fails loudly and prints exactly these two statements with your real names.
Prefer to have the chart apply them? Put an admin DSN (a role that owns the
database) in a Secret under the key `CCX_ADMIN_DB_URL` and name it in
`database.provisioning.adminExistingSecret`: a Helm hook then runs the two
statements before every install and upgrade, reading the role names from
your workload DSNs (which must be `existingSecret`s). The **bundled**
Postgres needs none of this — its first init creates the role with these
grants, and the same hook re-applies them before every upgrade.

> **Cloud SQL trap — the server role is not confined to its schemas by
> default.** A user created with `gcloud sql users create` (or the Cloud SQL
> console) is automatically granted **`cloudsqlsuperuser`**, which holds
> CREATE on the `public` schema and more. The grants above then do *not*
> bound the role — it can still write outside its own schemas. After
> creating it, revoke the inherited role:
>
> ```sql
> REVOKE cloudsqlsuperuser FROM cocoindex_server;
> ```
>
> Verify with a connection as that role — `CREATE TABLE public.t(i int);`
> must fail with *permission denied for schema public*:
>
> ```sql
> SELECT ARRAY(SELECT b.rolname FROM pg_auth_members m
>   JOIN pg_roles b ON m.roleid = b.oid WHERE m.member = r.oid)
> FROM pg_roles r WHERE r.rolname = 'cocoindex_server';   -- expect {pg_read_all_data}
> ```

#### pgvector version

The index stores its embeddings as `halfvec`, so ccx needs **pgvector 0.7.0
or newer**; 0.8.0 or newer is recommended (see
[Postgres memory sizing](#postgres-memory-sizing)). The bundled Postgres
image already ships a current pgvector.

**Keep the server's pgvector in step with the database's extension.** Two
versions are involved: the one this database's `vector` extension records,
and the one installed on the database server. When the server's is older,
every new connection fails on the index's embeddings. This happens when a
distribution package is installed or updated over a newer build (Ubuntu
24.04's `postgresql-16-pgvector` is 0.6.0). To prevent it:

- install pgvector from the PostgreSQL project's own packages
  (apt.postgresql.org / yum.postgresql.org) at 0.8 or newer, or
- if you build pgvector yourself, hold the distribution package
  (`apt-mark hold postgresql-16-pgvector`) so an unattended update cannot
  replace your build.

To compare the two, run in the target database:

```sql
SELECT extversion FROM pg_extension WHERE extname = 'vector';               -- the extension's
SELECT default_version FROM pg_available_extensions WHERE name = 'vector';  -- the server's
```

The second must not be older than the first.

**What ccx does when they disagree.** The query server and the indexer check
every database connection they open:

- At startup, either one refuses to start and logs the reason: the versions
  it found and the fix.
- A running query server answers each affected request with `HTTP 503` and
  error code `pgvector_unavailable`, with the same reason. The CLI prints it as
  `[pgvector_unavailable] …`.
- The fix is to install pgvector at the extension's version or newer on the
  database server. If the extension itself is older than 0.7.0, also run
  `ALTER EXTENSION vector UPDATE;` in the target database. Connections opened
  after that load the new library, so a running query server recovers by
  itself and a stopped component starts on its next restart.

### Database TLS

*(Applies to releases from **0.1.20**. Earlier releases could not negotiate
TLS on the internal state connection at all — if you run one, upgrade, or see
that release's guide.)*

Every database connection follows **libpq semantics**, so a DSN written for
`psql` behaves identically here:

| `sslmode` | Encrypted | Chain verified | Hostname verified |
|---|---|---|---|
| `disable` | no | — | — |
| `prefer` (default) | if offered | no | no |
| `require` | yes | **no** | no |
| `verify-ca` | yes | yes | **no** |
| `verify-full` | yes | yes | yes |

Recommendations:

- **Managed Postgres (Cloud SQL, RDS, …) uses a provider CA that is not in
  system trust stores** — download it and use
  `sslmode=verify-ca&sslrootcert=<mounted-path>`. `verify-ca` rather than
  `verify-full` because you typically dial the instance **by IP** while its
  certificate names the instance. Mount the CA into the indexer Pod via
  `indexer.extraVolumes`/`extraVolumeMounts` and point `sslrootcert` at the
  mounted path.
- **`require` encrypts but does not authenticate the server** (that is
  libpq's behaviour too). Acceptable inside a private VPC; prefer
  `verify-ca` when the path matters.
- **Don't rely on `prefer`**: against a server that permits plaintext it
  silently falls back to an unencrypted connection that *looks* like
  success. Enforce TLS server-side (Cloud SQL `ENCRYPTED_ONLY`, RDS
  `rds.force_ssl=1`) and state your `sslmode` explicitly.

Two certificate rules inherited from our TLS stack (rustls), which differ
from `psql`/OpenSSL:

1. **A self-signed server certificate cannot be verified**, even by pointing
   `sslrootcert` at that same file — the CA must be a *separate* certificate
   that signed the server's. Managed providers already work this way.
2. **Certificates must carry a SAN**; there is no fallback to the legacy CN
   field. A CN-only certificate fails `verify-full` (though `verify-ca`
   still works).

### Cloud SQL on GKE

Two supported ways to connect, both keeping the instance `ENCRYPTED_ONLY`:

- **Direct with a verified certificate (simplest):** fetch the instance CA
  (`gcloud sql instances describe <instance>
  --format='value(serverCaCert.cert)'`), put it in a Secret, mount it via
  `indexer.extraVolumes`, and use
  `sslmode=verify-ca&sslrootcert=<mounted-path>` in the indexer DSNs (the
  query-server DSN can do the same or use `require`).
- **Cloud SQL Auth Proxy sidecar:** set `database.cloudSqlProxy.enabled:
  true` + `instanceConnectionName`, authenticate via Workload Identity (a
  GSA with `roles/cloudsql.client` named in `serviceAccount.annotations`),
  and point the indexer DSNs at `127.0.0.1:5432?sslmode=disable` (in-Pod
  loopback; the proxy encrypts everything leaving the Pod). Choose this when
  you prefer IAM-authenticated database access or don't want to manage the
  CA file. *IAM changes take minutes to propagate — if the proxy logs a 403
  on `iam.serviceAccounts.getAccessToken`, restart the Pod.*

### Postgres memory sizing

Semantic search is memory-bound: each indexed repo's vector (HNSW) index must be
resident in Postgres's buffer cache, or a cold search reads hundreds of MB from
disk and the first query after a restart or idle period can take tens of
seconds. Rules of thumb:

- **Bundled Postgres:** set `database.bundled.sharedBuffers` (default `1GB`) to
  roughly the total size of your vector indexes — budget **~2.5 KB per indexed
  chunk** (e.g. a 170k-chunk repo ≈ 450 MB), and `effectiveCacheSize` (default
  `2GB`) to roughly the pod's memory. `sharedBuffers` + `shmSize` count against
  the pod, so set `database.bundled.resources` accordingly.
- **External / Cloud SQL:** set the `shared_buffers` / `effective_cache_size`
  flags on the instance with the same sizing.
- **pgvector 0.8.0 or newer** on an external database (0.7.0 is the minimum,
  see [pgvector version](#pgvector-version)): the query server uses
  its iterative HNSW scans so a search scoped by `paths`, `languages` or a ref
  still fills `top_k` results. On an older pgvector a scoped search can
  return fewer results (the server logs this once at its first search).
- **Slow-statement plans:** the bundled Postgres loads `auto_explain` and
  writes the plan of any statement slower than
  `database.bundled.autoExplainMinDuration` (default `5s`; set `""` to
  disable) to its log — `kubectl logs` on the postgres pod. Include those
  lines when you report a slow search. On an external database set
  `shared_preload_libraries=auto_explain` and `auto_explain.log_min_duration`
  on the instance for the same effect.
- The query server also **pre-warms** every vector index into the database
  cache at startup (best-effort), so a freshly started server doesn't serve a
  slow first search. It needs the **`pg_prewarm` extension provisioned at DB
  setup** — the bundled Postgres does this on first init; on an external
  database run `CREATE EXTENSION pg_prewarm;` once as the provisioning user
  (the query server itself never runs DDL, and just skips prewarm with a log
  hint when the extension is absent).

### Text search index

`ccx grep --text` narrows its scan by the literal text in the pattern. With
the **`pg_trgm` extension** in the database, the indexer keeps a trigram index
on every indexed file's text, and a pattern with a distinctive literal reads
only the files holding it: milliseconds, where a scan of every file in the
ref costs about two seconds per gigabyte of text (five times that for a
case-insensitive pattern). Without the extension `ccx grep --text` works and
scans, and the indexer logs `pg_trgm extension not installed` at startup with
the statement to run.

- **Bundled Postgres** creates the extension on first init. A bundled volume
  from before v0.1.59: run `CREATE EXTENSION pg_trgm;` once in the bundled
  database as its superuser.
- **External / Cloud SQL:** run `CREATE EXTENSION pg_trgm;` once as the
  provisioning user, with the other extensions
  ([Production Postgres](#production-postgres-cloud-sql--external)). Neither
  workload credential creates extensions.
- **The indexer builds the index at the end of its first pass after it finds
  the extension** (restart the indexer after installing it on a running
  deployment) at about 100 seconds per gigabyte of indexed text, and
  maintains it as files change. Budget about **8% of the indexed text's
  size** in disk for the index. Writing a file's text costs about twenty
  times more with the index than without, a small share of a pass.

### Indexer memory sizing

The indexer needs the most memory during a **first pass**: a repository's
initial build, a branch or tag newly added to a repository's `branches` /
`tags` (the content it does not share with the refs already indexed is a
first pass of its own), and the one-time re-walk that some upgrades trigger
(their [upgrade](upgrade.md) entry says so). Later passes read only what
changed, except for the symbol step below.

A first pass has two peaks. Set `indexer.resources.limits.memory` to the
larger of the two, or above. One ref's walk ends before its symbol step
starts, but on a deployment with several repositories one repository's
symbol step can run while another's walk is still reading: add the walk's
figure to the step's then.

- **The walk: about 512 MiB plus 8 times the source size of the content
  being walked at the same time.** The refs of one repository are walked one
  after another, in the order of their names, so count one ref's new
  content at a time; repositories walk in parallel, so on a fresh deployment
  count every configured repository. Measured on TypeScript: a repository
  of 20,000 files and 170 MiB of source peaked at 1.4 GiB, one of 8,900
  files and 80 MiB at 0.8 GiB. A file whose text holds characters outside
  Latin-1 costs two to four times its size while it waits, so a codebase
  with many such files runs higher.
- **Large files add a bounded term.** The files in progress hold at most
  `indexer.maxBytesInFlight` of source together (64 MiB by default, about
  450 MiB while they wait on embeddings), and a file over 1 MiB is parsed in
  a lane a quarter of the CPU pool wide, each such parse holding about
  80 MiB per MiB of the file. At the defaults that is about 650 MiB on top
  of the walk's figure when a repository has several files near the 4 MiB
  limit, and nothing when it has none.
- **The symbol step, with the symbol index on (the default).** A ref's
  first pass ends by resolving its whole symbol graph, which holds all of
  that ref's symbols at once. One such step runs at a time across every
  repository (`indexer.symbolIndex.maxConcurrentResolves`, default 1), so
  size for your largest ref, not for a sum over repositories. For a large
  repository this step sets the peak: the 8,900-file TypeScript repository
  above reached 1.6 GiB there, about 0.2 MiB per source file. That ratio is
  TypeScript's; C++ and C# have not been measured, and a header-heavy C++
  codebase can run well above it. A later pass resolves only the files
  whose symbols may have changed ([Symbol index](#symbol-index)), so its
  peak is the walk's: 0.8 GiB for the same repository after a one-commit
  change, 1.0 GiB after 25 commits. Budget for the full step in steady
  state anyway: once a day, a changing repository's files that were not
  resolved that day are resolved again as a check (1.2 GiB there), and the
  first pass after an upgrade that changes symbol resolution resolves
  everything.
- **A step's memory is given back when the step ends** (from 0.1.66). Up
  to 0.1.65 the memory a symbol step's tree read took stayed with the
  process after the step: the C library kept what the step freed in the
  arena of the thread that read the tree, where nothing reused it, so the
  figure at the end of each pass climbed by roughly one tree per step on
  large C, C++ and C# refs and reached the limit in hours — the sizing
  above then held only for the first few passes. The indexer now returns
  that memory after each step and whenever no repository refresh is
  running, and the images bound the C library's arenas; the figure on
  `Repo refresh finished` is the floor again. If it still climbs refresh
  after refresh, report it with the lines below: a `heap trimmed` line
  that gives back little while the figure keeps rising is memory the
  indexer holds, not residue.
- **Nothing builds up between refreshes** (from 0.1.90). Up to 0.1.89 the
  indexing engine kept what every repository refresh built, about 160 KB a
  refresh, so after the catch-up the figure rose in proportion to the
  number of repositories and the refresh rate (about 0.5 GiB an hour for
  350 repositories on the default interval) until the indexer reached its
  limit and restarted. A longer `indexer.repoRefreshIntervalSeconds` slows
  that climb on those versions; upgrading ends it.
- **A large symbol step leaves nothing behind** (from 0.1.91). Up to 0.1.90
  each of the indexer's 64 state-store connections kept a buffer as large as
  the biggest write it had carried, and a symbol step that resolves tens of
  thousands of modules writes hundreds of MiB at once. The figure after a
  heap trim therefore stepped up after large symbol steps, about 0.1 GiB per
  10,000 modules resolved, until most connections held one. Setting
  `COCOINDEX_PG_POOL_MAX_SIZE` lower through `indexer.extraEnv` bounds that
  on those versions, at some cost in indexing speed; upgrading ends it.

Where the walk's memory goes:

- **Files read but not yet finished.** The walk reads a ref's files far
  faster than their chunks are embedded, so through most of a pass several
  hundred files are waiting their turn, each holding its contents. The
  indexing engine bounds them at about 1,000: a file is read only once the
  engine has room for it, so an embedding provider that rate-limits the
  indexer holds the backlog there instead of growing it. On the 8,900-file
  repository above, at most 746 files waited.
- **Files in progress.** At most `indexer.maxFilesInFlight` files (default
  256) are parsed and waiting on their embeddings at once, each holding about
  7 times its own size. For typical source files that is tens of MiB.
- **When to lower `indexer.maxFilesInFlight`.** When a repository holds many
  large files — generated code or data near the
  [file size limit](#file-size-limits) — the files in progress can reach
  gigabytes (256 files of 1 MiB hold about 1.75 GiB). Lowering it to 64 cuts
  that part fourfold. It does nothing for the files waiting their turn.

To keep the symbol step small, set `indexer.symbolIndex.maxFilesPerGitRef`
below the file count of your largest repositories: a ref past it gets no
symbol graph, and `ccx defs` / `ccx refs` say so, while search and grep are
unaffected ([Symbol index](#symbol-index)).

**Read the memory from the log.** The indexer logs its memory once a minute
while it has work in progress and every ten minutes while idle:

```
indexer memory: 4.4 GiB used (cgroup; peak 5.1 GiB); 256 files in progress, 730 files waiting their turn, symbol steps: 1 running; code-host requests so far: github.com: 212 requests, 31 for one object, 884 objects (mean batch 4.2)
```

- **`used` and `peak`.** `used` is the container's memory charge, the
  figure the kernel's OOM killer acts on, and `peak` the most it has
  reached since the container started.
- **What holds it.** `files waiting their turn` are the files the walk has
  read ahead, each holding its contents; `files in progress` are the ones
  parsed and waiting on their embeddings; `symbol steps` and
  `symbol writes` are the symbol index's work.
- **`code-host requests so far`.** What the indexer has cost at each code
  host since it started (a `--once` run: since its pass started), in the
  same words as the `--once` line described next. It appears once the first
  request is made and does not change how often the line is logged. Two
  lines a known time apart give the request rate between them; read them
  when a long refresh outlived the container's log rotation.
- **Other lines end with the same figure.** Each ref's walk, the first time
  the indexer walks the ref after it starts and again whenever the ref's
  content changes; the symbol step's lines
  ([Symbol index](#symbol-index)); the line, after each symbol step and
  whenever no repository refresh is running, that says how much freed
  memory the indexer gave back to the kernel; and each repository
  refresh's last line, which shows the memory a finished refresh leaves
  behind:

  ```
  walk: github:github.com:4242 heads/main at 3f2a9c1d7e4b finished in 312.4s; memory 0.9 GiB used (cgroup; peak 1.4 GiB)
  symbol graph: github:github.com:4242 heads/main: step over; heap trimmed from 2.1 GiB to 1.2 GiB used (cgroup; peak 2.1 GiB)
  Repo refresh finished: github:github.com:acme/api (github:github.com:4242); attested 3 ref(s); memory 1.2 GiB used (cgroup; peak 2.1 GiB).
  No repo refresh in flight; heap trimmed from 1.3 GiB to 1.1 GiB used (cgroup; peak 2.1 GiB).
  ```

- **When you report an OOM kill**, send every line carrying the figure from
  the container that was killed (substitute your namespace and release):

  ```bash
  kubectl -n ccx logs deploy/ccx-cocoindex-code-plus-indexer --previous | grep -E '[GM]iB used'
  ```

  Read in order, they tell the walk's backlog apart from the symbol step,
  and both from memory an earlier ref's step left behind.

**Read the code-host requests from the log.** At the end of a `--once` run,
the indexer prints what the run cost at each code host, one line per
instance:

```
Code-host requests this pass: github.com: 268 requests, 131 for one object, 884 objects (mean batch 3.3)
```

`requests` are the GraphQL and REST calls the indexer made for Git objects,
`for one object` those that fetched a single object, and the mean batch is
objects per request. The per-instance budget (`codeHosts.<instance>.rateLimit`,
one token per request, 1 request/s by default) is what a first pass over many
repositories is bound by, so a mean batch near 100 means the budget is spent
well. `1 file in progress` in the memory line beside a small mean batch means
the indexer is waiting on the code host, not on itself; raise the budget if
the host's quota allows it. The running indexer prints no such line, since
each repository refreshes on its own clock; its memory line carries the same
figures since it started (`code-host requests so far: …`), so two lines a
known time apart give the cost between them.

If the indexer is OOM-killed during a first pass, raise the limit to the
budget above: the embeddings the killed pass finished are kept, so the next
pass redoes little ([Interrupted passes](#interrupted-passes-and-cleanup)
says what a killed pass keeps and what it leaves for later). Alternatively,
add the largest repositories to the [index config](#index-config-repo) first
and the rest once their first pass is done.

### Query server CPU

A structural `ccx grep` parses every candidate file the index could not
rule out, on one thread per CPU the query server's container may use (its
cgroup limit, else the node's count). Parsing is the whole cost of a grep
whose pattern carries no identifier, so the CPU limit is what sets its speed:

- **Give the query server the CPUs a large grep should use.** With
  `queryServer.resources.limits.cpu: "1"` a grep parses one file at a time,
  about 150 files per second; a limit of 4 to 8 is reasonable on a monorepo
  where agents grep often. Without a limit the server uses the node's cores.
- **`CCX_GREP_PARSE_THREADS`** (through `queryServer.extraEnv`) caps the
  parse threads below the limit when the server shares its CPUs with other
  work; `1` or more.
- A grep that reaches the request deadline answers the files it scanned and
  a cursor to continue from, with a warning that says so ([cli.md](cli.md)).

### Symbol index

Alongside the vector index, the indexer builds a resolved symbol graph per
indexed git ref — it backs `ccx defs` / `ccx refs` and the MCP
`find_definitions` / `find_references` tools ([cli.md](cli.md)). Covered
languages: Python, TypeScript/JavaScript (incl. TSX), C/C++, Objective-C, C#,
Rust, Java, Go, Kotlin; other
languages are still searchable, they just have no symbol graph. Operational
notes:

- **On by default, tunable via `indexer.symbolIndex`.** Every key is optional —
  left unset, the indexer's defaults apply and the chart sets no env var:

  ```yaml
  indexer:
    symbolIndex:
      enabled: true          # false turns symbol indexing off — see the warning below
      maxFilesPerGitRef: 50000       # default; eligible source files per ref
      maxIrBytesPerGitRef: 1073741824 # default 1 GiB of extracted symbol data per ref
      resolveTimeoutSeconds: 1800    # default 30 min; how long one ref's resolve may run
      reuseMaxAgeSeconds: 86400      # default 1 day; how long a file's symbols are reused unchecked
      maxConcurrentResolves: 1       # default; refs' symbol steps running at once, across repositories
  ```

  (They map to `CCX_SYMBOL_INDEX_ENABLED`,
  `CCX_SYMBOL_MAX_FILES_PER_GIT_REF`, `CCX_SYMBOL_MAX_IR_BYTES_PER_GIT_REF`,
  `CCX_SYMBOL_RESOLVE_TIMEOUT_SECONDS`, `CCX_SYMBOL_REUSE_MAX_AGE_SECONDS`,
  `CCX_SYMBOL_MAX_CONCURRENT_RESOLVES` should you set the env directly.)
- **Turning it off reclaims storage — it is not a pause.** `enabled: false`
  changes what the indexer's incremental state is keyed on, so the next pass
  re-runs without symbols and the symbol rows (plus their shared parsed-module
  data) are garbage-collected. Re-enabling **re-extracts every indexed ref from
  scratch**, which costs a full symbol rebuild. Flip it as a deliberate
  capacity decision, not to ride out an incident.
- **An upgrade that widens language coverage re-extracts once.** When a release
  adds or changes language packs (the way C# and Rust were added), the
  extraction identity changes and the next indexer pass re-extracts every file
  — that is exactly what gives already-indexed refs their new-language symbols.
  Budget one extra full symbol pass after such an upgrade; steady-state cost is
  unchanged afterwards.
- **Oversized refs are skipped loudly, not truncated.** A ref beyond either cap
  gets **no** symbol graph, and every `defs`/`refs` response for that ref
  carries a coverage status saying so (as do refs that are still building, or
  where some files failed to parse) — clients are told absence is not
  completeness rather than shown silently empty results.
- **A long symbol step reports its progress.** Each ref's step logs when its
  tree is read, how many modules it will resolve and how many it reuses,
  then a line a minute while it resolves, then its totals, and what it
  wrote:

  ```
  symbol graph: github:github.com:4242 heads/main read 4108 parsed_module rows in 9 rounds in 2.3s; checking 3954 modules; memory 0.9 GiB used (cgroup; peak 1.4 GiB)
  symbol graph: github:github.com:4242 heads/main: resolving 3954 of 3954 modules (0 to check their records), reusing 0; memory 1.2 GiB used (cgroup; peak 1.4 GiB)
  symbol graph: github:github.com:4242 heads/main: 1200/3954 modules resolved, 0 rows compared, 1 min
  symbol graph: github:github.com:4242 heads/main: all 3954 modules resolved in 71.4s; comparing rows, 450000 compared, 2 min
  symbol graph: github:github.com:4242 heads/main resolved 3954 of 3954 modules → 101532 definitions, 912345 references in 96.0s (read 2.3s, check 0.4s, resolve 71.4s, rows 21.9s; ...)
  symbol graph: github:github.com:4242 heads/main wrote 12 modules (402 definitions, 1911 references, 867 name-site rows) and removed 1 in 0.2s; memory 1.1 GiB used (cgroup; peak 1.6 GiB)
  ```

  That is a first build. A later pass resolves only the modules whose
  symbols may have changed (see Compute below), so its lines read
  `resolving 41 of 3954 modules (…), reusing 3913`, and a pass that reuses
  every module logs `reused all 3954 modules in …` instead of the last
  three lines.

  The totals line splits the step's time into its phases: `read` is reading
  the ref's files back from the index, `check` is deciding which modules to
  resolve, `resolve` is the symbol resolution itself (including any wait
  behind another ref's resolve), and `rows` is checking each resolved file's
  rows against what is stored and preparing those that changed. Include that
  line when you report a slow symbol step. A module is one source file. The
  `wrote` line is absent when no file's rows changed. The step's boundary
  lines end with the indexer's memory at that moment
  ([Indexer memory sizing](#indexer-memory-sizing)).

  When neither count has moved for 10 minutes, the indexer logs a WARNING,
  `No module has finished resolving for … in the symbol step of …` (or
  `No rows have been compared for …`), every 10 minutes while it lasts. A
  write that runs over a minute logs `writing rows, … of … written` once a
  minute, and `No rows have been written for …` when it stops advancing for
  10 minutes.
- **One ref's resolve is bounded; it cannot hold the other repositories.** A
  resolve still running `resolveTimeoutSeconds` after it starts is cancelled
  once the modules it is resolving finish (a module cannot be interrupted
  midway). Large resolves take the indexer's CPUs one at a time, and the
  time a ref waits for another repository's resolve does not count. That ref's
  pass fails with a `component build failed` ERROR saying
  `symbol resolution was cancelled at the 30-minute bound
  (CCX_SYMBOL_RESOLVE_TIMEOUT_SECONDS)`. The ref keeps answering search,
  grep and `ccx defs` / `ccx refs` from its last completed pass, and the
  content its new commit superseded waits for a completed pass
  ([Interrupted passes](#interrupted-passes-and-cleanup)). Every other
  repository keeps updating, and the next pass retries the ref.
  - **A ref that hits the bound every pass** stays at its last completed
    commit. Raise `resolveTimeoutSeconds`, or set `maxFilesPerGitRef` below
    that repository's file count, which skips its symbol graph so its passes
    complete. Report it either way: a healthy resolve takes seconds to
    minutes.
- **Symbol steps run one at a time across repositories.** A ref whose symbol
  step is due while another repository's runs waits for it, logging
  `waiting for 1 running symbol step(s) (CCX_SYMBOL_MAX_CONCURRENT_RESOLVES=1)`
  and, when it starts, how long it waited. Its pass completes later; nothing
  it writes changes. The refs of one repository already run one after
  another. `maxConcurrentResolves` lets more steps run at once, each adding
  a ref's worth of memory ([Indexer memory sizing](#indexer-memory-sizing)).
- **Changing a cap redoes no indexing.** The caps are checked after the walk,
  so a change never re-walks, re-extracts or re-embeds anything: a ref that
  crosses a cap only loses or regains its symbol rows on the next pass
  ([What a settings change redoes](#what-a-settings-change-redoes)).
- **Storage** — seven additional tables: per ref, `symbol_coverage`,
  `symbol_definitions`, `symbol_references` and `symbol_name_only_sites`;
  per repository, the `symbol_paths` and `symbol_entities` name
  dictionaries; plus content-addressed `parsed_module` data shared
  across refs. All are `repo_key`-partitioned like the rest. Plain B-tree
  rows; they don't compete with the
  [vector-index memory budget](#postgres-memory-sizing).
- **Compute** — a pass resolves only the files whose symbols may have
  changed: a file whose content changed, and every file whose resolution
  read something that moved — the files importing from it, say, or calling a
  name it now defines. The rest keep their symbols. A ref's first pass
  resolves every file, and so does the first pass after an upgrade that
  changes symbol resolution (its [upgrade](upgrade.md) entry says so). The
  modules a pass resolves run in parallel, on as many threads as the
  indexer's CPU limit (`indexer.resources.limits.cpu`) allows. On large,
  busy repos this shows up as indexer CPU, not query-side latency.
- **Reused symbols are checked once a day.** A file last resolved
  `reuseMaxAgeSeconds` ago or more (default one day) is resolved again on
  the next pass after a change to its ref, even though nothing it read has
  moved. When its symbols come out different from the stored ones, the
  indexer logs an ERROR, `… came out with rows other than the stored ones,
  although their records held …`, naming the files, and writes the right
  symbols. Report that ERROR: it is a symbol-resolution defect, which the
  check repairs. `reuseMaxAgeSeconds: 0` turns reuse off, so every file of
  a changed ref is resolved on every pass: set it if you suspect stale
  `ccx defs` / `ccx refs` answers on a ref that keeps changing.
- **Writes** — only the files whose symbol rows changed are rewritten, and
  everything a pass changes for a ref lands in one transaction, so `ccx defs`
  and `ccx refs` never see a ref half-updated.

### What a settings change redoes

None of these settings needs a reindex. A repo's `max_file_size` takes effect
on the next poll, and a chart value on the `helm upgrade` that sets it. Some
of them make the next pass redo work across whole repositories. An upgrade
that does the same says so in its [upgrade.md](upgrade.md) entry.

A re-walk parses every file of the repository again, but reads it from the
index's own copy: since 0.1.74 the indexer keeps each indexed file's bytes
beside the index and asks the code host only for files it has not stored, so
a re-walk is bound by the database and the parse, not by the code host's
rate limit. The one exception is the upgrade to 0.1.74 itself: its first pass
re-walks every repository ([upgrade.md](upgrade.md#the-first-pass-after-the-upgrade-re-reads-every-repository-once)),
reading every file from the code host once more and keeping the copies.

| Change | What the next pass redoes | What it embeds |
|---|---|---|
| A repo's `max_file_size` or `large_files` | re-walks that repo: parses every file again, read from the index's copy | only the files the new setting admits |
| `indexer.maxFileSizeBytes` or `indexer.largeFiles` | re-walks every repo that doesn't set its own value | only the files the new setting admits |
| `indexer.maxFilesInFlight`, `indexer.maxBytesInFlight` | nothing: they only decide how many files are worked on at once | nothing |
| `indexer.symbolIndex.enabled: false` | re-walks every repo, and deletes every symbol row and all extracted symbol data | nothing |
| `indexer.symbolIndex.enabled: true`, after `false` | re-walks every repo, re-extracts symbols from every file, resolves every ref | nothing |
| An upgrade that adds or changes language packs | re-walks every repo and re-extracts symbols from every file | nothing |
| An upgrade that changes which files are skipped (binary, Git LFS) | re-walks every repo: parses every file again from the index's copy, symbols included, and drops the contents of files now skipped | nothing |
| `indexer.symbolIndex.maxFilesPerGitRef` or `maxIrBytesPerGitRef` | no re-walk: a ref that crosses the cap loses or regains its symbol rows | nothing |
| `indexer.symbolIndex.resolveTimeoutSeconds` | nothing: it only decides how long a ref's resolve may run | nothing |
| `indexer.symbolIndex.reuseMaxAgeSeconds` | nothing at once: from then on, a pass that resolves a ref also re-checks its files last resolved longer ago than the new age | nothing |
| `indexer.symbolIndex.maxConcurrentResolves` | nothing: it only decides how many refs' symbol steps run at once | nothing |

The two symbol caps act on each ref's symbol graph after the walk:

- **A ref that goes over a cap** has its symbol rows deleted on the next pass,
  and `ccx defs` / `ccx refs` report it as skipped.
- **A ref that comes back under a cap** resolves its symbol graph on the next
  pass, from the symbol data the walk already extracted: the cost of one
  symbol step ([Indexer memory sizing](#indexer-memory-sizing)), not of a
  first pass.
- **Moving a cap that no ref crosses** changes no symbol rows.
- **Lowering a cap keeps the extracted symbol data**, which the walk stores
  for every ref; only `enabled: false` reclaims it.

A pass that deletes a lot right after you change a setting is usually not
acting on the setting. It is more often the first pass to complete after
interrupted ones, collecting what they left behind. The `helm upgrade` that
applies a chart value is itself one such interruption: it restarts the
indexer and cuts short the pass that was running. See
[Interrupted passes](#interrupted-passes-and-cleanup).

### Agentic query

`ccx ask "<question>"` (and the MCP `ask_codebase` tool) answers a
natural-language question about your code with a cited prose answer, instead of
returning raw search hits. A server-side agent runs the investigation: it
searches, greps, reads files, and follows symbols using **the same authorized
reads the low-level API exposes**, so it can never see a repository the caller
could not already search.

**It is off by default, and turning it on is a data-governance decision.**
Enabling it sends the caller's question and the source snippets the agent
chooses to read to your configured model provider. Nothing else changes: no new
network path into the cluster, no new database, no stored transcripts.

```yaml
agentQuery:
  enabled: true
  model: openai/gpt-5.6-terra # provider-PREFIXED — see the warning below
  reasoningEffort: none # also see the warning below
  contextWindowTokens: 256000 # match your model; chart default is 128000
```

- **Prefix the model with its provider** (`openai/…`, `anthropic/…`,
  `gemini/…`). The images deliberately don't phone home for LiteLLM's model
  registry, so a **bare** name is matched against the registry bundled in the
  installed LiteLLM — which cannot know models released after it. A bare
  recent-model name therefore works on a laptop and fails *every* request in
  the cluster. The server rejects an unresolvable model **at startup** with
  the corrected name, so this shows up as a failed rollout rather than silent
  `503`s. (The same applies to `embedding.model`; the long-standing default
  needs no prefix.)

- **Credentials.** If the completion model uses the same provider as
  `embedding` (e.g. both OpenAI), there is nothing to add — LiteLLM reads the
  same key the embedding secret already supplies. For a *different* provider,
  set `agentQuery.secretEnv` (or `existingSecret`); those credentials are
  injected into the **query server only**, never the indexer.
- **`reasoningEffort` is not cosmetic.** Some models refuse function tools
  at some effort values — `gpt-5.6-terra` rejected the request at every
  value but `none` when this feature shipped, and `none` remains the
  known-good value for it. Check your model before rolling out. If the
  LiteLLM bundled with the images does not list reasoning support for your
  model, it drops the value on every call; the query server then logs a
  warning at startup naming the model, and the provider's default reasoning
  applies.
- **`selectorReasoningEffort` is the answer cache's own.** With the
  [answer cache](#answer-cache-optional) on, one small model call per new
  question decides whether it is the same question as a stored one, clause
  by clause. That comparison needs reasoning, so it runs at `low` by default
  whatever `reasoningEffort` says; set `selectorReasoningEffort` to change
  it. It is checked at startup like `reasoningEffort`.
- **Raise your ingress timeout.** An agentic query runs far longer than a
  low-level one (up to **1200 s** at the `high` effort level, below), and a
  single backend timeout covers every route. The chart **refuses to render** if
  `queryServer.ingress.timeoutSeconds` does not clear the largest effort
  deadline — see [Timeout chain](#timeout-chain).
- **Cost is bounded per request, by effort level.** See
  [Effort levels](#effort-levels) below.
- **Cost can be bounded per day.** See [Daily budget](#daily-budget) below.
- **Capacity.** Each pod admits a bounded number of agentic queries, and each
  caller a bounded share of them; a caller past either gets an immediate
  retryable `503` while low-level search is unaffected. See
  [Concurrency](#concurrency) below.

#### Effort levels

Each question runs at one of three **effort levels** (`low`, `medium`,
`high`) named by the asker (`ccx ask --effort`, the MCP tool's `effort`).
You decide what each level means; the server applies `effort.default`
(`medium` unless you change it) when the asker names none.

```yaml
agentQuery:
  effort:
    default: medium
    low:    { turns: 10, deadlineSeconds: 300 }
    medium: { turns: 30, deadlineSeconds: 600 }
    high:   { turns: 60, deadlineSeconds: 1200 }
```

- **`turns`** is the level's model-call bound: one turn is one model call,
  and each turn resends the conversation so far, so cost and latency grow
  faster than the number. A helper sub-investigation runs one level below its
  caller, at most 8 per question, and `low` runs none — there is no unbounded
  loop. Levels must rise by at least 4 turns each; the server refuses to start
  otherwise.
- **`deadlineSeconds`** is the level's whole-query deadline. Deadlines must not
  fall from `low` to `high`, and the ingress must clear the largest.
- Levels differ in those two values only. `agentQuery.reasoningEffort`
  applies at every level, which is what lets an answer found at one level be
  served at another.

**When the steps run out**, the agent still answers from what it found and
ends the answer with what it could not verify; the response marks it
`forced_turns` (or `forced_context` when the model's context window filled
first). The **Insights → Queries** view counts forced answers apart from
complete ones. A large forced share at a level says its `turns` is too small
for your questions — or that your model takes one small step per turn, where
a model that batches its reads gets further on the same number. With the
answer cache on, retuning the table invalidates nothing: an answer made with
fewer turns is recomputed once when asked at a level with more.

#### Concurrency

Two caps admit agentic queries on each pod. A query past either is refused
at once, never queued.

```yaml
agentQuery:
  maxConcurrentRequests: 4               # the default: queries one pod runs at once
  maxConcurrentRequestsPerPrincipal: 2   # the default: how many of those one caller may hold
  busyRetryAfterSeconds: 10              # the default: the wait a refusal states
```

- **A caller is one signed-in user or one API-key record.** Its cap stops
  one caller from taking every slot. It must not exceed
  `maxConcurrentRequests`; the query server refuses to start otherwise.
- **Both caps are per pod.** The ingress does not spread one caller's
  requests evenly across pods, so plan on a caller reaching its cap on a
  single pod, however many pods run.
- **A refusal is `HTTP 503` with code `agent_query_busy`** and a
  `Retry-After` header of `busyRetryAfterSeconds`. The MCP tool error
  carries the same wait as `retry_after_seconds`, and `ccx ask` prints it.
- **The rate limit is a separate limit.** `rateLimit.agentQuery` (default 6
  per minute, burst 2, per pod) bounds how often a caller starts queries;
  these caps bound how many run at once. Only an admitted query counts
  against the rate limit: a busy refusal does not, and a query the rate
  limit refuses (`HTTP 429`) takes no slot.

##### One API key that runs many queries at once

A service that fans out under one key, such as a pull-request review bot run
from many processes, needs more than a person does. Give its key record its
own cap; every other caller keeps the default:

```yaml
agentQuery:
  maxConcurrentRequests: 8               # a key's own cap cannot exceed this
auth:
  apiKeys:
    - id: review-bot
      secretHash: "sha256:<hex>"
      label: PR review bot
      agentQuery:
        maxConcurrentRequestsPerPrincipal: 6
rateLimit:
  agentQuery: { perPrincipalPerMinute: 30, burst: 6 }   # the separate rate limit: starts per minute
```

- **Leave headroom for everyone else.** A key whose cap equals
  `maxConcurrentRequests` can hold every slot on a pod. Above, the bot holds
  at most 6 of a pod's 8, so people still get theirs.
- **Check its rate limit as well.** The default burst of 2 lets a caller
  start only two queries at once, whatever its cap, so a key that starts six
  at once needs `burst: 6`.
- **More queries share the same model-call budget.**
  `agentQuery.maxConcurrentModelCalls` (default 8 per pod) bounds outbound
  completions across every running query. Raise it with
  `maxConcurrentRequests` if your provider quota allows, or each query waits
  longer for its turns.
- **One grep inside a query is bounded on its own.** A `code_grep` or
  `text_grep` tool call scans for at most `agentQuery.grepCallBudgetSeconds`
  (default 30), then returns what it has with a cursor, and the agent
  continues or narrows. Without that bound one broad pattern on a large
  repository could hold a pod's scan for the whole query deadline. Keep it
  above 5 s (the grep's stop margin) and under every
  `effort.<level>.deadlineSeconds`; the server refuses to start otherwise.

#### Daily budget

The effort level bounds one question, and the caps above bound one caller.
`agentQuery.dailyBudget` bounds the day: the amount of money one UTC day of
agentic queries may spend on the completion model. It is unset by default,
which means no budget. Set it when `ask` is open to many callers, or to the
public.

```yaml
agentQuery:
  dailyBudget: 10                 # in the rate sheet's currency
usageAnalytics:
  rates:
    currency: USD
    agent_input_per_mtok: 3.00    # your completion model, per million input tokens
    agent_output_per_mtok: 15.00  # and per million output tokens
```

- **The two agent prices are required.** The budget is priced from the
  [rate sheet](insights.md#rates-units-in-currency-out). The chart refuses
  to render a budget without both prices, and the query server refuses to
  start. `usageAnalytics.enabled` may stay `false`: the sheet is written
  either way.
- **Once the day's budget is spent, new agentic queries are refused** until
  the next UTC midnight: new questions, follow-ups, and questions whose
  answer is stored. Search, grep and every other command and tool keep
  working. Agentic queries reopen within a few seconds after midnight.
- **A refusal is `HTTP 503` with code `agent_query_over_budget`** and a
  `Retry-After` header that runs to the next UTC midnight. The message
  states that time and no amount. The MCP tool error carries the same wait
  as `retry_after_seconds`, and `ccx ask` prints it. `agent_query_busy` is a
  `503` with `Retry-After` too, so a client tells the two apart by the code.
- **One budget for the whole deployment, shared and not divided.** Every
  caller, on every pod, draws on the same total; there is no budget per
  caller. How much of the day one caller can take is set by how fast it may
  ask: the rate limit and the concurrency caps above. Tighten those if one
  caller should not use up the day for the others.

##### What is counted

Every model call an agentic query makes: its turns, its helper
sub-investigations, its retries, and the answer cache's own call. Embeddings
are not counted. The total is counted high, so the budget is reached before
your provider's bill reaches the same figure:

- **A call whose usage never arrived** (a reply without usage, a timeout, a
  caller who left while the provider was working) is counted at its whole
  input and the whole `agentQuery.maxOutputTokens`.
- **Input the provider served from its prompt cache** is priced at the full
  input price.
- **A call the provider answered with an error,** or that never connected,
  is counted at nothing, so a provider outage does not spend the day.

##### How far the day can pass the budget

A query that was admitted finishes, so the day can end above the budget, by
two bounded amounts:

- **The queries running when the budget is reached:** at most
  `maxConcurrentRequests` on each pod, each bounded by its
  [effort level](#effort-levels).
- **What the pods admit in the few seconds** before each reads the others'
  spend.

To keep the bill under a figure, set the budget below it by that margin.

##### Where the total lives, and what the log says

- **One table, `model_budget_day`,** with one row per UTC day, holding
  tokens. It is in the schema `agentQuery.schema` names (default
  `ccx_agentic`), with the answer cache on or off. The query server creates
  it at startup under the
  [one-time role setup](#production-postgres-cloud-sql--external); nothing
  else is provisioned. It survives restarts and upgrades.
- **Prices apply when the total is compared.** A changed price restarts the
  query server on the next `helm upgrade`, and the whole day is priced at
  the new rates from then.
- **Turning the budget on takes effect as the rollout completes.** Pods
  still on the old settings neither count nor refuse.
- **Two warning lines a day at most,** each logged once for the deployment,
  however many pods run. Alert on the first to hear before callers are
  refused, and on the second to know that they are
  ([Alerting](#alerting)):

  ```text
  agentic query daily budget: 80% passed for 2030-01-15 (UTC): 8.02 of 10.00 USD spent, 0 attempt(s) charged without provider usage
  agentic query daily budget: 100% passed for 2030-01-15 (UTC): 10.04 of 10.00 USD spent, 0 attempt(s) charged without provider usage; agentic queries are refused until the next UTC day
  ```

- **Raising the budget does not bring a line back that day.** A line the day
  has already logged is not logged again until the next UTC day. If you raise
  the budget after the 100% line, no line and no alert tells you when the new
  budget is spent; `ccx ask` is refused again.
- **A count of attempts "charged without provider usage" that grows fast**
  says the provider is timing out, and the budget is being spent faster
  than the bill.
- **A line at startup** states the budget and what the day has spent so far.
  After a raise, it shows the new budget and how much of it is already spent.

#### Answer cache (optional)

`agentQuery.cache.enabled` lets the server reuse work across requests: a
repeated question is answered from its stored answer, a paraphrase is
recognised as the same question, and a partially-changed investigation reuses
the parts that still hold. Repeated questions then cost almost nothing. A
question that adds or changes anything (a scope, a limit, an output format,
a citation rule) is a different question: it gets its own investigation,
with the near answer as a starting point rather than as the answer.

```yaml
agentQuery:
  # The schema the query server owns and writes for the agentic query. The
  # daily budget's table lives in it too.
  schema: ccx_agentic
  cache:
    enabled: true
    # Days since an answer was created or last served before it is removed.
    retentionDays: 30
```

What to know before you turn it on:

- **Like a [daily budget](#daily-budget), the cache makes the query server
  a writer — of a schema it owns.** It creates the schema `agentQuery.schema`
  names and its tables at startup; your index schemas keep their read-only
  grants. Nothing is provisioned per feature: the
  [one-time role setup](#production-postgres-cloud-sql--external) (`CREATE`
  on the database for the query role) is all it needs, and the bundled
  database already has it. A deployment that would rather not grant `CREATE`
  on the database can pre-create the schema instead:

  ```sql
  CREATE SCHEMA ccx_agentic AUTHORIZATION cocoindex_server;
  ```

  Startup fails loudly if the role can do neither, printing the statements —
  an enabled cache never quietly turns itself off.

- **The indexer runs as it is.** A cached answer may only be built from an
  index read the indexer has confirmed complete. Each repository's refresh
  confirms its own branches and tags as it finishes, so enabling the cache
  changes nothing about how the indexer runs.

- **The cache garbage-collects itself.** Once a day, one query-server replica
  runs a pass that removes, first, stored answers whose source tree no indexed
  ref of their repository holds any longer (no request could ever reuse them),
  and then everything neither created nor served within
  `agentQuery.cache.retentionDays` (30 by default): answers, the investigation
  steps behind them, and questions nothing refers to. An answer served from
  the cache counts as served that day, so a follow-up on an answer you were
  just given keeps working; `0` keeps nothing past the next pass, and a
  negative value turns garbage collection off. The pass never interrupts a
  running request: it yields to publications and tries again the next day.
  `SELECT started_at, completed_at, counts FROM ccx_agentic.gc_status;` shows
  the last pass. The same pass runs by hand, previews with `--dry-run`, and
  frees a whole epoch after a logic-version bump:

  ```bash
  kubectl exec deploy/ccx-cocoindex-code-plus-query-server -- \
      python -m cocoindex_code_plus.query_server.agentic.cache.gc --dry-run
  kubectl exec deploy/ccx-cocoindex-code-plus-query-server -- \
      python -m cocoindex_code_plus.query_server.agentic.cache.gc --retire-logic-version 1
  ```

- **Removing content at once is a purge.** Garbage collection waits for the
  horizon; the two ways to remove cached content now are a repository purge
  and dropping the schema's tables:

  ```bash
  # Remove every cached record touching one repository.
  kubectl exec deploy/ccx-cocoindex-code-plus-query-server -- \
      python -m cocoindex_code_plus.query_server.agentic.cache.purge \
      --repo acme/service --dry-run   # drop --dry-run to apply

  # Start over — drop the cache's tables, KEEP the schema and the daily
  # budget's table, model_budget_day: without it the day's spend is
  # forgotten, and the day can spend the budget again. The query server's
  # role owns the tables and rebuilds them at next startup. (With
  # the one-time role setup in place it could re-create the schema too; a
  # deployment that pre-created the schema instead cannot, so dropping only
  # the tables is the command that works everywhere. Upgrades never need
  # it: the server migrates its own tables at startup, keeping stored
  # answers when the change allows and rebuilding them itself when not.)
  psql -c "DO \$\$ DECLARE t text; BEGIN
    FOR t IN SELECT tablename FROM pg_tables WHERE schemaname = 'ccx_agentic'
      AND tablename <> 'model_budget_day'
    LOOP EXECUTE format('DROP TABLE IF EXISTS ccx_agentic.%I CASCADE', t); END LOOP;
  END \$\$;"
  ```

  Purge is also the answer to "someone asked something they should not have":
  it removes the questions, the answers, and everything derived from them for
  that repository, and it linearizes against in-flight requests, so nothing
  from before the purge can be written after it.

- **A caller can keep one question out of the cache.** `ccx ask --no-cache`
  (`cache: "skip"` on the API and the MCP tool) reads nothing from the cache
  and stores nothing: not the question, not the answer, not the
  investigation. Such an answer has no `answer_id` and no follow-up, and it
  is investigated afresh every time.

- **Recognising a paraphrase is a model decision, and it sees other callers'
  questions.** Before a question is investigated, the server embeds it,
  fetches up to five stored questions nearest to it that were asked about the
  same repositories (by any caller, since no caller identity is stored with
  a question) and asks the completion model, in a small separate call,
  whether the new question is the same question as one of them (or, for a
  question it has seen before, which of them would help answer it). That
  call carries question texts only: no stored answer, no source, and no
  investigation record. A question with no stored predecessor about those
  repositories makes no such call. Its tokens count in the request's
  `cost_spent`, and the security guide's
  [egress table](security.md#network-egress--the-complete-list) lists it.

**Seeing whether it pays.** Every request's audit event carries the full cost
split — `cost_spent` (what the request actually consumed, model calls and
tokens included) and `cost_reused` (what it would have cost to recompute the
work served from the cache) — so fleet-level savings aggregate straight from
the audit log. Per request, `ccx ask --stats` prints the same numbers as
one line (see [cli.md](cli.md)); the counters never show unless asked, and
the MCP tool omits them unless called with `include_stats`.

**When an answer isn't stored.** An answer is stored only if every read
behind it, its helper sub-investigations' included, came from an index the
indexer has confirmed complete. Each response says whether it was stored:
`ccx ask --stats` shows `answer stored` or `answer not stored (<reasons>)`,
`--json` carries `usage.result_stored` and `usage.not_stored_reasons`, and the
audit event carries the same two fields.

| Reason | Meaning |
|---|---|
| `unattested_read` | a read ran while the indexer had not confirmed its ref complete: during a refresh of that repository, before the ref's first refresh finished, or after the ref failed in its repository's latest refresh |
| `symbols_not_current` | a symbol lookup used a symbol graph that was partial or built for another commit; `ccx defs` prints a coverage note on stderr when it is |
| `scope_moved` | the ref moved while the agent was reading it: a later read saw a newer commit than the one the investigation started from. The answer is served and names every commit it saw (`ccx ask` prints `moved during the investigation: <sha>` on the scope line); common on a busy branch |
| `feature_unavailable` | a tool's index was unavailable |
| `subquery_failed` | a helper sub-investigation failed |
| `budget_exhausted` | the question asked for more than 8 helper sub-investigations |
| `publish_fenced` | a repository purge ran at the same time |
| `publish_failed`, `cache_bypassed`, `provenance_conflict` | a database or internal error; the query server log has the detail |
| `cache_disabled` | the answer cache is off |
| `caller_opted_out` | the caller asked for the question to stay out of the cache (`ccx ask --no-cache`, `cache: "skip"`) |

The usual one is `unattested_read`. The indexer withdraws its confirmation
of a repository for the whole of each refresh of it, so an investigation of
that repository that overlaps a refresh is answered but not stored; other
repositories are unaffected. The chance of overlap is roughly
(investigation time + refresh time) ÷ (`indexer.repoRefreshIntervalSeconds`
+ refresh time): 150-second investigations against 30-second refreshes 300 s
apart are stored a little under half the time. The refresh time is the gap
between a repository's `Repo refresh started` and `Repo refresh finished`
log lines. A longer `indexer.repoRefreshIntervalSeconds` stores more long
answers, at the cost of index freshness.

When the reason is what the investigation read or asked for
(`unattested_read`, `symbols_not_current`, `scope_moved`,
`feature_unavailable`, `subquery_failed`, `budget_exhausted`), its steps are
still stored. Asking
the same question again reruns each step's searches and reads and, while they
come back unchanged, reuses the model's recorded decisions instead of calling
it. Over an unchanged index, at the same effort level, the same
answer comes back with no model calls. Where a result comes back different,
the model takes over from that step with the turns a fresh investigation
would have had left there.

If you change `CCX_EMBED_MODEL`, the server refuses to start until the cache's
compatibility epoch is bumped in the same release — searching behaves
differently under a new model, and stored answers must not outlive that. A
companion command re-embeds stored questions after a change that only affects
how they are indexed:

```bash
kubectl exec deploy/ccx-cocoindex-code-plus-query-server -- \
    python -m cocoindex_code_plus.query_server.agentic.cache.backfill --limit 500
```

### Usage analytics (ccx Insights)

Usage, cost and savings dashboards for the deployment — **off by default**,
and no new deployable component when on. The feature guide, including the web
UI, the CLI, reports and the BI views, is [insights.md](insights.md); this
section is what a platform team needs to provision it.

```yaml
usageAnalytics:
  enabled: true
  schema: ccx_usage
  retention:
    rawDays: 90        # raw request events — the storage driver
    principalDays: 180 # identity-grain rows, for developer counts
    rollupDays: 400    # the daily aggregates every chart reads
  freshness:
    freshMinutes: 15   # a repository indexed within this reads as "fresh"
    laggingMinutes: 60 # past this it reads as "lagging"
```

Nothing leaves your deployment: there is no telemetry endpoint and no vendor
callback.

**It changes nothing about how the indexer runs**: each repository's refresh
records its own cycle.

**Provisioning: nothing per feature.** One schema, two writers, per-table
ownership: the query server owns the schema and creates it at startup, along
with its request and rollup tables; the indexer (a member of the query role) creates its own cycle and freshness tables inside it; neither writes the
other's. All of that rests on the
[one-time role setup](#production-postgres-cloud-sql--external) every
external Postgres gets (`GRANT CREATE ON DATABASE <db> TO cocoindex_server;
GRANT cocoindex_server TO cocoindex;`); the bundled Postgres has it from its
first init and
re-applies it before every upgrade. There is no analytics-specific SQL to
run, and no first-init caveat.

**Enabled but unprovisioned fails startup, loudly** — an analytics feature
that silently collected nothing would be discovered weeks later from an empty
dashboard. The error prints the two role statements with your real database
and role names.

#### How the analytics schema evolves

Your collected history is yours to keep across upgrades.

- **A release that adds columns adds them on the first start.** The query
  server applies its additive steps at startup, idempotently, in place; no
  statement to run, nothing lost. Old and new pods coexist during the
  rollout: the old ones keep writing, and the daily aggregates for the
  affected days are recomputed from the raw events afterwards.
- **A release that cannot change the schema additively says so** in its
  [upgrade entry](upgrade.md), and is rare. Then the new query-server pods
  refuse to start while the old ones keep serving, and their log prints the
  one `DROP TABLE IF EXISTS … CASCADE` statement to run as the query role
  (`cocoindex_server`). Run it before the upgrade to avoid a stalled rollout
  (a `helm upgrade --wait` would otherwise time out while the pods wait for
  it), or after, when the pods restart on their own. The indexer's tables in
  the same schema are never part of it.
- **A downgrade never destroys data.** A query server older than the schema
  it finds refuses to start and tells you to roll forward.

#### Capacity

Raw request events are ~99% of the footprint, so one figure sizes it:

> **≈ 50 MB per weekday-active developer** at the 90-day default, measured at
> 241 bytes per event including indexes.

| Deployment | Steady state |
|---|---|
| 50 developers | ≈ 3 GB |
| 1,000 developers | ≈ 50–60 GB |

Both knobs are linear: request volume and `retention.rawDays`. Halving the raw
horizon halves the total. The rollups (400-day default) and the indexer's own
rows are megabytes — the indexer records *cycles that did work*, not every
poll, so its rows scale with commit activity rather than polling cadence.

Analytics lives in the target database beside the index, in its own schema.
Its size is reported inside the Indexing view under the storage group
`usage`, so the cost of analytics is visible in analytics.

#### Who can see what

Per-repository figures need no special entitlement — any caller sees them for
the repositories they can already query. Organization-wide totals, error
triage and the identity drill-down need the additive **`ccx.usage.read`**
entitlement, granted the same way as `ccx.read` ([sso.md](sso.md)) or on an
API key record:

```yaml
auth:
  apiKeys:
    - id: reporting
      secretHash: sha256:…
      label: quarterly reporting job
      entitlements: [ccx.usage.read]
```

Granting a BI role `SELECT` on the analytics schema is the **same decision**
made in a different place: it is organization-wide read. See the SQL-views
section of [insights.md](insights.md).

### Exposing the query server

The CLI, agents, and the **MCP** endpoint (`<host>/mcp` — see [cli.md](cli.md))
all reach the query server over HTTP on the same Service/port. For off-cluster
access enable an Ingress **with TLS** — and only with auth on (the chart defaults
`auth.mode: apiKey`):

```yaml
queryServer:
  ingress: { enabled: true, className: gce, host: ccx.example.com, tls: true, tlsSecretName: ccx-tls }
```

The query server serves **plain HTTP** — TLS is terminated at the Ingress.
`tlsSecretName` must name a TLS secret **you pre-create** (the chart references but
doesn't create it). Until then, `kubectl port-forward` is the simplest path.

**On GKE, prefer a Google-managed certificate + a reserved static IP** — the
recipe below avoids three separate traps we hit deploying this ourselves:

```yaml
queryServer:
  ingress:
    enabled: true
    className: gce
    host: ccx.example.com
    tls: false            # deliberate: GKE managed certs attach via the
                          # annotation, NOT spec.tls — leave this false
    annotations:
      networking.gke.io/managed-certificates: ccx-cert
      kubernetes.io/ingress.global-static-ip-name: ccx-ip
      kubernetes.io/ingress.allow-http: "false"   # step 4 — add once the cert is Active
    sslPolicy: ccx-restricted-tls   # step 5 — TLS 1.2+ with strong ciphers only
  publicUrl: https://ccx.example.com   # must match `host` (origin-only)
```

1. **Reserve the IP first** (`gcloud compute addresses create ccx-ip --global`)
   and pin it with the annotation. Without it, GKE allocates an ephemeral
   address tied to the Ingress's own lifecycle — recreating the Ingress (or the
   cluster) silently changes the IP, invalidating your DNS record and the
   certificate with it.
2. **Create the `ManagedCertificate` object** (its `spec.domains` must equal
   `host` exactly) and reference it via the annotation:

   ```yaml
   apiVersion: networking.gke.io/v1
   kind: ManagedCertificate
   metadata: { name: ccx-cert }
   spec: { domains: [ccx.example.com] }
   ```
3. **Point DNS at the reserved IP as a plain A record** — if your DNS provider
   proxies traffic (e.g. Cloudflare's proxied/orange-cloud mode), Google's
   domain validation sees the proxy's IP instead of the load balancer and the
   certificate never provisions. Use DNS-only for this name.

Provisioning is asynchronous: the certificate reports `FailedNotVisible` until
the A record is publicly resolvable, then flips to `Active` — typically 15–60
minutes after DNS propagates. Check with
`kubectl describe managedcertificate ccx-cert`.

4. **Close port 80 once the certificate is `Active`**, with the
   `kubernetes.io/ingress.allow-http: "false"` annotation above. The load
   balancer otherwise answers plain HTTP too, so a client configured with an
   `http://` URL sends its bearer token in clear. An http→https redirect would
   not prevent that — the first request, credential included, is already
   sent; with no port-80 listener the client fails to connect instead.
   Leave the annotation out of the first install: GKE accepts it beside a
   managed certificate only once the load balancer is programmed.
   Certificate renewal needs port 443 only.
5. **Refuse TLS below 1.2.** Without an SSL policy the load balancer accepts
   TLS 1.0 and CBC cipher suites, which security scans report on every host.
   Create a policy once per project, before the install that references it,
   then name it in `queryServer.ingress.sslPolicy`:

   ```bash
   gcloud compute ssl-policies create ccx-restricted-tls --global \
     --profile RESTRICTED --min-tls-version 1.2
   ```

   The chart renders a `FrontendConfig` carrying the policy and attaches it to
   the Ingress. The value works only with `className: gce`: the chart refuses
   to render it with any other class, because GKE's internal load balancer
   and other ingress controllers would ignore it. The `ccx` CLI and current
   browsers all speak TLS 1.2 or newer.

**Browser-based MCP clients.** `/mcp` validates the `Origin` header (required
by the MCP transport spec): a request carrying an `Origin` that isn't
allowlisted is refused with `403` — and with **no** `publicUrl` and no
`mcpExtraAllowedOrigins`, the allowlist is empty, so *every* request presenting
an `Origin` is refused. Set `queryServer.publicUrl` to the
deployment's public URL (`https://ccx.example.com` — origin only, no path); a
web app on another origin that embeds an MCP client needs its origin added to
`queryServer.mcpExtraAllowedOrigins`. Non-browser clients — the `ccx` CLI and
coding agents — send no `Origin` header and are unaffected.

### SSO login (OIDC)

The default auth is the shared API token above (`secrets.apiTokens`); [Access](#access-authentication--authorization) has the whole model in one place. To let engineers sign in with your company IdP instead, switch to `oidc`. This section is the **operator's half** — the chart values and their semantics; the **provider's half** (what your IdP admin registers at Okta, Entra ID, Keycloak, or a composed authorization server, and the exact values each produces) is [sso.md](sso.md) — it opens with a matrix of which recipe fits your provider. The operator's values:

```yaml
queryServer:
  publicUrl: https://ccx.example.com   # required for oidc — clients discover the server through it
auth:
  mode: oidc
  oidc:
    issuer: https://your-idp.example.com
    audience: api://ccx                # the API/resource registration's identifier
                                       #   (Entra: its client-id GUID, not the api:// URI — sso.md)
    cli:
      clientId: ccx-cli                # the public client `ccx login` uses
      # redirectPorts: [3276, 3277]    # login callback ports (the default) — advertised to the
                                       #   CLI automatically; register each at the IdP (see below)
  apiKeys:                             # optional: keys for CI/agents, working alongside SSO
    - { id: ci, secretHash: "sha256:<hex>", label: CI, scope: { mode: indexScope } }
```

**An entitlement is required by default — plan for it.** The server demands
**`ccx.read`** on every OIDC token (`auth.oidc.requiredScope`). It gates every
read operation, and cached answers never cross repository-authorization
boundaries.

A token that validates but lacks the entitlement is refused with
**`403 insufficient_scope`**, not `401` — so a rollout where nobody granted it
fails for *every* user, with an error that looks nothing like "misconfigured
entitlement". Opting out stays explicit: `requiredScope: ""` lets any
validly-audienced token from your tenant through.

**Which claim carries the entitlement is provider-determined, not a free
choice** — the server must validate the claim whose issuance your IdP gates
*per user* (Okta: the scope itself, via access policies; Entra and Keycloak: a
role). Set `requiredScopeClaim` and `requiredScopeEncoding` to the values your
provider's recipe in [sso.md](sso.md) states — each recipe ends in the
complete `auth.oidc` block.

What your IdP admin registers (and the checklist of what they send back)
lives per provider in **[sso.md](sso.md)** — start from its matrix,
[Which recipe applies to you](sso.md#which-recipe-applies-to-you) (it also
flags Entra's MCP-sign-in limitation).

Two knobs on the operator side pair with those registrations. **Callback
ports**: the server advertises `auth.oidc.cli.redirectPorts` (default
`[3276, 3277]`) to the CLI automatically, so engineers never configure a
port — but the same ports must be registered at the IdP, so if you change the
list, change the registration with it, or logins fail with an IdP-side
redirect-URI error. **Private CA**: for a self-managed IdP, add
`auth.oidc.caBundleSecret: { name: <secret> }`.

Anything beyond the shared token (`oidc`, `apiKeys` records, or any `authz:` / `audit:` / `rateLimit:` value) moves the whole auth configuration onto the **file lane** ([The lane rule](#the-lane-rule) has the exact trigger list and consequences; note even `authz: { mode: indexScope }`, the default set explicitly, flips it). In short: `secrets.apiTokens` must then be empty, and `auth.apiKeys` **records** replace shared tokens — each carries only a `sha256:` hash of its secret (safe to keep in values), the presented token becomes `ccxk_<id>_<secret>`, and rotation is editing the list + `helm upgrade`.

### API-key records

Attributable, individually revocable machine credentials — the model is in
[Access](#access-authentication--authorization); they work with or without
`oidc` (and are how CI keeps working on an SSO deployment).

#### Minting a key record

Key records are the **production static credential**: on an SSO deployment they
serve CI and coding agents alongside `oidc`, and with no IdP they serve every
caller (`auth.mode: apiKey` + records — the "Attributable keys, no IdP yet" row
of the [Access](#access-authentication--authorization) decision table). A record's secret is
**exactly 32 random bytes carried as unpadded base64url** (43 characters); the
format is pinned, so a presented token in any other shape is refused before
hashing even reaches the comparison. Generate it, never hand-pick it — you keep
the secret, your values keep only the hash:

```bash
python3 - <<'EOF'
import base64, hashlib, secrets
raw = secrets.token_bytes(32)
print("secret:    ", base64.urlsafe_b64encode(raw).rstrip(b"=").decode())
print("secretHash: sha256:" + hashlib.sha256(raw).hexdigest())
EOF
```

Put `secretHash` in the record; hand the holder `ccxk_<id>_<secret>` to use as
`CCX_API_TOKEN`. The secret is never stored server-side and cannot be recovered —
to reissue, replace the record.

The record **`id` must match `[A-Za-z0-9-]{1,64}`** — hyphens fine, **no
underscores** (that is what separates `<id>` from `<secret>` in the token), so
`id: ci-prod` works and `id: ci_prod` is rejected at startup.

A record may also carry its own agentic-query concurrency, for a service
that runs many queries at once under one key —
[One API key that runs many queries at once](#one-api-key-that-runs-many-queries-at-once).

A record's `scope` is normally `{ mode: indexScope }` (the whole index). An
explicit `{ mode: repoAllowlist, repos: [<repo-uid>, …] }` also exists
— `ccx repos` prints each repo's stable uid ([cli.md](cli.md)) — but, like
`codeHostMirrored`, once the deployment declares any `codeHosts` instance it is
**refused at startup** unless you accept the instance-key binding contract
(`authz.attestations.instanceBindingContractAccepted`, described
[below](#code-host-mirrored-authorization)): repo uids embed the instance key, so
a re-pointed key would silently re-bind the allowlist to another installation's
repos.

### Code-host-mirrored authorization

> The IdP-side half of this mode — making the access token carry your
> `mappingClaim` byte-identical to the code host's stored linkage value
> ([Identity-mapping topologies](#identity-mapping-topologies) names the
> value per route) — is in
> [sso.md → Verifying before rollout](sso.md#verifying-before-rollout).

By default every authenticated caller can search everything indexed (`authz.mode: indexScope` — the index config repo is the access authority, by governing what gets indexed). With **`codeHostMirrored`**, results instead mirror each signed-in engineer's **real code-host permissions**: public repos serve any authenticated user; a private repo serves only callers whose IdP identity maps to a code-host account with read access — and to everyone else it is **indistinguishable from a repo that doesn't exist** (the same 404, no name, no counts). Requires `auth.mode: oidc`. API-key records are deliberately *not* mirrored — a key has no code-host identity; its own `scope` governs it, so CI and agents keep working.

```yaml
authz:
  mode: codeHostMirrored
  attestations:                          # the acknowledgments your routes need — below
    contextControlReviewCompleted: true
    instanceBindingContractAccepted: true
  codeHosts:
    github.com:                          # same key as your codeHosts registry entry
      identityMapping: codeHostLookup    # join the IdP claim against GitHub's own SSO linkage
      mappingClaim: email                # the value GitHub's linkage records (usually the SSO email)
      permissionCredential:
        appId: "<app-id>"                # the indexer App reused (default) — or a dedicated authz App
        privateKeySecret: { name: ccx-github-app }
      approvedOrgs:                      # the governance boundary: only these installations are ever consulted
        - { orgId: <org-id>, installationId: <installation-id> }
```

**The mode is deployment-wide, so every registry instance needs a block.**
`authz.mode` is one setting for the deployment, and startup **refuses** a
`codeHosts` registry entry with no matching `authz.codeHosts` block —
an unconfigured instance could not be permission-checked, so every non-public
repo on it would fail closed with nothing saying why. A deployment spanning
instances with different linkage (a GHES instance mirrored, a github.com org
whose engineers use personal accounts) declares the linkage-less one
**`identityMapping: publicOnly`**: every principal is unmapped there, so its
public repos serve everyone and its private repos serve no one, while the
mirrored instance works normally.

```yaml
    github.com:
      identityMapping: publicOnly        # no linkage to mirror: public repos serve, private ones don't
      permissionCredential: { appId: "<app-id>", privateKeySecret: { name: ccx-github-app } }
      approvedOrgs: [ { orgId: <org-id>, installationId: <installation-id> } ]
```

`publicOnly` still needs the App credential and `approvedOrgs` — deciding a
repo *is* public is itself a verified code-host read, and it is made against
approved installations only. It takes no `mappingClaim` and no mapping
credential; naming one is rejected at startup rather than sitting inert.

#### App permissions

Reusing the indexer App is the default: every GitHub App already carries the `Metadata: read` the permission checks need, one installation covers both roles, and adding a repo stays a single grant.

- **Organization → Members: Read-only makes `ccx repos` fast.** With it the
  walk answers the engineer's permission on up to a hundred repos per
  request instead of one call per repo ([Behavior to expect](#behavior-to-expect)
  below); without it everything still works, one call per private repo,
  and the server logs one warning per installation. Org-level SAML mapping
  requires the same permission.
- **Org-level SAML mapping needs two org permissions** — **Organization →
  Members: Read-only** and **Organization → Administration: Read-only**.
  GitHub's docs suggest members-read suffices for `externalIdentities`, but
  in practice the parent `samlIdentityProvider` field errors `Resource not
  accessible by integration` until administration-read is also approved on
  the installation.
- **The [pre-flight check](#pre-flight-check) cannot confirm the App's own
  grant** — it runs with an org-owner token. A missing grant surfaces at
  rollout as the mapping probe failing loud: private-repo checks on that
  instance answer `503` until the permission lands.
- **A dedicated, metadata-only authz App** is the hardening option when you
  want the internet-facing query server to hold no content-capable key, a
  separate API rate budget, or App-level audit attribution — the values
  shape is identical, just a different `appId` and key Secret.
- **Find the ids:** `orgId` from `GET /orgs/<org>` (`.id`); `installationId`
  from the App installation page's URL.

#### Installation scope

An installation limited to **selected repositories** is fine — org-wide is not
required. What every check needs is that the repository is **covered by an
approved installation**: the check first asks GitHub which installation covers
the repo, then mints that installation's token, then reads the repo through it.

- A repo **no approved installation can see** — removed from the App's
  selection, deleted, or moved to an org outside `approvedOrgs` — is
  **denied**: `ccx repos` leaves it out and counts it in the terminal audit
  event's `denied_by_reason` under `repo_gone`; a command naming it answers
  `404`; the query server logs a warning naming it (once per repo per
  decision TTL). The server cannot tell the three causes apart. A public
  repo outside the selection still serves (it is readable under any
  installation). Remove the repo from the config repo, or add it back to
  the installation.
- A repo inside an org **where the App is installed but which is missing
  from `approvedOrgs`** cannot be verified → the check is *indeterminate*
  and the repo answers **`503`** on every request, naming the repo
  (`repo_unverified`, "unapproved installation") — including public repos.
  Not a `404`, not a startup rejection: startup verifies the App's own
  identity, not which repos its installations cover. An `approvedOrgs` pair
  the App cannot read (the wrong App's key, or a stale installation id)
  makes every repo whose name GitHub no longer answers at `503` too, naming
  the pair; nothing is denied on evidence from an unreadable pair.
- **Reusing the indexer App** (the default) makes the selection self-consistent:
  a repo the App cannot see cannot be indexed, so *indexed ⊆ selected* holds by
  construction. Then the one list to keep in step is `approvedOrgs` — every org
  that owns an indexed repo, with its installation id.
- With a **dedicated authz App**, its selection is a second list you own: add a
  repo to the index and to that App's installation together.

A pre-deploy check that walks the index config and asserts each repo's org is in
`approvedOrgs` (and, for a dedicated App, each repo is in its selection) turns
drift into a failed pipeline instead of a `503` in production.

#### Identity-mapping topologies

Pick the row matching where your SSO linkage lives. Rows are chosen **per
instance**: a deployment can put one instance on the GHES SCIM route and another
on github.com org-level SAML — each block is validated and resolved on its own,
and `mappingClaim` is read per instance, so naming the same claim on both (say
`upn`) is fine even though one compares it against the SCIM `userName` and the
other against the SAML NameID.

| Linkage | Extra values | Extra credential |
|---|---|---|
| GitHub org-level SAML (common case) | — (the block above) | none extra — the App itself reads the org's `externalIdentities`, so it must hold **Organization → Members: read + Administration: read** ([App permissions](#app-permissions)) |
| GitHub enterprise-level SAML / EMU (github.com) | `enterpriseSlug: <slug>` + `identityMappingCredential: { patSecret: { name: … } }` | enterprise-owner classic PAT, `read:enterprise` only |
| **GHES via the enterprise lookup** (recommended — [below](#ghes-instance-wide-saml)) | the same pair: `enterpriseSlug: <slug>` + `identityMappingCredential: { patSecret: { name: … } }` | enterprise-owner classic PAT, `read:enterprise` only |
| **GHES via the username route** (usernames managed by your IdP — [below](#ghes-instance-wide-saml)) | `identityMapping: claim` + `identityClaim: <claim>` (the claim carrying the GHES login) + `identityClaimType: username`; attest `ghesManagedUsernames` | none |
| **GHES with SCIM provisioning** (fallback — [below](#ghes-instance-wide-saml)) | `identityMappingCredential: { patSecret: { name: … } }`; attest `ghesScimPatAccepted` | enterprise-owner classic PAT, `scim:enterprise` (GHES 3.16+; `admin:enterprise` on 3.13–3.15) |
| GitLab | `externProvider: <extern-provider>` (the `extern_uid` provider, e.g. `saml`); `permissionCredential: { tokenSecret: { name: … } }` | GitLab admin token (the identity lookup requires it) |
| **No linkage to mirror** (personal accounts, no SSO) | `identityMapping: publicOnly` — public repos serve everyone, private ones no one | none |

There is no `identityMapping` value named after a code host: the value is
`codeHostLookup` (the code host stores the linkage; we look it up), `claim`
(the token carries the code-host identity), or `publicOnly`. Which *lookup*
runs under `codeHostLookup` follows from the instance — its provider, whether
its host is github.com, whether you mounted a mapping credential, and whether
`enterpriseSlug` is set (on GHES it selects the enterprise lookup over SCIM).

##### GHES: instance-wide SAML

GHES authenticates at the instance level, so `organization.samlIdentityProvider`
— the field the github.com route reads — is always `null` there, whatever your
SSO looks like. Three routes work instead; **the enterprise lookup is the
recommended one** wherever a read-only enterprise-owner PAT is obtainable,
because it has no attestation, no provisioning-capable credential, and no
assumptions about how your IdP spells identities.

- **The enterprise lookup — recommended.** `identityMapping: codeHostLookup`
  with `enterpriseSlug` and `identityMappingCredential.patSecret`; the
  credential is an **enterprise-owner classic PAT with `read:enterprise`**
  only — read-only, no attestation. GHES runs SAML and SCIM at the
  enterprise scope, so this is the same `enterprise(slug: …) …
  externalIdentities` lookup the github.com enterprise row uses, pointed at
  the instance's single enterprise (the slug shows in the enterprise
  settings URL, `https://<ghes-host>/enterprises/<slug>`). The server-side
  join accepts **either** stored linkage field byte-for-byte (the SAML
  `NameID` **or** the SCIM `userName`) so it works whether your IdP
  provisions the login or the work email as the identity. Startup probes
  the PAT with a one-identity read and warns ahead of its expiry
  ([Behavior to expect](#behavior-to-expect)).
- **The username route — the no-credential default.** `identityMapping: claim` with
  `identityClaimType: username`, plus the `ghesManagedUsernames` attestation.
  The claim must carry the **GHES login**, and the attestation is your
  statement that logins are IdP-derived and users cannot rename themselves
  (otherwise a username is a pointer someone else can re-point). No extra
  credential: the login is resolved to the immutable numeric user id and
  everything keys on that.
- **With SCIM — the attested fallback.** `identityMapping: codeHostLookup`
  plus `identityMappingCredential.patSecret` (no `enterpriseSlug` — its
  presence selects the enterprise lookup above) and the
  `ghesScimPatAccepted` attestation. The credential is an
  **enterprise-owner classic PAT with
  `scim:enterprise`** — GHES's instance SCIM API does not accept GitHub App
  callers or fine-grained tokens. The scope name changed in GHES 3.16: older
  instances (3.13–3.15) take `admin:enterprise` instead, which is also what
  the `gh` CLI's generic hint for enterprise endpoints still says. That PAT can
  also *provision and deprovision* identities, which is why enabling this
  route requires attesting to it: you are accepting a provisioning-capable
  credential in the read path. Startup probes this PAT with a one-identity
  SCIM list and warns ahead of its expiry
  ([Behavior to expect](#behavior-to-expect)).

  The join is against the SCIM **`userName`** — not the SAML NameID, not
  `externalId`, not an `emails[]` entry. Your `mappingClaim` value goes into a
  `userName eq "…"` filter, the result is re-compared **byte-for-byte** by the
  server, the record must be `active`, and its `userName` is then resolved to
  the immutable numeric user id. Case differences are not folded: a
  case-variant is treated as no match, i.e. unmapped. (`mappingNormalization:
  lowercaseEmail` lowercases the *claim* side only, so it helps only where the
  stored `userName` is already lowercase.)

  **This route completes only where the provisioned `userName` is the GHES
  login.** The SCIM record exposes no login, so the server resolves the
  `userName` itself via the Users API — and where your IdP provisions the
  work email as `userName` (Okta commonly does), GHES derives a different
  login (`jane.doe@corp.com` becomes `jane-doe`), that resolution 404s, and
  **every caller unmaps** even though the SCIM filter matches. That estate
  uses the enterprise lookup above, which joins on the SCIM `userName`
  directly. The [pre-flight check](#pre-flight-check) below covers both
  halves of the chain.

`codeHostLookup` **without** a mapping credential is the org-level route and is
rejected at startup on a GHES instance, naming these alternatives — it would
otherwise start cleanly and fail every private-repo check with a `503`.

Nothing requires the IdP minting your tokens to be the IdP your code host
federates to: a deployment can take tokens from Entra ID while GHES takes SAML
from Okta. What must line up is the *value* — the claim you name must equal
your route's stored linkage value byte-for-byte: the `NameID` or SCIM
`userName` on the enterprise lookup, the `userName` on the SCIM route, the
login on the username route. Pick the claim that carries it
([sso.md](sso.md) covers what each IdP can emit).

#### Attestations

**Two attestations** are deliberate, named acknowledgments of facts the server cannot verify itself, so it refuses to start without the one your configuration needs (which is which is spelled out after the two):

- `contextControlReviewCompleted`: you reviewed whether context controls (org/enterprise IP allowlists, IdP conditional access) guard your code host, and either none are in use or you re-imposed the equivalent at this deployment's own front door. No server-side check can see a caller's device or source IP the way your code host does.
- `instanceBindingContractAccepted`: you accept the **instance-key binding contract** as an organizational rule — a `codeHosts` key is permanently bound to one installation; never re-point its `baseUrl` and never reuse a key (relocation = a new key + a reindex). Mirrored decisions are keyed by `{provider}:{instance}:{repo id}`, so a re-pointed key would evaluate *another installation's* same-numbered repos. Every startup logs an `instance-binding snapshot` line — diff it across rollouts.

The two are required under different conditions. `contextControlReviewCompleted` is required whenever `codeHostMirrored` is on. `instanceBindingContractAccepted` is required only while the deployment declares `codeHosts` instances **and** uses uid-scoped authorization (mirrored mode, or an apiKey `repoAllowlist` scope) — and setting it when nothing needs it is **rejected at startup as dead config**, so it cannot sit in your values as a no-op. It substitutes for mechanical binding guardrails that have not shipped yet, so expect it to become unnecessary in a later release.

Three more attestations exist, each required only by the route that reads it,
and each described in its topology row above: `ghesScimPatAccepted` (the GHES
SCIM route's provisioning-capable PAT), `ghesManagedUsernames` and
`gitlabManagedUsernames` (a username claim is authoritative only where your IdP
controls usernames and self-rename is off). Startup names the missing one.

#### Behavior to expect

An engineer who has never signed into GitHub through your SSO has no linkage row and sees public repos only; the self-service fix is one visit to `https://github.com/orgs/<org>/sso`. A check the server *cannot* complete — code-host outage, rate limiting, a missing App permission, an **expired or revoked mapping credential** (an enterprise-lookup or GHES SCIM PAT) — fails closed as `503`, never a silent grant and never a silent public-only downgrade.

Two consequences worth planning for:

- **An unmapped engineer is quietly under-granted, not refused.** No error
  distinguishes "your identity does not map" from "you have no access to that
  repo" — to the caller both are the same 404. So a mapping mistake looks
  like a quiet, partial rollout rather than a failure, which is why the
  verification below matters more here than it would for a setting that
  breaks loudly. The audit stream does tell the two apart — the `reason`
  field under [Verifying a rollout](#verifying-a-rollout).
- **A renamed or transferred repository keeps serving, with no action.**
  Checks are anchored to the immutable repo id: the stored owner/name is
  resolved through GitHub's redirect table (the same lookup the `ccx repos`
  walk makes), so a rename, a transfer to another org in `approvedOrgs`, or
  an org rename verifies by id and the grant runs in the repository's
  current org. Two things lag until the config entry is updated: `ccx repos`
  shows the stored (old) name, and `--repo <new-name>` does not resolve. To
  update it, remove the entry, wait one refresh interval, then add it under
  the new name — this drops and re-walks the repository (embeddings are
  shared by content, so the walk is the cost). A private repository
  transferred to an org outside `approvedOrgs` reads as `repo_gone`
  ([Installation scope](#installation-scope)); a stored name that another
  repository has since taken reads as `alias_reclaimed` — remove its entry,
  and add the indexed repository under its current name if you still want
  it.

**A mapping PAT's expiry is announced ahead of time and checked at startup.**
The PAT routes — the enterprise lookup (github.com or GHES) and the GHES
SCIM route — hold a classic
PAT that expires on a date you chose when issuing it, and that GitHub states
on every response the PAT authenticates. You do not have to track that date by
hand; the query server acts on it three ways:

- **A daily `WARNING` from `authz.credentialExpiryWarningDays` (default 14)
  days out** (`mapping PAT expires …`) read off every call the PAT makes.
  Alert on it and rotate before the date.
- **A startup probe of the PAT itself**, with the route's own cheapest read
  (a one-identity enterprise `externalIdentities` read on the enterprise
  lookup; a one-identity SCIM list on the SCIM route). A
  PAT that is expired, revoked, or missing its scope (or, on the SCIM
  route, a GHES instance
  without SCIM provisioning) latches the instance nonconformant at rollout,
  and **every request on that instance answers `503`, public repos
  included**, until a rollout carries a working PAT. That is deliberate:
  otherwise each private-repo check fails on its own while public repos keep
  serving, which looks like a partial outage rather than the credential
  problem it is.
- **An INFO line from the first successful probe** naming the expiry date and
  the days remaining — diff it across rollouts like the `instance-binding
  snapshot`.

Caching sets how fast a change reaches callers: **permission decisions 300 s**
(`authz.permissionDecisionCacheTtlSeconds`) and **identity mappings 3600 s**
(`authz.identityMapCacheTtlSeconds`). A grant, a revocation, or a first-time SSO
link propagates within its window plus the access token's remaining lifetime.

**Request cost**, for sizing the App's rate budget: a *cold* decision for one
(engineer, repo) pair costs 4 code-host calls (locate the installation, fetch
and id-verify the repo, resolve the id to a login, read the collaborator
permission) plus, once per engineer per mapping TTL, the identity lookup (2
calls on the GHES SCIM route). A public repo settles in 2. Within the decision
TTL a repeat costs **nothing**. A search names at most 10 repositories, so its
worst case is ~40 calls fully cold and zero warm; `ccx repos` (and the
Insights views that list repositories) checks each indexed repo once per TTL
window. It looks the repos up in batches — one GraphQL request per 32
candidates under one installation, up to 8 requests in flight per installation,
all installations at once: public repos cost nothing there, and when the
installation grants **Organization → Members: Read-only** the same request
answers the engineer's permission on each private or internal repo they can
read, so those cost nothing either. What still costs one call each: every
repo the engineer cannot read (the batch never settles a denial), and every
private or internal repo under an installation without that grant; those
per-repo calls run at most `authz.listReposCheckConcurrency` (default 10) at
a time. The query server logs, once per installation, whether the grant is
present; a missing one reads `grants no Organization Members (read)` and
names the fix. What a cold walk takes is a few round trips, not one per
repository: each installation's setup (locate, mint, map the engineer, read
their login), one or two rounds of batched requests, then the refusals. The
audit line's `provider_busy_ms` against `provider_ms` shows whether a slow
request waited in series or in parallel
([security.md](security.md#logging--audit)). Size the envelope as active
engineers × indexed repos per TTL window. On GHES the ceiling is your
instance's own rate-limit setting (often disabled by default) rather than a
per-installation hourly quota.

#### Pre-flight check

Before the rollout, confirm the linkage exists and records the exact value your
claim carries. The query is per topology — each one only sees its own level.

**GitHub org-level SAML** (org-owner token):

```bash
gh api graphql -f query='query { organization(login: "<org>") { samlIdentityProvider { externalIdentities(first: 3, membersOnly: true) { nodes { samlIdentity { nameId } user { login } } } } } }'
```

`nameId` must byte-match your `mappingClaim` values (typically the SSO email). A `null` `samlIdentityProvider` means this **org-scoped** query sees no org-level SAML linkage. On github.com with org-level SAML that is the thing to fix before going further. But `null` is also what the query returns when the linkage legitimately lives somewhere this query cannot see — use the matching check instead:

**Enterprise lookup** (github.com enterprise-level, and GHES with
`enterpriseSlug` — the `read:enterprise` PAT):

```bash
gh api graphql -f query='query { enterprise(slug: "<slug>") { ownerInfo { samlIdentityProvider { externalIdentities(first: 3, userName: "<claim-value>") { nodes { samlIdentity { nameId } scimIdentity { username } user { login databaseId } } } } } } }'
```

(Against GHES, point `gh` at the instance with `GH_HOST=<ghes-host>`.) A pass
is one node whose `samlIdentity.nameId` **or** `scimIdentity.username` equals
your claim value byte-for-byte **and** whose `user` is non-null — an unlinked
identity or a node matching on neither field means that engineer would be
unmapped. A `null` `ownerInfo` or an error names the fixes: the slug, SAML not
configured, or a PAT that is not an enterprise owner's with `read:enterprise`.
Don't add `membersOnly: true` here — the server's lookup doesn't send it
either: at the enterprise scope the flag does not mean org membership (on
GHES it filters to enterprise *administrators*), so it empties the result
for ordinary engineers.

**GHES with SCIM** (the `scim:enterprise` PAT), which is instance-scoped, so the
org query above always returns `null` regardless of your SSO:

```bash
curl -H "Authorization: Bearer <scim-pat>" 'https://<ghes-host>/api/v3/scim/v2/Users?filter=userName%20eq%20%22<claim-value>%22'
```

One `active` result whose `userName` equals your claim value byte-for-byte is
the first half. The chain has a second half the server also runs — the
`userName` must **be** the GHES login:

```bash
curl -H "Authorization: Bearer <scim-pat>" 'https://<ghes-host>/api/v3/users/<that-userName>'
```

A `200` whose `login` echoes it back is a pass. A `404` here (typical where
the provisioned `userName` is the work email and GHES derived the login)
means every caller on this route unmaps: switch to the enterprise lookup
above. An empty `Resources` list on the first call means that engineer would
be unmapped; a `404` or `403` there usually means SCIM provisioning is not
enabled on the instance — in which case this route is unavailable and the
username route applies.

**GHES without SCIM**: there is no server-readable linkage query to run.
Verify by decoding a test user's token and confirming the claim you named
carries exactly their GHES login — [sso.md → Verifying before
rollout](sso.md#verifying-before-rollout).

#### Verifying a rollout

There is **no dry-run or preview mode**: nothing reports, ahead of enforcement,
which repositories each engineer would get. Verify it this way instead.

**Before enforcing**, in a non-production deployment with the same values, run
`ccx repos` as a test user. Under mirrored mode that listing *is* the
authorization walk, so it enumerates exactly what that principal may read —
check one engineer who should see a private repo and one who should not.

**Once enforcing**, the audit stream carries the answer for real traffic. The
query server emits a structured `repo_decision` JSON event per named repository
on the `cocoindex_code_plus.audit` logger, carrying the principal, the
operation, the outcome (`allow` / `deny` / `indeterminate`), and (whenever
authorization actually ran) the repository uid in plain text. Every `deny`
and `indeterminate` also carries a **`reason`**, from a closed vocabulary:

| Outcome | `reason` | Meaning |
|---|---|---|
| `deny` | `unmapped` | the engineer's identity maps to no code-host account on this instance (on github.com: in the repo's org) — the public-only under-grant, named |
| `deny` | `no_access` | mapped, but the account holds no read grant on the repo (or is suspended / blocked) |
| `deny` | `repo_gone` | the code host no longer serves the repo to this deployment: a GitLab project that no longer exists, or a GitHub repo no approved installation can see (removed from the App's selection, deleted, or moved to an org outside `approvedOrgs`) — the index is stale; remove the repo from the config repo, or add it back to the installation |
| `deny` | `alias_reclaimed` | GitHub: the stored owner/name now names a different repository (the name was reused after a rename or transfer); the indexed repo is never served under it and the other repo is never evaluated — remove the repo's config entry, and add the indexed repo under its current name if you still want it |
| `deny` | `not_allowlisted` | an API-key record's `repoAllowlist` scope excludes the repo |
| `indeterminate` | `provider_throttled` | the code host rate-limited the check; `Retry-After` when it stated one |
| `indeterminate` | `provider_unavailable` | code-host outage or malformed answers past the retry budget |
| `indeterminate` | `credential_failure` | the App key, PAT, or token was refused — rotate or re-permission it |
| `indeterminate` | `mapping_config_error` | the linkage lookup itself failed: several directory matches, no SAML provider, a GraphQL error (often a missing App permission) |
| `indeterminate` | `outside_governance_boundary` | a non-public repo is now owned by an org outside `approvedOrgs`, or by a user account |
| `indeterminate` | `repo_unverified` | GitHub: the repo could not be verified by id — the App is installed on its org but that installation is not in `approvedOrgs`, or an `approvedOrgs` pair cannot be read by the App (the message names the pair), or the lookup answered something other than a repo or a clean "not found" — the message names the repo; fix `approvedOrgs` or the App's installations |
| `indeterminate` | `instance_unavailable` | the instance is latched nonconformant, or no `authz.codeHosts` block covers it |

Aggregating `allow` events by principal reconstructs precisely what each
engineer was granted; `deny` and `indeterminate` show what was withheld and what
could not be determined, and why. `ccx repos` emits no per-repository events
(a listing would otherwise be a member list), so its terminal `request` event
carries **`denied_by_reason`** instead — the withheld candidates counted per
reason, e.g. `{"unmapped": 12}`. Two rules cover the mapping question:

- **alert on `reason: "unmapped"`** (per repository) and on
  `denied_by_reason.unmapped > 0` (listings) — every non-public decision an
  unmapped engineer triggers, `ccx repos` included, now says so; after a
  linkage rebuild, a burst of these names exactly who was left out;
- read `no_access` and `allow` on private repositories as proof the mapping
  resolved — the mapped account id itself is never logged.

One caveat stands: the stream is **post-enforcement and traffic-driven** — it
says nothing about an engineer who has not used the tool yet, which is what
the `ccx repos` check above is for.

Three more log lines are worth alerting on: the mapping tripwire, warning that
a principal re-resolved to a *different* immutable account id (an upstream
rebind or directory churn); the `instance-binding snapshot` emitted at every
startup — diff it across rollouts to detect a re-pointed instance key; and the
mapping PAT expiry warning (`mapping PAT expires`), logged once a day from
`authz.credentialExpiryWarningDays` (default 14) days before the PAT lapses
([Behavior to expect](#behavior-to-expect)).

### Timeout chain

The server enforces a per-request deadline (`queryServer.requestDeadlineSeconds`,
default **60 s**): an over-deadline request is cancelled and answered with a
clear `503` (or, mid-tool on `/mcp`, a `deadline_exceeded` tool error). For that
answer to reach the caller, the transport in between must time out *later* than
the server:

**ingress (75) > server deadline (60 + a ≤5 s grace)**

- The chart's default implements this: `queryServer.ingress.timeoutSeconds: 75`.
  **If you raise `requestDeadlineSeconds`, raise the ingress as well** —
  nothing auto-derives it.
- **The ccx CLI needs no retuning.** Its timeouts are deliberately not
  coordinated with the server: connects fail on a fixed 10 s bound, and the
  read ceiling is a generous fixed 600 s (2400 s for `ccx ask`) that only
  catches a dead network path or a wedged server — the server's own error
  always arrives first. A custom REST/MCP client must still keep its own
  timeout above the chain.
- **[Agentic query](#agentic-query) has its own, much longer deadlines** —
  one per [effort level](#effort-levels), up to 1200 s at `high` by default —
  and one backend timeout covers every route, so the ingress must clear the
  largest: **ingress (1230) > agentic `high` deadline (1200 + ≤5 s)**. Raising the ingress
  budget does not weaken the low-level routes: their own 60 s server deadline
  still answers first, and the ingress is only the backstop behind it. The
  chart enforces this at render time — enabling `agentQuery` while leaving the
  ingress at 75 s fails `helm upgrade` with the required value, rather than
  deploying a service whose load balancer cuts off the queries it is waiting
  on.
- The **ingress budget is controller-specific** and the chart emits the right
  form for the classes it knows: `gce`/`gce-internal` get a `BackendConfig`
  with `timeoutSec` attached via the Service (GKE's default backend timeout is
  30 s — *below* the server deadline, so leaving it unset cuts long requests
  off first); `nginx` gets the `proxy-read/send-timeout` annotations. Any other
  controller: set its equivalent yourself via `queryServer.ingress.annotations`.
- The server also caps concurrency (`queryServer.maxConcurrentRequests`,
  default **64** per pod): past capacity, requests get an immediate `503`
  (retryable) while `/health` stays green — scale `replicaCount` if you see
  sustained capacity 503s.

### Rollouts and pod shutdown

A rollout, a scale-down, or a node drain replaces query-server pods while
clients keep calling. Two things keep those requests from failing:

- **A shutdown delay.** When Kubernetes marks a pod for deletion, the pod
  keeps serving for `queryServer.shutdownDelaySeconds` (default **10 s**)
  before the server is told to stop, so your ingress stops routing to it
  first. Without the delay the server stops listening at once while the
  ingress still sends it traffic for a few seconds, and requests fail or
  stall on every rollout. `0` disables the delay.
- **In-flight requests finish.** Once told to stop, the server accepts no new
  connections and completes every request already running. The pod's
  `terminationGracePeriodSeconds` is derived to allow for that — the delay,
  plus the longest request deadline, plus 10 s: **80 s** by default, and
  **600 s** with [Agentic query](#agentic-query) enabled — the chart caps it
  there, GKE Autopilot's maximum. You don't set it. A question asked at an
  [effort level](#effort-levels) whose deadline runs longer (`high`, 1200 s
  by default) can therefore be cut off when its pod is replaced; the caller
  gets an error and asks again.

10 s is enough for ingress-nginx. A cloud load balancer that programs its
endpoints from outside the cluster can take longer to stop sending traffic to
a removed pod. To check yours, poll `/health` through the public URL a few
times per second while you run
`kubectl -n ccx rollout restart deploy/ccx-cocoindex-code-plus-query-server`
(the quickstart's release and namespace; substitute yours). Every probe
should answer `200` quickly; if some fail or stall, raise
`shutdownDelaySeconds`.

### GKE notes

- **Autopilot** requires CPU/memory **requests** on every container — set
  `queryServer.resources`, `indexer.resources`, `database.bundled.resources`.
  Starter values (see `values-gcp.yaml`): query server `requests {cpu: 250m,
  memory: 512Mi}` / `limits {cpu: 1, memory: 1Gi}`; indexer `requests {cpu: 250m,
  memory: 512Mi}` / `limits {cpu: 1, memory: 2Gi}` (embedding + chunking is the
  heavier path). With the symbol index off, the 2Gi limit covers first passes
  of up to about 190 MiB of source at once; with it on, size for the symbol
  step too — see [Indexer memory sizing](#indexer-memory-sizing). Size
  Postgres to your corpus.
- If an **org policy forbids external node IPs** (`compute.vmExternalIpAccess`),
  create the cluster with **private nodes** + a **Cloud NAT** for egress, and grant
  the node service account `roles/artifactregistry.reader` if pulling from
  Artifact Registry.

### EKS / AWS notes

The friendliest path on EKS pulls images from **your own ECR via IAM** — no
in-cluster pull secret at all:

1. **Mirror** the two images into ECR (see [Air-gapped / relocate images](#air-gapped--relocate-images))
   and set `images.{indexer,queryServer}.repository` to the ECR repo URIs.
2. **Grant the pull role** — attach `AmazonEC2ContainerRegistryReadOnly` to the
   node group role (or a pod role via **IRSA**), then **omit `imagePullSecrets`**.
   Add an **ECR VPC endpoint** to keep image pulls in-VPC.

- **Database:** RDS / Aurora **PostgreSQL** with the `pgvector` extension enabled;
  point `database.target`/`internal` at it via `existingSecret`. RDS presents
  a certificate signed by an **Amazon RDS root CA** that is not in system
  trust stores — download the
  [region bundle](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html),
  mount it via `indexer.extraVolumes`, and use
  `sslmode=verify-ca&sslrootcert=<mounted-path>`
  (see [Database TLS](#database-tls)). Plain `require` also connects (encrypts
  without authenticating the server).
- **Secrets:** AWS **Secrets Manager** → k8s Secrets (External Secrets Operator or
  the Secrets Store CSI driver) → the chart's `existingSecret` fields.
- **Ingress/TLS:** the **AWS Load Balancer Controller** (`queryServer.ingress.className: alb`)
  with an **ACM** certificate via `queryServer.ingress.annotations`
  (`alb.ingress.kubernetes.io/certificate-arn`); TLS terminates at the ALB.
- **Node arch:** releases **after 0.1.12** are **multi-arch**
  (`linux/amd64` + `linux/arm64`) — Graviton (or any arm64) nodes work; the
  kubelet pulls the matching arch automatically. Releases **0.1.12 and earlier**
  are amd64-only: schedule those on **x86_64** nodes.

## Verify the install

The same checks our own release automation runs against every deploy — worth
running once after any install or upgrade, in this order (each isolates a
different layer):

```bash
URL=https://ccx.example.com            # or http://127.0.0.1:8080 via port-forward

# 1. The server is up and running the version you installed:
curl -fsS $URL/health                  # {"status":"healthy","version":"<X.Y.Z>",...}

# 2. Auth is actually on — an unauthenticated search must be refused:
curl -s -o /dev/null -w '%{http_code}\n' -X POST $URL/code/v0/semantic_search \
  -H 'Content-Type: application/json' -d '{"query":"x","limit":1}'   # expect 401

# 3. The index is built and queryable end to end:
export CCX_SERVER_URL=$URL CCX_API_TOKEN=<your-token>
ccx repos                              # lists your indexed repos once built
ccx search --repo <owner>/<repo> "some phrase from that codebase"

# 4. MCP answers at the documented URL, in place — expect 200, never a 3xx:
curl -s -o /dev/null -w '%{http_code}\n' -X POST $URL/mcp \
  -H "Authorization: Bearer $CCX_API_TOKEN" -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"verify","version":"0"}}}'
```

**Wiring up your own callers?** The server publishes its OpenAPI description at
`GET /openapi.json` — every route, request and response shape, generated from
the running version rather than transcribed here:

```bash
curl -fsS $URL/openapi.json
```

**No token needed** — the description is what a team reads *before* anyone
issues them one, so it is auth-exempt like `/health`. It describes the
interface only; every route that returns code or index data still requires a
credential. Feed the JSON to your client generator or API browser. Note the
paths are **versioned and namespaced** — `/code/v0/semantic_search`, not
`/search`.

The interactive Swagger / ReDoc pages are not served: they load their
JavaScript from a public CDN, which is both a third-party script in your
operators' browsers and a blank page on a network without egress to it. Point
your own API browser at the JSON instead.

Notes on reading the results:

- `/code/v0/semantic_search` returns **503** until the indexer's first pass
  finishes — that's "not built yet", not "broken". Watch the indexer logs; it
  flips to results with no restart needed.
- **Pass `--repo` when running the CLI outside a git checkout** (CI jobs,
  containers, scripts): interactively the CLI infers the repo from the checkout
  you're standing in, and with no checkout it errors with "No repo specified
  and none detected" — which is easy to misread as the index not being ready.
- If step 3 works over `port-forward` but not through your ingress URL, the
  problem is the ingress/TLS layer, not the deployment — recheck
  [Exposing the query server](#exposing-the-query-server).
- Run step 4 **without** `-L`. When the ingress sends HSTS, curl turns an
  `http://` redirect into `https` on its own, so a server that redirects
  passes a `curl -L` check while MCP clients fail.

## Air-gapped / relocate images

The chart is registry-relocatable. Mirror the images into your registry and point
the chart at them:

```bash
VERSION=<X.Y.Z>                        # re-run the image copy for each version you adopt
for img in ccx-indexer ccx-query-server; do
  skopeo copy --all docker://ghcr.io/cocoindex-io/$img:$VERSION docker://<your-registry>/ccx/$img:$VERSION
done
helm pull oci://ghcr.io/cocoindex-io/charts/cocoindex-code-plus --version $VERSION
helm install ccx ./cocoindex-code-plus-$VERSION.tgz -n ccx --create-namespace \
  --set images.indexer.repository=<your-registry>/ccx/ccx-indexer \
  --set images.queryServer.repository=<your-registry>/ccx/ccx-query-server \
  -f values-secret.yaml
```

Run these from a **connected host**. `skopeo copy` needs image pull access (your
pull token); the **chart is public**, so `helm pull` needs no auth. `--all`
copies every architecture **plus the SBOM/provenance attestation manifests** —
the `unknown/unknown` entries you'll see next to `linux/amd64` / `linux/arm64`
on package pages are those attestations (build metadata, never selected by a
runtime), not broken images. `helm pull` fetches the chart `.tgz` — carry that to the disconnected side
(or re-host it in your own OCI registry) so the install never reaches GHCR. The
image copy is **per version**: only versions you actually upgrade to need
mirroring — re-run the copy (and `helm upgrade`) each time you move to a new one.

**Ask us for an offline-entitled license.** A standard license validates against
`api.keygen.sh` at startup ([License key](#license-key)), which a disconnected
deployment cannot do; an offline-entitled one is issued for exactly this case
and needs no network. With the images mirrored and that key in place, the
deployment needs **no egress to us**. The only remaining outbound dependency is
your **embedding provider** (the `OPENAI_API_KEY` / LiteLLM call); point it at a
self-hosted / in-VPC model to run fully air-gapped.

**Developers' CLI from your own index.** Mirror the `cocoindex-code-plus`
package of each version you adopt into your package index too, and set
`queryServer.cli.installCommand` to the command that installs it from there
(`{version}` becomes the release), so every upgrade line `ccx` prints names a
command that works on your network — [rollout.md](rollout.md#the-server-side-values).

## Operate

```bash
helm upgrade ccx oci://ghcr.io/cocoindex-io/charts/cocoindex-code-plus --version <X.Y.Z> -n ccx -f values-secret.yaml
kubectl -n ccx logs deploy/ccx-cocoindex-code-plus-indexer -f   # watch indexing
helm uninstall ccx -n ccx
```

Releases that need anything beyond that command have an entry in
[upgrade.md](upgrade.md); check it before every upgrade.

`/code/v0/semantic_search` returns **503** ("index not built yet") until the indexer has populated
the table, and **401** without a valid API token — both expected. The indexer runs
**continuously**: each repository refreshes on its own every
`indexer.repoRefreshIntervalSeconds`, and `Every repo finished its first
refresh` in its log says the whole index is current. Search answers as soon
as the `503` clears (or `ccx search` returns hits). `helm upgrade` briefly restarts the
**singleton** indexer (`Recreate` — indexing pauses for the restart while the
query server keeps serving), so pin `<X.Y.Z>` deliberately.

### Logs and severity

Both workloads write routine lines (INFO — the audit stream included) to
**standard output**, and warnings, errors, and tracebacks to **standard
error**. A log store that derives severity from the stream — Cloud Logging,
and most Kubernetes log agents — therefore files the two apart, so a
`severity>=ERROR` query selects the lines worth an operator's attention and
nothing else:

```bash
gcloud logging read 'resource.labels.namespace_name="ccx" AND severity>=ERROR' --freshness=1d
```

That is the query behind the alert-worthy lines this guide names (the mapping
tripwire, the mapping PAT expiry warning, `component build failed`) and the
one to run against a correlation id the Insights error panel hands you
([insights.md](insights.md)). The audit stream is INFO, so a SIEM ingesting it
reads standard output; the parsing rule is in
[security.md](security.md#where-the-stream-is).

Two WARNINGs are worth watching for. The indexer's `No file has finished
processing for …` is logged when a pass has made no progress for 10 minutes.
It names the oldest files in progress and each one's stage:

- `preparing` — stuck in parsing or extraction. The same file stalls again
  after a restart: exclude it with `excluded_patterns` and report it.
- `mounting` — waiting on embeddings or database writes. It usually clears
  once the embedding provider or the database recovers.

`No module has finished resolving for … in the symbol step of …` names a ref
whose symbol resolution has not advanced for 10 minutes. With `0 of …
modules resolved` it has not started, usually because another repository's
resolve is still running. Otherwise the resolve is cancelled at
`indexer.symbolIndex.resolveTimeoutSeconds` once the modules it is resolving
finish ([Symbol index](#symbol-index)); report the repository either way.

Search keeps serving the last completed index meanwhile.

**Upgrading from v0.1.44 or earlier**, where everything but the access log went
to standard error and collectors stamped the lot `ERROR`: see
[upgrade.md](upgrade.md#v0145).

### Metrics export (OpenTelemetry)

The indexer's engine records what every pipeline component did and how long
it took: files walked, chunks embedded or reused, rows written to each
table, why a component was rebuilt, where the time went, whether the
in-flight limit is the bottleneck, what failed, and when the last pass
reached ready. It pushes those measurements over OpenTelemetry (OTLP,
HTTP/protobuf) to the metrics store you already run, and a reference Grafana
dashboard reads them unmodified.

Export is **off until you name an endpoint**. A bare install exports nothing
and opens no connection; with an endpoint set, the indexer is the only
workload that sends, and nothing leaves the deployment except to that
endpoint. The series carry repository names (the `stats_group` label), so
pointing them at a hosted store is a data-sharing decision.

```yaml
metrics:
  otlp:
    # An OpenTelemetry Collector, or a Prometheus with its OTLP receiver on
    # (`--web.enable-otlp-receiver`; the path is /api/v1/otlp).
    endpoint: http://otel-collector.monitoring.svc:4318
    # Optional, for an authenticated endpoint (Grafana Cloud, a gateway): a
    # Secret whose key OTEL_EXPORTER_OTLP_HEADERS holds the request headers.
    headersSecret: ""
    # Milliseconds between exports; unset keeps the engine's 60 s.
    exportIntervalMs: ~
  resourceAttributes:
    deployment.environment: prod
```

```bash
kubectl -n ccx create secret generic otlp-headers \
  --from-literal=OTEL_EXPORTER_OTLP_HEADERS='Authorization=Basic <base64-credentials>'
```

Every series carries `env`, `app` and the resource attributes the chart
sets (`service.name` = `ccx-indexer`, `service.version` = the release,
`k8s.namespace.name`). Component-level series add `stats_group` (one per
indexed repository, titled `repo <owner>/<name> (<repo-key>)`) and
`processor`, the pipeline step. Prometheus renders the names with
underscores and a `_total` suffix on counters. The ones to start from:

| Question | Series |
|---|---|
| When did the last pass finish? | `cocoindex_run_last_ready_time_seconds`; `cocoindex_runs_total` by `status` |
| How much changed, per repository? | `cocoindex_component_runs_total` by `stats_group`, `processor`, `outcome` — `declare_chunk_embedding` with `outcome="added"` is embeddings paid for, `unchanged` is embeddings reused |
| Why did everything re-run? | `cocoindex_component_memo_decisions_total` by `decision` |
| Where does the time go? | `cocoindex_component_process_duration_seconds` and `cocoindex_component_submit_duration_seconds` histograms |
| What landed in the tables? | `cocoindex_target_reconciles_total` by `container` (the table partition) and `result`; `cocoindex_target_sink_failures_total` |
| Is concurrency the limiter? | `cocoindex_admission_available`, `cocoindex_admission_wait_duration_seconds` |
| What is failing? | `cocoindex_errors_total` by `processor`, `exception_type` |

The full catalog with units and labels is CocoIndex Plus's
[metrics reference](https://cocoindex.io/docs/advanced_topics/metrics_reference/).

**The dashboard.** The chart ships CocoIndex Plus's reference Grafana
dashboard. With a Grafana dashboard sidecar (kube-prometheus-stack's
default), enable the ConfigMap and the dashboard appears on its own:

```yaml
metrics:
  grafanaDashboard:
    enabled: true
    namespace: monitoring        # where the sidecar watches, if not this namespace
    annotations:
      grafana_folder: CocoIndex
```

Without a sidecar, enable the ConfigMap all the same, take the JSON from it
and import it (Dashboards, New, Import), then pick your Prometheus
datasource. With the release `ccx` in namespace `ccx` (substitute yours):

```bash
kubectl -n ccx get configmap ccx-cocoindex-code-plus-grafana-dashboard \
  -o jsonpath='{.data.cocoindex\.json}' > cocoindex.json
```

The dashboard has one section per repository (the stats-group row repeats),
a freshness row, a targets row and a concurrency row. The indexer is one
long-running run in which each repository refreshes on its own clock, so the
freshness row's run-level series (*Time since last ready*, updates by
status, time to ready) record its first readiness (every repository's first
refresh) and then hold; read a repository's freshness from its section's
`process_git_ref` runs. A one-shot `--once` run flushes its final counters at
exit and its series then go stale after Prometheus's staleness window.

### Alerting

**A Ready pod does not prove a working deployment.** The indexer can fail
part of a pass and keep running, and a release can crash-loop on state an
earlier release wrote. Wire these four signals into the monitoring you
already run:

| Signal | Alert when | What it catches |
|---|---|---|
| The query server answers | `GET <publicUrl>/health` fails over TLS, checked from outside the cluster | an outage, an expired certificate, a broken ingress |
| The workloads stay up | a container restarts, or a Deployment stays below its desired available replicas for 15 minutes | crash loops, OOM kills, pods that never become Ready |
| The indexer applies what it reads | any indexer line contains `component build failed` | a refresh that fails part of the index while the pod stays Ready; its failing branches and tags stay unconfirmed for the answer cache |
| The query server reports no errors | a query-server line logged at `ERROR` or `CRITICAL` | failures behind requests, such as the IdP's signing keys becoming unreachable |
| The day's agentic-query budget holds (with a [daily budget](#daily-budget) set) | a query-server line contains `agentic query daily budget: 80% passed`, and another alert on `agentic query daily budget: 100% passed` | a day of questions about to be refused, then refused until the next UTC midnight |
| Every repository keeps refreshing (with [metrics export](#metrics-export-opentelemetry) on) | `sum by (stats_group) (increase(cocoindex_component_runs_total{processor="process_git_ref"}[30m])) == 0` for a repository's stats group | refreshes that run but never finish — a stuck resolve, a provider outage the retries hide |

- **Match the level word, not the severity.** Warnings share standard error
  with errors ([Logs and severity](#logs-and-severity)), so a collector that
  stamps the stream marks both `ERROR`. Lines read `<ts> <LEVEL> <logger>:
  <message>`; match `ERROR` or `CRITICAL` in the level position.

With kube-state-metrics and the release in namespace `ccx` (substitute
yours), the workload signals are:

```promql
# a container restarted (crash, OOM kill, failed liveness probe)
increase(kube_pod_container_status_restarts_total{namespace="ccx"}[15m]) > 0
# a Deployment short of available replicas — alert when this holds for 15 min
kube_deployment_spec_replicas{namespace="ccx"} - kube_deployment_status_replicas_available{namespace="ccx"} > 0
```

On GKE with Cloud Monitoring, build the restart signal on the system metric
`kubernetes.io/container/restart_count` (`kubernetes_io:container_restart_count`
in PromQL) — managed collection does not export the kube-state restart
counter. The log signals are log-match alert policies; the indexer's, for
example:

```text
resource.type="k8s_container" AND resource.labels.namespace_name="ccx"
AND resource.labels.container_name="indexer" AND textPayload:"component build failed"
```

### Interrupted passes and cleanup

The indexer deletes a ref's superseded content only when a pass over that ref
completes, which is when both its walk and its symbol step have finished. A
pass killed before then (OOM-killed, or restarted by a rollout or
`helm upgrade`) keeps what it finished and deletes nothing, and so does a
ref's pass whose symbol step fails, at the
[resolve bound](#symbol-index) for instance. The next pass that completes
does all of the cleanup at once.

On a large repository the symbol step is the longest part of a pass. A
restart during it leaves the pass incomplete even though the walk finished.

What a killed pass leaves:

- **The work it finished.** Embeddings, file bodies and the other content it
  stored for the new commit stay in the index, so the next pass doesn't redo
  them.
- **The previous answers.** Search, grep and file reads keep answering from
  the commit the last completed pass indexed. So do `ccx defs` / `ccx refs`,
  unless the kill came after the ref's symbol step finished: they then answer
  from the new commit, and their stderr coverage note names both commits. A
  ref whose first pass has not completed is not searchable yet.
- **A whole symbol graph, old or new.** A ref's symbol changes are written in
  one step, at the end of its symbol step. A pass killed before that step
  leaves the previous symbol graph, and a pass killed after it leaves the new
  one.
- **The previous content.** Content of the old commit that the new commit no
  longer contains is not deleted. While a repository keeps moving and its
  passes keep getting killed, its storage grows with every pass.

What the first completed pass does:

- **It cleans up after every killed pass.** It deletes whatever the last
  completed pass and the killed passes since then stored that the current
  commit no longer contains: embeddings, file bodies, grep terms, directory
  listings and extracted symbols.
- **Deleting is work.** The pass reports it as `deleted` counts in its
  progress lines (`kubectl logs`). A backlog of days can keep a pass busy for
  an hour or more.

**A large deletion right after a settings change** is usually this cleanup,
not the setting. Check whether the passes before it completed:

- an OOM kill restarts the container, and
  `kubectl -n ccx describe pod -l app.kubernetes.io/component=indexer` shows
  its last state as `OOMKilled`;
- a rollout or `helm upgrade` replaces the pod, which cuts short whatever pass
  was running;
- each completed repository refresh logs `Repo refresh finished: …;
  attested N ref(s)`, so restarts with no such line for a repository between
  them mean none of its refreshes completed.

The settings that do delete content are listed in
[What a settings change redoes](#what-a-settings-change-redoes).

**A symbol step that fails with `the stored symbol rows of <file> are in
doubt`** follows a symbol write that was cut short or failed, when a later
commit puts that file back to its earlier content. The indexer can no longer
tell which version of the file's symbol rows is stored, and it has nothing
to rewrite them from:

- when nothing the file's symbols depend on has moved either, the indexer
  first keeps the file's symbols from the cut-short write, and fails once
  the [daily check](#symbol-index) resolves the file again;
- the ref's pass fails with a `component build failed` ERROR that names the
  file, on every pass, until the file's symbols change again;
- to clear it, set `indexer.symbolIndex.maxFilesPerGitRef` below that
  repository's file count for one pass, then restore it. The ref's symbol
  rows are deleted and rebuilt; nothing is re-extracted or re-embedded.
  Other refs above the lowered cap are rebuilt the same way.

Report it if you see it: it takes an interruption and a revert in a narrow
order.

### Rotating the API token

`secrets.apiTokens.tokens` is a single string (not
a YAML list) that can hold multiple tokens, whitespace/comma/newline-separated. To rotate without downtime: add the new
token, `helm upgrade`, migrate clients, then drop the old token and upgrade again.
On the file lane there is no such string — rotate an **`auth.apiKeys` record** by
editing its `secretHash` (or adding a second record and retiring the first) and
`helm upgrade`; see [Access](#access-authentication--authorization).

### Rotating `existingSecret`-managed secrets

Both workloads read credentials
**at startup only**, and updating a Kubernetes Secret in place changes no pod
checksum — so a rotation via your secret manager takes effect only after an
explicit restart:

```bash
kubectl -n ccx rollout restart deploy -l app.kubernetes.io/name=cocoindex-code-plus
```

Until you restart, pods keep the old value silently — a rotated-but-not-restarted
credential is the first thing to check when a rotation "didn't work". (The
image-pull secret is the exception: it's read at pull time, so it applies on the
next image pull with no restart.)

### Resetting the index

A reset is exceptional, not routine: the engine evolves
the index in place across releases — schema changes reconcile automatically, and
removed repos drop their own partitions. Reach for a reset only when release
notes for your upgrade path call for one, or after changing a permanent identity
(a code host's `instance` key). It **destroys all index state**: the next start
re-indexes every repo from scratch, including re-computing embeddings, so expect
a bootstrap-scale run and the matching embedding-API spend, and plan a window —
queries fail or return 503 until the rebuild restores the tables.

```bash
# 1. Stop the indexer (singleton; leave the query server up):
kubectl -n ccx scale deploy/ccx-cocoindex-code-plus-indexer --replicas=0

# 2. Drop both schemas with a role that owns them (adjust the names if you
#    overrode CCX_TARGET_DB_SCHEMA / CCX_INTERNAL_DB_SCHEMA):
#      DROP SCHEMA IF EXISTS ccx CASCADE;
#      DROP SCHEMA IF EXISTS ccx_internal CASCADE;

# 3. Restart; the first pass recreates everything:
kubectl -n ccx scale deploy/ccx-cocoindex-code-plus-indexer --replicas=1
```

To verify the rebuild is clean, run one catch-up pass and check its exit code —
`ccx-indexer --once` exits non-zero if any component failed during the pass (and
the pod logs carry `component build failed` lines worth alerting on in any
deployment; a pass with failures also withholds its index-completeness stamps,
so the agentic cache never trusts a partially-applied index).
