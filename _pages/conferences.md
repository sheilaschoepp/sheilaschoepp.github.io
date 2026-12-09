---
layout: page
title: conferences
permalink: /conferences/
description: Status and sorting follow the main-track paper deadline, or the abstract deadline when no paper date is available.
nav: false
nav_order: 3
---

<link rel="stylesheet" href="{{ '/assets/css/conferences.css' | relative_url | bust_file_cache }}">

<!-- Adapted from Pulkit Verma's MIT-licensed conference page; see LICENSE.
     https://github.com/pulkitverma25/pulkitverma25.github.io -->

{% assign empty_array = '' | split: ',' %}
{% assign conferences = site.conferences | sort_natural: 'shortname' %}
{% assign filter_tags = empty_array %}
{% for entry in conferences %}
{% assign entry_tags = entry.tags | default: empty_array %}
{% assign filter_tags = filter_tags | concat: entry_tags %}
{% endfor %}
{% assign filter_tags = filter_tags | uniq | sort %}

<div class="conference-deadlines" id="conference-browser">
  <p class="conf-notice" role="note">
    <i class="fa-solid fa-triangle-exclamation" aria-hidden="true"></i>
    <span><strong>Check dates before you rely on them.</strong> This page is maintained by Claude, an AI assistant, and may contain errors. Confirm each deadline on the conference's official site.</span>
  </p>
  <div class="conf-toolbar">
    {% include site_filter.liquid id='conf-search' label='Search conferences, workshops, tracks, or locations' %}
    <div class="conf-tag-filters" role="group" aria-label="Filter by research area">
      {% for tag in filter_tags %}
        {% assign tag_name = tag %}
        {% assign tag_icon = 'fa-tag' %}
        {% case tag %}
          {% when 'AP' %}{% assign tag_name = 'Automated planning' %}{% assign tag_icon = 'fa-route' %}
          {% when 'CV' %}{% assign tag_name = 'Computer vision' %}{% assign tag_icon = 'fa-eye' %}
          {% when 'HCI' %}{% assign tag_name = 'Human-computer interaction' %}{% assign tag_icon = 'fa-hand-pointer' %}
          {% when 'KR' %}{% assign tag_name = 'Knowledge representation' %}{% assign tag_icon = 'fa-diagram-project' %}
          {% when 'ML' %}{% assign tag_name = 'Machine learning' %}{% assign tag_icon = 'fa-brain' %}
          {% when 'NLP' %}{% assign tag_name = 'Natural language processing' %}{% assign tag_icon = 'fa-comments' %}
          {% when 'RL' %}{% assign tag_name = 'Reinforcement learning' %}{% assign tag_icon = 'fa-arrow-rotate-right' %}
          {% when 'RO' %}{% assign tag_name = 'Robotics' %}{% assign tag_icon = 'fa-robot' %}
        {% endcase %}
        <button type="button" class="conf-tag-btn" data-tag="{{ tag | escape }}" title="{{ tag_name | escape }}" aria-label="{{ tag_name | escape }}" aria-pressed="false"><i class="fa-solid {{ tag_icon }}" aria-hidden="true"></i> {{ tag | escape }}</button>
      {% endfor %}
    </div>
    <div class="conf-sort-wrap">
      <label for="conf-sort">Sort</label>
      <select id="conf-sort">
        <option value="deadline" selected>Soonest deadline</option>
        <option value="confdate">Conference date</option>
        <option value="name">Name (A–Z)</option>
      </select>
    </div>
  </div>

  <div class="conf-grid" id="conf-grid">
    {% for conference in conferences %}
      {% assign conference_tags = conference.tags %}
      {% assign track_names = conference.tracks | map: 'name' | join: ' ' %}
      {% assign search_blob = conference.shortname | append: ' ' | append: conference.name | append: ' ' | append: conference.location | append: ' ' | append: track_names | downcase %}
      <article class="conf-card hoverable" data-name="{{ conference.shortname | escape }}" data-tags="{{ conference_tags | join: ',' | escape }}" data-search="{{ search_blob | escape }}" data-start="{{ conference.start_date | escape }}">
        <div class="conf-card-header">
          <div class="conf-card-header-content">
            <div class="conf-card-top">
              <div class="conf-tags">
                {% for tag in conference_tags %}
                  <span class="conf-tag">{{ tag | escape }}</span>
                {% endfor %}
              </div>
              <span class="conf-status-badge" data-role="status"></span>
            </div>
            <h3 class="conf-card-title"><a href="{{ conference.website | escape }}" target="_blank" rel="noopener noreferrer">{{ conference.shortname | escape }}</a></h3>
            <p class="conf-card-name">{{ conference.name | escape }}</p>
            <div class="conf-card-meta">
              <span><i class="fa-solid fa-location-dot" aria-hidden="true"></i>{{ conference.location | escape }}</span>
              <span><i class="fa-solid fa-calendar-days" aria-hidden="true"></i>{{ conference.dates | escape }}</span>
            </div>
          </div>
        </div>
        <div class="conf-tracks">
          {% for track in conference.tracks %}
            <div class="conf-track">
              <div class="conf-track-name">
                {% if track.source %}<a href="{{ track.source | escape }}" target="_blank" rel="noopener noreferrer">{{ track.name | escape }}</a>{% else %}{{ track.name | escape }}{% endif %}
              </div>
              {% for deadline in track.deadlines %}
                <div class="conf-deadline-row" data-kind="{% if deadline.decision %}decision{% else %}submission{% endif %}"{% if track.name == 'Main track' and deadline.decision != true and deadline.submission_type %} data-main-submission="{{ deadline.submission_type | escape }}"{% endif %}{% if deadline.previous_edition %} data-previous-edition="{{ deadline.previous_edition | escape }}"{% else %} data-sort-date="{{ deadline.display | date: '%Y-%m-%d' | escape }}"{% if deadline.tentative_from %} data-tentative-from="{{ deadline.tentative_from | escape }}"{% elsif deadline.date and deadline.date != empty %} data-deadline="{{ deadline.date | escape }}"{% endif %}{% endif %}>
                  <span class="conf-deadline-label">{{ deadline.label | escape }}</span>
                  <span class="conf-deadline-date">
                    {{ deadline.display | default: 'N/A' | escape }}
                    {% if deadline.tentative_from %}<small class="conf-deadline-reference"><a href="{{ deadline.source | default: track.source | escape }}" target="_blank" rel="noopener noreferrer" title="Tentative date based on the {{ deadline.tentative_from | escape }} edition">Tentative · {{ deadline.tentative_from | escape }}</a></small>{% endif %}
                    {% if deadline.previous_edition %}<small class="conf-deadline-reference">{{ deadline.previous_edition | escape }} edition</small>{% endif %}
                  </span>
                  {% if deadline.previous_edition == nil %}
                    <span class="conf-countdown" data-role="countdown"></span>
                  {% endif %}
                </div>
              {% endfor %}
            </div>
          {% endfor %}
        </div>
        <div class="conf-card-footer">
          <p class="conf-card-timezone">Time zone: {{ conference.timezone | escape }}</p>
          <a class="conf-card-link" href="{{ conference.website | escape }}" target="_blank" rel="noopener noreferrer">Visit website <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i></a>
        </div>
      </article>
    {% endfor %}
  </div>

  <div class="conf-empty-state" id="conf-empty-state"{% if conferences.size > 0 %} hidden{% endif %}>No conferences match your filters.</div>
</div>

<script src="{{ '/assets/js/conferences.js' | relative_url | bust_file_cache }}" type="module"></script>
