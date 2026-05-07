## EEG Analysis of Embodied Semantics in Naturalistic Language Processing

This repository contains the implementation of a neurophysiological study investigating the cortical dynamics of semantic processing during naturalistic speech perception. Using data from the OpenNeuro repository (Accession Number: **ds004408**), the project examines whether the brain differentiates between **motor** and **visual** linguistic concepts while participants listen to the audiobook *The Old Man and the Sea*.

## Project Overview

The study is grounded in the **Embodied Cognition** framework, which proposes that language comprehension recruits sensory and motor systems involved in perception and action. In this project, we focus on oscillatory power changes in the **alpha**, **beta**, and **mu** frequency bands to test whether motor and visual words elicit different cortical signatures.

## Methodological Framework

The analysis is implemented in **MNE-Python** and follows a multi-stage processing pipeline:

1. **Single-subject processing:** Morlet wavelets are used to compute Time-Frequency Representations (TFRs) for each of the 19 participants.
2. **Group-level aggregation:** Grand averages are computed across participants to estimate consistent temporal and spatial patterns of oscillatory power, and condition contrasts (Motor vs. Visual) are used to summarize relative power differences.
3. **Topographic mapping:** Grand-average spatial maps are generated to visualize the distribution of condition-related power differences across the 128-channel BioSemi montage.
4. **Statistical inference:** Cluster-based permutation tests are used to address the multiple-comparisons problem, and ROI-based analyses are performed on predefined sensorimotor and occipital clusters.

## Main Observations

### 1. Early sensorimotor mu-band modulation

A trend toward modulation in the **mu band** (8–13 Hz) was observed over sensorimotor areas during early word processing. This pattern is consistent with the hypothesis that action-related words may engage motor-related networks more strongly than visual words, although the group-level effect did not reach statistical significance in the current dataset.

### 2. Occipital alpha preservation

A relative preservation of **alpha power** was observed over occipital regions during motor-word processing compared with visual-word processing. This pattern is compatible with the interpretation that visual words may induce stronger posterior alpha suppression, whereas motor words may rely less on visual imagery-related processing.

### 3. Beta-band dynamics in naturalistic speech

In contrast to some findings from highly controlled laboratory paradigms, the **beta band** (14–26 Hz) did not show a robust motor-specific desynchronization at the group level. In a naturalistic listening context, beta activity may be influenced by multiple processes, including narrative tracking and predictive processing, which can reduce the clarity of isolated category effects.

## Statistical Interpretation

Although the topographic results showed physiologically plausible spatial patterns, the group-level comparisons did not exceed the conventional significance threshold (**p > 0.05**). For this reason, the results should be interpreted as **exploratory trends** rather than definitive evidence for category-specific embodied semantics.

Several factors may contribute to this outcome:

- **High inter-subject variability:** Differences in imagery vividness, attentional strategy, and semantic access can increase variance across participants.
- **Low signal-to-noise ratio:** Continuous audiobook stimulation can produce temporal overlap between linguistic processes, which makes subtle oscillatory effects harder to isolate.
- **Naturalistic complexity:** Compared with isolated-word paradigms, continuous speech introduces stronger contextual and acoustic variability.

## Technical Requirements

- **Language:** Python 3.x
- **Libraries:** `mne`, `numpy`, `scipy`, `matplotlib`
- **Data format:** Compatible with `.h5` TFR files and standard MNE objects

## Data Citation

If you use this code or refer to these results, please cite the original dataset:

> Giovanni M. Di Liberto, Michael P. Broderick, Ole Bialas, and Edmund C. Lalor (2023). *EEG responses to continuous naturalistic speech*. OpenNeuro. Dataset. doi: [10.18112/openneuro.ds004408.v1.0.8](https://openneuro.org/datasets/ds004408/versions/1.0.8)
