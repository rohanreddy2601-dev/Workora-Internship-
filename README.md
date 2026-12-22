# Sampling and Uncertainty by Simulation

Workora Data Science internship, Task 2.

This project uses Python simulations to show why sample means follow a bell curve, and uses the bootstrap to measure the uncertainty of an estimate. All data is made up and generated inside the notebook.

## What's in the notebook

- 10,000 rolls of a fair die, compared with the expected 1 in 6
- 1,000 sample means each for sample sizes 5, 30 and 100, from an exponential distribution (average 10 minutes)
- An explanation linked to the central limit theorem
- A 95% bootstrap confidence interval from one sample of 40, using 5,000 resamples
- Five plain sentences on what the interval does and does not tell us

## Results

| Sample size | Centre of means | Spread (SD) |
|---|---|---|
| 5 | 9.87 | 4.29 |
| 30 | 10.00 | 1.87 |
| 100 | 10.00 | 1.02 |

- Every die face was within 0.005 of 1 in 6.
- The sample of 40 had a mean of 9.63 minutes, with a 95% bootstrap interval of 6.60 to 13.46 minutes.

## How to run

    pip install notebook numpy pandas matplotlib
    jupyter notebook

Open `sampling-uncertainty.ipynb` and choose **Run → Run All Cells**.

## Tools

Python, NumPy, pandas, Matplotlib, Jupyter
