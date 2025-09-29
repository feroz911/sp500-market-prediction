# S&P 500 Stock Market Prediction Using Machine Learning

A comprehensive machine learning project that predicts the daily direction of the S&P 500 index using historical price data and technical indicators. The model employs a Random Forest classifier with advanced feature engineering to achieve improved prediction accuracy.

## 🎯 Key Features

- **Historical Data Analysis**: Downloads and processes complete S&P 500 historical data
- **Advanced Feature Engineering**: Creates technical indicators including price ratios and trend momentum
- **Robust Backtesting**: Implements realistic historical testing framework to validate model performance
- **Enhanced Model Architecture**: Uses Random Forest with probability thresholds for improved precision
- **Comprehensive Evaluation**: Multiple performance metrics and visualizations

## 🛠️ Technologies Used

- **Python 3.x**
- **yfinance**: Yahoo Finance API for historical market data
- **pandas**: Data manipulation and analysis
- **scikit-learn**: Machine learning algorithms and evaluation metrics
- **matplotlib**: Data visualization and plotting
- **Jupyter Notebook**: Interactive development environment


### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd s&p500
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

5. **Open the notebook**
   - Open `sp500_market_prediction.ipynb` in Jupyter
   - Run cells sequentially to reproduce the analysis

## 📖 Notebook Contents

The main notebook is organized into the following sections:

### 1. Data Collection and Setup
- Import necessary libraries
- Download S&P 500 historical data from Yahoo Finance
- Initial data exploration

### 2. Data Exploration
- Examine data structure and time range
- Visualize price history
- Check data quality and completeness

### 3. Feature Engineering
- Create target variables (up/down predictions)
- Remove unnecessary columns
- Filter data for recent market patterns (1990 onwards)

### 4. Model Training and Initial Testing
- Set up Random Forest classifier
- Train on historical data
- Initial performance evaluation

### 5. Backtesting Framework
- Implement walk-forward validation
- Simulate real-world trading scenarios
- Evaluate model robustness over time

### 6. Enhanced Features and Model Improvements
- Create advanced technical indicators:
  - Rolling price ratios (2, 5, 60, 250, 1000 days)
  - Trend momentum indicators
  - Market volatility measures
- Implement probability thresholds for conservative predictions

### 7. Final Results
- Test improved model with enhanced features
- Compare performance metrics
- Analyze prediction accuracy and distribution

## 🔍 Model Architecture

### Random Forest Classifier
- **Initial Model**: 100 estimators, min_samples_split=100
- **Enhanced Model**: 200 estimators, min_samples_split=50
- **Features**: OHLCV data + technical indicators
- **Target**: Binary classification (up/down direction)

### Technical Indicators
- **Price Ratios**: Current price vs. rolling averages
- **Trend Indicators**: Sum of up days in rolling windows
- **Time Horizons**: 2, 5, 60, 250, and 1000 trading days

### Prediction Strategy
- Uses prediction probabilities instead of hard classifications
- Applies 60% confidence threshold for conservative predictions
- Only predicts "up" when model is highly confident

## 📈 Performance Metrics

The model is evaluated using:
- **Precision Score**: Accuracy of positive predictions
- **Prediction Distribution**: Frequency of up/down predictions
- **Backtesting Results**: Historical performance simulation
- **Visual Analysis**: Actual vs. predicted comparisons


### Potential Improvements
- **Additional Technical Indicators**: RSI, MACD, Bollinger Bands
- **Alternative Algorithms**: XGBoost, Neural Networks, LSTM
- **Fundamental Analysis**: Economic indicators, earnings data
- **Risk Management**: Position sizing and stop-loss strategies
- **Multi-timeframe Analysis**: Hourly, weekly, and monthly predictions



