# Pilot Integration Reference: Documentation Task Coordinator

Status: PILOT, PROPOSED. This reference describes the integration boundary for the six pilot commands. It does not change any command, skill, agent, or manifest.

Scope: industry-neutral, for documentation team leads. All records are fictional pilot data unless a source is a real Outlook message retrieved at run time.

---

## 1. Pilot Scope

Supported pilot commands:

| Command | Purpose | Primary write? |
|---|---|---|
| intake-process | Read intake mail, classify, propose request and task records | Proposes only; writes after Team Lead approval |
| task-create | Create task records from an approved request | Yes (controlled write) |
| task-assign | Propose and record an accountable owner | Yes (controlled write) |
| task-status | Report and, on approval, update lifecycle status | Optional (controlled write) |
| task-workload | Report committed effort and unallocated capacity | Read-only |
| task-daily | Produce a daily summary from current-state records | Read-only (no report persistence) |

Out of pilot scope: task-reassign, task-overdue, task-summary, intake-classify, intake-clarification, team-availability. Their references to unbuilt registers are not supported in the pilot.

---

## 2. MCP Tool Mapping

Tool identifiers below were confirmed from the connected tool inventory. Parameters are the names reported by each tool's schema.

### 2.1 Read-only operations (server: `ms365`)

| Operation | Tool identifier | Required parameters | Notes |
|---|---|---|---|
| Retrieve Outlook messages (list) | `mcp__ms365__list-mail-messages` | none (optional `select`, `top`, `filter`, `search`) | Reads the signed-in user's mailbox. Use `$select=id,subject,from,receivedDateTime,bodyPreview,hasAttachments`. |
| Retrieve shared-mailbox messages | `mcp__ms365__list-shared-mailbox-messages` | `userId` | Use only if the shared mailbox is confirmed as an authorised intake source. |
| Retrieve complete email content | `mcp__ms365__get-mail-message` | `messageId` | Full body. Use only after the message id is retrieved from a list call. |
| Retrieve source email identifier | `mcp__ms365__list-mail-messages` with `select=id` | none | The `id` returned is the source identifier. Never generate one. |
| Retrieve SharePoint site information | `mcp__ms365__get-sharepoint-site` | `siteId` | Returns id, name, displayName, webUrl. No timezone property. |
| Resolve site by path | `mcp__ms365__get-sharepoint-site-by-path` | `siteId`, `path` | Optional confirmation of the site. |
| Retrieve SharePoint List metadata | `mcp__ms365__get-sharepoint-site-list` | `siteId`, `listId` | |
| Retrieve column metadata | `mcp__ms365__list-sharepoint-list-columns` | `siteId`, `listId` | Use `select` to limit fields. |
| Retrieve List items | `mcp__ms365__list-sharepoint-site-list-items` | `siteId`, `listId` | Add `expand=fields` to see column values. Server-side `filter` must not be assumed (see section 8). |
| Retrieve an individual List item | `mcp__ms365__get-sharepoint-site-list-item` | `siteId`, `listId`, `listItemId` | Add `expand=fields`. Add `includeHeaders=true` to capture the ETag. |
| Retrieve item version history | `mcp__ms365__get-sharepoint-site-list-item-version` | `siteId`, `listId`, `listItemId`, version id | Read-only. Used for limited history checks only. |

### 2.2 Controlled write operations (server: `ms365-write`)

| Operation | Tool identifier | Required parameters | Notes |
|---|---|---|---|
| Create documentation request record | `mcp__ms365-write__create-sharepoint-list-item` | `siteId`, `listId` (Request Register), `body` (`{ fields: {...} }`) | Only after Team Lead approval (section 6). |
| Create documentation task record | `mcp__ms365-write__create-sharepoint-list-item` | `siteId`, `listId` (Task Register), `body` | Same protocol. |
| Update task assignment | `mcp__ms365-write__update-sharepoint-list-item` | `siteId`, `listId`, `listItemId`, `body` (`{ fields: { AssignedTo: ... } }`) | Send only changed fields. Optional `If-Match` ETag. |
| Update task lifecycle status | `mcp__ms365-write__update-sharepoint-list-item` | as above, field `LifecycleStatus` | Same protocol. |
| Update approved task fields | `mcp__ms365-write__update-sharepoint-list-item` | as above | Only fields named in the approval. |

