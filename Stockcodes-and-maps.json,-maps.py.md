Each vendor uses different symbols for stocks. For instances, when referring to "NIFTYBANK" or Bank Nifty, yfinance uses "^NSEBANK", ICICI uses "CNXBAN", while TradingView uses "BANKNIFTY". So to unify all the various symbols, maps.json was added.

Currently, maps.json supports the following stocks:
+ Nifty 50
+ Bank Nifty
+ Asian Paint
+ HDFC Bank
+ IDFC First Bank
+ Punjab National Bank
+ Apple
+ Intel
+ Paypal
+ Bitcoin/US Dollars
+ Tesla
+ Steel Authority of India
+ ICICI Bank
+ Wipro
+ ITC

While referencing the stock when running `ordersplacer.py` or `iciciplacer.py`, use the **key** value, or else it would not work.

## Adding New Stocks

If you decide to trade with other stocks than the ones present on this list, use `addstocks.py` to configure the new stocks.