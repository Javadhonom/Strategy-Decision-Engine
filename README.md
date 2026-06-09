An automated options strategy decision engine for the Derive (Lyra Finance) platform. Accepts a market bias and scans the full option chain across all available expiries every 5 minutes, surfacing strategies that meet a minimum annualized return threshold.

Features

Accepts a market bias — bullish, bearish, or neutral
Scans all active expiries automatically on every cycle
Evaluates 6 strategy types plus 2 arbitrage checks on every scan
Filters results to a configurable minimum annualized return (default: 4%)
Uses real bid/ask prices for all calculations — not mid or mark prices
Always checks for Conversion and Box Spread arbitrage regardless of bias
Refreshes automatically every 5 minutes in Jupyter with a live display
Returns: strategy name, legs, strike(s), expiry, net cost/credit, max profit, max loss, breakeven, and annualized return


Requirements

Python 3.10+
Dependencies:

bashpip install requests pandas

Usage
In Jupyter Notebook
Paste the full script into a cell and run it, then in a new cell:
python# Run continuously every 5 minutes
run_loop(currency="BTC", bias="neutral")

# Run once (no loop)
run_once(currency="BTC", bias="bullish")
To change the minimum return threshold, edit the constant at the top of the script:
pythonMIN_ANNUAL_RET = 0.04   # 4% — raise or lower as needed

Strategies
Bullish Bias
StrategyTypeHow it worksBull Call SpreadDebitBuy lower strike call, sell higher strike callBull Put SpreadCreditSell higher strike put, buy lower strike put
Bearish Bias
StrategyTypeHow it worksBear Put SpreadDebitBuy higher strike put, sell lower strike putBear Call SpreadCreditSell lower strike call, buy higher strike call
Neutral Bias
StrategyTypeHow it worksIron CondorCreditBull put spread + bear call spread combinedShort StrangleCreditSell OTM put and OTM call simultaneously
Arbitrage (always checked, any bias)
StrategyTypeHow it works⚡ ConversionDebitLong spot + long put + short call at same strike — locks in strike price⚡ Box SpreadDebitLong call K1 + short call K2 + long put K2 + short put K1 — locks in K2−K1
Arbitrage strategies have $0 theoretical max loss and are flagged separately in the output.

Return Calculation
All returns are annualized using:
Annualized Return = (Profit / Cost) × (365 / DTE)
Where:

Debit spreads: Cost = net debit paid; Profit = max profit at expiry
Credit spreads: Cost = max loss (capital at risk); Profit = net credit received
Arbitrage: Cost = net debit; Profit = locked-in gain at expiry


Output Example
╔══════════════════════════════════════════════════════════════════════════════════╗
║  DERIVE STRATEGY ENGINE   BTC  │  NEUTRAL    │  Spot: $   105,420.00  │  14:32:01  ║
║  Expiries scanned: 8   │  Min return: 4%/yr  │  Strategies found: 12              ║
╚══════════════════════════════════════════════════════════════════════════════════╝

  ⚡ ARBITRAGE  (2 found — risk-free opportunities)

  Strategy      Bias       Expiry       DTE  Legs                                   ...  Ann Return
  ⚡ Box Spread  Any (Arb)  27 Jun 2025  19d  Long 100000C / Short 105000C | ...     ...  7.3%

  📊 NEUTRAL STRATEGIES  (10 found, top 25 shown by return)

  Strategy      Bias     Expiry       DTE  Legs                                      ...  Ann Return
  Iron Condor   Neutral  27 Jun 2025  19d  Buy 90000P/Sell 95000P | Sell 115000C/... ...  18.4%
  ...

Configuration
ConstantDefaultDescriptionMIN_ANNUAL_RET0.04Minimum annualized return to show a strategyMAX_RESULTS25Max rows shown per strategy groupSCAN_INTERVAL5Minutes between scans

Project Structure
derive-options-engine/
├── derive_engine.py   # main engine
└── README.md

Risk Warning

Short Strangle has theoretically unlimited downside. Size positions carefully and use appropriate collateral.
All output is informational only. Prices are sampled at scan time — fills are not guaranteed.
This project does not constitute financial advice. Options trading involves significant risk of loss. Always do your own research before trading.
