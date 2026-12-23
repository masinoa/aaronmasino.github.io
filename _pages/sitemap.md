---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

Browse the pages below or view the [XML sitemap]({{ base_path }}/sitemap.xml).

<h2>Pages</h2>
{% include archive-pages.html %}

{% for collection in site.collections %}
  {% if collection.output and collection.docs.size > 0 %}
    <h2>{{ collection.label | capitalize }}</h2>
    {% for post in collection.docs %}
      {% include archive-single.html %}
    {% endfor %}
  {% endif %}
{% endfor %}
