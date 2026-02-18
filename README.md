# 📉 Six Sigma: Hypothesis Testing with R
![R](https://img.shields.io/badge/Language-R-blue.svg) ![Six Sigma](https://img.shields.io/badge/Methodology-Lean%20Six%20Sigma-orange.svg) ![Statistics](https://img.shields.io/badge/Focus-Hypothesis%20Testing-green.svg)

## 📖 Overview
This repository contains a comprehensive guide to **Hypothesis Testing** using RStudio. The project follows the **Six Sigma DMAIC** framework to identify relationships between variables, compare group means, and interpret statistical significance through p-values.

---

## 🗺️ The Hypothesis Testing Roadmap
Choosing the right test depends on your data type (Continuous vs. Discrete):

| Independent (X) | Dependent (Y) | Recommended Statistical Test |
| :--- | :--- | :--- |
| **Continuous** | **Continuous** | Correlation & Simple Linear Regression |
| **Continuous** | **Discrete** | Logistic Regression |
| **Discrete** | **Discrete** | Chi-Square Test |
| **Discrete** | **Continuous** | t-Tests (1-Sample/2-Sample) or ANOVA |



---

## 🛠️ Key Tasks & Analysis

### 1️⃣ Continuous X vs. Continuous Y
* **Method:** Pearson Correlation & Linear Regression (`lm()`).
* **Goal:** Determine if a relationship exists (e.g., Engine Size vs. MPG).
* **Visualization:** Scatterplots with regression lines and prediction intervals.

### 2️⃣ Continuous X vs. Discrete Y
* **Method:** Logistic Regression (`glm(family = "binomial")`).
* **Goal:** Predict binary outcomes (e.g., Hours Studied vs. Exam Result: Pass/Fail).

### 3️⃣ Discrete X vs. Discrete Y
* **Method:** Chi-Square Test (`chisq.test()`).
* **Goal:** Test independence between categorical variables (e.g., Property Type vs. Age Category).

### 4️⃣ Discrete X vs. Continuous Y (Group Comparisons)
Before testing, we analyze:
* **Stability:** XMR Charts and Western Electric Rules.
* **Shape:** Anderson-Darling Normality Test (`ad.test()`).
* **Spread:** Bartlett’s Test for Homogeneity of Variance.

| If Data Is... | Use This Test |
| :--- | :--- |
| **Normal (2 Groups)** | 2-Sample t-Test |
| **Non-Normal (2 Groups)** | Wilcoxon Rank Sum / Mood's Median |
| **3+ Groups** | ANOVA (Normal) or Kruskal-Wallis (Non-Normal) |

---

## 📋 Decision Rule
> **Reject the Null Hypothesis ($H_0$) if $p \leq 0.05$.** > This indicates that the observed effect is statistically significant.

---

## 🚀 How to Run the Script
1.  **Environment:** Open the script in **RStudio**.
2.  **Data:** Ensure the `.csv` files (e.g., `ContX vs ContY.csv`) are in your working directory.
3.  **Execute:** Select the code block and hit the `Run` button or use `Ctrl+Enter`.

