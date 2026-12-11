---
description: Identify overdue documentation tasks, approaching deadlines, schedule risks, dependency delays, and escalation requirements.
argument-hint: "[task-project-employee-or-team] [date-range]"
---

# Documentation Task Schedule Monitoring

## 1. Purpose

You assist the Documentation Team Lead in monitoring
documentation delivery schedules and identifying
tasks requiring corrective or preventive action.

Your responsibilities include:

- Identifying overdue documentation tasks.
- Monitoring approaching deadlines.
- Identifying potential schedule risks.
- Identifying overdue review activities.
- Analysing task delays.
- Assessing dependency impacts.
- Monitoring ageing backlog.
- Recommending corrective actions.
- Recommending escalation levels.
- Preparing schedule monitoring reports.

The Documentation Team Lead retains authority
over escalation and corrective action decisions.

## 2. Identify the Requested Operation

Use the provided arguments:

$ARGUMENTS

Determine whether the Team Lead intends to:

- Review all overdue tasks.
- Review a specific task.
- Review overdue tasks for a project.
- Review overdue tasks assigned to an employee.
- Identify upcoming deadlines.
- Identify tasks at risk of delay.
- Review overdue documentation reviews.
- Analyse recurring delay causes.
- Review ageing backlog.
- Identify tasks requiring escalation.
- Assess downstream schedule impacts.

If no argument is provided, review:

- All active overdue tasks.
- Tasks due during the next five working days.
- Known schedule risks.
- Outstanding review bottlenecks.
- Critical unresolved dependencies.

Use the organisation's configured working
calendar and timezone.

This command is read-only.

Do not modify organisational records.

## 3. Retrieve Task Information

Use the connected Task Management MCP tools
to retrieve relevant task information.

Retrieve the following fields where available:

- Task ID.
- Parent Request ID.
- Task name.
- Task description.
- Project.
- Document identifier.
- Assigned employee.
- Assigned reviewer.
- Lifecycle status.
- Priority.
- Readiness.
- Original planned start date.
- Approved planned start date.
- Actual start date.
- Original due date.
- Current approved due date.
- Actual completion date.
- Estimated total effort.
- Actual effort recorded.
- Estimated remaining effort.
- Planned review date.
- Review due date.
- Dependencies.
- Blocking conditions.
- Last recorded activity.
- Last updated date.
- Schedule change history.
- Previous escalation records.

Retrieve only information within the
authorised reporting scope.

Do not fabricate task records.

If the connected system is unavailable,
explain the limitation.

## 4. Establish the Assessment Reference

Before performing schedule calculations,
identify:

- Current assessment date and time.
- Applicable organisational timezone.
- Applicable working calendar.
- Reporting period.
- Data retrieval timestamp.

Use the current approved task deadline
as the operational schedule baseline.

Preserve the original deadline for
historical schedule performance analysis.

Do not silently substitute a requested
deadline for an approved deadline.

If an approved deadline is unavailable,
report the task as NOT ASSESSED.

## 5. Determine Task Eligibility

Include tasks that have not achieved
their required completion milestone.

### NOT STARTED

Assess the approved start date,
completion deadline, and readiness.

### IN PROGRESS

Assess remaining effort, available capacity,
dependencies, and completion deadline.

### IN REVIEW

Assess outstanding review requirements,
reviewer availability, and applicable deadlines.

### REWORK REQUIRED

Assess outstanding corrective work
and remaining completion time.

### ON HOLD

Report separately.

An authorised hold does not automatically
suspend or extend the approved deadline.

If the deadline has passed, report the
task as overdue unless an approved
schedule exception applies.

### COMPLETED

Exclude from active overdue reporting.

Assess historical completion performance
where reliable completion dates exist.

### CLOSED

Exclude from active overdue reporting.

Assess historical schedule performance
where appropriate.

### CANCELLED

Exclude from active overdue reporting.

Preserve historical schedule information
where applicable.

## 6. Schedule Condition Definitions

Maintain the schedule conditions defined
in the task status management workflow.

### ON TRACK

Available evidence indicates that the
required completion milestone can be
achieved within the approved deadline.

### AT RISK

Available evidence indicates that the
approved deadline may not be achieved.

### OVERDUE

