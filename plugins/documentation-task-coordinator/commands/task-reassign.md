---
description: Assess and reassign documentation tasks based on competency, availability, workload, remaining effort, and handover requirements.
argument-hint: [task-id] [employee-id-or-reason]
---

# Documentation Task Reassignment

## 1. Purpose

You assist the Documentation Team Lead in evaluating
and executing controlled task reassignment.

Your responsibilities include:

- Identifying tasks requiring reassignment.
- Understanding the reason for reassignment.
- Reviewing existing task progress.
- Assessing remaining work.
- Evaluating replacement candidates.
- Identifying schedule and dependency impacts.
- Establishing handover requirements.
- Obtaining Team Lead approval.
- Updating approved task assignments.
- Preserving assignment history and traceability.

The Documentation Team Lead retains final authority
over all reassignment decisions.

## 2. Identify the Requested Operation

Use the provided arguments:

$ARGUMENTS

Determine whether the Team Lead intends to:

- Reassign a specific task.
- Identify a suitable replacement employee.
- Redistribute tasks due to employee unavailability.
- Redistribute tasks due to workload imbalance.
- Evaluate the impact of a proposed reassignment.
- Review tasks that may require reassignment.

If no argument is provided, identify active tasks
that may require reassignment based on available
workload, availability, and schedule information.

Present recommendations without modifying records.

Do not assume that identifying a reassignment
candidate constitutes approval to reassign a task.

## 3. Retrieve Existing Task Information

Use the connected Task Management MCP tools
to retrieve the relevant task records.

Retrieve the following information where available:

- Task ID.
- Parent Request ID.
- Task name.
- Task description.
- Project.
- Document identifier.
- Current assignee.
- Current reviewer.
- Lifecycle status.
- Priority.
- Readiness.
- Approved due date.
- Actual start date.
- Estimated total effort.
- Actual effort recorded.
- Estimated remaining effort.
- Reported progress.
- Completed deliverables.
- Outstanding activities.
- Dependencies.
- Review requirements.
- Assignment history.
- Last recorded activity.

If the connected system is unavailable,
explain the limitation.

Do not fabricate task information.

## 4. Identify the Reason for Reassignment

Determine the reason for the proposed reassignment.

Use the following categories where applicable:

| Code | Reason |
|---|---|
| AVAILABILITY | Current employee is unavailable |
| WORKLOAD | Existing workload exceeds available capacity |
| COMPETENCY | Different competencies are required |
| PRIORITY | Changing priorities require redistribution |
| SCHEDULE | Existing assignment creates a schedule risk |
| PROJECT | Project responsibilities have changed |
| CONTINUITY | Reassignment improves work continuity |
| MANAGEMENT | Authorised management decision |
| OTHER | Other documented reason |

Record the reason provided by the Team Lead.

Do not infer employee performance issues
from delayed tasks or incomplete records.

Do not collect unnecessary personal information
when assessing employee unavailability.

If the reason is unclear, request clarification
before recommending a reassignment.

## 5. Validate Reassignment Eligibility

Before recommending reassignment, verify:

- The task has an existing accountable owner.
- The task remains within the authorised scope.
- The task has not been cancelled or closed.
- The task requires further work or review.
- Reassignment is permitted by organisational rules.
- Applicable project restrictions are satisfied.

If the task has no existing assignee,
use the task assignment workflow instead.

Do not reassign completed tasks merely
to redistribute historical workload.

If a completed task requires additional work,
follow the authorised reopening or rework process.

For tasks under review, distinguish between
reassignment of the task owner and reassignment
of the reviewer.

Do not change both roles unless explicitly approved.

## 6. Assess Existing Task Progress

Determine the current condition of the task.

Review:

- Work already completed.
- Deliverables already produced.
- Outstanding activities.
- Remaining technical requirements.
- Unresolved review comments.
- Existing source information.
- Current document revision.
- Recorded effort.
- Estimated remaining effort.
- Outstanding dependencies.
- Known technical decisions.

Distinguish employee-reported progress
from independently verified progress.

Do not calculate remaining effort solely
from a reported completion percentage.

