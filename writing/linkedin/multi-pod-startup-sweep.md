# How a Pod Restart Made a Successful Run Look Failed

*Originally published on [LinkedIn](https://www.linkedin.com/posts/lautaro-lasorsa_once-i-was-working-on-an-ai-platform-with-share-7539197222073229312-UqX9/).*

Once I was working on an AI platform with multi-minute workflows—and users started seeing something impossible: the UI showed that their run failed, right next to the successful result of that exact same run.

It took a while to catch because it never happened locally. Locally we ran 1 instance.

In production, multiple replicas shared the same database. On startup, each instance ran a "crash recovery" sweep that marked every `IN_PROGRESS` row in the DB as `ERRORED`, assuming the previous process had died.

So whenever Pod A restarted or deployed, it silently nuked live runs owned by healthy Pod B. Minutes later, Pod B finished normally and updated the status to `COMPLETE`—without clearing `error = 1`.

I reproduced it locally by switching our dev stack from 1 container to **3 replicas** (including one that intentionally restarted mid-run).

The first instinct for a fix was adding Redis leases, a `worker_id` column, or a heartbeat table. We didn't need any of that:

1. **Age gate (grace TTL):** Never sweep runs newer than a 30-minute cutoff.
2. **Implicit heartbeat:** We already persisted streaming progress events (for SSE replay on reconnect) in a table in the same database while a run was alive. Checking `NOT EXISTS` on recent progress rows in that table gave us a zero-overhead liveness signal with no new infrastructure.
3. **Make illegal states impossible:** Added a DB `CHECK` constraint forbidding `error = 1` unless `status = 'ERRORED'`, and made 3 replicas the local dev default.

Single-instance local dev hides an entire class of production bugs.

## Diagram

![How a Pod Restart Made a Successful Run Look Failed](./assets/multi-pod-boot-sweep.png)
