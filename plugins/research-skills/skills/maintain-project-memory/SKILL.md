---
name: maintain-project-memory
description: Maintain project memory by reconciling current decisions, evidence, unresolved work and reusable lessons. Use when asked to organize project memory, retain lessons, update long-term decisions or establish a durable project entry. Reading memory to perform an ordinary task does not itself authorize updates.
---

# Maintain Project Memory

Leave enough accurate context for a later session to make the next decision
without reconstructing the whole conversation. Preserve knowledge that changes
future work, rather than a transcript of activity.

## Find the current owners

An owner is the authoritative record for a fact or decision. The project entry
is the record a new session reads first, such as a per-project memory index
the host provides or the project's agent instruction file (`AGENTS.md`,
`CLAUDE.md`, `GEMINI.md`, or `.agents/rules/`). Per-conversation host workspace
or brain artifact folders are scoped to one conversation and do not serve as
cross-session project memory unless promoted to a repository or persistent
memory location. When none exists, use a location the user or the project's
instructions name, and otherwise propose a location and its readers before
creating the entry, because the location decides who sees it, for example every
collaborator of a shared repository. Read the user's request, the existing project entry and
the records relevant to the
update. Verify important current claims against live source, configuration,
decisions or evidence. Follow replacement links when old paths have moved; a
remembered filename is not a reason to recreate a retired file. When a record
routes work through a skill or other host-installed workflow, refer to it by
the name the host lists, such as `plugin:skill` in Claude Code or `$skill` in
Codex, or by the bare skill name when several hosts read the record, and let
the host resolve it. When
reconciling such a record, replace an install or cache path with that name.
Project source paths are outside this rule. Report a missing owner or evidence
source without inventing its contents.

Distinguish user requirements, decisions, observations and proposals.
When a research question changes, update the active goal and keep each
criterion with the question it answered. A proposed explanation or next
step remains a hypothesis or option. Prior permission alone cannot authorize
a new run, external message or behavior change.

Use the project's existing locations and access rules. Public contracts belong
in public documentation; private coordination and project history belong in
project memory; temporary reports retain the evidence needed for their claims.
These are responsibilities, not a required directory structure. Keep private
paths and agent instructions out of public user documentation. Read only the
history needed to resolve the update, not all logs or large research outputs.
Where a project has always-loaded instruction files, keep them compact and
limited to rules that must steer every session. Put longer lessons, rationale
and evidence in linked records, and keep one authoritative copy when several
hosts read the same project.

## Select knowledge worth keeping

Retain confirmed, nontrivial facts that could change a future decision:

- A failure mechanism, the condition that exposed it, the prevention rule at
  its actual owner, and the domain where the lesson applies.
- A decision's rationale, relevant rejected alternative, consequence and the
  condition for reconsidering it.
- An accepted result's source/revision, workload or assumptions, evidence
  location and limits. Record a later unresolved finding alongside earlier
  acceptance when their scopes differ; neither erases the other.
- Unresolved work and user-approved deferrals, with the remaining question and
  the next action only when actually known and authorized. Index the decisions
  that wait on the user in one place that points to each owner, because a
  session working alone stops at every one it meets.

