* ## Overview
Data cleaning then conduct time series analysis.  <br>

***

* ## Functions: [TS_Analysis.py](https://github.com/datarocksAmy/Silver-Gold-Time-Series-Analysis/blob/master/TS_Analysis.py)

### 1. CleanData :
Raw data obtain from investing.com is in text format. Volume has a trailing "K" when it represents 1000. All numerical values are converted from text to number. Date is also reformatted to match Date String rule in Prophet Model. <br>
Box plots are also used to observe aggregated data points by month and year for trends and outliers.

### 2. ObservationsByTimeWindow : <br>
Price and Volume are further rolled-up and re-sampled by week, month to smooth out noise and observe if there's any trends.


### 3. ObservationACF_PACF : <br>
Plot Partial Autocorrelation and Autocorrelation graphs to review lags and see if there's any relationship between observations and other observations from the prior time step. Also, show the relationship of  the lag and trailing off of correlation from the lag afterwards.

> See each script for more detailed code documentation.
