---
title: Causal discovery in multivariate extremes
description: "Tail-induced asymmetry enables causal structure learning in high-dimensional multivariate extremes."
date: 2026-04-01
weight: 1
draft: false
toc: false
layout: distill
eyebrow: Research project
hero_subtitle: "Extreme events don't propagate symmetrically. We turn this directional fingerprint into a two-stage algorithm that learns which variables are connected and in which direction, with conditional recovery guarantees under a recursive max-linear model."
paper_url: https://arxiv.org/abs/2604.21620
paper_pdf: https://arxiv.org/pdf/2604.21620
project_area: Causal discovery
project_question: "Which variables drive the extremes of others?"
project_thumb: causal-graph
project_summary: "Extremes are easier to predict from cause to effect than in reverse. S3ME uses this asymmetry to learn which variables are connected and in which direction."
project_status: "arXiv preprint"
project_methods:
- Multivariate extremes
- Tail asymmetry
- Sparse DAG learning
authors:
- Mengran Li
---

<p class="d-lead">
Standard causal discovery breaks down precisely when it matters most — in the tails of a distribution, where rare but high-impact events occur. This project turns that obstacle into a tool. The very features that make extremes hard to model also make them <b>directional</b>.
</p>

## The core idea

When a variable $X$ causally drives $Y$, predicting extreme values of $Y$ from extreme values of $X$ is systematically easier than predicting in the reverse direction. Knowing $X$ sharpens the prediction of extremes at $Y$, while knowing $Y$ adds almost nothing to the prediction of $X$. We call this directional difference <b>tail-induced asymmetry</b>.

{{< rawhtml >}}
<figure class="d-figure">
  <svg viewBox="0 0 720 260" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Forward versus backward improvement in tail prediction">
    <defs>
      <marker id="arrowHead" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
        <path d="M0,0 L10,5 L0,10 z" fill="var(--d-accent)"/>
      </marker>
      <marker id="arrowHeadGrey" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
        <path d="M0,0 L10,5 L0,10 z" fill="var(--d-muted)"/>
      </marker>
    </defs>

    <rect x="20" y="30" width="320" height="210" fill="var(--d-accent-soft)" stroke="var(--d-border)" stroke-width="1" rx="8"/>
    <text x="40" y="60" class="d-svg-muted" style="font-size:11px; letter-spacing:0.08em; text-transform:uppercase; fill:var(--d-accent);">Forward</text>
    <text x="40" y="88" class="d-svg-label" style="font-size:15px; font-weight:600; fill:var(--d-text);">Predict Y from extreme X</text>

    <circle cx="90" cy="160" r="18" fill="var(--d-bg-soft)" stroke="var(--d-accent)" stroke-width="2"/>
    <text x="90" y="165" text-anchor="middle" class="d-svg-label" style="font-weight:600;">X</text>
    <line x1="112" y1="160" x2="228" y2="160" stroke="var(--d-accent)" stroke-width="2.5" marker-end="url(#arrowHead)"/>
    <circle cx="250" cy="160" r="18" fill="var(--d-accent)" stroke="var(--d-accent)" stroke-width="2"/>
    <text x="250" y="165" text-anchor="middle" class="d-svg-label" style="font-weight:600; fill:white;">Y</text>

    <text x="180" y="145" text-anchor="middle" class="d-svg-muted" style="fill:var(--d-accent);">cause</text>
    <text x="180" y="205" text-anchor="middle" class="d-svg-label" style="font-weight:600; fill:var(--d-accent);">Improvement persists</text>

    <rect x="380" y="30" width="320" height="210" fill="var(--d-bg)" stroke="var(--d-border)" stroke-width="1" rx="8"/>
    <text x="400" y="60" class="d-svg-muted" style="font-size:11px; letter-spacing:0.08em; text-transform:uppercase;">Backward</text>
    <text x="400" y="88" class="d-svg-label" style="font-size:15px; font-weight:600;">Predict X from extreme Y</text>

    <circle cx="610" cy="160" r="18" fill="var(--d-bg-soft)" stroke="var(--d-muted)" stroke-width="2"/>
    <text x="610" y="165" text-anchor="middle" class="d-svg-label" style="font-weight:600;">X</text>
    <line x1="588" y1="160" x2="472" y2="160" stroke="var(--d-muted)" stroke-width="2.5" marker-end="url(#arrowHeadGrey)"/>
    <circle cx="450" cy="160" r="18" fill="var(--d-muted)" stroke="var(--d-muted)" stroke-width="2"/>
    <text x="450" y="165" text-anchor="middle" class="d-svg-label" style="font-weight:600; fill:white;">Y</text>

    <text x="530" y="145" text-anchor="middle" class="d-svg-muted">against the cause</text>
    <text x="530" y="205" text-anchor="middle" class="d-svg-label" style="font-weight:600;">Improvement → 0</text>
  </svg>
  <figcaption class="d-figure-caption">
    <b>Figure 1.</b> Tail-induced asymmetry. When X causes Y, using X to predict extremes at Y gives a relative risk reduction that persists as the threshold grows. In the reverse direction the relative improvement vanishes. Comparing the two identifies the direction in the two-variable max-linear model.
  </figcaption>
