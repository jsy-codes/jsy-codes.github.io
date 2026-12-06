---
layout: page
title: 카테고리
permalink: /categories/
---

{% for pj in site.project_order %}{% assign plist = site.categories[pj] %}{% if plist %}
<h2 id="{{ pj | slugify: 'raw' }}">{{ pj }} <small>({{ plist.size }})</small></h2>
{% for pr in site.data.projects %}{% if pr.name == pj %}<p>{{ pr.desc }}{% if pr.url %} <a href="{{ pr.url }}">저장소</a>{% endif %}</p>{% endif %}{% endfor %}
{% for tp in site.topic_order %}{% assign shown = false %}{% for p in plist reversed %}{% if p.categories contains tp %}{% unless shown %}<h3>{{ tp }}</h3><ul>{% assign shown = true %}{% endunless %}
  <li><a href="{{ p.url | relative_url }}">{{ p.title }}</a> <small>{{ p.date | date: "%Y-%m-%d" }}</small></li>{% endif %}{% endfor %}{% if shown %}</ul>{% endif %}{% endfor %}
{% endif %}{% endfor %}
