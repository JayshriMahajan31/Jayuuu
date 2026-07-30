# Sales Data Analysis using Python & Pandas

## Project Overview
This project demonstrates basic data analysis on a sales dataset using **Python**, **Pandas**, and **Matplotlib**. The dataset is loaded from a CSV file, analyzed to extract useful business insights, and visualized using charts.

## Objective
- Load sales data from a CSV file.
- Explore and clean the dataset.
- Perform data aggregation using Pandas.
- Visualize sales trends using charts.
- Generate basic business insights.

## Tools & Technologies
- Python 3
- Pandas
- Matplotlib
- Jupyter Notebook / Google Colab

## Project Structure

```
Sales-Data-Analysis/
│
├── sales_data.csv          # Dataset
├── Sales_Analysis.ipynb    # Jupyter Notebook
├── README.md               # Project Documentation
└── charts/                 # Generated charts (optional)
```

## Dataset Columns

| Column | Description |
|---------|-------------|
| OrderID | Unique order ID |
| Date | Order date |
| Product | Product name |
| Category | Product category |
| Region | Sales region |
| Quantity | Quantity sold |
| Price | Price per unit |
| Sales | Total sales amount |

## Features Implemented

- Load CSV using Pandas
- Display dataset information
- Check missing values
- Generate summary statistics
- Calculate total sales
- Group sales by Product
- Group sales by Region
- Find the highest-selling product
- Create Bar Chart
- Create Pie Chart
- Export summary to CSV (optional)

## Libraries Used

```python
import pandas as pd
import matplotlib.pyplot as plt
```

## How to Run

1. Install Python (3.x).
2. Install required libraries:

```bash
pip install pandas matplotlib
```

3. Place `sales_data.csv` in the project folder.
4. Open `Sales_Analysis.ipynb` in Jupyter Notebook or Google Colab.
5. Run all cells.

## Sample Analysis

- Total Sales
- Sales by Product
- Sales by Region
- Top Selling Product
- Product-wise Sales Comparison
- Regional Sales Distribution

## Output

The project generates:

- Dataset summary
- Total sales report
- Product-wise sales analysis
- Region-wise sales analysis
- Bar Chart
- Pie Chart

## Sample Charts

- 📊 Sales by Product (Bar Chart)
- 🥧 Sales Distribution by Region (Pie Chart)

## Learning Outcomes

After completing this project, you will understand how to:

- Read CSV files using Pandas
- Explore datasets
- Use `groupby()` and `sum()`
- Perform basic data analysis
- Create visualizations with Matplotlib
- Extract meaningful business insights

## Future Improvements

- Monthly sales trend analysis
- Dashboard using Streamlit
- Interactive charts using Plotly
- Sales forecasting using Machine Learning

## Author

**Name: Jayshri Mahajan

**Course:** Data Analysis using Python

**Tools:** Python, Pandas, Matplotlib, Jupyter Notebook

## License

This project is created for educational purposes.
