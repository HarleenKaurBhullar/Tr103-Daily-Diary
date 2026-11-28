# Day 16: Running the Full Pipeline on the Corpus

**Date:** DD/MM/YYYY  |  **Week:** 4  |  **Project:** Frame by Frame, a multimodal taxonomy and divergence framework

---

## 🎯 Objective
Label every section and compute divergence.

## 💬 Topics Discussed / Learned
- Thresholding and fallbacks for text tags.

## 📖 References Read
- Algorithm 2 in the paper.

## 🛠️ Work Done
- Applied BART-Large (max pooling) and few-shot CLIP to all 849 sections.
- Text tags: threshold 0.10, capped at 3, argmax fallback.
- Computed relation labels and divergence scores.

## ✅ Outcome
Full labelled dataset generated.

## ⚠️ Challenges
Runtime was long; processed in batches of 8.

## ➡️ Next Step
Analyse distributions.

---
[← Day 15](day-15.md)  |  [Index](../README.md)  |  [Day 17 →](day-17.md)
