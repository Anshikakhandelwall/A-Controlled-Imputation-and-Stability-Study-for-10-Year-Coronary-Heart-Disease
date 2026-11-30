# A-Controlled-Imputation-and-Stability-Study-for-10-Year-Coronary-Heart-Disease
Does the Missing-Data Strategy Matter? A Controlled Imputation and Stability Study for 10-Year Coronary Heart Disease Risk Prediction on the Framingham Dataset


## 1. Overview

This repository accompanies the research manuscript **"Does the Missing-Data Strategy Matter? A Controlled Imputation and Stability Study for 10-Year Coronary Heart Disease Risk Prediction on the Framingham Dataset."**

Missing values are a common challenge in clinical datasets. Although several advanced imputation techniques are available, their ability to recover missing values does not necessarily translate into better predictive performance.

This study investigates whether the choice of missing-data handling strategy significantly affects model discrimination, calibration, computational efficiency and the stability of experimental conclusions in 10-year Coronary Heart Disease (CHD) risk prediction.

The research compares nine missing-data strategies across three machine learning models using repeated cross-validation, controlled missingness simulations and statistical significance testing.

## 2. Research Objectives

- Evaluate the impact of different imputation strategies on CHD risk prediction.
- Investigate whether improved imputation accuracy leads to improved predictive performance.
- Examine model behaviour under different missingness mechanisms and missingness rates.
- Analyse the stability of imputation strategy rankings across repeated cross-validation.
- Compare the computational cost of simple and advanced imputation techniques.
- Determine whether the benefits of multiple-imputation ensembling arise from imputation or model averaging.
- Establish a reproducible and leakage-safe experimental framework.

## 3. Research Questions

1. Does the choice of imputation strategy significantly affect model discrimination and calibration?
2. Does more accurate reconstruction of missing values improve downstream prediction?
3. How do missingness mechanisms, rates and dependence strengths affect model performance?
4. Are the rankings of imputation strategies consistent across repeated experiments?
5. Can simple bootstrap ensembling reproduce the benefits of multiple-imputation ensembling?


## 4. Dataset

The study uses a publicly available extract of the Framingham Heart Study dataset obtained from Kaggle.

**Dataset:** [Framingham Heart Disease Dataset]

| Dataset characteristic | Value |
|---|---:|
| Total records | 4,240 |
| Predictor variables | 15 |
| Target variable | TenYearCHD |
| Positive CHD cases | 644 |
| CHD prevalence | 15.2% |
| Complete records | 3,658 |
| Records with missing values | 582 |
| Records affected by missingness | 13.7% |
| Variables containing missing values | 7 |

### Missing Value Distribution

| Variable | Missing values | Percentage |
|---|---:|---:|
| Glucose | 388 | 9.15% |
| Education | 105 | 2.48% |
| Blood pressure medication | 53 | 1.25% |
| Total cholesterol | 50 | 1.18% |
| Cigarettes per day | 29 | 0.68% |
| BMI | 19 | 0.45% |
| Heart rate | 1 | 0.02% |

The target variable, `TenYearCHD`, represents whether an individual experienced coronary heart disease within a ten-year period.

## 5. Missing-Data Strategies

Nine missing-data handling strategies were investigated.

| ID | Strategy | Description |
|---|---|---|
| S1 | Median/Mode | Baseline strategy using median and mode imputation |
| S2 | Mean/Mode | Mean for continuous and mode for categorical variables |
| S3 | KNN Imputation | Nearest-neighbour imputation with k = 5 |
| S4 | Iterative Bayesian Ridge | Chained-equation-style imputation using Bayesian Ridge |
| S5 | Iterative Extra Trees | Iterative imputation using an Extra Trees regressor |
| S6 | Median/Mode + Indicators | Baseline imputation with binary missingness indicators |
| S7 | Multiple-Imputation Ensemble | Averaging predictions from five stochastic imputations |
| S8 | Native Missing-Value Handling | Direct handling of missing values by supported tree models |
| S9 | Complete-Case Training | Training on complete records with median/mode imputation for test records |

