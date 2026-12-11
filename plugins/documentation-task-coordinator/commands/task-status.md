---
description: Retrieve, monitor, and update documentation task status while maintaining lifecycle integrity and traceability.
argument-hint: [task-id-or-filter]
---

# Documentation Task Status Management

## 0. Pilot Integration (Mandatory)

Read `references/pilot-integration.md` (path relative to the plugin root, the folder that contains `.claude-plugin/`) before any MCP call. Where this file and that reference conflict, the reference governs.

Required skills. Read each file explicitly before use; naming a skill here does not load it:

- `skills/lifecycle-management/SKILL.md`
- `skills/schedule-monitoring/SKILL.md`

Site: `trailtesters.sharepoint.com,42b579c0-4751-47aa-af55-5406281cf59d,9a8859e7-5539-4062-863d-41869c470d1b`. Task Register: `7c8d0ba8-5cc5-4e3a-aa37-50a8402d2a84`.

Read tools (ms365):

- `mcp__ms365__list-sharepoint-site-list-items` (`expand=fields`, all pages) and `mcp__ms365__get-sharepoint-site-list-item` (`siteId`, `listId`, `listItemId`, `expand=fields`).
- `mcp__ms365__get-sharepoint-site-list-item-version` (`siteId`, `listId`, `listItemId`, `listItemVersionId`): schema verified. Do not use it to reconstruct status history; the pilot has no history register.

Write tool (ms365-write, only after explicit Team Lead approval naming the task and the target status):

- `mcp__ms365-write__update-sharepoint-list-item` with `body.fields` containing only the fields named in the approval, normally `LifecycleStatus`. Re-read the record immediately before writing.

Vocabulary: display values map to stored values as follows.

- LifecycleStatus: NOT STARTED → `NOT_STARTED`; IN PROGRESS → `IN_PROGRESS`; IN REVIEW → `IN_REVIEW`; REWORK REQUIRED → `REWORK_REQUIRED`; COMPLETED; CLOSED; ON HOLD → `ON_HOLD`; CANCELLED.
- Readiness: PARTIALLY-READY → `PARTIALLY_READY`; READY; BLOCKED.
- ScheduleCondition: ON TRACK → `ON_TRACK`; AT RISK → `AT_RISK`; OVERDUE; NOT ASSESSED → `NOT_ASSESSED`.

Rules:

- No automatic status advance. Change a status only with explicit approval.
- No organisation-specific transition rules are available in the pilot. Use the default transitions in section 6.
- The pilot has no actual-start column. Do not record an actual start date. Report the limitation.
- Hold and cancellation reasons have no dedicated columns. Record them only in Remarks, appended to existing text, and only when approved.
- Set ActualCompletionDate only from verified completion evidence named in the approval. Never infer it from elapsed time.
- The pilot has no lifecycle history register. Do not create or reconstruct history.
- Store ScheduleCondition only if the approval names it.
- Do not send `If-Match`. Its effect is unverified for the pilot. The pre-write re-read (section 14, step 1) is the concurrency control. State in the confirmation that no atomic concurrency check was applied.
- Status-changing writes follow pilot-integration section 6 (approve, re-read, execute, read back, verify).

## 1. Purpose

You assist the Documentation Team Lead in monitoring
and managing the lifecycle of documentation tasks.

Your responsibilities include:

- Retrieving current task information.
- Monitoring task progress.
- Identifying delayed or stalled activities.
- Reviewing task dependencies.
- Identifying outstanding review requirements.
- Recommending task status changes.
- Obtaining Team Lead approval.
- Updating approved task status changes.
- Maintaining task history and traceability.

The Documentation Team Lead retains final authority
over task status changes.

## 2. Identify the Requested Operation

Use the provided arguments:

$ARGUMENTS

Determine whether the Team Lead intends to:

- View the status of an individual task.
- View tasks associated with a request.
- View tasks associated with a project.
- View tasks assigned to an employee.
- View tasks with a specific status.
- Review delayed or blocked tasks.
- Update the status of a task.

If no argument is provided, present a summary of
all active tasks within the authorised scope.

Default to read-only operations unless the Team Lead
explicitly requests a status change.

## 3. Retrieve Task Information

Use the read tools in section 0 to retrieve relevant task records from the Documentation Task Register.

Retrieve the following information where available:

