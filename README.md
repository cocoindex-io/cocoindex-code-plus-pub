# CocoIndex Code Plus

CocoIndex Code Plus is a self-hosted code search and navigation service. It
indexes the repositories you choose on GitHub and GitLab, keeps the index
current as they change, and answers questions about that code for engineers
and coding agents, through the `ccx` CLI and an MCP (Model Context
Protocol) endpoint.

It runs in your own infrastructure: an indexer and a query server in your
Kubernetes cluster, and the index in your Postgres.

This repository holds the product's guides, its agent skill and its Claude
Code plugin. **New here? Read the [overview](docs/overview.md)**, then follow
the path for your role under [Start here](#start-here).

## What it answers

| You want | Command |
|---|---|
| The code that does something, found by meaning, across repositories | `ccx search` |
| Matches of a syntax pattern, a text or a regex, in repositories you have not cloned | `ccx grep` |
| Where a symbol is defined and what uses it, from a symbol graph | `ccx defs`, `ccx refs` |
| A file's outline, or one definition's body | `ccx show` |
| A written answer with citations to "how does this work?" (optional) | `ccx ask` |

A coding agent asks through MCP tools, or by running `ccx` with the
[agent skill](#agent-skill). The
[overview](docs/overview.md#what-you-can-ask) shows more kinds of question.

## How it fits together

```mermaid
flowchart LR
    hosts["Your code hosts<br/>GitHub, GitLab"]
    subgraph yours["Your infrastructure"]
        indexer["Indexer"]
        db[("Postgres + pgvector<br/>the index")]
        server["Query server<br/>REST API + MCP"]
    end
    clients["Engineers and coding agents<br/>ccx CLI, MCP clients"]
    hosts -->|source code| indexer
    indexer -->|index| db
    db -->|index| server
    server -->|answers| clients
```

- **The indexer** reads the repositories you list in a config repo and writes
  a search index and a symbol graph into Postgres.
- **The query server** answers from that index. It authenticates every
  request for code, and a deployment can limit each person to the
  repositories they can read on the code host.
- **`ccx`** is the client on a workstation, in CI, or in an agent's sandbox.
  It holds no index and needs no license.

The [overview](docs/overview.md#architecture) adds the model providers and
what each part sends where.

## Start here

| You are | Read, in this order |
|---|---|
| New to the product, or deciding whether it fits | [overview](docs/overview.md) |
| A platform engineer deploying it | [overview](docs/overview.md), [deploy](docs/deploy.md), then [rollout](docs/rollout.md) to reach your developers; [upgrade](docs/upgrade.md) before every upgrade |
| An identity-provider admin setting up sign-in | [sso](docs/sso.md) |
| A security reviewer | [security](docs/security.md) |
| An engineer whose team already runs it | [cli](docs/cli.md): Install, Configure, Use |
| An engineer setting up a coding agent | [cli → MCP integration](docs/cli.md#mcp-integration) for native tools, or the [Agent skill](#agent-skill) or [Claude Code plugin](#claude-code-plugin) below to drive `ccx` |

## Getting access

The Helm chart, the `ccx` CLI, the agent skill and the plugin are public.
Running a deployment needs two things that CocoIndex issues to each customer:

- **A license key** (`COCOINDEX_PLUS_LICENSE_KEY`), which the indexer and the
  query server need to run.
- **A pull token**, which gives access to the private container images.

Your CocoIndex representative provides both. Where each one goes:
[overview → What CocoIndex issues to you](docs/overview.md#what-cocoindex-issues-to-you).

## Guides

- **[docs/overview.md](docs/overview.md)**: what the product is, its parts,
  and the concepts every other guide assumes. For everyone.
- **[docs/deploy.md](docs/deploy.md)**: deploy the indexer and the query
  server on Kubernetes with the
  [`cocoindex-code-plus` Helm chart](https://github.com/orgs/cocoindex-io/packages/container/package/charts%2Fcocoindex-code-plus)
  (public; released versions are listed there). For platform teams.
- **[docs/upgrade.md](docs/upgrade.md)**: upgrade a running deployment: the
  normal one-command upgrade, and an entry for every release that needs
  anything more. For platform teams.
- **[docs/rollout.md](docs/rollout.md)**: keep developers' `ccx` CLI, agent
  skill and Claude Code plugin current with your deployment. For platform
  teams.
- **[docs/sso.md](docs/sso.md)**: set up SSO sign-in (OIDC) with Entra ID,
  Okta, Keycloak or another provider; each recipe ends in the Helm values it
  produces. For identity-provider admins and the platform engineer working
  with them.
- **[docs/insights.md](docs/insights.md)**: ccx Insights, the optional usage,
  cost and savings reports. For platform teams and engineering leads.
- **[docs/security.md](docs/security.md)**: the trust model, what is stored,
  the network egress list and air-gap recipe, the hardening checklist, audit
  logs, supply-chain verification and AI data handling. For security teams.
- **[docs/cli.md](docs/cli.md)**: install and use the `ccx` CLI and the MCP
  endpoint. For engineers and the people who set up their coding agents.

## Agent skill

**[skills/ccx-codebase-explorer](skills/ccx-codebase-explorer/SKILL.md)**
teaches a coding agent which `ccx` command to run and how to read its output.
Install it for your user with the [skills CLI](https://skills.sh), which
links it into each agent it detects (Claude Code, Codex, Cursor, Gemini CLI
and others):

```bash
npx skills add cocoindex-io/cocoindex-code-plus-pub -g -y
```

Keep the `-y`: without it the skills CLI asks which agents to install to,
and on a first run Claude Code starts unticked.

The skill needs the `ccx` CLI installed and pointed at your deployment
([docs/cli.md](docs/cli.md)). Updating it, the check it runs on itself, and
the other ways to get an agent to use `ccx` are in
[docs/cli.md → For agents & automation](docs/cli.md#for-agents--automation).

## Claude Code plugin

This repository is also a Claude Code plugin marketplace. The `ccx` plugin
bundles the skill above with hooks that put one line of context in front of
an agent at the moment it would grep an indexed checkout. The hooks act in
subagents too, which a skill alone does not reach.

```text
/plugin marketplace add cocoindex-io/cocoindex-code-plus-pub
/plugin install ccx@ccx
```

It needs the `ccx` CLI on `PATH` and a login to your deployment. On Claude
Code, install the plugin *or* the skill above, not both. Updates and what
the hooks send to your server are in
[docs/cli.md → For agents & automation](docs/cli.md#for-agents--automation);
installing it for a whole team is in [docs/rollout.md](docs/rollout.md).

**Installed the skill before 2026-09-05, or the plugin before 2026-10-23?**
Both were renamed since (the skill from `ccx`, the plugin from
`ccx@cocoindex`), and the old copy stays installed until you remove it. The
same section of [docs/cli.md](docs/cli.md#for-agents--automation) has the
steps.

## About

CocoIndex Code Plus is built on [CocoIndex](https://cocoindex.io), the
real-time data transformation framework for AI.

This repository is published from the product repository at each release.
Its `main` carries the guides, the agent skill and the plugin of the latest
release, one commit per release, tagged `vX.Y.Z`. Changes are made in the
product repository, so a pull request here is ported there rather than
merged.
