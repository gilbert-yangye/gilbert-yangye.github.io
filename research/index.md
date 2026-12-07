---
title: Research
permalink: /
---

<div class="research-hero">
  <h1>From human intelligence to embodied AI</h1>
  <p class="research-subhead">We build robots that learn skills and work alongside people, and we study how people think so that robots and AI can understand and assist them.</p>
</div>

{% include research-rail.html base="" %}

<p class="research-domains">Where we work: construction sites · offshore wind · healthcare and surgery · homes</p>

{% for t in site.data.research %}
{%- assign next = site.data.research[forloop.index] -%}
<section id="{{ t.id }}" class="thrust">
  <p class="thrust__eyebrow">{{ t.step }} · {{ t.stage }}</p>
  <h2>{{ t.title }}</h2>
  <p class="thrust__desc">{{ t.description }}</p>

  <figure class="thrust__figure {{ t.figure_class }}">
    <a href="{{ t.image }}" title="Open full-size image">
      {%- if t.webp %}
      <picture>
        <source srcset="{{ t.webp }}" type="image/webp">
        <img src="{{ t.image }}" alt="{{ t.alt }}" loading="lazy">
      </picture>
      {%- else %}
      <img src="{{ t.image }}" alt="{{ t.alt }}" loading="lazy">
      {%- endif %}
    </a>
  </figure>

  <div class="thrust__work">
    <h4>Selected work</h4>
    <ul class="thrust__list">
      {%- for id in t.selected %}
      {%- assign p = site.data.publications | where: "id", id | first %}
      {%- if p %}
      <li>{% include pub.html p=p compact=true %}</li>
      {%- endif %}
      {%- endfor %}
    </ul>
  </div>

  <p class="thrust__next">
    {%- if next %}
    <a href="#{{ next.id }}">Next: {{ next.step }} · {{ next.stage }} ↓</a>
    {%- else %}
    <a href="#page-top">Back to top ↑</a>
    {%- endif %}
  </p>
</section>
{% endfor %}

<div class="funders">
  <h3>Thanks to our funders</h3>
  <div class="funders__logos">
    <img src="/images/others/NSF.png" alt="NSF" class="funders__logo funders__logo--tall" />
    <img src="/images/others/Darpa.png" alt="DARPA" class="funders__logo" />
    <img src="/images/others/Meta.png" alt="Meta" class="funders__logo funders__logo--tall" />
  </div>
  <div class="funders__logos funders__logos--wide">
    <img src="/images/others/MassCEClogo.svg" alt="Massachusetts Clean Energy Center (MassCEC)" class="funders__logo funders__logo--wide" />
  </div>
</div>
