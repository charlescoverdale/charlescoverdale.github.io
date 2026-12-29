---
title: "climatekit: Unified Climate Indices for Temperature, Precipitation, and Drought in R"
collection: publications
permalink: /publications/climatekit/
date: 2026-12-29
order: 2
authors:
  - "Coverdale, Charles"
keywords: "climate indices; ETCCDI; drought; precipitation; temperature; R"
excerpt: "Computes climate indices from daily station observations: all 27 ETCCDI core indices (with the in-base bootstrap for the percentile indices), the ET-SCI heatwave family and the Excess Heat Factor, the SPI and SPEI drought indices, potential evapotranspiration, and viticultural and thermal-comfort indices. All 47 index functions share one interface and return tidy tables, and one rule decides when a month or year has too many missing days to be given a value. A case study on the 1950 to 2024 New York Central Park record illustrates the temperature, precipitation, drought, and heatwave indices."
paperurl: "https://charlescoverdale.github.io/files/coverdale_climatekit_2026.pdf"
slidesurl: "https://charlescoverdale.github.io/files/coverdale_climatekit_slides_2026.pdf"
citation: "Coverdale, C. (2026). climatekit: Unified Climate Indices for Temperature, Precipitation, and Drought in R. Working paper."
---

## Abstract

Computes climate indices from daily station observations: all 27 ETCCDI core indices (with the in-base bootstrap for the percentile indices), the ET-SCI heatwave family and the Excess Heat Factor, the SPI and SPEI drought indices, potential evapotranspiration, and viticultural and thermal-comfort indices. All 47 index functions share one interface and return tidy tables, and one rule decides when a month or year has too many missing days to be given a value. A case study on the 1950 to 2024 New York Central Park record illustrates the temperature, precipitation, drought, and heatwave indices.

This version (revised 29 December 2026) describes development version 0.2.4.9000, which is on GitHub. It corrects errors in the CRAN release, 0.2.4, and in the earlier papers: gaps in a record were not handled as described, the heatwave functions called ET-SCI indices counted warm spells in winter too, the Huglin index used a sloping day-length correction in place of the published steps, and several statements were wrong or could not be traced to a source (see the corrections at the end of the paper). It also leaves out seven functions that followed no published definition: a fire-danger proxy, five for cold waves and one for warm spells.

[Source (Rmd)](https://github.com/charlescoverdale/climatekit/blob/main/paper/rj_submit/climatekit.Rmd) | [Code](https://github.com/charlescoverdale/climatekit) | [CRAN](https://CRAN.R-project.org/package=climatekit)
