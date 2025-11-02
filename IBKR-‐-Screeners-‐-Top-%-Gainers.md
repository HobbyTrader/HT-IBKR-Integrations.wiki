> ***Notice***: Ai Generated Summary, use with caution.  
  
One of the **core real-time momentum screener** that nearly every professional desk monitors.  
**“Top % Gainers”** is one of IBKR’s most popular scans for spotting **intraday strength and breakout candidates**.

---

## 🧩 1. TWS API Parameters

👉 **`scanCode = "TOP_PCT_GAINERS"`**
This retrieves the **largest percentage price increases** during the current trading session.

---

## 🧠 2. One-Sentence Description

> Lists stocks with the **highest intraday percentage gains**, ranking them from strongest to weakest performers.

---

## 📊 3. Detailed Summary

* **Data basis:** real-time last trade vs. previous close
* **Universe:** defined by `locationCode` (e.g., U.S. majors, NASDAQ, HK, EU, etc.)
* **Sort order:** descending — biggest % gainers on top
* **Use cases:** momentum, breakout, news-driven or volume-surge detection

Common catalysts behind the top gainers include earnings beats, upgrades, FDA news, or merger headlines.

---

## 📈 4. How to Interpret the Results

| Rank               | Interpretation                                                                            |
| ------------------ | ----------------------------------------------------------------------------------------- |
| **Top of list**    | Stocks with **strongest bullish momentum** — heavy buying interest, possibly news-driven. |
| **Middle range**   | Moderate gainers; can signal sector rotation or steady accumulation.                      |
| **Bottom of list** | Flat or weaker stocks, less intraday participation.                                       |

A sustained high ranking often indicates **institutional participation** and potential **trend continuation**.

---

## 🔍 5. Technical Analysis Perspective — Using the Screener for Entry Signals

| Trader Type          | Focus                             | Typical TA Setup                                      | Entry Concept                                            |
| -------------------- | --------------------------------- | ----------------------------------------------------- | -------------------------------------------------------- |
| **Momentum Trader**  | Ride strong breakouts             | Confirm **EMA (9 > 21)**, rising volume, ADX > 25     | Enter on break above recent high; trail stop with EMA(9) |
| **Gap Trader**       | Exploit morning gap continuations | Identify **gap > 3 %**, hold above VWAP               | Enter on 1-min pullback reclaiming VWAP                  |
| **Intraday Scalper** | Quick reversals or exhaustion     | Watch for **shooting star / RSI > 85**                | Short fade near upper extension                          |
| **Swing Trader**     | Momentum alignment                | Wait for **daily close > EMA 20** & volume 2× average | Enter on next day’s first pullback                       |

**Example workflow:**

1. Run `TOP_PCT_GAINERS` at market open (09:35–09:45 ET).
2. Filter: `% Change > +3 %` and `Volume > 200 k`.
3. Overlay **VWAP + RSI(5)**; enter on **VWAP reclaim** or **breakout** with rising volume.
4. Target 2-to-1 risk/reward; exit before volume dries up.

---

✅ **Summary**

| Field              | Value                                          |
| ------------------ | ---------------------------------------------- |
| **IBKR Code**      | `TOP_PCT_GAINERS`                              |
| **Type**           | Real-time, price-momentum screener             |
| **Focus**          | Intraday % price increases                     |
| **Interpretation** | Top = strongest bullish momentum               |
| **TA Use**         | Identify breakout, gap, or continuation trades |

---

## 🔍 5. ib_async Code Example  
```python
import json
from ib_async import *
from constants import IBKR_HOST, IBKR_PORT, IBKR_CLIENT_ID

ib = IB()
ib.connect(IBKR_HOST, IBKR_PORT, clientId=IBKR_CLIENT_ID)

sub = ScannerSubscription()
sub.numberOfRows   = 50
sub.instrument     = 'STK'
sub.locationCode   = 'STK.NASDAQ'
sub.scanCode       = 'TOP_PERC_GAIN'
sub.abovePrice     = 2
sub.belowPrice     = 20
sub.aboveVolume    = 1000000    # 1 Millions transactions
sub.marketCapAbove = 300        # Small Market Capitalisation and above
sub.marketCapBelow = 10000      # Medium Market Capitalisation and below (Excludes large cap that start at 10 000)

scanData = ib.reqScannerData(sub)

results = [
    {
        "rank": d.rank,
        "conId": d.contractDetails.contract.conId,
        "symbol": d.contractDetails.contract.symbol,
        "localSymbol": d.contractDetails.contract.localSymbol,
        "tradingClass": d.contractDetails.contract.tradingClass
    }
    for d in scanData
]

#print(json.dumps(results, indent=4))
for scan in results:
    print(scan)

ib.disconnect()

```

