---
title: Least cost itinerary
summary: Quickest routes on foot or by motorbike between villages in rural Madagascar.
status: Web application
year: "2026"
image_slug: lcpath
image_alt: Map interface of the point-to-point walking route app
app_url: https://apps.privatemajory.top/lcpath
stack:
  - Python
  - JavaScript
order: 1
permalink: /projects/lcpath/
---

The app estimates the quickest route between two villages in rural Madagascar, taking slope and ground roughness into account.

## What it does

- Choose a start and destination by district, commune and village.
- Switch between the dry and rainy seasons.
- Walk, or combine walking and motorbike, with adjustable speeds.
- See distance, travel time, each stage and the water crossings.
- Read the altitude, slope and speed profiles.
- Draw isochrones, process trips in bulk and download results.

## One trip

Maromandia (Ankarimbelo commune) to Ifanirea, Ikongo district, dry season: 30.2 km in 3 h 54. That is 5.4 km on foot and 24.8 km by motorbike, with 8 water crossings.

## How it works

The route is calculated over a terrain model that accounts for slope and ground roughness. A Flask app calculates the route, Leaflet displays the map and Chart.js draws the profiles.
