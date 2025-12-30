# Loan Default Prediction

## About the Project
This project is about predicting whether a loan will default or not. I used a dataset of historical loan records and built a simple Logistic Regression model. The target variable `BAD` shows if a loan defaulted (1) or not (0).

The goal is to understand how basic financial features like loan amount, mortgage due, property value, and debt-to-income ratio can affect loan defaults.

---------------------------------------------------------------------------------------------------------

## Dataset
The dataset file is `loan.csv`. Some of the important columns are:

- `LOAN` → Loan amount  
- `MORTDUE` → Mortgage due  
- `VALUE` → Value of the property  
- `DEBTINC` → Debt-to-income ratio  
- `BAD` → Target (1 = default, 0 = no default)

I replaced missing numeric values with the column mean before training the model.

-----------------------------------------------------------------------------------------

## How I Built the Model
1. Loaded the dataset and checked the columns.  
2. Filled missing numeric values with the mean.  
3. Selected numeric features (`LOAN`, `MORTDUE`, `VALUE`, `DEBTINC`) and target (`BAD`).  
4. Split the data into training (80%) and testing (20%) sets.  
5. Created a pipeline that scales the features and trains a Logistic Regression model.  
6. Predicted loan defaults on the test data.  
7. Evaluated the model using:
   - Accuracy  
   - Confusion Matrix  
   - Classification Report (precision, recall, f1-score)  
   - ROC-AUC score  

----------------------------------------

## How to Run
1. Upload `loan.csv` to the same folder as the notebook.  
2. Open `loandefaultpred.ipynb` in **Jupyter Notebook** or **Google Colab**.  
3. Run all the cells from top to bottom.  
4. Check the output to see how well the model predicts loan defaults.

----------------------------------

## Tools Used
- Python  
- Pandas  
- Scikit-learn  
- Google Colab (optional)

---------------------

## Notes
Learned to handle missing data and select features.
Logistic Regression gave a basic prediction of loan defaults.
Working with this dataset helped me understand the importance of evaluating models with multiple metrics, not just accuracy.
