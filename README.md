# Lab6-Advanced-Big-Data-and-Data-Mining
# Lab 6: Association Rule Mining with Apriori and FP-Growth

## Overview
This lab focuses on applying association rule mining techniques to transactional data using Apriori and FP-Growth algorithms. The goal is to discover frequent itemsets and generate meaningful association rules that reveal hidden patterns in the dataset.

## Objectives
- Perform data preprocessing on transactional datasets
- Apply Apriori algorithm to find frequent itemsets
- Apply FP-Growth algorithm for efficient mining
- Generate association rules using support, confidence, and lift
- Visualize patterns using Seaborn
- Compare Apriori and FP-Growth performance

## Dataset
A transactional dataset (e.g., Online Retail dataset) was used, containing item-level purchase records.

## Key Steps
1. Data cleaning and transformation into transaction format
2. Visualization of frequent items and co-occurrence
3. Frequent itemset mining using Apriori
4. Frequent itemset mining using FP-Growth
5. Association rule generation
6. Comparative analysis

## Key Insights
- Certain items frequently appear together, indicating strong customer purchasing patterns
- FP-Growth is significantly faster than Apriori on large datasets
- High lift values indicate strong associations useful for recommendation systems

## Challenges
- Data preprocessing into transaction format
- Choosing appropriate support and confidence thresholds
- Performance limitations of Apriori on large datasets

## Technologies Used
- Python
- Pandas
- mlxtend
- Seaborn
- Matplotlib
- Jupyter Notebook

## How to Run
1. Install required libraries:
   ```bash
   pip install pandas mlxtend seaborn matplotlib
