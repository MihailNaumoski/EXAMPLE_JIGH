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

## What else is in it

| Part | What it does | Status |
| --- | --- | --- |
| **Recipes** | Twelve tested queries, such as `impact`, `where` and `decision`, with a fixed output shape. | Works today |
| **Durable engine** | Owns each agent run. After a crash a run resumes, and a tool call that was cut off comes back as interrupted instead of running twice. | Works today |
| **Work orders and inbox** | An order plans, builds in its own git worktree, then waits in the inbox for your approval. | Works today, runner off by default |
| **Radar** | One editor per function. A second agent waits in line instead of rewriting the same code. | Works today |
| **Two machines** | Each machine runs a full core. They exchange their event logs over a private network. | Works today |
| **Adapters** | A Claude Code plugin and a read-only MCP server. Pi and Codex are being built. | Partly |
| **Guard** | Reads shell commands before they run and sends unclear ones to a judge. | In progress, off by default |
| **Review gate** | A second model checks the result before one merge commit. | In progress |

"Works today" means the code and its tests are on the main branch, on 7 December 2026.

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
