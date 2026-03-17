# Predictive-Analytics-Lab-Exam-2
The dataset is split into training and testing sets to evaluate model performance. Feature scaling using StandardScaler is applied to normalize the data so that all features contribute equally to the model.
Keeping only rows where Feature1 < 10.Values above 10 in Feature1 were identified as outliers and removed.
Exploratory Data Analysis was performed by checking dataset structure, summary statistics, and missing values. Pairplot was used to visualize relationships between features, and a correlation heatmap was generated to understand feature dependencies.
Missing values in the target variable were removed. The target column was converted into numerical format, and features and labels were separated for model training and visualization.
Feature scaling was performed using StandardScaler to normalize the data so that all features have equal importance in the model.
Logistic Regression was used as the classification model
A decision boundary has been plotted by predicting class labels over a mesh grid and then visualizing it using a contour plot. This gives us a better understanding of how classes are being separated by this model.