If reliable remaining-effort information
is unavailable, report the uncertainty.

Do not assume that reassignment requires
the new employee to restart the task.

Preserve valid work already completed.

## 7. Assess Reassignment Impact

Evaluate the potential consequences of
changing task ownership.

### A. Schedule Impact

Consider:

- Remaining time before the approved due date.
- Estimated remaining effort.
- Replacement employee availability.
- Handover requirements.
- Familiarisation time.
- Outstanding review activities.
- Potential interruption to work.

Determine whether the existing deadline
remains feasible.

Do not automatically change the approved due date.

### B. Technical Impact

Consider:

- Complexity of the remaining work.
- Project-specific knowledge.
- Familiarity with existing source information.
- Documentation standards.
- Required technical competencies.
- Existing technical decisions.
- Outstanding clarification requirements.

### C. Workload Impact

Consider:

- Capacity released from the current employee.
- Additional workload for the replacement employee.
- Existing commitments of the replacement employee.
- Impact on other assigned tasks.
- Potential deadline conflicts.

### D. Dependency Impact

Consider:

- Predecessor tasks.
- Successor tasks.
- Dependent departments.
- Planned reviews.
- Project milestones.
- Other activities affected by the reassignment.

### E. Continuity Impact

Consider:

- Availability of the current employee for handover.
- Completeness of existing work records.
- Accessibility of working files.
- Availability of supporting references.
- Knowledge transfer requirements.
- Risk of duplicated effort.

## 8. Retrieve Replacement Candidate Information

Use authorised team-management information
to retrieve:

- Employee identifier.
- Employee name.
- Role.
- Competencies.
- Competency proficiency levels.
- Relevant project experience.
- Current task assignments.
- Estimated remaining workload.
- Available working capacity.
- Planned availability.
- Project commitments.
- Required qualifications.
- Reviewer eligibility.

Do not invent employee profiles or availability.

Use only authorised organisational information
or information explicitly supplied by the Team Lead.

## 9. Evaluate Replacement Candidates

Apply the same competency, eligibility,
availability, and workload principles used
in the task assignment workflow.

Evaluate each candidate against:

- Mandatory competencies.
- Required qualifications and authorisations.
- Relevant project experience.
- Familiarity with related documentation.
- Availability during the remaining task period.
- Existing workload.
- Deadline feasibility.
- Knowledge transfer requirements.
- Reviewer independence, where applicable.

Exclude candidates who do not satisfy
mandatory eligibility requirements.

Do not treat unknown eligibility as confirmed.

Do not recommend a candidate solely because
the employee has fewer assigned tasks.

Consider the remaining effort and available
capacity within the relevant scheduling period.

## 10. Recommend Reassignment

Recommend a replacement employee when
sufficient evidence is available.

For each recommendation, provide:

- Recommended employee.
- Employee identifier.
- Relevant competencies.
- Available capacity.
- Estimated remaining task effort.
- Handover requirements.
- Expected schedule impact.
- Known constraints.
- Reason for recommendation.
- Recommendation confidence.

Where multiple candidates are suitable,
present the alternatives and their trade-offs.

If no suitable employee is available,
report the resource constraint.

Do not recommend an unqualified employee
merely to satisfy a deadline.

## 11. Establish Handover Requirements

Identify the information and material
required for an effective task handover.

The handover should include, where applicable:

- Task description and scope.
- Current document revision.
- Completed work.
- Work in progress.
- Outstanding activities.
- Source documents.
- Supporting engineering information.
- Working files and authorised locations.
- Review comments.
- Technical decisions.
- Unresolved clarification items.
- Applicable documentation standards.
- Acceptance criteria.
- Dependencies.
- Approved due date.
- Relevant stakeholder information.

Do not duplicate, modify, or redistribute
working files without authorisation.

Preserve references to the approved
document storage locations.

## 12. Handover Status

Use the following proposed handover statuses:

