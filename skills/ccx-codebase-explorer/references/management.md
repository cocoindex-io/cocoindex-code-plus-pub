# ccx — When a command fails: diagnose, then hand back

`ccx` is a thin HTTP client. The user's platform team sets up the query server,
its index, and credentials. When a command fails for a reason other than its
query, use the symptom table to tell the user which setup needs attention.

## What the client needs

- **Which server.** `--server <url>` on the command, else `CCX_SERVER_URL`, else
  the saved default. `ccx config` shows what is in force (local only, never a
  network call). `ccx` never reads `.env` files, so a project `.env` cannot
  re-point it.
- **Which credential.** A cached SSO login (`ccx login`, a browser flow the human
  runs once, `--device` included; refreshed automatically) or `CCX_API_TOKEN` (issued by the platform
  team; what CI and headless agents use — in a human's session an agent usually
  rides their cached login). `ccx status` probes the server with no
  credential, then names the credential the next request would use — it
  describes it, it does not test it; a wrong token is caught by the first real
  query (`HTTP 401`).

**None of this is yours to invent.** If the server URL, a token, or a login is
missing or expired, stop and tell the user which one — the server URL to export,
the token to set in their environment, or `ccx login` to run. Never guess a
value, and never ask for a token to be pasted into the conversation.

## Symptom → what to tell the user

| Symptom | Cause | What to do |
|---|---|---|
| `command not found: ccx` | not installed / not on PATH | ask the user to install it: `uv tool install cocoindex-code-plus` |
| `Query server unreachable at <url>` | wrong server URL or saved default, server down, a dropped `kubectl port-forward` | `ccx config` shows the URL in use; the user confirms it or re-establishes the tunnel |
| `No query server configured` (or a prompt for one) | no `--server`, no `CCX_SERVER_URL`, no saved default | ask the user for the server URL |
| `expired and could not be refreshed` (the login line of `ccx status`, or `Your login for <url> has expired …` from any other command) | the cached SSO login aged out (an overnight gap can do it); the server itself is fine | the user runs `ccx login` again, or `ccx logout` to fall back to `CCX_API_TOKEN` |
| `HTTP 401` | missing or invalid `CCX_API_TOKEN` | the user sets a valid token |
| `ccx login` prints `No browser can open here …` and waits at `Paste the address here`, or ends with `Login timed out … waiting for the browser redirect` | the login needs the user's browser, and on a host without one the address it lands on pasted into that same `ccx login` run; a run that timed out kept nothing, so its link is dead | tell the user to run `ccx login` in their own terminal on this host, then retry your command; don't run it again this session |
| `ccx <version> is older than the server (<version>) … Upgrade it now, then carry on: <command>` (after a command's output, or from `ccx skill-check`; the command itself succeeded) | the deployment moved to a new release; the CLI and the server release in lockstep | run `<command>` as printed, then carry on; the results you already have are valid |
| `Request refused (HTTP 426): This ccx (<version>) is older than the oldest the server accepts … <command>` (or that sentence from `ccx skill-check`) | the server no longer speaks to this CLI; every `ccx` command fails until it is upgraded | run `<command>` as printed, then your next `ccx` command — the one that was refused, if any |
| `ccx skill-check` prints `The ccx skill you are using is from <date>; this CLI ships with <date>. Update it now …` | this copy of the skill predates the CLI | run the update for the copy you loaded — `claude plugin update ccx@ccx` when you loaded it as `ccx:ccx-codebase-explorer`, else `npx -y skills update ccx-codebase-explorer -g` — then carry on with the copy you already read; after the plugin update, ask the user to run `/reload-plugins` |
| an upgrade or update command above fails, your sandbox blocks it (no network, no write outside the workspace), or the same line comes back after it ran | the fix needs the user's own shell, or another `ccx` install comes first on `PATH` | tell the user once to run the printed command (when the line came back, to check `which -a ccx` for an older copy first on `PATH`), don't run it again this session, and carry on — after a `426`, with your own tools |
| `No such command '<command>'` for a command the skill names | this `ccx` predates this copy of the skill (the skill updates on its own; the CLI follows the deployment) | do that step with your own tools (for `ccx show`: read the file) and carry on; tell the user once that their `ccx` lacks the command; never upgrade it yourself |
| `HTTP 503` `index tables … do not exist yet` (or `symbol tables …`, from `defs`/`refs`) | the server-side indexer hasn't populated this deployment yet | server state the CLI can't fix — tell the user. A different ref does not help; an unknown ref is a separate error that lists the indexed refs |
| `HTTP 503` `authorization check failed (<reason>): …` (names a repository) | the server cannot verify that repository's access setup on the deployment; not transient | server state the CLI can't fix — tell the user, quoting the message; do not retry. Other repositories still answer: pass `--repo` |
| `HTTP 503` `[pgvector_unavailable] …` (any command) | the deployment's database cannot read the index's embeddings: its pgvector is missing, too old, or older than the index | server state the CLI can't fix — tell the user, quoting the message (it names the fix for their platform team); do not retry this session; carry on with your own tools |
| a connection error from a sandbox that blocks outbound network | `ccx` must reach the server (and the IdP, on a cached login) | ask the user to allow network for the sandbox |
| `agent_query_unavailable` (from `ccx ask`) | the deployment hasn't enabled agentic query (off by default: answering sends code to a model provider) — or, from `ccx ask --parent`, its answer cache is off or unreachable (the message names the cache) | answer with `search`/`grep`/`defs`/`refs`; tell the user their platform team decides; don't retry this session (on `--parent`: ask the question afresh, or retry shortly when the message says so) |
| `scope_changed` (from `ccx ask`) | the ref the question was bound to is no longer indexed — deleted, or dropped from the index; a ref that merely moved never produces this | run `ccx git-refs <repo>` and ask again against a listed ref |
| `agent_query_busy`, or `HTTP 503` `Request deadline exceeded` (from `ccx ask`) | the server is at its concurrent agentic-query cap, or the investigation outran the server's deadline | fall back to the other commands for this question; at most one later retry, never a loop |
| `agent_query_over_budget` (from `ccx ask`) | the deployment's daily budget for `ask` is spent; the message names the UTC time it reopens, and `retry in <n>s` is the wait until then, usually hours | answer with `search`/`grep`/`defs`/`refs`, which are unaffected; don't run `ccx ask` in any form before that time (`--parent`, another `--effort`, the same question again); tell the user once that `ask` is closed until then and that their platform team sets the budget |

The **indexer is server-side**: no CLI command builds or refreshes an index.
"Stale" or "missing ref" is resolved on the server; `ccx git-refs` shows which
refs are indexed and at which commit.

## MCP

The same query server exposes an MCP endpoint at `<CCX_SERVER_URL>/mcp` with
tools at parity with the CLI: `code_search`, `code_grep`, `text_grep`, `find_definitions`,
`find_references`, `show_code` (= `ccx show` over the indexed source: a file's
outline, or the object at a `find_definitions` row's `path`, `start_line` and
`start_col`), `read_file`, `find_files`, `list_git_refs`, `list_repos`, and
`ask_codebase` (= `ccx ask`; always advertised, failing with
`agent_query_unavailable` unless the deployment enables it). There is no
checkout auto-detection: every tool names its repo, and an omitted `git_ref`
means the repo's default branch (bare branch/tag names work). If your session
already has these tools, use them directly — same index, same results.
Registering the endpoint is the human's step:
<https://github.com/cocoindex-io/cocoindex-code-plus-pub/blob/main/docs/cli.md#mcp-integration>.
