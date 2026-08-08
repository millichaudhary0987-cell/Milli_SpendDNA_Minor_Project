# Milli_SpendDNA_Minor_Project
A Python-based analytics tool that decodes 6 months of messy bank and UPI transactions to generate a "Spotify Wrapped" style financial report using only Pandas and NumPy.

# SpendDNA - Personal Spending Behaviour Analysis

## Project Overview

SpendDNA is a transaction analysis project that analyses financial
transactions to identify spending patterns, category-wise behaviour,
time-based spending trends, unusual transactions, and spending
archetypes.

The project processes transaction data and converts raw banking
transactions into meaningful behavioural insights.

## Objectives

- Clean and prepare transaction data
- Categorize transactions by spending type
- Analyse debit and credit behaviour
- Analyse monthly and category-wise spending
- Identify time-of-day spending patterns
- Detect unusually high-value transactions
- Identify spending archetypes

## Features

### Feature 1 - Transaction Parser
Parses and cleans the raw transaction dataset.

### Feature 2 - Data Preparation
Prepares the transaction data for analysis.

### Feature 3 - Category Tagger
Assigns transactions to spending categories and identifies vendors.

### Feature 4 - Spending Overview
Provides debit, credit, average transaction, highest transaction,
and net cash-flow statistics.

### Feature 5 - Category × Month Spending Matrix
Shows how spending across categories changes month by month.

### Feature 6 - Time-of-Day Analysis
Analyses transaction activity and spending across different
time periods.

### Feature 7 - Anomaly Detection
Identifies unusually high-value debit transactions using a statistical
threshold.

### Feature 8 - Spending Archetypes
Classifies spending behaviour into predefined archetypes based on
the project's rules.

## Key Findings

The analysis identified the following major spending behaviours:

- E-commerce was the largest spending category.
- Investment spending represented a significant portion of total debits.
- Several high-value transactions were identified as anomalies.
- The strongest detected archetypes were:
  - The Shopaholic
  - The YOLO Spender

## Technologies Used

- Python
- Pandas
- NumPy
- Google Colab
- Jupyter Notebook

## Dataset

The project uses the DADS MP2 transaction dataset provided for the
minor project.

## How to Run

1. Open the Google Colab notebook.
2. Upload the project dataset ZIP file.
3. Run the notebook cells sequentially.
4. Review the feature-wise outputs.
5. Check the final SpendDNA report.

## Project Output

The final analysis provides:

- Transaction summary
- Financial summary
- Category-wise spending
- Monthly spending trends
- Time-of-day patterns
- Anomalous transactions
- Spending archetypes

## Screenshots

### Transaction Parser

![Transaction Parser](screenshot/feature1.png)

### Category Tagger

![Category Tagger](screenshot/feature3.png_feature3.png(1))

### Spending Overview

![Spending Overview](screenshot/feature4.png)

### Category × Month Analysis

![Category Month Matrix](screenshot/feature5.png)

### Time-of-Day Analysis

![Time of Day](screenshot/feature6.png)

### Anomaly Detection

![Anomaly Detection](screenshot/feature7.png)

### Spending Archetypes

![Spending Archetypes](screenshot/feature8.png)

## Conclusion

SpendDNA converts raw transaction data into a structured view of
financial behaviour. The project demonstrates how transaction
classification, spending analysis, time-based analysis, anomaly
detection, and behavioural rules can be combined to generate
meaningful spending insights.
