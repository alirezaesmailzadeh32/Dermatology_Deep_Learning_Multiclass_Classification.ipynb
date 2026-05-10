# Deep Learning Multi-Class Disease Classification

## Dataset: Dermatology Dataset

---

## Dataset Description

The dataset `dermatology_dataset.csv` contains clinical and histopathological information collected from patients with different dermatological diseases. The dataset includes medical symptoms, skin characteristics, microscopic examination results, and patient age.

---

## Features

### Clinical Features
The dataset contains several clinical attributes related to dermatological symptoms and skin conditions.

### Histopathological Features
The dataset also includes microscopic and histopathological examination features used for disease diagnosis.

### Patient Information
- `age`

---

## Target Variable

- `class`

The target variable represents different dermatological disease categories.

---

## Goal

Predict the dermatological disease category based on clinical and histopathological features using a Deep Learning Multi-Class Classification model.

---

# Project Workflow

## 1. Dataset Exploration

- Analyze dataset dimensions and structure
- Identify missing values
- Examine feature distributions
- Analyze disease class distribution
- Determine whether variables are numerical or categorical

---

## 2. Data Preprocessing

- Handle missing values
- Convert variables into numerical format
- Eliminate features with no predictive power
- Split the dataset into train/test sets (80%, 20%)
- Scale numerical features using `StandardScaler`

---

## 3. Deep Learning Model

Train a Neural Network with three hidden layers for a multi-class classification task.

### Neural Network Architecture

| Layer | Neurons | Activation |
|---|---|---|
| Hidden Layer 1 | 64 | ReLU |
| Hidden Layer 2 | 32 | ReLU |
| Hidden Layer 3 | 16 | ReLU |
| Output Layer | 6 | Softmax |

---

## 4. Model Compilation

### Optimizer
- Adam

### Loss Function
- `sparse_categorical_crossentropy`

### Evaluation Metric
- Accuracy

---

## 5. Model Training

| Parameter | Value |
|---|---|
| Epochs | 100 |
| Validation Split | 20% |
| Batch Size | 32 |

---

## 6. Model Evaluation

Evaluate the trained model using:

- Accuracy Score
- Classification Report
- Confusion Matrix

### Performance Analysis

- Precision
- Recall
- F1-score
- Misclassification patterns

---

## Model Performance

### Classification Report

```text
              precision    recall  f1-score   support

         0.0       0.96      1.00      0.98        23
         1.0       1.00      0.83      0.91        12
         2.0       1.00      0.93      0.97        15
         3.0       0.77      1.00      0.87        10
         4.0       1.00      1.00      1.00        10
         5.0       1.00      0.75      0.86         4

    accuracy                           0.95        74
   macro avg       0.95      0.92      0.93        74
weighted avg       0.96      0.95      0.95        74
```

### Performance Summary

- Overall Accuracy: **95%**
- Strong classification performance across all disease categories
- High precision and recall for most classes
- Minor misclassification observed in classes with smaller sample sizes
- The neural network demonstrates strong generalization capability for medical multi-class classification tasks

---

## 7. Visualization

Plot:
- Training Loss vs Validation Loss
- Training Accuracy vs Validation Accuracy

Analyze:
- Learning behavior
- Model convergence
- Generalization capability

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib

---

## Conclusion

This project demonstrates a complete Deep Learning pipeline for multi-class dermatological disease classification using clinical and histopathological patient data. The neural network learns complex relationships between medical features and disease categories to support intelligent healthcare analytics and automated disease prediction systems.
