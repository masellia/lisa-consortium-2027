---
layout: conference
title: Local Organizing Committee
description: Local Organizing Committee for the LISA Consortium Meeting 2027 at GSSI.
permalink: /information/local-organizing-committee/
conference: lisa-consortium-2027
conference_page: local-organizing-committee
conference_section: information
---

{% assign conference = site.data.conferences[page.conference] %}

<header class="conference-page-intro">
<!--  <p class="conference-section-kicker">The team at GSSI</p> -->
  <h1>Local Organizing Committee</h1>
  <p>If you need help, look for these faces.</p>
</header>

<div class="conference-page-body">
  <div class="conference-profile-grid">
    {% for member in conference.local_committee %}
      <article class="conference-profile-card">
        {% if member.image %}
          <img src="{{ member.image | relative_url }}" alt="{{ member.image_alt | default: member.name | escape }}" loading="lazy">
        {% else %}
          <div class="conference-profile-placeholder" role="img" aria-label="Portrait of {{ member.name }} coming soon">
            <span>{{ member.initials }}</span>
          </div>
        {% endif %}
        <h2>{{ member.name }}</h2>
      </article>
    {% endfor %}
  </div>

  {% if conference.partner_committee %}
  <section class="conference-partner-section" aria-labelledby="partner-committee-heading">
    <h2 id="partner-committee-heading">Organizing Committee members from partner institutions</h2>
    <p>The meeting is co-sponsored by the following institutions, represented on the organizing committee by:</p>
    <div class="conference-profile-grid">
      {% for member in conference.partner_committee %}
        <article class="conference-profile-card">
          {% if member.image %}
            <img src="{{ member.image | relative_url }}" alt="{{ member.image_alt | default: member.name | escape }}" loading="lazy">
          {% else %}
            <div class="conference-profile-placeholder" role="img" aria-label="Portrait of {{ member.name }} coming soon">
              <span>{{ member.initials }}</span>
            </div>
          {% endif %}
          <h3>{{ member.name }}</h3>
          {% if member.affiliation %}<p class="conference-profile-affiliation">{{ member.affiliation }}</p>{% endif %}
        </article>
      {% endfor %}
    </div>
  </section>
  {% endif %}
</div>
