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

Note: Run in Google Colab with scikit-learn 1.6.1, numpy 2.4.6, pandas 2.2.3.

## Results (FD001 Test Set):

### Experiment log
Settings are chosen by validation RMSE; test scores are reported but not used to pick.

**Stage 1: window size**

| # | Change | Val RMSE | Test RMSE (GB) | NASA score (GB) | Notes |
|---|---|---|---|---|---|
| 1 | Baseline: WINDOW=10, RUL_CAP=125 | 16.5 | 20.1 | 1282 | First run |
| 2 | WINDOW=20, RUL_CAP=125 | 16.6 | 17.3 | 769 | Validation RMSE slightly higher than Baseline (#1) BUT Test RMSE is lower than Baseline (#1) |
| 3 | WINDOW=30, RUL_CAP=125 | 15.4 | 15.2 | 325 | Validation RMSE is lower AND Test RMSE is lower than #1 & #2  |

Best window is picked using the lowest validation RMSE, that being WINDOW=30 with Val RMSE = 15.4. Keep Window = 30 for next step (changing RUL_CAP from 125 to 130, then picking the RUL_CAP value which has the lowest Val RMSE

**Stage 2: RUL cap**

| # | Change | Val RMSE | Test RMSE (GB) | NASA score (GB) | Notes |
|---|---|---|---|---|---|
| 4 | WINDOW=30, RUL_CAP=130 | 16.4 | 16.6 | 423 | Validation RMSE is higher AND Test RMSE is higher than #3 so keep RUL_CAP=125 |
