# Concepts

The vocabulary every other page assumes. Each section says what the thing is,
and — where there is one — the way it is usually got wrong.

**Pages:** [Home](Home) · [Architecture Blueprint](Architecture-Blueprint) · [EHDB Integration](EHDB-Integration) · [Scope and Non-Goals](Scope-and-Non-Goals) · [Getting Started](Getting-Started)

> Source of truth: [`docs/architecture/…blueprint.md`](https://github.com/noetl/signal-mesh/blob/main/docs/architecture/a2a-signal-mesh-blueprint.md)
> for the architecture, [`docs/spec/…signal-mesh.md`](https://github.com/noetl/signal-mesh/blob/main/docs/spec/a2a-react-signal-mesh.md)
> for the model and its grounding. Code: [`src/a2a.rs`](https://github.com/noetl/signal-mesh/blob/main/src/a2a.rs),
> [`src/react.rs`](https://github.com/noetl/signal-mesh/blob/main/src/react.rs), [`src/fold.rs`](https://github.com/noetl/signal-mesh/blob/main/src/fold.rs).

---

## ReAct

**ReAct** (Yao et al., [arXiv:2210.03629](https://arxiv.org/abs/2210.03629),
ICLR 2023) interleaves *reasoning* with *acting* instead of separating them. An
agent alternates between thinking about what it knows and taking an action that
changes what it knows.

In the mesh every agent runs one ReAct turn per invocation, and **each phase is
an appended event**:

```mermaid
flowchart LR
    OBS["observe<br/>fold the log up to W"] --> REA["reason<br/>choose a reduction"]
    REA --> ACT["act<br/>emit the aggregate"]
    OBS -.append mesh.agent.reasoned.-> LOG[("EHDB log")]
    REA -.append mesh.agent.reasoned.-> LOG
    ACT -.append mesh.aggregate.emitted.-> LOG
```

⚠ **The traces are events, not logs.** That is the whole difference between
*replaying* a decision and merely *having logged* it. A log line you can read;
an event you can re-fold and get the same answer from.

The default `Reasoner` is **arithmetic and deterministic**. A model-backed
reasoner is flag-gated, and no test asserts on the model path — a test that
depends on a model is a test that can change its mind.

**HAMMR** (Castrejon et al., [arXiv:2404.05465](https://arxiv.org/abs/2404.05465))
is the shape one tier up: a dispatcher ReAct agent whose *actions are themselves
ReAct agents*. That is what a tier boundary is here.

---

## Tiers

A **tier** is a horizontal layer of agents that all reduce the same kind of
input.

| Tier | Input | Output |
| :-- | :-- | :-- |
| **0** | raw `signal.observed` for one device or signal class | an aggregate + its population |
| **1..N-1** | the aggregates of the tier directly below | an aggregate + the summed population |
| **top** | the aggregates below it | the **verdict**: one number, one boolean, and the threshold |

⚠⚠ **Each tier reduces only the tier directly below it.** An aggregator that
reaches down to raw signals has skipped a tier and broken the weights — and the
number it produces still looks entirely reasonable.

---

## Watermark

A **watermark** is a named sequence bound: *"as of here"*, never *"latest"*.

A tier reads `fold(records, stream, up_to_seq)` — a prefix, not a stream tail.
Re-running a tier at the same watermark yields the same aggregate whatever has
been appended since. That is what makes the cascade reproducible.

⚠⚠ **The watermark advances per tier.** One global watermark for the whole
cascade is the obvious design and it is wrong. Tier 0 emits its aggregates at
sequences *above* the entry watermark, so every tier above reads a prefix that
structurally cannot contain them — and reduces **zero inputs to `0.0`**,
confidently, with no error anywhere. The POC shipped this bug first and the
fixture caught it only because the expected value was computed independently.

Within a tier all agents share one watermark, so siblings cannot see each
other's output and the tier is order-independent.

---

## Population — the weighting trap

**Population** is how many original signals a value ultimately summarises. It
travels upward with every aggregate, alongside the value and the watermark.

> ⚠⚠ A tier must pass the **summed population** it reduced — **not the number of
> children it has.**

Pass the child count and a weighted mean silently becomes a plain mean of means,
one tier up.

**The error is invisible whenever the populations happen to be equal** — which
is exactly what a tidy test fixture makes them. Any test for this must use
deliberately uneven populations, or it will pass against the bug. The POC's
`weighted_mean_respects_population_not_child_count` test exists for precisely
this reason.

---

## Staleness

**Staleness** is the requested watermark minus what was actually folded.

`TierContext::staleness()` reports it; it is never hidden. An agent that cannot
distinguish *"I read everything"* from *"I read what happened to exist"* will
publish a confident aggregate over a partial prefix. Policy — not the fold —
decides whether a given gap is acceptable, via `admits(ctx, ReadConsistency, …)`.

See [EHDB Integration](EHDB-Integration#bounded-reads-and-staleness).

---

## A2A — Agent Card

An **Agent Card** is A2A's capability advertisement: a JSON document declaring
identity, skills, endpoint and auth.

- Served at **`/.well-known/agent-card.json`** — [RFC 8615](https://www.rfc-editor.org/rfc/rfc8615).
  ⚠ It was named `agent.json` before A2A v0.3; a card at the old path is a card
  nobody finds.
- In this mesh it is registered in the **noetl catalog**
  (`POST /api/catalog/register`), and the well-known path is a **projection** of
  that entry — one source of truth, two surfaces.
- Cards carry a **content digest**, so "the card changed" is a comparable fact
  rather than an impression.
- ⚠ A card with no declared security scheme is treated as **not publishable
  outside the cluster**.

---

## A2A — Task

A **Task** is A2A's stateful unit of work between two agents. A tier-N agent
submits one to a tier-(N-1) agent meaning *"produce your value as of watermark
W"*.

A2A defines **eight** states. Four are terminal:

| Terminal | Interrupted — **resumes** |
| :-- | :-- |
| `completed` · `failed` · `canceled` · `rejected` | `input-required` · `auth-required` |

and two more are transient: `submitted`, `working`.

⚠⚠ **`input-required` and `auth-required` are not failures.** Treating them as
terminal is the most common way a dispatcher mis-implements A2A, and it turns a
recoverable pause into a lost branch of the cascade.

Protocol version in use: **A2A 1.0.0**. Version negotiation uses `Major.Minor`;
the patch number is excluded.

⚠ **The Task carries the request; the log carries the answer.** A Task
completing does not transport a value — the sub-agent appended its aggregate,
and the dispatcher does a bounded read to get it. See
[Architecture Blueprint §4](Architecture-Blueprint#4-where-a2a-fits).

---

## Verdict

The top tier's output: **one number and one boolean**, plus the **threshold**
that produced the boolean.

⚠ The threshold is recorded *on the verdict*. That is what lets a replay
distinguish a changed threshold from a changed input — without it, the two are
indistinguishable after the fact.

---

## Glossary

| Term | Meaning |
| :-- | :-- |
| **Tier** | A horizontal layer of agents that all reduce the same kind of input |
| **Watermark** | A named sequence bound. "As of here", never "latest" |
| **Fold** | The pure function from an event prefix to an agent's working context |
| **Population** | How many original signals a value ultimately summarises. Travels upward with every aggregate |
| **Staleness** | Requested watermark minus what was actually folded |
| **Agent Card** | A2A capability advertisement |
| **Task** | A2A stateful unit of work between two agents |
| **Verdict** | The top tier's output: one number, one boolean |
| **Reduction** | How a tier combines its inputs: `Sum`, `WeightedMean`, or `Max` |
