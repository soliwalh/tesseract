# Start here: M3 and MOP in one page (owner, 2026-12-20)
<!-- MOP-SIMPLE-CORE-PREAMBLE-2026-12-20-1 -->
<!-- MOP-ONE-SCOPE-PER-LLM-PASS-2026-12-20-1 -->
<!-- MOP-STUB-LOG-FILL-2026-12-20-1 -->
<!-- MOP-LOCAL-CHROME-LLM-2026-12-20-1 -->
<!-- MOP-EASE-RECORD-2026-12-20-1 -->

Everything else in this file is detail. The work itself is one loop:

1. **Pick one unit:** a file, package, module, project or recipe, at a pinned revision. One LLM
   pass works on one unit and never edits a file outside it.
2. **Pack it:** the unit's bytes and hashes, its parent's public contract, the rules that apply,
   the gates, and earlier evidence for the same input.
3. **Run one pass:** an existing recipe first, the local Chrome model next, a larger model only for
   what is left. A model answer is only a candidate; the gates decide. New code and refactoring: a
   recipe scaffolds stubs that log every call and state WHAT the method does, HOW, WHY, IN, OUT,
   EFFECTS, COST and EXAMPLES; a driver runs them; each body is synthesized from that description
   and its logged examples, one method per pass, and enters the source only through a recipe.
4. **Gate it:** a gate that did not run, for any reason (not configured, skipped, no runner), has
   the result NOT_RUN: never FAIL, never PASS. Other results are PASS or FAIL. Run diff, lint,
   compile, tests, runtime, in that order, never failing fast (Maven `-fae`).
5. **Record it:** if this input and pass were already recorded, reuse that result instead of
   rerunning; otherwise keep the new one. Summarize a log cheapest first: compiler codes first,
   then CAESAR goal classes, regex rules, Luhn ranking, and a model last.
6. **Widen** to the parent unit only when every child passed.

Recipes do two things to the code they read: they atomize it and patternize it. The same hand edit
in more than two units becomes a recipe. A recipe bug is fixed in the recipe, with a JUnit that
fails before the fix and passes after; the fixed recipe then runs on every copy of the bug, and a
second run on its own output changes nothing.
Agents: one session commits; each helper prepares one unit's candidate and never commits. Model
sessions and worker threads come from the measured CPU, RAM, GPU and VRAM, never a fixed number.
Kept easy on purpose: each way M3 was made easy for LLMs is recorded with its reason. Add to it;
never remove without the owner's dated decision. This page stays first and under 40 lines.

Full rules: owner invariants SYNEXIA-MOP-SIMPLE-CORE-1, SYNEXIA-MOP-ONE-SCOPE-PER-LLM-PASS-1,
SYNEXIA-MOP-STUB-LOG-FILL-1 and SYNEXIA-MOP-LOCAL-CHROME-LLM-1, kept with `tools/mop/mop.py` in the
owner's private Synexia workspace. This repository's own rules, licences and history stay in force;
never rebase or force-push the default branch; licensing is the owner's call. Policy record only:
not evidence that any code here has been processed or verified.

## Fix bugs from the log (owner, 2026-12-25)
<!-- MOP-LOG-FIRST-FIX-2026-12-25-1 -->
Bugs are fixed with the same drill-down logging that scaffolds new code. Reproduce the failure
(red) on the pinned revision in a scratch copy. Add test-only debug probes, log lines at the failing
unit's boundaries: entry, exit, each branch, each input and output, each dependency call. Rerun
only the failing case and summarize its log cheapest first. Fix at the first divergence, the first
logged line that breaks the contract: in the owning recipe or unit, entering the source only
through a recipe, with a test that fails before the fix and passes after. Keep the log and its
summary as evidence; remove the debug-only lines before review. A log line never changes behavior.
Unresolved stubs HOLD, never fake success. Full rule: owner invariant SYNEXIA-LDD-1,
sections 11 and 12, kept with the invariants above.


