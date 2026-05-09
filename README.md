# NP-hard Problems in Finance: Small Exact-Search Demonstrations

This repository is a notebook-first collection of **small, reproducible demonstrations** showing how quickly exact solution methods become expensive on finance-motivated combinatorial problems.

The goal is not large-scale deployment. The goal is to make the growth in computational difficulty visible on toy instances where the exact search space can still be enumerated and inspected directly.

## What this repo is

- A set of educational and research-oriented notebooks
- Small exact-search experiments with explicit search-space counts
- A place to see factorial and exponential growth appear in finance-flavored problems

## What this repo is not

- A production finance optimization library
- A realistic market simulator
- A scalable implementation for large portfolios or financial networks

## Notebook guide

### [payment.ipynb](payment.ipynb)
Exact payment sequencing under a liquidity objective. The solver checks every payment order, so the search space grows as **n!**.

### [option_pricing.ipynb](option_pricing.ipynb)
Discrete option portfolio selection under a premium budget and position limit. The solver checks every subset of candidate contracts, so the search space grows as **2^n**.

### [Financial_network/CDS.ipynb](Financial_network/CDS.ipynb)
A stylized default-state search with debt and CDS-like contingent claims. The notebook enumerates all candidate default states, so the search space grows as **2^n**.

### [Financial_network/clustering.ipynb](Financial_network/clustering.ipynb)
Exact fixed-k clustering of correlated assets. The notebook enumerates all partitions into exactly k groups, so the search space grows with the **Stirling number S(n, k)**.

### [Financial_network/transaction_subgraph_search.ipynb](Financial_network/transaction_subgraph_search.ipynb)
Stylized suspicious transaction subgraph search using exact k-biplex enumeration on an account-merchant graph. The candidate count is **(2^|A| - 1)(2^|M| - 1)**.

### [po_sim_code/algo_table.ipynb](po_sim_code/algo_table.ipynb)
A small portfolio benchmark comparing a continuous Markowitz baseline against exact cardinality-constrained search over asset subsets.

## Reproducibility

The notebooks use fixed seeds and intentionally small instance sizes. Each retained notebook includes:

- an explicit exact-search count
- a small sanity check
- a summary table
- a main runtime plot

## Environment

The notebooks use standard scientific Python tools:

- `numpy`
- `pandas`
- `matplotlib`
- `cvxpy`

Some environments may also need a working quadratic-program solver backend for `cvxpy`.
