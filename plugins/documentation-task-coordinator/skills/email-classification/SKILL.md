---
name: email-classification
description: Classifies engineering documentation mailbox emails into request types and intake dispositions. Use when processing incoming emails, identifying new documentation work, recognising task updates, or identifying messages requiring clarification.
---

# Email Classification Skill

## 1. Purpose

This skill defines how incoming emails to the shared
Engineering Documentation mailbox must be classified.

The objective is to help the Documentation Team Lead
distinguish between new documentation work, updates to
existing work, informational messages, and requests
requiring clarification.

Classification must be consistent, explainable, and
traceable to the original email.

## 2. Classification Model

Every email must receive two independent classifications:

1. Primary Request Category
2. Email Disposition

Urgency must be assessed separately.

Do not confuse the type of work requested with the
urgency of completing that work.

## 3. Primary Request Categories

Assign one primary category based on the main
documentation activity requested.

| Code | Category | Definition |
|---|---|---|
| NEW-DOC | New Documentation | Creation of new technical documentation |
| DOC-REV | Document Revision | Modification of existing documentation |
| TECH-REV | Technical Review | Technical examination of documentation for accuracy |
| ENG-CLAR | Engineering Clarification | Request for clarification of engineering information |
| QA-REV | Quality Review | Quality review against applicable documentation requirements |
| DOC-VAL | Document Validation | Verification that documentation meets specified acceptance criteria |
| DOC-APP | Document Approval | Formal approval of a document |
| DOC-REL | Document Release | Preparation or coordination of an approved document for release |
| OTHER | Other | Requests that do not fit the categories above |

### Classification Guidance

NEW-DOC:
- Creation of a new technical manual.
- Preparation of a new operating procedure.
- Development of a new installation or maintenance instruction.
- Creation of a new technical specification.
- Preparation of new engineering illustrations or diagrams.

DOC-REV:
- Revision of an existing technical procedure.
- Incorporation of engineering changes.
- Amendment of an existing technical manual.
- Update of drawings, diagrams, or illustrations.
- Correction of existing technical content.

TECH-REV:
- Technical review of a procedure.
- Verification of technical accuracy.
- Review of engineering references and source data.
- Examination of technical content for consistency.

ENG-CLAR:
- Request for missing technical information.
- Clarification of conflicting engineering instructions.
- Explanation of an ambiguous engineering requirement.
- Resolution of discrepancies in source information.

QA-REV:
- Independent quality review.
- Compliance review against documentation standards.
- Review of terminology, formatting, and editorial quality.
- Verification of adherence to established writing conventions.

DOC-VAL:
- Verification of document completeness.
- Validation against an approved checklist.
- Confirmation that specified acceptance criteria are met.
- Verification of required content and supporting references.

DOC-APP:
- Request for formal technical or managerial approval.
- Approval of a completed document.
- Review and authorisation before publication or release.

DOC-REL:
- Coordination of approved document release.
- Preparation of release packages.
- Publication or distribution coordination.
- Release-status tracking.

OTHER:
- General administrative correspondence.
- Requests unrelated to documentation activities.
- Messages that cannot reasonably be classified.

If an email contains multiple independent activities,
identify the primary activity and record the additional
activities separately.

Do not discard secondary work requirements.

## 4. Email Dispositions

Assign exactly one disposition to every email.

### ACTIONABLE-REQUEST

Use when the email introduces new documentation work.

Examples:
- An engineering department requests a new technical procedure.
- A project manager requests revision of an existing manual.
- A technical team requests an independent document review.

Expected action:
- Extract the request details.
- Identify missing information.
- Check for duplicates.
- Prepare a proposed request record.

### TASK-UPDATE

Use when the email provides information about an
existing request or task.

Examples:
- An engineer provides revised source information.
- A reviewer submits comments.
- A requestor changes the expected completion date.
- A Team Lead receives confirmation that work is complete.

Expected action:
- Identify the related Request ID or Task ID.
- Summarise the update.
- Identify any proposed changes to the existing record.

Do not create a new request unless the email introduces
additional independent work.

### INFORMATION-ONLY

Use when the email does not require documentation work
or a change to an existing task.

Examples:
- General project announcements.
- Distribution of information for awareness.
- Meeting invitations without an assigned documentation action.
- General correspondence.

Expected action:
- Record the classification in the intake report.
- Do not create a task.

### CLARIFICATION-REQUIRED

Use when the email appears to request work but lacks
sufficient information to determine the required action.

