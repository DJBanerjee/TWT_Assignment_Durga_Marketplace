# EDIM Terminology and Status Model

## 1. Document Information

| Property | Value |
|---|---|
| Project | Engineering Documentation Intelligence Marketplace |
| Plugin | Documentation Task Coordinator |
| Document Type | Terminology and Status Specification |
| Version | 0.1.0 |
| Status | PROPOSED |
| Development Phase | Command Refactoring and Skill Consolidation |

## 2. Purpose

This document establishes the standard operational
terminology, classification values, status definitions,
and machine-readable naming conventions used by EDIM.

The objectives are to:

- Establish consistent operational terminology.
- Prevent conflicting status interpretations.
- Separate independent operational dimensions.
- Standardise machine-readable values.
- Support structured assessment outputs.
- Support SharePoint field configuration.
- Support MCP operation contracts.
- Support deterministic validation.
- Improve interoperability between components.
- Establish consistent reporting definitions.

This document defines a proposed architectural baseline.

Executable schemas, organisational policies, and runtime
validation require separate implementation.

## 3. Applicability

Apply this specification to:

- Commands.
- Skills.
- Agents.
- Configuration files.
- Calculation scripts.
- Validation scripts.
- MCP integrations.
- SharePoint data registers.
- Operational reports.
- Historical records.
- Automation workflows.
- Test scenarios.

Do not introduce competing terminology without
reviewing this specification.

## 4. Terminology Principles

Use the following principles.

### 4.1 Consistency

Use one standard term for each operational concept.

### 4.2 Independence

Maintain separate fields for operational dimensions
that represent different concepts.

### 4.3 Explicit Meaning

Every controlled value must have a defined meaning.

### 4.4 Evidence-Based Classification

Do not assign operational values without
appropriate supporting evidence.

### 4.5 Unknown Information

Do not convert unavailable information into
a confirmed negative or positive condition.

### 4.6 Controlled Modification

Do not modify operational values without
the applicable authorisation.

### 4.7 Historical Traceability

Preserve previous values and applicable
policy versions when operational records change.

## 5. Core Operational Terminology

| Term | Definition |
|---|---|
| Source Communication | An authorised email or other communication containing operational information |
| Documentation Request | A recorded requirement for documentation-related work |
| Documentation Task | A defined unit of documentation work |
| Deliverable | An expected output associated with a task or request |
| Requestor | The stakeholder initiating a documentation requirement |
| Accountable Owner | The employee responsible for executing an assigned task |
| Collaborator | An authorised contributor supporting a task |
| Reviewer | An authorised person responsible for evaluating a deliverable |
| Approver | An authorised person responsible for approving a specified operation |
| Team Lead | The authorised stakeholder coordinating documentation operations |
| Competency | A demonstrated ability relevant to an operational activity |
| Qualification | A verified formal requirement or credential |
| Authorisation | Permission to perform a specified activity |
| Capacity | Working time available within a defined assessment scope |
| Workload | Task effort committed within a defined assessment period |
| Dependency | A relationship affecting task execution or completion |
| Blocker | A condition preventing a required activity from proceeding |
| Milestone | A defined operational achievement or delivery commitment |
| Escalation | A controlled intervention process addressing an operational concern |
| Assessment | An evidence-based evaluation of an operational condition |
| Recommendation | A proposed action that has not independently received approval |
| Approval | An authorised decision permitting a defined operation |
| Snapshot | A recorded operational condition at a specified assessment time |
| Event | A recorded operational occurrence or change |

## 6. Request and Task Relationship

A source communication may contain:

- No documentation requirement.
- One documentation requirement.
- Multiple documentation requirements.
- Updates to existing requirements.

A documentation request may contain
multiple documentation tasks.

A documentation task must have a
traceable relationship to its originating
approved request or another authorised
operational source.

Do not treat:

- One email as necessarily one request.
- One request as necessarily one task.
- One task completion as necessarily
  request completion.
- Request completion as necessarily
  document approval or release.

## 7. Communication Disposition

Authoritative skill:

email-classification

Assign one primary disposition to each
assessed source communication.

| Display Value | Machine Value | Definition |
|---|---|---|
| ACTIONABLE-REQUEST | ACTIONABLE_REQUEST | Contains a sufficiently identifiable new documentation requirement |
| TASK-UPDATE | TASK_UPDATE | Contains information relevant to an existing task or request |
| INFORMATION-ONLY | INFORMATION_ONLY | Contains relevant information without an identifiable operational action |
| CLARIFICATION-REQUIRED | CLARIFICATION_REQUIRED | Contains insufficient or conflicting information to establish the appropriate operational disposition |

Additional communication activities may be
recorded separately.

Do not assign multiple primary dispositions
to the same communication.

A clearly identifiable request with missing
execution inputs may remain ACTIONABLE-REQUEST
while having BLOCKED execution readiness.

## 8. Documentation Activity Categories

Authoritative skill:

email-classification

| Code | Description |
|---|---|
| NEW-DOC | New documentation development |
| DOC-REV | Existing documentation revision |
| TECH-REV | Technical review |
| ENG-CLAR | Engineering or technical clarification |
| QA-REV | Quality review |
| DOC-VAL | Documentation validation |
| DOC-APP | Documentation approval activity |
| DOC-REL | Documentation release activity |
| OTHER | Other supported documentation activity |

Activity categories describe the nature
of the requested work.

Do not use URGENT as an activity category.

Urgency and priority must be assessed separately.

## 9. Communication Relationship Classification

Authoritative skill:

email-classification

| Display Value | Machine Value |
|---|---|
| EXACT DUPLICATE | EXACT_DUPLICATE |
| POTENTIAL DUPLICATE | POTENTIAL_DUPLICATE |
| RELATED COMMUNICATION | RELATED_COMMUNICATION |
| DISTINCT REQUIREMENT | DISTINCT_REQUIREMENT |
| UNKNOWN | UNKNOWN |

