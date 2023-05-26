The program runs on a strategy that is based on following the 20EMA in the 30 minute or 5 minute timeframe. The stoploss and target is chosen based on the CPR and support/resistance lines. Depending on the trend, an order is placed following the EMA. Once the trend changes, the order is either canceled or closed. 

### strategy.py

`strategy.py` contains the code to calculate the CPR ranges and the support and resistance lines. The previous day's candle is necessary to calculate the CPR, so that is given as input when the class is called.

### trend.py

`trend.py` contains the code to calculate the trend. It calculates the EMA (Exponential Moving Average), with which the trend is calculated depending on whether the price is above the EMA or below. The trend is considered "Sideways" if all the last 5 prices don't close above or below the EMA.

![ema](https://github.com/sivasweatha/moneymaker/assets/8729837/6ae99896-fbbf-47d2-800d-2b3fc0bb4044)

This is a sideways trend. The candles doesn't have uniformity is their closing.

### candle.py

Taking the open, high, low, close data, it is determined where a candle would be red or green. Red means a bearish candle, or selling in that interval. Green means a bullish candle, or buying in that interval. Doji means a candle that is neither bullish nor bearish.

### scanner.py

With the list of Nifty 50 stocks, the programs currently checks which stocks are near the 20EMA.
