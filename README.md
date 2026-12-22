# Ozempic Event Study

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/abzsinette/ozempic-event-study/blob/main/ozempic_event_study.ipynb)
![Python](https://img.shields.io/badge/Python-3-blue)
![Method](https://img.shields.io/badge/Method-Event%20Study-lightgrey)

An event study of how US food and drink stocks reacted to Walmart's October 2023 comments on weight-loss drugs (GLP-1 agonists such as Ozempic and Wegovy).

## Summary

On 4 October 2023, Walmart's US CEO said that shoppers taking GLP-1 drugs buy slightly less food. Using a market-model event study, I find that **Mondelez fell about 6.9% more than expected over the following five trading days (t = -3.14)**, a statistically significant abnormal return. Hershey and PepsiCo also moved down but not significantly, while the two largest GLP-1 drug makers, Novo Nordisk and Eli Lilly, moved up. The pattern is consistent with the hypothesis, but one event and five stocks do not prove it.

## Motivation

This project grew out of my published article *"Crisps Out Yogurts In. What Ozempic Reveals About Consumers' Choice"* (Global Strategy Review, 2026), which argues that GLP-1 drugs are changing what consumers buy. The article is qualitative. This project asks a measurable question: **did financial markets price in this shift when the news came out?**

## Research question and hypothesis

- **Question:** Did snack and drink stocks earn abnormal returns after Walmart's 4 October 2023 comments?
- **Hypothesis:** Because Walmart said GLP-1 users buy less food, snack and drink stocks should fall more than the market after 4 October 2023.

## The event

| Date | What happened | Source |
|---|---|---|
| 4 Oct 2023 | Walmart's US CEO says GLP-1 users show a "slight pullback in overall basket" | Bloomberg, NBC News |
| 5 Oct 2023 | S&P 500 -0.13%, consumer staples the worst sector (-2.07%) | Reuters |
| 6 Oct 2023 | Selloff in food, drink and candy stocks linked to Walmart's comments by analysts | Fortune |

## Data

- **Source:** Yahoo Finance, downloaded with `yfinance` (adjusted daily closing prices, 2023).
- **Stocks:** Mondelez (MDLZ), Hershey (HSY), PepsiCo (PEP) as consumer exposure; Novo Nordisk (NVO) and Eli Lilly (LLY) as GLP-1 drug makers.
- **Market benchmark:** S&P 500 (`^GSPC`).
- **Returns:** simple daily percentage changes.

## Methodology

Standard event-study framework (MacKinlay, 1997).

1. **Estimation window:** the 120 trading days before the news (13 April to 3 October 2023). For each stock, fit the market model by least squares:

   $$R_{i,t} = \alpha_i + \beta_i R_{m,t} + \varepsilon_{i,t}$$

2. **Event window:** 4 to 10 October 2023 (5 trading days).
3. **Abnormal return:** actual return minus the return the market model predicts:

   $$AR_{i,t} = R_{i,t} - (\hat{\alpha}_i + \hat{\beta}_i R_{m,t})$$

4. **Cumulative abnormal return:**

   $$CAR_i = \sum_{t \in \text{event window}} AR_{i,t}$$

5. **Significance test:** $t = CAR_i \,/\, (\hat{\sigma}_i \sqrt{N})$, where $\hat{\sigma}_i$ is the standard deviation of the estimation-window residuals and $N = 5$ is the number of event days. I treat $|t| > 2$ as unlikely to be due to chance.

## Results

| Stock | Role | CAR (4-10 Oct) | t-statistic |
|---|---|---|---|
| Mondelez (MDLZ) | Snacks | **-6.93%** | **-3.14** |
| Hershey (HSY) | Snacks | -1.39% | -0.64 |
| PepsiCo (PEP) | Drinks and snacks | -2.60% | -1.41 |
| Novo Nordisk (NVO) | GLP-1 maker | +3.43% | 0.70 |
| Eli Lilly (LLY) | GLP-1 maker | +7.24% | 1.68 |

For Mondelez, the market model gives a beta of 0.40: it normally moves about 0.4% for each 1% move in the market. On 5 October, the S&P 500 fell 0.13% while Mondelez fell 5.26%, an abnormal return of about -5.2% in a single day.

## Interpretation

- **Mondelez** shows a large and statistically significant negative abnormal return, concentrated on 5 and 6 October, right after Walmart's comments.
- **Hershey and PepsiCo** move in the same direction, but their CARs are not significant. PepsiCo fell sharply on 5 October and partly recovered by 10 October, which reduces its five-day total.
- **Novo Nordisk and Eli Lilly** rose over the same window, which fits the idea that investors rotated from food to GLP-1 drugs. Neither result is significant at the |t| > 2 level.

## Limitations

- **Sector effect:** the whole consumer staples sector fell on 5 October, so part of the drop may reflect sector-wide news rather than GLP-1 drugs. A sector benchmark would address this.
- **Confounding news:** other events in the same week, such as interest-rate moves, may also have affected prices.
- **Small sample:** one event, five companies and a five-day window. The results are suggestive, not conclusive.
- **Market model:** a one-factor model ignores sector and size effects.
- **Event timing:** the exact moment the news reached investors is not known, so the window is wider than a single day.

## Possible extensions

- Add a consumer-staples benchmark to separate sector moves from company-specific moves.
- Test European food stocks such as Nestlé, Danone and Lindt, which also fell on 6 October.
- Test other GLP-1 news events and compare average reactions.
- Check how robust the results are to different window lengths.

## How to reproduce

1. Open the notebook in Google Colab with the badge at the top of this page.
2. Click **Runtime → Run all**.
3. Packages used: `yfinance`, `pandas`, `numpy`, `matplotlib`. Colab provides these packages.

## Sources

- Bloomberg, 4 Oct 2023: https://www.bloomberg.com/news/articles/2023-10-04/walmart-says-ozempic-weight-loss-drugs-causing-slight-pullback-by-shoppers
- NBC News: https://www.nbcnews.com/business/consumer/ozempic-drug-users-are-buying-less-food-walmart-says-rcna119000
- Reuters, 5 Oct 2023: https://www.reuters.com/markets/global-markets-wrapup-1-2023-10-05/
- Fortune, 6 Oct 2023: https://fortune.com/2023/10/06/ozempic-selloff-in-candy-and-beer-stocks-over-overdone/
- MacKinlay, A. C. (1997). Event Studies in Economics and Finance. *Journal of Economic Literature*, 35(1), 13-39.

## Author

Sinette Abi Zeid, BSc Economics and Management, Université Paris Cité.
