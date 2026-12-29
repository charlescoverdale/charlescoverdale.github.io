---
layout: single
title: "Research"
permalink: /publications/
author_profile: true
---

## Research

**Coverdale, C.** (2026). [*Comparing Theoretical and Observed AI Exposure: Evidence from the Anthropic Economic Index for the United Kingdom*](/publications/uk-ai-exposure/). Working paper, December 2026. \[[PDF](/files/coverdale_uk_ai_exposure_2026.pdf)\] \[[data package](https://github.com/charlescoverdale/aieconindex)\]

Sets what Claude is used for in the United Kingdom, from the Anthropic Economic Index, against the theoretical AI exposure score of Felten, Raj, and Seamans (2023). Across 22 major occupational groups the rank correlation for 2025 is 0.75 (bootstrap 95% interval 0.40 to 0.92). Most of that is the split between office and manual work, which a plain yes/no label shows as well, and the score does not rank the office groups. The data show what conversations are about, not who is asking. This version corrects an earlier one that reported 0.52 from one week of data; with its errors corrected, that week gives 0.40.

## Software papers

**Coverdale, C.** (2026). [*climatekit: Unified Climate Indices for Temperature, Precipitation, and Drought in R*](/publications/climatekit/). Working paper, December 2026, describing development version 0.2.4.9000. \[[PDF](/files/coverdale_climatekit_2026.pdf)\] \[[slides](/files/coverdale_climatekit_slides_2026.pdf)\] \[[code](https://github.com/charlescoverdale/climatekit)\] \[[CRAN](https://CRAN.R-project.org/package=climatekit)\]

Computes climate indices from daily weather observations: all 27 ETCCDI core indices, heatwave measures including the Excess Heat Factor, the SPI and SPEI drought indices, and viticultural and thermal-comfort indices. All 54 index functions share one interface and return tidy tables.

**Coverdale, C.** (2026). [*mpshock: An R Package for Cross-Country Monetary Policy Shock Analysis*](/publications/mpshock/). Working paper, December 2026, describing development version 0.1.2.9000. \[[PDF](/files/coverdale_mpshock_2026.pdf)\] \[[slides](/files/coverdale_mpshock_slides_2026.pdf)\] \[[code](https://github.com/charlescoverdale/mpshock)\] \[[CRAN](https://CRAN.R-project.org/package=mpshock)\]

Bundles thirteen identified monetary policy shock and stance series for the United States, United Kingdom, and Australia. Each loads in one call with its source, DOI, and licence. On a common US sample, four identified shocks correlate at 0.47 to 0.81.

**Coverdale, C.** (2026). [*inequality: Inequality Measurement, Decomposition, and Poverty Analysis in R*](/publications/inequality/). Working paper, December 2026, describing development version 0.2.2.9000. \[[PDF](/files/coverdale_inequality_2026.pdf)\] \[[slides](/files/coverdale_inequality_slides_2026.pdf)\] \[[code](https://github.com/charlescoverdale/inequality)\] \[[CRAN](https://CRAN.R-project.org/package=inequality)\]

The standard inequality indices, the split between and within groups, and poverty measures behind one interface. Every measure takes survey weights, and the paper tests how often the confidence intervals hold the true value.

**Coverdale, C.** (2026). [*ivcheck: Tests for Instrumental Variable Validity in R*](/publications/ivcheck/). Working paper, December 2026, describing version 0.1.4. \[[PDF](/files/coverdale_ivcheck_2026.pdf)\] \[[slides](/files/coverdale_ivcheck_slides_2026.pdf)\] \[[code](https://github.com/charlescoverdale/ivcheck)\] \[[CRAN](https://CRAN.R-project.org/package=ivcheck)\]

Three falsification tests of the assumptions behind IV estimates of local average treatment effects (Kitagawa 2015; the inequalities of Mourifié and Wan 2017; Frandsen, Lefgren, and Leslie 2023), run on a fitted fixest or ivreg model with one call.

**Coverdale, C.** (2026). [*nowcast: Economic Nowcasting with Bridge Equations and Pseudo-Real-Time Evaluation in R*](/publications/nowcast/). Working paper, December 2026, describing development version 0.1.1.9000. \[[PDF](/files/coverdale_nowcast_2026.pdf)\] \[[slides](/files/coverdale_nowcast_slides_2026.pdf)\] \[[code](https://github.com/charlescoverdale/nowcast)\] \[[CRAN](https://CRAN.R-project.org/package=nowcast)\]

Estimates quarterly GDP growth before it is published, with bridge equations fitted to monthly indicators, and backtests the result. For US GDP growth from 2012 to 2025, a four-indicator equation follows the collapse and rebound of 2020 far better than the historical mean. In ordinary quarters it is barely better, and no better when it uses only the figures known at the time.
