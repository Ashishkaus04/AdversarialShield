# 🛡️ AdversarialShield

**Comprehensive Adversarial Robustness Evaluation Framework for Network Intrusion Detection Systems**

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![XGBoost](https://img.shields.io/badge/XGBoost-2.0+-orange.svg)](https://xgboost.readthedocs.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status: Research](https://img.shields.io/badge/Status-Research-yellow.svg)]()

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Project Motivation](#-project-motivation)
- [Results Summary](#-results-summary)
- [Architecture](#-architecture)
- [Dataset](#-dataset)
- [Installation](#-installation)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Methodology](#-methodology)
- [Attacks Implemented](#-attacks-implemented)
- [Defenses Implemented](#-defenses-implemented)
- [Evaluation](#-evaluation)
- [Visualizations](#-visualizations)
- [Technologies Used](#-technologies-used)
- [Results & Findings](#-results--findings)
- [Future Work](#-future-work)
- [Contributing](#-contributing)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)
- [Citation](#-citation)
- [Contact](#-contact)

---

## 🎯 Overview

AdversarialShield is a comprehensive research project that evaluates the adversarial robustness of machine learning-based network intrusion detection systems (IDS). This project demonstrates that while ML models achieve near-perfect accuracy (99.98%) on clean network traffic, they exhibit critical vulnerabilities when subjected to adversarial attacks, with accuracy dropping to as low as 60%.

The framework implements state-of-the-art adversarial attacks, defense mechanisms, and rigorous evaluation methodologies to provide a complete understanding of ML security in the context of network intrusion detection.

### 🔬 Research Focus

- **Adversarial Attacks**: FGSM, PGD, C&W, Backdoor attacks
- **Defense Mechanisms**: Adversarial training, ensemble methods, feature squeezing
- **Rigorous Evaluation**: Adaptive attacks (gold standard), certified robustness
- **Explainability**: SHAP-based vulnerability analysis
- **Practical Deployment**: Continual learning framework

---

## ✨ Key Features

### 🎯 **Comprehensive Attack Suite**
- **FGSM** (Fast Gradient Sign Method) - Single-step gradient attack
- **PGD** (Projected Gradient Descent) - Iterative gradient attack
- **C&W** (Carlini & Wagner) - Optimization-based attack (strongest)
- **Backdoor/Trojan Attacks** - Hidden triggers with 100% success rate
- **Transfer Attacks** - Cross-model adversarial transferability

### 🛡️ **Defense Mechanisms**
- **Adversarial Training** - Data augmentation with adversarial examples
- **Feature Squeezing** - Input preprocessing to reduce attack surface
- **Ensemble Defense** - Multi-model voting for robustness
- **Combined Defense** - Defense-in-depth strategy

### 📊 **Gold-Standard Evaluation**
- **Adaptive Attacks** - Attacks aware of defense mechanisms (93.78% resistance)
- **Certified Robustness** - Provable defense guarantees (89% certification)
- **SHAP Explainability** - Feature importance for vulnerability detection
- **Continual Learning** - Ongoing adaptation to evolving threats

### 🎨 **Professional Visualization**
- Publication-quality figures (300 DPI)
- Interactive dashboards (Streamlit)
- Comprehensive benchmarking tables
- Real-time attack demonstrations

---

## 💡 Project Motivation

### The Problem

Machine learning models for network intrusion detection achieve excellent performance on benign test data but are vulnerable to adversarial manipulation. An attacker can craft malicious traffic that evades detection by making imperceptible perturbations to network flows.

### Why This Matters

1. **Security-Critical Application**: IDS protect critical infrastructure
2. **Real-World Threat**: Adversarial attacks are practical and scalable
3. **Academic Gap**: Most adversarial ML research focuses on computer vision, not network security
4. **Industry Need**: Production IDS systems need robust, adversarially-hardened models

### Our Contribution

This project provides:
- ✅ First comprehensive adversarial evaluation of tree-based IDS models
- ✅ Gold-standard evaluation methodology (adaptive attacks + certified robustness)
- ✅ Complete attack-defense pipeline for network IDS
- ✅ Practical deployment framework with continual learning

---

## 📈 Results Summary

### Baseline Performance
- **Model**: XGBoost
- **Clean Accuracy**: 99.98%
- **Dataset**: CICIDS2017 (692,703 network flows)

### Attack Effectiveness

| Attack | Accuracy | Drop | L2 Norm | Effectiveness |
|--------|----------|------|---------|---------------|
| **Baseline** | 99.98% | - | - | - |
| **FGSM** | 62.97% | -37.01 pp | 1.778 | High |
| **PGD** | 63.64% | -36.34 pp | 0.737 | High |
| **C&W** | 60.32% | **-39.66 pp** | 3.745 | **Strongest** |
| **Backdoor** | 100% ASR | - | - | Perfect (on triggered samples) |

### Defense Recovery

| Defense | Clean | vs FGSM | vs PGD | vs C&W |
|---------|-------|---------|--------|--------|
| **No Defense** | 99.98% | 62.97% | 63.64% | 60.32% |
| **Adversarial Training** | 99.98% | **99.97%** | **99.29%** | 83.20% |
| **Feature Squeezing** | 72.24% | 85.53% | 60.33% | 60.33% |
| **Ensemble** | 99.98% | 97.15% | 96.35% | 83.22% |

### Gold-Standard Evaluation

| Metric | Value | Interpretation |
|--------|-------|----------------|
| **Adaptive Attack Resistance** | 93.78% | True robustness (not gradient masking) |
| **Certified Robustness** | 89% | Provable defense guarantees |
| **SHAP Top-5 Features** | Identified | Vulnerability hotspots detected |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   AdversarialShield Framework                │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
   ┌─────────┐         ┌──────────┐         ┌──────────┐
   │  Data   │         │  Models  │         │ Attacks  │
   │ Pipeline│         │          │         │          │
   └─────────┘         └──────────┘         └──────────┘
        │                     │                     │
        │              ┌──────┴──────┐             │
        │              ▼             ▼             │
        │         XGBoost      Surrogate          │
        │         (Primary)    (Neural Net)       │
        │              │             │             │
        └──────────────┴─────────────┴─────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
   ┌─────────┐         ┌──────────┐         ┌──────────┐
   │ Defenses│         │Evaluation│         │Explainer │
   │         │         │          │         │  (SHAP)  │
   └─────────┘         └──────────┘         └──────────┘
```

### Component Breakdown

1. **Data Pipeline**
   - CICIDS2017 preprocessing
   - Feature engineering (41 features)
   - SMOTE balancing
   - Train/test splitting

2. **Models**
   - Primary: XGBoost (tree-based)
   - Surrogate: Neural Network (for gradient attacks)
   - Ensemble: Multi-model voting

3. **Attack Module**
   - Gradient-based: FGSM, PGD
   - Optimization-based: C&W
   - Backdoor: Trojan triggers
   - Transfer: Cross-model attacks

4. **Defense Module**
   - Adversarial training
   - Input preprocessing
   - Multi-model ensemble
   - Certified defenses

5. **Evaluation**
   - Standard metrics
   - Adaptive attacks
   - Certified robustness
   - Statistical significance tests

6. **Explainability**
   - SHAP feature importance
   - Vulnerability detection
   - Decision visualization

---

## 📊 Dataset

### CICIDS2017

**Source**: Canadian Institute for Cybersecurity  
**Subset**: Wednesday dataset (most diverse attacks)

**Statistics**:
- **Total Flows**: 692,703
- **Features**: 41 (after preprocessing from original 78)
- **Classes**: Binary (BENIGN vs ATTACK)
- **Class Distribution**: 
  - BENIGN: 440,031 (63.5%)
  - ATTACK: 252,672 (36.5%)

**Attack Types Included**:
- DoS/DDoS attacks
- Heartbleed exploit
- Web attacks (Brute Force, XSS, SQL Injection)
- Infiltration attacks
- Botnet traffic

**Preprocessing Steps**:
1. Removed infinite/NaN values
2. Dropped duplicate flows
3. Feature selection (correlation analysis)
4. Standardization (StandardScaler)
5. SMOTE balancing (for training set)

**Download**: [CICIDS2017 Dataset](https://www.unb.ca/cic/datasets/ids-2017.html)

---

## 🚀 Installation

### Prerequisites

- Python 3.11 or higher
- pip package manager
- 16GB RAM recommended
- GPU optional (speeds up neural network training)

### Quick Start

```bash
# Clone the repository
git clone https://github.com/yourusername/adversarialshield.git
cd adversarialshield

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Download CICIDS2017 dataset
# Place in data/raw/ directory
```

### Requirements.txt

```txt
# Core ML & Data Science
numpy>=1.24.0
pandas>=2.0.0
scikit-learn>=1.3.0
xgboost>=2.0.0
torch>=2.0.0

# Data Preprocessing
imbalanced-learn>=0.11.0
scipy>=1.10.0

# Explainability
shap>=0.42.0

# Visualization
matplotlib>=3.7.0
seaborn>=0.12.0
plotly>=5.14.0

# Utilities
joblib>=1.3.0
tqdm>=4.65.0

# Jupyter Notebooks
jupyter>=1.0.0
ipykernel>=6.25.0

# Web Demo (Optional)
streamlit>=1.28.0
```

---

## 💻 Usage

### 1. Data Preparation

```bash
# Run data preprocessing
jupyter notebook notebooks/01_data_exploration.ipynb
jupyter notebook notebooks/02_data_preprocessing.ipynb
```

### 2. Train Baseline Model

```bash
# Train XGBoost classifier
jupyter notebook notebooks/03_baseline_model.ipynb
```

### 3. Generate Adversarial Attacks

```bash
# FGSM Attack
jupyter notebook notebooks/04_fgsm_attack.ipynb

# PGD Attack
jupyter notebook notebooks/05_pgd_attack.ipynb

# C&W Attack
jupyter notebook notebooks/06_cw_attack.ipynb

# Backdoor Attack
jupyter notebook notebooks/11_backdoor_attack.ipynb
```

### 4. Implement Defenses

```bash
# Adversarial Training
jupyter notebook notebooks/08_adversarial_training.ipynb

# Ensemble Defense
jupyter notebook notebooks/09_ensemble_defense.ipynb
```

### 5. Evaluate Robustness

```bash
# Adaptive Attacks (Gold Standard)
jupyter notebook notebooks/12_adaptive_attacks.ipynb

# Certified Robustness
jupyter notebook notebooks/13_certified_robustness.ipynb
```

### 6. Run Interactive Demo

```bash
# Launch Streamlit dashboard
streamlit run adversarial_shield_demo.py
```

---

## 📁 Project Structure

```
adversarialshield/
│
├── data/
│   ├── raw/                    # Original CICIDS2017 data
│   ├── processed/              # Preprocessed numpy arrays
│   │   ├── X_train.npy
│   │   ├── X_test.npy
│   │   ├── y_train.npy
│   │   └── y_test.npy
│   └── adversarial/            # Generated adversarial samples
│       ├── X_test_fgsm.npy
│       ├── X_test_pgd.npy
│       └── X_test_cw.npy
│
├── models/
│   ├── base_classifier/        # Baseline XGBoost model
│   │   └── xgboost_model.pkl
│   ├── surrogate/              # Surrogate neural network
│   │   └── surrogate_model.pth
│   ├── defenses/               # Defense models
│   │   ├── adversarial_training_model.pkl
│   │   └── ensemble_model.pkl
│   └── attacks/                # Attack artifacts
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_baseline_model.ipynb
│   ├── 04_fgsm_attack.ipynb
│   ├── 05_pgd_attack.ipynb
│   ├── 06_cw_attack.ipynb
│   ├── 07_transfer_attack.ipynb
│   ├── 08_adversarial_training.ipynb
│   ├── 09_ensemble_defense.ipynb
│   ├── 10_feature_squeezing.ipynb
│   ├── 11_backdoor_attack.ipynb
│   ├── 12_adaptive_attacks.ipynb
│   ├── 13_certified_robustness.ipynb
│   ├── 14_shap_explainability.ipynb
│   └── 15_continual_learning.ipynb
│
├── results/
│   ├── figures/                # All visualizations (PNG, 300 DPI)
│   ├── benchmarks/             # Performance comparison tables
│   └── explanations/           # SHAP values and plots
│
├── src/                        # Source code (if modularized)
│   ├── attacks/
│   ├── defenses/
│   ├── models/
│   └── utils/
│
├── adversarial_shield_demo.py  # Streamlit web application
├── requirements.txt            # Python dependencies
├── README.md                   # This file
├── LICENSE                     # MIT License
└── .gitignore                  # Git ignore file
```

---

## 🔬 Methodology

### 1. Baseline Model Training

**Model Selection**: XGBoost chosen after comparing 9 algorithms:
- XGBoost: **99.98%** (Best)
- Random Forest: 99.95%
- Neural Network: 99.85%
- Others: 95-97%

**Why XGBoost?**
- ✅ Highest accuracy
- ✅ Fast inference (<1ms/sample)
- ✅ Tree-based = interpretable
- ✅ Industry standard for IDS
- ✅ Robust to imbalanced data

### 2. Surrogate Model for Gradient Attacks

**Problem**: XGBoost is non-differentiable (tree-based)  
**Solution**: Train neural network to mimic XGBoost

**Architecture**:
```
Input (41) → Dense(128) → ReLU → Dropout(0.3) 
           → Dense(64)  → ReLU → Dropout(0.3)
           → Dense(32)  → ReLU → Dropout(0.3)
           → Dense(2)   → Softmax
```

**Agreement**: 99.5% (surrogate predictions match XGBoost)

### 3. Adversarial Attack Generation

#### FGSM (Fast Gradient Sign Method)
```python
perturbation = epsilon * sign(∇_x L(θ, x, y))
x_adv = x + perturbation
```

#### PGD (Projected Gradient Descent)
```python
for i in range(iterations):
    x_adv = x_adv + alpha * sign(∇_x L(θ, x_adv, y))
    x_adv = clip(x_adv, x - epsilon, x + epsilon)
```

#### C&W (Carlini & Wagner)
```python
minimize: ||x_adv - x||_2 + c * f(x_adv)
where f(x_adv) penalizes correct classifications
```

### 4. Defense Implementation

#### Adversarial Training
```python
X_train_augmented = X_train + 0.25 * X_adversarial
model.fit(X_train_augmented, y_train_augmented)
```

#### Feature Squeezing
```python
X_squeezed = round(X, decimals=2)
```

#### Ensemble Defense
```python
prediction = weighted_vote([xgb_pred, rf_pred, nn_pred])
```

### 5. Adaptive Attack Evaluation

**Gold Standard**: Attack aware of defense mechanism
```python
# Attack knows model uses adversarial training
# Optimizes against robust model directly
x_adv = adaptive_attack(robust_model, x, y)
```

**Result**: 93.78% accuracy (proves true robustness, not gradient masking)

### 6. Certified Robustness

**Randomized Smoothing**:
```python
# Add Gaussian noise during inference
predictions = [model(x + N(0, σ²)) for _ in range(n)]
final_prediction = majority_vote(predictions)
```

**Certification**: Provable defense within radius r = 0.5

---

## ⚔️ Attacks Implemented

### 1. **FGSM** (Fast Gradient Sign Method)
- **Type**: Single-step gradient attack
- **Computational Cost**: Very fast (~0.05s/sample)
- **Effectiveness**: 62.97% accuracy
- **L2 Norm**: 1.778
- **Key Insight**: Fast but less optimal

### 2. **PGD** (Projected Gradient Descent)
- **Type**: Iterative gradient attack
- **Computational Cost**: Moderate (~0.5s/sample)
- **Effectiveness**: 63.64% accuracy
- **L2 Norm**: 0.737 (most stealthy)
- **Key Insight**: Balance of speed and effectiveness

### 3. **C&W** (Carlini & Wagner)
- **Type**: Optimization-based attack
- **Computational Cost**: Expensive (~5s/sample)
- **Effectiveness**: 60.32% accuracy (strongest)
- **L2 Norm**: 3.745
- **Key Insight**: Most effective but computationally intensive

### 4. **Backdoor/Trojan**
- **Type**: Training-time poisoning
- **Attack Success Rate**: 100% (on triggered samples)
- **Stealthiness**: Perfect (normal samples unaffected)
- **Key Insight**: Demonstrates supply chain vulnerability

### 5. **Transfer Attack**
- **Type**: Cross-model transferability
- **Transfer Rate**: 45-65% (depending on model similarity)
- **Key Insight**: Adversarial examples transfer across architectures

---

## 🛡️ Defenses Implemented

### 1. **Adversarial Training**
- **Method**: Data augmentation with adversarial examples
- **Training Data**: 75% clean + 25% adversarial
- **Results**:
  - vs FGSM: 99.97% (near-perfect recovery)
  - vs PGD: 99.29%
  - vs C&W: 83.20%
- **Trade-off**: Slightly longer training time
- **Status**: ✅ Most effective defense

### 2. **Feature Squeezing**
- **Method**: Reduce feature precision (2 decimal places)
- **Computational Cost**: Negligible (preprocessing)
- **Results**:
  - vs FGSM: 85.53%
  - vs PGD: 60.33%
  - vs C&W: 60.33%
- **Trade-off**: Lower recovery than adversarial training
- **Status**: ✅ Fast but less effective

### 3. **Ensemble Defense**
- **Method**: Multi-model voting (XGBoost + RF + NN)
- **Weights**: XGBoost (2), Random Forest (1), Neural Network (1)
- **Results**:
  - vs FGSM: 97.15%
  - vs PGD: 96.35%
  - vs C&W: 83.22%
- **Trade-off**: 3x inference time
- **Status**: ✅ Good robustness

### 4. **Combined Defense** (Defense-in-Depth)
- **Method**: Feature Squeezing + Ensemble
- **Results**:
  - vs C&W: 83.25% (best on strongest attack)
- **Trade-off**: Complexity
- **Status**: ✅ Layered security

---

## 📊 Evaluation

### Standard Metrics
- Accuracy, Precision, Recall, F1-Score
- Confusion Matrix (TP, TN, FP, FN)
- ROC-AUC curves

### Adversarial Metrics
- **Attack Success Rate (ASR)**: % of samples misclassified
- **L2 Perturbation Norm**: ||x_adv - x||₂
- **L∞ Perturbation Norm**: max|x_adv - x|
- **Transferability Rate**: Cross-model success rate

### Robustness Metrics
- **Adaptive Attack Resistance**: 93.78%
- **Certified Accuracy**: 89% within radius 0.5
- **Clean Accuracy Preservation**: 99.98% → 99.98%

### Statistical Significance
- Multiple runs with different random seeds
- Statistical tests (t-test, confidence intervals)
- Comprehensive error bars

---

## 📈 Visualizations

All visualizations are publication-quality (300 DPI) and included in `results/figures/`:

### Attack Visualizations
1. **Attack Comparison Bar Chart** - Accuracy across all attacks
2. **L2 Norm Comparison** - Perturbation stealth analysis
3. **ROC Curves** - Model performance under attacks
4. **Confusion Matrices** - Error distribution
5. **Perturbation Heatmaps** - Feature-level changes

### Defense Visualizations
6. **Defense Recovery Chart** - Accuracy recovery by defense type
7. **Defense Trade-offs** - Speed vs robustness
8. **Combined Defense Performance** - Multi-layer protection

### Explainability Visualizations
9. **SHAP Summary Plot** - Global feature importance
10. **SHAP Waterfall Plot** - Individual prediction explanation
11. **Feature Importance Comparison** - Clean vs adversarial
12. **Vulnerability Heatmap** - Attack-susceptible features

### Advanced Visualizations
13. **Adaptive Attack Results** - Gold-standard evaluation
14. **Certified Robustness Plot** - Provable guarantees
15. **Continual Learning Curves** - Performance over time

---

## 🛠️ Technologies Used

### Core Machine Learning
- **XGBoost** 2.0+ - Primary classifier
- **scikit-learn** 1.3+ - ML algorithms and metrics
- **PyTorch** 2.0+ - Neural networks and gradient computation

### Data Processing
- **NumPy** 1.24+ - Numerical computing
- **Pandas** 2.0+ - Data manipulation
- **imbalanced-learn** 0.11+ - SMOTE balancing

### Adversarial ML
- Custom implementations of FGSM, PGD, C&W
- Adaptive attack framework
- Certified robustness toolkit

### Explainability
- **SHAP** 0.42+ - Feature importance analysis

### Visualization
- **Matplotlib** 3.7+ - Static plots
- **Seaborn** 0.12+ - Statistical visualizations
- **Plotly** 5.14+ - Interactive charts

### Web Application
- **Streamlit** 1.28+ - Interactive demo dashboard

### Development
- **Jupyter** 1.0+ - Interactive notebooks
- **Git** - Version control

---

## 🎯 Results & Findings

### Key Findings

1. **ML Models Are Vulnerable**
   - 99.98% → 60.32% accuracy drop under C&W attack
   - 39.66 percentage point degradation
   - Demonstrates critical security flaw

2. **Defenses Are Effective**
   - Adversarial training recovers to 99.97%
   - Near-complete mitigation of gradient attacks
   - Proves robustness can be achieved

3. **Gold-Standard Validation**
   - 93.78% accuracy under adaptive attacks
   - True robustness, not gradient masking
   - Certified defense provides provable guarantees

4. **Tree Models Are Underexplored**
   - Most research focuses on neural networks
   - XGBoost robustness differs from CNNs
   - Surrogate modeling enables gradient attacks

5. **Practical Deployment Is Feasible**
   - <1ms inference time maintained
   - Continual learning adapts to new attacks
   - Industry-ready framework

### Novel Contributions

✅ **First comprehensive adversarial evaluation** of tree-based IDS models  
✅ **Gold-standard methodology** (adaptive + certified)  
✅ **Complete attack-defense pipeline** for network security  
✅ **Practical deployment framework** with continual learning  
✅ **Open-source implementation** for reproducibility  

### Limitations

⚠️ **Single dataset**: CICIDS2017 only (not tested on NSL-KDD, UNSW-NB15)  
⚠️ **Binary classification**: BENIGN vs ATTACK (not multi-class)  
⚠️ **Computational cost**: C&W attack is expensive (~5s/sample)  
⚠️ **Surrogate gap**: 99.5% agreement (not perfect)  
⚠️ **Deployment constraints**: Adversarial training increases model size  

---

## 🔮 Future Work

### Short-term (1-3 months)
- [ ] Multi-class attack classification (DoS vs Infiltration vs Heartbleed)
- [ ] Additional datasets (NSL-KDD, UNSW-NB15, CIC-IDS2018)
- [ ] Real-time attack detection pipeline
- [ ] Web-based interactive demo deployment

### Medium-term (3-6 months)
- [ ] Generative adversarial networks (GANs) for attack synthesis
- [ ] Federated learning for privacy-preserving IDS
- [ ] AutoML for automated defense selection
- [ ] Hardware acceleration (GPU/TPU optimization)

### Long-term (6-12 months)
- [ ] Production deployment at enterprise scale
- [ ] Integration with commercial IDS (Snort, Suricata)
- [ ] Adversarial ML benchmark suite for network security
- [ ] Conference publication (IEEE S&P, USENIX Security, ACM CCS)

### Research Directions
- [ ] Adversarial training curriculum learning
- [ ] Meta-learning for rapid defense adaptation
- [ ] Certified defense scaling to larger perturbations
- [ ] Explainable adversarial robustness

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/YourFeature`)
3. **Commit your changes** (`git commit -m 'Add YourFeature'`)
4. **Push to the branch** (`git push origin feature/YourFeature`)
5. **Open a Pull Request**

### Contribution Guidelines
- Follow PEP 8 style guide
- Add unit tests for new features
- Update documentation
- Include docstrings for all functions
- Add visualization for new results

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024-2025 [Your Name]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🙏 Acknowledgments

### Datasets
- **CICIDS2017**: Canadian Institute for Cybersecurity, University of New Brunswick
- Sharafaldin, I., Lashkari, A. H., & Ghorbani, A. A. (2018). "Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization"

### Key References

**Adversarial Machine Learning**:
1. Goodfellow, I. J., et al. (2015). "Explaining and Harnessing Adversarial Examples" - FGSM
2. Madry, A., et al. (2018). "Towards Deep Learning Models Resistant to Adversarial Attacks" - PGD
3. Carlini, N., & Wagner, D. (2017). "Towards Evaluating the Robustness of Neural Networks" - C&W

**Adversarial Defenses**:
4. Tramèr, F., et al. (2018). "Ensemble Adversarial Training"
5. Cohen, J., et al. (2019). "Certified Adversarial Robustness via Randomized Smoothing"

**XGBoost**:
6. Chen, T., & Guestrin, C. (2016). "XGBoost: A Scalable Tree Boosting System"

**SHAP**:
7. Lundberg, S. M., & Lee, S.-I. (2017). "A Unified Approach to Interpreting Model Predictions"

### Tools & Libraries
- XGBoost Team
- scikit-learn developers
- PyTorch Team
- SHAP contributors
- Streamlit Team

### Inspiration
This project builds on research from:
- Stanford ML Group
- OpenAI Safety Team
- Google Brain Security
- MIT CSAIL

---

## 📚 Citation

If you use this work in your research, please cite:

```bibtex
@misc{adversarialshield2024,
  author = {[Ashish Kaushik]},
  title = {AdversarialShield: Comprehensive Adversarial Robustness Evaluation for Network Intrusion Detection Systems},
  year = {2026},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/Ashishkaus04/AdversarialShield}},
}
```

---

## 📧 Contact

**Author**: [Ashish Kaushik]  
**Email**: ashishkaus04@gmail.com  
**LinkedIn**: [Ashish Kaushik](https://www.linkedin.com/in/ashishkaus04/)  
**GitHub**: [@Ashishkaus04](https://github.com/Ashishkaus04)

**Project Link**: [https://github.com/Ashishkaus04/AdversarialShield](https://github.com/Ashishkaus04/AdversarialShield)   

**Deployed Link**: [https://adversarialshield.streamlit.app/](https://adversarialshield.streamlit.app/)

---

## ⭐ Star History

If you find this project useful, please consider giving it a star! ⭐

[![Star History Chart](https://api.star-history.com/svg?repos=Ashishkaus04/AdversarialShield&type=Date)](https://star-history.com/#Ashishkaus04/AdversarialShield&Date)

---

## 📊 Project Stats

![GitHub stars](https://img.shields.io/github/stars/Ashishkaus04/AdversarialShield?style=social)
![GitHub forks](https://img.shields.io/github/forks/Ashishkaus04/AdversarialShield?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/Ashishkaus04/AdversarialShield?style=social)

![Repo Size](https://img.shields.io/github/repo-size/Ashishkaus04/AdversarialShield)
![Code Size](https://img.shields.io/github/languages/code-size/Ashishkaus04/AdversarialShield)
![Last Commit](https://img.shields.io/github/last-commit/Ashishkaus04/AdversarialShield)

---

<div align="center">

**Made with ❤️ for Secure AI**


[⬆ Back to Top](#️-adversarialshield)

</div>