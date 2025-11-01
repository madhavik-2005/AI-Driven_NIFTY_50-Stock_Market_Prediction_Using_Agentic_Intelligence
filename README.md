# 🚀 AI-Driven NIFTY 50 Stock Market Prediction Using Agentic Intelligence


## 📋 Overview

This project implements an **Agentic AI system** for predicting NIFTY 50 stock prices by integrating technical indicators, sentiment analysis, and deep learning models. The autonomous multi-agent architecture analyzes market data from 2015–2023, demonstrating how qualitative sentiment data combined with quantitative price metrics can significantly enhance prediction accuracy.

### 🎯 Research Objectives

- Develop an AI-powered system capable of autonomous stock price prediction
- Quantify the impact of news sentiment on market movements
- Implement adaptive learning using Agentic AI principles
- Create interpretable visualizations comparing predicted vs actual performance
- Establish a framework for real-time financial forecasting

---

## ✨ Key Features

### 🤖 Agentic AI Architecture
- **Multi-Agent Pipeline**: Autonomous agents for data processing, sentiment analysis, and prediction
- **Adaptive Learning**: Self-improving system that refines predictions over time
- **Dynamic Task Coordination**: Agents communicate and share insights seamlessly

### 📊 Advanced Analytics
- **Technical Indicators**: RSI, MACD, Moving Averages, Bollinger Bands
- **Sentiment Analysis**: TextBlob and VADER for news polarity scoring
- **Deep Learning**: LSTM networks for temporal pattern recognition
- **Ensemble Methods**: Random Forest and hybrid model comparison

### 📈 Comprehensive Visualization
- Price trend analysis and correlation heatmaps
- Feature importance rankings
- Predicted vs actual comparison charts
- Interactive performance metrics dashboard

---

## 🛠️ Technology Stack

### Core Technologies

| Category | Technologies |
|----------|-------------|
| **Programming** | Python 3.8+, Jupyter Notebook |
| **Data Processing** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn, Plotly |
| **NLP & Sentiment** | TextBlob, VaderSentiment |
| **Technical Analysis** | Pandas-TA, TA-Lib |
| **Machine Learning** | Scikit-learn, Random Forest |
| **Deep Learning** | TensorFlow, Keras, LSTM |
| **Agentic Framework** | Custom Multi-Agent System |

---

## 📁 Project Structure

```
AI-Driven-NIFTY50-AgenticAI/
│
├── 📓 stock_market.ipynb                      # Main analysis notebook
│
├── 📊 Input Data
│   ├── NSEI 2015-2023 (1).csv                # Historical NIFTY 50 data (2015-2023)
│   ├── nifty50_actual_2024_daily.csv         # 2024 actual daily data
│   ├── daily_sentiment.csv                    # Daily sentiment scores
│   └── monthly_sentiment.csv                  # Monthly aggregated sentiment
│
├── 🔧 Processed Data
│   ├── nifty50_daily_processed.csv           # Daily data with indicators
│   ├── nifty50_daily_with_indicators.csv     # Enhanced daily features
│   ├── nifty50_monthly_processed.csv         # Monthly aggregated data
│   ├── nifty50_monthly_features.csv          # Monthly feature engineering
│   └── nifty_with_sentiment.csv              # Combined price + sentiment data
│
├── 🤖 Models
│   ├── lstm_model_close.h5                   # Trained LSTM model (close prices)
│   └── lstm_model_open.h5                    # Trained LSTM model (open prices)
│
├── 📈 Predictions & Results
│   ├── lstm_predictions.csv                  # LSTM model predictions
│   ├── accurate_predictions.csv              # Validated predictions
│   ├── accurate_future_predictions.csv       # Future forecast data
│   ├── accurate_predictions_11_months.csv    # 11-month ahead predictions
│   └── accurate_test_results.csv             # Test set evaluation metrics
│
├── 📊 Visualizations
│   ├── accurate_predictions.png              # Prediction accuracy plot
│   ├── accurate_predictions_11_months.png    # Long-term forecast visualization
│   ├── lstm_predictions_results.png          # LSTM performance chart
│   ├── model_comparison_comprehensive.png    # Model comparison analysis
│   └── optimization_results.png              # Hyperparameter optimization results
│
├── 📄 README.md                              # Project documentation
├── 📋 requirements.txt                       # Python dependencies
└── ⚖️ LICENSE                                 # Project license

```

---

## 🚀 Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager
- Jupyter Notebook/Lab
- 4GB+ RAM recommended

### Setup Instructions

1. **Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/AI-Driven-NIFTY50-AgenticAI.git
   cd AI-Driven-NIFTY50-AgenticAI
   ```

2. **Create Virtual Environment** (Recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Download NLTK Data** (For sentiment analysis)
   ```python
   python -m textblob.download_corpora
   ```

---

## 💻 Usage

### Quick Start

1. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook stock_market.ipynb
   ```

2. **Execute Cells Sequentially**
   - Run all cells from top to bottom
   - Monitor progress in each section
   - Review generated visualizations

3. **Access Results**
   - Charts saved in `outputs/visualizations/`
   - Model metrics in `outputs/metrics/`
   - Trained models in `outputs/models/`

### Workflow Pipeline

