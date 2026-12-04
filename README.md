# MVP Strategies: Managed Volatility Portfolio

Group N · 2270 Financial Modeling · Nova School of Business and Economics

Live app: https://financialmodellinggroupn.streamlit.app

Notebook: [open in Google Colab](https://colab.research.google.com/github/Ben10Nova/FinancialModellingGroupN/blob/main/vol-control_pair_v1.ipynb)

## Group members

| Name | Student number |
|---|---|
| Ben Schittkowski | 70689 |
| Lucas Strobel | 78177 |
| Noah van Raay | 81173 |
| Henrik Trillhaas | 78392 |
| Chris Waskow | 78144 |
| Katharina Godon | 84725 |

## Backtest notebook

`vol-control_pair_v1.ipynb` reproduces the backtest and simulation figures for the strategy. Open it in Google Colab and choose *Runtime → Run all*; data is pulled from the Yahoo Finance API.

## Run the Streamlit app locally

From the repository root, install the dependencies and start the app.

```sh
python3 -m pip install -r requirements.txt
python3 -m streamlit run app.py
```

`strategy.py` holds the strategy logic (same as the notebook). `python3 test_strategy.py` checks that the
app reproduces the notebook's numbers and has no look-ahead.

## Deploy on Streamlit Community Cloud

In Streamlit Community Cloud, select `Ben10Nova/FinancialModellingGroupN`,
choose the `main` branch, and set the main file path to `app.py`.
Streamlit installs the dependencies from `requirements.txt`.
