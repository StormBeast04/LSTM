# 📈 Stock Price Prediction using LSTM

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.0%2B-orange)
![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-blueviolet)
![Colab](https://img.shields.io/badge/Platform-Google%20Colab-yellow)

## 📖 Overview
This project utilizes **Long Short-Term Memory (LSTM)** networks, a type of Recurrent Neural Network (RNN), to predict future stock prices based on historical data. The model is trained on the S&P 500 stock dataset fetched directly from Kaggle.

The project demonstrates the end-to-end pipeline of Time Series Forecasting:
1.  Fetching data via Kaggle API.
2.  Data Preprocessing & Scaling.
3.  Sequence Generation for Time Series.
4.  Building and Training the LSTM Model.
5.  Evaluation using RMSE, MAE, and R² Score.

## 📂 Dataset
The dataset used is the **S&P 500 stock data** (specifically focusing on **Apple Inc. (AAPL)** for the demonstration).
* **Source:** [Kaggle - S&P 500 Stock Data](https://www.kaggle.com/camnugent/sandp500)
* **Data Points:** Date, Open, High, Low, Close, Volume.
* **Target Variable:** `Close` Price.

## 🛠️ Tech Stack
* **Language:** Python
* **Deep Learning:** TensorFlow / Keras
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Environment:** Google Colab

## ⚙️ Project Workflow

### 1. Data Preprocessing
* **Normalization:** The data is scaled to a range of `(0, 1)` using `MinMaxScaler` to improve LSTM convergence.
* **Sequence Creation:** The model uses a look-back window of **60 days** (it looks at the past 60 days of prices to predict the 61st day).

### 2. Model Architecture
The model is built using `Keras Sequential API`:
* **LSTM Layer 1:** 50 units, `return_sequences=True`, Input Shape: (60, 1)
* **Dropout Layer:** 0.2 (to prevent overfitting)
* **LSTM Layer 2:** 50 units, `return_sequences=False`
* **Dropout Layer:** 0.2
* **Dense Layer:** 25 units
* **Output Layer:** 1 unit (Predicted Price)

### 3. Evaluation Metrics
The model performance is evaluated using:
* **RMSE (Root Mean Squared Error):** Measures the standard deviation of prediction errors.
* **MAE (Mean Absolute Error):** The average absolute difference between predicted and actual values.
* **R² Score:** Indicates how well the data fits the regression model.

## 🚀 How to Run (Google Colab)

Since this project uses the Kaggle API to download data, follow these steps:

1.  **Get Kaggle API Token:**
    * Go to your [Kaggle Account](https://www.kaggle.com/settings).
    * Scroll to "API" and click **Create New Token**.
    * This will download a `kaggle.json` file.

2.  **Open the Notebook:**
    * Upload the `.ipynb` file to Google Colab.

3.  **Upload Token:**
    * Run the second cell in the notebook.
    * Click "Choose Files" and upload your `kaggle.json`.

4.  **Run All Cells:**
    * The notebook will automatically download the dataset, train the model, and display the evaluation graphs.

## 📊 Results

*(You can replace the text below with your actual results after running the code)*

* **RMSE:** `X.XXXX`
* **MAE:** `X.XXXX`
* **R² Score:** `0.XX`

The visualization below shows the comparison between the Actual Stock Price and the Predicted Price on the test set.

*(Tip: Take a screenshot of the final graph in your Colab notebook and add it here)*
`![Graph Description](path_to_your_graph_image.png)`

## 🔮 Future Improvements
* Include technical indicators (RSI, MACD) as additional features.
* Train on multiple stocks simultaneously.
* Implement Hyperparameter Tuning (GridSearch) for better accuracy.
* Deploy the model using Streamlit or Flask.

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License
This project is licensed under the MIT License.
