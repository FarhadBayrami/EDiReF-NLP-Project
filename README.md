# EDiReF – Emotion Discovery and Reasoning its Flip in Conversation

**NLP Course Project** — Master's Degree in Artificial Intelligence, University of Bologna

**Authors:** Mahmut Kaan Molla & Farhad Bayrami

## Overview
A BERT-based multi-task learning system for joint emotion classification and 
emotional trigger detection in dialogues.

## Architecture
- **BERT** (frozen/unfrozen) for contextual encoding
- **FFN** for emotion classification (7 classes: neutral, fear, surprise, sadness, joy, disgust, anger)
- **BiLSTM + FFN** for trigger detection

## Files
- `notebooks/ediref_multitask_bert.ipynb` — Full training and evaluation code
- `docs/report.pdf` — Project report

## Results
Best model (BERT frozen + FFN + LSTM + FFN):
- Emotion Classification F1: ~0.458 (Avg Sequence)
- Trigger Detection F1: ~0.757 (Unrolled Sequence)

## Reference
SemEval 2024 Task 10: EDiReF
