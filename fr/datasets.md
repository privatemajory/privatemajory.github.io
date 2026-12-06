---
layout: page
title: Datasets
permalink: /fr/datasets/
lang: fr
translation_key: datasets
summary: "Datasets géographiques gratuits sur Madagascar, prêts à être réutilisés."
description: "Données ouvertes sur Madagascar : population, écoles, énergie, routes, lacs et établissements."
---

{%- assign datasets = site.data.datasets -%}
{%- assign formats = datasets | map: "primary_format" | uniq -%}

<p class="lede">Téléchargez les datasets et vérifiez leurs champs, systèmes de coordonnées, sources et licences avant utilisation.</p>

<div class="catalog" data-catalog>
  <div class="catalog__controls">
    <div class="catalog__search">
      <label class="visually-hidden" for="dataset-search">Rechercher des datasets</label>
      {% include icon.html name="compass" class="icon catalog__search-icon" %}
      <input type="search"
             id="dataset-search"
             placeholder="Rechercher par nom, champ ou mot-clé…"
             autocomplete="off"
             data-dataset-search>
    </div>
    <div class="catalog__filters">
      <div class="filter-group" role="group" aria-label="Filtrer par thème">
        <button class="filter" type="button" data-dataset-theme="all" aria-pressed="true">Tout<span>{{ datasets.size }}</span></button>
        {%- for theme in site.data.dataset_themes -%}
          {%- assign count = datasets | where: "theme", theme.slug | size -%}
          {%- if count > 0 -%}
            <button class="filter" type="button" data-dataset-theme="{{ theme.slug }}" aria-pressed="false">
              {{ theme.label_fr | default: theme.label }}<span>{{ count }}</span>
            </button>
          {%- endif -%}
        {%- endfor -%}
      </div>
      <div class="filter-group" role="group" aria-label="Filtrer par format">
        <button class="filter" type="button" data-dataset-format="all" aria-pressed="true">Tous les formats</button>
        {%- for format in formats -%}
          {%- assign count = datasets | where: "primary_format", format | size -%}
          <button class="filter" type="button" data-dataset-format="{{ format }}" aria-pressed="false">{{ format }}<span>{{ count }}</span></button>
        {%- endfor -%}
      </div>
    </div>
    <div class="catalog__sort">
      <label for="dataset-sort">Trier</label>
      <select id="dataset-sort" data-dataset-sort>
        <option value="theme">Thème</option>
        <option value="title">Titre</option>
        <option value="records">Enregistrements</option>
        <option value="newest">Plus récent</option>
      </select>
    </div>
  </div>
  <p class="catalog__count" role="status" data-dataset-count></p>
  <div class="dataset-grid" data-dataset-grid>
    {%- for dataset in datasets -%}
      {% include dataset-card.html dataset=dataset level=2 %}
    {%- endfor -%}
  </div>
  <p class="catalog__empty" data-dataset-empty hidden>
    Aucun dataset ne correspond à ces filtres.
    <button class="link-arrow" type="button" data-dataset-reset>Réinitialiser les filtres</button>
  </p>
</div>

<section class="catalog-links">
  <h2>Télécharger le catalogue</h2>
  <p>Téléchargez le catalogue complet au format JSON ou CSV, ou le JSON d’un seul dataset.</p>
  <ul>
    <li><a href="{{ '/datasets/catalog.json' | relative_url }}"><code>catalog.json</code></a> : tous les datasets</li>
    <li><a href="{{ '/datasets/catalog.csv' | relative_url }}"><code>catalog.csv</code></a> : une ligne par dataset</li>
  </ul>
  <p class="muted">Tous les fichiers sont encodés en UTF-8 et séparés par des virgules.</p>
</section>
