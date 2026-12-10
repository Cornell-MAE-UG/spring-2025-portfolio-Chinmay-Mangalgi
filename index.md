---
layout: default
title: Chinmay Mangalgi | Mechanical Engineering Portfolio
wide: true
---

<section class="home-intro">
  <div>
    <h1 class="home-name">{{ site.name }}</h1>
    <p class="home-lede">Mechanical engineering student at Cornell University, working on biomechanics, materials, and computational modeling.</p>
    <ul class="home-links">
      <li><a class="button is-primary" href="{{ '/projects/' | relative_url }}">View projects</a></li>
      <li><a class="button" href="{{ '/assets/CV.pdf' | relative_url }}">Download CV (PDF)</a></li>
    </ul>
  </div>
  <img class="home-photo" src="{{ '/assets/images/profile-pic.jpg' | relative_url }}" alt="Portrait of {{ site.name }}">
</section>

<div class="prose home-about" markdown="1">

## About me

I'm a mechanical engineering student at Cornell University with a strong interest in biomechanics, materials science, and computational engineering. I like applying analytical thinking and hands-on skills to understand how physical systems behave, especially biological tissues and mechanical testing. I have experience with MATLAB, CAD, and experimental design, and I enjoy projects that combine theory, data, and design to solve real problems. I'm particularly interested in where mechanics meets intelligent systems.

</div>

<h2 class="home-section-title">Recent projects</h2>

{% assign recent = site.projects | reverse %}
<ul class="project-grid is-recent">
  {% for project in recent limit: 3 %}
  {% assign thumb = project.thumb | default: project.image %}
  <li class="project-card">
    <a href="{{ project.url | relative_url }}">
      <div class="project-card-media">
        {% if thumb %}<img src="{{ thumb | relative_url }}" alt="" loading="lazy">{% else %}<span class="project-card-empty">{{ project.topics | default: project.description }}</span>{% endif %}
      </div>
      <h3 class="project-card-title">{{ project.title }}</h3>
      <p class="project-card-course">{{ project.description | default: project.topics }}</p>
    </a>
  </li>
  {% endfor %}
</ul>
