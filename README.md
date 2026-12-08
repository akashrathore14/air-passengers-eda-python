# Air Passengers Time-Series Exploratory Data Analysis (1949–1960)

An exploratory data analysis (EDA) of the classic Air Passengers dataset, examining long-term passenger growth, annual compounding rates, seasonal fluctuations, and monthly demand trends from January 1949 to December 1960.

## Overview

This project analyzes 144 monthly observations of international airline passenger totals (in thousands) to uncover historical growth patterns and recurring seasonal behavior.

## Key Findings

Sustained Long-Term Growth: Annual passenger volume rose from 1,520 in 1949 to 5,714 in 1960, representing +275.92% cumulative growth over the period.

Compound Annual Growth Rate (CAGR): Passenger demand grew at an 11-year CAGR of 12.79%.

Total Volume: Across the entire 12-year span, total cumulative passenger count reached 40,363.

## Summary Statistics:

Mean: 280.30 passengers/month

Median: 265.50 passengers/month

Standard Deviation: 119.97

Range: 104 (November 1949) to 622 (July 1960)

Multiplicative Seasonality: Traffic consistently peaks during mid-year summer months (Q3) and dips in late autumn/winter, with seasonal swings widening as overall volume grows.

## Project Structure

├── AirPassengers.csv                  # Input dataset (Month, #Passengers)
├── air_passengers_eda.ipynb           # Main Jupyter Notebook with EDA and visualizations
└── README.md                          # Project documentation


## Visualizations Included

Yearly Passenger Count (1949–1960): Annual aggregated totals showing steady, near-linear upward expansion.

Quarterly Mean Passenger Count: Quarterly resampled averages highlighting recurring intra-year peaks and troughs.

Monthly Passenger Count: Full 144-month granular time series illustrating both upward trend and expanding seasonal amplitude.

Tech Stack & Dependencies

Python 3.x

pandas – Data loading, datetime parsing, grouping, and resampling

matplotlib – Time-series line visualizations

Getting Started

Clone the repository or download the project files:

git clone <your-repository-url>
cd <repository-folder>


Install required libraries:

pip install pandas matplotlib jupyter


Run the notebook:
Ensure AirPassengers.csv is in the same directory (or update the file path in the notebook), then launch Jupyter:

jupyter notebook
