---
layout: page
title: Jeux de données
permalink: /fr/datasets/
lang: fr
translation_key: datasets
summary: "Jeux de données géographiques gratuits sur Madagascar."
description: "Données ouvertes sur Madagascar : population, écoles, centrales électriques, routes, lacs et établissements."
---

<p class="lede">Téléchargez les jeux de données et vérifiez leurs champs, systèmes de coordonnées, sources et licences avant utilisation.</p>

{% include dataset-table.html %}

<section class="catalog-links">
  <h2>Télécharger le catalogue</h2>
  <p>Téléchargez le catalogue complet au format JSON ou CSV, ou les données d’un seul jeu au format JSON.</p>
  <ul>
    <li><a href="{{ '/datasets/catalog.json' | relative_url }}"><code>catalog.json</code></a> : tous les jeux de données</li>
    <li><a href="{{ '/datasets/catalog.csv' | relative_url }}"><code>catalog.csv</code></a> : une ligne par jeu de données</li>
  </ul>
  <p class="muted">Tous les fichiers sont encodés en UTF-8 et séparés par des virgules.</p>
</section>
