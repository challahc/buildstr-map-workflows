# Assess Phase Summary

**Purpose**: Consolidate ASSESS phase findings into MAP funding deliverable

**Execution**: ALWAYS

**Phase**: ASSESS (AWS MAP Phase 1) - Final Stage

## Prerequisites

- All required ASSESS stages complete:
  - [x] Workspace Detection
  - [x] Portfolio Discovery
  - [x] Migration Readiness Assessment
  - [?] Application Analysis (if executed)
  - [x] TCO & Business Case
  - [?] Risk Assessment (if executed)
  - [?] WAFR Generation (if executed)

## Overview

This stage produces the **Assess Analysis Report**, the primary deliverable for AWS MAP Phase 1 funding. This document consolidates all ASSESS phase findings into a single executive-ready artifact.

## Step-by-Step Execution

### Step 1: Update State

Mark stage as in-progress:

```markdown
- [ ] Assess Phase Summary (IN PROGRESS)
```

### Step 2: Review All Artifacts

Read and summarize key findings from:

| Artifact | Key Findings to Extract |
|----------|------------------------|
| Portfolio Inventory | Scope, counts, dependencies |
| MRA Report | Dimension ratings, gaps |
| Application Disposition | 7R breakdown, complexity |
| TCO Model | Savings, payback, ROI |
| Business Case | Recommendation, drivers |
| Risk Register | Top risks, mitigations |
| WAFR Report | HRIs, architecture gaps |

### Step 3: Create Assess Analysis Report

Generate `map-docs/assess/assess-analysis-report.md`:

```markdown
# Migration Assessment Analysis Report

**Project**: [name]
**Date**: [date]
**Prepared By**: [team/company]
**Classification**: [Internal/Confidential]

---

## Executive Summary

### Purpose

This report summarizes the findings from the AWS Migration Assessment phase for [project/client name]. The assessment evaluated migration readiness, identified the target migration scope, developed a business case, and documented risks and recommendations.

### Scope

| Category | Count |
|----------|-------|
| Servers | [n] |
| Databases | [n] |
| Applications | [n] |
| Total Storage | [TB] |

### Key Findings

1. **Migration Readiness**: [Ready / Ready with Gaps / Not Ready]
   - [1-2 sentence summary of MRA findings]

2. **Business Case**: [Favorable / Marginal / Not Favorable]
   - Annual savings: $[amount] ([%] reduction)
   - Payback period: [months]

3. **Primary Risks**:
   - [Risk 1]
   - [Risk 2]

### Recommendation

**[Proceed to MOBILIZE / Address Gaps First / Do Not Proceed]**

[2-3 sentence rationale for recommendation]

---

## Migration Scope

### In-Scope Workloads

| Application | Type | Servers | Database | Strategy |
|-------------|------|---------|----------|----------|
| [app 1] | [type] | [n] | [db] | [7R] |
| [app 2] | [type] | [n] | [db] | [7R] |

### Migration Strategy Distribution

| Strategy | Count | % |
|----------|-------|---|
| Rehost | [n] | [%] |
| Replatform | [n] | [%] |
| Refactor | [n] | [%] |
| Repurchase | [n] | [%] |
| Retain | [n] | [%] |
| Retire | [n] | [%] |

### Out of Scope

| Item | Reason |
|------|--------|
| [item] | [reason] |

---

## Migration Readiness Assessment

### Overall Readiness: [Ready / Ready with Gaps / Not Ready]

| Dimension | Rating | Key Finding |
|-----------|--------|-------------|
| Business | [G/Y/R] | [finding] |
| Process | [G/Y/R] | [finding] |
| People | [G/Y/R] | [finding] |
| Platform | [G/Y/R] | [finding] |
| Operations | [G/Y/R] | [finding] |
| Security | [G/Y/R] | [finding] |

### Critical Gaps Requiring Remediation

| ID | Dimension | Gap | Remediation |
|----|-----------|-----|-------------|
| G-001 | [dim] | [gap] | [action] |
| G-002 | [dim] | [gap] | [action] |

---

## Financial Analysis

### Total Cost of Ownership

| Metric | Value |
|--------|-------|
| Current Annual Cost | $[amount] |
| Target Annual Cost | $[amount] |
| Annual Savings | $[amount] ([%]) |
| Migration Investment | $[amount] |
| Payback Period | [months] |
| 3-Year TCO Savings | $[amount] |
| 5-Year ROI | [%] |

### Cost Breakdown

| Category | Current | Target | Savings |
|----------|---------|--------|---------|
| Compute | $[amt] | $[amt] | $[amt] |
| Storage | $[amt] | $[amt] | $[amt] |
| Licensing | $[amt] | $[amt] | $[amt] |
| Operations | $[amt] | $[amt] | $[amt] |
| **Total** | $[amt] | $[amt] | $[amt] |

### Business Case Summary

**Recommendation**: [Proceed / Do Not Proceed]

**Business Drivers**:
- [Driver 1]
- [Driver 2]

**Key Benefits**:
- [Benefit 1]
- [Benefit 2]

---

## Risk Summary

### Risk Profile

| Level | Count |
|-------|-------|
| Critical | [n] |
| High | [n] |
| Medium | [n] |
| Low | [n] |

### Top Risks

| Risk | Level | Mitigation |
|------|-------|------------|
| [risk 1] | [level] | [mitigation] |
| [risk 2] | [level] | [mitigation] |
| [risk 3] | [level] | [mitigation] |

---

## Architecture Highlights

### Target Architecture

[Brief description of target AWS architecture]

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| [decision 1] | [rationale] |
| [decision 2] | [rationale] |

### Well-Architected Review Summary (if applicable)

| Pillar | Rating |
|--------|--------|
| Operational Excellence | [G/Y/R] |
| Security | [G/Y/R] |
| Reliability | [G/Y/R] |
| Performance Efficiency | [G/Y/R] |
| Cost Optimization | [G/Y/R] |
| Sustainability | [G/Y/R] |

**High Risk Issues**: [count]

---

## Next Steps: MOBILIZE Phase

### Recommended Actions

1. **Gap Remediation** - Address critical gaps from MRA
   - [Gap 1] - [timeline]
   - [Gap 2] - [timeline]

2. **Wave Planning** - Group workloads into migration waves
   - Recommended pattern: [Phased / Big-Bang]
   - Estimated waves: [n]

3. **Pilot Selection** - Execute proof-of-concept migration
   - Recommended pilot: [application/workload]
   - Rationale: [why this pilot]

4. **Runbook Development** - Create migration procedures

5. **Cutover Planning** - Define go/no-go criteria

### Estimated Timeline

| Phase | Duration | Target Dates |
|-------|----------|--------------|
| MOBILIZE | [weeks] | [start - end] |
| MIGRATE | [weeks] | [start - end] |
| Total | [weeks] | [start - end] |

### Resource Requirements

| Role | FTE | Source |
|------|-----|--------|
| [role 1] | [n] | [internal/external] |
| [role 2] | [n] | [internal/external] |

---

## MAP Funding Alignment

### Phase 1 (ASSESS) Deliverables

| Deliverable | Status | Location |
|-------------|--------|----------|
| Portfolio Inventory | Complete | map-docs/assess/portfolio-inventory.md |
| Migration Readiness Assessment | Complete | map-docs/assess/mra-report.md |
| Application Disposition | Complete | map-docs/assess/application-disposition.md |
| TCO Model | Complete | map-docs/assess/tco-model.md |
| Business Case | Complete | map-docs/assess/business-case.md |
| Risk Assessment | Complete | map-docs/assess/risk-register.md |
| WAFR (if applicable) | Complete | map-docs/assess/wafr-report.md |
| **This Report** | Complete | map-docs/assess/assess-analysis-report.md |

### Funding Eligibility

- **Projected Annual Spend**: $[amount]
- **MAP Tier**: [Tier 1/2/3 based on spend]
- **Potential MOBILIZE Funding**: $[amount] (up to 20% of ARR, max $400k)
- **Potential MIGRATE Credits**: [%] of ARR

---

## Appendices

### A. Evidence Sources

| Source | Location | Date |
|--------|----------|------|
| AWS Inventory | map-docs/sources/ | [date] |
| Stakeholder Interviews | map-docs/sources/meetings/ | [dates] |
| Questionnaire Responses | map-docs/sources/ | [date] |

### B. Detailed Artifacts

- Portfolio Inventory: `map-docs/assess/portfolio-inventory.md`
- MRA Report: `map-docs/assess/mra-report.md`
- Application Disposition: `map-docs/assess/application-disposition.md`
- TCO Model: `map-docs/assess/tco-model.md`
- Business Case: `map-docs/assess/business-case.md`
- Risk Register: `map-docs/assess/risk-register.md`

### C. Approval

| Role | Name | Date | Approval |
|------|------|------|----------|
| Executive Sponsor | | | |
| Project Lead | | | |
| Technical Lead | | | |

---

**Document Version**: 1.0
**Last Updated**: [date]
```

