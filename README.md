# Harness Engineering Capstone Submission

This folder contains the evidence and reflection brief for the Harness Engineering capstone project.

## Submission Contents

**REFLECTION_BRIEF.md** - Answers to all 20 rubric questions with citations to actual run data.

**evidence/** folder - Program outputs from all four systems:
- **1-claims-intake/** - Claims intake agent runs (30 tests passed, 8 claims processed)
- **2-retail-context/** - Retail context compression runs (28 tests passed, 56.4% token reduction)
- **3-ecommerce-config/** - Claude Code configuration validation (35 tests passed)
- **4-shift-monitor/** - Shift monitoring orchestration (33 tests passed)

## Verification

To check the test results:
```
grep -E "passed|skipped" evidence/*/test_output.log
```

To view the main run outputs:
```
evidence/1-claims-intake/runs/20261130_050640/summary.md
evidence/2-retail-context/runs/20261130-114639/budget.json
evidence/3-ecommerce-config/validator_output.log
evidence/4-shift-monitor/run_output.log
```
