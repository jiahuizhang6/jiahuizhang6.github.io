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

I am a Computer Science Ph.D. student at the University of Illinois Urbana–Champaign. I work with Prof. Dean Pospisil on high-dimensional statistical estimation. My research also spans causal inference, personalized regression, and statistical machine learning, with applications in genomics and biomedicine.

Education
======
* Ph.D. in Computer Science, University of Illinois Urbana–Champaign, Sep 2026 – Present
* M.S. in Statistics, University of Washington, Sep 2023 – Mar 2025 (GPA 3.86/4.0)
* B.S. with First Class Honours in Mathematics, University of Liverpool, Sep 2019 – Jun 2023 (GPA 3.94/4.0)

Research Experience
======

<div class="cv-exp" markdown="1">

<div class="cv-exp-date">Jun 2026 – Present</div>

<h2 class="cv-exp-title">Estimation and Inference for Population-Average Generalized Traces</h2>

<p class="cv-exp-meta">Research Assistant · Advisor: Dean Pospisil (Assistant Professor, University of Illinois Urbana–Champaign)</p>

- Expressed the mean generalized trace as a scaled expectation over the population eigenvalue distribution, enabling inference from unbiased estimates of spectral moments.
- Derived asymptotic prediction bounds for spectral moments and extreme eigenvalues. Formulated a convex quadratic program to fit individual polynomials jointly, balancing estimated variance against worst-case squared bias.
- Proved asymptotic coverage of confidence intervals without a known spectral upper bound. Mapped the eigenvalue domain to a finite interval and used linear programming to bound polynomial approximation error.
- Evaluated bias and confidence interval coverage in covariance and cross-covariance models using 2,000 Monte Carlo trials per model.
- Estimated the mean participation ratio from single-cell gene expression data for 768 donors, with 2,134 genes and 128 cells per donor.

</div>

<div class="cv-exp" markdown="1">

<div class="cv-exp-date">May 2025 – Present</div>

<h2 class="cv-exp-title">Covariate Similarity Driven Multi-Graph Approach for Treatment Effect Estimation under Interference</h2>

<p class="cv-exp-meta">Research Assistant · Advisor: Ruoqing Zhu (Professor, Department of Statistics, University of Illinois Urbana–Champaign)</p>

- Developed a method that uses multiple graphs of covariate similarity to model interference, whether or not the underlying network is known.
- Used multidimensional exposure vectors to model heterogeneous spillovers, negative peer effects, and nonlinear interference in linear models and neural networks with tanh and PReLU activation functions.
- Defined average treatment effects at different levels of treatment coverage, extending comparisons between treating everyone and treating no one.
- In simulations with 4,000 individuals on Erdős–Rényi and covariate-based graphs, the method achieved near-zero bias and outperformed SNIPE, least squares, and difference-in-means estimators.
- Preparing a manuscript for journal submission.

</div>

<div class="cv-exp" markdown="1">

<div class="cv-exp-date">Aug 2025 – Sep 2026</div>

<h2 class="cv-exp-title">Heteroscedastic Personalized Regression Framework for Individualized Genomic Analysis</h2>

<p class="cv-exp-meta">Research Assistant · Advisor: Haohan Wang (Assistant Professor, School of Information Sciences, University of Illinois Urbana–Champaign)</p>

- Developed the Heteroscedastic Personalized Regression (Het-PR) framework, reformulating personalized modeling as a linear mixed-effects model with sample-specific variance terms to estimate individualized SNP effect profiles.
- In simulations, Het-PR reduced mean squared error by 30–60% relative to population-level models and achieved 82–94% AUROC in identifying individual genetic effects. Hierarchical clustering recovered patient subgroups with approximately 90–100% accuracy.
- Applied Het-PR to genome-wide data from the Alzheimer’s Disease Neuroimaging Initiative (ADNI). The analysis identified two genetically distinct groups of patients with Alzheimer’s disease whose cognitive scores differed across five domains.
- Identified genetic variants specific to each group and compared the biological pathways enriched in each set of variants.
- Found that genetic variants previously associated with epilepsy distinguished the two Alzheimer’s disease clusters. [Published in *npj Dementia*](https://doi.org/10.1038/s44400-026-00124-5).

</div>

<div class="cv-exp" markdown="1">

<div class="cv-exp-date">May 2024 – Sep 2026</div>

<h2 class="cv-exp-title">Modeling the Per-Exposure Efficacy of Immune-Based Therapies for HIV-1 Prevention</h2>

<p class="cv-exp-meta">Research Assistant · Advisor: Bo Zhang (Assistant Professor, Fred Hutch; Affiliate Assistant Professor, Department of Biostatistics, University of Washington)</p>

- Developed a microsimulation model to predict the risk of HIV-1 acquisition after infusion of a broadly neutralizing antibody (bnAb), accounting for exposure, individual pharmacokinetics, and viral sensitivity.
- Calibrated the model with Bayesian rejection sampling using AMP trial data, estimating key parameters governing infection risk and neutralization efficacy.
- Implemented ABC-MCMC using both case counts and distributions of viral neutralization sensitivity (IC80) to improve posterior accuracy and acceptance rates.
- Built a [Shiny app](https://zjh68688.shinyapps.io/BayesShiny/) to simulate trial scenarios and plot distributions of efficacy and viral sensitivity.
- Completed a first-author manuscript, ready for submission.

</div>

<div class="cv-exp" markdown="1">

<div class="cv-exp-date">Oct 2023 – Apr 2025</div>

<h2 class="cv-exp-title">Classifying Cerebral Malaria from Non-Cerebral Malaria Using EEG Data Based on Machine Learning Methods</h2>

<p class="cv-exp-meta">Research Assistant · Advisor: Bo Zhang (Assistant Professor, Fred Hutch; Affiliate Assistant Professor, Department of Biostatistics, University of Washington)</p>

- Conducted exploratory data analysis (EDA) on EEG signals, including biomarker selection, missing data imputation, and categorical encoding.
- Trained generalized linear models, generalized additive models, and random forests using baseline variables and qualitative and quantitative EEG features. Evaluated the models with ten-fold cross-validation.
- Evaluated predictive performance using ROC curves and AUC, showing strong discrimination between cerebral malaria (CM) and non-malarial cases, including retinopathy-negative CM.
- Co-authored two peer-reviewed manuscripts in *Clinical Infectious Diseases* and the *American Journal of Tropical Medicine and Hygiene*.

</div>

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

## Manuscripts

- **Jiahui Zhang**, Chan Park, Ruoqing Zhu. Covariate similarity driven multi-graph approach for treatment effect estimation under interference. *In preparation.*
- **Jiahui Zhang**, Nuofan Tian, Lily Zhang, Yunda Huang, Tyler McCormick, Bo Zhang. Modeling the prevention efficacy of long-acting immunoprophylaxis for HIV prevention among cisgender women in Southern and East Africa. *Ready for submission.*

Skills
======
* Programming: Python, R, C++, LaTeX, Java, MATLAB
* Research methods: high-dimensional statistics, causal inference, machine learning, Bayesian inference, numerical optimization, Monte Carlo simulation, statistical genomics
* Languages: Mandarin Chinese (native), English (fluent)

Leadership &amp; Service
======
* Vice President, XJTLU Mathematics Society (2019–2020) — organized lectures by professors and senior students and shared educational materials on the society’s social media account.
