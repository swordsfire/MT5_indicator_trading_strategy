The project is developed on the MT5 (MetaTrader 5) trading platform. It combines Moving Average (MA) and Parabolic SAR indicators with advanced risk management techniques.

The strategy initially analyzes correlations and directional relationships between USD currency pairs, such as EUR/USD, GBP/USD, AUD/USD, USD/JPY, and USD/CHF. For example, if USD/JPY and USD/CHF are both rising simultaneously, it indicates potential USD strength, which could negatively impact EUR/USD, GBP/USD, and AUD/USD. Based on this relationship, the strategy looks for short-selling opportunities in these pairs. The opposite logic applies when USD/JPY and USD/CHF are falling.

For trade confirmation, the strategy incorporates multiple layers of filters, including Moving Average crossovers, the Parabolic SAR indicator and an analysis of the speed of price movements. It also implements advanced risk management features, such as trailing stop-losses and restrictions on opening multiple simultaneous trades using the same strategy.

Additionally, the project tracks various trading performance metrics and statistics to evaluate and compare the performance of each strategy.

The Strategy Tester report is also attached, along with the following input parameters:

**Strategy Parameters:**
- Timeframe: M5 (5 minutes)
- Fast MA: 49
- Slow MA: 323
- Fixed Stop-Loss: 200 points (20 pips)
- Trailing Stop-Loss Trigger: 160 points (16 pips)
- Trailing Stop-Loss Distance: 95 points (9.5 pips)
- Lookback Bar Period: 5

**Backtesting Parameters:**
- Trading Pair: GBPUSD
- Initial Deposit: $10,000
- Leverage: 1:100
- Backtesting period - M5 (2018.03.01 - 2025.10.30)
