# 🌫️ Air Quality Index (AQI) Prediction

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)  
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)](https://scikit-learn.org/)  
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)  
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)  
[![Made with Pandas](https://img.shields.io/badge/Made%20with-Pandas-150458.svg?logo=pandas)](https://pandas.pydata.org/)  
[![Repo Size](https://img.shields.io/github/repo-size/your-username/air-quality-prediction)](https://github.com/Pravindgholap/Air-Pollution-Prediction)  

An end-to-end **machine learning project** that predicts Air Quality Index (AQI) levels in Delhi using meteorological features. The solution demonstrates **data analysis, feature engineering, model development, evaluation, and prediction**—all within a single Jupyter notebook, achieving **96.56% R² score**.  

---

## 📊 Key Highlights  

- ✅ **96.56% Prediction Accuracy** with Ridge Regression  
- 📒 **Complete workflow in a single Jupyter Notebook** – from EDA to prediction  
- 🔍 **EDA insights** reveal strong linear correlations with AQI  
- 🛠️ **Production-ready preprocessing pipeline** for scaling to new data  
- 📂 **Structured project repository** for reproducibility  

---

## 📈 Results  

### Model Performance (5-Fold Cross-Validation)  
| Metric        | Score  |  
|---------------|--------|  
| **Mean R² Score** | **0.9656** |  
| Fold 1 R²     | 0.9612 |  
| Fold 2 R²     | 0.9672 |  
| Fold 3 R²     | 0.9676 |  
| Fold 4 R²     | 0.9678 |  
| Fold 5 R²     | 0.9639 |  

### EDA Insights  
- 📉 Strong **negative correlation** between `Feature_2` and AQI  
- 📊 AQI target variable follows **approximately normal distribution**  
- 🔗 Clear **linear patterns** observed in scatter plots  
- 🧹 Dataset contained **no missing values**  

---

## 🖼️ Visualizations  

Some key plots from the Exploratory Data Analysis (EDA):  

### Correlation Heatmap  
![Correlation Heatmap](viz/correalation.png)  

### AQI Distribution  
![AQI Distribution](viz/distribution-plot.png)  

### Feature vs AQI (Scatter Plot Example)  
![Feature vs AQI](viz/scatter-plot.png)  

👉 More visualizations available in the [`viz/`](viz/) folder.  

---

## 🏗️ Project Structure  

```
air-quality-prediction/
│
├── data/
│   ├── Train.csv              # Training dataset  
│   ├── Test.csv               # Test dataset for predictions  
│   └── Sample_Submission.csv  # Example submission format  
│
├── notebooks/
│   └── air_quality_analysis.ipynb   # End-to-end ML workflow  
│
├── outputs/
│   └── submission.csv         # Final predictions  
│
├── viz/                       # Visualization assets (EDA plots)  
├── requirements.txt           # Python dependencies  
└── README.md                  # Project documentation  
```

---

## 🚀 Quick Start  

### Prerequisites  
- Python **3.8+**  
- Jupyter Notebook / Jupyter Lab  

### Installation  

```bash
# Clone the repository
git clone https://github.com/your-username/air-quality-prediction.git
cd air-quality-prediction

# Install dependencies
pip install -r requirements.txt

# Run the analysis notebook
jupyter notebook notebooks/air_quality_analysis.ipynb
```

---

## 🔍 Methodology  

### Data Preprocessing  
- **Feature Scaling**: StandardScaler applied to normalize features  
- **Data Splitting**: Train/test separation for unbiased evaluation  
- **Pipeline Integration**: Combined preprocessing + model training  

### Model Development  
- **Algorithm**: Ridge Regression (chosen after EDA revealed linear patterns)  
- **Hyperparameter Tuning**: Optimized `alpha` parameter for regularization  
- **Validation**: 5-fold cross-validation ensures robustness  

### Why It Worked  
- 🧭 **EDA-driven decisions** – algorithm chosen based on feature-target relationships  
- 🧩 **Simple & efficient** – entire workflow in one notebook  
- 🔒 **Reliable** – cross-validation guards against overfitting  
- 📈 **Scalable** – pipeline ready for unseen data  

---

## 🛠️ Technologies Used  

- **Python** – Core language  
- **Pandas** – Data wrangling & manipulation  
- **Scikit-Learn** – ML algorithms & preprocessing  
- **Matplotlib / Seaborn** – Visualization  
- **Jupyter Notebook** – Interactive development  

---

## 📄 License  
This project is licensed under the [MIT License](LICENSE).  

---

## 🙋‍♂️ Author  
**Pravin Gholap**  
- 🔗 [LinkedIn](https://www.linkedin.com/)  
- 💻 [GitHub](https://github.com/your-username)  

---

## 🎯 Acknowledgments  
- Inspired by real-world **environmental monitoring** use cases  
- Demonstrates **best practices in end-to-end machine learning projects**  
