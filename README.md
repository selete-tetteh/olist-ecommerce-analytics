# Olist E-Commerce Analytics

End-to-end data analytics pipeline built on the [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

## Overview

| Project | Focus | Key Techniques |
|---|---|---|
| 01 — Customer Analytics | RFM segmentation, CLV modelling | K-Means, BG/NBD, Great Expectations |
| 02 — Demand Forecasting | Category-level revenue forecasting | Prophet, LightGBM, SHAP |
| 03 — Churn & Seller Performance | Survival analysis + seller ranking | Kaplan-Meier, Cox regression |

## Architecture

9 CSV files (raw) 
↓ 
MySQL: olist_ecommerce 
↓ 
SQL (aggregation, joins, feature prep) 
↓ 
Python / pandas (analysis and modelling) 
↓ 
Notebooks + Excel reports

## Setup

See `environment.yml` for dependencies and `scripts/setup.sh` for environment setup.

## Status

In progress — Project 01 active
