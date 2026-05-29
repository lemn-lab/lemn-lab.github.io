---
layout: page
permalink: /people/
title: People
description: 
nav: true
nav_order: 1
---

{% assign categories = "faculty,postdocs,graduate,masters,affiliates,undergraduate,collaborators,alumni" | split: "," %}
{% assign category_titles = "Faculty,Postdocs,Graduate Students,Masters Students,Affiliates,Undergraduate Students,Frequent Collaborators,Alumni" | split: "," %}

{% for cat in categories %}
  {% assign members = site.data.members | where: "category", cat %}
  {% if members.size > 0 %}

## {{ category_titles[forloop.index0] }}

<div class="row row-cols-1 row-cols-md-3 g-4 mb-4">
  {% for member in members %}
  <div class="col">
    <div class="card h-100">
      {% if member.image %}
      <img
        src="{{ member.image | prepend: '/assets/img/' | relative_url }}"
        class="card-img-top"
        alt="{{ member.name }}"
        style="object-fit: cover; height: 250px;"
      />
      {% endif %}
      <div class="card-body">
        <h5 class="card-title">
          {% if member.website %}
            <a href="{{ member.website }}" target="_blank" rel="noopener noreferrer">{{ member.name }}</a>
          {% else %}
            {{ member.name }}
          {% endif %}
        </h5>
        <p class="card-subtitle mb-2 text-muted">{{ member.role }}</p>
        {% if member.description %}
          <p class="card-text">{{ member.description }}</p>
        {% endif %}
        {% if member.research_interests %}
          <p class="card-text"><small class="text-muted"><strong>Interests:</strong> {{ member.research_interests }}</small></p>
        {% endif %}
      </div>
    </div>
  </div>
  {% endfor %}
</div>
  {% endif %}
{% endfor %}
