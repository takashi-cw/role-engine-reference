# Pluggable "Role Engine" Architecture Patterns

Created: 2026/11/30

> **About this document**
> This is a collection of generally reusable architecture patterns, extracted
> from the implementation of a production multi-persona chat application.
> It does not contain any real code, file paths, or persona names from that
> product. It is published as a reference write-up of "here's one way to
> structure this kind of problem" — it is not a spec for any specific product.
>
> Implementation details specific to that product live in a separate,
> private document. This document only pulls out the design decisions that
> are reusable across projects, stated in the abstract.

---

## 0. The Problem Setting

Consider a chat application backend that serves multiple switchable
"personas" (roles) from a single service. For each role, the following
can differ — sometimes subtly, sometimes dramatically:

- The model and prompt composition used for generation
- Whether web search is used, and if so, how it is triggered
- How the conversation history is compressed/summarized once it grows long
- Whether the role has auxiliary structured state (an in-progress game
  state, a structured ledger, etc.)

The question this document addresses is how to structure this without
collapsing everything into one giant `if role == "A": ... elif role == "B":
...` branch.

---

## 1. Overall Request Flow

Keep the entry point (API handler) as thin as possible. A typical
processing order:

1. **Resolve the role ID** with a priority order: saved session state →
   explicit request parameter (validated against prior system prompt
   consistency) → inference from the first message in the history. Exactly
   one role is settled on for the thread.
