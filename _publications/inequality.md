---
title: "inequality: Inequality Measurement, Decomposition, and Poverty Analysis in R"
collection: publications
permalink: /publications/inequality/
date: 2026-12-05
order: 4
authors:
  - "Coverdale, Charles"
keywords: "inequality; Gini coefficient; poverty measurement; decomposition; survey weights; R"
excerpt: "Measures income and wealth inequality with the standard indices (Gini, S-Gini, Theil, Atkinson, Kolm, Palma, percentile ratios), decomposes it between and within groups, and computes poverty, growth-incidence, tax-progressivity, and polarisation measures. Every measure takes sampling weights, and the indices return bootstrap confidence intervals on request."
paperurl: "https://charlescoverdale.github.io/files/coverdale_inequality_2026.pdf"
slidesurl: "https://charlescoverdale.github.io/files/coverdale_inequality_slides_2026.pdf"
citation: "Coverdale, C. (2026). inequality: Inequality Measurement, Decomposition, and Poverty Analysis in R. Working paper."
---

## Abstract

Measures income and wealth inequality with the standard indices (Gini, S-Gini, Theil, Atkinson, Kolm, Palma, percentile ratios), decomposes it between and within groups, and computes poverty, growth-incidence, tax-progressivity, and polarisation measures. Every measure takes sampling weights, and the indices return bootstrap confidence intervals on request.

This version (revised 26 December 2026) describes development version 0.2.2.9000, which is on GitHub and corrects errors in the CRAN release, 0.2.2. The growth incidence curve in Figure 4 was measured at the wrong percentiles. The earlier version also said that the ranking in the case study could not reverse, and recommended the bootstrap interval for heavy-tailed incomes; both were wrong (see the corrections at the end of the paper).

[Source (Rmd)](https://github.com/charlescoverdale/inequality/blob/main/paper/rj_submit/inequality.Rmd) | [Code](https://github.com/charlescoverdale/inequality) | [CRAN](https://CRAN.R-project.org/package=inequality)