</figure>
{{< /rawhtml >}}

This insight rests on the single big jump principle: in heavy-tailed systems, an extreme is typically driven by one dominant shock. An extreme at $X$ passes on to $Y$, but an extreme at $Y$ may have started at $Y$ itself. Under a recursive max-linear model, and with suitable conditions on the candidate parents, the same idea extends from pairs to whole graphs and identifies the parents of every variable.

## Method: S3ME

We propose <b>S3ME</b> — <i>Sparse Structure diScovery in Multivariate Extremes</i> — a two-stage framework that first narrows down <i>which</i> variables could be connected, then decides which connections to keep and <i>how</i> they are oriented.

{{< rawhtml >}}
<figure class="d-figure">
  <svg viewBox="0 0 760 200" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="S3ME two-stage pipeline">
    <defs>
      <marker id="pipeArrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="8" markerHeight="8" orient="auto">
        <path d="M0,0 L10,5 L0,10 z" fill="var(--d-muted)"/>
      </marker>
    </defs>

    <rect x="20" y="40" width="140" height="100" rx="8" fill="var(--d-bg-soft)" stroke="var(--d-border)" stroke-width="1.5"/>
    <text x="90" y="70" text-anchor="middle" class="d-svg-muted" style="font-size:10px; letter-spacing:0.08em; text-transform:uppercase;">Input</text>
    <text x="90" y="102" text-anchor="middle" class="d-svg-label" style="font-weight:600;">Heavy-tailed</text>
    <text x="90" y="120" text-anchor="middle" class="d-svg-label" style="font-weight:600;">observations</text>

    <line x1="170" y1="90" x2="210" y2="90" stroke="var(--d-muted)" stroke-width="1.5" marker-end="url(#pipeArrow)"/>

    <rect x="220" y="30" width="180" height="120" rx="8" fill="var(--d-accent-soft)" stroke="var(--d-accent)" stroke-width="1.5"/>
    <text x="310" y="56" text-anchor="middle" class="d-svg-muted" style="font-size:10px; letter-spacing:0.08em; text-transform:uppercase; fill:var(--d-accent);">Stage 1</text>
    <text x="310" y="84" text-anchor="middle" class="d-svg-label" style="font-weight:600;">Skeleton screening</text>
    <text x="310" y="108" text-anchor="middle" class="d-svg-muted" style="font-size:12px;">Sparse max-linear</text>
    <text x="310" y="126" text-anchor="middle" class="d-svg-muted" style="font-size:12px;">envelope regression</text>

    <line x1="410" y1="90" x2="450" y2="90" stroke="var(--d-muted)" stroke-width="1.5" marker-end="url(#pipeArrow)"/>

    <rect x="460" y="30" width="180" height="120" rx="8" fill="var(--d-accent-soft)" stroke="var(--d-accent)" stroke-width="1.5"/>
    <text x="550" y="56" text-anchor="middle" class="d-svg-muted" style="font-size:10px; letter-spacing:0.08em; text-transform:uppercase; fill:var(--d-accent);">Stage 2</text>
    <text x="550" y="84" text-anchor="middle" class="d-svg-label" style="font-weight:600;">DAG learning</text>
    <text x="550" y="108" text-anchor="middle" class="d-svg-muted" style="font-size:12px;">Edges and directions</text>
    <text x="550" y="126" text-anchor="middle" class="d-svg-muted" style="font-size:12px;">from tail prediction risk</text>

    <line x1="650" y1="90" x2="690" y2="90" stroke="var(--d-muted)" stroke-width="1.5" marker-end="url(#pipeArrow)"/>

    <text x="700" y="75" class="d-svg-label" style="font-weight:600; fill:var(--d-accent);">DAG</text>
    <text x="700" y="95" class="d-svg-muted" style="font-size:11px;">causal</text>
    <text x="700" y="110" class="d-svg-muted" style="font-size:11px;">graph</text>
  </svg>
  <figcaption class="d-figure-caption">
    <b>Figure 2.</b> S3ME pipeline. Stage 1 builds a sparse candidate skeleton with penalised max-linear envelope regression. Stage 2 searches over graphs compatible with that skeleton, jointly selecting edges and their directions with a tail prediction score and an EBIC-type penalty. Proxies for common shocks can be added to both stages when available.
  </figcaption>
