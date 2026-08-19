# ⚡ NetSage AI

**AI-Assisted Network Troubleshooting for Cisco Packet Tracer Labs**

NetSage AI reads symptoms and show-command output from broken Cisco lab networks, suggests likely root causes and next diagnostic steps, and **always requires a human to review** before accepting the fix.

---

## 🎯 What It Does

Junior network engineers often struggle to connect a symptom to the real root cause. When a PC gets an IP address but cannot reach a server, is the problem VLAN, routing, DHCP, DNS, ACL, or NAT?

NetSage AI bridges that gap with a **three-stage pipeline**:

1. **Deterministic Rule Checking** — Six regex-based Python checks catch common config mistakes (duplicate IPs, wrong masks, gateway mismatch, interface down, missing VLAN, missing route)
2. **AI Diagnosis** — Google Gemini (gemini-3.5-flash-lite) receives the symptom, topology note, show-command evidence, and rule findings in a structured prompt, then returns a JSON diagnosis with root cause, confidence, OSI layer, evidence, next command, and fix steps
3. **Human Review** — Every AI diagnosis is reviewed and marked Accepted, Edited, or Rejected. Corrections are logged for responsible AI documentation

## 📊 Key Results

| Metric | Value |
|--------|-------|
| Total cases | 30 |
| Fault categories | 8 (VLAN, Gateway/IP, DHCP, DNS, Routing, ACL, NAT, Wireless) |
| AI accepted without correction | 21 (70%) |
| Edited (fields corrected) | 7 (23%) |
| Rejected (substantially wrong) | 2 (7%) |
| Pipeline success rate | 30/30 (100%) |
| Test suite | 32/32 pass |

---

## 📁 Project Structure

```
NetSage-AI-master/
├── data/
│   ├── cases.csv                # 30 troubleshooting cases with evidence
│   ├── SCHEMA.md                # Column definitions and format spec
│   ├── diagnoses.json           # AI diagnosis outputs (all 30 cases)
│   ├── rule_results.json        # Deterministic rule checker outputs
│   ├── rule_results_sample.txt  # Sample rule checker console output
│   └── review_log.csv           # Human review decisions (Accept/Edit/Reject)
│
├── scripts/
│   ├── rule_checker.py          # 6 deterministic checks (regex-based)
│   ├── diagnose.py              # AI diagnosis pipeline (Gemini API)
│   ├── validate_diagnosis.py    # JSON schema validation + retry logic
│   ├── run_pipeline.py          # Full 30-case orchestrator
│   └── build_dashboard.py       # Generates metrics JSON + PNG charts
│
├── prompts_ai/
│   └── diagnose_prompt.md       # Structured prompt with 3 few-shot examples
│
├── dashboard/
│   ├── index.html               # Interactive static dashboard (no server needed)
│   ├── styles.css               # Dark-theme glassmorphism UI
│   ├── app.js                   # Dashboard rendering logic
│   ├── data.js                  # Pre-baked data bundle for the UI
│   ├── build_data_bridge.py     # Generates data.js from project data files
│   ├── dashboard_data.json      # Computed metrics (JSON)
│   ├── issue_distribution.png   # Issue-type bar chart
│   └── agreement_rate.png       # AI-human agreement pie chart
│
├── docs/
│   ├── responsible_ai_log.md    # 9 documented AI corrections with reasoning
│   ├── SUBMISSION_CHECKLIST.md  # PS acceptance criteria cross-check
│   └── NETSAGE_AI_PRD_FINAL.md  # Product requirements document
│
├── tests/                       # 9 test files, 32 tests total
│   ├── test_schema.py
│   ├── test_dataset_coverage.py
│   ├── test_rule_checker.py
│   ├── test_diagnose_smoke.py
│   ├── test_validate_diagnosis.py
│   ├── test_pipeline_integration.py
│   ├── test_review_log.py
│   ├── test_dashboard_metrics.py
│   └── test_responsible_ai_log.py
│
├── requirements.txt             # Python dependencies
├── PROJECT_STATE.md             # Task completion tracker
├── TASK_BOARD.md                # Detailed task specifications
└── README.md                    # This file
```

---

## 🚀 Quick Start

### Prerequisites