2. **Branch role-independent cross-cutting features first.** Anything that
   should behave identically regardless of which role is active (e.g.
   image generation/editing) should be routed to its own dedicated path
   immediately after role resolution, before ever touching the role
   engine machinery (see [Section 5](#5-keep-role-independent-features-out-of-the-role-dispatch-path)).
3. **Guarantee role engine existence at startup**, not at request time.
   Cross-check the set of "role IDs that should exist per spec" against
   the set of "role engines actually registered," and fail application
   startup on any mismatch. This structurally eliminates the scenario
   where "no engine found for this role" is only discovered when a real
   user request for that role arrives (fail fast). As a result, the
   "engine not found" branch inside request handling becomes effectively
   unreachable defensive code.
4. **Delegate to a coordinator** that exposes two methods — "prepare" and
   "stream" (generate + persist + emit) — and holds no role-specific logic
   of its own.
5. **The coordinator delegates further to a registry.** The coordinator
   itself never interprets role-specific state; it just looks up
   "role ID → concrete engine instance" in a registry and hands the whole
   request off to that engine.
6. **The engine completes generation, validation, and history persistence
   internally**, returning a transport-agnostic payload. The entry point's
   only remaining job is converting that payload into the wire protocol
   (e.g., Server-Sent Events).

```text
Entry point
  ├─ Resolve role ID
  ├─ Role-independent cross-cutting feature (e.g. image generation) → dedicated path (bypasses engines)
  └─ Coordinator.prepare(...)
       └─ Registry.resolve(role_id) → Engine.prepare(...)
     Coordinator.stream(...)
       └─ Registry.resolve(role_id) → Engine.stream(...)
            (generation, validation, and persistence done internally; yields payloads)
     Entry point: payload → wire-protocol conversion only
```

**Design intent:** the entry point, coordinator, and registry are each
kept ignorant of the layer below's internals. The coordinator doesn't know
what's inside an engine; the registry doesn't know what a role *means*;
the entry point doesn't even know whether a given role exists. This keeps
adding/removing a role from rippling into the other layers.

---

## 2. Classifying Role Implementations

Not every role needs to be implemented at the same weight. In practice,
roles fell into the following tiers of complexity:

| Tier | Characteristics | Implementation cost |
|---|---|---|
| **A. Generic engine, as-is** | Essentially zero role-specific code. Multiple roles are served by one generic engine, differing only in configuration (prompt, allowed models, etc.) | Minimal |
| **B. Generic engine + bolted-on hook** | Same generic engine as A, but a specific role gets an extension object hooked in to run extra logic before/after generation — e.g. reading/writing role-specific structured data (an in-progress record or ledger) | Small–medium |
| **C. Dedicated engine (standalone)** | A full dedicated engine class, dedicated compression logic, and a dedicated service bundle, all for a single role | Medium–large |
| **D. Dedicated engine shared across variants via config** | The same dedicated engine class is shared by multiple role variants, with per-variant behavior (compression templates, thresholds, etc.) injected as external configuration data | Medium |
| **E. Dedicated engine, differentiated via a profile object** | Multiple instances of the same engine class, differing only in an injected "profile" object that governs behavior — close to a Strategy pattern, avoiding a copy-pasted engine class | Medium |
| **F. Dedicated engine with features deliberately omitted** | A dedicated engine, but one that intentionally lacks a cross-cutting feature other roles take for granted (e.g. search) — a minimal-footprint role | Small |

**Design intent:** the key is *not* forcing every role into the same
level of abstraction. Forcing a trivial role into a dedicated-engine
pattern just adds maintenance surface for no benefit. Conversely, forcing
a genuinely complex role (one needing strict state consistency, e.g. a
simulation-style persona) into the generic engine risks an
ever-growing branch count inside that generic engine, which then affects
every other role sharing it. Explicitly deciding which tier a new role
belongs to, every time one is added, is what keeps this boundary intact.

---

## 3. Shared Service Layer: Choosing the Injection Granularity

If each engine avoids depending directly on external I/O (model calls,
persistence, search, etc.) and instead receives a small "services"
container holding only the functions/config it needs, individual engines
become easier to test, and swapping out an I/O implementation stays
localized to one place.

The *granularity* of that services container should track the role
classification from Section 2:

| Granularity | Applies to | Benefit |
|---|---|---|
| **One shared instance across multiple roles** | Tier A/B roles (those using a generic engine) | Avoids duplicating common infrastructure. Adding a new generic role requires no change to the services layer |
| **Shared per role-variant group** | Tier D roles (variants of the same dedicated engine) | Infrastructure is shared across variants while only the configuration diff is injected separately |
| **Dedicated per role** | Tier C/E/F roles | Fully insulated from changes to any other role; safe to isolate complex, bespoke logic |

It also helps to have a single, application-wide "runtime" object holding
every I/O function the whole app might need, and have **each services
container select only the fields it actually requires** when engines are
assembled. That keeps knowledge of the full runtime confined to the
assembly step; individual engines only need to know about the I/O
functions they personally call, not the shape of the entire application.

---

## 4. Enumerate Cross-Cutting Branching Policy in One Place

When different roles need different *policies* for how a given feature is
triggered, don't bury that policy inside each engine's code — maintain it
as **a single enumerated table**. Observed trigger styles:

| Trigger style | Description |
|---|---|
| **Automatic (model-driven)** | No user toggle; the generation model itself decides, from context, whether to invoke the feature. Any manual UI toggle is disabled |
| **Manual UI toggle** | The simplest style: the user explicitly flips the feature on/off |
| **Intent detection (heuristic)** | A narrow heuristic (e.g. a regex over recent utterances) decides whether to trigger the feature — often exposed in the UI as "auto-detect / manual / off" |
| **Not available** | The role simply doesn't offer this feature at all |

**Design intent:** writing this table down explicitly means you don't
have to re-derive "how does this role trigger search?" from the code
every time, and it nudges whoever adds a new role to decide, up front,
which of these four styles applies.

It also helps to funnel the *actual* network call for a given feature
through as few shared functions as possible, separating "diversity of
trigger policy" from "diversity of call path." That way, a change to the
underlying API call (e.g. a new parameter) only needs to land in one or
two places to take effect for every role.

---

## 5. Keep Role-Independent Features Out of the Role-Dispatch Path

Anything that should work *identically* no matter which role is active
(e.g. image generation/editing) is best kept out of the role-engine
machinery entirely, and instead handled as a fully independent path
**branched before** the entry point's role dispatch.

Benefits:
- New roles automatically get the feature for free — no risk of
  forgetting to wire it up per role.
- Changes to that feature's logic never touch role-engine code at all.
- It's easy to assume "roles get heavyweight treatment, no-role is a
  trivial passthrough" — but it's entirely possible (and was the actual
  case here) for "no role selected" to itself be treated as just another
  role served by the generic engine, inheriting the same cross-cutting
  features (e.g. automatic search) as the other generic roles. Writing
  down this lack of asymmetry explicitly helps prevent that
  misconception from spreading.

**Handling a common pitfall:** it's common for a "naive direct-call
function for feature X" and the "model-mediated built-in tool call that's
actually used in production" to both linger in the codebase for
historical reasons. If which path is actually live isn't documented
explicitly, someone can mistake the unused path for the canonical one and
build further changes on top of it.

---

## 6. A Multi-Tier Conversation Compression/Summarization Strategy

Rather than forcing one compression strategy on every role, it helps to
offer a small number of tiers and match each role to the one it actually
needs. Observed tiers:

| Strategy | Characteristics | Best suited for |
|---|---|---|
| **Deterministic compression** (no LLM call) | Keeps a finalized state snapshot plus the most recent suffix of turns. Zero cost, fully reproducible | Simulation-style roles requiring strict state consistency, where any drift breaks the experience |
| **Role-specific templated AI summary** | Uses an LLM call, but with a prompt/threshold tuned per role | Moderately complex roles where narrative coherence matters more than exact state fidelity |
| **Generic AI summary** | Uses an LLM call with no per-role customization | Simple conversational roles (Tier A/B from Section 2) |

**Design intent:** weigh compression cost (compute and maintenance) against
how strictly each role needs consistency. Rather than applying the most
expensive strategy everywhere, or the cheapest everywhere, match the
strategy to what each role actually requires — keeping maintenance cost
down for simple roles while still meeting the quality bar for complex
ones.

**Handling a common pitfall:** roles in the "middle" tier (templated AI
summary) are easy to mistake for members of the deterministic-compression
group. In practice, which code path owns the compression logic differs
per role classification, so "which of the three tiers does this role
actually use" needs to be checked per role rather than assumed from a
rough mental model of "there are two tiers."

---

## 7. Message Ordering and Prompt-Cache Consistency

Many generative-AI APIs implement prompt caching by matching how far a new
request's message array agrees with the previous one, from the start. In
other words, **the moment any single position in the message array differs
from the previous call, everything after that position becomes a cache
miss** — regardless of how much of the rest is identical. As conversations
grow longer, whether this cache actually hits becomes a direct driver of
cost and latency, which makes "what goes where" worth treating as its own
design concern.

### 7-1. Principle: Order by Decreasing Update Frequency

A typical, cache-friendly ordering:

1. The fixed role prompt (never changes for as long as the role is active)
2. Reusable conversation history (append-only; previous turns never change
   by even one byte)
3. Persisted, finalized snapshot state (changes only at discrete
   checkpoints, not on every turn)
4. Reference material gathered for this specific turn (e.g. search
   results or other retrieved context; may differ every turn)
5. Continuously changing real-world context (e.g. the current timestamp)
6. The current turn's output instructions / the user's new message

**Principle:** the more frequently a piece of content changes, the further
toward the end of the array it belongs. Violating this — placing a
high-frequency field ahead of the stable conversation history — silently
invalidates the cache for everything after it, even on turns where the
substantive content hasn't changed at all.

### 7-2. A Classic Anti-Pattern: Unconditional Re-Grouping

It's tempting, during a later post-processing pass over the message array,
to add a seemingly harmless normalization step: "gather all messages of a
given role (e.g. system) and move them to the front." If that step is
written **without knowledge that some messages were deliberately placed
near the end for cache-ordering reasons**, it will drag that
high-frequency content back to the front, quietly breaking the ordering
from 7-1.

This is an easy trap to fall into because:
- "Normalize grouping by role" looks like a reasonable, self-contained
  change in isolation.
- Cache invalidation doesn't throw a runtime error — it only shows up as
  degraded cost and latency, which can go unnoticed for a long time.
- When the same normalization step is shared across multiple independent
  features (e.g. inserting search results, inserting timestamp context),
  the assumption of "who placed what at the end, and when" tends to
  become implicit tribal knowledge rather than something written down.

**Mitigation:** tag high-frequency content with an identifiable marker
(a fixed content prefix, or a dedicated metadata field) so that any later
reordering pass can mechanically recognize "this item is not ordinary
fixed content and must be excluded from the regrouping."

### 7-3. When Multiple Sources Append, Standardize on "Append-Only"

When several independent features within a single turn each want to add
something near the end (inserted search results, extension-contributed
auxiliary context, etc.), it helps to have them all share one insertion
helper with a dead-simple contract: **never reorder the existing array,
only append to the end.** Call order then becomes transmission order
directly, and each feature only needs to worry about whether its own
output is deterministic given its own input — ordering responsibility
never leaks outside the helper.

### 7-4. Testing Technique: Build Two Turns with the Real Function and Assert Prefix Equality

"Does the function run without error" is not enough to catch this class
of bug — ordering problems don't raise exceptions. A much more effective
technique is to call the real message-assembly function twice, with
identical fixed inputs but a different volatile input (e.g., only the
simulated timestamp differs), to build the arrays for turn N and turn
N+1, and then **assert that turn N's entire array is an exact prefix of
turn N+1's array**. This test directly encodes the invariant you actually
care about for caching to work, and catches this class of regression far
more reliably than an ordinary input/output test.

### 7-5. Relationship to Compression (Section 6)

The compression strategy from Section 6 and the message ordering
discussed here are independent concerns that interact. Compression
decides *what* survives into the next turn's history; ordering decides
*where* the surviving (or newly added) content sits in the array. If the
compression step itself fails to produce a stable prefix across
consecutive turns — e.g., it rewrites or re-summarizes the already-settled
history on every single turn — the compression step itself becomes a
source of cache invalidation. Compression strategies should therefore also
be designed with prefix stability as an explicit goal: return the exact
same prefix as the previous turn until some deliberate threshold is
crossed, not a prefix that drifts continuously.

---

## 8. Deliberately Keep Purpose-Scoped ID Sets Separate

When multiple "groupings of role IDs" exist in the codebase, define each
one for exactly one purpose, and resist reusing one grouping for a second
unrelated purpose.

In the observed system, "the set of roles that auto-trigger search" and
"the set of roles whose conversation history can be searched across each
other" happened to have substantial membership overlap — yet were defined
as two entirely separate constants. Rationale:

- Changing one set (adding/removing a role) has zero effect on the other
  set's purpose (auto search-trigger behavior vs. cross-history search
  scope).
