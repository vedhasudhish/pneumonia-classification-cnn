# Pneumonia Detection from Chest X-Ray Images Using PyTorch

## Overview

This project explores the application of deep learning to biomedical image classification. Using PyTorch, I developed a Convolutional Neural Network (CNN) to classify chest X-ray images into two categories: NORMAL and PNEUMONIA.

This is my first end-to-end deep learning project, developed to apply concepts from data science, machine learning, and neural networks to a biomedical problem.

## Project Objectives

- Explore and analyze a medical image dataset.
- Implement image preprocessing and augmentation using Albumentations.
- Build a CNN architecture using PyTorch.
- Train and validate the model.
- Evaluate classification performance using multiple metrics.
- Understand the limitations of deep learning models in medical image classification.

## Dataset

**Chest X-Ray Images (Pneumonia)**

Source: [Kaggle Dataset – Paul Mooney](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)

The dataset contains chest X-ray images belonging to two categories:

- NORMAL
- PNEUMONIA

The original test set contains 624 images: 234 NORMAL and 390 PNEUMONIA.

The dataset is accessed through Kaggle rather than being stored in this GitHub repository.

## Technologies Used

- Python
- PyTorch
- Pandas
- NumPy
- OpenCV
- Albumentations
- Matplotlib
- Scikit-learn

## Project Workflow

1. Dataset exploration and exploratory data analysis (EDA).
2. Image manifest creation and dataset splitting.
3. Image resizing, normalization, and augmentation.
4. PyTorch Dataset and DataLoader implementation.
5. Class imbalance handling.
6. CNN architecture development.
7. Model training and validation.
8. Performance evaluation using accuracy, precision, recall, F1-score, and confusion matrix.

## Model Evaluation

In the current experiment, the model achieved:

- **Test Accuracy:** 74.52%
- **NORMAL Recall:** 32.48%
- **PNEUMONIA Recall:** 99.74%
- **NORMAL F1-score:** 48.87%
- **PNEUMONIA F1-score:** 83.03%

The results indicate that the model identifies pneumonia images effectively but has difficulty distinguishing some normal images from pneumonia images.

## Limitations and Future Improvements

Potential areas for further exploration include:

- Experimenting with different CNN architectures.
- Investigating the effect of different image augmentation techniques.
- Improving classification performance across both categories.
- Analyzing incorrectly classified images.
- Exploring transfer learning using architectures such as ResNet18 or DenseNet121.
- Investigating model interpretability techniques such as Grad-CAM.

## Learning Outcomes

This project helped me develop practical experience with image preprocessing, CNN architecture design, model training, validation, and evaluation.

It also strengthened my understanding of how machine learning concepts can be applied to biomedical datasets and why careful evaluation is especially important in medical image classification.

## Disclaimer

This project is intended for educational purposes only. The model is not clinically validated and must not be used for medical diagnosis or clinical decision-making.
