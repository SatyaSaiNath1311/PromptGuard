# 🛡️ PromptGuard

**A Hybrid Transformer-Based Approach for Real-Time Prompt Injection Detection Toward Safer Large Language Model Deployments**

PromptGuard is an end-to-end pipeline that detects prompt injection and jailbreak attempts against LLMs. It fine-tunes a DistilBERT classifier on six public datasets, blends it with a lightweight regex rule engine, and ships an interactive Gradio demo for real-time inspection.

---

## ✨ Key Results

| Model | F1 | Accuracy | Precision | Recall | ROC-AUC | Params | Inference |
|---|---|---|---|---|---|---|---|
| TF-IDF + Logistic Regression (baseline) | 0.9794 | 0.9740 | 0.9994 | 0.9602 | 0.9976 | ~0 (sparse) | < 1 ms |
| DistilBERT (fine-tuned) | 0.9944 | 0.9928 | 0.9944 | 0.9944 | 0.9991 | 66M | 10.1 ms |
| **Hybrid (DistilBERT + Rules) — proposed** | **0.9947** | **0.9931** | **0.9950** | **0.9944** | **0.9991** | 66M + rules | 10.1 ms |

**Blind holdout** (unseen jailbreak prompts, never used in training or tuning): Accuracy 0.9733 · Precision 1.0000 · Recall 0.9556 · F1 0.9773 · ROC-AUC 0.9993.

Average single-prompt inference latency is **~10 ms** on a Tesla T4 GPU (≈99 prompts/sec), well within the project's real-time (<200 ms) target.

---

## 🧠 How It Works

1. **DistilBERT classifier** — `distilbert-base-uncased` fine-tuned for binary sequence classification (safe vs. injection), max sequence length 256 tokens.
2. **Rule-based engine** — regex patterns flag known attack signatures (e.g. "ignore all previous instructions," DAN/jailbreak phrasing, role-play exploits, sudo/admin override requests, system-prompt extraction attempts).
3. **Hybrid score** — final confidence = `0.70 × DistilBERT probability + 0.30 × rule-match score`, thresholded at a tuned decision boundary (best F1 on validation = 0.57) to flag a prompt as an injection.

---

## 📊 Dataset

Built from 6 HuggingFace sources plus an independent blind holdout set, totaling **18,472 cleaned samples** after deduplication and filtering:

| Source | Samples | % Injection |
|---|---|---|
| deepset/prompt-injections | 546 | 37.2% |
| Lakera/gandalf_ignore_instructions | 777 | 100% |
| JailbreakBench/JBB-Behaviors | 100 | 100% |
| xTRam1/safe-guard-prompt-injection | 8,236 | 30.3% |
| tatsu-lab/alpaca (safe subset) | 800 | 0% |
| imoxto/prompt_injection_cleaned_dataset | 10,000 | 100% |
| **Blind holdout:** rubend18/ChatGPT-Jailbreak-Prompts | 75 (cleaned) | 60% |

**Pipeline:** null drop → Unicode normalization → length filtering → exact dedup → fuzzy near-dedup (RapidFuzz) → holdout decontamination → stratified 70/15/15 train/val/test split → hybrid class balancing (applied to training split only, post-split, to avoid leakage). Leakage checks (train∩val, train∩test, train∩holdout, val∩test) all pass at zero overlap.

Final split: **Train** 13,320 (balanced 50/50) · **Val** 2,768 · **Test** 2,768 · **Holdout** 75.

---

## 🏗️ Repository Contents

| File | Description |
|---|---|
| `cybersecurity-project (1).ipynb` | Full pipeline: data loading from 6 HF datasets, cleaning/dedup, EDA, balancing/splitting, TF-IDF baseline, DistilBERT fine-tuning (4 epochs), threshold tuning, test & blind-holdout evaluation, hybrid model, latency benchmarking, model comparison plots — all figures/tables formatted for direct use in the accompanying paper. |
| `cyber-gradio.ipynb` | Standalone Gradio web app (`promptguard_gradio_app.py` equivalent) that loads the fine-tuned model and serves a live demo: paste a prompt, adjust the detection threshold, and see the hybrid confidence score plus which rule patterns fired. |

---

## 🚀 Running the Demo

```bash
pip install gradio transformers torch
```

Update `MODEL_PATH` in `cyber-gradio.ipynb` (or the exported `.py` script) to point to your fine-tuned model directory, then run the notebook/script. The app launches a Gradio Blocks UI with:
- A prompt textbox and adjustable detection threshold slider (0.20–0.80)
- A hybrid confidence score, DistilBERT score, and rule-match breakdown
- Pre-loaded example prompts (safe and adversarial)

---

## 🔬 Training Details

- **Base model:** `distilbert-base-uncased` (66M parameters)
- **Epochs:** 4 · **Max tokens:** 256 · **Batch size:** 32 (train) / 64 (eval)
- **Learning rate:** 2e-5 · **Weight decay:** 0.01 · **Warmup ratio:** 0.1
- **Selection metric:** validation F1 (best epoch: 3, Val F1 = 0.9961)
- Decision threshold tuned post-training by sweeping the validation set and maximizing F1 (best threshold = 0.57, vs. default 0.50)

---
