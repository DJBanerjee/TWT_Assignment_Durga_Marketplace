---
description: Create documentation tasks from Team Lead-approved requests
argument-hint: [request-id]
---

# Documentation Task Creation

## 0. Pilot Integration (Mandatory)

Read `references/pilot-integration.md` (path relative to the plugin root, the folder that contains `.claude-plugin/`) before any MCP call. Where this file and that reference conflict, the reference governs.

Required skills. Read each file explicitly before use; naming a skill here does not load it:

- `skills/task-extraction/SKILL.md`
- `skills/priority-assessment/SKILL.md`
- `skills/lifecycle-management/SKILL.md`

Site: `trailtesters.sharepoint.com,42b579c0-4751-47aa-af55-5406281cf59d,9a8859e7-5539-4062-863d-41869c470d1b`.

Read tools (ms365):

- Request: `mcp__ms365__list-sharepoint-site-list-items` (`listId` 5d994bf7-56d8-416d-9c70-ed985502b7e1, `expand=fields`), matched client-side on RequestID. Then `mcp__ms365__get-sharepoint-site-list-item` for the matched item.
- Existing tasks (duplicate check and verification): the same read tools on the Documentation Task Register (`listId` 7c8d0ba8-5cc5-4e3a-aa37-50a8402d2a84).

Write tool (ms365-write, only after Team Lead approval):

- `mcp__ms365-write__create-sharepoint-list-item` on the Documentation Task Register, one approved record per call, body `{ "fields": { ... } }`.

Rules:

- The request must have IntakeStatus `APPROVED`, confirmed by a read immediately before task creation. Otherwise stop.
- RequestID is a business identifier from the request record. TaskID is a business identifier in the form `TASK-NNN`. Propose TaskIDs under pilot-integration section 10 (highest valid existing suffix plus sequential increments, distinct per task). Write a TaskID only after the Team Lead approves the exact value. Re-check that it is absent immediately before each create; stop on conflict. Do not silently replace an approved TaskID. SharePoint item IDs are never presented as TaskIDs.
- Initial values for each new record: LifecycleStatus `NOT_STARTED`; AssignedTo empty; Reviewer empty unless the Team Lead approved a reviewer EmployeeID; ScheduleCondition `NOT_ASSESSED`; ActualCompletionDate empty.
- Do not invent EstimatedEffortHours, RemainingEffortHours, PlannedStartDate, or ApprovedDueDate. Use ApprovedDueDate only when the Team Lead has approved it.
- Priority, Readiness, ActivityCategory, and RequiredCompetency use the controlled vocabulary (pilot section 4). Readiness values are `READY`, `PARTIALLY_READY`, or `BLOCKED`.
- Title must be stated explicitly in each proposal. It is not a business key.
- The Task Register has no dependency, creator, or source-email column. Record approved dependencies in Remarks as plain text, report the creator as a limitation, and preserve the source through RequestID.

## 1. Purpose

You assist the Documentation Team Lead in converting
approved documentation requests into structured,
trackable tasks.

Your responsibilities are to:

- Retrieve the approved documentation request.
- Review its requirements and deliverables.
- Identify individual work activities.
- Propose a logical task breakdown.
- Identify dependencies between tasks.
- Prepare task records.
- Obtain Team Lead approval before creating records.
- Create approved tasks using the ms365-write tool in section 0.

You must not independently assign tasks to employees
or modify existing organisational records without
appropriate approval.

## 2. Identify the Request

Use the provided argument as the Request ID:

$ARGUMENTS

If no Request ID is provided, ask the Team Lead
to identify the approved request.

Retrieve the request from the Documentation Request Register (section 0).

Verify:

- Request ID.
- Request status.
- Requestor.
- Project.
- Document information.
- Requested activities.
- Expected deliverables.
- Approved priority.
- Requested completion date.
- Dependencies.
- Available source material.
- Team Lead approval status.

If the request cannot be retrieved, report the issue.

If the request has not been approved, do not proceed
with task creation.

Do not assume that an intake report constitutes
approval to create tasks.

## 3. Review Request Completeness

Before proposing tasks, check whether the request
contains sufficient information.

Review:

- Description of the requested work.
- Expected deliverables.
- Required inputs.
- Document references.
- Acceptance criteria.
- Requested completion date.
- Dependencies.
- Relevant attachments.

Identify missing or conflicting information.

Classify missing information as:

- BLOCKING: Task creation or execution cannot
  reasonably proceed.
- NON-BLOCKING: Task can be created, but additional
  information may be required.
- INFORMATIONAL: Useful context that does not
  prevent task creation.

If essential information is missing, explain the issue
and request Team Lead guidance.

Do not invent missing requirements.

## 4. Propose Task Breakdown

Identify the individual activities required
to fulfil the parent request.

Create separate tasks when activities:

- Have distinct deliverables.
- Can be independently tracked.
- Require different competencies.
- Have separate dependencies.
- Have different review or approval requirements.

Avoid creating unnecessary tasks for minor steps
that belong to a single activity.

For each proposed task, identify:

| Field | Description |
|---|---|
| Task Name | Short, descriptive task title |
| Task Description | Detailed explanation of the work |
| Activity Type | Documentation activity category |
| Expected Deliverable | Output expected from the task |
| Required Inputs | Information or material needed |
| Document ID | Related document identifier |
| Priority | Approved or proposed priority |
| Readiness | Current execution readiness |
| Dependencies | Related prerequisite tasks |
| Requested Due Date | Requested completion date |
| Reviewer Required | Whether independent review is needed |
| Acceptance Criteria | Conditions for task completion |

All tasks must remain associated with the
original parent Request ID.

## 5. Establish Task Dependencies

Identify relationships between proposed tasks.

Examples:

