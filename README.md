# adversarially-robust-biometric-verification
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
 
#### Verification accuracy (higher is better)
 
| Samples | **ARBV** | Bimodal User Verification | CI2PFL | PPFL-AA | AuthFormer |
|---|---|---|---|---|---|
| 1,000 | **85%** | 78% | 79% | 80% | 81% |
| 2,000 | **87%** | 80% | 81% | 82% | 83% |
| 3,000 | **89%** | 82% | 83% | 84% | 85% |
| 4,000 | **91%** | 84% | 85% | 86% | 87% |
| 5,000 | **95%** | 86% | 87% | 88% | 89% |
 
ARBV outperforms every baseline at every sample size, and its lead grows as data increases.
 
#### Security and usability
 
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
 
