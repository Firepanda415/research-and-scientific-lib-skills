---
name: stress-test-baselines
description: "Assess, design, or run fair research comparisons and ablation studies when a claimed improvement depends on baseline quality, tuning budgets, component contributions, or robustness. Use for comparison audits and designing or running baseline comparisons or ablations. Ordinary paper writing or reading alone does not trigger a new experiment campaign."
---

# Stress Test Baselines

## Match the requested work

- **Assess:** inspect existing methods, results, budgets, and claim wording. In a
  referee review, decide whether missing comparisons materially affect the
  conclusion; do not require or launch a new study to complete the review.
- **Design:** choose a comparison whose outcomes distinguish the leading
  explanations. Give the resource needs and what would settle the question.
- **Execute:** perform and verify the authorized comparisons. Reuse valid
  results. Explore inexpensive variants on all sides within scope. Estimate
  total cost including repetitions, using a small case when needed. Get
  approval before expanding into costly work beyond the authorization.

Use the user's request to select the mode. An execution request should finish
with results rather than another plan. A review or design request does not
authorize an expensive experiment campaign.

## Establish the comparison

Start from the claim under test and the question the user needs answered.
Identify what varies, what is held fixed and what result would answer the
question. A paper or prior run can suggest settings.
If changing the comparator, constraint or downstream procedure changes the
question, report the two answers separately. A comparison isolating one
component and a comparison of the best complete methods can both be useful.

Choose a strong feasible baseline for the actual use case. Make the access
assumptions, resource constraints and measured costs explicit. Use the
project's declared environment, or record the one chosen. Keep it the same
across methods or report differences that could affect the comparison.

Before expanding numerical tuning, look for an analytical simplification or
a better implementation under the same constraints. Verify any equivalence
in the representation used and account for the resources needed to realize
it. Reassess the gain against that baseline.

Match the requested outputs as well as the accuracy threshold. For example,
when observation times are prescribed, count any extra work to deliver
values at those times. Distinguish better use of the allowed error budget
from an improvement at equal error.

For a confirmatory comparison, fix the instances, exclusions, metrics and
treatment of failed or missing runs before seeing results. In exploration,
follow promising leads freely. Label patterns selected after seeing the data
as exploratory until independently confirmed. Report consequential changes
and their effects. Distinguish missing evidence from evidence of failure.

Use fair bounded tuning for every compared method, including the proposed one,
and report the search space, effort, selected settings, and meaningful
sensitivity. When the claim concerns one configuration of the proposed method
across instances, choose a single shared setting by a stated rule. Picking each
instance's best setting by the evaluation metric is then oracle selection, unless
per-instance selection is part of the method and uses only information available
when the method is applied, or the claim is explicitly about per-instance
tuning. A revised claim over the full set needs the revised rule applied to
every instance, reusing valid records. Justify any use of defaults by the
comparison they serve.

Identify differences that could explain the gain. Select ablations and interaction
checks that distinguish plausible explanations or test the claimed contribution.
Check whether a property invoked to explain a win also occurs in losses or
is absent in other wins. Choose sensitivity checks that matter to the claim.
Near an acceptance threshold, use existing records to see whether changing
the threshold or allowing more error margin reverses the ranking. That
check leaves the optimum over untested settings open.

For an ablation study, identify what is removed and which outcome can reveal its
contribution, and check interactions when removing components separately could
miss them. When the ablated item is a test or code component, choose the check
by the kind of component. Test-suite ablation measures which independently
confirmed defects are no longer detected and which legal (valid) controls are
wrongly rejected, plus cost. Production-code simplification instead checks
preservation of scientific meaning, public behavior, and resource requirements.
Keep the relevant oracle independent of the ablated component. Passing all
remaining tests does not by itself establish that removed code or evidence was
unnecessary.

Stop when the requested decision is supported or the authorized budget is
reached. A negative result can settle a particular comparison. If the user
seeks a way forward, identify what blocked the effect there and the change
most likely to remove that obstacle within the original goal.

## Check before reporting

Before reporting a design or result, review the comparison against these items
in a pass separate from building it, and fix what fails. In an assessment of an
existing comparison, report which items it lacks.

- Every compared method, the proposed one included, has a stated tuning budget,
  search space and selected setting.
- A configuration claimed across instances was chosen by a stated rule, or its
  per-instance selection falls under one of the exceptions above.
- The compared outputs answer the same task. When the comparator or
  constraints change, each conclusion names the comparison it rests on.
- Compared methods ran in the same environment, or the report states how the
  environments differ, and each measured result names its environment and code
  revision, plus the commands when a reader needs them to reproduce it.
- A selection close to an acceptance threshold was checked against a nearby
  threshold using the existing records.
- Planned or unrun comparisons are labeled as planned.

## Report

State the surviving claim, comparison and budget evidence, plausible alternative
explanations, and any missing check that could change the conclusion. When the
ranking depends on a parameter such as problem size, accuracy target or noise
level, give the value at which it reverses where the existing records determine
it, and say so where they do not. For design,
provide the proposed discriminating experiment; for execution, report actual
results and limitations. Avoid a fixed report schema and never describe a
planned experiment as completed evidence.