## 🔍 6. IBAPI Code Example 
```python
import json
from ibapi.client import EClient
from ibapi.wrapper import EWrapper
from ibapi.common import *
import threading
import time

class IBApi(EWrapper, EClient):
    def __init__(self):
        EClient.__init__(self, self)
        self.screener_data = []
        self.data_received = threading.Event()
    
    def error(self, reqId: TickerId, errorCode: int, errorString: str, advancedOrderRejectJson=""):
        """Handle error messages"""
        print(f"Error {errorCode}: {errorString}")
    
    def scannerData(self, reqId: int, rank: int, contractDetails, distance: str,
                    benchmark: str, projection: str, legsStr: str):
        """Receive scanner/screener data"""
        data = {
            "rank": rank,
            "symbol": contractDetails.contract.symbol,
            "conId": contractDetails.contract.conId,
            "secType": contractDetails.contract.secType,
            "exchange": contractDetails.contract.primaryExchange,
            "currency": contractDetails.contract.currency,
            "distance": distance,
            "benchmark": benchmark,
            "projection": projection
        }
        self.screener_data.append(data)
        print(f"Rank {rank}: {contractDetails.contract.symbol}")
    
    def scannerDataEnd(self, reqId: int):
        """Called when all scanner data has been received"""
        print("\n--- Screener data collection complete ---")
        self.data_received.set()


def run_screener():
    """Main function to run the screener"""
    
    # Initialize the API
    app = IBApi()
    
    # Connect to TWS or IB Gateway
    # Default ports: TWS Live=7496, TWS Paper=7497, Gateway Live=4001, Gateway Paper=4002
    app.connect("127.0.0.1", 7497, clientId=1)
    
    # Start the API thread
    api_thread = threading.Thread(target=app.run, daemon=True)
    api_thread.start()
    
    # Wait for connection
    time.sleep(1)
    
    if not app.isConnected():
        print("Failed to connect to TWS/Gateway")
        return None
    
    print("Connected to IBKR TWS API")
    
    # Create scanner subscription for TOP_PCT_GAINERS
    from ibapi.scanner import ScannerSubscription
    
    scanSub = ScannerSubscription()
    scanSub.instrument = "STK"  # Stock
    scanSub.locationCode = "STK.US"  # US stocks
    scanSub.scanCode = "TOP_PERC_GAIN"  # Top percentage gainers
    
    # Optional filters
    scanSub.numberOfRows = 50  # Number of results to return
    scanSub.abovePrice = 1.0  # Minimum price
    scanSub.belowPrice = 999999  # Maximum price
    scanSub.aboveVolume = 100000  # Minimum volume
    
    # Request scanner data
    print("\nRequesting TOP_PCT_GAINERS screener data...")
    app.reqScannerSubscription(reqId=7001, subscription=scanSub, 
                               scannerSubscriptionOptions=[], 
                               scannerSubscriptionFilterOptions=[])
    
    # Wait for data (timeout after 30 seconds)
    app.data_received.wait(timeout=30)
    
    # Cancel the scanner subscription
    app.cancelScannerSubscription(7001)
    
    # Disconnect
    time.sleep(1)
    app.disconnect()
    
    # Convert to JSON
    json_output = json.dumps(app.screener_data, indent=2)
    
    return json_output


if __name__ == "__main__":
    # Run the screener
    result = run_screener()
    
    if result:
        print("\n=== JSON OUTPUT ===")
        print(result)
        
        # Optionally save to file
        with open("screener_results.json", "w") as f:
            f.write(result)
        print("\nResults saved to screener_results.json")
    else:
        print("No data received from screener")
```

---
---
Back to [screeners page](https://github.com/HobbyTrader/HT-IBKR-Integrations/wiki/IBKR-%E2%80%90-Screeners)