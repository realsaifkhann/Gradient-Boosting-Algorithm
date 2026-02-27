# 🚀 Gradient Boosting Algorithm 

## What is Gradient Decent?

Gradient Descent is an optimization algorithm used to minimize a loss function by iteratively updating model parameters in the opposite direction of the gradient. 
The update rule is θ = θ − η∇J(θ), where η is the learning rate.

---

## 🧠 What is Gradient Boosting?

**Gradient Boosting** is an ensemble technique that builds models **sequentially**, where each new model tries to correct the **errors (residuals)** of the previous model using **gradient descent optimization**.

Unlike AdaBoost (which adjusts sample weights), Gradient Boosting improves performance by **fitting new models to residual errors directly**.

---

# 🎯 Core Idea 

1. Create a base model
2. Measure how wrong it is
3. Train a new model to predict those errors
4. Add the correction to the previous model
5. Repeat

👉 Each model reduces the remaining error.

---

# 📊 How It Works (Step-by-Step)

Assume regression problem first.

---

## Step 1️⃣: Initialize Model

Start with a simple prediction (usually mean of target):

[
F_0(x) = \text{mean}(y)
]

---

## Step 2️⃣: Compute Residuals

[
r_i = y_i - F(x_i)
]

These residuals show how wrong the model is.

---

## Step 3️⃣: Train New Tree on Residuals

Fit a small decision tree to predict residuals.

---

## Step 4️⃣: Update Model

[
F_m(x) = F_{m-1}(x) + \eta \cdot h_m(x)
]

Where:

* ( h_m(x) ) = new tree
* ( \eta ) = learning rate

---

## Step 5️⃣: Repeat

Each iteration reduces remaining error.

---

# 🔥 Why It’s Called “Gradient” Boosting?

Because it minimizes loss using **gradient descent**.

Instead of directly minimizing error, it:

* Computes gradient of loss function
* Trains tree to predict negative gradient

That’s why it works for:

* Regression
* Classification
* Custom loss functions

---

# 📈 Gradient Boosting for Regression

## 🎯 Goal:

Minimize loss (commonly Mean Squared Error)

Loss function:
[
L = \frac{1}{n} \sum (y_i - \hat{y}_i)^2
]

Each new tree reduces squared error.

---

# 📊 Gradient Boosting for Classification

Instead of residuals, it minimizes **log loss**.

Final prediction:
[
P(y=1|x) = \sigma(F(x))
]

Where:

* ( \sigma ) = sigmoid function

Used in binary classification.

---

# 🆚 Gradient Boosting vs AdaBoost

| AdaBoost                | Gradient Boosting     |
| ----------------------- | --------------------- |
| Adjusts sample weights  | Fits residual errors  |
| Uses exponential loss   | Uses gradient descent |
| Less flexible           | More flexible         |
| More sensitive to noise | More controlled       |

---

# ⚙️ Important Hyperparameters

* `n_estimators` → number of trees
* `learning_rate (η)` → step size
* `max_depth` → tree complexity
* `subsample` → stochastic gradient boosting

---

# 📉 Bias–Variance Behavior

* Reduces bias gradually
* Low learning rate → better generalization
* Too many trees → overfitting

---

# 💡 Why It Works So Well

✔ Builds model stage-wise
✔ Optimizes arbitrary loss function
✔ Handles non-linear relationships
✔ Powerful for structured/tabular data

---

# 🎯 Interview Questions & Answers

### ❓ How does Gradient Boosting reduce underfitting?

By sequentially fitting residuals and reducing bias step by step.

---

### ❓ Why use learning rate?

To control how much each tree contributes and prevent overfitting.

---

### ❓ What happens if learning rate is very high?

Model may overfit quickly.

---

### ❓ Why is Gradient Boosting better than a single decision tree?

Because it builds many small trees that correct each other, reducing bias significantly.

---

# 🏁 One-Line Interview Summary

> Gradient Boosting builds trees sequentially where each new tree learns from the errors of the previous model using gradient descent to minimize loss.
