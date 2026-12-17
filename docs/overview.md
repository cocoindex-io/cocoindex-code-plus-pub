# CocoIndex Code Plus: overview

This page explains what CocoIndex Code Plus is, how its parts fit together,
and the concepts the other guides assume. Its sections link to the guides
that hold the details; settings, flags and procedures are in those guides,
not here.

**Contents**

- [What it is](#what-it-is)
- [Who uses it, and how](#who-uses-it-and-how)
- [What you can ask](#what-you-can-ask)
- [Architecture](#architecture)
- [Concepts](#concepts)
- [What stays in your network, and what leaves it](#what-stays-in-your-network-and-what-leaves-it)
- [What you need to run it](#what-you-need-to-run-it)
- [Where to go next](#where-to-go-next)

## What it is

CocoIndex Code Plus is a code search and navigation service that an
organization hosts for itself. You tell it which repositories to index on
your code hosts (github.com, GitHub Enterprise Server, gitlab.com, a
self-managed GitLab). It builds an index of them, keeps that index current
as they change, and answers questions about the code.

It answers what a text search in one checkout cannot:

- **Across repositories.** A question can span repositories nobody has
  cloned, at the branches and tags you chose to index.
- **By meaning.** A semantic search finds the code that does something, not
  only the code that contains a word.
- **By structure.** Symbol lookups read a symbol graph, which tells a
  resolved use of a symbol from a mention of the same name, and a structural
  grep matches the syntax tree.

Engineers and coding agents ask through the `ccx` command-line client or
through an MCP (Model Context Protocol) endpoint.

## Who uses it, and how

| Who | Uses | Guide |
|---|---|---|
| An engineer at a terminal | the `ccx` CLI | [cli.md](cli.md) |
| A coding agent (Claude Code, Codex, Cursor and others) | the MCP endpoint, or `ccx` driven by the agent skill or the Claude Code plugin | [cli.md → For agents & automation](cli.md#for-agents--automation) |
| A CI job or a script | `ccx`, or the REST API, with an API key | [cli.md → Configure](cli.md#configure) |
| The platform team that runs it | the Helm chart and its values | [deploy.md](deploy.md) |

One platform team deploys the service once. Each developer then installs
`ccx` and gives it the server's address and a credential; `ccx` reads the
rest of its settings from the server.

## What you can ask

| Question | Command | Answered from |
|---|---|---|
| Which repositories are indexed, and at which refs? | `ccx repos`, `ccx git-refs` | the index |
| Is my checkout indexed, and how far is the index from it? | `ccx indexed` | the index and your clone |
| Where is the code that does this? | `ccx search` | embeddings of the indexed code |
| Where does this syntax pattern, text or regex occur? | `ccx grep` | the indexed files: their syntax trees, or their text |
| Where is this symbol defined, and what uses it? | `ccx defs`, `ccx refs` | the symbol graph, for the languages it covers |
| What is in this file, or in this definition? | `ccx show`, `ccx read-file`, `ccx find-files` | the indexed files; `ccx show` reads your working tree by default |
| How does this work? (a written answer with citations) | `ccx ask` | an investigation the server runs with a completion model; optional |

The MCP tools give an agent the same indexed search and navigation without a
CLI. Two things need `ccx` on your machine: comparing your checkout with
the index, and outlining a file as it is on your disk.

Details: [cli.md → Use](cli.md#use) for the commands,
[cli.md → MCP integration](cli.md#mcp-integration) for the tools.

## Architecture

```mermaid
flowchart LR
    hosts["Your code hosts<br/>GitHub, GitLab"]
    subgraph yours["Your infrastructure"]
        indexer["Indexer<br/>one worker"]
        db[("Postgres + pgvector<br/>the index")]
        server["Query server<br/>REST API + MCP"]
    end
    clients["Engineers, CI, coding agents<br/>ccx CLI, MCP clients"]
    embed["Embedding provider<br/>your account"]
    llm["Completion model<br/>your account, optional"]
    hosts -->|source code| indexer
    indexer -->|index| db
    db -->|index| server
    clients -->|questions| server
    server -->|answers| clients
    indexer -.->|code text to embed| embed
    server -.->|query text to embed| embed
    server -.->|questions and code snippets| llm
```

Solid arrows show where source code, questions and answers flow. Dotted
arrows are the calls to model providers, made under your own accounts. The
diagram shows the main flows; the rest are under
[What stays in your network, and what leaves it](#what-stays-in-your-network-and-what-leaves-it).

### The parts

| Part | What it does | Where it runs |
|---|---|---|
| **Indexer** | Reads the repositories you listed, splits their files into chunks, has them embedded, extracts symbols, and writes all of it to the index. A single worker. | your Kubernetes cluster |
| **Postgres with pgvector** | Stores the index: chunk text and vectors, file contents, the symbol graph. | bundled with the chart for a trial; your own Postgres in production |
| **Query server** | Answers requests from the index, and outlines files that clients send. Authenticates the caller and decides which repositories they may see. Stateless, so it scales out. Serves a REST API and the MCP endpoint. | your Kubernetes cluster |
| **`ccx` CLI** | The client. Holds no index and needs no license. | a workstation, CI, an agent's sandbox |
| **Agent skill and Claude Code plugin** | Tell a coding agent when to use `ccx` and how to read its output. | beside the agent |

### How code gets into the index

1. You list repositories, and the branches and tags of each, in an
   [index config repo](#the-index-config-repo).
2. The indexer reads that list, then reads each repository at each listed ref
   through a credential you created on the code host: a GitHub App, or a
   GitLab token. (A deployment can also index a git repository mounted into
   the indexer, which needs no code-host credential.)
3. For each file it indexes, it stores the text and extracts the symbols of
   the languages the symbol graph covers. It sends chunks of source files to
   your embedding provider and stores the vectors. Your file filters and the
   indexing policy leave some files out, and some large files keep their
   text without being embedded.
4. It keeps running. It re-reads the config repo and refreshes each
   repository on an interval, so new commits and newly listed repositories
   reach the index without a redeploy.

### How a question gets answered

1. `ccx` or an MCP client sends the request to the query server with the
   caller's credential.
2. The server authenticates the caller and checks that they may see the
   repositories the request names.
3. The server reads the index. A semantic search first sends the query text
   to the embedding provider, then compares vectors. A grep scans the
   indexed files. A symbol lookup reads the symbol graph.
4. `ccx ask`, where enabled, runs an agent on the server that investigates
   with those same reads on the caller's behalf, within a budget the
   deployment sets. It writes an answer that cites what it read and lists
   what it could not verify.

Details: [deploy.md → What gets deployed](deploy.md#what-gets-deployed),
[deploy.md → File size limits](deploy.md#file-size-limits),
[security.md → Architecture & trust model](security.md#architecture--trust-model).

## Concepts

### The index config repo

What gets indexed is decided in a git repository you own, the index config
repo, usually one per code host. It holds YAML files that list
repositories, with the branches and tags to index for each and optional file
filters. Adding a repository to the index is a commit there, reviewed like
any other change.

By default every authenticated caller can search everything indexed, so that
repository is also where access is decided.

Details: [deploy.md → Index config repo](deploy.md#index-config-repo).

### Repositories and refs

The index holds each repository at one or more git refs: the branches and
tags its config entry selects. For each ref it holds one commit, which
`ccx repos` shows. The symbol graph of a ref is built separately and can
describe another commit for a while; a symbol lookup says so when it does.

- **A query names its repositories.** Run inside a checkout, `ccx` uses that
  checkout's repository. Otherwise you name one or more. There is no search
  over everything at once.
- **The ref has a default.** From a checkout, a query uses your branch when
  it is indexed. Otherwise, and for a repository you name yourself, it uses
  the repository's default branch, or the only ref the repository is indexed
  at. When none of those settles it, the query asks you to choose. You can
  always select another indexed ref.
- **One answer can read several commits.** A question over several
  repositories reads each at its own ref. A ref can also move while a long
  investigation runs; a cited answer then lists every commit it read.

Details: [cli.md → Use](cli.md#use).

### The first pass and freshness

The first pass over a repository reads all of it and embeds its source,
which takes time and embedding spend in proportion to its size. Later passes
embed only what changed. Between passes, an answer can be a few commits behind the code
host.

- The platform team follows a first pass in the indexer's log.
- `ccx repos` shows each repository's indexed refs and their commits.
- `ccx indexed`, run in a checkout, says which commit the index holds and how
  far it is from yours.

Details: [deploy.md → Operate](deploy.md#operate), [cli.md → Use](cli.md#use).

### Your checkout and the index

The index holds the commits the indexer has read. Your checkout can be
ahead of it, behind it, or on a branch it does not hold.

- **Search, grep and symbol lookups answer from the index**, not from your
  checkout.
- **`ccx indexed` tells you the difference**: where the indexed commit sits
  relative to yours, and which of your files differ from it. For those
  files, use your local tools.
- **`ccx show` reads the file on your disk** unless you name a ref or a
  repository. It sends that file to your query server to be outlined; the
  server stores none of it.

Details: [cli.md → Use](cli.md#use),
[cli.md → `ccx show`](cli.md#ccx-show--a-files-outline-or-one-definitions-body).

### Who can sign in, and what they can see

The query server answers two separate questions on every request.

- **Who is calling?** Three kinds of credential exist: one shared API token
  for a trial or a small team, individually issued and revocable API keys,
  and single sign-on (SSO) through your company identity provider. CI jobs
  and headless agents carry a token or a key; people on an SSO deployment run
  `ccx login`.
- **What may they see?** By default, everything indexed. The alternative
  mirrors the code host: each person sees only the repositories they can
  read there, and any other repository looks as if it did not exist. An API
  key is never mirrored: it sees the scope it was issued with, either
  everything indexed or a list of repositories.

Details: [deploy.md → Access](deploy.md#access-authentication--authorization),
[sso.md](sso.md).

### Optional features

Each of these is a decision for the team that runs the deployment.

| Feature | What it adds | What to know first | Details |
|---|---|---|---|
| Agentic query | `ccx ask`: written, cited answers | Off by default. Sends questions and the code snippets the agent reads to a completion model you configure. | [deploy.md → Agentic query](deploy.md#agentic-query) |
| Answer cache | Repeated and paraphrased `ccx ask` questions reuse stored answers | Off by default. Stores questions and answers in your Postgres. | [deploy.md → Answer cache](deploy.md#answer-cache-optional) |
| ccx Insights | Usage, cost and savings reports | Off by default. Stores one row per request in your Postgres, without query text. | [insights.md](insights.md) |
| Mirrored authorization | Per-person repository visibility | Requires SSO. | [deploy.md → Code-host-mirrored authorization](deploy.md#code-host-mirrored-authorization) |
| Metrics export | The indexer's measurements in your metrics store | Off until you name a destination. The measurements include repository names. | [deploy.md → Metrics export](deploy.md#metrics-export-opentelemetry) |

### One version number

The chart, the server images and the `ccx` CLI are released together under
one version number. A platform team upgrades the server; each developer's
`ccx` then says it is older and names the command that upgrades it, and a
`ccx` too old for the server is refused with the same command.

Details: [upgrade.md](upgrade.md), [rollout.md](rollout.md).

## What stays in your network, and what leaves it

CocoIndex operates no service in the path of your data, and the product
sends no telemetry to CocoIndex. The index, the answer cache and the usage
history live in your Postgres.

A deployment does call other systems. This section names the kinds of
destination so that you know what to ask about. For an egress review, use
the security guide's egress list, which says what each call carries.

### Destinations that receive code, questions or repository names

- **Your code hosts.** The indexer reads the repositories from them. Under
  mirrored authorization the query server also asks them about permissions.
- **Your embedding provider**, always. It receives the code being indexed
  and, while searching, the query text; under agentic query that includes
  the search phrases the agent composes. An endpoint you host inside your
  network keeps these calls inside it.
- **Your completion model**, only while agentic query is enabled. It
  receives questions and the code snippets the agent reads.
- **Your metrics store**, only if you enable metrics export. It receives the
  indexer's measurements, which include repository names.

### Destinations that receive none of those

- **The license service**, with the license key and nothing else. An offline
  license key removes this call.
- **Your identity provider**, under SSO. The query server fetches its
  discovery metadata and public signing keys.
- **Infrastructure your setup adds**: the registries your cluster pulls
  images from, and whatever your database connection needs, such as a cloud
  provider's authentication proxy.

A fully air-gapped deployment is supported; the security guide has the
recipe.

Details:
[security.md → Network egress](security.md#network-egress--the-complete-list),
[deploy.md → Agentic query](deploy.md#agentic-query),
[deploy.md → Metrics export](deploy.md#metrics-export-opentelemetry),
[deploy.md → Air-gapped / relocate images](deploy.md#air-gapped--relocate-images).

## What you need to run it

A deployment needs two things that CocoIndex issues, and the rest from your
own infrastructure.

### What CocoIndex issues to you

Your CocoIndex representative provides both when you are onboarded.

| Item | What it is | Where it goes |
|---|---|---|
| **License key** (`COCOINDEX_PLUS_LICENSE_KEY`) | A long string beginning `key/`. The indexer and the query server both need it to run. | The chart's values, or a Kubernetes Secret you create. |
| **Pull token** | The credential that gives access to the private container images. | An image pull secret in your cluster, or the connected host that copies each release's images into your own registry. |

- **Both are secrets.** Keep them out of version control.
- **Neither is what your developers sign in with.** That credential is an
  API token or key you create yourself, or SSO.
- **Everything else is public.** The Helm chart, the `ccx` CLI, the agent
  skill and the plugin install without either.
- **A cluster without internet access** needs an offline license key, which
  is a different key: ask for one.

Details: [deploy.md → Getting access](deploy.md#getting-access),
[deploy.md → License key](deploy.md#license-key),
[deploy.md → Air-gapped / relocate images](deploy.md#air-gapped--relocate-images).

### What you provide

- A Kubernetes cluster, with `kubectl` and `helm`.
- A Postgres with the pgvector extension for production. The chart bundles
  one for a trial.
- An API key for an embedding model, from any provider LiteLLM supports.
- A credential on each code host that can read the repositories you index: a
  GitHub App or a GitLab token.
- A decision on how callers authenticate: a shared token, API keys, or SSO.
- Optionally, an API key for a completion model, for agentic query.

Details: [deploy.md → Prerequisites](deploy.md#prerequisites).

## Where to go next

- **To deploy it**: [deploy.md](deploy.md), starting with its quickstart.
- **To use a deployment your team already runs**: [cli.md](cli.md).
- **To review it for security**: [security.md](security.md).
- **For every guide, by role**: the
  [README](../README.md#start-here).
