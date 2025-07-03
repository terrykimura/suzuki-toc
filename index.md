---
layout: default
title: "Happy Jekylling!"
---

# スズキメソード教本 Table of Contents

## 1巻
{% for piece_hash in site.data.book01 %}
{% assign piece = piece_hash[1] %}
{{ piece.book }}-{{ piece.num }} <strong>{{ piece.name }}</strong> {{ piece.composer }}<br>
<strong>{{ piece.name-en}}</strong> {{ piece.composer-en }}

{% lilypond alt: "{{ piece.name }}" %}
  {{ piece.sheetmusic }}
{% endlilypond %}

{% endfor %}