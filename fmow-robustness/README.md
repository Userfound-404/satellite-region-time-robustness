# FMoW Satellite Robustness Project

## Project
Satellite Model Robustness under Region and Time Shift
Course: Machine Learning – Summer 2026

## Research Question
How much does a land-use classifier degrade under geographic and temporal
distribution shift, and can simple adaptation/calibration methods improve robustness?

## Setup
conda activate fmow_wilds
jupyter lab notebooks/

## Data
FMoW dataset via WILDS. Download separately — see data/README.md.
Point data/wilds_root.txt to your local WILDS root folder.

## Notebooks
- 00_exploration  : Quick dataset sanity check
- 01_eda          : Full EDA with visualizations
- 02_baseline     : ResNet18 IID training
- 03_shift_eval   : Region and time shift evaluation
- 04_adaptation   : Fine-tuning experiments
- 05_calibration  : Temperature scaling + ECE
- 06_presentation : Final clean presentation notebook
