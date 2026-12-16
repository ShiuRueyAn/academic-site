---
layout: page
permalink: /publications/
title: Publications
description: Journal articles, preprints, ongoing research, and conference presentations.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<div class="publications">

<h2 class="year">Journal articles</h2>
{% bibliography -q @*[type=journal]* %}

<h2 class="year">Preprints</h2>
{% bibliography -q @*[type=preprint]* %}

<h2 class="year">Manuscripts and work in progress</h2>
{% bibliography -q @*[type=working]* %}

<h2 class="year">Conference papers and presentations</h2>
{% bibliography -q @*[type=conference]* %}

</div>
