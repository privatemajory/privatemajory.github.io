---
title: Roadmap
summary: Application web de planification d’itinéraires routiers à Madagascar.
status: Application web
year: "2024"
image_slug: roadmap
image_alt: Interface cartographique de l’application de planification routière
app_url: https://roadmap.privatemajory.top
stack:
  - Python
  - JavaScript
order: 2
permalink: /fr/projects/roadmap/
---

L’application estime un itinéraire routier entre villes et villages malgaches en tenant compte de l’état des routes et du temps de trajet.

Elle calcule l’itinéraire praticable le plus rapide à partir du réseau routier, des vitesses estimées, de la saison, du véhicule et des conditions de circulation. La carte affiche l’itinéraire, les points d’intérêt voisins et le profil topographique du parcours.

## Fonctionnalités

- Choisir un lieu de départ et une destination.
- Ajouter des étapes et des pauses.
- Prendre en compte la saison humide ou sèche, le type de véhicule et l’état des routes.
- Comparer distances, temps estimés et plages de confiance.
- Explorer les stations-service, pharmacies, restaurants et hôtels proches.
- Exporter l’itinéraire en Excel, KML ou carte statique.

## Fonctionnement

Le trajet est calculé à partir d’un réseau routier préparé avec les données OpenStreetMap. Les classes de routes, observations GPS, saisons, altitude et traversées en bac ou à gué contribuent à l’estimation.

## Essayer

Ouvrir l’application sur [roadmap.privatemajory.top](https://roadmap.privatemajory.top).
