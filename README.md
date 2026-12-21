# Flight Status by Arrival Airport

Does an airport's traffic actually run late more often, or does it just feel that way? This notebook takes 98,619 flight records and tests the question properly instead of eyeballing a bar chart.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-EDA-150458?logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-chi--square%20test-8CAAE6)
![Seaborn](https://img.shields.io/badge/Seaborn-visualisation-4C72B0)

## The question

Flight status has three outcomes: **On Time**, **Delayed**, **Cancelled**. If some arrival airports are worse than others, the mix of outcomes should differ by airport. If the difference is just noise, it should not.

## Dataset

`Airline Dataset.csv`, 98,619 rows and 15 columns, no missing values:

| Group | Columns |
|---|---|
| Passenger | Passenger ID, First Name, Last Name, Gender, Age, Nationality |
| Airport | Airport Name, Airport Country Code, Country Name, Airport Continent, Continents |
| Flight | Departure Date, Arrival Airport, Pilot Name, Flight Status |

`Departure Date` arrives as text and is converted with `pd.to_datetime(..., dayfirst=True)`, so time-based cuts become possible after the first cell.

## What the notebook does

1. **Load and inspect.** Shape, `info()`, `describe()` for numeric and object columns, null counts, duplicate count. The data comes in clean, which is worth knowing before spending time on cleaning.
2. **Fix the date type.** String to `datetime64` so the column is usable.
3. **Distribution of outcomes.** Pie chart of flight status: base rates first, because a comparison between airports only means something relative to the overall mix.
4. **Top 10 arrival airports.** Bar chart of flight volume by arrival airport, then the same airports filtered for the cross-tab.
5. **Cross-tab.** `pd.crosstab(Arrival Airport, Flight Status)` on the top 10 airports, shown as a stacked bar and as an annotated heatmap.
6. **Chi-square test of independence.** `scipy.stats.chi2_contingency` on that cross-tab.

## Result

```
Chi-Square: 19.568354282577012
P-value:    0.3576374813077058
Degrees of freedom: 18
```

With 18 degrees of freedom, a chi-square of 19.57 and **p = 0.358** is not significant at any usual level. In this dataset, arrival airport and flight status are consistent with being independent: the visible differences in the heatmap are what random variation looks like at these sample sizes. The honest conclusion is the negative one, and it is the reason the test is there. A bar chart alone would have invited a story the numbers do not support.

## Run it

```bash
git clone https://github.com/mostafa-3bdelaal/Flight-Status-Analysis-by-Airport.git
cd Flight-Status-Analysis-by-Airport
pip install pandas numpy matplotlib seaborn scipy jupyter
jupyter notebook tm351.ipynb
```

Point `pd.read_csv` at wherever you keep `Airline Dataset.csv`; the notebook reads it from a local path.

## Limitations

- The dataset has a status label, not a delay duration, so "delayed by 4 hours" and "delayed by 10 minutes" count the same.
- Arrival airport codes include a numeric `0` category, which looks like a data quality issue in the source; the test carries it as its own group.
- Chi-square tests independence, not cause. Weather, season and carrier are all plausible confounders and none of them are controlled here.

## Author

Mostafa Ahmed, AI engineer.
