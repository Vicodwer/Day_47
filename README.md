Week 08 Thursday Assignment
RNNs and Sequential Data
PG Diploma AI-ML and Agentic AI Engineering

Project Structure

week-08/
  thursday/
    W8_Thursday_Assignment.ipynb
    README.md

Datasets Required

Place the following files in the same directory as the notebook:

- stock_prices.csv
- chat_logs.csv

Python Version

Python 3.10 or higher recommended.

Required Packages

pandas
numpy
matplotlib
torch
scikit-learn

Install using:

pip install pandas numpy matplotlib torch scikit-learn

How to Run

1. Open W8_Thursday_Assignment.ipynb in Jupyter Notebook or JupyterLab.
2. Ensure stock_prices.csv and chat_logs.csv are present in the same folder.
3. Run all cells sequentially from top to bottom.
4. The notebook completes Sub-steps 1 through 7 in evaluation order.

What Is Implemented

Sub-step 1
Time-series sequence construction with chronological split and justification.

Sub-step 2
Timestamp cleaning and feature engineering for chat data.

Sub-step 3
LSTM model for next-day stock price prediction with MAE evaluation.

Sub-step 4
Random Forest churn prediction model with ROC-AUC evaluation.

Sub-step 5
Cost-based threshold selection and ranked churn risk list.

Sub-step 6
Autoregressive weighted moving average baseline comparison.

Sub-step 7
Manual RNN forward pass and empirical demonstration of vanishing gradients.

Engineering Quality Considerations

- Chronological split used for time-series
- Named constants instead of magic numbers
- Modular functions
- No hardcoded absolute paths
- Defensive timestamp parsing with error coercion
