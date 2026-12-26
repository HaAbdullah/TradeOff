# TradeOff
A Portfolio Decision Replay Engine
TradeOff takes your real trades and replays the same time period to show what would have happened to your portfolio if you had made different choices, and which decisions mattered most.

## Problem

Every investor wonders how they would've performed over the year if they chose differently on a singular stock pick. 
Changing one past trade also changes the cash and shares available for later trades, which makes the effect hard to work out by hand. Each trade compounds, resulting in an exponential number of computations needed to track performance

## Objective

With TradeOff, I aim to make the impact of your decisions clear by making each alternate reality a thread you can follow. 
Given a user's trades over a time period, replay the portfolio with different choices at each decision, compare the results to what actually happened, and rank the decisions by how much they changed the outcome.

## v1.0 Launch

Scope: US-listed stocks and ETFs clear counterfactual scenario tracking with capital redeployment

### Data

- [ ] **Trade import:** Upload a broker CSV with columns detected automatically, or enter trades by hand.
- [ ] **Portfolio reconstruction:** Rebuild daily cash, positions, and profit and loss (P&L) from the trades, including stock splits and dividends. The result should match the broker's statement.
- [ ] **Decision journal:** Tag each trade with the reason for it and the event behind it (the catalyst), such as a congressional hearing.

### Scenarios

- [ ] **Counterfactual scenarios:** At each decision, choose an alternative: do nothing, do the opposite, or change the position size.
- [ ] **Capital redeployment:** Reinvest the cash from an alternate scenario into other stocks or a set strategy, such as buy and hold, dollar-cost averaging, or an index fund. Strategies only use information available on that date, to avoid look-ahead bias.
- [ ] **Scenario engine:** A C++ engine on AWS that runs combinations of decisions in parallel, reuses shared history, and samples when there are too many to run.

### Analysis

- [ ] **Decision attribution:** Rank decisions by how much each one changed the final result, accounting for how decisions affect each other (Shapley values).
- [ ] **Alpha and beta:** Compare against a benchmark such as the S&P 500, and separate the return that came from the market (beta) from the return that did not (alpha).
- [ ] **Risk metrics:** Show volatility, maximum drawdown, and Sharpe ratio for every scenario, not only the return.
- [ ] **Transaction costs:** Include commissions, the bid-ask spread, and estimated slippage in every simulated trade.
- [ ] **Outcome bias check:** Compare each decision with how the stock moved after similar past events (an event study), so a good result is not automatically treated as a good decision.

### Interface

- [ ] **Timeline replay and review:** Play the portfolio through time, show the scenarios branching at each decision, and end with a summary of the decisions that helped, hurt, or made little difference.
- [ ] **3D layered UI:** First of its kind that layers different counterfactual scenarios 🌠

## Future Releases

- [ ] **Institutional execution comparison:** Rerun the same trades with the speed, fees, and capital of a large trading firm such as Citadel Securities or Hudson River Trading, and compare the results with a retail investor's.
- [ ] **Behavioral bias detection:** Find patterns in the user's trades that match known biases, such as the sunk cost fallacy (holding or adding to a losing position because of money already spent) and the disposition effect (selling winners too early and holding losers too long).

i really hope this works, would be reallyyyyy cool
