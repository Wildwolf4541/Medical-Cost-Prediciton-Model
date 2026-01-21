# Medical Cost Predictor — Neural Network

This project uses a deep neural network to predict medical insurance charges based on demographic and health features. The model includes feature engineering, robust preprocessing, and regression evaluation.

## Dataset
- Source: Kaggle / Medical Cost Personal Dataset
- Features: age, sex, bmi, children, smoker, region
- Target: charges

## Model
- Framework: TensorFlow / Keras
- Architecture: Dense neural network with ReLU activations
- Loss: MAE
- Metrics: MAE, RMSE, R²

## Results
- MAE: ~1,750
- RMSE: ~4,500
- R²: ~0.86

## How to Run
Open the notebook in Google Colab and run all cells:
1. Upload or load the dataset
2. Execute cells top-to-bottom
3. View training curves and evaluation plots

## Visuals
Includes:
- Actual vs Predicted plot
- Residual plot
- Training vs Validation MAE curve
