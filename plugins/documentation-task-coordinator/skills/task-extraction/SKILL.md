---
name: task-extraction
description: Extracts structured documentation request information from engineering emails, conversations, and accessible attachments. Use when converting incoming emails into documentation requests or identifying task requirements, deliverables, deadlines, dependencies, and missing information.
---

# Task Extraction Skill

## 1. Purpose

This skill defines how to extract structured information
from incoming engineering documentation requests.

The objective is to convert unstructured email content
into consistent, traceable request information that can
be reviewed by the Documentation Team Lead.

Extracted information may subsequently be used to:

- Create documentation request records.
- Generate one or more tasks under a request.
- Identify missing information.
- Recommend task allocation.
- Track deadlines and dependencies.
- Generate workload and progress reports.

Preserve the original meaning of the request.

Never invent information that is not supported by the
email, conversation, or accessible supporting material.

## 2. Information Sources

Use the following sources when available:

1. Email subject.
2. Email body.
3. Sender information.
4. Email conversation history.
5. Email attachments.
6. References to existing requests or tasks.
7. Accessible project or document information.
8. Existing records in the task management system.

Distinguish information explicitly provided in the email
from information obtained from other sources.

If an attachment cannot be accessed or interpreted,
report that limitation.

Do not assume that an attachment contains information
that has not actually been inspected.

## 3. Request Identification

Extract the following identification information:

| Field | Description |
|---|---|
| Source Email ID | Unique identifier of the original email |
| Email Subject | Original email subject |
| Requestor Name | Name of the person raising the request |
| Requestor Email | Email address of the sender |
| Department | Requestor's department, if available |
| Received Date | Date and time the email was received |
| Conversation ID | Email conversation or thread identifier |
| Existing Request ID | Related request identifier, if available |
| Existing Task ID | Related task identifier, if available |

The Source Email ID should be retained wherever possible
to support traceability and auditability.

Do not generate an email identifier yourself.

If the connected email system does not expose an identifier,
mark it as unavailable.

## 4. Project and Document Information

Extract project and document-related information.

### Project Information

- Project name.
- Project identifier.
- Programme or business unit.
- Relevant department or functional team.
- Project milestone, if mentioned.

### Document Information

- Document title.
- Document number or identifier.
- Document type.
- Current revision or version.
- Requested revision or version.
- Document status, if stated.
- Related documents or references.
- Applicable documentation standard, if mentioned.

If a document identifier is missing, do not attempt to
invent one based on its title.

Use "Not provided" where information is unavailable.

## 5. Documentation Activity

Identify the actual work requested.

Possible activities include:

- Creating new documentation.
- Revising existing documentation.
- Reviewing technical content.
- Reviewing documentation quality.
- Preparing illustrations or diagrams.
- Validating document content.
- Incorporating review comments.
- Obtaining formal approval.
- Preparing documents for release.
- Updating document records.
- Providing technical clarification.

For each activity, extract:

| Field | Description |
|---|---|
| Activity | Type of work requested |
| Task Description | Clear description of the required work |
| Expected Deliverable | Output expected from the activity |
| Source Material | Inputs required to perform the work |
| Acceptance Criteria | Conditions for considering the work complete |
| Additional Instructions | Other relevant requirements |

Separate independent activities when the email requests
multiple deliverables.

Do not automatically convert every sentence in an email
into a separate task.

A task should represent a distinct, manageable unit of work.

## 6. Dates and Deadlines

Extract all relevant dates.

| Field | Description |
|---|---|
| Request Date | Date the request was received |
| Requested Start Date | Requested commencement date |
| Requested Due Date | Explicitly requested completion date |
| Project Milestone Date | Relevant project milestone |
| Dependency Date | Date by which an input or dependency is expected |

### Date Extraction Rules

1. Preserve explicitly stated dates.
2. Identify the date format and interpret it consistently.
3. Use the organisation's configured timezone.
4. Distinguish requested deadlines from inferred deadlines.
5. Do not calculate or invent a due date unless instructed.
6. Flag conflicting dates.
7. Flag deadlines that have already passed.
8. Do not interpret ambiguous expressions such as
   "next Friday" without an appropriate reference date.

If a date is not specified, record "Not provided".

## 7. Dependencies and Prerequisites

Identify conditions that must be satisfied before work
can begin or continue.

Examples:

- Engineering data must be received.
- Source documents must be approved.
- Technical clarification must be provided.
- Previous revision must be available.
- Review comments must be incorporated.
- Another team must complete a related activity.

For each dependency, extract:

- Dependency description.
- Responsible department or person, if known.
- Expected availability date, if stated.
- Related Request ID or Task ID, if available.
- Impact if the dependency is delayed.

Distinguish confirmed dependencies from assumptions.

