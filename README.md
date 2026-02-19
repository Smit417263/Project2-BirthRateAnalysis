# Birth Rate Analysis

An exploratory data analysis of US birth data using Python, Pandas, and Matplotlib.

## Concepts Learned

### Data Cleaning
- **Handling missing values** with `fillna()` to replace NaN entries (e.g., missing day values filled with 0)
- **Type casting** with `astype()` to convert columns to the correct data type

### Feature Engineering
- **Creating new columns from existing data** — derived a `decade` column using integer division (`year // 10 * 10`)
- **Building datetime columns** by combining separate year, month, and day columns into a single date using `pd.to_datetime()`
- **Extracting datetime components** like day of the week using `.dt.dayofweek`

### Pivot Tables
- **`pivot_table()`** to aggregate and reshape data — used to summarize total births by decade and gender, and average births by day of the week across decades

### Outlier Removal (Sigma Clipping)
- **Robust sigma clipping** using the interquartile range (IQR) instead of standard deviation to estimate spread:
  - `sig = 0.74 * (Q3 - Q1)` approximates the standard deviation for normally distributed data
  - Filtered out data points beyond 5 sigma from the median
- **`DataFrame.query()`** with `@` variable references for readable filtering

### Data Visualization
- **Line plots** with `DataFrame.plot()` to visualize trends over decades
- **Customizing plots** — setting axis labels, tick labels, and figure size
- **Seaborn styling** with `sns.set_style('whitegrid')` for cleaner plot aesthetics
- **Subplots** using `plt.subplots()` for more control over figure layout

### Pandas Indexing
- **Multi-level indexing** with `pivot_table()` using month and day as a hierarchical index
- **Reindexing** to map (month, day) pairs to actual datetime objects for proper time-series plotting

## Tech Stack
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
