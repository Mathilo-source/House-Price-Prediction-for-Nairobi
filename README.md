# Nairobi House Price Prediction

### Machine Learning | Real Estate Analytics | Predictive Modelling

## Project Overview

The Nairobi real estate market consists of properties with varying prices depending on factors such as location, property type, size, number of bedrooms, bathrooms, and parking availability.

However, determining a fair property price can be challenging for buyers, sellers, landlords, and real estate investors.

This project applies machine learning techniques to develop predictive models that estimate residential property prices across different areas of Nairobi, Kenya.

By analysing property characteristics and their relationship with market prices, the project explores how data-driven approaches can support more informed decisions in the real estate sector.

## Project Objectives

- Analyse property listing data to understand the Nairobi housing market.
- Identify property characteristics associated with variations in house prices.
- Clean and prepare the dataset for machine learning.
- Develop and compare different regression models.
- Evaluate model performance using appropriate regression metrics.
- Explore the potential of machine learning in supporting real estate pricing decisions.

## Machine Learning Approach

The project follows a structured machine learning workflow:

### 1. Data Cleaning and Preprocessing

The dataset undergoes preparation to improve its quality and suitability for modelling.

Key activities include:
- Identifying and handling missing values.
- Detecting and addressing duplicate property listings.
- Investigating suspicious values and outliers.
- Correcting data inconsistencies.
- Preparing categorical and numerical variables for modelling.

### 2. Exploratory Data Analysis (EDA)

Exploratory analysis is conducted to understand the distribution of property prices and relationships between property characteristics.

Areas of investigation include:
- Property price distributions.
- Price variations across Nairobi locations.
- Relationship between property size and price.
- Influence of bedrooms and bathrooms on property prices.
- Differences in prices across property types.

### 3. Model Development

Three regression algorithms are explored:

| Model | Purpose |
|---|---|
| Linear Regression | Establishes a baseline relationship between property characteristics and prices. |
| Decision Tree Regressor | Captures nonlinear relationships and complex patterns in property data. |
| Random Forest Regressor | Combines multiple decision trees to improve predictive performance and robustness. |

### 4. Model Evaluation

The models are evaluated using regression performance metrics, including:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted prices.
- **Mean Squared Error (MSE):** Measures the average squared prediction error.
- **Root Mean Squared Error (RMSE):** Measures prediction error in the same units as the target variable.
- **R-squared (R²):** Measures how much variation in property prices is explained by the model.

These metrics help assess predictive accuracy and compare model performance.

## Technology Stack

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Persistence | Joblib |
| Development Environment | Jupyter Notebook |
| Version Control | Git and GitHub |

## Repository Structure

```text
House-Price-Prediction-for-Nairobi/
│
├── GROUP_04_House_Price_Prediction_for_Nairobi_and_S_Notebook.ipynb
│
├── GROUP_04_House_Price_Prediction_for_Nairobi_and_S_Report.docx
│
├── GROUP_04_House_Price_Prediction_for_Nairobi_and_S_Slides.pptx
│
├── rf_property_price_model.joblib
│
└── .gitignore
```

### Project Files

- **Jupyter Notebook:** Contains the data analysis, preprocessing, model development, and evaluation workflow.
- **Project Report:** Documents the methodology, findings, and conclusions.
- **Presentation Slides:** Summarises the project and its key findings.
- **Random Forest Model:** Saved trained model for future use.

## Getting Started

### Prerequisites

Ensure you have Python installed, preferably Python 3.9 or later.

### 1. Clone the repository

```bash
git clone https://github.com/Mathilo-source/House-Price-Prediction-for-Nairobi.git
```

### 2. Navigate into the project directory

```bash
cd House-Price-Prediction-for-Nairobi
```

### 3. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter joblib
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells to explore the analysis and modelling process.

## Real-World Applications

The project demonstrates how machine learning can contribute to practical decision-making within the real estate industry.

Potential applications include:

- **Property Buyers:** Supporting buyers in evaluating whether listed properties are reasonably priced.
- **Property Sellers:** Helping sellers estimate competitive listing prices.
- **Real Estate Investors:** Supporting preliminary property valuation and investment analysis.
- **Real Estate Agencies:** Providing data-driven insights for property pricing.
- **Market Analysis:** Understanding pricing patterns and differences across Nairobi neighbourhoods.

## Limitations and Future Improvements

Although the project explores several machine learning approaches, property prices are influenced by factors that may not be fully captured in the available dataset.

Potential improvements include:

- Incorporating additional property and neighbourhood characteristics.
- Exploring advanced models such as XGBoost and Gradient Boosting.
- Applying hyperparameter optimization to improve model performance.
- Integrating geographical data to capture location-based pricing patterns.
- Developing an interactive web application for property price estimation.
- Incorporating regularly updated property listings to reflect changing market conditions.

## Project Contributors

This was developed as a collaborative group machine learning project.

## Key Takeaway

This project demonstrates the application of data science and machine learning to a practical problem in Kenya's real estate market.

It combines data preprocessing, exploratory analysis, predictive modelling, and model evaluation to investigate how property characteristics can be used to estimate house prices in Nairobi.

**The broader goal is to demonstrate how data can transform real-world decisions through predictive analytics.**

---

**Project:** Nairobi House Price Prediction

**Domain:** Real Estate Analytics | Machine Learning | Data Science