- Python 3.10+
- A [Google Gemini API key](https://ai.google.dev/) (only needed to re-run the AI pipeline)

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. View the Dashboard (No API Key Needed)

The dashboard works with pre-generated data. Just open:

```bash
# Generate the data bundle for the dashboard
python dashboard/build_data_bridge.py

# Then open dashboard/index.html in any browser
# On Windows:
start dashboard/index.html
```

The dashboard has 5 views:
- **Overview** — Metric cards, issue-type distribution, severity breakdown, agreement rate charts
- **Case Explorer** — Browse all 30 cases with filtering, view evidence, rules, AI diagnosis, and review
- **Human Review** — Full table of all review decisions with click-through to cases
- **Responsible AI** — Documented corrections where human reviewers overrode AI
- **Workflow** — Visual pipeline walkthrough with technical implementation map

### 3. Run the Full Pipeline (Requires Gemini API Key)

```bash
# Set your API key
# Windows:
set GEMINI_API_KEY=your_key_here
# Linux/Mac:
export GEMINI_API_KEY=your_key_here

# Run the complete pipeline (rule checking + AI diagnosis for all 30 cases)
python scripts/run_pipeline.py

# Regenerate dashboard metrics and charts
python scripts/build_dashboard.py

# Regenerate dashboard data bundle
python dashboard/build_data_bridge.py
```

### 4. Run a Single Case

```bash
python scripts/diagnose.py --case C-001
```

### 5. Run Tests

```bash
pytest tests/ -v
```

Expected output: `32 passed`

---

## 🔧 How the Pipeline Works

```
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  cases.csv       │────▶│  rule_checker.py  │────▶│  diagnose.py     │
│  (30 cases with  │     │  (6 regex checks) │     │  (Gemini API +   │
│  show outputs)   │     │                   │     │   prompt template)│
└──────────────────┘     └──────────────────┘     └────────┬─────────┘
                                                           │
                                                           ▼
                         ┌──────────────────┐     ┌──────────────────┐
                         │  Human Review    │◀────│  validate_       │
                         │  (Accept/Edit/   │     │  diagnosis.py    │
                         │   Reject + reason)│     │  (JSON schema)   │
                         └────────┬─────────┘     └──────────────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │  Dashboard +     │
                         │  Responsible AI  │
                         │  Log             │
                         └──────────────────┘
```

### Deterministic Rule Checks

| Rule | What It Detects |
|------|----------------|
| `check_duplicate_ip` | Same IP on multiple interfaces or `%IP-4-DUPADDR` syslog |
| `check_wrong_mask` | Mismatched subnet masks between PCs in ipconfig output |
| `check_gateway_mismatch` | Host default gateway doesn't match any router interface IP |
| `check_interface_down` | Interfaces with status/protocol not up/up |
| `check_missing_vlan` | Port assigned to a VLAN that doesn't exist on the switch |
| `check_missing_route` | No default route + unreachable destination, or wrong next-hop |

### AI Diagnosis Output Schema

```json
{
  "root_cause": "Concise fault diagnosis grounded in evidence",
  "confidence": 0.85,
  "osi_layer": "Layer 3 - Network",
  "evidence": ["Quote from show command output..."],
  "next_command": "show ip route",
  "fix_steps": ["Step 1...", "Step 2..."]
}
```

---

## 🛡️ Responsible AI

NetSage AI follows a strict **human-in-the-loop** approach:

- **No blind trust**: Every AI diagnosis is reviewed by a human before being acted upon
- **Documented corrections**: 9 cases where AI was wrong are fully documented with reasoning in `docs/responsible_ai_log.md`
- **Grounding rules**: The prompt explicitly forbids the AI from inventing evidence not present in the supplied show-command output
- **Transparent metrics**: Agreement rate (70%) and correction rate (30%) are computed and displayed on the dashboard

---

## 🧪 Testing

The project includes 32 automated tests across 9 test files:

| Test Area | File | Tests |
|-----------|------|-------|
| CSV schema validation | `test_schema.py` | 1 |
| Dataset coverage (30 cases, 8 categories) | `test_dataset_coverage.py` | 3 |
| Rule checker (2 per rule + structure) | `test_rule_checker.py` | 14 |
| AI diagnosis pipeline (mocked) | `test_diagnose_smoke.py` | 3 |
| JSON validation + edge cases | `test_validate_diagnosis.py` | 7 |
| Pipeline integration (mocked, 5 cases) | `test_pipeline_integration.py` | 1 |
| Review log structure | `test_review_log.py` | 1 |
| Dashboard metrics consistency | `test_dashboard_metrics.py` | 1 |
| Responsible AI log completeness | `test_responsible_ai_log.py` | 1 |

---

## 🏗️ Technology Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3.10+ |
| AI Model | Google Gemini (gemini-3.5-flash-lite) |
| Data | pandas, CSV, JSON |
| Validation | jsonschema |
| Charts | matplotlib (PNG), inline SVG (dashboard) |
| Dashboard | Static HTML/CSS/JS (no build step, no server) |
| Testing | pytest |
| UI Design | Dark theme, glassmorphism, Inter + JetBrains Mono fonts |
