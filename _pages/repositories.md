---
layout: page
permalink: /repositories/
title: repositories
description: Research software and reproducible tools by Hung Hoang Viet Nguyen.
nav: true
nav_order: 4
---

<p class="repository-intro">
  These repositories support my work in computational social science, political methodology, and reproducible research.
  See the <a href="https://github.com/{{ site.github_username }}" target="_blank" rel="noopener noreferrer">full GitHub profile</a> for more.
</p>

<div class="repository-grid" aria-label="Research repositories">
  {% for repository in site.data.repositories.repositories %}
    <article class="repository-card">
      <div class="repository-card-header">
        <span class="repository-card-kicker">Research software</span>
        <i class="fa-brands fa-github" aria-hidden="true"></i>
      </div>
      <h2>{{ repository.name }}</h2>
      <p>{{ repository.description }}</p>
      <a class="repository-card-link" href="{{ repository.url }}" target="_blank" rel="noopener noreferrer">
        View on GitHub <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i>
      </a>
    </article>
  {% endfor %}
</div>
