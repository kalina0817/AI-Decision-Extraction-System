
# AI Decision Extraction System

### Comparative Machine Learning and Intelligent Decision Support

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

## Overview

The AI Decision Extraction System is an applied artificial intelligence research project that investigates how machine learning outputs can be transformed into structured, interpretable decisions.

The framework integrates supervised learning, unsupervised learning, graph-based clustering, neural networks, and reinforcement learning across four experimental domains.

The research examines predictive performance, algorithm suitability, computational complexity, and the practical interpretation of model outputs.

## Problem Statement

Machine learning models generate predictions, classifications, probabilities, and numerical estimates. However, these outputs do not always translate directly into useful decisions.

The AI Decision Extraction System addresses this gap by investigating how algorithm outputs can support structured rankings, segmentation, confidence assessment, and sequential decision-making.

## Research Objectives

- Implement and compare multiple machine learning algorithms.
- Transform predictive outputs into structured decisions.
- Evaluate classification, regression, and clustering performance.
- Investigate computational complexity and algorithm scalability.
- Examine prediction confidence and model behavior.
- Generate learned decision policies through reinforcement learning.

## System Architecture

```text
                    Input Datasets
                          |
                  Data Preprocessing
                          |
     +--------------------+--------------------+
     |                    |                    |
 Supervised           Unsupervised       Reinforcement
  Learning              Learning           Learning
     |                    |                    |
 SVM / SVR             K-Means            Q-Learning
 Neural Networks     Graph Clustering          |
     |                    |                    |
     +--------------------+--------------------+
                          |
                   Model Outputs
                          |
               Decision Extraction
                          |
     +----------+---------+---------+----------+
     |          |                   |          |
  Rankings  Segmentation      Classification Policy
                               & Confidence
                          |
                Performance Evaluation
```

This conceptual architecture illustrates the experimental workflow from data processing and algorithm selection to structured decision outputs and evaluation.

## Experimental Datasets

| Dataset | Size | Application |
|---|---:|---|
| California Housing | 20,640 samples | Regression and housing segmentation |
| Breast Cancer Wisconsin | 569 samples | Binary classification |
| MNIST | 70,000 available images | Multiclass image classification |
| FrozenLake | 16 environment states | Sequential decision-making |

The MNIST comparison uses a subset of 12,000 samples to reduce computational requirements.

## Research Methodology

### 1. Supervised Learning

Supervised learning algorithms are implemented for classification and regression tasks.

- Support Vector Classifier (SVC)
- Support Vector Regression (SVR)
- Multilayer Perceptron Classifier (MLP)
- Multilayer Perceptron Regressor (MLP)

The experiments evaluate predictive accuracy, regression error, classification performance, and confidence-based decision outputs.

### 2. Unsupervised Learning

Unsupervised learning methods are used to identify patterns and group related observations.

- K-Means clustering
- Lambda-connectedness graph clustering
- Principal Component Analysis (PCA)

Graph-based clustering investigates relationships between observations through similarity thresholds and connected components.

### 3. Reinforcement Learning

Tabular Q-learning is implemented in the FrozenLake environment to investigate sequential decision-making.

The experiment considers:

- State-action value estimation.
- Exploration and exploitation.
- Policy learning.
- Comparison against a random policy baseline.

### 4. Decision Extraction

The decision extraction process converts model outputs into structured information.

| Application | Decision Output |
|---|---|
| Housing Regression | Ranked housing estimates and approximate city rankings |
| Housing Clustering | Housing segments and regional groupings |
| Breast Cancer Classification | Predicted classes and confidence rankings |
| MNIST Classification | High-confidence and low-confidence digit predictions |
| Graph-Based Clustering | Connected components |
| FrozenLake | Learned state-action policy |

Housing city labels are approximated through geographic mapping to nearby major cities.

The breast cancer experiment is intended for educational machine learning research and is not a clinical diagnostic system.

## Experimental Results

### California Housing Regression

| Model | RMSE | R² |
|---|---:|---:|
| Support Vector Regression | 0.5657 | 0.7558 |
| Neural Network | **0.5127** | **0.7994** |

The neural network achieved lower prediction error and higher explained variance in the recorded experiment.

### Breast Cancer Classification

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Support Vector Machine | **98.25%** | **98.61%** | **98.61%** | **98.61%** |
| Neural Network | 96.49% | 98.57% | 95.83% | 97.18% |

