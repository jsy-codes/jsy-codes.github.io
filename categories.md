---
layout: page
title: 카테고리
permalink: /categories/
---

<p class="cat-chips">
{%- for name in site.category_order %}{% assign list = site.categories[name] %}{% if list %}<a href="#{{ name | slugify: 'raw' }}">{{ name }} ({{ list.size }})</a>{% endif %}{% endfor -%}
</p>

{% for name in site.category_order %}{% assign list = site.categories[name] %}{% if list %}
<h2 id="{{ name | slugify: 'raw' }}">{{ name }}</h2>

<ul>
{%- for p in list reversed %}
  <li><a href="{{ p.url | relative_url }}">{{ p.title }}</a> <small>{{ p.date | date: "%Y-%m-%d" }}</small></li>
{%- endfor %}
</ul>
{% endif %}{% endfor %}
