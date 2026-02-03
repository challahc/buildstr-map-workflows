# Evidence Linking

**Purpose**: Ensure all MAP artifacts are traceable to source data

## Why Evidence Matters

MAP framework generates artifacts that support funding applications. AWS and auditors need to verify that:
- Inventory data is accurate and complete
- Assessments are based on real observations
- Decisions have documented rationale
- Costs are justified with supporting data

## Evidence Types

### 1. Source Documents

Original data from the customer environment:

| Type | Examples |
|------|----------|
| **Inventory** | AWS CLI exports, spreadsheets, CMDB exports |
| **Assessment** | Interview notes, meeting recordings, questionnaire responses |
| **Technical** | Architecture diagrams, network topology, configuration files |
| **Financial** | Invoices, contracts, licensing agreements |
| **Business** | Executive presentations, business cases, stakeholder interviews |

### 2. Generated Artifacts

Documents created by the MAP framework:

| Type | Examples |
|------|----------|
| **Analysis** | MRA report, risk register, application disposition |
| **Planning** | Wave plan, runbooks, cutover plan |
| **Execution** | Migration logs, validation reports |
| **Summary** | Phase summaries, closure report |

---

## Linking Syntax

### In-Document Links

Use consistent linking format:

```markdown
## Finding: Database storage optimization needed

Current EBS volumes total 2.1 TB across 5 instances.
**Source**: [AWS Inventory](../sources/aws-inventory-2024-01-15.md#ebs-volumes)

Estimated savings: $450/month by moving to RDS.
**Source**: [TCO Calculator](../assess/tco-model.md#storage-costs)
```

### Tabular Evidence

For inventories and assessments:

```markdown
| Server | Type | Size | Source |
|--------|------|------|--------|
| app-server-01 | t2.large | 60 GB | [AWS Inventory](../sources/aws-inventory.md#L42) |
| db-server-01 | m5a.xlarge | 977 GB | [AWS Inventory](../sources/aws-inventory.md#L43) |
```

### Decision Evidence

For key decisions:

```markdown
## Decision: Phased migration pattern

**Decision**: Use phased (wave-based) migration pattern
**Date**: 2024-01-20
**Made By**: Project team

**Rationale**:
- Customer has limited change windows (weekends only)
- Tightly coupled legacy systems require careful sequencing
- Risk tolerance is low for this client

**Evidence**:
- [Stakeholder Meeting Notes](../sources/meetings/2024-01-18-kickoff.md)
- [Risk Assessment](../assess/risk-register.md#RK-003)
- [Customer Questionnaire](../sources/questionnaire-responses.md#Q7)
```

---

## Source Organization

### Recommended Structure

```
map-docs/
+-- sources/                    # Raw source data
|   +-- aws-inventory.md        # AWS CLI exports
|   +-- customer-questionnaire.md
|   +-- meetings/
|   |   +-- 2024-01-18-kickoff.md
|   |   +-- 2024-01-25-technical-review.md
|   +-- attachments/
|       +-- network-diagram.png
|       +-- licensing-contract.pdf
```

### External Knowledge Base

If using a separate knowledge base:

```markdown
**Source**: [Project KB - Production Inventory](~/Code/{project}-knowledge-base/docs/inventory/production-inventory.md#pilot-clients)
```

Use absolute paths or relative paths from project root.

---

## Evidence Quality Guidelines

### Do

- Link to specific sections (use anchors: `#section-name`)
- Include date evidence was collected
- Note who provided the information
- Quote relevant excerpts for critical decisions

### Don't

- Link to entire documents without section references
- Assume evidence is still current (check dates)
- Cite hearsay without primary source
- Omit evidence for cost estimates (auditors will ask)

---

## MAP Funding Evidence Requirements

### ASSESS Phase (Phase 1)

Required evidence for funding:
- [ ] Complete server/application inventory with sources
- [ ] MRA findings linked to assessment data
- [ ] TCO model with cost breakdowns and sources
- [ ] Business case with executive sponsor sign-off

### MOBILIZE Phase (Phase 2)

Required evidence for funding:
- [ ] Gap remediation plan linked to MRA findings
- [ ] Wave plan with dependency analysis
- [ ] Pilot results with before/after metrics
- [ ] Cutover criteria with stakeholder approval

### MIGRATE Phase (Phase 3)

Required evidence for funding:
- [ ] Wave execution logs with timestamps
- [ ] Validation reports with pass/fail criteria
- [ ] Post-migration metrics vs. baseline
- [ ] Cost optimization evidence (if claimed)

---

## Audit Trail Integration

The `audit.md` file links evidence to workflow events:

```markdown
## MRA Stage Complete
**Timestamp**: 2024-01-20T14:30:00Z
**Stage**: Migration Readiness Assessment

**Artifacts Created**:
- `map-docs/assess/mra-report.md`

**Evidence Referenced**:
- AWS Inventory: `sources/aws-inventory.md`
- Questionnaire: `sources/customer-questionnaire.md`
- Kickoff Notes: `sources/meetings/2024-01-18-kickoff.md`

**Key Findings**:
- Business: GREEN - Strong executive sponsorship
- Platform: YELLOW - Networking gaps identified
- Security: RED - No IAM strategy documented

---
```

---

## Handling Missing Evidence

When evidence is incomplete:

1. **Document the gap**:
   ```markdown
   **Note**: Licensing details unavailable. Assumption: Standard SQL Server Enterprise licenses.
   **Action Required**: Confirm with customer IT before TCO finalization.
   ```

2. **Track in state file**:
   ```markdown
   ## Pending Evidence
   - [ ] SQL Server licensing confirmation (needed for TCO)
   - [ ] Network topology diagram (needed for Landing Zone)
   ```

3. **Flag in audit log**:
   ```markdown
   **Evidence Gap**: SQL Server licensing unconfirmed
   **Impact**: TCO estimate may be +/- 15%
   **Resolution**: Customer IT to provide by 2024-01-25
   ```

---

## Evidence Refresh

Source data can become stale. Track freshness:

| Evidence | Collected | Expires | Refresh Action |
|----------|-----------|---------|----------------|
| AWS Inventory | 2024-01-15 | 2024-02-15 | Re-run inventory script |
| Cost Data | 2024-01-10 | 2024-02-01 | Update from AWS pricing |
| Stakeholder Approval | 2024-01-18 | N/A | Re-confirm if scope changes |

Refresh evidence before each phase summary to ensure accuracy.