Relationship classification is independent
of communication disposition.

A related communication is not necessarily
a duplicate.

Do not automatically merge or delete records
based on relationship classification.

## 10. Classification Validation

Authoritative skill:

email-classification

| Display Value | Machine Value |
|---|---|
| CONSISTENT | CONSISTENT |
| CORRECTION RECOMMENDED | CORRECTION_RECOMMENDED |
| REASSESSMENT REQUIRED | REASSESSMENT_REQUIRED |
| INSUFFICIENT INFORMATION | INSUFFICIENT_INFORMATION |

A recommended classification correction
does not constitute an applied correction.

## 11. Independent Task Dimensions

Maintain the following independent dimensions.

| Dimension | Proposed Field |
|---|---|
| Lifecycle status | lifecycle_status |
| Assignment status | assignment_status |
| Execution readiness | readiness_status |
| Priority | priority |
| Schedule condition | schedule_condition |

Do not combine these dimensions into
a single operational status field.

Each dimension must have its own
validation rules.

## 12. Task Lifecycle Status

Authoritative skill:

lifecycle-management

| Display Value | Machine Value | Definition |
|---|---|---|
| NOT STARTED | NOT_STARTED | Task exists but execution has not commenced |
| IN PROGRESS | IN_PROGRESS | Authorised task execution has commenced |
| IN REVIEW | IN_REVIEW | The applicable deliverable is undergoing review |
| REWORK REQUIRED | REWORK_REQUIRED | Identified findings require corrective work |
| COMPLETED | COMPLETED | Applicable task completion criteria have been satisfied |
| CLOSED | CLOSED | Administrative closure has been completed |
| ON HOLD | ON_HOLD | Task execution is temporarily suspended |
| CANCELLED | CANCELLED | Task execution has been formally discontinued |

Do not introduce the following as
task lifecycle statuses:

- ASSIGNED.
- UNASSIGNED.
- BLOCKED.
- OVERDUE.
- AT RISK.
- HIGH PRIORITY.
- ESCALATED.

These represent separate operational dimensions.

## 13. Standard Lifecycle Transitions

Authoritative skill:

lifecycle-management

| Current Status | Permitted Standard Next Status |
|---|---|
| NOT STARTED | IN PROGRESS, ON HOLD, CANCELLED |
| IN PROGRESS | IN REVIEW, COMPLETED, ON HOLD, CANCELLED |
| IN REVIEW | COMPLETED, REWORK REQUIRED, ON HOLD, CANCELLED |
| REWORK REQUIRED | IN PROGRESS, ON HOLD, CANCELLED |
| COMPLETED | CLOSED, REWORK REQUIRED |
| ON HOLD | Previous valid active status, CANCELLED |
| CLOSED | No standard transition |
| CANCELLED | No standard transition |

A permitted transition is not automatically
an approved transition.

Validate:

- Transition prerequisites.
- Supporting evidence.
- Applicable review requirements.
- Current record version.
- Approval authority.
- Applicable organisational policy.

Direct transition from IN PROGRESS to COMPLETED
requires evidence that no separate review is
required and all completion criteria are satisfied.

Reopening CLOSED tasks and reinstating CANCELLED
tasks require exceptional authorisation.

Exceptional target states must be justified,
validated, and restricted to applicable active
lifecycle states.

Preserve the previous lifecycle history.

## 14. Lifecycle Transition Assessment

| Display Value | Machine Value |
|---|---|
| VALID | VALID |
| INVALID | INVALID |
| UNVERIFIED | UNVERIFIED |
| NO CHANGE | NO_CHANGE |
| EXCEPTION REQUIRED | EXCEPTION_REQUIRED |

A VALID assessment establishes that
the proposed transition satisfies the
applicable validation rules.

It does not establish that the
transition has been approved or applied.

## 15. Assignment Status

Authoritative assessment:

task-allocation

| Display Value | Machine Value | Definition |
|---|---|---|
| ASSIGNED | ASSIGNED | A valid accountable owner is recorded |
| UNASSIGNED | UNASSIGNED | No accountable owner is recorded |

Maintain one accountable owner per task.

Additional contributors must be recorded
as collaborators or reviewers where applicable.

Where possible, derive assignment status
from the authoritative owner relationship.

Do not independently maintain conflicting
owner and assignment status values.

A missing or inaccessible owner field
must not automatically be interpreted
as confirmed UNASSIGNED.

## 16. Execution Readiness

Authoritative skill:

priority-assessment

| Display Value | Machine Value | Definition |
|---|---|---|
| READY | READY | Applicable prerequisites for the assessed activity are satisfied |
| PARTIALLY-READY | PARTIALLY_READY | Some authorised activities can proceed while other prerequisites remain outstanding |
| BLOCKED | BLOCKED | Required prerequisites prevent the assessed activity from proceeding |

Readiness may change independently
of lifecycle status.

A task may become BLOCKED after
execution has commenced.

Do not automatically place a blocked
task ON HOLD.

Readiness must be assessed at the
appropriate request, task, or activity scope.

## 17. Priority

Authoritative skill:

priority-assessment

| Value | Definition |
|---|---|
| CRITICAL | Requires exceptional attention because of verified material operational impact |
| HIGH | Requires elevated attention because of significant delivery or business impact |
| MEDIUM | Requires normal operational prioritisation |
| LOW | Can be scheduled with lower relative operational urgency |

Machine values are identical to
the display values.

Priority assessment may consider:

- Operational impact.
- Delivery commitments.
- Safety implications.
- Regulatory obligations.
- Contractual requirements.
- Dependencies.
- Business continuity.
- Approved organisational priorities.

Do not assign priority solely from:

- Capitalised email subjects.
- Sender seniority.
- Unsupported urgency claims.
- Task age.
- Existing workload.

Priority is independent of readiness.

A CRITICAL task may remain BLOCKED.

