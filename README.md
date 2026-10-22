# Anglicisms Among University Students: Survey Analysis

A survey-based study of how often university students use Anglicisms (English loanwords in German), in which settings (everyday conversation, academic, social) and why.
Course project for *Research Methods in Linguistics*, TU Dortmund.

**Project page:** https://parsa-kamali.de/projects/anglicism-survey-analysis.php

## What the analysis does
- Cleans and describes 30 survey responses (gender, age, native language, study program and its language, usage frequency, contexts, motives).
- Visualises usage frequency and the most common Anglicisms.
- Tests group differences with t-tests.
- Models usage with logistic regression and an interpretable decision tree, evaluated with a confusion matrix.

## Repository contents
| File | Description |
|---|---|
| `research_method.ipynb` | Full analysis: preprocessing, descriptive statistics, plots, tests and models |

## Tech stack
Python, Jupyter, pandas, matplotlib/seaborn, SciPy, scikit-learn

## How to run
```bash
pip install pandas matplotlib seaborn scipy scikit-learn jupyter
jupyter notebook research_method.ipynb
```
The raw survey data is not included in this repository.

## Limitations
Small sample (n = 30) and self-reported usage, so results are descriptive and not generalisable.
