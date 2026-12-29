# Data Analysis with Pandas — Hands-on Notebook

**A practice notebook of pandas fundamentals, written during the DEPI (Digital Egypt Pioneers Initiative) Microsoft Machine Learning Engineer track.**

[Project page](https://meligy45002.github.io/Simple-Data-analysis-with-Pandas/) · [Notebook](Sess%208%20DEPI%20%28Pandas%29%202%28data%20analysis%20with%20pandas.ipynb)

## What it covers

The notebook works through pandas with small, self-contained example DataFrames (names, ages, cities; simple numeric tables) so every method can be seen immediately with its output:

- **Creating DataFrames** from Python dictionaries and lists.
- **Inspecting data** — `head()`, `tail()`, `sample()`, `columns`, `dtypes`, `info()`, `shape`, `len()`, `describe()` (numeric and object columns).
- **Selecting & filtering** — column selection, boolean masks, `loc` / `iloc`.
- **Modifying data** — updating column values, adding and dropping columns.
- **Sorting, grouping & reshaping** — `sort_values`, `groupby`, `pivot`.
- **Cleaning** — missing values (`isnull`, `dropna`, `fillna`), duplicates (`duplicated`, `drop_duplicates`), type conversion with `astype` and value replacement.
- **Transforming text & columns** — string methods, `apply` with `lambda`.
- **Combining & summarising** — `concat`, aggregation and a first look at plotting.

There are no external data files: everything is created in memory inside the notebook, so it runs top to bottom with only pandas, NumPy and Matplotlib installed.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook "Sess 8 DEPI (Pandas) 2(data analysis with pandas.ipynb"
```

## Notes

- The notebook mixes English code with Arabic comments written while learning; outputs are saved in the notebook so it can be read on GitHub without running it.
- It is a learning reference, not an analysis of a real dataset.

## Tech stack

`Python` · `pandas` · `NumPy` · `Matplotlib` · Jupyter

## License

[MIT](LICENSE)
