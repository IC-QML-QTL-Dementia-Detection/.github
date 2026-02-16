# Quantum Transfer Learning to Boost Dementia Detection

This organization hosts the research and development files for
an Undergraduate Research project focused on leveraging
**Quantum Transfer Learning (QTL)** to improve the detection of dementia in MRI scans.

## Project Overview

Early diagnosis of neurodegenerative disorders is a critical challenge in
modern medicine.

While classical Deep Learning models are effective, they often reach
computational limits when processing high-dimensional neuroimaging data.
This project explores a hybrid paradigm: combining pre-trained classical
Convolutional Neural Networks (CNNs) with **Variational Quantum Circuits (VQCs)**.

Our work is divided into two primary stages:

1. **Reproduction**: Replicating the 2025 study by Bhowmik et al.,
   which demonstrated that a "Dressed Quantum Network" using Angle Embedding
   can significantly boost the performance of a weak classical classifier.
2. **Expansion**: Investigating the impact of advanced **Quantum Feature Maps**
   (such as ZZ-Feature Maps and IQP Embedding) to determine if entanglement-based
   encoding offers superior class separability and noise resilience in NISQ-era hardware.

## Research Base

- **Dataset**: OASIS-2 (Brain MRI images of demented and non-demented subjects).
- **Architecture**: Hybrid Dressed Quantum Network (CNN + VQC).
- **Key Metrics**: Accuracy, Recall, F1-Score, and AUC.

## 2026 Execution Schedule

| Phase               | Activity                                 | Jan | Feb | Mar | Apr/May | Jun | Jul |
| :------------------ | :--------------------------------------- | :-: | :-: | :-: | :-----: | :-: | :-: |
| **0: Preparation**  | Literature Review & Environment Setup    |  X  |  X  |     |         |     |     |
| **1: Reproduction** | Data Cleaning & Classical CNN Baseline   |     |  X  |  X  |         |     |     |
|                     | Hybrid Implementation (Angle Embedding)  |     |     |  X  |         |     |     |
|                     | Hyperparameter Tuning & Validation       |     |     |     |    X    |     |     |
| **2: Expansion**    | Noise Configuration & Hardware Execution |     |     |     |    X    |  X  |     |
|                     | Implementation of New Feature Maps       |     |     |     |         |  X  |  X  |
|                     | Final Comparative Analysis               |     |     |     |         |     |  X  |
| **3: Finalization** | Article Writing & Submission             |     |     |     |         |  X  |  X  |

## Tools & Frameworks

- **Classical**: PyTorch
- **Quantum**: PennyLane, Qiskit
- **Simulators/Hardware**: (To be decided)