## 18. Schedule Condition

Authoritative skill:

schedule-monitoring

| Display Value | Machine Value | Definition |
|---|---|---|
| ON TRACK | ON_TRACK | Available evidence supports the applicable delivery commitment |
| AT RISK | AT_RISK | Verified conditions indicate a material risk to the delivery commitment |
| OVERDUE | OVERDUE | An applicable approved deadline has passed and the required milestone remains unmet |
| NOT ASSESSED | NOT_ASSESSED | Schedule condition cannot be established from an applicable assessment |

Do not automatically classify every
upcoming task as AT RISK.

Do not automatically suspend deadlines
when tasks are placed ON HOLD.

Completed and closed tasks must be
evaluated using historical delivery
performance rather than current overdue ageing.

## 19. Deadline Terminology

| Term | Definition |
|---|---|
| Requested Deadline | A date requested by a stakeholder |
| Proposed Deadline | A date recommended during planning |
| Original Approved Deadline | The first applicable approved delivery deadline |
| Current Approved Deadline | The currently applicable approved delivery deadline |
| Actual Completion Date | The verified date on which completion criteria were satisfied |
| Schedule Variance | Difference between actual completion and the applicable approved deadline |

A requested deadline is not necessarily
an approved deadline.

A proposed deadline is not an
approved schedule revision.

Preserve original approved deadlines
when subsequent revisions are authorised.

Historical performance must use the
deadline applicable at the relevant event time.

Do not use a post-completion deadline
revision to retrospectively improve
historical delivery performance.

## 20. Upcoming Delivery Classification

The following provisional classifications
apply to incomplete tasks with applicable
approved deadlines.

| Display Value | Machine Value |
|---|---|
| DUE TODAY | DUE_TODAY |
| IMMINENT | IMMINENT |
| UPCOMING | UPCOMING |
| FUTURE | FUTURE |

Proposed default interpretation:

- DUE TODAY: Current organisational date.
- IMMINENT: Next one to two working days.
- UPCOMING: Next three to five working days.
- FUTURE: More than five working days.

Apply the approved organisational
working calendar and timezone.

These classifications do not replace
schedule condition.

## 21. Overdue Age Classification

The following provisional bands apply
to positive overdue calendar-day durations.

| Classification | Duration |
|---|---|
| RECENT | Greater than 0 and up to 3 days |
| MODERATE | Greater than 3 and up to 7 days |
| SIGNIFICANT | Greater than 7 and up to 14 days |
| PROLONGED | Greater than 14 days |

These thresholds are proposed defaults.

Do not confuse overdue age with
total task backlog age.

## 22. Assessment Confidence

| Value | Definition |
|---|---|
| HIGH | Relevant evidence is sufficient, consistent, and appropriately verified |
| MEDIUM | Relevant evidence exists but material limitations or assumptions remain |
| LOW | Evidence is incomplete, conflicting, or insufficiently verified |

Confidence describes the quality
of an assessment.

It does not describe:

- Task priority.
- Employee competency.
- Operational risk severity.
- Approval status.
- Probability of successful delivery.

Do not assign numerical confidence
percentages without an approved
and validated calibration methodology.

## 23. Information Availability Terminology

| Display Value | Machine Value | Definition |
|---|---|---|
| UNKNOWN | UNKNOWN | The relevant condition cannot be established |
| UNVERIFIED | UNVERIFIED | Information exists but required verification is incomplete |
| NOT RECORDED | NOT_RECORDED | The authoritative source contains no recorded value |
| NOT ASSESSED | NOT_ASSESSED | An applicable assessment has not been completed |
| NOT APPLICABLE | NOT_APPLICABLE | The concept does not apply to the assessed subject |
| NOT CALCULABLE | NOT_CALCULABLE | A valid calculation cannot be completed |

Use these values only where applicable
to the corresponding field or assessment.

Do not treat them as interchangeable.

Do not convert unknown numerical
values to zero.

A verified zero is a valid numerical value.

## 24. Missing Information Severity

Authoritative skill:

task-extraction

| Value | Definition |
|---|---|
| BLOCKING | Prevents a required activity from proceeding |
| NON-BLOCKING | Requires resolution but does not prevent all applicable work |
| INFORMATIONAL | Improves understanding without preventing the assessed activity |

Machine values:

- BLOCKING
- NON_BLOCKING
- INFORMATIONAL

Severity must be assessed against
the affected operational scope.

## 25. Clarification Categories

| Value | Definition |
|---|---|
| SCOPE | Missing or conflicting scope information |
| TECHNICAL | Missing technical information |
| SOURCE | Missing source information |
| DOCUMENT | Missing document identification |
| DELIVERABLE | Unclear expected output |
| SCHEDULE | Missing schedule information |
| STANDARD | Missing applicable standard |
| REVIEW | Missing review requirements |
| APPROVAL | Missing approval requirements |
| DEPENDENCY | Missing dependency information |
| OWNERSHIP | Unclear operational responsibility |
| ACCESS | Missing required information access |
| OTHER | Other supported clarification requirement |

Detailed clarification-management
ownership remains subject to
Phase 5 architectural review.

## 26. Clarification Lifecycle

| Display Value | Machine Value |
|---|---|
| DRAFT | DRAFT |
| PENDING APPROVAL | PENDING_APPROVAL |
| APPROVED | APPROVED |
| AWAITING RESPONSE | AWAITING_RESPONSE |
| PARTIALLY RESOLVED | PARTIALLY_RESOLVED |
| RESOLVED | RESOLVED |
| CLOSED | CLOSED |
| CANCELLED | CANCELLED |

Maintain clarification lifecycle
separately from task lifecycle.

A generated text draft does not
establish that a clarification record exists.

APPROVED does not establish that
a communication has been sent.

AWAITING RESPONSE requires verified
communication or another authorised
request-for-information event.

RESOLVED requires accepted information
sufficient to address the applicable gap.

