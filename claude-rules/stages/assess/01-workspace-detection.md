# Workspace Detection

**Purpose**: Analyze workspace state, detect existing artifacts, and initialize workflow

**Execution**: ALWAYS - This stage always runs first

**Phase**: ASSESS (AWS MAP Phase 1)

## Prerequisites

- User has activated MAP framework ("Using MAP framework, ..." or `/map`)
- Welcome message has been displayed

## Step-by-Step Execution

### Step 1: Log Initial Request

**MANDATORY**: Log the user's complete raw request in `audit.md`:

```markdown
## Workspace Detection - Initial Request
**Timestamp**: [ISO 8601]
**User Input**: "[Complete raw user input - never summarize]"
**Context**: MAP framework workflow initiated

---
```

### Step 2: Check for Existing MAP State

Look for `map-docs/map-state.md` in the project:

**If exists**: This is a RESUME scenario
- Read the state file
- Identify current phase and last completed stage
- Present resume options (see Session Continuity)

**If not exists**: This is a NEW workflow
- Continue with workspace detection

### Step 3: Scan for Existing Artifacts

Check for migration-related documentation:

**Knowledge Base / Inventory**:
- Look for existing inventory files (CSV, MD, spreadsheets)
- Check for architecture diagrams
- Scan for existing assessments or questionnaires

**AWS Configuration**:
- Check for AWS CLI configuration
- Look for existing IaC (Terraform, CloudFormation)
- Detect landing zone artifacts

**Common Locations**:
```
./docs/inventory/
./docs/architecture/
./knowledge-base/
~/Code/{project}-knowledge-base/
```

### Step 4: Detect Source Environment

Identify what's being migrated:

| Indicator | Environment Type |
|-----------|------------------|
| AWS inventory scripts | AWS-to-AWS migration |
| VMware artifacts | VMware to AWS |
| SQL Server references | Database migration |
| On-prem inventory | Data center to AWS |

### Step 5: Initialize State File

Create `map-docs/map-state.md`:

```markdown
# MAP State: [project-name]

## Project Overview

| Attribute | Value |
|-----------|-------|
| **Project** | [name from directory or user input] |
| **Source Environment** | [detected or TBD] |
| **Target Environment** | AWS |
| **Started** | [current date] |
| **Current Phase** | ASSESS |

---

## Existing Artifacts Detected

| Artifact | Location | Status |
|----------|----------|--------|
| [name] | [path] | Will reference |

---

## Stage Progress

### ASSESS PHASE

- [x] Workspace Detection
- [ ] Portfolio Discovery
- [ ] Migration Readiness Assessment
- [ ] Application Analysis (CONDITIONAL)
- [ ] TCO & Business Case
- [ ] Risk Assessment (CONDITIONAL)
- [ ] WAFR Generation (CONDITIONAL)
- [ ] Assess Phase Summary

### MOBILIZE PHASE

- [ ] Gap Remediation Plan
- [ ] Wave Planning
- [ ] Landing Zone Design (CONDITIONAL)
- [ ] Runbook Generation
- [ ] Pilot Migration
- [ ] Cutover Planning
- [ ] Mobilize Phase Summary

### MIGRATE PHASE

- [ ] Wave Execution
- [ ] Validation Checkpoint
- [ ] Cutover Execution (CONDITIONAL)
- [ ] Post-Migration Validation
- [ ] Optimization (CONDITIONAL)
- [ ] Project Closure

---

## Decisions Log

| Date | Decision | Rationale | Source |
|------|----------|-----------|--------|

---

## Next Action

Proceed to Portfolio Discovery stage.
```

### Step 6: Initialize Audit File

Create `map-docs/audit.md`:

```markdown
# MAP Audit Log: [project-name]

This file contains a complete record of all MAP framework interactions, decisions, and evidence references.

---

## Workspace Detection - Complete
**Timestamp**: [ISO 8601]
**AI Response**: Workspace analyzed.
**Existing Artifacts**: [list or "None detected"]
**Source Environment**: [type]
**Target Environment**: AWS

---
```

### Step 7: Create Sources Directory (if needed)

If no existing knowledge base:

```bash
mkdir -p map-docs/sources/meetings
```

This is where source evidence will be stored.

### Step 8: Create Task for Tracking

Use Claude Code's TaskCreate for visibility:

```
TaskCreate:
  subject: "MAP: [Project Name] - ASSESS Phase"
  description: "AWS MAP migration framework - Assessment phase"
```

### Step 9: Present Completion Message

```markdown
## Workspace Detection Complete

**Project**: [name]
**Source Environment**: [type]
**Target**: AWS

**Existing Artifacts Detected**:
[List detected artifacts or "No existing migration artifacts found"]

**Knowledge Base**:
[If detected: "Found at [path] - will reference during assessment"]
[If not: "No existing KB - will create artifacts from scratch"]

**Next Stage**: Portfolio Discovery

Proceeding automatically...
```

### Step 10: Determine Next Stage

| Scenario | Next Stage |
|----------|------------|
| New workflow | Portfolio Discovery |
| Resume scenario | Stage from state file |
| Existing inventory detected | Portfolio Discovery (validation mode) |

**Proceed automatically** - no approval gate needed for this stage.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| State file | `map-docs/map-state.md` |
| Audit log | `map-docs/audit.md` |
| Sources directory | `map-docs/sources/` |

---

## Notes

- This stage does NOT require explicit approval
- Proceed automatically to next stage after completion
- If resuming, follow Session Continuity protocol instead
- Log ALL detected artifacts - they become evidence links
