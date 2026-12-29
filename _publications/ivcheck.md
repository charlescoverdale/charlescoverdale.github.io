---
title: "ivcheck: Tests for Instrumental Variable Validity in R"
collection: publications
permalink: /publications/ivcheck/
date: 2026-12-29
order: 5
authors:
  - "Coverdale, Charles"
keywords: "instrumental variables; LATE; falsification tests; causal inference; econometrics; R"
excerpt: "Implements two falsification tests of the assumptions behind instrumental-variable estimates of local average treatment effects: Kitagawa (2015), and the inequalities of Mourifié and Wan (2017) with a different test statistic. Each runs on a fitted fixest or ivreg model, and a wrapper picks the test that suits the model. On Card's (1995) college-proximity data the binary-treatment design is rejected without controls and given age alone, but not given region, city, and race."
paperurl: "https://charlescoverdale.github.io/files/coverdale_ivcheck_2026.pdf"
slidesurl: "https://charlescoverdale.github.io/files/coverdale_ivcheck_slides_2026.pdf"
citation: "Coverdale, C. (2026). ivcheck: Tests for Instrumental Variable Validity in R. Working paper."
---

## Abstract

Implements two falsification tests of the assumptions behind instrumental-variable estimates of local average treatment effects: Kitagawa (2015), and the inequalities of Mourifié and Wan (2017) with a different test statistic. Each runs on a fitted fixest or ivreg model, and a wrapper picks the test that suits the model. On Card's (1995) college-proximity data the binary-treatment design is rejected without controls and given age alone, but not given region, city, and race.

This version (revised 29 December 2026) describes version 0.1.4, which is on GitHub. It corrects the CRAN release, 0.1.3, whose tests rejected valid instruments too often. Earlier versions of this paper said that Card's instrument passes given age alone, and that is wrong (see the corrections in the paper). They also left out that a rejection can mean that the instrument is not as good as random, and that rows are treated as independent. A third test, for designs in which the instrument is the judge a case goes to, is gone: it rejected valid instruments too often, and went beyond the published test it was based on.

[Source (Rmd)](https://github.com/charlescoverdale/ivcheck/blob/main/paper/rj/paper.Rmd) | [Code](https://github.com/charlescoverdale/ivcheck) | [CRAN](https://CRAN.R-project.org/package=ivcheck)
