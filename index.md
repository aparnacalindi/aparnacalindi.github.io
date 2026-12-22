---
layout: page
title: Home
hide_title: true
redirect_from:
  - /education/
  - /experience/
---

I am a PhD candidate in Cell and Molecular Biology at The University of Texas at Austin, working with [Dr. Lauren Ehrlich](https://ehrlichlab.squarespace.com/).

I am currently working on understanding the role of thymic dendritic cells in establishing [central tolerance](https://onlinelibrary.wiley.com/doi/full/10.1111/imr.70039).

Prior to joining UT Austin, I worked at the Harvard T. H. Chan School of Public Health and St. Jude Children's Research Hospital. I received my undergraduate degree in Chemistry from the University of Houston.

## Education

{% include timeline.html items=site.data.education %}

## Experience

{% include timeline.html items=site.data.experience %}

## Honors and Awards

<div class="timeline honors">
{% for honor in site.data.honors %}
  <div class="timeline-entry">
    <div class="timeline-dates">{{ honor.year }}</div>
    <div>{{ honor.title }}</div>
  </div>
{% endfor %}
</div>
