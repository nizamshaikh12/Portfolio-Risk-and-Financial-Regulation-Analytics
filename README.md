# Portfolio Risk and Financial Regulation Analytics — Python & Excel/VBA

**MSc Financial Technology — Financial Regulation**  
*National College of Ireland, Dublin | Student ID: 24198170*

---

## Overview

This project brings together multi-asset portfolio risk analytics and fixed-income calculations using a combination of Excel/VBA and Python. The work focuses on bond pricing, interest rate sensitivity and portfolio Value at Risk (VaR) and Conditional VaR (CVaR), all framed within the context of modern financial regulation.

Calculations are implemented in Excel/VBA for transparency and auditability, with Python used to structure data, support numerical checks and prepare portfolio inputs.

---

## Objectives

- Build bond pricing and risk modules using Excel formulas and VBA macros
- Compute present value (PV), yield to maturity (YTM) and Macaulay duration for coupon bonds
- Analyse interest rate sensitivity and convexity for a single bond across discount rate scenarios
- Construct a multi-asset equity portfolio and compute covariance matrix, portfolio variance and volatility
- Estimate portfolio Value at Risk (VaR) and Conditional Value at Risk (CVaR) at high confidence levels
- Link each risk metric to its role in financial regulation (IFRS 9, Basel, IRRBB, capital ratios)

---

## Bond Analytics (Excel/VBA)

The Excel workbook includes VBA-driven templates for:

- Present value of coupon bond as annuity + lump sum
- YTM estimation via numerical methods
- Macaulay duration calculation and interpretation as interest rate risk
- Sensitivity table of bond PV across a grid of discount rates
- Visualisation of the inverse, convex relationship between bond prices and interest rates

These outputs are discussed in relation to fair value accounting, effective interest rate methods and interest rate risk in the banking book.

---

## Portfolio Risk: Covariance, VaR and CVaR

Using a 10-asset equity portfolio (e.g. CRM, CSCO, GS, JPM, MCD, META, MSFT, NFLX, SBUX, WMT), the analysis covers:

- Import and alignment of historical price data
- Computation of log returns and excess returns
- Estimation of the full variance–covariance matrix
- Portfolio variance and standard deviation given a set of weights
- Parametric VaR and CVaR estimation for the portfolio at specified confidence levels
- Interpretation of VaR/CVaR in a regulatory risk management context

---

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Microsoft Excel** | Main environment for bond and portfolio templates |
| **VBA (Visual Basic for Applications)** | Custom functions and macros for PV, YTM, duration, sensitivity and risk measures |
| **Python 3** | Supporting calculations, data structuring and validation |
| **Pandas / NumPy** | Numerical operations and time-series handling in notebooks |
| **Jupyter Notebook** | Documentation of calculations and replication of selected analytics |

---

## How to Use

1. Clone this repository or download the files
2. Open the Excel workbook with macros enabled to explore the VBA-based bond and portfolio models
3. Open the Python notebook(s) in **Jupyter Notebook** or **Google Colab** to view supporting calculations and checks
4. Adjust inputs (bond parameters, portfolio weights, return history) to explore different risk scenarios

> **Requirements:** Python 3.x, pandas, numpy (for notebook components); Excel with macro support for VBA models.

---

## Author

**Mohd Nizam Nasir Shaikh**

MSc Financial Technology — National College of Ireland, Dublin

LinkedIn: https://www.linkedin.com/in/nizam-shaikh-90b737199  
GitHub: https://github.com/nizamshaikh12