### Step 4: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Assess Phase Summary - Complete
**Timestamp**: [ISO 8601]

**ASSESS PHASE COMPLETE**

**Summary**:
- Workloads in scope: [count]
- Migration readiness: [status]
- Annual savings: $[amount]
- Payback period: [months]
- Top risks: [count]
- Critical gaps: [count]

**Recommendation**: [Proceed to MOBILIZE / etc.]

**Deliverable**: map-docs/assess/assess-analysis-report.md

---

# MOBILIZE PHASE BEGINS

---
```

### Step 5: Update State

```markdown
- [x] Assess Phase Summary

## Current Phase: MOBILIZE
```

### Step 6: Present Completion Message

```markdown
## ASSESS Phase Complete

Congratulations! The Assessment phase is complete.

**Summary**:

| Metric | Value |
|--------|-------|
| Workloads in Scope | [n] |
| Migration Readiness | [status] |
| Annual Savings | $[amount] |
| Payback Period | [months] |
| Risks Identified | [n] |
| Gaps to Remediate | [n] |

**Recommendation**: [Proceed to MOBILIZE / etc.]

**REVIEW REQUIRED:**
Please examine: `map-docs/assess/assess-analysis-report.md`

**MAP FUNDING NOTE:**
The Assess Analysis Report is your primary deliverable for MAP Phase 1 funding. Ensure it's reviewed by stakeholders before submission.

**WHAT'S NEXT?**

The ASSESS phase is complete. You may:
- **Request Changes** - Revise any assessment findings
- **Approve & Continue** - Proceed to MOBILIZE phase (Gap Remediation)

MOBILIZE phase will:
1. Create gap remediation plan
2. Plan migration waves
3. Generate runbooks
4. Execute pilot migration
5. Plan cutover

Ready to continue?
```

**Wait for explicit approval** before proceeding to MOBILIZE phase.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Assess Analysis Report | `map-docs/assess/assess-analysis-report.md` |

---

## Quality Checklist

- [ ] All ASSESS artifacts reviewed and current
- [ ] Executive summary captures key findings
- [ ] Financial analysis complete with sources
- [ ] All gaps documented with remediation plans
- [ ] Risks documented with mitigations
- [ ] Next steps clearly defined
- [ ] Evidence sources linked
- [ ] Approval section included
