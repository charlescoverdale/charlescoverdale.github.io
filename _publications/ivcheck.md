---
title: "ivcheck: Tests for Instrumental Variable Validity in R"
collection: publications
permalink: /publications/ivcheck/
date: 2026-12-29
order: 5
authors:
  - "Coverdale, Charles"
keywords: "instrumental variables; LATE; falsification tests; causal inference; econometrics; R"
excerpt: "Implements three falsification tests of the assumptions behind instrumental-variable estimates of local average treatment effects: Kitagawa (2015); the inequalities of Mourifié and Wan (2017), with a different test statistic; and the linear form of a test by Frandsen, Lefgren, and Leslie (2023). Each runs on a fitted fixest or ivreg model, and a wrapper picks the applicable tests. On Card's (1995) college-proximity data the binary-treatment design is rejected without controls and given age alone, but not given region, city, and race."
paperurl: "https://charlescoverdale.github.io/files/coverdale_ivcheck_2026.pdf"
slidesurl: "https://charlescoverdale.github.io/files/coverdale_ivcheck_slides_2026.pdf"
citation: "Coverdale, C. (2026). ivcheck: Tests for Instrumental Variable Validity in R. Working paper."
---

## Abstract

Implements three falsification tests of the assumptions behind instrumental-variable estimates of local average treatment effects: Kitagawa (2015); the inequalities of Mourifié and Wan (2017), with a different test statistic; and the linear form of a test by Frandsen, Lefgren, and Leslie (2023). Each runs on a fitted fixest or ivreg model, and a wrapper picks the applicable tests. On Card's (1995) college-proximity data the binary-treatment design is rejected without controls and given age alone, but not given region, city, and race.

This version (revised 29 December 2026) describes version 0.1.4, which is on GitHub. It corrects the CRAN release, 0.1.3, whose tests rejected valid instruments too often. Earlier versions of this paper said that Card's instrument passes given age alone, and that is wrong (see the corrections in the paper). They used a judge test that assumed the outcome varies equally for every judge, and that judges differ clearly from each other. It rejected valid instruments too often where either is not so. They also left out that a rejection can mean that the instrument is not as good as random, that rows are treated as independent, and that the third test is part of one in the online appendix of Frandsen, Lefgren and Leslie, not the main test in their article.

[Source (Rmd)](https://github.com/charlescoverdale/ivcheck/blob/main/paper/rj/paper.Rmd) | [Code](https://github.com/charlescoverdale/ivcheck) | [CRAN](https://CRAN.R-project.org/package=ivcheck)
