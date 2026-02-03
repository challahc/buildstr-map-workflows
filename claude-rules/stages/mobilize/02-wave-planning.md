# Wave Planning

**Purpose**: Group applications into migration waves based on dependencies, risk, and business priority

**Execution**: ALWAYS

**Phase**: MOBILIZE (AWS MAP Phase 2)

## Prerequisites

- ASSESS phase complete
- Application Disposition available
- Gap Remediation Plan created

## Overview

Wave planning determines:
1. **Migration Pattern**: Phased (wave-based) vs. Big-Bang
2. **Wave Composition**: Which applications migrate together
3. **Wave Sequence**: Order of wave execution
4. **Wave Timing**: Schedule and change windows

## Step-by-Step Execution

### Step 1: Update State

Mark stage as in-progress:

```markdown
- [ ] Wave Planning (IN PROGRESS)
```

### Step 2: Determine Migration Pattern

Ask or determine from context:

**Phased (Wave-Based)**
- Applications grouped into waves
- Each wave migrates independently
- Incremental risk and validation
- Best for: Large portfolios, risk-averse orgs

**Big-Bang**
- All applications migrate together
- Single coordinated cutover
- Extensive rehearsal required
- Best for: Tightly coupled systems, time constraints

Use AskUserQuestion:
```
Question: What migration pattern should we use?
Options:
- Phased (wave-based) - Migrate in groups, validate incrementally
- Big-Bang - Migrate everything in single coordinated cutover
```

### Step 3: Define Wave Criteria

Establish criteria for grouping:

**Technical Criteria**:
- Dependencies (apps that must migrate together)
- Shared infrastructure (databases, storage)
- Integration points
- Technical complexity

**Business Criteria**:
- Business criticality
- Change windows available
- Stakeholder preferences
- Regulatory requirements

**Risk Criteria**:
- Application complexity
- Data sensitivity
- Rollback complexity
- User impact

### Step 4: Analyze Dependencies

Build dependency map:

```markdown
## Dependency Analysis

### Hard Dependencies (Must Migrate Together)
- App A <-> Database A (shared data)
- App B -> App C (real-time API)

### Soft Dependencies (Prefer Together)
- App D -> App E (batch integration, can tolerate latency)

### External Dependencies
- App F -> External API (no migration needed)
- App G -> On-prem system (retain connection)
```

### Step 5: Group into Waves

Apply wave composition rules:

**Wave 1 (Pilot)**:
- Low risk, low complexity
- Few dependencies
- Representative of broader portfolio
- Good for validating process

**Subsequent Waves**:
- Group by dependency clusters
- Balance complexity across waves
- Consider change window constraints
- End with highest complexity/risk

```markdown
## Wave Composition

### Wave 1 (Pilot)
| Application | Strategy | Complexity | Dependencies |
|-------------|----------|------------|--------------|
| App X | Rehost | Low | None |
| App Y | Rehost | Low | None |

**Rationale**: Low-risk applications to validate migration process.

### Wave 2
| Application | Strategy | Complexity | Dependencies |
|-------------|----------|------------|--------------|
| App A | Replatform | Medium | Database A |
| Database A | Replatform | Medium | None |

**Rationale**: First database migration, dependent application.

### Wave 3
| Application | Strategy | Complexity | Dependencies |
|-------------|----------|------------|--------------|
| App B | Rehost | Medium | App C |
| App C | Rehost | Low | None |

**Rationale**: Integrated applications, migrate together.

### Wave 4 (Final)
| Application | Strategy | Complexity | Dependencies |
|-------------|----------|------------|--------------|
| App D | Refactor | High | Multiple |

**Rationale**: Highest complexity, after process refined.
```

### Step 6: Define Wave Schedule

Consider constraints:

- Change windows (weekends, after hours)
- Business blackout periods
- Resource availability
- Gap remediation timeline

```markdown
## Wave Schedule

| Wave | Applications | Start Date | Duration | Change Window |
|------|--------------|------------|----------|---------------|
| Pilot | App X, Y | [date] | 1 week | Weekend |
| 2 | App A, DB A | [date] | 2 weeks | Weekend |
| 3 | App B, C | [date] | 1 week | Weekend |
| 4 | App D | [date] | 3 weeks | Extended weekend |

**Total Duration**: [weeks]
**Buffer Between Waves**: [days] for stabilization
```

### Step 7: Create Wave Plan

Generate `map-docs/mobilize/wave-plan.md`:

```markdown
# Migration Wave Plan

**Project**: [name]
**Date**: [date]
**Migration Pattern**: [Phased / Big-Bang]

---

## Executive Summary

**Total Workloads**: [count]
**Number of Waves**: [count]
**Estimated Duration**: [weeks]
**Target Completion**: [date]

---

## Migration Pattern

**Pattern**: [Phased / Big-Bang]

**Rationale**:
[Why this pattern was selected]

**Key Constraints**:
- Change windows: [details]
- Blackout periods: [dates]
- Resource constraints: [details]

---

## Wave Overview

| Wave | Name | Applications | Strategy | Start | Duration |
|------|------|--------------|----------|-------|----------|
| 1 | Pilot | [apps] | Rehost | [date] | [duration] |
| 2 | [name] | [apps] | [strategy] | [date] | [duration] |
| 3 | [name] | [apps] | [strategy] | [date] | [duration] |
| N | Final | [apps] | [strategy] | [date] | [duration] |

---

## Dependency Map

```
Wave 1 (Pilot)     Wave 2           Wave 3           Wave 4
+--------+
| App X  |
+--------+
| App Y  |
+--------+
                   +--------+       +--------+
                   | App A  |------>| App B  |
                   +--------+       +--------+
                       |                |
                       v                v
                   +--------+       +--------+
                   | DB A   |       | App C  |
                   +--------+       +--------+
                                                     +--------+
                                                     | App D  |
                                                     +--------+
