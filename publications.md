---
layout: default
title: Publications
permalink: /publications/
---

<header class="page-header">
  <h1>Publications</h1>
  <p class="page-subtitle">
    Selected peer-reviewed papers and preprints. Full list on
    <a href="{{ site.social.scholar }}" target="_blank" rel="noopener">Google Scholar</a> and
    <a href="{{ site.social.orcid }}" target="_blank" rel="noopener">ORCID</a>.
  </p>
</header>

{% assign pubs_by_year = site.data.publications | group_by: "year" %}
{% for group in pubs_by_year %}
<section class="pub-year-group">
  <h2 class="pub-year-heading">{{ group.name }}</h2>
  <ul class="pub-list">
    {% for pub in group.items %}
      <li class="pub-entry">
        <div>
          <span class="venue-badge">{{ pub.badge }}</span>
        </div>
        <div>
          <div class="pub-title">{{ pub.title }}</div>
          <div class="pub-authors">{{ pub.authors | replace: "Samujjwal Ghosh", "<strong>Samujjwal Ghosh</strong>" }}</div>
          <div class="pub-venue">{{ pub.venue }}</div>
          <div class="pub-actions">
            {% for link in pub.links %}
              <a class="pub-btn" href="{{ link.url }}" target="_blank" rel="noopener">{{ link.label }}</a>
            {% endfor %}
            {% if pub.bibtex %}
              <button class="pub-btn bibtex-toggle" type="button" data-target="bib-{{ pub.id }}">BibTeX</button>
            {% endif %}
          </div>
          {% if pub.bibtex %}
            <pre id="bib-{{ pub.id }}" class="bibtex-block">{{ pub.bibtex | strip }}</pre>
          {% endif %}
        </div>
      </li>
    {% endfor %}
  </ul>
</section>
{% endfor %}

<script>
  (function () {
    var buttons = document.querySelectorAll('.bibtex-toggle');
    buttons.forEach(function (btn) {
      btn.addEventListener('click', function () {
        var target = document.getElementById(btn.getAttribute('data-target'));
        if (target) {
          target.classList.toggle('open');
        }
      });
    });
  })();
</script>
