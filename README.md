
# AI-Driven Cloud Optimization

## Project Title
Dynamic Workload Prediction and Consolidation for Cloud Energy Optimization

## Project Overview
This directed research project investigates how machine learning can support cloud resource management through CPU workload prediction.

The research focuses on implementing and comparing forecasting models using Microsoft Azure VM workload traces. The objective is to determine which forecasting methods can improve short-term CPU utilization prediction across different workloads.

Integration with dynamic VM consolidation is proposed as future work.

## Dataset
- Microsoft Azure VM workload traces
- 28 compressed CPU reading files and corresponding VM metadata
- 13,398,776 aggregated deployment-level records
- Approximately 6.79 days of workload history
- Five-minute sampling interval
- Three selected deployments with 1,957 readings each

## Technologies
- Python 3.14.7
- JupyterLab
- DuckDB
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- XGBoost
- CloudSim (initial feasibility testing)

## Research Methodology

1. Collect Microsoft Azure VM workload data.
2. Join CPU readings with VM metadata.
3. Aggregate CPU utilization by deployment ID and timestamp.
4. Explore workload patterns across three deployments.
5. Construct sliding windows using six historical CPU readings.
6. Split the data chronologically into 80% training and 20% testing.
7. Train and evaluate forecasting models separately for each deployment.
8. Compare forecasting accuracy using MAE and RMSE.

The forecasting horizon is five minutes ahead. Each deployment contains 1,560 training samples and 391 testing samples.

## Forecasting Models

- Persistence Forecasting
- Multiple Linear Regression
- Random Forest
- Gradient Boosting
- XGBoost

## Model Configuration

| Model | Configuration |
|---|---|
| Persistence | Last observed CPU reading |
| Linear Regression | Ordinary least squares |
| Random Forest | 100 trees, random state 42 |
| Gradient Boosting | 100 trees, learning rate 0.1, random state 42 |
| XGBoost | 100 trees, learning rate 0.1, maximum depth 3, squared error objective, random state 42 |

## Experimental Results

### Deployment 1

| Model | MAE | RMSE |
|---|---:|---:|
| Persistence | 4.1399 | 6.0155 |
| Linear Regression | 3.6164 | 4.5558 |
| Random Forest | 2.9132 | 4.0949 |
| Gradient Boosting | 2.8830 | 3.9621 |
| XGBoost | 2.8543 | 3.9155 |

XGBoost achieved the lowest MAE and RMSE, reducing RMSE by 34.91% compared with Persistence.

![Forecasting Model Comparison](notebooks/forecasting_model_comparison.png)

### Deployment 2

| Model | MAE | RMSE |
|---|---:|---:|
| Persistence | 0.1296 | 0.3079 |
| Linear Regression | 0.1742 | 0.3616 |
| Random Forest | 0.1042 | 0.2994 |
| Gradient Boosting | 0.0978 | 0.2446 |
| XGBoost | 0.1147 | 0.3160 |

Gradient Boosting achieved the lowest MAE and RMSE.

### Deployment 3

| Model | MAE | RMSE |
|---|---:|---:|
| Persistence | 0.2921 | 0.7129 |
| Linear Regression | 0.2813 | 0.4862 |
| Random Forest | 0.2989 | 0.6081 |
| Gradient Boosting | 0.2873 | 0.6113 |
| XGBoost | 0.2781 | 0.5350 |

Linear Regression achieved the lowest RMSE, while XGBoost achieved the lowest MAE.

All forecasting errors are expressed in CPU utilization percentage points.

## Average Forecasting Improvement

Percentage error reductions relative to Persistence, averaged equally across the three deployments:

| Model | MAE Reduction | RMSE Reduction |
|---|---:|---:|
| Gradient Boosting | 18.86% | 22.99% |
| XGBoost | 15.78% | 19.07% |
| Random Forest | 15.63% | 16.46% |
| Linear Regression | -6.03% | 12.87% |

![Average Forecasting Improvement](notebooks/average_forecasting_improvement.png)

Positive percentages indicate improved forecasting accuracy. Negative percentages indicate worse performance than Persistence.

## Sliding Window Sensitivity Analysis

| Window Size | MAE | RMSE |
|---|---:|---:|
| 3 | 3.8610 | 4.7542 |
| 6 | 3.6164 | 4.5558 |

Both window sizes were evaluated using identical training and testing targets on Deployment 1.

Increasing the window size from three to six readings reduced MAE by approximately 6.33% and RMSE by 4.17%.

![Window Size Sensitivity](notebooks/window_size_sensitivity.png)

## Key Research Findings

- Gradient Boosting achieved the highest average reduction in both MAE and RMSE.
- XGBoost achieved the largest individual RMSE reduction of 34.91%.
- No single forecasting model performed best across all three deployments.
- Workload characteristics should be considered when selecting forecasting models.
- Increasing the historical window improved Linear Regression accuracy in the sensitivity experiment.

## Reproducibility Instructions

### Environment

Python 3.14.7 was used for the forecasting experiments.

Install the required Python libraries:

```bash
python -m pip install -r requirements.txt
```

### Dataset Preparation

The Microsoft Azure VM workload traces are not included in this repository due to their large file sizes.

Dataset source:
https://github.com/Azure/AzurePublicDataset

Create the following directories:

- data/raw/
- data/processed/

Place the 28 compressed CPU reading files and corresponding VM metadata in the data/raw/ directory.

Use the file paths specified in the preprocessing notebook.

### Running the Experiments

From the project root, launch JupyterLab:

```bash
python -m jupyter lab
```

Run the notebooks in the following order:

1. notebooks/01_Azure_Data_Preprocessing.ipynb
2. notebooks/02_Workload_Exploration.ipynb
3. notebooks/03_Forecasting_Experiments.ipynb

Run the cells sequentially within each notebook.

The forecasting experiments use chronological training and testing splits. Random state 42 is used for the tree-based forecasting models to support reproducibility.

### Experiment Log

| Experiment | Configuration | Output |
|---|---|---|
| Workload exploration | Three selected deployments | three_deployment_comparison.png |
| Sensitivity analysis | Window sizes 3 and 6 | window_size_sensitivity.png |
| Model comparison | Five models, Deployment 1 | forecasting_model_comparison.png |
| Multi-deployment evaluation | Five models, three deployments | multi_deployment_results.csv |
| Average error reduction | Relative improvement over Persistence | average_forecasting_improvement.csv and PNG |

The generated graphs and numerical results are stored in the notebooks directory.

Full independent end-to-end reproducibility verification is pending.

## Limitations

- Only three selected deployments were evaluated.
- The available workload history is approximately 6.79 days.
- Evaluation uses a single chronological training and testing split.
- Forecasting performance does not directly demonstrate energy savings.
- Dynamic VM consolidation has not yet been integrated into the forecasting pipeline.

## Future Work

- Evaluate additional deployments and longer workload histories.
- Investigate adaptive forecasting model selection using separate validation data.
- Explore LSTM, PatchTST and automated machine learning.
- Integrate workload predictions with CloudSim.
- Evaluate energy consumption, SLA violations, resource utilization and VM migrations.

## Research Project Board

https://github.com/users/Fatuma03/projects/1/views/1

Access is restricted to authorized collaborators.

## Academic Information

Course: CP493 - AI-Driven Cloud Optimization

Institution: Wilfrid Laurier University

Supervisor: Dr. Mustafa Daraghmeh

Term: Fall 2026