CLOSED represents administrative closure.

## 27. Clarification Response Completeness

| Display Value | Machine Value |
|---|---|
| COMPLETE | COMPLETE |
| PARTIAL | PARTIAL |
| INSUFFICIENT | INSUFFICIENT |
| CONFLICTING | CONFLICTING |
| UNRELATED | UNRELATED |
| NOT ASSESSED | NOT_ASSESSED |

Response completeness is independent
of technical acceptance.

A COMPLETE response may still require
technical verification.

## 28. Competency Categories

Authoritative skill:

competency-assessment

| Code | Description |
|---|---|
| DOC | Documentation competency |
| DOMAIN | Technical domain competency |
| TOOL | Tool competency |
| STANDARD | Standards competency |
| REVIEW | Review competency |
| QUALITY | Quality competency |
| DATA | Data-management competency |
| PROJECT | Project-specific competency |
| PROCESS | Process competency |
| AUTOMATION | Automation competency |
| OTHER | Other supported competency |

Competency categories must not
be interpreted as proficiency levels.

## 29. Competency Proficiency

| Level | Classification | Definition |
|---|---|---|
| L1 | FOUNDATION | Requires substantial guidance |
| L2 | DEVELOPING | Performs routine activities with support |
| L3 | INDEPENDENT | Performs standard activities independently |
| L4 | ADVANCED | Performs complex activities and supports others |
| L5 | EXPERT | Demonstrates specialist capability |

Proficiency does not independently establish:

- Formal qualification.
- Project authorisation.
- Reviewer authorisation.
- Approval authority.
- Current availability.

Use the approved organisational
competency framework where available.

## 30. Competency Evidence and Validity

The initial competency skill introduced:

- VERIFIED.
- PROVISIONAL.
- UNKNOWN.
- EXPIRED.
- SUSPENDED.

To avoid combining verification and
credential validity, the proposed
normalised model separates them.

### Verification Status

- VERIFIED
- PROVISIONAL
- UNKNOWN

### Credential Validity

- VALID
- EXPIRED
- SUSPENDED
- UNKNOWN
- NOT_APPLICABLE

This separation requires updates to
the competency skill and data schema.

A verified qualification may be expired.

An unverified qualification must not
be treated as a confirmed valid qualification.

## 31. Competency Requirement Classification

| Display Value | Machine Value |
|---|---|
| MANDATORY | MANDATORY |
| PREFERRED | PREFERRED |
| DEVELOPMENTAL | DEVELOPMENTAL |
| NOT APPLICABLE | NOT_APPLICABLE |

Mandatory requirements must be
satisfied before a candidate is
represented as verified eligible.

Preferred strengths must not compensate
for unmet mandatory requirements.

## 32. Competency Requirement Match

| Display Value | Machine Value |
|---|---|
| MEETS | MEETS |
| EXCEEDS | EXCEEDS |
| BELOW REQUIREMENT | BELOW_REQUIREMENT |
| UNVERIFIED | UNVERIFIED |
| NOT RECORDED | NOT_RECORDED |
| NOT APPLICABLE | NOT_APPLICABLE |

Do not treat missing evidence as
a confirmed competency deficiency.

## 33. Competency Eligibility

| Value | Definition |
|---|---|
| ELIGIBLE | All applicable mandatory requirements are verified as satisfied |
| INELIGIBLE | At least one applicable mandatory requirement is confirmed as unsatisfied |
| UNVERIFIED | Required evidence is insufficient to establish eligibility |

A confirmed mandatory requirement
failure takes precedence over other
unverified requirements.

## 34. Competency Suitability

| Display Value | Machine Value |
|---|---|
| HIGH MATCH | HIGH_MATCH |
| MEDIUM MATCH | MEDIUM_MATCH |
| LOW MATCH | LOW_MATCH |
| NOT ASSESSED | NOT_ASSESSED |

Assess suitability only within
the applicable eligibility framework.

Competency suitability is not the
final resource allocation recommendation.

Do not abbreviate HIGH MATCH to HIGH
in structured competency suitability fields.

## 35. Employee Availability

Authoritative assessment:

capacity-calculation and workload-analysis

| Value | Definition |
|---|---|
| AVAILABLE | Sufficient suitable capacity exists within the assessed execution window |
| LIMITED | Some suitable capacity exists but may be insufficient |
| UNAVAILABLE | No suitable capacity exists within the assessed execution window |
| UNKNOWN | Available information is insufficient to establish availability |

Availability must be assessed against
the applicable execution window.

Do not infer availability from:

- Employment status.
- Online presence.
- Calendar visibility alone.
- Total weekly hours alone.

Without a reliable task effort requirement,
report available hours and constraints
rather than asserting task-specific suitability.

## 36. Capacity Terminology

Authoritative skill:

capacity-calculation

| Term | Definition |
|---|---|
| Gross Working Capacity | Eligible scheduled working hours within the assessment period |
| Confirmed Absence Hours | Verified absence hours overlapping eligible working time |
| Net Working Capacity | Gross working capacity less confirmed absence hours |
| Non-Task Commitments | Working time committed to activities outside tracked documentation task effort |
| Reserved Capacity | Working time reserved outside the assessed documentation scope |
| Documentation Task Capacity | Net working capacity less effective non-task commitments and effective reserved capacity |

Do not deduct the same time interval
more than once.

Do not assume standard daily or
weekly working hours without an
applicable working calendar.

## 37. Workload Terminology

Authoritative skill:

workload-analysis

| Term | Definition |
|---|---|
| Original Estimated Effort | Initial approved task effort estimate |
| Actual Effort | Verified effort already expended |
| Remaining Effort | Current estimate of effort required to complete outstanding work |
| Period-Specific Effort | Remaining effort attributable to the assessed period |
| Committed Task Effort | Applicable period-specific effort committed to an employee or resource scope |
| Unallocated Capacity | Documentation task capacity less committed task effort |
| Overload Hours | Positive excess of committed task effort over documentation task capacity |
| Unused Capacity | Positive unallocated capacity |
| Unassigned Demand | Task effort not yet allocated to an accountable resource |
| Unscheduled Demand | Task effort without a reliable period allocation |

