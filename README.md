
<!-- README.md is generated from README.Rmd. Please edit that file -->

# yahoofinancer

<!-- badges: start -->

[![CRAN
status](https://www.r-pkg.org/badges/version/yahoofinancer)](https://CRAN.R-project.org/package=yahoofinancer)
[![R-CMD-check](https://github.com/rsquaredacademy/yahoofinancer/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/rsquaredacademy/yahoofinancer/actions/workflows/R-CMD-check.yaml)
[![Codecov test
coverage](https://codecov.io/gh/rsquaredacademy/yahoofinancer/branch/develop/graph/badge.svg)](https://app.codecov.io/gh/rsquaredacademy/yahoofinancer?branch=develop)
<!-- badges: end -->

yahoofinancer fetches share prices, live quotes, financial statements
and exchange rates from Yahoo Finance as tidy tables for market
analysts.

## Installation

``` r
# Release version from CRAN
install.packages("yahoofinancer")

# Development version from GitHub
# install.packages("pak")
pak::pak("rsquaredacademy/yahoofinancer")
```

## Quick example

### Prices for several companies

How did two holdings move over the same three weeks?

``` r
prices <- yf_download_prices(c("AAPL", "MSFT"),
                             start = "2025-11-03", end = "2025-11-28")

prices[prices$date %in% range(prices$date),
       c("symbol", "date", "close", "volume")]
#> # A tibble: 4 × 4
#>   symbol date                close   volume
#>   <chr>  <dttm>              <dbl>    <dbl>
#> 1 AAPL   2025-11-03 14:30:00  269. 50194600
#> 2 AAPL   2025-11-26 14:30:00  278. 33431400
#> 3 MSFT   2025-11-03 14:30:00  517. 22374700
#> 4 MSFT   2025-11-26 14:30:00  486. 25709100
```

Each row is one company on one trading day. Close is the last price of
the day; volume is the number of shares traded.

``` r
library(ggplot2)

ggplot(prices, aes(date, close, colour = symbol)) +
  geom_line(linewidth = 0.8) +
  labs(x = NULL, y = "Closing price (USD)", colour = NULL) +
  theme_minimal()
```

<img src="man/figures/README-prices-plot-1.png" alt="Line chart of daily closing prices from 3 to 26 November 2025. Apple's line rises from about 269 to 278 dollars. Microsoft's line falls from 517 dollars, dips to about 472 in the third week, then recovers to 486." width="100%" />

- Apple’s close rose from 269 to 278 dollars.
- Microsoft’s fell from 517 to 486, after a dip in the third week.

### A live quote

What is Apple’s latest price next to its yearly range?

``` r
aapl <- Ticker$new("AAPL")

aapl$regular_market_price
#> [1] 358.54
aapl$fifty_two_week_high
#> [1] 360.83
aapl$fifty_two_week_low
#> [1] 243.42
```

The regular market price is the last price in the trading session. The
52-week high and low are the highest and lowest prices of the past year.

At 358.54 dollars, Apple sits slightly below its 52-week high of 360.83
and well above its low of 243.42.

### Annual financial statements

How much did each company earn in its latest year?

``` r
income <- yf_get_financials(c("AAPL", "MSFT"),
                            statement_type = "income",
                            frequency = "annual")

latest <- income[income$date >= "2026-01-01",
                 c("symbol", "date", "total_revenue", "net_income")]
latest
#> # A tibble: 2 × 4
#>   symbol date       total_revenue   net_income
#>   <chr>  <date>             <dbl>        <dbl>
#> 1 AAPL   2026-09-30  478834000000 132175000000
#> 2 MSFT   2026-06-30  331839000000 133749000000
```

Total revenue is all the sales in the year; net income is what remains
after costs, interest and tax.

- Apple’s latest year, ended 30 September 2026, shows 478.8 billion
  dollars of revenue and 132.2 billion of net income.
- Microsoft closed its books on 30 June 2026 with 331.8 billion of
  revenue and 133.7 billion of net income.

The two companies report on different fiscal calendars.

### Exchange rates

What does a dollar invoice cost a UK business?

``` r
rates <- currency_converter("GBP", "USD", "2025-11-24", "2025-11-28")

gbp_usd <- round(tail(rates$close, 1), 4)

gbp_usd
#> [1] 1.3241
round(10000 / gbp_usd)
#> [1] 7552
```

The exchange rate is the number of dollars one pound buys.

A UK buyer of a 10,000-dollar supply order pays about 7,552 pounds at
1.3241 dollars to the pound.

Prices fetched on 29 November 2026.

## Learn more

- [Documentation site](https://yahoofinancer.rsquaredacademy.com)
- Guides:
  - [Your First Stock Analysis with
    yahoofinancer](https://yahoofinancer.rsquaredacademy.com/articles/first-stock-analysis.html)
  - [Comparing a Portfolio of
    Stocks](https://yahoofinancer.rsquaredacademy.com/articles/comparing-portfolios.html)
  - [Currency Conversion and Forex
    Data](https://yahoofinancer.rsquaredacademy.com/articles/currency-conversion.html)
  - [Fundamental Analysis and Stock
    Screening](https://yahoofinancer.rsquaredacademy.com/articles/fundamental-screening.html)
  - [Building a Live Market Dashboard with
    Shiny](https://yahoofinancer.rsquaredacademy.com/articles/shiny-dashboard.html)
  - [Related-Symbol Recommendations and Technical
    Insights](https://yahoofinancer.rsquaredacademy.com/articles/analyst-sentiment.html)
  - [Event Study: Earnings Announcements and Price
    Reactions](https://yahoofinancer.rsquaredacademy.com/articles/event-study.html)
  - [yahoofinancer Cookbook: 15 Practical
    Recipes](https://yahoofinancer.rsquaredacademy.com/articles/cookbook.html)
- [NEWS](https://yahoofinancer.rsquaredacademy.com/news/index.html)

## Getting help and contributing

**Help:** open an
[issue](https://github.com/rsquaredacademy/yahoofinancer/issues) with a
minimal reproducible example, built with
[reprex](https://reprex.tidyverse.org/).

**Contributing:** read the [contributing
guide](https://github.com/rsquaredacademy/yahoofinancer/blob/develop/.github/CONTRIBUTING.md).

**Code of Conduct:** Please note that the yahoofinancer project is
released with a [Contributor Code of
Conduct](https://yahoofinancer.rsquaredacademy.com/CODE_OF_CONDUCT.html).
By contributing to this project, you agree to abide by its terms.

**Citation:** run `citation("yahoofinancer")`. The [authors
page](https://yahoofinancer.rsquaredacademy.com/authors.html) lists the
package authors.

## Legal disclaimer

Yahoo!, Y!Finance, and Yahoo! finance are registered trademarks of
Yahoo, Inc. yahoofinancer is not affiliated, endorsed or vetted by
Yahoo, Inc. It uses Yahoo’s publicly available API for research and
education. Yahoo’s terms of use apply to the data.

<div data-rsa-signup="" data-site="yahoofinancer.rsquaredacademy.com"
data-privacy-url="https://www.rsquaredacademy.com/privacy-policy.html">

</div>
