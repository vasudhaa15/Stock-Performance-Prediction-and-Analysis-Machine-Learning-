# 📈 Stock Performance Prediction and Analysis Using Machine Learning

This project analyzes Amazon (AMZN) stock performance using machine learning techniques to understand historical trends, assess investment risk, and predict future stock prices. The study uses historical stock market data from Yahoo Finance and evaluates multiple ML  models to identify the most accurate approach for stock price forecasting

## 👥 Team Members

- Mahalakshmi Nekkanti (U98024085)
- Vasudhaa Chowdary Nekkanti (U63568266)

**Faculty Guide:** Professor Abdallah Musmar

---

## 📌 Project Overview

This project focuses on analyzing Amazon's (AMZN) stock performance using Machine Learning techniques to understand historical trends, evaluate investment risks, and predict future stock prices.

By leveraging historical stock market data and advanced machine learning algorithms, the project aims to provide data-driven insights that can help investors make informed financial decisions.

---

## 🎯 Problem Statement

The objective of this project is to:

- Analyze Amazon's historical stock price performance.
- Calculate daily returns and moving averages.
- Evaluate investment risks using Value at Risk (VaR).
- Predict the 10th-day stock price using the previous 9 days' stock prices.
- Compare multiple machine learning models and identify the best-performing model.

---

## 💼 Business Motivation

Stock price prediction plays a crucial role in financial decision-making and risk management.

Investors need reliable forecasting methods to:

- Optimize investment strategies
- Reduce financial risks
- Identify market trends
- Improve portfolio performance

This project applies machine learning techniques to enhance prediction accuracy compared to traditional statistical approaches.

---

## ❓ Business Questions

1. How has Amazon's stock price changed over time?
2. What is Amazon's average daily return?
3. What are the short-term and long-term moving averages?
4. What is the Value at Risk (VaR) for Amazon stock?
5. Can future stock prices be predicted using historical data?
6. Which machine learning model performs best?

---

## 📊 Dataset Information

**Source:** Yahoo Finance

**Stock Symbol:** AMZN (Amazon)

### Features Used

- Historical Closing Prices
- Daily Returns
- Moving Averages
- Sliding Window Features (Previous 9 Days)

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- XGBoost
- Matplotlib
- Seaborn
- Yahoo Finance API
- Jupyter Notebook

---

## 🤖 Machine Learning Models

The following models were implemented and compared:

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest
- XGBoost

Evaluation Metrics:

- Mean Squared Error (MSE)
- Confusion Matrix
- ROC Curve
- Accuracy Score

---

## 📈 Exploratory Data Analysis

The project includes:

- Stock Price Trend Analysis
- Daily Return Analysis
- Moving Average Analysis
- Risk Assessment using VaR
- Stock Movement Visualization

---

## 🏆 Results

### Best Performing Model

**XGBoost**

- Mean Squared Error (MSE): **32.79**
- Highest prediction accuracy among all tested models.

### Stock Forecast

- Predicted Stock Movement: **Decrease**
- Predicted Next-Day Stock Price: **$194.86**

### Risk Metrics

- Average Daily Return: **0.172%**
- Value at Risk (VaR): **2.74%**

---

## 📌 Key Findings

- Amazon stock demonstrated consistent long-term growth.
- Machine learning models successfully captured stock price patterns.
- XGBoost significantly outperformed Logistic Regression, SVM, and Random Forest.
- VaR provided valuable insights into potential investment losses.
- Historical price data can effectively support future price forecasting.

---

## 📂 Project Structure

```text
stock-performance-prediction/
│
├── data/
│   └── amazon_stock_data.csv
│
├── notebooks/
│   └── Stock_Analysis.ipynb
│
├── images/
│   ├── stock_trend.png
│   ├── moving_average.png
│   ├── confusion_matrix.png
│   └── roc_curve.png
│
├── presentation/
│   └── ML_Stock_Project.pptx
│
├── README.md
└── requirements.txt
```

---

## 🚀 Future Improvements

- Incorporate market sentiment analysis.
- Include trading volume as a predictive feature.
- Integrate real-time stock market data.
- Explore deep learning models such as LSTM and GRU.
- Deploy the prediction model as a web application.

---

## 📚 References

1. Chen, T., & Guestrin, C. (2016). XGBoost: A Scalable Tree Boosting System.
2. Fawcett, T. (2006). An Introduction to ROC Analysis.
3. Jorion, P. (2007). Value at Risk: The New Benchmark for Managing Financial Risk.
4. Yahoo Finance – Historical Stock Data.

---

## ✅ Conclusion

This project successfully combines machine learning and financial analytics to predict Amazon stock prices and assess investment risk. Among all evaluated models, XGBoost delivered the most accurate predictions, making it the preferred model for stock forecasting. The results demonstrate the effectiveness of machine learning in supporting informed and data-driven investment decisions.

---

## 📄 License

This project was developed for academic purposes as part of a Machine Learning course under the guidance of Professor Abdallah Musmar.
