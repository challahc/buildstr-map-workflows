# Session Continuity

**Purpose**: Enable MAP framework workflow to resume across Claude Code sessions

## The Challenge

Claude Code sessions have context limits and may be interrupted. Migrations are multi-week projects that require:
- Resume from where work left off
- Reconstruct necessary context
- Maintain workflow integrity
- Track decisions made in previous sessions

## State Tracking Mechanisms

### 1. map-state.md (Primary)

The `map-docs/map-state.md` file is the single source of truth for workflow progress.

**Contents**:
- Project overview (name, type, start date, current phase)
- Stage progress (checkboxes for completed/skipped/pending)
- Key decisions log
- Next action

**On Session Resume**:
1. Read `map-docs/map-state.md`
2. Identify current phase and stage
3. Load relevant artifacts from previous stages
4. Continue from "Next Action"

### 2. Claude Code TaskList (Secondary)

Use Claude Code's native task tracking for visibility:

```
TaskCreate: "MAP: [Project Name] - [Current Stage]"
TaskUpdate: status="in_progress"
TaskUpdate: status="completed"
```

**Benefits**:
- Visible in Claude Code's task list
- Persists across sessions
- User can see progress at a glance

### 3. audit.md (Recovery)

The `map-docs/audit.md` provides complete interaction history.

**Use for**:
- Reconstructing decisions if state is unclear
- Understanding rationale for past choices
- Debugging workflow issues
- Evidence trail for MAP funding

---

## Resume Protocol

When user returns to a MAP framework project:

### Step 1: Detect Existing State

```
Check for: map-docs/map-state.md
If exists: This is a resume scenario
If not: This is a new MAP workflow
```

### Step 2: Load State

Read `map-state.md` and identify:
- Current phase (ASSESS / MOBILIZE / MIGRATE)
- Last completed stage
- Next action to take
- Key decisions made

### Step 3: Present Status

```markdown
## MAP Framework Session Resumed

**Project**: [name]
**Current Phase**: [phase]
**Last Completed**: [stage]
**Next Action**: [action]

**Recent Decisions**:
- [List key decisions from state file]

Would you like to:
A) Continue from where we left off
B) Review the current state first
C) Start over (will archive existing map-docs)
```

### Step 4: Load Context

Based on current stage, load relevant artifacts:

| Current Stage | Load These Artifacts |
|---------------|---------------------|
| Portfolio Discovery | (none - starting point) |
| MRA | portfolio-inventory.md |
| Application Analysis | portfolio-inventory.md, mra-report.md |
| TCO & Business Case | All assess artifacts |
| Wave Planning | assess-analysis-report.md |
| Runbook Generation | wave-plan.md |
| Pilot Migration | wave-plan.md, runbooks/ |
| Wave Execution | All mobilize artifacts |
| Project Closure | All previous artifacts |

### Step 5: Continue Workflow

Resume from the "Next Action" specified in state file.

---

## State File Format

```markdown
# MAP State: [project-name]

## Project Overview

| Attribute | Value |
|-----------|-------|
| **Project** | [name] |
| **Migration Pattern** | Phased / Big-Bang |
| **Started** | [date] |
| **Current Phase** | ASSESS / MOBILIZE / MIGRATE |

---

## Stage Progress

### ASSESS PHASE

- [x] Workspace Detection
- [x] Portfolio Discovery
- [ ] Migration Readiness Assessment (IN PROGRESS)
- [ ] Application Analysis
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

- [ ] Wave Execution (Wave 1)
- [ ] Validation Checkpoint (Wave 1)
- [ ] Wave Execution (Wave 2)
- [ ] Validation Checkpoint (Wave 2)
- [ ] Cutover Execution
- [ ] Post-Migration Validation
- [ ] Optimization (CONDITIONAL)
- [ ] Project Closure

---

## Decisions Log

| Date | Decision | Rationale | Source |
|------|----------|-----------|--------|
| YYYY-MM-DD | Decision made | Why | Reference to evidence |

---

## Next Action

[Specific next step to take]
```

---

## Handling Interruptions

### Mid-Stage Interruption

If interrupted during a stage:
- State file shows stage as "IN PROGRESS"
- Check for partial artifacts
- Ask user: "Continue this stage or restart it?"

### User Returns After Long Gap

If significant time has passed (> 1 week):
- Summarize what was completed
- Confirm context is still valid
- Check if any source data has changed
- Offer to re-validate affected stages

### Data Changes

If source inventory or assessments have changed:
- Flag affected downstream artifacts
- Recommend re-running impacted stages
- Update audit.md with change rationale

---

## Migration-Specific Continuity

### Wave-Level State

During MIGRATE phase, track per-wave progress:

```markdown
## Wave Progress

### Wave 1 (Pilot)
- [x] Runbook finalized
- [x] Pre-migration validation
- [x] Migration executed
- [ ] Post-migration validation (IN PROGRESS)
- [ ] Stabilization complete

### Wave 2
- [ ] Runbook finalized
- [ ] Pre-migration validation
- [ ] Migration executed
- [ ] Post-migration validation
- [ ] Stabilization complete
```

### Rollback State

If rollback was executed:
- Document in audit.md with full details
- Update wave progress to show rollback
- State file captures lessons learned
- Next action reflects recovery plan

---

## Best Practices

1. **Update state immediately** after each stage completion
2. **Use TaskCreate/TaskUpdate** for Claude Code visibility
3. **Log decisions** in state file for future context
4. **Keep "Next Action" current** - this is the resume point
5. **Don't rely on conversation history** - always check state file
6. **Link to evidence** - state file should reference source documents
7. **Track wave progress** during MIGRATE phase
8. **Document rollbacks** thoroughly for MAP funding evidence
