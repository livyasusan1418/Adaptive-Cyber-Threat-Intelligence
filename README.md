# Adaptive Cyber Threat Intelligence Framework Using Hybrid Deep Learning Models

## Project Information

- Institution: CHRIST (Deemed to be University), Bangalore
- Programme: B.Tech CSE (AI & ML)
- Semester: 4
- Course: ADS481 - Capstone Project 1
- Academic Year: 2026-2027

## Team Members

- LIVYA SUSAN
- SHIJIN SHAJI

## Abstract

This project aims to develop an intelligent cybersecurity framework for detecting suspicious network traffic using machine learning and hybrid deep learning models.

The proposed model combines an Autoencoder and an Artificial Neural Network (ANN) to classify network traffic as normal or potentially malicious.

An adaptive threshold mechanism is proposed to improve threat detection while controlling false alarms.

## Problem Statement

Traditional intrusion detection systems may fail to detect changing cyber threats and may generate unnecessary alerts.

Our project investigates a hybrid deep learning approach to improve network intrusion detection.

## Objectives

- Detect potential cyber threats.
- Analyse and preprocess network traffic data.
- Implement Random Forest and ANN models.
- Develop a Hybrid Autoencoder-ANN model.
- Compare model performance.
- Develop an adaptive threat detection mechanism.
- Integrate Java, C, Python and DBMS.
- Develop a cybersecurity monitoring dashboard.

## Dataset

NSL-KDD Cybersecurity Benchmark Dataset

- Training benchmark records: 125,973
- Separate testing records: 22,544
- Original input features: 41
- Preprocessed features: 121
- Autoencoder features: 32
- Hybrid features: 153

## System Architecture

```mermaid
flowchart TD
    A[Network Traffic Data] --> B[Data Preprocessing]
    B --> C[Autoencoder Feature Extraction]
    B --> D[Original Features]
    C --> E[Hybrid Feature Fusion]
    D --> E
    E --> F[ANN Classifier]
    F --> G[Adaptive Decision - Proposed]
    G --> H[Database - Proposed]
    H --> I[Dashboard - Proposed]
```

## Technologies Used and Planned

| Technology | Purpose |
|---|---|
| Python | Machine learning and deep learning |
| Java | Client application and OOP |
| C | Threads and synchronization |
| SQLite | Database management |
| TensorFlow | Neural network implementation |
| Scikit-learn | Machine learning |
| Pandas | Data analysis |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Google Colab | Model development |
| GitHub | Version control |

## Experimental Results

Results on the separate NSL-KDD test dataset:

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Random Forest | 77.11% | 96.77% | 61.86% | 75.47% |
| ANN | 79.01% | 92.77% | 68.47% | 78.79% |
| Hybrid Autoencoder-ANN | 79.12% | 92.79% | 68.65% | 78.91% |

The hybrid model achieved the highest accuracy, recall and F1-score among the three evaluated models. Further validation is required.

## Research Contribution

Our project investigates the combination of 121 preprocessed features and 32 Autoencoder-learned features to produce a 153-feature hybrid representation.

An adaptive threshold mechanism is proposed as the next development stage.

## Current Project Progress

- [x] Dataset collection
- [x] Data cleaning
- [x] Statistical analysis
- [x] Data visualization
- [x] Data preprocessing
- [x] Random Forest implementation
- [x] ANN implementation
- [x] Autoencoder implementation
- [x] Hybrid feature fusion
- [x] Hybrid model training
- [x] Model evaluation
- [x] Model comparison
- [x] Saved model verification
- [ ] Adaptive threat detection
- [ ] Java integration
- [ ] C integration
- [ ] Database integration
- [ ] Cybersecurity dashboard
- [ ] Complete system testing
- [ ] Final documentation

## Limitations

- NSL-KDD is a historical benchmark dataset.
- The current implementation is an offline prototype.
- Improvement over the standard ANN is small.
- Further validation using modern datasets is required.

## Project Status

Review 1 - Initial Design and Prototype Development

## Academic Purpose

This repository is maintained for academic and research purposes as part of Capstone Project 1 at CHRIST (Deemed to be University).
