---
id: decision:0001-a-queue-for-retries
---
# 0001: A queue for webhook retries

Status: accepted

## Context

The Velchetu service retried failed webhooks in memory. A restart lost every pending retry.

## Decision

Retries go to the Gropafi queue, which keeps them on disk. The service reads the queue on start.

## Consequences

A restart loses no retry. The queue is one more thing to watch; see [[doc:release-checklist]].
