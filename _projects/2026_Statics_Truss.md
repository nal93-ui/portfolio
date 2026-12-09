---
layout: project
title: Statics Truss
description: Class project with Trusses
technologies: 
featured: false   # change to true to always show this project on your home page
image: /assets/images/Truss_Bridge.jpg
---
As part of a class project I created a statics truss to solve a bridge problem.


How I solved the problem is in the image.
- Truss analysis
- Deflection Analysis
- Material Analysis

{% assign folder = '/assets/images/' %}
{% for i in (1..7) %}
<img src="{{ folder | append: i | append: '.png' | relative_url }}"
     alt="Statics truss solution, page {{ i }}"
     style="width:100%; margin-bottom:1rem;">
{% endfor %}


