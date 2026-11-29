# AI-Driven Cloud Optimization

## Project Title
Dynamic Workload Prediction and Consolidation for Cloud Energy Optimization

## Project Overview
This directed research project investigates how machine learning can support cloud resource management through CPU workload prediction.

The current research focuses on implementing and evaluating forecasting models using Microsoft Azure VM workload traces. Integration with dynamic VM consolidation is proposed as future work.

## Dataset
- Microsoft Azure VM workload traces
- 28 CPU reading files and corresponding VM metadata
- 13,398,776 aggregated deployment-level records
- Approximately 6.79 days of workload history
- Five-minute sampling interval

## Technologies
- Python
- JupyterLab
- DuckDB
- NumPy
- Matplotlib
- Scikit-learn
- CloudSim (initial feasibility testing)

## Research Progress
- Literature review
- Dataset preprocessing and aggregation
- Workload characterization across three deployments
- Persistence forecasting baseline
- Multiple Linear Regression
- Sliding window sensitivity analysis

## Preliminary Forecasting Results

| Model | MAE | RMSE |
|---|---:|---:|
| Persistence Forecasting | 4.1399 | 6.0155 |
| Linear Regression | 3.8638 | 4.7539 |

## Sensitivity Analysis

| Window Size | MAE | RMSE |
|---|---:|---:|
| 3 | 3.8610 | 4.7542 |
| 6 | 3.6164 | 4.5558 |

Both window sizes were evaluated using identical training and testing targets. Increasing the window size reduced MAE by approximately 6.33% and RMSE by 4.17%.

These results are preliminary and based on one deployment.

## Next Steps
- Evaluate forecasting models across additional deployments.
- Investigate additional machine learning models.
- Complete reproducibility documentation.
- Prepare the final research manuscript and presentation.

## Future Work
Integrate workload predictions with dynamic VM consolidation and evaluate energy consumption, SLA violations and resource utilization.

## Last Updated
November 29, 2026
