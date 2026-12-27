---
layout: page
title: Datasets
permalink: /fr/datasets/
lang: fr
translation_key: datasets
summary: "Datasets géographiques gratuits sur Madagascar, prêts à être réutilisés."
description: "Données ouvertes sur Madagascar : population, écoles, énergie, routes, lacs et établissements."
---

<p class="lede">Téléchargez les datasets et vérifiez leurs champs, systèmes de coordonnées, sources et licences avant utilisation.</p>

{% include dataset-table.html %}

<section class="catalog-links">
  <h2>Télécharger le catalogue</h2>
  <p>Téléchargez le catalogue complet au format JSON ou CSV, ou le JSON d’un seul dataset.</p>
  <ul>
    <li><a href="{{ '/datasets/catalog.json' | relative_url }}"><code>catalog.json</code></a> : tous les datasets</li>
    <li><a href="{{ '/datasets/catalog.csv' | relative_url }}"><code>catalog.csv</code></a> : une ligne par dataset</li>
  </ul>
  <p class="muted">Tous les fichiers sont encodés en UTF-8 et séparés par des virgules.</p>
</section>
