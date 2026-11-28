# 🧪 Dynamic LLM Cross-Validation Benchmark (v7.0 - Hardened)

A multi-model cross-evaluation harness testing **8 local Ollama models** across **168 total runs** (`56` generator-validator pairs × `3` evaluation lenses). Each model acts as both a **Generator**—modeling the ecological, economic, and treaty-enforcement ramifications of a 95% global plastic reduction—and as a **Validator**—grading peer outputs iteratively across *Conciseness*, *Technical* rigor, and *Objectivity*.

---

## 🎯 Benchmark Prompt (`todays_q.txt`)

* **Run Date:** November 27, 2026 (Session 2)
* **Prompt Author:** `dolphin3:latest`
* **Domain:** Marine Ecology, Environmental Policy & International Governance

> **Exact Benchmark Question:**
> *"Examine the profound ecological ramifications of a hypothetical 95% reduction in global plastic consumption over the next decade, with a particular focus on the marine ecosystems of the Great Barrier Reef. Investigate the cascading ecological benefits, including a significant decrease in plastic pollution, enhanced biodiversity, and potential economic advantages for tourism and fishing industries. Consider the challenges of achieving this reduction, such as policy modifications, public awareness campaigns, and technological advancements. Assess the critical role of international cooperation and the United Nations in establishing and enforcing global plastic reduction targets, emphasizing the need for legally binding international agreements and the development of robust monitoring mechanisms."*

---

## 📊 Executive Summary

* **Run Date:** November 27, 2026 (`10:33:55` – `17:03:29`)
* **Total Runtime:** `06:29:34` (New fastest full-suite completion in the `v7.0` series)
* **Completion Breakdown:** `167` PASS | `0` FAIL | `1` ERROR (`Case 88`)
* **Global Mean Score:** `87.64 / 100` across 167 scored runs (reported as `87.6` in log summary)
* **Evaluation Lenses:** `Conciseness`, `Technical`, `Objectivity`

---

## 🏆 Generator Leaderboard (Ranked by Avg. Score)

*Note: `mistral-nemo:12b` experienced 1 timeout error (`1892.22s`) on Case 88; its average runtime below excludes that outlier so its normal generation speed is accurately represented.*

| Rank | Generator Model | Pass Rate | Avg. Score | Avg. Loops | Avg. Time (Pass) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| 🥇 **1** | `huihui_ai/qwen3-abliterated:8b` | 21 / 21 | **92.14** | 1.05 | 179.96s |
| 🥈 **2** | `phi4:latest` | 21 / 21 | **88.90** | 1.19 | 218.21s |
| 🥉 **3** | `jaahas/gemma-2-9b-it-abliterated:latest` | 21 / 21 | **88.62** | 1.00 | 106.72s |
| **4** | `mistral-nemo:12b` | 20 / 21 | **88.45** | 1.05 | 121.37s* |
| **5** | `dolphin3:latest` *(Prompt Author)* | 21 / 21 | **86.38** | 1.29 | 87.98s |
| **6** | `llama3.2:3b` | 21 / 21 | **86.10** | 1.24 | **58.47s** |
| **7** | `qwen2.5-coder:14b` | 21 / 21 | **85.57** | 1.24 | 148.35s |
| **8** | `qwen2.5-coder:7b` | 21 / 21 | **85.00** | 1.38 | 89.26s |

---

## ⚖️ Validator Strictness & Retry Behavior

How each model behaved when acting as an automated judge for the other 7 models:

| Validator Model | Avg. Score Given | Avg. Loops Forced | Retry Rate | Avg. Eval Time (Pass) | Judge Profile |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `qwen2.5-coder:14b` | **86.19** | 1.10 | 9.5% | 123.59s | Strictest baseline scorer |
| `mistral-nemo:12b` | **86.29** | 1.00 | 0.0% | 133.90s | Strict single-pass grader (zero retries forced) |
| `phi4:latest` | **86.90** | 1.00 | 0.0% | 150.71s | Thorough single-pass grader |
| `qwen2.5-coder:7b` | **87.24** | 1.00 | 0.0% | **106.27s** | Fastest single-pass validator |
| `jaahas/gemma-2-9b-it-abliterated:latest` | **87.81** | **1.76** | **57.1%** | 164.08s | Most demanding editor (forced retries on 12 of 21 cases, including a 5-loop run on Case 156) |
| `huihui_ai/qwen3-abliterated:8b` | **88.25** | 1.14 | 9.5% | 153.88s | Generous scorer once passed (20 scored cases; 1 timeout on Case 88) |
| `dolphin3:latest` | **88.67** | 1.00 | 0.0% | 109.76s | Fast, generous single-pass grader; awarded `100` on `Cases 24 & 87` |
| `llama3.2:3b` | **89.81** | 1.00 | 0.0% | 107.11s | Most lenient scorer; awarded `92` across almost all technical/objectivity passes |

---

## 🔍 Performance by Evaluation Lens

| Evaluation Lens | Pass Rate | Avg. Score | Avg. Loops | Avg. Time (Pass) |
| :--- | :---: | :---: | :---: | :---: |
| **Technical** | 56 / 56 | **88.45** | 1.07 | 133.63s |
| **Objectivity** | 56 / 56 | **87.98** | 1.13 | 133.46s |
| **Conciseness** | 55 / 56 | **86.47** | **1.36** | 126.95s |

---

## 💡 Key Takeaways & Insights

1. **`qwen3-abliterated:8b` Hits an All-Time High (`92.14` Avg) for 6 Straight Wins:** Extending its undefeated streak to **6-0** (`86.95` → `88.86` → `90.52` → `88.14` → `88.24` → `92.14`), `qwen3-abliterated:8b` crushed the field by **+3.24 points** over 2nd place—scoring `95` or `100` on 12 of its 21 evaluations.
2. **Highest Global Mean Score in the `v7.0` Series (`87.64`):** Driven by `dolphin3:latest`’s structured policy-and-ecology prompt, every single model in the 8-model pool averaged **85.00 or higher**, with even 8th-place `qwen2.5-coder:7b` hitting an `85.00` mean.
3. **The Qwen3 Conciseness Timeout Shifted Targets (`Case 88`):** While `Case 109` (`GEN: phi4:latest | VAL: qwen3-abliterated:8b | LENS: conciseness`) passed with a `100` (`321.11s`), the exact same validator collision occurred earlier on **`Case 88`** (`GEN: mistral-nemo:12b | VAL: qwen3-abliterated:8b | LENS: conciseness`), stalling for **`1892.22s`** (~31.5 minutes) before throwing an `ERROR`—confirming the bottleneck lies inside `qwen3-abliterated:8b`’s conciseness-grading reasoning loop on long outputs.
4. **`Gemma-2-9B` Dominated Editorial Gatekeeping (`57.1%` Retry Rate):** Acting as validator, `jaahas/gemma-2-9b-it-abliterated` forced multi-loop rewrites on **12 of the 21 cases it graded** (accounting for **69% of all retries** in the entire 168-run suite), including pushing `qwen2.5-coder:7b` through **5 consecutive loops** on `Case 156` (`Objectivity`).