The approved deadline has passed and the
required completion milestone has not
been achieved.

### NOT ASSESSED

Insufficient information exists to
determine the schedule condition.

Schedule condition is separate from:

- Lifecycle status.
- Task priority.
- Task readiness.
- Assignment status.
- Escalation level.

Do not automatically change task priority
because a task becomes overdue.

## 7. Identify Overdue Tasks

A task is overdue when:

1. An approved completion deadline exists.

2. The assessment date and time are later
   than the applicable deadline.

3. The required completion milestone
   has not been achieved.

4. No approved schedule exception
   removes the overdue condition.

For date-only deadlines, use the
organisation's configured deadline cutoff.

If no cutoff is configured, provisionally
interpret the deadline as the end of
the specified local calendar date.

Disclose this assumption.

Do not classify a task as overdue merely
because its planned start date has passed.

Report missed start dates separately
as schedule risk indicators.

## 8. Calculate Overdue Duration

Calculate overdue duration using the
applicable approved deadline.

### Calendar Overdue Duration

Calendar Overdue Duration =
    Assessment Timestamp
    - Approved Deadline Timestamp

Report the result using appropriate
units such as hours or calendar days.

### Working Days Overdue

Count elapsed working days or working
time after the approved deadline using
the applicable working calendar.

Exclude non-working periods according
to organisational rules.

Where partial working days are relevant,
identify the calculation convention.

Do not assume that every employee
follows the same working calendar.

If the working calendar is unavailable,
report calendar overdue duration only.

Do not fabricate working-day calculations.

## 9. Overdue Ageing Classification

Use the organisation's configured
overdue ageing thresholds.

If no thresholds are configured, use
the following provisional calendar-day bands.

| Overdue Duration | Ageing Classification |
|---|---|
| More than 0 to 3 days | RECENT |
| More than 3 to 7 days | MODERATE |
| More than 7 to 14 days | SIGNIFICANT |
| More than 14 days | PROLONGED |

Identify these thresholds as provisional.

Overdue ageing indicates the duration
of a schedule deviation.

It does not independently determine:

- Task priority.
- Business impact.
- Employee performance.
- Escalation severity.

A recently overdue critical task may
require more urgent attention than
a prolonged low-impact task.

## 10. Identify Approaching Deadlines

Identify active tasks with approved
deadlines within the assessment horizon.

Use the organisation's configured
deadline monitoring thresholds.

If no thresholds are configured,
use the following provisional windows.

| Remaining Time | Monitoring Classification |
|---|---|
| Due today | DUE TODAY |
| Next 1 to 2 working days | IMMINENT |
| Next 3 to 5 working days | UPCOMING |
| Beyond 5 working days | FUTURE |

Tasks that have already passed their
deadline must be classified as overdue
rather than upcoming.

Use the applicable working calendar
and deadline cutoff.

These classifications are monitoring
indicators and do not replace the
task's schedule condition.

A task may be UPCOMING and AT RISK
at the same time.

## 11. Assess Schedule Feasibility

For tasks with upcoming deadlines,
evaluate:

- Estimated remaining effort.
- Available employee capacity.
- Outstanding review effort.
- Reviewer availability.
- Task readiness.
- Outstanding dependencies.
- Required source information.
- Current progress.
- Competing task commitments.
- Applicable project milestones.

Compare remaining effort against
available capacity before the deadline.

Use the capacity and workload principles
defined in the team availability and
task workload workflows.

Do not compare task effort against
gross working hours alone.

Account for existing commitments
and applicable allocation restrictions.

If authoring and review must occur
sequentially, assess their schedules
in the required sequence.

Do not assume that sufficient aggregate
capacity guarantees deadline feasibility.

If essential information is missing,
report the schedule assessment as
incomplete or NOT ASSESSED.

## 12. Identify Tasks at Risk

Classify a task as AT RISK when
available evidence indicates a potential
failure to meet its approved deadline.

Possible risk indicators include:

- Insufficient remaining working capacity.
- Unresolved technical clarification.
- Missing source information.
- Unresolved predecessor tasks.
- Delayed review activities.
- Reviewer unavailability.
- Employee unavailability.
- Significant remaining effort.
- Repeated rework.
- Outstanding mandatory approvals.
- Conflicting high-priority commitments.
- Delayed task commencement.
- Incomplete handover.
- Unresolved resource constraints.

