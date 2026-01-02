# 📊 Student Performance Prediction – EDA & Machine Learning

This project demonstrates a **complete, end-to-end data science workflow**, starting from Exploratory Data Analysis (EDA) and ending with a trained Machine Learning model to predict **student performance**.

The focus of this project is not just model accuracy, but **correct methodology, clear reasoning, and clean implementation**.

---

## 🧠 Project Objective

To predict a student's **Performance Index** using academic and lifestyle-related features such as:
- Hours Studied
- Previous Scores
- Sleep Hours
- Sample Question Papers Practiced
- Extracurricular Activities

Since the target variable is continuous, this is a **Regression problem**.

---

## 📁 Project Structure

```
├── model_building.ipynb
├── EDA_Step_by_Step_Explained.ipynb
├── StudentPerformance.csv
├── README.md
```

---

## 🔍 Exploratory Data Analysis (EDA)

The EDA was performed in a **structured, step-by-step manner**:

### Step 1: Understanding the Dataset
- Identified features and target variable
- Determined problem type (Regression)

### Step 2: Data Quality Check
- Checked missing values
- Removed duplicate records

### Step 3: Univariate Analysis
- Histograms and box plots
- Distribution, skewness, and outlier checks

### Step 4: Bivariate Analysis
- Scatter plots (Numerical vs Numerical)
- Box plots (Categorical vs Numerical)

### Step 5: Multivariate Analysis
- Correlation matrix and heatmap
- Identified strongest predictors

### Step 6: Insights & Conclusions
- Previous Scores found to be the strongest indicator
- Dataset is clean and suitable for modeling

---

## 🤖 Machine Learning Pipeline

The ML pipeline follows best practices:

### 1. Feature Selection
- Target: `Performance Index`
- Features selected based on EDA

### 2. Categorical Encoding
- `Extracurricular Activities` encoded using **Label Encoding**
- Binary categorical feature (Yes/No)

### 3. Train–Test Split
- 80% training data
- 20% test data
- Ensures generalization

### 4. Feature Scaling
- Used **StandardScaler**
- Fitted only on training data to avoid data leakage

### 5. Model Selection
- **Linear Regression** chosen as baseline model
- Simple, interpretable, and aligned with EDA findings

### 6. Model Training
- Model trained on scaled training data
- Learned coefficients and intercept

### 7. Model Evaluation
Evaluation metrics used:
- **MAE**
- **RMSE**
- **R² Score**

#### 📈 Model Performance
- **RMSE ≈ 2.07**
- **R² ≈ 0.99**

This indicates the model explains ~99% of the variance in student performance.

---

## 🧠 Key Learnings

- Proper EDA significantly improves modeling decisions
- Simple models can perform extremely well on clean data
- High performance achieved **without data leakage**
- Understanding concepts is as important as writing code

---

## 🚀 Future Improvements

- Try Polynomial Regression for non-linear patterns
- Compare with Random Forest or Gradient Boosting
- Perform cross-validation
- Test on a noisier, real-world dataset

---

## ✅ Status

✔ EDA completed  
✔ ML model built correctly  
✔ Results validated  
✔ Ready for portfolio / interviews  

---

## 👤 Author

Built with a focus on **fundamentals, clarity, and correctness**.

---

⭐ If you're learning data science or machine learning, this project is a great reference for **how things should be done properly**.
