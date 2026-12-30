---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download my CV (PDF)]({{ base_path }}/files/CV_Jiahui_Zhang.pdf)

[jiahuiz6@illinois.edu](mailto:jiahuiz6@illinois.edu) · [LinkedIn](https://www.linkedin.com/in/jiahui-zhang-a61237233/) · [Personal Website](https://jiahuizhang6.github.io/) · [GitHub](https://github.com/jiahuizhang6)

## Summary

Computer Science Ph.D. student at the University of Illinois Urbana–Champaign, working with Professor Dean Pospisil on high-dimensional statistical estimation. Research experience spans generalized trace estimation, causal inference, personalized regression, and statistical machine learning, with peer-reviewed publications, genomic and biomedical applications, and graduate training in reinforcement learning theory.

## Education

**University of Illinois Urbana–Champaign** · Champaign, USA  
Ph.D. in Computer Science · Sep 2026 – Present

**University of Washington** · Seattle, USA  
Master of Science in Statistics (GPA: 3.86/4.0) · Sep 2023 – Mar 2025

**University of Liverpool** · Liverpool, England  
Bachelor of Science with Honours in Mathematics (Class I) (GPA: 3.94/4.0) · Sep 2019 – Jun 2023

## Skills

- **Programming:** Python, R, C++, LaTeX, Java, MATLAB
- **Research Methods:** High-dimensional statistics, causal inference, machine learning, Bayesian inference, numerical optimization, Monte Carlo simulation, statistical genomics
- **Languages:** Mandarin Chinese (native), English (fluent)

## Publications

**P1.** **Zhang J**, Yu Z, Zhang X, Wang H. [Stratifying Alzheimer’s disease by patient-specific genetic signatures reveals cognition-linked and cross-disease heterogeneity](/publication/2026-09-29-het-pr-alzheimers). *npj Dementia*. 2026 Sep 29;2:90. [doi:10.1038/s44400-026-00124-5](https://doi.org/10.1038/s44400-026-00124-5).

**P2.** Andrews A, Harrar DB, Zelleke T, **Zhang J**, Zhang B, Barber J, et al. [Electroencephalogram features distinguish cases of cerebral malaria among Malawian children with fever and coma](/publication/2025-07-30-eeg-cerebral-malaria-cid). *Clinical Infectious Diseases*. 2025 Jul 30; ciaf316. [doi:10.1093/cid/ciaf316](https://doi.org/10.1093/cid/ciaf316). Epub ahead of print.

**P3.** Takle M, Andrews A, Riggle BA, Zelleke T, Harrar D, **Zhang J**, Zhang B, et al. [Using electroencephalography to assess coma etiology in children with retinopathy-negative cerebral malaria](/publication/2025-07-22-eeg-coma-etiology-ajtmh). *American Journal of Tropical Medicine and Hygiene*. 2025 Jul 22; tpmd250377. [doi:10.4269/ajtmh.25-0377](https://doi.org/10.4269/ajtmh.25-0377). Epub ahead of print.

**P4.** **Jiahui Zhang**, Chan Park, Ruoqing Zhu. Covariate similarity driven multi-graph approach for treatment effect estimation under interference. *(Manuscript under preparation)*

**P5.** **Jiahui Zhang**, Nuofan Tian, Lily Zhang, Yunda Huang, Tyler McCormick, Bo Zhang. Modeling the prevention efficacy of long-acting immunoprophylaxis for HIV prevention among cisgender women in Southern and East Africa. *(Manuscript ready for submission)*

## Research Experience

<div class="cv-exp" markdown="1">

<h3 class="cv-exp-title">Estimation and Inference for Population-Average Generalized Traces</h3>

<div class="cv-exp-date">Research Assistant · Jun 2026 – Present</div>

<p class="cv-exp-meta">Advisor: Dean Pospisil (Assistant Professor, University of Illinois Urbana–Champaign)</p>

- Expressed the mean generalized trace as a scaled expectation over the population eigenvalue distribution, enabling inference from unbiased spectral moment estimates.
- Derived asymptotic prediction bounds for spectral moments and extreme eigenvalues. Formulated a convex quadratic program to jointly fit individual polynomials, balancing estimated variance and worst-case squared bias.
- Proved asymptotic coverage of confidence intervals without a known spectral upper bound. Mapped the eigenvalue domain to a finite interval and used linear programming to bound polynomial approximation error.
- Evaluated bias and CI coverage in covariance and cross-covariance models (2,000 Monte Carlo trials each).
- Estimated the mean participation ratio of single-cell gene expression in 768 donors (2,134 genes, 128 cells each).

</div>

<div class="cv-exp" markdown="1">

<h3 class="cv-exp-title">Covariate similarity driven multi-graph approach for treatment effect estimation under interference</h3>

<div class="cv-exp-date">Research Assistant · May 2025 – Present</div>

<p class="cv-exp-meta">Advisor: Ruoqing Zhu (Professor, Department of Statistics, University of Illinois Urbana–Champaign)</p>

- Developed a covariate similarity driven multi-graph approach that models interference through covariate-based similarity graphs, extending applicability to both known and unknown-network settings.
- Formulated multi-dimensional exposure vectors to capture heterogeneous spillovers, negative peer effects, and nonlinear interference via linear and neural network forms (incorporating tanh + PReLU activation functions) for broader application.
- Introduced ATEs based on treatment intensity to evaluate treatment effects under varying coverage levels, generalizing beyond traditional all-or-none contrasts.
- Conducted large-scale simulations (ER and covariate-driven graphs, n = 4000) demonstrating that new approach achieves near-zero bias and outperforms SNIPE, LS, and difference-in-means estimators.
- Currently in the process of finalizing a research manuscript for journal submission.

</div>

<div class="cv-exp" markdown="1">

<h3 class="cv-exp-title">Heteroscedastic Personalized Regression Framework for Individualized Genomic Analysis</h3>

<div class="cv-exp-date">Research Assistant · Aug 2025 – Sep 2026</div>

<p class="cv-exp-meta">Advisor: Haohan Wang (Assistant Professor, School of Information Sciences, University of Illinois Urbana–Champaign)</p>

- Developed the Heteroscedastic Personalized Regression (Het-PR) framework, reformulating personalized modeling as a linear mixed-effects model with sample-specific variance terms to estimate individualized SNP effect profiles.
- Conducted extensive simulations demonstrating that Het-PR outperforms population-level models: it reduced estimation MSE by ~30–60% and achieved 82–94% AUROC in identifying subject-specific genetic effects, while enabling recovery of latent patient subgroups (≈90–100% accuracy via hierarchical clustering).
- Applied Het-PR to the ADNI cohort (GWAS data), stratifying Alzheimer’s patients into two genetically distinct clusters with consistently divergent cognitive performance across five domains, thereby linking fine-scale genetic signatures to the severity of cognitive impairment.
- Identified cluster-specific SNP sets and performed pathway enrichment analysis, revealing distinct functional architectures.
- Discovered that variants previously associated with epilepsy powerfully separate the two AD clusters, indicating a shared cross-disease genetic axis and suggesting new genetic links between Alzheimer’s and epilepsy.

</div>

<div class="cv-exp" markdown="1">

<h3 class="cv-exp-title">Modeling the Per-exposure Efficacy of Immune-based Therapies for HIV-1 Prevention</h3>

<div class="cv-exp-date">Research Assistant · May 2024 – Sep 2026</div>

<p class="cv-exp-meta">Advisor: Bo Zhang (Assistant Professor, Fred Hutch; Affiliate Assistant Professor, Department of Biostatistics, University of Washington)</p>

- Developed a microsimulation model to predict HIV-1 acquisition risks following neutralizing antibody (bnAb) infusion, incorporating viral exposures, individual pharmacokinetics, and viral sensitivity.
- Calibrated the model with Bayesian rejection sampling using AMP trial data, estimating key parameters governing infection risk and neutralization efficacy.
- Enhanced inference by implementing ABC-MCMC, integrating both case counts and IC80 (virus neutralization sensitivity) distributions to improve posterior accuracy and acceptance rates.
- Designed a [Shiny app](https://zjh68688.shinyapps.io/BayesShiny/) to simulate trial scenarios, producing efficacy and sensitivity distribution plots.
- Completed a first-author manuscript, ready for submission.

</div>

<div class="cv-exp" markdown="1">

<h3 class="cv-exp-title">Classifying Cerebral Malaria from Non-cerebral Malaria Using EEG Data Based on Machine Learning Methods</h3>

<div class="cv-exp-date">Research Assistant · Oct 2023 – Apr 2025</div>

<p class="cv-exp-meta">Advisor: Bo Zhang (Assistant Professor, Fred Hutch; Affiliate Assistant Professor, Department of Biostatistics, University of Washington)</p>

- Conducted exploratory data analysis (EDA) on EEG signals, including biomarker selection, missing data imputation, and categorical encoding.
- Trained ensemble machine learning models (GLM, GAM, Random Forest) with ten-fold cross-validation across baseline, qualitative, and quantitative EEG features.
- Evaluated predictive performance using ROC curves and AUC, showing strong discrimination between cerebral malaria (CM) and non-malarial cases, including retinopathy-negative CM.
- Co-authored two peer-reviewed manuscripts in Clinical Infectious Diseases and American Journal of Tropical Medicine and Hygiene.

</div>

## Leadership and Service

**XJTLU Mathematics Society**  
Vice President · 2019–2020

- Organized academic lectures by inviting professors and senior students as guest speakers to enrich the academic community; published materials on the society’s social media account.
