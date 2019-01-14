* ## Overview
Use open source project provided by Facebook - Prophet to forecast time series pattern commodity prices.  <br>
( _Facebook Prophet documentation : See [here](https://facebook.github.io/prophet/) | Github page : See [here](https://github.com/facebook/prophet)_ )

***

* ## Model: [Prophet_Model.py](https://github.com/datarocksAmy/Silver-Gold-Time-Series-Analysis/blob/master/Prophet_Model.py)

### 1. Data :
Commodity prices are used as the main predictor with corresponding dates for future prices. Time-series analysis is conducted before building the model. Fore more details, see [Time Series Analysis Wiki](https://github.com/datarocksAmy/Silver-Gold-Time-Series-Analysis/wiki/Time-Series-Analysis).<br>
   * Train/Test Data split : 70/30 
   * Cross-Validation : <br>
     * Initial = 730 days
     * Cut-off period = 180 days
     * Horizon = 365 days


### 2. Why Prophet Model? : <br>
Gold and Silver have a stable price % changes overtime since but volatile on daily prices. The major element that affects the price would be the supply and demand, such events can be incidental and provide no obvious pattern.
   * Vanilla Time-Series Models (ARIMA, Winter Holts...etc) can be difficult to scaled.
   * Goal is to have high quality forecast without overfitting the model.
   * Observations in Time Series Analysis : "Human-Scaled Seasonalities", commodity market is volatile, no obvious trend in prices over the 10 years for both commodities 


### 3. Where the Model Stands Out : <br>
Prophet enables us to make straightforward and reasonable forecasts that take into account typical forecasting characteristics : <br>
   * Periodical observations with at least a couple of months of history - weekly, hourly, daily
   * Events happened at irregular intervals and "human-scale" seasonalities
   * Historical trend with non-linear growth curves (saturates or reach a natural ceiling)
   * Missing observations or multiple outliers

### 4. Prophet Model Optimized Characteristics : <br>
It works the same as traditional additive models but with the following fine-tuned advantages: <br>
   * Automatically detect changes within data  - a piecewise linear/logictic growth curve trend
   * Use Fourier Series as yearly seasonal component
   * Apply dummy variables for weekly seasonal elements
   * Customized user-defined holidays 



> See each script for more detailed code documentation.