### 2.3 Unavailable operations (explicitly not supported)

| Operation | Status | Reason |
|---|---|---|
| Send, draft, reply, forward, or move Outlook messages | UNAVAILABLE | `ms365` is read-only for mail. No mail write tool is exposed to the pilot. |
| Delete Outlook messages | UNAVAILABLE | Not permitted in pilot. |
| Delete SharePoint list items | UNAVAILABLE | No delete tool is used by pilot workflows. |
| Create or modify List schemas or columns | UNAVAILABLE | `mcp__ms365-write__create-sharepoint-list-column` exists but must not be used by any operational workflow. |
| Write to Excel workbooks | UNAVAILABLE | No Excel write tool is connected. |
| Create or modify the EDIM Test list | UNAVAILABLE | Out of pilot scope; must not be modified. |
| Atomic multi-record transactions | UNAVAILABLE | Not provided. |
| Record-version write guard | PARTIAL | `update-sharepoint-list-item` accepts an optional `If-Match` ETag. Its effectiveness has not been verified for the pilot (section 8). |
| Server-side site timezone | UNAVAILABLE | Not returned by `get-sharepoint-site`. |

Tool filtering on these servers is not a security boundary. Operational restrictions in this document are behavioural safeguards.

---

## 3. Operational Data Sources

### 3.1 Target site

| Property | Value |
|---|---|
| Display name | EDIM Documentation Operations |
| Name | EDIMDocumentationOperations |
| URL | https://trailtesters.sharepoint.com/sites/EDIMDocumentationOperations |
| Site ID | trailtesters.sharepoint.com,42b579c0-4751-47aa-af55-5406281cf59d,9a8859e7-5539-4062-863d-41869c470d1b |

Verified by `get-sharepoint-site` during this reference's creation (read-only).

### 3.2 Registers (four supported)

| Register | List ID |
|---|---|
| Employee Competency Register | 766f333f-e7f6-4a42-b1b9-702f56629f2f |
| Team Availability Register | 6cf627c8-2cd8-4dbd-83ad-c0ecca5dbed6 |
| Documentation Request Register | 5d994bf7-56d8-416d-9c70-ed985502b7e1 |
| Documentation Task Register | 7c8d0ba8-5cc5-4e3a-aa37-50a8402d2a84 |

### 3.3 Column metadata (verified read-only, `list-sharepoint-list-columns`)

Only user-facing columns are listed. System columns (ID, Created, Modified, Author, Editor, ContentType, and similar) are omitted. The `indexed` flag was false for all user columns. The `enforceUniqueValues` flag was not requested and is therefore unverified.

**Employee Competency Register**

| Display name | Internal name | Platform type | Required |
|---|---|---|---|
| Title | Title | text (255, single line) | Yes |
| EmployeeID | EmployeeID | text | Yes |
| Role | Role | text | Yes |
| Competency | Competency | text | Yes |
| CompetencyCategory | CompetencyCategory | text | Yes |
| ProficiencyLevel | ProficiencyLevel | text | Yes |
| VerificationStatus | VerificationStatus | text | Yes |
| ReviewerEligible | ReviewerEligible | boolean | Yes |
| Remarks | Remarks | text (multi-line, plain) | No |

**Team Availability Register**

| Display name | Internal name | Platform type | Required |
|---|---|---|---|
| Title | Title | text (255) | Yes |
| EmployeeID | EmployeeID | text | Yes |
| PeriodStart | PeriodStart | dateTime, dateOnly | Yes |
| PeriodEnd | PeriodEnd | dateTime, dateOnly | Yes |
| GrossWorkingHours | GrossWorkingHours | number, two decimals, minimum 0 | Yes |
| AbsenceHours | AbsenceHours | number, two decimals, minimum 0 | Yes |
| NonTaskHours | NonTaskHours | number, two decimals, minimum 0 | Yes |
| ReservedHours | ReservedHours | number, two decimals, minimum 0 | Yes |
| Remarks | Remarks | text (multi-line, plain) | No |

