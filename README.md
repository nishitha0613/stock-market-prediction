# Stock Market Prediction using LSTM 📈

A machine learning project built **entirely in Jupyter Notebook** to predict stock prices using a **Long Short-Term Memory (LSTM) neural network**. The project uses historical stock market data and demonstrates the complete workflow from data preprocessing to model training and prediction.

## 🚀 Project Overview

The model learns patterns from historical stock prices and uses them to predict future price movements.

The project covers:

* Historical stock data collection
* Data preprocessing and normalization
* Sequential data preparation
* LSTM model implementation
* Model training using PyTorch
* Loss calculation and optimization
* Prediction and evaluation
* Visualization of actual vs. predicted prices

## 🧠 Model Architecture

The project uses an **LSTM neural network**, which is well suited for sequential and time-series data.

The workflow is:

```text
Historical Stock Data
        ↓
Data Preprocessing
        ↓
Normalization
        ↓
Sequence Creation
        ↓
LSTM Model
        ↓
Training & Backpropagation
        ↓
Predicted Stock Prices
        ↓
Actual vs Predicted Visualization
```

## 🛠️ Tech Stack

* **Python**
* **Jupyter Notebook**
* **PyTorch**
* **Pandas**
* **NumPy**
* **Scikit-learn**
* **Matplotlib**
* **yfinance**

## 📊 Data Processing

Historical stock data is obtained using `yfinance`. The closing prices are normalized using `StandardScaler` before being converted into sequences for the LSTM model.

A sequence-based approach allows the model to learn relationships between previous stock prices and future predictions.

## 🔥 LSTM Training

The LSTM model is trained using:

* Sequential historical price data
* Mean Squared Error (MSE) loss
* Adam optimizer
* Backpropagation
* Multiple training epochs

The trained model generates predictions which are then transformed back to the original price scale for comparison.

## 📈 Results

The notebook visualizes the **actual stock prices versus the predicted prices**, making it easier to evaluate how closely the LSTM model follows the historical price trend.

## 🎯 Objective

The main objective of this project was to understand how **LSTM networks can be applied to time-series prediction** and to implement the complete machine learning pipeline using Python and Jupyter Notebook.

## 📁 Project Structure

```text
stock-market-prediction/
│
├── Main.ipynb
├── README.md
└── .gitignore
```

## ▶️ How to Run

1. Clone this repository.
2. Open `Main.ipynb` using Jupyter Notebook or JupyterLab.
3. Install the required dependencies:

```bash
pip install numpy pandas matplotlib scikit-learn torch yfinance jupyter
```

4. Run the notebook cells sequentially.

## ⚠️ Disclaimer

This project is intended for **educational purposes** and demonstrates machine learning techniques for time-series prediction. Stock market predictions are inherently uncertain and should not be considered financial advice.
