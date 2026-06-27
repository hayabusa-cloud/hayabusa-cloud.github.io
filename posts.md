---
layout: default
title: Posts
permalink: /posts/
description: Archive of posts by Robin He
---

<header class="page-header">
  <p class="eyebrow">Archive</p>
  <h1>Posts</h1>
  <p class="lede">Notes on my open-source work at <a href="https://code.hybscloud.com">https://code.hybscloud.com</a></p>
</header>

<section class="section" aria-labelledby="post-archive">
  <h2 id="post-archive" class="visually-hidden">Post archive</h2>
  {% if site.posts.size > 0 %}
  <ol class="post-list">
    {% for post in site.posts %}
    <li class="post-list__item">
      <p class="post-list__meta">{{ post.date | date: "%B %-d, %Y" }}</p>
      <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
      {% if post.abstract %}
      <p class="post-list__summary">{{ post.abstract }}</p>
      {% endif %}
    </li>
    {% endfor %}
  </ol>
  {% else %}
  <p class="post-list__summary">No posts have been published yet.</p>
  {% endif %}
</section>
