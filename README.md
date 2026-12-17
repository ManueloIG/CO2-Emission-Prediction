# Vehicle CO₂ Emissions Prediction

A compact data analysis project that uses multiple linear regression to estimate vehicle CO₂ emissions from engine size and combined fuel consumption.

## Dataset

The notebook loads the Fuel Consumption CO₂ dataset from the [IBM Skills Network hosted CSV](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-ML0101EN-SkillsNetwork/labs/Module%202/data/FuelConsumptionCo2.csv). The original dataset is described by the [Government of Canada](https://open.canada.ca/data/en/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64).

- Predictors: `ENGINESIZE` and `FUELCONSUMPTION_COMB_MPG`
- Target: `CO2EMISSIONS` (g/km)

## Approach

The notebook explores feature relationships, splits the observations into training and test sets, fits a scaler on training data only, and trains a multiple linear regression model. It reports R², mean absolute error and root mean squared error on the held-out test set, then compares the model with one-feature baselines.

## Run the notebook

Install the dependencies and launch Jupyter:

```bash
pip install -r requirements.txt
jupyter notebook
```

Open [Multiple-Linear-Regression-v1.ipynb](Multiple-Linear-Regression-v1.ipynb) and run the cells from top to bottom. The dataset is fetched from the URL in the notebook, so no local CSV is required.

## Scope and attribution

This is an exploratory linear model. Its metrics describe this train/test split and do not establish performance on every vehicle population. The notebook is adapted from an IBM Skills Network learning exercise; IBM attribution is retained in the notebook.
