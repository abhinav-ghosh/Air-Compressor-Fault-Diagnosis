# Air Compressor Fault Diagnosis using Machine Learning

## Overview

This project presents a machine learning-based approach for diagnosing faults in air compressors using acoustic signal analysis. The pipeline combines signal processing techniques with feature selection and Support Vector Machine (SVM) classification to accurately identify compressor operating conditions.

The project was developed as part of the EE656 course and demonstrates the complete workflow from raw signal processing to model evaluation.

---

## Features

- Acoustic signal preprocessing
- Multi-domain feature extraction
  - Fast Fourier Transform (FFT)
  - Wavelet Packet Transform (WPT)
  - Discrete Cosine Transform (DCT)
  - Short-Time Fourier Transform (STFT)
  - Wigner-Ville Distribution (WVD)
- Feature selection using Minimum Redundancy Maximum Relevance (mRMR)
- Feature scaling
- SVM classifier with RBF kernel
- Hyperparameter tuning using Grid Search Cross Validation
- Model evaluation using standard classification metrics

---

## Project Workflow

```
Raw Acoustic Signals
          │
          ▼
 Signal Preprocessing
          │
          ▼
 Multi-domain Feature Extraction
          │
          ▼
     Feature Selection (mRMR)
          │
          ▼
      Feature Scaling
          │
          ▼
      SVM Model Training
          │
          ▼
 Model Evaluation & Prediction
```

---

## Repository Structure

```
Air-Compressor-Fault-Diagnosis/
│
├── feature_extraction.ipynb      # Signal preprocessing and feature extraction
├── model_training.ipynb          # Feature selection, model training and evaluation
├── Air_Compressor_Fault_Diagnosis_Report.pdf
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Technologies Used

- Python
- NumPy
- Pandas
- SciPy
- Scikit-learn
- PyWavelets
- Matplotlib
- Jupyter Notebook

---

## Installation

Clone the repository

```bash
git clone https://github.com/abhinav-ghosh/Air-Compressor-Fault-Diagnosis.git
```

Install the required packages

```bash
pip install -r requirements.txt
```

---
## Dataset

This project uses the **Air Compressor Dataset** containing acoustic signals recorded under different operating conditions.

The dataset is publicly available and can be downloaded from:

**Dataset:** <https://www.iitk.ac.in/idea/datasets/index.html>

> **Note:** The dataset is not included in this repository because of its large size. Please download it from the above source and place it in the project directory before running the notebooks.

## Usage

1. Download the dataset from the link provided above.
2. Extract the dataset into the project directory.
3. Run `feature_extraction.ipynb` to preprocess the acoustic signals and extract features.
4. Run `model_training.ipynb` to:
   - Perform feature selection
   - Train the SVM classifier
   - Tune hyperparameters
   - Evaluate model performance

## Documentation

A detailed description of the methodology, experiments, and results is available in:

**Air_Compressor_Fault_Diagnosis_Report.pdf**

---

## Future Improvements

- Deep learning-based fault classification
- Real-time fault monitoring
- Additional feature extraction techniques
- Deployment as a desktop or web application

---