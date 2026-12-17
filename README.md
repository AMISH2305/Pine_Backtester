# Pine Script backtester

I built a Python engine that parses Pine Script v5 and v6, executes strategies one bar at a time and exports the resulting trades. I licensed the engine to PickMyTrade. This repository documents one execution rule with synthetic data. The implementation is private.

## Which exit happens first?

Suppose a strategy buys at **100** and places two exit orders. It takes profit at **105** or stops out at **95**. The next five-minute bar reaches a high of 110 and a low of 90.

Both orders could have triggered. The bar tells us the extremes, but it leaves out the order in which prices reached them. Checking the target first every time would turn both A and B into winners.

![Three simulated exits. Opening at 102 leads to a target fill at 105. Opening at 98 gives a stop fill at 95. Opening at 90 gaps through the stop and fills at 90.](exit-prices.svg)

### Three runs through the engine

I held the strategy, entry, size, timestamps, high, low, close and volume constant. I changed only the opening price of the third bar. The results below come from the engine’s trade exports.

| Synthetic input | Open | First applicable rule | Exit | Change in points |
| --- | ---: | --- | ---: | ---: |
| [A](examples/A.csv) | 102 | High is 8 points away, low is 12. Simulate the high first. | **105** | +5 |
| [B](examples/B.csv) | 98 | Low is 8 points away, high is 12. Simulate the low first. | **95** | −5 |
| [C](examples/C.csv) | 90 | The opening price has already crossed the active stop. | **90** | −10 |

[Compare the three trade summaries](examples/results.csv)

### Why the order of checks matters

1. **Check the open.** For this existing long position, a bar opening below the active stop fills at the opening price. Returning 95 in case C would understate the simulated loss by five points.
2. **Choose a path.** With only open, high, low and close available, the simulator assumes the price visits the nearer extreme first. It uses the low first for an equal-distance tie.
3. **Resolve one exit.** For these single-position examples, the first eligible order closes the trade. The other order can no longer close that position.

The price path is an assumption. The summary alone cannot establish the actual sequence of trades or an obtainable live fill.

## How to check the examples

Each CSV has four consecutive five-minute bars in UTC. All inputs are synthetic.

| Time | Event |
| --- | --- |
| 14:00 | Submit a market buy for one unit at the end of the first bar. |
| 14:05 | Enter at 100. At the close, place a stop at 95 and a limit at 105. |
| 14:10 | Resolve the two active exits against the test bar. |
| 14:15 | Confirm that the position stays closed. |

To compare another simulator, use next-bar market fills, zero slippage, one unit and no lower-timeframe feed. Compare the exit timestamp and price with [results.csv](examples/results.csv). “Points” means exit price minus entry price, before any contract multiplier or fees.

## Inside the engine

I use Lark to parse the strategy into a syntax tree. The interpreter maintains series history and evaluates the strategy bar by bar. A separate broker emulator handles pending orders, fills and position changes. Separating these steps lets me investigate whether a mismatch started with the signal or with order execution.

[More projects by Amish Nair](https://github.com/AMISH2305)
