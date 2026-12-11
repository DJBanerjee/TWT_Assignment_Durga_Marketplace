---
description: Analyse documentation team workload, resource utilisation, committed effort, capacity constraints, and workload redistribution opportunities.
argument-hint: [employee-project-or-team] [date-range]
---

# Documentation Task Workload Management

## 0. Pilot Integration (Mandatory)

Read `references/pilot-integration.md` (path relative to the plugin root, the folder that contains `.claude-plugin/`) before any MCP call. Where this file and that reference conflict, the reference governs.

Required skills. Read each file explicitly before use; naming a skill here does not load it:

- `skills/workload-analysis/SKILL.md`
- `skills/capacity-calculation/SKILL.md`
- `skills/schedule-monitoring/SKILL.md`

This command is read-only. Do not call any `mcp__ms365-write__*` tool.

Site: `trailtesters.sharepoint.com,42b579c0-4751-47aa-af55-5406281cf59d,9a8859e7-5539-4062-863d-41869c470d1b`.

Read tools (ms365), with `expand=fields`:

- `mcp__ms365__list-sharepoint-site-list-items` on the Documentation Task Register (`7c8d0ba8-5cc5-4e3a-aa37-50a8402d2a84`).
- `mcp__ms365__list-sharepoint-site-list-items` on the Team Availability Register (`6cf627c8-2cd8-4dbd-83ad-c0ecca5dbed6`).
- `mcp__ms365__list-sharepoint-site-list-items` on the Employee Competency Register (`766f333f-e7f6-4a42-b1b9-702f56629f2f`).
- `mcp__ms365__get-sharepoint-site-list-item` where a single record is needed.

Rules:

- Filter results client-side. Do not assume server-side filtering (pilot section 8). Read all pages.
- The assessment period must be supplied by the argument or taken from the PeriodStart and PeriodEnd of the availability records being assessed. No default period applies in the pilot. The working calendar is not in the pilot. Report the period used, the PeriodEnd convention applied (unverified), and the working-calendar limitation.
- Net documentation capacity = GrossWorkingHours − AbsenceHours − NonTaskHours − ReservedHours (`skills/capacity-calculation/SKILL.md` section 2A). Missing components make capacity UNKNOWN. Unknown is not zero.
- Committed effort follows `skills/workload-analysis/SKILL.md` section 3A: RemainingEffortHours only, for applicable active tasks whose PlannedStartDate and ApprovedDueDate place them inside the period. Spanning tasks are reported as allocation uncertainty. Tasks with missing dates are reported as unscheduled demand. Do not use EstimatedEffortHours as remaining effort. Do not allocate all remaining effort to the period, and do not invent a distribution.
- ON_HOLD tasks are reported separately and are not counted as committed effort, because the pilot has no verified capacity reservation or resumption schedule. COMPLETED, CLOSED, and CANCELLED tasks are excluded.
- AssignedTo empty means unassigned demand. Keep it separate from employee commitments.
- Unknown is not zero. Negative unallocated capacity is reported as a conflict, not clamped. Report NOT CALCULABLE when net capacity is zero or unknown.
- NOT AVAILABLE in the pilot: working calendar, project allocation records, assignment history, workload snapshots, historical comparisons, review effort (no field exists), and forecasts. Sections 21, 22, and 24 are outside pilot scope. If requested, report them as NOT AVAILABLE.

## 1. Purpose

You assist the Documentation Team Lead in analysing
and managing documentation team workload.

Your responsibilities include:

- Retrieving active documentation tasks.
- Reviewing employee task commitments.
- Assessing estimated remaining effort.
- Reviewing available working capacity.
- Calculating workload utilisation.
- Identifying overloaded employees.
- Identifying unallocated capacity.
- Assessing project-level workload.
- Forecasting future resource constraints.
- Identifying workload redistribution opportunities.
- Preparing workload management reports.

The Documentation Team Lead retains authority
over resource allocation and workload decisions.

## 2. Identify the Requested Operation

Use the provided arguments:

$ARGUMENTS

Determine whether the Team Lead intends to:

- Review overall team workload.
- Review individual employee workload.
- Review project-specific workload.
- Review workload for a specified period.
- Identify overloaded employees.
- Identify employees with available capacity.
- Evaluate workload distribution.
- Forecast future resource shortages.
- Assess capacity for additional work.
- Identify potential task redistribution opportunities.