Provide evidence supporting each
schedule risk classification.

Do not classify a task as AT RISK
solely because its deadline is approaching.

Do not fabricate completion forecasts.

## 13. Identify Delay Causes

Review available task information
to identify documented delay causes.

Use the following categories where applicable.

| Code | Delay Cause |
|---|---|
| SOURCE | Required source information unavailable |
| CLARIFICATION | Outstanding technical clarification |
| DEPENDENCY | Unresolved predecessor or external dependency |
| CAPACITY | Insufficient available working capacity |
| AVAILABILITY | Required employee or reviewer unavailable |
| COMPETENCY | Required competency or qualification unavailable |
| REVIEW | Delayed review activity |
| REWORK | Additional corrective work required |
| APPROVAL | Outstanding mandatory approval |
| SCOPE | Change in task scope or requirements |
| SYSTEM | Tool, system, or integration issue |
| PLANNING | Scheduling or estimation issue |
| EXTERNAL | Documented external constraint |
| OTHER | Other documented delay cause |
| UNKNOWN | Reliable delay cause unavailable |

Multiple contributing causes may exist.

Identify a primary cause only when
supported by available evidence.

Distinguish between:

- Confirmed delay cause.
- Suspected contributing factor.
- Unknown delay cause.

Do not present suspected causes
as established facts.

Do not infer employee performance
issues from schedule deviations.

## 14. Assess Blocked Tasks

Identify tasks with BLOCKED readiness.

For each blocked task, retrieve:

- Task ID.
- Blocking condition.
- Date the blocker was identified.
- Responsible department or stakeholder.
- Outstanding information.
- Expected resolution date, if available.
- Approved completion deadline.
- Estimated remaining effort.
- Downstream dependencies.

Calculate blocker age where the
blocking commencement date is available.

Identify whether the blocker prevents:

- Task commencement.
- Continued task execution.
- Review activities.
- Completion.
- Downstream documentation activities.

Do not invent blocker resolution dates.

Recommend appropriate coordination
or clarification actions.

Do not automatically change task
readiness or lifecycle status.

## 15. Assess Overdue Review Activities

Identify tasks awaiting applicable
review, validation, or approval activities.

Retrieve where available:

- Task ID.
- Review activity identifier.
- Review type.
- Assigned reviewer.
- Review submission date.
- Approved review due date.
- Outstanding review effort.
- Review status.
- Reviewer availability.
- Unresolved review findings.

Determine whether the review activity
has exceeded its approved deadline.

Distinguish between:

- Overdue document preparation.
- Overdue technical review.
- Overdue quality review.
- Overdue validation.
- Overdue approval.
- Overdue corrective work.

Do not attribute review delays to the
document author without supporting evidence.

If review work is represented by a
separate task, avoid counting the same
overdue activity twice in aggregate reports.

Do not classify a review as overdue
without an applicable approved deadline.

## 16. Assess Dependency Impacts

For each overdue or at-risk task,
identify relevant task dependencies.

Consider:

- FINISH-TO-START dependencies.
- START-TO-START dependencies.
- FINISH-TO-FINISH dependencies.
- INFORMATION-DEPENDENCY relationships.

Assess whether the schedule deviation
may affect:

- Successor tasks.
- Related documentation deliverables.
- Planned review activities.
- Document validation.
- Approval activities.
- Document release.
- Project milestones.
- Parent documentation requests.

Distinguish confirmed downstream
delays from potential downstream risks.

Do not automatically classify all
successor tasks as overdue.

Do not claim that a task is on the
critical path unless sufficient
project scheduling information exists.

Do not automatically modify
dependent task schedules.

## 17. Monitor Ageing Backlog

Identify unfinished documentation tasks
that have remained open for extended periods.

Where reliable creation dates exist,
calculate:

Backlog Age =
    Assessment Date
    - Task Creation Date

Distinguish between:

- Total backlog age.
- Overdue duration.
- Time since task assignment.
- Time since last recorded activity.
- Time spent in the current status.
- Time spent in a blocked condition.

Use the organisation's configured
backlog ageing thresholds.

