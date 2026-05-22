# Deep Learning Image Classification with Custom AlexNet Architectures

## Overview
This repository contains a comprehensive deep learning project focused on image classification using the CIFAR-10 dataset. The project demonstrates a systematic approach to model building, starting from a baseline implementation and iteratively applying advanced regularization and optimization techniques to address overfitting and improve generalization. 

This project showcases end-to-end machine learning lifecycle skills, including data preprocessing, custom neural network architecture design, hyperparameter tuning, and rigorous performance evaluation.

## Table of Contents
- [Dataset and Preprocessing](#dataset-and-preprocessing)
- [Architectural Evolution](#architectural-evolution)
  - [AlexNet Version 1 (Baseline)](#alexnet-version-1-baseline)
  - [AlexNet Version 2 (Regularized)](#alexnet-version-2-regularized)
  - [AlexNet Version 3 (Optimized & Augmented)](#alexnet-version-3-optimized--augmented)
- [Training and Optimization Strategies](#training-and-optimization-strategies)
- [Evaluation Metrics](#evaluation-metrics)
- [Usage](#usage)

## Dataset and Preprocessing
The model is trained and evaluated on the **CIFAR-10** dataset, consisting of 60,000 32x32 RGB images across 10 distinct classes.

**Data Pipeline:**
- **Normalization:** Pixel values are scaled to the [0, 1] range to transform the optimization landscape into a more symmetrical shape, ensuring stable gradient descent and faster convergence.
- **Stratified Splitting:** The data is split into Training, Validation, and Test sets using a stratified approach to maintain class balance across all splits, ensuring unbiased evaluation.

## Architectural Evolution

The project explores three distinct iterations of the AlexNet architecture, each addressing the limitations of its predecessor.

### AlexNet Version 1 (Baseline)
- **Design:** Adapted the traditional AlexNet architecture (originally designed for 227x227 inputs) to handle 32x32 spatial dimensions by modifying the initial convolutional kernel sizes (from 11x11 to 3x3) and adjusting strides.
- **Challenge:** The high capacity of the deep fully connected layers (4096 neurons) led to severe overfitting, where the model memorized the training data (~98% accuracy) but failed to generalize to the validation set (~76% accuracy).

### AlexNet Version 2 (Regularized)
- **Design:** Introduced robust regularization mechanisms to combat overfitting.
- **Enhancements:**
  - **Batch Normalization:** Applied after convolutional and dense layers to stabilize the learning process and reduce internal covariate shift.
  - **Dropout:** Implemented Dropout layers (rate = 0.5) in the fully connected network to prevent co-adaptation of neurons.
  - **Weight Initialization:** Utilized `he_normal` initialization to improve the convergence of the ReLU activation functions.
- **Result:** Generalization improved significantly, increasing test accuracy by approximately 4.2% over the baseline model.

### AlexNet Version 3 (Optimized & Augmented)
- **Design:** The final architecture focuses on maximizing robustness and preventing feature memorization through synthetic data and weight decay.
- **Enhancements:**
  - **Data Augmentation:** Integrated dynamic random horizontal flips, rotations, and zooming directly into the model pipeline to increase the effective size of the training dataset.
  - **L2 Regularization:** Applied kernel regularizers (Weight Decay) to penalize large weights across convolutional and dense layers.

## Training and Optimization Strategies
- **Optimizer:** Adam optimizer with an initial learning rate of `0.001`.
- **Loss Function:** Sparse Categorical Crossentropy.
- **Learning Rate Scheduling:** Utilized `ReduceLROnPlateau` to monitor validation loss and reduce the learning rate dynamically, allowing the optimizer to settle into deeper, narrower local minima.
- **Model Checkpointing:** Employed callback mechanisms to continuously monitor validation metrics and save only the best performing model weights.

## Evaluation Metrics
The models are evaluated based on their ability to generalize to completely unseen test data. Key observations include:
- Analyzing the gap between training and validation loss/accuracy curves to diagnose model variance (overfitting).
- Measuring final objective test loss and accuracy to validate architectural improvements.

## Usage

**Prerequisites:**
- Python 3.8+
- TensorFlow / Keras
- Scikit-Learn
- Matplotlib
- NumPy

**Running the Code:**
The primary implementation is contained within the provided Jupyter Notebook. You can run the notebook sequentially to load the data, build the architectures, and execute the training loops.

```bash
jupyter notebook Assignment_1_Layers.ipynb
```

---
*This repository demonstrates proficiency in deep learning model optimization, diagnosing training failures, and applying mathematical principles of machine learning to practical computer vision tasks.*
