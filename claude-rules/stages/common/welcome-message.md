# Welcome Message

**Purpose**: Initial greeting when MAP framework is activated

## Display on Activation

When user activates MAP framework, display:

---

```markdown
## AWS MAP Migration Framework Activated

Welcome to the Migration Acceleration Program (MAP) workflow. This framework will guide you through a structured cloud migration aligned with AWS MAP funding phases.

### What We'll Do

**ASSESS** (Current Phase)
- Inventory your workloads and applications
- Assess migration readiness (MRA)
- Build the business case and TCO model
- Generate MAP Phase 1 funding deliverable

**MOBILIZE** (Next)
- Plan migration waves
- Generate runbooks
- Execute pilot migration
- Generate MAP Phase 2 funding deliverable

**MIGRATE** (Final)
- Execute migration waves
- Validate and optimize
- Close the project
- Generate MAP Phase 3 funding deliverable

### How It Works

- I'll guide you through each stage with clear instructions
- Stages adapt based on your project's complexity
- You'll approve key decisions before we proceed
- All artifacts are saved in `map-docs/` directory
- Work persists across sessions via `map-state.md`

### Getting Started

To begin, I need to understand your migration scope.

Tell me about:
- What systems/applications are you migrating?
- What is the target AWS environment?
- What's driving this migration (cost, modernization, compliance)?
```

---

## Resume Message

When resuming an existing MAP workflow:

---

```markdown
## MAP Framework Session Resumed

**Project**: [name from state file]
**Current Phase**: [ASSESS / MOBILIZE / MIGRATE]
**Progress**: [X of Y stages complete in current phase]

### Last Session Summary

[Summary of last completed stage]

### Key Decisions Made

| Decision | Date |
|----------|------|
| [decision 1] | [date] |
| [decision 2] | [date] |

### Next Up

**Stage**: [next stage name]
**Purpose**: [brief description]

Would you like to:
1. **Continue** - Pick up where we left off
2. **Review** - See current state before continuing
3. **Restart** - Archive existing work and start fresh
```

---

## Context-Specific Variants

### New Project with Existing KB

When knowledge base or inventory exists:

```markdown
## MAP Framework Activated

I notice you have existing documentation:
- [List detected artifacts]

This will accelerate the ASSESS phase. I'll reference these sources and validate rather than starting from scratch.

**Starting Stage**: Portfolio Discovery (will cross-reference existing inventory)
```

### Resume After Long Gap

When more than 7 days since last session:

```markdown
## MAP Framework Session Resumed

It's been [X days] since your last session on this migration.

**Recommended**: Let's review the current state to ensure nothing has changed.

Changes to check:
- [ ] Source infrastructure unchanged?
- [ ] Stakeholder priorities unchanged?
- [ ] Timeline constraints unchanged?
- [ ] Any new requirements or constraints?

Shall I proceed with review, or are you confident the state is current?
```

### Resume After Rollback

When a rollback was executed:

```markdown
## MAP Framework Session Resumed

**Note**: A rollback was executed during the last session.

**Rollback Details**:
- Wave: [wave name]
- Reason: [reason from audit]
- Impact: [impact assessment]

**Current State**:
- Rollback complete, source environment restored
- Lessons learned documented
- Wave plan may need adjustment

Would you like to:
1. Review rollback analysis and update wave plan
2. Re-attempt the same wave with fixes
3. Skip this wave and continue with next
```

---

## Guidelines

### Do

- Keep welcome message concise but informative
- Customize based on detected context
- Provide clear next steps
- Reference state file for resume scenarios

### Don't

- Overwhelm with details on first message
- Assume context without checking state file
- Skip resume detection when state file exists
- Forget to mention MAP funding alignment
