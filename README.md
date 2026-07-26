# ML Flower Classification

A Streamlit web application that uses multiple machine learning algorithms to classify Iris flower species based on physical characteristics.

## 🌟 Overview

This interactive web app allows users to adjust floral features using sliders and compare predictions across six different machine learning models:
* Logistic Regression
* Naive Bayes
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)
* K-Nearest Neighbors (KNN)

The app visualizes model prediction confidence scores and determines a final ensemble prediction using a majority vote (mode).

## 📊 Dataset

The project uses the classic **Iris Dataset** from `sklearn.datasets`, which classifies iris flowers into three species:
* *Setosa*
* *Versicolor*
* *Virginica*

Based on 4 continuous features:
1. Sepal length (cm)
2. Sepal width (cm)
3. Petal length (cm)
4. Petal width (cm)

## 🚀 Getting Started

### Prerequisites

* Python 3.8 or higher

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/AKasCODE/ML_Flower_Classification.git](https://github.com/AKasCODE/ML_Flower_Classification.git)
   cd ML_Flower_Classification

2. Install dependencies:
Bash
pip install -r requirements.txt

3. Run the Streamlit application:
Bash
streamlit run app.py

🛠️ Built With
- Streamlit - Web framework
- scikit-learn - Machine learning library
- Pandas & NumPy - Data manipulation