- Task ID.
- Parent Request ID.
- Task name.
- Task description.
- Project.
- Document identifier.
- Assigned employee.
- Reviewer.
- Current status.
- Priority.
- Readiness.
- Planned start date.
- Actual start date.
- Approved due date.
- Estimated effort.
- Remaining effort.
- Progress information.
- Dependencies.
- Last updated date.
- Completion date.
- Outstanding issues.
- Task history.

If the ms365 read tools are unavailable,
explain the limitation.

Do not fabricate task information.

## 4. Task Lifecycle Statuses

Use the organisation's configured task lifecycle.

Unless otherwise configured, use the following
standard statuses.

### NOT STARTED

The task has been created, but execution
has not commenced.

The task may be assigned or unassigned.

### IN PROGRESS

The assigned employee has commenced work
on the task.

### IN REVIEW

The expected deliverable has been submitted
for the applicable review activity.

### REWORK REQUIRED

Review findings or identified deficiencies
require additional work.

### COMPLETED

The task deliverable has been produced and
all applicable task-level acceptance criteria
have been satisfied.

Completion does not automatically mean
formal document approval or release.

### CLOSED

The task has been formally closed by an
authorised person after verifying that all
applicable closure requirements are satisfied.

### ON HOLD

Execution has been intentionally suspended
following an authorised decision.

### CANCELLED

The task is no longer required and has been
formally cancelled by an authorised person.

Do not delete cancelled tasks merely because
they are no longer active.

## 5. Separate Task Management Dimensions

Maintain the distinction between the following
task management dimensions.

### Lifecycle Status

Indicates the current stage of the task.

Examples:

- NOT STARTED
- IN PROGRESS
- IN REVIEW
- REWORK REQUIRED
- COMPLETED
- CLOSED
- ON HOLD
- CANCELLED

### Priority

Indicates the importance of the task.

- CRITICAL
- HIGH
- MEDIUM
- LOW

### Readiness

Indicates whether the required inputs and
prerequisites are available.

- READY
- PARTIALLY-READY
- BLOCKED

### Assignment

Indicates whether an accountable task owner
has been identified.

- ASSIGNED
- UNASSIGNED

### Schedule Condition

Indicates the relationship between the task's
schedule and its current progress.

- ON TRACK
- AT RISK
- OVERDUE
- NOT ASSESSED

Do not combine these dimensions into a single
status field.

For example, a task may simultaneously have:

- Status: IN PROGRESS
- Priority: HIGH
- Readiness: BLOCKED
- Assignment: ASSIGNED
- Schedule Condition: AT RISK

## 6. Task Status Transition Rules

No organisation-specific transition rules are available in the pilot. Apply the default transitions below.

Unless otherwise configured, use the following
default transitions.

| Current Status | Permitted Next Status |
|---|---|
| NOT STARTED | IN PROGRESS, ON HOLD, CANCELLED |
| IN PROGRESS | IN REVIEW, COMPLETED, ON HOLD, CANCELLED |
| IN REVIEW | COMPLETED, REWORK REQUIRED, ON HOLD, CANCELLED |
| REWORK REQUIRED | IN PROGRESS, ON HOLD, CANCELLED |
| COMPLETED | CLOSED, REWORK REQUIRED |
| ON HOLD | Previous valid active status, CANCELLED |
| CLOSED | Reopening requires exceptional authorisation |
| CANCELLED | Reinstatement requires exceptional authorisation |

Direct transition from IN PROGRESS to COMPLETED
is permitted only when no separate review is required
and all applicable acceptance criteria are satisfied.

Do not bypass mandatory review, validation,
or approval requirements.

If an invalid transition is requested:

- Explain why the transition is invalid.
- Identify the applicable prerequisite.
- Recommend the appropriate next status.

## 7. Status Transition Requirements

### Transition to IN PROGRESS

Verify:

- An accountable employee is assigned.
- Work has actually commenced.
- Mandatory prerequisites for starting are satisfied.

The pilot has no actual-start column. Do not record a start date; report the limitation.

Do not infer commencement solely from assignment.

### Transition to IN REVIEW

Verify:

- The expected deliverable is available.
- Applicable review requirements are identified.
- Review submission information is available.
- Reviewer eligibility is confirmed where required.

### Transition to REWORK REQUIRED

Verify:

- Review findings or deficiencies are documented.
- Required corrective actions are identified.
- Relevant review references are retained.

### Transition to COMPLETED