</figure>
{{< /rawhtml >}}

The two-stage design is deliberate. Screening keeps the graph search manageable, and scoring whole parent sets, rather than one pair at a time, helps separate direct from indirect connections.

## Results

### Simulations

Across seven graph structures, S3ME recovers out-hub trees, chains and mixed trees exactly. Precision is at least 0.996 in every setting and wrongly oriented edges are rare, so most errors are missed edges, mainly at hubs with many parents.

{{< rawhtml >}}
<figure class="d-figure">
  <svg viewBox="0 0 720 290" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Directed-edge F1 of S3ME for p = 50 and p = 200: Out-hub tree 1.00 and 1.00; Chain 1.00 and 1.00; Mixed tree 1.00 and 1.00; In-hub tree 0.90 and 0.84; Near-tree 0.90 and 0.86; ER(2) 0.96 and 0.96; BA(2) 0.73 and 0.67">
    <rect x="64" y="12" width="12" height="12" rx="2" fill="var(--d-accent)"/>
    <text x="82" y="22" class="d-svg-muted">p = 50</text>
    <rect x="142" y="12" width="12" height="12" rx="2" fill="var(--d-accent)" opacity="0.55"/>
    <text x="160" y="22" class="d-svg-muted">p = 200</text>
    <text x="700" y="22" text-anchor="end" class="d-svg-muted">n = 1,000 · 50 replicates</text>
    <text x="52" y="244" text-anchor="end" class="d-svg-muted">0.00</text>
    <line x1="60" y1="240" x2="700" y2="240" stroke="var(--d-muted)"/>
    <text x="52" y="199" text-anchor="end" class="d-svg-muted">0.25</text>
    <line x1="60" y1="195" x2="700" y2="195" stroke="var(--d-border)" stroke-dasharray="3,3"/>
    <text x="52" y="154" text-anchor="end" class="d-svg-muted">0.50</text>
    <line x1="60" y1="150" x2="700" y2="150" stroke="var(--d-border)" stroke-dasharray="3,3"/>
    <text x="52" y="109" text-anchor="end" class="d-svg-muted">0.75</text>
    <line x1="60" y1="105" x2="700" y2="105" stroke="var(--d-border)" stroke-dasharray="3,3"/>
    <text x="52" y="64" text-anchor="end" class="d-svg-muted">1.00</text>
    <line x1="60" y1="60" x2="700" y2="60" stroke="var(--d-border)" stroke-dasharray="3,3"/>
    <text x="12" y="150" text-anchor="middle" class="d-svg-muted" transform="rotate(-90 12 150)">Directed-edge F1</text>
    <rect x="70.7" y="60.0" width="34" height="180.0" fill="var(--d-accent)" rx="3"/>
    <text x="87.7" y="54.0" text-anchor="middle" class="d-svg-label" style="font-size:11px; font-weight:600;">1.00</text>
    <rect x="106.7" y="60.0" width="34" height="180.0" fill="var(--d-accent)" opacity="0.55" rx="3"/>
    <text x="123.7" y="54.0" text-anchor="middle" class="d-svg-label" style="font-size:11px; font-weight:600;">1.00</text>
    <text x="105.7" y="260" text-anchor="middle" class="d-svg-label" style="font-size:12px;">Out-hub tree</text>
    <rect x="162.1" y="60.0" width="34" height="180.0" fill="var(--d-accent)" rx="3"/>
    <text x="179.1" y="54.0" text-anchor="middle" class="d-svg-label" style="font-size:11px; font-weight:600;">1.00</text>
    <rect x="198.1" y="60.0" width="34" height="180.0" fill="var(--d-accent)" opacity="0.55" rx="3"/>
    <text x="215.1" y="54.0" text-anchor="middle" class="d-svg-label" style="font-size:11px; font-weight:600;">1.00</text>
    <text x="197.1" y="260" text-anchor="middle" class="d-svg-label" style="font-size:12px;">Chain</text>
    <rect x="253.6" y="60.0" width="34" height="180.0" fill="var(--d-accent)" rx="3"/>
    <text x="270.6" y="54.0" text-anchor="middle" class="d-svg-label" style="font-size:11px; font-weight:600;">1.00</text>
    <rect x="289.6" y="60.0" width="34" height="180.0" fill="var(--d-accent)" opacity="0.55" rx="3"/>
    <text x="306.6" y="54.0" text-anchor="middle" class="d-svg-label" style="font-size:11px; font-weight:600;">1.00</text>
    <text x="288.6" y="260" text-anchor="middle" class="d-svg-label" style="font-size:12px;">Mixed tree</text>
    <rect x="345.0" y="78.5" width="34" height="161.5" fill="var(--d-accent)" rx="3"/>
    <text x="362.0" y="72.5" text-anchor="middle" class="d-svg-label" style="font-size:11px; font-weight:600;">0.90</text>
    <rect x="381.0" y="88.3" width="34" height="151.7" fill="var(--d-accent)" opacity="0.55" rx="3"/>
    <text x="398.0" y="82.3" text-anchor="middle" class="d-svg-label" style="font-size:11px; font-weight:600;">0.84</text>
    <text x="380.0" y="260" text-anchor="middle" class="d-svg-label" style="font-size:12px;">In-hub tree</text>
    <rect x="436.4" y="78.0" width="34" height="162.0" fill="var(--d-accent)" rx="3"/>
    <text x="453.4" y="72.0" text-anchor="middle" class="d-svg-label" style="font-size:11px; font-weight:600;">0.90</text>
    <rect x="472.4" y="85.2" width="34" height="154.8" fill="var(--d-accent)" opacity="0.55" rx="3"/>
    <text x="489.4" y="79.2" text-anchor="middle" class="d-svg-label" style="font-size:11px; font-weight:600;">0.86</text>
    <text x="471.4" y="260" text-anchor="middle" class="d-svg-label" style="font-size:12px;">Near-tree</text>
    <rect x="527.9" y="66.8" width="34" height="173.2" fill="var(--d-accent)" rx="3"/>
    <text x="544.9" y="60.8" text-anchor="middle" class="d-svg-label" style="font-size:11px; font-weight:600;">0.96</text>
    <rect x="563.9" y="67.4" width="34" height="172.6" fill="var(--d-accent)" opacity="0.55" rx="3"/>
    <text x="580.9" y="61.4" text-anchor="middle" class="d-svg-label" style="font-size:11px; font-weight:600;">0.96</text>
    <text x="562.9" y="260" text-anchor="middle" class="d-svg-label" style="font-size:12px;">ER(2)</text>
    <rect x="619.3" y="108.1" width="34" height="131.9" fill="var(--d-accent)" rx="3"/>
    <text x="636.3" y="102.1" text-anchor="middle" class="d-svg-label" style="font-size:11px; font-weight:600;">0.73</text>
    <rect x="655.3" y="118.9" width="34" height="121.1" fill="var(--d-accent)" opacity="0.55" rx="3"/>
    <text x="672.3" y="112.9" text-anchor="middle" class="d-svg-label" style="font-size:11px; font-weight:600;">0.67</text>
    <text x="654.3" y="260" text-anchor="middle" class="d-svg-label" style="font-size:12px;">BA(2)</text>
  </svg>
  <figcaption class="d-figure-caption">
    <b>Figure 3.</b> Directed-edge F1 of S3ME by graph structure, for p = 50 and p = 200 variables under light multiplicative noise. ER(2) and BA(2) are Erdős–Rényi and Barabási–Albert graphs with about 2p edges.
  </figcaption>
