# NetSage AI — Submission Checklist (TASK-013)

> Cross-checked against every Problem Statement deliverable and acceptance criterion.
> All items verified against the actual repo state on 2026-08-18.

## Test Suite Results

```
32 passed in 4.04s — 0 failures, 0 errors
```

| Test File | Tests | Status |
|-----------|-------|--------|
| `test_schema.py` | 1 | ✅ PASS |
| `test_dataset_coverage.py` | 3 | ✅ PASS |
| `test_rule_checker.py` | 14 | ✅ PASS |
| `test_diagnose_smoke.py` | 3 | ✅ PASS |
| `test_validate_diagnosis.py` | 7 | ✅ PASS |
| `test_pipeline_integration.py` | 1 | ✅ PASS |
| `test_review_log.py` | 1 | ✅ PASS |
| `test_dashboard_metrics.py` | 1 | ✅ PASS |
| `test_responsible_ai_log.py` | 1 | ✅ PASS |

---

## PS Deliverable Checklist

### 1. Case Dataset — `data/cases.csv`
- [x] **At least 30 cases**: 30 rows present
- [x] **Multiple fault types**: VLAN (5), Gateway/IP (5), DHCP (4), DNS (3), Routing (5), ACL (4), NAT (2), Wireless (2)
- [x] **Required columns**: `case_id, title, category, symptom, topology_note, show_outputs, expected_fault, osi_layer, concept, severity, expected_next_command, expected_fix`
- [x] **No duplicate case_id values**: Verified by `test_dataset_coverage.py`
- [x] **show_outputs contain realistic Cisco CLI**: Each case has multi-line show command output
- **Evidence**: `data/cases.csv` (24,884 bytes, 30 data rows)

### 2. Prompt Files — `prompts_ai/diagnose_prompt.md`
- [x] **Structured prompt template**: Present with grounding rules and JSON schema
- [x] **Placeholders**: `{{SYMPTOM}}`, `{{TOPOLOGY_NOTE}}`, `{{SHOW_OUTPUTS}}`, `{{RULE_FINDINGS}}`
- [x] **Few-shot examples**: 3 fully worked examples (Missing VLAN, Insufficient Evidence, ACL Block)
- [x] **Forces JSON output**: Explicit instruction to return exactly one raw JSON object
- **Evidence**: `prompts_ai/diagnose_prompt.md` (7,354 bytes)

### 3. Python Rule Checker — `scripts/rule_checker.py`
- [x] **6 deterministic checks**: `check_duplicate_ip`, `check_wrong_mask`, `check_gateway_mismatch`, `check_interface_down`, `check_missing_vlan`, `check_missing_route`
- [x] **`run_all()` returns exactly 6 Findings**: Verified by `test_rule_checker.py::test_run_all_structure`
- [x] **Runs on all 30 cases without exception**: Verified by `test_rule_checker.py::test_run_all_no_exceptions_on_valid_inputs`
- [x] **12+ unit tests (2 per rule)**: 14 tests in `test_rule_checker.py`
- [x] **Sample output saved**: `data/rule_results_sample.txt`
- **Evidence**: `scripts/rule_checker.py` (14,965 bytes), `tests/test_rule_checker.py` (4,999 bytes)

### 4. AI Diagnosis Pipeline
- [x] **Calls LLM per case**: `scripts/diagnose.py` uses Google Gemini (gemini-3.5-flash-lite)
- [x] **Saves raw + parsed output**: `data/diagnoses.json` keyed by case_id
- [x] **JSON schema validation**: `scripts/validate_diagnosis.py` with jsonschema
- [x] **Retry logic**: One retry on invalid JSON; `needs_manual_review` fallback
- [x] **Pipeline orchestrator**: `scripts/run_pipeline.py` runs all 30 cases end-to-end
- [x] **30/30 successful diagnoses**: 0 needs_manual_review, 0 pipeline crashes
- **Evidence**: `data/diagnoses.json` (57,650 bytes), `data/rule_results.json` (25,164 bytes)

### 5. Dashboard — Summary Charts & Metrics
- [x] **Issue-type distribution**: Chart generated (`dashboard/issue_distribution.png`)
- [x] **AI-human agreement rate**: Chart generated (`dashboard/agreement_rate.png`)
- [x] **JSON metrics**: `dashboard/dashboard_data.json` with computed counts
- [x] **Static HTML dashboard**: `dashboard/index.html` with 5 views (Overview, Case Explorer, Human Review, Responsible AI, Workflow)
- [x] **Interactive case explorer**: Filterable by category, severity, and review decision
- **Evidence**: `dashboard/` directory (8 files including HTML, CSS, JS, charts)

### 6. Human Review — `data/review_log.csv`
- [x] **Every case reviewed**: 30 rows matching 30 cases
- [x] **Three decision types used**: 21 Accepted, 7 Edited, 2 Rejected
- [x] **≥5 corrected cases with real reasoning**: 9 cases with substantive corrections
- [x] **Columns present**: `case_id, decision, corrected_fields, reason, reviewer`
- **Evidence**: `data/review_log.csv` (4,787 bytes)

### 7. Responsible AI Log — `docs/responsible_ai_log.md`
- [x] **≥5 documented corrections**: 9 entries documented
- [x] **Each references a real case_id**: All match `review_log.csv`
- [x] **Includes AI diagnosis, actual fault, correction, and rationale**
- **Evidence**: `docs/responsible_ai_log.md` (8,334 bytes)

---

## PS Acceptance Criteria Cross-Check

| Check | Pass Condition | Status |
|-------|---------------|--------|
| Case coverage | ≥30 cases across multiple network fault types | ✅ 30 cases, 8 categories |
| Evidence use | AI responses quote or reference actual show-command evidence | ✅ Prompt grounding rules + few-shot examples enforce this |
| Human oversight | Reviewer log shows accepted, edited, and rejected diagnoses | ✅ 21 / 7 / 2 split |
| Deterministic checks | Python checker catches basic config errors correctly | ✅ 14 unit tests pass |
| Responsible AI | Team documents ≥5 cases where AI needed correction | ✅ 9 corrections documented |

---

## Key Metrics Summary

| Metric | Value |
|--------|-------|
| Total cases | 30 |
| AI accepted (no correction) | 21 (70%) |
| Edited (fields corrected) | 7 (23%) |
| Rejected (substantially wrong) | 2 (7%) |
| Agreement rate | 70% |
| Correction rate | 30% |
| Test suite | 32/32 pass |
| Pipeline success rate | 30/30 (100%) |