If no argument is provided, ask the Team Lead to specify
the assessment period, or use the PeriodStart and PeriodEnd of
the availability records named by the Team Lead. Do not assume
the current working week.

The working calendar is not in the pilot registers, and the site timezone is unverified. State both as limitations.

This command is read-only.

Do not modify task assignments or capacity records.

## 3. Retrieve Task Information

Use the read tools in section 0 to retrieve relevant task records from the Documentation Task Register.

Retrieve the following information where available:

- Task ID.
- Parent Request ID.
- Task name.
- Project.
- Document identifier.
- Assigned employee.
- Reviewer.
- Lifecycle status.
- Priority.
- Readiness.
- Planned start date.
- Actual start date.
- Approved due date.
- Estimated total effort.
- Actual effort recorded.
- Estimated remaining effort.
- Planned effort by reporting period.
- Dependencies.
- Review requirements.
- Last updated date.

Retrieve only records within the authorised scope.

If the ms365 read tools are unavailable,
explain the limitation.

Do not fabricate task records.

## 4. Retrieve Employee Capacity Information

Use the Employee Competency Register and Team Availability Register (section 0) to retrieve the following. Items they do not hold are NOT AVAILABLE in the pilot:

- Employee identifier.
- Employee name.
- Role.
- Competencies.
- Applicable working schedule.
- Gross working capacity.
- Confirmed absence hours.
- Non-task commitments.
- Project allocation restrictions.
- Documentation task capacity.
- Planned availability.
- Capacity confirmation status.

Apply `skills/capacity-calculation/SKILL.md` section 2A (net documentation capacity formula and input rules).

Use the same assessment period for both
capacity and workload calculations.

Do not invent employee availability or
working capacity information.

## 5. Define the Assessment Period

Establish the reporting period before
performing workload calculations.

Possible assessment periods include:

- Current working day.
- Current working week.
- Next working week.
- Current month.
- Next month.
- Custom date range.

Record:

- Assessment start date and time.
- Assessment end date and time.
- Applicable timezone.
- Working calendar.
- Data retrieval timestamp.

For current or future workload assessments,
include only remaining capacity and remaining
effort within the assessment period.

Do not compare remaining effort against
working capacity that has already elapsed.

Historical assessments are NOT AVAILABLE in the pilot (no snapshot or history register). Do not reconstruct historical workload from current values.

## 6. Identify Workload-Eligible Tasks

Include active tasks that contribute to
employee workload within the assessment period.

### NOT STARTED

Include planned effort attributable to
the assessment period.

### IN PROGRESS

Include estimated remaining effort
attributable to the assessment period.

### IN REVIEW

Include outstanding review effort and
any remaining author activities.

Attribute effort to the responsible
employee or reviewer.

### REWORK REQUIRED

Include estimated remaining corrective
work attributable to the assessment period.

### ON HOLD

Report separately.

Include effort in committed workload only
when an authorised work plan schedules
resumption within the assessment period.

### COMPLETED

Exclude from future committed workload.

Include recorded actual effort in historical
reports where appropriate.

### CLOSED

Exclude from future committed workload.

### CANCELLED

Exclude from future committed workload.

Preserve historical effort records where
applicable.

Do not treat every active task as requiring
its full remaining effort within the
current assessment period.

## 7. Handle Unassigned Tasks

Identify tasks without an accountable
employee.

Report these tasks separately as
unassigned demand.

For each unassigned task, identify:

- Task ID.
- Project.
- Required competencies.
- Priority.
- Readiness.
- Approved due date.
- Estimated remaining effort.
- Relevant dependencies.
- Planned execution period.

Do not include unassigned task effort
in an individual employee's workload.

Where reliable estimates are available,
include unassigned effort in team-level
demand analysis.

Do not automatically allocate unassigned
tasks to employees.

## 8. Workload Definitions

Maintain the distinction between the
following workload measures.

### Estimated Total Effort

The estimated amount of work required
to complete the entire task.

### Actual Effort

The working hours already recorded
against the task.

### Estimated Remaining Effort

The latest estimate of the working hours
required to complete outstanding activities.

### Period Committed Effort

The portion of remaining task effort
scheduled within the assessment period.

### Documentation Task Capacity

Working hours available for documentation
activities within the assessment period.

### Unallocated Capacity

Documentation task capacity remaining
after committed task effort is deducted.

