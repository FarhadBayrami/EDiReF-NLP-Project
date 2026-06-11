<div align="center">

# 🧠 EDiReF — Emotion Discovery and Reasoning its Flip in Conversation
### BERT-Based Multi-Task Learning for Joint Emotion Classification and Trigger Detection

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-BERT-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

<p align="center">
  <img src="https://img.shields.io/badge/Emotion%20F1-0.458-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/Trigger%20F1-0.757-brightgreen?style=flat-square"/>
  <img src="https://img.shields.io/badge/Emotion%20Classes-7-orange?style=flat-square"/>
  <img src="https://img.shields.io/badge/Task-SemEval%202024%20Task%2010-red?style=flat-square"/>
</p>

*A multi-task BERT system that jointly classifies emotions in dialogue utterances and detects the conversational triggers that cause emotion flips.*

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Task Definition](#-task-definition)
- [Model Architecture](#-model-architecture)
- [Dataset](#-dataset)
- [Results](#-results)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Future Work](#-future-work)
- [References](#-references)
- [Authors](#-authors)

---

## 🔬 Overview

This project addresses **SemEval 2024 Task 10: EDiReF** — Emotion Discovery and Reasoning its Flip in Conversation. The task requires a model to simultaneously:

1. **Classify the emotion** expressed in each dialogue utterance (7 classes)
2. **Detect the trigger utterance** that caused an emotion flip in the conversation

The solution uses a **BERT-based multi-task learning** architecture with shared contextual encoding and two specialised prediction heads — one for emotion classification (FFN) and one for trigger detection (BiLSTM + FFN).

---

## 📐 Task Definition

| Sub-task | Description | Output |
|----------|-------------|--------|
| **ERC** (Emotion Recognition in Conversation) | Classify the emotion of each utterance | 7-class label per utterance |
| **EFR** (Emotion Flip Reasoning) | Identify which utterance triggered the emotion flip | Binary trigger label per utterance |

**Emotion classes:** neutral, fear, surprise, sadness, joy, disgust, anger

---

## 🧠 Model Architecture

| Component | Details |
|-----------|---------|
| **Encoder** | BERT (`bert-base-uncased`), frozen or unfrozen |
| **ERC Head** | Feed-Forward Network (FFN) → 7-class softmax |
| **EFR Head** | BiLSTM + Feed-Forward Network → binary trigger |
| **Training** | Multi-task loss (ERC + EFR jointly) |
| **Framework** | PyTorch + HuggingFace Transformers |

**Best configuration:** BERT frozen + FFN (ERC) + BiLSTM + FFN (EFR)

---

## 📦 Dataset

**EDiReF Dataset** — SemEval 2024 Task 10

🔗 [semeval2024-task10.github.io](https://semeval2024-task10.github.io)

| Property | Value |
|----------|-------|
| Task | Emotion flip reasoning in dialogue |
| Format | Conversational turns with emotion + trigger labels |
| Emotion classes | 7 (neutral, fear, surprise, sadness, joy, disgust, anger) |
| Source | SemEval 2024 shared task |

---

## 📊 Results

Best model: **BERT frozen + FFN + BiLSTM + FFN**

| Task | Metric | Score |
|------|--------|-------|
| Emotion Recognition (ERC) | F1 (Avg Sequence) | **0.458** |
| Trigger Detection (EFR) | F1 (Unrolled Sequence) | **0.757** |

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install -r requirements.txt
```

### Run

```bash
# 1. Clone the repository
git clone https://github.com/FarhadBayrami/EDiReF-BERT-Multitask-NLP.git
cd EDiReF-BERT-Multitask-NLP

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch the notebook
jupyter notebook notebooks/ediref_multitask_bert.ipynb
```

> 💡 **Tip:** A GPU is strongly recommended. Run on Google Colab: *Runtime → Change runtime type → GPU*.

---

## 📁 Project Structure

| Path | Description |
|------|-------------|
| `notebooks/ediref_multitask_bert.ipynb` | Full pipeline: data loading, model, training, evaluation |
| `docs/report.pdf` | Full project report with methodology and results |
| `requirements.txt` | Python dependencies |
| `LICENSE` | MIT License |
| `CITATION.cff` | How to cite this work |
| `README.md` | Project documentation |

---

## 🔮 Future Work

- [ ] Unfreeze BERT layers with discriminative learning rates
- [ ] Experiment with RoBERTa and DeBERTa encoders
- [ ] Add cross-utterance attention for better context modelling
- [ ] Ensemble ERC and EFR predictions for joint inference
- [ ] Submit to official SemEval 2024 leaderboard evaluation

---

## 📚 References

1. Zhao, S. et al. — *SemEval-2024 Task 10: Emotion Discovery and Reasoning its Flip in Conversation*, ACL 2024.
2. Devlin, J. et al. — *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding*, NAACL 2019.
3. Poria, S. et al. — *Emotion Recognition in Conversation: Research Challenges, Datasets, and Recent Advances*, IEEE Access, 2019.

---

## 👤 Authors

**Farhad Bayrami**
MSc Student — University of Bologna
📧 [farhad.bayrami@studio.unibo.it](mailto:farhad.bayrami@studio.unibo.it)
🔗 [GitHub](https://github.com/FarhadBayrami)

**Mahmut Kaan Molla**
MSc Student — University of Bologna

---

<div align="center">
  <sub>Built with ❤️ as part of an NLP course project at the University of Bologna</sub>
</div>
