
# AI Decision Extraction System

### Comparative Machine Learning and Intelligent Decision Support

![Python](https://img.shields.io/badge/Python-Programming-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine_Learning-orange?logo=scikitlearn)
![AI](https://img.shields.io/badge/AI-Decision_Support-purple)
![RL](https://img.shields.io/badge/Reinforcement_Learning-Q--Learning-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![License](https://img.shields.io/badge/License-MIT-green)

**Author:** Kalkidan Debassu  
**University:** University of the District of Columbia  
**Course:** Advanced Algorithms for Data Science  
**Project Type:** Graduate-Level Artificial Intelligence Project  
**Year:** 2026

## Project Overview

The AI Decision Extraction System is an applied artificial intelligence project that transforms machine learning outputs into structured, interpretable decisions.

Rather than focusing exclusively on model training and prediction accuracy, the project investigates how different AI algorithms can support ranking, segmentation, classification, confidence assessment, and sequential decision-making.

The system integrates supervised learning, unsupervised learning, graph-based clustering, and reinforcement learning across four different problem domains.

![Repository Preview](artifacts/repository_preview.svg)

## Project Objectives

- Implement and compare multiple artificial intelligence algorithms.
- Transform raw model predictions into structured decision outputs.
- Evaluate predictive accuracy and computational complexity.
- Investigate scalability, interpretability, and algorithm suitability.
- Generate rankings, classifications, risk categories, and learned policies.

## System Architecture

```mermaid
flowchart TD
    A[Input Datasets] --> B[Preprocessing and Feature Analysis]
    B --> C[Machine Learning Algorithms]
    C --> D[K-Means]
    C --> E[Lambda-Connectedness]
    C --> F[Support Vector Machines]
    C --> G[Neural Networks]
    C --> H[Q-Learning]
    D --> I[Decision Extraction Layer]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J[Rankings and Top-K Selections]
    I --> K[Segments and Classification]
    I --> L[Confidence and Risk Categories]
    I --> M[Sequential Decision Policies]
```

## Datasets

| Dataset | Size | Application |
|---|---:|---|
| California Housing | 20,640 samples | Regression and market segmentation |
| Breast Cancer Wisconsin | 569 samples | Binary classification |
| MNIST | 70,000 available images | Multiclass digit classification |
| FrozenLake | 16 environment states | Reinforcement learning |

The MNIST comparative experiments use a subset of 12,000 samples to reduce computational requirements.

## Implemented Algorithms

### Supervised Learning

- Support Vector Classifier (SVC)
- Support Vector Regression (SVR)
- Multilayer Perceptron Classifier (MLP)
- Multilayer Perceptron Regressor (MLP)

### Unsupervised Learning

- K-Means clustering
- Lambda-connectedness graph clustering
- Principal Component Analysis

### Reinforcement Learning

- Tabular Q-learning
- Exploration and exploitation
- State-action value estimation
- Random policy baseline comparison

## Decision Extraction Layer

The decision extraction layer converts algorithm outputs into practical, interpretable information.

| Application | Decision Output |
|---|---|
| Housing Analysis | Ranked cities and affordability segments |
| Breast Cancer Analysis | Classification and model-confidence rankings |
| MNIST Classification | Most and least confident digit predictions |
| FrozenLake | Learned state-action policy |
| Graph-Based Clustering | Connected components and regional groupings |

Housing city names are approximated using nearest-major-city mapping from geographic coordinates.

The breast cancer analysis is an educational classification experiment and is not intended for clinical diagnosis.

## Model Evaluation

### California Housing Regression

| Model | RMSE | R² |
|---|---:|---:|
| Support Vector Regression | 0.5657 | 0.7558 |
| Neural Network | 0.5127 | 0.7994 |

The neural network achieved lower prediction error and higher explained variance in the recorded experiment.

### Breast Cancer Classification

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| SVM | 98.25% | 98.61% | 98.61% | 98.61% |
| Neural Network | 96.49% | 98.57% | 95.83% | 97.18% |

SVM achieved higher classification accuracy and F1 score in the evaluated split.

### MNIST Classification

| Model | Accuracy |
|---|---:|
| SVM | 96.54% |

### Clustering Results

| Dataset | Algorithm | Silhouette Score |
|---|---|---:|
| California Housing | K-Means | 0.3062 |
| California Housing | Lambda-connectedness | 0.3619 |
| Breast Cancer | K-Means | 0.3450 |

Lambda-connectedness identified 18 connected components in the housing experiment.

These results describe the notebook's recorded experiments and do not represent universal performance guarantees.

## Algorithm Complexity Analysis

The project examines computational trade-offs across:

- K-Means iterative centroid optimization.
- Kernel-based support vector machines.
- Neural network training and parameter optimization.
- Pairwise similarity and connected-component construction.
- Q-learning convergence and exploration.

The comparison considers runtime, scalability, interpretability, prediction performance, and suitability for different problem types.

## Key Engineering Contributions

- Implemented a comparative multi-algorithm AI framework.
- Developed graph-based clustering using similarity thresholds and connected components.
- Integrated supervised and unsupervised learning techniques.
- Implemented reinforcement learning in a stochastic environment.
- Developed structured decision extraction from model predictions.
- Applied statistical evaluation and computational complexity analysis.
- Generated interpretable rankings, confidence assessments, and policy outputs.

## Technology Stack

| Category | Technology |
|---|---|
| Programming | Python |
| Machine Learning | Scikit-learn |
| Neural Networks | Multilayer Perceptron |
| Reinforcement Learning | Gymnasium |
| Data Processing | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
| Development | Jupyter Notebook |
| Version Control | Git and GitHub |

## Repository Structure

```text
AI-Decision-Extraction-System/
├── artifacts/
├── data/
├── notebooks/
│   └── Advanced_DS_Final_Project_New.ipynb
├── src/
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

## Installation and Usage

### Clone the Repository

```bash
git clone https://github.com/kalina0817/AI-Decision-Extraction-System.git
cd AI-Decision-Extraction-System
```

### Create a Virtual Environment

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter

```bash
jupyter notebook
```

Open the following notebook and execute the cells sequentially:

```text
notebooks/Advanced_DS_Final_Project_New.ipynb
```

Some datasets are downloaded through scikit-learn and OpenML. An internet connection may be required during the initial execution.

## Limitations

- Model performance depends on dataset characteristics and preprocessing.
- The MNIST experiment uses a reduced dataset for computational efficiency.
- Graph-based clustering has substantial pairwise computational costs.
- Confidence scores should not be interpreted as guaranteed prediction correctness.
- The housing city mapping is approximate.
- Healthcare-related outputs require further independent validation and domain expertise.

## Future Work

- Improve graph scalability through approximate nearest-neighbor methods.
- Incorporate additional deep learning architectures.
- Improve confidence calibration and model explainability.
- Explore more complex reinforcement learning environments.
- Develop an interactive AI decision-support application.

## Project Notebook

[View the complete research and implementation notebook](notebooks/Advanced_DS_Final_Project_New.ipynb)

## License

This project is licensed under the MIT License.

## Author

**Kalkidan Debassu**

AI Engineer | M.S. in Computer Science

University of the District of Columbia

[GitHub Profile](https://github.com/kalina0817)
