# How JIGH maps the connections between files

JIGH (Jev Inside Graph Harness) is a graph harness for coding agents. It gives an agent the right context in one call, so the agent does not have to search the codebase itself.

This page explains one part of it: how JIGH turns files into a graph, and how a search uses that graph. The files in [`example/`](../example) are made up. The command output below is real output from the `jigh` CLI on those files.

![A markdown file and a code file on the left, the graph JIGH builds from them on the right: ids become nodes, links and code relations become typed edges](../images/how_files_connect.svg)

## The short version

1. Every doc, rule, decision, lesson and code symbol becomes a **node** with a stable ID.
2. Links you write in markdown become **edges**. For code, JIGH imports who calls, uses, inherits and implements what.
3. Everything sits in one SQLite graph file per project scope.
4. A search finds the best passages by text first, then follows the edges one hop. Related files come along even when they do not contain the search words.
5. Every answer carries a file and a line range, so the agent can open the exact spot.

![Without JIGH an agent greps and reads file after file; with JIGH one find call returns ranked results with evidence](../images/02_grep_vs_graph.svg)

## Step 1: files become nodes

A file gets its ID from its frontmatter. Aliases let other files point at it by another name. A file without an `id:` gets one derived from its type and file name, and `jigh ids` lists those files.

```markdown
---
id: doc:webhook-retries
aliases: [retry policy]
---
# How webhook retries work
```

There are eleven node types: `project`, `doc`, `decision`, `skill`, `rule`, `agent`, `symbol`, `lesson`, `order`, `integration` and `orchestration`. The type comes from the folder a file sits in, such as `decisions/` or `lessons/`. Any other markdown file is a `doc`.

Markdown is cut into passages at its headings. Every passage keeps its file and its lines.

## Step 2: links become edges

JIGH reads `[[target]]`, `[[target|label]]`, `[[target#heading]]` and plain markdown links to `.md` files. Web links are ignored.

A `[[target]]` resolves in this order:

1. An exact ID, such as `[[doc:webhook-retries]]`.
2. A code symbol, such as `[[sym:shapes.src.lib.square_of]]`.
3. A name: a title, an alias or a file name, such as `[[retry policy]]`. A name that fits several nodes counts as a problem, not as a guess.
4. A path to the file.

`jigh doctor` lists the links that point at nothing.

[`example/docs/webhook-retries.md`](../example/docs/webhook-retries.md) holds one link:

```markdown
See [[lesson:cap-the-backoff]] for why the wait has a cap.
```

The five example files link to each other like this:

```mermaid
graph LR
    about["doc:about-this-example<br/>(entry node)"]
    retries["doc:webhook-retries"]
    lesson["lesson:cap-the-backoff"]
    decision["decision:0001-a-queue-for-retries"]
    checklist["doc:release-checklist"]

    about -- links_to --> retries
    about -- links_to --> decision
    retries -- links_to --> lesson
    lesson -- links_to --> retries
    decision -- links_to --> checklist
```

## Step 3: code comes in as symbols

JIGH does not parse code itself. It calls the CLI of a code-graph tool and imports the result: functions, methods, classes and the like become `symbol` nodes with a file and a line range, and their relations become edges.

| Edge | Meaning |
| --- | --- |
| `links_to` | A link in one file to another node |
| `start_here` | From a project to its entry node |
| `calls` | A function or method calls another |
| `uses` | A symbol uses a type or value |
| `inherits` | A type inherits from another |
| `implements` | A type implements an interface or trait |
| `defines_method` | A type defines a method |
| `touches` | From an open work order to the files its branch changed |

A symbol's ID is `sym:` plus the repository and the qualified name, such as `sym:shapes.src.lib.square_of`.

The lower half of the diagram comes from the small repository `shapes` that JIGH's own tests use. This source:

```rust
impl Shape for Square {
    fn area(&self) -> f64 {
        square_of(self.side)
    }
}
```

gives these edges:

| From | Edge | To |
| --- | --- | --- |
| `Square` | `implements` | `Shape` |
| `Square` | `defines_method` | `Square.area` |
| `Square.area` | `calls` | `square_of` |
| `total_area` | `uses` | `Shape` |

A doc can point at code too. The line `See [[sym:shapes.src.lib.square_of]].` in a doc gives a `links_to` edge from that doc to the function.

So docs and code live in one graph. A decision can link to a doc, the doc can name a function, and the function knows its callers.

The command output on this page comes from the markdown files in `example/`. The code part was not run for this page: it follows the recorded import in JIGH's tests.

## Step 4: looking at the graph

`jigh links <node>` shows a node's neighbours, both ways:

```text
$ jigh links doc:webhook-retries
doc:webhook-retries  vault/docs/webhook-retries.md:1-15  How webhook retries work
Out:
  links_to to lesson:cap-the-backoff  vault/lessons/cap-the-backoff.md:1-12
In:
  links_to from doc:about-this-example  vault/docs/about-this-example.md:1-22
  links_to from lesson:cap-the-backoff  vault/lessons/cap-the-backoff.md:1-12
```

`jigh path <a> <b>` shows how two nodes connect, over at most 6 links:

```text
$ jigh path doc:about-this-example lesson:cap-the-backoff
doc:about-this-example  vault/docs/about-this-example.md:1-22  About this example vault
 -links_to-> doc:webhook-retries  vault/docs/webhook-retries.md:1-15  How webhook retries work
 <-links_to- lesson:cap-the-backoff  vault/lessons/cap-the-backoff.md:1-12  Cap the backoff
```

## Step 5: a search uses the edges

```mermaid
graph TD
    q["Agent asks: why does the wait have a cap"]
    fts["1. Full-text search ranks passages"]
    top["2. Take the best 10 hits"]
    hop["3. Follow their edges one hop, both ways<br/>at most 5 new nodes per hit, at half its score"]
    pack["4. Answer: passages with file, lines and why"]

    q --> fts --> top --> hop --> pack
```

The first results of that question on the example files:

```text
$ jigh find why does the wait have a cap
doc:webhook-retries  vault/docs/webhook-retries.md:9-11  How webhook retries work
  Backoff: Each retry waits twice as long as the one before: 30 seconds, 1 minute, 2 minutes, up to 6 hours. ...
  why: matched why, the, wait, a, cap in body
lesson:cap-the-backoff  vault/lessons/cap-the-backoff.md:6-8  Cap the backoff
  What happened: Without a cap, a webhook that failed for a day waited more than a week for its next try, ...
  why: matched the, wait, a, cap in title, aliases, body
```

Each hit names the node, the file, the exact lines, the passage and why it matched. That is what the agent gets back, in one call.
