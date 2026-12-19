---
layout: default
title: ""
---

<section class="hero">
  <div class="hero-text">
    <h1>{{ site.author.name }}</h1>
    <p class="hero-role">{{ site.author.role }} · {{ site.author.affiliation }} · {{ site.author.location }}</p>
    <p class="hero-bio">
      I am an Applied Scientist (Ph.D. in Machine Learning, IIT Hyderabad) with 8+ years of experience building Generative and Agentic AI systems. At <strong>Inception, G42</strong>, I work on domain-specific and multilingual Large Language Models (<em>Jais-2</em>, <em>Nanda</em>, <em>Sherkala</em>, <em>EnergyLLM</em>), reasoning-driven agentic workflows, and embedding-free RAG architectures.
    </p>
    <p class="hero-bio">
      Previously, I worked on scalable Graph Neural Networks at <strong>Intel</strong>, Retrieval-Augmented Generation at <strong>Goldman Sachs R&amp;D</strong>, and enterprise security software at <strong>Veritas / Symantec</strong>.
    </p>
    <div class="pill-links">
      <a class="pill" href="mailto:{{ site.author.email }}">Email</a>
      <a class="pill" href="{{ site.social.scholar }}" target="_blank" rel="noopener">Google Scholar</a>
      <a class="pill" href="{{ site.social.github }}" target="_blank" rel="noopener">GitHub</a>
      <a class="pill" href="{{ site.social.linkedin }}" target="_blank" rel="noopener">LinkedIn</a>
      <a class="pill" href="{{ site.social.orcid }}" target="_blank" rel="noopener">ORCID</a>
    </div>
  </div>
  {% if site.author.avatar %}
    <img class="hero-avatar" src="{{ site.author.avatar | relative_url }}" alt="{{ site.author.name }}">
  {% else %}
    <div class="hero-initials" aria-hidden="true">{{ site.author.initials }}</div>
  {% endif %}
</section>

<section class="section">
  <div class="section-header">
    <h2>Research Focus</h2>
  </div>
  <div class="focus-grid">
    <div class="focus-card">
      <h3>Multilingual &amp; Domain LLMs</h3>
      <p>Pre-training, model merging, evaluation, and deployment of open-weight LLMs for Arabic, Hindi, Kazakh, and specialized industry domains.</p>
    </div>
    <div class="focus-card">
      <h3>Agentic AI &amp; Reasoning</h3>
      <p>Multi-step reasoning workflows (ReAct, Tree-of-Thought), tool-calling agents, and autonomous deep-research pipelines.</p>
    </div>
    <div class="focus-card">
      <h3>Advanced RAG &amp; Graph ML</h3>
      <p>Embedding-free RAG, Retrieval-Augmented Thoughts (RAT), and scalable Graph Neural Networks under limited supervision.</p>
    </div>
  </div>
</section>

<section class="section">
  <div class="section-header">
    <h2>Selected Publications</h2>
    <a class="section-more" href="{{ '/publications/' | relative_url }}">All publications →</a>
  </div>
  <ul class="pub-list">
    {% for pub in site.data.publications %}
      {% if pub.selected %}
        <li class="pub-item">
          <div class="pub-top">
            <span class="venue-badge">{{ pub.venue }}</span>
            <span class="pub-title">{{ pub.title }}</span>
          </div>
          <p class="pub-authors">{{ pub.authors }}</p>
          {% if pub.links.size > 0 %}
            <div class="pub-links">
              {% for link in pub.links %}
                <a class="pub-link" href="{{ link.url }}" target="_blank" rel="noopener">{{ link.label }}</a>
              {% endfor %}
            </div>
          {% endif %}
        </li>
      {% endif %}
    {% endfor %}
  </ul>
</section>

<section class="section">
  <div class="section-header">
    <h2>Experience</h2>
    <a class="section-more" href="{{ '/cv/' | relative_url }}">Full CV →</a>
  </div>
  <ul class="timeline">
    {% for role in site.data.experience.roles limit:3 %}
      <li class="timeline-item">
        <div class="timeline-period">{{ role.period }}</div>
        <div>
          <div class="timeline-role">{{ role.title }}</div>
          <div class="timeline-org">{{ role.org }} · {{ role.location }}</div>
          <p class="timeline-desc">{{ role.summary }}</p>
        </div>
      </li>
    {% endfor %}
  </ul>
</section>
