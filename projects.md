---
layout: page
title: Research
permalink: /projects/
body_class: research-page
---

{% assign projects = site.data.projects %}

<div class="projects-page">
  {% if projects.size > 0 %}
  <section class="research-project-list" aria-label="Research projects">
    <div class="projects-grid">
      {% for p in projects %}
      <article class="project-card{% if p.flagship %} is-flagship{% endif %}">
        {% if p.image and p.image != "" %}
        <a class="project-card-image" href="{{ '/research/' | append: p.slug | append: '/' | relative_url }}" aria-label="Read {{ p.name }} case study">
          <img src="{{ p.image | relative_url }}" alt="" loading="{% if p.flagship %}eager{% else %}lazy{% endif %}">
        </a>
        {% endif %}
        <div class="project-card-content">
          <p class="project-period">{{ p.research_type }} · {{ p.period }}</p>
          <h3 class="project-title">
            <a href="{{ '/research/' | append: p.slug | append: '/' | relative_url }}">{{ p.name }}</a>
          </h3>
          {% if p.brief %}<p class="project-brief">{{ p.brief }}</p>{% endif %}
          {% if p.insight %}<p class="project-insight"><span>Key insight</span>{{ p.insight }}</p>{% endif %}
          <a class="text-arrow" href="{{ '/research/' | append: p.slug | append: '/' | relative_url }}">Read case study <span>→</span></a>
        </div>
      </article>
      {% endfor %}
    </div>
  </section>
  {% endif %}
</div>
