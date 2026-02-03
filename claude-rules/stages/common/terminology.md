# MAP Framework Terminology Glossary

## Core Terminology

### Phase vs Stage

**Phase**: One of the three high-level MAP lifecycle phases
- **ASSESS PHASE** - Business case and readiness (MAP Phase 1)
- **MOBILIZE PHASE** - Proof of concept and preparation (MAP Phase 2)
- **MIGRATE PHASE** - Execution and optimization (MAP Phase 3)

**Stage**: An individual workflow activity within a phase
- Examples: Portfolio Discovery stage, Wave Planning stage, Cutover Execution stage
- Each stage has specific prerequisites, steps, and outputs
- Stages can be ALWAYS-EXECUTE or CONDITIONAL

**Usage Examples**:
- "The MOBILIZE phase contains 7 stages"
- "The Wave Planning stage always executes"
- "We're in the ASSESS phase, executing the MRA stage"

---

## Three-Phase Lifecycle

### ASSESS PHASE (AWS MAP Phase 1)

**Purpose**: Build business case for migration, identify gaps, estimate costs
**MAP Funding**: 75-100% funded by AWS
**Location**: `map-docs/assess/`

**Stages**:
- Workspace Detection (ALWAYS)
- Portfolio Discovery (ALWAYS)
- Migration Readiness Assessment (ALWAYS)
- Application Analysis (CONDITIONAL)
- TCO & Business Case (ALWAYS)
- Risk Assessment (CONDITIONAL)
- WAFR Generation (CONDITIONAL)
- Assess Phase Summary (ALWAYS)

**Outputs**: Inventory, MRA report, TCO model, business case, assess analysis report

### MOBILIZE PHASE (AWS MAP Phase 2)

**Purpose**: Build operational foundation, prove approach with pilot
**MAP Funding**: 20% of projected ARR (up to $400k cash)
**Location**: `map-docs/mobilize/`

**Stages**:
- Gap Remediation Plan (ALWAYS)
- Wave Planning (ALWAYS)
- Landing Zone Design (CONDITIONAL)
- Runbook Generation (ALWAYS)
- Pilot Migration (ALWAYS)
- Cutover Planning (ALWAYS)
- Mobilize Phase Summary (ALWAYS)

**Outputs**: Gap plan, wave plan, runbooks, pilot results, cutover plan

### MIGRATE PHASE (AWS MAP Phase 3)

**Purpose**: Execute migration waves, validate, optimize
**MAP Funding**: 15-25% of ARR as credits
**Location**: `map-docs/migrate/`

**Stages**:
- Wave Execution (LOOP)
- Validation Checkpoint (LOOP)
- Cutover Execution (CONDITIONAL)
- Post-Migration Validation (ALWAYS)
- Optimization (CONDITIONAL)
- Project Closure (ALWAYS)

**Outputs**: Wave execution logs, validation reports, optimization report, closure report

---

## AWS MAP Program Terms

### MAP (Migration Acceleration Program)

AWS program providing funding, expertise, and tools for enterprise migrations. Includes three phases with different funding mechanisms.

### MRA (Migration Readiness Assessment)

Structured assessment across six AWS Cloud Adoption Framework (CAF) dimensions:

| Dimension | Focus Areas |
|-----------|-------------|
| **Business** | Business outcomes, stakeholder alignment, KPIs |
| **Process** | Change management, governance, agile adoption |
| **People** | Skills assessment, training needs, org structure |
| **Platform** | Architecture, networking, compute, storage |
| **Operations** | Monitoring, incident response, runbooks |
| **Security** | Identity, compliance, data protection |

### 7 Rs of Migration

Migration strategies for each application:

| Strategy | Description | Use When |
|----------|-------------|----------|
| **Retire** | Decommission | No longer needed |
| **Retain** | Keep on-premises | Not ready to migrate |
| **Rehost** | Lift and shift | Quick migration, minimal changes |
| **Relocate** | VMware Cloud on AWS | VMware workloads |
| **Repurchase** | Move to SaaS | Replace with SaaS offering |
| **Replatform** | Lift, tinker, shift | Minor optimizations |
| **Refactor** | Re-architect | Full cloud-native transformation |

### TCO (Total Cost of Ownership)

Complete cost analysis comparing current state vs. target state, including:
- Infrastructure costs (compute, storage, network)
- Licensing costs (BYOL vs. License Included)
- Operational costs (staffing, training, tooling)
- Migration costs (one-time project costs)

### ARR (Annual Recurring Revenue)

AWS's metric for ongoing infrastructure spend. MAP funding often calculated as percentage of projected ARR.

---

## Migration Terms

### Wave

A logical grouping of workloads that migrate together. Waves are planned based on:
- Dependencies (what needs to migrate first)
- Risk (start with lower risk)
- Business priority (critical vs. optional)
- Complexity (simple first to build confidence)

### Pilot

First wave migration used to validate the approach. Typically:
- Lower risk workloads
- Representative of broader portfolio
- Used to refine runbooks and processes

### Cutover

The moment when production traffic shifts from source to target. Can be:
- **Big-bang**: All at once
- **Phased**: Incremental per wave
- **Blue-green**: Parallel environments with traffic switch

### Rollback

Plan to revert to source state if cutover fails. Requires:
- Clear criteria (when to rollback)
- Documented steps
- Data sync strategy

### Landing Zone

Pre-configured AWS environment with:
- Account structure
- Network topology
- Security baselines
- Logging and monitoring
- Guardrails and policies

---

## Artifact Types

### Plans

Documents with checkboxes that guide execution.
- Location: `map-docs/{phase}/`
- Examples: wave-plan.md, cutover-plan.md, gap-remediation-plan.md

### Reports

Assessment findings in structured format.
- Traffic light (Red/Yellow/Green) for MRA
- Tabular format for inventories
- Examples: mra-report.md, risk-register.md

### Runbooks

Step-by-step procedures for migration execution.
- Location: `map-docs/mobilize/runbooks/`
- One per wave or migration activity

### State Files

Files tracking workflow progress.
- `map-state.md`: Overall workflow state
- `audit.md`: Complete audit trail

### Funding Deliverables

Artifacts specifically required for MAP funding applications:
- `assess-analysis-report.md` (Phase 1)
- `mobilize-summary.md` (Phase 2)
- `project-closure-report.md` (Phase 3)

---

## Common Abbreviations

- **MAP**: Migration Acceleration Program
- **MRA**: Migration Readiness Assessment
- **CAF**: Cloud Adoption Framework
- **TCO**: Total Cost of Ownership
- **ARR**: Annual Recurring Revenue
- **BYOL**: Bring Your Own License
- **LI**: License Included
- **RDS**: Relational Database Service
- **EC2**: Elastic Compute Cloud
- **EBS**: Elastic Block Store
- **ALB**: Application Load Balancer
- **VPC**: Virtual Private Cloud
- **IAM**: Identity and Access Management
- **WAFR**: Well-Architected Framework Review