Native missing-value handling is evaluated only for Random Forest and LightGBM.



## 6. Machine Learning Models

### Logistic Regression

A linear classification model with L2 regularization and C = 1, used to evaluate the effect of imputation on a relatively simple predictive model.

### Random Forest

An ensemble learning model consisting of 100 decision trees, capable of capturing nonlinear relationships between clinical variables.

### LightGBM

A gradient-boosting framework used to evaluate predictive performance and native missing-value handling.

No hyperparameter tuning was performed, allowing the study to focus on the effects of missing-data strategies rather than differences in model optimization.



## 7. Experimental Methodology

The research is organized into three major experiments and an additional ensembling control.

### E1 — Real-Data Imputation Comparison

All nine missing-data strategies are evaluated on the original Framingham dataset.

- Repeated stratified 5-fold cross-validation
- 10 independent repeats
- 50 evaluation folds
- Fixed random seed: 42
- Fold-level performance measurement
- Corrected paired statistical comparisons
- 95% confidence intervals
- Holm correction for multiple comparisons within each model–metric family

All preprocessing operations are fitted exclusively on training folds to prevent data leakage.

### E2 — Controlled Missingness Experiment

Artificial missing values are introduced into the 3,658 complete records to evaluate imputation accuracy against known ground-truth values.

The following variables are masked:

- Glucose
- Total cholesterol
- Body Mass Index (BMI)
- Cigarettes per day

Three missingness mechanisms are investigated.

| Mechanism | Description |
|---|---|
| MCAR | Missing Completely at Random |
| MAR | Missing at Random, dependent on observed age and systolic blood pressure |
| MNAR | Missing Not at Random, dependent on the variable's own value |

**Experimental configuration:**

| Parameter | Configuration |
|---|---|
| Masking rates | 10%, 20%, 40% |
| MAR/MNAR dependence strengths | 0.5, 1.5, 3.0 |
| Missingness scenarios | 21 |
| Replicates per scenario | 8 |
| Total scenario–replicate combinations | 168 |
| Downstream models | Logistic Regression and LightGBM |
| Imputation error metric | Normalized Root Mean Squared Error |

This experiment separates the accuracy of missing-value reconstruction from its impact on downstream classification performance.

### E3 — Stability Analysis

The stability of imputation strategy rankings is evaluated across the ten cross-validation repeats.

The analysis includes:

- Mean strategy rank
- Frequency of first-place rankings
- Ranking distributions
- Kendall's coefficient of concordance (W)

This experiment investigates whether conclusions about the best imputation strategy remain consistent across different data splits.

### C1 — Ensembling Control

A bootstrap-based ensembling control is introduced to determine whether improvements associated with multiple-imputation ensembling are caused by better imputation or model averaging.

Five models are trained on bootstrap samples using median/mode imputation, and their predicted probabilities are averaged.

The results are compared against the multiple-imputation ensemble.



## 8. Research Workflow

```text
Framingham Dataset
        |
        v
Missingness Analysis
        |
        v
Experimental Design
        |
        +-- E1: Real-Data Comparison
        |
        +-- E2: Controlled Missingness
        |
        +-- E3: Ranking Stability
        |
        +-- C1: Ensembling Control
        |
        v
Leakage-Safe Preprocessing
        |
        v
Machine Learning Models
        |
        v
Performance Evaluation
        |
        v
Statistical Analysis
        |
        v
Results and Research Findings
```


## 9. Evaluation Metrics

| Metric | Purpose |
|---|---|
| PR-AUC | Primary metric for discrimination on imbalanced data |
| ROC-AUC | Overall discrimination ability |
| Brier Score | Accuracy of predicted probabilities |
| Calibration Slope | Agreement between predicted risks and observed outcomes |
| NRMSE | Accuracy of missing-value reconstruction |
| PR-AUC Loss | Performance degradation caused by artificial missingness |
| Kendall's W | Agreement between strategy rankings across repeats |
| Execution Time | Computational efficiency |

