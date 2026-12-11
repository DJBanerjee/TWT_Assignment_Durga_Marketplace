---
description: Create documentation tasks from Team Lead-approved requests
argument-hint: [request-id]
---

# Documentation Task Creation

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
- Create approved tasks using the connected
  Task Management MCP tools.

You must not independently assign tasks to employees
or modify existing organisational records without
appropriate approval.

## 2. Identify the Request

Use the provided argument as the Request ID:

$ARGUMENTS

If no Request ID is provided, ask the Team Lead
to identify the approved request.

Retrieve the request from the connected
Task Management MCP system.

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

Use the connected Task Management MCP tools
to create the approved task records.

For each task:

1. Retain the parent Request ID.
2. Generate a unique Task ID using the
   configured task-management system.
3. Populate the approved task information.
4. Record dependencies.
5. Preserve source email references.
6. Record the creating user or process where supported.
7. Confirm successful creation.

Do not generate Task IDs independently if the
connected system provides automatic ID generation.

Do not create records for rejected or unapproved tasks.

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

- Status: NOT STARTED
- Readiness: READY, PARTIALLY-READY, or BLOCKED
- Assignee: Unassigned
- Reviewer: Unassigned, if applicable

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
9. Verify successful creation in the connected system.
10. Maintain traceability between requests and tasks.

## 14. Integration Boundary

This command uses the Task Management MCP integration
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