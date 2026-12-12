---
permalink: /
title: ""
layout: single
author_profile: false
classes: wide profile-page
---

{% assign site_profile = site.data.site_profile %}
{% include site-profile-styles.html %}

<div class="profile-shell">
  <header class="profile-hero profile-hero--photo">
    <div class="profile-hero-text">
      <p class="profile-eyebrow">Marketing · AI · Consumer Behaviour</p>
      <h1>{{ site_profile.profile.name }}</h1>
      <p class="profile-role">{{ site_profile.profile.role }} · {{ site_profile.profile.location }}</p>
      <ul class="profile-links">
        <li><a href="mailto:{{ site_profile.profile.email }}">Email</a></li>
        <li><a href="{{ site_profile.profile.scholar }}">Google Scholar</a></li>
        <li><a href="{{ site_profile.profile.orcid }}">ORCID</a></li>
        <li><a href="{{ site_profile.profile.linkedin }}">LinkedIn</a></li>
        <li><a href="{{ site_profile.profile.github }}">GitHub</a></li>
        <li><a class="profile-button--primary" href="{{ site.baseurl }}/files/Xiaotian_Liu_CV.pdf">Download CV</a></li>
      </ul>
    </div>
    <img class="profile-portrait" src="{{ site.baseurl }}/images/profile-2026-web.jpg" alt="Portrait of Xiaotian Liu" width="480" height="609">
  </header>

  <section class="profile-section">
    <div class="profile-section-heading">
      <p class="profile-section-kicker">01</p>
      <h2>Research profile</h2>
    </div>
    <p class="profile-lead">{{ site_profile.profile.research_statement }}</p>
    <p class="profile-meta"><strong>Methods:</strong> {{ site_profile.profile.methods }}<br><strong>Doctoral status:</strong> {{ site_profile.profile.doctoral_status }}</p>
  </section>

  <section class="profile-section">
    <div class="profile-section-heading">
      <p class="profile-section-kicker">02</p>
      <h2>Research streams</h2>
    </div>
    <div class="profile-streams">
      {% for stream in site_profile.research_streams %}
      <article class="profile-stream">
        <h3>{{ stream.title }}</h3>
        <p class="profile-stream-summary">{{ stream.summary }}</p>
        <ul>
          {% for paper in stream.papers %}
          <li>
            {% if paper.doi %}<a href="{{ paper.doi }}">{{ paper.title }}</a>{% else %}{{ paper.title }}{% endif %}
            <span class="profile-stream-venue"><em>{{ paper.venue }}</em> · {{ paper.status }}</span>
          </li>
          {% endfor %}
        </ul>
      </article>
      {% endfor %}
    </div>
    <p class="profile-stream-more"><a class="profile-button" href="{{ site.baseurl }}/publications/">Full research record</a></p>
  </section>

  <section class="profile-section profile-two-column">
    <div>
      <div class="profile-section-heading">
        <p class="profile-section-kicker">03</p>
        <h2>Teaching</h2>
      </div>
      <p>{{ site_profile.teaching.overview }}</p>
      <p><a class="profile-button" href="{{ site.baseurl }}/teaching/">Teaching experience</a></p>
    </div>
    <div>
      <div class="profile-section-heading">
        <p class="profile-section-kicker">04</p>
        <h2>Service &amp; tools</h2>
      </div>
      <p>Academic service, research co-supervision, industry engagement, and open research tools support my research and teaching practice.</p>
      <p><a class="profile-button" href="{{ site.baseurl }}/service/">Service &amp; tools</a></p>
    </div>
  </section>
</div>
