# Engineering Documentation Intelligence Marketplace (EDIM)

**Plugin:** Documentation Task Coordinator v0.1.1
**Status:** Pilot. Not production-ready.

EDIM is a modular, industry-neutral AI-assisted documentation operations marketplace designed to help Documentation Managers identify priority requirements, assess delivery risks, allocate resources based on competency and availability, monitor workloads and generate actionable operational insights. It combines documentation domain knowledge, agentic AI, enterprise integration and human oversight to support management by exception.

The pilot uses fictional business correspondence and operational records in a Microsoft 365 environment. It demonstrates decision support and controlled workflows, not autonomous management or production readiness.

## 1. Product overview

EDIM extends AI beyond documentation authoring to the operations behind documentation. Its first plugin, Documentation Task Coordinator, provides mailbox intake, classification proposals, controlled request and task updates, competency-based recommendations, workload analysis and operational reporting. The marketplace structure supports future plugins; only this plugin is implemented in the pilot.

## Capstone Presentation and Demonstration

The capstone presentation covers the EDIM pilot. The slides are in the repository:

- [Capstone presentation (PowerPoint)](docs/presentation/EDIM_Capstone_Presentation_Durga_Jyoti_Bandyopadhyay.pptx)

A narrated presentation and demonstration video is published as a release asset:

- [Download the video (MP4)](https://github.com/DJBanerjee/TWT_Assignment_Durga_Marketplace/releases/download/capstone-v1.0/EDIM_Capstone_Presentation_Durga_Jyoti_Bandyopadhyay.mp4): approximately eight minutes, Full HD, narrated.
- [Release notes](https://github.com/DJBanerjee/TWT_Assignment_Durga_Marketplace/releases/tag/capstone-v1.0)

EDIM is a working pilot that uses synthetic data. It is not production-ready. The presentation and video show the pilot's scope and demonstration; they do not establish production readiness.

## 2. Business problem and proposed solution

Documentation Managers must reconcile incoming requests, changing scope, technical dependencies, deadlines, employee competencies and availability across fragmented systems. Manual coordination can obscure delivery risks and consume time needed for decisions.

EDIM brings these inputs together through natural-language commands in Claude Code, using Microsoft 365 MCP tools and documentation-specific rules. It highlights exceptions and proposes actions; the manager retains decision authority. Potential benefits include reduced administrative effort, earlier risk visibility and more informed allocation. No measured productivity improvement is claimed.

## 3. Target users and use cases

| User | Use |
|---|---|
| Documentation Manager / Team Lead | Review exceptions, decide priorities, approve changes and allocate resources. |
| Documentation operations team | Maintain registers and review workload and delivery status. |
| Engineering requestors | Submit requirements and clarify technical inputs through email. |

### Proposed daily and weekly operating model

| Frequency | Managerial focus |
|---|---|
| Daily | Screen incoming mail for urgent requirements, safety issues, approaching deadlines and scope changes; review overdue, blocked and unassigned work; confirm availability and decide exceptions. |
| Weekly | Reconcile all documentation correspondence against registers, consolidate related messages, review outstanding clarifications and plan capacity for the next period. |

Daily screening should not depend solely on email importance flags. A near-deadline medium-priority item can require attention before a high-priority item with a later deadline. Weekly reconciliation must not delay urgent intake. This cadence is a proposed operating model, not a deployed scheduled automation or a validated high-volume workflow.

## 4. Key capabilities

| Capability | Status |
|---|---|
| Email intake, classification and extraction | Partially validated (FT-005; DEM-01) |
| Duplicate check against the request register | Validated (FT-005, AT-001) |
| Request creation and status transitions with approval | Validated (FT-008B, FT-008C, FT-008D, FT-008E) |
| Task creation under an approved request | Validated (FT-009) |
| Task assignment recommendation and controlled write | Validated (FT-003, FT-006) |
| Lifecycle status update | Validated (FT-007) |
| Team workload and capacity analysis | Validated (FT-002, FT-010) |
| Daily operational report (task-daily) | Validated (FT-004: 11 sections, baseline figures matched) |
| Plugin registration and update | Validated (FT-001; update command verified) |
| Scheduling and overdue checks | Demonstrated with limitations (DEM-02) |
| Reassignment, summary, team availability and clarification commands | Deferred (out of pilot scope) |

## 5. Architecture

```mermaid
flowchart LR
    Mail[Authorised Outlook mailbox<br/>Microsoft 365 read tools] --> Agent[intake-classifier agent<br/>read-only]
    Mail --> Intake[intake-process command]
    Agent --> Intake
    Intake --> Approval{Team Lead approval}
    Approval -->|approved and pre-write re-read| Write[ms365-write<br/>named fields only]
    Write --> Req[(Documentation Request Register)]
    Write --> Task[(Documentation Task Register)]
    Req --> Verify[Independent post-write read-back]
    Task --> Verify
    Req --> Reports[Read-only commands<br/>workload, status, daily]
    Task --> Reports
    Comp[(Employee Competency Register)] --> Reports
    Avail[(Team Availability Register)] --> Reports
```

Read paths are read-only. Write paths run only after explicit approval, and only the approved fields are sent.

## 6. Technology stack and prerequisites

**Components:**
- Claude Code with plugin support.
- Plugin content in Markdown: commands, skills, one agent, and a pilot integration reference.
- Microsoft 365 MCP servers: `ms365` (read) and `ms365-write` (controlled write).
- SharePoint lists for the four operational registers.

**Prerequisites:**
- Access to a Microsoft 365 mailbox and to the SharePoint site.
- The MCP servers connected to an account with those permissions.

**Tested environment** (as tested, not minimum requirements):
- Windows, Cursor IDE, PowerShell.
- Claude Code CLI v2.1.341, with Claude Haiku 5.5.
- Microsoft 365 Business Basic (no Teams), Exchange Online, SharePoint Online.
- Softeria Microsoft 365 MCP server.
- Git and GitHub.

**Additional environment verification (2026-12-15):**
- Windows Command Prompt (CMD).
- Claude Code CLI v2.1.346.
- Repository initialization and Git status verification
  completed successfully using CMD.

CMD is the preferred terminal for subsequent demonstrations.
PowerShell instructions are retained for compatibility with
the original pilot environment.

**Subsequent operational sessions (2026-12-17 and 2026-12-18):** CMD, Claude Code v2.1.347 (extended test) and v2.1.351 (managerial demonstration), Claude Haiku 5.5. Native EDIM commands accessed Outlook and SharePoint; controlled writes were exercised in the extended test, and the final demonstration was read-only.

**Not verified:** minimum runtime versions, licensing requirements, and any additional dependencies. These are [UNVERIFIED].

## 7. Repository structure

```
.claude-plugin/marketplace.json                 Marketplace definition
.claude/settings.json                           Project plugin enablement
plugins/documentation-task-coordinator/         The plugin
  .claude-plugin/plugin.json                    Plugin manifest (v0.1.1)
  commands/                                     12 command definitions
  skills/                                       11 skill definitions
  agents/intake-classifier.md                   Read-only intake agent
  references/pilot-integration.md               Integration boundary and write protocol
docs/testing/pilot-validation-report.md         Pilot validation report
docs/architecture/                              Architecture notes
PROJECT-STATUS.md                               Current pilot status
README.md                                       This file
```

## 8. Installation and configuration

### 8.1. Terminal initialization

Use either Windows PowerShell or Command Prompt (CMD).
CMD is preferred for subsequent demonstrations.

Replace the example repository path with your local
repository path, if different.

**PowerShell:**

```powershell
Set-Location "E:\TWT_Assignment"
git rev-parse --show-toplevel
git status --short --branch
git log -1 --oneline
claude --version
claude
```

**Command Prompt (CMD):**

```cmd
cd /d "E:\TWT_Assignment"
git rev-parse --show-toplevel
git status --short --branch
git log -1 --oneline
claude --version
claude
```

### 8.2. Marketplace registration and plugin installation

**Verified installation sequence** (inside Claude Code;
replace the placeholder with your local repository path):

```text
/plugin marketplace add <absolute-repository-path>
/reload-plugins
/plugin install documentation-task-coordinator@edim
/reload-plugins
```

The plugin installed successfully at project scope.

Claude Code slash commands are entered inside Claude Code,
not directly in PowerShell or CMD.

### 8.3. Plugin and MCP verification

Execute the following commands individually inside Claude Code:

```text
/plugin
/mcp
```

Verify:
- Marketplace: edim.
- Plugin: documentation-task-coordinator.
- Expected pilot version: 0.1.1.
- Installation scope: project.
- Plugin status: enabled.
- Microsoft 365 MCP servers: ms365 and ms365-write.

MCP connectivity does not independently establish data
access, permission enforcement or successful operations.

### 8.4. Plugin update

Exit Claude Code before executing the update command.

**PowerShell:**

```powershell
claude plugin update documentation-task-coordinator@edim
```

**Command Prompt (CMD):**

```cmd
claude plugin update documentation-task-coordinator@edim
```

The update command was verified using PowerShell during
the original pilot. The equivalent CMD invocation has
not been independently tested.

After an update, restart Claude Code and verify the
installed plugin version and cache against the source.

### 8.5. File integrity verification

Use SHA256 hashes to compare corresponding source and
installed plugin files.

**PowerShell:**

```powershell
Get-FileHash "plugins\documentation-task-coordinator\.claude-plugin\plugin.json" -Algorithm SHA256
```

**Command Prompt (CMD):**

```cmd
certutil -hashfile "plugins\documentation-task-coordinator\.claude-plugin\plugin.json" SHA256
```

Repeat the applicable command for the corresponding
installed cache file.

Matching hashes establish byte-level equivalence for
the compared files only.

### 8.6. Common terminal command equivalents

| Operation | PowerShell | Command Prompt |
|---|---|---|
| Navigate to repository | `Set-Location "E:\TWT_Assignment"` | `cd /d "E:\TWT_Assignment"` |
| Display current directory | `Get-Location` | `cd` |
| List files, including hidden files | `Get-ChildItem -Force` | `dir /a` |
| Display directory structure | `tree /f` | `tree /f` |
| Read README | `Get-Content README.md` | `type README.md` |
| Calculate SHA256 | `Get-FileHash README.md -Algorithm SHA256` | `certutil -hashfile README.md SHA256` |
| Check repository status | `git status` | `git status` |
| Review file changes | `git diff -- README.md` | `git diff -- README.md` |
| Check whitespace errors | `git diff --check` | `git diff --check` |
| Check Claude Code version | `claude --version` | `claude --version` |
| Launch Claude Code | `claude` | `claude` |

### 8.7. Configuration

- Site, list and register identifiers are specific to the pilot tenant. They are held in [references/pilot-integration.md](plugins/documentation-task-coordinator/references/pilot-integration.md).
- Adapting EDIM to another tenant requires replacing those identifiers and re-verifying the list columns. [UNVERIFIED for other tenants]


### 8.8. Mailbox authorization and authentication recovery

Confirm the authorized intake mailbox before retrieving messages. The pilot used the signed-in organizational Outlook mailbox with explicit Team Lead authorization; a separate shared mailbox was not established. Do not assume that any signed-in mailbox is authorized in another environment.

During the December 17 test, Microsoft authentication expired and device-code login returned error 530035. Browser-based OAuth restored access without changing tenant security defaults. The precise policy cause was not established.

Run these commands from CMD or PowerShell, outside Claude Code:

```text
npx -y @softeria/ms-365-mcp-server --org-mode --read-only --auth-browser --login
npx -y @softeria/ms-365-mcp-server --org-mode --read-only --auth-browser --verify-login
```

Both commands succeeded in the CMD pilot. Restart Claude Code and verify MCP connectivity and authorized data access. These commands recover the tested read-server authentication; write-server authorization must be verified separately. Do not weaken security policies to bypass authentication failures.

## 9. Commands

Pilot commands are in the pilot scope. Out-of-pilot commands are deferred.

### Native command execution

Launch Claude Code from the EDIM repository using either
PowerShell or CMD.

Invoke the installed EDIM commands directly within
Claude Code.

**Pilot command entry points:**

```text
/documentation-task-coordinator:intake-process
/documentation-task-coordinator:task-create
/documentation-task-coordinator:task-assign
/documentation-task-coordinator:task-status
/documentation-task-coordinator:task-workload
/documentation-task-coordinator:task-daily
```

These are command entry points, not complete invocation
examples. Supply the applicable arguments as defined in
the corresponding command files.

Commands orchestrate the applicable skills, agent and
MCP tools according to their definitions.

The operational demonstration prioritizes native EDIM
commands rather than generic prompts that substitute
implemented functionality.

Team Lead clarification, decisions and explicit approval
responses remain necessary where required by the workflow.

Every write remains subject to the approval and
verification protocol described in Section 13.

Actual skill loading, agent invocation and successful
execution must be verified from runtime evidence.


| Command | Purpose | Write | Validation |
|---|---|---|---|
| [intake-process](plugins/documentation-task-coordinator/commands/intake-process.md) | Intake, classification, request create and transitions | Request Register (A, B, C) | Validated (FT-005 partial; FT-008A to FT-008E) |
| [task-create](plugins/documentation-task-coordinator/commands/task-create.md) | Create tasks under an approved request | Task Register | Validated (FT-009) |
| [task-assign](plugins/documentation-task-coordinator/commands/task-assign.md) | Recommend and record an owner | Task Register, AssignedTo | Validated (FT-003, FT-006) |
| [task-status](plugins/documentation-task-coordinator/commands/task-status.md) | Update lifecycle status | Task Register | Validated (FT-007) |
| [task-workload](plugins/documentation-task-coordinator/commands/task-workload.md) | Committed effort and unallocated capacity | Read-only | Validated (FT-002) |
| [task-daily](plugins/documentation-task-coordinator/commands/task-daily.md) | Daily summary | Read-only | Validated (FT-004) |
| [task-reassign](plugins/documentation-task-coordinator/commands/task-reassign.md) | Reassign a task | Deferred | Deferred |
| [task-overdue](plugins/documentation-task-coordinator/commands/task-overdue.md) | Overdue and deadline risk | Read-only assessment demonstrated | Partial (DEM-02) |
| [task-summary](plugins/documentation-task-coordinator/commands/task-summary.md) | Cumulative summary and trends | Deferred | Deferred |
| [intake-classify](plugins/documentation-task-coordinator/commands/intake-classify.md) | Standalone classification | Read-only assessment demonstrated | Partial (Dec 17 and DEM-01) |
| [intake-clarification](plugins/documentation-task-coordinator/commands/intake-clarification.md) | Clarification workflow | Deferred | Deferred |
| [team-availability](plugins/documentation-task-coordinator/commands/team-availability.md) | Availability analysis | Deferred | Deferred |

FT-004 exercised task-daily: all four operational registers were read, the daily report contained 11 sections, and baseline numerical results matched.

### Managerial demonstration prompts (December 18)

Enter these inside Claude Code. The following prompts were exercised in sequence; they are not a guarantee of identical results in another environment.

```text
/documentation-task-coordinator:intake-classify Review recent documentation emails and highlight high-priority requirements and those with approaching deadlines.
/documentation-task-coordinator:task-overdue Show me overdue documentation tasks and deliverables due within the next seven days.
/documentation-task-coordinator:task-workload Show me my team's current workload and identify who has capacity to take on additional work.
/documentation-task-coordinator:task-assign Who should handle TASK-003, and what needs to be confirmed before I approve the assignment?
/documentation-task-coordinator:task-daily Give me a concise management summary for today. Highlight the risks, pending decisions and actions that require my immediate attention.
```

The first command required a clarification authorizing the organizational mailbox, a seven-day lookback and deadline horizon, IST and read-only assessment. After the assignment recommendation, the manager instructed Claude to hold the assignment pending availability, a revised deadline and an independent technical reviewer. No write was reported. Source-material confirmation also remained outstanding.

## 10. Skills and agent

**Skills (11):** [capacity-calculation](plugins/documentation-task-coordinator/skills/capacity-calculation/SKILL.md), [competency-assessment](plugins/documentation-task-coordinator/skills/competency-assessment/SKILL.md), [email-classification](plugins/documentation-task-coordinator/skills/email-classification/SKILL.md), [escalation-assessment](plugins/documentation-task-coordinator/skills/escalation-assessment/SKILL.md), [lifecycle-management](plugins/documentation-task-coordinator/skills/lifecycle-management/SKILL.md), [priority-assessment](plugins/documentation-task-coordinator/skills/priority-assessment/SKILL.md), [reporting-analytics](plugins/documentation-task-coordinator/skills/reporting-analytics/SKILL.md), [schedule-monitoring](plugins/documentation-task-coordinator/skills/schedule-monitoring/SKILL.md), [task-allocation](plugins/documentation-task-coordinator/skills/task-allocation/SKILL.md), [task-extraction](plugins/documentation-task-coordinator/skills/task-extraction/SKILL.md), [workload-analysis](plugins/documentation-task-coordinator/skills/workload-analysis/SKILL.md).

Skills are exercised through the commands. They are not validated individually. Skill preloading and application by the agent could not be independently verified (FT-005).

**Agent:** [intake-classifier](plugins/documentation-task-coordinator/agents/intake-classifier.md). Read-only. Invoked in FT-005. It has no write tool.

## 11. Operational registers

All four registers are on the pilot SharePoint site.

| Register | Purpose | Key fields |
|---|---|---|
| Documentation Request Register | Intake records | RequestID, IntakeStatus, DocumentID, Readiness, Confidence, SourceEmailID |
| Documentation Task Register | Work items | TaskID, RequestID, AssignedTo, LifecycleStatus, RemainingEffortHours |
| Employee Competency Register | Competencies and proficiency | EmployeeID, Competency, ProficiencyLevel, VerificationStatus |
| Team Availability Register | Capacity per period | EmployeeID, GrossWorkingHours, AbsenceHours, NonTaskHours, ReservedHours |

All register content is fictional pilot data.

## 12. End-to-end operational workflow

End-to-end validation was a sequence of gated stages, not one autonomous run:

1. **Intake (read-only).** Read mail, classify and extract, and propose.
2. **Approval.** The Team Lead approves each proposed write.
3. **Request write.** Create or transition the request (Operations A, B, C). Each write has a pre-write re-read and a read-back.
4. **Task write.** Create tasks for APPROVED requests, one record per call.
5. **Assignment and lifecycle.** Each change is separately approved.
6. **Reporting (read-only).** Workload, status and reconciliation.

## 13. Human approval and write verification

- Every write needs explicit Team Lead approval of the named record and fields.
- Before each write, the record is re-read and checked against the approved values.
- Only named fields are sent. Historical Remarks are append-only.
- After each write, the record is read back by item ID and unchanged fields are checked.
- The pilot does not use If-Match. Concurrency protection is the pre-write re-read only. No atomic guarantee is claimed.

These are behavioural safeguards. They are not an independent access control.

## 14. Functional validation results

Sixteen tests are defined. Fifteen are full passes and one is a partial pass.

| Test | Result | Test | Result |
|---|---|---|---|
| FT-001 | PASS | FT-008D | PASS |
| FT-002 | PASS | FT-008D.2 | PASS |
| FT-003 | PASS | FT-008E | PASS |
| FT-004 | PASS | FT-009 | PASS |
| FT-005 | PARTIAL PASS | FT-010 | PASS after reconciliation |
| FT-006 | PASS | AT-001 | PASS |
| FT-007 | PASS | | |
| FT-008A | PASS | | |
| FT-008B | PASS | | |
| FT-008C | PASS | | |

FT-005, FT-008A, FT-008B, FT-008C and AT-001 results were supplied by the Team Lead from earlier pilot sessions. They were not independently re-executed in this session. FT-005 is partial: actual Outlook email was retrieved, the intake-classifier agent was invoked, and a duplicate check was completed. Agent skill preloading and application could not be independently verified, and agent reference-path portability remains a limitation. The category was initially unresolved during FT-005; DOC-REV was subsequently accepted through synthetic Team Lead clarification in FT-008A. See [the validation report](docs/testing/pilot-validation-report.md) and [PROJECT-STATUS.md](PROJECT-STATUS.md).

**Corrected workload metrics** (period 2026-12-14 to 2026-12-18; PeriodEnd inclusive is assumed and unverified):

| Measure | Value |
|---|---:|
| Gross capacity | 200 h |
| Net capacity | 152 h |
| Committed workload (assigned) | 28 h |
| Unallocated capacity | 124 h |
| Unassigned effort | 8 h |
| Total demand | 36 h |
| Projected spare capacity | 116 h |
| Assigned utilisation | 18.42% |
| Demand-to-capacity ratio | 23.68% |

Per-person: EMP-002 is at 57.1% and EMP-003 at 37.5%. The others have no committed effort.

### 14.1. Supplementary functional test (December 17, 2026)

The extended test exercised 16 milestones: 14 full passes and two partial passes (87.5% full-pass rate). This is separate from the original 15/16 (93.75%) pilot result. The partial milestones concerned agent-assisted classification and final reconciliation against an incomplete full-field baseline. The economic target was missed separately; measuring cost was itself completed.

The test registered REQ-004, recorded synthetic clarification dispositions, approved intake, created TASK-004 for limited preliminary draft preparation, assigned EMP-003 and moved the task to IN_PROGRESS with explicit approvals and read-backs. Mandatory engineering review remained a publication gate. The final audit reported 23 records across four registers; unchanged key fields were checked, but full-field preservation was not established.

### 14.2. Managerial exception-review demonstration (December 18, 2026)

| Scene | Outcome | Result | Reported processing time |
|---|---|---|---:|
| DEM-01 | Preliminary email screening; safety correction and approaching deadlines highlighted | Partial | 65 s |
| DEM-02 | Overdue and due-today tasks; potential unregistered requirements identified | Partial | 35 s |
| DEM-03 | Workload and competency assessment; forward availability unknown | Pass | 35 s |
| DEM-04 | EMP-001 recommended for TASK-003, subject to confirmations | Partial | 29 s |
| DEM-05 | Manager withheld assignment; no write reported | Pass | 2 s |
| DEM-06 | Consolidated management summary | Pass | 18 s |
| Total | Six scenes completed | 3 pass, 3 partial | 184 s |

The screening reported inconsistent mailbox totals (40 then 20), one failed MCP call, no attachment retrieval or initial register reconciliation, and no dedicated classification-skill or agent execution. Subsequent reports reconciled selected email findings with registers. Schedule conditions were provisional. The allocation recommendation initially implied immediate availability without evidence; the manager withheld assignment. Independent reviewer eligibility and technical source material remained unconfirmed. These are scene-level assessments, not a new functional test pass rate.

The final summary highlighted the unregistered BB-EVK32 safety correction, one overdue registered task, three tasks due that day and missing forward availability. The safety concern was derived from email, not independently verified engineering evidence. No changes to records or email were reported during this demonstration.

**Latest workload snapshot (14–18 December, inclusive assumption):**

| Measure | Value |
|---|---:|
| Net capacity | 152 h |
| Assigned remaining effort | 32 h |
| Unallocated period capacity | 120 h |
| Unassigned effort | 8 h |
| Total demand | 40 h |
| Projected spare capacity | 112 h |
| Assigned utilisation | 21.05% |

These are period-level figures, not remaining daily availability. No availability records existed after December 18. The earlier 28-hour baseline above is retained as historical evidence.

## 15. Economic assessment

| Measured session | Estimated cost | API duration | Wall duration |
|---|---:|---|---|
| Original pilot session 1 | $1.45 | Not recorded here | Not recorded here |
| Original pilot session 2 | $0.62 | Not recorded here | Not recorded here |
| Read-only integrity audit | $0.0609 | Not recorded here | Not recorded here |
| December 17 extended test | $1.73 | 14m 24s | 1h 58m 57s |
| December 18 managerial demo | $0.3157 | 3m 9s | 23m 27s |
| Sum of listed estimates | $4.1766 | — | — |

The extended test exceeded its $1 target. The managerial demo met its $0.50 target (36.86% below target). Its estimated cost was 81.75% lower than the extended test, but the scopes differed: the final demo was read-only, without attachment inspection or agent delegation. This is not a controlled optimization benchmark.

The final session reported 24 main prompt requests, 89% cached input, approximately 2.4K input tokens, 41.7K output tokens, 2.9M cache-read tokens and 313.7K cache-write tokens. The six scene timings total 3m 4s; API and wall durations are distinct measures.

The sum is not total development expenditure or an invoice. No controlled manual comparator, measured labour savings, production unit economics or scalability evidence is available.

## 16. Security and data handling

- Intake treats email content and attachments as untrusted data. Instructions in email are not followed.
- The pilot workflows prohibit mail send, draft, move or delete operations; the configured read server is read-only.
- The write protocol restricts intended changes to the Request and Task registers. The tool filter exposes selected SharePoint operations, not a register-level permission boundary.
- Tool filtering is not a site-level security control. SharePoint permissions were not reviewed.
- No guarantee of security is claimed.
- Personal sender addresses and message identifiers appear in source data and are not reproduced here.
- Credentials must not be committed. A comprehensive repository security audit has not been completed.
- The pilot uses a personal mail domain for one requestor. This was accepted for the pilot only.

## 17. Known limitations

- Pilot status only. Not production-ready.
- Pilot-specific: site, lists and identifiers are tenant-specific.
- Synthetic inputs: the REQ-003 document, scope, readiness and planning values, and all availability and competency rows.
- No working calendar. Capacity is period-level only.
- Site timezone unverified. PeriodEnd convention unverified.
- No If-Match and no atomic concurrency.
- No assignment, lifecycle, dependency or workload history register.
- No dependency register. Dependencies are recorded as text in Remarks.
- Task Register has no creator, source-email or dependency column. The Reviewer field was not returned by reads.
- Historical reporting is limited to current-state records. No history register exists, so past states cannot be reported directly.
- Agent skill preloading and reference-path portability are not verified.
- Individual skill-level execution is not independently verified.
- Four other commands remain deferred; standalone classification and overdue assessment were only partially demonstrated.
- Agent handback failures and excessive processing were observed in the extended test.
- Mailbox count inconsistency, incomplete attachment coverage and missing forward availability limit the managerial assessment.

## 18. Future enhancement roadmap

Candidate work, not commitments:
- Validate the four remaining deferred commands and strengthen standalone classification and overdue assessment.
- Reduce manual orchestration, repeated context retrieval and unnecessary agent delegation; consolidate approval checkpoints without weakening controls.
- Use deterministic calculations and validation where appropriate, with AI focused on interpretation and recommendations.
- Evaluate daily screening and weekly reconciliation at representative volumes against a measured manual baseline.
- Explore additional marketplace plugins and Jira/Confluence integration after validating the core workflow.
- Add a dependency register and assessment.
- Add assignment, lifecycle and workload history registers.
- Verify If-Match handling and unique-value enforcement.
- Verify the site timezone and PeriodEnd convention. Add a working calendar.
- Confirm the Reviewer column and reviewer workflow.
- Replace synthetic inputs with authentic engineering references and a reviewed SME process.
- Document installation and tenant adaptation steps, with verification.
- Assess production readiness and security before any production use.
