---
layout: single
title: "Generative Augmentation in Sparse Data Regimes: A Controlled Factorial Study in Low-Resource Chinese Character Classification"
date: 2026-06-12
categories: [generative-ai, research]
tags: [WGAN, data-augmentation, CNN, Chinese-MNIST]
author_profile: true
excerpt: "When labeled data is scarce, GAN augmentation produces a large, statistically reliable accuracy gain (+7 points, p < 0.01). A controlled factorial shows the gain is driven by data scarcity, not critic-based quality filtering — though Stage 1 critic filtering was the only filter tested; a planned Stage 2 perceptual screen may yet change that picture."
---

When you're short on labeled data, can a GAN trained on that same small dataset help? Here, substantially — yes. A well-trained CNN baseline reaches 88.49% accuracy with 50 real images per class. Halving the training set to 25 images per class drops accuracy to 71.77% — a loss of 16.7 percentage points. Generative augmentation recovers 7.2 percentage points of those (p < 0.01, 4:1 synthetic-to-real ratio), buying back roughly 43% of the accuracy lost to scarcity, at no additional labeling cost. A controlled 2 × 2 × 3 factorial (real-count × filtered/unfiltered × ratio, drawn from one critic-scored pool) then adds two refinements. The gain is regime-dependent — augmentation helps a data-starved model but hurts a near-saturated one (50 real/class) — so apply it where data is thin. And the Stage 1 critic filtering I'd expected to be crucial turned out to have no statistically significant edge over plain augmentation when controlling for sample count and ratio. Whether a planned Stage 2 perceptual screen (SSIM/LPIPS) changes that finding remains an open question.

## Overview

This project investigates whether generative data augmentation can improve 
CNN classification accuracy under simulated data scarcity, using Chinese-MNIST 
as a proxy for low-resource domains such as medical imaging.

## Key Finding

**Under genuine data scarcity, generative augmentation produces a large, reliable accuracy gain.** Halving the real training set from 50 to 25 images per class costs 16.7 points (88.49% → 71.77%). A GAN trained on that same scarce data buys back 7.2 percentage points of those — about 43% — with no new labels, at 25 real images/class and a 4:1 synthetic-to-real ratio (**79.01%, +7.24, p = 0.004**).

| Real/class | Condition | Accuracy | Δ vs baseline | p |
|---|---|---|---|---|
| **25** | Baseline | 71.77% | — | — |
| | Unfiltered 1:1 | 77.52% | +5.75 | 0.005 |
| | Unfiltered 4:1 | 78.79% | +7.01 | 0.003 |
| | Filtered 1:1 | 77.88% | +6.11 | 0.007 |
| | Filtered 4:1 | 79.01% | +7.24 | 0.004 |
| **50** | Baseline | 88.49% | — | — |
| | Unfiltered 1:1 | 87.05% | −1.44 | 0.049 |
| | Unfiltered 4:1 | 86.35% | −2.15 | 0.009 |
| | Filtered 1:1 | 87.60% | −0.89 | 0.222 |
| | Filtered 4:1 | 86.48% | −2.01 | 0.001 |

**The gain is regime-dependent.** At 25 real/class every condition improves accuracy significantly (+5.8 to +7.2 points). At 50 real/class the classifier is near-saturated and the same synthetic data *degrades* it (down to −2.2 points). Augmentation helps where data is genuinely thin; it hurts when the baseline is already near-saturated.

**Stage 1 critic filtering showed no statistically detectable advantage.** Holding real-count *and* ratio fixed (filtered − unfiltered): +0.55 (p=0.034), +0.13 (p=0.78), +0.36 (p=0.55), +0.23 (p=0.64). All ≤ 0.55 points; three of four non-significant, the fourth failing Holm–Bonferroni correction. Plain augmentation matched filtered augmentation under every tested condition. This tests Stage 1 (critic-score ranking) only; a planned Stage 2 perceptual screen (SSIM/LPIPS distance) is the natural next experiment.

**Conclusion.** In low-resource classification, GAN augmentation is a sizable, reliable win driven by added data volume in the scarce regime. Stage 1 critic filtering added no detectable benefit over random sampling from the same pool — but the two-stage filter design is not yet fully tested. (n = 5 on one stratified split; the power to detect a sub-point filter effect is limited. A diagonal design pairing 50/class with unfiltered and 25/class with filtered would have misread the scarcity gain as a filtering effect; the factorial corrects that confound.)

## Method

- **Generator:** Conditional WGAN-GP (C-WGAN-GP), 500 epochs
- **Quality filter (Stage 1 tested):** one 800/class pool scored once by the trained critic; filtered = strict top-*k* by critic score (the top ~3–25% of the pool, depending on count and ratio), unfiltered = a random draw from the *same* pool. Stage 2 (SSIM/LPIPS perceptual screening) is planned future work.
- **Classifier:** 3-block CNN, 5 independent random seeds — each condition run once per seed to produce uncertainty estimates (Std column, error bars) and to enable paired t-tests that cancel seed-level variance, isolating the effect of the treatment from random training noise
- **Statistical test:** Paired t-test, α = 0.05

## Practical Recipe

> Diagnose the regime; if you're starved, augment — and keep it simple, at least until Stage 2 perceptual filtering is tested.

## Links

- [Research Paper (PDF)](/assets/papers/Catanzarite_ResearchProject_FinalPaper_v15.pdf)
- [Jupyter Notebook](/assets/notebooks/Catanzarite_ResearchProject_rev13_FINAL.html)
- **Course:** EN.705.603 Introduction to Generative AI, JHU Spring 2026
