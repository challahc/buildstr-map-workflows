# Migration Readiness Assessment (MRA)

**Purpose**: Assess readiness across AWS Cloud Adoption Framework (CAF) dimensions

**Execution**: ALWAYS

**Phase**: ASSESS (AWS MAP Phase 1)

## Prerequisites

- Portfolio Discovery complete
- `map-docs/assess/portfolio-inventory.md` exists
- Stakeholder access for assessment questions

## Overview

The MRA evaluates six CAF dimensions using a traffic light system:
- **GREEN**: Ready, no significant gaps
- **YELLOW**: Gaps exist but manageable
- **RED**: Critical gaps requiring remediation

## Step-by-Step Execution

### Step 1: Update State

Mark stage as in-progress:

```markdown
- [ ] Migration Readiness Assessment (IN PROGRESS)
```

### Step 2: Gather Assessment Data

Create questions file for stakeholder input:

**Create** `map-docs/sources/mra-questionnaire.md`:

```markdown
# Migration Readiness Assessment Questionnaire

Please answer each question. Your responses will inform the readiness assessment.

---

## 1. BUSINESS

### 1.1 Executive Sponsorship
**Question**: Is there executive sponsorship for this migration?
**Answer**:

### 1.2 Business Case
**Question**: Has a business case been developed and approved?
**Answer**:

### 1.3 Success Metrics
**Question**: What KPIs will measure migration success?
**Answer**:

### 1.4 Stakeholder Alignment
**Question**: Are all stakeholders aligned on migration goals?
**Answer**:

---

## 2. PROCESS

### 2.1 Change Management
**Question**: Is there an established change management process?
**Answer**:

### 2.2 Governance
**Question**: What governance framework exists for cloud decisions?
**Answer**:

### 2.3 Agile/DevOps
**Question**: What is the current software delivery methodology?
**Answer**:

### 2.4 Documentation
**Question**: Are runbooks and procedures documented?
**Answer**:

---

## 3. PEOPLE

### 3.1 Cloud Skills
**Question**: What AWS/cloud certifications exist in the team?
**Answer**:

### 3.2 Training Plan
**Question**: Is there a cloud training plan?
**Answer**:

### 3.3 Roles & Responsibilities
**Question**: Are cloud roles defined (Cloud Architect, DevOps, etc.)?
**Answer**:

### 3.4 Staffing
**Question**: Is staffing adequate for migration and operations?
**Answer**:

---

## 4. PLATFORM

### 4.1 Landing Zone
**Question**: Is an AWS landing zone established?
**Answer**:

### 4.2 Networking
**Question**: Is connectivity to AWS configured (VPN, Direct Connect)?
**Answer**:

### 4.3 Tooling
**Question**: What migration/deployment tools are in use?
**Answer**:

### 4.4 Architecture Standards
**Question**: Are target architecture patterns defined?
**Answer**:

---

## 5. OPERATIONS

### 5.1 Monitoring
**Question**: What monitoring tools are in use?
**Answer**:

### 5.2 Incident Response
**Question**: Is there an incident response process?
**Answer**:

### 5.3 Backup/DR
**Question**: What is the backup and DR strategy?
**Answer**:

### 5.4 Patching
**Question**: What is the patching cadence?
**Answer**:

---

## 6. SECURITY

### 6.1 Identity
**Question**: What identity management is used (AD, SSO, etc.)?
**Answer**:

### 6.2 Compliance
**Question**: What compliance requirements apply (HIPAA, PCI, SOC2)?
**Answer**:

### 6.3 Data Protection
**Question**: How is sensitive data classified and protected?
**Answer**:

### 6.4 Security Tools
**Question**: What security tools are in use (SIEM, vulnerability scanning)?
**Answer**:
```

Ask user to complete or gather responses interactively.

### Step 3: Assess Each Dimension

For each CAF dimension, evaluate and assign traffic light:

#### Business Dimension

| Criteria | Evidence | Rating |
|----------|----------|--------|
| Executive sponsor identified | [source] | G/Y/R |
| Business case approved | [source] | G/Y/R |
| Success metrics defined | [source] | G/Y/R |
| Stakeholder alignment | [source] | G/Y/R |

**Overall Business Rating**: [G/Y/R]

#### Process Dimension

| Criteria | Evidence | Rating |
|----------|----------|--------|
| Change management process | [source] | G/Y/R |
| Cloud governance framework | [source] | G/Y/R |
| DevOps/Agile adoption | [source] | G/Y/R |
| Documentation standards | [source] | G/Y/R |

**Overall Process Rating**: [G/Y/R]

#### People Dimension

| Criteria | Evidence | Rating |
|----------|----------|--------|
| Cloud skills present | [source] | G/Y/R |
| Training plan exists | [source] | G/Y/R |
| Roles defined | [source] | G/Y/R |
| Adequate staffing | [source] | G/Y/R |

**Overall People Rating**: [G/Y/R]

#### Platform Dimension

| Criteria | Evidence | Rating |
|----------|----------|--------|
| Landing zone ready | [source] | G/Y/R |
| Network connectivity | [source] | G/Y/R |
| Migration tooling | [source] | G/Y/R |
| Architecture standards | [source] | G/Y/R |

**Overall Platform Rating**: [G/Y/R]

#### Operations Dimension

