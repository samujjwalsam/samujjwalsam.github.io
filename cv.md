---
layout: default
title: CV
permalink: /cv/
---

# Curriculum Vitae

Applied Scientist with a Ph.D. in Machine Learning, specializing in Large Language Models, Agentic AI, Retrieval-Augmented Generation, and Graph Neural Networks.

<section class="section">
  <div class="section-header">
    <h2>Experience</h2>
  </div>
  <ul class="timeline">
    {% for role in site.data.experience.roles %}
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

<section class="section">
  <div class="section-header">
    <h2>Education</h2>
  </div>
  <ul class="timeline">
    {% for edu in site.data.experience.education %}
      <li class="timeline-item">
        <div class="timeline-period">{{ edu.period }}</div>
        <div>
          <div class="timeline-role">{{ edu.degree }}</div>
          <div class="timeline-org">{{ edu.school }}</div>
          {% if edu.detail != "" %}
            <p class="timeline-desc">{{ edu.detail }}</p>
          {% endif %}
        </div>
      </li>
    {% endfor %}
  </ul>
</section>

<section class="section">
  <div class="section-header">
    <h2>Technical Focus</h2>
  </div>
  <ul>
    <li><strong>LLM Training &amp; Serving:</strong> Multi-GPU/multi-node training (NVIDIA NeMo, MS-Swift), model merging (mergekit), evaluation (lm-evaluation-harness, LightEval, LLM-as-a-Judge), and deployment (vLLM, SGLang, Docker).</li>
    <li><strong>Agentic AI &amp; RAG:</strong> Workflow-driven agents, tool-calling (LangChain), ReAct, Tree-of-Thought, embedding-free RAG, and Retrieval-Augmented Thoughts (RAT).</li>
    <li><strong>Graph ML &amp; Efficiency:</strong> Large-scale GNNs (shaDow-GNN, E-GraphSAGE), quantization (BF16), and ONNX inference optimization.</li>
  </ul>
</section>

<section class="section">
  <div class="section-header">
    <h2>Selected Recognition</h2>
  </div>
  <ul>
    <li><strong>Team Award</strong> — Inception AI, G42 for open multilingual LLM releases (Jais-2, Nanda, Sherkala).</li>
    <li><strong>Intel Incubation Selection (~4% acceptance rate)</strong> &amp; Special Recognitions — Scalable GNN compute optimization at Intel.</li>
    <li><strong>International Summer Schools</strong> — Deep Learning &amp; Reinforcement Learning Summer School (Canada), BMS Summer School (Germany), Alan Turing Data Study Group (UK).</li>
    <li><strong>Applause Award</strong> — Security engineering and test automation at Veritas / Symantec.</li>
  </ul>
</section>
