The two backtesters in the `backtester` folder tests EMA and VWAP strategies.

### backtester.py

Backtester.py is built to test the VWAP strategy against stocks. The target and stoploss is the nearest CPR support/resistance line. The programs buy if price is above the VWAP and sells below the VWAP. This also includes a profit calculator.

### simplebacktester.py

This is built to test the EMA against stocks. The target is 4 points away, while the stoploss is set to 2 points. The program buys when price is above the EMA and sells when the price is below EMA.