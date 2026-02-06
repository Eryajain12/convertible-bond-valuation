# Convertible Bond Valuation & Risk Sensitivity Analysis

## Overview
This project implements a **Python-based convertible bond fair value framework**, decomposing valuation into a **bond floor** and an **embedded equity conversion option**.  
The model is designed to mirror the type of valuation and risk analysis performed by **securities valuation, market risk, and independent price verification (IPV)** teams.

---

## Methodology
- **Bond Floor:** Discounted coupon cash flows using the risk-free rate plus a credit spread.
- **Equity Optionality:** Embedded conversion option priced using a **Cox–Ross–Rubinstein (CRR) binomial tree** with early conversion logic.
- **Discounting:** Practical risk-adjusted discounting applied to continuation values.

---

## Risk Sensitivities
- **Delta:** Equity sensitivity computed using **symmetric finite differences (central differences)**.
- **CS01:** Credit spread sensitivity computed using **symmetric finite differences**.

---

## Stress & Scenario Analysis
Valuation impact is assessed under multiple market scenarios, including:
- Equity price shocks  
- Volatility changes  
- Interest rate shifts  
- Credit spread widening  
- Combined adverse stress scenarios  

---

## Model Validation
- Verified **monotonicity** with respect to equity price, volatility, and credit spreads.
- Confirmed **numerical convergence** across different binomial tree discretizations.
- Ensured valuation behavior aligns with financial intuition (e.g., deep ITM conversion vs bond floor).

---

## Assumptions & Limitations
- No issuer call or investor put features.
- No dividend yield on the underlying equity.
- Coupon dates aligned to the nearest tree timestep.
- Credit risk incorporated via spread-adjusted discounting rather than default modeling.

---

## Tools
- Python  
- NumPy  
- Pandas  

---

*This project is intended for educational and portfolio purposes and reflects simplified valuation assumptions.*
