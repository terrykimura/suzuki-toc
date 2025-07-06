---
layout: default
title: "Happy Jekylling!"
---

# スズキメソード教本 Table of Contents

{% for book in site.data %}
## {{ book.booknum }}

{% for piece in book.pieces %}
{{ piece.book }}-{{ piece.num }} <strong>{{ piece.name }}</strong> <strike>{{ piece.composer-not }}</strike> {{ piece.composer }}<br>
<strong>{{ piece.name-en }}</strong> <strike>{{ piece.composer-en-not }}</strike> {{ piece.composer-en }}

{% lilypond alt: "{{ piece.name }}" %}
  {{ piece.sheetmusic }}
{% endlilypond %}

{% endfor %}
{% endfor %}


<hr>


## 1巻
{% for piece_hash in site.data.book01 %}
{% assign piece = piece_hash[1] %}
{{ piece.book }}-{{ piece.num }} <strong>{{ piece.name }}</strong> <strike>{{ piece.composer-not }}</strike> {{ piece.composer }}<br>
<strong>{{ piece.name-en }}</strong> <strike>{{ piece.composer-en-not }}</strike> {{ piece.composer-en }}

{% lilypond alt: "{{ piece.name }}" %}
  {{ piece.sheetmusic }}
{% endlilypond %}

{% endfor %}
