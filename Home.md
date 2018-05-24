Welcome to the TimeSeriesPrediction wiki!
## Problem Statement:
Forecast the sales volume of product_1 for 2017 based on sales volume for the period 2013 to 2016.

## Details of Data:

Given data has sales of product_1 from Jan'2013 to Dec'2016. i.e., 4 years monthly sales volume of product named Product_1.

**Below is Trend and histogram of Volume**:
<img src="https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/Volume_graph.png" width=700 height=200>

1. In the above graph we can observe Sales volumes reached its highest peak in July'2016 (i.e.,35.0172) and lowest in Jan'2013 (i.e.,17.58). And 50% of values are around 13 and 21. 
<img src="https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/Descriptive_stats.png" height=70 width=400>

2. The second half of the every year, sales are declining; and first half of some of the years its increasing. This trend is quite evident in below graph too.
<img src="https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/Trend_seasonality.png" width=700 height=700>

From the above its quiet evident that seasonality exists for every 6 months.
**Augmented Dickey-Fuller unit root test:**

Have tried to apply Dickey Fuller unit root test however null hypothesis is rejected at alpha as 5%. That means volume can not be predicted by one unit of previous volume.

**ACF & PCF**: 
Have prepared ACF and PCF charts on Logarithmic value of volume, this helped me to know p as 2 and q can be 1. 

<img src="https://github.com/srihari4mbatech/TimeSeriesPrediction/blob/master/ACF%20%26%20PACF%20graphs.png" height=350 width=750>