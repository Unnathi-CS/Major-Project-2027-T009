# Intelligent Wireless Signal Classification and Interference Detection Using Deep Learning

**Major Project (CS4905) — School of Computer Science and Engineering (SoCSE), RV University**  
**Team ID:** T009 | **Guide:** Dr. Roopesh R

---

## Overview
With the rapid growth of 5G, IoT, and autonomous wireless systems, the radio frequency (RF) spectrum has become increasingly congested and vulnerable to interference and malicious jamming. Traditional signal classification methods rely on hand-crafted statistical features that degrade quickly at low Signal-to-Noise Ratios (SNR).

This project proposes a **software-only, deep learning-based framework** that processes both raw **I/Q sequences** and **STFT spectrograms** to jointly:
1. **Classify wireless modulation schemes** (e.g., BPSK, QPSK, QAM, GFSK).
2. **Detect and flag interference/jamming anomalies** (co-channel, tone, chirp, and broadband jamming).
3. **Visualize results** through a lightweight interactive web dashboard.

---

## Key Features
- **Dual-Domain Feature Fusion:** Combines raw time-domain I/Q data with 2D time-frequency STFT spectrograms.
- **Unified Multi-Task Learning:** Shared deep learning backbone (CNN-LSTM / ResNet) for modulation classification and interference detection.
- **Low-SNR Robustness:** Evaluated across varying SNR levels (including negative SNRs) with synthetic channel impairments (AWGN, multipath fading).
- **Zero-Hardware Workflow:** Trained and tested completely in the cloud using **Google Colab (T4 GPU / TPU)** and benchmark datasets.
- **Interactive Dashboard:** Streamlit/Flask interface for uploading RF samples, inspecting spectrograms, and viewing predictions and interference alerts.

---

## Team Members (Team T009)
| Name | USN | Role |
| :--- | :--- | :--- |
| **Unnathi C S** | `1RVU23CSE517` | Team Leader |
| **Sree Govinth N** | `1RVU23CSE468` | Member |
| **Nandisa Das** | `1RVU23CSE301` | Member |
| **Ayon Aryan** | `1RVU23CSE093` | Member |

---

## Suggested Repository Structure
```text
├── notebooks/                  # Google Colab notebooks (preprocessing, training, evaluation)
│   ├── 01_data_exploration.ipynb
│   ├── 02_stft_and_interference.ipynb
│   └── 03_model_training.ipynb
├── src/                        # Reusable Python modules (models, dataloaders, utils)
├── app/                        # Streamlit / Flask monitoring dashboard
├── docs/                       # Synopsis, presentations, and diagrams
├── .gitignore                  # Ignores large datasets & model weights
├── requirements.txt            # Python dependencies
└── README.md

synopsis document - google docs - https://docs.google.com/document/d/1Pj0AelAJg-39uR1YTHZMawLKjTrKWL8VZ_Tz1FaMJEQ/edit?usp=sharing
                  - latex -overleaf-https://www.overleaf.com/project/6b34964d7b9ea764e1740532/share#5803bb27d06129bace1e117ee32a1aea938ae734c4dbdfef
