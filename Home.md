<img src="https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/TSA_Forecast.png">

## Problem Statement:
Forecast the sales volume of product_1 for 2017 based on sales volume for the period 2013 to 2016.

## Methodology:

<img src="https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/Methodology1.png">

### Tools used:
* Pandas, Jupyter environment, stats model, scikitlearn, matplotlib --Python
## Description of Data:

Given data has sales of product_1 from Jan'2013 to Dec'2016. i.e., 4 years monthly sales volume of product named Product_1.

**Below is Trend and histogram of Volume**:
<img src="https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/Volume_graph.png">

1. In the above graph we can observe Sales volumes reached its highest peak in July'2016 (i.e.,35.0172) and lowest in Jan'2013 (i.e.,17.58). And 50% of values are around 13 and 21. 
<img src="https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/Descriptive_stats.png" height=70 width=400>

2. The second half of the every year, sales are declining; and first half of some of the years its increasing. This trend is quite evident in below graph too.
<img src="https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/Trend_seasonality.png" width=700 height=700>

From the above its quiet evident that seasonality exists for every 6 months.
**Augmented Dickey-Fuller unit root test:**

Have tried to apply Dickey Fuller unit root test however null hypothesis is rejected at alpha as 5%. That means volume can not be predicted by one unit of previous volume.

**ACF & PCF**: 
Have prepared ACF and PCF charts on Logarithmic value of volume, this helped me to know p as 2 and q can be 1. 

<img src="https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/ACF%20%26%20PACF%20graphs.png">

### SARIMAX implementation:

After observing seasonality and confirming with ACF and PACF charts. Used SARIMAX to prepare model which can predict future sales of this product. And considered season_order parameter s as 6,d as 1 and p as 2.

This model's root mean squared error is 9.71079 between existing volume and predicted volume. However, RMSE is 0.5045 between Log(Volume) and Log(predicted_volume). 

_Please find sample model equation:_
<img src='https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/Equation_implemented.png'>
for this model since 6 months is the season, equation has to amended for t-12 to t-6. y*(t) is derived from y(t) as first differences and 6th difference. 

_Please find the results below:_
<img src="https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/Model_result.png" width=750 height=450>

1. _For this model all coefficients p values are less than standard alpha(0.05)_
2. _RMSE is 0.5045 w.r.to Log(volume) prediction_

### Prediction value graph:
<img src="https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/Prediction_result.png">

### Jupyter notebook link:
[TimeSeriesAnalysis_with_SARIMAX.ipynb](https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/TimeSeriesAnalysis%20with%20SARIMAX.ipynb)

### Files details:
1. [Train.xlsx](https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/Data%20Science%20Test/Test.xlsx)
2. [Results.csv](https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/Results.csv)