Do not assume:

Remaining Effort =
Original Estimated Effort - Actual Effort

unless an approved estimation method
explicitly supports that calculation.

## 38. Workload Utilisation

Workload utilisation represents:

Committed Task Effort
divided by
Documentation Task Capacity
multiplied by 100.

Use comparable periods, scopes,
and measurement units.

### Proposed Workload Classification

| Classification | Utilisation |
|---|---|
| AVAILABLE CAPACITY | 0% to less than 50% |
| MODERATE LOAD | 50% to less than 80% |
| HIGH LOAD | 80% to 100% |
| OVERLOADED | Greater than 100% |

Machine values:

- AVAILABLE_CAPACITY
- MODERATE_LOAD
- HIGH_LOAD
- OVERLOADED

Use the unrounded calculated value
when determining classification.

### Special Calculation Conditions

- Zero capacity and positive effort:
  NOT CALCULABLE; capacity conflict exists.

- Zero capacity and zero effort:
  NOT APPLICABLE.

- Unknown capacity or required effort:
  UNKNOWN or explicitly incomplete assessment.

Workload utilisation is not an
employee performance rating.

## 39. Capacity and Workload Forecast

| Display Value | Machine Value |
|---|---|
| CONFIRMED FORECAST | CONFIRMED_FORECAST |
| PROVISIONAL FORECAST | PROVISIONAL_FORECAST |
| UNKNOWN FORECAST | UNKNOWN_FORECAST |

A confirmed forecast uses verified
current planning inputs.

It does not guarantee future execution
or successful delivery.

Keep hypothetical scenarios separate
from confirmed operational commitments.

## 40. Allocation Feasibility

Authoritative skill:

task-allocation

| Display Value | Machine Value |
|---|---|
| FEASIBLE | FEASIBLE |
| CONDITIONALLY FEASIBLE | CONDITIONALLY_FEASIBLE |
| INFEASIBLE | INFEASIBLE |
| UNKNOWN | UNKNOWN |

Feasibility must consider applicable:

- Competency eligibility.
- Resource capacity.
- Existing workload.
- Execution window.
- Dependencies.
- Review requirements.
- Project restrictions.
- Handover requirements.

Do not equate competency eligibility
with allocation feasibility.

## 41. Allocation Recommendation

| Display Value | Machine Value |
|---|---|
| RECOMMENDED | RECOMMENDED |
| SUITABLE ALTERNATIVE | SUITABLE_ALTERNATIVE |
| CONDITIONAL | CONDITIONAL |
| NOT RECOMMENDED | NOT_RECOMMENDED |
| EXCLUDED | EXCLUDED |
| VERIFICATION REQUIRED | VERIFICATION_REQUIRED |

A RECOMMENDED candidate is not
an approved accountable owner.

An allocation recommendation must
remain separate from the applied
assignment record.

## 42. Allocation Operation Types

| Display Value | Machine Value |
|---|---|
| INITIAL ASSIGNMENT | INITIAL_ASSIGNMENT |
| REASSIGNMENT | REASSIGNMENT |
| REVIEWER ALLOCATION | REVIEWER_ALLOCATION |
| COLLABORATOR ALLOCATION | COLLABORATOR_ALLOCATION |
| BATCH ALLOCATION | BATCH_ALLOCATION |
| ALLOCATION SCENARIO | ALLOCATION_SCENARIO |

An allocation scenario is hypothetical.

Do not record it as an applied assignment.

## 43. Reassignment Reason Categories

Use the following proposed categories.

- AVAILABILITY
- WORKLOAD
- COMPETENCY
- PRIORITY
- SCHEDULE
- PROJECT
- CONTINUITY
- MANAGEMENT
- OTHER

Preserve the supporting reason
and relevant evidence.

Do not infer a competency deficiency
solely from reassignment.

## 44. Handover Status

| Display Value | Machine Value |
|---|---|
| NOT REQUIRED | NOT_REQUIRED |
| PENDING | PENDING |
| IN PROGRESS | IN_PROGRESS |
| COMPLETED | COMPLETED |
| EXCEPTION | EXCEPTION |

Handover status is independent
of task lifecycle status.

An applied ownership change does
not establish that handover is complete.

## 45. Dependency Types

| Display Value | Machine Value |
|---|---|
| FINISH-TO-START | FINISH_TO_START |
| START-TO-START | START_TO_START |
| FINISH-TO-FINISH | FINISH_TO_FINISH |
| INFORMATION-DEPENDENCY | INFORMATION_DEPENDENCY |

Dependencies must reference
valid operational subjects.

Do not invent dependencies.

Do not assume that all dependencies
prevent every task activity.

Detect unsupported circular dependency
relationships during validation.

## 46. Review Outcome

Authoritative assessment:

lifecycle-management

| Display Value | Machine Value |
|---|---|
| PENDING | PENDING |
| ACCEPTED | ACCEPTED |
| CHANGES REQUIRED | CHANGES_REQUIRED |
| REJECTED | REJECTED |
| NOT APPLICABLE | NOT_APPLICABLE |
| UNKNOWN | UNKNOWN |

Review outcome is independent
of task lifecycle status.

An accepted review does not
automatically establish document
approval, release, or task closure.

A rejected deliverable must be
evaluated against the applicable
review and lifecycle policies.

## 47. On-Hold Reason Categories

Use the following proposed categories.

- SOURCE
- CLARIFICATION
- DEPENDENCY
- CAPACITY
- AVAILABILITY
- REVIEW
- APPROVAL
- SCOPE
- PROJECT
- SYSTEM
- MANAGEMENT
- EXTERNAL
- OTHER

