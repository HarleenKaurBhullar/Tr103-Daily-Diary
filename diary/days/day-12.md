# Day 12: Zero-Shot Text Classification with NLI Models

**Date:** DD/MM/YYYY  |  **Week:** 3  |  **Project:** Frame by Frame, a multimodal taxonomy and divergence framework

---

## 🎯 Objective
Pick the best text model for taxonomy assignment.

## 💬 Topics Discussed / Learned
- Zero-shot classification via natural language inference.
- Mean vs max pooling over paragraph segments.
- Jaccard accuracy and Macro-F1.

## 📖 References Read
- [22] Lewis et al., *BART*, 2020.
- [23] Devlin et al., *BERT*, 2019.
- [24] Sanh et al., *DistilBERT*, 2020.

## 🛠️ Work Done
- Ran BART-Large, BERT-Base and DistilBERT with both pooling strategies.
- BART-Large (max): **43.75% Jaccard, 0.4088 Macro-F1**.
- BERT-Base and DistilBERT scored far lower.

## ✅ Outcome
BART-Large with max pooling selected.

## ⚠️ Challenges
Absolute scores are modest because multi-label sections are hard.

## ➡️ Next Step
Set up CLIP image classification.

---
[← Day 11](day-11.md)  |  [Index](../README.md)  |  [Day 13 →](day-13.md)
