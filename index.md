---
layout: default
title: ""
---

<header class="page-header">
  <h1>{{ site.author.name }}</h1>
  <p class="page-subtitle">{{ site.author.role }} · {{ site.author.affiliation }} · {{ site.author.location }}</p>
</header>

<div class="about-wrapper">
  <aside class="profile-float">
    {% if site.author.avatar %}
      <img class="profile-avatar" src="{{ site.author.avatar | relative_url }}" alt="Portrait of {{ site.author.name }}">
    {% else %}
      <div class="profile-initials" aria-hidden="true">{{ site.author.initials }}</div>
    {% endif %}
    <div class="profile-meta">
      <div>{{ site.author.affiliation }}</div>
      <div>{{ site.author.location }}</div>
    </div>
    <div class="profile-links">
      <a class="profile-link" href="mailto:{{ site.author.email }}">Email</a>
      <a class="profile-link" href="{{ site.social.scholar }}" target="_blank" rel="noopener">Scholar</a>
      <a class="profile-link" href="{{ site.social.github }}" target="_blank" rel="noopener">GitHub</a>
      <a class="profile-link" href="{{ site.social.linkedin }}" target="_blank" rel="noopener">LinkedIn</a>
      <a class="profile-link" href="{{ site.social.orcid }}" target="_blank" rel="noopener">ORCID</a>
    </div>
  </aside>

  <div class="about-bio">
    <p>
      Hi! I am <strong>Samujjwal Ghosh</strong>, an Applied Scientist (NLP / LLM) at <strong>Inception AI, G42</strong> in Abu Dhabi, UAE, with 8+ years of experience building Generative and Agentic AI systems.
    </p>
    <p>
      My current work focuses on developing open-weight multilingual and domain-specific Large Language Models—including <strong>Jais-2</strong> (Arabic), <strong>Nanda</strong> (Hindi), <strong>Sherkala</strong> (Kazakh), and <strong>EnergyLLM</strong>—as well as architecting production-grade Agentic AI workflows, advanced reasoning pipelines (ReAct, Tree-of-Thought), and embedding-free RAG systems.
    </p>
    <p>
      I received my Ph.D. in Machine Learning from the Department of Computer Science and Engineering at <strong>IIT Hyderabad</strong>, advised by Dr. Maunendra Sankar Desarkar, where my thesis focused on learning under limited supervision using Graph Neural Networks and language models. Earlier, I earned my M.Tech. in CSE from <strong>IIT Kharagpur</strong> under Dr. P. P. Chakrabarti. Before Inception, I worked as a Machine Learning Engineer at <strong>Intel</strong>, a Research Intern at <strong>Goldman Sachs R&amp;D</strong>, an ML Advisor at <strong>SpoonShot</strong>, and a Software Engineer at <strong>Veritas (formerly Symantec)</strong>.
    </p>
  </div>
</div>

<section class="section">
  <h2 class="section-title">Current Research Interests</h2>

  <div class="interest-item">
    <h3>Multilingual &amp; Domain-Specific LLMs</h3>
    <p>
      Most frontier language models remain heavily English-centric or general-purpose, leaving low- and mid-resource languages and specialized industrial domains underserved. I work on pre-training, bilingual adaptation, model merging, and evaluation of open-weight LLMs that deliver strong performance across regional languages and high-stakes verticals such as energy and banking.
    </p>
    <div class="selected-label">Selected Papers:</div>
    <ul class="interest-papers">
      <li><a href="https://huggingface.co/collections/inceptionai/jais-family-66add8bb9c381f5492ddb6f4" target="_blank" rel="noopener">Jais 2: A Family of Arabic-Centric Open Large Language Models</a> (EMNLP'26)</li>
      <li><a href="https://arxiv.org/abs/2504.06011" target="_blank" rel="noopener">Nanda Family: Open-Weights Generative Large Language Models for Hindi</a> (EACL'26)</li>
      <li><a href="https://arxiv.org/abs/2503.01493" target="_blank" rel="noopener">Sherkala-Chat: Building a State-of-the-Art LLM for Kazakh in a Moderately Resourced Setting</a> (COLM'25)</li>
      <li><a href="https://openreview.net/forum?id=XfA4HYYGLz" target="_blank" rel="noopener">Bilingual Adaptation of Monolingual Foundation Models</a> (ICML'24 Workshop)</li>
    </ul>
  </div>

  <div class="interest-item">
    <h3>Agentic AI &amp; Advanced RAG</h3>
    <p>
      Moving from single-turn generation to reliable, production-grade AI requires structured reasoning, tool use, and grounded retrieval. I architect workflow-driven agentic applications using ReAct and Tree-of-Thought reasoning, long-running deep-research agents, and embedding-free RAG architectures augmented with Retrieval-Augmented Thoughts (RAT) for enterprise and government deployments.
    </p>
  </div>

  <div class="interest-item">
    <h3>Graph ML &amp; Learning Under Limited Supervision</h3>
    <p>
      Real-world domains—such as disaster response and enterprise security—rarely provide abundant labeled data. My doctoral and industry research combines Graph Neural Networks with pretrained language models for unsupervised domain adaptation, contrastive pre-training, and high-throughput GNN training on 110M+ node graphs.
    </p>
    <div class="selected-label">Selected Papers:</div>
    <ul class="interest-papers">
      <li><a href="https://doi.org/10.1109/TCSS.2022.3159109" target="_blank" rel="noopener">Unsupervised Domain Adaptation With Global and Local Graph Neural Networks Under Limited Supervision</a> (IEEE T-CSS, 2023)</li>
      <li><a href="https://doi.org/10.1145/3477314.3507194" target="_blank" rel="noopener">Effective Utilization of Labeled Data from Related Past Datasets using Graph Contrastive Pre-training</a> (ACM SAC'22)</li>
    </ul>
  </div>
</section>

<section class="section">
  <h2 class="section-title">News and Updates</h2>
  <table class="news-table">
    <tbody>
      {% for item in site.data.news %}
        <tr class="news-row{% if forloop.index > 6 %} is-hidden{% endif %}">
          <td class="news-date">{{ item.date }}</td>
          <td class="news-text">{{ item.text }}</td>
        </tr>
      {% endfor %}
    </tbody>
  </table>
  {% if site.data.news.size > 6 %}
    <button id="news-toggle" class="show-more-btn" type="button">Show more</button>
    <script>
      (function () {
        var btn = document.getElementById('news-toggle');
        if (!btn) return;
        var expanded = false;
        btn.addEventListener('click', function () {
          expanded = !expanded;
          var rows = document.querySelectorAll('.news-row');
          for (var i = 6; i < rows.length; i++) {
            rows[i].classList.toggle('is-hidden', !expanded);
          }
          btn.textContent = expanded ? 'Show less' : 'Show more';
        });
      })();
    </script>
  {% endif %}
</section>