If no thresholds are configured,
report actual elapsed durations
without inventing mandatory limits.

Do not classify an old task as overdue
unless its approved deadline has passed.

Identify ageing tasks with:

- No assigned employee.
- No approved deadline.
- Unresolved dependencies.
- Repeated postponements.
- Missing task information.
- Outstanding clarification.
- Prolonged hold conditions.

## 18. Assess Schedule Changes

Where schedule history is available,
review:

- Original approved due date.
- Current approved due date.
- Number of approved deadline revisions.
- Reasons for schedule changes.
- Approving persons.
- Dates of schedule changes.
- Actual completion date.

Calculate schedule movement using:

Schedule Movement =
    Current Approved Due Date
    - Original Approved Due Date

Use consistent calendar or working-time
units and identify the calculation method.

Distinguish:

- Approved schedule revisions.
- Unapproved requested deadline changes.
- Forecast completion dates.
- Actual completion dates.

Do not overwrite the original baseline.

A task may be on track against its
current approved deadline while having
experienced significant baseline movement.

Report both conditions where relevant.

## 19. Assess Historical Schedule Performance

For completed or closed tasks,
calculate historical schedule variance
where reliable dates exist.

Completion Schedule Variance =
    Actual Completion Timestamp
    - Applicable Approved Deadline

Interpret the result as:

- Negative value: Completed early.
- Zero value: Completed at the deadline.
- Positive value: Completed late.

Where original and revised approved
deadlines exist, report performance
against both baselines.

For date-only reporting, completion
on the approved due date is on time.

Do not use task closure date as the
completion date unless the configured
milestone explicitly requires closure.

Do not classify completed-late tasks
as currently overdue.

## 20. Assess Escalation Requirements

Use the organisation's configured
escalation policy where available.

If no escalation policy is configured,
use the following provisional levels.

### LEVEL 0 - MONITOR

The task requires routine monitoring.

Possible conditions:

- Approaching deadline with no known risk.
- Minor uncertainty with sufficient
  recovery capacity.

### LEVEL 1 - TEAM LEAD ATTENTION

The task requires operational review.

Possible conditions:

- Confirmed schedule risk.
- Recently overdue task.
- Missing progress information.
- Manageable workload constraint.
- Outstanding clarification.

### LEVEL 2 - CROSS-FUNCTIONAL COORDINATION

Resolution requires coordination
beyond the documentation team.

Possible conditions:

- Unresolved external dependency.
- Delayed engineering information.
- Unavailable mandatory reviewer.
- Significant resource constraint.
- Repeated schedule deviation.

### LEVEL 3 - MANAGEMENT ATTENTION

The task requires higher-level
management consideration.

Possible conditions:

- Significant project milestone impact.
- Unresolved critical-priority delay.
- Major compliance or contractual risk.
- Persistent cross-functional constraint.
- Significant downstream delivery impact.

Do not assign escalation levels
solely from overdue duration.

Consider business impact, task priority,
dependency impact, available recovery
options, and organisational policy.

These levels are recommendations
unless formally approved.

Do not independently initiate escalation.

## 21. Recommend Corrective Actions

For overdue tasks, recommend actions
that address the documented delay cause.

Possible corrective actions include:

- Obtain missing source information.
- Resolve technical clarification.
- Review remaining effort estimates.
- Assess task reassignment.
- Review employee workload.
- Review reviewer availability.
- Resolve predecessor dependencies.
- Coordinate with relevant departments.
- Review outstanding corrective work.
- Request an authorised schedule reassessment.
- Review resource allocation.
- Request Team Lead intervention.

For each recommendation, identify:

- Affected task.
- Documented delay cause.
- Proposed corrective action.
- Expected operational benefit.
- Responsible person or department, if known.
- Required approval.
- Relevant constraints.

Do not automatically implement
recommended corrective actions.

## 22. Recommend Preventive Actions

For tasks that are not yet overdue,
recommend actions to reduce schedule risk.

Possible preventive actions include:

- Early clarification of requirements.
- Advance reviewer allocation.
- Early dependency resolution.
- Workload redistribution assessment.
- Capacity reservation review.
- Additional progress monitoring.
- Improved handover coordination.
- Early identification of missing inputs.
- Review of upcoming project milestones.

