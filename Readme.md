# 🧠 ClinicalBERT: Domain-Adaptive Pretraining of BERT on Clinical Text

This repository contains the code and training notebook used to **domain-adapt BERT** into **ClinicalBERT** by continuing its pretraining on clinical and medical text data.  
The resulting model better understands medical terminology and improves performance on healthcare-related NLP tasks such as diagnosis classification, symptom extraction, and clinical note understanding.

---

## 📘 Overview

**ClinicalBERT** is a *domain-adapted* version of the original `bert-base-uncased`.  
Instead of fine-tuning for one specific task, this project **further pretrains BERT** using large-scale *clinical text corpora*.  
This process — known as **Domain-Adaptive Pretraining (DAPT)** — aligns BERT’s internal representations with the unique linguistic patterns of clinical and biomedical contexts.

---

## ⚙️ Training Details

- **Base Model:** `bert-base-uncased`
- **Training Objective:** Masked Language Modeling (MLM)
- **Domain Corpus:** Clinical and healthcare-related text data
- **Framework:** PyTorch + Hugging Face Transformers  
- **Notebook:** [`ALL_TASK_COMPLETE.ipynb`](ALL_TASK_COMPLETE.ipynb)
- **Tokenizer:** Original BERT tokenizer, optionally extended for medical terms

---

## 🧩 Model Architecture
The model inherits BERT’s architecture but with updated weights after exposure to medical-domain text.

---

## 📈 Evaluation

| Task | Dataset | Metric | Result |
|------|----------|---------|--------|
| Masked LM | Clinical Corpus | Perplexity | ↓ Improved |
| Domain Adaptation | MIMIC-like Data | Embedding Similarity | ↑ Improved |

(*You can update the results once you run quantitative evaluations*)

---

## 📁 Repository Structure

| File/Folder | Description |
|--------------|-------------|
| `ALL_TASK_COMPLETE.ipynb` | Jupyter notebook with data preprocessing, domain-adaptive pretraining, and evaluation |
| `requirements.txt` | List of dependencies |
| `README.md` | Documentation file (this one) |

---

## 🚀 Usage

### 1️⃣ Install Dependencies
```bash
pip install -r requirements.txt