### Workload Utilisation

The percentage of documentation task
capacity committed to scheduled work.

### Unassigned Demand

Estimated effort associated with tasks
that do not yet have an accountable owner.

### Backlog Effort

Estimated outstanding effort associated
with unfinished tasks, regardless of
whether the work is scheduled within
the assessment period.

Do not confuse backlog effort with
period committed effort.

## 9. Determine Period Committed Effort

Use the following order of preference. Pilot note: Methods 1 and 2 are unavailable because the pilot holds no period allocation or schedule records. Method 3 (provisional distribution) is not used in the pilot. Committed effort is determined by the period-specific rules in `skills/workload-analysis/SKILL.md` section 3A, and anything not determined by those rules is reported as unscheduled (Method 4).

### Method 1: Approved Period Allocation

Use explicitly approved task effort
allocations for the assessment period.

### Method 2: Existing Work Schedule

Use reliable scheduled effort information
from the Documentation Task Register.

### Method 3: Provisional Effort Distribution

If no approved allocation exists, and
sufficient scheduling information is available,
prepare a provisional effort distribution.

Use:

- Estimated remaining effort.
- Planned execution dates.
- Approved due date.
- Applicable working calendar.
- Known dependencies.
- Task readiness.
- Employee availability.

Clearly identify the distribution method
and assumptions.

Do not present provisional distributions
as approved commitments.

Do not distribute effort uniformly across
working days unless this assumption is
explicitly disclosed.

### Method 4: Unscheduled Effort

If reliable period allocation cannot
be determined, report the effort as
unscheduled backlog.

Do not invent period committed effort.

## 10. Workload Calculation

Where reliable information is available,
calculate the following measures.

### Employee Committed Effort

Employee Committed Effort =
    Sum of assigned task effort scheduled
    within the assessment period

### Unallocated Capacity

Unallocated Capacity =
    Documentation Task Capacity
    - Employee Committed Effort

### Workload Utilisation

Workload Utilisation (%) =
    (Employee Committed Effort
    / Documentation Task Capacity) x 100

### Overload Hours

Overload Hours =
    Maximum of zero and
    (Employee Committed Effort
    - Documentation Task Capacity)

### Unused Capacity

Unused Capacity =
    Maximum of zero and
    (Documentation Task Capacity
    - Employee Committed Effort)

Apply the following rules:

1. Use hours as the standard calculation unit.

2. Use the same assessment period for
   capacity and committed effort.

3. Preserve utilisation values above 100 percent.

4. Preserve negative unallocated capacity values.

5. Do not count the same task effort more
   than once.

6. Do not deduct assigned task effort from
   capacity and then include it again as workload.

7. Do not invent missing effort estimates.

8. Do not assume overtime is available.

9. Identify incomplete calculations.

10. Distinguish confirmed calculations from
    provisional calculations.

11. Do not use actual effort already expended
    as future committed effort.

12. Do not assume remaining effort equals
    estimated total effort minus actual effort.

Use the latest verified remaining-effort
estimate where available.

## 11. Zero and Unknown Capacity Handling

If documentation task capacity is zero
and committed effort is greater than zero:

- Identify a capacity conflict.
- Report committed effort in hours.
- Report utilisation as NOT CALCULABLE.
- Highlight the employee for Team Lead review.

If both capacity and committed effort are zero:

- Report no available capacity.
- Report utilisation as NOT APPLICABLE.

If documentation task capacity is unknown:

- Report utilisation as UNKNOWN.
- Identify the missing capacity information.

If committed effort is unknown:

- Report workload utilisation as incomplete.
- Identify tasks with missing effort estimates.

Never divide by zero.

Do not interpret unknown capacity or
unknown effort as zero.

## 12. Workload Utilisation Classification

Use the organisation's configured
workload thresholds where available.

If no thresholds are configured, use
the following provisional planning bands.

| Utilisation | Classification |
|---|---|
| 0% to less than 50% | AVAILABLE CAPACITY |
| 50% to less than 80% | MODERATE LOAD |
| 80% to 100% | HIGH LOAD |
| Greater than 100% | OVERLOADED |

Identify these thresholds as provisional
when organisational thresholds are unavailable.

Do not interpret workload utilisation
as an employee performance rating.

An employee with low utilisation may have:

- Unrecorded commitments.
- Specialist responsibilities.
- Planned future work.
- Incomplete task estimates.
- Other authorised responsibilities.

