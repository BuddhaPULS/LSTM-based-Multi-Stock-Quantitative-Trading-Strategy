# Stock Price Prediction with LSTM

This project implements a stock price prediction model using a stacked LSTM (Long Short-Term Memory) network with PyTorch. The goal is to predict the next day's 'close' price based on a 10-day lookback window of 30 different features.

The pipeline is contained within a single Jupyter Notebook (`price_prediction_normalized.ipynb`) and is divided into three main parts:
1.  **Data Preprocessing:** Cleaning, time-based splitting, outlier capping, and per-stock normalization.
2.  **Model Training & Evaluation:** Building, training, and evaluating the LSTM model using standard regression metrics (RMSE, R²).
3.  **Directional Accuracy:** Calculating the model's ability to predict the *direction* (up or down) of price movement, a key metric for trading strategies.

## 📈 Results

### Test Set Performance (2024 Data)

These metrics evaluate the model's accuracy in predicting the exact price.

| Metric | Value |
| :--- | :--- |
| **R² Score** | 0.9954 |
| **Test RMSE** | 15.205 |
| **Test MAE** | 5.480 |
| **Test MSE** | 231.201 |

### Validation Set Performance (2023 Data)

This metric evaluates the model's accuracy in predicting the *direction* of the price change.

| Metric | Value |
| :--- | :--- |
| **Mean Directional Accuracy** | 67.45% |

---

## 🛠️ Methodology Pipeline

The project follows a strict, chronologically-ordered process to prevent data leakage.

### 1. Data Preprocessing

This section prepares the raw data for time-series modeling.

* **Input:** `raw_data.csv`
* **Time-Based Split:** The data is split chronologically, not randomly.
    * **Training Set:** 2020-01-01 to 2022-12-31
    * **Validation Set:** 2023-01-01 to 2023-12-31
    * **Test Set:** 2024-01-01 to 2024-12-31
* **Outlier Capping:** Outliers are capped at the 1% and 99% quantiles. These quantiles are calculated *per-stock* using **only the training data** and then applied to the validation and test sets.
* **Normalization:** A `MinMaxScaler` is fitted to each of the 30 features. This is also done *per-stock* using **only the training data**. The fitted scalers are saved to the `scalers/` directory.
* **Windowing:** A 10-day lookback window is used.
    * **X (Features):** 10 time steps of 30 features.
    * **y (Target):** The normalized 'close' price at the 11th time step.
* **Output:** `lstm_data(normalized_close).npz` (processed, windowed data) and the `scalers/` directory.

### 2. Model Training & Evaluation

This section builds and trains the deep learning model.

* **Model Architecture:** A stacked LSTM model with:
    * 2 LSTM layers (128 hidden units each)
    * Dropout (0.2)
    * A final Linear layer to output a single value.
* **Training:**
    * **Framework:** PyTorch
    * **Device:** Detects and uses MPS (Apple Silicon) or CPU.
    * **Loss Function:** `nn.MSELoss()`
    * **Optimizer:** `Adam` (lr=0.001, weight_decay=1e-5)
    * **Scheduler:** `ReduceLROnPlateau` (monitors validation loss with patience 3).
    * **Techniques:** Gradient Clipping (max_norm=1.0) and Early Stopping (patience 5) are used to ensure stable training.
    * **Output:** The best model is saved to `best_lstm_model.pt` and a `loss_curve.png` is generated.
* **Evaluation:**
    * The model predicts on the test set (2024 data).
    * Predictions are **inverse-transformed** back to their original price scale by loading the corresponding `scaler_{symbol}.pkl` for each stock.
    * Metrics (R², RMSE, etc.) are calculated on the real prices.
    * Predictions are saved to `test_prediction_price.csv` and `test_predictions.npz`.
    * Predictions are also generated for the validation set and saved to `val_predictions.npz` for use in the next step.

### 3. Directional Accuracy Calculation

This section provides a more practical evaluation of the model's trading utility.

* **Input:** `val_predictions.npz` (2023 validation set predictions).
* **Logic:** For each stock, the script compares the *direction* of the predicted change (e.g., `pred[t+1] > pred[t]`) with the *direction* of the actual change (`true[t+1] > true[t]`).
* **Metric:** Accuracy is the percentage of days the model correctly predicted whether the price would go up or down.
* **Output:** `directional_accuracy.csv`, containing the directional accuracy for each stock.

---

## 🚀 How to Run

1.  **Clone the repository:**
    ```bash
    git clone [your-repo-url]
    cd [your-repo-name]
    ```

2.  **Install dependencies:**
    It is recommended to use a virtual environment.
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    pip install -r requirements.txt
    ```

3.  **Provide Input Data:**
    Place your `raw_data.csv` file in the root directory of the project.

4.  **Run the Notebook:**
    Open `price_prediction_normalized.ipynb` in VSCode or Jupyter. Run the cells in order from top to bottom:
    * **Cell 1:** Runs the full preprocessing pipeline.
    * **Cell 2:** Trains the LSTM, saves the model, and evaluates on the test set.
    * **Cell 3:** Calculates directional accuracy on the validation set.

5.  **Check the Outputs:**
    After running, the following files and folders will be generated:
    * `scalers/`: Contains all fitted scalers.
    * `lstm_data(normalized_close).npz`: The processed dataset.
    * `best_lstm_model.pt`: The best trained model.
    * `loss_curve.png`: Plot of training vs. validation loss.
    * `test_prediction_price.csv`: Final predictions on the 2024 test data.
    * `directional_accuracy.csv`: Directional accuracy for all stocks in the 2023 validation set.

---

## 📋 Requirements

A `requirements.txt` file should contain the following:
numpy pandas torch scikit-learn joblib matplotlib tqdm jupyte