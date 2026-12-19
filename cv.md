---
layout: default
title: CV
permalink: /cv/
---

<!-- CV page: pulls role/affiliation/focus from `_config.yml`, Experience/Education from `_data/experience.yml`, and Technical Focus from `_data/whatido.yml`. -->
<header class="page-header">
<div class="page-header-row">
<h1>Curriculum Vitae</h1>
<a class="btn-primary" href="{{ '/assets/Samujjwal_Ghosh_CV.pdf' | relative_url }}" target="_blank" rel="noopener">View PDF</a>
</div>
<p class="page-subtitle">{{ site.author.role }} (Ph.D. in Machine Learning) · {{ site.author.affiliation }} · {{ site.author.focus }}</p>
</header>

<section class="section">
<h2 class="section-title">Experience</h2>
<ol class="exp-timeline">
{% for role in site.data.experience.roles %}
<li class="exp-item{% if role.current %} is-current{% endif %}">
<span class="exp-dot" aria-hidden="true"></span>
<div class="exp-card">
<div class="exp-header">
<span class="exp-role">{% if role.current %}{{ role.title | default: site.author.role }}{% else %}{{ role.title }}{% endif %}</span>
<span class="exp-period">{{ role.period }}</span>
</div>
<div class="exp-org">{% if role.current %}{{ role.org | default: site.author.affiliation }} · {{ role.location | default: site.author.location }}{% else %}{{ role.org }} · {{ role.location }}{% endif %}</div>
<p class="exp-summary">{{ role.summary }}</p>
{% include tags.html tags=role.tags %}
</div>
</li>
{% endfor %}
</ol>
</section>

<section class="section">
<h2 class="section-title">Education</h2>
<div class="card-panel">
<ul class="timeline">
{% for edu in site.data.experience.education %}
<li class="timeline-item">
<div class="timeline-period">{{ edu.period }}</div>
<div>
<div class="timeline-role">{{ edu.degree }}</div>
<div class="timeline-org">{{ edu.school }}</div>
{% if edu.detail != "" %}<p class="timeline-desc">{{ edu.detail }}</p>{% endif %}
</div>
</li>
{% endfor %}
</ul>
</div>
</section>

<!-- Technical Focus is automatically pulled from `_data/whatido.yml` -->
<section class="section">
<h2 class="section-title">Technical Focus</h2>
<div class="card-panel">
<ul>
{% for item in site.data.whatido %}
<li><strong>{{ item.title }}:</strong> {{ item.description }}</li>
{% endfor %}
</ul>
</div>
</section>

<section class="section">
<h2 class="section-title">Selected Recognition</h2>
<div class="card-panel">
<ul>
<li><strong>Team Award</strong> — {{ site.author.affiliation }} for open multilingual LLM releases (Jais-2, Nanda, Sherkala).</li>
<li><strong>Intel Incubation Selection (~4% acceptance rate)</strong> &amp; Special Recognitions — Scalable GNN compute optimization at Intel.</li>
<li><strong>International Summer Schools</strong> — Deep Learning &amp; Reinforcement Learning Summer School (Canada), BMS Summer School (Germany), Alan Turing Data Study Group (UK).</li>
<li><strong>Applause Award</strong> — Security engineering and test automation at Veritas / Symantec.</li>
</ul>
</div>
</section>
