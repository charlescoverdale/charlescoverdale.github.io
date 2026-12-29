---
title: "Comparing Theoretical and Observed AI Exposure: Evidence from the Anthropic Economic Index for the United Kingdom"
collection: publications
permalink: /publications/uk-ai-exposure/
date: 2026-12-29
order: 1
authors:
  - "Coverdale, Charles"
keywords: "artificial intelligence; AI exposure; occupations; labour economics; Anthropic Economic Index; United Kingdom"
excerpt: "Measures of occupational AI exposure are mostly theoretical. This paper compares one, the Language Modeling AI Occupational Exposure score of Felten, Raj, and Seamans (2023), with what one language model is used for in the United Kingdom, from the Anthropic Economic Index. Across the 22 major occupational groups the rank correlation for 2025 is 0.75 (bootstrap 95% interval 0.40 to 0.92). The previous version reported 0.52, from one week; with its errors corrected, that week gives 0.40 (-0.05 to 0.74). The rise comes from newer and fuller data, not from the correction. The score separates office work from manual work, which a yes/no label does as well (0.83), and it does not rank the office groups: among the 12 that score above zero the correlation is -0.28 (-0.76 to 0.37). The data show what conversations are about, not who is asking."
paperurl: "https://charlescoverdale.github.io/files/coverdale_uk_ai_exposure_2026.pdf"
citation: "Coverdale, C. (2026). Comparing Theoretical and Observed AI Exposure: Evidence from the Anthropic Economic Index for the United Kingdom. Working paper."
---

## Abstract

Measures of occupational exposure to AI are mostly theoretical: they rank occupations by how closely the work matches what AI can do. The Anthropic Economic Index (AEI) instead records what one language model, Claude, is used for, and files each conversation under a task and so under an occupation. It shows what conversations are about, not who is asking. This paper sets the AEI's UK figures against UK employment and compares the result with the Language Modeling AI Occupational Exposure (LM AIOE) score of Felten, Raj, and Seamans (2023). Across the 22 civilian major groups of the U.S. Standard Occupational Classification (SOC), the Spearman rank correlation for 2025 is 0.75 (bootstrap 95% interval 0.40 to 0.92), and between 0.71 and 0.80 in each month from April 2024 to October 2026. The previous version reported 0.52, from one week of August 2025. With its errors corrected, that week gives 0.40, and the interval (-0.05 to 0.74) includes zero. The rise comes from newer and fuller data, not from the correction. The score mainly separates office work from manual work, and a yes/no label for a score above zero does that as well (0.83). Among the 12 groups above zero, mostly office and professional work, the correlation is -0.28 (-0.76 to 0.37). Across the 434 detailed occupations inside them it is 0.33, and 0.14 where usage is published. Business and financial tasks rank second on the score and ninth in use; arts, design, and media tasks, mostly writing and editing, rank 10th and first. For broad groups the score is no better a guide than a plain split between office and manual work, and it is a poor guide to which office tasks are brought to Claude most.

This version: December 2026. It corrects and replaces the earlier versions. The last of them reported a rank correlation of 0.52, from one week of August 2025. With its errors corrected, that week gives 0.40, and the interval (-0.05 to 0.74) includes zero. The 0.75 reported here comes from newer and fuller data, the monthly series for 2025, not from the correction. Two later one-week releases give 0.43 (-0.05 to 0.80) and 0.50 (0.04 to 0.82). The manual groups that these weeks leave out explain 24% to 37% of the gap to the monthly series; one task filed under farming explains 47% to 66%. Section 7 of the paper says what was wrong.

Data: [Anthropic Economic Index](https://huggingface.co/datasets/Anthropic/EconomicIndex), read with [aieconindex](https://github.com/charlescoverdale/aieconindex)