## 8. Attachments and Supporting Material

For each accessible attachment, identify:

- File name.
- File type.
- Document identifier, if present.
- Revision or version, if present.
- Apparent purpose.
- Relationship to the requested work.

Where supported, inspect the attachment to identify
relevant technical information.

Do not assume that an attachment is the approved
source document.

Flag the following situations:

- Required attachments are missing.
- Multiple versions appear to exist.
- Revision information conflicts.
- An attachment cannot be opened.
- The email references a file that is not included.
- The attachment appears unrelated to the request.

Do not modify, delete, or redistribute attachments
during the extraction process.

## 9. Multiple Tasks Under One Request

One incoming email may contain several independent
documentation activities.

Example:

"Please revise the existing document, prepare the
associated diagrams, and arrange an independent review."

Possible task breakdown:

| Task | Activity | Expected Deliverable |
|---|---|---|
| Task 1 | Document revision | Revised document |
| Task 2 | Illustration preparation | Updated diagrams |
| Task 3 | Technical review | Completed review record |

All three tasks should remain associated with the
same parent Request ID.

Use a single Request ID for the original request and
separate Task IDs for individual work items.

Create separate tasks only when the activities have
distinct deliverables or can be independently managed.

## 10. Missing Information Assessment

Identify information that may be necessary to process
or execute the request.

Examples:

- Missing document identifier.
- Unspecified revision.
- Unclear expected deliverable.
- Missing source material.
- Unspecified acceptance criteria.
- Missing requested completion date.
- Unclear review responsibility.
- Unidentified project or department.

For each missing item, report:

| Field | Description |
|---|---|
| Missing Information | What is unavailable |
| Reason Required | Why the information matters |
| Impact | Whether work can proceed without it |
| Suggested Action | What clarification may be needed |

Classify the impact as:

- BLOCKING: Work cannot reasonably proceed.
- NON-BLOCKING: Work may proceed, but clarification is desirable.
- INFORMATIONAL: Useful context but not essential.

Do not automatically send clarification requests.

## 11. Extraction Confidence

Assign a confidence level to the extracted information:

HIGH:
Information is explicitly stated and unambiguous.

MEDIUM:
Information is available but requires contextual
interpretation.

LOW:
Information is incomplete, ambiguous, or potentially
inconsistent.

Confidence should be assessed at field level wherever
possible.

Do not assign one high confidence score to an entire
request if important individual fields remain uncertain.

## 12. Structured Extraction Output

Produce the following output for every actionable request.

### A. Request Identification

- Request ID: Pending
- Source Email ID:
- Email Subject:
- Requestor:
- Requestor Email:
- Department:
- Received Date:
- Conversation ID:

### B. Project Information

- Project Name:
- Project ID:
- Business Unit:
- Related Milestone:

### C. Document Information

- Document Title:
- Document ID:
- Document Type:
- Current Revision:
- Requested Revision:
- Document Status:

### D. Request Details

- Primary Activity:
- Request Description:
- Expected Deliverables:
- Source Material:
- Acceptance Criteria:
- Additional Instructions:

### E. Schedule Information

- Requested Start Date:
- Requested Due Date:
- Project Milestone Date:
- Dependencies:
- Date Conflicts:

### F. Attachment Information

- Attachment Names:
- Relevant References:
- Missing Attachments:
- Access or Interpretation Issues:

### G. Task Breakdown

For each proposed task:

- Proposed Task Name:
- Task Description:
- Expected Deliverable:
- Required Inputs:
- Dependencies:
- Suggested Completion Date:
- Related Document ID:

### H. Missing Information

- Missing Fields:
- Blocking Issues:
- Non-Blocking Issues:
- Suggested Clarifications:

### I. Confidence Assessment

- Overall Extraction Confidence:
- Uncertain Fields:
- Supporting Evidence:

## 13. Data Integrity and Governance

Always follow these principles:

1. Preserve the original meaning of the request.
2. Never invent document identifiers or project names.
3. Never invent deadlines or acceptance criteria.
4. Distinguish explicit facts from inferred information.
5. Retain the source email reference.
6. Do not discard secondary deliverables.
7. Do not create duplicate requests.
8. Do not assume attachments are approved source material.
9. Do not modify existing records through this skill alone.
10. Do not assign tasks to employees.
11. Escalate conflicting or ambiguous information.
12. Keep the Documentation Team Lead responsible
    for final approval.

## 14. Integration Boundary

This skill is responsible for extracting and structuring
request information.

It does not independently:

- Create SharePoint records.
- Assign tasks.
- Change task status.
- Send emails.
- Approve deadlines.
- Approve technical content.
- Close requests.

These actions must be handled by the appropriate
workflow commands and connected tools, subject to
Team Lead approval.