```

---

## Wave Details

### Wave 1: Pilot

**Purpose**: Validate migration process and tooling

**Applications**:

| Application | Type | Size | Strategy | Owner |
|-------------|------|------|----------|-------|
| [App X] | [type] | [size] | Rehost | [owner] |
| [App Y] | [type] | [size] | Rehost | [owner] |

**Schedule**:
- Start: [date]
- Migration: [date/time]
- Validation: [date]
- Stabilization: [dates]
- Complete: [date]

**Change Window**: [details]

**Success Criteria**:
- [ ] Application functional in target environment
- [ ] Performance within acceptable range
- [ ] No data loss
- [ ] Users can access application
- [ ] Monitoring operational

**Rollback Trigger**:
- [condition that triggers rollback]

**Rollback Procedure**:
- [high-level rollback steps]

---

### Wave 2: [Name]

[Repeat structure for each wave]

---

## Critical Path

The following dependencies define the critical path:

1. Gap remediation complete -> Pilot can start
2. Pilot validated -> Wave 2 can start
3. Database A migrated -> App A can migrate
4. [etc.]

---

## Risk by Wave

| Wave | Risk Level | Key Risks | Mitigation |
|------|------------|-----------|------------|
| 1 | Low | Process untested | Extensive rehearsal |
| 2 | Medium | First DB migration | DBA on-call |
| 3 | Medium | Integration dependencies | Parallel testing |
| 4 | High | Complex refactor | Extended timeline |

---

## Resource Plan

| Wave | Cloud Engineer | DBA | App SME | Change Manager |
|------|----------------|-----|---------|----------------|
| 1 | 2 | 0 | 1 | 1 |
| 2 | 2 | 1 | 1 | 1 |
| 3 | 2 | 0 | 2 | 1 |
| 4 | 3 | 1 | 2 | 1 |

---

## Communication Plan

| Audience | Frequency | Method | Content |
|----------|-----------|--------|---------|
| Executives | Weekly | Email | Progress summary |
| IT Team | Daily during wave | Stand-up | Detailed status |
| Users | Pre/Post wave | Email | Service impact |

---

## Timeline

```
Jan       Feb       Mar       Apr
|---------|---------|---------|-------->
[Gap Rem]
    [Pilot]
         [Stab]
              [Wave 2]
                   [Stab]
                        [Wave 3]
                             [Stab]
                                  [Wave 4]
                                       [Stab]
                                            [Complete]
```

---

## Assumptions

| Assumption | Impact if Wrong |
|------------|-----------------|
| [assumption 1] | [impact] |
| [assumption 2] | [impact] |

---

## Evidence Sources

| Data | Source |
|------|--------|
| Dependencies | map-docs/assess/application-disposition.md |
| Risk | map-docs/assess/risk-register.md |
| Constraints | Stakeholder input |
```

### Step 8: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Wave Planning - Complete
**Timestamp**: [ISO 8601]

**Migration Pattern**: [Phased / Big-Bang]
**Total Waves**: [count]
**Total Duration**: [weeks]

**Wave Summary**:
- Wave 1 (Pilot): [apps]
- Wave 2: [apps]
- Wave 3: [apps]
- Wave N: [apps]

**Key Decisions**:
- [decision 1]
- [decision 2]

---
```

### Step 9: Update State

```markdown
- [x] Wave Planning
```

Record migration pattern decision in decisions log.

### Step 10: Present Completion Message

```markdown
## Wave Planning Complete

**Migration Pattern**: [Phased / Big-Bang]

**Wave Summary**:

| Wave | Applications | Duration | Start Date |
|------|--------------|----------|------------|
| Pilot | [apps] | [duration] | [date] |
| 2 | [apps] | [duration] | [date] |
| 3 | [apps] | [duration] | [date] |

**Total Duration**: [weeks]
**Target Completion**: [date]

**REVIEW REQUIRED:**
Please examine: `map-docs/mobilize/wave-plan.md`

**MAP FUNDING NOTE:**
Wave planning demonstrates structured approach for MAP funding.

**WHAT'S NEXT?**

You may:
- **Request Changes** - Adjust wave composition or timing
- **Approve & Continue** - Proceed to [Landing Zone Design / Runbook Generation]
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Wave Plan | `map-docs/mobilize/wave-plan.md` |

---

## Big-Bang Pattern Notes

If Big-Bang pattern selected:
- Single "wave" containing all applications
- Extensive rehearsal required (full dry-run)
- Single cutover event with go/no-go
- More detailed cutover planning stage
- Higher risk, shorter overall timeline
