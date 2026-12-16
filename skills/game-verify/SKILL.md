---
name: game-verify
description: >
  Use when verifying game design specifications or their implementation with
  concrete cases: scenario calculations, resource and turn settlement,
  cross-system walkthroughs, boundary tests, rule exploits players could abuse,
  and reproducible counterexamples (驗證遊戲規則、情境試算、資源與回合結算、
  跨系統推演、邊界測試、規則漏洞、反例).
  Not for writing or approving specifications, implementing fixes, or judging
  balance and play feel that need playtesting.
---

# GameVerify

Check game rules with concrete cases, before implementation against the specification and afterward against the running game.

First confirm what is being checked: the internal consistency of the specification, whether the implementation matches the specification, or a design assumption. Report these three kinds of conclusion separately. By default, report results only; modify specifications or keep test files only when the user asks.

## Establish the Basis

1. Locate the authoritative sources by the target project's conventions. Read the target sections, the rules they directly depend on, and related pending decisions. Record each source, its status, and the conditions under which it applies. Distinguish confirmed rules, drafts, and assumptions made for the calculation.
2. List the initial state, the actions players can take, settlement order, precision, when rounding happens, and the state carried into the next turn. When a value is missing, use a test value and label it as one. When a gap in the rules affects the conclusion, calculate each branch or mark the result as undeterminable.
3. Before running anything, write down the expected values or the relations that must hold, derived independently. Note whether each comes from an explicit rule, an inference, or a design intent awaiting confirmation. Never use the function under test to produce its own expected answer. Check the premises an inference needs; for example, integer allocation may be unable to keep satisfaction rates exactly equal.

## Choose Scenarios

Pick cases by impact and applicability. Run the normal flow first as a baseline, then challenge the assumptions most likely to break.

- Test zero values, the smallest unit, caps, both sides of each threshold, ties, and competition among multiple demands. Exclude inputs the specification forbids, or label them separately as invalid-input tests.
- Check invariants, such as total spending never exceeding what is available, or a reward being granted only once. Keep the quantities and state at each stage, so the first step that violates a condition can be located.
- Start each controlled comparison from the same snapshot and change only one action. Try splitting, merging, reordering, cancel-and-rebuild, switching priority, and turn boundaries. Check whether cost, eligibility, and total demand change along with it.
- In cross-system tests, follow the causal chain through normal, disrupted, and recovery phases. Distinguish effects that apply in the same turn from those that apply next turn. Check pausing, resuming, and duplicate settlement.
- In long simulations, record the first anomalous turn, the accumulated difference, and the recovery condition. For random systems, fix the seed to reproduce an individual case; when estimating probabilities, use multiple seeds and report the sample size.

When integer allocation is involved, or a report needs an example, read [Allocation Comparison Cases](references/allocation.md).

## Run and Cross-Check

- For a few cases, list intermediate values a reader can check. Run large combinations or long simulations as programs, following the target project's temp-directory conventions. Check the simulator against hand-calculated samples first, and implement fixed-point precision and rounding as specified.
- When an implementation exists, run its corresponding tests first, and cross-check with independent calculations. Keep hand calculations, specification simulations, and actual game runs distinct. Record scope, exclusions, number of cases, seeds, and reproduction steps. List tests that were not run as to be tested.
- After finding a counterexample, remove irrelevant entities and reduce values and action counts step by step, rerunning to confirm each time. When the tie-breaking rule is undefined, prefer counterexamples that do not depend on it. Call a case minimal only after checking smaller cases.
- When the task asks for an independent review, have another reviewer derive the result from the original specification first, then compare the differences. When no independent review was actually done, say so.

## Report

List high-impact issues first, then summarize what was covered. Mark each case with one label: pass (通過), fail (未通過), undeterminable (無法判定), design concern (設計疑慮), or to be tested (待測試).

- Mark a case as fail only when it violates a confirmed condition.
- Mark a contradiction in a draft as provisional.
- Leave experience and balance concerns for playtesting.

For each issue, give the source section, initial conditions, actions, expected result, actual result, first divergence, cause, impact, and fix options. Name the cases to rerun after the fix. When no counterexample is found, state the test boundaries and the risks not yet covered.
