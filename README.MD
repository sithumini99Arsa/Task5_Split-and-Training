Task 5 – Train-Test Split & Evaluation Metrics
📌 Objective

The objective of this task is to understand the importance of splitting data into training and testing sets, train a basic machine learning model, and evaluate its performance using standard evaluation metrics.

This task focuses on:

Train–test split

Model training

Model evaluation

Interpretation of results

📂 Dataset

Heart Disease Dataset

The dataset contains medical and demographic information of patients used to predict the presence of heart disease.

Target Variable:

1 → Heart disease present

0 → Heart disease not present

🛠 Tools & Libraries Used

Python

Pandas

NumPy

Scikit-learn

Matplotlib

Seaborn

🔄 Steps Performed
1. Data Loading

Loaded the Heart Disease dataset using Pandas.

Displayed initial rows to understand the dataset structure.

2. Data Exploration

Checked data types and dataset structure using df.info().

Verified that the dataset contained no missing values.

3. Feature and Target Separation

Separated the dataset into:

Features (X)

Target (y)

4. Train–Test Split

Split the dataset into training and testing sets using train_test_split().

80% data used for training.

20% data used for testing.

Used random_state=42 for reproducibility.

Used stratify=y to maintain class balance.

5. Model Training

Trained a Logistic Regression model on the training dataset.

Logistic Regression was chosen due to its simplicity and suitability for binary classification.

6. Model Prediction

Made predictions on the test dataset.

Compared predicted values with actual target values.

7. Model Evaluation

The model was evaluated using the following metrics:

Accuracy

Precision

Recall

Confusion Matrix

Classification Report

A confusion matrix was visualized to better understand correct and incorrect predictions.

📊 Results

The model achieved good performance on unseen test data.

Accuracy shows overall correctness of predictions.

Precision indicates the reliability of positive predictions.

Recall shows how well the model identifies heart disease cases.

The confusion matrix provides a detailed breakdown of predictions.