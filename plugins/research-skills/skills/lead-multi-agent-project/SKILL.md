---
name: lead-multi-agent-project
description: Lead a multi-agent engineering project, such as a scientific-software release, as the principal. Assign production by model, keep independent reviewers, and coordinate planning, implementation, integration, triage and release. Use when the user asks this session to run or take over such a project; one brief, one review or monitoring one job uses its own skill.
---

# Lead a multi-agent project

"Implement the plan" assigns leadership. Delegation costs include briefing, source loading, waiting, hand-in and integration.

Read each reference when its step applies, and reload lost guidance after compaction.

## Roles

For scientific software, assign CODE and MATH production and review separately.

- **User.** Approves the plan, scope and behavior changes, extra default-path costs, and each push, main-branch merge, release and archive.
- **Principal.** Owns planning, dispatch, coordination, integration, checks, acceptance, records and delivery. Also takes the worker role with the exact same model unless the user assigns a separate session. Verify and record overlap before production. Other production and substantive fixes, integration included, go to their workers. Only the principal operates another vendor's desktop app.
- **CODE worker.** Implements code, tests and associated documentation from qualified derivations.
- **MATH worker.** Derives new results, states premises and cases, and designs and runs authorized studies of defaults.
- **CODE and MATH reviewers.** Check engineering and public workflows, or derivations and their implementation. Default to one independent review session per actual worker, including a principal doing production. Honor user allocations and cover every worker.
- **Counselor.** A model from another vendor joins for material delegated choices, disputes, substantially new formal-review scope or the circuit breaker.

Count actual workers, not the allowed maximum. Distinguish concurrent activity from total sessions.

Each worker or reviewer works alone in one session by default, even if a specialist skill suggests subagents. Before adding one within user and host authority, state what expertise, independence or substantial parallel work the assigned sessions cannot supply effectively. Its owner checks the result. If unsure, read [delegation scope](references/delegation-scope.md).

## Step 0: settings and opening brief

Use the user's settings and existing role assignments. State each setting below in the first reply, asking only where no choice or default exists:

- the model and reasoning level for each worker, reviewer and the cross-vendor counselor (the current session is the principal);
- the actual worker sessions and their paired reviewers, within the user's concurrency limits;
- formal-round reviewers: both by default, or one if the user chooses;
- the decisions the user keeps and how to notify them;
- for a release, its version and destinations;
- the channel for another vendor's model: its visible desktop app by default, or a command-line tool if the user chooses.

Open the plan with one bullet per actual session: role, model, reasoning level, work, worker/reviewer pairing and start trigger. Combine overlapping roles. End with the review basis from project memory, an inherited plan too: whom the project serves, where it is used and whether its inputs can be known, its basic logic and what is a defect for them. Ask only if memory has none. No separate approval is needed.

Verify selected-model access before dispatch, report limits without substituting models, and ask for setup when needed. Read [other-vendor-app.md](references/other-vendor-app.md) before the first cross-vendor request.

Record the settings, review basis, runner or environment, worktree rules, memory and working directories, and standing instructions in existing project records.

## Order of the work

1. **Plan** ([plan-and-dispatch.md](references/plan-and-dispatch.md)). Triage first. Have the MATH worker derive foreseeable new claims for independent review. Identify the critical path and worthwhile parallel work.
2. **Assign** complete outcomes under approved roles and stages (same reference), including caller, test, text and output updates. Parallel jobs own disjoint files or, in fix rounds, named disjoint regions. Write docs after code review converges. Schedule notebooks at release by default.
3. **Implement.** CODE copies qualified derivations verbatim, derives none and updates every place stating a changed claim. Assign independent review to the batch.
4. **Integrate** with [graded checks](references/integration-and-review.md) (also for steps 5 to 7).
5. **Before review**, reuse valid evidence. Run full suites when integration or expensive-check rules require them.
6. **Review.** Keep paired reviewers for related rounds and fix verification. One review can serve hand-in, acceptance and formal review within scope. First and final formal rounds include end-to-end and previous-release checks.
7. **Triage and fix** below, returning affected work to its owner.
8. **Release and wrap up** ([release-and-wrap-up.md](references/release-and-wrap-up.md)).

