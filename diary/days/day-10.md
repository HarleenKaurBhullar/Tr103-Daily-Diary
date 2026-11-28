# Day 10: Outlier Reassignment and LLM-Assisted Taxonomy Refinement

**Date:** DD/MM/YYYY  |  **Week:** 2  |  **Project:** Frame by Frame, a multimodal taxonomy and divergence framework

---

## 🎯 Objective
Turn clusters into a validated taxonomy.

## 💬 Topics Discussed / Learned
- c-TF-IDF similarity for reassigning noise points.
- Using an LLM to label clusters against a seed taxonomy.

## 📖 References Read
- [17] Grootendorst, *BERTopic*, 2022.
- [18] Gemma Team, *Gemma*, 2024.

## 🛠️ Work Done
- Reassigned cluster -1 documents to the closest cluster using c-TF-IDF.
- Extracted top-7 terms and 3 representative documents per cluster.
- Used Gemma to assign existing labels or propose new ones, then reviewed manually.

## ✅ Outcome
Refined **seven-category taxonomy** including Knowledge Dissemination & Outreach and Organizational Structure.

## ⚠️ Challenges
LLM labels sometimes duplicated categories, so manual review was needed.

## ➡️ Next Step
Build the annotated dataset for model evaluation.

---
[← Day 9](day-09.md)  |  [Index](../README.md)  |  [Day 11 →](day-11.md)
