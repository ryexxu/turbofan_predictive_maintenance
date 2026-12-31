# turbofan_predictive_maintenance


## Purpose of this Project:
To predict from sensor readings how many useful cycles a turbofan jet engine has left before it fails, known as its Remaining Useful Life (RUL), so maintenance can be optimally planned before failure.
Every machine that wears out raises the same question: when should we service it? There are three ways to answer it.
- Reactive: fix it when it breaks. Cheap until an engine fails in flight or a factory line stops for days etc. all of which have disastrous consequences. Not ideal.
- Preventive: service on a fixed schedule, like a car every 10,000 miles. Safe, but wasteful, adding extra costs, because you replace parts that still had life left.
- Predictive: watch the machine’s data and service it when the data says it's wearing out. This gets the best of both, as long as the predictions are good.
The project aims to be a small, realistic version of predictive maintenance. Engine makers, airlines, power stations and factories do this for real.
This project is based on data from NASA's Commercial Modular Aero-Propulsion System Simulation (aka. C-MAPSS) turbofan degradation dataset. 

## Data: 
NASA C-MAPSS turbofan degradation dataset, subset FD001
(100 training engines, 100 test engines, 21 sensors).
Download from Kaggle and put train_FD001.txt, test_FD001.txt
and RUL_FD001.txt in a data/ folder. Data files aren't included here.

## Method so far:
Labelled each cycle of the engines with remaining useful life (RUL), capped at 125 cycles.
Smoothed the noisy sensor readings with a rolling mean and standard deviation over the last WINDOW cycles of each engine (past and current cycles only, no look-ahead)
Split train/validation by engine, not by row, to avoid leakage
Compared three models: predict the mean, linear regression, gradient boosting
Scored with RMSE and NASA's scoring function (penalises late predictions more - late predictions are where the model says the engine has more life left than it really does, so it could fail before the planned maintenance)
Validated on late-life rows only (150 or fewer true cycles left) to match the test set, and reported RMSE in bands of remaining life (Stage 3)

Note: Run in Google Colab with scikit-learn 1.6.1, numpy 2.4.6, pandas 2.2.3.

## Results (FD001 Test Set):

### Current best
Settings: WINDOW=30, RUL_CAP=125

| Model | RMSE | NASA score |
|---|---|---|
| Predict mean | 41.9 | 32492 |
| Linear regression | 18.6 | 612 |
| Gradient boosting | 15.2 | 325 |

Gradient boosting validation RMSE on late-life rows (raw RUL ≤ 150, held-out engines): 16.0

### Experiment log
Settings are chosen by validation RMSE; test scores are reported but not used to pick.

**Stage 1: window size**

| # | Change | Val RMSE (all rows) | Test RMSE (GB) | NASA score (GB) | Notes |
|---|---|---|---|---|---|
| 1 | Baseline: WINDOW=10, RUL_CAP=125 | 16.5 | 20.1 | 1282 | First run |
| 2 | WINDOW=20, RUL_CAP=125 | 16.6 | 17.3 | 769 | Validation RMSE slightly higher than Baseline (#1) BUT Test RMSE is lower than Baseline (#1) |
| 3 | WINDOW=30, RUL_CAP=125 | 15.4 | 15.2 | 325 | Validation RMSE is lower AND Test RMSE is lower than #1 & #2  |

Best window is picked using the lowest validation RMSE, that being WINDOW=30 with Val RMSE = 15.4. Keep Window = 30 for next step (changing RUL_CAP from 125 to 130, then picking the RUL_CAP value which has the lowest Val RMSE)

**Stage 2: RUL cap**

| # | Change | Val RMSE (all rows) | Test RMSE (GB) | NASA score (GB) | Notes |
|---|---|---|---|---|---|
| 4 | WINDOW=30, RUL_CAP=130 | 16.4 | 16.6 | 423 | Not a fair comparison with run 3 (experiment row 3): raising the cap to 130 also raises the true answers the model is scored against, which makes RMSE higher on its own. Kept RUL_CAP=125, the value most published work on this dataset uses. |


**Stage 3: fixed validation (late-life rows only)**

The original validation scored every cycle of the held-out engines, and about 29% of those rows were early life (more than 150 cycles left), which are easy to predict and padded the score, making the model look better than it actually was. Stage 3 scores only rows with 150 or fewer true cycles left (raw, uncapped RUL), to match the test set, whose true RUL ranges from 7 to 145 cycles. RMSE is also reported in bands of remaining life. The validation NASA score sums over 3019 rows, so it is not comparable with the test NASA score (100 engines).

| # | WINDOW | Val RMSE (raw RUL ≤ 150) | Val NASA (≤ 150) | RMSE 0–49 | RMSE 50–99 | RMSE 100–150 | Test RMSE (GB) | Test NASA (GB) |
|---|---|---|---|---|---|---|---|---|
| 5 | 10 | 17.5 | 20484 | 13.0 | 19.7 | 19.0 | 20.1 | 1282 |
| 6 | 20 | 17.5 | 19561 | 12.4 | 18.7 | 20.4 | 17.3 | 769 |
| 7 | 30 | 16.0 | 14846 | 9.6 | 17.4 | 19.3 | 15.2 | 325 |

WINDOW=30 gives the lowest validation RMSE (16.0), confirming the choice of WINDOW=30 made in Stage 1. The bands show where the gain comes from: near failure (0–49 cycles left) error falls from 13.0 to 9.6 as the window grows, because wear trends in the data are strong there and smoothing removes sensor noise. Earlier in life (100–150) the window size barely matters, since there is little wear signal for smoothing to reveal but near failure, a greater window size means the model can 'see' more of the data, hence can see the trend better and can smooth out the noise better as there's more data so wobbles in the trend due to noise affect the trend less. WINDOW=10 and 20 tie on overall validation RMSE (17.5) but differ by band: WINDOW=20 is more accurate near failure (0–49 and 50–99 cycles left) and less accurate at 100–150, which explains why WINDOW=20 scored better on the test set, whose engines are mostly close to failure.

Note: The most interesting thing noticed so far was a mismatch between my validation and test results. Validation said a 10-cycle and a 20-cycle smoothing window performed the same, but on the test set the 20-cycle window looked clearly better. I worked out that my validation was scoring every cycle, so about 30% of it was easy early-life data. When I changed it to score only late-life cycles, like the test set, and broke the error down into bands of how close each engine was to failure (RUL), the two windows still tied overall, but the 20-cycle window was slightly better near failure and worse earlier on. That partly explains the test result, since the test engines are mostly near failure, and the rest is probably noise from a test set of only 100 engines. The breakdown also showed a 30-cycle window cut near-failure error by about a quarter, which is why I chose it. 
In Stage 1, validation rated WINDOW=10 and 20 as equal (16.5 vs 16.6), while the test set preferred 20 (17.3 vs 20.1). Scoring only late-life rows still gave a tie overall (17.5 each), but the band breakdown showed WINDOW=20 slightly more accurate near failure (12.4 vs 13.0 at 0–49 cycles left) and less accurate at 100–150. Because most test engines are near failure, this partly explains the test gap; the rest is likely noise, since the test set has only 100 engines. The clearer result is WINDOW=30, which cut near-failure error from 13.0 to 9.6. Lesson: one overall score can hide where a model is strong or weak, and small test-set differences should not be over-read.

## Next steps
- Stage 4: alert threshold, flagging an engine when its predicted RUL drops below k cycles, and measuring failures caught vs false alarms
- Stage 5: prediction intervals, giving a range for RUL instead of a single number