**Documentation Request Register**

| Display name | Internal name | Platform type | Required |
|---|---|---|---|
| Title | Title | text (255) | Yes |
| RequestID | RequestID | text | Yes |
| SourceEmailID | SourceEmailID | text (multi-line, plain) | No |
| Requestor | Requestor | text | Yes |
| RequestorEmail | RequestorEmail | text | No |
| Department | Department | text | No |
| Project | Project | text | Yes |
| DocumentID | DocumentID | text | No |
| RequestDescription | RequestDescription | text (multi-line, plain) | Yes |
| ActivityCategory | ActivityCategory | text | Yes |
| ReceivedDate | ReceivedDate | dateTime, dateTime | No |
| RequestedDueDate | RequestedDueDate | dateTime, dateOnly | No |
| Priority | Priority | text | No |
| Readiness | Readiness | text | No |
| Confidence | Confidence | text | No |
| IntakeStatus | IntakeStatus | text | Yes |
| Remarks | Remarks | text (multi-line, plain) | No |

**Documentation Task Register**

| Display name | Internal name | Platform type | Required |
|---|---|---|---|
| Title | Title | text (255) | Yes |
| TaskID | TaskID | text | Yes |
| RequestID | RequestID | text | Yes |
| Project | Project | text | Yes |
| DocumentID | DocumentID | text | No |
| TaskDescription | TaskDescription | text (multi-line, plain) | Yes |
| ActivityCategory | ActivityCategory | text | Yes |
| RequiredCompetency | RequiredCompetency | text | No |
| MinimumProficiency | MinimumProficiency | text | No |
| AssignedTo | AssignedTo | text | No |
| Reviewer | Reviewer | text | No |
| Priority | Priority | text | Yes |
| Readiness | Readiness | text | No |
| LifecycleStatus | LifecycleStatus | text | Yes |
| ScheduleCondition | ScheduleCondition | text | No |
| EstimatedEffortHours | EstimatedEffortHours | number, two decimals, minimum 0 | No |
| RemainingEffortHours | RemainingEffortHours | number, two decimals, minimum 0 | No |
| PlannedStartDate | PlannedStartDate | dateTime, dateOnly | No |
| ApprovedDueDate | ApprovedDueDate | dateTime, dateOnly | No |
| ActualCompletionDate | ActualCompletionDate | dateTime, dateTime | No |
| Remarks | Remarks | text (multi-line, plain) | No |

### 3.4 Structural observations

- **Choice columns:** none. All controlled-vocabulary fields are plain text. The platform does not enforce the approved values; validation is a procedural responsibility of the workflow.
- **Lookup columns:** none for the four registers. Identifier relationships are text-only and are not enforced by the platform.
- **Title semantics:** Title is a required 255-character text field on every register. It is not a business key. Business identifiers are RequestID and TaskID. Title content for pilot records must be stated explicitly in each proposal.
- **Numeric zero and Boolean false:** number fields have minimum 0, so zero is a valid stored value. ReviewerEligible is a native boolean and must not be stored as a string.

---

## 4. Controlled Vocabulary (Pilot)

Values are checked by the workflow because the platform stores these fields as text.

