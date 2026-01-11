# 🍷 Wine Quality Prediction using Machine Learning

## Project Overview

This project focuses on predicting the quality of wine based on its chemical properties.  
The main goal was to understand how different chemical components such as alcohol content, acidity, sulphates, and density influence wine quality and to build machine learning models that can classify wine quality effectively.

This project was completed as part of a **Level-2 Data Analytics Internship**, with an emphasis on real-world machine learning workflows, evaluation, and interpretation of results.

---

## Dataset Description

The dataset contains various chemical attributes of wine samples, including:

- Alcohol  
- Volatile acidity  
- Citric acid  
- Sulphates  
- Density  
- pH  
- Residual sugar  
- Quality label (target variable)

Each row represents a wine sample along with its measured chemical characteristics and corresponding quality rating.

---

## Tools & Libraries Used

- **Python**
- **Pandas** – data handling and preprocessing  
- **NumPy** – numerical operations  
- **Matplotlib & Seaborn** – data visualization  
- **Scikit-Learn** – model training and evaluation  

---

## Project Workflow

### 1. Data Exploration
- Loaded the dataset and examined its structure
- Checked for missing values and data types
- Analyzed distributions of key chemical features
- Visualized relationships between features and wine quality

### 2. Data Preprocessing
- Separated features and target variable
- Scaled numerical features where required
- Split data into training and testing sets

### 3. Model Building
Three classification models were trained and compared:

- **Random Forest Classifier**
- **Support Vector Machine (SVM)**
- **Stochastic Gradient Descent (SGD) Classifier**

Each model was trained using the same dataset split to ensure fair comparison.

---

## Model Evaluation

Models were evaluated using:

- Accuracy Score  
- Classification Report (Precision, Recall, F1-Score)  
- Confusion Matrix visualizations  

### Performance Summary
- **Random Forest** provided the most stable and accurate predictions
- **SVM** performed well but required careful feature scaling
- **SGD Classifier** was computationally fast but slightly less accurate

Based on performance and interpretability, **Random Forest was selected as the final model**.

---

## Feature Importance Analysis

Using Random Forest feature importance:

- Alcohol content emerged as the strongest predictor
- Volatile acidity and sulphates also played significant roles
- Density and acidity influenced quality but to a lesser extent

This analysis helped understand *why* the model makes certain predictions.

---

## Visual Outputs

The project includes the following saved visualizations:

- Wine quality distribution  
- Confusion matrices for all models  
- Feature importance bar chart  

All visuals are stored inside the **`visuals/`** folder.

---

## Key Learnings

- Learned how chemical features impact wine quality
- Gained hands-on experience with multiple classification models
- Understood model comparison and evaluation techniques
- Improved ability to interpret machine learning results
- Practiced structuring a real-world ML project end-to-end

---

## Conclusion

This project demonstrates a complete machine learning pipeline—from raw data analysis to model evaluation and interpretation. It highlights how data analytics and machine learning can be applied to solve real-world quality prediction problems in the food and beverage industry.

---

## Author

**Vaishnavi Shivhare**  
Data Analyst Intern  
Level-2 Data Analytics Projects
