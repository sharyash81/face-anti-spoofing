# Face Anti-Spoofing Project

## Overview
This project implements a face anti-spoofing system using both traditional machine learning and deep learning approaches to detect and prevent face spoofing attacks.

## Data Collection
- **Training Data**: Collected from train_release directory with live and spoofed video samples
- **Test Data**: Custom dataset of 25 video files (11 genuine, 14 spoofed)
- **Format**: AVI/MOV video files organized by subject

## Data Preprocessing
- Middle frame extraction from each video
- Image resizing to 224×224 pixels
- Pixel normalization for deep learning models
- Label assignment (1 for live, 0 for spoofed)

## Feature Extraction
Traditional ML approach using:
- **Local Binary Pattern (LBP)**: Texture pattern analysis
- **HSV Histograms**: Color distribution features
- **Fourier Transform**: Frequency domain characteristics
- **Classifier**: Support Vector Machine (SVM)

## Deep Learning Model: MobileNetV2
- **Architecture**: Modified MobileNetV2 with transfer learning
- **Base Model**: Pre-trained on ImageNet
- **Training**: 7 epochs with Adam optimizer


## Key Findings
- Deep learning significantly outperformed traditional ML
- Transfer learning with MobileNetV2 provided excellent results
- Multi-modal analysis offers complementary information