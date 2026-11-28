# House Price Predictor

A notebook project that explores house-price data and compares regression approaches, including Linear Regression, Decision Tree Regression, and Random Forest Regression.

## Files

- [House Price Predictor.ipynb](House%20Price%20Predictor.ipynb) — analysis and model comparison
- train.csv, test.csv, and sample_submission.csv — project data files
- data_description.txt — feature descriptions
- Outputs.txt — saved output notes

## Run locally

    git clone https://github.com/ankitsingh32/HOUSE-PRICE-PREDICTOR.git
    cd HOUSE-PRICE-PREDICTOR
    python -m venv .venv

Activate the environment, then install the notebook dependencies:

    python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn
    jupyter notebook "House Price Predictor.ipynb"

See the notebook for the evaluation method and results. The original README contained an incomplete RMSE description, so no unverified performance figure is repeated here.
