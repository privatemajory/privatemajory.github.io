---
layout: page
title: À propos
permalink: /fr/about/
lang: fr
translation_key: about
summary: "Géographe et spécialiste SIG basé à Madagascar."
description: "Dolly Andriatsiferana est géographe et spécialiste SIG à Madagascar."
experience_start_date: "2018-04-01"
---

{%- assign experience_start_year = page.experience_start_date | date: "%Y" | plus: 0 -%}
{%- assign experience_years = site.time | date: "%Y" | plus: 0 | minus: experience_start_year -%}

<section class="about-intro">
  <figure class="about-portrait">
    <picture>
      <source type="image/webp" srcset="{{ '/assets/images/profile/portrait-480.webp' | relative_url }} 480w, {{ '/assets/images/profile/portrait-900.webp' | relative_url }} 900w" sizes="(min-width: 860px) 34vw, 90vw">
      <img src="{{ '/assets/images/profile/portrait-480.jpg' | relative_url }}" alt="Portrait de Dolly Andriatsiferana" loading="eager" decoding="async">
    </picture>
  </figure>
  <div class="about-intro__text">
    <p>Je suis géographe, spécialiste des SIG et des données ouvertes. Depuis {{ experience_years }} ans, je collecte, analyse et prépare des données géospatiales pour des organisations travaillant dans la santé communautaire, la réponse humanitaire et le développement local.</p>
    <p>Mon travail concerne principalement Madagascar : son environnement physique, ses établissements humains et leurs interactions. J’accorde de l’importance aux cartes qui expliquent les données et répondent clairement à une question géographique.</p>
  </div>
</section>

<div class="about-sections">
  <section class="about-block">
    <h2>Ce que je fais</h2>
    <ul>
      <li>Cartographie et visualisation de données</li>
      <li>Traitement des données et analyses spatiales</li>
      <li>Cartographie web</li>
      <li>Données ouvertes</li>
    </ul>
  </section>
  <section class="about-block">
    <h2>Outils</h2>
    <ul>
      <li>QGIS · GRASS GIS · ArcGIS Pro · Tableau · Dash</li>
      <li>FME · PostGIS · Python</li>
      <li>Leaflet.js · ArcGIS Online · Flask · GeoServer</li>
      <li>OpenStreetMap · Wikidata</li>
    </ul>
  </section>
  <section class="about-block">
    <h2>Autres liens</h2>
    <ul>
      {%- for link in site.data.social -%}
        <li><a href="{{ link.url }}"{% unless link.url contains 'mailto:' %} target="_blank" rel="me noopener"{% endunless %}>{{ link.title }}</a></li>
      {%- endfor -%}
    </ul>
  </section>
</div>

<section class="about-block about-work">
  <h2>Sélection de travaux</h2>
  <div class="about-work__links">
    <a class="link-arrow" href="{{ '/fr/gallery/' | relative_url }}">Cartes{% include icon.html name="arrow-right" class="icon" %}</a>
    <a class="link-arrow" href="{{ '/fr/projects/' | relative_url }}">Applications web{% include icon.html name="arrow-right" class="icon" %}</a>
    <a class="link-arrow" href="{{ '/fr/datasets/' | relative_url }}">Données ouvertes{% include icon.html name="arrow-right" class="icon" %}</a>
  </div>
</section>