</figure>
{{< /rawhtml >}}

S3ME has the highest F1 in most of these settings. The main exception is in-hub trees, where QTree, a method designed for trees directed towards a root, is more accurate. When the max-linear model holds only approximately, S3ME stays accurate under additive aggregation, and stronger noise mainly costs recall. Nonlinear transmission along edges is the hardest case.

### Real data

<div class="d-cards">
  <div class="d-card">
    <div class="d-card-tag">Hydrology</div>
    <h4>Danube River Network</h4>
    <p>Applied to declustered daily summer discharges at 31 gauging stations in the upper Danube basin, 1960–2010. Told only that each station has at most one downstream neighbour, S3ME connects 24 of the 30 true flow edges and orients 19 of them downstream. Its directed-edge accuracy is comparable to that of a tree-specific method.</p>
  </div>
  <div class="d-card">
    <div class="d-card-tag">Finance</div>
    <h4>S&amp;P 500 Tail Risk</h4>
    <p>Applied to daily losses of 103 stocks from 2005 to 2025, adjusting for market-wide stress. The estimated network is sparse, with 127 edges, and 69% of them link stocks in the same sector, nearly seven times the level expected by chance. With no reference network available, individual edges cannot be validated.</p>
  </div>
</div>

## Broader significance

This work re-frames tail behaviour from nuisance to signal. Wherever extreme events propagate through a system with underlying causal structure, tail asymmetry offers a way to learn about that structure, in a regime that classical causal discovery methods were not designed for.

The guarantees are deliberately scoped. They hold for the recursive max-linear model without latent confounding, and depend on the first stage retaining the true connections. In practice, the estimated graphs are best read alongside domain knowledge.

<div class="d-cta">
  <h3 style="margin-top:0;">Read the paper</h3>
  <p style="margin-bottom:0;">Full theoretical development, proofs, simulation design, and the Danube and S&amp;P 500 case studies are available in the arXiv preprint.</p>
  <div class="d-cta-buttons">
    <a class="d-btn d-btn-primary" href="https://arxiv.org/abs/2604.21620" target="_blank" rel="noopener">arXiv:2604.21620</a>
    <a class="d-btn d-btn-ghost" href="https://arxiv.org/pdf/2604.21620" target="_blank" rel="noopener">PDF</a>
  </div>
</div>
