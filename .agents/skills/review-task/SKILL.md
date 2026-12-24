---
name: review-task
description: Review one maintained Workdesk Task on explicit request. Check its status, context, resources, results and readiness to resume across working rounds. Use review-project for a repository inventory.
---

# Review a Workdesk Task

Review the selected Task without changing files, status or assignments.
Distinguish a maintained Task from an individual working round. A request
to resume work belongs to `start-task`.

## Establish the scope

Use the initialized Workdesk's rules, including its workflow and storage
mapping where relevant. Resolve the requested ID, name or folder to one
entry in `TASKS.md` and its linked `TASK_CONTEXT.md`. Follow documented local
equivalents. If the selection is ambiguous, ask which Task the user means.
If the register or context is missing, report the gap and what remains
verifiable. Never create a Task or reconstruct missing facts from a handoff.

## Check the evidence

- Compare the goal, accepted scope and completion criteria with the recorded
  decisions, results and outstanding work. The register owns lifecycle status.
  A completed working round alone does not close a Task.
- Compare the current context with relevant handoff evidence and authorized
  artifacts. Check whether each claimed result is available, current and
  supported by an appropriate check. Distinguish drafts from accepted outputs.
- Trace each relevant resource, including tools and scripts, to its owning
  Task and authoritative copy. For borrowed resources, check the stable
  reference and reason for use. Check known incoming references where changes
  could affect consumers. Distinguish an intentional snapshot from a competing
  maintained copy. A reference grants no access. Keep unrelated Tasks closed.
- Check whether a new session could take the recorded next action with the
  available inputs, tools and permissions. If work is complete, identify any
  unresolved dependencies or maintenance obligations.

## Report

Lead with the Task ID, recorded status and a concise assessment against its
goal. Prioritize material findings by impact. Give the relevant evidence,
consequence and smallest useful action for each. Distinguish missing evidence
from confirmed defects and state what could not be checked. If no issue was
found, say what supports that conclusion. Recommend a next step or explain
why none is needed. Leave fixes and status changes for a separate request.
