---
layout: page
permalink: /repositories/
title: Repositories
description: Source files and slides from my research on regional railway decarbonization.
nav: true
nav_order: 4
---

{% if site.data.repositories.github_users %}

## GitHub profile

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for user in site.data.repositories.github_users %}
    {% include repository/repo_user.liquid username=user %}
  {% endfor %}
</div>

---

{% if site.repo_trophies.enabled %}
{% for user in site.data.repositories.github_users %}
{% if site.data.repositories.github_users.size > 1 %}

  <h4>{{ user }}</h4>
  {% endif %}
  <div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/repo_trophies.liquid username=user %}
  </div>

---

{% endfor %}
{% endif %}
{% endif %}

{% if site.data.repositories.github_repos %}

## Research repositories

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for repo in site.data.repositories.github_repos %}
    {% assign description = site.data.repositories.descriptions[repo] %}
    {% if description %}
      <div class="card">
        <div class="card-body">
          <h3 class="card-title"><a href="https://github.com/{{ repo }}">{{ repo | split: '/' | last }}</a></h3>
          <p class="card-text">{{ description | escape }}</p>
        </div>
      </div>
    {% else %}
      {% include repository/repo.liquid repository=repo %}
    {% endif %}
  {% endfor %}
</div>
{% endif %}
