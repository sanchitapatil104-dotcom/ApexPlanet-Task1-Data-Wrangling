# ApexPlanet Data Analytics Internship - Task 1: Data Immersion & Wrangling

**Author:** Sanchita Patil

## Objective
Take a raw sales dataset, understand it, find its data quality problems, fix them, and produce a clean, analysis-ready dataset.

## Dataset
- **Source:** `ApexPlanet_DataAnalytics_Dataset.xlsx` (sheet `Sales_Dataset`)
- **Size:** 1,000 sales orders, 12 columns
- **Period:** January 2025 - January 2026
- **Columns:** Order_ID, Order_Date, Customer_ID, Customer_Name, Age, Gender, City, Product, Category, Quantity, Unit_Price, Total_Sales

## Repository contents
| File | Description |
|---|---|
| `ApexPlanet_DataAnalytics_Dataset.xlsx` | Original raw dataset (unchanged) |
| `data_dictionary.md` | Meaning, type and business relevance of every column |
| `Task1_Data_Cleaning.ipynb` | Google Colab notebook with the full analysis and cleaning steps |
| `Task1_Data_Cleaning.py` | Cleaning script exported from the notebook |
| `cleaned_dataset.csv` | Final analysis-ready dataset |

## Approach

### 1. Data access and familiarization
Loaded the data with Python (Pandas), reviewed structure and data types, and documented each column in a data dictionary.

### 2. Data quality assessment
| Issue found | Rows affected |
|---|---|
| Repeated Order_ID (`ORD100050` shared by different orders) | 8 |
| Missing Age | 20 |
| Missing City | 13 |
| Order_Date stored as text instead of a date | 1,000 |
| High-value outliers in Total_Sales (IQR rule) | 19 |
| Fully duplicate rows | 0 |
| Total_Sales different from Quantity x Unit_Price | 0 |

**Observations (not changed):**
- Customer_ID is not a reliable customer key: 947 unique IDs, and 52 IDs are linked to more than one customer name.
- Unit_Price does not vary by product type (for example, Rice and Laptop have similar price ranges), so price-based insights should be treated with caution.

### 3. Data cleaning and transformation
| Problem | Fix | Reason |
|---|---|---|
| Order_Date as text | Converted to datetime | Allows sorting and grouping by month, quarter, weekday |
| Repeated Order_IDs | Re-issued from the ID sequence; flagged in `Order_ID_Was_Duplicate` | They are different orders, so deleting them would lose real sales |
| Missing Age | Filled with the median (41); flagged in `Age_Imputed` | Median is not pulled by extreme values; flag lets analysts exclude these rows |
| Missing City | Filled with `Unknown` | Avoids guessing a location |
| Outliers | Kept and flagged in `Is_High_Value_Order` | They look like genuine large orders |

### 4. Feature engineering
13 columns were added to the original 12:

`Order_ID_Was_Duplicate`, `Age_Imputed`, `Is_High_Value_Order`, `Order_Year`, `Order_Month`, `Month_Name`, `Order_Quarter`, `Day_of_Week`, `Is_Weekend`, `Age_Group`, `Region`, `Order_Size`, `Sales_Band`

## Result
- **1,000 rows x 25 columns**
- **0 missing values**
- All Order_IDs unique
- Dates in proper date format

## How to run
1. Open the notebook in Google Colab (or Jupyter).
2. Upload `ApexPlanet_DataAnalytics_Dataset.xlsx`.
3. Run all cells from top to bottom.
4. The cleaned file is saved as `cleaned_dataset.csv`.

```bash
pip install pandas openpyxl
```

## Tools used
Python, Pandas, Google Colab

## Next step
The cleaned dataset is used for Task 2: Exploratory Data Analysis (EDA) and Business Intelligence.
