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

  <section class="xl-venn-wrap">
    <p class="xl-label">Three overlapping directions</p>
    <div class="xl-venn">
      <svg class="xl-venn__figure" viewBox="0 0 420 398" role="img" aria-label="Three overlapping circles for the research directions, with each paper placed in the directions it belongs to">
        {% for dir in site_profile.research_directions %}<circle class="xl-venn__circle" cx="{{ dir.x }}" cy="{{ dir.y }}" r="115"></circle>{% endfor %}
        {% for dir in site_profile.research_directions %}<text class="xl-venn__label" x="{{ dir.label_x }}" y="{{ dir.label_y }}" text-anchor="{{ dir.anchor }}">{{ dir.title }}</text>{% endfor %}
        {% for paper in site_profile.research_map %}<g class="xl-venn__dot" data-paper="{{ forloop.index }}"><circle cx="{{ paper.x }}" cy="{{ paper.y }}" r="11.5"></circle><text x="{{ paper.x }}" y="{{ paper.y }}" dy="3.6" text-anchor="middle">{{ forloop.index }}</text></g>{% endfor %}
      </svg>
      <ol class="xl-venn__list">
        {% for paper in site_profile.research_map %}
        <li data-paper="{{ forloop.index }}"><span class="xl-venn__no">{{ forloop.index }}</span><div>{% if paper.doi %}<a href="{{ paper.doi }}">{{ paper.title }}</a>{% else %}{{ paper.title }}{% endif %}<span class="xl-venn__venue"><b>{{ paper.venue }}</b> · {{ paper.status }}</span></div></li>
        {% endfor %}
      </ol>
    </div>
  </section>
  <script>
    (function () {
      var root = document.querySelector('.xl-venn');
      if (!root) return;
      function mark(id, on) {
        root.querySelectorAll('[data-paper="' + id + '"]').forEach(function (el) { el.classList.toggle('is-active', on); });
      }
      root.querySelectorAll('[data-paper]').forEach(function (el) {
        el.addEventListener('mouseenter', function () { mark(el.getAttribute('data-paper'), true); });
        el.addEventListener('mouseleave', function () { mark(el.getAttribute('data-paper'), false); });
      });
    })();
  </script>

  <nav class="xl-index" aria-label="Sections">
    <a href="{{ site.baseurl }}/publications/"><strong>Publications</strong><span>{{ site_profile.featured_publications | size }} journal articles, {{ site_profile.revise_resubmit | size }} manuscripts in revision, and the full pipeline.</span></a>
    <a href="{{ site.baseurl }}/teaching/"><strong>Teaching</strong><span>Digital marketing, consumer research, and business analytics at The University of Queensland.</span></a>
    <a href="{{ site.baseurl }}/service/"><strong>Service &amp; tools</strong><span>Academic service, co-supervision, industry engagement, and open research software.</span></a>
    <a href="{{ site.baseurl }}/cv-json/"><strong>CV</strong><span>Education, funding, research training, and the full CV as a PDF.</span></a>
  </nav>
</div>
