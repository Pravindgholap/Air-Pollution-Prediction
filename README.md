# 🌫️ Air Quality Index Prediction

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.0-orange)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-1.3%2B-lightgrey)](https://pandas.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)](https://jupyter.org/)
[![R² Score](https://img.shields.io/badge/R²_Score-0.9656-brightgreen)](https://en.wikipedia.org/wiki/Coefficient_of_determination)

A complete machine learning project that predicts Air Quality Index (AQI) levels in Delhi using meteorological features. This end-to-end solution demonstrates exploratory data analysis, feature engineering, model training, and prediction—all within a single Jupyter notebook, achieving **96.56% accuracy**.

## 📊 Project Highlights

- **96.56% Prediction Accuracy** using Ridge Regression
- **Complete workflow in single notebook** - EDA, preprocessing, training, and prediction
- **Strong linear relationships** discovered between features and target
- **Production-ready model** with proper data preprocessing pipeline

## 📈 Results

### Model Performance
| Metric | Score |
|--------|-------|
| **Mean R² Score** | **0.9656** |
| Fold 1 R² | 0.9612 |
| Fold 2 R² | 0.9672 |
| Fold 3 R² | 0.9676 |
| Fold 4 R² | 0.9678 |
| Fold 5 R² | 0.9639 |

### Key Insights from EDA
- Strong negative linear correlation between `Feature_2` and target AQI values
- Target variable follows approximately normal distribution
- Clear linear patterns identified through scatter plot analysis
- No missing values detected in the dataset

## 🏗️ Project Structure
air-quality-prediction/
│
├── data/
│ ├── Train.csv # Training data with features and target
│ ├── Test.csv # Test data for predictions
│ └── Sample_Submission.csv # Submission format example
│
├── notebooks/
│ └── air_quality_analysis.ipynb # Complete end-to-end solution
│
├── outputs/
│ └── submission.csv # Final predictions on test set
│
├── images/ # Visualization assets
├── requirements.txt # Python dependencies
└── README.md # This file

text

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Jupyter Notebook/Lab

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/air-quality-prediction.git
   cd air-quality-prediction
Install dependencies

bash
pip install -r requirements.txt
Run the complete analysis notebook

bash
jupyter notebook notebooks/air_quality_analysis.ipynb
The Complete Workflow
The notebook contains everything you need:

Data Loading & Inspection

Exploratory Data Analysis with visualizations

Data Preprocessing and feature scaling

Model Training with Ridge Regression

Cross-Validation performance evaluation

Test Predictions and submission file generation

🔍 Methodology
Data Preprocessing
Feature Scaling: StandardScaler applied to normalize all features

Data Splitting: Proper separation of training and test data

Pipeline Integration: Preprocessing integrated with model training

Model Development
Algorithm Selection: Ridge Regression chosen based on EDA insights

Hyperparameter Tuning: Optimal alpha parameter selection

Validation: 5-fold cross-validation for reliable performance metrics

Why This Approach Worked
EDA-Driven: Model selection based on clear linear patterns in data

Efficient: Single notebook workflow ensures reproducibility

Robust: Cross-validation provides reliable performance estimates

Scalable: Preprocessing pipeline ready for new data

🛠️ Technologies Used
Python: Core programming language

Pandas: Data manipulation and analysis

Scikit-Learn: Machine learning and preprocessing

Matplotlib/Seaborn: Data visualization

Jupyter Notebook: Interactive development environment

📋 Requirements
All dependencies are listed in requirements.txt:

text
pandas==1.3.3
scikit-learn==1.0
matplotlib==3.4.3
seaborn==0.11.2
numpy==1.21.2
jupyter==1.0.0
📄 License
This project is licensed under the MIT License.

🙋‍♂️ Author
Pravin Gholap

🎯 Acknowledgments
Inspired by real-world environmental monitoring applications

Demonstrates end-to-end machine learning best practices