- Without documenting that similarly-named constants exist for different
  purposes, it's easy to intend to "fix the search-related set" and
  accidentally modify the wrong, unrelated set instead.

**Design intent:** resist the intuition that "looks similar → should be
merged." Keeping purpose-distinct things separate, even when they look
alike, makes future changes safer. Merging is always possible later;
untangling an accidental coupling after the fact is far more expensive.

---

## 9. Common Pitfalls (Known Sources of Confusion)

Documenting the following kinds of misunderstanding up front, at design
time, reduces the chance of an accidental regression during a later
change:

- **Name-based misattribution**: a role's internal implementation may
  live in a generic engine entirely unrelated to the dedicated engine its
  name suggests. Guessing implementation location from naming alone will
  mislead you.
- **"No role selected" is still a role**: it's tempting to assume an
  unselected-role state is a bare, feature-less passthrough, when in
  practice it may be served as just another member of the generic engine,
  inheriting the same cross-cutting features as other generic roles.
- **Dead legacy implementations linger**: for historical reasons, a
  function or code path that is no longer used in production may still
  exist in the codebase. Don't assume "it exists" implies "it's live" —
  verify against the actual call graph.
- **Miscounting the number of strategy tiers**: assuming fewer tiers than
  actually exist (e.g. "there are two compression strategies" when there
  are three) leads to misreading the behavior of roles in the
  in-between tier.
