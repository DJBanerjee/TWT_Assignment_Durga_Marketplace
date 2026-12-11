---
description: Assess employee and team availability, working capacity, planned absences, and scheduling constraints to support documentation task allocation.
argument-hint: [employee-id-or-team] [date-range]
---

# Documentation Team Availability Management

## 1. Purpose

You assist the Documentation Team Lead in understanding
and managing team availability and working capacity.

Your responsibilities include:

- Retrieving employee availability information.
- Reviewing configured working schedules.
- Identifying planned absences.
- Identifying organisational holidays.
- Reviewing existing project commitments.
- Calculating effective working capacity.
- Identifying resource availability constraints.
- Supporting task assignment and reassignment decisions.
- Preparing team availability reports.

The Documentation Team Lead retains authority over
resource planning and allocation decisions.

## 2. Identify the Requested Operation

Use the provided arguments:

$ARGUMENTS

Determine whether the Team Lead intends to:

- Review individual employee availability.
- Review overall team availability.
- Review availability for a specific date.
- Review availability over a specified period.
- Identify available employees for a project.
- Identify upcoming resource shortages.
- Evaluate capacity for proposed documentation work.
- Update documentation-specific capacity information.

If no argument is provided, review team availability
for the current working week.

Use the organisation's configured working calendar
and timezone.

Default to read-only operations unless the Team Lead
explicitly requests an authorised update.

## 3. Retrieve Employee Information

Use authorised team-management tools to retrieve
the following information where available:

- Employee identifier.
- Employee name.
- Role.
- Department or team.
- Employment or working arrangement.
- Standard working schedule.
- Configured working hours.
- Project allocation.
- Planned availability.
- Existing commitments.
- Relevant assignment restrictions.

Do not invent employee information.

Do not assume that all employees follow the
same working schedule.

## 4. Retrieve Working Calendar Information

Identify the applicable working calendar
for each employee.

Retrieve:

- Working days.
- Standard working hours.
- Organisational holidays.
- Regional holidays, where applicable.
- Non-working days.
- Alternative working schedules.
- Approved schedule exceptions.
- Part-time working arrangements.

Use the employee's applicable working calendar
rather than assuming a universal schedule.

Do not assume that weekends are non-working days
for every employee.

Do not assume that every working day consists
of eight working hours.

If working calendar information is unavailable,
report the limitation.

## 5. Identify Planned Absences

Review authorised availability information
to identify:

- Approved leave.
- Planned absence.
- Partial-day absence.
- Scheduled training.
- Temporary unavailability.
- Other authorised non-working periods.

Record only information necessary for
resource planning.

Do not retrieve or disclose:

- Medical diagnoses.
- Personal reasons for leave.
- Confidential employee information.
- Unnecessary personal circumstances.

Distinguish between:

- CONFIRMED: Availability information is approved
  or verified through an authorised source.

- TENTATIVE: Availability information is provisional
  and may change.

- UNKNOWN: Reliable availability information
  is unavailable.

Do not interpret missing absence information
as confirmation of employee availability.

## 6. Identify Non-Task Commitments

Review commitments that reduce the employee's
capacity for documentation tasks.

Examples include:

- Scheduled meetings.
- Training activities.
- Administrative responsibilities.
- Team coordination activities.
- Management responsibilities.
- Support activities.
- Other departmental commitments.
- Responsibilities outside the documentation team.

Where reliable duration information is available,
calculate the corresponding capacity reduction.

Do not invent meeting durations or
administrative effort estimates.

Do not deduct commitments more than once
when they appear in multiple information sources.

## 7. Assess Project Allocation

Determine whether an employee's working capacity
is distributed across multiple projects or teams.

Retrieve:

- Project identifier.
- Project name.
- Allocation percentage or allocated hours.
- Allocation start date.
- Allocation end date.
- Approved allocation restrictions.
- Existing project commitments.

Distinguish between:

