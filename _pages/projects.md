---
layout: page
title: Research
permalink: /projects/
nav: true
nav_order: 1
description: Statistical inference, econometrics, and decision-making under uncertainty.
_styles: |
  .topic-row {display:grid;grid-template-columns: minmax(140px, 29%) 1fr;gap:1.6rem;align-items:center;padding:1.6rem 0;border-top:1px solid var(--global-divider-color);scroll-margin-top:5rem}
  .topic-row img {width:100%;background:white;padding:4px;border-radius:4px;cursor:zoom-in}
  .topic-row h2 {font-size:1.4rem;font-weight:500}
  .topic-row p {margin-bottom:.5rem}
  @media(max-width:560px){.topic-row{grid-template-columns:1fr;gap:1rem}.topic-row img{max-width:300px}}
---

<section class="topic-row" id="econometrics">
  <a href="{{ '/assets/img/publication_preview/frontier.svg' | relative_url }}" aria-label="Enlarge the diagram of noise and inefficiency relative to the production frontier">
    <img src="{{ '/assets/img/publication_preview/frontier.svg' | relative_url }}" alt="{{ site.data.illustration_alt['frontier.svg'] | escape }}">
  </a>
  <div>
    <h2>Model uncertainty in econometrics</h2>
    <p>Two models can fit the same production data equally well and still disagree about how much of a firm’s output shortfall reflects inefficiency. In our work on stochastic frontier analysis, we compared 27 models that combine three noise distributions with nine inefficiency distributions. I used cross-validated log scores to compare model selection and model averaging. I then used Monte Carlo simulations to assess how accurately each approach estimated inefficiency.</p>
    <a href="{{ '/publications/' | relative_url }}#chen2026frontier">Related paper &rarr;</a>
  </div>
</section>

<section class="topic-row" id="networks">
  <a href="{{ '/assets/img/publication_preview/multiplex-concept.svg' | relative_url }}" aria-label="Enlarge the network switching diagram">
    <img src="{{ '/assets/img/publication_preview/multiplex-concept.svg' | relative_url }}" alt="{{ site.data.illustration_alt['multiplex-concept.svg'] | escape }}">
  </a>
  <div>
    <h2>Network dynamics and collective behavior</h2>
    <p>We often discuss the same issue with different people online and in person. We modeled opinion formation as a coordination game on a multiplex network in which individuals alternate between these two settings. Switching can prevent consensus even when each network alone would lead to agreement. I combined mixing-time bounds with spectral analysis to quantify how the frequency of switching affects the rate of convergence.</p>
    <a href="{{ '/publications/' | relative_url }}#shiu2026coordination">Related paper &rarr;</a>
  </div>
</section>

<section class="topic-row" id="finance">
  <a href="{{ '/assets/img/publication_preview/hawkes-concept.svg' | relative_url }}" aria-label="Enlarge the Hawkes option pricing diagram">
    <img src="{{ '/assets/img/publication_preview/hawkes-concept.svg' | relative_url }}" alt="{{ site.data.illustration_alt['hawkes-concept.svg'] | escape }}">
  </a>
  <div>
    <h2>Clustered jumps and option pricing</h2>
    <p>Market shocks tend to cluster in time. To capture this dependence, I modeled jump arrivals using a self-exciting Hawkes process, in which each jump temporarily raises the intensity of future arrivals. I used a recursion for the derivatives of the probability generating function to derive the exact jump-count distribution and price European options.</p>
    <a href="{{ '/publications/' | relative_url }}#miaohawkes">Related paper &rarr;</a>
  </div>
</section>

<section class="topic-row" id="control">
  <a href="{{ '/assets/img/publication_preview/safety-concept.svg' | relative_url }}" aria-label="Enlarge the stochastic safety diagram">
    <img src="{{ '/assets/img/publication_preview/safety-concept.svg' | relative_url }}" alt="{{ site.data.illustration_alt['safety-concept.svg'] | escape }}">
  </a>
  <div>
    <h2>Stochastic control with limited memory</h2>
    <p>How much of a system’s history do we need to assess its present risk? At CMU, I derived probabilistic safety guarantees for stochastic fractional-order systems with long-range memory. Our safety certificate uses a finite history to determine which control actions keep risk within a prescribed bound. This work led me to ask which guarantees remain valid when we must also estimate the dynamics from limited observations.</p>
    <a href="{{ '/publications/' | relative_url }}#zhangsafety">Related paper &rarr;</a>
  </div>
</section>
