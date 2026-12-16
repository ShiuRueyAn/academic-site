---
layout: page
title: Research
permalink: /projects/
nav: true
nav_order: 1
description: Selected projects in probability, economics, and control.
_styles: |
  .topic-row {display:grid;grid-template-columns: minmax(140px, 29%) 1fr;gap:1.6rem;align-items:center;padding:1.6rem 0;border-top:1px solid var(--global-divider-color)}
  .topic-row img {width:100%;background:white;padding:4px;border-radius:4px;cursor:zoom-in}
  .topic-row h2 {font-size:1.4rem;font-weight:500}
  .topic-row p {margin-bottom:.5rem}
  @media(max-width:560px){.topic-row{grid-template-columns:1fr;gap:1rem}.topic-row img{max-width:300px}}
---

<section class="topic-row">
  <a href="{{ '/assets/img/publication_preview/multiplex.webp' | relative_url }}" aria-label="View full figure for opinion trajectories at three network switching intervals">
    <img src="{{ '/assets/img/publication_preview/multiplex.webp' | relative_url }}" alt="Opinion trajectories at three network switching intervals">
  </a>
  <div>
    <h2>Network dynamics</h2>
    <p>I modeled opinion formation as a coordination game on two networks. Switching between them can prevent consensus even when each network alone would lead to agreement. I used mixing times and spectral analysis to study how the switching frequency affects convergence.</p>
    <a href="{{ '/publications/' | relative_url }}#shiu2026coordination">Related paper &rarr;</a>
  </div>
</section>

<section class="topic-row">
  <a href="{{ '/assets/img/publication_preview/frontier.webp' | relative_url }}" aria-label="View full figure for noise and inefficiency densities in stochastic frontier models">
    <img src="{{ '/assets/img/publication_preview/frontier.webp' | relative_url }}" alt="Noise and inefficiency densities in stochastic frontier models">
  </a>
  <div>
    <h2>Econometrics</h2>
    <p>In stochastic frontier models, the same gap in output can reflect random noise or inefficiency. I compared model selection and averaging using cross-validated log scores and Monte Carlo simulations to assess how well each approach estimates inefficiency.</p>
    <a href="{{ '/publications/' | relative_url }}#chen2026frontier">Related paper &rarr;</a>
  </div>
</section>

<section class="topic-row">
  <a href="{{ '/assets/img/publication_preview/hawkes.webp' | relative_url }}" aria-label="View full figure for jump-count probabilities under hawkes and poisson arrivals">
    <img src="{{ '/assets/img/publication_preview/hawkes.webp' | relative_url }}" alt="Jump-count probabilities under Hawkes and Poisson arrivals">
  </a>
  <div>
    <h2>Mathematical finance</h2>
    <p>A market shock can raise the likelihood of further shocks. I modeled jump arrivals with a self-exciting Hawkes process and derived a recursion for the jump-count distribution to price European options.</p>
    <a href="{{ '/publications/' | relative_url }}#miaohawkes">Related paper &rarr;</a>
  </div>
</section>

<section class="topic-row">
  <a href="{{ '/assets/img/publication_preview/safety.webp' | relative_url }}" aria-label="View full figure for safety probabilities over time for different memory lengths">
    <img src="{{ '/assets/img/publication_preview/safety.webp' | relative_url }}" alt="Safety probabilities over time for different memory lengths">
  </a>
  <div>
    <h2>Stochastic control</h2>
    <p>In fractional-order systems, past disturbances can influence present risk long after they occur. I worked on probabilistic safety certificates for these systems and studied how limited access to their history affects the guarantees we can derive.</p>
    <a href="{{ '/publications/' | relative_url }}#zhangsafety">Related paper &rarr;</a>
  </div>
</section>
