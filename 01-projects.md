---
layout: page
title: Projects
permalink: /projects/
lang: en
translation_key: projects
summary: "Small GIS tools thought for the malagasy context."
description: "Web mapping tools by Dolly Andriatsiferana, including an app for estimating walking routes in rural Madagascar."
---

<div class="project-grid">
  {%- assign projects = site.projects | sort: "order" -%}
  {%- for project in projects -%}
    {% include project-card.html project=project level=2 %}
  {%- endfor -%}
</div>
