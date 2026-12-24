---
name: extract-project
description: Plan or carry out the extraction of one maintained Workdesk Task into an independent project. Use on explicit request when the work needs its own project lifecycle. Preserve resource ownership, provenance and existing consumers.
---

# Extract a Workdesk Task into a project

Distinguish feasibility advice, a migration plan and an actual transfer.
For advice or planning, return the assessment or plan without writing.
For execution, reuse confirmed decisions and proceed through the authorized
steps. Creating a repository, initializing a template and transferring
materials each have their own authority.

## Establish the boundary

1. In the initialized Workdesk, resolve one Task through `TASKS.md` and its
   linked `TASK_CONTEXT.md` or documented equivalents. Follow local workflow
   and storage rules. Resolve ambiguity before transferring anything.
2. Identify the independent goal, what remains in the Workdesk, the project
   name, intended destination, access model and acceptance check. Recommend
   a source template from the work's needs if one is undecided. Distinguish
   an existing destination from a new project. Never initialize over an
   existing project or assume that the Workdesk is the right source template.
3. For each authorized repository verify identity, local instructions,
   branch, worktree and staging. Preserve unrelated work and keep the chat
   anchored in the agreed project. Summarize the impact on the Workdesk,
   destination and known consumers before cross-repository edits.

## Map ownership before copying

Build a compact transfer list with source ID, current owner, intended owner,
action, destination or reference, known consumers and verification method.

- Carry over the relevant goal, decisions, methods, open work, evidence and
  provenance. Exclude unrelated context, credentials and machine-local state.
- Leave borrowed resources with their owner. Carry forward a stable reference
  and its purpose where authorized. A reference grants no access.
- For Task-owned materials, tools and scripts, identify one future maintainer.
  Check incoming references before changing ownership. Keep the original
  authoritative until the handoff is verified. For resources still needed
  by other Tasks, preserve a resolvable reference or retain ownership in the
  Workdesk. Flag unknown consumers and blocked access before any cutover.
- Check destination visibility, permissions, licenses and allowed storage
  per item. Keep restricted or unapproved material out of the transfer.
  An authorized snapshot needs provenance and a clear maintenance boundary.

## Execute and verify

- Confirm the exact destination and authorized actions. Follow each side's
  rules for outside writes, disclosure and protected Git operations. Invocation
  alone grants none of them. Use the chosen template's own creation and
  initialization workflow only when selected and authorized. If the destination
  is unavailable, return the transfer list and the smallest missing decision.
- Check collisions before writing. Use an unambiguous free path within
  the agreed layout or flag that item and continue independent work.
  Transfer only selected items into the
  destination's own layout. Preserve originals, record source IDs and avoid
  overwriting local changes. Keep project context and private working files
  in their appropriate stores. Reuse verified items on a resumed run.
- Verify copied bytes or compare transformed content with its source. Resolve
  references from the destination and from affected consumers. Exercise a
  representative project task or report why it remains unverified. Confirm
  that an independent session can resume from the destination's guidance.
- Only after successful verification and within authorized scope, record the
  project link and ownership changes in the source Task context and update
  its register entry using local status conventions. Keep the original Task
  ID traceable. Never infer permission to close, archive or delete the Task.
- On partial failure retain the source as authoritative. Identify transferred
  copies, unresolved references, the last verified step and how to resume.
  Do not undo unrelated work. Report what transferred, what stayed, evidence,
  remaining approvals and which location currently owns each resource.
