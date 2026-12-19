---
layout: default
title: Publications
permalink: /publications/
---

# Publications

A selection of my peer-reviewed papers and preprints. For the complete and most up-to-date list, see [Google Scholar]({{ site.social.scholar }}) or [ORCID]({{ site.social.orcid }}).

<section class="section">
  <ul class="pub-list">
    {% for pub in site.data.publications %}
      <li class="pub-item">
        <div class="pub-top">
          <span class="venue-badge">{{ pub.venue }}</span>
          <span class="pub-title">{{ pub.title }}</span>
        </div>
        <p class="pub-authors">{{ pub.authors }} ({{ pub.year }})</p>
        {% if pub.links.size > 0 %}
          <div class="pub-links">
            {% for link in pub.links %}
              <a class="pub-link" href="{{ link.url }}" target="_blank" rel="noopener">{{ link.label }}</a>
            {% endfor %}
          </div>
        {% endif %}
      </li>
    {% endfor %}
  </ul>
</section>

<section class="section">
  <div class="section-header">
    <h2>Selected Talks</h2>
  </div>
  <ul>
    <li><strong>Introductory Graph Neural Networks (with Hands-On)</strong> — Invited talk at IIIT Kottayam (<a href="https://youtu.be/7UVFRzocVQ8" target="_blank" rel="noopener">Video</a>)</li>
    <li><strong>Graph Contrastive Pre-training (GCPT)</strong> — ACM SAC'22 (<a href="https://youtu.be/D2HdpJWp8zs" target="_blank" rel="noopener">Video</a>)</li>
    <li><strong>Semi-Supervised Granular Classification (SEMI)</strong> — ACM WebSci'20 (<a href="https://youtu.be/7X8pHrPn_ig" target="_blank" rel="noopener">Video</a>)</li>
    <li><strong>Matching Networks for One-Shot Learning</strong> — Paper presentation at TWiML</li>
  </ul>
</section>
