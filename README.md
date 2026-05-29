# Real-world-Data-Project
# Wine Classification using Decision Tree

## Project Overview

This project implements a **Decision Tree Classifier** using the Wine Dataset from Scikit-Learn. The model is trained to classify wines into different categories based on their chemical properties.

The project demonstrates the complete Machine Learning workflow, including:

* Data Loading
* Data Exploration
* Data Preprocessing
* Train-Test Split
* Model Training
* Model Evaluation
* Decision Tree Visualization
* User Input Prediction

---

## Dataset

The project uses the Wine Dataset available in the Scikit-Learn library.

### Dataset Information

* Total Samples: 178
* Features: 13
* Classes: 3

### Features

* Alcohol
* Malic Acid
* Ash
* Alcalinity of Ash
* Magnesium
* Total Phenols
* Flavanoids
* Nonflavanoid Phenols
* Proanthocyanins
* Color Intensity
* Hue
* OD280/OD315 of Diluted Wines
* Proline

---

## Technologies Used

* Python
* Pandas
* Matplotlib
* Scikit-Learn

---

## Machine Learning Algorithm

### Decision Tree Classifier

A Decision Tree is a supervised machine learning algorithm that makes predictions by learning decision rules from data.

Benefits:

* Easy to understand
* Easy to visualize
* Handles multi-class classification
* Requires minimal data preprocessing

---

## Project Workflow

1. Load Wine Dataset
2. Convert Dataset into DataFrame
3. Display Class-wise Data
4. Split Data into Training and Testing Sets
5. Train Decision Tree Model
6. Make Predictions
7. Calculate Accuracy
8. Generate Classification Report
9. Generate Confusion Matrix
10. Visualize Decision Tree
11. Predict Wine Class from User Input

---

## Model Evaluation Metrics

The following evaluation metrics are used:

* Accuracy Score
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

## How to Run the Project

### Clone Repository

```bash
git clone https://github.com/your-username/wine-decision-tree.git
cd wine-decision-tree
```

### Install Required Libraries

```bash
pip install pandas matplotlib scikit-learn
```

### Run the Project

```bash
python wine_decision_tree.py
```

---

## Sample Output

```text
Accuracy: 0.96
```

Classification Report:

```text
precision    recall    f1-score
```

Confusion Matrix:

```text
[[19 0 0]
 [ 1 20 0]
 [ 0 1 13]]
```

---

## Project Structure

```text
wine-decision-tree/
│
├── wine_decision_tree.py
├── README.md
├── decision_tree.png
└── requirements.txt
```

---

## Future Improvements

* Hyperparameter Tuning
* Cross Validation
* Random Forest Implementation
* Interactive Web Interface using Flask or Streamlit
* Deployment on Cloud Platforms

---

## Learning Outcomes

Through this project, I learned:

* Supervised Machine Learning
* Decision Tree Classification
* Data Analysis using Pandas
* Model Evaluation Techniques
* Data Visualization using Matplotlib
* Practical Implementation of Scikit-Learn