| Field | Permitted values |
|---|---|
| ActivityCategory | NEW-DOC, DOC-REV, TECH-REV, ENG-CLAR, QA-REV, DOC-VAL, DOC-APP, DOC-REL, OTHER |
| Priority | CRITICAL, HIGH, MEDIUM, LOW |
| Readiness | READY, PARTIALLY_READY, BLOCKED |
| Confidence | HIGH, MEDIUM, LOW |
| IntakeStatus | PENDING_VALIDATION, CLARIFICATION_REQUIRED, APPROVED, REJECTED, WITHDRAWN |
| LifecycleStatus | NOT_STARTED, IN_PROGRESS, IN_REVIEW, REWORK_REQUIRED, COMPLETED, CLOSED, ON_HOLD, CANCELLED |
| ScheduleCondition | ON_TRACK, AT_RISK, OVERDUE, NOT_ASSESSED |
| ProficiencyLevel, MinimumProficiency | L1, L2, L3, L4, L5 |
| CompetencyCategory | DOC, DOMAIN, TOOL, STANDARD, REVIEW, QUALITY, DATA, PROJECT, PROCESS, AUTOMATION, OTHER |
| VerificationStatus | VERIFIED, PROVISIONAL, UNKNOWN |
| ReviewerEligible | Native Boolean true or false |
| Email disposition (intake only, not stored as a column) | ACTIONABLE-REQUEST, TASK-UPDATE, INFORMATION-ONLY, CLARIFICATION-REQUIRED |

Rules:

- URGENT is not an activity category. Urgency is assessed separately and is not stored in ActivityCategory.
- Priority, Readiness, LifecycleStatus, AssignedTo, and ScheduleCondition are separate concepts. Setting one never sets another.
- Do not store display forms (for example "PARTIALLY-READY") in machine fields. Map display values to machine values explicitly.
- A value outside this list must be rejected, not silently normalised.

---

## 5. Data Interpretation Rules

Identifiers:

- RequestID and TaskID are business identifiers. They are assigned by the controlled write process and never invented by a model.
- SharePoint item IDs are platform identifiers. They are used only for read and update calls and are never presented as business IDs.
- EmployeeID may repeat in the Employee Competency Register. One employee has multiple competency rows. Count distinct employees, never rows.
- AssignedTo and Reviewer hold EmployeeID values. They are not lookups, so referential integrity must be checked by the workflow before writing.
- An empty AssignedTo means the task is unassigned. Unassigned is not inferred from a missing read or error; it must be confirmed from a successful read.
- DEMO-EMAIL identifiers are fictional. Real email identifiers must come from `list-mail-messages` at run time.

Values:

- Preserve numeric zero and Boolean false exactly.
- A missing value must not be treated as zero, false, or "none".
- Do not fabricate missing information, including effort estimates, deadlines, document identifiers, or requestor details. Do not infer effort from task titles.

Date-only fields (`dateOnly` in SharePoint):

- PeriodStart, PeriodEnd, RequestedDueDate, PlannedStartDate, ApprovedDueDate.
- SharePoint returns these as `YYYY-MM-DDT08:00:00Z`. The intended calendar date is the `YYYY-MM-DD` part.
- Preserve the intended calendar date. If a write would change the calendar date, stop.
- Do not apply this normalisation to ReceivedDate or ActualCompletionDate. Those are `dateTime` fields.

Real email intake:

- For real Outlook messages, preserve the actual `receivedDateTime` returned by `list-mail-messages` or `get-mail-message`. Do not convert it.
- Synthetic pilot convention (for pilot records only): midnight IST is stored as `2026-12-09T18:30:00Z`. This convention applies to fictional pilot records and must not be applied to real email intake.

Timezone:

- The SharePoint site timezone is unverified. Any date cutoff (for example, "due today" or "overdue") must state that the cutoff timezone is unverified and must not claim a specific local boundary.

---

## 6. Controlled Write Protocol

Every pilot write must follow all steps in order:

