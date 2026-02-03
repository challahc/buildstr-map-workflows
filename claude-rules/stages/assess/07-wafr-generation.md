# WAFR Generation

**Purpose**: Generate AWS Well-Architected Framework Review findings

**Execution**: CONDITIONAL

**Execute IF**: New AWS environment, architecture review required, or stakeholder request
**Skip IF**: Existing validated architecture, simple rehost with no design changes

**Phase**: ASSESS (AWS MAP Phase 1)

## Prerequisites

- Portfolio Discovery complete
- MRA complete
- Target architecture conceptually defined

## Overview

The AWS Well-Architected Framework has six pillars:

| Pillar | Focus |
|--------|-------|
| **Operational Excellence** | Run and monitor systems for business value |
| **Security** | Protect information and systems |
| **Reliability** | Recover from failures, meet demand |
| **Performance Efficiency** | Use resources efficiently |
| **Cost Optimization** | Avoid unnecessary costs |
| **Sustainability** | Minimize environmental impact |

## Step-by-Step Execution

### Step 1: Update State

Mark stage as in-progress:

```markdown
- [ ] WAFR Generation (IN PROGRESS)
```

### Step 2: Define Architecture Scope

Identify what's being reviewed:

```markdown
**WAFR Scope**:
- Workloads: [list of workloads/applications]
- Target Architecture: [brief description]
- AWS Services: [list of planned services]
```

### Step 3: Assess Each Pillar

For each pillar, evaluate against best practices:

#### Operational Excellence

| Best Practice | Current State | Target State | Gap |
|---------------|---------------|--------------|-----|
| Define operational priorities | | | |
| Design for operations | | | |
| Operational readiness | | | |
| Observe system health | | | |
| Respond to events | | | |
| Learn and improve | | | |

#### Security

| Best Practice | Current State | Target State | Gap |
|---------------|---------------|--------------|-----|
| Identity and access management | | | |
| Detection | | | |
| Infrastructure protection | | | |
| Data protection | | | |
| Incident response | | | |

#### Reliability

| Best Practice | Current State | Target State | Gap |
|---------------|---------------|--------------|-----|
| Foundations | | | |
| Workload architecture | | | |
| Change management | | | |
| Failure management | | | |

#### Performance Efficiency

| Best Practice | Current State | Target State | Gap |
|---------------|---------------|--------------|-----|
| Selection | | | |
| Review | | | |
| Monitoring | | | |
| Tradeoffs | | | |

#### Cost Optimization

| Best Practice | Current State | Target State | Gap |
|---------------|---------------|--------------|-----|
| Practice cloud financial management | | | |
| Expenditure and usage awareness | | | |
| Cost-effective resources | | | |
| Manage demand and supply | | | |
| Optimize over time | | | |

#### Sustainability

| Best Practice | Current State | Target State | Gap |
|---------------|---------------|--------------|-----|
| Region selection | | | |
| Alignment to demand | | | |
| Software and architecture | | | |
| Data | | | |
| Hardware and services | | | |
| Process and culture | | | |

### Step 4: Identify High Risk Issues

Flag items that are:
- Not following best practices
- High impact if not addressed
- Blocking migration success

```markdown
**High Risk Issues (HRIs)**:

| ID | Pillar | Issue | Impact | Recommendation |
|----|--------|-------|--------|----------------|
| HRI-001 | Security | No MFA for root account | Critical | Enable MFA immediately |
| HRI-002 | Reliability | No multi-AZ design | High | Design for multi-AZ |
```

### Step 5: Create WAFR Report

Generate `map-docs/assess/wafr-report.md`:

```markdown
# Well-Architected Framework Review

**Project**: [name]
**Date**: [date]
**Workload**: [workload name/description]

---

## Executive Summary

**Overall Assessment**: [Good / Needs Improvement / Significant Gaps]

| Pillar | Rating | HRI Count |
|--------|--------|-----------|
| Operational Excellence | [G/Y/R] | [n] |
| Security | [G/Y/R] | [n] |
| Reliability | [G/Y/R] | [n] |
| Performance Efficiency | [G/Y/R] | [n] |
| Cost Optimization | [G/Y/R] | [n] |
| Sustainability | [G/Y/R] | [n] |

**Total High Risk Issues**: [count]

---

## High Risk Issues

### HRI-001: [Title]

**Pillar**: [pillar]
**Risk**: [High/Critical]

**Current State**:
[Description of current situation]

**Best Practice**:
[What should be done according to AWS]

**Recommendation**:
[Specific recommendation]

**Remediation Effort**: [Low/Medium/High]
**Remediation Phase**: [MOBILIZE/MIGRATE]

---

### HRI-002: [Title]

[Repeat for each HRI]

---

## Pillar Details

### Operational Excellence

**Rating**: [G/Y/R]

**Strengths**:
- [strength 1]
- [strength 2]

**Improvement Areas**:
| Area | Current | Recommendation | Priority |
|------|---------|----------------|----------|
| [area] | [current] | [rec] | H/M/L |

---

### Security

**Rating**: [G/Y/R]

**Strengths**:
- [strength 1]

**Improvement Areas**:
| Area | Current | Recommendation | Priority |
|------|---------|----------------|----------|
| [area] | [current] | [rec] | H/M/L |

---

### Reliability

**Rating**: [G/Y/R]

**Strengths**:
- [strength 1]

**Improvement Areas**:
| Area | Current | Recommendation | Priority |
|------|---------|----------------|----------|
| [area] | [current] | [rec] | H/M/L |

---

### Performance Efficiency

**Rating**: [G/Y/R]

**Strengths**:
- [strength 1]

**Improvement Areas**:
| Area | Current | Recommendation | Priority |
|------|---------|----------------|----------|
| [area] | [current] | [rec] | H/M/L |

---

### Cost Optimization

**Rating**: [G/Y/R]

**Strengths**:
- [strength 1]

**Improvement Areas**:
| Area | Current | Recommendation | Priority |
|------|---------|----------------|----------|
| [area] | [current] | [rec] | H/M/L |

---

### Sustainability

**Rating**: [G/Y/R]

**Strengths**:
- [strength 1]

**Improvement Areas**:
| Area | Current | Recommendation | Priority |
|------|---------|----------------|----------|
| [area] | [current] | [rec] | H/M/L |

---

## Improvement Plan

| Priority | HRI/Item | Action | Owner | Target Date |
|----------|----------|--------|-------|-------------|
| 1 | HRI-001 | [action] | [owner] | [date] |
| 2 | HRI-002 | [action] | [owner] | [date] |

---

## References

- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [AWS Well-Architected Tool](https://aws.amazon.com/well-architected-tool/)
```

### Step 6: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## WAFR Generation - Complete
**Timestamp**: [ISO 8601]

**Pillar Ratings**:
- Operational Excellence: [G/Y/R]
- Security: [G/Y/R]
- Reliability: [G/Y/R]
- Performance Efficiency: [G/Y/R]
- Cost Optimization: [G/Y/R]
- Sustainability: [G/Y/R]

**High Risk Issues**: [count]

**Key Findings**:
- [finding 1]
- [finding 2]

---
```

### Step 7: Update State

```markdown
- [x] WAFR Generation
```

### Step 8: Present Completion Message

```markdown
## WAFR Generation Complete

**Pillar Summary**:

| Pillar | Rating |
|--------|--------|
| Operational Excellence | [G/Y/R] |
| Security | [G/Y/R] |
| Reliability | [G/Y/R] |
| Performance Efficiency | [G/Y/R] |
| Cost Optimization | [G/Y/R] |
| Sustainability | [G/Y/R] |

**High Risk Issues**: [count]

**Top HRIs**:
1. **[HRI-001]**: [summary]
2. **[HRI-002]**: [summary]

**REVIEW REQUIRED:**
Please examine: `map-docs/assess/wafr-report.md`

**MAP FUNDING NOTE:**
WAFR demonstrates architecture due diligence for MAP funding.

**WHAT'S NEXT?**

You may:
- **Request Changes** - Adjust findings or add items
- **Approve & Continue** - Proceed to Assess Phase Summary
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| WAFR Report | `map-docs/assess/wafr-report.md` |

---

## Notes

- This is a simplified WAFR for migration planning purposes
- For formal AWS Well-Architected Review, use the AWS Well-Architected Tool
- HRIs should feed into Gap Remediation Plan in MOBILIZE phase
- Consider requesting AWS SA engagement for complex architectures