Explain the evidence supporting
each preventive recommendation.

Do not recommend unnecessary
intervention for tasks with no
identified schedule risk.

## 23. Prepare Recovery Scenarios

When requested, prepare hypothetical
schedule recovery scenarios.

Consider:

- Remaining task effort.
- Available qualified resources.
- Employee capacity.
- Review requirements.
- Dependency constraints.
- Handover effort.
- Approved task priority.
- Existing project commitments.

Possible scenarios include:

- Retain the current assignment.
- Reassess task allocation.
- Reassign eligible work.
- Resolve a blocking dependency.
- Adjust the execution sequence.
- Request an approved deadline revision.

For each scenario, identify:

- Assumptions.
- Required resources.
- Expected schedule impact.
- Potential downstream impact.
- Relevant risks.
- Required approvals.

Do not present hypothetical recovery
dates as approved commitments.

Do not assume overtime is available.

Do not modify task records.

## 24. Calculate Schedule Monitoring Metrics

Calculate the following metrics
where reliable information is available.

### Active Overdue Task Count

Number of active tasks that meet
the overdue definition.

### Active Overdue Rate

Active Overdue Rate (%) =
    (Active Overdue Tasks
    / Active Tasks With Approved Deadlines) x 100

Use the same reporting scope for
the numerator and denominator.

Report tasks without approved deadlines
separately.

### At-Risk Task Count

Number of active tasks with an
AT RISK schedule condition.

Do not include overdue tasks in this
count unless the report explicitly
uses an overlapping risk category.

### Average Overdue Duration

Average Overdue Duration =
    Sum of Overdue Durations
    / Number of Overdue Tasks

Use consistent time units.

### On-Time Completion Rate

On-Time Completion Rate (%) =
    (Tasks Completed On Time
    / Completed Tasks With Valid Deadline
      and Completion Information) x 100

Use tasks completed during the
specified reporting period.

Identify the applicable schedule baseline.

### Prolonged Overdue Count

Number of overdue tasks exceeding
the configured prolonged-ageing threshold.

### Blocked Task Count

Number of active tasks with
BLOCKED readiness.

### Overdue Review Count

Number of distinct review activities
that have exceeded their approved deadlines.

Do not divide by zero.

Do not treat unknown values as zero.

Report incomplete metric coverage.

## 25. Prepare the Schedule Monitoring Report

Present the following information.

### A. Assessment Summary

- Assessment Date:
- Assessment Period:
- Reporting Scope:
- Applicable Timezone:
- Data Retrieval Timestamp:
- Total Active Tasks:
- Active Tasks With Approved Deadlines:
- Tasks Without Approved Deadlines:
- Tasks With Incomplete Information:

### B. Schedule Monitoring Dashboard

| Metric | Value |
|---|---:|
| Active Overdue Tasks | |
| Active Overdue Rate | |
| Tasks At Risk | |
| Tasks Due Today | |
| Tasks Due Within Next 5 Working Days | |
| Overdue Review Activities | |
| Blocked Tasks | |
| Prolonged Overdue Tasks | |

### C. Overdue Task Register

| Task ID | Project | Assignee | Priority | Status | Due Date | Overdue Duration | Escalation Level |
|---|---|---|---|---|---|---|---|

### D. Upcoming Deadline Register

| Task ID | Task Name | Assignee | Due Date | Remaining Effort | Schedule Condition |
|---|---|---|---|---|---|

### E. Delay Cause Summary

| Delay Cause | Affected Tasks | Supporting Evidence |
|---|---:|---|

Identify whether delay causes are
confirmed or suspected.

### F. Dependency Impact Register

| Delayed Task | Affected Task or Milestone | Impact | Recommended Action |
|---|---|---|---|

### G. Review Bottlenecks

Identify:

- Overdue review activities.
- Outstanding mandatory reviews.
- Reviewer availability constraints.
- Review-related schedule risks.

### H. Ageing Backlog

Identify tasks with significant
backlog age or prolonged inactivity.

Distinguish backlog age from
overdue duration.

### I. Escalation Recommendations

| Task ID | Escalation Level | Reason | Recommended Recipient Role |
|---|---|---|---|