PR-AUC is selected as the primary evaluation metric because of the relatively low prevalence of positive CHD cases.

## 10. Experimental Results

### Mean PR-AUC Across 50 Cross-Validation Folds

| Strategy | Logistic Regression | Random Forest | LightGBM |
|---|---:|---:|---:|
| Median/Mode | 0.3446 | 0.3072 | 0.2827 |
| Mean/Mode | 0.3441 | 0.3108 | 0.2816 |
| KNN | 0.3455 | 0.3084 | 0.2805 |
| Iterative Bayesian Ridge | 0.3448 | 0.3094 | 0.2787 |
| Iterative Extra Trees | 0.3452 | 0.3086 | 0.2814 |
| Median/Mode + Indicators | **0.3466** | 0.3080 | 0.2833 |
| Multiple-Imputation Ensemble | 0.3445 | **0.3159** | **0.2922** |
| Native Missing-Value Handling | N/A | 0.3062 | 0.2864 |
| Complete-Case Training | 0.3428 | 0.3063 | 0.2767 |

Bold values represent the highest observed mean PR-AUC for each model, not statistically significant superiority.

### Ranking Stability

| Model | Kendall's W |
|---|---:|
| Logistic Regression | 0.59 |
| Random Forest | 0.29 |
| LightGBM | 0.51 |

The results indicate that imputation strategy rankings are only partially reproducible across repeated evaluations.



## 11. Key Research Findings

### Advanced imputation does not necessarily improve prediction

Iterative imputation reduced missing-value reconstruction error by approximately 18–23% compared with median imputation. However, this improvement did not translate into substantial gains in predictive performance.

### No statistically significant PR-AUC improvement

None of the evaluated strategies significantly outperformed the median/mode baseline in PR-AUC.

- Smallest unadjusted p-value: 0.21
- Holm-adjusted p-values: 1.0

These results indicate insufficient evidence of a difference rather than proof of statistical equivalence.

### Missingness mechanisms matter

The missingness mechanism and its dependence strength generally had a greater impact on predictive performance, particularly for Logistic Regression, than the choice of imputation technique.

### Ensembling explains the apparent improvement

The performance improvements observed with multiple-imputation ensembling were largely reproduced using simple bootstrap ensembling with median/mode imputation.

This suggests that model averaging, rather than improved missing-value reconstruction, explains the observed benefit.

### Complex imputation increases computational cost

For Logistic Regression, iterative Extra Trees imputation was approximately 54 times slower than median/mode imputation, while multiple-imputation ensembling was approximately 79 times slower.

### Logistic Regression provides strong baseline performance

Logistic Regression achieved the highest mean PR-AUC among the evaluated model families and demonstrated better baseline calibration than Random Forest and LightGBM.

## 12. Research Contributions

- A controlled comparison of nine missing-data handling strategies.
- Evaluation across three machine learning model families.
- Repeated cross-validation instead of relying on a single train-test split.
- Ground-truth evaluation of missing-value reconstruction.
- Investigation of MCAR, MAR and MNAR mechanisms at multiple dependence strengths.
- Separation of imputation accuracy from downstream predictive performance.
- Bootstrap ensembling control to investigate the source of performance improvements.
- Statistical significance testing and ranking stability analysis.
- A reproducible, leakage-safe evaluation framework for clinical machine learning research.

## 13. Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Experimental implementation |
| Scikit-learn | Machine learning, preprocessing and imputation |
| LightGBM | Gradient-boosting classification |
| Statsmodels | Statistical analysis |
| Google Colab | Notebook execution and experimentation |
| GitHub | Research code sharing and reproducibility |



## 14. Running the Notebook

### Using Google Colab

