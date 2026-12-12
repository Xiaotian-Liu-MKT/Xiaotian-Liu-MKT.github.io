---
permalink: /
title: ""
layout: single
author_profile: false
classes: wide profile-page
---

{% assign site_profile = site.data.site_profile %}
{% include site-profile-styles.html %}

<div class="xl">
  <header class="xl-cover">
    <div class="xl-cover__text">
      <p class="xl-mono xl-cover__kicker"><span>Marketing · AI · Consumer behaviour</span><span>{{ site_profile.profile.location }}</span></p>
      <h1 class="xl-cover__name">Xiaotian <em>Liu</em></h1>
      <p class="xl-cover__role">{{ site_profile.profile.role }}</p>
      <p class="xl-mono xl-cover__status"><b>Doctoral status</b> — {{ site_profile.profile.doctoral_status }}</p>
      <ul class="xl-links">
        <li><a class="xl-cta" href="{{ site.baseurl }}/files/Xiaotian_Liu_CV.pdf">Download CV</a></li>
        <li><a href="mailto:{{ site_profile.profile.email }}">Email</a></li>
        <li><a href="{{ site_profile.profile.scholar }}">Google Scholar</a></li>
        <li><a href="{{ site_profile.profile.orcid }}">ORCID</a></li>
        <li><a href="{{ site_profile.profile.linkedin }}">LinkedIn</a></li>
        <li><a href="{{ site_profile.profile.github }}">GitHub</a></li>
      </ul>
    </div>
    <figure class="xl-cover__portrait"><img src="{{ site.baseurl }}/images/profile-2026-web.jpg" alt="Portrait of Xiaotian Liu" width="480" height="609"></figure>
  </header>

  <section class="xl-abstract">
    <p class="xl-label">Research</p>
    <div>
      <p class="xl-abstract__text">{{ site_profile.profile.research_statement }}</p>
      <p class="xl-abstract__methods">{{ site_profile.profile.methods }}</p>
    </div>
  </section>

  <section class="xl-map-wrap">
    <p class="xl-label">Three overlapping directions</p>
    <div class="xl-map">
      <ol class="xl-map__legend">
        {% for dir in site_profile.research_directions %}
        <li><b>{{ dir.title }}</b><span>{{ dir.summary }}</span></li>
        {% endfor %}
      </ol>
      <div class="xl-map__head" aria-hidden="true">
        <span></span>
        {% for dir in site_profile.research_directions %}<span class="xl-map__col"><i></i><em>{{ dir.title }}</em></span>{% endfor %}
      </div>
      <ol class="xl-map__rows">
        {% for paper in site_profile.research_map %}
        <li class="xl-map__row">
          <div class="xl-map__paper">{% if paper.doi %}<a href="{{ paper.doi }}">{{ paper.title }}</a>{% else %}{{ paper.title }}{% endif %}<span class="xl-venue"><b>{{ paper.venue }}</b> · {{ paper.status }}</span></div>
          <span class="xl-dot{% if paper.ai %} is-on{% endif %}"{% if paper.ai %} role="img" aria-label="AI in marketing"{% endif %}></span>
          <span class="xl-dot{% if paper.service %} is-on{% endif %}"{% if paper.service %} role="img" aria-label="Service and prosocial behaviour"{% endif %}></span>
          <span class="xl-dot{% if paper.platform %} is-on{% endif %}"{% if paper.platform %} role="img" aria-label="Digital platforms and pricing"{% endif %}></span>
        </li>
        {% endfor %}
      </ol>
    </div>
  </section>

  <nav class="xl-index" aria-label="Sections">
    <a href="{{ site.baseurl }}/publications/"><strong>Publications</strong><span>{{ site_profile.featured_publications | size }} journal articles, {{ site_profile.revise_resubmit | size }} manuscripts in revision, and the full pipeline.</span></a>
    <a href="{{ site.baseurl }}/teaching/"><strong>Teaching</strong><span>Digital marketing, consumer research, and business analytics at The University of Queensland.</span></a>
    <a href="{{ site.baseurl }}/service/"><strong>Service &amp; tools</strong><span>Academic service, co-supervision, industry engagement, and open research software.</span></a>
    <a href="{{ site.baseurl }}/cv-json/"><strong>CV</strong><span>Education, funding, research training, and the full CV as a PDF.</span></a>
  </nav>
</div>
