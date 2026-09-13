---
layout: page
title: projects
permalink: /projects/
description: Research programs in computational social science, political methodology, and metascience.
nav: true
nav_order: 3
---

<p class="project-intro">
  My research programs examine theory, metascience, reliability, public opinion, and social policy.
</p>

<div class="research-project-grid" aria-label="Research programs">
  {% for project in site.data.projects.projects %}
    <article class="research-project-card">
      <span class="repository-card-kicker">Research program</span>
      <h2>{{ project.title }}</h2>
      <p class="research-project-meta">{{ project.period }} · {{ project.institution }}</p>
      <p>{{ project.description }}</p>
      {% if project.url %}
        <a class="repository-card-link" href="{{ project.url }}" target="_blank" rel="noopener noreferrer">
          Project website <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i>
        </a>
      {% endif %}
    </article>
  {% endfor %}
</div>
