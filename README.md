# Hotel Booking Analysis

This project performs an Exploratory Data Analysis (EDA) on a hotel bookings dataset to uncover insights into booking behaviors, cancellations, and pricing trends.

## 📌 Project Overview
The goal of this analysis is to understand the factors influencing hotel bookings and cancellations. By cleaning and visualizing the data, we aim to provide actionable insights for hotel management to optimize revenue and customer satisfaction.

## 📂 Dataset
The analysis uses the `hotel_bookings.csv` dataset, which contains booking information for a City Hotel and a Resort Hotel.
-   **Rows:** ~119,390 (before cleaning) to ~87,396 (after cleaning)
-   **Columns:** 32 (including `is_canceled`, `lead_time`, `adr`, `country`, etc.)

## 🛠️ Key Workflow

### 1. Data Loading & Inspection
-   Loaded dataset using Pandas.
-   Inspected data types, missing values, and statistical summaries.

### 2. Data Cleaning
-   **Missing Values:** Handled missing data in `children`, `country`, `agent`, and `company` columns.
-   **Duplicates:** Removed ~30,000 duplicate rows to ensure data integrity.

### 3. Feature Engineering
-   Created new features for deeper analysis:
    -   `total_nights`: Sum of weekend and week nights.
    -   `total_guests`: Sum of adults, children, and babies.

### 4. Exploratory Data Analysis (EDA)
-   **Cancellation Analysis:** Calculated overall cancellation rates (~27.5% after cleaning).
-   **Geographic Analysis:** Visualized top guest origins.
    -   *Insight:* The majority of guests originate from Europe, with **Portugal (PRT)** being the leading country (~28%).
-   **Pricing Analysis (ADR):** Analyzed Average Daily Rate (ADR) distribution.
    -   *Insight:* Resort Hotels generally exhibit different pricing dynamics compared to City Hotels, often having higher ADR variability.

## 🚀 Getting Started

### Prerequisites
-   Python 3.x
-   Jupyter Notebook or Google Colab

### Dependencies
Install the required libraries:
```bash
pip install pandas numpy matplotlib seaborn
```

### Usage
1.  Clone this repository.
2.  Ensure `hotel_bookings.csv` is in the project directory.
3.  Open `Hotel_Bookinng_Analysis.ipynb` in Jupyter Notebook or Google Colab.
4.  Run all cells to reproduce the analysis and visualizations.

## 📊 Visualizations
The notebook includes various charts:
-   Bar charts for top guest countries.
-   Box plots and bar charts for ADR distribution across hotel and room types.

---
*Created as part of the Data Analytics Assignment.*
