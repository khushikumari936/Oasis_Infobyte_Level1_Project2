# Customer Segmentation Analysis

## Project Overview

This project focuses on performing Customer Segmentation Analysis for an e-commerce business using transactional retail data. The goal of the project is to analyze customer purchasing behavior and group customers into meaningful segments using machine learning techniques.

Customer segmentation helps businesses:
- understand customer behavior,
- identify valuable customers,
- improve marketing strategies,
- increase customer retention,
- enhance overall business decision-making.

---

# Dataset

Dataset used:
Online Retail / Customer Segmentation Dataset

The dataset contains:
- Invoice details
- Product information
- Quantity purchased
- Unit price
- Customer IDs
- Country information
- Transaction dates

---

# Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

# Project Workflow

## 1. Data Collection

The dataset was downloaded using KaggleHub and imported into Jupyter Notebook for analysis.

---

## 2. Data Cleaning

The following data cleaning steps were performed:

- Removed missing Customer IDs
- Removed duplicate rows
- Converted `InvoiceDate` into datetime format
- Removed negative quantities (returned products)
- Removed zero or negative unit prices
- Converted product descriptions from uppercase to proper title case
- Created a new column:
  
  `TotalAmount = Quantity × UnitPrice`

---

## 3. Exploratory Data Analysis (EDA)

EDA was performed to understand:
- customer purchasing behavior,
- sales distribution,
- top-selling products,
- country-wise transactions,
- monthly sales trends.

Visualizations created:
- Bar charts
- Histograms
- Scatter plots
- Boxplots

---

## 4. Feature Engineering

Customer-level metrics were created using RFM analysis.

### RFM Metrics

- **Recency** → Days since last purchase
- **Frequency** → Number of purchases
- **Monetary** → Total spending amount

These metrics were used to understand customer behavior patterns.

---

## 5. Customer Segmentation

K-Means Clustering algorithm was used to segment customers into different groups based on their purchasing behavior.

Steps performed:
- Data scaling using StandardScaler
- Elbow Method to determine optimal clusters
- K-Means clustering implementation
- Cluster visualization and interpretation

---

# Business Insights

The project helps identify:
- High-value customers
- Loyal customers
- Inactive customers
- Low-spending customers

These insights can help businesses create targeted marketing strategies and improve customer engagement.

---

# Sample Business Recommendations

- Provide loyalty rewards to premium customers
- Offer discounts to inactive customers
- Create personalized marketing campaigns
- Improve retention strategies for at-risk customers

---

# Project Structure
