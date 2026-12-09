---
layout: page
permalink: /people/
title: People
nav: true
nav_order: 1
---

{% assign categories = "faculty,postdocs,graduate,masters,affiliates,undergraduate,collaborators,alumni" | split: "," %}
{% assign category_titles = "Faculty,Postdocs,Graduate Students,Master's Students,Affiliates,Undergraduate Students,Frequent Collaborators,Alumni" | split: "," %}

<div class="people-directory">
  {% for category in categories %}
    {% assign members = site.data.members | where: "category", category %}
    {% if members.size > 0 %}
      <section class="people-directory__group" aria-labelledby="people-{{ category }}">
        <h2 id="people-{{ category }}">{{ category_titles[forloop.index0] }}</h2>
        <ul class="people-directory__members" role="list">
          {% for member in members %}
            <li class="people-directory__member">
              {% if member.image != blank %}
                {% assign portrait_path = member.image | prepend: '/assets/img/' %}
                {% include figure.liquid path=portrait_path class="people-directory__portrait" sizes="(min-width: 768px) 120px, 104px" width="120" height="120" alt=member.name %}
              {% endif %}
              <div class="people-directory__details">
                <h3>
                  {% if member.website != blank %}
                    <a href="{{ member.website | escape }}">{{ member.name | escape }}</a>
                  {% else %}
                    {{ member.name | escape }}
                  {% endif %}
                </h3>
                <p class="people-directory__role">{{ member.role | escape }}</p>
                {% if member.description != blank %}
                  <p>{{ member.description | strip | escape }}</p>
                {% endif %}
                {% if member.research_interests != blank %}
                  <p class="people-directory__interests">{{ member.research_interests | escape }}</p>
                {% endif %}
              </div>
            </li>
          {% endfor %}
        </ul>
      </section>
    {% endif %}
  {% endfor %}
</div>
