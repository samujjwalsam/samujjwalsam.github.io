---
layout: default
title: CV
permalink: /cv/
---

<!-- CV page: Experience and Education are driven by `_data/experience.yml`. -->
<header class="page-header">
<h1>Curriculum Vitae</h1>
<p class="page-subtitle">Applied Scientist (Ph.D. in Machine Learning) specializing in Large Language Models, Agentic AI, RAG, and Graph Neural Networks.</p>
</header>

<section class="section">
<h2 class="section-title">Experience</h2>
<ol class="exp-timeline">
{% for role in site.data.experience.roles %}
<li class="exp-item{% if role.current %} is-current{% endif %}">
<span class="exp-dot" aria-hidden="true"></span>
<div class="exp-card">
<div class="exp-header">
<span class="exp-role">{{ role.title }}</span>
<span class="exp-period">{{ role.period }}</span>
</div>
<div class="exp-org">{{ role.org }} · {{ role.location }}</div>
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

<!-- Edit Technical Focus and Selected Recognition directly below -->
<section class="section">
<h2 class="section-title">Technical Focus</h2>
<div class="card-panel">
<ul>
<li><strong>LLM Training &amp; Serving:</strong> Multi-GPU/multi-node training (NVIDIA NeMo, MS-Swift), model merging (mergekit), evaluation (lm-evaluation-harness, LightEval, LLM-as-a-Judge), and deployment (vLLM, SGLang, Docker).</li>
<li><strong>Agentic AI &amp; RAG:</strong> Workflow-driven agents, tool-calling (LangChain), ReAct, Tree-of-Thought, embedding-free RAG, and Retrieval-Augmented Thoughts (RAT).</li>
<li><strong>Graph ML &amp; Efficiency:</strong> Large-scale GNNs (shaDow-GNN, E-GraphSAGE), quantization (BF16), and ONNX inference optimization.</li>
</ul>
</div>
</section>

<section class="section">
<h2 class="section-title">Selected Recognition</h2>
<div class="card-panel">
<ul>
<li><strong>Team Award</strong> — Inception42 (A G42 Company) for open multilingual LLM releases (Jais-2, Nanda, Sherkala).</li>
<li><strong>Intel Incubation Selection (~4% acceptance rate)</strong> &amp; Special Recognitions — Scalable GNN compute optimization at Intel.</li>
<li><strong>International Summer Schools</strong> — Deep Learning &amp; Reinforcement Learning Summer School (Canada), BMS Summer School (Germany), Alan Turing Data Study Group (UK).</li>
<li><strong>Applause Award</strong> — Security engineering and test automation at Veritas / Symantec.</li>
</ul>
</div>
</section>
