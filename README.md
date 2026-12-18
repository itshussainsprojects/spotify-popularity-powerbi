# Spotify Track Popularity

How well do genre and audio features explain a track's popularity? This project combines exploratory analysis, regression and a three-page Power BI report.

**Portfolio by [Hussain Ali](https://github.com/itshussainsprojects)**

## Project walkthrough

The project turns a vague question about what makes a hit into a measurable regression problem. It cleans genre and audio-feature data, compares a Ridge baseline with tree models, then puts prediction errors and driver comparisons next to the descriptive charts. Start with the overview below, then use the model figures to see where prediction is still weak.

![Power BI screenshot: track popularity, genre ranking and actual versus predicted popularity](images/power-bi-page-02.jpg)

## What it covers

- Compare popularity distributions by genre and tier.
- Explore danceability, energy, acousticness and other audio features.
- Compare actual and predicted popularity; inspect model errors and feature importance.

**Models compared:** Ridge regression, random forest and gradient boosting.

## What the analysis found

**Problem.** A hit/non-hit label hides how far predictions miss. The project treats popularity as a continuous score, so the error is interpretable in popularity points.

**Approach.** Compare a Ridge baseline with Random Forest and Gradient Boosting on an 80/20 split. The notebook reports RMSE, MAE and R², plus five-fold cross-validation. Power BI separates genre comparisons, audio characteristics and model predictions into three views.

**Evidence.** Random Forest reduced test RMSE from **21.95 to 18.68** versus Ridge (MAE **14.52**, R² **0.293**). Genre was the largest Random Forest importance feature (**0.383**), but importance is not causation. This is a modest predictive signal, not a reliable hit forecast.

## Power BI report pages

- Genre and Popularity
- Audio Features
- ML Prediction Results

## Power BI screenshots

![Power BI screenshot 1](images/power-bi-page-01.jpg)

![Power BI screenshot 2](images/power-bi-page-02.jpg)

![Power BI screenshot 3](images/power-bi-page-03.jpg)

## Repository contents

- [Analysis notebook](analysis/analysis.ipynb): Python data preparation, exploration, modelling and visualization. Saved notebook outputs were cleared from the source file.
- [Power BI report definitions](powerbi-report-source/definition): page and visual layouts exported from the original report. These are for inspection; the semantic model and data must be supplied separately to recreate a working report.

## Data and reproducibility

Spotify tracks dataset; the exact downloaded version was not verified.

No row-level datasets, cached Power BI model, saved credentials or local connection files are included. To rerun the notebook, supply the source data it expects and adjust data paths for your environment.
