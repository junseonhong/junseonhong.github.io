---
layout: page
permalink: /publications/
title: Publications
nav: true
nav_order: 2
---

<style>
  .publications h4 {
    font-size: 1.1rem;
    font-weight: 600;
    margin-top: 1.5rem;
    margin-bottom: 0.3rem;
    }

  .publications h2.bibliography {
    text-align: right;
    color: var(--global-text-color-light);
    font-size: 1.2rem;
    font-weight: 300;
    border-top: none;
    border-bottom: 1px solid var(--global-divider-color);
    margin-top: 0.2rem;
    margin-bottom: 0.5rem;
    padding: 0;
  }

  .publications ol.bibliography {
    margin-top: 0.3rem;
  }
</style>

<div class="publications">

<h4>Refereed Journal Papers</h4>

{% bibliography --group_by year --group_order descending -q @*[category=journal] %}

<h4>Refereed Conference Proceedings</h4>

{% bibliography --group_by year --group_order descending -q @*[category=proceedings] %}

<h4>Working Papers / Other Manuscripts</h4>

{% bibliography --group_by year --group_order descending -q @*[category=working] %}

<h4>Theses</h4>

{% bibliography --group_by year --group_order descending -q @*[category=thesis] %}

</div>