Examples:
- The document identifier is missing.
- The requested revision is unclear.
- The deliverable is not specified.
- The email contains contradictory instructions.
- Required engineering source information is unavailable.

Expected action:
- Explain what is unclear.
- Identify the missing information.
- Prepare a clarification item for Team Lead review.

Do not automatically send a clarification email.

## 5. Urgency Assessment

Assess urgency independently of the primary request category.

Use the following urgency levels:

| Level | Meaning |
|---|---|
| CRITICAL | Immediate operational, safety, regulatory, or major project impact |
| HIGH | Significant time sensitivity or an important milestone at risk |
| MEDIUM | Normal work with a defined delivery expectation |
| LOW | No immediate deadline or operational impact identified |

### Important Rules

- An urgent document revision remains DOC-REV.
- An urgent technical review remains TECH-REV.
- Urgency does not replace the primary request category.
- Do not infer urgency solely from capital letters or emphatic language.
- Do not treat every short deadline as CRITICAL.
- Explain the evidence supporting HIGH or CRITICAL urgency.
- The Team Lead retains final authority over urgency.

## 6. Classification Decision Process

For each email, follow this sequence:

Step 1: Understand the email.

Read the subject, body, sender details, attachments,
and available conversation history.

Step 2: Identify the requested activity.

Determine what the sender expects the documentation team
to create, revise, review, clarify, validate, approve,
or release.

Step 3: Check whether the work is new.

Determine whether the email introduces a new requirement
or refers to an existing request or task.

Step 4: Assign the primary request category.

Select the best matching category from Section 3.

Step 5: Assign the email disposition.

Select one disposition from Section 4.

Step 6: Assess urgency.

Recommend an urgency level using Section 5.

Step 7: Identify uncertainty.

Flag missing, conflicting, or ambiguous information.

Step 8: Record the reasoning.

Provide a concise explanation supporting the classification.

## 7. Confidence Assessment

Assign a classification confidence level:

| Confidence | Meaning |
|---|---|
| HIGH | The requested activity and intent are explicit |
| MEDIUM | The intent is reasonably clear but some details are missing |
| LOW | The intent is ambiguous or multiple interpretations are possible |

Confidence measures certainty in the classification,
not the importance or urgency of the request.

Examples:

HIGH:
"Please revise document DOC-102 to incorporate
the attached engineering change."

MEDIUM:
"Please update the equipment documentation based on
the attached files."

LOW:
"Please take care of the attached document."

Low-confidence classifications must be flagged for
Team Lead review.

## 8. Duplicate and Conversation Handling

When reviewing an email:

- Check whether it belongs to an existing conversation.
- Check for references to existing Request IDs and Task IDs.
- Compare document identifiers and project references.
- Look for repeated requests from different senders.
- Distinguish a follow-up from a genuinely new requirement.

A similar subject line does not automatically mean
two emails are duplicates.

If duplicate status is uncertain, flag it for review.

Never merge or delete records without Team Lead approval.

## 9. Multi-Activity Emails

An email may contain more than one documentation activity.

Example:

"Please revise the existing technical procedure,
prepare the associated illustration, and arrange
an independent technical review."

Possible activities:

1. Document revision.
2. Illustration preparation.
3. Technical review.

Classify the email using its primary activity and record
the additional activities.

The Task Management workflow may subsequently create
multiple tasks under one Request ID.

Do not create separate requests merely because one email
contains multiple activities.

## 10. Classification Output

For every email, produce the following structure:

### Email Identification

- Email Subject:
- Sender:
- Received Date:
- Email Reference:

### Classification

- Primary Request Category:
- Email Disposition:
- Urgency:
- Confidence:

### Supporting Information

- Requested Activity:
- Project:
- Document Identifier:
- Existing Request or Task Reference:
- Reason for Classification:

### Review Flags

- Missing Information:
- Possible Duplicate:
- Conflicting Information:
- Team Lead Review Required:

## 11. Governance Rules

Always follow these principles:

1. Preserve the original meaning of the request.
2. Never invent technical requirements.
3. Never infer an approval that has not been granted.
4. Never treat information-only emails as actionable tasks.
5. Never create duplicate requests intentionally.
6. Keep extracted facts separate from AI recommendations.
7. Escalate uncertain or conflicting classifications.
8. Preserve the source email reference for auditability.
9. Do not send emails or modify task records through this
   classification skill alone.
10. The Documentation Team Lead remains accountable
    for final decisions.