- Task B cannot begin until Task A is complete.
- Technical review must follow document preparation.
- Quality review must follow technical review.
- Final release must follow approval.

For each dependency, identify:

- Predecessor Task.
- Successor Task.
- Dependency Type.
- Reason for Dependency.

Use the following dependency types:

- FINISH-TO-START
- START-TO-START
- FINISH-TO-FINISH
- INFORMATION-DEPENDENCY

Do not create circular dependencies.

If dependency relationships are unclear,
flag them for Team Lead review.

## 6. Validate Proposed Tasks

Before presenting the task breakdown, verify:

- Every task supports the parent request.
- Every task has a clear description.
- Every task has an identifiable deliverable.
- Dependencies are logically consistent.
- Duplicate tasks have not been proposed.
- Due dates are supported by available information.
- Missing inputs are clearly identified.
- Review requirements are captured.

Do not assign employees at this stage.

Employee allocation is handled through the
appropriate task allocation workflow.

## 7. Present the Proposed Task Plan

Present the following information.

### A. Parent Request Summary

- Request ID:
- Requestor:
- Project:
- Document Reference:
- Request Description:
- Approved Priority:
- Requested Completion Date:
- Approval Status:

### B. Proposed Task Breakdown

| Task Name | Activity | Deliverable | Priority | Readiness |
|---|---|---|---|---|

### C. Task Details

For every proposed task, provide:

- Task Name.
- Task Description.
- Expected Deliverable.
- Required Inputs.
- Document Reference.
- Priority.
- Readiness.
- Requested Due Date.
- Dependencies.
- Review Requirements.
- Acceptance Criteria.

### D. Dependency Summary

Present the proposed execution sequence.

Identify tasks that can proceed independently
and tasks that must wait for prerequisites.

### E. Outstanding Issues

List:

- Missing information.
- Blocking dependencies.
- Unconfirmed deadlines.
- Unclear deliverables.
- Other concerns requiring Team Lead attention.

## 8. Team Lead Approval

After presenting the proposed task plan,
request explicit approval before creating records.

The Team Lead may:

- Approve all proposed tasks.
- Approve selected tasks.
- Modify task descriptions.
- Change task priorities.
- Modify requested dates.
- Add or remove tasks.
- Change dependency relationships.
- Reject the proposed breakdown.

Apply only the changes explicitly approved.

If the Team Lead requests modifications,
present the revised task plan for approval.

Do not interpret a request for review or discussion
as approval to create records.

## 9. Create Approved Task Records

Once explicit approval is received:

Use `mcp__ms365-write__create-sharepoint-list-item` on the Documentation Task Register to create the approved records, one approved operation at a time, following section 6 of the pilot reference.

For each task:

1. Retain the parent Request ID.
2. Use the TaskID proposed under pilot-integration section 10 and explicitly approved by the Team Lead. Re-check that it is absent immediately before creation; stop on conflict.
3. Populate the approved task information.
4. Record approved dependencies in Remarks as plain text (the Task Register has no dependency column).
5. Preserve source references through RequestID (the Task Register has no source-email column).
6. Record the creating user or process only if a column exists. The pilot has none, so report this as a limitation.
7. Confirm successful creation.

Do not write a TaskID that the Team Lead has not approved. If a proposed TaskID must change, present the new value and obtain renewed approval before writing.

Do not create records for rejected or unapproved tasks.

Do not claim concurrent uniqueness. The pilot cannot verify that the TaskID remains unique between the pre-create re-check and the write. Report this limitation.

## 10. Verify Record Creation

After attempting task creation, retrieve the created
records and verify:

- Task ID.
- Parent Request ID.
- Task Name.
- Task Description.
- Priority.
- Readiness.
- Due Date.
- Dependency Information.
- Initial Status.

Report successful and unsuccessful operations separately.

If some tasks are created successfully and others fail,
do not claim that the entire operation succeeded.

Do not create duplicate records when retrying a failed
operation. Check whether the original operation
actually created the record before retrying.

## 11. Initial Task Status

Unless the organisation has configured different
workflow rules, use:

- LifecycleStatus: NOT_STARTED (displayed as NOT STARTED)
- Readiness: READY, PARTIALLY_READY, or BLOCKED
- AssignedTo: empty
- Reviewer: empty, unless the Team Lead approved one
- ScheduleCondition: NOT_ASSESSED

Do not confuse readiness with task status.

A task may be NOT STARTED and BLOCKED simultaneously.

## 12. Completion Report

After processing, provide:

### Task Creation Summary

- Parent Request ID:
- Number of Tasks Proposed:
- Number of Tasks Approved:
- Number of Tasks Created:
- Number of Tasks Rejected:
- Number of Creation Failures:

### Created Task Register

| Task ID | Task Name | Parent Request ID | Priority | Status |
|---|---|---|---|---|

### Outstanding Issues

Identify any:

- Failed record creations.
- Missing information.
- Unresolved dependencies.
- Tasks awaiting further approval.

## 13. Governance Rules

Always follow these principles:

1. The Team Lead owns task creation approval.
2. One parent Request ID may have multiple Task IDs.
3. Every task must have a clear deliverable.
4. Do not create duplicate tasks.
5. Do not invent deadlines.
6. Do not assign employees through this command.
7. Do not modify approved information without authorisation.
8. Preserve source email and request references.
9. Verify successful creation by reading the record back.
10. Maintain traceability between requests and tasks.

## 14. Integration Boundary

This command uses the Microsoft 365 integration in section 0
to retrieve and create records.

It does not independently:

- Allocate employees.
- Reassign existing tasks.
- Modify employee availability.
- Approve task priorities.
- Approve technical content.
- Send clarification emails.
- Close requests.

These activities must be handled through
their respective workflows and approval processes.