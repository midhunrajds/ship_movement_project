# Ship Motion Prediction at Berth

This project explores the prediction of moored ship motions using port metocean conditions, vessel characteristics, and berth location. The goal is to understand how sea state and operational context influence ship motion, and to test whether those relationships generalize to unseen vessels.

## Project Overview

The dataset contains separate training and test files for different ship motions. In this project, I focused on **heave** and **roll** as two representative motion responses. Each notebook includes data inspection, exploratory analysis, baseline regression models, test-set evaluation, and feature importance analysis.

## Main Findings

- Sea-state variables such as wave period and significant wave height were consistently important.
- Berth zone also appeared influential, suggesting location-specific effects.
- Both heave and roll showed strong train-test distribution shift under vessel-level holdout evaluation.
- Baseline regression models captured some signal, but generalization to unseen vessels remained challenging.

## Repository Structure

```text
ship_movement_project/
├── data/
│   └── raw/
├── html_reports/
├── notebooks/
├── outputs/
├── references/
├── src/
└── README.md
```

## Featured Reports

Open the full HTML report hub here:

- [Project Report Index](https://midhunrajds.github.io/ship_movement_project/)
- [Heave Motion Report](https://midhunrajds.github.io/ship_movement_project/01_heave_motion_prediction.html)
- [Roll Motion Report](https://midhunrajds.github.io/ship_movement_project/02_roll_motion_prediction.html)
- [Project Summary Report](https://midhunrajds.github.io/ship_movement_project/03_project_summary.html)

## Notebooks

- `01_heave_motion_prediction.ipynb`
- `02_roll_motion_prediction.ipynb`
- `03_project_summary.ipynb`

## Methods Used

- Exploratory data analysis
- Correlation analysis
- Linear Regression
- Random Forest Regression
- Model evaluation with MAE, RMSE, and R2
- Feature importance analysis

## How to Reproduce

1. Clone the repository.
2. Ensure the raw CSV files are in `data/raw/`.
3. Open the notebooks in the `notebooks/` folder.
4. Run the heave and roll notebooks.
5. Open the HTML reports in `html_reports/`.

## Conclusion

This project shows that ship motion prediction is strongly influenced by sea-state and berth-related variables, but generalization to unseen vessels is difficult. The results suggest that more advanced models or additional physical features would be needed for deployment-grade prediction.

## Dataset Source

This project uses the Ship Movements Dataset from the GitHub repository
[aalvarell/ship-movement-dataset](https://github.com/aalvarell/ship-movement-dataset).

The dataset contains the movements of 45 ships recorded at the Outer Port of Punta Langosteira
(A Coruña, Spain) from 2015 to 2020. It is intended for training supervised machine learning models that predict future movements of a moored ship.

The repository documents the data sources, variable definitions, and the train/test split used for the movement prediction task.

## License

The original dataset is licensed under **CC BY 4.0** as stated in the source repository.
