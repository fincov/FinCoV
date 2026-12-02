# FinCoV

**FinCoV: Multi-Expert Consensus Learning and Diversity-Aware Structured Decoding for Automatic Piano Fingering**

## Overview

Automatic piano fingering does not necessarily have a single correct solution,
as different experts may assign different fingerings to the same score.
FinCoV formulates automatic piano fingering as a **multi-reference structured
prediction problem** and addresses three aspects of piano fingering:

1. incorporating **different expert fingering choices**,
2. maintaining **sequence-level consistency**, and
3. generating **multiple distinct fingering alternatives**.

FinCoV consists of three modules:

- **Consensus Learning Module**  
  Represents multiple expert annotations as note-level finger distributions
  and learns consensus emission probabilities.

- **Fingering Generation Module**  
  Combines the learned consensus emissions with HMM transition statistics and
  transition regularization, and uses Viterbi decoding to generate a globally
  coherent fingering sequence.

- **Diverse Fingering Generation Module**  
  Repeatedly performs structured decoding with an accumulated overlap penalty
  to generate multiple distinct fingering alternatives.

## Architecture

<p align="center">
  <img src="fig/frame.png" width="100%">
</p>

## Data Preparation

Please download the PIG dataset from its official source.

Following the official PIG split, 120 pieces from the miscellaneous subset
are used for training, while 30 pieces from the Bach, Mozart, and Chopin
subsets are used for testing.

The dataset directory should be organized as follows:

```text
data/
└── pig/
    └── ...
```

## Results

The main results on the official PIG benchmark are shown below.
Results for stochastic models are reported as mean ± standard deviation
over three independent runs. All metrics are reported as percentages (%).

### Multi-Reference Annotation Matching on PIG

| Model | M_gen (RH) | M_gen (LH) | M_gen (Both) | M_high (RH) | M_high (LH) | M_high (Both) | M_soft (RH) | M_soft (LH) | M_soft (Both) | M_rec (RH) | M_rec (LH) | M_rec (Both) |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Human* | 67.89 | 75.20 | 71.55 | 75.92 | 82.24 | 79.08 | 89.81 | 91.70 | 90.76 | 82.90 | 87.02 | 84.96 |
| DNN-FF | 51.85 ± 1.08 | 61.08 ± 1.80 | 56.46 ± 1.43 | 55.86 ± 1.32 | 65.27 ± 2.18 | 60.56 ± 1.74 | 75.44 ± 1.10 | 79.31 ± 1.89 | 77.37 ± 1.49 | 61.50 ± 1.32 | 68.98 ± 2.29 | 65.24 ± 1.80 |
| Bi-LSTM | 56.67 ± 0.47 | 65.41 ± 1.12 | 61.04 ± 0.79 | 61.70 ± 0.64 | 70.01 ± 0.97 | 65.86 ± 0.80 | 81.32 ± 0.28 | 84.19 ± 1.08 | 82.75 ± 0.66 | 68.55 ± 0.62 | 74.76 ± 1.52 | 71.65 ± 1.07 |
| Transformer | 41.50 ± 7.25 | 54.34 ± 7.08 | 47.92 ± 7.16 | 48.99 ± 7.70 | 58.58 ± 7.34 | 53.78 ± 6.77 | 62.98 ± 8.68 | 70.44 ± 8.44 | 66.71 ± 8.55 | 50.31 ± 8.10 | 62.01 ± 7.65 | 56.16 ± 7.87 |
| HMM1 | 57.12 | 63.93 | 60.53 | 63.92 | 70.30 | 67.11 | 81.51 | 81.68 | 81.60 | 73.11 | 75.52 | 74.32 |
| HMM2 | 58.31 | 66.21 | 62.26 | 64.96 | 73.27 | 69.12 | 82.20 | 84.07 | 83.14 | 74.61 | 78.26 | 76.44 |
| HMM3 | 58.34 | 64.64 | 61.49 | 64.78 | 71.57 | 68.18 | 81.59 | 82.49 | 82.04 | 74.09 | 76.34 | 75.22 |
| ArLSTM | 22.54 ± 2.98 | 27.37 ± 0.33 | 24.95 ± 1.33 | 25.74 ± 3.53 | 30.82 ± 0.27 | 28.28 ± 1.63 | 39.48 ± 6.65 | 38.59 ± 0.21 | 39.04 ± 3.22 | 29.94 ± 5.19 | 32.49 ± 0.35 | 31.21 ± 2.43 |
| ArGNN | 50.32 ± 0.57 | 56.60 ± 1.04 | 53.46 ± 0.42 | 57.85 ± 1.15 | 65.02 ± 0.46 | 61.44 ± 0.36 | 76.44 ± 0.92 | 77.70 ± 0.83 | 77.07 ± 0.45 | 64.54 ± 1.17 | 68.62 ± 0.71 | 66.58 ± 0.47 |
| **FinCoV (Ours)** | **64.66 ± 0.89** | **70.78 ± 0.95** | **67.72 ± 0.04** | **71.45 ± 0.89** | **76.70 ± 0.83** | **74.08 ± 0.14** | **88.79 ± 0.74** | **89.54 ± 0.89** | **89.17 ± 0.17** | **80.63 ± 0.87** | **82.52 ± 0.82** | **81.58 ± 0.20** |

**Notes:**

- RH and LH denote the right and left hands, respectively.
  Both denotes the arithmetic mean of RH and LH.
- Bold indicates the best performance among automatic fingering models.
- Standard deviations are omitted for HMM1, HMM2, and HMM3
  because their parameter estimation and Viterbi decoding are
  deterministic under fixed training data and configurations.
- Human* represents the human-reference evaluation and does not
  involve stochastic model training.
- Higher values indicate better agreement with expert annotations.

</p>