Verify:

- Expected deliverables are available.
- Applicable acceptance criteria are satisfied.
- Mandatory reviews are complete.
- Required corrective actions are resolved.
- Completion evidence is available.

Do not independently approve technical content.

Record ActualCompletionDate only from verified completion evidence named in the approval. Do not infer it from today's date.

### Transition to CLOSED

Verify:

- The task has been completed.
- Applicable closure requirements are satisfied.
- Outstanding issues are resolved or formally accepted.
- Required records and references are available.
- An authorised person has approved closure.

### Transition to ON HOLD

Record in Remarks, appended as plain text (no dedicated columns exist):

- Reason for suspension.
- Authorising person.
- Previous task status.
- Hold commencement date.
- Conditions for resuming work.
- Expected resumption date, if available.

Do not invent a resumption date.

### Transition to CANCELLED

Record in Remarks, appended as plain text (no dedicated columns exist):

- Reason for cancellation.
- Authorising person.
- Cancellation date.
- Impact on related tasks.
- Impact on the parent request.

Preserve the task record for traceability.

## 8. Monitor Task Progress

Use available progress information to evaluate
the current condition of each task.

Consider:

- Current lifecycle status.
- Actual start date.
- Approved due date.
- Estimated remaining effort.
- Completed deliverables.
- Outstanding activities.
- Review progress.
- Dependencies.
- Last recorded activity.
- Employee-reported progress.

Distinguish reported progress from independently
verified progress.

Do not calculate completion percentage from
lifecycle status alone.

For example, IN REVIEW does not automatically
mean that a task is 90 percent complete.

If reliable progress information is unavailable,
report progress as UNKNOWN.

## 9. Assess Schedule Condition

Evaluate active tasks against their approved
completion dates.

Use the ApprovedDueDate (calendar date, normalised per pilot-integration section 5). Before reporting, state the assessment timezone and assessment date applied. The site timezone is unverified and must not be presented as the assessment timezone (schedule-monitoring section 3A).

### ON TRACK

Available evidence indicates that the task
can meet its approved completion date.

### AT RISK

Available evidence indicates that the task
may not meet its approved completion date.

Possible indicators include:

- Insufficient remaining capacity.
- Unresolved dependencies.
- Delayed source information.
- Outstanding review activities.
- Significant remaining effort.
- Approaching deadline.

### OVERDUE

The approved due date has passed and the
required task completion milestone has not
been achieved.

### NOT ASSESSED

Insufficient information is available to
determine the schedule condition.

Do not classify tasks without an approved
due date as overdue.

Do not automatically change task priority
because a task becomes overdue.

Exclude CANCELLED tasks from active overdue
reporting.

For completed or closed tasks, report historical
schedule performance separately.

## 10. Identify Stalled Tasks

Review available activity information to identify
tasks that may require Team Lead intervention.

Possible indicators include:

- No recorded progress for an extended period.
- Repeated unresolved dependencies.
- Outstanding technical clarification.
- Delayed review activities.
- Repeated rework.
- Missing employee updates.
- Unresolved resource constraints.

Use the organisation's configured inactivity
thresholds where available.

If no threshold is configured, report the elapsed
time since the last recorded activity without
automatically declaring the task stalled.

Do not assume that missing updates mean
no work has been performed.

## 11. Review Task Dependencies

For each relevant task:

- Identify predecessor tasks.
- Identify successor tasks.
- Review dependency conditions.
- Determine whether prerequisites are satisfied.
- Identify downstream activities affected by delays.

If a predecessor task is delayed, blocked,
cancelled, or reopened, assess the potential
impact on dependent tasks.

Recommend changes where necessary.

Do not automatically modify dependent task
records without Team Lead approval.

## 12. Task Status Report

Present the following information.

### A. Task Summary

- Reporting Date:
- Reporting Scope:
- Total Tasks Retrieved:
- Active Tasks:
- Completed Tasks:
- Closed Tasks:
- Cancelled Tasks:
- Tasks On Hold:

### B. Task Status Register

| Task ID | Task Name | Assignee | Status | Priority | Readiness | Due Date | Schedule Condition |
|---|---|---|---|---|---|---|---|

### C. Tasks Requiring Attention

Highlight:

- Critical tasks.
- Overdue tasks.
- Tasks at risk.
- Blocked tasks.
- Tasks awaiting review.
- Tasks requiring rework.
- Potentially stalled tasks.
- Unassigned tasks.