An employee with high utilisation is not
necessarily more productive than another
employee.

Workload utilisation is a planning measure.

## 13. Workload Calculation Example

Consider the following illustrative employee.

| Measure | Value |
|---|---:|
| Documentation Task Capacity | 32 hours |
| Committed Task Effort | 40 hours |
| Unallocated Capacity | -8 hours |
| Overload Hours | 8 hours |
| Workload Utilisation | 125% |

The employee has eight hours of committed
work beyond available capacity.

Recommend Team Lead review of:

- Task scheduling.
- Remaining effort estimates.
- Priority conflicts.
- Reassignment opportunities.
- Dependency resolution.

Do not automatically change task assignments.

These values are illustrative and must
not be treated as organisational defaults.

## 14. Assess Individual Employee Workload

For each employee, evaluate:

- Number of active tasks.
- Number of high-priority tasks.
- Number of critical tasks.
- Committed task effort.
- Estimated backlog effort.
- Documentation task capacity.
- Workload utilisation.
- Unallocated capacity.
- Overload hours.
- Upcoming deadlines.
- Outstanding review responsibilities.
- Blocked activities.
- Project commitments.

Do not assess workload using task count alone.

Identify employees with missing or
unverified effort information.

Distinguish workload constraints from
competency constraints.

## 15. Assess Team-Level Workload

Aggregate comparable employee information
within the authorised team scope.

Calculate where supported:

- Total team members.
- Employees with complete workload information.
- Employees with incomplete information.
- Total documentation task capacity.
- Total committed task effort.
- Total unassigned demand.
- Total backlog effort.
- Total overload hours.
- Total unused capacity.
- Net unallocated capacity.
- Team workload utilisation.

Calculate team workload utilisation as:

Team Workload Utilisation (%) =
    (Total Committed Task Effort
    / Total Documentation Task Capacity) x 100

Do not calculate team utilisation as
the simple average of individual
employee utilisation percentages.

Include only comparable capacity and
effort values in the calculation.

Report incomplete coverage explicitly.

## 16. Distinguish Net and Individual Capacity

Team-level unallocated capacity may conceal
individual resource shortages.

For example:

| Employee | Capacity | Committed Effort | Unallocated |
|---|---:|---:|---:|
| Employee A | 30 | 40 | -10 |
| Employee B | 30 | 15 | 15 |
| Total | 60 | 55 | 5 |

The team has five net unallocated hours.

However:

- Employee A is overloaded by ten hours.
- Employee B has fifteen unused hours.

Report both conditions.

Do not conclude that the workload is
balanced solely because the team has
positive net unallocated capacity.

Available capacity may not be transferable
between employees due to competency,
qualification, or project restrictions.

## 17. Assess Project-Level Workload

Group relevant tasks by project.

For each project, identify:

- Project identifier.
- Project name.
- Number of active tasks.
- Number of assigned employees.
- Committed task effort.
- Estimated remaining backlog effort.
- Unassigned task demand.
- Approved project capacity, if available.
- Critical and high-priority tasks.
- Upcoming milestones.
- Resource constraints.
- Dependency risks.

Where approved project capacity exists,
calculate project workload utilisation.

Do not invent project capacity.

Do not count shared employee capacity
in multiple projects without an approved
allocation basis.

Distinguish project effort from overall
employee working capacity.

## 18. Assess Workload by Activity

Where task categories are available,
analyse workload by documentation activity.

Possible activities include:

- New documentation.
- Document revision.
- Technical review.
- Engineering clarification.
- Quality review.
- Document validation.
- Document approval.
- Document release.
- Illustration development.
- Other documentation activities.

For each activity, identify:

- Number of active tasks.
- Committed effort.
- Estimated backlog effort.
- Unassigned demand.
- Required competencies.
- Available qualified resources.
- Potential competency shortages.

Do not assume that activity categories
represent independent employee capacity pools.

## 19. Assess Review Workload

Identify review responsibilities separately
from document preparation responsibilities.

Review:

- Tasks awaiting technical review.
- Tasks awaiting quality review.
- Tasks awaiting validation.
- Outstanding approval activities.
- Assigned reviewers.
- Reviewer availability.
- Estimated review effort.
- Upcoming review deadlines.
- Reviewer independence requirements.

Attribute review effort to the responsible
reviewer where reliable estimates exist.

