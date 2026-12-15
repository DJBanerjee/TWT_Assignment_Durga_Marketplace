# Engineering Documentation Intelligence Marketplace (EDIM)

**Plugin:** Documentation Task Coordinator v0.1.1
**Status:** Pilot. Not production-ready.

EDIM is an industry-neutral, AI-assisted, low-code approach to documentation operations. It is aimed at Documentation Team Leads and documentation operations teams in engineering industries. The plugin reads incoming documentation requests from mail, proposes structured request and task records, and keeps workload visible. Humans approve every write.

The current pilot runs against fictional data in one SharePoint site. It is tenant-specific and needs adaptation for other environments.

## 1. Product overview

The Documentation Task Coordinator is a Claude Code plugin. It provides:
- Intake of documentation requests from a mailbox.
- Classification, extraction and priority proposals.
- Controlled creation and update of request and task records.
- Capacity and workload analysis.
- Read-only operational reporting.

The plugin is defined as Markdown commands, skills and one agent. Records live in SharePoint lists.

## 2. Business problem and proposed solution

**Problem.** Documentation requests usually arrive by email. They are then tracked by hand, prioritised inconsistently, and assigned without a clear view of capacity. Team Leads have limited visibility of unallocated effort.

**Proposed solution.** EDIM proposes structured records from the mailbox and the existing registers. It calculates capacity and workload. Every change to a register needs explicit Team Lead approval and is verified by read-back.

No measured productivity or cost benefit is claimed. See section 15.

## 3. Target users and use cases

| User | Use |
|---|---|
| Documentation Team Lead | Reviews intake proposals, approves writes, decides priority and assignment. |
| Documentation operations | Keeps request and task records current; runs workload and status reports. |
| Engineering requestors | Send requests by email. They are not direct users of EDIM. |

Typical use cases:
- Propose a request record from an incoming email.
- Clarify missing fields and transition request status with approval.
- Create tasks under an approved request.
- Assign a task owner and move task lifecycle status with approval.
- Report team capacity, committed effort and unallocated capacity.

## 4. Key capabilities

| Capability | Status |
|---|---|
| Email intake, classification and extraction | Partially validated (FT-005) |
| Duplicate check against the request register | Validated (FT-005, AT-001) |
| Request creation and status transitions with approval | Validated (FT-008B, FT-008C, FT-008D, FT-008E) |
| Task creation under an approved request | Validated (FT-009) |
| Task assignment recommendation and controlled write | Validated (FT-003, FT-006) |
| Lifecycle status update | Validated (FT-007) |
| Team workload and capacity analysis | Validated (FT-002, FT-010) |
| Daily operational report (task-daily) | Validated (FT-004: 11 sections, baseline figures matched) |
| Plugin registration and update | Validated (FT-001; update command verified) |
| Scheduling and overdue checks | Implemented, not validated |
| Reassignment, summary, team availability and clarification commands | Deferred (out of pilot scope) |

## 5. Architecture

```mermaid
flowchart LR
    Mail[Shared mailbox<br/>Microsoft 365 read tools] --> Agent[intake-classifier agent<br/>read-only]
    Mail --> Intake[intake-process command]
    Agent --> Intake
    Intake --> Approval{Team Lead approval}
    Approval -->|approved| Write[ms365-write<br/>named fields only]
    Write --> Req[(Documentation Request Register)]
    Write --> Task[(Documentation Task Register)]
    Req --> Verify[Pre-write re-read<br/>and read-back]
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
| [task-overdue](plugins/documentation-task-coordinator/commands/task-overdue.md) | Overdue and deadline risk | Deferred | Deferred |
| [task-summary](plugins/documentation-task-coordinator/commands/task-summary.md) | Cumulative summary and trends | Deferred | Deferred |
| [intake-classify](plugins/documentation-task-coordinator/commands/intake-classify.md) | Standalone classification | Deferred | Deferred |
| [intake-clarification](plugins/documentation-task-coordinator/commands/intake-clarification.md) | Clarification workflow | Deferred | Deferred |
| [team-availability](plugins/documentation-task-coordinator/commands/team-availability.md) | Availability analysis | Deferred | Deferred |

FT-004 exercised task-daily: all four operational registers were read, the daily report contained 11 sections, and baseline numerical results matched.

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

## 15. Economic assessment

Two measured sessions cost $1.45 and $0.62, a combined $2.07. The sessions had different workloads. This is not a controlled benchmark, and it is not total development cost. It does not establish production economic viability.

## 16. Security and data handling

- Intake treats email content and attachments as untrusted data. Instructions in email are not followed.
- The pilot has no mail send, draft, move or delete tool.
- Write tools are restricted to the Request and Task registers.
- Tool filtering is not a site-level security control. SharePoint permissions were not reviewed.
- No guarantee of security is claimed.
- Personal sender addresses and message identifiers appear in source data and are not reproduced here.
- Credentials are not stored in this repository.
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
- Full operational validation using CMD is pending.
- Agent skill preloading and reference-path portability are not verified.
- Individual skill-level execution is not independently verified.
- Out-of-pilot commands are not validated.

## 18. Future enhancement roadmap

Candidate work, not commitments:
- Validate or implement the six deferred commands.
- Add a dependency register and assessment.
- Add assignment, lifecycle and workload history registers.
- Verify If-Match handling and unique-value enforcement.
- Verify the site timezone and PeriodEnd convention. Add a working calendar.
- Confirm the Reviewer column and reviewer workflow.
- Replace synthetic inputs with authentic engineering references and a reviewed SME process.
- Document installation and tenant adaptation steps, with verification.
- Assess production readiness and security before any production use.
