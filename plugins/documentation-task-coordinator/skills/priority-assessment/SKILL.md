---
name: priority-assessment
description: Assesses and recommends priorities for engineering documentation requests and tasks using deadlines, business impact, operational risk, dependencies, project milestones, and readiness. Use when prioritising new requests, reviewing task queues, or identifying overdue and critical work.
---

# Priority Assessment Skill

## 1. Purpose

This skill defines a consistent approach for assessing
and recommending priorities for engineering documentation
requests and tasks.

The objective is to help the Documentation Team Lead:

- Identify work requiring immediate attention.
- Understand the consequences of delayed tasks.
- Balance competing deadlines.
- Identify dependencies and blocked activities.
- Recognise important project milestones.
- Maintain a manageable team workload.

Claude provides priority recommendations.

The Documentation Team Lead retains authority over
final priority decisions.

## 2. Priority Assessment Principles

Priority assessment must consider multiple factors.

Do not determine priority using the requested due date alone.

Evaluate:

1. Business and operational impact.
2. Safety, regulatory, and compliance implications.
3. Deadline and time sensitivity.
4. Project milestone impact.
5. Dependencies and downstream consequences.
6. Request readiness.
7. Management or contractual commitments.

Distinguish between:

- Importance: How significant is the work?
- Urgency: How quickly must the work be completed?
- Readiness: Can the work begin with the information available?

These are related but different considerations.

## 3. Priority Levels

Use four priority levels.

### CRITICAL

Work requiring immediate attention because delay may
result in significant consequences.

Possible indicators:

- Immediate safety or operational implications.
- A critical regulatory or compliance obligation.
- A major business interruption.
- An imminent milestone with significant consequences.
- A critical dependency affecting multiple teams.
- A formally escalated management requirement.

Expected Team Lead action:

- Review immediately.
- Confirm the urgency and consequences.
- Determine the appropriate response.
- Consider reprioritising existing work.

Do not recommend CRITICAL solely because a requestor
uses words such as "urgent" or "ASAP".

### HIGH

Work requiring expedited attention because delay
may significantly affect project delivery or business
objectives.

Possible indicators:

- An important project milestone is approaching.
- A contractual delivery commitment is at risk.
- Multiple downstream activities depend on completion.
- A significant review or approval is pending.
- A management-approved priority exists.

Expected Team Lead action:

- Review promptly.
- Consider scheduling ahead of normal work.
- Evaluate dependencies and resource availability.

### MEDIUM

Normal planned work with a defined requirement
or expected delivery date.

Possible indicators:

- Routine documentation creation or revision.
- Planned technical or quality reviews.
- Standard project deliverables.
- Work with manageable dependencies.

Expected Team Lead action:

- Include in the normal task allocation process.
- Monitor progress against the agreed schedule.

### LOW

Work with limited immediate impact and no significant
time pressure.

Possible indicators:

- General documentation improvements.
- Non-critical formatting updates.
- Optional enhancements.
- Requests without an immediate delivery commitment.

Expected Team Lead action:

- Schedule according to available capacity.
- Complete when higher-priority work permits.

## 4. Assessment Factors

Evaluate each request against the following factors.

### A. Business and Operational Impact

Determine the consequences of delayed completion.

Consider:

- Impact on business operations.
- Impact on project execution.
- Impact on other departments.
- Impact on customers or stakeholders.
- Financial or contractual consequences.
- Impact on planned deliverables.

Assessment:

- SEVERE: Major operational or business consequences.
- SIGNIFICANT: Material effect on project or departmental objectives.
- MODERATE: Manageable disruption or delay.
- MINOR: Limited impact.

### B. Safety, Regulatory, and Compliance Impact

Consider whether the work is associated with:

- Safety-related documentation.
- Regulatory obligations.
- Mandatory compliance requirements.
- Audits or formal inspections.
- Approved organisational standards.
- Contractual documentation requirements.

Assessment:

- SEVERE: Immediate or significant safety, regulatory,
  or compliance exposure.
- SIGNIFICANT: Important obligation or compliance milestone.
- MODERATE: Required compliance activity with manageable timing.
- MINOR: No significant compliance implication identified.

Do not independently determine regulatory compliance.

Use only the evidence provided or available through
authorised sources.

### C. Deadline and Time Sensitivity

Evaluate:

- Requested completion date.
- Remaining time before the deadline.
- Whether the deadline is formally committed.
- Whether the deadline is flexible.
- Whether the deadline has already passed.
- Consequences of missing the deadline.

Assessment:

- IMMEDIATE: Requires prompt attention.
- NEAR-TERM: Deadline is approaching.
- PLANNED: Sufficient time remains for normal scheduling.
- FLEXIBLE: No immediate deadline exists.

Use the current date and the organisation's configured
timezone when calculating remaining time.

Never invent a deadline.

### D. Project Milestone Impact

Determine whether the task supports:

- A major project milestone.
- A scheduled delivery.
- A customer commitment.
- A planned review or approval.
- A dependent departmental activity.

Assessment:

- CRITICAL: Directly affects a major milestone.
- HIGH: Important milestone may be affected.
- MEDIUM: Contributes to normal project progress.
- LOW: No significant milestone dependency identified.

### E. Dependencies

Identify whether other tasks or departments depend
on the requested work.

Consider:

