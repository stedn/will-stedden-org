---
layout: default
---
<style>
  .hl { max-width: 1100px; margin: 0 auto; padding: 110px 20px 60px; text-align: left; color: #b5b5b5; font-weight: 300; }
  .hl h1 { font-size: 2rem; font-weight: 300; color: #ececec; margin: 0 0 .3em; text-align: center; }
  .hl-sub { text-align: center; margin: 0 0 2.2em; color: #9a9a9a; }
  .hl a { color: #7fd3c6; }
  .hl a:hover { color: #b4efe6; text-decoration: none; }
  .hl-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 22px; }
  .hl-card { background: #2a2a2a; border: 1px solid #333; border-radius: 10px; overflow: hidden; display: flex; flex-direction: column; transition: border-color .15s, transform .15s; }
  .hl-card:hover { border-color: #4b6f69; transform: translateY(-2px); }
  .hl-img { display: block; aspect-ratio: 4 / 3; background: #1b1b1b; overflow: hidden; }
  .hl-img img { width: 100%; height: 100%; object-fit: cover; display: block; }
  .hl-body { padding: 12px 14px 14px; display: flex; flex-direction: column; flex: 1; }
  .hl-name { font-weight: 700; font-size: 1.05rem; color: #ececec !important; margin-bottom: 4px; }
  .hl-text { font-size: .9rem; line-height: 1.45; margin: 0 0 10px; flex: 1; }
  .hl-links { font-size: .85rem; display: flex; gap: 12px; flex-wrap: wrap; }
  @media (max-width: 960px) { .hl-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
  @media (max-width: 520px) { .hl { padding-top: 90px; } .hl-grid { grid-template-columns: 1fr; } .hl h1 { font-size: 1.6rem; } }
</style>

<div class="hl">
  <h1>Highlighted projects</h1>
  <p class="hl-sub">A few projects I've worked on and published in various formats. For everything over time, see the <a href="/history">project timeline</a>.</p>
  <div class="hl-grid">
{% assign projects = site.data.highlights %}
{% for p in projects %}
    <div class="hl-card">
      <a class="hl-img" href="{{ p.url }}" target="_blank" rel="noopener"><img src="/images/{{ p.img }}" alt="{{ p.name }}" loading="lazy"></a>
      <div class="hl-body">
        <a class="hl-name" href="{{ p.url }}" target="_blank" rel="noopener">{{ p.name }}</a>
        <p class="hl-text">{{ p.desc }}</p>
        <div class="hl-links">{% for l in p.links %}<a href="{{ l.url }}" target="_blank" rel="noopener">{{ l.label }}</a>{% endfor %}</div>
      </div>
    </div>
{% endfor %}
  </div>
</div>
