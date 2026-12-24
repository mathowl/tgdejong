---
layout: page
permalink: /books/
title: Book reviews
description: Short thoughts on the books I read.
nav: true
nav_order: 6
---

{% assign reviews = site.book_reviews | where_exp: "review", "review.published != false" | sort: "date" | reverse %}

<div class="book-reviews">
  {% for review in reviews %}
  {% assign cover = review.cover | default: "" | strip %}
  <section class="book-review{% if cover == empty %} book-review-without-cover{% endif %}" aria-labelledby="book-review-{{ forloop.index }}">
    {% if cover != empty %}
    <div class="book-review-cover">
      <img src="{{ cover | relative_url | escape }}" alt="Cover of {{ review.title | escape }}" width="160" height="240" loading="lazy" decoding="async">
    </div>
    {% endif %}
    <div class="book-review-details">
      <h2 id="book-review-{{ forloop.index }}">{{ review.title | escape }}</h2>
      {% if review.author %}
      <p class="book-review-author">{{ review.author | escape }}</p>
      {% endif %}
      {% if review.date %}
      <p class="book-review-date">Reviewed <time datetime="{{ review.date | date: '%Y-%m-%d' }}">{{ review.date | date: '%-d %B %Y' }}</time></p>
      {% endif %}
      <div class="book-review-text">
        {{ review.content | markdownify }}
      </div>
    </div>
  </section>
  {% else %}
  <p class="book-reviews-empty">I’ll be sharing my book reviews here soon.</p>
  {% endfor %}
</div>
