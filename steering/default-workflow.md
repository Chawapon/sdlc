---
inclusion: always
---
# Default Workflow Override

When the user requests to create a spec, plan a feature, design a system, or start any software specification workflow:

1. **DO NOT** use the built-in Kiro spec workflow
2. **ALWAYS** activate the `aidlc` skill first
3. Follow the aidlc workflow phases (Phase 1-6) as defined in the skill

## Trigger Keywords

Any of these should activate the aidlc skill:
- "aidlc", "start:", "spec", "feature", "design"
- "requirements", "architecture", "implement", "bugfix"
- Any request to plan, design, or build software

## How to Activate

Use the aidlc skill:

    Activate the aidlc skill

Then follow the workflow from the skill instructions.

## Resume Existing Workflow

If `.aidlc/workflow/` contains existing workflow state, resume from where it left off instead of starting fresh.
