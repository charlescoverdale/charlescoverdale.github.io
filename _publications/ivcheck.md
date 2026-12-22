---
title: "ivcheck: Tests for Instrumental Variable Validity in R"
collection: publications
permalink: /publications/ivcheck/
date: 2026-12-05
order: 5
authors:
  - "Coverdale, Charles"
keywords: "instrumental variables; LATE; falsification tests; causal inference; econometrics; R"
excerpt: "Implements three published falsification tests of the assumptions behind instrumental-variable estimates of local average treatment effects: Kitagawa (2015), Mourifié and Wan (2017), and Frandsen, Lefgren, and Leslie (2023). Each runs on a fitted fixest or ivreg model, and a wrapper picks the applicable tests. On Card's (1995) college-proximity data the binary-treatment design is rejected unconditionally but not once age is controlled for."
paperurl: "https://charlescoverdale.github.io/files/coverdale_ivcheck_2026.pdf"
slidesurl: "https://charlescoverdale.github.io/files/coverdale_ivcheck_slides_2026.pdf"
citation: "Coverdale, C. (2026). ivcheck: Tests for Instrumental Variable Validity in R. Working paper."
---

## Abstract

Implements three published falsification tests of the assumptions behind instrumental-variable estimates of local average treatment effects: Kitagawa (2015), Mourifié and Wan (2017), and Frandsen, Lefgren, and Leslie (2023). Each runs on a fitted fixest or ivreg model, and a wrapper picks the applicable tests. On Card's (1995) college-proximity data the binary-treatment design is rejected unconditionally but not once age is controlled for.

This version (revised 22 December 2026) describes package version 0.1.4. It corrects the treatment of ordered multivalued treatments: versions up to 0.1.3 tested inequalities that the LATE assumptions do not imply (see the package NEWS).

[Source (Rmd)](https://github.com/charlescoverdale/ivcheck/blob/main/paper/rj/paper.Rmd) | [Code](https://github.com/charlescoverdale/ivcheck) | [CRAN](https://CRAN.R-project.org/package=ivcheck)
