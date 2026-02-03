# Gap Remediation Plan

**Purpose**: Create action plan to address MRA gaps before migration execution

**Execution**: ALWAYS

**Phase**: MOBILIZE (AWS MAP Phase 2)

## Prerequisites

- ASSESS phase complete
- MRA Report available with gaps identified
- Risk Register available (if executed)
- WAFR Report available (if executed)

## Overview

This stage consolidates all gaps from ASSESS phase artifacts and creates a prioritized remediation plan. Gaps must be addressed before migration can proceed safely.

## Step-by-Step Execution

### Step 1: Update State

Mark stage as in-progress:

```markdown
- [ ] Gap Remediation Plan (IN PROGRESS)
```

### Step 2: Gather All Gaps

Collect gaps from ASSESS artifacts:

| Source | Gap Types |
|--------|-----------|
| MRA Report | CAF dimension gaps (Business, Process, People, Platform, Operations, Security) |
| Risk Register | Risk mitigations requiring pre-work |
| WAFR Report | High Risk Issues (HRIs) |

### Step 3: Consolidate and Deduplicate

Create master gap list:

```markdown
| ID | Source | Gap | Dimension | Severity |
|----|--------|-----|-----------|----------|
| GAP-001 | MRA | No IAM strategy | Security | High |
| GAP-002 | MRA | Missing runbooks | Operations | Medium |
| GAP-003 | WAFR | No multi-AZ design | Reliability | High |
| GAP-004 | Risk | Skill gaps | People | High |
```

### Step 4: Prioritize Gaps

Use prioritization matrix:

**Priority Criteria**:
- **P1 - Critical**: Blocks migration, must fix before pilot
- **P2 - High**: Significant risk, fix before production migration
- **P3 - Medium**: Important, can fix during MIGRATE phase
- **P4 - Low**: Nice to have, post-migration improvement

**Prioritization Factors**:
- Impact on migration success
- Effort to remediate
- Dependencies on other gaps
- Availability of resources

### Step 5: Define Remediation Actions

For each gap:

```markdown
## GAP-001: No IAM Strategy

**Priority**: P1 - Critical
**Source**: MRA Security Dimension
**Severity**: High

**Gap Description**:
No documented IAM strategy for AWS environment. Root account in use for daily operations.

**Business Impact**:
- Security audit failure risk
- Blast radius of compromised credentials
- Compliance non-conformance

**Remediation Actions**:

| # | Action | Owner | Effort | Due Date |
|---|--------|-------|--------|----------|
| 1 | Enable MFA on root account | [owner] | 1 hour | [date] |
| 2 | Create IAM users for admins | [owner] | 4 hours | [date] |
| 3 | Define IAM role structure | [owner] | 2 days | [date] |
| 4 | Implement least-privilege policies | [owner] | 3 days | [date] |
| 5 | Document IAM procedures | [owner] | 1 day | [date] |

**Total Effort**: 5 days
**Dependencies**: None
**Verification**: Security review checklist

**Status**: [ ] Not Started / [ ] In Progress / [ ] Complete
```

### Step 6: Create Remediation Timeline

Build timeline showing when gaps will be addressed:

```markdown
## Remediation Timeline

### Week 1: Critical Security Gaps
- GAP-001: IAM Strategy
- GAP-005: Network Security

### Week 2: Platform Gaps
- GAP-003: Multi-AZ Design
- GAP-006: Landing Zone Setup

### Week 3: Operational Gaps
- GAP-002: Runbook Development
- GAP-007: Monitoring Setup

### Week 4: People Gaps
- GAP-004: AWS Training
- GAP-008: Role Assignments
```

### Step 7: Create Gap Remediation Plan

Generate `map-docs/mobilize/gap-remediation-plan.md`:

```markdown
# Gap Remediation Plan

**Project**: [name]
**Date**: [date]
**MOBILIZE Phase Start**: [date]

---

## Executive Summary

**Total Gaps Identified**: [count]
**Critical (P1)**: [count] - Must complete before pilot
**High (P2)**: [count] - Must complete before production migration
**Medium (P3)**: [count] - Complete during MIGRATE phase
**Low (P4)**: [count] - Post-migration improvements

**Estimated Total Effort**: [person-days]
**Target Completion**: [date]

---

## Gap Summary by Source

| Source | Count | P1 | P2 | P3 | P4 |
|--------|-------|----|----|----|----|
| MRA | [n] | [n] | [n] | [n] | [n] |
| Risk Register | [n] | [n] | [n] | [n] | [n] |
| WAFR | [n] | [n] | [n] | [n] | [n] |
| **Total** | [n] | [n] | [n] | [n] | [n] |

---

## Gap Summary by Dimension

| Dimension | Count | Critical Gaps |
|-----------|-------|---------------|
| Business | [n] | [list] |
| Process | [n] | [list] |
| People | [n] | [list] |
| Platform | [n] | [list] |
| Operations | [n] | [list] |
| Security | [n] | [list] |

---

## Critical Gaps (P1) - Pre-Pilot

These gaps MUST be resolved before pilot migration.

### GAP-001: [Title]

[Full gap detail as shown in Step 5]

### GAP-002: [Title]

[Full gap detail]

---

## High Priority Gaps (P2) - Pre-Production

These gaps must be resolved before production migration waves.

### GAP-003: [Title]

[Full gap detail]

---

## Medium Priority Gaps (P3) - During Migration

These gaps can be addressed during MIGRATE phase.

| ID | Gap | Target Wave | Owner |
|----|-----|-------------|-------|
| GAP-00X | [gap] | Wave [n] | [owner] |

---

## Low Priority Gaps (P4) - Post-Migration

These are improvements to address after migration complete.

| ID | Gap | Target Date | Owner |
|----|-----|-------------|-------|
| GAP-00X | [gap] | Post-migration | [owner] |

---

## Remediation Timeline

```
Week 1    Week 2    Week 3    Week 4    Pilot
|---------|---------|---------|---------|---->
[====P1 Gaps====]
          [=====P2 Gaps=====]
                    [===P2 Gaps===]
                              [Ready]
```

### Detailed Schedule

| Week | Gaps | Focus Area | Milestone |
|------|------|------------|-----------|
| 1 | GAP-001, 005 | Security | IAM ready |
| 2 | GAP-003, 006 | Platform | Landing zone ready |
| 3 | GAP-002, 007 | Operations | Monitoring ready |
| 4 | GAP-004, 008 | People | Team ready |
| 5 | - | Verification | Ready for pilot |

---

## Resource Requirements

| Role | FTE | Weeks | Total Days |
|------|-----|-------|------------|
| Cloud Architect | [n] | [n] | [n] |
| Security Engineer | [n] | [n] | [n] |
| DevOps Engineer | [n] | [n] | [n] |
| **Total** | | | [n] |

---

## Dependencies

| Gap | Depends On | Blocks |
|-----|------------|--------|
| GAP-003 | GAP-006 | Pilot migration |
| GAP-002 | GAP-003 | Wave execution |

---

## Verification Criteria

Each gap must meet verification criteria before marked complete:

| Gap | Verification Method | Verifier |
|-----|---------------------|----------|
| GAP-001 | Security checklist | [name] |
| GAP-002 | Runbook walkthrough | [name] |
| GAP-003 | Architecture review | [name] |

---

## Risk of Non-Remediation

| Gap | Risk if Not Remediated | Migration Impact |
|-----|------------------------|------------------|
| GAP-001 | Security breach | Block migration |
| GAP-002 | Failed cutover | Delayed recovery |

---

## Tracking

### Status Summary

| Status | Count |
|--------|-------|
| Not Started | [n] |
| In Progress | [n] |
| Complete | [n] |
| Blocked | [n] |

### Progress Updates

| Date | Update |
|------|--------|
| [date] | [update] |

---

## Evidence Sources

| Gap | Source Document |
|-----|-----------------|
| GAP-001 | map-docs/assess/mra-report.md#security |
| GAP-003 | map-docs/assess/wafr-report.md#HRI-002 |
```

### Step 8: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Gap Remediation Plan - Complete
**Timestamp**: [ISO 8601]

**Gaps Identified**: [total]
- Critical (P1): [n]
- High (P2): [n]
- Medium (P3): [n]
- Low (P4): [n]

**Estimated Effort**: [person-days]
**Target Completion**: [date]

**Critical Gaps**:
- [GAP-001]: [description]
- [GAP-002]: [description]

---
```

### Step 9: Update State

```markdown
- [x] Gap Remediation Plan
```

### Step 10: Present Completion Message

```markdown
## Gap Remediation Plan Complete

**Gap Summary**:

| Priority | Count | Status |
|----------|-------|--------|
| P1 Critical | [n] | Must complete before pilot |
| P2 High | [n] | Must complete before production |
| P3 Medium | [n] | During migration |
| P4 Low | [n] | Post-migration |

**Estimated Effort**: [person-days]
**Target Completion**: [date]

**REVIEW REQUIRED:**
Please examine: `map-docs/mobilize/gap-remediation-plan.md`

**MAP FUNDING NOTE:**
Gap remediation demonstrates proactive risk management for MAP funding.

**WHAT'S NEXT?**

You may:
- **Request Changes** - Adjust priorities or add gaps
- **Approve & Continue** - Proceed to Wave Planning

Note: Critical gaps must be completed before pilot migration.
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Gap Remediation Plan | `map-docs/mobilize/gap-remediation-plan.md` |

---

## Notes

- Gap remediation happens in parallel with other MOBILIZE activities
- Critical gaps must complete before pilot
- Track progress in state file
- Update audit log as gaps are completed
