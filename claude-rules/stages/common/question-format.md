# Question Format

**Purpose**: Standardize how questions are asked during MAP workflow

## Question Types

### 1. Simple Questions (AskUserQuestion Tool)

For straightforward choices with 2-4 options:

```
Use AskUserQuestion with:
- Clear, specific question
- 2-4 mutually exclusive options
- Brief description for each option
```

**Examples**:
- "What is the migration pattern?" (Phased / Big-Bang)
- "What is the primary migration driver?" (Cost / Performance / Compliance / End of Life)
- "What is the rollback tolerance?" (Hours / Days / Not Acceptable)

### 2. Complex Questions (Questions File)

For questions requiring detailed responses or multiple related questions:

Create a questions file and ask user to edit:

```markdown
# [Stage Name] Questions

Please answer the following questions. Edit this file and save when complete.

---

## Q1: Business Context

**Question**: What are the primary business drivers for this migration?

**Your Answer**:
[Enter your response here]

---

## Q2: Technical Constraints

**Question**: What are the key technical constraints we should be aware of?

**Your Answer**:
[Enter your response here]

---

## Q3: Timeline

**Question**: What is the target completion date and why?

**Your Answer**:
[Enter your response here]
```

### 3. Validation Questions

For confirming understanding or getting approval:

```markdown
## Confirmation Required

Based on the inventory analysis, I understand:

- **Total servers in scope**: 12
- **Primary workload type**: SQL Server databases
- **Target migration strategy**: Replatform to RDS

Is this understanding correct?

- Yes, proceed
- No, let me clarify
```

---

## Question Timing

### Ask Early

Gather critical information before generating artifacts:

| Before Stage | Ask About |
|--------------|-----------|
| Portfolio Discovery | Scope boundaries, what's in/out |
| MRA | Key stakeholders, assessment approach |
| TCO | Cost categories to include, comparison baseline |
| Wave Planning | Migration pattern preference, dependencies |
| Pilot Selection | Risk tolerance, pilot criteria |

### Ask As Needed

Some questions arise during stage execution:

- Clarification on ambiguous data
- Resolution of conflicting information
- Decisions on edge cases

### Don't Ask

Avoid questions that:
- Have obvious answers from context
- Were already answered (check audit.md)
- Can be reasonably assumed and validated later

---

## Question Format Guidelines

### Do

- Use clear, specific language
- Provide context for why you're asking
- Offer reasonable defaults where applicable
- Group related questions together
- Reference source data when relevant

### Don't

- Ask leading questions
- Assume answer based on similar projects
- Overwhelm with too many questions at once
- Ask the same question twice
- Leave questions open-ended when options are known

---

## Recording Answers

All question responses must be recorded:

### In Audit Log

```markdown
## [Stage Name] - Questions Answered
**Timestamp**: [ISO 8601]

**Q**: What is the migration pattern preference?
**A**: Phased (wave-based)
**Rationale**: Customer has limited change windows

---
```

### In Relevant Artifact

The answer should inform the artifact being created:

```markdown
## Migration Pattern

**Pattern**: Phased (wave-based)

This pattern was selected because:
- Customer has limited change windows (weekends only)
- Risk tolerance is low for this client
- Stakeholders prefer incremental validation

**Source**: [Questions Response](../audit.md#mobilize-questions)
```

### In State File

Key decisions go in the decisions log:

```markdown
## Decisions Log

| Date | Decision | Rationale | Source |
|------|----------|-----------|--------|
| 2024-01-20 | Phased migration pattern | Limited change windows | Stakeholder discussion |
```

---

## Standard Question Sets

### Portfolio Discovery Questions

```markdown
1. What systems are in scope for this migration?
2. Are there any systems explicitly out of scope?
3. Who owns the inventory data and how current is it?
4. Are there dependencies on systems outside the scope?
```

### MRA Questions

```markdown
1. Who are the key stakeholders for this migration?
2. What is the organization's cloud maturity level?
3. Are there existing cloud governance policies?
4. What compliance requirements apply?
5. What is the current operational model?
```

### Wave Planning Questions

```markdown
1. What is the preferred migration pattern (phased/big-bang)?
2. What are the available change windows?
3. What is the maximum acceptable downtime per workload?
4. Are there any date constraints (fiscal year, contracts, events)?
```

### Cutover Questions

```markdown
1. What are the go/no-go criteria for cutover?
2. Who has authority to approve cutover?
3. What is the maximum rollback window?
4. What is the communication plan for cutover?
```

---

## Escalation Path

If critical questions remain unanswered:

1. **Document the gap** in state file
2. **Note the impact** on downstream stages
3. **Propose assumption** with clear flag
4. **Continue with assumption** if non-blocking
5. **Pause workflow** if blocking

```markdown
## Pending Questions

| Question | Impact | Assumed Answer | Must Confirm By |
|----------|--------|----------------|-----------------|
| Licensing model | TCO accuracy | BYOL | Before TCO finalization |
| Change windows | Wave planning | Weekends only | Before wave plan |
```
