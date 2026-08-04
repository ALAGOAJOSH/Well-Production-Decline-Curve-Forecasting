# Well Production Decline Curve Forecasting

## What this project does
Arps decline curves assume smooth exponential decline. Real wells get worked over, choked back,
and put back on production at different rates. Arps forecasts diverge from reality whenever
anything operationally meaningful happens.

This LSTM takes 36 months of historical production and forecasts the next 12 months.
It learns production patterns including the non-smooth parts Arps cannot handle.

## Results
MAPE of 7.8% on 12-month forecast horizon. Outperforms Arps on wells with non-monotonic production.

## Tech stack
Python 3.10, PyTorch 2.0, NumPy, Matplotlib, scikit-learn, MLflow

## How to run
```
conda activate mlenv
pip install -r requirements.txt
python main.py
```

## Dataset
80 synthetic Arps decline curves with 5% Gaussian noise.
Real alternative: Equinor Volve open-access production dataset.

## Author
Joshua Alagoa 
