+ Create env.py in the project directory.
+ Make sure to add all your required API keys as such for seamless access:
```python
paperTradeCookie = ""
iciciApiKey = ""
iciciApiSecret = ""
alphaVantageApiKey = ""
```
## ICICIDirect Credentials

+ Create an ICICI Direct account at: [https://secure.icicidirect.com/customer/accountopening](https://secure.icicidirect.com/customer/accountopening)
+ Breeze API is the API provided by ICICI to access real-time OHLC. This also allows you to access your trading account information. To access this API, you would need: app key and secret key.
+ Login here: [https://api.icicidirect.com/apiuser/home](https://api.icicidirect.com/apiuser/home) to register.
+ You will be provided with a link like this: [https://api.icicidirect.com/apiuser/login?api_key=AppKey](https://api.icicidirect.com/apiuser/login?api_key=AppKey). This is where you will find the session token that would be needed if you were to run `iciciplacer.py`.

## TradingView Cookie

+ Create a TradingView account at: [https://www.tradingview.com/](https://www.tradingview.com/)
+ Clicking on the menu icon, you will find `Products`, through which you will `Supercharts`.
+ Click the menu icon on your browser to find `Developer Tools`. And then go to the `Network` tab.
+ Open the Trading Panel and login into Paper Trading.
+ You may need to refresh the tab.
+ Under `Headers`, go to `Request Headers`. There you will find the cookie.
+ Only after `device_t` is necessary.

NOTE: Make sure you are abiding by TradingView's [House Rules](https://in.tradingview.com/house-rules/) and [Terms of Use](https://in.tradingview.com/policies/). Paper Trading is a valuable way to learn how to improve one's trading system, hence why we are integrating with TradingView.

## Alpha Vantage

+ Create your Alpha Vantage API Key here: [https://www.alphavantage.co/support/#api-key](https://www.alphavantage.co/support/#api-key).
+ `alpha-data.py` only downloads Intraday (Extended) Time-series and Daily Adjusted Time-series.