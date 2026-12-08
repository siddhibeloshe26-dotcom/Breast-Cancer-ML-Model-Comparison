# Breast Cancer Classification – Machine Learning Model Comparison

## Internship Details

- Organization: UpStartInterns
- Domain: Data Science and Machine Learning
- Task: 02 – Train and Compare Models

## Project Overview

This project compares three machine learning classification algorithms using the Breast Cancer Wisconsin Original dataset.

The main objective is to evaluate different machine learning models using identical training and testing data and determine which model performs better based on appropriate evaluation metrics.

## Dataset Information

- Dataset: Breast Cancer Wisconsin Original
- Source: UCI Machine Learning Repository
- Dataset file: breast-cancer-wisconsin.data
- Total samples in the standard dataset: 699
- Input features: 9
- Problem type: Binary Classification

Dataset source: https://archive.ics.uci.edu/dataset/15/breast+cancer+wisconsin+original

### Target Classes

- Original class 2: Benign
- Original class 4: Malignant

The target values were converted into:

- 0: Benign
- 1: Malignant

## Machine Learning Algorithms

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- GitHub

## Project Methodology

1. Load the Breast Cancer Wisconsin Original dataset.
2. Assign appropriate column names.
3. Remove the sample identification column.
4. Separate input features and target values.
5. Perform a stratified 80:20 train-test split.
6. Handle missing values using median imputation inside model pipelines.
7. Apply feature scaling to Logistic Regression.
8. Train all three models using the same training data.
9. Evaluate all models using identical testing data.
10. Generate a model comparison table, bar graph and confusion matrices.
11. Identify the best-performing model based on F1-score.

## Data Preprocessing

The dataset contains missing values represented by question marks.

These missing values are handled using SimpleImputer with the median strategy. The imputer is fitted only on training data to prevent data leakage.

StandardScaler is applied to Logistic Regression using a machine learning pipeline.

## Train-Test Split

- Training data: 80%
- Testing data: 20%
- Random state: 42
- Stratified sampling: Yes

All three models use the same training and testing split to ensure a fair comparison.

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

F1-score is selected as the primary comparison metric because it balances precision and recall. Recall is also important because incorrectly classifying malignant samples as benign can have serious consequences.

## Model Comparison Results

The actual model performance scores are available in the model_comparison_results.csv file and the project notebook.

The notebook automatically ranks the models according to their F1-scores and identifies the best-performing model.

## Repository Files

- Task_02_Model_Comparison.ipynb – Complete project notebook.
- breast-cancer-wisconsin.data – Original dataset.
- model_comparison_results.csv – Model evaluation results.
- README.md – Project documentation.

## How to Run the Project

1. Download or clone this repository.
2. Open Google Colab.
3. Upload Task_02_Model_Comparison.ipynb.
4. Upload breast-cancer-wisconsin.data using the Files section.
5. If required, install dependencies using:

   `pip install pandas numpy matplotlib scikit-learn`

6. Select Runtime and click Run all.
7. View the comparison table, performance graph and confusion matrices.
8. Check the automatically generated project conclusion.

## Conclusion

Three machine learning algorithms were trained and compared using the Breast Cancer Wisconsin Original dataset.

All models were evaluated using identical training and testing data. Missing values were handled using training-only median imputation to avoid data leakage.

The best-performing model is identified based on the highest observed F1-score, with recall also considered during evaluation.

This project demonstrates the importance of fair model comparison, appropriate evaluation metrics and proper data preprocessing.

The results are based on a single train-test split and require further validation before generalization.

## Disclaimer

This project is developed for educational purposes as part of the UpStartInterns Data Science and Machine Learning Internship. It is not intended for clinical diagnosis.
