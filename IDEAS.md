# AI Workdesk Template Idea Backlog

This source-template backlog retains reusable candidates, separately from
roadmap commitments and durable decisions. Use `record-idea` for a clear request
to retain an existing idea; explicit `perform-retrospective` jointly develops
improvements from an agreed period. Capture does not approve implementation.

New ordinary derived projects receive their own empty project backlog from
`templates/IDEAS.md`, preserving project-owned ideas and local edits. They never
inherit these source-template entries. Existing projects adopt the workflow only
through a selected project-owned task. Cross-repository writes require exact
destination/action control-word authorization; otherwise return a `Pending Idea
Transfer`. Keep one authoritative owner and stable repository-local IDs.

Preserve project intent, local authority and source sensitivity.

## Status Model

- **Captured** — retained without an implementation decision.
- **Exploring** — alternatives, evidence or constraints are being assessed.
- **Promoted** — selected into a linked roadmap or decision process.
- **Transferred** — the identified destination owns the idea; retain a redirect.
- **Deferred** — retained but deliberately inactive.
- **Rejected** — closed with a short rationale.

## Entry Format

```markdown
### IDEA-NNNN: Short title

- **Status:** Captured | Exploring | Promoted | Transferred | Deferred | Rejected
- **Opportunity:** Problem or useful outcome
- **Potential destination:** This template, Governance, selected project or unresolved
- **Next decision:** Smallest maintainer-owned decision
```

Add sources, evidence, reusable elements, benefit, risks, boundaries and references
when material. Retrospective-derived candidates retain their reviewed period,
sanitized evidence and recurrence/limits; supplied ideas require no invented
retrospective. Existing detailed entries remain valid.

## Ideas

### IDEA-0001: Review the whole Workdesk with `review-workdesk`

- **Status:** Deferred
- **Opportunity:** Identify duplicate work, broken references and resources
  that several Tasks could reuse. Keep each resource with its owning Task.
- **Potential destination:** AI Workdesk Template
- **Next decision:** At the first need for a cross-Task review, use that case
  to define the scope beyond a single Task.

### IDEA-0002: Archive a completed Task with `archive-task`

- **Status:** Deferred
- **Opportunity:** Retire a Task from active work while keeping its history
  discoverable and its resources available to Tasks that reference them.
- **Potential destination:** AI Workdesk Template
- **Next decision:** At the first archive request, identify which references
  must survive and how the Task can be reopened.

### IDEA-0003: Split a Task with `split-task`

- **Status:** Deferred
- **Opportunity:** Separate work with independent goals. Give each resulting
  Task its own context and identify one owner per resource.
- **Potential destination:** AI Workdesk Template
- **Next decision:** At the first split, decide which work keeps the original
  Task ID and how existing references will resolve.

### IDEA-0004: Combine Tasks with `merge-tasks`

- **Status:** Deferred
- **Opportunity:** Combine Tasks that now share one goal while preserving
  their history, resource ownership and incoming references.
- **Potential destination:** AI Workdesk Template
- **Next decision:** At the first merge, choose the surviving Task ID and
  decide how to reconcile conflicting context and references to former IDs.
