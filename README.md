# Data Cleaning and Preprocessing

## Project Overview
This project demonstrates data cleaning and preprocessing techniques using Python and the Titanic dataset. The main objective is to prepare raw data for Machine Learning by handling missing values, encoding categorical variables, scaling numerical features, and detecting outliers.

## Objective
- Understand and explore raw datasets.
- Handle missing values.
- Convert categorical data into numerical format.
- Apply normalization and standardization.
- Detect and handle outliers.
- Prepare a cleaned dataset for Machine Learning.

## Dataset
**Dataset:** Titanic Dataset

- Original Rows: 891
- Original Columns: 12
- Final Rows: 718
- Final Columns: 11

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Tasks Performed

### 1. Data Loading and Exploration
- Imported the Titanic dataset.
- Checked dataset shape, column names, data types, and statistical information.

### 2. Missing Value Handling
- Age: Missing values filled using median.
- Embarked: Missing values filled using mode.
- Cabin: Removed due to a high percentage of missing values.

### 3. Categorical Encoding
- Label Encoding applied to Sex.
- One-Hot Encoding applied to Embarked.
- Removed unnecessary text columns Name and Ticket.

### 4. Feature Scaling
- MinMaxScaler used for normalization.
- StandardScaler used for standardization.

### 5. Outlier Detection and Removal
- Used boxplots to visualize outliers.
- Applied the Interquartile Range (IQR) method.
- Handled potential outliers in Age and Fare.

## Results
- Original dataset: 891 rows and 12 columns.
- Final cleaned dataset: 718 rows and 11 columns.
- Missing values were handled.
- Categorical variables were encoded.
- Numerical features were scaled for demonstration.
- Potential outliers were handled using the IQR method.

## Project Files
- `Data_Cleaning_Preprocessing.ipynb` – Complete implementation.
- `Titanic-Dataset.csv` – Original dataset.
- `cleaned_titanic_dataset.csv` – Final cleaned dataset.
- `screenshots/` – Project output screenshots.

## Conclusion
This project helped me understand the importance of data cleaning and preprocessing in Machine Learning. The Titanic dataset was cleaned and transformed using missing value imputation, categorical encoding, feature scaling, and outlier handling techniques.

## Author
Jaya Dharani M
