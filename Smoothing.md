Every sensor comes with a specific sensitivity, which means noisy readings. While data from DHT22 seems quite smooth, the CPU thermal readings are more shaky. Consider using Exponentially-Weighted Moving Averages, by replacing the datum y' with k x (y' - y) + y, where y is the datum preceding y' chronologically. The first datum can be left as it is.

As to how to tune constant k, one can use stratagem as in

Ivan Svetunkov & Fotios Petropoulos (2017): Old dog, new tricks: a modelling view of simple moving averages, International Journal of Production Research, DOI: 10.1080/00207543.2017.1380326

So, on the original time series y, estimate an ARIMA(0,1,1) model and take k equal to one plus the estimated MA coefficient. This can be done in R with

`y <- read.csv("https://raw.githubusercontent.com/mlambardi/rpidata/main/temperature.csv")$tempcpu`

`k <- 1+coef(arima(y,c(0,1,1)))`

This is the optimal tuning in some suitable sense. Then smooth the series:

`for (i in 2:length(y)) y[i] <- y[i-1] + k*(y[i] - y[i-1])`

The result is a less shaky data series, possibly de-noised. Rather remarkably, now y can be a better predictor in regression analysis. Predictions using it are less shaky, as well.

![Time series with linear model predictions, based on denoised input](https://raw.githubusercontent.com/mlambardi/rpidata/main/lmsmo.png)