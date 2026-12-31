---
title: "nowcast: Economic Nowcasting with Bridge Equations and Pseudo-Real-Time Evaluation in R"
collection: publications
permalink: /publications/nowcast/
date: 2026-12-31
order: 6
authors:
  - "Coverdale, Charles"
keywords: "nowcasting; bridge equations; GDP; mixed-frequency data; forecast evaluation; R"
excerpt: "Estimates quarterly GDP growth before it is published, using bridge equations fitted to monthly indicators that arrive sooner. Aligns series of different frequencies, returns a nowcast with a prediction interval, backtests it over expanding or rolling windows, and compares two specifications with the Diebold-Mariano test. For US GDP growth from 2012 to 2025, a four-indicator equation follows the collapse and rebound of 2020 far better than the historical mean. In ordinary quarters it is barely better, and no better when it uses only the figures known at the time."
paperurl: "https://charlescoverdale.github.io/files/coverdale_nowcast_2026.pdf"
slidesurl: "https://charlescoverdale.github.io/files/coverdale_nowcast_slides_2026.pdf"
citation: "Coverdale, C. (2026). nowcast: Economic Nowcasting with Bridge Equations and Pseudo-Real-Time Evaluation in R. Working paper."
---

## Abstract

Estimates quarterly GDP growth before it is published, using bridge equations fitted to monthly indicators that arrive sooner. Aligns series of different frequencies, returns a nowcast with a prediction interval, backtests it over expanding or rolling windows, and compares two specifications with the Diebold-Mariano test. For US GDP growth from 2012 to 2025, a four-indicator equation follows the collapse and rebound of 2020 far better than the historical mean. In ordinary quarters it is barely better, and no better when it uses only the figures known at the time.

This version (revised 31 December 2026) describes development version 0.1.1.9000, which is on GitHub and corrects errors in the CRAN release, 0.1.1. It replaces the paper of April 2026, which was withdrawn on 5 December. That version averaged monthly growth rates, where GDP growth compares quarterly averages, and it did not say that nearly all of the model's advantage comes from 2020. The version of 28 December said "real-time evaluation" in its title, but tested the model on revised data only. The paper now also has a test on the figures known at each date, and says what growth turned out to be in the quarter it nowcasts (see the corrections at the end of the paper).

[Source (Rmd)](https://github.com/charlescoverdale/nowcast/blob/main/paper/rj_submit/nowcast.Rmd) | [Code](https://github.com/charlescoverdale/nowcast) | [CRAN](https://CRAN.R-project.org/package=nowcast)