| Criteria | Evidence | Rating |
|----------|----------|--------|
| Monitoring solution | [source] | G/Y/R |
| Incident response | [source] | G/Y/R |
| Backup/DR strategy | [source] | G/Y/R |
| Patching process | [source] | G/Y/R |

**Overall Operations Rating**: [G/Y/R]

#### Security Dimension

| Criteria | Evidence | Rating |
|----------|----------|--------|
| Identity management | [source] | G/Y/R |
| Compliance requirements | [source] | G/Y/R |
| Data protection | [source] | G/Y/R |
| Security tooling | [source] | G/Y/R |

**Overall Security Rating**: [G/Y/R]

### Step 4: Create MRA Report

Generate `map-docs/assess/mra-report.md`:

```markdown
# Migration Readiness Assessment Report

**Project**: [name]
**Assessment Date**: [date]
**Assessed By**: [names]

---

## Executive Summary

| Dimension | Rating | Key Finding |
|-----------|--------|-------------|
| Business | [G/Y/R] | [summary] |
| Process | [G/Y/R] | [summary] |
| People | [G/Y/R] | [summary] |
| Platform | [G/Y/R] | [summary] |
| Operations | [G/Y/R] | [summary] |
| Security | [G/Y/R] | [summary] |

**Overall Readiness**: [Ready / Ready with Gaps / Not Ready]

---

## Detailed Findings

### Business

**Rating**: [G/Y/R]

**Strengths**:
- [strength 1]
- [strength 2]

**Gaps**:
- [gap 1] - **Impact**: [description]
- [gap 2] - **Impact**: [description]

**Evidence**: [link to sources]

---

### Process

**Rating**: [G/Y/R]

**Strengths**:
- [strength 1]

**Gaps**:
- [gap 1] - **Impact**: [description]

**Evidence**: [link to sources]

---

### People

**Rating**: [G/Y/R]

**Strengths**:
- [strength 1]

**Gaps**:
- [gap 1] - **Impact**: [description]

**Evidence**: [link to sources]

---

### Platform

**Rating**: [G/Y/R]

**Strengths**:
- [strength 1]

**Gaps**:
- [gap 1] - **Impact**: [description]

**Evidence**: [link to sources]

---

### Operations

**Rating**: [G/Y/R]

**Strengths**:
- [strength 1]

**Gaps**:
- [gap 1] - **Impact**: [description]

**Evidence**: [link to sources]

---

### Security

**Rating**: [G/Y/R]

**Strengths**:
- [strength 1]

**Gaps**:
- [gap 1] - **Impact**: [description]

**Evidence**: [link to sources]

---

## Gap Summary

| ID | Dimension | Gap | Severity | Remediation Phase |
|----|-----------|-----|----------|-------------------|
| G-001 | [dim] | [gap] | High/Med/Low | ASSESS/MOBILIZE |
| G-002 | [dim] | [gap] | High/Med/Low | ASSESS/MOBILIZE |

---

## Recommendations

1. **[Recommendation 1]** - Addresses gap G-001
2. **[Recommendation 2]** - Addresses gap G-002

---

## Evidence Sources

| Source | Location | Date |
|--------|----------|------|
| MRA Questionnaire | map-docs/sources/mra-questionnaire.md | [date] |
| Stakeholder Interview | [link] | [date] |
```

### Step 5: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Migration Readiness Assessment - Complete
**Timestamp**: [ISO 8601]

**Dimension Ratings**:
- Business: [G/Y/R]
- Process: [G/Y/R]
- People: [G/Y/R]
- Platform: [G/Y/R]
- Operations: [G/Y/R]
- Security: [G/Y/R]

**Gaps Identified**: [count]
**Critical Gaps (RED)**: [count]

**Evidence Sources**:
- [list]

---
```

### Step 6: Update State

```markdown
- [x] Migration Readiness Assessment
```

Add critical decisions to decisions log.

### Step 7: Present Completion Message

```markdown
## Migration Readiness Assessment Complete

**Readiness Summary**:

| Dimension | Rating |
|-----------|--------|
| Business | [G/Y/R] |
| Process | [G/Y/R] |
| People | [G/Y/R] |
| Platform | [G/Y/R] |
| Operations | [G/Y/R] |
| Security | [G/Y/R] |

**Overall**: [Ready / Ready with Gaps / Not Ready]

**Gaps Identified**: [count] ([critical count] critical)

**REVIEW REQUIRED:**
Please examine: `map-docs/assess/mra-report.md`

**MAP FUNDING NOTE:**
The MRA is a key deliverable for MAP Phase 1 funding. Gaps identified here inform the MOBILIZE phase remediation plan.

**WHAT'S NEXT?**

You may:
- **Request Changes** - Adjust ratings or add findings
- **Approve & Continue** - Proceed to [Application Analysis / TCO & Business Case]
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| MRA Report | `map-docs/assess/mra-report.md` |
| Questionnaire | `map-docs/sources/mra-questionnaire.md` |

---

## Rating Guidelines

### GREEN
- Capability exists and is mature
- No significant gaps
- Ready for migration

### YELLOW
- Capability exists but has gaps
- Gaps are manageable
- Remediation needed during MOBILIZE

### RED
- Critical gap exists
- Migration at risk without remediation
- Must address before proceeding
