---
title: "mpshock: An R Package for Cross-Country Monetary Policy Shock Analysis"
collection: publications
permalink: /publications/mpshock/
date: 2026-12-31
order: 3
authors:
  - "Coverdale, Charles"
keywords: "monetary policy shocks; high-frequency identification; central banks; local projections; R"
excerpt: "Bundles twelve identified monetary policy shock series and one stance series for the United States, United Kingdom, and Australia, covering narrative, high-frequency, sign-restriction, and informationally-robust identification, and one shadow rate, which measures stance. Each series loads in one call and carries its source, DOI, and licence. On a common US sample four identified shocks correlate at 0.47 to 0.81, a reason to report results under several identifications."
paperurl: "https://charlescoverdale.github.io/files/coverdale_mpshock_2026.pdf"
slidesurl: "https://charlescoverdale.github.io/files/coverdale_mpshock_slides_2026.pdf"
citation: "Coverdale, C. (2026). mpshock: An R Package for Cross-Country Monetary Policy Shock Analysis. Working paper."
---

## Abstract

Bundles twelve identified monetary policy shock series and one stance series for the United States, United Kingdom, and Australia, covering narrative, high-frequency, sign-restriction, and informationally-robust identification, and one shadow rate, which measures stance. Each series loads in one call and carries its source, DOI, and licence. On a common US sample four identified shocks correlate at 0.47 to 0.81, a reason to report results under several identifications.

This version (revised 31 December 2026) describes development version 0.1.2.9000, which is on GitHub. It corrects six series that hold errors in the CRAN release, 0.1.2: `nakamura_steinsson`, `hambur_haque_au`, `beckers_au`, `gss_target`, `gss_path` and `ukmpd`. The Australian line in Figure 3 was upside down, and the US correlations have changed. Earlier versions also compared the levels at which the cumulative lines end, which say more about how a series was built than about policy, and credited three papers with things they do not say (see the corrections at the end of the paper).

[Source (Rmd)](https://github.com/charlescoverdale/mpshock/blob/main/paper/rj_submit/mpshock.Rmd) | [Code](https://github.com/charlescoverdale/mpshock) | [CRAN](https://CRAN.R-project.org/package=mpshock)
