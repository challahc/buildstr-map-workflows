# Risk Assessment

**Purpose**: Identify and document migration risks with mitigation strategies

**Execution**: CONDITIONAL

**Execute IF**: Complex migration, regulated industry, critical workloads, or stakeholder request
**Skip IF**: Simple pilot, low-risk workloads, risk already captured in MRA

**Phase**: ASSESS (AWS MAP Phase 1)

## Prerequisites

- Portfolio Discovery complete
- MRA complete
- Application Analysis complete (if executed)
- TCO & Business Case complete

## Risk Categories

| Category | Examples |
|----------|----------|
| **Technical** | Data loss, performance degradation, incompatibility |
| **Business** | Downtime impact, revenue loss, customer impact |
| **Operational** | Skill gaps, process gaps, tooling gaps |
| **Security** | Compliance violations, data breaches, access issues |
| **Schedule** | Delays, resource conflicts, dependency delays |
| **Financial** | Cost overruns, hidden costs, funding issues |

## Step-by-Step Execution

### Step 1: Update State

Mark stage as in-progress:

```markdown
- [ ] Risk Assessment (IN PROGRESS)
```

### Step 2: Gather Risk Inputs

Review previous artifacts for risk indicators:

| Source | Risk Indicators |
|--------|-----------------|
| Portfolio Inventory | Data volumes, dependencies, complexity |
| MRA Report | Yellow/Red dimensions, gaps |
| Application Disposition | Refactor candidates, tight coupling |
| TCO Model | Cost assumptions, unknowns |

### Step 3: Identify Risks

For each risk category, brainstorm potential risks:

#### Technical Risks

| ID | Risk | Source |
|----|------|--------|
| T-001 | Data corruption during migration | Large data volumes |
| T-002 | Application incompatibility | Legacy dependencies |
| T-003 | Performance degradation | Different infrastructure |

#### Business Risks

| ID | Risk | Source |
|----|------|--------|
| B-001 | Extended downtime during cutover | Big-bang pattern |
| B-002 | Customer-facing service disruption | Critical apps |
| B-003 | Compliance gap during transition | Regulated industry |

#### Operational Risks

| ID | Risk | Source |
|----|------|--------|
| O-001 | Insufficient AWS skills | MRA People dimension |
| O-002 | Runbook gaps | MRA Process dimension |
| O-003 | Monitoring blind spots | New environment |

#### Security Risks

| ID | Risk | Source |
|----|------|--------|
| S-001 | IAM misconfiguration | New identity model |
| S-002 | Data exposure during transfer | Network security |
| S-003 | Compliance evidence gaps | Audit requirements |

#### Schedule Risks

| ID | Risk | Source |
|----|------|--------|
| SC-001 | Resource availability | Competing projects |
| SC-002 | Dependency delays | External teams |
| SC-003 | Scope creep | Stakeholder requests |

#### Financial Risks

| ID | Risk | Source |
|----|------|--------|
| F-001 | Cost overrun | TCO assumptions |
| F-002 | Hidden licensing costs | Complex licensing |
| F-003 | Extended parallel running costs | Rollback period |

### Step 4: Assess Each Risk

For each identified risk:

```markdown
## Risk: [ID] - [Name]

**Category**: [Technical/Business/Operational/Security/Schedule/Financial]

**Description**:
[Detailed description of the risk]

**Likelihood**: [1-5] - [Rare/Unlikely/Possible/Likely/Almost Certain]

**Impact**: [1-5] - [Negligible/Minor/Moderate/Major/Catastrophic]

**Risk Score**: [Likelihood x Impact] = [score]

**Risk Level**: [Low/Medium/High/Critical]

**Triggers/Indicators**:
- [What would indicate this risk is materializing]

**Mitigation Strategy**:
- [Action 1]
- [Action 2]

**Contingency Plan**:
- [If risk materializes, do this]

**Owner**: [Who owns this risk]

**Status**: [Open/Mitigating/Closed]
```

### Step 5: Create Risk Register

Generate `map-docs/assess/risk-register.md`:

```markdown
# Migration Risk Register

**Project**: [name]
**Date**: [date]
**Last Updated**: [date]

---

## Risk Matrix

```
Impact
  ^
5 |     |     | M   | H   | C   |
4 |     | M   | M   | H   | C   |
3 |  L  | M   | M   | H   | H   |
2 |  L  | L   | M   | M   | H   |
1 |  L  | L   | L   | M   | M   |
  +-----+-----+-----+-----+-----+-->
    1     2     3     4     5   Likelihood