Do not count the same review effort
against both the author and reviewer.

If review work is represented as a separate
task record, use that record to avoid
duplicate effort calculations.

Identify review bottlenecks that may
delay otherwise completed documentation.

## 20. Assess Blocked Workload

Identify tasks with BLOCKED readiness.

For each blocked task, determine:

- Task ID.
- Assigned employee.
- Priority.
- Approved due date.
- Estimated remaining effort.
- Blocking condition.
- Expected resolution date, if available.
- Scheduled effort within the assessment period.
- Downstream dependency impact.

Distinguish between:

- Committed capacity reserved for blocked work.
- Effort that cannot currently be executed.
- Unscheduled backlog associated with blocked work.

Do not automatically release reserved
capacity merely because a task is blocked.

Recommend Team Lead review of capacity
reservations and blocker resolution.

## 21. Forecast Future Workload

Where sufficient information is available,
prepare workload forecasts for future periods.

Consider:

- Existing scheduled tasks.
- Estimated remaining effort.
- Upcoming deadlines.
- Planned employee availability.
- Upcoming holidays.
- Planned absences.
- Future project commitments.
- Expected review activities.
- Known dependencies.
- Approved incoming work.

Distinguish between:

- Confirmed workload.
- Provisional workload.
- Unscheduled backlog.
- Potential future demand.

Do not treat unapproved requests as
confirmed task commitments.

Present assumptions and forecast limitations.

Do not claim that a forecast guarantees
future employee availability.

## 22. Assess Additional Work Demand

When the Team Lead requests an assessment
of capacity for additional work:

1. Identify the proposed documentation activity.
2. Identify the estimated effort.
3. Identify required competencies.
4. Identify the requested execution period.
5. Identify the requested completion date.
6. Review task dependencies.
7. Review eligible employee capacity.
8. Assess existing commitments.
9. Calculate the potential workload impact.
10. Present scheduling options.

If estimated effort is unavailable,
request a reliable estimate or present
a clearly identified provisional scenario.

Do not create or assign the proposed task.

## 23. Identify Workload Redistribution Opportunities

Where workload imbalance exists,
identify potential redistribution options.

Consider:

- Tasks that have not started.
- Tasks with limited remaining effort.
- Tasks requiring common competencies.
- Tasks with manageable handover requirements.
- Employees with suitable available capacity.
- Project allocation restrictions.
- Mandatory qualifications.
- Reviewer independence requirements.
- Existing dependencies.
- Approved deadlines.
- Reassignment risks.

Do not recommend redistribution solely
to achieve equal utilisation percentages.

Prioritise operational feasibility,
delivery commitments, and competency fit.

Apply the reassignment assessment principles
before recommending transfer of work
that has already commenced.

Do not execute reassignment through
this command.

## 24. Prepare Workload Scenarios

When requested, prepare hypothetical
workload redistribution scenarios.

For each scenario, calculate where supported:

- Current employee workload.
- Proposed transferred effort.
- Revised employee workload.
- Revised unallocated capacity.
- Revised workload utilisation.
- Potential schedule impact.
- Handover effort.
- Relevant constraints.

Include handover and familiarisation
effort where applicable.

Clearly identify scenario values as
hypothetical.

Do not modify existing task records.

Do not represent hypothetical assignments
as approved assignments.

## 25. Identify Workload Risks

Highlight conditions requiring
Team Lead attention.

Examples include:

- Employee utilisation above 100 percent.
- Insufficient capacity for critical tasks.
- Unassigned high-priority work.
- Upcoming resource shortages.
- Excessive dependence on one specialist.
- Review bottlenecks.
- Multiple competing deadlines.
- Unresolved blocked work.
- Conflicting project allocations.
- Missing remaining-effort estimates.
- Unknown employee capacity.
- Excessive unscheduled backlog.

For each risk, provide:

- Affected employee or project.
- Relevant task references.
- Supporting evidence.
- Potential operational impact.
- Recommended Team Lead action.

Do not infer employee performance
problems from workload risks.

## 26. Workload Report

Present the following information.

### A. Assessment Summary

- Assessment Date:
- Assessment Period:
- Reporting Scope:
- Applicable Timezone:
- Data Retrieval Timestamp:
- Employees Assessed:
- Employees With Incomplete Information:
- Active Tasks:
- Unassigned Tasks:

