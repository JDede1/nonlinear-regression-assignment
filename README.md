# Week 3: Non-Linear Regression Models

## Objective
This assignment reviews the basic concepts and applications of **non-linear regression models** in machine learning.  
It includes both conceptual questions and applied exercises in Python.

Topics covered:
- Smoothing splines and regularization
- Step functions
- Local regression
- Generalized Additive Models (GAMs)
- Spatial and temporal GAMs

---

## Repository Structure
```

nonlinear-regression-assignment/
│── README.md
│── requirements.txt
│── .gitignore
│── Week3_Nonlinear_Regression.ipynb
└── Dataset/
├── College.csv
└── Week3_Q7.csv

```

---

## Datasets
This assignment uses **two public datasets**:

1. **College.csv** – Information on U.S. colleges (from *An Introduction to Statistical Learning*).  
   Example columns:
   | Private | Apps | Accept | Enroll | Top10perc | Top25perc | F.Undergrad | P.Undergrad | Outstate | Room.Board | PhD | Expend | Grad.Rate |
   |---------|------|--------|--------|-----------|-----------|-------------|-------------|----------|------------|-----|--------|-----------|
   | Yes     | 1660 | 1232   | 721    | 23        | 52        | 2885        | 537         | 7440     | 3300       | 70  | 7041   | 60        |
   | Yes     | 2186 | 1924   | 512    | 16        | 29        | 2683        | 1227        | 12280    | 6450       | 29  | 10527  | 56        |

2. **Week3_Q7.csv** – Dataset for fitting Poisson GAMs with temporal (`Year`) and spatial (`Latitude`, `Longitude`) features.

---

## Setup Instructions
Use the shared virtual environment `~/venvs/ml-env` across assignments.

```bash
# Navigate to repo
cd ~/projects/nonlinear-regression-assignment

# Activate shared environment
source ~/venvs/ml-env/bin/activate

# Install dependencies
pip install -r requirements.txt
```

Required libraries include:
`numpy`, `pandas`, `scikit-learn`, `matplotlib`, `seaborn`, `statsmodels`, `pygam`.

---

## References

* James, Witten, Hastie, Tibshirani (2021). *An Introduction to Statistical Learning with Applications in Python*.
* PyGAM documentation: [https://pygam.readthedocs.io/en/latest/](https://pygam.readthedocs.io/en/latest/)
* Statsmodels documentation: [https://www.statsmodels.org/](https://www.statsmodels.org/)
* Patsy documentation: [https://patsy.readthedocs.io/en/latest/](https://patsy.readthedocs.io/en/latest/)

```

---

