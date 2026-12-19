---
id: doc:webhook-retries
aliases: [retry policy]
---
# How webhook retries work

The Velchetu service sends a webhook for every finished job. When the receiver does not answer with a 2xx status within 10 seconds, the webhook goes to the Gropafi queue for a retry.

## Backoff

Each retry waits twice as long as the one before: 30 seconds, 1 minute, 2 minutes, up to 6 hours. After 12 tries the webhook is dead and lands on the dead letter list. See [[lesson:cap-the-backoff]] for why the wait has a cap.

## Replaying a dead webhook

Run `replay --id <webhook>` from the admin shell. A replay starts the backoff from the beginning.
