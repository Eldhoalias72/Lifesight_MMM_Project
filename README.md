# Marketing Mix Model: Analysis & Recommendations for Lifesight

**Submitted by: Eldho P Alias**

## Project Overview

This project analyzes weekly marketing and sales data to build a predictive model for revenue. The goal is to understand the primary drivers of revenue, quantify the impact of marketing spend, and provide actionable recommendations for budget optimization.

The analysis employs a dual-model approach:
1.  A **Random Forest Regressor** for high-accuracy forecasting.
2.  A **Generalized Linear Model (GLM)** for statistical interpretability of channel effectiveness.

## Environment Setup

To reproduce the analysis, please follow these steps:

1.  Clone this repository.
2.  It is recommended to create a virtual environment to avoid conflicts.
3.  Install the required Python packages using the following command:
    ```bash
    pip install -r requirements.txt
    ```

## Key Findings

- The final Random Forest model achieves a robust out-of-sample **R² of 0.87**, demonstrating strong predictive power.
- **Instagram spend** and recent **revenue trends** are the most significant drivers of future revenue.
- The analysis of the Google spend response curve reveals clear **diminishing returns**, with a data-driven break-even point identified for budget allocation.
