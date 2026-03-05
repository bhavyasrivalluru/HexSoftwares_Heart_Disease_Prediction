This project predicts whether a person is likely to have heart disease using machine learning. The model is built using the Logistic Regression algorithm from the Scikit-learn library.
1. Data Collection
The dataset heart_disease_data.csv is used in this project. It contains medical information about patients such as age, cholesterol level, chest pain type, resting blood pressure, and other health indicators. The dataset also includes a target column, where:
0 indicates no heart disease
1 indicates presence of heart disease

2. Data Preprocessing
The dataset is loaded using Pandas. Basic exploration methods such as info(), describe(), and value_counts() are used to understand the dataset structure and check the distribution of the target variable.
After that:
The target column is separated as the output variable Y.
All other columns are used as input features X.

3. Splitting the Dataset
The dataset is divided into training and testing sets using train_test_split().
80% of the data is used to train the model.
20% of the data is used to test the model.
Stratified sampling is used to maintain the same proportion of classes in both training and testing datasets.

4. Model Training
A Logistic Regression model is created using Scikit-learn.
The model learns patterns from the training data using the fit() method.

5. Model Prediction
After training, the model predicts the target values for the test dataset using the predict() method.

6. Model Evaluation
The performance of the model is evaluated using Accuracy Score, which measures how many predictions were correct.

7. Making Predictions on New Data
The model can also predict heart disease for new patient data.
The input values are converted into a NumPy array and reshaped before passing them to the model for prediction.
If the predicted value is 0, the person is considered healthy.
If the predicted value is 1, the model suggests consulting a doctor.
