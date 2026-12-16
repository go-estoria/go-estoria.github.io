---
title: Projections
type: docs
prev: docs/components/aggregate-cache/
next: docs/projection-lifecycle/
weight: 800
---

A **projection** is a read model built by processing a stream of events. Projections create views of your data optimized for querying and reporting.

Estoria's projection toolkit lives in the `projection` package and its subpackages:

- `projection` — versioned projection identity and the one-shot `Fold`
- `projection/checkpointstore` — persistence for a projection's progress
- `projection/processor` — the continuous runtime: replay from a checkpoint, then tail

## Folding a Stream

For an on-demand view, obtain a stream iterator from your event store and fold it. The handler is called for each event in the stream and updates the view's state from the event data:

```go
import (
    "context"
    "encoding/json"

    "github.com/go-estoria/estoria/eventstore"
    "github.com/go-estoria/estoria/projection"
)

// get a stream iterator
iter, _ := eventStore.ReadStream(ctx, streamID, eventstore.ReadStreamOptions{})

// create the fold
fold, _ := projection.NewFold(iter)

// simple projection state
var balance int

// run the projection
_, err := fold.Project(ctx, projection.EventHandlerFunc(func(_ context.Context, event *eventstore.Event) error {
    if event.ID.Type != "balancechanged" {
        return nil
    }

    var e BalanceChangedEvent
    if err := json.Unmarshal(event.Data, &e); err != nil {
        return err
    }

    balance += e.Amount
    return nil
}))
```

Projections operate directly on event streams, not aggregates: the handler receives raw `*eventstore.Event`s and must determine event types and deserialize payloads itself. `Project` reads until the end of the stream and returns how many events were projected.

## Projecting All Streams

A fold over a single stream sees one aggregate's history. To build read models spanning every stream, use `ReadAll`, available from event stores that implement `eventstore.GlobalReader`:

```go
globalReader, ok := eventStore.(eventstore.GlobalReader)
if !ok {
    // this event store does not support global reads
}

iter, _ := globalReader.ReadAll(ctx, eventstore.ReadAllOptions{})

fold, _ := projection.NewFold(iter)
```

Events arrive in ascending global order, each carrying a `GlobalPosition`. A read resumed with `ReadAllOptions{AfterPosition: position}` continues with the first unprocessed event — the position is exclusive.

## Continuous Projections

A read model that serves queries needs to stay current, not be rebuilt per request. `projection/processor` runs a projection continuously: it replays history from the projection's checkpoint, drains to the head of the global event sequence, then tails it by polling.

A continuous projection is identified by a `projection.ID` — a name plus a 1-based version, rendered canonically as `account_balances_v1`. The ID keys the projection's checkpoint, and its string form is designed to serve as the storage suffix for versioned tables, indexes, or collections, so a new version of a read model can be built alongside the one still serving reads. The [projection lifecycle](../projection-lifecycle) makes that rebuild a first-class operation: built blue/green, promoted with a recorded cutover, and rolled back or retired the same way.

