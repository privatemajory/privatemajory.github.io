---
title: Itinéraire à moindre coût
summary: Itinéraires les plus rapides à pied ou en moto entre villages ruraux de Madagascar.
status: Application web
year: "2026"
image_slug: lcpath
image_alt: Interface cartographique de l’application d’itinéraire piéton
app_url: https://apps.privatemajory.top/lcpath
stack:
  - Python
  - JavaScript
order: 1
permalink: /fr/projects/lcpath/
---

L’application estime l’itinéraire le plus rapide entre deux villages ruraux de Madagascar, en tenant compte de la pente et de la rugosité du sol.

## Fonctionnalités

- Choisir un point de départ et une destination par district, commune et village.
- Basculer entre la saison sèche et la saison des pluies.
- Marcher, ou combiner marche et moto, avec des vitesses ajustables.
- Consulter la distance, le temps de trajet, chaque étape et les traversées d’eau.
- Consulter les profils d’altitude, de pente et de vitesse.
- Dessiner des isochrones, traiter des trajets en lot et télécharger les résultats.

## Un trajet

Maromandia (commune d’Ankarimbelo) à Ifanirea, district d’Ikongo, saison sèche : 30,2 km en 3 h 54. Soit 5,4 km à pied et 24,8 km en moto, avec 8 traversées d’eau.

## Fonctionnement

Le trajet est calculé sur un modèle de terrain qui tient compte de la pente et de la rugosité du sol. Une application Flask calcule l’itinéraire, Leaflet affiche la carte et Chart.js trace les profils.
