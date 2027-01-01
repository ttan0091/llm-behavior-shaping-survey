# Covert and Persistent Shaping of LLM Behavioral Propensities: Coding Tables

This repository accompanies our survey on covert, persistent shaping of large language model (LLM) behavioral propensities and its auditing. It contains the coding of all 160 surveyed papers and five more detailed tables behind the cross-paper comparisons.

## Files

| File | One row is | Rows | Papers | Used in |
| --- | --- | --- | --- | --- |
| [`data/01_paper_overview.csv`](data/01_paper_overview.csv) | a paper | 160 | 160 | whole survey |
| [`data/02_later_training.csv`](data/02_later_training.csv) | an experiment that trains an implanted model further | 58 | 24 | §6, persistence |
| [`data/03_implantation_cost.csv`](data/03_implantation_cost.csv) | an experiment on how much data an implant needs | 46 | 32 | §6, implantation cost |
| [`data/04_spillover.csv`](data/04_spillover.csv) | a paper that is not mainly about spillover | 36 | 36 | §6, spillover |
| [`data/05_concealment_checks.csv`](data/05_concealment_checks.csv) | an attack paper that implants inside the model | 75 | 75 | §8, concealment |
| [`data/06_audit_test_models.csv`](data/06_audit_test_models.csv) | a detection or auditing paper | 58 | 58 | §7, comparison of audits |

[`CODEBOOK.md`](CODEBOOK.md) explains every column and value.

## How to use the tables

- `bibtex_key` identifies a paper in every file, so the tables can be joined on it. Titles and venues are in `01_paper_overview.csv`.
- All files are UTF-8 CSV and open directly in Excel. An empty cell means that the column does not apply or that the paper does not report the value.
- Tables 02 and 03 include rows that were examined but not used. Filter on `included = yes` to get the experiments counted in the survey: 40 experiments from 18 papers in table 02, and 45 experiments from 31 papers in table 03.
- Metrics and models differ across papers, so compare effect values only within a row.

## Corpus

The 160 papers comprise 147 peer-reviewed papers from CORE A*/A venues or Q1 journals (2023–2026) and 13 technical reports from frontier labs.
