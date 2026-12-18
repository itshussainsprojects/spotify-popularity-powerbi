# Spotify Track Popularity

How well do genre and audio features explain a track's popularity? This project combines exploratory analysis, regression and a three-page Power BI report.

**Portfolio by [Hussain Ali](https://github.com/itshussainsprojects)**

## What it covers

- Compare popularity distributions by genre and tier.
- Explore danceability, energy, acousticness and other audio features.
- Compare actual and predicted popularity; inspect model errors and feature importance.

**Models compared:** Ridge regression, random forest and gradient boosting.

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
