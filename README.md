# turbofan_predictive_maintenance


## Purpose of this Project:
To predict from sensor readings how many useful cycles a turbofan jet engine has left before it fails, known as its Remaining Useful Life (RUL), so maintenance can be optimally planned before failure.
This project teaches a computer to estimate how many more flights a jet engine can make before it fails, using only its sensor readings. That number is called its remaining useful life (RUL).
Every machine that wears out raises the same question: when should we service it? There are three ways to answer it.
- Reactive: fix it when it breaks. Cheap until an engine fails in flight or a factory line stops for days etc. all of which have disastrous consequences. Not ideal.
- Preventive: service on a fixed schedule, like a car every 10,000 miles. Safe, but wasteful, adding extra costs, because you replace parts that still had life left.
- Predictive: watch the machine’s data and service it when the data says it's wearing out. This gets the best of both, as long as the predictions are good.
The project aims to be a small, realistic version of predictive maintenance. Engine makers, airlines, power stations and factories do this for real.
This project is based off data from NASA's Commercial Modular Aero-Propulsion System Simulation (aka. C-MAPSS) turbofan degradation dataset. 

## Data: 
NASA C-MAPSS turbofan degradation dataset, subset FD001
(100 training engines, 100 test engines, 21 sensors).
Download from Kaggle and put train_FD001.txt, test_FD001.txt
and RUL_FD001.txt in a data/ folder. Data files aren't included here.

## Method so far:
Labelled each cycle of the engines with remaining useful life (RUL), capped at 125 cycles.
Split train/validation by engine, not by row, to avoid leakage
Compared three models: predict the mean, linear regression, gradient boosting
Scored with RMSE and NASA's scoring function (penalises late predictions more - late predictions are where the model belatedly predicts the engine will fail AFTER it has already failed from the actual data)

## Results (FD001 Test Set):


### Current best (FD001 test set)
Settings: WINDOW=10, RUL_CAP=125

| Model | RMSE | NASA score |
|---|---|---|
| Predict mean | 41.9 | 32492 |
| Linear regression | 21.5 | 1375 |
| Gradient boosting | 20.1 | 1282 |

Gradient boosting validation RMSE (held-out engines): 16.5

### Experiment log
Settings are chosen by validation RMSE; test scores are reported but not used to pick.

| # | Change | Val RMSE | Test RMSE (GB) | NASA score (GB) | Notes |
|---|---|---|---|---|---|
| 1 | Baseline: WINDOW=10, RUL_CAP=125 | 16.5 | 20.1 | 1282 | First run |

