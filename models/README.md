# Trained Cyber Threat Detection Models

This folder contains trained machine learning and deep learning models and their preprocessing components.

## Implemented Models

### 1. Random Forest
Baseline machine learning model for binary cyber threat classification.

### 2. Artificial Neural Network (ANN)
Deep learning model for identifying suspicious network traffic.

### 3. Autoencoder
Extracts 32 compressed features from 121 preprocessed network traffic features.

### 4. Hybrid Autoencoder-ANN
Combines original preprocessed features and Autoencoder-learned features to create a 153-feature representation.

## Saved Model Files

- random_forest_model.pkl
- ann_model.keras
- autoencoder_model.keras
- feature_extractor.keras
- hybrid_model.keras

## Preprocessing Components

- threat_encoder.pkl
- threat_scaler.pkl
- dl_encoder.pkl
- dl_scaler.pkl

## Model Verification

Saved ANN, Autoencoder and Hybrid models were successfully loaded and verified.

## Best Hybrid Model Results

- Accuracy: 79.12%
- Precision: 92.79%
- Recall: 68.65%
- F1-Score: 78.91%

These results were obtained using the separate NSL-KDD test dataset.

## Future Development

- Adaptive threat detection
- Further model validation
- Application integration
