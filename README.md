# JIGH: Jev Inside Graph Harness

> **Your agents shouldn't search. They should know.**

JIGH is a graph harness for coding agents. It keeps your docs, rules, decisions and code in one knowledge graph, so an agent asks one question and gets the right passages back, with file and lines. Around that graph sits a small Rust core that owns agent runs and waits for your approval.

**The graph finds. Jev chooses. Your agent builds.**

Pre-alpha. The main repository is private for now, so you cannot install it yet. This repository is a first look.

## How JIGH maps the connections between files

[![A markdown file and a code file on the left, the graph JIGH builds from them on the right: ids become nodes, links and code relations become typed edges](images/how_files_connect.svg)](images/how_files_connect.svg)

JIGH reads what is already in your files.

| In your files | In the graph |
| --- | --- |
| A markdown file | A node. Its ID comes from `id:` in the frontmatter, its type from its folder. |
| A heading | A passage with its own line range. |
| `[[target]]` or a markdown link to a file | A `links_to` edge, found by ID, alias, title or path. |
| A function, type or method | A `symbol` node, imported from a code-graph tool. |
| A call, use, inheritance or implementation | A `calls`, `uses`, `inherits`, `implements` or `defines_method` edge. |

Everything sits in one SQLite file per project scope. That file is never migrated. It is rebuilt from your files.

[The full walk-through](docs/how-files-connect.md) shows each step with real output on the files in [`example/`](example).

## What an agent gets back

One call, on the five example files:

```text
$ jigh find why does the wait have a cap
doc:webhook-retries  vault/docs/webhook-retries.md:9-11  How webhook retries work
  Backoff: Each retry waits twice as long as the one before: 30 seconds, 1 minute, 2 minutes, up to 6 hours. ...
  why: matched why, the, wait, a, cap in body
lesson:cap-the-backoff  vault/lessons/cap-the-backoff.md:6-8  Cap the backoff
  What happened: Without a cap, a webhook that failed for a day waited more than a week for its next try, ...
  why: matched the, wait, a, cap in title, aliases, body
```

Each hit names the node, the file, the exact lines and why it matched. A search works in four steps:

1. Full-text search makes a shortlist. There are no embeddings.
2. The best hits pull in their neighbours, one hop along the edges, both ways.
3. Jev, a reranker, picks from the shortlist. Without it, JIGH ranks locally.
4. The answer is cut at a token budget.

`jigh links` and `jigh path` show the edges themselves:

```text
$ jigh path doc:about-this-example lesson:cap-the-backoff
doc:about-this-example  vault/docs/about-this-example.md:1-22  About this example vault
 -links_to-> doc:webhook-retries  vault/docs/webhook-retries.md:1-15  How webhook retries work
 <-links_to- lesson:cap-the-backoff  vault/lessons/cap-the-backoff.md:1-12  Cap the backoff
```

## How the rest works

[![An agent asks one question; the jigh core routes it to a recipe, pulls candidates from the SQLite graph, Jev reranks them, and an evidence pack with file, line and reason goes back](images/01_graph_harness.svg)](images/01_graph_harness.svg)

The picture shows the design in outline. Its lesson row, the "ask" answer in the inbox and Codex as a connected agent are not built yet.

"Works today" below means the code and its tests are on the main branch, on 7 December 2026.

### Recipes

Works today. A recipe is a tested query with a fixed output shape, written as a markdown file with SQL. It runs in a read-only sandbox with a time limit. Twelve ship with JIGH, such as `impact`, `where`, `decision`, `rules` and `reuse`. `jigh find` sends a question to a recipe when one fits. `jigh eval` scores a set of golden questions, so a change that makes search worse shows up.

### The core and its durable engine

[![A machine restarts during a git push; after the restart the push comes back as interrupted instead of running again](images/04_restart_mid_tool.svg)](images/04_restart_mid_tool.svg)

Works today. One Rust binary is both the CLI and the core.

- **One writer.** The core is the only writer of SQLite. Every other command is a short client that talks to it over a Unix socket.
- **Reads without the core.** When the core is down, read commands read the files directly and say so.
- **An event log.** One append-only table with a hash chain per machine. Orders, approvals and leases are rebuilt by replaying it.
- **Durable tasks.** After a crash a task resumes. A side effect that was cut off comes back as interrupted, with a retry for you to approve, instead of running twice.
- **Holders.** Each agent process runs under its own holder, outside the service, so it survives a restart of the core.

