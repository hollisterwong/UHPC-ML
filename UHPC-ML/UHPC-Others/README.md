# UHPC Compressive Strength Prediction

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Paper](https://img.shields.io/badge/Paper-Under%20Review-orange.svg)]()

A comprehensive machine learning framework for predicting **Ultra-High Performance Concrete (UHPC)** compressive strength using CatBoost with Boruta feature selection.

---

## Overview

This repository contains the implementation code for the paper:

> **"Explainable Machine Learning for UHPC Compressive Strength Prediction: A Comprehensive Benchmarking Study"**

Ultra-High Performance Concrete (UHPC) represents a significant advancement in construction materials, offering compressive strengths exceeding 150 MPa. However, optimizing UHPC mixture design requires extensive experimental iterations due to the complex interactions among numerous constituent materials. This framework provides a data-driven approach to accelerate the design process.

### Key Features

- **20 Machine Learning Algorithms** benchmarked across 7 categories
- **Domain-Informed Feature Engineering** with 6 physically meaningful composite variables
- **Boruta Feature Selection** for identifying statistically relevant predictors
- **Multi-perspective Interpretability** using SHAP, ALE, Permutation Importance, and LIME
- **Comprehensive Uncertainty Quantification** achieving 3.45% prediction uncertainty
- **External Validation** on 810 independent samples demonstrating cross-dataset generalization
- **User-friendly GUI** for practical strength prediction

### Model Performance

| Metric | Internal Test | External Validation |
|--------|--------------|---------------------|
| R² | 0.8979 ± 0.0239 | 0.5923 |
| RMSE | 10.58 ± 1.45 MPa | 25.68 MPa |
| MAE | 6.54 ± 0.77 MPa | 22.46 MPa |
| MAPE | 5.32% | 23.41% |

---

## Repository Structure

```
UHPC-Strength-Prediction/
├── README.md
├── requirements.txt
├── data/
│   └── uhpc_compressive_strength_1.csv
├── src/
│   ├── uhpc_prediction_catboost_boruta.py    # Main prediction model
│   └── uhpc_predictor_gui.py                  # GUI application
├── results/
│   └── (generated after running)
└── docs/
    └── (coming soon)
```

---

## Installation

### Prerequisites

- Python 3.10 or higher
- pip package manager

### Setup

1. Clone the repository:
```bash
git clone https://github.com/your-username/UHPC-Strength-Prediction.git
cd UHPC-Strength-Prediction
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

### Dependencies

```
numpy>=1.21.0
pandas>=1.3.0
scikit-learn>=1.0.0
catboost>=1.2.0
boruta>=0.3
customtkinter>=5.0.0
scipy>=1.7.0
```

---

## Usage

### Command Line Prediction

Run the main prediction script:

```bash
python src/uhpc_prediction_catboost_boruta.py
```

This will:
1. Load and preprocess the UHPC dataset
2. Perform feature engineering (6 composite features)
3. Execute Boruta feature selection
4. Train the CatBoost model
5. Evaluate performance with cross-validation
6. Save results to the `results/` directory

### Graphical User Interface

Launch the GUI application:

```bash
python src/uhpc_predictor_gui.py
```

The GUI allows you to:
- Input 17 mixture design parameters
- Get real-time strength predictions
- Load example UHPC mixtures
- Export prediction results

---

## Input Parameters

The model accepts the following input features:

| Parameter | Description | Unit | Typical Range |
|-----------|-------------|------|---------------|
| C | Cement | kg/m³ | 317 - 1277 |
| SF | Silica Fume | kg/m³ | 0 - 391 |
| QP | Quartz Powder | kg/m³ | 0 - 363 |
| FA | Fly Ash | kg/m³ | 0 - 475 |
| SL | Slag | kg/m³ | 0 - 475 |
| MK | Metakaolin | kg/m³ | 0 - 211 |
| S | Sand | kg/m³ | 0 - 1503 |
| QS | Quartz Sand | kg/m³ | 0 - 1170 |
| W | Water | kg/m³ | 141 - 286 |
| SP | Superplasticizer | kg/m³ | 8 - 96 |
| Age | Curing Age | days | 1 - 360 |
| L | Fiber Length | mm | 0 - 54 |
| D | Fiber Diameter | mm | 0 - 0.9 |
| BV | Basalt Fiber Volume | % | 0 - 3 |
| PPV | Polypropylene Fiber Volume | % | 0 - 3 |
| GV | Glass Fiber Volume | % | 0 - 3 |
| SSV | Steel Fiber Volume | % | 0 - 8 |

### Engineered Features

The model automatically generates 6 additional features:

| Feature | Formula | Physical Significance |
|---------|---------|----------------------|
| W/C ratio | W / C | Water-cement ratio |
| Total Binder | C + SF + FA + SL + MK | Total cementitious content |
| Total Fiber | BV + PPV + GV + SSV | Volumetric fiber content |
| SF/C ratio | SF / C | Silica fume dosage ratio |
| W/B ratio | W / Total Binder | Water-binder ratio |
| Fiber Aspect Ratio | L / D | Fiber geometry parameter |

---

## Output Files

After running the prediction script, the following files are generated:

| File | Description |
|------|-------------|
| `uhpc_predictions_boruta.csv` | Predicted vs actual values with error metrics |
| `uhpc_metrics_boruta.csv` | Comprehensive evaluation metrics |
| `uhpc_feature_importance_boruta.csv` | Feature importance rankings |
| `uhpc_boruta_selection.csv` | Boruta feature selection results |
| `uhpc_selected_features.txt` | List of selected features |

---

## Code Availability

### Currently Available

- ✅ **CatBoost + Boruta Prediction Model** (`uhpc_prediction_catboost_boruta.py`)
- ✅ **GUI Application** (`uhpc_predictor_gui.py`)
- ✅ **Training Dataset** (`uhpc_compressive_strength_1.csv`)

### Coming Soon

The following components will be released upon paper acceptance:

- ⏳ Complete benchmarking code for all 20 ML algorithms
- ⏳ Statistical validation scripts (frequentist & Bayesian analysis)
- ⏳ SHAP, ALE, Permutation Importance, and LIME interpretability analysis
- ⏳ External validation pipeline
- ⏳ Uncertainty quantification module
- ⏳ Visualization scripts for all figures
- ⏳ Hyperparameter optimization configurations

### Code Request

For researchers requiring access to specific components before the full release, please contact the author:

📧 **Email**: hollisterwong@gmail.com

Please include:
- Your institutional affiliation
- Research purpose
- Specific code components needed

We aim to respond within 5 business days.

---

## Citation

If you find this work useful for your research, please cite our paper (citation details will be updated upon publication).

---

## Dataset

The primary dataset contains **863 experimental observations** compiled from peer-reviewed literature. The dataset includes:

- Diverse fiber types: Steel, Basalt, Glass, Polypropylene
- Comprehensive mixture parameters
- Compressive strength range: 40.4 - 228.7 MPa

**Data Source**: [Kashem, A. (2023). Ultra-High-Performance Concrete (UHPC). Mendeley Data.](https://doi.org/10.17632/85R7BH4ZSZ.1)

---

## Experimental Environment

All experiments were conducted on:

| Component | Specification |
|-----------|--------------|
| CPU | Intel Core Ultra 9 285H |
| GPU | NVIDIA GeForce RTX 5050 (8GB) |
| RAM | 64 GB |
| OS | Windows 11 |
| Python | 3.13 |
| scikit-learn | 1.6.1 |
| CatBoost | 1.2.8 |

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

We thank the authors of the original UHPC dataset for making their data publicly available.

---

## Contact

For questions, suggestions, or collaboration opportunities:

📧 **Email**: hollisterwong@gmail.com

---

## Changelog

### v1.0.0 (2025-XX-XX)
- Initial release
- CatBoost + Boruta prediction model
- GUI application
- Training dataset

### Planned Updates
- v1.1.0: Full benchmarking code release (upon paper acceptance)
- v1.2.0: Interpretability analysis modules
- v1.3.0: External validation and uncertainty quantification scripts

---

<p align="center">
  <i>If you find any bugs or have suggestions, please open an issue or submit a pull request.</i>
</p>
