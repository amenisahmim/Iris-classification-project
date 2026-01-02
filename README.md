# Iris Classification Project

This project explores and compares multiple machine learning algorithms on the Iris dataset.  
It includes:
- Data exploration and visualization
- Training models: SVM, KNN, Logistic Regression, Naive Bayes, Random Forest, Decision Tree
- Model evaluation and comparison
  
---

## Project Overview
This project aims to explore, visualize, and compare multiple **machine learning algorithms** on the famous **Iris dataset**. The Iris dataset contains 150 samples of three species of Iris flowers: *Setosa*, *Versicolor*, and *Virginica*. Each sample has four features:

- Sepal length (cm)
- Sepal width (cm)
- Petal length (cm)
- Petal width (cm)

The goal is to classify the species of the Iris flower using various ML models.

---

## Project Objectives
1. Load and explore the Iris dataset.
2. Perform exploratory data analysis (EDA) to understand the data.
3. Visualize the distributions, relationships, and outliers of features.
4. Train and evaluate multiple machine learning models:
    - Support Vector Machine (SVM)
    - K-Nearest Neighbors (KNN)
    - Logistic Regression
    - Gaussian Naive Bayes
    - Decision Tree
    - Random Forest
5. Compare model performances using accuracy, classification reports, and confusion matrices.
6. Optimize hyperparameters using **GridSearchCV**.
7. Visualize decision surfaces and feature importance for interpretable models.

---

## Dataset
The Iris dataset is included in the **scikit-learn library** (`sklearn.datasets.load_iris`), so no separate download is required.

---

## Exploratory Data Analysis (EDA)
1. **Descriptive Statistics**: Mean, standard deviation, minimum, and maximum values for each feature.  

2. **Covariance**: Measures how two features vary together. Positive covariance means features increase together, negative means one increases as the other decreases.

3. **Correlation**: Normalized covariance, values between -1 and 1. Indicates strength and direction of linear relationships:
- 1: Perfect positive correlation
- 0: No correlation
- -1: Perfect negative correlation

4. **Visualizations**:
- **Histograms**: Show feature distributions.
- **Boxplots**: Detect outliers for each class.
- **Pairplots**: Visualize pairwise relationships between features and how they relate to classes.
- **Scatter plots**: Show relationships between pairs of features.
- **Parallel coordinates**: Visualize multivariate data across classes.

---

## Data Preparation
- Features (`X`) are separated from the target (`y`).
- Dataset split into training and testing sets (80% train, 20% test) using `train_test_split`.

---

## Machine Learning Models
1. **Support Vector Machine (SVM)**
- Tries to find the best hyperplane that separates classes.
- Evaluated using accuracy, classification report, and confusion matrix.

2. **K-Nearest Neighbors (KNN)**
- Classifies a sample based on the majority class of its k nearest neighbors.
- Simple but effective for small datasets.

3. **Logistic Regression**
- Predicts class probabilities using a linear combination of features.
- Works well for multiclass classification with softmax.

4. **Gaussian Naive Bayes**
- Probabilistic classifier assuming Gaussian distribution of features.
- Fast and good baseline model.

5. **Decision Tree**
- Splits data based on feature thresholds.
- Easy to interpret; can visualize the tree structure.
- Overfitting can occur; reduced by limiting max depth or minimum samples per leaf.

6. **Random Forest**
- Ensemble of decision trees.
- Reduces overfitting and increases performance.
- Provides feature importance.

---

## Model Evaluation
- **Accuracy**: Proportion of correct predictions.
- **Classification Report**: Includes:
- **Precision**: Correct positive predictions / Total positive predictions
- **Recall**: Correct positive predictions / Actual positives
- **F1-Score**: Harmonic mean of precision and recall
- **Confusion Matrix**: Shows correct and incorrect predictions per class.
- **GridSearchCV**: Finds the best hyperparameters (e.g., max depth, min samples per leaf) for decision tree models.
- **Decision Surface**: Visualizes how the model separates classes in 2D space.
- **Feature Importance**: Indicates which features contribute most to the model's decisions.

---

## Key Insights
- Petal length and width are highly correlated and most informative features for classification.
- Random Forest and Decision Tree models achieved the highest accuracy.
- SVM and KNN also perform well but require careful hyperparameter tuning.
- Visualizations helped detect class separability and relationships between features.

---

## Libraries Used
- `pandas`, `numpy`: Data manipulation
- `matplotlib`, `seaborn`: Visualization
- `scikit-learn`: Machine learning models and evaluation

---

## How to Run
1. Clone the repository:

```bash
git clone https://github.com/<your_username>/Iris_Classification.git
cd Iris_Classification
