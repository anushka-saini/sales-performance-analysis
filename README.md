# Sales Performance Analysis

## Overview
End-to-end sales analysis on 9,994 transaction records from a US retail company 
(2014–2017), identifying which product categories and regions drive the most — 
and least — profit.

## Key Findings
- **West region** generates the highest sales (~$725K), South the lowest (~$392K)
- **Furniture has only ~2.5% profit margin** despite significant sales volume
- **Technology leads profitability** at ~17% margin
- Monthly sales show consistent upward growth from 2014 to 2017

## Tools Used
| Tool | Purpose |
|------|---------|
| Python (pandas) | Data cleaning and analysis |
| Matplotlib / Seaborn | Data visualization |
| Power BI | Interactive dashboard |
| Excel | Data export and summary |

## Project Structure

```
sales_analysis/
├── SampleSuperstore.csv        # Raw dataset (9,994 rows)
├── sales_analysis.ipynb        # Full Python analysis
├── sales_charts.png            # Python visualizations
├── sales_summary.xlsx          # Exported summary tables
└── README.md                   # Project documentation
```

## Dashboard Preview
![Sales Charts](sales_charts.png)

## How to Run
1. Clone this repository
2. Install dependencies:
   `pip install pandas matplotlib seaborn openpyxl jupyter`
3. Open `sales_analysis.ipynb` in Jupyter or VS Code
4. Run all cells in order

## Dataset
Sample Superstore — publicly available on Kaggle.
Contains orders, sales, profit, region, and category data across 4 US regions.
