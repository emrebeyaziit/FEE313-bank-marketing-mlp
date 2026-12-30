# FEE313 Machine Learning – Final Project

Predicting whether a bank customer will subscribe to a term deposit **before** the call, using an MLP (PyTorch) compared with a majority-class baseline and logistic regression.

Muharrem Emre Beyazıt – 23040102040 – Computer Engineering

## Data
UCI Bank Marketing: https://archive.ics.uci.edu/dataset/222/bank+marketing
Only `bank-additional.csv` is used. The notebook downloads it automatically.

## Seed
S1 = 2040 + 2026 = 4066 (split, preprocessing, search). Final MLP seeds: 4066, 4067, 4068.

## Package versions
python 3.13.18, numpy 2.4.6, pandas 2.2.3, scikit-learn 1.6.1, torch 2.14.1+cpu, matplotlib 3.10.0, requests 2.34.2

## How to run
1. Open `23040102040_Final_Project.ipynb` in Google Colab.
2. Choose Runtime → Restart session and run all.
3. The last cell downloads the figures and CSV files as `outputs.zip`.

Training times can differ between runs and machines.

## Files
- `23040102040_Final_Project.ipynb` – code and outputs
- `23040102040_Final_Report.pdf` – report
- `experiment_results.csv` – settings, seed, subset, metrics and time of every run
- `README.md`

## Result (test set)
| Model | AP |
|---|---|
| Majority class | 0.109 |
| Logistic regression | 0.449 |
| MLP (M6, S1) | 0.444 |

## Assistance
An AI assistant (Claude) was used to help write the code and draft the report.
