---
title: Extreme Event Attribution (EEA)
description: Exploring how tail assumptions influence attribution of extreme climate events, combining simulation, spatial methodology, and software development.
date: 2025-07-01
weight: 2
draft: false
toc: false
layout: distill
eyebrow: Research project
hero_status: true
paper_label: Climatic Change
hero_subtitle: "How far has climate change altered the risk of an extreme event? We show how the answer depends on the way a model ties extremes together across space."
paper_url: https://doi.org/10.1007/s10584-026-04366-3
project_area: Climate extremes
code_url: https://github.com/MengranLi-git/tail-eea
software_url: https://cran.r-project.org/package=eFCM
project_question: "How far has climate change altered the risk of an extreme event?"
project_thumb: tail-dependence
project_summary: "The answer can depend on how a model ties extremes together across space. We compare three tail models and show that a misspecified one can give misleading attribution results."
project_status: "Published in *Climatic Change*, 2026"
project_methods:
- Event attribution
- Tail dependence
- Spatial extremes
authors:
- Mengran Li
---

<p class="d-lead">
Extreme event attribution (EEA) assesses how far human-induced climate change influences the probability and intensity of extreme weather events. It relies on models of the far tail, and <b>the choice of tail model can change the conclusion</b>.
</p>

## The core idea

Climate extremes are inherently multivariate: they occur together across many locations. An attribution study therefore has to capture the joint tail behaviour, meaning how strongly extremes at different sites are linked. Errors in this tail dependence carry through to the attribution results.

{{< rawhtml >}}<figure class="d-figure d-figure-small">{{< /rawhtml >}}
{{< research-fig "tail-dependence" >}}
{{< rawhtml >}}<figcaption class="d-figure-caption"><b>Figure 1.</b> Dependence between two sites as events become more extreme (schematic). A rigid model keeps it constant, while a flexible model allows it to weaken.</figcaption></figure>{{< /rawhtml >}}

We use a counterfactual causal framework, comparing the factual world (with human influence) with a counterfactual world (without it). Our main measure is the attribution ratio (AR), which compares the probability of the event in the two worlds.

## Method: three tail models

| Model | Core concept | Key feature |
| :--- | :--- | :--- |
| **Multivariate GPD (mGPD)** | A peaks-over-threshold model built on an exponential random vector | **Rigid dependence** that stays the same at every level of extremeness |
| **Exponential factor copula (eFCM)** | A shared exponential factor $V$ added to a Gaussian process | **Flexible dependence** that can weaken as events become more extreme |
| **Huser–Wadsworth (HW)** | A multiplicative model that bridges asymptotic independence and dependence | A parameter $\delta$ lets **the data decide** the strength of the tail link |

We assess how well each model captures the conditional dependence $\mathbb{P}(U_2 > u \mid U_1 > u)$ as $u \to 1$, and how misspecification carries through to the AR estimates.

## Results

### Simulations

- **Dependence matters more than margins**: Misspecifying the dependence structure leads to substantial bias in tail probabilities, while misspecifying the marginal distributions has minimal impact.
- **Flexibility helps**: The eFCM recovers the true tail probability more accurately than the mGPD at every dependence strength we considered. The mGPD performs worst when dependence is weak.

### Real data

We apply the models to two sets of climate model simulations. With the climate simulations held fixed, changing the tail model alone can change both the size and the sign of the attribution ratio.

<div class="d-cards">
  <div class="d-card">
    <div class="d-card-tag">CNRM climate model</div>
    <h4>Winter precipitation in Europe</h4>
    <p>Weekly maxima at 433 locations, 1985–2014. Overall, the mGPD suggests that human activity lowered the risk of extremes, while the eFCM suggests that it raised it.</p>
  </div>
  <div class="d-card">
    <div class="d-card-tag">ACCESS-CM2 climate model</div>
    <h4>Precipitation in the United States</h4>
    <p>Weekly maxima at 251 locations, 1981–2014. The mGPD gives strongly polarised ratios, often suggesting a lower risk over wide areas. The eFCM and HW models show mixed regional patterns, with the eFCM the more conservative of the two.</p>
  </div>
</div>

In both regions the eFCM and HW models track the observed tail dependence more closely than the mGPD, which tends to overestimate it. The rigid mGPD produces smooth but often inflated attribution ratios, while the eFCM gives more nuanced spatial patterns with narrower confidence intervals. The HW model also captures spatial variation, but it fits the marginal distributions less well and its parameter $\delta$ is hard to estimate.

These are case studies of how sensitive attribution is to the tail model, not general attribution statements for the two regions.

### Practical guidance

- **Prioritise the dependence structure.** It matters far more for attribution than precise modelling of the margins.
- **Check the fit.** Support tail assumptions with diagnostics of both the margins and the extremal dependence, such as plots of the conditional probability above.
- **Compare several tail models.** Avoid relying on one rigid or default choice, and prefer models that allow flexible extremal dependence.

## Recognition

This work received 3rd place in the IASC Data Analysis Competition, presented at the ISI World Statistics Congress 2025. It was also presented at the STOR-i Extremes Workshop, the Research Students' Conference 2023 and the RSS International Conference 2025.

<div class="d-cta">
  <h3 style="margin-top:0;">Read the paper</h3>
  <p style="margin-bottom:0;"><em>On the importance of tail assumptions in climate extreme event attribution</em>, Climatic Change, 2026. The eFCM is available as an R package on CRAN.</p>
  <div class="d-cta-buttons">
    <a class="d-btn d-btn-primary" href="https://doi.org/10.1007/s10584-026-04366-3" target="_blank" rel="noopener">Climatic Change</a>
    <a class="d-btn d-btn-ghost" href="https://arxiv.org/abs/2507.14019" target="_blank" rel="noopener">arXiv</a>
    <a class="d-btn d-btn-ghost" href="https://cran.r-project.org/package=eFCM" target="_blank" rel="noopener">R package</a>
    <a class="d-btn d-btn-ghost" href="https://github.com/MengranLi-git/tail-eea" target="_blank" rel="noopener">Code</a>
  </div>
</div>
