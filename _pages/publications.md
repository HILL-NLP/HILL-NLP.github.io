---
title: "HILL Lab - Publications"
layout: gridlay
excerpt: "HILL Lab -- Publications."
permalink: /publications/
---

# Publications

{% if site.data.publist %}

## Highlights

{% assign number_printed = 0 %}
{% for publi in site.data.publist %}
{% if publi.highlight == 1 %}
{% assign even_odd = number_printed | modulo: 2 %}
{% if even_odd == 0 %}<div class="row">{% endif %}
<div class="col-sm-6 clearfix">
 <div class="well">
  <pubtit>{{ publi.title }}</pubtit>
  {% if publi.image %}<img src="{{ site.baseurl }}/images/pubpic/{{ publi.image }}" class="img-responsive" width="33%" style="float: left" />{% endif %}
  <p>{{ publi.description }}</p>
  <p><em>{{ publi.authors }}</em></p>
  <p><strong><a href="{{ publi.link.url }}">{{ publi.link.display }}</a></strong></p>
  {% if publi.news1 %}<p class="text-danger"><strong>{{ publi.news1 }}</strong></p>{% endif %}
  {% if publi.news2 %}<p>{{ publi.news2 | markdownify }}</p>{% endif %}
 </div>
</div>
{% assign number_printed = number_printed | plus: 1 %}
{% if even_odd == 1 %}</div>{% endif %}
{% endif %}
{% endfor %}
{% assign even_odd = number_printed | modulo: 2 %}
{% if even_odd == 1 %}</div>{% endif %}

## Full list of publications

{% for publi in site.data.publist %}
  {{ publi.title }} <br />
  <em>{{ publi.authors }}</em><br /><a href="{{ publi.link.url }}">{{ publi.link.display }}</a>

{% endfor %}

{% else %}

Our publication list is coming soon.

{% endif %}