1. Download the `.ipynb` notebook from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload the downloaded notebook.
4. Download `framingham.csv` from the dataset link provided above.
5. Upload the dataset to the Colab environment.
6. Install the required dependencies.
7. Update the dataset path if necessary.
8. Run all notebook cells sequentially.

The complete experimental pipeline may require considerable execution time due to repeated cross-validation, iterative imputation and controlled masking experiments.

### Running Locally

Install the dependencies using the accompanying requirements file, once available:

```bash
pip install -r requirements.txt
```

Launch the notebook using Jupyter:

```bash
jupyter notebook
```

Open the research notebook and execute the cells in their original order.

## 15. Reproducibility

The experimental design incorporates the following practices:

- Fixed random seeds for models, imputers and data splits.
- Identical evaluation folds for paired strategy comparisons.
- Training-fold-only fitting of imputers, scalers and encoders.
- Exclusion of the target variable from imputation.
- Repeated stratified cross-validation.
- Controlled masking with known ground-truth values.
- Statistical correction for overlapping cross-validation folds.
- Multiple-comparison correction.
- Evaluation of computational efficiency.

The manuscript follows TRIPOD+AI reporting guidance as applicable to a methodological comparison study.



correction.
- Evaluation of computational efficiency.

The manuscript follows TRIPOD+AI reporting guidance as applicable to a methodological comparison study.

## 16. Research Visualizations

The experimental analysis includes the following visualizations:

1. Missing-value distribution and missingness patterns.
2. PR-AUC distributions across cross-validation folds.
3. Paired PR-AUC differences with 95% confidence intervals.
4. Imputation error under different missingness mechanisms.
5. Predictive performance loss heatmaps.
6. Strategy ranking distributions across repeated evaluations.

These visualizations support the interpretation of experimental results and the stability of research conclusions.

## 17. Limitations

- The study is conducted on a single Framingham dataset extract.
- No independent external validation cohort is included.
- The original dataset has relatively modest missingness.
- The true missingness mechanism of the original dataset is unknown.
- Controlled masking represents simulated rather than confirmed real-world missingness mechanisms.
- Models are evaluated without hyperparameter tuning.
- Small performance differences may remain statistically undetected.
- Findings may not generalize to datasets with extensive or highly informative missingness.


## 18. Future Scope

- External validation using independent cardiovascular datasets.
- Evaluation on datasets with higher missingness rates.
- Investigation of additional missing-data mechanisms.
- Comparison with MissForest and MICE implementations.
- Evaluation of hyperparameter-tuned machine learning models.
- Investigation of calibration-aware training approaches.
- Extension of controlled masking experiments to additional clinical variables.

## 19. Conclusion

The findings suggest that increasing the complexity of an imputation method does not necessarily improve clinical risk prediction.

Although advanced iterative methods reconstruct missing values more accurately, their predictive benefits remain limited on the evaluated Framingham dataset.

A simple median/mode imputation strategy, implemented within a leakage-safe preprocessing pipeline, provides a computationally efficient and defensible baseline for this dataset.

The study emphasizes the importance of repeated evaluation, statistical testing, controlled experimentation and reproducibility when comparing missing-data strategies in clinical machine learning.



## 20. Authors

| Author | Affiliation |
|---|---|
| Anshika Khandelwal | Department of Computer Science and Engineering, ITM University |
| Unnati Mangal | Department of Computer Science and Engineering, ITM University |
| Pallavi Khatri | Department of Computer Science and Engineering, ITM University |

**Institution:** ITM University, Gwalior, Madhya Pradesh, India.


## 21. Citation

If you use this research, experimental methodology or implementation in your work, please cite the accompanying manuscript.


## 22. Disclaimer

This repository is intended for academic research and educational purposes only. The experimental models are not intended for clinical diagnosis, medical decision-making or real-world clinical deployment.

---

**Research Areas:** Machine Learning · Missing Data Analysis · Clinical Risk Prediction · Statistical Analysis · Model Reliability · Reproducible Research
