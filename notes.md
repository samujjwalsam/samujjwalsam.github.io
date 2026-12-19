---
layout: default
title: Notes
permalink: /notes/
---

# Notes & Paper Summaries

Occasional notes on Large Language Models, Agentic AI, evaluation, and papers I find interesting.

<section class="section">
  {% if site.posts.size > 0 %}
    <ul class="post-list">
      {% for post in site.posts %}
        <li class="post-list-item">
          <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
          <span class="post-date">{{ post.date | date: "%Y-%m-%d" }}</span>
        </li>
      {% endfor %}
    </ul>
  {% else %}
    <p>No notes published yet.</p>
  {% endif %}
</section>
