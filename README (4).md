# 📈 Customer Spending Prediction using Polynomial Regression

> Predicting customer spending behavior using Machine Learning — comparing Linear vs Polynomial Regression with R² Score evaluation.

---

## 🧠 Project Overview

This project demonstrates how **Polynomial Regression** can be used to predict **customer spending behavior** based on their experience/engagement level.

In many real-world business scenarios, customer spending does **not** follow a straight line:

- 🆕 New customers spend very little
- 🔄 Returning customers spend moderately
- 💎 Loyal customers spend significantly more

This creates a **curved (non-linear) relationship** that Linear Regression fails to model accurately. Polynomial Regression solves this by introducing features like **x²** and **x³** to capture these curved patterns.

---

## 🎯 Project Objective

To predict **customer spending amount** based on **customer experience level** using Polynomial Regression, and demonstrate why it outperforms Linear Regression for non-linear datasets.

---

## 📁 Project Structure

```
Customer-Spending-Prediction/
│
├── polynomial_regression.ipynb   # Main notebook
├── README.md                     # Project documentation
└── requirements.txt              # Required libraries
```

---

## 📊 Dataset Information

A **synthetic dataset** of **1,000 customer records** was generated for this project.

| Column Name  | Description                          |
|--------------|--------------------------------------|
| `Experience` | Customer experience/engagement level |
| `Salary`     | Customer spending amount *(renamed for simplicity)* |

> ⚠️ **Note:** The `Salary` column represents **Customer Spending Amount** in this project context.

The dataset was intentionally designed with a **curved relationship** between experience and spending to simulate real-world business data.

---

## 🛠️ Technologies Used

| Technology      | Purpose                        |
|-----------------|--------------------------------|
| Python          | Programming Language           |
| NumPy           | Numerical operations           |
| Pandas          | Dataset handling               |
| Matplotlib      | Data visualization             |
| Scikit-Learn    | Machine Learning models        |

---

## 🔬 Machine Learning Concepts

- Linear Regression
- Polynomial Regression
- Feature Engineering (`PolynomialFeatures`)
- Train-Test Split
- R² Score Evaluation
- Curve Fitting & Visualization
- Underfitting vs Better Fit comparison

---

## 🔄 Project Workflow

### 1️⃣ Import Libraries
All required libraries for machine learning, data handling, and visualization are imported.

### 2️⃣ Dataset Generation
A realistic synthetic dataset is created using:
- Base customer spending values
- Polynomial growth pattern
- Random noise (to simulate real-world variability)

### 3️⃣ Data Visualization
Scatter plots reveal a **curved relationship** between customer experience and spending — confirming Linear Regression will underfit.

### 4️⃣ Linear Regression
A Linear Regression model is trained first.

- ❌ Straight line cannot fit curved data
- ❌ Model underfitting observed
- ❌ Lower R² Score

### 5️⃣ Polynomial Feature Transformation
Features are transformed using:

```python
PolynomialFeatures(degree=2)
```

This converts `x` → `[x, x²]`, enabling the model to learn curved patterns.

### 6️⃣ Polynomial Regression
A Polynomial Regression model is trained on the transformed features.

- ✅ Smooth curve fits the data well
- ✅ Predictions become more accurate
- ✅ Higher R² Score

### 7️⃣ Model Evaluation & Comparison

| Model                  | Curve Fit       | R² Score  |
|------------------------|-----------------|-----------|
| Linear Regression      | Straight line   | Lower     |
| Polynomial Regression  | Smooth curve    | Higher    |

---

## 📉 Visualization Results

| Model                 | Result                                      |
|-----------------------|---------------------------------------------|
| Linear Regression     | Straight line — underfits curved data       |
| Polynomial Regression | Smooth curve — accurately models the trend  |

---

## 💡 Key Learnings

- Difference between Linear and Polynomial Regression
- Why some datasets require non-linear modeling
- Importance of feature transformation
- How polynomial degree affects model complexity
- Role of R² Score in model evaluation
- How visualization aids in understanding data patterns

---

## 🚀 How to Run the Project

### Step 1 — Clone the Repository
```bash
git clone <repository-link>
```

### Step 2 — Install Required Libraries
```bash
pip install -r requirements.txt
```

### Step 3 — Run the Notebook

Open `polynomial_regression.ipynb` in:
- **Jupyter Notebook**, or
- **Google Colab**

---

## 📤 Output

The project generates:

- 📌 Scatter plot of raw customer data
- 📌 Linear Regression fit graph
- 📌 Polynomial Regression curve
- 📌 R² Score comparison between both models

---

## 🔮 Future Improvements

- [ ] Compare multiple polynomial degrees (2, 3, 4...)
- [ ] Apply Cross Validation for robust evaluation
- [ ] Experiment with Ridge & Lasso Regression
- [ ] Use a real-world e-commerce dataset
- [ ] Deploy model using **FastAPI**
- [ ] Integrate with **MongoDB** for data storage
- [ ] Containerize using **Docker**

---

## 👩‍💻 Author

**Sakshi Sunil Shinde**  
AI & Data Science Engineering Student

📌 Interests: Machine Learning · Data Analytics · Python Development · Data Visualization

---

## 📝 Conclusion

Polynomial Regression is a powerful technique for modeling **non-linear relationships** in data. This project clearly demonstrates how it outperforms simple Linear Regression in predicting customer spending behavior by learning curved patterns — making it highly applicable to real-world business and e-commerce scenarios.

---

> ⭐ *If you found this project helpful, consider giving it a star on GitHub!*
