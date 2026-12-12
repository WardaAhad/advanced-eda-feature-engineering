# Advanced EDA & Feature Engineering

Exploratory data analysis, outlier removal, and feature engineering workflow on a retail analytics dataset (`Dataset for Data Analytics.csv`), exporting a cleaned CSV (`Cleaned_Dataset.csv`) for downstream modeling.

## Workflow Summary

- Missing-value inspection and duplicate handling
- IQR-based outlier filtering
- Derived features (such as total amount, item counts, and average item price)
- Distribution, relationship, and correlation plots saved in `images/`

### Visualizations

![Correlation Heatmap](images/heatmap.png)

![Box Plot](images/boxplot.png)

## Project Structure

```text
advanced-eda-feature-engineering/
├── Advanced EDA & Feature Engineering.ipynb
├── Dataset for Data Analytics.csv
├── Cleaned_Dataset.csv
├── images/
│   ├── barplot.png
│   ├── boxplot.png
│   ├── heatmap.png
│   ├── histplot.png
│   └── scatterplot.png
└── README.md
```

## Running Locally

```bash
git clone https://github.com/WardaAhad/advanced-eda-feature-engineering.git
cd advanced-eda-feature-engineering
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook "Advanced EDA & Feature Engineering.ipynb"
```
