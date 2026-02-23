# ANN Project README

## Overview
This repository contains three Artificial Neural Network (ANN) projects implemented using TensorFlow and Keras for different machine learning tasks.

## Projects

### 1. MNIST Digit Recognition ([mnistANN.ipynb](mnistANN.ipynb))
A neural network that classifies handwritten digits from the MNIST dataset.

**Key Features:**
- Loads MNIST dataset with 60,000 training and 10,000 test images
- Normalizes pixel values by dividing by 255
- Architecture: Flatten layer → Dense(128, relu) → Dense(128, relu) → Dense(10, softmax)
- Trains for 25 epochs with 30% validation split
- Evaluates accuracy on test set using sklearn metrics
- Visualizes training history (loss and accuracy)
- Makes predictions on individual test samples

**Usage:**
Run the notebook cells sequentially to train and evaluate the model.

---

### 2. Admission Prediction ([Addmissionpredict.ipynb](Addmissionpredict.ipynb))
A regression model that predicts university admission chances based on applicant metrics.

**Key Features:**
- Loads admission dataset and removes Serial No. column
- Splits data into 70% training and 30% test set
- Applies StandardScaler for feature normalization
- Architecture: Dense(7, relu) → Dense(7, relu) → Dense(1, linear)
- Uses Mean Squared Error loss with Adam optimizer
- Trains for 10 epochs with 20% validation split
- Evaluates using R² score

**Usage:**
Run the notebook cells sequentially. Ensure CSV file path is correct in the data loading cell.

---

### 3. Customer Churn Prediction ([churn_projectANN.ipynb](churn_projectANN.ipynb))
A binary classification model that predicts whether a customer will churn (leave the bank).

**Key Features:**
- Loads Churn_Modelling dataset
- Removes irrelevant columns (RowNumber, CustomerId, Surname)
- Applies one-hot encoding to categorical features (Geography, Gender)
- Converts encoded features to integer type for compatibility
- Splits data into 80% training and 20% test set
- Applies StandardScaler for feature normalization
- Architecture: Dense(30, sigmoid) → Dense(15, sigmoid) → Dense(1, sigmoid)
- Uses Binary Crossentropy loss with Adam optimizer
- Trains for 100 epochs with 20% validation split
- Applies threshold of 0.5 for binary classification predictions
- Evaluates using accuracy score metric
- Visualizes training loss history

**Usage:**
Run the notebook cells sequentially. Ensure CSV file path is correct in the data loading cell.

---

## Requirements
```
tensorflow
keras
numpy
pandas
matplotlib
scikit-learn
```

## Installation
```bash
pip install tensorflow keras numpy pandas matplotlib scikit-learn
```

## Project Structure
```
├── mnistANN.ipynb
├── Addmissionpredict.ipynb
├── churn_projectANN.ipynb
└── README.md
```

## Getting Started
1. Install required dependencies using the installation command above
2. Open any notebook in Jupyter or VS Code
3. Run cells sequentially from top to bottom
4. View results including model summaries, accuracy scores, and visualizations

## Results Summary
- **MNIST**: Achieves high accuracy on handwritten digit classification
- **Admission**: Provides R² score metric for regression performance
- **Churn Prediction**: Binary classification accuracy on customer churn prediction

---

*Created as part of machine learning practice projects*