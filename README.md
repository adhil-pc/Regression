# Regression.

A comprehensive collection of Jupyter Notebooks, datasets, and study notes covering core **Regression Algorithms** in Machine Learning—from **Simple and Multiple Linear Regression** to **Polynomial Regression** and **Regularization techniques (Ridge & Lasso)**.

---

## 📂 Repository Structure

### 1️⃣ Core Regression Notebooks

| File | Description |
| :--- | :--- |
| **`simplelinear.ipynb`** | Implementation of Simple Linear Regression with a single independent variable, best-fit line visualization, and error metrics. |
| **`multipleLR.ipynb`** | Multiple Linear Regression modeling with multiple features, feature scaling, and multicollinearity checks. |
| **`polynomialLR.ipynb`** | Polynomial Regression for capturing non-linear relationships and analyzing bias-variance trade-offs. |
| **`RidgeRegression.ipynb`** | L2 Regularization (`Ridge`) implementation to prevent overfitting and shrink model coefficients. |
| **`LassoRegression.ipynb`** | L1 Regularization (`Lasso`) implementation for feature selection and coefficient sparsity. |

### 2️⃣ Practice & Hands-On Notebooks

| File | Description |
| :--- | :--- |
| **`practicLR.ipynb`** | Hands-on exercises and model evaluation for Simple Linear Regression. |
| **`practiceMLR.ipynb`** | Practice problems and workflows for Multiple Linear Regression. |
| **`practiceRR.ipynb`** | Exercises tuning regularization strength ($\alpha$) with Ridge Regression. |
| **`practiceLassoR.ipynb`** | Practice notebooks applying Lasso Regression for feature selection. |
| **`practce.ipynb`** | General regression experimentation, preprocessing, and metric comparison exercises. |

### 3️⃣ Datasets

| File | Description |
| :--- | :--- |
| **`study.csv`** | Dataset mapping study hours to exam scores, used for Simple Linear Regression. |
| **`placement.csv`** | Student CGPA and placement package dataset for linear modeling. |
| **`house_price.csv`** | Real estate features and property prices for Multiple and Regularized Regression. |
| **`car_price.csv`** | Vehicle specifications and market prices used for multi-feature price prediction. |

### 4️⃣ Reference Materials

| File | Description |
| :--- | :--- |
| **`Regression.pdf`** | Study notes covering regression assumptions, cost functions (MSE, RMSE, MAE), $R^2$ score, and L1/L2 regularization theory. |

---

## 🛠️ Technologies & Libraries Used

* **Language:** Python 3.x
* **Environment:** Jupyter Notebook
* **Core Libraries:**
  * `numpy` & `pandas` (Data manipulation and numerical computation)
  * `scikit-learn` (`LinearRegression`, `PolynomialFeatures`, `Ridge`, `Lasso`, `train_test_split`, evaluation metrics)
  * `matplotlib` & `seaborn` (Regression line plots, residual analysis, and correlation heatmaps)

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com](https://github.com/adhil-pc/Regression)
cd Regression
```

### 2. Set Up Virtual Environment & Install Dependencies
```bash
python -m venv venv
# Activate on Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# Activate on Linux/macOS:
# source venv/bin/activate

pip install numpy pandas scikit-learn matplotlib seaborn jupyter
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook
```
Open any `.ipynb` file from the repository to explore the models, visualizations, and evaluation metrics.

---

## 📊 Key Concepts Covered

* **Linear & Non-Linear Modeling:** Ordinary Least Squares (OLS), gradient descent, and polynomial feature transformations.
* **Regularization:** Controlling model complexity and overfitting using **Ridge ($L_2$)** and **Lasso ($L_1$)** penalties.
* **Model Evaluation:** Measuring regression performance using **MSE**, **RMSE**, **MAE**, **$R^2$**, and **Adjusted $R^2$**.
