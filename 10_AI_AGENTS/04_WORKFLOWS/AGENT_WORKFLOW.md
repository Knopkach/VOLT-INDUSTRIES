
$workflow = @'
# VOLT INDUSTRIES — AGENT WORKFLOW

## STANDARD PRODUCTION WORKFLOW

### STAGE 1 — ASSIGNMENT
Chief AI Coordinator creates a task ID.
The task must include objectives and acceptance criteria.

### STAGE 2 — EXECUTION
The assigned specialist receives:
- Master System Prompt
- Specialist Prompt
- Task description
- Relevant project files
- Expected deliverables

### STAGE 3 — REPORTING
The agent submits its work using the standard report format.

### STAGE 4 — INDEPENDENT REVIEW
A second specialist reviews the deliverable when appropriate.

### STAGE 5 — QA
The result is checked against acceptance criteria.

### STAGE 6 — APPROVAL
The Chief AI Coordinator recommends acceptance or rejection.
The founder approves important project decisions.

### STAGE 7 — DOCUMENTATION
Approved work is recorded in the appropriate repository folder.

## TASK STATUS

PLANNED
ASSIGNED
IN_PROGRESS
REVIEW
REJECTED
APPROVED
BLOCKED

## RULE

No task is considered complete simply because
an AI agent says it is complete.
Evidence is required.
'@

Set-Content "10_AI_AGENTS\04_WORKFLOWS\AGENT_WORKFLOW.md" $workflow -Encoding UTF8

Write-Host "AGENT WORKFLOW CREATED"
