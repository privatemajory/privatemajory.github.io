---
layout: page
title: Datasets
permalink: /datasets/
lang: en
translation_key: datasets
summary: "Free geospatial datasets for Madagascar, packaged for reuse."
description: "Free datasets about Madagascar: population, schools, power plants, lakes, roads and Bank of Africa offices. CSV and shapefile, with field schemas and previews."
---

<p class="lede">Download the datasets and check their fields, coordinate systems, sources and licences before using them.</p>

{% include dataset-table.html %}

<section class="catalog-links">
  <h2>Download the catalog</h2>
  <p>Download the full catalog as JSON or CSV, or get the JSON for a single dataset.</p>
  <ul>
    <li><a href="{{ '/datasets/catalog.json' | relative_url }}"><code>catalog.json</code></a>: every dataset with its fields, licence and file list</li>
    <li><a href="{{ '/datasets/catalog.csv' | relative_url }}"><code>catalog.csv</code></a>: one row per dataset</li>
    <li><code>/datasets/&lt;slug&gt;.json</code>: a single dataset, for example <a href="{{ '/datasets/lakes.json' | relative_url }}"><code>lakes.json</code></a></li>
  </ul>
  <p class="muted">Every file is UTF-8 and comma-delimited. Archives keep their original filenames, so existing download links continue to work.</p>
</section>