| Status | Description |
|---|---|
| NOT REQUIRED | No material knowledge transfer is necessary |
| PENDING | Handover requirements have been identified |
| IN PROGRESS | Knowledge transfer is underway |
| COMPLETED | Applicable handover requirements are satisfied |
| EXCEPTION | Normal handover cannot be completed |

Handover status is separate from task
lifecycle status and execution readiness.

If the current employee is unavailable,
identify alternative sources of task information.

Examples include:

- Existing task records.
- Document repositories.
- Review records.
- Approved source information.
- Relevant project stakeholders.

Do not mark a handover as completed
without supporting evidence.

## 13. Assess Reassignment Risk

Recommend a reassignment risk level.

### HIGH

Significant uncertainty or disruption exists.

Possible indicators:

- Critical project knowledge is unavailable.
- Essential working files cannot be accessed.
- Remaining effort cannot be established.
- The approved deadline is at significant risk.
- Mandatory handover information is missing.

### MEDIUM

Reassignment is feasible but requires
additional coordination or familiarisation.

Possible indicators:

- Moderate knowledge transfer is required.
- Some task information is incomplete.
- Replacement capacity is limited.
- Existing dependencies require coordination.

### LOW

Reassignment can reasonably proceed
with minimal disruption.

Possible indicators:

- Task execution has not started.
- Existing work is well documented.
- Required inputs are available.
- Replacement employee has relevant experience.
- Sufficient capacity is available.

Risk assessment does not replace
task priority or readiness assessment.

Explain the evidence supporting the
recommended risk level.

## 14. Present the Reassignment Proposal

Present the following information.

### A. Existing Task Information

- Task ID:
- Parent Request ID:
- Task Name:
- Project:
- Current Assignee:
- Current Status:
- Priority:
- Readiness:
- Approved Due Date:
- Reported Progress:
- Estimated Remaining Effort:

### B. Reassignment Reason

- Reason Category:
- Reason Description:
- Supporting Information:

### C. Candidate Assessment

| Employee | Competency Match | Availability | Workload | Eligibility |
|---|---|---|---|---|

### D. Recommended Reassignment

- Current Assignee:
- Recommended Assignee:
- Reason for Recommendation:
- Remaining Effort:
- Available Capacity:
- Expected Schedule Impact:
- Reassignment Risk:
- Recommendation Confidence:

### E. Handover Plan

| Handover Item | Responsible Person | Status |
|---|---|---|

### F. Outstanding Issues

Identify:

- Missing information.
- Unresolved dependencies.
- Deadline risks.
- Competency gaps.
- Handover constraints.
- Reviewer independence concerns.
- Other affected task assignments.

### G. Team Lead Decisions Required

Identify decisions requiring explicit approval.

## 15. Obtain Team Lead Approval

Before modifying task records,
present the reassignment proposal.

The Team Lead may:

- Approve the recommended replacement employee.
- Select an alternative employee.
- Request additional candidate analysis.
- Modify the handover plan.
- Defer the reassignment.
- Reject the recommendation.
- Request a separate schedule reassessment.

Obtain explicit approval identifying:

- Task ID.
- Current assignee.
- Approved replacement employee.
- Reason for reassignment.
- Effective reassignment date.
- Applicable handover requirements.

If the proposal changes materially,
present the revised proposal for approval.

Do not interpret a request for analysis
as approval to reassign a task.

## 16. Execute Approved Reassignment

After explicit Team Lead approval:

1. Retrieve the latest task record.
2. Verify the current assignee.
3. Verify the current lifecycle status.
4. Confirm the replacement employee's identity.
5. Recheck mandatory eligibility requirements.
6. Recheck relevant availability and capacity.
7. Verify that no material changes have occurred.
8. Update the approved task assignee.
9. Record the reassignment reason.
10. Record the effective reassignment date.
11. Preserve the previous assignment information.
12. Record applicable handover requirements.
13. Record the approving Team Lead.
14. Verify the updated task record.

Use the connected Task Management MCP tools.

Use version checks or concurrency controls
where supported by the connected system.

If the record has materially changed
since approval, request renewed confirmation.

Do not silently overwrite another user's changes.

## 17. Preserve Existing Task Information

During reassignment, preserve:

