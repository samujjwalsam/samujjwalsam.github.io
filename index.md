---
layout: default
title: ""
---

<section class="hero">
  <div class="hero-text">
    <p class="hero-eyebrow">{{ site.author.role }} · {{ site.author.affiliation }}</p>
    <h1>{{ site.author.name }}, Ph.D.</h1>
    <p class="hero-role">LLMs · Agentic AI · Advanced RAG · Graph ML · {{ site.author.location }}</p>
    <p class="hero-bio">
      I build Generative and Agentic AI systems from research to production. At <strong>Inception AI, G42</strong>, I work on open-weight multilingual and domain-specific LLMs (<em>Jais-2</em>, <em>Nanda</em>, <em>Sherkala</em>, <em>EnergyLLM</em>), reasoning-driven multi-agent workflows, and embedding-free RAG architectures.
    </p>
    <p class="hero-bio">
      Previously, I engineered large-scale Graph Neural Networks at <strong>Intel</strong>, prototyped RAG systems at <strong>Goldman Sachs R&amp;D</strong>, and earned my Ph.D. in Machine Learning from <strong>IIT Hyderabad</strong> (M.Tech., <strong>IIT Kharagpur</strong>).
    </p>
    {% include social-icons.html %}
  </div>
  <div class="hero-side">
    {% if site.author.avatar %}
      <img class="hero-avatar" src="{{ site.author.avatar | relative_url }}" alt="Portrait of {{ site.author.name }}">
    {% else %}
      <div class="hero-initials" aria-hidden="true">{{ site.author.initials }}</div>
    {% endif %}
  </div>
</section>

<section class="section">
  <h2 class="section-title">News and Updates</h2>
  <table class="news-table">
    <tbody>
      {% for item in site.data.news %}
        <tr class="news-row{% if forloop.index > 5 %} is-hidden{% endif %}">
          <td class="news-date">{{ item.date }}</td>
          <td class="news-text">{{ item.text }}</td>
        </tr>
      {% endfor %}
    </tbody>
  </table>
  {% if site.data.news.size > 5 %}
    <button id="news-toggle" class="show-more-btn" type="button">Show more</button>
    <script>
      (function () {
        var btn = document.getElementById('news-toggle');
        if (!btn) return;
        var expanded = false;
        btn.addEventListener('click', function () {
          expanded = !expanded;
          var rows = document.querySelectorAll('.news-row');
          for (var i = 5; i < rows.length; i++) {
            rows[i].classList.toggle('is-hidden', !expanded);
          }
          btn.textContent = expanded ? 'Show less' : 'Show more';
        });
      })();
    </script>
  {% endif %}
</section>

<section class="section">
  <h2 class="section-title">What I Do</h2>
  <div class="whatido-grid">
    <div class="whatido-card">
      <h3>LLM Training &amp; Optimization</h3>
      <p>Multi-GPU/multi-node training, bilingual adaptation, model merging, rubric-based evaluation, and high-throughput serving of open-weight multilingual and domain LLMs.</p>
      <div class="tech-tags">
        <span class="tech-tag">NVIDIA NeMo</span>
        <span class="tech-tag">MS-Swift</span>
        <span class="tech-tag">mergekit</span>
        <span class="tech-tag">vLLM</span>
        <span class="tech-tag">SGLang</span>
        <span class="tech-tag">LightEval</span>
      </div>
    </div>

    <div class="whatido-card">
      <h3>Agentic AI &amp; Advanced RAG</h3>
      <p>Production-grade workflow-driven agents, tool-calling orchestration, multi-step reasoning, long-running deep-research agents, and embedding-free RAG with RAT.</p>
      <div class="tech-tags">
        <span class="tech-tag">ReAct</span>
        <span class="tech-tag">Tree-of-Thought</span>
        <span class="tech-tag">LangChain</span>
        <span class="tech-tag">Embedding-Free RAG</span>
        <span class="tech-tag">RAT</span>
      </div>
    </div>

    <div class="whatido-card">
      <h3>Graph ML &amp; Efficiency</h3>
      <p>Scalable Graph Neural Networks on 110M+ node enterprise graphs, domain adaptation under limited supervision, and low-latency quantized inference.</p>
      <div class="tech-tags">
        <span class="tech-tag">PyTorch</span>
        <span class="tech-tag">shaDow-GNN</span>
        <span class="tech-tag">E-GraphSAGE</span>
        <span class="tech-tag">BF16</span>
        <span class="tech-tag">ONNX</span>
      </div>
    </div>
  </div>
</section>

