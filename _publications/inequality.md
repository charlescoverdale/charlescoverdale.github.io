---
title: "inequality: Inequality Measurement, Decomposition, and Poverty Analysis in R"
collection: publications
permalink: /publications/inequality/
date: 2026-12-29
order: 4
authors:
  - "Coverdale, Charles"
keywords: "inequality; Gini coefficient; poverty measurement; decomposition; survey weights; R"
excerpt: "Measures how unequal a set of incomes is, with the standard indices (Gini, Theil, Atkinson, Palma, income shares, percentile ratios), splits inequality between and within groups, and computes the poverty headcount, gap and severity. Every measure takes survey weights. Confidence intervals follow the method that Davidson (2009) recommends for the Gini, and the paper reports how often they hold the true value in simulated samples."
paperurl: "https://charlescoverdale.github.io/files/coverdale_inequality_2026.pdf"
slidesurl: "https://charlescoverdale.github.io/files/coverdale_inequality_slides_2026.pdf"
citation: "Coverdale, C. (2026). inequality: Inequality Measurement, Decomposition, and Poverty Analysis in R. Working paper."
---

## Abstract

Measures how unequal a set of incomes is, with the standard indices (Gini, Theil, Atkinson, Palma, income shares, percentile ratios), splits inequality between and within groups, and computes the poverty headcount, gap and severity. Every measure takes survey weights. Confidence intervals follow the method that Davidson (2009) recommends for the Gini, and the paper reports how often they hold the true value in simulated samples.

This version (revised 29 December 2026) describes development version 0.2.2.9000, which is on GitHub. It has fewer functions than the CRAN release, 0.2.2, and more reliable confidence intervals: with 50 lognormal incomes, the 95% interval for the Gini held the true value 94% of the time in simulations, where the percentile bootstrap used before held it 84% of the time. Earlier versions of this paper covered measures that the package no longer has, and contained some wrong statements. Two of them stood until 29 December: that the order of two example populations reverses at a high aversion to inequality, and that survey weights make little difference to the intervals. They also did not say that the interval for the Atkinson index can fail at an aversion of 2 when very low incomes are common. The end of the paper lists every change.

[Source (Rmd)](https://github.com/charlescoverdale/inequality/blob/main/paper/rj_submit/inequality.Rmd) | [Code](https://github.com/charlescoverdale/inequality) | [CRAN](https://CRAN.R-project.org/package=inequality)
