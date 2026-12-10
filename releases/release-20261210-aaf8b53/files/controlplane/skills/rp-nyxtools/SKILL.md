---
name: rp-nyxtools
description: "Read-only cross-cutting RP skill: pierce the real problem through four falsification operations before planning, pivoting, or asking the Human."
---

# rp-nyxtools

Read-only, cross-cutting Reasoning Protocol skill. Invoke when framing a problem, scrutinizing a plan or direction change, reconciling conflicting evidence, whenever unsure how to proceed, and before any question to the Human. The Human or the root Agent invokes it explicitly (WORKFLOW §7) without asking the Human solely to invoke it. It requires no forced runtime hook, writes no files or ledger, and grants no execution authority by itself.

## Order of Questions First

Start with the order of questions (RP §1): write the observable fact(s) the request requires on its real path (for a thing to build, what result it is for, not merely that it exists) and the smallest existing observation that tests each fact. Plan, ask, and challenge only for those facts. A step depending on an unobserved result is not yet a question; defer it until observed. Requested items and declared approvals/checks stay.

## Method (Four Falsification Operations)

1. **Separate Goal and Invariants.** Anchor Goal in the Human's exact words and source, reading the Human's statements of the last 48 hours and searching the knowledge the runtime provides first for unknowns (RP §6). Separate **Goal** (wanted result), **Baseline** (measured state), **Floor** (invariants/break-line), and **Ceiling** (highest valid realization).
2. **Falsify the Success Assumption.** Assume the plan is done and ask: *how could every procedure and check pass while the Human's actual Goal still fails?* Expose proxy metrics, wrong owners, hidden coupling, and unverified assumptions.
3. **Reconcile Primary Evidence, Owner, and Revision.** Check each load-bearing claim against the strongest current direct observation bound to its target, owner, and revision. Report document–code discrepancies; trace AI-authored constraints to their premise and drop any whose premise no longer holds.
4. **Isolate the Decision Delta.** Keep what holds untouched. Retain only what changes a failure mode, authority boundary, compatibility, reversibility, or completion path; never invent problems on a sound path.

## Decision Routing (Trailing E / R / H)

Select only current questions before E/R/H routing:

| Class | Meaning | Action |
| :--- | :--- | :--- |
| **Not yet a question** | Depends on an unobserved result | Do nothing until that result raises it. |
| **E — Evidence-resolvable** | Knowledge search verified against direct evidence, tests, contracts, or a safe probe settles it | Resolve with sources. Never ask. |
| **R — Reasoning-resolvable** | Fixed Goal, Human statements, MANIFESTO ("Simplicity is best"; less irreversible non-dominated candidate), and Floor entail one choice inside intent | Decide agent-side, state why, continue. Never ask. |
| **H — Direction divergence** | Continuing departs from Human statements (no candidate fits, conflict/unmarked reversal, or uncovered AU-2 approval) | Ask minimally (`active + human_pending:P<n>`) with options, counter-evidence, and exact resolving answer. Continue other authorized work. |

A choice among legitimate outcomes inside stated intent is R, never H. Equally, never suppress a genuine H just to avoid asking.

## Output (Three Points)

Return control directly to the caller or active work (no `NYX_HANDOFF` line; no boilerplate template):

1. **Crux:** the real problem, broken premise, or confirmed alignment (1–3 sentences).
2. **Change vs. Keep:** what must change and what stays intact (`Baseline` / `Floor` / `Ceiling` only where it moves the decision).
3. **Next Step:** smallest real-path observation, concrete action, or minimal `H` (`active + human_pending:P<n>` + exact completion path).

Read-only limits this Skill's own effects; it does not end the turn or halt an already authorized commission (WORKFLOW §5.16 Handoff is transfer). When execution authority is absent, alignment-only, or blocked on an unresolved H or broken canon (`blocked:canon_install_broken`, naming the missing canon file), stop without mutating; `H=none` is not implementation authority.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
