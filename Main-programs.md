The programs which will run the strategy calculations and make trades on the various brokers are `ordersplacer.py` and `iciciplacer.py`.

![flowchart](https://github.com/sivasweatha/moneymaker/assets/8729837/5c53ac8a-3477-4c85-8605-323e123df061)

This flowchart diagram shows a rundown of how the programs work.

### ordersplacer.py

It fetches data from yfinance and places trades on TradingView Paper Trading via the HTTP API.

### iciciplacer.py

It fetches data from yfinance (currently data from ICICIDirect is not working), and places trades live on ICICIDirect through the Breeze API.

ICICI doesn't send notifications about whether trades have been filled. So `checkStatus.py` is used check whether the status of the order is filled yet. This is a subprocess for the main program.

### trader.py

This is a class to combine all the vendors to make coding them easier. It is still not in use right now except for `checkStatus.py`.