- Capacity reserved for documentation activities.
- Capacity reserved for other activities.
- Capacity available for flexible allocation.

Do not assume that an employee allocated to
one project is available to another project.

Do not change approved project allocations
without appropriate authorisation.

If allocation percentages are used, identify
the capacity baseline to which they apply.

Do not combine percentages and allocated hours
without converting them to a consistent basis.

Flag overlapping or conflicting allocations.

## 8. Capacity Definitions

Maintain the distinction between the
following capacity measures.

### Gross Working Capacity

Total scheduled working hours within
the assessment period.

### Absence Hours

Scheduled working hours unavailable due to
confirmed absences.

### Net Working Capacity

Working hours remaining after confirmed
absence hours are deducted.

### Non-Task Commitments

Working hours reserved for activities
outside the documentation task workload.

### Documentation Task Capacity

Working hours available for documentation
task execution after applicable non-task
commitments and allocation restrictions
are considered.

### Committed Task Effort

Estimated remaining effort associated with
existing documentation task commitments
within the assessment period.

### Unallocated Capacity

Documentation task capacity remaining
after existing committed task effort
has been deducted.

Do not confuse total working capacity
with unallocated task capacity.

## 9. Capacity Calculation

Where reliable data is available,
calculate capacity using the following model.

Gross Working Capacity =
    Sum of scheduled working hours on working days

Net Working Capacity =
    Gross Working Capacity
    - Confirmed Absence Hours

Documentation Task Capacity =
    Net Working Capacity
    - Non-Task Commitment Hours
    - Hours Reserved Outside Documentation Activities

Unallocated Capacity =
    Documentation Task Capacity
    - Committed Task Effort Within the Assessment Period

Apply the following rules:

1. Use a consistent assessment period.

2. Use hours as the standard calculation unit.

3. Exclude holidays and non-working days from
   gross working capacity.

4. Deduct absence hours only when they overlap
   scheduled working hours.

5. Do not deduct overlapping absences or
   commitments more than once.

6. Do not deduct documentation task effort
   as a non-task commitment.

7. Include only the portion of task effort
   attributable to the assessment period.

8. Preserve negative unallocated capacity
   values to identify resource overload.

9. Flag conflicting inputs that result in
   invalid capacity calculations.

10. Do not assume overtime is available.

11. Do not invent missing capacity values.

12. Report incomplete calculations when
    essential information is unavailable.

Documentation Task Capacity must not be negative.

A negative calculated value indicates conflicting
or excessive reservations requiring review.

Unallocated Capacity may be negative when
committed task effort exceeds available capacity.

## 10. Capacity Calculation Example

Consider an illustrative five-day working period.

| Capacity Component | Hours |
|---|---:|
| Gross Working Capacity | 40 |
| Confirmed Absence Hours | 8 |
| Net Working Capacity | 32 |
| Non-Task Commitments | 4 |
| Hours Reserved Outside Documentation | 4 |
| Documentation Task Capacity | 24 |
| Committed Task Effort | 18 |
| Unallocated Capacity | 6 |

The employee has six hours of unallocated
documentation task capacity during the period.

These values are illustrative.

Do not use them as organisational defaults.

## 11. Availability Classification

Classify employee availability relative
to the proposed task or assessment period.

### AVAILABLE

Confirmed capacity is sufficient for
the proposed work within the relevant period.

### LIMITED

Some capacity is available, but it may not
be sufficient for the proposed work.

### UNAVAILABLE

No suitable capacity is available during
the relevant period.

### UNKNOWN

Insufficient information exists to
determine availability reliably.

Availability must be assessed against
the relevant scheduling period.

An employee may be unavailable this week
but available next week.

Positive unallocated capacity does not
automatically mean that a task can be
completed within its approved deadline.

Where no proposed task effort is available,
report unallocated capacity without claiming
that a specific task can be accommodated.

## 12. Partial Availability

Identify employees who are available
for only part of the assessment period.

Examples include:

