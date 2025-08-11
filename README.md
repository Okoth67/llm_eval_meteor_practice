# LLM Eval Practice — METEOR

This repository contains my **introductory practice** on evaluating language model outputs using the **METEOR** metric.  
It is **not a full project**, but rather a **learning notebook** as I explore the basics of LLM evaluation techniques.

---

## 📄 Overview

The **METEOR** metric (Banerjee & Lavie, 2005) was introduced as an improvement over BLEU for machine translation evaluation.  
It considers **exact matches, stem matches, synonym matches**, and **word order**, aiming to better align with human judgments.

This notebook:
- Loads a fine-tuned GPT-2 model (`distilgpt2-wekeza-finetuned_v5_cot_lora`)
- Generates text based on financial questions
- Compares model responses to reference answers
- Computes the METEOR score using Hugging Face’s `evaluate` library

---

## 📚 Reference Paper

**METEOR: An Automatic Metric for MT Evaluation with Improved Correlation with Human Judgments**  
Banerjee, S., & Lavie, A. (2005).  
[https://aclanthology.org/W05-0909/](https://aclanthology.org/W05-0909/)

---

## 🛠 Dependencies

The notebook uses:
- `transformers`
- `datasets`
- `evaluate`
- `nltk`
- `torch`

Install with:
```bash
pip install transformers datasets evaluate nltk torch
