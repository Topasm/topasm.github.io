---
layout: modern-page
permalink: /repositories/
title: repositories
description: GitHub profile and repositories.
nav: false
nav_order: 4
---

{% assign stats_url = site.external_services.github_readme_stats_url %}
{% assign trophy_url = site.external_services.github_profile_trophy_url %}
{% assign lang = site.lang | split: '-' | first %}

{% for user in site.data.repositories.github_users %}
<section class="repo-user">
  <div class="section-head">
    <h2>{{ user }}</h2>
    <a class="section-more" href="https://github.com/{{ user }}">View on GitHub <span aria-hidden="true">&rarr;</span></a>
  </div>
  <a class="repo-card" href="https://github.com/{{ user }}">
    <img class="only-light" src="{{ stats_url }}/api/?username={{ user }}&theme={{ site.repo_theme_light }}&locale={{ lang }}&show_icons=true&hide_border=true&bg_color=00000000" alt="GitHub stats for {{ user }}" width="495" height="195" loading="lazy">
    <img class="only-dark" src="{{ stats_url }}/api/?username={{ user }}&theme={{ site.repo_theme_dark }}&locale={{ lang }}&show_icons=true&hide_border=true&bg_color=00000000" alt="GitHub stats for {{ user }}" width="495" height="195" loading="lazy">
  </a>
  {% if site.repo_trophies.enabled %}
  <a class="repo-trophies" href="https://github.com/ryo-ma/github-profile-trophy">
    <picture class="only-light">
      <source media="(min-width: 640px)" srcset="{{ trophy_url }}/?username={{ user }}&theme={{ site.repo_trophies.theme_light }}&locale={{ site.lang }}&margin-w=12&margin-h=12&no-bg=true&no-frame=true&rank=-C&column=6">
      <img src="{{ trophy_url }}/?username={{ user }}&theme={{ site.repo_trophies.theme_light }}&locale={{ site.lang }}&margin-w=12&margin-h=12&no-bg=true&no-frame=true&rank=-C&column=3" alt="GitHub trophies for {{ user }}" loading="lazy">
    </picture>
    <picture class="only-dark">
      <source media="(min-width: 640px)" srcset="{{ trophy_url }}/?username={{ user }}&theme={{ site.repo_trophies.theme_dark }}&locale={{ site.lang }}&margin-w=12&margin-h=12&no-bg=true&no-frame=true&rank=-C&column=6">
      <img src="{{ trophy_url }}/?username={{ user }}&theme={{ site.repo_trophies.theme_dark }}&locale={{ site.lang }}&margin-w=12&margin-h=12&no-bg=true&no-frame=true&rank=-C&column=3" alt="GitHub trophies for {{ user }}" loading="lazy">
    </picture>
  </a>
  {% endif %}
</section>
{% endfor %}

{% if site.data.repositories.github_repos %}

<section class="repo-user">
  <div class="section-head"><h2>Repositories</h2></div>
  <div class="repo-grid">
    {% for repo in site.data.repositories.github_repos %}
    {% assign parts = repo | split: '/' %}
    <a class="repo-card" href="https://github.com/{{ repo }}">
      <img class="only-light" src="{{ stats_url }}/api/pin/?username={{ parts[0] }}&repo={{ parts[1] }}&theme={{ site.repo_theme_light }}&locale={{ lang }}&hide_border=true&bg_color=00000000&description_lines_count={{ site.data.repositories.repo_description_lines_max | default: 2 }}" alt="{{ repo }}" loading="lazy">
      <img class="only-dark" src="{{ stats_url }}/api/pin/?username={{ parts[0] }}&repo={{ parts[1] }}&theme={{ site.repo_theme_dark }}&locale={{ lang }}&hide_border=true&bg_color=00000000&description_lines_count={{ site.data.repositories.repo_description_lines_max | default: 2 }}" alt="{{ repo }}" loading="lazy">
    </a>
    {% endfor %}
  </div>
</section>
{% endif %}