An on-hold record should preserve:

- Previous valid active status.
- Reason.
- Effective date.
- Supporting evidence.
- Applicable resumption conditions.

ON HOLD does not automatically
suspend approved deadlines.

## 48. Delay Cause Categories

Authoritative skill:

schedule-monitoring

Use the following proposed categories.

- SOURCE
- CLARIFICATION
- DEPENDENCY
- CAPACITY
- AVAILABILITY
- COMPETENCY
- REVIEW
- REWORK
- APPROVAL
- SCOPE
- SYSTEM
- PLANNING
- EXTERNAL
- OTHER
- UNKNOWN

Maintain confirmed causes separately
from suspected causes.

Do not assign delay responsibility
without supporting evidence.

Multiple contributing causes must
not result in duplicate counting
of the same delay duration.

## 49. Escalation Level

Authoritative skill:

escalation-assessment

| Code | Classification |
|---|---|
| L0 | MONITOR |
| L1 | TEAM LEAD ATTENTION |
| L2 | CROSS-FUNCTIONAL COORDINATION |
| L3 | MANAGEMENT ATTENTION |

These levels represent proposed
intervention requirements.

They do not independently authorise:

- External communication.
- Formal escalation initiation.
- Management notification.
- Task reassignment.
- Schedule modification.

Do not confuse escalation levels
with competency proficiency levels.

Use separate field names and
controlled value domains.

## 50. Risk Severity

| Value | Definition |
|---|---|
| LOW | Limited supported operational impact |
| MEDIUM | Material impact requiring attention |
| HIGH | Significant impact requiring elevated attention |

Risk severity must be interpreted
within its assessment context.

Risk severity does not automatically
determine task priority or escalation level.

## 51. Operational Health

Authoritative skill:

reporting-analytics

| Value | Classification |
|---|---|
| GREEN | STABLE |
| AMBER | ATTENTION REQUIRED |
| RED | SIGNIFICANT INTERVENTION REQUIRED |
| UNKNOWN | INSUFFICIENT INFORMATION |

Operational health describes an
assessed operational scope.

It is not an employee performance rating.

Do not classify operational health
as GREEN solely because adverse
conditions were not retrieved.

## 52. Reporting Status

| Value | Definition |
|---|---|
| INTERIM | Reporting period has not ended or the report is explicitly preliminary |
| FINAL | Report has been generated for the completed reporting period under the applicable reporting convention |

Report status is independent
of data completeness.

A FINAL report may contain
documented information limitations.

A FINAL report does not necessarily
constitute an approved or published report.

## 53. Reporting Time Terminology

| Term | Definition |
|---|---|
| Reporting Period | Time interval covered by a report |
| Assessment Timestamp | Time at which an assessment was performed |
| Effective Timestamp | Time at which an operational event became applicable |
| Recorded Timestamp | Time at which an event was recorded |
| Snapshot Timestamp | Time represented by a recorded operational snapshot |
| Generation Timestamp | Time at which a report was generated |

Do not treat these timestamps
as interchangeable.

## 54. Reporting Population Terminology

### Active Task Backlog

Applicable tasks in:

- NOT STARTED.
- IN PROGRESS.
- IN REVIEW.
- REWORK REQUIRED.
- ON HOLD.

### Completed Awaiting Closure

Applicable tasks in COMPLETED.

### Administratively Closed Tasks

Applicable tasks in CLOSED.

### Cancelled Tasks

Applicable tasks in CANCELLED.

Maintain cancelled tasks separately
from successfully completed tasks.

### Task Throughput

Distinct applicable tasks reaching
the defined completion condition
within a reporting period.

The treatment of reopened tasks
must follow the approved reporting convention.

### Lifecycle Event Count

Number of applicable recorded
lifecycle transition events.

Do not confuse distinct task counts
with lifecycle event counts.

## 55. Request Progress

Authoritative skill:

lifecycle-management

Task-count progress may be calculated
using applicable completed and closed
tasks divided by the applicable
approved task population.

Exclude cancelled tasks only when
the corresponding scope removal
or replacement has been authorised
and appropriately reconciled.

Do not represent incomplete task
breakdown as complete request scope.

Do not report 100% request progress
solely because unfinished tasks
were cancelled.

A zero denominator does not
represent successful completion.

Request progress does not establish:

- Request closure.
- Document approval.
- Document release.
- Stakeholder acceptance.

## 56. Proposed Request Intake Status

Request intake status must remain
separate from task lifecycle.

The following initial model is proposed:

| Display Value | Machine Value |
|---|---|
| PENDING VALIDATION | PENDING_VALIDATION |
| CLARIFICATION REQUIRED | CLARIFICATION_REQUIRED |
| APPROVED | APPROVED |
| REJECTED | REJECTED |
| WITHDRAWN | WITHDRAWN |

This is a proposed request-level model.

The final request lifecycle, intake
transitions, and closure rules require
review during the SharePoint data
architecture phase.

Do not automatically use task
lifecycle values for request records.

## 57. Approval Terminology

Use the following proposed approval
decision values.

- PENDING
- APPROVED
- REJECTED
- WITHDRAWN
- EXPIRED

Approval must reference:

- Approved operation.
- Target records.
- Permitted changes.
- Authorised approver.
- Approval timestamp.
- Applicable source versions.
- Validity conditions.

Approval is not the same as
operation execution.

## 58. Operation Execution Outcome

Use the following proposed
execution outcome values.

| Value | Definition |
|---|---|
| NOT_EXECUTED | No operation has been applied |
| SUCCEEDED | The operation completed and the resulting state was verified |
| FAILED | The operation did not achieve its intended result and the failure state is established |
| PARTIALLY_SUCCEEDED | Some authorised changes succeeded while others did not |
| UNVERIFIED | The resulting operational state cannot be established |

An unverified operation must be
reconciled before retrying.

Do not report successful modification
without verifying the resulting state.