<section class="section">
  <div class="section-header">
    <h2>Experience Timeline</h2>
    <a class="section-more" href="{{ '/cv/' | relative_url }}">Full CV →</a>
  </div>
  <ol class="exp-timeline">
    {% for role in site.data.experience.roles %}
      <li class="exp-item{% if role.current %} is-current{% endif %}">
        <span class="exp-dot" aria-hidden="true"></span>
        <div class="exp-header">
          <span class="exp-role">{{ role.title }}</span>
          <span class="exp-period">{{ role.period }}</span>
        </div>
        <div class="exp-org">{{ role.org }} · {{ role.location }}</div>
        <p class="exp-summary">{{ role.summary }}</p>
      </li>
    {% endfor %}
  </ol>
</section>

<section class="section">
  <div class="section-header">
    <h2>Research Snapshot</h2>
    <a class="section-more" href="{{ '/publications/' | relative_url }}">All publications →</a>
  </div>
  <div class="snapshot-grid">
    <div class="snapshot-card">
      <div class="snapshot-meta">2024 – 2026 · 5 papers</div>
      <h3>Multilingual &amp; Domain-Specific LLMs</h3>
      <p>Open-weight foundation models for Arabic, Hindi, Kazakh, and the energy sector, exploring bilingual adaptation, instruction following, and evaluation.</p>
      <ul class="snapshot-papers">
        <li><span class="mini-badge">EMNLP'26</span><a href="https://huggingface.co/inception42/Jais-2-8B-Chat" target="_blank" rel="noopener">Jais 2: Arabic-Centric Open LLMs</a></li>
        <li><span class="mini-badge">EACL'26</span><a href="https://arxiv.org/abs/2504.06011" target="_blank" rel="noopener">Nanda Family: Open Hindi LLMs</a></li>
        <li><span class="mini-badge">COLM'25</span><a href="https://arxiv.org/abs/2503.01493" target="_blank" rel="noopener">Sherkala-Chat: Kazakh LLM</a></li>
        <li><span class="mini-badge">ADIPEC'25</span><span>EnergyLLM for Oil &amp; Gas</span></li>
        <li><span class="mini-badge">ICML'24</span><a href="https://openreview.net/forum?id=XfA4HYYGLz" target="_blank" rel="noopener">Bilingual Adaptation of Foundation Models</a></li>
      </ul>
    </div>

    <div class="snapshot-card">
      <div class="snapshot-meta">2018 – 2023 · 4 papers</div>
      <h3>Graph ML &amp; Limited-Supervision NLP</h3>
      <p>Combining Graph Neural Networks with pretrained language models for unsupervised domain adaptation, contrastive pre-training, and disaster-response text mining.</p>
      <ul class="snapshot-papers">
        <li><span class="mini-badge">IEEE T-CSS</span><a href="https://doi.org/10.1109/TCSS.2022.3159109" target="_blank" rel="noopener">Unsupervised Domain Adaptation with Global &amp; Local GNNs</a></li>
        <li><span class="mini-badge">WebSci'22</span><a href="https://doi.org/10.1145/3501247.3531561" target="_blank" rel="noopener">GNN-Enhanced LMs for Multilingual Disaster Text</a></li>
        <li><span class="mini-badge">SAC'22</span><a href="https://doi.org/10.1145/3477314.3507194" target="_blank" rel="noopener">Graph Contrastive Pre-training (GCPT)</a></li>
        <li><span class="mini-badge">WWW'18</span><a href="https://doi.org/10.1145/3184558.3191621" target="_blank" rel="noopener">Class-Specific TF-IDF Boosting</a></li>
      </ul>
    </div>
  </div>
</section>

<section class="section">
  <div class="section-header">
    <h2>Teaching &amp; Talks</h2>
    <a class="section-more" href="{{ '/talks/' | relative_url }}">All talks →</a>
  </div>
  {% include youtube-cards.html %}
</section>

<section class="section" id="contact">
  <div class="contact-card">
    <div class="contact-copy">
      <h2>Contact Me</h2>
      <p>Always happy to connect on Large Language Models, Agentic AI, research collaborations, startup advisory, or mentoring. Based in {{ site.author.location }}.</p>
    </div>
    <div class="contact-actions">
      <div class="contact-buttons">
        <a class="btn-primary" href="mailto:{{ site.author.email }}">Email Me</a>
        {% if site.social.calendly %}
          <a class="btn-secondary" href="{{ site.social.calendly }}" target="_blank" rel="noopener">Book a 30-min Chat</a>
        {% endif %}
      </div>
      {% include social-icons.html %}
    </div>
  </div>
</section>
