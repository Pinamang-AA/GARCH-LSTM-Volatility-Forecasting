 GARCH vs. LSTM: Advanced Volatility Forecasting for Financial Markets

Project Goal
This project executes a rigorous comparative analysis of the statistical GARCH(1,1) model and the deep learning LSTM Recurrent Neural Network to forecast the volatility (risk) of the S&P 500 ETF (SPY). This work showcases proficiency in advanced time series econometrics and modern machine learning.

 Key Results and Comparative Analysis

The project focused on modeling squared log returns as the proxy for conditional volatility.

 I. GARCH Model (Statistical Validation)
The GARCH model was successfully fitted using a Student's t-distribution to correctly model the "fat tails" characteristic of financial returns.

| Metric / Parameter | Value | Statistical Conclusion |
| :--- | :--- | :--- |
| Persistence ($\alpha + \beta$) | $0.9912$ | Volatility is highly persistent (shocks decay slowly). |
| Model Validation | ARCH-LM P-value: $0.9971$ | CRITICAL: Successfully captured all time-varying volatility, proving the model is theoretically sound. |
| Forecast | 1.04% to 1.21% over 30 days | Volatility is forecast to mean-revert upwards, consistent with high persistence. |


 II. LSTM Model (Predictive Performance)
A 60-day look-back LSTM network was trained as a predictive counterpart to the GARCH model.

| Metric | Value | Predictive Accuracy |
| :--- | :--- | :--- |
| Mean Absolute Error (MAE) | $0.00012898$ | Low absolute error confirms strong correlation between predicted and actual volatility proxy. |
| Mean Squared Error (MSE) | $0.00000006$ | Indicates high performance in minimizing the difference between predicted and true squared returns. |


Conclusion: Statistical Rigor Meets Predictive Power

This comparison demonstrates a mastery of the quantitative trade-off:
* GARCH provides the explanations and statistically validated theory** required for risk management.
* LSTM provides flexible, low-error predictions by modeling non-linear patterns.

This project reinforces my foundation in Applied Statistics while building expertise in Deep Learning, making me an ideal candidate for a fully funded Master's research project.

Technologies Used
Python, Pandas, NumPy, YFinance, statsmodels, arch, TensorFlow/Keras, Scikit-learn, Matplotlib.
