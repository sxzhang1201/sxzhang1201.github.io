---
layout: default
title: About
permalink: /
---

{% assign cv = site.data.cv %}

# {{ cv.basics.name }}

### {{ cv.basics.label }}

{{ cv.basics.summary }}

<div class="profile-links">
  <a href="mailto:{{ cv.basics.email }}">{{ cv.basics.email }}</a>
  {% for profile in cv.basics.profiles %}
    <a href="{{ profile.url }}">{{ profile.network }}</a>
  {% endfor %}
</div>

## Current Work

{% assign current = cv.work | first %}

**{{ current.position }}**, {{ current.name }}  
{{ current.summary }}

[View full CV]({{ '/cv/' | relative_url }})
