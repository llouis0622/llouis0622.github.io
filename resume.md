---
layout: default
title: 이력서
description: 오신의(Shinui Oh) · AI Engineer · Enterprise AI, Knowledge Engineering, MLOps
permalink: /resume/
body_class: is-resume
image: /assets/img/avatar.jpg
---
{%- assign r = site.data.resume -%}
{%- assign p = site.data.profile -%}
{%- assign contacts = p.links | where_exp: "l", "l.contact" | sort: "contact" -%}

<article class="container resume">

  <header class="resume__header">
    <img class="resume__photo" src="{{ p.photo | relative_url }}" alt="{{ p.name }} 증명사진" width="132" height="170">
    <div class="resume__intro">
      <p class="eyebrow">Resume · 업데이트 {{ r.updated | date: "%Y.%m.%d" }}</p>
      <h1 class="resume__name">{{ p.name }} <span class="resume__name-en">{{ p.name_en }}</span></h1>
      <p class="resume__role">{{ p.role }} · {{ p.now.company }} {{ p.now.team }} {{ p.now.title }}</p>
      {%- if p.fields -%}<p class="resume__fields">{{ p.fields }}</p>{%- endif -%}
      <p class="resume__tagline">{{ p.headline }}</p>
    </div>
    <dl class="resume__contacts">
      {%- for c in contacts -%}
      <div><dt>{{ c.label }}</dt><dd><a href="{{ c.url }}"{% unless c.url contains 'mailto:' %} target="_blank" rel="noopener"{% endunless %}>{{ c.display }}</a></dd></div>
      {%- endfor -%}
      <div><dt>Web</dt><dd><a href="{{ '/' | absolute_url }}">{{ site.url | remove: "https://" }}</a></dd></div>
      <div><dt>Location</dt><dd>{{ p.location }}</dd></div>
    </dl>
    <div class="resume__tools no-print">
      <button class="btn btn--primary btn--sm" type="button" onclick="window.print()">PDF로 저장 · 인쇄</button>
      <a class="btn btn--ghost btn--sm" href="{{ '/projects/' | relative_url }}">프로젝트 전체 보기</a>
    </div>
  </header>

  <section class="resume__section">
    <h2 class="resume__h2">Profile</h2>
    <p class="resume__summary">{{ r.profile.summary }}</p>
    <ul class="resume__facts">
      {%- for h in r.highlights -%}
      <li><span class="resume__fact-num{% unless h.unit %} resume__fact-num--text{% endunless %}">{% if h.prefix %}<small class="resume__fact-prefix">{{ h.prefix }}</small>{% endif %}{{ h.num }}{% if h.unit %}<small>{{ h.unit }}</small>{% endif %}</span><span class="resume__fact-label">{{ h.label }}</span></li>
      {%- endfor -%}
    </ul>
  </section>

  <section class="resume__section">
    <h2 class="resume__h2">Experience</h2>
    {%- for job in r.experience -%}
    <div class="resume__entry">
      <div class="resume__entry-head">
        <div>
          <h3 class="resume__h3">{{ job.company }}</h3>
          <p class="resume__sub">{{ job.title }}</p>
        </div>
        <span class="resume__period">{{ job.period }}</span>
      </div>
      {%- for pj in job.projects -%}
      <div class="resume__project">
        <div class="resume__entry-head">
          <h4 class="resume__h4">{{ pj.name }}</h4>
          {%- if pj.period -%}<span class="resume__period">{{ pj.period }}</span>{%- endif -%}
        </div>
        {%- if pj.summary -%}<p class="resume__sub">{{ pj.summary }}</p>{%- endif -%}
        {%- if pj.stack -%}<p class="resume__stack">{{ pj.stack | join: " · " }}</p>{%- endif -%}
        <ul class="resume__bullets">
          {%- for b in pj.bullets -%}<li>{{ b }}</li>{%- endfor -%}
        </ul>
      </div>
      {%- endfor -%}
    </div>
    {%- endfor -%}
  </section>

  <section class="resume__section">
    <h2 class="resume__h2">Selected Projects</h2>
    {%- for pj in r.selected_projects -%}
    <div class="resume__entry resume__entry--compact">
      <div class="resume__entry-head">
        <div>
          <h3 class="resume__h3">{{ pj.name }}</h3>
          <p class="resume__sub">{{ pj.role }}</p>
        </div>
        <span class="resume__period">{{ pj.period }}</span>
      </div>
      {%- if pj.stack -%}<p class="resume__stack">{{ pj.stack | join: " · " }}</p>{%- endif -%}
      <ul class="resume__bullets">
        {%- for b in pj.bullets -%}<li>{{ b }}</li>{%- endfor -%}
      </ul>
      {%- if pj.links -%}
      <p class="resume__links">
        {%- for l in pj.links -%}<a href="{{ l.url }}" target="_blank" rel="noopener">{{ l.label }} <span class="no-print" aria-hidden="true">↗</span><span class="print-only">{{ l.url | remove: "https://" }}</span></a>{%- endfor -%}
      </p>
      {%- endif -%}
    </div>
    {%- endfor -%}
  </section>

  {%- if r.side_projects -%}
  <section class="resume__section">
    <h2 class="resume__h2">Tools &amp; Writing</h2>
    <ul class="resume__side">
      {%- for s in r.side_projects -%}
      <li>
        <div class="resume__entry-head">
          <h3 class="resume__h4">{{ s.name }}</h3>
          <span class="resume__period">{{ s.period }}</span>
        </div>
        <p class="resume__sub">{{ s.desc }}</p>
        {%- if s.stack -%}<p class="resume__stack">{{ s.stack | join: " · " }}</p>{%- endif -%}
        {%- if s.links -%}
        <p class="resume__links">
          {%- for l in s.links -%}<a href="{{ l.url }}" target="_blank" rel="noopener">{{ l.label }} <span class="no-print" aria-hidden="true">↗</span><span class="print-only">{{ l.url | remove: "https://" }}</span></a>{%- endfor -%}
        </p>
        {%- endif -%}
      </li>
      {%- endfor -%}
    </ul>
  </section>
  {%- endif -%}

  <section class="resume__section">
    <h2 class="resume__h2">Technical Skills</h2>
    <dl class="resume__skills">
      {%- for g in r.skills -%}
      <div class="resume__skill">
        <dt>{{ g.group }}</dt>
        <dd>{{ g.items | join: ", " }}</dd>
      </div>
      {%- endfor -%}
    </dl>
  </section>

  <section class="resume__section">
    <h2 class="resume__h2">Research &amp; Awards</h2>
    <div class="resume__cols">
      <div>
        <h3 class="resume__h3 resume__h3--sm">연구</h3>
        <ul class="resume__plain">
          {%- for x in r.research -%}
          <li><strong>{{ x.name }}</strong> · {{ x.org }} <span class="muted">{{ x.period }}</span><br><span class="muted">{{ x.desc }}</span></li>
          {%- endfor -%}
        </ul>
      </div>
      <div>
        <h3 class="resume__h3 resume__h3--sm">수상</h3>
        <ul class="resume__plain">
          {%- for x in r.awards -%}
          <li><strong>{{ x.name }}</strong>{% if x.note %} ({{ x.note }}){% endif %} · {{ x.org }} <span class="muted">{{ x.year }}</span></li>
          {%- endfor -%}
        </ul>
        <h3 class="resume__h3 resume__h3--sm">대회 참가</h3>
        <ul class="resume__plain">
          {%- for x in r.competitions -%}
          <li><strong>{{ x.name }}</strong> · {{ x.result }}{% if x.year %} <span class="muted">{{ x.year }}</span>{% endif %}</li>
          {%- endfor -%}
          {%- if r.competitions_note -%}
          <li class="muted">{% if r.competitions_url %}<a href="{{ r.competitions_url }}" target="_blank" rel="noopener">{{ r.competitions_note }}</a>{% else %}{{ r.competitions_note }}{% endif %}</li>
          {%- endif -%}
        </ul>
      </div>
    </div>
  </section>

  <section class="resume__section">
    <h2 class="resume__h2">Education</h2>
    <ul class="resume__plain">
      {%- for e in r.education -%}
      <li><strong>{{ e.school }}</strong> · {{ e.degree }} <span class="muted">{{ e.period }}</span></li>
      {%- endfor -%}
    </ul>
  </section>

  <section class="resume__section no-print">
    <h2 class="resume__h2">Links</h2>
    <ul class="resume__plain resume__plain--inline">
      {%- for l in p.links -%}
      <li><a href="{{ l.url }}"{% unless l.url contains 'mailto:' %} target="_blank" rel="noopener"{% endunless %}>{{ l.label }}</a></li>
      {%- endfor -%}
    </ul>
  </section>

</article>
