# The bridge is a contract

*How "retry with a smaller limit" became a paged read contract with row and byte budgets.*

## The topology

The app runs on Vercel; the data lives in AWS RDS Postgres. Between them sits a Lambda function-URL bridge, secret-authenticated, reached only from the app's server side. The Vercel deployment carries **no database credentials** — it can't reach RDS at all except through the bridge's defined operations. That's the security half of the story, and it's the boring half.

## The failure

The interesting half is what happened to reads. The bridge started as a generic RPC: `operation: "list"`, take a limit, clamp it to 5,000 rows, return one array. Fine at small scale. Then send volume grew, and large dashboard reads started failing with transient 502s and 504s.

The root cause wasn't one thing — that's the point. Payload size, Lambda cold start, RDS query time, response serialization, gzip, and caller timeout all accumulate **in a single request**. A row cap doesn't bound any of that: 5,000 fat rows and 5,000 thin rows are wildly different requests wearing the same limit.

The operational workaround was "retry with a smaller limit." Which works, and is exactly the smell worth stopping for: page size had become **operator judgment** instead of an enforced property of the system.

## The contract

The fix was to make the read path a real contract:

- A `list_page` operation with a **stable order** (`occurred_at DESC, id DESC`) and an opaque cursor (base64url of `{occurredAt, id}`), so pagination survives concurrent inserts.
- A row cap **and a byte budget** per page (default ~6 MB). The page ends when either bound is hit. Payload size is now a promise, not a hope.
- Large reads go through paging helpers (`listMirroredSendsPage`, `readAllMirroredSendsInPages`); the old grab-everything path is no longer how the dashboard sources data.
- Errors return **structured metadata** alongside the legacy error string, so callers can distinguish "page too big" from "bridge down" instead of pattern-matching failures.

## The takeaway

Any time an operator fixes a failing read by "asking for less," a data contract is missing. Caps on record count feel like limits but don't bound what actually kills the request — bytes and time. Put the budget on what accumulates, make the order stable enough to resume, and the judgment call disappears into the protocol.
