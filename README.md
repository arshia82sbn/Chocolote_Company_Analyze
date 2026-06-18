<<<<<<< HEAD
# Chocolate Data Analysis Project

A three-step data analysis pipeline using Python (NumPy, Pandas) to analyze chocolate ratings, estimate pricing, and identify top-performing companies.

## Dataset

The raw dataset (`data/chocolate.csv`) contains **1,795 chocolate entries** with features including:
- **Company** -- Manufacturer name
- **Specific Bean Origin or Bar Name** -- Chocolate variety
- **REF** -- Review reference number
- **Review Date** -- Year of review
- **Cocoa Percent** -- Cocoa content percentage
- **Company Location** -- Manufacturer country
- **Rating** -- Expert rating (1.0 -- 5.0 scale)
- **Bean Type** -- Cocoa bean variety
- **Broad Bean Origin** -- Country of bean origin

## Pipeline

### Step 1: Data Preprocessing
`step1_data_preprocessing/project1_step1.ipynb`

- Cleans column names (removes embedded `\n` characters)
- Converts object dtypes to string
- Strips `%` from Cocoa Percent and converts to float
- Output: `chocolate_preprocessed.csv`

### Step 2: Price Estimation
`step2_price_estimation/project1_step2.ipynb`

- Rescales Rating to a 0--100 scale (multiply by 20)
- Calculates price per 100g: **Price = Cocoa% × Rating × 25**
- Filters dark chocolates (Cocoa% > 70)
- Applies **10% premium** for Trinitario bean type
- Outputs: `chocolate_price.csv`, `dark_chocolates.csv`

### Step 3: Best Companies Identification
`step3_best_companies/project1_step3.ipynb`

- Filters non-bitter chocolates (Cocoa% ≤ 70)
- Groups by company and year, computes mean ratings (2012+)
- Identifies **top 10 companies** by rating
- Selects their chocolates as `chocolates_to_sell`
- Computes total revenue (`priceSum`)
- Outputs: `companies.csv`, `mean_ratings.csv`, `best_ratings.csv`, `normal_chocolates.csv`, `chocolates_to_sell.csv`

## Requirements

- Python 3.x
- NumPy
- Pandas
- Jupyter Notebook

## Usage

Run the notebooks in order from Step 1 to Step 3, or load individual steps if the intermediate CSV files are already generated.
=======
# Chocolote_Company_Analyze
>>>>>>> f7033f59780bad6b90b03e5df85910d27df5208f
