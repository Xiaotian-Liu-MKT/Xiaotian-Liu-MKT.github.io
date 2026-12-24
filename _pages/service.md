---
layout: single
title: ""
permalink: /service/
author_profile: false
classes: wide profile-page
profile_styles: true
seo_title: "Service & Tools"
---

{% assign site_profile = site.data.site_profile %}

<div class="xl">
  <header class="xl-head">
    <p class="xl-label">Academic contribution</p>
    <h1>Service <em>&amp;</em> research tools</h1>
    <p class="xl-head__lead">Service, co-supervision, industry engagement, and transparent research tooling complement my research and teaching practice.</p>
  </header>

  <section class="xl-sec">
    <div class="xl-sec__title"><h2>Academic service</h2><span class="xl-count">{{ site_profile.service_tools.service | size }}</span></div>
    <ol class="xl-rows xl-rows--two">
      {% for item in site_profile.service_tools.service %}
      <li class="xl-row">
        <span class="xl-row__when">{{ item.period }}</span>
        <div class="xl-row__main"><h3>{{ item.title }}</h3><p class="xl-row__by">{{ item.detail }}</p></div>
      </li>
      {% endfor %}
    </ol>
  </section>

  <section class="xl-sec">
    <div class="xl-sec__title"><h2>Industry engagement</h2><span class="xl-count">{{ site_profile.service_tools.industry | size }}</span></div>
    <ol class="xl-rows xl-rows--two">
      {% for item in site_profile.service_tools.industry %}
      <li class="xl-row">
        <span class="xl-row__when">{{ item.period }}</span>
        <div class="xl-row__main"><h3>{{ item.title }}</h3><p class="xl-row__by">{{ item.detail }}</p></div>
      </li>
      {% endfor %}
    </ol>
  </section>

  <section class="xl-sec">
    <div class="xl-sec__title"><h2>Research software and tools</h2><span class="xl-count">{{ site_profile.service_tools.tools | size }}</span></div>
    <ol class="xl-rows xl-rows--two">
      {% for tool in site_profile.service_tools.tools %}
      <li class="xl-row">
        <span class="xl-row__when">{{ tool.kind }}</span>
        <div class="xl-row__main"><h3>{% if tool.url %}<a href="{{ tool.url }}">{{ tool.name }}</a>{% else %}{{ tool.name }}{% endif %}</h3><p class="xl-row__by">{{ tool.detail }}</p></div>
      </li>
      {% endfor %}
    </ol>
  </section>
</div>
