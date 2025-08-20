# Methodology

## 1. Data Preparation
- Clean missing values  
- Standardize units (tons, km, CO₂e)  
- Merge SCM dataset with emission factors  

## 2. Machine Learning
- **Forecasting demand** using ARIMA/XGBoost  
- **Classification** for high-emission suppliers  
- **Clustering** suppliers by risk/sustainability  

## 3. Optimization
- Multi-objective optimization (Pareto / Genetic Algorithm)  
- Objectives:  
  - Minimize Cost 💰  
  - Minimize Emissions 🌱  
  - Maximize Efficiency 📦  

## 4. Dashboard Development
- Built in **Streamlit/Plotly Dash**  
- Features:  
  - Scenario Planning (“What if air → rail?”)  
  - Pareto Trade-off visualization  
  - Carbon footprint KPI tracker  

## 5. Managerial Insights
- Actionable recommendations for executives  
- Aligns with ESG & cost-reduction goals  