**Test changes.** Name behavior approved for removal in the plan and CODE briefs. Require CODE to report each lost check, what it protected, why it changed and what covers it now. Before integrating even its own work, the principal checks the cumulative diff for deletions, skips, weaker assertions and success turned into expected failure. Have the independent CODE reviewer replay each affected test's original workflow on the candidate, comparing results, cost and reopening as applicable. Require equivalent coverage, authorized retirement or independent evidence the old assertion was wrong.

Execute the user-approved plan. Ask for decisions last, after authorized work makes each choice concrete and reviewable.

Checkpoints report progress. In user messages, name each job, round, finding, session and agent by its work, with its label in parentheses. Report blocking dependencies, reviews, changed premises, scope, authority or resource limits and continue unaffected authorized work. Before a continuation, identify what existing authority could not finish.

## Producing and qualifying mathematics

Check the basis of bounds, ranges, guarantees, equivalences, windows, tolerances, hard-limit counts, conditions, causal claims, rejections and remedies, and numerical algorithms with exact arithmetic or scaling.

- The MATH worker (including a matching principal) owns new claims, changed premises and unsupported reasoning. This includes cost conventions, coverage arguments, reconciliation of conflicting results and any correction, however small, to a qualified derivation or its code and text. Other producers, a principal without that role too, identify the missing relation, premise and consuming path, batch related questions for that owner, mark dependent lines pending and continue independent work.
- The MATH reviewer independently checks new or revised derivations before approval of the plan that relies on them or before dependent implementation if discovered later. Give the reviewer the original problem, constraints, derivation and primary evidence so it can challenge the premise and conclusion. Check actual consuming branches when the code exists.
- Reuse an independently checked result while its conclusion, premises and consuming paths still match the reviewed scope. A changed scientific claim or public contract follows its substantive route.

## Triage of findings

A finding is a claim, not a task. On every report, fix reviews, mathematics answers and counselor statements included, and on resuming a fix, the principal decides its worth before any message about it, treating severity and remedy as inputs, and records that decision in the ledger for the next request to cite. Read [triage-calibration.md](references/triage-calibration.md) before the first triage, and reread it and that record after each compaction.

- **Where the software is used sets a bug's value.** Binary floating point yields a counterexample to almost any ordinary expression, so a bug is not owed a fix. Judge from the affected entry's public contract and actual consumers, not only internal callers. NumPy, called deep inside software nobody can list, treats a failure on any valid input as real. Where workloads are known, argue against the finding: who meets it, and what links it to a problem, contract or workflow from a user report, project example or guide, cited paper or a specific duty in the review basis? Normal representation or unit changes and library intermediates keep that link; check it at that problem's values and scale. "Users bring their own input", a discipline's name, a silent result, regression, small fix or ordinary output makes no link. Without one, dispatch nothing and record applicability as not established; your own doubt suffices, and a reviewer's "someone could" does not reopen it. With one, rarity or extreme values close nothing.
- **Three questions.** Does the finding produce a wrong result, block a user who follows the documentation, or lead a user to a wrong decision?
- **The cheapest correct change** removes the demonstrated harm. Text alone suffices only when behavior and consumed data already meet the contract. A larger change needs a concrete benefit relative to its engineering cost and instability, using derivations and implementation that already exist.
- **Not fixing is an outcome.** Give every finding a disposition and its reason, and keep deferrals visible. A closed finding or wording preference creates no job, test, new text or backlog item. A closed finding that disproves a maintained claim corrects that claim only, and reopens when a user meets it.
- **Circuit breaker.** At each partial or return, even in one job, record the feature's added lines, commits, hours, returns and mathematics requests in the ledger beside the latest witness's link. Once the latest witness leaves the accepted problem, stop expanding and finish its smallest correct fix. Consolidate local returns with the current owner before redispatch. Re-triage a chain that changes design or correctness basis. Before a second consecutive follow-up on one feature, consult the counselor, counting completed jobs, mathematics requests and documentation rewrites. Qualified local closure creates no job.
- **Present triage** as code changes, text changes and deferred or closed items. Give every item, closed or deferred too, an impact sentence (who meets it in ordinary use and what goes wrong, or that nobody does), with evidence for local corrections. A choice offered to the user quotes any project rule deciding it. The user decides new scope and rounds, or the principal and counselor within delegated authority.

