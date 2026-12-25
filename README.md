# Five year valuation model

## Visual analysis

![Scenario analysis](scenario-chart.svg)

Revenue index 100. Five-year cash flow and terminal value under the assumptions in valuation.py.

[Calculation code](valuation.py)


A Python model for a five year cash flow proxy and terminal value. Revenue starts at 100 index units. The scenarios vary growth, cash margin, discount rate and terminal growth.

## Run
Run python3 valuation.py. The output is a present value index for bear, base and bull cases.

## Interpretation
The terminal value is sensitive to the spread between discount and growth rates. The base cash margin is drawn from Shopify FY2025 reporting. Other assumptions are illustrative. A formal equity valuation requires cash flow adjustments and an enterprise to equity bridge.

## Source
[Shopify FY2025 results](https://www.shopify.com/news/shopify-q4-2025-financial-results).

## Research interpretation

**Working view.** Terminal assumptions can dominate a five-year cash-flow valuation, so a scenario range needs a driver bridge.

**Evidence and calculation.** With 17% margin, 12% growth and 2.5% terminal growth fixed, changing the discount rate from 12% to 10% raises the index from 268.4 to 344.0; 14% lowers it to 219.3.

**Counterargument.** Constant margins and growth omit reinvestment and dilution. The index is not a share price.

**Decision and monitoring.** Rebuild cash flows and the equity bridge before comparing any result with a market price.
