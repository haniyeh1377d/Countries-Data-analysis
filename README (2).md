# World Countries Analysis

A Python exploratory data analysis project using the Kaggle **World Cities, Countries & Languages Dataset** by Adil Shamim.

## Dataset

| File | Rows | Columns |
|---|---:|---:|
| country.csv | 239 | 15 |
| city.csv | 4,079 | 5 |
| countrylanguage.csv | 984 | 4 |

The tables are linked using `Code` and `CountryCode`.

## Analysis tasks

1. Number of country records per continent (pie chart).
2. Individual country populations by continent and continent population totals.
3. Number of distinct recorded languages per country (horizontal bar charts).
4. Number of alphabetic characters in each country name.
5. Country names sorted by letter count in descending order.
6. List of recorded city names for each country.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook countries_analysis.ipynb
```

Run all cells from top to bottom. Keep the three CSV files in the `data/` directory.

## Limitations

Population data are historical. Country records include territories. The city and language tables are not exhaustive; missing records are represented by empty lists or zero recorded languages. Language counts include official and non-official entries. Dataset redistribution permissions have not been verified; check the original Kaggle license before publishing the CSV files.
