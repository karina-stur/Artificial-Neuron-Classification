# Single Neuron Classification for Medical Diagnosis

## Overview
This repository contains a practical implementation of a single sigmoidal artificial neuron trained to solve a binary classification problem. The model is applied to medical data to distinguish between benign and malignant tumors.

> **Note:** The detailed laboratory report included in this repository (`neurono_klasifikacija.pdf`) is written in **Lithuanian**.

## Project Objectives
The goal of this project was to understand the learning mechanics of a single neuron using gradient-based optimization. Key tasks included:
* **Data Preprocessing**: Cleaning, normalizing, and splitting the Breast Cancer Wisconsin dataset.
* **Model Implementation**: Building a neuron with a Sigmoid activation function.
* **Optimization Comparison**: Implementing and comparing **Batch Gradient Descent (BGD)** and **Stochastic Gradient Descent (SGD)**.
* **Performance Analysis**: Evaluating the impact of different learning rates on model accuracy and error convergence.

## Dataset
The project uses the **Breast Cancer Wisconsin (Original) dataset** from the UCI Machine Learning Repository:
* **Features**: 9 cellular characteristics (e.g., Clump Thickness, Uniformity of Cell Size).
* **Target**: Binary classification (Benign vs. Malignant).
* **Preprocessing**: 
    * Removal of rows with missing values.
    * Data normalization to the $[0, 1]$ range.
    * Split: 80% Training, 10% Validation, 10% Testing.

## Technical Implementation
### Learning Algorithms
1.  **Batch Gradient Descent (BGD)**: Updates weights once after processing the entire training set.
2.  **Stochastic Gradient Descent (SGD)**: Updates weights after each individual training example, introducing more "noise" but often converging faster.

### Error Function
The model utilizes the **Mean Squared Error (MSE)** cost function to measure the difference between predicted and actual outcomes during the training phase.

## Key Results
* **Accuracy**: The Stochastic Gradient Descent (SGD) method significantly outperformed BGD, achieving an accuracy of **over 90%** on the test set.
* **Learning Rates**: Testing across multiple rates ($0.001$, $0.01$, $0.1$) showed that $0.1$ provided the fastest convergence for this specific dataset.
* **Convergence**: The project visualizes the decrease in MSE over 1000 epochs, demonstrating the stability of BGD versus the rapid learning of SGD.

## Tools Used
* **Python 3**
* **NumPy & Pandas**: Data manipulation and numerical analysis.
* **Matplotlib**: For plotting error curves and accuracy comparisons.

## How to Run
1. Clone the repository.
2. Install dependencies: `pip install numpy pandas matplotlib`.
3. Run the script: .
4. The script will output accuracy metrics and generate plots for error convergence and model performance comparison.

---
*This project was completed by Karina Stūronaitė as part of the Data Science study program at Vilnius University, Faculty of Mathematics and Informatics.*
