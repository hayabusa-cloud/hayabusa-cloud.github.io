---
layout: default
title: Home
description: Technical blogs by Robin He.
---

<section class="home-hero">
  <p class="eyebrow">Blogs</p>
  <h1>Robin He</h1>
  <p class="lede">Notes on my open-source work at <a href="https://code.hybscloud.com">https://code.hybscloud.com</a></p>
</section>

<section class="section" aria-labelledby="latest-posts">
  <div class="section__header">
    <h2 id="latest-posts">Latest Posts</h2>
    <a href="{{ '/posts/' | relative_url }}">All posts</a>
  </div>
  {% if site.posts.size > 0 %}
  <ol class="post-list">
    {% for post in site.posts limit: 15 %}
    <li class="post-list__item">
      <p class="post-list__meta">{{ post.date | date: "%B %-d, %Y" }}</p>
      <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
      {% if post.abstract %}
      <p class="post-list__summary">{{ post.abstract }}</p>
      {% elsif post.excerpt %}
      <p class="post-list__summary">{{ post.excerpt | strip_html | truncate: 180 }}</p>
      {% endif %}
    </li>
    {% endfor %}
  </ol>
  {% else %}
  <p class="post-list__summary">Posts will appear here after publication.</p>
  {% endif %}
</section>