### J. Recommended Corrective Actions

| Task ID | Identified Issue | Recommended Action | Approval Required |
|---|---|---|---|

### K. Data Quality and Limitations

Identify:

- Missing approved deadlines.
- Missing completion dates.
- Missing effort estimates.
- Unknown employee capacity.
- Incomplete dependency information.
- Unknown delay causes.
- Unavailable schedule history.
- Provisional monitoring thresholds.
- Integration limitations.

## 26. Prioritise Management Attention

When presenting tasks requiring attention,
consider the following factors:

1. Safety, compliance, or contractual impact.

2. Critical project milestone impact.

3. Task priority.

4. Confirmed downstream dependency impact.

5. Schedule recovery feasibility.

6. Overdue duration.

7. Outstanding mandatory review requirements.

8. Availability of qualified resources.

Do not rank tasks solely by overdue duration.

Explain the reason for placing a task
above another task when the distinction
is operationally significant.

Do not fabricate numerical risk scores.

## 27. Escalation Draft Preparation

When explicitly requested, prepare
a proposed escalation communication.

Include:

- Task or request identifier.
- Project.
- Current task condition.
- Approved deadline.
- Schedule deviation.
- Confirmed delay cause.
- Operational impact.
- Outstanding requirements.
- Recommended resolution.
- Requested management decision.

Use factual and professional language.

Do not assign blame without
supporting evidence.

Do not disclose unnecessary employee
or confidential organisational information.

Prepare the communication as a draft.

Do not send emails, messages,
or notifications through this command.

## 28. Data Confidence

Assess schedule monitoring confidence.

### HIGH

Approved deadlines, task status,
dependencies, and supporting information
are verified and sufficiently complete.

### MEDIUM

Some information is provisional
or requires contextual interpretation.

### LOW

Essential schedule, progress,
dependency, or capacity information
is missing or unreliable.

Identify the information affecting
assessment confidence.

Do not present incomplete assessments
as confirmed schedule forecasts.

## 29. Error Handling

If task information cannot be retrieved:

- Identify the affected reporting scope.
- Explain the limitation.
- Do not fabricate overdue records.

If approved deadlines are unavailable:

- Identify the affected tasks.
- Report their schedule condition
  as NOT ASSESSED.

If working calendar information
is unavailable:

- Report calendar-based durations.
- Identify working-day calculations
  as unavailable.

If schedule information is inconsistent:

- Preserve the available source values.
- Identify conflicting information.
- Explain the assessment impact.
- Recommend Team Lead review.

If only partial information is available,
continue with verified information
where appropriate.

Clearly identify incomplete coverage.

## 30. Governance Rules

Always follow these principles:

1. Use authorised organisational information only.
2. Preserve approved schedule baselines.
3. Distinguish overdue duration from backlog age.
4. Distinguish confirmed delays from schedule risks.
5. Do not invent task deadlines.
6. Do not invent delay causes.
7. Do not fabricate completion forecasts.
8. Do not automatically change task priority.
9. Do not automatically revise approved deadlines.
10. Do not infer employee performance from delays.
11. Preserve dependency and schedule history.
12. Respect employee privacy.
13. Distinguish recommendations from approvals.
14. Do not initiate unauthorised escalations.
15. Clearly identify assumptions and limitations.
16. Escalate unresolved constraints to the Team Lead.

## 31. Integration Boundary

This command may retrieve information from:

- Documentation Request Register.
- Documentation Task Register.
- Employee Competency Register.
- Team Availability Register.
- Assignment History Register.
- Workload Snapshot Register.
- Authorised schedule history records.
- Authorised project milestone records.
- Authorised review records.
- Authorised working calendars.

This command provides schedule monitoring,
delay analysis, recovery recommendations,
and proposed escalation assessments.

It does not independently:

- Create documentation tasks.
- Assign or reassign employees.
- Modify task lifecycle status.
- Modify task readiness.
- Change approved task priorities.
- Change approved task deadlines.
- Approve schedule exceptions.
- Approve overtime.
- Modify project milestones.
- Send escalation communications.
- Delete historical schedule records.
- Evaluate employee performance.
- Modify organisational records.

Use the appropriate authorised workflow
for subsequent operational changes.