## 59. Operational Access Classification

| Value | Definition |
|---|---|
| READ_ONLY | Retrieves information and performs assessments without modifying external operational records |
| APPROVAL_CONTROLLED_WRITE | Permits defined operational changes after authorised approval and backend validation |
| READ_WITH_OPTIONAL_APPROVED_WRITE | Read-only by default, with defined optional authorised modifications |

Access classification describes
the intended workflow boundary.

Actual access must be enforced
through runtime permissions and
backend authorisation.

## 60. Machine-Readable Naming Conventions

Use the following proposed conventions.

### Field Names

Use lowercase snake_case.

Examples:

- task_id
- request_id
- lifecycle_status
- assignment_status
- readiness_status
- schedule_condition
- assessment_timestamp
- approved_due_date

### Controlled Enumeration Values

Use uppercase snake_case for
normalised machine-readable values.

Examples:

- NOT_STARTED
- IN_PROGRESS
- PARTIALLY_READY
- HIGH_MATCH
- AVAILABLE_CAPACITY
- NOT_CALCULABLE

### Existing Domain Codes

Preserve established domain codes
where they are intentionally defined.

Examples:

- NEW-DOC
- DOC-REV
- TECH-REV
- ENG-CLAR
- L0
- L1
- L2
- L3

Do not automatically transform
domain codes into different identifiers.

### Display Values

Use human-readable labels in
operational reports and user interfaces.

Maintain explicit mappings between
machine values and display values.

Do not depend on unrestricted
string replacement for value mapping.

## 61. Identifier Conventions

The following identifier prefixes
are proposed.

| Entity | Prefix |
|---|---|
| Documentation Request | REQ |
| Documentation Task | TASK |
| Employee | EMP |
| Competency | CMP |
| Clarification | CLR |
| Assessment | ASM |
| Assignment Event | ASN |
| Lifecycle Event | LCE |
| Workload Snapshot | WLD |
| Schedule History Event | SCH |
| Escalation | ESC |
| Operational Report | RPT |
| Approval | APR |
| Operation | OPR |

Illustrative identifiers:

- REQ-00125
- TASK-00125
- EMP-004
- CLR-00018
- ASM-CAP-00125
- OPR-00125

Identifiers must be generated
through an authorised mechanism.

Do not assume that illustrative
identifiers represent actual records.

Do not generate permanent operational
identifiers solely through language
model text generation.

Human-readable identifiers must not
replace authoritative external system
record identifiers where those are required.

## 62. Date and Time Conventions

Use ISO 8601 representations.

### Date-Only Example

2026-12-15

### Timestamp Example

2026-12-15T10:30:00+05:30

### UTC Timestamp Example

2026-12-15T05:00:00Z

Maintain explicit timezone information
for timestamp-based calculations.

Distinguish date-only commitments
from timestamp-based commitments.

Do not silently convert a date-only
deadline into midnight at the beginning
of the specified date.

Use approved organisational cutoff
conventions.

## 63. Assessment Period Convention

Use explicit period boundaries.

The proposed machine-readable convention
is an inclusive start and exclusive end.

Example:

period_start: 2026-12-14
period_end_exclusive: 2026-12-19

This represents the dates
14 December through 18 December.

Apply the appropriate working
calendar within that period.

Do not assume that every calendar
day is an eligible working day.

## 64. Numerical Conventions

Use:

- Hours for task effort and capacity.
- Explicit units for duration.
- Numeric values for calculated quantities.
- Explicit percentage fields for ratios
  represented as percentages.
- Null for unavailable numerical values,
  accompanied by an applicable value status.

Do not use text placeholders such as
UNKNOWN inside numerical fields.

Example:

documentation_capacity_hours: null
capacity_value_status: UNKNOWN

Preserve negative unallocated capacity
when overload exists.

Do not round intermediate calculations
unless required by approved policy.

## 65. Boolean Conventions

Use actual Boolean values in
machine-readable records.

Examples:

- true
- false

Do not substitute strings such as:

- "yes"
- "no"
- "true"
- "false"

Use null where a Boolean condition
is genuinely unknown and the
applicable schema permits it.

Unknown is not equivalent to false.

## 66. Controlled Value Validation

Validate controlled values against:

- Applicable entity type.
- Applicable field.
- Applicable schema version.
- Applicable policy version.
- Approved value domain.

A valid value in one field may
be invalid in another field.

Example:

OVERDUE is valid for schedule_condition.

OVERDUE is invalid for lifecycle_status.

Reject unsupported machine values
rather than silently interpreting them.

Legacy display values may be accepted
through an explicit normalisation mapping.

## 67. Cross-Field Consistency Rules

Validate applicable relationships
between operational fields.

Examples:

- ASSIGNED requires a valid recorded owner.
- UNASSIGNED requires confirmed absence of an owner.
- IN REVIEW requires applicable review evidence.
- COMPLETED requires verified completion evidence.
- ON HOLD requires an applicable reason.
- OVERDUE requires an applicable approved deadline.
- ELIGIBLE requires verified mandatory eligibility.
- SUCCEEDED requires verified operation outcome.

Do not introduce false constraints.

The following combination may be valid:

- Lifecycle status: IN PROGRESS.
- Assignment status: ASSIGNED.
- Readiness: BLOCKED.
- Priority: HIGH.
- Schedule condition: OVERDUE.

Assess each dimension independently.

## 68. Historical Record Preservation

When an operational value changes,
preserve applicable:

- Previous value.
- New value.
- Effective timestamp.
- Recorded timestamp.
- Change reason.
- Source evidence.
- Authorised approver.
- Operation identifier.
- Record version.
- Applicable policy version.

Do not overwrite historical meaning
when controlled vocabulary changes.

Maintain explicit legacy mappings
where required.

## 69. Authoritative Ownership

