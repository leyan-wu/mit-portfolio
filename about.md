---
layout: page
title: About
permalink: /about/
body_class: about-page
---

{% assign profile = site.data.profile %}

<div class="about-editorial">
  <p class="about-lede">{{ profile.identity }}</p>

  <section class="about-section about-vision" aria-labelledby="about-vision-title">
    <h2 id="about-vision-title">Supporting exploration and reflection.</h2>
    <p class="about-vision-statement">{{ profile.vision }}</p>
    <p>{{ profile.vision_note }}</p>
    <p><a href="{{ '/creative/' | relative_url }}">Explore my creative practice</a></p>
  </section>

  <div class="about-two-column">
    <section class="about-section" aria-labelledby="about-interests-title">
      <h2 id="about-interests-title">Research interests</h2>
      <ol class="numbered-notes">
        {% for item in profile.interests %}<li>{{ item }}</li>{% endfor %}
      </ol>
    </section>

    <section class="about-section" aria-labelledby="about-methods-title">
      <h2 id="about-methods-title">Methods</h2>
      <ol class="numbered-notes">
        {% for item in profile.methods %}<li>{{ item }}</li>{% endfor %}
      </ol>
    </section>
  </div>

  <section class="about-section about-goals" aria-labelledby="about-goals-title">
    <h2 id="about-goals-title">Where this work is going</h2>
    <p>{{ profile.looking_for }} <a href="mailto:lw403@duke.edu">Get in touch →</a></p>
    {% if profile.cv and profile.cv != "" %}<p><a href="{{ profile.cv | relative_url }}" target="_blank" rel="noopener">Download CV (PDF)</a></p>{% endif %}
  </section>

</div>
