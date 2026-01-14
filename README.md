# Inferential Statistics & Hypothesis Testing Suite

A comprehensive guide and implementation of foundational inferential statistics concepts, including Hypothesis Testing, Z-tests, T-tests, ANOVA, and Chi-Square tests using Python.

## Overview

This project serves as a practical implementation of inferential statistics. It transitions from descriptive statistics (describing data) to inferential statistics—drawing conclusions about a population based on sample data. The notebook provides theoretical context for hypothesis testing and applies these concepts to real-world scenarios such as business quality control, fitness program effectiveness, and marketing channel analysis.

## Dataset

- **Source:** Synthetic and problem-specific datasets defined within the notebook for statistical demonstration.
- **Key Examples:**
  - **Student heights:** Comparing population mean vs. sample mean.
  - **Fitness records:** Weight measurements before and after a training program.
  - **Industrial manufacturing:** Measuring factory bolt diameters for quality control.
  - **Fast food weights:** Analyzing McDonald's burger outlet consistency.
  - **Marketing channels:** Sales data across TV, Social Media, and Radio.

## Objectives

- Understand the fundamental principles of **Hypothesis Testing**, including Null ($H_0$) and Alternative ($H_1$) hypotheses.
- Implement and interpret **Z-tests** for large sample sizes ($n \ge 30$).
- Master **T-tests** for smaller samples, including one-sample and paired (before/after) tests.
- Perform **ANOVA** (Analysis of Variance) to compare means across three or more independent groups.
- Utilize **Chi-Square tests** for goodness-of-fit to check if observed distributions match expected proportions.

## Methods and Analysis

The notebook includes the following steps:

- **Statistical Foundation**
  - Definitions of Population vs. Sample means.
  - Explanation of the **Central Limit Theorem (CLT)** and Standard Error.
  - Visualization of the **Gaussian/Normal Distribution** and Confidence Intervals.



- **Hypothesis Framework**
  - Formulating the Null ($H_0$) and Alternative ($H_1$) hypotheses.
  - Decision making using **p-values** and **alpha ($\alpha$) levels** (typically 0.05).
  - Understanding Type I and Type II errors through a confusion matrix.

- **Practical Testing**
  - **Z-Test:** Comparing school heights and math scores to national averages.
  - **T-Test:** Analyzing weight loss in a 4-week fitness program (Paired T-test) and factory bolt precision (One-sample T-test).
  - **F-Test:** Comparing the variance of burger weights between different restaurant outlets.
  - **One-Way ANOVA:** Determining which marketing channel (TV, Social Media, or Radio) is most effective for sales.
  - **Chi-Square Test:** Evaluating the "Goodness of Fit" for categorical distributions (e.g., comparing observed vs. expected fruit distribution).

## Tech Stack

- **Language:** Python 3
- **Libraries:**
  - `numpy`: For mathematical operations and square root calculations.
  - `pandas`: For structured data manipulation (DataFrames).
  - `scipy.stats`: The core library used for Z, T, F, ANOVA, and Chi-Square statistical functions.
- **Environment:** Jupyter / Google Colab

## How to Run

1. **Clone this repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/inferential-statistics-testing-suite.git
   cd inferential-statistics-testing-suite

2. **Create and activate a virtual environment (optional but recommended):**
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate

3. **Install dependencies:**
   pip install numpy pandas scipy

4. **Open the notebook:**
   jupyter notebook 10_inferential_statistics_test_types.ipynb
