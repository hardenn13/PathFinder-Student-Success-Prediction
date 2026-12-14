# PathFinder — Student Success and Dropout Prediction

**Université PSL | International Bachelor of Science in Artificial Intelligence**  
Machine Learning I — Academic Group Project, 2026

## Project Overview

PathFinder is a machine learning project exploring how early academic, behavioural and contextual indicators can be used to identify students at risk of academic failure or dropout.

The project addresses two complementary predictive tasks:

- **Regression:** Predicting students' final academic grades.
- **Classification:** Estimating the probability of student dropout to support early intervention.

Beyond predictive performance, the project investigates model interpretability, statistical limitations and the challenges associated with applying machine learning to educational decision-making.

## Dataset

The project uses a synthetic educational dataset provided as part of the Machine Learning I course at Université PSL.

| Characteristic | Value |
|---|---|
| Total observations | 1,400 |
| Training observations | 1,100 |
| Test observations | 300 |
| Input features | 12 |
| Dropout prevalence (training set) | 15% |
| Regression target | Final grade (0–100) |
| Classification target | Dropout status |

Input features include attendance, assignment completion, previous academic performance, study habits, financial stress and other contextual indicators.

All observations were artificially generated and do not represent real student records.

## Experimental Methodology

Our approach followed a progressive, evidence-driven modelling strategy, starting with simple baselines and increasing model complexity only where justified by the experimental results.

### Exploratory Data Analysis

- Feature distributions and correlation analysis
- Target distribution and class imbalance analysis
- Principal Component Analysis (PCA)
- Identification of relevant behavioural and academic indicators

### Regression

Several modelling approaches were investigated:

- Dummy regression baseline
- Linear regression
- Ridge and Lasso regression
- Random Forest
- Gradient Boosting
- Polynomial and weighted regression approaches
- Stacking and cross-validation

The objective was to investigate whether additional model complexity could improve predictive performance and reduce systematic prediction errors.

### Classification

The classification task prioritised identifying students at risk of dropout rather than maximising overall accuracy.

The methodology included:

- Logistic regression and tree-based models
- SMOTE for class imbalance
- LightGBM
- Probability calibration
- Recall-oriented model evaluation
- Precision, F1-score and ROC-AUC analysis

### Explainable Machine Learning

To investigate model behaviour beyond aggregate performance metrics, the project explored:

- SHAP for feature importance and prediction interpretability
- DiCE for counterfactual explanations
- K-Means clustering for identifying student profiles
- UMAP for low-dimensional visualisation

## Key Findings

- Linear regression models explained approximately 81% of the variance in final grades, establishing a strong predictive baseline.
- Increasing model complexity did not necessarily improve regression performance.
- L1 regularisation provided advantages in model interpretability and feature selection.
- Attendance and assignment completion emerged as particularly informative predictive features.
- Class imbalance made accuracy alone an insufficient evaluation metric for dropout prediction.
- Systematic prediction errors among low-performing students remained a challenge despite testing alternative modelling strategies.

These findings highlight the importance of understanding the underlying structure of the data rather than assuming that more complex models will produce better results.

## Final Model Selection

| Predictive task | Selected approach |
|---|---|
| Final grade prediction | Stacked Lasso with cross-validation |
| Dropout risk prediction | Logistic regression with isotonic calibration |

The final approaches were selected according to the project's evaluation objectives, balancing predictive performance, interpretability and the consequences of prediction errors.

Detailed experimental results and visualisations are available in the project notebook.

## Limitations and Responsible Deployment

Although the models demonstrate promising predictive capabilities within the experimental dataset, several limitations must be considered:

- Synthetic data may not accurately represent real-world educational environments.
- Underrepresented student profiles may experience larger prediction errors.
- Predictive relationships should not be interpreted as causal relationships.
- False positives and false negatives have different consequences in educational decision-making.
- Further external validation and fairness assessment would be necessary before real-world deployment.

PathFinder is an academic proof of concept rather than a production-ready decision-making system.

## Technologies and Tools

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Scikit-learn
- LightGBM
- Imbalanced-learn
- SHAP
- DiCE
- UMAP

## Repository Structure

    PathFinder-Student-Success-Prediction/
    ├── data/
    │   ├── README.md
    │   ├── train_set.csv
    │   └── test_set.csv
    ├── PathFinder.ipynb
    ├── Presentation.pdf
    ├── requirements.txt
    ├── README.md
    └── .gitignore

## Project Materials

- [Machine Learning Notebook](PathFinder.ipynb)
- [Project Presentation](Presentation.pdf)
- [Dataset Documentation](data/README.md)

## Authors

- Marcos Almodovar
- Yani Boukrif
- Emanuele Restivo

Collaboratively developed as part of the Machine Learning I course within the International Bachelor of Science in Artificial Intelligence at Université PSL, Paris, France.
