---
title: "HILL Lab - News"
layout: textlay
excerpt: "HILL Lab news"
permalink: /news/
---

# News

{% unless site.data.news %}No news yet.{% endunless %}

{% for article in site.data.news %}
<p>{{ article.date }} <br> {{ article.headline | markdownify }}</p>
{% endfor %}
