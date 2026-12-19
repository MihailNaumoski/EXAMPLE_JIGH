---
id: doc:about-this-example
start_here: true
---
# About this example vault

This vault is made up. The team, the Velchetu service and the Gropafi queue do not exist. It shows one file of each type a vault holds, so `jigh find` has something to find on day one.

## What is where

- `docs/`: how things work, such as [[doc:webhook-retries]].
- `decisions/`: why things are the way they are, such as [[decision:0001-a-queue-for-retries]].
- `skills/`, `rules/`, `agents/` and `workflows/`: what agents use.
- `lessons/`: what went wrong once and how to avoid it.
- `integrations/`: outside tools, such as the Lonotu tracker.
- `golden/`: questions with known answers, for `jigh eval`.
- `scopes/work/` and `scopes/dev/`: notes that only one scope sees.
- `../dev/velchetu/`: a project in scope `dev`, the code of the Velchetu service.

## When you are done

Delete this vault and run `jigh init` in an empty folder for your own.
