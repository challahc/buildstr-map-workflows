# CLAUDE.md Template for MAP Framework Integration

**Instructions**: Add this section to your project's CLAUDE.md to enable the MAP framework.

---

## AWS MAP Framework

When I say "Using MAP framework", follow the AWS Migration Acceleration Program methodology from:
`~/Code/buildstr-map-workflows/claude-rules/`

### Workflow

1. Read `core-workflow.md` for the main workflow definition
2. Load common utilities from `stages/common/`
3. Follow the three-phase MAP workflow:
   - **ASSESS**: Build business case, MRA, TCO
   - **MOBILIZE**: Plan waves, runbooks, pilot
   - **MIGRATE**: Execute waves, validate, close
4. Generate artifacts in `map-docs/`

### Key Commands

- `Using MAP framework, [describe migration]` - Start new migration
- `Resume MAP` - Continue from saved state
- `/map` - Skill invocation (if configured)

### Artifact Location

All MAP documentation goes in `map-docs/`:
```
map-docs/
+-- assess/
+-- mobilize/
+-- migrate/
+-- map-state.md
+-- audit.md
```

### Important Notes

- Wait for approval at each stage gate
- Link artifacts to evidence sources
- Track progress in `map-state.md`
- Produce MAP funding deliverables at phase end
