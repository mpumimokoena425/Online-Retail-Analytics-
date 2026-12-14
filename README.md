# Online Retail Analytics

### Mathematical Statistics | Customer Intelligence | Interactive Data Visualisation

## Project Overview

An end-to-end statistical analysis of online retail
transactions, integrating mathematical statistics,
unsupervised machine learning and interactive
business intelligence dashboards.

## Key Results

| Indicator | Result |
|---|---:|
| Original Records | 541,909 |
| Eligible Transactions | 524,878 |
| Gross Sales | £10,642,110.80 |
| Total Orders | 19,960 |
| Identified Customers | 4,338 |
| Average Order Value | £533.17 |
| Repeat Customer Rate | 65.58% |
| UK Revenue Share | 84.59% |
| Customer Gini Coefficient | 0.7158 |
| Selected Customer Segments | 2 |
| Silhouette Score | 0.4325 |

## Research Objectives

- Investigate commercial performance and purchasing patterns.
- Evaluate statistical differences across customer markets.
- Quantify estimation uncertainty using bootstrap methods.
- Identify customer segments through unsupervised learning.
- Assess customer retention and revenue concentration.
- Translate statistical findings into strategic recommendations.

## Methodology

- Data cleaning and feature engineering
- Exploratory data analysis
- Descriptive mathematical statistics
- Pearson and Spearman correlation
- Mann–Whitney U and Kruskal–Wallis tests
- Holm multiple testing correction
- Bootstrap confidence intervals
- RFM customer analysis
- Lorenz curve and Gini coefficient
- Principal Component Analysis
- K-means clustering
- Cluster stability assessment
- Cohort retention analysis
- Revenue sensitivity analysis
- Experimental design and statistical power

## Live Interactive Dashboards 

Explore the commercial performance, statistical findings
and customer intelligence through 22 interactive
Plotly dashboards.
 
- [Launch Dashboard Gallery](https://mpumimokoena425.github.io/Online-Retail-Analytics-/dashboards/)
- [Launch Executive Dashboard](https://mpumimokoena425.github.io/Online-Retail-Analytics-/online_retail_executive_dashboard.html)
- [Executive Summary](executive_summary.md)
- [Complete Analytical Notebook](notebook/online-retail-analytics.ipynb)

## Technologies

- Python
- pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Plotly
- Jupyter Notebook
- Kaggle

## Repository Structure

- notebooks/ — Complete analytical notebook
- dashboards/ — Interactive dashboard collection
- analytical_data/ — Selected analytical datasets
- requirements.txt — Software dependencies
- executive_summary.md — Principal research findings
- online_retail_executive_dashboard.html — Executive dashboard
- README.md — Project documentation

## Dataset

The analysis uses the Online Retail dataset, containing
transaction records from a UK-based online retailer
between December 2010 and December 2011.

- [Kaggle Dataset](https://www.kaggle.com/datasets/carrie1/ecommerce-data)
- [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online-retail)

Dataset reference:

Chen, D. (2015). Online Retail.
UCI Machine Learning Repository.
https://doi.org/10.24432/C5BW33

## Reproducibility

Install the required dependencies:

    pip install -r requirements.txt

Download the original dataset from Kaggle.

Open the analytical notebook using Jupyter Notebook
or Kaggle and execute all cells sequentially.

The notebook generates the analytical datasets,
statistical results, interactive dashboards and
publication assets.

For local execution, update the dataset and output
directory paths in the notebook configuration.

Random seeds are specified where applicable to
support computational reproducibility.

## Research Limitations

- The dataset represents a single online retailer.
- Customer identifiers are unavailable for some transactions.
- Gross sales do not represent net revenue or profitability.
- Observational relationships do not establish causality.
- Customer segments require external validation.
- The observation period limits long-term seasonal inference.
- Merchandise classifications remain provisional.

## Author

**Nompumelelo Mokoena**

BSc Honours in Mathematical Statistics

Research interests:

- Mathematical Statistics
- Statistical Modelling
- Data Analytics
- Machine Learning
- Data Visualisation
- Business Intelligence

## Acknowledgements

The original dataset was provided through the
UCI Machine Learning Repository.

This project was developed for educational,
statistical research and professional portfolio purposes.
