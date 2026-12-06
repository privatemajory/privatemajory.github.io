---
title: Itinéraire à moindre coût
summary: Application estimant les itinéraires piétons en milieu rural malgache à partir du relief et de la rugosité du terrain.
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

L’application estime un itinéraire piéton entre deux points en milieu rural malgache en tenant compte du terrain.

Plutôt que de considérer chaque kilomètre de la même manière, elle utilise l’altitude et la rugosité du sol pour estimer un trajet à moindre coût. La carte affiche l’itinéraire et un profil présente sa distance et son altitude.

## Fonctionnalités

- Choisir les points de départ et d’arrivée directement sur la carte.
- Estimer l’itinéraire piéton le plus rapide selon le terrain.
- Lire la distance et le profil altimétrique du trajet choisi.
- Comparer les changements d’itinéraire lorsque les points sont déplacés.

## Fonctionnement

Le trajet est calculé sur un modèle de terrain tenant compte de la pente et de la rugosité du sol. Leaflet affiche la carte, une application Flask calcule le trajet et Chart.js trace le profil.

L’application est conçue pour Madagascar rural, où les fortes pentes et les sols irréguliers influencent le temps de déplacement.

## Essayer

Ouvrir l’application sur [apps.privatemajory.top/lcpath](https://apps.privatemajory.top/lcpath).
