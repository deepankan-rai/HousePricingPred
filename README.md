# HousePricingPred
Steps Performed
1. Importing Libraries
    Pandas, NumPy for data handling
    Matplotlib for visualization
    Scikit-learn for model building and evaluation
2. Loading the Dataset
    The dataset is loaded directly from a provided Kaggle storage link.
    First few rows and dataset shape are printed to understand the structure.
3. Data Preprocessing
    Checked for missing values.
    Converted categorical variables into numerical format using one-hot encoding (pd.get_dummies).
    Defined X (independent features) and y (target → price).
4. Splitting the Data
    Dataset split into training (80%) and testing (20%) using train_test_split.
5. Model Training
    Used LinearRegression from scikit-learn.
    Trained model on training data (X_train, y_train).
6. Prediction & Evaluation
    Predicted housing prices on test data.
    Evaluated model performance using:
      Mean Absolute Error (MAE)
      Mean Squared Error (MSE)
      Root Mean Squared Error (RMSE)
      R² Score
7. Visualization
    Plotted actual vs predicted prices (for area vs price feature, if present).
8. Model Interpretation
    Displayed feature coefficients to understand which features have the most influence on housing prices.
