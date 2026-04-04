# Tree-Forest-classification
Decision Tree and Random Forest Model

Problem Statement:
The objective of this project is to build a classification model to predict whether an individual’s annual income exceeds a certain threshold based on demographic and work-related features.

Dataset Description:
The dataset contains 32,561 records and 15 features, including:
Numerical features: age, fnlwgt, education-num, capital-gain, capital-loss, hours-per-week
Categorical features: workclass, education, marital-status, occupation, relationship, race, sex, native-country
Target variable: annual_income (categorical)

EDA:
The following steps were performed to clean the data:
>Checked dataset shape and structure.
>Verified missing values (no null values found).
>Checked and removed duplicate records.
>Converted categorical columns into numerical format using Label Encoding
>selected features (X) and target variable (Y = annual_income)

Train-Test Split
Split dataset into training and testing sets using train_test_split
Created:
X_train, X_test
Y_train, Y_test

Model Building

Two machine learning models were used:
Decision Tree Classifier
Random Forest Classifier
Both models were trained on the training dataset and evaluated on the test dataset.

Model Evaluation
Accuracy score was calculated for both models
Random Forest performed better compared to Decision Tree as the accuracy rate for random forest classifier came out to be 86.44 where as 81.22 for decision tree classifier.

Key Insights
Decision Tree tends to overfit on training data
Random Forest improves performance by combining multiple trees (ensemble learning)
Proper encoding of categorical variables is crucial for model performance

Conclusion
Random Forest proved to be a more robust and reliable model for this classification problem due to its ability to reduce overfitting and improve generalization.
