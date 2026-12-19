---
id: lesson:cap-the-backoff
---
# Cap the backoff

## What happened

Without a cap, a webhook that failed for a day waited more than a week for its next try, long after the receiver was fixed.

## What to do

Give every exponential backoff a cap. In the Gropafi queue it is 6 hours; see [[doc:webhook-retries]].