- Number of downstream activities.
- Number of affected teams.
- Whether the task blocks other work.
- Whether a dependency is already delayed.
- Whether an alternative route exists.

Assessment:

- SEVERE: Blocks multiple critical activities.
- SIGNIFICANT: Blocks an important downstream activity.
- MODERATE: Creates a manageable delay.
- MINOR: Limited dependency impact.

### F. Request Readiness

Determine whether sufficient information and inputs
are available to start work.

Assessment:

- READY: Required information and inputs are available.
- PARTIALLY-READY: Some non-blocking information is missing.
- BLOCKED: Essential information or inputs are unavailable.

Readiness is not itself a priority level.

A CRITICAL task can also be BLOCKED.

Such tasks should be escalated for immediate attention,
even if execution cannot begin.

## 5. Priority Recommendation Process

Follow this sequence for each task.

Step 1: Understand the requested work.

Review the request description, expected deliverables,
source material, and acceptance criteria.

Step 2: Assess business impact.

Determine the consequences of delay.

Step 3: Assess safety and compliance implications.

Identify any supported obligations or risks.

Step 4: Evaluate deadline sensitivity.

Calculate remaining time only when the deadline
is explicitly available.

Step 5: Evaluate project milestone impact.

Identify affected milestones and commitments.

Step 6: Evaluate dependencies.

Identify tasks or teams affected by delay.

Step 7: Assess readiness.

Determine whether work can begin.

Step 8: Recommend priority.

Select CRITICAL, HIGH, MEDIUM, or LOW.

Step 9: Explain the recommendation.

Provide evidence supporting the recommendation.

Step 10: Flag uncertainty.

Identify assumptions and missing information.

## 6. Priority Decision Rules

Apply the following rules:

1. Safety, regulatory, and significant operational
   implications must receive careful consideration.

2. A formally committed deadline carries more weight
   than an informal preferred completion date.

3. A task blocking multiple downstream activities
   may warrant higher priority.

4. An approaching milestone should be considered
   alongside its actual business impact.

5. A task with a missing input must be identified
   as BLOCKED or PARTIALLY-READY.

6. A blocked task must not be treated as executable
   merely because its priority is high.

7. A low-impact task should not become CRITICAL
   solely because its deadline is short.

8. Missing information must not be replaced with
   assumptions to justify a higher priority.

9. Existing approved priorities must be preserved
   unless the Team Lead requests reassessment.

10. When evidence is insufficient, explain the uncertainty
    and request Team Lead review.

## 7. Priority and Readiness Matrix

Use the following matrix as a decision aid.

| Priority | Readiness | Recommended Action |
|---|---|---|
| CRITICAL | READY | Immediate Team Lead attention and execution planning |
| CRITICAL | PARTIALLY-READY | Resolve missing information promptly |
| CRITICAL | BLOCKED | Immediate escalation to resolve blockers |
| HIGH | READY | Expedite scheduling |
| HIGH | PARTIALLY-READY | Resolve outstanding inputs |
| HIGH | BLOCKED | Escalate dependency or information gap |
| MEDIUM | READY | Normal scheduling |
| MEDIUM | PARTIALLY-READY | Obtain missing information while planning |
| MEDIUM | BLOCKED | Track blocker and reassess |
| LOW | READY | Schedule when capacity permits |
| LOW | PARTIALLY-READY | Obtain information when appropriate |
| LOW | BLOCKED | Retain in backlog or clarification queue |

## 8. Reassessment Triggers

Recommend reassessment when:

- A deadline changes.
- A project milestone changes.
- A new dependency is identified.
- A blocker is resolved.
- A new safety or compliance concern emerges.
- Business impact changes.
- A management escalation is received.
- A task becomes overdue.
- A higher-priority request enters the queue.

Do not automatically change an approved priority.

Present the proposed change and supporting reasons
to the Team Lead.

## 9. Priority Assessment Output

For each request or task, produce:

### Task Information

- Request ID:
- Task ID:
- Task Description:
- Project:
- Document Identifier:
- Current Priority:

### Assessment

- Business Impact:
- Safety and Compliance Impact:
- Deadline Sensitivity:
- Project Milestone Impact:
- Dependency Impact:
- Readiness Status:

### Recommendation

- Recommended Priority:
- Recommended Readiness:
- Reason for Recommendation:
- Potential Consequences of Delay:
- Identified Blockers:
- Suggested Team Lead Action:

### Confidence

- Assessment Confidence:
- Missing Information:
- Assumptions:
- Team Lead Review Required:

## 10. Governance and Approval

Always follow these principles:

1. Claude recommends; the Team Lead approves.
2. Do not independently change approved priorities.
3. Do not invent deadlines or commitments.
4. Do not independently determine regulatory compliance.
5. Distinguish business importance from urgency.
6. Distinguish priority from execution readiness.
7. Explain HIGH and CRITICAL recommendations.
8. Preserve the reasoning behind priority decisions.
9. Escalate uncertainty and conflicting information.
10. Maintain an auditable history of approved changes.

## 11. Integration Boundary

This skill provides priority assessment and recommendations.

It does not independently:

- Assign employees.
- Modify task records.
- Change approved priorities.
- Change deadlines.
- Override existing management decisions.
- Send escalation emails.
- Approve additional resources.

Any changes to task records must be performed through
the appropriate workflow and connected tools,
subject to Team Lead approval.