- **Conflating purpose-scoped constants** (see Section 8).
- **Apparently similar features that are actually fully independent
  paths**: two roles both described as having "search" may trigger it
  through entirely different mechanisms, call entirely different APIs,
  and use entirely different underlying models. The assumption that
  "search must be using the same machinery under the hood" doesn't
  always hold.

---

## 10. Why This Design, and Its Tradeoffs

**Why not one giant branch (`if`/`elif`)?** As the number of roles grows,
a single function's branching logic balloons, and a change intended for
one role risks unintentionally affecting another. Splitting into
coordinator / registry / engine structurally isolates per-role changes
from each other.

**Why validate at startup (fail fast)?** A missing role-engine
registration would otherwise only surface the first time that role is
actually requested at runtime. Cross-checking "the set of role IDs that
should exist" against "the set actually registered" at startup surfaces
the gap immediately after deployment instead.

**Why vary implementation weight per role (Section 2)?** Implementing
every role at the same weight means paying dedicated-engine boilerplate
cost even for trivial roles. Conversely, pushing every role through the
generic engine means the generic engine's branching keeps growing to
satisfy the special requirements of complex roles (e.g. strict state
consistency), and that complexity then leaks into every simple role
sharing the same engine. Matching implementation cost to a role's actual
complexity avoids both extremes.

