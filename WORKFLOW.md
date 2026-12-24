# Working with Tasks

A Workdesk lasts as long as its subject is useful. A Task is a piece of
work worth resuming independently. A working round is one bounded effort.
A short follow-up can stay with its existing Task. Repository maintenance
and one-off questions do not require new entries.

## Choose the right record

| Question | Authority |
| --- | --- |
| What belongs in this Workdesk? | [Project context](PROJECT_CONTEXT.md) |
| What might we do later? | [Ideas](IDEAS.md) |
| What has been commissioned and what is its status? | [Task register](TASKS.md) |
| What did we decide, use and verify for one Task? | Its internal [Task context](templates/TASK_CONTEXT.md) |
| Who maintains this resource and where is the original? | Owner Task and the appropriate [input](input/CATALOG.md) or [material](materials/CATALOG.md) catalog |
| Where did the last round stop? | [Round handoff](TASK_HANDOFF.md) |

## Start or resume

After project initialization, request a new maintained Task with
[`add-task`](.agents/skills/add-task/SKILL.md) or describe the new assignment.
Capture the smallest contract that allows the next action. Reuse shared
defaults. Keep optional extensions in the backlog until selected.

Start at `TASK-0001`. Use the next unused `TASK-NNNN` above all current
or reserved numbers. If four digits are exhausted, agree a new convention.
Never recycle IDs. For new Tasks use an English title and a stable folder
such as `0001 - route-planner`. Keep the same four digits and a short
English kebab-case subject. Keep the full folder name within 64 ASCII
characters for the storage helper. Preserve existing aliases. A changed display
title does not require a folder move. Use the audience's language for results.

To resume, resolve one row, read its authorized context and follow just
the relevant assignments. A handoff about another Task does not redirect
the request. Ask only if identity, scope or a consequential choice remains
unclear. Check actual files before relying on old evidence.

## Keep resources with their owner

Choose one layout for the project during setup. Use the same Task folder
even for the first Task. Create only needed folders.

| Role | Approved sync under `sync:<project-id>/<task-folder>/` | Repository storage for a local Workdesk |
| --- | --- | --- |
| Unchanged approved inputs | `input/` | `input/local/<task-folder>/` |
| Internal context and maintained work | `materials/TASK_CONTEXT.md` and adjacent files | `materials/local/<task-folder>/TASK_CONTEXT.md` and adjacent files |
| Deliverables | `output/` | `output/<task-folder>/` |

For sync verify the mapping and project marker under the
[storage rules](SYNCHRONIZED_STORAGE.md). An unavailable destination means
dependent work is pending. Never silently create a second master locally.
Keep repository access zones intact. Obtain separate approval for versioned
materials. Store internal contexts outside Git and delivery packages.
Keep private catalog details in approved ignored records. Register only
safe metadata and logical locations in Git. Ignore rules prevent accidental
staging, not access. Preserve input originals and link derivatives to them.

Every retained Task resource has one owning Task, including a script, tool,
dataset, template or piece of research. Record the owner ID, stable resource
ID, location, provenance and integrity evidence in its catalog entry.
Other Tasks record the ID, owner, purpose and baseline or refresh rule in
their contexts. A reference grants no access. Check known consumers before
a breaking change, relocation or retirement. Keep the owner discoverable
after completion. A separately maintained derivative needs its own ID and
source reference. Installed tools and Workdesk-wide configuration belong
to project setup. Do not collect reusable Task assets in a common folder.

For example, TASK-0001 maintains a route generator as MAT-0007.
TASK-0002 uses MAT-0007 to prepare a map and records which revision it used.
A fix belongs with TASK-0001. The map and its update instructions belong
with TASK-0002. Neither Task needs a copy of the other's context.

## Work and handoff

Choose tools and checks per result. Follow the [document workflow](DOCUMENT_WORKFLOW.md)
for Task documents. Keep companion formats together. Record substantive
changes, decisions, checks, open questions and next action in the context.
Refresh the catalog after a resource changes.

Use **Active** for commissioned work, **Waiting** for a dependency,
**Deferred** for an intentional pause and **Completed** when the agreed
evidence and required acceptance exist. Record the reason and resumption
trigger in the context. Reopen under the same ID when the goal continues.
Update the register only for changed metadata or status. A completed
round can leave a Task active.

Use [`review-task`](.agents/skills/review-task/SKILL.md) for one Task and
[`extract-project`](.agents/skills/extract-project/SKILL.md) when it needs
an independent project. Neither runs automatically.