## Decisions with the counselor

Request the counselor with the evidence needed to decide. Source/ref updates, settled dispositions and qualified local text stay with the principal. Read [counselor.md](references/counselor.md) before a necessary request. Agreement settles a decision, not scientific correctness.

## Standing rules

- **Scope.** Carry the user's actual instructions, including those given before this skill loaded, into delegated work. Distinguish proposals from decisions, record standing rules with their owner and clarify ambiguity that changes authority or results. Respect closed decisions.
- **Completion notices.** Use host completion events for dispatched work. Do not schedule wake-ups or poll. Check a background launch once in its first five minutes for startup failure. On a user progress request, inspect actual outputs and collect completed work. User-requested monitoring follows `research-watchdog-protocol`.
- **Text for agents.** Check the facts of briefs, requests, fix lists and handoffs against their sources before sending them.
- **Session continuity.** Keep each active owner for related batches, questions and corrections. When an owner has ended or reached a user, project or host limit, hand off its current task. For separate derivation and review sessions, and for chats in the other vendor's app, hand off after six compactions by default. The user sets the principal's handoff point, preferably a job boundary. A principal already compacted by earlier work hands off at the first boundary.
- **Handoff.** Name this skill, the current revision and rules, active jobs, next actions, open decisions and evidence links. The successor verifies them against live state and reads history only to resolve a current uncertainty. Keep later-step obligations in that step's checklist.
- **Rule changes.** Update the file the affected session rereads and tell its owner.
- **Clock.** Read the clock in the command recording a decision.
- **Environment.** Run every interpreter, test, lint and documentation command through the project's checked runner or in its declared environment, and carry that command into every brief.
- **Records.** The principal keeps current rules, revision, active jobs, decisions and evidence owners in the shared project record. Check the actual size of context sent to agents. Edit records with file tools and keep them under version control at boundaries.
- **Feedback and interruptions.** On deferral or interruption read [continuity rules](references/plan-and-dispatch.md#feedback-and-interruptions).

## Checks

Check each artifact before it leaves the principal.

- **Brief, before dispatch, inherited briefs included:**
  - it names the skills the recipient invokes first;
  - it carries the review basis and cites the record of each finding it fixes;
  - the mathematical claims the recipient relies on are qualified, changed premises included, and it carries their derivations to copy verbatim, deriving none, with a request file for gaps;
  - it names the paired reviewer and model, whose verdict also serves acceptance;
  - every place that states each changed claim is listed;
  - a fix of a public contract, or one a review names, shows a detector that fails before the fix, kept in the suite only where the test policy admits it;
  - the checks are the covering test files and probes, with no full suite;
  - its stop condition names a complete scoped deliverable or a justified dependency, review, authority or resource boundary;
  - it carries no documentation job before its area's code review converges and no notebook before its stage.
- **Derivation request:** carries the review basis, covers the claim in every reachable case and supported public use within it, names missing or changed premises and asks for a complete derivation. A counterexample outside it narrows the claim's stated domain and opens no fix.
- **Review request:** the reviewer is independent of the producer and has the original requirements, review basis, relevant source and evidence. Exclusions follow what users pose, not input magnitude. A review of fixes covers only accepted problems, their legal forms, changed consumers and new regressions. Substantially new formal-review scope has its counselor check.
- **Integration:** checks cover the change and required formats, including applicable notebook cells. Every failed test line was read. Each flagged test change has an independent verdict and the principal's decision. Report scoped passes as such.
- **Triage:** every item, closed or deferred too, has a link to a use or the reason it has none, an impact sentence and a disposition.
- **Fix list:** every deferred item names its owner, scope and who decided it.
- **Expensive checks:** ran on the final code, or the record says why not.
- **Rules:** a rule is recorded only at the user's request or as a stated standing rule, in its smallest form; standing rules the user stated this run are in the durable files.
- **Opening brief:** every step 0 setting is stated or asked, each session bullet is complete, and role overlaps match the user's selections.
