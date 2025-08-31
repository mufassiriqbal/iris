# 🌸 Decision Tree Classifier on Iris Synthetic Dataset

## 📌 Project Overview
This project implements a **Decision Tree Classifier** to classify iris flowers into species (*Setosa, Versicolor, Virginica*).  
The model is trained and tested on the **synthetic Iris dataset** (`iris_synthetic_data.csv`), which is an extended version of the original Iris dataset.  

The task is a **multi-class classification** problem based on the following flower measurements:
- Sepal length
- Sepal width
- Petal length
- Petal width

---

## 📂 Files in This Repository
- **`decision_tree_iris_classifier.ipynb`** → Jupyter Notebook containing all steps (data loading, preprocessing, model training, evaluation, and visualization).  
- **`iris_synthetic_data.csv`** → CSV file containing the synthetic Iris dataset used in this project.  
- **`README.md`** → Documentation file describing the project (this file).  

---

## 🛠️ Tech Stack
- **Python 3.x**  
- **Libraries used**:  
  - `pandas` → dataset handling  
  - `numpy` → numerical operations  
  - `matplotlib` & `seaborn` → data visualization  
  - `scikit-learn` → machine learning (Decision Tree, metrics, train/test split)  

---

## 🚀 Workflow
1. **Load Dataset**  
   - Import `iris_synthetic_data.csv` into a pandas DataFrame.  
   - Explore dataset (shape, columns, target distribution).  

2. **Data Preprocessing**  
   - Handle missing values (if any).  
   - Split dataset into **train (80%)** and **test (20%)** sets.  

3. **Model Training**  
   - Train a `DecisionTreeClassifier` from scikit-learn.  
   - Experiment with hyperparameters (e.g., `criterion="gini"/"entropy"`, `max_depth`).  

4. **Model Evaluation**  
   - Accuracy Score  
   - Confusion Matrix  
   - Classification Report  

5. **Visualization**  
   - Plot the Decision Tree structure using `plot_tree`.  
   - Visualize feature importance.  

---

## 📊 Example Results
- **Accuracy**: ~90–100% (depending on hyperparameters).  
- **Decision Tree Visualization**: Shows how features are split at each node to classify species.  

---

## 🎯 Learning Outcomes
- Learned how Decision Trees classify data.  
- Understood preprocessing, splitting data, and evaluating ML models.  
- Visualized decision boundaries and feature importance.  

---

## 📌 Future Improvements
- Compare with **Random Forest, Logistic Regression, or SVM** for better performance.  
- Apply **cross-validation** for robust metrics.  
- Tune hyperparameters using **GridSearchCV**.  

---