Progress persists through the `checkpointstore.Store` interface — `Load`, `Save`, and `Delete` of a global position per projection ID. The `checkpointstore/memory` store suits tests and single-process tools; for durable deployments, [estoria-contrib ships checkpoint stores](../integrations#checkpoint-stores) for PostgreSQL, SQLite, and MongoDB, or implement the interface over the database your read model lives in. The `checkpointstore/storetest` suite verifies an implementation against the contract.

```go
import (
    "github.com/go-estoria/estoria/projection"
    checkpointmemory "github.com/go-estoria/estoria/projection/checkpointstore/memory"
    "github.com/go-estoria/estoria/projection/processor"
)

id := projection.ID{Name: "account_balances", Version: 1}

handler := projection.EventHandlerFunc(func(_ context.Context, event *eventstore.Event) error {
    if event.ID.Type != "balancechanged" {
        return nil
    }

    var e BalanceChangedEvent
    if err := json.Unmarshal(event.Data, &e); err != nil {
        return err
    }

    // The position guard makes redelivery harmless: an event at or below
    // the row's high-water mark has already been applied.
    _, err := db.Exec(
        `UPDATE account_balances_v1
            SET balance = balance + $1, last_position = $2
          WHERE account_id = $3 AND last_position < $2`,
        e.Amount, *event.GlobalPosition, event.StreamID.UUID.String(),
    )
    return err
})

proc, err := processor.New(globalReader, checkpointmemory.NewCheckpointStore(), id, handler)
if err != nil {
    // ...
}

// Run blocks: replay from the checkpoint, drain to the head, then tail by
// polling. Cancel the context to stop; a new Processor resumes from the
// checkpoint.
err = proc.Run(ctx)
```

`CaughtUp` exposes a channel that closes when the replay first reaches the head of the event sequence — after the head position has been durably checkpointed. While tailing, the processor re-saves its unchanged position every idle poll cycle, so checkpoint recency doubles as a liveness signal: a checkpoint much older than the poll interval means the processor is not running.

Polling cadence, read batch sizes, and checkpoint frequency are configurable via `WithPollInterval`, `WithBatchSize`, and `WithCheckpointEvery`.

## Delivery Guarantees

Delivery is **at least once**: the handler runs before the checkpoint is saved, so a crash between the two redelivers the event on restart. When the read model and the checkpoint share a database, [transactional checkpoints](#transactional-checkpoints) close that gap by committing both together. Two consequences for handler design, with or without them:

- **Handlers must be idempotent.** Applying the same event twice must leave the read model unchanged — the position guard in the example above is the standard pattern. Transactional checkpoints narrow when redelivery happens but don't remove the requirement: restarting a torn-down rebuild rewinds the checkpoint and replays events, the same handler may run elsewhere without the option, and anything it does outside the transaction is still at least once.
- **Handlers should not perform external side effects.** Sending an email or calling a webhook from a projection handler repeats the side effect on every redelivery — and every rebuild of a versioned projection replays all of history, so "am I replaying?" is not a meaningful question. Deliver side effects through the [transactional outbox](../cqrs#the-transactional-outbox) instead.

## Transactional Checkpoints

By default the handler's writes and the checkpoint save are separate. A crash between them redelivers events already applied, and a handler that runs several statements can leave an event half-applied: visible to readers in the meantime, and permanently so if the event is then skipped by `WithContinueOnHandlerError`.

`WithTransactionalCheckpoints` commits the two together. The checkpoint store opens a transaction for each checkpoint window — the events between two checkpoint saves, one by default — and passes it to the handler on the context. The handler's writes and the checkpoint then commit together or not at all.

This needs a checkpoint store that implements `checkpointstore.TransactionalStore`, over the same database as the read model. In estoria-contrib that is the [PostgreSQL store](../integrations#checkpoint-stores); `processor.New` returns an error for a store without the capability. With PostgreSQL, the handler retrieves the transaction using the `pgxtx` package:

```go
import (
    pgcheckpointstore "github.com/go-estoria/estoria-contrib/postgres/checkpointstore"
    "github.com/go-estoria/estoria-contrib/postgres/pgxtx"
)

// The pool must be on the database that holds the read model.
checkpoints, err := pgcheckpointstore.New(pool)
if err != nil {
    // ...
}

handler := projection.EventHandlerFunc(func(ctx context.Context, event *eventstore.Event) error {
    tx, ok := pgxtx.FromContext(ctx)
    if !ok {
        return errors.New("account_balances requires transactional checkpoints")
    }

    if event.ID.Type != "balancechanged" {
        return nil
    }

    var e BalanceChangedEvent
    if err := json.Unmarshal(event.Data, &e); err != nil {
        return err
    }

    _, err := tx.Exec(ctx,
        `UPDATE account_balances_v1
            SET balance = balance + $1, last_position = $2
          WHERE account_id = $3 AND last_position < $2`,
        e.Amount, *event.GlobalPosition, event.StreamID.UUID.String(),
    )
    return err
})

proc, err := processor.New(globalReader, checkpoints, id, handler,
    processor.WithTransactionalCheckpoints(),
)
```

A window that fails before it commits is rolled back, and its events are redelivered on restart. A window that committed is not redelivered when the processor resumes from its checkpoint.

### Handler Requirements

The guarantee covers only work done through the transaction, so a handler must:

- **Write through the transaction.** A write on the pool or to another system commits on its own, and survives a rollback.
- **Read through the transaction** whenever the result affects what it writes. Rows written earlier in the same window are invisible to a read on the pool.
- **Leave the transaction to the processor.** Don't commit it, roll it back, keep it after `Handle` returns, or use it from another goroutine.
- **Hold no state in memory that assumes the writes succeeded.** Caches and struct fields don't roll back with the database.

`pgxtx.ExecutorFrom(ctx, pool)` returns the transaction if there is one and the pool otherwise, for handlers that also run without the option. A handler that depends on atomicity should use `FromContext` and return an error when there is no transaction, as above. Combined with `WithContinueOnHandlerError`, though, that error is skipped like any other: a processor missing `WithTransactionalCheckpoints` would checkpoint past every event without applying it.

### Operational Notes

- **Run one processor per projection ID.** The transaction does not stop a second processor on the same ID: both commit, and the later commit can move the checkpoint backward. For rebuilds, the [projection lifecycle](../projection-lifecycle) claims each attempt for one runner; for a live projection, your deployment has to ensure it.
- **Size the connection pool for it.** Each active processor holds a connection for its open window, in addition to the one reading events. During a rebuild the live and new versions both run, so the processors alone can need four. A pool that is too small stalls waiting for connections rather than failing.
- **Keep windows short.** `WithCheckpointEvery(n)` makes one transaction span `n` events, holding its connection and locks throughout. The checkpoint's timestamp is refreshed only when a window commits, so allow for that when using it as a liveness signal.
- **A commit error leaves the outcome unknown.** `Run` stops and returns it. A new processor resumes correctly either way, because it starts from whichever checkpoint was committed.

For a [lifecycle rebuild](../projection-lifecycle#rebuilding), pass the option through the orchestrator with `lifecycle.WithProcessorOptions(processor.WithTransactionalCheckpoints())`.

## Checkpoints Are Not Snapshots

The two are easy to conflate — in some ecosystems "checkpoint" *means* a state snapshot — but in Estoria they are different things:

- A **checkpoint** is a saved *location*: the global position a projection has processed through. Restoring from one means replaying events after it.
- A **snapshot** is saved *state*: an aggregate's materialized form at a stream version, used by the [snapshot store](../components/snapshot-store) to shortcut aggregate loading. Restoring from one means deserializing it.

A projection's state lives in its read model storage; Estoria persists only the checkpoint.

## Error Handling

By default, a handler error stops the projection and is returned. For a `Fold`, that ends the run. For the processor, the failed event remains ahead of the checkpoint, so a restart redelivers it — a poison event blocks the projection rather than being silently skipped.

Both accept `WithContinueOnHandlerError(true)` to log the error and continue instead. The processor then checkpoints past the failed event with the rest of its batch, so it is **not** redelivered on restart.

With [transactional checkpoints](#transactional-checkpoints), the failed event's writes are rolled back before its position is checkpointed, so a skipped event leaves nothing behind. This combination requires a checkpoint interval of 1, the default; `processor.New` rejects a larger one. If the rollback itself fails, the processor stops.
