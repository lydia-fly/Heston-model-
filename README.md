# Heston–Vasicek Volatility Surface Calibration Project

# 🧠 Project Summary
This research explores the performance of the Heston–Vasicek stochastic volatility model
under low and negative interest rate environments. It calibrates the model to SPY call option data,
evaluates implied volatility surfaces, and tests model robustness to changes in the risk-free rate.

# 🔧 Key Features
- Calibration of Heston–Vasicek model using Python (SLSQP optimizer)
  
- Volatility surface fitting for SPY ETF call options
  
- Analysis of implied volatility smile shift across different interest rates (positive → negative)

- Comparison of in-sample vs. out-of-sample errors using random and maturity-based splits

# 📁 Project Structure
- data/: Raw and cleaned SPY option data + UST yields
  
- calibration/: Model fitting code (SLSQP optimizer, parameter bounds)
  
- plots/: Volatility surface and smile comparisons under various interest rates
  
- report/: Final RA report (PDF), results summary

# 📌 Sample Code Snippet
Example: Heston–Vasicek Pricing with Varying Interest Rate

def heston_price(S0, K, v0, kappa, theta, sigma, rho, lambd, tau, r):

    Heston closed-form price implementation (simplified)
    
    r: risk-free rate (can be negative)
    
    Return: European call option price under risk-neutral measure
    pass

Varying r0 from 0.03 → 0.001 → -0.01

r_list = [0.03, 0.001, -0.01]

for r0 in r_list:

    prices = heston_price(S0=600, K=K_array, v0=0.02, kappa=3, theta=0.05,
                          sigma=0.3, rho=-0.8, lambd=0.03, tau=T_array, r=r0)
                          
    plot_smile(prices, label=f"r0 = {r0}")

## 📊 Results
- Heston–Vasicek model shows stable IV smile shape under negative rates
  
- Option price levels drop due to lower discounting, but smile curvature remains intact
- 
- Random split yields lower OOS error, maturity split reflects forward-looking challenges

## 🧩 Next Steps
- Publish as GitHub repository with README, code, plots

- Extend to include Hull–White interest rate dynamics
  
- Add rolling calibration comparison under changing macro conditions

Author: Lydia Xu

Date: 2025-09

University of Waterloo – Quantitative Finance RA Project
