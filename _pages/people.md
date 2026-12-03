---
layout: page
permalink: /people/
title: People
description: researchers in this group.
nav: true
nav_order: 1
display_categories: [principal investigator, current, alumni]
horizontal: true
---

<!-- pages/projects.md -->
<div class="projects people-list">
{%- if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {%- for category in page.display_categories %}
  <h2 class="category">{{ category }}</h2>
  {%- assign categorized_projects = site.projects | where: "category", category -%}
  {%- assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal -%}
  <div class="container">
    <div class="row row-cols-1 row-cols-sm-2">
    {%- for project in sorted_projects -%}
      {% include projects_horizontal.html %}
    {%- endfor %}
    </div>
  </div>
  {%- else -%}
  <div class="grid">
    {%- for project in sorted_projects -%}
      {% include projects.html %}
    {%- endfor %}
  </div>
  {%- endif -%}
  {% endfor %}

{%- else -%}
<!-- Display projects without categories -->
  {%- assign sorted_projects = site.projects | sort: "importance" -%}
  <!-- Generate cards for each project -->
  {% if page.horizontal -%}
  <div class="container">
    <div class="row row-cols-1 row-cols-sm-2">
    {%- for project in sorted_projects -%}
      {% include projects_horizontal.html %}
    {%- endfor %}
    </div>
  </div>
  {%- else -%}
  <div class="grid">
    {%- for project in sorted_projects -%}
      {% include projects.html %}
    {%- endfor %}
  </div>
  {%- endif -%}
{%- endif -%}
</div>

Jung-Geun Chi (Current affiliation:  LG Electronics)

JuYong Lee (Current affiliation:  Yonsei University/KETI)

JungHoon Cho (Current affiliation:  Samsung Electronics)

Jin-Woo Jeong (Current affiliation:  HD Korea Shipbuilding & Offshore Engineering)

Donghyuk Seo (Current affiliation:  NR Lab)

Sebin Kim

Myeongjoo Kim (Current affiliation:  Cellames)

Chaehyun Kim

Sojeong Kim

Zahra Laraib
