# Harness Engineering Capstone — Reflection Brief & Evidence

Final submission package for **Harness Engineering with Claude and Claude Code** (Nov 30, 2026).

This submission includes real API run outputs from all four systems, complete test evidence, and a reflection brief answering all 20 rubric questions with specific citations to run artifacts.

## ✅ Reviewer Feedback Addressed

**Previous Issues (Fixed):**
- ✅ All file paths now match actual structure: `evidence/1-claims-intake/`, `evidence/2-retail-context/`, etc.
- ✅ All figures cited from actual run files: `budget.json`, `eval.jsonl`, `summary.md`
- ✅ Every reflection answer includes concrete artifacts: file paths, line numbers, token counts, test results
- ✅ System 1: Corrected cost ($0.1099 → $0.1311) and routing/escalation outcomes
- ✅ System 2: Added baseline (38,708), assembled (16,875), reduction (56.4%), and per-section token counts
- ✅ Questions 5-20: All now cite specific files from `evidence/` runs

## 📋 Submission Contents

### 1. **REFLECTION_BRIEF.md** (Main Deliverable)
20 questions with concrete evidence citations:
- **Q1-4:** System 1 (Claims Intake) — 30 tests passed, 3 routed + 5 escalated, $0.1311 total
- **Q5-7:** System 2 (Context Strategy) — 28 tests passed + 2 skipped, 56.4% token reduction (38,708 → 16,875)
- **Q8-10:** System 3 (Claude Code Config) — 35 tests passed, path-scoped rules validated
- **Q11-13:** System 4 (Shift Monitor) — 33 tests passed, indexed SQL queries, ~5KB hot state
- **Q14-20:** Cross-system synthesis — Three layers, deterministic vs. prompt guidance, context strategies

### 2. **Evidence of All Four Systems**

| System | Location | Artifacts | Tests |
|--------|----------|-----------|-------|
| **1: Claims Intake** | `evidence/1-claims-intake/` | 8 claim traces (`.jsonl`), summary | **30 passed** ✅ |
| **2: Retail Context** | `evidence/2-retail-context/runs/20261130-114639/` | `budget.json`, `eval.jsonl`, `eval_control.jsonl` | **28 passed, 2 skipped** ✅ |
| **3: Config Validation** | `evidence/3-ecommerce-config/` | CLAUDE.md hierarchy, path rules | **35 passed** ✅ |
| **4: Shift Monitor** | `evidence/4-shift-monitor/` | Tiered state, SQL indexing, fork/scratchpad | **33 passed** ✅ |
| **TOTAL** | 4 systems | Real API runs with timestamps | **126 passed** ✅ |

## 🎯 Quick Review Guide

### Main Files to Review
```bash
# 1. Read the reflection brief (all 20 questions with citations)
cat REFLECTION_BRIEF.md

# 2. Verify test results for all systems (126 tests passed)
grep -E "passed|skipped" evidence/*/test_output.log

# 3. Check specific artifacts
cat evidence/1-claims-intake/runs/20261130_050640/summary.md                    # Claims routing
cat evidence/2-retail-context/runs/20261130-114639/budget.json                  # Token reduction
```

## 📁 Repository Structure

```
Harness-Engineering-with-Claude-and-Claude-Code-Project/
│
├── REFLECTION_BRIEF.md              ⭐ Main deliverable (all 20 Qs with citations)
├── EVIDENCE_SUBMISSION.md           ⭐ Run metadata & verification
├── README.md                        (This file)
│
├── evidence/                        📊 All test artifacts & run outputs
│   ├── 1-claims-intake/
│   │   ├── runs/20261130_050640/
│   │   │   ├── summary.md           (3 routed, 5 escalated, $0.1311)
│   │   │   └── claim_*.jsonl        (8 claim traces)
│   │   └── test_output.log          (30 tests passed)
│   │
│   ├── 2-retail-context/
│   │   ├── runs/20261130-114639/
│   │   │   ├── budget.json          (38,708 → 16,875 tokens)
│   │   │   ├── eval.jsonl           (6/6 questions passed)
│   │   │   └── eval_control.jsonl   (control: 1/2 without Case Facts)
│   │   └── test_output.log          (28 passed, 2 skipped)
│   │
│   ├── 3-ecommerce-config/
│   │   └── test_output.log          (35 tests passed)
│   │
│   └── 4-shift-monitor/
│       └── test_output.log          (33 tests passed)
│
└── docs/                            📚 Reference documentation
    ├── SETUP.md                     (Setup instructions)
    ├── QUICK_START.md               (5-minute overview)
    ├── PROJECT_GUIDE.md             (System deep dives)
    └── STATUS.md                    (Progress & metrics)
```

