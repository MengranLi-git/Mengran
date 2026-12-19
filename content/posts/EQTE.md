---
title: Extreme quantile treatment effect (EQTE)
description: "Extreme quantile treatment effects (eQTEs) measure causal impacts on outcome distribution tails. We propose the TIEE framework combining information across quantile levels with extreme value models, enabling causal inference for rare, high-impact events in environmental risk, economics, and public health."
date: 2025-10-01
weight: 2
draft: false
toc: false
layout: distill
eyebrow: Research project
hero_status: true
hero_subtitle: "How does a treatment change the rarest outcomes? We estimate causal effects in the far tail by combining information across quantile levels with extreme value models."
paper_url: https://arxiv.org/abs/2603.23309
paper_pdf: https://arxiv.org/pdf/2603.23309
project_area: Causal inference
project_question: "How much does a treatment change the rarest outcomes?"
project_thumb: quantile-gap
project_summary: "Treatment effects are hardest to estimate in the far tail, where data run out. TIEE combines information across quantile levels and anchors the tail with extreme value models."
project_status: "arXiv preprint"
project_methods:
- Extreme quantiles
- Treatment effects
- Tail calibration
authors:
- Mengran Li
---

<p class="d-lead">
Extreme quantile treatment effects (eQTEs) measure the causal impact of a treatment on the <b>tails</b> of an outcome distribution. Unlike average treatment effects, they capture how interventions affect rare, high-impact outcomes such as climate extremes, financial crashes or public health crises.
</p>

## The core idea

Standard methods for quantile treatment effects struggle in extreme regimes because data are sparse: the quantiles of interest lie at the edge of the observed data or beyond it. Existing eQTE approaches rely on restrictive tail assumptions, or on theory for interior quantiles that may not extend to the far tail.

{{< rawhtml >}}<figure class="d-figure d-figure-small">{{< /rawhtml >}}
{{< research-fig "quantile-gap" >}}
{{< rawhtml >}}<figcaption class="d-figure-caption"><b>Figure 1.</b> The effect at each quantile level is the gap between the treated and control curves (schematic). The gap of interest lies far in the tail, where few data are available.</figcaption></figure>{{< /rawhtml >}}

## Method: TIEE

We develop the **Tail-Calibrated Inverse Estimating Equation (TIEE)** framework, which combines information across quantile levels and anchors the tail with extreme value theory.

| Component | Challenge | TIEE solution |
|:----------|:----------|:--------------|
| **Tail anchoring** | Extreme quantiles lack direct data | Extrapolate with a generalised Pareto model |
| **Information borrowing** | Interior and tail estimates are disconnected | One estimating equation across all quantile levels |
| **Causal identification** | Treated and control groups may not be comparable | Inverse probability weighting |

The tail model sits inside the estimating equation rather than being plugged in afterwards. We establish the asymptotic properties of the estimator, which give confidence intervals for the extreme effect.

## Results

### Simulations

We compare TIEE with three existing estimators under heavy and light tails.

- **Accuracy**: With heavy tails, TIEE has lower bias and variance than the Zhang–Firpo and Pickands estimators. Its advantage is clearest at the most extreme quantiles.
- **Coverage**: TIEE gives the most reliable confidence intervals overall, with coverage close to the nominal level when tails are light.
- **Robustness**: Estimates remain stable when the tail model or the propensity score model is misspecified, although the method is not formally doubly robust.

### Real data

<div class="d-cards">
  <div class="d-card">
    <div class="d-card-tag">Design</div>
    <h4>Precipitation in the Austrian Alps</h4>
    <p>We compare seasonal 7-day maximum precipitation in 1995–2020 with 1950–1980 at 23 stations, adjusting for atmospheric circulation, which affects both climate and rainfall.</p>
  </div>
  <div class="d-card">
    <div class="d-card-tag">Finding</div>
    <h4>Increases at most stations</h4>
    <p>At the 99% quantile, TIEE estimates an increase at 17 of the 23 stations. Twelve increases and three decreases are significant at the 10% level.</p>
  </div>
</div>

## Broader significance

The framework supports causal inference on rare, high-impact outcomes well beyond climate science. Examples include the effect of policy on tail risk in finance, and the effect of interventions on peak infection rates in epidemiology.

<div class="d-cta">
  <h3 style="margin-top:0;">Read the paper</h3>
  <p style="margin-bottom:0;"><em>Tail-Calibrated Estimation of Extreme Quantile Treatment Effects</em>, with the full theory, simulation design and the Austrian Alps application.</p>
  <div class="d-cta-buttons">
    <a class="d-btn d-btn-primary" href="https://arxiv.org/abs/2603.23309" target="_blank" rel="noopener">arXiv:2603.23309</a>
    <a class="d-btn d-btn-ghost" href="https://arxiv.org/pdf/2603.23309" target="_blank" rel="noopener">PDF</a>
  </div>
</div>
