# House Price Prediction Using Multiple Linear Regression

A small Python/Jupyter Notebook project that demonstrates how multiple property characteristics can be used to estimate residential house prices with **Multiple Linear Regression**.

## Project overview

The notebook builds regression models with property features such as:

- Area
- Number of bedrooms
- Number of bathrooms
- A numeric location category in one example (rural, semi-urban, urban)

The notebook uses manually defined sample data to demonstrate model fitting, prediction and visualization.

## Technologies

- Python
- Jupyter Notebook
- Pandas
- Matplotlib
- Scikit-learn

## Repository contents

| File | Purpose |
|---|---|
| `House price prediction.ipynb` | Data preparation, regression model fitting, predictions and plots |
| `README.md` | Project overview and setup instructions |
| `requirements.txt` | Python package dependencies |

## Notebook workflow

1. Create a small sample dataset using Pandas.
2. Select property attributes as input features.
3. Fit a `LinearRegression` model from Scikit-learn.
4. Generate predictions.
5. Visualize feature relationships and compare actual with predicted values.

## Visualizations

The notebook includes plots such as:

- Area vs. price
- Bedrooms vs. price
- Bathrooms vs. price
- Regression line
- Actual vs. predicted price

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/PEYYALA-JASWANTH-KUMAR-REDDY/House-Price-Prediction.git
cd House-Price-Prediction
```

### 2. Create and activate a virtual environment (recommended)

Windows:

```powershell
python -m venv .venv
.venv\\Scripts\\activate
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `House price prediction.ipynb` and run the cells.

## Current scope and limitations

- The current notebook uses a five-row manually defined sample dataset for demonstration.
- Model predictions are made on the same rows used for fitting. There is no held-out test set or cross-validation in the current notebook.
- No model accuracy or generalization claim is made.
- The location category is represented numerically in one example; a production model would need a deliberate categorical-encoding strategy.
- A larger real-world dataset, train/test evaluation, error metrics (such as MAE, RMSE and R²), and input validation are useful next improvements.

## Author

**Peyyala Jaswanth Kumar Reddy**

- [GitHub](https://github.com/PEYYALA-JASWANTH-KUMAR-REDDY)
- [LinkedIn](https://www.linkedin.com/in/peyyala-jaswanth-kumar-reddy-a513b3321/)
