# Apple Stock Direction Prediction 📈

A machine learning project that analyzes historical Apple (AAPL) stock market data and attempts to predict whether the stock's closing price will increase or decrease on the next trading day.

The project implements and compares two classification algorithms: **Random Forest** and **Decision Tree**.

## 🎯 Project Objective

The main objective is to explore how machine learning can be applied to financial time-series data to classify the next day's stock price movement.

The prediction is a binary classification problem:

- **1 — UP:** The next day's closing price is higher than the current day's closing price.
- **0 — DOWN:** The next day's closing price is lower than or equal to the current day's closing price.

## 📊 Dataset

The project uses historical Apple stock market data (AAPL) obtained from Yahoo Finance.

The original dataset includes:

- Date
- Open
- High
- Low
- Close
- Volume

The data is cleaned and transformed before being used to train the models.

## ⚙️ Feature Engineering

Several technical indicators are calculated to provide additional information to the machine learning models:

| Feature | Description |
|---|---|
| SMA_20 | Average closing price over the last 20 trading days |
| SMA_50 | Average closing price over the last 50 trading days |
| Daily_Return | Daily percentage change in closing price |
| RSI | Relative Strength Index |
| MACD | Moving Average Convergence Divergence |
| Signal_Line | Signal line derived from MACD |
| Volatility | Measure of recent price variation |

## 🤖 Machine Learning Models

Two classification algorithms are implemented:

1. **Random Forest Classifier**
   - Uses multiple decision trees to generate predictions.
   - Combines their results to produce a final classification.

2. **Decision Tree Classifier**
   - Uses a tree structure to make predictions based on feature conditions.
   - Provides an interpretable approach to classification.

Both models use the same training and testing datasets to ensure a fair comparison.

## 📈 Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### Results

| Model | Accuracy | Precision (UP) | Recall (UP) | F1-Score (UP) |
|---|---:|---:|---:|---:|
| Random Forest | 45.53% | 70.00% | 5.30% | 9.86% |
| Decision Tree | 49.79% | 63.46% | 25.00% | 35.87% |

The Decision Tree achieved higher accuracy, recall, and F1-score, while Random Forest achieved higher precision for the UP class.

**Important:** These results are below the 56.17% majority-class baseline on the test set. Therefore, neither model demonstrates reliable predictive performance in this experiment.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Yahoo Finance historical data

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/devtunis/apple-stock-direction-prediction.git
```

### 2. Navigate to the project directory

```bash
cd apple-stock-direction-prediction
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows:**
```bash
.venv\Scripts\activate
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter yfinance
```

### 5. Run the notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells.

## 📌 Project Limitations

- Stock prices are influenced by many external factors that are not included in this experiment.
- Technical indicators alone may not capture all market conditions.
- The models achieved results below the majority-class baseline.
- Historical patterns do not guarantee future price movements.

## 🔮 Future Improvements

- Experiment with additional technical indicators.
- Test other classification algorithms.
- Improve feature selection and hyperparameter tuning.
- Evaluate different time periods.
- Explore deep learning approaches such as LSTM.
- Include additional financial and market-related data.

## ⚠️ Disclaimer

This project is developed for educational and academic purposes only. It is not intended to provide financial advice or generate real-world trading recommendations.

---

**Academic Project — Machine Learning**
