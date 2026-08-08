🌾 Agricultural Yield Prediction

A machine learning project for predicting agricultural crop yield using environmental, soil, terrain, weather, and crop-related features.

This project focuses on applying a complete machine learning workflow to a raw agricultural dataset, from data inspection and cleaning to feature engineering, model comparison, cross-validation, and hyperparameter tuning.

---

## 📌 Project Overview

The goal of this project is to build a regression model capable of predicting crop yield in **kg/ha**.

The project was also designed to investigate how different data-processing decisions affect model performance, particularly how to handle missing weather-related data.

### Key objectives

- Inspect and understand raw agricultural data
- Perform data cleaning and exploratory data analysis (EDA)
- Investigate missing values
- Compare different missing-value handling strategies
- Perform feature engineering
- Apply categorical encoding and feature scaling
- Perform feature selection
- Compare multiple regression models
- Evaluate model stability using cross-validation
- Perform hyperparameter tuning
- Compare model performance using R², MAE, and RMSE

---

## 📊 Dataset

The dataset contains **721 observations and 20 features** before preprocessing.

### Target Variable

- `yield_kg_ha` — Crop yield measured in kilograms per hectare

### Feature Categories

#### Categorical Features
- `crop`
- `rotation`
- `field`

#### Environmental / Terrain Features
- `easting_UTM13N`
- `northing_UTM13N`
- `elev`
- `twi`
- `psri`
- `curv`
- `slope`
- `tpi`
- `roughness`

#### Soil Features
- `sand_percent`
- `carbon_percent`
- `N_kg_ha`

#### Weather Features
- `P_spring_mm`
- `P_summer_mm`
- `spei3_Prior_Sep`
- `spei3_Jun`

---

## 🔍 Machine Learning Workflow

The project follows this workflow:

```text
Raw Data
   ↓
Data Inspection
   ↓
Baseline Model
   ↓
Cleaning & EDA
   ↓
Missing-Value Analysis
   ↓
Missing-Value Strategy Comparison
   ↓
Feature Engineering
   ↓
Train/Test Split
   ↓
Preprocessing
   ↓
Feature Selection
   ↓
Model Comparison
   ↓
Cross-Validation
   ↓
Hyperparameter Tuning
   ↓
Final Evaluation
🧹 Missing-Value Handling

Four weather-related features contained missing values:

P_spring_mm
P_summer_mm
spei3_Prior_Sep
spei3_Jun

Two approaches were investigated.

Experiment A — Remove Missing Columns

The four columns containing missing values were removed and the model was retrained.

Performance:

Metric	Result
R²	0.8659
MAE	516.57
RMSE	695.95
Experiment B — Reconstruct Missing Values

Instead of removing the weather features, their missing values were reconstructed using year-based information from the training data.

Performance:

Metric	Result
R²	0.8547
MAE	553.61
RMSE	724.42
Finding

Removing the columns containing missing values produced better performance in this experiment than reconstructing their missing values.

This demonstrates that different missing-value strategies can have a measurable effect on model performance.

🛠️ Feature Engineering

Additional features were created to represent relationships between existing agricultural variables.

Examples include:

N_per_carbon
terrain_complexity
elevation_slope

These features were evaluated to determine whether they improved predictive performance.

⚙️ Preprocessing

The preprocessing pipeline included:

Numerical Features
Standardization using StandardScaler
Categorical Features
One-hot encoding using OneHotEncoder
Unknown categories handled safely during transformation

The preprocessing steps were incorporated into a Scikit-learn Pipeline to ensure consistent transformations during training and evaluation.

🎯 Feature Selection

SelectKBest with f_regression was used to investigate whether reducing the number of input features could improve model performance.

SelectKBest(
    score_func=f_regression,
    k=10
)

The results showed that feature selection did not necessarily improve performance compared with using the broader feature set.

🤖 Models Evaluated

Several regression models were investigated, including:

Linear Regression
K-Nearest Neighbors (KNN)
Random Forest Regressor
HistGradientBoosting Regressor

Models were evaluated using:

R² Score
Mean Absolute Error (MAE)
Root Mean Squared Error (RMSE)
📈 Model Performance
Experiment	R²	MAE	RMSE
Baseline	0.8606	532.99	709.58
Remove missing-value columns	0.8659	516.57	695.95
Reconstruct missing values	0.8547	553.61	724.42
Feature engineering + preprocessing	0.8593	527.58	712.72
Tuned Random Forest + feature selection	0.8306	606.41	782.12
Best Test Performance

The strongest test performance was obtained when the four columns containing missing values were removed:

R²: 0.8659
MAE: 516.57 kg/ha
RMSE: 695.95 kg/ha

This indicates that the model explained approximately 86.6% of the variation in crop yield on the held-out test set.

🔄 Cross-Validation

Five-fold cross-validation was used to assess model stability.

For the processed Random Forest experiment:

Mean R²: 0.8479
R² Standard Deviation: 0.0139
Mean MAE: 524.71
Mean RMSE: 719.17

The relatively small R² standard deviation indicates reasonably consistent performance across the folds.

🎛️ Hyperparameter Tuning

RandomizedSearchCV was used to search for better Random Forest hyperparameters.

The tuning improved the Random Forest cross-validation R² from approximately:

Before tuning: 0.7340
After tuning:  0.7606
Best Parameters
{
    "n_estimators": 100,
    "min_samples_split": 2,
    "min_samples_leaf": 4,
    "max_depth": None
}

Although tuning improved cross-validation performance, the tuned model did not outperform the strongest earlier experiment on the held-out test set.

This highlights an important machine learning lesson:

More preprocessing, feature selection, or tuning does not automatically result in better generalization.

🧠 Key Findings
The initial baseline model already achieved strong performance.
Removing the four columns with missing weather data produced the best test result.
Reconstructing the missing weather values was useful to investigate, but did not outperform removing the columns.
Feature engineering produced additional representations of the agricultural data but did not consistently improve performance.
Feature selection using SelectKBest reduced performance in the final experiment.
Hyperparameter tuning improved Random Forest cross-validation performance.
The best-performing approach should be selected based on validation and held-out test performance rather than simply applying more techniques.
💡 What I Learned

Through this project, I strengthened my understanding of:

Data cleaning
Missing-value analysis and treatment
Exploratory Data Analysis
Feature engineering
Data preprocessing
Categorical encoding
Feature scaling
Feature selection
Regression modeling
Model evaluation
Cross-validation
Hyperparameter tuning
Model comparison
Avoiding data leakage
Interpreting model performance

Most importantly, the project demonstrated that machine learning is an experimental process. A more complex pipeline does not necessarily produce a better model, so each processing decision must be evaluated against a reliable baseline.

🧰 Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Jupyter Notebook

📁 Project Structure
Agricultural-Yield-Prediction/
│
├── Crop_detection.ipynb
├── README.md
├── data/
│   └── dataset.csv
│
└── requirements.txt

The dataset may be excluded from the repository if it is private, restricted, or subject to licensing limitations.

🚀 Future Improvements

Possible future improvements include:

Testing additional tree-based ensemble models
More systematic feature engineering
Testing alternative missing-value imputation strategies
Using grouped or time-aware validation where appropriate
Investigating feature importance and model interpretability
Performing additional error analysis
Deploying the final model as an API or interactive application
👨‍💻 Author

Mustapha Iliyasu

Computer Science & IT Student
Interested in Machine Learning, Data Science, and AI.

⭐ Project Summary

This project demonstrates an end-to-end approach to agricultural yield prediction, with particular emphasis on understanding how data cleaning, missing-value treatment, feature engineering, preprocessing, feature selection, and model tuning influence machine learning performance.