| Domain | Authoritative Component |
|---|---|
| Communication disposition | email-classification |
| Activity categories | email-classification |
| Missing information severity | task-extraction |
| Priority | priority-assessment |
| Readiness | priority-assessment |
| Competency eligibility | competency-assessment |
| Competency suitability | competency-assessment |
| Working capacity | capacity-calculation |
| Lifecycle status | lifecycle-management |
| Review outcome | lifecycle-management |
| Allocation feasibility | task-allocation |
| Allocation recommendation | task-allocation |
| Committed effort | workload-analysis |
| Workload classification | workload-analysis |
| Schedule condition | schedule-monitoring |
| Delay causes | schedule-monitoring |
| Escalation level | escalation-assessment |
| Operational health | reporting-analytics |
| Reporting definitions | reporting-analytics |

This document consolidates terminology.

Detailed assessment rules remain
with their authoritative skills.

## 70. Configuration and Schema Implementation

The terminology model should
eventually be represented through
version-controlled configuration
and executable schemas.

Proposed implementation files include:

- config/status-definitions.json
- config/classification-definitions.json
- config/terminology-mappings.json
- config/operational-policy.json
- schemas/task.schema.json
- schemas/request.schema.json
- schemas/assessment.schema.json
- schemas/operation.schema.json

These paths are proposed and
have not yet been implemented.

Do not maintain conflicting
enumeration definitions across
multiple executable components.

## 71. MCP Integration Requirements

MCP tools should expose clearly
defined input and output contracts.

Where applicable, tool inputs must:

- Validate entity identifiers.
- Validate controlled values.
- Validate numerical units.
- Validate date and time formats.
- Validate required fields.
- Validate permitted field changes.
- Validate applicable approval scope.
- Reject unsupported operational values.

Tool responses should distinguish:

- Retrieved information.
- Assessment findings.
- Applied changes.
- Operation failures.
- Unverified outcomes.

Do not treat a natural-language
success message as sufficient
verification of a record modification.

## 72. SharePoint Implementation Requirements

During SharePoint data architecture:

- Map controlled values to appropriate field types.
- Define stable internal field names.
- Define display labels.
- Establish required and optional fields.
- Define lookup relationships.
- Establish authoritative owner relationships.
- Preserve historical records.
- Validate external system identifiers.
- Establish concurrency controls where supported.

Use SharePoint Choice fields where
appropriate for controlled operational values.

Evaluate derived fields separately
from manually maintained fields.

Do not assume that all assessment
values must be permanently stored.

## 73. Terminology Migration Requirements

Review existing command and skill
files for the following inconsistencies.

### Correction 1

Remove URGENT from documentation
activity categories.

### Correction 2

Remove industry-specific references
from generic operational workflows.

### Correction 3

Do not use UNASSIGNED as a
task lifecycle status.

### Correction 4

Separate competency verification
from credential validity.

### Correction 5

Use HIGH MATCH rather than HIGH
for competency suitability.

### Correction 6

Separate capacity calculation from
committed workload calculation.

### Correction 7

Separate task lifecycle from
schedule condition.

### Correction 8

Separate approval from execution.

### Correction 9

Separate report status from
data completeness and publication.

### Correction 10

Reconcile cancelled task scope
before calculating request progress.

### Correction 11

Standardise machine-readable
enumeration values.

### Correction 12

Standardise date, timestamp,
and assessment period conventions.

## 74. Validation Scenarios

Include at least the following
validation scenarios.

| Test ID | Scenario | Expected Result |
|---|---|---|
| TERM-001 | OVERDUE used as lifecycle status | Reject |
| TERM-002 | URGENT used as activity category | Reject |
| TERM-003 | UNASSIGNED used as assignment status with no owner | Accept |
| TERM-004 | ASSIGNED used without an owner | Reject or flag inconsistency |
| TERM-005 | IN PROGRESS with BLOCKED readiness | Accept when supported |
| TERM-006 | CRITICAL priority with BLOCKED readiness | Accept when supported |
| TERM-007 | HIGH MATCH competency suitability | Accept |
| TERM-008 | HIGH competency suitability | Reject or explicitly normalise legacy input |
| TERM-009 | Verified but expired qualification | Preserve both conditions |
| TERM-010 | Unknown capacity converted to zero | Reject |
| TERM-011 | Negative unallocated capacity | Accept |
| TERM-012 | Zero capacity with positive committed effort | Flag capacity conflict |
| TERM-013 | Approved operation not executed | Preserve separate conditions |
| TERM-014 | Operation success without verification | Report UNVERIFIED |
| TERM-015 | Completed task awaiting closure | Accept |
| TERM-016 | Final report with incomplete data | Accept with limitations |
| TERM-017 | Date-only deadline without configured cutoff | Flag applicable assumption |
| TERM-018 | Unknown Boolean converted to false | Reject |
| TERM-019 | Cancelled tasks incorrectly produce 100% request progress | Reject calculation |
| TERM-020 | Closed task reopened without exceptional approval | Reject operation |

These scenarios require executable
validation during the testing phase.

## 75. Change Management

When introducing a new operational term:

1. Identify the operational concept.
2. Review existing terminology.
3. Establish the authoritative owner.
4. Define the permitted values.
5. Define machine-readable mappings.
6. Review cross-field relationships.
7. Review historical compatibility.
8. Update applicable schemas.
9. Update affected components.
10. Update validation scenarios.
11. Update this specification.

Do not introduce undocumented
controlled values.

## 76. Implementation Status

This document establishes the
proposed terminology baseline.

The following remain pending:

- Command terminology refactoring.
- Skill terminology consolidation.
- Agent output normalisation.
- Final request lifecycle design.
- Clarification lifecycle validation.
- Escalation lifecycle consolidation.
- SharePoint field implementation.
- JSON schema implementation.
- MCP contract implementation.
- Deterministic validation scripts.
- Runtime integration testing.

This specification does not establish
that the proposed terminology is
currently enforced by Claude Code
or any external operational system.