**Why not a single unified compression strategy (Section 6)?**
LLM-based summarization costs tokens and is non-deterministic — a poor
fit for roles needing strict state fidelity. Deterministic compression,
meanwhile, has a higher implementation cost that's overkill for simple
roles. Choosing per role's actual requirements meets the bar without
over- or under-spending.

**The tradeoff:** this design is clearly over-engineering for a small app
with only one or a few roles. The payoff shows up specifically when
roles vary widely in complexity *and* new roles keep getting added or
changed over time. Each additional layer also raises the up-front
learning cost of figuring out "which layer does this bug live in" — so
this pattern assumes a small team (or solo developer) maintaining it
continuously, and **requires each layer's responsibility to stay simple
enough to describe in one sentence**.

---

## 11. When This Pattern Fits — and When It Doesn't

| Fits well | Doesn't fit well |
|---|---|
| A multi-persona / multi-mode chat app where modes vary widely in complexity | Only one or two roles/modes exist, with little prospect of growth |
| Roles are added/removed/changed on an ongoing basis | Each role is operated as a fully independent product with no need to share infrastructure (in that case, separate services are a better fit than one coordinator) |
| A small-to-medium team (or solo developer) wants to avoid duplicating common infrastructure while still accommodating per-role special requirements | Requirements are nearly identical across roles, making the classification/branching unnecessary overhead |

---

## 12. License

- The **design patterns themselves**, described in this document, as applied
  to or reflected in implementation code, are freely available under the
  **MIT License**. Modification and commercial use are permitted, with no
  attribution requirement.
- However, if you quote, reproduce, or redistribute **the text of this
  document itself** (its structure, explanations, wording), do so under
  **[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)**
  (Attribution-NonCommercial-ShareAlike 4.0 International), with the
  required license notice (link above) included.
  - **Attribution (BY)**: credit this document as the source.
  - **NonCommercial (NC)**: do not use it for commercial purposes.
  - **ShareAlike (SA)**: if you modify and redistribute it, release it under
    the same CC BY-NC-SA 4.0 license.

**Attribution (BY) details**

- Author name: Takashi Shiga (志賀高史)
- Contact: shigatakashi.cw@gmail.com

> In short: adopting these design ideas in your own product is free to do
> (MIT). Copying the text of this document itself onto another page
> requires complying with CC BY-NC-SA 4.0 (attribution, non-commercial use,
> share-alike).

---

## 13. Revision History

| Date | Change |
|---|---|
| 2026/11/30 | Initial version. Newly written for public release by extracting and generalizing only the reusable design patterns from a specific product's architecture |
| 2026/11/30 | Added a License section (design patterns = MIT, quoting the text = CC BY-NC-SA 4.0) |
| 2026/11/30 | Added attribution details (author name / contact) to the License section |
| 2026/11/30 | Added "7. Message Ordering and Prompt-Cache Consistency" (all later sections renumbered by +1) |
