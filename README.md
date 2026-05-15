# 🤖 AI Copy Testing Engine

A **replayable multi-stage AI pipeline** that ingests a product brief, co-designs a scoring rubric, generates distinct marketing copy variants, scores them by persona, audits for financial marketing compliance, simulates user response signals, and produces a handoff-ready recommendation deck.

Built with **Python** + **Groq LLM API** (llama-3.3-70b-versatile). Runs on **Google Colab**, **Kaggle**, or any local machine.

---

## 📋 Table of Contents

- [What This Pipeline Does](#-what-this-pipeline-does)
- [Pipeline Architecture](#-pipeline-architecture)
- [Output Artifacts](#-output-artifacts)
- [Requirements](#-requirements)
- [Setup Guide](#-setup-guide)
  - [Option A — Google Colab](#option-a--google-colab-recommended)
  - [Option B — Kaggle Notebook](#option-b--kaggle-notebook)
  - [Option C — Local Machine](#option-c--local-machine)
- [Running the Pipeline](#-running-the-pipeline)
- [Cell Reference](#-cell-reference)
- [Validation](#-validation)
- [Compliance Rules](#-compliance-rules)
- [Troubleshooting](#-troubleshooting)
- [Project Structure](#-project-structure)

---

## 🎯 What This Pipeline Does

| Stage | Description | LLM Call |
|-------|-------------|----------|
| 1 | **Rubric Design** — Designs a 5-dimension scoring rubric grounded in the product brief | ✅ Call #1 |
| 2 | **Operator Approval** — Interactive checkpoint: approve / edit / regenerate rubric | ⌨️ Interactive |
| 3 | **Variant Generation** — Generates 6 headlines + 6 CTAs + 12 subheadlines (one per angle) | ✅ Call #2 |
| 4 | **Persona Scoring** — Scores every variant for both audience personas | ✅ Call #3 |
| 5 | **Compliance Audit** — Flags blocker / warning / clear on every variant | ✅ Call #4 |
| 6 | **Blocker Exclusion** — Removes all blocker variants in pure Python (no LLM) | 🐍 Python |
| 7 | **Recommendation Deck** — Selects winners per persona, writes `recommendation.md` | ✅ Call #5 |
| 8 | **Simulated CTR** — 5 user archetypes rate every headline 1–5 | ✅ Call #6 |
| 9 | **Variant Improvement** — Improves lowest-scoring eligible headline, re-scores + re-audits | ✅ Call #7 |
| 10 | **Localisation Flags** — Evaluates top 3 headlines for Arabic + Bahasa Malaysia | ✅ Call #8 |
| 11 | **A/B Test Briefs** — Full A/B test brief for top 2 persona recommendations | ✅ Call #9 |
| 12 | **Validation** — Checks all artifacts meet every spec requirement | 🐍 Python |

---

## 🏗️ Pipeline Architecture

```
product_brief.json (input, read from disk)
        │
        ▼
┌───────────────────┐
│  STAGE 1          │  LLM Call #1
│  Rubric Design    │──────────────► rubric_draft.json
└────────┬──────────┘
         │
         ▼ (interactive terminal prompt)
┌───────────────────┐
│  STAGE 2          │  Operator types A / E / R
│  Rubric Approval  │──────────────► approved_rubric.json
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  STAGE 3          │  LLM Call #2
│  Variant Gen      │──────────────► copy_variants.json
└────────┬──────────┘         (6 headlines + 6 CTAs + 12 subheadlines)
         │
         ▼
┌───────────────────┐
│  STAGE 4          │  LLM Call #3
│  Persona Scoring  │──────────────► variant_scores.json
└────────┬──────────┘         (scores for PRIMARY + SECONDARY persona)
         │
         ▼
┌───────────────────┐
│  STAGE 5          │  LLM Call #4
│  Compliance Audit │──────────────► compliance_audit.json
└────────┬──────────┘         (blocker / warning / clear per variant)
         │
         ▼ (pure Python — no LLM)
┌───────────────────┐
│  STAGE 6          │
│  Blocker Exclusion│──────────────► copy_variants.json (updated with status)
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  STAGE 7          │  LLM Call #5
│  Recommendation   │──────────────► recommendation.md
└────────┬──────────┘
         │
    ┌────┴────────────────┐
    ▼                     ▼
┌──────────┐       ┌──────────────┐
│ STAGE 8  │       │   STAGE 9    │
│ CTR Sim  │       │  Improvement │
│ Call #6  │       │   Call #7    │
└──────────┘       └──────────────┘
simulated_ctr.json  variant_improvement.json
    │
    ▼
┌──────────────┐    ┌──────────────┐
│  STAGE 10    │    │  STAGE 11    │
│ Localisation │    │  A/B Briefs  │
│   Call #8    │    │   Call #9    │
└──────────────┘    └──────────────┘
localisation_flags.json  ab_test_brief.md
         │
         ▼
┌───────────────────┐
│  VALIDATION       │──────────────► console report
└───────────────────┘
         +
    llm_calls.jsonl  (logged after every LLM call)
```

---

## 📁 Output Artifacts

| File | Description | Required |
|------|-------------|----------|
| `product_brief.json` | Input product spec (read from disk) | ✅ Required |
| `rubric_draft.json` | LLM-generated draft scoring rubric | ✅ Required |
| `approved_rubric.json` | Operator-approved rubric (used for all scoring) | ✅ Required |
| `copy_variants.json` | All 24 variants with angle labels + compliance status | ✅ Required |
| `variant_scores.json` | Persona-conditional scores per variant | ✅ Required |
| `compliance_audit.json` | Full compliance audit — blocker / warning / clear | ✅ Required |
| `recommendation.md` | Handoff-ready copy deck for both personas | ✅ Required |
| `llm_calls.jsonl` | Log of every LLM call with hash, timestamp, artifacts | ✅ Required |
| `simulated_ctr.json` | Simulated CTR ranking by 5 user archetypes | ⭐ Should attempt |
| `variant_improvement.json` | Improved version of lowest-scoring headline | ⭐ Should attempt |
| `localisation_flags.json` | Arabic + Bahasa Malaysia localisation review | 🎯 Stretch |
| `ab_test_brief.md` | A/B test briefs for top 2 persona recommendations | 🎯 Stretch |

---

## 📦 Requirements

### API Key

You need a **free Groq API key**:

1. Go to [console.groq.com](https://console.groq.com)
2. Sign up / log in
3. Click **API Keys** → **Create API Key**
4. Copy and save it — you'll need it during setup

### Python Packages

```
groq>=0.9.0
```

> That's the only external package. Everything else (`json`, `hashlib`, `datetime`, `re`, `copy`, `pathlib`) is Python standard library.

### Python Version

```
Python 3.8 or higher
```

### Model Used

```
llama-3.3-70b-versatile   (via Groq — free tier supported)
```

---

## 🚀 Setup Guide

### Option A — Google Colab (Recommended)

**Step 1 — Open a new Colab notebook**

Go to [colab.research.google.com](https://colab.research.google.com) and create a new notebook.

**Step 2 — Add your Groq API key as a Colab Secret**

1. Click the 🔑 **key icon** in the left sidebar
2. Click **"+ Add new secret"**
3. Name: `GROQ_API_KEY`
4. Value: your Groq API key
5. Toggle **"Notebook access"** to ON

**Step 3 — Clone this repository**

```python
!git clone https://github.com/YOUR_USERNAME/ai-copy-testing-engine.git
%cd ai-copy-testing-engine
```

Or manually copy each cell from this repo into your notebook.

**Step 4 — Run cells in order** (Cell 1 → Cell 18)

All output files are saved to `/content/`.

---

### Option B — Kaggle Notebook

**Step 1 — Create a new Kaggle notebook**

Go to [kaggle.com/code](https://kaggle.com/code) → **New Notebook**

**Step 2 — Enable Internet access**

In the right sidebar:
```
Settings → Internet → Toggle ON
```

**Step 3 — Add your Groq API key as a Kaggle Secret**

1. Click **Add-ons** (top menu) → **Secrets**
2. Click **"Add a new secret"**
3. Name: `GROQ_API_KEY`
4. Value: your Groq API key
5. Toggle it **ON** for this notebook

**Step 4 — Change the API key import line**

In **Cell 2**, replace:
```python
from google.colab import userdata
GROQ_API_KEY = userdata.get("GROQ_API_KEY")
```
with:
```python
from kaggle_secrets import UserSecretsClient
GROQ_API_KEY = UserSecretsClient().get_secret("GROQ_API_KEY")
```

**Step 5 — Change the base path**

In **Cell 4**, change:
```python
BASE = Path("/content")
```
to:
```python
BASE = Path("/kaggle/working")
```

And update all `/content/` paths to `/kaggle/working/`.

**Step 6 — Run cells in order** (Cell 1 → Cell 18)

---

### Option C — Local Machine

**Step 1 — Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/ai-copy-testing-engine.git
cd ai-copy-testing-engine
```

**Step 2 — Create a virtual environment**

```bash
# Create venv
python -m venv venv

# Activate (Mac / Linux)
source venv/bin/activate

# Activate (Windows)
venv\Scripts\activate
```

**Step 3 — Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 4 — Set your API key as an environment variable**

```bash
# Mac / Linux
export GROQ_API_KEY="your_groq_api_key_here"

# Windows (Command Prompt)
set GROQ_API_KEY=your_groq_api_key_here

# Windows (PowerShell)
$env:GROQ_API_KEY="your_groq_api_key_here"
```

**Step 5 — Modify Cell 2 to read from environment variable**

Replace:
```python
from google.colab import userdata
GROQ_API_KEY = userdata.get("GROQ_API_KEY")
```
with:
```python
import os
GROQ_API_KEY = os.environ.get("GROQ_API_KEY")
assert GROQ_API_KEY, "❌ Set GROQ_API_KEY environment variable first!"
```

**Step 6 — Run using Jupyter**

```bash
pip install jupyter
jupyter notebook
```

Open the `.ipynb` file and run cells in order.

Or convert cells to a Python script and run:

```bash
python pipeline.py
```

---

## ▶️ Running the Pipeline

### Cell Execution Order

Run **every cell from top to bottom** in this exact order:

```
Cell 1  → Install groq
Cell 2  → Connect to Groq API + test connection
Cell 3  → Create product_brief.json
Cell 4  → Shared utilities (functions, constants, paths)
Cell 5  → Load product brief from disk
Cell 6  → LLM Call #1: Rubric design
Cell 7  → ⌨️  INTERACTIVE: You approve / edit / reject rubric
Cell 8  → LLM Call #2: Generate 24 copy variants
Cell 9  → LLM Call #3: Score variants by persona
Cell 10 → LLM Call #4: Compliance audit
Cell 11 → Python: Exclude blockers + select winners
Cell 12 → LLM Call #5: Generate recommendation.md
Cell 13 → LLM Call #6: Simulated CTR ranking
Cell 14 → LLM Call #7: Improve weakest variant
Cell 15 → LLM Call #8: Localisation flags
Cell 16 → LLM Call #9: A/B test briefs
Cell 17 → Validation report
Cell 18 → List all output files
```

> ⚠️ **Do not skip cells or run out of order.** The pipeline enforces stage ordering — running a later cell before an earlier one will raise an `AssertionError`.

### Cell 7 — Interactive Rubric Approval

When Cell 7 runs, you will see a prompt like:

```
================================================================
🔍 OPERATOR RUBRIC REVIEW
================================================================
  [1] D1 — Automation Anxiety Reduction  (weight: 0.2)
       10/10: Copy completely removes fear of losing control...

  [2] D2 — No-Code Accessibility  (weight: 0.2)
       10/10: Copy clearly signals zero technical knowledge required...
...
----------------------------------------------------------------
  A — Approve as shown
  E — Edit a dimension
  R — Reject and regenerate
----------------------------------------------------------------
Your choice [A/E/R]:
```

**Type your choice and press Enter:**

| Input | Action |
|-------|--------|
| `A` | Approve rubric unchanged and continue |
| `E` | Edit one dimension (name / description / weight) |
| `R` | Reject rubric and ask LLM to regenerate it from scratch |

You can edit multiple dimensions by choosing `E` multiple times before approving.

---

## 📋 Cell Reference

| Cell | Stage | LLM | Output File |
|------|-------|-----|-------------|
| 1 | Install | — | — |
| 2 | API Setup | — | — |
| 3 | Create Brief | — | `product_brief.json` |
| 4 | Utilities | — | — |
| 5 | Load Brief | — | — |
| 6 | Rubric Design | ✅ #1 | `rubric_draft.json` |
| 7 | Rubric Approval | Interactive | `approved_rubric.json` |
| 8 | Variant Generation | ✅ #2 | `copy_variants.json` |
| 9 | Persona Scoring | ✅ #3 | `variant_scores.json` |
| 10 | Compliance Audit | ✅ #4 | `compliance_audit.json` |
| 11 | Blocker Exclusion | — | `copy_variants.json` (updated) |
| 12 | Recommendation Deck | ✅ #5 | `recommendation.md` |
| 13 | Simulated CTR | ✅ #6 | `simulated_ctr.json` |
| 14 | Variant Improvement | ✅ #7 | `variant_improvement.json` |
| 15 | Localisation Flags | ✅ #8 | `localisation_flags.json` |
| 16 | A/B Test Briefs | ✅ #9 | `ab_test_brief.md` |
| 17 | Validation | — | Console report |
| 18 | File Listing | — | Console output |

---

## ✅ Validation

Cell 17 runs a full validation report that checks:

- ✅ All required artifact files exist
- ✅ All JSON files are valid and parseable
- ✅ `product_brief.json` was read from disk (not hardcoded)
- ✅ Rubric has **exactly 5 dimensions**
- ✅ Rubric weights sum to **1.0**
- ✅ `approved_rubric.json` has `approved_by_operator: true`
- ✅ All **6 creative angles** are represented in headlines
- ✅ All 24 variants have **angle labels**
- ✅ Exactly **6 headlines, 6 CTAs, 12 subheadlines** generated
- ✅ **Both personas** receive separate scores
- ✅ Scores reference `approved_rubric.json` (not draft)
- ✅ Compliance audit covers **all 24 variants**
- ✅ All compliance severities are valid taxonomy values
- ✅ **No blocker variants** in `recommendation.md`
- ✅ `recommendation.md` contains headline, subheadline, CTA, rationale, bullets
- ✅ `llm_calls.jsonl` has records for all **required pipeline stages**

**Expected output after a successful run:**

```
=================================================================
  VALIDATION REPORT
=================================================================

✅ PASSED (32):
   ✅ EXISTS: /content/product_brief.json
   ✅ EXISTS: /content/rubric_draft.json
   ...
   ✅ All required checks passed!

=================================================================
  32 passed | 0 warnings | 0 errors
=================================================================
```

---

## 🔒 Compliance Rules

All generated copy is audited against these rules from the product brief:

```
1. Must not imply guaranteed returns or risk-free trading
2. Must not claim superiority over competitors without substantiation
3. Must not use urgency language that could be construed as pressure selling
4. Must include or imply that trading involves risk if making performance claims
```

Variants are tagged:

| Status | Meaning |
|--------|---------|
| `🔴 blocker` | Violates a rule — **excluded from all recommendations in code** |
| `🟡 warning` | Borderline — flagged for human review |
| `🟢 clear` | Fully compliant — eligible for recommendation |

---

## 🎨 Creative Angle Taxonomy

The pipeline enforces these 6 angles — one per headline, one per CTA:

| Angle | Description |
|-------|-------------|
| `fear_of_missing_out` | You're losing opportunity by not automating |
| `social_proof` | Other traders are already using this |
| `benefit_led` | Here's exactly what you gain |
| `curiosity` | Something surprising or unknown |
| `empowerment` | You're in control, not the algorithm |
| `loss_aversion` | Don't let manual errors cost you more |

---

## 🔧 Troubleshooting

### `401 Unauthorized` from Groq
- Your API key is wrong or expired
- Go to [console.groq.com](https://console.groq.com) → regenerate key
- In Colab: check the key is toggled ON in Secrets

### `model not found` error
Change the model in Cell 2:
```python
# Try these alternatives:
MODEL = "llama-3.1-70b-versatile"
MODEL = "mixtral-8x7b-32768"
MODEL = "gemma2-9b-it"
```

### `AssertionError: Stage error`
You ran cells out of order. **Restart the runtime** and run from Cell 1 again:
- Colab: `Runtime → Restart runtime`
- Kaggle: `Run All` from the top

### `JSONDecodeError` in extract_json()
The LLM returned malformed JSON. Re-run the same cell — it will make a fresh LLM call.

### `assert len(scores) == expected` fails
The LLM returned fewer score objects than expected. Re-run Cell 9 — it retries the call.

### Internet not available (Kaggle)
Right sidebar → `Settings → Internet → toggle ON` → notebook restarts automatically.

### pip install fails (Kaggle)
Same fix as above — Internet must be enabled before installing packages.

### Colab session disconnects mid-run
- Cells 1–5 are fast (no LLM) — re-run them
- Then resume from the last successful cell
- All saved `.json` files persist in `/content/` during the session

---

## 📂 Project Structure

```
ai-copy-testing-engine/
│
├── README.md                    ← This file
├── requirements.txt             ← Python dependencies
├── notebook.ipynb               ← Main Colab/Jupyter notebook (18 cells)
│
├── product_brief.json           ← INPUT: product spec (replace to test other products)
│
├── rubric_draft.json            ← Generated: draft rubric (Stage 1)
├── approved_rubric.json         ← Generated: operator-approved rubric (Stage 2)
├── copy_variants.json           ← Generated: 24 copy variants (Stage 3)
├── variant_scores.json          ← Generated: persona scores (Stage 4)
├── compliance_audit.json        ← Generated: compliance flags (Stage 5)
├── recommendation.md            ← Generated: handoff copy deck (Stage 7)
├── simulated_ctr.json           ← Generated: CTR simulation (Stage 8)
├── variant_improvement.json     ← Generated: improved variant (Stage 9)
├── localisation_flags.json      ← Generated: localisation review (Stage 10)
├── ab_test_brief.md             ← Generated: A/B test briefs (Stage 11)
└── llm_calls.jsonl              ← Generated: LLM call log (all stages)
```

---

## 🔄 Replacing the Product Brief

The pipeline is designed to work with **any product brief** using the same JSON structure.

To test with a different product:

1. Replace `product_brief.json` with your own file
2. Keep the exact same JSON keys:

```json
{
  "product_brief": {
    "product": "Your Product Name",
    "description": "...",
    "markets": ["..."],
    "primary_audience": {
      "persona": "...",
      "traits": ["...", "..."]
    },
    "secondary_audience": {
      "persona": "...",
      "traits": ["...", "..."]
    },
    "tone": "...",
    "control_headline": "...",
    "control_cta": "...",
    "control_subheadline": "...",
    "compliance_constraints": ["...", "..."]
  }
}
```

3. Run all cells from Cell 5 onwards — the pipeline regenerates everything dynamically.

---

## 📊 `llm_calls.jsonl` Format

Every LLM call is logged to `llm_calls.jsonl`. Each line is a JSON record:

```json
{
  "stage": "rubric_design",
  "timestamp": "2024-01-15T10:23:45.123456Z",
  "provider": "groq",
  "model": "llama-3.3-70b-versatile",
  "prompt_hash": "a3f4b1c2d5e6f789",
  "input_artifacts": ["/content/product_brief.json"],
  "output_artifact": "/content/rubric_draft.json"
}
```

Required stage records:

```
rubric_design
variant_generation
persona_scoring
compliance_audit
copy_deck_generation
simulated_ctr
variant_improvement
localisation_review
ab_test_brief
```

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 🙋 Questions?

If any cell fails or produces unexpected output, check the **Troubleshooting** section above.  
Common fixes: restart runtime → re-run from Cell 1 → re-run the failing cell once more.