Prefer a short causal note and evidence link. Do not record routine typos,
repeated principles, transient progress or an unverified hypothesis as a lesson.
Keep hypotheses and proposals visibly provisional when they are useful to retain.
A concrete incident may illustrate a general mechanism; it does not justify a
universal restriction, permanent test, new runtime check or recurring experiment.
When a recorded rule is violated again and the violation is decidable from
source, text or a command line without running the computation, propose a static
check at the tool that already sees it (a linter rule, a count the suite compares
with a declared value, the project's runner or a commit hook), with the fix in
its message, and reduce the prose to a pointer once it lands.

Write entries as current guidance. People read these files as well as agents,
so keep normal spacing between words, numbers and code, as in `pandas 3.0.5`.
Before adding or rewriting a rule, identify
the mistake a later session would make without it, and leave out a rule that
prevents none. A removed or rejected option belongs in memory only inside the
decision that excluded it, with the reason and any condition for reconsidering
it, or when the user explicitly asks to keep it out. An item removed only
because it is no longer needed leaves nothing to record. Record a temporary
arrangement, such as a workaround awaiting an upstream fix, as current status
that names the condition ending it, rather than as a project convention.

Write each entry to stay correct after its work ends. Name the date, version,
revision or work package in place of “this round” or “next week”, which lose
their referent when the round closes. Scope a rule by role or property. When
the user's decision names a model or tool, record whether it extends to others,
and absent that read it as binding every model in the role. Define a project
abbreviation where the entry first uses it.

## Reconcile rather than append

Choose whether each relevant record needs an addition, correction, replacement
link or removal. Before adding or changing a rule, search the project's entry
records for rules that say otherwise and settle them in the same update, because
a later session may read the older one first. Decisions and evidence may be
marked historical. Remove
superseded operating guidance in active entries (routes, commands, environment
names, conventions, branch or revision status, job states, retired gates)
rather than relabeling or inverting it, and do not reimport it. When a removed
item or an ended arrangement leaves no current requirement, delete in the same
update every rule, index line and reference that existed because of it, and
add nothing in their place. For example, when a folder prepared for one meeting
is deleted, delete the rule that kept it in sync instead of rewriting it as
“ignore that folder.” Keep one current owner for
each decision and link to it from readers that need it. Preserve unique
rationale and evidence before consolidating records; respect immutable history
and user-owned files.
Do not delete raw research evidence merely because a summary now exists.
Archive or delete a report only after its intended reader has read it, unless
the user decides otherwise.
When a piece of work ends and its temporary folder is cleared, move the material
later decisions rest on to where the project keeps lasting
records, such as an archive, decision log or docs folder, linked from its index
or entry. This material includes final reports, review findings with their
dispositions, user decisions, the measured evidence behind a decision, and
scientific originals. A final
report also stays where its reader will look for it until the reader has read
it. Move lasting rules and decisions into their owners. Delete briefs, progress
logs, scratch copies and backups whose content lives on elsewhere.
If the user authorizes pruning evidence, keep the remaining originals unmodified
and record their sources, with hashes when later readers must check integrity.
Mark claims resting only on a summary as no longer re-checkable.

Separate current status from durable lessons. Keep a historical command,
environment version or test total only as scoped evidence for a current claim,
and direct future execution to the live environment owner. Historical plans and
unresolved possibilities do not become a dispatch queue merely by appearing in
memory.

Reuse the existing entry and naming conventions. Create a new record only when
the topic and its reader justify it. Keep rationale meant for the coordinating
agent or user separate from task instructions handed to implementing agents,
where the project makes that distinction.

Project memory loads only in its own project. Flag records you read during the
update whose scope exceeds the project, such as a user-wide preference, a model
or tool default, or host behavior, and propose moving them to global
instructions. After an authorized move, replace the project copy with a pointer
when the project's readers can reach the new location. Otherwise remove the
copy, or keep it when collaborators rely on it. A record explicitly limited to
this project stays in project memory.

Write only within the user's requested memory scope and the host's persistence
rules. If the host requires proposed update notes instead of direct memory
edits, use that mechanism and distinguish proposed updates from applied ones. In
a host whose memory keeps every note, each correction names the earlier notes or
claims it supersedes. This workflow does not authorize source changes, new
research runs, issue publication, global memory updates or periodic maintenance
outside that scope.

## Verify the handoff

Check that the updated entry reaches the current owners, referenced evidence and
protected artifacts exist where claimed, success criteria match the active
question, superseded instructions no longer steer new work, and unresolved
obligations remain visible. Search the changed records for relative time words
and for rules scoped by a model or tool name. Give each time reference a fixed
referent and each rule its intended scope. Check that each user decision,
approved rule and kept capability reached its owner. A
decision recorded only in a temporary report or the conversation is lost to
later sessions, which may then propose the rejected option again. Before recording an
artifact as protected or reusable, confirm its location survives restarts
and routine cleanup. For a temporary location, record how to rebuild the
artifact or that it cannot be rebuilt. Do not mark a finding resolved from a
worker receipt or green suite alone. Resume state for continuing an in-progress
task, such as a running job or an unfinished proof, belongs to
`research-watchdog-protocol`.

For a substantial reorganization, consider a bounded cold-start handoff check:
give a fresh session the entry and a realistic next task, then inspect whether
it finds the right owners, evidence limits, action boundaries and where its
changes go. Use delegation
only when available and authorized; otherwise inspect the same path locally. A
delegate should load the project instructions a new session would, receive
only the entry and the task, and report which instruction sources it had. Some
built-in read-only agent types skip the project instruction file. Claude
Code's subagent documentation, checked on 2026-09-27, lists its Explore and
Plan agents among them. A subagent only approximates a new session. Do not
launch the underlying experiment just to test the memory.

Report the actual records changed, important corrections, retained uncertainties
and the handoff checks performed. Distinguish link/source checks from demonstrated
successful use by a fresh session.
