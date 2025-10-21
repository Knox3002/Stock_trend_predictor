# Stock Market Trend Prediction

Tech Stack: Python, scikit-learn, pandas, NumPy, matplotlib, Streamlit
## Description:
Developed a machine learning-based web application capable of predicting stock market trends using historical data. Implemented regression and classification models to analyze patterns, visualize price movements, and forecast future stock directions. Integrated an interactive Streamlit dashboard for real-time input and data visualization, enhancing usability and decision-making insights.

## Key Highlights:
- Processed and cleaned large financial datasets using pandas and NumPy.
- Applied multiple ML models (Linear Regression, Random Forest) for predictive analysis.
- Built an intuitive dashboard for trend visualization and model comparison.

## Files
- `Stock_Trend_Prediction.ipynb` - Colab-ready notebook with data loading, preprocessing, label generation, model training, evaluation and plots.
- `README.md` - this file.
- `scaler.pkl` - saved scaler produced when you run the notebook (created at runtime).
- `large_32.csv` - training dataset for model

## How to run (Google Colab)
1. Open Google Colab.
2. Upload `large_32.csv` using the Files panel (or mount your Google Drive and change `DATA_PATH` in the notebook).
3. Upload this notebook (`Stock_Trend_Prediction.ipynb`) to Colab.
4. Run cells sequentially. The notebook will:
   - Load and clean the dataset.
   - Generate labels for the next 5 candles: `Up` (all 5 green), `Down` (all 5 red), `Neutral` (mixed).
   - Scale features and create sequences with a default window of 60 past candles.
   - Train a Bidirectional LSTM model and output metrics and plots.

## Assumptions
- `Date Time` column exists; if not, file order is used as chronological order.
- Any non-numeric columns used as features are coerced to numeric (with forward/backward fill).
- Rows at the end that don't have five future candles are dropped (no label).

## Suggestions / Improvements that can be done
- Try Transformer-based architectures or temporal convolutional networks.
- Add class-imbalance handling (weighted loss or oversampling) if classes are imbalanced.
- Add more sophisticated feature engineering (differences, returns) and target framing (partial thresholds).
- Backtest a simple strategy using predicted labels to estimate financial performance.
