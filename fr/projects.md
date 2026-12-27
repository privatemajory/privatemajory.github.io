---
layout: page
title: Projets
permalink: /fr/projects/
lang: fr
translation_key: projects
summary: "Outils SIG adaptés aux réalités malgaches."
description: "Applications de cartographie web réalisées par Dolly Andriatsiferana."
---

<div class="project-grid">
  {%- assign projects = site.projects_fr | sort: "order" -%}
  {%- for project in projects -%}
    {% include project-card.html project=project level=2 %}
  {%- endfor -%}
</div>