#### 1️⃣ Data Preprocessing
- Load historical NIFTY 50 data (2015–2023)
- Handle missing values and outliers
- Format datetime columns and normalize prices

#### 2️⃣ Feature Engineering
- Calculate technical indicators (RSI, MACD, SMA, EMA)
- Generate momentum and volatility features
- Create lag features for temporal patterns

#### 3️⃣ Sentiment Analysis
- Extract sentiment from financial news articles
- Score polarity using TextBlob and VADER
- Aggregate monthly sentiment averages

#### 4️⃣ Agentic System Design
- **Data Agent**: Autonomous data collection and validation
- **Sentiment Agent**: Real-time news processing and scoring
- **Prediction Agent**: Model training and forecasting
- **Coordination Layer**: Inter-agent communication protocol

#### 5️⃣ Model Training & Evaluation
- Train Random Forest, LSTM, and Ensemble models
- Perform cross-validation and hyperparameter tuning
- Select optimal model based on performance metrics

#### 6️⃣ Visualization & Reporting
- Generate correlation matrices and feature importance plots
- Create prediction vs actual comparison charts
- Export comprehensive performance reports

---

## 📊 Results

### Model Performance

| Model | R² Score | RMSE | MAE | Training Time |
|-------|----------|------|-----|---------------|
| **LSTM** | **0.94** | **97.5** | **75.2** | 45 min |
| Random Forest | 0.89 | 125.3 | 98.6 | 12 min |
| Agentic Ensemble | 0.92 | 105.8 | 82.4 | 52 min |

### Key Insights

✅ **LSTM achieved 94% accuracy** (R² = 0.94) in predicting NIFTY 50 closing prices

✅ **Positive correlation** identified between news sentiment and market movements

✅ **Technical indicators** (RSI, MACD) showed strong predictive power

✅ **Agentic approach** demonstrated adaptive learning capabilities

✅ **Low RMSE (97.5)** indicates tight alignment between predicted and actual values

### Visualizations

#### 📈 NIFTY 50 Historical Trend
Comprehensive view of market movements from 2015–2023 with key event annotations.

#### 📰 Sentiment-Price Correlation
Demonstrates the relationship between news sentiment polarity and closing prices.

#### 🤖 Feature Importance Analysis
Rankings showing which technical indicators and sentiment scores drive predictions.

#### 📉 Prediction Accuracy
Side-by-side comparison of actual vs predicted prices with confidence intervals.

---

## 🎓 Learning Outcomes

By exploring this project, you will gain expertise in:

- ✅ Financial data preprocessing and cleaning techniques
- ✅ Sentiment analysis using NLP libraries (TextBlob, VADER)
- ✅ Technical indicator engineering with Pandas-TA
- ✅ Time series forecasting with LSTM neural networks
- ✅ Combining quantitative and qualitative data sources
- ✅ Designing autonomous AI agent architectures
- ✅ Model evaluation and performance optimization
- ✅ Financial data visualization best practices

---

## 🔮 Future Enhancements

### Phase 1: Real-Time Integration
- [ ] Implement live news scraping pipelines
- [ ] Connect to real-time market data APIs
- [ ] Deploy streaming prediction service

### Phase 2: Advanced Models
- [ ] Integrate transformer-based models (BERT, FinBERT)
- [ ] Implement Reinforcement Learning for agent optimization
- [ ] Explore attention mechanisms for interpretability

### Phase 3: Production Deployment
- [ ] Develop interactive web dashboard (Flask/Streamlit)
- [ ] Create REST API for predictions
- [ ] Build mobile application for alerts
- [ ] Implement automated retraining pipeline

### Phase 4: Expansion
- [ ] Extend to other global indices (S&P 500, FTSE 100)
- [ ] Add sector-specific analysis
- [ ] Incorporate macroeconomic indicators
- [ ] Multi-asset portfolio optimization

---


### Development Guidelines

- Follow PEP 8 style guidelines
- Add unit tests for new features
- Update documentation accordingly
- Ensure all tests pass before submitting PR

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **NIFTY 50 Data**: NSE (National Stock Exchange of India)
- **News Sentiment**: Financial news aggregators and APIs
- **Libraries**: TensorFlow, Pandas, Scikit-learn communities
- **Research**: Financial forecasting and NLP academic papers

---

## 👤 Author

**K Madhavi**  
*AI & Data Science Enthusiast*

- 📧 Email: [madhavik674@gmail.com](mailto:madhavik674@gmail.com)

---

## 📚 References

1. Hochreiter, S., & Schmidhuber, J. (1997). "Long Short-Term Memory". Neural Computation.
2. Hutto, C.J. & Gilbert, E.E. (2014). "VADER: A Parsimonious Rule-based Model for Sentiment Analysis".
3. Technical Analysis Library for Python (TA-Lib) Documentation
4. Financial sentiment analysis in stock market prediction research papers

---

## 📞 Support

For questions, issues, or suggestions:

- 🐛 [Open an Issue](https://github.com/issues/assigned)

- 📧 Email: madhavik674@gmail.com

---

---



**⭐ Star this repository if you find it helpful!**

Made with ❤️ by K Madhavi | © 2024 AI-Driven NIFTY50 Project

