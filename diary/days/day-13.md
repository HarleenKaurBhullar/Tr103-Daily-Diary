# Day 13: Image Labelling with Few-Shot CLIP

**Date:** DD/MM/YYYY  |  **Week:** 3  |  **Project:** Frame by Frame, a multimodal taxonomy and divergence framework

---

## 🎯 Objective
Build the image classification pipeline.

## 💬 Topics Discussed / Learned
- Joint image-text embedding spaces.
- Nearest-neighbour few-shot classification.

## 📖 References Read
- [20] Radford et al., *CLIP*, 2021.
- [21] Singh and Batra, content-based image retrieval, 2020.

## 🛠️ Work Done
- Selected 40 reference images across categories.
- No suitable image found for Human Resource Development, so it was excluded from the image embedding space.
- Encoded images with CLIP ViT-B/32 and L2-normalised them.
- Implemented nearest-neighbour retrieval.

## ✅ Outcome
Few-shot CLIP pipeline implemented.

## ⚠️ Challenges
Few reference images for abstract categories.

## ➡️ Next Step
Compare against other image models.

---
[← Day 12](day-12.md)  |  [Index](../README.md)  |  [Day 14 →](day-14.md)
