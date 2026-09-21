# EHDB Integration

How the mesh sits on the event log: the event kinds it adds, the fold it reads
through, the bounded-read contract, and the library pin.

**Pages:** [Home](Home) · [Architecture Blueprint](Architecture-Blueprint) · [Concepts](Concepts) · [Scope and Non-Goals](Scope-and-Non-Goals) · [Getting Started](Getting-Started)

> Source of truth: [`docs/spec/a2a-react-signal-mesh.md`](https://github.com/noetl/signal-mesh/blob/main/docs/spec/a2a-react-signal-mesh.md)
> §5 (event kinds), §6 (bounded reads), §9 (flags).
> Code: [`src/event.rs`](https://github.com/noetl/signal-mesh/blob/main/src/event.rs), [`src/fold.rs`](https://github.com/noetl/signal-mesh/blob/main/src/fold.rs).

⚠ **The POC mirrors the event/fold contract; it does not call the EHDB engine.**
It consumes the `ReadConsistency` *type* from `ehdb-core` and reproduces the
fold's shape over an in-memory log. Read that sentence again before treating
anything here as an integration test. See [Scope and Non-Goals](Scope-and-Non-Goals).

---

## The library pin

```toml
ehdb-core = { git = "https://github.com/noetl/ehdb", tag = "v0.3.0" }
```

The NoETL crates are not published to crates.io, so a **git dependency at a
tag** is the pin.

⚠ It is a tag and **not a branch** on purpose: a branch dependency makes every
build a different build. A change to `ehdb_core::plan::ReadConsistency` now
breaks this repository at a deliberate tag bump, rather than silently — which is
exactly what used to happen while the crate lived inside the ehdb workspace.

---

## Event kinds — additive, six of them

Six new kinds alongside the platform's existing `slm.*`, same envelope rules:

| Kind | Carries |
| :-- | :-- |
| `mesh.signal.observed` | `device_id`, `signal_class`, `value`, `device_seq` |
| `mesh.agent.reasoned` | `agent_id`, `tier`, `phase`, `thought`, `observed_seqs` |
| `mesh.aggregate.emitted` | `agent_id`, `tier`, `value`, **`input_count`**, **`up_to_seq`** |
| `mesh.verdict.synthesised` | `value`, `decision`, `threshold`, `up_to_seq` |
| `mesh.task.transitioned` | `task_id`, from/to agent, A2A state |
| `mesh.agent.card_published` | `agent_id`, `tier`, `card_digest` |

### ⚠⚠ Forward compatibility is a hard requirement, not a nicety

No `deny_unknown_fields`, and an **`Unknown` fallback arm** — copied from the
SLM context model deliberately.

A tier mesh is upgraded **tier by tier**, so a lower tier *will* emit event
kinds an upper tier does not recognise yet. Unknown kinds must fold as
"unknown" and **still advance the watermark**. A fold that refuses them turns a
rolling upgrade into an outage.

The POC pins this with a test — `an_unknown_event_kind_folds_instead_of_failing`.

---

## The fold

```rust
pub fn fold(records: &[Record], stream: &str, up_to_seq: u64)
    -> Result<TierContext, FoldError>
```

A **pure function** from an event prefix to an agent's working context. No
clock, no I/O, no hash-ordered output — each of those would let the same input
produce a different context.

```mermaid
flowchart LR
    REC["records[..]<br/>append-only, sequenced"] --> F{{"fold(records, stream, up_to_seq)"}}
    F -->|Ok| CTX["TierContext<br/>inputs, population, staleness()"]
    F -->|Err| ERR["FoldError<br/>refuses, never guesses"]
    CTX --> RED{{"reduce(ctx, Reduction)"}}
    RED --> AGG["aggregate<br/>value + population + up_to_seq"]
```

⚠ **It refuses rather than guesses.** `FoldError` is returned for input the fold
cannot honestly interpret — unsorted records, a foreign stream, a malformed
payload. A fold that silently skips a record it does not like produces a
confident number over a smaller denominator, which is the failure this whole
design is built to avoid.

### Reductions

`Sum` · `WeightedMean` · `Max` — and `population(ctx)`, which is the **summed**
population of the inputs, never the input count. See
[Concepts § Population](Concepts#population--the-weighting-trap).

---

## Bounded reads and staleness

A tier never asks for "latest". It names a watermark, and the fold reports how
far behind that watermark it actually got:

```rust
TierContext::staleness()   // requested up_to_seq  minus  what was folded
```

Policy — not the fold — decides whether a gap is acceptable:

```rust
pub fn admits(ctx: &TierContext, consistency: ReadConsistency, seq_per_milli: u64)
    -> Result<(), FreshnessRefusal>
```

`ReadConsistency` comes from `ehdb_core::plan` — **the platform's existing
vocabulary, reused rather than re-invented**:

| Value | Means |
| :-- | :-- |
| `Strong` | no staleness admitted |
| `Bounded` | staleness up to the configured budget |
| `Exact` | this exact watermark or refuse |

⚠ **There is deliberately no mesh-private staleness knob.** The platform knobs
are `NOETL_EHDB_READ_CONSISTENCY` and `NOETL_EHDB_MAX_STALENESS_MS`; a second
name for one concept is a second thing to keep true. The POC consumes the
`ReadConsistency` *type* and does not read either env var itself.

---

## Arming

| Flag | Default | Effect |
| :-- | :-- | :-- |
| `NOETL_SIGNAL_MESH` | *(unset)* = **off** | master arm |
| `NOETL_SIGNAL_MESH_REASONER` | *(unset)* = deterministic | `ollama` selects a model-backed reasoner |
| `NOETL_SIGNAL_MESH_MAX_TIER` | `3` | caps cascade depth |

⚠ **Only the exact string `"true"` arms a flag** — the house convention, shared
with `seal_max_age`, writer fencing and the mirror repair sweep. `mesh_armed()`
is a pure function over `Option<&str>` so that convention is testable rather
than assumed. The full matrix, with revert paths, is
[spec §9](https://github.com/noetl/signal-mesh/blob/main/docs/spec/a2a-react-signal-mesh.md).

---

## What the mesh never touches

| | |
| :-- | :-- |
| **Postgres** | authoritative, and never written by the mesh. The mesh appends to the event log only |
| **User documents** | the D6 vector tier carries **platform context only** |
| **Generated code** | proposals are validated and counted; **nothing generated is executed** |
