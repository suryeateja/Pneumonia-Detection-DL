# Pneumonia-Detection-DL
Deep Learning-Based Pneumonia Detection using ResNet50 and DenseNet121 transfer learning
# Trained Models

This project implements two ImageNet-pretrained transfer learning architectures:

1. ResNet50
2. DenseNet121

Both models were trained and fine-tuned using the Chest X-Ray Pneumonia dataset.

The trained model files are stored separately because of their large file sizes.

The models are used for academic experimentation and comparison, not clinical diagnosis.

# Deep Learning-Based Pneumonia Detection System

## Project Overview

This project develops a Deep Learning-Based Pneumonia Detection System using chest X-ray images.

The main objective is to classify chest X-ray images into two categories:

- NORMAL
- PNEUMONIA

Two ImageNet-pretrained transfer learning architectures, ResNet50 and DenseNet121, are implemented, trained, fine-tuned and experimentally compared.

## Dataset

**Chest X-Ray Images (Pneumonia) – Kaggle**

Dataset: https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia

The dataset contains chest X-ray images divided into NORMAL and PNEUMONIA classes.

The dataset is not included in this repository.

## Models Implemented

### 1. ResNet50
- ImageNet-pretrained weights
- Transfer learning
- Fine-tuning
- Binary classification

### 2. DenseNet121
- ImageNet-pretrained weights
- Transfer learning
- Fine-tuning
- Binary classification

## Project Workflow

1. Dataset exploration
2. Exploratory Data Analysis
3. Image preprocessing
4. Data augmentation
5. Class imbalance handling
6. ResNet50 implementation
7. DenseNet121 implementation
8. Model training and fine-tuning
9. Performance evaluation
10. Confusion matrix analysis
11. ROC and Precision-Recall curves
12. Grad-CAM visualization
13. Computational efficiency comparison

## Evaluation Metrics

Both models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Average Precision
- Confusion Matrix
- Training Time
- Inference Time
- Model Size

## Explainability

Grad-CAM is used to visualize image regions that influence the predictions of both models.

## Repository Structure

- `notebooks/` – Complete implementation
- `results/` – Evaluation graphs and visualizations
- `models/` – Model information
- `report/` – Final project report

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- OpenCV
- Google Colab

## Disclaimer

This project is developed for academic and educational purposes. It is not intended to replace professional medical diagnosis.
