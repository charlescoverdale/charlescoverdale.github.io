---
layout: single
title: "R packages"
permalink: /packages/
author_profile: true
---

<style>
/* Desktop: fixed column widths for consistent alignment */
table { table-layout: fixed; width: 100%; }
table th:nth-child(1), table td:nth-child(1) { width: 22%; }
table th:nth-child(2), table td:nth-child(2) { width: 58%; }
table th:nth-child(3), table td:nth-child(3) { width: 20%; }

/* Mobile: let tables scroll horizontally */
@media screen and (max-width: 600px) {
  table { table-layout: auto; display: block; overflow-x: auto; white-space: nowrap; }
}
</style>

I've been an R developer for a decade and have 30 packages for economics and data analysis on CRAN. Source for all of them is on [GitHub](https://github.com/charlescoverdale).

**The GitHub versions are ahead of CRAN for now.** They hold corrections and new functions that the CRAN releases do not have yet, and new CRAN releases are planned for early 2027. Until then, please install from GitHub, for example `remotes::install_github("charlescoverdale/ons")`. This page describes the GitHub versions.

Featured articles
======

- [The UK economy in five charts](https://charlescoverdale.github.io/ons/articles/economy.html)
- [UK interest rates in five charts](https://charlescoverdale.github.io/boe/articles/uk-rates.html)
- [Bills, debt and network returns in five charts](https://charlescoverdale.github.io/readofgem/articles/bills-and-returns.html)
- [The US economy in five charts](https://charlescoverdale.github.io/fred/articles/economy.html)
- [The US coast in five charts](https://charlescoverdale.github.io/readnoaa/articles/coast.html)
- [A warming world in five weather stations](https://charlescoverdale.github.io/climatekit/articles/stations.html)

UK data access
======

| Package | Description | Link |
|---|---|---|
| [`ons`](https://github.com/charlescoverdale/ons) | Office for National Statistics data | [CRAN](https://cran.r-project.org/package=ons) |
| [`boe`](https://github.com/charlescoverdale/boe) | Bank of England statistical database | [CRAN](https://cran.r-project.org/package=boe) |
| [`hmrc`](https://github.com/charlescoverdale/hmrc) | HM Revenue and Customs tax statistics | [CRAN](https://cran.r-project.org/package=hmrc) |
| [`obr`](https://github.com/charlescoverdale/obr) | Office for Budget Responsibility forecasts | [CRAN](https://cran.r-project.org/package=obr) |
| [`ukhousing`](https://github.com/charlescoverdale/ukhousing) | UK house prices, sales, rents and planning data | [CRAN](https://cran.r-project.org/package=ukhousing) |
| [`readofgem`](https://github.com/charlescoverdale/readofgem) | Ofgem energy price cap, household debt and network returns (not yet on CRAN) | [Site](https://charlescoverdale.github.io/readofgem/) |

International data access
======

| Package | Description | Link |
|---|---|---|
| [`fred`](https://github.com/charlescoverdale/fred) | Federal Reserve Economic Data | [CRAN](https://cran.r-project.org/package=fred) |
| [`readnoaa`](https://github.com/charlescoverdale/readnoaa) | NOAA climate data (and tides, on GitHub only for now) | [CRAN](https://cran.r-project.org/package=readnoaa) |
| [`readecb`](https://github.com/charlescoverdale/readecb) | European Central Bank Data Portal | [CRAN](https://cran.r-project.org/package=readecb) |
| [`readaec`](https://github.com/charlescoverdale/readaec) | Australian Electoral Commission data | [CRAN](https://cran.r-project.org/package=readaec) |
| [`ato`](https://github.com/charlescoverdale/ato) | Australian Taxation Office tax statistics | [CRAN](https://cran.r-project.org/package=ato) |
| [`aemo`](https://github.com/charlescoverdale/aemo) | Australian electricity prices, demand and generators (AEMO) | [CRAN](https://cran.r-project.org/package=aemo) |
| [`cer`](https://github.com/charlescoverdale/cer) | Australian carbon credits, Safeguard Mechanism and emissions (Clean Energy Regulator) | [CRAN](https://cran.r-project.org/package=cer) |
| [`readoecd`](https://github.com/charlescoverdale/readoecd) | OECD statistics | [CRAN](https://cran.r-project.org/package=readoecd) |
| [`readimf`](https://github.com/charlescoverdale/readimf) | International Monetary Fund data (World Economic Outlook, prices) | [CRAN](https://cran.r-project.org/package=readimf) |
| [`comtrade`](https://github.com/charlescoverdale/comtrade) | UN Comtrade international trade flows | [CRAN](https://cran.r-project.org/package=comtrade) |
| [`carbondata`](https://github.com/charlescoverdale/carbondata) | Carbon market data (EU, UK, RGGI and California) | [CRAN](https://cran.r-project.org/package=carbondata) |
| [`aieconindex`](https://github.com/charlescoverdale/aieconindex) | Anthropic Economic Index (Claude usage by occupation and task) | [CRAN](https://cran.r-project.org/package=aieconindex) |

Applied analysis
======

| Package | Description | Link |
|---|---|---|
| [`nowcast`](https://github.com/charlescoverdale/nowcast) | Economic nowcasting, bridge equations | [CRAN](https://cran.r-project.org/package=nowcast) |
| [`inflationkit`](https://github.com/charlescoverdale/inflationkit) | CPI decomposition, core measures, Phillips curve | [CRAN](https://cran.r-project.org/package=inflationkit) |
| [`inflateR`](https://github.com/charlescoverdale/inflateR) | Old prices in today's money, for 13 currencies | [CRAN](https://cran.r-project.org/package=inflateR) |
| [`mpshock`](https://github.com/charlescoverdale/mpshock) | Monetary policy shock series (US, UK, Australia) | [CRAN](https://cran.r-project.org/package=mpshock) |
| [`yieldcurves`](https://github.com/charlescoverdale/yieldcurves) | Yield curve fitting, carry, PCA, duration | [CRAN](https://cran.r-project.org/package=yieldcurves) |
| [`debtkit`](https://github.com/charlescoverdale/debtkit) | Debt sustainability analysis | [CRAN](https://cran.r-project.org/package=debtkit) |
| [`greenbook`](https://github.com/charlescoverdale/greenbook) | Cost-benefit analysis under HM Treasury's Green Book | [CRAN](https://cran.r-project.org/package=greenbook) |
| [`magentabook`](https://github.com/charlescoverdale/magentabook) | Sample size and value for money for policy evaluation | [CRAN](https://cran.r-project.org/package=magentabook) |
| [`climatekit`](https://github.com/charlescoverdale/climatekit) | 54 climate indices from daily weather | [CRAN](https://cran.r-project.org/package=climatekit) |
| [`inequality`](https://github.com/charlescoverdale/inequality) | Inequality measurement, decomposition, poverty | [CRAN](https://cran.r-project.org/package=inequality) |
| [`predictset`](https://github.com/charlescoverdale/predictset) | Conformal prediction intervals | [CRAN](https://cran.r-project.org/package=predictset) |
| [`ivcheck`](https://github.com/charlescoverdale/ivcheck) | Instrumental variable validity tests (Kitagawa, Mourifie-Wan, FLL) | [CRAN](https://cran.r-project.org/package=ivcheck) |
| [`evaluatellm`](https://github.com/charlescoverdale/evaluatellm) | Statistical inference for language model evaluations | [CRAN](https://cran.r-project.org/package=evaluatellm) |
