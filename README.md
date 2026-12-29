# Tight Bounds for Distributed Dominating Set Approximation

**Arash Ahadi and Sharareh Alipour**

Tehran Institute for Advanced Studies (TeIAS), Khatam University

December 2026

![Research](https://img.shields.io/badge/Research-Preprint-blue)
[![Paper](https://img.shields.io/badge/Full_Paper-PDF-red)](Tight_Bounds_Distributed_Dominating_Set.pdf)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25770861.svg)](https://doi.org/10.5281/zenodo.25770861)

## Overview

We establish tight bounds on the randomized round complexity of approximating Minimum Dominating Set in the LOCAL model, below the logarithmic approximation threshold.

## Main Results

### 1. Optimal Locality–Approximation Trade-off

For every fixed 0 < ε < 1, sufficiently large n and Δ, and 2 ≤ α ≤ (1 − ε) ln Δ:

> **T(n, Δ, α) = Θ(ln n / ln α)**

The bound holds for expected approximation and every fixed positive success probability.

### 2. Improvement over Previous Lower Bounds

Near the logarithmic approximation threshold, in the common parameter regime:

| Result | Locality lower bound |
|---|---|
| Fleming, Hopkins and Yoshida (2026) | Ω(ln n / [ln Δ · (ln ln Δ)²]) |
| **Our result** | **Ω(ln n / ln ln Δ)** |

### 3. Global Information versus Locality

For growing α = o(ln n), below the fixed-slack logarithmic threshold, even with b ≤ n^β bits of common global advice, where 0 ≤ β < 1:

> **t ≥ (1 − β − o(1)) · ln n / ln α**

### 4. Strong Converse

For every fixed 0 < ζ < ε, at most n^ζ advice bits and sufficiently few rounds imply, on some input:

> **Pr[success] ≤ exp(−n^ζ)**

### 5. Improved Leading Constant via Ramanujan Graphs

For growing α = o(ln n) and α ≤ c₀ ln Δ, where c₀ < 1/(3 ln 2):

> **t ≥ (4/3 − o(1)) · ln n / ln α**

Under the same conditions, even with b ≤ n^β common advice bits:

> **t ≥ (4/3 · (1 − β) − o(1)) · ln n / ln α**

### 6. Diameter-Sensitive Optimal Trade-off

For graphs of diameter at most D, below the fixed-slack logarithmic threshold, provided D ≥ Cε · (1 + ln n / ln Δ):

> **T = Θ(min{D, ln n / ln α})**

### 7. Near-Threshold Approximation

For Δ ≤ n^β, with fixed 0 < β < 1, the optimal locality–approximation trade-off extends to approximation factors as large as

> **α ≤ ln Δ − ln ln Δ − ln ln ln Δ − O(1)**

### 8. Degree-Independent Algorithm

For every n ≥ 2 and α ≥ 2, an always-feasible randomized LOCAL algorithm achieves expected α-approximation in

> **O(1 + ln n / ln α) rounds**

The same order holds at every fixed positive confidence.

## Scope and Extensions

- Lower bounds on connected bipartite graphs.
- Non-signaling algorithms with free knowledge of the entire ID-indexed degree sequence.
- Extensions to Total Dominating Set and Weighted Dominating Set.
- Exact-degree and confidence-dependent bounds.
- O(ln n) approximation in O(ln n) rounds with probability at least 1 − 1/n.

See the full manuscript for precise assumptions, quantitative bounds, and proofs.

## Keywords

Minimum Dominating Set · LOCAL Model · Distributed Algorithms · Locality Lower Bounds · Approximation Algorithms · Non-signaling Algorithms · Advice Complexity · Ramanujan Graphs

## Citation

Arash Ahadi and Sharareh Alipour.
*Tight Bounds for Distributed Dominating Set Approximation.*
Research preprint, December 2026.
