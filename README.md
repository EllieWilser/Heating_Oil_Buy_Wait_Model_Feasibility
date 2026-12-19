# Heating Oil Buy/Wait Model Feasibility

Should a household refill its heating oil tank now, or wait for a better price?

This project combines two pieces, built in R for upstate New York:

1. **A tank calculator** that estimates how many days are left before the tank reaches its reserve level, using the K-factor method oil dealers use (heating degree days per gallon), NOAA climate normals and the National Weather Service forecast.
2. **A buy/wait classifier** that predicts whether the retail price will drop by at least 5 cents during the household's waiting window. Logistic regression, random forest and XGBoost are compared.

The models are judged in dollars, by replaying each heating season week by week against a household that simply refills when the tank reaches its reserve level.

## Results

In rural communities, it is a common belief that you can save money on heating oil by buying at the right time. These results do not support it: **timing heating oil prices is not a feasible way for homeowners to save money.**

Average savings per season compared with filling at the reserve level, for a 275 gallon tank:

| Strategy | 2 test seasons (2024-25, 2025-26) | 12 earlier seasons (walk-forward) |
|---|---|---|
| Logistic regression | $79 | $6 |
| XGBoost | $71 | $9 |
| Random forest | $48 | $1 |
| Fill early, no model | $64 | -$3 |
| **Perfect hindsight** (every price known in advance) | $93 | $35 |

Perfect hindsight is the cheapest possible set of refills under the same tank rules, so it is the most any strategy here could save.

The short test made the models look much better than they were. Over 12 seasons, the best model saved only about $9 per season, and even perfect hindsight saved about $35. Price volatility explains part of the gap: the models saved $75 to $145 in 2025-26, when prices rose sharply, but lost $32 to $87 in 2022-23, when prices were almost as volatile but ended lower. The tank calculator is the more useful half: it helps a household avoid running out or paying for small emergency deliveries.

## What's in the repo

| File | What it is |
|---|---|
| `data_prep.qmd` | Pulls the data from the APIs, builds the weekly feature table and saves it to `data/` |
| `oil_refill.qmd` | The main report: tank calculator, models, backtest and conclusions |
| `oil_refill_presentation.qmd` | Slides summarizing the project |
| `*.html` | Rendered versions. Download one and open it in a browser |
| `data/` | Cleaned data the report and slides read |

## Data sources

- [EIA Open Data API](https://www.eia.gov/opendata/): New York residential heating oil prices, NY Harbor and WTI spot prices, distillate stocks
- [NOAA NCEI](https://www.ncei.noaa.gov/): daily temperatures and 1991-2020 normals for Albany International Airport
- [National Weather Service API](https://www.weather.gov/documentation/services-web-api): 7-day forecast

## Run it yourself

You need R and [Quarto](https://quarto.org/docs/get-started/).

1. Install the packages:

   ```r
   install.packages(c("tidyverse", "tidymodels", "httr2", "jsonlite",
                      "slider", "ranger", "xgboost", "knitr", "rmarkdown"))
   ```

2. Get a free [EIA API key](https://www.eia.gov/opendata/register.php) and add it to `~/.Renviron`, then restart R:

   ```
   EIA_API_KEY=your_key_here
   ```

3. Render the data prep first, then the report:

   ```bash
   quarto render data_prep.qmd
   quarto render oil_refill.qmd
   ```

The cleaned data is included, so the report can be rendered without a key. Run `data_prep.qmd` first if you want the tank projection to use the current weather forecast.

## Limitations

The prices are weekly New York averages, not a dealer's quote. Results cover one weather station, one tank size and an assumed K-factor of 5.5.

## Author

Ellie Wilser. Originally a final project for DATA 607.