L = Low, M = Medium, H = High, C = Critical
```

---

## Risk Summary

| Level | Count | IDs |
|-------|-------|-----|
| Critical | [n] | [IDs] |
| High | [n] | [IDs] |
| Medium | [n] | [IDs] |
| Low | [n] | [IDs] |

---

## Risk Register

### Critical Risks

| ID | Risk | L | I | Score | Mitigation | Owner | Status |
|----|------|---|---|-------|------------|-------|--------|
| [ID] | [name] | [L] | [I] | [S] | [summary] | [owner] | [status] |

### High Risks

| ID | Risk | L | I | Score | Mitigation | Owner | Status |
|----|------|---|---|-------|------------|-------|--------|
| [ID] | [name] | [L] | [I] | [S] | [summary] | [owner] | [status] |

### Medium Risks

| ID | Risk | L | I | Score | Mitigation | Owner | Status |
|----|------|---|---|-------|------------|-------|--------|
| [ID] | [name] | [L] | [I] | [S] | [summary] | [owner] | [status] |

### Low Risks

| ID | Risk | L | I | Score | Mitigation | Owner | Status |
|----|------|---|---|-------|------------|-------|--------|
| [ID] | [name] | [L] | [I] | [S] | [summary] | [owner] | [status] |

---

## Detailed Risk Descriptions

[Include full risk description for each High and Critical risk]

---

## Risk Response Plan

| Risk ID | Response Type | Actions | Timeline |
|---------|--------------|---------|----------|
| [ID] | Mitigate | [actions] | [when] |
| [ID] | Accept | [rationale] | N/A |
| [ID] | Transfer | [to whom] | [when] |
| [ID] | Avoid | [how] | [when] |

Response Types:
- **Mitigate**: Reduce likelihood or impact
- **Accept**: Acknowledge and monitor
- **Transfer**: Insurance or third party
- **Avoid**: Change approach to eliminate risk

---

## Risk Monitoring

| Risk ID | Trigger | Monitoring Method | Frequency |
|---------|---------|-------------------|-----------|
| [ID] | [trigger] | [method] | [frequency] |

---

## Evidence Sources

| Source | Risks Informed |
|--------|----------------|
| MRA Report | [IDs] |
| Portfolio Inventory | [IDs] |
| Stakeholder Input | [IDs] |
```

### Step 6: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Risk Assessment - Complete
**Timestamp**: [ISO 8601]

**Risks Identified**: [total count]
- Critical: [n]
- High: [n]
- Medium: [n]
- Low: [n]

**Top Risks**:
1. [Risk 1] - [brief description]
2. [Risk 2] - [brief description]
3. [Risk 3] - [brief description]

**Mitigation Actions Identified**: [count]

---
```

### Step 7: Update State

```markdown
- [x] Risk Assessment
```

### Step 8: Present Completion Message

```markdown
## Risk Assessment Complete

**Risk Summary**:

| Level | Count |
|-------|-------|
| Critical | [n] |
| High | [n] |
| Medium | [n] |
| Low | [n] |

**Top Risks**:
1. **[Risk 1]** - [mitigation summary]
2. **[Risk 2]** - [mitigation summary]
3. **[Risk 3]** - [mitigation summary]

**REVIEW REQUIRED:**
Please examine: `map-docs/assess/risk-register.md`

**MAP FUNDING NOTE:**
Risk assessment demonstrates due diligence and supports funding justification.

**WHAT'S NEXT?**

You may:
- **Request Changes** - Add risks or adjust assessments
- **Approve & Continue** - Proceed to [WAFR Generation / Assess Phase Summary]
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Risk Register | `map-docs/assess/risk-register.md` |

---

## Risk Scoring Guide

### Likelihood Scale

| Score | Label | Description |
|-------|-------|-------------|
| 1 | Rare | < 10% chance |
| 2 | Unlikely | 10-30% chance |
| 3 | Possible | 30-60% chance |
| 4 | Likely | 60-90% chance |
| 5 | Almost Certain | > 90% chance |

### Impact Scale

| Score | Label | Description |
|-------|-------|-------------|
| 1 | Negligible | Minimal impact, easily absorbed |
| 2 | Minor | Some impact, manageable |
| 3 | Moderate | Significant impact, requires action |
| 4 | Major | Severe impact, threatens objectives |
| 5 | Catastrophic | Project failure, major business impact |

### Risk Level Matrix

| Score | Level | Response |
|-------|-------|----------|
| 1-4 | Low | Accept or monitor |
| 5-9 | Medium | Mitigate, monitor closely |
| 10-19 | High | Active mitigation required |
| 20-25 | Critical | Immediate action, escalate |
