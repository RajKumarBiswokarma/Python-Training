# Python for Data Analysis: Training Notebooks

My practice notebooks from Python training in early 2023: pandas, data visualization, basic statistics and linear regression. They are kept as a record of learning, not as finished projects.

## Notebooks

| Notebook | What it covers |
|---|---|
| `Pandas.ipynb` | Creating, loading, selecting and cleaning DataFrames |
| `pandas assignment.ipynb` | Exercises on the Fortune 1000 dataset |
| `visualization.ipynb` | Matplotlib, Seaborn and Plotly charts, using bike rental and other datasets |
| `IPL data.ipynb` | IPL cricket matches 2008–2022: team statistics and a chi-square test |
| `EDA on Ipl clean data.ipynb` | Charts from the cleaned IPL team data |
| `LinearRegression.ipynb` | Linear regression on an advertising dataset |
| `LinearRegProj.ipynb` | Mini project: simple and multiple regression on the Auto MPG dataset |

## Run it

```
git clone https://github.com/RajKumarBiswokarma/Python-Training.git
cd Python-Training
pip install jupyter numpy pandas matplotlib seaborn plotly scikit-learn scipy statsmodels openpyxl
jupyter notebook
```

Start Jupyter from the repository folder, because the notebooks load their data from there and from `csv/`.