### B. Employee Workload Register

| Employee | Active Tasks | Capacity Hours | Committed Hours | Unallocated Hours | Utilisation | Classification |
|---|---:|---:|---:|---:|---:|---|

### C. Team Workload Summary

- Total Documentation Task Capacity:
- Total Committed Effort:
- Total Unassigned Demand:
- Total Estimated Backlog:
- Total Overload Hours:
- Total Unused Capacity:
- Net Unallocated Capacity:
- Team Workload Utilisation:

### D. Project Workload Summary

| Project | Active Tasks | Committed Effort | Unassigned Demand | Resource Constraints |
|---|---:|---:|---:|---|

### E. Employees Requiring Attention

Identify employees with:

- Confirmed overload.
- Capacity conflicts.
- Limited availability.
- Significant upcoming commitments.
- Incomplete workload information.

### F. Available Capacity

Identify employees with confirmed
unallocated capacity.

Include relevant competencies and
project restrictions.

### G. Review and Dependency Bottlenecks

Identify:

- Outstanding review activities.
- Reviewer shortages.
- Blocked tasks.
- Critical dependencies.
- Potential downstream impacts.

### H. Redistribution Opportunities

| Task ID | Current Assignee | Potential Assignee | Transferable Effort | Expected Impact |
|---|---|---|---:|---|

Present only evidence-supported
redistribution opportunities.

### I. Recommended Team Lead Actions

For each recommendation, identify:

- Affected task, employee, or project.
- Identified issue.
- Supporting evidence.
- Recommended action.
- Expected benefit.
- Relevant constraints.
- Approval requirement.

### J. Data Quality and Assumptions

Identify:

- Missing effort estimates.
- Unknown capacity information.
- Provisional effort distributions.
- Unscheduled backlog.
- Incomplete reporting coverage.
- Forecast assumptions.
- Integration limitations.

## 27. Data Confidence

Assess workload calculation confidence.

### HIGH

Capacity, task effort, and period allocation
information are verified and sufficiently
complete.

### MEDIUM

Some values are provisional or require
contextual interpretation.

### LOW

Essential capacity, effort, or scheduling
information is missing or unreliable.

Identify the information affecting
assessment confidence.

Do not present incomplete workload
calculations as confirmed results.

## 28. Error Handling

If task records cannot be retrieved:

- Identify the affected reporting scope.
- Explain the limitation.
- Do not fabricate workload information.

If capacity information is unavailable:

- Identify the affected employees.
- Report incomplete calculations.
- Do not invent utilisation values.

If effort estimates are inconsistent:

- Preserve the available source values.
- Identify conflicting information.
- Explain the calculation impact.
- Request Team Lead review.

If only partial information is available,
continue with verified information
where appropriate.

Clearly identify incomplete reporting coverage.

## 29. Governance Rules

Always follow these principles:

1. Use authorised organisational information only.
2. Maintain consistent assessment periods.
3. Do not invent task effort estimates.
4. Do not invent employee capacity.
5. Do not assess workload using task count alone.
6. Do not count the same effort more than once.
7. Preserve utilisation values above 100 percent.
8. Distinguish backlog from committed workload.
9. Distinguish confirmed and provisional effort.
10. Distinguish assigned and unassigned demand.
11. Preserve individual resource constraints.
12. Respect mandatory competency requirements.
13. Respect employee privacy.
14. Do not use workload utilisation as an
    employee performance rating.
15. Do not automatically redistribute tasks.
16. Clearly identify assumptions and limitations.
17. Escalate resource constraints to the Team Lead.

## 30. Integration Boundary

This command may retrieve information from:

- Documentation Request Register.
- Documentation Task Register.
- Employee Competency Register.
- Team Availability Register.
- Assignment history: NOT AVAILABLE in the pilot.
- Project allocation records: NOT AVAILABLE in the pilot.
- Working calendars: NOT AVAILABLE in the pilot.

This command provides workload analysis,
capacity assessment, forecasting, and
redistribution recommendations.

It does not independently:

- Create tasks.
- Assign employees.
- Reassign tasks.
- Modify employee availability.
- Change approved task deadlines.
- Change approved task priorities.
- Modify project allocations.
- Approve overtime.
- Approve additional resources.
- Evaluate employee performance.
- Send notifications.
- Modify organisational records.

Use the appropriate authorised workflow
for any subsequent operational changes.