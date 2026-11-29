---
title: Roadmap
summary: A web app for road travel planning in Madagascar.
status: Web application
year: "2024"
image_slug: roadmap
image_alt: Map interface of the road travel planning app
app_url: https://roadmap.privatemajory.top
stack:
  - Python
  - JavaScript
order: 2
permalink: /projects/roadmap/
---

The app estimates a driving route between towns and villages in Madagascar, taking road conditions and travel time into account.

It calculates the quickest practical route using the road network, estimated speeds, season, vehicle type and road conditions. The map shows the selected route, nearby points of interest and nearby places, while the topographic profile displays elevation along the journey.

## What it does

- Choose a departure point and destination.
- Add intermediate stops and pauses.
- Account for the wet or dry season, vehicle type and road conditions.
- Compare distances, estimated travel times and confidence ranges.
- Explore points of interest such as fuel stations, pharmacies, restaurants and hotels.
- Export the route as Excel, KML or a static map.

## How it works

The route is calculated from a road network prepared from OpenStreetMap data. Road classes, GPS observations, seasonal conditions, elevation and ferries or fords contribute to the travel estimate.

## Try it

Try the app at [roadmap.privatemajory.top](https://roadmap.privatemajory.top)