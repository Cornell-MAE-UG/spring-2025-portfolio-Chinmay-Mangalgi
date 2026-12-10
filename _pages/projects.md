---
layout: default
title: Projects | Chinmay Mangalgi
permalink: /projects/
wide: true
---

<h1 class="page-title">Projects</h1>
<p class="page-intro">Coursework and research in mechanical engineering, newest first.</p>

{% assign projects = site.projects | reverse %}
<ul class="project-grid">
  {% for project in projects %}
  {% assign thumb = project.thumb | default: project.image %}
  <li class="project-card">
    <a href="{{ project.url | relative_url }}">
      <div class="project-card-media">
        {% if thumb %}
        <img src="{{ thumb | relative_url }}" alt="" loading="lazy">
        {% else %}
        <span class="project-card-empty">{{ project.topics | default: project.description }}</span>
        {% endif %}
      </div>
      <h2 class="project-card-title">{{ project.title }}</h2>
      <p class="project-card-course">{{ project.description | default: project.topics }}</p>
    </a>
  </li>
  {% endfor %}
</ul>
