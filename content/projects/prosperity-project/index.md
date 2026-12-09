---

title: IMC Prosperity 4 Trading Algorithm
summary: Trading algorithm with data visualization tools + backtester used during competition
tech_stack:
 - Python
 - Jupyter Notebooks
status: 'Complete'

links:
  - type: github
    url: https://github.com/aliu3203/prosperity4
    label: Code
---

IMC Prosperity is an algorithmic trading competition: each round you submit a Python trading algorithm, and it is scored on the profit it makes in a simulated market.

The repo contains all of our work throughout the competition. Most of the algorithms were market making, with EMA/z-score mean reversion on products that looked mean-reverting. The Jupyter notebooks are where we looked for patterns, including fitting implied-volatility smiles for the options round.

We backtested strategies with jmerle's backtester from the previous competition.

There is also a plotting tool that helped us spot patterns from early rounds. For example, we noted that on one-sided buy/sell orders, we could completely low-ball a seller/scam a buyer from our visualizer.
