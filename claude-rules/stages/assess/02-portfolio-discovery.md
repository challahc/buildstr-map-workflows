# Portfolio Discovery

**Purpose**: Create comprehensive inventory of all servers, applications, and workloads in scope

**Execution**: ALWAYS

**Phase**: ASSESS (AWS MAP Phase 1)

## Prerequisites

- Workspace Detection complete
- `map-docs/map-state.md` initialized
- Source environment type identified

## Step-by-Step Execution

### Step 1: Update State

Mark stage as in-progress:

```markdown
- [ ] Portfolio Discovery (IN PROGRESS)
```

### Step 2: Gather Scope Information

Ask user or detect from context:

**Questions**:
1. What systems are in scope for this migration?
2. Are there systems explicitly out of scope?
3. Who owns the inventory data?
4. How current is the inventory?

Use AskUserQuestion for simple scope questions, or create questions file for complex scenarios.

### Step 3: Collect Inventory Data

Based on source environment:

**If AWS source (AWS-to-AWS)**:
```bash
# EC2 instances
aws ec2 describe-instances --query 'Reservations[*].Instances[*].[InstanceId,InstanceType,Tags[?Key==`Name`].Value|[0],State.Name]' --output table

# RDS instances
aws rds describe-db-instances --query 'DBInstances[*].[DBInstanceIdentifier,DBInstanceClass,Engine,DBInstanceStatus]' --output table

# EBS volumes
aws ec2 describe-volumes --query 'Volumes[*].[VolumeId,Size,VolumeType,State]' --output table
```

**If on-premises**:
- Request existing CMDB export
- Run discovery tools (if available)
- Manual inventory via questionnaire

**If VMware**:
- vCenter inventory export
- RVTools output

### Step 4: Validate Against Existing KB

If existing knowledge base detected:

1. Read existing inventory files
2. Cross-reference with collected data
3. Identify discrepancies
4. Note data freshness

```markdown
**Inventory Validation**:
- KB Inventory: [path]
- Last Updated: [date]
- Discrepancies Found: [count or "None"]
```

### Step 5: Create Portfolio Inventory

Generate `map-docs/assess/portfolio-inventory.md`:

```markdown
# Portfolio Inventory

**Project**: [name]
**Collected**: [date]
**Source**: [AWS CLI / CMDB / Manual / etc.]

---

## Summary

| Category | Count | Notes |
|----------|-------|-------|
| Servers | [n] | |
| Databases | [n] | |
| Applications | [n] | |
| Storage (TB) | [n] | |

---

## Servers

| Name | Type/Size | OS | Storage | Purpose | Owner | In Scope |
|------|-----------|-----|---------|---------|-------|----------|
| [name] | [type] | [os] | [size] | [purpose] | [owner] | Yes/No |

---

## Databases

| Name | Engine | Version | Size | Connections | In Scope |
|------|--------|---------|------|-------------|----------|
| [name] | [engine] | [ver] | [size] | [count] | Yes/No |

---

## Applications

| Name | Type | Servers | Database | Criticality | In Scope |
|------|------|---------|----------|-------------|----------|
| [name] | [type] | [list] | [db] | High/Med/Low | Yes/No |

---

## Storage

| Volume/Share | Type | Size | Attached To | Purpose |
|--------------|------|------|-------------|---------|
| [name] | [type] | [size] | [server] | [purpose] |

---

## Network

| Component | Type | Configuration | Notes |
|-----------|------|---------------|-------|
| [name] | [type] | [config] | [notes] |

---

## Dependencies

| Application | Depends On | Dependency Type |
|-------------|------------|-----------------|
| [app] | [dependency] | Hard/Soft |

---

## Out of Scope

| Item | Reason |
|------|--------|
| [item] | [reason] |

---

## Evidence Sources

| Source | Location | Collected |
|--------|----------|-----------|
| AWS CLI Export | map-docs/sources/aws-inventory.md | [date] |
| Stakeholder Interview | map-docs/sources/meetings/[file] | [date] |
```

### Step 6: Identify Dependencies

Map critical dependencies:

```markdown
## Dependency Analysis

### Application Dependencies
[App A] --> [App B] --> [Database C]

### Infrastructure Dependencies
- DNS: [source]
- Load Balancer: [type]
- Shared Storage: [details]
- Active Directory: [details]

### External Dependencies
- Third-party APIs: [list]
- Partner connections: [list]
- Internet-facing services: [list]
```

### Step 7: Log in Audit

Append to `map-docs/audit.md`:

```markdown
## Portfolio Discovery - Complete
**Timestamp**: [ISO 8601]

**Inventory Summary**:
- Servers: [count]
- Databases: [count]
- Applications: [count]
- Total Storage: [size]

**In Scope**: [count] items
**Out of Scope**: [count] items (documented with rationale)

**Evidence Sources**:
- [list sources referenced]

---
```

### Step 8: Update State

```markdown
- [x] Portfolio Discovery
```

Add to decisions log if scope decisions were made.

### Step 9: Present Completion Message

```markdown
## Portfolio Discovery Complete

**Inventory Summary**:
| Category | In Scope | Out of Scope |
|----------|----------|--------------|
| Servers | [n] | [n] |
| Databases | [n] | [n] |
| Applications | [n] | [n] |

**Key Findings**:
- [Finding 1]
- [Finding 2]
- [Finding 3]

**Dependencies Identified**: [count]

**REVIEW REQUIRED:**
Please examine: `map-docs/assess/portfolio-inventory.md`

**MAP FUNDING NOTE:**
This inventory is required for MAP Phase 1 funding. Ensure completeness.

**WHAT'S NEXT?**

You may:
- **Request Changes** - Adjust scope or add missing items
- **Approve & Continue** - Proceed to Migration Readiness Assessment
```

**Wait for explicit approval** before proceeding.

---

## Artifacts Created

| Artifact | Location |
|----------|----------|
| Portfolio inventory | `map-docs/assess/portfolio-inventory.md` |
| Source evidence | `map-docs/sources/` |

---

## Quality Checklist

- [ ] All in-scope items documented
- [ ] Out-of-scope items listed with rationale
- [ ] Dependencies mapped
- [ ] Evidence sources linked
- [ ] Inventory reviewed by stakeholder (if available)