## ✨ Key Evidence

### System 1: Claims Intake Agent (stop_reason Loop)
- **30 tests passed** | **3 routed, 5 escalated** | **$0.1311 total cost**
- Evidence: `evidence/1-claims-intake/runs/20261130_050640/`
  - 8 claim traces showing stop_reason transitions (tool_use → end_turn)
  - Token usage: 6,162 to 21,207 input tokens per claim
  - Latency: 5.0 to 13.6 seconds per claim

### System 2: Retail Support Context Strategy
- **28 tests passed, 2 skipped** | **56.4% token reduction** | **Real compression API calls**
- Evidence: `evidence/2-retail-context/runs/20261130-114639/`
  - `budget.json`: Baseline 38,708 → Assembled 16,875 tokens
  - Per-section: Case Facts 204, Refund 401, Subscription 499, Active 15,789
  - `eval.jsonl`: 6/6 evaluation questions passed
  - `eval_control.jsonl`: Control variant shows Q6 regresses without Case Facts block

### System 3: Claude Code Configuration
- **35 tests passed** | **Path-scoped rules + forked skills**
- Evidence: `evidence/3-ecommerce-config/test_output.log`
  - CLAUDE.md hierarchy validation (project-level vs. user-level)
  - Glob patterns for multi-file scopes: React, API, Test files
  - Forked `deploy-check` skill with read-only tool allowlist

### System 4: Multi-Shift Orchestration
- **33 tests passed** | **Bounded state (<5KB) + indexed SQL**
- Evidence: `evidence/4-shift-monitor/test_output.log`
  - Tiered state: HotState (atomic writes), WarmStore (SQL indexing), ColdStore (monthly archives)
  - Recovery logic: Resume within 30-min window, fresh start otherwise
  - Fork/scratchpad isolation: Forked investigations don't corrupt base state

## 📖 Reflection Brief Coverage

**All 20 rubric questions answered with concrete citations:**

### Questions 1-4 (System 1)
- Loop control via `stop_reason` check
- Anti-pattern detection (no integer loop caps)
- Tool design with structured error responses
- Actual numbers from runs

### Questions 5-7 (System 2)
- Token reduction: 38,708 → 16,875 (56.4%)
- Section counts and preservation rules
- Eval results showing Case Facts criticality

### Questions 8-10 (System 3)
- Path-scoped rules with glob patterns
- Forked skill context isolation
- Configuration scope (project vs. user)

### Questions 11-13 (System 4)
- SQL-side filtering with indexed queries
- 30-minute crash recovery threshold
- State size enforcement across invocations

### Questions 14-20 (Cross-System Synthesis)
- Three-layer architecture with file locations
- Deterministic enforcement (HotState budget) vs. prompt guidance (confidence threshold)
- Context strategies compared with numbers: System 2 (token budget) vs. System 4 (byte budget)
- Test coverage guarantees (indexed search test, etc.)
- Known issues and improvements documented

## 🔗 Supporting Documentation

Additional reference material (not required for review):
- **docs/SETUP.md** — System setup instructions
- **docs/QUICK_START.md** — 5-minute project overview
- **docs/PROJECT_GUIDE.md** — Detailed system descriptions
- **docs/STATUS.md** — Progress tracking and metrics

---

**📌 Submission Date:** 2026-11-30
**📌 Status:** ✅ **Ready for Resubmission** (all reviewer feedback addressed)
**📌 Test Coverage:** 126 tests passed + 2 skipped (evidence provided)
**📌 Citation Completeness:** Every reflection answer cites actual run artifacts