The Support Vector Machine achieved higher classification accuracy and F1 score on the evaluated data split.

### MNIST Digit Classification

| Model | Accuracy |
|---|---:|
| Support Vector Machine | **96.54%** |

The recorded experiment demonstrates the classification performance of SVM on the selected MNIST subset.

### Clustering Evaluation

| Dataset | Algorithm | Silhouette Score |
|---|---|---:|
| California Housing | K-Means | 0.3062 |
| California Housing | Lambda-connectedness | **0.3619** |
| Breast Cancer Wisconsin | K-Means | 0.3450 |

Lambda-connectedness identified 18 connected components in the housing experiment.

### Results Interpretation

The experimental findings illustrate that algorithm performance depends on the task, dataset, and evaluation criteria.

- Neural networks achieved stronger regression performance in the housing experiment.
- Support Vector Machines achieved stronger classification performance in the breast cancer experiment.
- Lambda-connectedness achieved a higher silhouette score than K-Means in the recorded housing clustering experiment.

These results are specific to the recorded experiments and should not be interpreted as universal algorithm performance guarantees.

## Algorithm Complexity Analysis

The research investigates computational trade-offs across the implemented algorithms.

| Algorithm | Computational Consideration |
|---|---|
| K-Means | Iterative centroid optimization |
| Support Vector Machines | Kernel-based computation and training scalability |
| Neural Networks | Parameter optimization and training complexity |
| Graph-Based Clustering | Pairwise similarity computation and connected components |
| Q-Learning | Exploration requirements and policy convergence |

The analysis considers computational cost, scalability, predictive performance, interpretability, and suitability for different problem domains.

## Research Contributions

- Developed a comparative multi-algorithm AI framework.
- Implemented supervised and unsupervised learning across multiple experimental datasets.
- Investigated graph-based clustering using similarity thresholds and connected components.
- Applied reinforcement learning to sequential decision-making.
- Converted predictive outputs into rankings, confidence assessments, segments, and learned policies.
- Evaluated algorithm performance using task-specific metrics.
- Examined computational complexity and algorithm suitability.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| Neural Networks | Multilayer Perceptron |
| Reinforcement Learning | Gymnasium |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Development Environment | Jupyter Notebook |
| Version Control | Git, GitHub |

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

## Installation and Reproduction

### 1. Clone the Repository

```bash
git clone https://github.com/kalina0817/AI-Decision-Extraction-System.git
cd AI-Decision-Extraction-System
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

For macOS or Linux:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the following notebook:

```text
notebooks/Advanced_DS_Final_Project_New.ipynb
```

Execute the notebook cells sequentially to reproduce the experimental workflow.

An internet connection may be required to download datasets during the initial execution.

## Research Limitations

| Dimension | Limitation |
|---|---|
| Dataset Dependency | Model performance depends on dataset characteristics and preprocessing. |
| Computational Scalability | Graph-based clustering involves substantial pairwise computational costs. |
| Sample Size | The MNIST experiment uses a reduced dataset. |
| Confidence Interpretation | Prediction confidence does not guarantee correctness. |
| Geographic Interpretation | Housing city mapping is approximate. |
| Domain Validation | Healthcare-related predictions require independent validation and domain expertise. |

## Future Research Directions

- Investigate scalable graph-based clustering techniques.
- Incorporate additional deep learning architectures.
- Improve prediction confidence calibration.
- Explore model explainability techniques.
- Evaluate more complex reinforcement learning environments.
- Conduct additional experiments across independent datasets.
- Develop an interactive intelligent decision-support application.

## Research Areas

- Artificial Intelligence
- Applied Machine Learning
- Intelligent Decision Support
- Graph-Based Clustering
- Neural Networks
- Reinforcement Learning
- Predictive Analytics
- Computational Complexity

## Project Notebook

[View the complete research implementation and experimental results](notebooks/Advanced_DS_Final_Project_New.ipynb)

## License

This project is distributed under the [MIT License](LICENSE).

## Author

**Kalkidan Debassu**

M.S. in Computer Science  
University of the District of Columbia

[GitHub](https://github.com/kalina0817) | [LinkedIn](https://www.linkedin.com/in/kalkidandebassu/)
