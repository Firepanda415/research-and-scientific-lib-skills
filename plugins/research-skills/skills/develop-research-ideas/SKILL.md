---
name: develop-research-ideas
description: Form, generate, compare, or evaluate research directions using their scientific value, mechanisms, evidence, and actual constraints. Use for topic selection, brainstorming, proposal assessment, a cross-field transfer, a goal that attempts so far have not reached (stuck, 突破困境), or deciding whether a result or idea is worth pursuing or writing up and what to do next. A narrow factual question or implementation of a chosen approach does not need this workflow.
---

# Develop Research Ideas

Help the user choose a meaningful question or approach and identify what would
make progress trustworthy. Start with the actual uncertainty: problem formation,
candidate mechanisms, evaluation of a concrete proposal, a cross-field idea, or
a goal that attempts so far have not reached. These are lenses to select, not
consecutive stages to complete.

## Judgment that matters

- Establish what would become understood or possible if the work succeeded.
  Treat prior work, existing code, and invested effort as evidence and constraints,
  not the boundary of the design space. Generated candidates tend to favor old,
  highly cited problems the field has stopped pursuing. Prefer what becomes newly
  possible over a gain that only makes an existing result faster or more precise,
  and pursue an old problem only when its answer would still change current work.
- Explore structurally different approaches when alternatives are wanted. A new
  parameter, kernel, or application label is not a new mechanism by itself.
  Stop generating when new candidates no longer differ in mechanism.
- State the strongest credible hypothesis, then identify its load-bearing
  assumptions. Repair a local defect without discarding unrelated ideas, and
  abandon a premise when the evidence actually contradicts it.
- Ground novelty and comparison claims in inspected primary sources. Distinguish
  established facts, source-backed inferences, and open hypotheses. Missing
  literature is uncertainty, not proof of novelty or failure.
- Judge scientific value and feasibility from the actual question, proof or
  mechanism, data or query access, resources, and strongest alternative. A theorem,
  explanation, negative result, or replication can be valuable without multiple
  performance improvements. When agents will do most of the technical work, favor
  a problem whose final answer can be checked without trusting them, for example
  against an independent high-precision evaluation, a certificate, or published
  numbers, since otherwise verifying their work can cost as much as doing it.
- Account for relevant preparation, execution, measurement, memory, storage, and
  repeated-run costs. Use the cheapest informative check when one is needed,
  and run a larger experiment only when its result could change the judgment.
  The section on a goal that attempts have not reached exempts runs that take
  minutes on the available machine.

Use independent agents when separable evidence or judgment work improves the
result. No fixed perspective, candidate, round, or score count is required.
Ask only for missing information that materially changes the work; otherwise use
the supplied artifacts and state consequential assumptions.

Lead with the strongest current recommendation and its decisive reasons. When
the user asked for options, present the distinct candidates first, then which one
you would pursue and why. Explain the remaining uncertainty and next proof, source
check, or experiment when useful. Name the assumption the recommendation depends
on most and, where it can be estimated, the value at which another option becomes
the better choice, so the user knows what would reverse it. A search can
restrict itself silently to the
simplest class of a problem, such as the easiest function family or data regime.
When the candidates or a successful result rest on such a restriction, name it
and say whether the same method could reach the next class, as a suggestion
rather than added work.
Do not require a ranked portfolio for a single proposal or an accept/reject verdict
for an exploratory discussion. A feasible project may still lose to a more useful
alternative; no candidate needs to be preserved just because work has begun.

## When attempts have not reached the goal

Use this section when the user wants a result that the attempts so far have not
produced, such as an advantage over another method, a bound, or a working
procedure. The work is a search for where the goal can be reached. Auditing the
attempts belongs to it only where the audit's outcome changes where to search.

- Pin the goal in the user's terms: the claim wanted, who needs it, and what
  counts as success. Separate what the user fixed from what the attempts assumed
  without being asked, because an assumption the goal does not need is a place
  to search. Take a success threshold or a cost criterion from the user, the
  collaborators, or the venue, and mark one that comes from a paper or another
  agent as borrowed. When the user gave none, report an effect with its size
  instead of testing it against a bar.
- State the mechanism before proposing or running anything, at the start of the
  answer where the user can correct it: the conditions that must hold for the
  goal to be reached, and the quantity that decides whether they hold. Derive
  that quantity from the governing relation where one exists, and say so when it
  is a proxy. For a sampling method to beat a deterministic selection of basis
  states, for example, its samples must contain states that lower the energy
  more than those the selection adds at the same subspace size, so the deciding
  quantity is the energy error at a fixed size.
- Derive the directions from the conditions. Each direction makes an unmet
  condition hold in a different way and names the strongest competitor or
  obstacle it must get past.
- Rank what to read, run, and report by its effect on the deciding quantity.
  Leave what the mechanism makes secondary, in the example run time and shot
  count, until the quantity shows an effect.
- Read each result against the mechanism. An effect that grows in the direction
  the mechanism predicts is a lead while it is still small, so report it with
  its size and send the next runs where it should be largest.
- When a run takes minutes on the available machine, run the informative
  variants of the method and of its competitors without asking for each one,
  because a narrow set of runs leaves the search to the user.
- Judge the goal out of reach, or propose a different goal, only when a
  condition of the mechanism is shown to fail, and name that condition and the
  cases where it was not tested. The instances tried do not show this by
  themselves, and a change of goal is the user's decision.
- Tie each result to the goal: what it means for the conditions and what it
  points to next.

## Check before delivering

Before delivering, check the answer against these items in a pass separate from
writing it, using what was already inspected. Fix what fails and recheck what
changed.

- A claim that a cross-field result or transfer matters to the target field
  states what that field already knows and currently asks, or marks that value
  unverified and names the question for a domain expert.
- When the candidates or a successful result rest on the simplest class of the
  problem, the answer names that restriction.
- For a goal that attempts have not reached, the answer states the conditions
  the goal needs and the deciding quantity, and orders its proposals and
  reported numbers by their effect on that quantity.
- A verdict that such a goal is out of reach names the condition shown to fail
  and the cases where it was not tested.
- Each success threshold or cost criterion applied to such a goal is the
  user's, or is marked as borrowed.

## Optional lenses

Read only what the current question needs:

- [problem-framing.md](references/problem-framing.md): an unclear outcome or reason
  to pursue the topic.
- [evaluate-proposal.md](references/evaluate-proposal.md): a concrete proposal's
  value, decisive flaws, and feasibility.
- [cross-field-transfer.md](references/cross-field-transfer.md): whether an analogy
  transfers under the target assumptions, and whether a cross-field result matters
  to the target field.

Use `upgrade-research-inputs` when source retrieval is the missing work. Use
`rethink-design` when the user wants to challenge an already committed direction
or design as too limited. Either can come before or after this one as the work
requires. Keep durable records only when the user asks for them or ongoing work
needs them.