## Interface, abstract behavior, concrete implementation (owner, 2026-12-27)
<!-- MOP-M3-ROLES-AS-NEEDED-20261227 -->
Every software unit must expose a meaningful contract (interface or language-native equivalent),
evaluate/reuse a shared abstract implementation where justified, and supply concrete implementations
as necessary. Inventory existing interfaces, bases, implementations and consumers before scaffolding;
test and log at the contract seam, replace one proven atom through its owning recipe, and verify
all implementations and callers on drill-up. Preserve contracts and existing hierarchy; record an
explicit reason when an abstract base or new interface is unnecessary, illegal or unsafe. Never
force empty inheritance layers, marker interfaces, or extra dispatch on measured hot paths.
Full rule: SYNEXIA-UNIVERSAL-API-ATOM-PATTERN-EVOLUTION-1, contract/abstract/concrete role section.
<!-- BEGIN SYNEXIA-LDD-INVARIANT-1 -->
## Log-Driven Scaffolding Development (LDD)

Use LDD for code, tests and documentation in every project. Respect stricter local contracts, privacy, licensing and release rules.

1. Start from a chat prompt, TODO, issue or FAQ. Record its identity, pinned source, expected result, acceptance checks and unknowns.
2. Inventory the repository, project, module, package, file, class, method, behavioral atoms and imports. Resolve each caller, callee and dependency. Describe what the method does, how and why, inputs, outputs, side effects, exceptions, cost and examples.
3. Scaffold only missing behavior in an isolated candidate. Delegate to a verified reference or fail explicitly. Never replace working code with a stub. Log bounded, redacted entry, return, failure and unresolved work on each step down and up. Preserve ordering, state, lifetimes and public behavior.
4. Use MOP, M3 and CPULLM on CPU. Keep exact evidence and mandatory checks separate from summaries. Give an LLM only the unresolved task and context it needs. Verify its proposal independently.
5. Implement one cohesive atom per pass. Use tested, repeatable recipes for recurring patterns. Verify the diff, lint, compilation, tests and runtime. Record failed, held, uncovered and unrun checks explicitly.
6. Recheck affected callers, tests and documentation. Return from method to class, file, package, module, project and repository, then verify downstream consumers. A blocked dependency or missing required gate keeps the parent open.
7. Deposit authorized source, documentation, tests, redacted logs and receipts. Record the next unresolved TODO. Repeat this review for the LDD tools themselves. Logs establish observed events only.
<!-- END SYNEXIA-LDD-INVARIANT-1 -->

<!-- M3-DCD-LDD-1:2026-12-26 -->
## Donor-first review for this fork

Apply M3-DCD-1, FAQDD and SYNEXIA-LDD-1 to all modules, including bug fixes, documentation, proposals and enhancements. Preserve upstream guidance, attribution and stricter local rules. Record the source, license, behavior and tests of existing implementations. Reuse, compose, bridge or adapt them before writing code for a remaining gap.

Connect each FAQ to a contract, example and regression check. Attach imports to files and track method use separately. Reproduce bugs with bounded test-only debug probes, check the first divergence against a counterexample, and remove probes before delivery. Run deterministic M3/MOP passes and Luhn summaries before bounded CpuLLM review. Keep every mandatory diagnostic. Build each change in dependency order, run independent checks in parallel where appropriate and reconcile results serially. Record unrun checks as NOT_RUN. Keep private evidence in authorized GitHub and Drive locations.
<!-- /M3-DCD-LDD-1:2026-12-26 -->

<!-- MOP-RDE-1 -->
## Recursive design and verification

Identify the actor, domain nouns and verbs, affected services, and trust boundaries where they matter to the work. Record the chosen stack, middleware, and algorithm when those choices affect the contract. Validate applicable contracts with positive and negative cases.

Turn unresolved, contradicted, or withdrawn FAQs into source-linked requirements for the next pass. Recheck affected dependents until no new questions arise. Keep outstanding requirements open.
<!-- /MOP-RDE-1 -->
