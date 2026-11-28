# Day 9: UMAP + HDBSCAN Clustering and Model Ablation

**Date:** DD/MM/YYYY  |  **Week:** 2  |  **Project:** Frame by Frame, a multimodal taxonomy and divergence framework

---

## 🎯 Objective
Cluster sections and choose the best embedding model.

## 💬 Topics Discussed / Learned
- Dimensionality reduction before density clustering.
- Handling outliers in HDBSCAN.

## 📖 References Read
- [15] McInnes et al., *UMAP*, 2018.
- [16] McInnes et al., *HDBSCAN*, 2017.

## 🛠️ Work Done
- Applied UMAP and HDBSCAN with LEAF selection.
- Compared MiniLM-v6 and MPNet on DBCV and outlier rate.
- MiniLM-v6: DBCV **0.2468**, outliers **23.5%**; MPNet: DBCV **0.1621**, outliers **32.4%**.

## ✅ Outcome
MiniLM-v6 selected for all clustering.

## ⚠️ Challenges
High outlier rates for both models needed special handling.

## ➡️ Next Step
Reassign outliers and label clusters.

---
[← Day 8](day-08.md)  |  [Index](../README.md)  |  [Day 10 →](day-10.md)
