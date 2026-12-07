---
title: Home
nav_order: 1
---

<div class="sangha-welcome" markdown="1">
<span class="sangha-eyebrow">Meditation · Dharma · Reflection</span>

# Sangha Notes

A personal collection of notes from meditation lessons, Dharma talks, workshops, and retreats.
{: .sangha-intro }
</div>

<section class="sangha-mobile-notes" aria-labelledby="browse-teachings">
  <h2 id="browse-teachings">Browse teachings</h2>
  {% assign notes = site.pages | sort: "name" | reverse %}
  {% for note in notes %}
    {% if note.title and note.url != page.url and note.layout != "minimal" and note.nav_exclude != true and note.name contains ".md" %}
      <a class="sangha-note-link" href="{{ note.url | relative_url }}">
        {% if note.date %}<span class="sangha-note-date">{{ note.date | date: "%B %-d, %Y" }}</span>{% endif %}
        <span>{{ note.title | escape }}</span>
      </a>
    {% endif %}
  {% endfor %}
</section>

## Exploring the notes

Choose a teaching from the navigation on the left, or use the search bar to find a topic, practice, or phrase. On smaller screens, open the navigation menu at the top.

These notes are a way to revisit teachings, deepen understanding, and bring the practice into everyday life.
