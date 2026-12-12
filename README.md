## Adversarial Robustness Mechanism for Safeguarding Biometric Verification Across Mobile Financial Applications

ARBV protects mobile banking biometric authentication from adversarial attacks using explainable-AI feature selection, a CNN-RNN noise discriminator, and privacy-preserving federated learning. Up to 98.7% accuracy in simulated attack scenarios.

**Problem:** Deep-learning face, fingerprint, and voice authentication in mobile banking can be fooled by adversarial attacks (tiny crafted perturbations), leading to unauthorized access and data theft.
 
**Solution:** A multimodal, privacy-preserving defense with three modules:
 
- **DAFS**: explainable-AI-guided feature selection that removes adversarial noise per input
- **DCND**: hybrid CNN + RNN with temporal attention that detects noise in real time
- **FAAL**: federated adversarial learning, so devices adapt to new attacks without sharing raw biometric data
 
### Architecture
 
```mermaid
flowchart LR
    A[Biometric Input<br/>Face · Fingerprint · Voice] --> B[Preprocessing &<br/>Feature Extraction]
    B --> C[DAFS<br/>Adversarial Feature Selector]
    C --> D[DCND<br/>CNN + RNN Noise Discriminator]
    D --> E[Fusion &<br/>Verification]
    E --> F{Allow / Deny}
    G[(FAAL<br/>Federated Adversarial Learning)] -. encrypted updates .-> C
    G -. encrypted updates .-> D
    F -. local training .-> G
```
 
### Core idea
 
```text
Attack:      z  = f(x + δ)                       # perturbed features
DAFS:        z' = z ⊙ m(x, δ)                    # mask out harmful features
Training:    min_θ  E[ max_‖δ‖≤ε  L(f_θ(x+δ), y) ]   # adversarial training
Federated:   θ ← θ − η · Σ (n_i / n) ∇L_i        # privacy-preserving aggregation
```
 
### Results
 
Legend (both charts): 🔵 **ARBV (proposed)** · ⚪ Bimodal User Verification · 🟠 CI2PFL · 🟢 PPFL-AA · 🟣 AuthFormer
 
#### Chart 1: Verification accuracy (%) as data grows (higher is better)
 
```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2563eb, #9ca3af, #fb923c, #22c55e, #a855f7"}}}}%%
xychart-beta
    title "Verification Accuracy (%) vs. Sample Size"
    x-axis "Sample size" ["1,000", "2,000", "3,000", "4,000", "5,000"]
    y-axis "Accuracy (%)" 75 --> 100
    line [85, 87, 89, 91, 95]
    line [78, 80, 82, 84, 86]
    line [79, 81, 83, 85, 87]
    line [80, 82, 84, 86, 88]
    line [81, 83, 85, 87, 89]
```
 
| Samples | 🔵 ARBV | ⚪ Bimodal | 🟠 CI2PFL | 🟢 PPFL-AA | 🟣 AuthFormer |
|---|---|---|---|---|---|
| 1,000 | **85%** | 78% | 79% | 80% | 81% |
| 2,000 | **87%** | 80% | 81% | 82% | 83% |
| 3,000 | **89%** | 82% | 83% | 84% | 85% |
| 4,000 | **91%** | 84% | 85% | 86% | 87% |
| 5,000 | **95%** | 86% | 87% | 88% | 89% |
 
#### Chart 2: Error rate (%) as data grows (lower is better)
 
Error rate = 100% − accuracy, calculated from the same values as Chart 1.
 
```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2563eb, #9ca3af, #fb923c, #22c55e, #a855f7"}}}}%%
xychart-beta
    title "Error Rate (%) vs. Sample Size"
    x-axis "Sample size" ["1,000", "2,000", "3,000", "4,000", "5,000"]
    y-axis "Error rate (%)" 0 --> 25
    line [15, 13, 11, 9, 5]
    line [22, 20, 18, 16, 14]
    line [21, 19, 17, 15, 13]
    line [20, 18, 16, 14, 12]
    line [19, 17, 15, 13, 11]
```
 
| Samples | 🔵 ARBV | ⚪ Bimodal | 🟠 CI2PFL | 🟢 PPFL-AA | 🟣 AuthFormer |
|---|---|---|---|---|---|
| 1,000 | **15%** | 22% | 21% | 20% | 19% |
| 2,000 | **13%** | 20% | 19% | 18% | 17% |
| 3,000 | **11%** | 18% | 17% | 16% | 15% |
| 4,000 | **9%** | 16% | 15% | 14% | 13% |
| 5,000 | **5%** | 14% | 13% | 12% | 11% |
 
At 5,000 samples, ARBV's error rate (5%) is less than half that of the best baseline (11%).
 
#### Security and usability summary
 
| Metric | ARBV | Baselines |
|---|---|---|
| FAR @ threshold 0.1 (lower is better) | **0.025** | 0.056 (Bimodal User Verification) |
| FRR @ threshold 0.5 (lower is better) | **5.0%** | > 9%, roughly 2x more false rejections |
 
The abstract reports up to **98.7%** accuracy under sophisticated attacks (simulated mobile financial scenarios).
Datasets: VoxCeleb and FVC2002
 
### Impact
 
🔐 Stronger fintech authentication · 🛡️ Privacy by design (data stays on-device) · ⚡ Real-time defense · 🔄 Continuous adaptation to new threats
 
`adversarial-robustness` `biometrics` `federated-learning` `explainable-ai` `mobile-banking-security`
  
--- 
<sub>© 2026 Udoy Sankar Saha. All rights reserved. This summary may not be copied, redistributed, or reused without written permission.</sub>
 
