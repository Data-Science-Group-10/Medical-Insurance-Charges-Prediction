# Medical Insurance Charges Prediction Using Machine Learning

**Group 10 | Techcrush Data Science Bootcamp | Cohort 9**

## 1. Project Overview

Medical insurance costs vary considerably across individuals due to differences in demographic and lifestyle characteristics. Understanding these variations can help support cost estimation and data-informed decision-making.

This project applies machine learning regression techniques to predict individual medical insurance charges using demographic and health-related variables.

The project follows a structured data science workflow, covering data cleaning, exploratory data analysis (EDA), feature preparation, model development, evaluation and interpretation.

Five regression approaches were evaluated to identify the model that provided the strongest predictive performance on the test dataset.

## 2. Project Objectives

The main objectives of this project are to:

- Explore the characteristics and distribution of medical insurance charges.
- Identify relationships between insurance charges and selected demographic and lifestyle variables.
- Prepare and transform the dataset for machine learning.
- Develop and compare different regression models.
- Evaluate model performance using appropriate regression metrics.
- Identify important predictors and derive practical recommendations from the findings.

## 3. Dataset Description

The project uses the Medical Insurance Cost dataset (`insurance.csv`), obtained from Kaggle.

The original dataset contains **1,338 observations and 7 columns**, comprising six predictor variables and one target variable.

| Variable | Description | Type |
|---|---|---|
| age | Age of the beneficiary | Numerical |
| sex | Sex of the beneficiary | Categorical |
| bmi | Body Mass Index | Numerical |
| children | Number of children covered by the insurance | Numerical |
| smoker | Smoking status | Categorical |
| region | Residential region | Categorical |
| charges | Individual medical insurance charges | Target |

**Target variable:** `charges`

The six remaining variables were used as predictors.

## 4. Data Cleaning and Preparation

The dataset was inspected and cleaned before analysis and modelling.

The major data preparation activities included:

- Inspection of dataset dimensions and variable data types.
- Missing-value assessment.
- Duplicate-record identification and removal.
- Standardisation of categorical text values.
- Removal of an unnecessary index column.
- Creation of additional descriptive categories for exploratory analysis.

One exact duplicate record was identified and removed, reducing the dataset from 1,338 to **1,337 unique observations**. No missing values were identified.

Categorical predictors were converted into numerical representations using One-Hot Encoding during model preprocessing.

The original six predictor variables were retained for the baseline modelling workflow.

## 5. Exploratory Data Analysis

Exploratory Data Analysis was conducted using univariate, bivariate and multivariate techniques.

The analysis examined the distribution of numerical and categorical variables and investigated their relationships with medical insurance charges.

Key findings included:

- Insurance charges exhibited a positively skewed distribution, with a smaller number of individuals recording substantially higher charges.
- Smoking status showed a substantial difference in insurance charges between smokers and non-smokers.
- Age demonstrated a positive association with insurance charges.
- BMI showed a stronger relationship with charges among smokers than among non-smokers.
- The combined analysis of age, BMI and smoking status provided additional insight into variations in insurance costs.

These findings informed the subsequent model development and interpretation.

## 6. Machine Learning Methodology

The project was approached as a supervised regression problem, with medical insurance charges as the target variable.

The modelling workflow included:

1. Separating the predictor variables and target variable.
2. Splitting the dataset into training and testing subsets using an 80:20 ratio.
3. Preprocessing categorical variables using One-Hot Encoding.
4. Training and evaluating regression models.
5. Applying five-fold cross-validation for model assessment.
6. Using GridSearchCV for Random Forest hyperparameter optimisation.
7. Comparing model performance using MAE, RMSE and R².

### Models Evaluated

Five regression approaches were considered:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree Regression
- Random Forest Regression

The unrestricted and tuned Decision Tree configurations were evaluated separately to examine the effect of controlling model complexity.

### Evaluation Metrics

| Metric | Interpretation |
|---|---|
| Mean Absolute Error (MAE) | Average absolute difference between actual and predicted charges |
| Root Mean Squared Error (RMSE) | Measures prediction error while penalising larger errors more heavily |
| R-squared (R²) | Measures the proportion of variation in the target explained by the model relative to a mean-prediction baseline |

## 7. Model Performance and Results

