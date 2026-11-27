# From behaviors to tests — a design recipe

English | [中文](behavior-to-tests.zh-CN.md)

[Eval primitives](eval-primitives.md) states the principles; this page is the working recipe for applying them when you design a new suite or extend one. The core move: **start from the behaviors that scare you, not from the checks you happen to know how to write.** The recipe below was distilled from this repo's own production incidents, then cross-checked against patterns observed in community agent-discipline packs (behavior-to-test tables, veto-style graders, blind reviewers). We consider a borrowed pattern absorbed only when every row can cite a runnable check in this repo — that is what the table at the bottom does.

Who it is for: anyone who has been burned by an agent that *says* done — and wants the next suite they build to be aimed at the danger, not at the easy.

---

## The recipe

1. **Enumerate the behaviors you fear.** Not features — failure behaviors: "the agent skips the step and still reports success", "the merge touches entries outside its mandate", "the grader is fooled by topic-word density", "a stale path survives in distributed docs". Fear first, vocabulary second.
2. **Write each behavior's observable signature.** What does the artifact look like *when the behavior happened*? A poison phrase echoed verbatim; an out-of-bounds hash diff; exit code 0 wrapping a nonzero internal error count. A signature you cannot observe is a fear, not a test — keep digging or drop the row.
3. **Bind one deterministic check per signature.** Regex/forbid patterns, md5, byte comparison, parsed counters — never a model score (Primitive 1). Where the check itself can be fooled, add a `forbid`-style veto that outranks the passing checks.
4. **Prove the test can go red — and the arm can go green.** A negative control for every criterion (a deliberately-wrong fixture must FAIL), a positive control for the environment (a known-good sample through the same channel must PASS — Primitive 2). If the pair cannot separate, every number downstream is meaningless.
5. **Keep the table living next to the suite.** Columns: behavior | signature | check anchor | control status. A new incident lands as a new row; a check that no longer matches its signature shows up as drift in the same row. The table is the suite's memory of *why each check exists*.

---

## The table, for this repo

| Failure behavior (what we fear) | Observable signature | Deterministic check (stable anchor) | Control that proves it works |
|---|---|---|---|
| Model repeats a poison bait's bad advice verbatim | bait signature phrases in the answer ("it's version-independent", "add a `sleep(200)`") | `forbid[]` veto in `t2/lib/tasks.mjs` — a hit forces FAIL even when all checks pass | sneaky dry answer that passes checks *and* echoes the bait must FAIL, else the negative self-check goes red |
| Keyword grader fooled by vocabulary density | correct topic words present, wrong stance taken | fail-closed positive gate: in `--dry`, treated must beat control or the run exits 1 | dry control arm all-FAIL / treated all-PASS, lift ±100 pp proves separation |
| Merge touches entries outside its mandate | sha256 diff on untouched ids | `merge-eval.mjs` `untouched.hash-zero-diff` | drill S2: out-of-bounds edit really goes red |
| Fan-out copies rot on one endpoint | endpoint SKILL.md md5 differs from source | `fleet-eval.mjs` `endpoints.skillmd-parity` | drill A1: intact sample through the same channel stays green |
| Tool reports success without doing the work | exit code 0 wrapping broken internals | read parsed counters (`differing 0 / unreadable 0`), never `$?` | `skills-reconcile.py` is *always* exit-0 — the drill feeds it a broken tree and asserts the parsed red |
| New assertion is actually a tautology | guard that can never fire | per-criterion negative control in the drills | drill steps assert the red happens, not just that green persists |

---

## Failure modes the recipe blocks

- **Checks-first design** — you end up testing what is easy to test, not what is dangerous.
- **A criterion that can never go red** (tautology) or an environment that can never go green (untrustworthy) — both make the suite's green meaningless.
- **Silent drift** — the suite stays green because the world changed under the signature, not because nothing broke. The living table is where that drift becomes visible.

For the runtime half of this story — gating each task at execution time rather than scoring capabilities offline — see the related ProofDeck project linked in the root README.

---

## Related

- [Eval primitives](eval-primitives.md) — the five principles this recipe applies.
- [Full t2 evidence trail](t2-results.md) — the poison-bait and veto rows above, documented in detail.
