# 🌾 Agricultural Yield Prediction

A machine learning project for predicting agricultural crop yield using environmental, terrain, soil, weather, and crop-related features.

This project demonstrates an end-to-end machine learning workflow, starting from raw agricultural data and progressing through data cleaning, exploratory data analysis, missing-value handling, feature engineering, preprocessing, feature selection, model comparison, cross-validation, and hyperparameter tuning.

## 🔗 Project Repository

[GitHub Repository](https://github.com/MustaphaIliyasu/Agricultural-yield-prediction)

---

## 📌 Project Overview

Agricultural yield is influenced by several factors, including soil properties, terrain characteristics, weather conditions, crop type, and farming practices.

The goal of this project is to develop and evaluate regression models that can predict **crop yield in kg/ha** while also investigating how different data-processing decisions affect model performance.

A major focus of the project was comparing different strategies for handling missing weather-related data.

---

## 🎯 Objectives

The main objectives of this project were to:

- Inspect and understand a raw agricultural dataset
- Perform data cleaning and exploratory data analysis (EDA)
- Identify and investigate missing values
- Compare different missing-value handling strategies
- Perform feature engineering
- Encode categorical variables
- Scale numerical features
- Perform feature selection
- Compare multiple regression models
- Evaluate model stability using cross-validation
- Perform hyperparameter tuning
- Compare model performance using R², MAE, and RMSE
- Identify the most effective approach for the dataset

---

## 📊 Dataset

The dataset contains **721 observations and 20 features** before preprocessing.

### Target Variable

| Feature | Description |
|---|---|
| `yield_kg_ha` | Crop yield measured in kilograms per hectare |

### Categorical Features

- `crop`
- `rotation`
- `field`

### Terrain / Environmental Features

- `easting_UTM13N`
- `northing_UTM13N`
- `year`
- `elev`
- `twi`
- `psri`
- `curv`
- `slope`
- `tpi`
- `roughness`

### Soil Features

- `sand_percent`
- `carbon_percent`
- `N_kg_ha`

### Weather Features

- `P_spring_mm`
- `P_summer_mm`
- `spei3_Prior_Sep`
- `spei3_Jun`

---

# 🔬 Machine Learning Workflow

The project follows the workflow below:

```text
Raw Agricultural Data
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
🧹 Data Cleaning & Missing-Value Analysis

Four weather-related features contained missing values:

P_spring_mm
P_summer_mm
spei3_Prior_Sep
spei3_Jun

Rather than applying only one method, two approaches were investigated.

Experiment A — Removing Missing-Value Columns

The four columns containing missing values were removed before training.

Result
Metric	Score
R²	0.8659
MAE	516.57 kg/ha
RMSE	695.95 kg/ha

This produced the strongest test-set performance in the experiments.

Experiment B — Reconstructing Missing Values

Instead of removing the weather variables, their missing values were reconstructed using year-based information derived from the training data.

Result
Metric	Score
R²	0.8547
MAE	553.61 kg/ha
RMSE	724.42 kg/ha
Comparison

Removing the missing-value columns performed slightly better than reconstructing the missing values for this dataset.

This experiment demonstrated that missing-value treatment should be evaluated empirically rather than assuming that imputation or removal will always produce better results.

🧠 Feature Engineering

Additional features were created to capture relationships between existing agricultural variables.

Examples include:

N_per_carbon
terrain_complexity
elevation_slope

These engineered features were then evaluated to determine whether they improved model performance.

The results showed that feature engineering does not necessarily guarantee better predictive performance. Some engineered features may provide useful information, while others may add noise or redundancy.

⚙️ Data Preprocessing

A Scikit-learn preprocessing pipeline was used to ensure that transformations were applied consistently.

Numerical Features

Numerical variables were standardized using:

StandardScaler()
Categorical Features

Categorical variables were transformed using:

OneHotEncoder(handle_unknown="ignore")

The preprocessing steps were incorporated into a Scikit-learn Pipeline and ColumnTransformer.

🎯 Feature Selection

Feature selection was investigated using SelectKBest with the f_regression scoring function.

SelectKBest(
    score_func=f_regression,
    k=10
)

The experiment showed that reducing the feature space to the selected features did not outperform the strongest earlier models.

This provided an important finding: feature selection is not automatically beneficial and should be validated against the model's performance.

🤖 Models Evaluated

The project experimented with several regression algorithms, including:

Linear Regression
K-Nearest Neighbors (KNN)
Random Forest Regressor
HistGradientBoosting Regressor

The models were evaluated using:

R² Score

Measures how much of the variation in crop yield is explained by the model.

Mean Absolute Error (MAE)

Measures the average absolute prediction error in kg/ha.

Root Mean Squared Error (RMSE)

Measures prediction error while giving greater weight to larger errors.

📈 Model Performance Comparison
Experiment	R²	MAE	RMSE
Baseline	0.8606	532.99	709.58
Remove missing-value columns	0.8659	516.57	695.95
Reconstruct missing values	0.8547	553.61	724.42
Feature engineering + preprocessing	0.8593	527.58	712.72
Tuned Random Forest + feature selection	0.8306	606.41	782.12
🏆 Best Test Performance

The best test-set performance was obtained from the experiment where the four columns containing missing values were removed:

R²: 0.8659
MAE: 516.57 kg/ha
RMSE: 695.95 kg/ha

An R² of approximately 0.866 means that the model explained about 86.6% of the variation in crop yield on the held-out test data.

🔄 Cross-Validation

Five-fold cross-validation was used to evaluate model stability.

For the processed Random Forest experiment:

Metric	Mean
R²	0.8479
MAE	524.71
RMSE	719.17

The R² scores across the five folds were:

0.8584
0.8224
0.8487
0.8623
0.8475

The standard deviation of the R² scores was approximately:

0.0139

The relatively small variation between folds indicates reasonably consistent model performance.

🎛️ Hyperparameter Tuning

Random Forest hyperparameters were optimized using RandomizedSearchCV with five-fold cross-validation.

The tuning experiment improved the Random Forest's mean cross-validation R² from approximately:

Before tuning: 0.7340
After tuning:  0.7606
Best Hyperparameters
{
    "n_estimators": 100,
    "min_samples_split": 2,
    "min_samples_leaf": 4,
    "max_depth": None
}

The tuned model achieved the following held-out test performance:

Metric	Score
R²	0.8306
MAE	606.41 kg/ha
RMSE	782.12 kg/ha

Although tuning improved cross-validation performance, the tuned model did not outperform the strongest earlier experiment on the held-out test set.

🔎 Key Findings

Several important findings were obtained from the experiments:

The baseline model already achieved strong predictive performance.
Removing the four weather columns containing missing values produced the highest test R².
Reconstructing missing weather values was useful to investigate but performed slightly worse than removing the columns.
Feature engineering did not consistently improve performance.
Feature selection with SelectKBest reduced performance in the final experiment.
Hyperparameter tuning improved Random Forest cross-validation performance.
A more complex pipeline did not necessarily produce a better test result.
Model performance should be evaluated using both cross-validation and unseen test data.
Different data-cleaning decisions can have a significant effect on model performance.
🧪 Final Conclusion

This project provided practical experience with the complete machine learning workflow for a real-world agricultural dataset.

The experiments demonstrated that the way data is cleaned and processed can have a significant impact on model performance. The strongest test result was achieved after removing the four columns containing missing weather data, producing an R² of 0.8659, MAE of 516.57 kg/ha, and RMSE of 695.95 kg/ha.

The reconstruction experiment achieved an R² of 0.8547, showing that reconstructing missing values was viable but did not outperform removing the affected columns in this particular dataset.

Feature engineering, preprocessing, feature selection, cross-validation, and hyperparameter tuning were subsequently investigated. While hyperparameter tuning improved the Random Forest's cross-validation score, the final tuned model did not outperform the strongest earlier experiment.

The main lesson from this project is that machine learning is an experimental process. Adding more preprocessing or model complexity does not automatically improve performance. Each decision should be tested and compared using appropriate validation methods.

📚 What I Learned

Through this project, I strengthened my practical understanding of:

Python for machine learning
Pandas and NumPy
Data cleaning
Missing-value analysis and treatment
Exploratory Data Analysis
Feature engineering
Feature scaling
Categorical encoding
Feature selection
Regression algorithms
Model evaluation
Cross-validation
Hyperparameter tuning
Machine learning pipelines
Model comparison
Data leakage prevention
Interpreting model performance
🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Jupyter Notebook
📁 Project Structure
Agricultural-yield-prediction/
│
├── Crop_detection.ipynb
├── README.md
├── requirements.txt
│
└── data/
    └── dataset.csv

If the original dataset is not publicly distributable, it should not be included in the repository. The notebook can instead reference the required dataset locally.

🚀 How to Run the Project
1. Clone the repository
git clone https://github.com/MustaphaIliyasu/Agricultural-yield-prediction.git
2. Navigate into the project
cd Agricultural-yield-prediction
3. Install the dependencies
pip install -r requirements.txt
4. Launch Jupyter Notebook
jupyter notebook

Open:

Crop_detection.ipynb

and run the notebook cells in order.

🔮 Future Improvements

Potential future improvements include:

Testing additional ensemble models
Exploring XGBoost or other gradient-boosting algorithms
Performing more systematic feature engineering
Investigating alternative missing-value strategies
Performing detailed residual and error analysis
Improving model interpretability
Using more robust validation strategies for temporal or grouped agricultural data
Deploying the final model as an API or interactive application
👨‍💻 Author
Mustapha Iliyasu

Computer Science & IT Student | Aspiring Machine Learning & AI Engineer

Interested in:

Machine Learning
Artificial Intelligence
Data Science
Backend Development
Applied AI
Connect with me
GitHub: MustaphaIliyasu
LinkedIn: Mustapha Iliyasu
Twitter/X: @MustaphaIliyasu
⭐ Project

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.

Repository: https://github.com/MustaphaIliyasu/Agricultural-yield-prediction