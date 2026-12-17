---
layout: post
title: Blog
description: Posts on infrastructure, networking, and homelab topics by Ryan Punt.
---

<div class="posts">
  {% for post in site.posts %}
    <div class="post">
      <h2 class="post-title">
        <a href="{{ post.url }}">
          {{ post.title }}
        </a>
      </h2>

      <span class="post-date">{{ post.date | date_to_string }}</span>

      {{ post.content }}
    </div>
  {% endfor %}
</div>