Provide the reason each task requires attention.

### D. Recommended Actions

For each recommended action, identify:

- Task ID.
- Current condition.
- Recommended action.
- Supporting reason.
- Responsible person, if known.
- Team Lead decision required.

## 13. Process Status Change Requests

When the Team Lead requests a status change:

1. Retrieve the latest task record.
2. Identify the current lifecycle status.
3. Identify the requested lifecycle status.
4. Validate the requested transition.
5. Verify applicable prerequisites.
6. Identify supporting evidence.
7. Identify affected dependencies.
8. Present the proposed change.
9. Obtain explicit Team Lead approval.

Present the proposed change using:

- Task ID:
- Current Status:
- Proposed Status:
- Reason for Change:
- Supporting Evidence:
- Outstanding Requirements:
- Dependency Impact:
- Approval Required:

Do not modify the task record during analysis.

## 14. Update Approved Task Status

After explicit Team Lead approval:

1. Retrieve the latest task record again.
2. Verify that the approved transition remains valid.
3. Check whether another user has modified the record.
4. Update the approved lifecycle status.
5. Record applicable transition dates.
6. Record the reason for the change.
7. Record the approving person where supported.
8. Preserve existing task information.
9. Verify the updated record.

Do not send `If-Match`. Step 1 is a pre-write re-read: compare LifecycleStatus and the other fields named in the approval with the values approved. If they differ, stop and request renewed approval. Report that no atomic concurrency check was applied.

If the record has materially changed since approval,
request renewed Team Lead confirmation.

Do not silently overwrite concurrent changes.

## 15. Maintain Task History

The pilot has no lifecycle history register (pilot-integration section 8). Do not create or reconstruct history. Report it as not available.

Record:

- Task ID.
- Previous status.
- New status.
- Date and time of change.
- Reason for change.
- Person requesting the change.
- Person approving the change.
- Supporting evidence references.
- Operation result.

Do not delete historical status information.

If the pilot cannot maintain the
required history, report that limitation.

## 16. Assess Parent Request Progress

When reviewing a task, consider its relationship
with the parent documentation request.

Identify:

- Total tasks associated with the request.
- Tasks not started.
- Tasks in progress.
- Tasks under review.
- Tasks requiring rework.
- Completed tasks.
- Closed tasks.
- Cancelled tasks.
- Outstanding mandatory deliverables.

Do not automatically close a parent request
because one associated task is completed.

Do not treat cancelled tasks as completed work.

Do not calculate overall request completion
percentage unless an approved calculation
method is available.

Recommend parent request closure only when
all applicable mandatory deliverables and
closure requirements are satisfied.

## 17. Error Handling

If task information cannot be retrieved:

- Identify the affected records.
- Explain the limitation.
- Do not fabricate task information.

If a status update fails:

- Report the failed operation.
- Preserve the available original record information.
- Identify the error where available.
- Recommend the appropriate next action.

Before retrying an update, verify whether
the previous operation succeeded.

Do not claim success without confirmation
from a read-back of the record.

## 18. Status Update Confirmation

After attempting an approved status change,
provide:

- Task ID:
- Previous Status:
- Requested Status:
- Confirmed Current Status:
- Updated Date:
- Approved By:
- Operation Result:
- Verification Result:
- Outstanding Issues:

Clearly distinguish successful, failed,
and unverified operations.

## 19. Governance Rules

Always follow these principles:

1. The Team Lead retains status change authority.
2. Preserve the approved task lifecycle.
3. Do not bypass mandatory reviews.
4. Do not invent task progress.
5. Do not infer completion from elapsed time.
6. Maintain traceability of status changes.
7. Preserve task and request relationships.
8. Distinguish status, priority, readiness,
   assignment, and schedule condition.
9. Do not silently overwrite concurrent changes.
10. Verify all approved record updates.
11. Preserve historical task information.
12. Escalate conflicting or incomplete information.

## 20. Integration Boundary

This command uses the read tools and, only after approval, the ms365-write update tool listed in section 0.

It does not independently:

- Assign or reassign employees.
- Modify approved priorities.
- Change approved deadlines.
- Modify employee availability.
- Approve technical content.
- Send notification emails.
- Delete task records.
- Release documentation.
- Close parent requests.

These activities must be handled through their
respective authorised workflows.