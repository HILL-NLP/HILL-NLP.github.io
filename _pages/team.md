---
title: "HILL Lab - People"
layout: gridlay
excerpt: "HILL Lab: Team members"
permalink: /people/
---

# People

**We are looking for motivated PhD, MS, and undergraduate students to join the lab** [(see Join Us)]({{ site.baseurl }}/join/) **!**

## Director
{% include member_grid.html list=site.data.team_members photo="yes" %}

## PhD Students
{% include member_grid.html list=site.data.phd_students photo="yes" %}

{% if site.data.ms_students %}
## MS Students
{% include member_grid.html list=site.data.ms_students photo="yes" %}
{% endif %}

{% if site.data.undergrads %}
## Undergraduate Researchers
{% include member_grid.html list=site.data.undergrads photo="yes" %}
{% endif %}

{% if site.data.alumni %}
## Alumni
{% include member_grid.html list=site.data.alumni photo="yes" %}
{% endif %}
