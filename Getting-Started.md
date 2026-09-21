# Getting Started

**Pages:** [Home](Home) · [Architecture Blueprint](Architecture-Blueprint) · [Concepts](Concepts) · [EHDB Integration](EHDB-Integration) · [Scope and Non-Goals](Scope-and-Non-Goals)

---

## Run the demo

```bash
git clone https://github.com/noetl/signal-mesh
cd signal-mesh
cargo run --bin signal-mesh-demo
```

The only dependency that is not on crates.io is `ehdb-core`, pulled from a git
tag; cargo fetches it for you.

**It is deterministic** — same output every run. No clock, no network, no model.
That is a design property, not a convenience: a demo whose number moves on its
own cannot be used as a regression check.

---

## What you should see

1. **Agent Cards published** — four agents across three tiers, each with a
   content digest, and the RFC 8615 well-known path.
2. **Collector appends** six device signals, in two signal classes.
3. **The cascade** at a named watermark, tier by tier.
4. **The ReAct trace** — `observe` / `reason` / `act` for every agent, each one
   an event in the log.
5. **The verdict** — ONE number and ONE boolean.
6. **A replay check** — re-folding the same prefix reproduces the same context.

The tail of a healthy run:

```text
== TOP-TIER VERDICT ==
  numeric value : 52.5000
  boolean       : true   (threshold 50.0)
  events appended by the cascade: 29
  total log records: 39

== Replay check ==
  re-folded 6 signal(s) through seq 10 (staleness 0)
  complete at watermark: true
```

⚠ If your number is not `52.5000`, something changed — that is the point of
pinning it.

---

## Run the tests

```bash
cargo test
```

14 tests, deterministic, no network. Two of them are worth knowing about:

| Test | Guards |
| :-- | :-- |
| `weighted_mean_respects_population_not_child_count` | the weighting trap — it uses **deliberately uneven** populations, because equal ones make the bug invisible ([Concepts](Concepts#population--the-weighting-trap)) |
| `an_unknown_event_kind_folds_instead_of_failing` | rolling upgrades — a fold that refuses an unknown kind turns a tier-by-tier upgrade into an outage ([EHDB Integration](EHDB-Integration#-forward-compatibility-is-a-hard-requirement-not-a-nicety)) |

Plus [`tests/target_hygiene.rs`](https://github.com/noetl/signal-mesh/blob/main/tests/target_hygiene.rs): every declared
build target must resolve to a **git-tracked** file. It exists because
`.gitignore`'s `**/[Bb]in/*` once swallowed `src/bin/demo.rs` — the crate built
on the machine that wrote it, `git add` skipped the file without a word,
`git status` never listed it, and CI was the first thing in the world that could
notice. Every local signal was green.

---

## Reading order

1. [Architecture Blueprint](Architecture-Blueprint) — the topology and the cascade.
2. [Concepts](Concepts) — the vocabulary, and the two traps.
3. [EHDB Integration](EHDB-Integration) — events, folds, bounded reads.
4. [Scope and Non-Goals](Scope-and-Non-Goals) — **what none of this proves yet.**

Then the repository documents, which are the source of truth for all of the
above:

- [`docs/architecture/a2a-signal-mesh-blueprint.md`](https://github.com/noetl/signal-mesh/blob/main/docs/architecture/a2a-signal-mesh-blueprint.md)
- [`docs/spec/a2a-react-signal-mesh.md`](https://github.com/noetl/signal-mesh/blob/main/docs/spec/a2a-react-signal-mesh.md)

---

## Layout

```text
src/event.rs   six mesh event kinds, with an Unknown fallback arm
src/a2a.rs     Agent Card, the eight Task states, content digest
src/fold.rs    fold(), TierContext::staleness(), Reduction, admits()
src/react.rs   Phase, Turn, the Reasoner trait, DeterministicReasoner
src/mesh.rs    EventLog, Agent, Mesh::cascade  <- the per-tier watermark
src/bin/demo.rs
tests/
```

The per-tier watermark in [`src/mesh.rs`](https://github.com/noetl/signal-mesh/blob/main/src/mesh.rs) is the line the POC
got wrong first; see [Concepts § Watermark](Concepts#watermark).