### Work orders, lanes and the inbox

Works today. The runner that starts agents for orders is off by default.

- **Work orders.** `jigh order new` makes an order from the repository in this folder. It plans, builds in its own git worktree, waits for your approval, then finishes.
- **Leases.** One core owns an order at a time. A lease ends after 300 seconds without contact, and another machine can take over. Work done under an old lease is kept on a conflict branch.
- **Lanes.** A lane runs your own command, which adds the credential. JIGH never reads, stores or passes a sign-in token.
- **The inbox.** An approval is a stored row, so it survives a restart. `jigh inbox` lists what waits, and `jigh approve` and `jigh decline` answer, on either machine.

In progress: the review gate, where a second model checks the exact merge result before one merge commit. Its parts are in the code, but the order job does not use them yet. Planned: a stop button, and lessons that an agent proposes after its work.

### The radar

Works today. A worktree keeps files apart, but two agents can still rewrite the same function. The radar keeps one live map of who edits what.

- **One editor per function.** The core parses each code file an agent touches with tree-sitter (Rust, TypeScript, JavaScript, Python and Go). A second agent is blocked and joins a waiting line.
- **No timers.** A lock ends only on a recorded fact: a clean commit, a proven stop, the end of the order or a release by you. A long think keeps its lock.
- **Two machines.** A lock key is the same in every worktree and on both machines.

`jigh radar` shows the locks and waiting lines. `jigh who <target>` shows who holds a file or function.

### The guard

In progress, off in a default setup. The guard reads shell commands before they run. A rules tier parses each command and checks every path. A line the rules cannot prove goes to a judge plugin, as redacted text. If the judge does not answer, the guard asks you or refuses. The rules and their attack tests are in the code. A working judge is not.

The guard is a text check, not a sandbox. Unattended runs belong in a container.

### Two machines

Works today between two connected cores. Each machine runs a full core with its own database and graph files. Each core pulls the other core's events over a private network, checks the hash chain and applies them. Each core signs in with its own token. Your notes travel through git.

In progress: rebuilding a machine from its peer. The code is there, the command is not.

### The adapters

| Harness | How it connects | Status |
| --- | --- | --- |
| Claude Code | A generated plugin: slash commands, a `scout` agent and a session-start hook | Works today |
| Any agent with a shell | The CLI: `jigh describe` prints a manual for agents, and `--json` gives a stable envelope | Works today |
| A harness with no shell | `jigh mcp`, a read-only MCP server | Works today |
| Pi | An extension that asks the core before each tool call | In progress |
| Codex | Arguments, a stream parser and rules | In progress |

Help texts, schemas, the agent manual, the plugin and the MCP tools are all generated from one command registry, so they cannot drift apart.

## Commands

The ones you use most. There are 41 in all.

| Command | What it does |
| --- | --- |
| `jigh find` | Search one scope: best passages first, with file, lines and why |
| `jigh q` | Run a recipe |
| `jigh open` | Read a node, passage by passage |
| `jigh links` | Show a node's neighbours, both ways |
| `jigh path` | Show how two nodes connect |
| `jigh doctor` | List unresolved links and other problems |
| `jigh reindex` | Rebuild the graph from the files |
| `jigh order new` | Make a work order |
| `jigh inbox`, `approve`, `decline` | See and answer what waits for you |
| `jigh radar`, `who` | See who works on which file or function |
| `jigh up`, `down`, `status` | Run the core as a service |

## Roadmap

| Phase | Goal | Status |
| --- | --- | --- |
| 1 | The index: `find` and recipes give an agent the right context in one call | Built, sign-off open |
| 2 | Durable runs, the inbox and two machines | In progress, most parts built |
| 3 | Overnight work under the guard and the review gate, then a public alpha | In progress |
| 4 | Learning: lessons pinned to code | Planned |
| 5 | Sandbox and scale | Planned |

## The name

**J**ev is the reranker. It sits **I**nside the search loop. The **G**raph links your docs, rules and code. The **H**arness is everything around the model: its context, its loop and your approvals.

Say it as "jig". A jig guides a tool so every cut comes out the same.

## In this repository

- [docs/how-files-connect.md](docs/how-files-connect.md): how files become a graph, step by step.
- [`example/`](example): five made-up markdown files from JIGH's example vault.
- [`images/`](images): the diagrams.

The `jigh` CLI itself is not in this repository.

## License

Apache-2.0. See [LICENSE](LICENSE).