1. Retrieve the current destination data (list items for the target register).
2. Validate required fields and relationships (for example, TaskID's RequestID must exist in the Request Register).
3. Check for duplicates by business identifier (RequestID or TaskID) and by natural key where defined.
4. Present the proposed operation: target list, operation type, field names, and values.
5. Obtain explicit Team Lead approval for that specific operation.
6. Re-read affected records immediately before execution. Stop if they differ from step 1.
7. Execute only the approved operation, using the tool identifiers in section 2.2.
8. Retrieve the resulting record.
9. Verify that the stored values match the approved values, including zero, false, and date-only calendar dates.
10. Report the result and any limitations.

Failure handling:

- If a write fails, check the destination (step 8 read) before any retry.
- Do not retry a write without a verified destination check.
- Report uncertain outcomes as UNVERIFIED, not as success.

Limits:

- Do not claim atomic concurrency protection. No atomic record-version write guard has been established for the pilot. The optional `If-Match` ETag is a best-effort check only, and its behaviour has not been verified.
- Do not create or modify List schemas or columns during operational workflows.
- Do not delete records.
- Do not modify the EDIM Test list.
- Do not send, draft, move, or delete Outlook messages.

Approval is a behavioural safeguard enforced by this protocol. It is not an independent access control.

---

## 7. Capacity and Workload Rules

Definitions (the Team Availability Register supplies the inputs):

```
Net documentation capacity = GrossWorkingHours - AbsenceHours - NonTaskHours - ReservedHours
Unallocated capacity       = Net documentation capacity - Committed task effort
Utilization (%)            = Committed task effort / Net documentation capacity x 100
```

Rules:

- Use RemainingEffortHours for applicable active tasks. Do not use EstimatedEffortHours as remaining effort unless it is the only verified value, and then say so.
- Respect the assessment period. Do not compare a weekly capacity with a monthly commitment. Use the PeriodStart and PeriodEnd of the availability record.
- Do not double-count workload or deductions. A reserved or non-task hour is deducted once.
- Keep unassigned task effort (AssignedTo empty) separate from employee commitments.
- Do not treat unknown capacity as zero. If any component is missing, report capacity as UNKNOWN or incomplete.
- Negative results are reported as conflicts, not clamped to zero.
- A utilisation percentage cannot be calculated when net capacity is zero or unknown. Report NOT CALCULABLE in that case.

---

## 8. Pilot Limitations

The pilot has these known limits. Reports must state them where they affect a result.

- Four operational registers only.
- No assignment history register. Past assignments cannot be reconstructed.
- No lifecycle history register. Past status changes cannot be reconstructed. Only current-state values are available.
- No workload snapshot register. Historical workload cannot be compared.
- No escalation register. Escalation status cannot be tracked.
- No daily report persistence register. Daily reports are generated on demand and are not stored.
- No automated email sending.
- No verified atomic concurrency protection (section 6).
- Site timezone is unverified (section 5).
- Server-side filtering must not be assumed. Filter results must be checked client-side where accuracy matters. A column-list filter was observed not to filter server-side during pilot population work.
- MCP tool filtering is not site-level security. Access is controlled by the connected account's SharePoint permissions, which were not reviewed in this reference.
- Human approval instructions are behavioural safeguards, not independent access controls.

Reporting rules:

- Distinguish current-state observations (what the registers show now) from historical events (what happened earlier). Only current-state observations are available in the pilot.
- Do not reconstruct unavailable historical data from current records.
- State "not available in the pilot" for any section that needs an unbuilt register.

---

## 9. Component Integration

This reference is not loaded automatically into model context. Each command, skill, or agent that uses it must explicitly read it, by its plugin-relative path `references/pilot-integration.md`, before performing a pilot operation.

Pilot commands and their required reusable skills:

| Command | Required skills |
|---|---|
| intake-process | email-classification, task-extraction, priority-assessment, and the intake-classifier agent |
| task-create | task-extraction, lifecycle-management, priority-assessment |
| task-assign | task-allocation, competency-assessment, capacity-calculation, lifecycle-management |
| task-status | lifecycle-management, schedule-monitoring |
| task-workload | workload-analysis, capacity-calculation |
| task-daily | reporting-analytics, schedule-monitoring, workload-analysis |

Integration rules (to be applied when the components are updated; not applied in this step):

- Each pilot command reads this reference before any MCP call.
- Each skill applies the vocabulary (section 4) and interpretation rules (section 5) as stated here, and does not define its own values for pilot fields.
- The intake-classifier agent reads sections 2.1, 4, and 5 before classifying.
- Write steps follow section 6 without exception.
- Components that need an unavailable register must report the limitation (section 8) rather than failing silently.

These components have not been modified by this reference.
