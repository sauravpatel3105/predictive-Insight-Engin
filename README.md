# predictive-Insight-Engin

##  Project Workflow

### 1. Data Understanding & Preparation
- Loaded dataset using Pandas
- Removed missing values
- Identified independent and dependent variables
- Performed train-test split

### 2. Data Visualization
- Pairplot visualization
- Correlation Heatmap

### 3. Simple Linear Regression (SLR)
- Used one feature for prediction
- Evaluated performance using:
  - MSE
  - MAE
  - RMSE
  - R² Score
  - Adjusted R²

### 4. Multiple Linear Regression (MLR)
- Used all relevant features
- Compared performance with SLR

### 5. Polynomial Regression
- Implemented Polynomial Regression (Degree = 2)
- Compared performance visually and numerically

### 6. Gradient Descent Optimization
Implemented:
- Batch Gradient Descent
- Stochastic Gradient Descent (SGD)
- Mini-Batch Gradient Descent

### 7. Bias-Variance Analysis
- Underfitting in SLR
- Balanced performance in MLR
- Mild overfitting in Polynomial Regression

---

## 📊 Model Evaluation Metrics
The following metrics were used:

- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score
- Adjusted R² Score

##  Results & Insights
### Best Performing Model
**Multiple Linear Regression (MLR)** provided the best balance between accuracy, interpretability, and stability.

### Gradient Descent Findings
- Batch GD → Stable convergence
- SGD → Faster but noisy
- Mini-Batch GD → Best balance of speed and stability

### Business Insight
House prices depend on multiple factors such as:
- Area
- Location score
- Property age
- Bedrooms & Bathrooms

##  How to Run the Project

### Step 1: Install Required Libraries
```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