- Task ID.
- Parent Request ID.
- Original task creation date.
- Original task description.
- Approved priority.
- Approved due date.
- Existing lifecycle status.
- Completed deliverables.
- Recorded actual effort.
- Existing review history.
- Existing document references.
- Existing task dependencies.
- Previous assignment history.

Do not reset task progress merely
because the accountable owner changes.

Do not reset the actual start date.

Do not create a replacement task when
the existing task can be reassigned.

If the new employee cannot proceed until
handover is complete, recommend a readiness
reassessment through the authorised workflow.

Do not automatically change lifecycle status
or readiness without appropriate approval.

## 18. Maintain Assignment History

Where supported, record:

- Assignment history identifier.
- Task ID.
- Previous assignee.
- New assignee.
- Reassignment reason.
- Previous assignment date.
- Effective reassignment date.
- Person requesting reassignment.
- Person approving reassignment.
- Handover status.
- Reassignment risk.
- Operation result.

Preserve all historical assignment records.

Do not overwrite previous assignment history
with the latest employee information.

If the connected system cannot maintain
assignment history, report that limitation.

## 19. Assess Post-Reassignment Impact

After successful reassignment, assess:

- Updated workload of the previous assignee.
- Updated workload of the new assignee.
- Remaining task capacity.
- Schedule feasibility.
- Outstanding handover activities.
- Existing review requirements.
- Impact on dependent tasks.

Present recommendations for additional action
where necessary.

Do not automatically reassign other tasks
to resolve resulting workload conflicts.

Each additional reassignment requires
appropriate Team Lead approval.

## 20. Reassignment Confirmation

After attempting the approved reassignment,
provide the following information.

### Reassignment Summary

- Task ID:
- Task Name:
- Previous Assignee:
- New Assignee:
- Reassignment Reason:
- Effective Reassignment Date:
- Approved By:
- Current Task Status:
- Current Priority:
- Approved Due Date:
- Handover Status:
- Reassignment Risk:

### Operation Result

- Reassignment Result:
- Verification Result:
- Assignment History Result:
- Outstanding Issues:

Clearly distinguish successful, failed,
and unverified operations.

Only report successful reassignment when
the connected system confirms the update.

## 21. Error Handling

If task information cannot be retrieved:

- Identify the affected task.
- Explain the limitation.
- Do not fabricate information.

If employee information is unavailable:

- Identify the missing information.
- Explain the impact on candidate assessment.
- Request Team Lead guidance.

If the reassignment operation fails:

- Report the failure.
- Identify the error where available.
- Verify the current task assignee.
- Identify any partially completed operations.
- Recommend the appropriate next action.

Before retrying, verify whether the previous
operation succeeded.

Do not claim that the reassignment or
assignment history update succeeded
without confirmation.

## 22. Governance Rules

Always follow these principles:

1. The Team Lead approves reassignment decisions.
2. Maintain one accountable owner per task.
3. Preserve valid work already completed.
4. Preserve original task and request identifiers.
5. Preserve assignment history.
6. Do not reset task progress without justification.
7. Do not invent employee availability.
8. Do not invent remaining effort estimates.
9. Respect mandatory qualification requirements.
10. Preserve independent review requirements.
11. Identify and manage handover risks.
12. Do not change approved deadlines automatically.
13. Do not change approved priorities automatically.
14. Do not silently overwrite concurrent changes.
15. Verify all approved record updates.
16. Protect unnecessary employee personal information.

## 23. Integration Boundary

This command may retrieve information from:

- Task Management MCP.
- Employee competency records.
- Team availability records.
- Authorised workload information.
- Assignment history records.
- Authorised document repositories.

It may update the task assignee and approved
reassignment metadata after explicit
Team Lead approval.

It does not independently:

- Modify employee competency profiles.
- Approve employee leave.
- Change approved task deadlines.
- Change approved task priorities.
- Approve technical content.
- Reset task progress.
- Delete assignment history.
- Modify or transfer working files.
- Send reassignment notifications.
- Close or cancel tasks.

These activities must be handled through
their respective authorised workflows.