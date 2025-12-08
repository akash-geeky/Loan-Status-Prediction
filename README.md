📌 Loan Status Prediction using Machine Learning

This project builds a predictive machine learning model to assess credit risk and forecast a loan applicant’s approval status. Using a Support Vector Machine (SVM) classifier, the project demonstrates the complete ML workflow — from data preprocessing and feature engineering to model training, evaluation, and interpretation.

🚀 Project Overview

The objective of this project is to create a reliable loan approval prediction system using historical loan data. The model helps financial institutions automate decision-making, reduce manual screening, and improve risk assessment accuracy.

Key Features:

Utilizes Support Vector Machine (SVM) for classification

Processes and analyzes 10,000+ loan records

Performs robust data cleaning and preprocessing

Splits data into training and test sets using train_test_split

Evaluates the model using accuracy_score

Achieves 79% training accuracy and 83% test accuracy

🛠️ Tech Stack

Python

Pandas

NumPy

Scikit-learn

Jupyter Notebook

🧹 Data Preprocessing Steps

Handling missing values

Encoding categorical variables

Feature scaling

Train-test data splitting

📊 Model Used
Support Vector Machine (SVM)

Chosen for:

Strong performance on small to medium-sized datasets

Ability to handle non-linear decision boundaries

High generalization capability

📈 Model Performance
Metric	Score
Training Accuracy	79%
Test Accuracy	83%

The higher test accuracy indicates good generalization and low overfitting.

📁 Project Structure
├── data/                # Raw and cleaned dataset
├── notebooks/           # Jupyter notebook containing full workflow
├── src/                 # Python files for modular code (optional)
├── README.md            # Project documentation

▶️ How to Run the Project

Clone the repository:

git clone <repository-url>


Install required libraries:

pip install -r requirements.txt


Open the notebook:

jupyter notebook


Run all cells to reproduce the results.

📬 Future Improvements

Hyperparameter tuning using GridSearchCV

Deployment using Flask or Streamlit

Adding additional evaluation metrics (precision, recall, F1-score)

🙌 Acknowledgements

This project was built as part of my learning in machine learning and model evaluation using Scikit-learn.