The models were evaluated on a held-out test dataset.

| Model | Test MAE ($) | Test RMSE ($) | Test R² |
|---|---:|---:|---:|
| Linear Regression | 4,177.05 | 5,956.34 | 0.807 |
| Decision Tree (Unrestricted) | 2,729.49 | 5,768.97 | 0.819 |
| Decision Tree (Tuned) | 2,654.70 | 4,409.11 | 0.894 |
| Random Forest (Tuned) | **2,376.74** | **4,206.33** | **0.904** |

Ridge and Lasso Regression were additionally assessed using five-fold cross-validation, with MAE values of $4,232.15 and $4,221.79, respectively.

### Best-Performing Model

The tuned Random Forest Regression model achieved the strongest test performance among the evaluated configurations.

Its test results were:

- **MAE:** $2,376.74
- **RMSE:** $4,206.33
- **R²:** 0.904

The model was optimised using GridSearchCV with five-fold cross-validation. The selected configuration used 200 trees, a maximum depth of 5, a minimum leaf size of 5 and a minimum split size of 2.

The model achieved a cross-validation MAE of $2,553.42.

These results indicate that the tuned Random Forest captured the patterns in the dataset more effectively than the other evaluated configurations.

## 8. Key Findings and Recommendations

The analysis highlights the importance of demographic and lifestyle characteristics in understanding variations in medical insurance charges.

Based on the findings, the following recommendations are proposed:

1. **Consider smoking status in cost estimation:** Smoking status demonstrated a substantial association with insurance charges and should receive particular attention in predictive cost-estimation workflows.

2. **Consider interacting predictors:** The relationship between BMI and insurance charges differed by smoking status, suggesting that interactions between predictors may improve the understanding of cost variations.

3. **Use model evaluation before adoption:** Predictive models should be assessed using appropriate validation procedures before being considered for practical applications.

4. **Promote further model development:** Future work should explore additional relevant predictors and external validation to assess whether the model generalises to other populations.

## 9. Limitations

This project has several limitations:

- The analysis was based on a dataset containing 1,337 observations after cleaning.
- The available predictors were limited to the variables provided in the dataset.
- The representativeness of the dataset beyond its source population has not been established.
- Observed associations do not establish causal relationships.
- The final model has not undergone external validation and should not be considered deployment-ready.

## 10. Repository Structure

```text
Medical-Insurance-Charges-Prediction/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_Data_Cleaning.ipynb
│   ├── 02_Exploratory_Data_Analysis.ipynb
│   └── 03_Model_Development_and_Evaluation.ipynb
│
├── reports/
│   ├── figures/
│   └── Group_10_Final_Presentation.pptx
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 11. Installation and Reproducibility

To reproduce the analysis:

**1. Clone the repository**

```bash
git clone https://github.com/Data-Science-Group-10/Medical-Insurance-Charges-Prediction.git
```

**2. Navigate to the project directory**

```bash
cd Medical-Insurance-Charges-Prediction
```

**3. Install the required dependencies**

```bash
pip install -r requirements.txt
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open the notebooks in the `notebooks/` directory and execute them in the documented workflow order.

The notebooks provide the detailed implementation of the data cleaning, exploratory analysis and machine learning processes.

## 12. Team Members

**Group 10 – Techcrush Data Science Bootcamp, Cohort 9**

- BASHEET OLUNLADE – Group Lead
- OLUKA ARITHA
- OLANIYI BLESSING
- CHIKELU CELESTINE
- UDENWE IFEANYI
- IKECHUKWU MIRACLE

## 13. Acknowledgements

We acknowledge Techcrush for providing the learning environment and opportunity to undertake this collaborative data science capstone project.

We also acknowledge the original contributors of the Medical Insurance Cost dataset used in this analysis.

---

**Dataset_Link:** URL: https://www.kaggle.com/datasets/mirichoi0218/insurance/data

**Project:** Medical Insurance Charges Prediction Using Machine Learning

**Group:** 10

**Programme:** Techcrush Data Science Bootcamp, Cohort 9


## Reports
- [Stage 1 - Data Cleaning Summary](Group%2010%20-%20Data%20Cleaning%20Summary%20Healthcare%20Insurance%20Charges.pdf)
