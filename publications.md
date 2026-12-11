---
layout: page
title: Publications
permalink: /publications/
body_class: publications-page
---

{% assign pubs = site.data.publications %}

<div class="publications-page-inner">
  {% if pubs and pubs.size > 0 %}
  <div class="publications-list">
    {% for pub in pubs %}
    <article class="publication-item">
      <div class="publication-copy">
        <h2 class="publication-title">{{ pub.title }}.</h2>
        <p class="publication-authors">{{ pub.authors | escape | replace: 'Wu, L.', '<strong>Wu, L.</strong>' }} ({{ pub.year }}).</p>
        <p class="publication-citation-venue">{{ pub.venue | escape }}.</p>
        {% if pub.link and pub.link != "" %}
        <p class="publication-resource"><a href="{{ pub.link }}" target="_blank" rel="noopener noreferrer">{% if pub.doi %}DOI: {{ pub.doi }}{% else %}Paper (PDF){% endif %}</a></p>
        {% endif %}
      </div>
    </article>
    {% endfor %}
  </div>
  {% else %}
  <p>No publications listed yet.</p>
  {% endif %}
</div>
