---
layout: page
title: Blog
permalink: /fr/blog/
lang: fr
translation_key: blog
summary: "Notes sur les flux de travail SIG, OpenStreetMap et les cartes."
description: "Articles sur les flux de travail SIG et l’analyse géographique."
---

{%- if site.posts.size > 0 -%}
<ul class="post-list">
  {%- for post in site.posts -%}
    {%- assign post_lang = post.lang | default: "en" -%}
    {%- assign words = post.content | strip_html | number_of_words -%}
    {%- assign reading = words | divided_by: 200 | at_least: 1 -%}
    {%- assign thumb = post.thumb | default: post.image -%}
    <li>
      <a class="post-item" href="{{ post.url | relative_url }}">
        {%- if thumb -%}
          <span class="post-item__thumb">
            <img src="{{ thumb | relative_url }}" alt="" width="320" height="320" loading="lazy" decoding="async">
          </span>
        {%- endif -%}
        <div class="post-item__body">
          <span class="post-meta">
            <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%-d %b %Y" }}</time>
            <span class="sep"></span>
            <span>{{ reading }} min</span>
            <span class="sep"></span>
            <span>{% if post_lang == "fr" %}Français{% else %}English{% endif %}</span>
          </span>
          <h2 class="post-item__title">{{ post.title | escape }}</h2>
          {%- if post.description -%}<span class="post-item__excerpt">{{ post.description }}</span>{%- endif -%}
        </div>
      </a>
    </li>
  {%- endfor -%}
</ul>
{%- else -%}
<p class="lede">{{ site.data.translations.fr.no_posts }}</p>
{%- endif -%}