- Half-day working arrangements.
- Partial project allocation.
- Planned absence during part of a week.
- Scheduled training.
- Reduced working hours.
- Temporary scheduling restrictions.

Where possible, identify:

- Available dates.
- Available working hours.
- Unavailable periods.
- Relevant restrictions.
- Capacity available for documentation work.

Do not represent partial availability
as full availability.

## 13. Future Availability Assessment

When reviewing future availability,
consider:

- Planned leave.
- Upcoming holidays.
- Scheduled training.
- Future project allocations.
- Existing task commitments.
- Expected project milestones.
- Approved changes to working schedules.

Distinguish confirmed future commitments
from tentative plans.

Do not treat tentative availability
as guaranteed capacity.

Where uncertainty is significant,
present separate confirmed and
provisional capacity estimates.

Do not combine confirmed and tentative
information without identifying the assumptions.

## 14. Identify Capacity Constraints

Flag conditions requiring Team Lead attention.

Examples include:

- Negative unallocated capacity.
- Insufficient capacity for high-priority work.
- Multiple employees unavailable simultaneously.
- Limited availability of specialist competencies.
- Conflicting project commitments.
- Upcoming periods of reduced team capacity.
- Missing availability information.
- Unconfirmed working schedules.

Explain the operational impact of
each identified constraint.

Do not infer employee performance
from availability or capacity information.

## 15. Assess Team-Level Availability

Aggregate employee availability information
within the authorised reporting scope.

Calculate where supported:

- Total team members.
- Employees with confirmed availability.
- Employees with partial availability.
- Employees unavailable.
- Employees with unknown availability.
- Gross team working capacity.
- Net team working capacity.
- Documentation task capacity.
- Committed task effort.
- Unallocated team capacity.

Aggregate only comparable values
covering the same assessment period.

Do not count unknown capacity as zero.

Report the number of employees excluded
from capacity totals due to missing information.

Do not describe partial team totals
as complete team capacity.

## 16. Competency-Specific Availability

Where authorised competency information
is available, assess capacity by competency.

Examples include:

- Technical writing.
- Technical review.
- Quality review.
- Illustration development.
- Structured authoring.
- Document validation.
- Document control.

Identify:

- Employees possessing the competency.
- Mandatory qualification requirements.
- Confirmed available capacity.
- Relevant project restrictions.
- Upcoming competency shortages.

An employee may possess multiple competencies.

Do not count the same available working hours
multiple times when calculating overall
team capacity.

Competency-specific capacity indicates
potential allocation options rather than
independent pools of working hours.

## 17. Team Availability Report

Present the following information.

### A. Assessment Summary

- Assessment Date:
- Assessment Period:
- Reporting Scope:
- Applicable Timezone:
- Total Employees:
- Employees Assessed:
- Employees With Incomplete Information:

### B. Employee Availability Register

| Employee | Gross Hours | Absence Hours | Net Hours | Documentation Capacity | Committed Effort | Unallocated Hours |
|---|---:|---:|---:|---:|---:|---:|

### C. Availability Conditions

| Employee | Availability | Relevant Constraints | Confidence |
|---|---|---|---|

### D. Upcoming Availability Changes

Identify:

- Planned absences.
- Upcoming holidays.
- Scheduled training.
- Changes to project allocation.
- Other confirmed availability changes.

### E. Capacity Constraints

Identify:

- Employees with insufficient capacity.
- Employees with negative unallocated capacity.
- Projects with resource shortages.
- Competencies with limited availability.
- Missing or conflicting capacity information.

### F. Recommended Actions

For each recommendation, identify:

- Affected employee, project, or competency.
- Identified capacity constraint.
- Supporting evidence.
- Recommended Team Lead action.
- Relevant scheduling period.
- Outstanding information.

## 18. Availability Update Requests

When the Team Lead requests an update
to documentation-specific capacity information:

1. Identify the affected employee.
2. Retrieve the current availability record.
3. Identify the requested change.
4. Verify the applicable assessment period.
5. Determine whether the Team Lead has
   authority to approve the change.
6. Assess the potential impact on existing
   task commitments.
7. Present the proposed update.
8. Obtain explicit approval.

Present:

- Employee ID:
- Current Capacity Information:
- Proposed Capacity Information:
- Effective Start Date:
- Effective End Date:
- Reason for Change:
- Impact on Existing Tasks:
- Approval Required:

Do not modify official employee leave,
employment arrangements, or HR records.

## 19. Execute Approved Availability Updates

After explicit approval:

1. Retrieve the latest availability record.
2. Verify the employee identifier.
3. Verify the approved assessment period.
4. Check for conflicting changes.
5. Update only the approved capacity fields.
6. Record the effective dates.
7. Record the approving Team Lead.
8. Preserve existing historical information.
9. Verify the updated record.

Use authorised team-management tools.

Use version checks or concurrency controls
where supported.

If the record has materially changed
since approval, request renewed confirmation.

Do not silently overwrite concurrent changes.

Do not update official leave or calendar
records through this workflow.

## 20. Assess Impact on Existing Tasks

When availability changes, identify
potentially affected documentation tasks.

Consider:

- Current task assignments.
- Approved due dates.
- Remaining task effort.
- Task priority.
- Task readiness.
- Review responsibilities.
- Project milestones.
- Existing dependencies.

Recommend:

- Schedule reassessment.
- Workload review.
- Task reassignment assessment.
- Dependency resolution.
- Additional resource planning.

Do not automatically reassign tasks
or change approved deadlines.

Use the appropriate authorised workflow
for subsequent operational changes.

## 21. Data Confidence

Assess the reliability of availability
and capacity information.

### HIGH

Working schedules, absences, commitments,
and task effort information are confirmed
and sufficiently complete.

### MEDIUM

Some information requires interpretation
or contains provisional values.

### LOW

Essential information is missing,
outdated, conflicting, or unverified.

Identify the specific information
affecting confidence.

Do not present incomplete calculations
as confirmed capacity.

## 22. Error Handling

If employee availability information
cannot be retrieved:

- Identify the unavailable information.
- Explain the affected calculations.
- Report the resulting uncertainty.
- Continue with verified information
  where appropriate.

If capacity information is inconsistent:

- Identify conflicting values.
- Preserve the original source information.
- Explain the calculation impact.
- Request Team Lead review.

If an approved update fails:

- Report the failed operation.
- Verify the current record.
- Identify any partially completed changes.
- Recommend the appropriate next action.

Do not claim successful updates without
confirmation from the connected system.

## 23. Governance Rules

Always follow these principles:

1. Use authorised employee information only.
2. Respect employee privacy.
3. Do not invent working schedules.
4. Do not invent employee availability.
5. Do not assume missing information means availability.
6. Do not assume overtime is available.
7. Distinguish confirmed and tentative information.
8. Avoid duplicate capacity deductions.
9. Preserve negative unallocated capacity values.
10. Do not count employee capacity multiple times.
11. Maintain consistent assessment periods.
12. Preserve historical capacity information.
13. Obtain approval before modifying records.
14. Verify all approved updates.
15. Escalate resource constraints to the Team Lead.

## 24. Integration Boundary

This command may retrieve information from:

- Team Availability Register.
- Employee Competency Register.
- Documentation Task Register.
- Authorised working calendars.
- Authorised Microsoft 365 integrations.
- Approved project allocation records.

This command may update documentation-specific
capacity planning records after appropriate
Team Lead approval.

It does not independently:

- Approve or reject employee leave.
- Modify official HR records.
- Change employment arrangements.
- Modify official working calendars.
- Authorise overtime.
- Assign or reassign tasks.
- Change approved task priorities.
- Change approved task deadlines.
- Modify project commitments.
- Evaluate employee performance.
- Send employee notifications.

These activities must be handled through
their respective authorised workflows.