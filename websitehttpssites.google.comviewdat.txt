# 📊 Modeling Insurance Claims Using Probability Distributions

This project demonstrates how different **probability distributions** can be applied to insurance data in order to model **claims behavior**.  
It highlights how statistical methods are directly connected to **real-world insurance decision-making**, leveraging my actuarial science background.

---

## 🎯 Project Objective
To explore how insurance companies can use **probability distributions** to answer practical business questions such as:
- How often will policyholders file claims?
- What is the probability of multiple claims in a portfolio?
- How soon might the next claim occur?
- What proportion of customers are paying very high premiums?
- How do we account for overdispersed (highly variable) claims?

---

## 🛠️ Tools & Libraries
- Python 3
- [pandas](https://pandas.pydata.org/) – dataset handling  
- [scipy.stats](https://docs.scipy.org/doc/scipy/reference/stats.html) – probability distributions  
- [numpy](https://numpy.org/) – numerical operations  

---

## 📂 Dataset
- A **synthetic insurance dataset** was generated for this project with 200 policyholder records.  
- Key columns include: `Annual_Premium`, `Claims_Count`, and customer/policy details.  
- The dataset is available in this repository: **`insurance_data.csv`**

---

## 📐 Distributions Modeled
Each section states a **research question**, applies the relevant distribution, and interprets the results in an **insurance business context**.

### 1️⃣ Poisson Distribution – Claims Frequency
**Question:**  
*What is the probability that a customer files 0, 1, or 2 claims in a year, given the average claims frequency?*  

**Business use:** Helps insurers understand claim-free proportions vs. frequent claimants for **pricing and reserving**.  

---

### 2️⃣ Binomial Distribution – Claim Occurrence
**Question:**  
*If each policyholder has a 30% chance of making a claim, what is the probability that 10 out of 30 customers file claims?*  

**Business use:** Portfolio-level claim occurrence modeling, supports **loss reserving and reinsurance planning**.  

---

### 3️⃣ Exponential Distribution – Time Between Claims
**Question:**  
*If claims occur once every 2 years on average, what is the probability the next claim occurs within 1 year?*  

**Business use:** Models **claim timing**, essential for **cash flow planning** and **short-term risk management**.  

---

### 4️⃣ Normal Distribution – Premiums
**Question:**  
*What proportion of policyholders pay more than 60,000 in annual premiums?*  

**Business use:** Identifies **high-premium customer segments** for **revenue concentration analysis** and **customer retention strategies**.  

---

### 5️⃣ Negative Binomial Distribution – Overdispersed Claims
**Question:**  
*What is the probability of observing 10 claims before 5 non-claims, when claim probability is 40%?*  

**Business use:** Captures **overdispersion** in claims, helping insurers avoid **underestimating variability** in high-risk portfolios.  

---

## 📊 Key Insights
- Probability distributions provide **quantitative answers** to business-critical insurance questions.  
- Simple assumptions (Poisson, Binomial) work for baseline modeling, but **real-world claims often require more flexible models** (Negative Binomial).  
- These models directly support **actuarial tasks** like **premium pricing, reserving, and risk management**.  

---

## 🚀 Next Steps
- Add **EDA (Exploratory Data Analysis)** and **Data Cleaning** steps.  
- Extend analysis with **simulation (Monte Carlo)** to project future claims.  
- Visualize distributions using **Matplotlib/Seaborn** for better portfolio communication.  

---

## 📌 Author
**GORDON WEST**  
- BSc. Actuarial Science  
- Data Science & Data Engineering Enthusiast  
- AWS Certified Solutions Architect Associate  

---

📢 *This project demonstrates how my actuarial science background can be applied to data-driven insurance risk modeling using Python.*
