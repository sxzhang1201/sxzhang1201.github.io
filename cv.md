---
layout: default
title: CV
permalink: /cv/
---

{% assign cv = site.data.cv %}

# CV

### General Information

| **Full Name** | {{ cv.basics.name }} |
| **Current Focus** | {{ cv.basics.label }} |
| **Email** | [{{ cv.basics.email }}](mailto:{{ cv.basics.email }}) |
{% for profile in cv.basics.profiles -%}
| **{{ profile.network }}** | [{{ profile.username }}]({{ profile.url }}) |
{% endfor %}

### Professional Summary

{{ cv.basics.summary }}

### Education

{% for item in cv.education %}
<section class="cv-entry">
  <div class="cv-date">{{ item.startDate }} - {{ item.endDate }}</div>
  <div class="cv-content">
    <h5>{{ item.studyType }} in {{ item.area }}</h5>
    <p>{{ item.institution }}</p>
    {% if item.summary %}
    <p>{{ item.summary }}</p>
    {% endif %}
    {% if item.courses %}
    <p><strong>Key coursework:</strong> {{ item.courses | join: ", " }}</p>
    {% endif %}
  </div>
</section>
{% endfor %}

### Experience

{% for item in cv.work %}
<section class="cv-entry">
  <div class="cv-date">
    {{ item.startDate }} -
    {% if item.endDate %}{{ item.endDate }}{% else %}present{% endif %}
  </div>
  <div class="cv-content">
    <h5>{{ item.position }}</h5>
    <p>{{ item.name }}{% if item.department %}, {{ item.department }}{% endif %}</p>
    <p>{{ item.summary }}</p>
    <ul>
      {% for highlight in item.highlights %}
      <li>{{ highlight }}</li>
      {% endfor %}
    </ul>
  </div>
</section>
{% endfor %}

### Research

{% for item in cv.projects %}
<section class="cv-entry">
  <div class="cv-date">{{ item.startDate }} - {{ item.endDate }}</div>
  <div class="cv-content">
    <h5>{{ item.name }}</h5>
    <p>{{ item.type }}, {{ item.organization }}{% if item.department %}, {{ item.department }}{% endif %}</p>
    <ul>
      {% for highlight in item.highlights %}
      <li>{{ highlight }}</li>
      {% endfor %}
    </ul>
  </div>
</section>
{% endfor %}

### Skills

{% for item in cv.skills %}
<p><strong>{{ item.name }}:</strong> {{ item.keywords | join: ", " }}</p>
{% endfor %}

### Selected Publications

{% for item in cv.publications %}
<section class="publication">
  <p>
    {{ item.authors | join: ", " }}.
    {{ item.name }}.
    <em>{{ item.publisher }}</em>, {{ item.summary }}
  </p>
</section>
{% endfor %}

<p class="note">{{ cv.references.first.reference }}</p>
