---
layout: default
---

<style>
  .fin { max-width: 1180px; margin: 0 auto; padding: 5.5em 18px 4em; text-align: left; color: #9c9c9c; font-weight: 300; }
  .fin h1 { font-size: 1.7rem; font-weight: 300; color: #ececec; margin: 0 0 .25em; text-align: center; }
  .fin-sub { text-align: center; font-size: .95rem; margin-bottom: 1.6em; }
  .fin-controls { display: flex; flex-wrap: wrap; gap: 10px 22px; align-items: center; margin-bottom: 14px; }
  .fin-group { display: flex; align-items: center; gap: 6px; }
  .fin-group > span { font-size: .78rem; text-transform: lowercase; color: #8a8a8a; margin-right: 2px; }
  .fin-seg { display: inline-flex; border: 1px solid #3a3a3a; border-radius: 7px; overflow: hidden; }
  .fin-seg button { background: transparent; color: #b5b5b5; border: 0; padding: 5px 11px; font: inherit; font-size: .85rem; cursor: pointer; }
  .fin-seg button + button { border-left: 1px solid #3a3a3a; }
  .fin-seg button:hover { background: rgba(255,255,255,.05); }
  .fin-seg button.on { background: #e9e9e9; color: #191919; font-weight: 700; }
  .fin-check { display: inline-flex; align-items: center; gap: 6px; font-size: .85rem; color: #b5b5b5; cursor: pointer; user-select: none; }
  .fin-tiles { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin: 6px 0 18px; }
  .fin-tile { background: #282828; border: 1px solid #323232; border-radius: 10px; padding: 10px 14px; }
  .fin-tile .lbl { font-size: .78rem; color: #8f8f8f; }
  .fin-tile .val { font-size: 1.45rem; color: #efefef; font-weight: 700; line-height: 1.3; }
  .fin-tile .note { font-size: .75rem; color: #8a8a8a; }
  .fin-legend { display: flex; flex-wrap: wrap; gap: 6px; margin: 0 0 8px; }
  .fin-chip { display: inline-flex; align-items: center; gap: 7px; padding: 4px 10px; border: 1px solid #3a3a3a; border-radius: 999px; background: transparent; color: #d6d6d6; font: inherit; font-size: .82rem; cursor: pointer; }
  .fin-chip i { width: 10px; height: 10px; border-radius: 2px; display: inline-block; }
  .fin-chip.off { color: #6c6c6c; border-style: dashed; }
  .fin-chip.off i { opacity: .25; }
  .fin-chip:hover { background: rgba(255,255,255,.05); }
  .fin-hint { font-size: .75rem; color: #707070; margin: -2px 0 8px; }
  #fin-chart svg, #fin-overview svg { display: block; overflow: visible; }
  .fin-axis text { fill: #9c9c9c; font-size: 12px; font-family: inherit; font-variant-numeric: tabular-nums; }
  .fin-axis path, .fin-axis line { stroke: #474747; }
  .fin-grid line { stroke: #303030; }
  .fin-grid path { display: none; }
  .fin-ov-label { font-size: .75rem; color: #777; margin: 10px 0 2px; }
  .fin-tip { text-align: left; position: fixed; z-index: 40; min-width: 210px; max-width: 300px; padding: 10px 12px; background: rgba(18,18,18,.97); border: 1px solid #3a3a3a; border-radius: 8px; box-shadow: 0 8px 24px rgba(0,0,0,.5); pointer-events: none; opacity: 0; transition: opacity .1s; font-size: .84rem; }
  .fin-tip.show { opacity: 1; }
  .fin-tip .t-head { color: #9c9c9c; font-size: .78rem; margin-bottom: 2px; }
  .fin-tip .t-total { color: #efefef; font-size: 1.15rem; font-weight: 700; }
  .fin-tip .t-inc { color: #9c9c9c; margin-bottom: 6px; }
  .fin-tip .t-row { display: flex; align-items: center; gap: 8px; line-height: 1.55; }
  .fin-tip .t-row b { color: #efefef; min-width: 62px; text-align: right; font-variant-numeric: tabular-nums; }
  .fin-tip .t-row span { color: #a8a8a8; }
  .fin-tip .t-key { width: 12px; height: 3px; border-radius: 2px; flex: none; }
  .fin-tip .t-sub { color: #808080; font-size: .74rem; padding-left: 20px; margin-top: -2px; }
  .fin-table-wrap { margin-top: 22px; }
  .fin-table-wrap summary { cursor: pointer; color: #b5b5b5; font-size: .9rem; }
  .fin-table { width: 100%; border-collapse: collapse; margin-top: 10px; font-size: .86rem; }
  .fin-table th, .fin-table td { padding: 6px 8px; border-bottom: 1px solid #2e2e2e; text-align: right; font-variant-numeric: tabular-nums; }
  .fin-table th { color: #8f8f8f; font-weight: 400; }
  .fin-table td { color: #d6d6d6; }
  .fin-table th:first-child, .fin-table td:first-child { text-align: left; }
  .fin-table tr.grp td { color: #efefef; font-weight: 700; }
  .fin-table tr.subrow td:first-child { padding-left: 26px; color: #a0a0a0; }
  .fin-table .swatch { display: inline-block; width: 10px; height: 10px; border-radius: 2px; margin-right: 8px; }
  .fin-error { padding: 3em 0; text-align: center; color: #c88; }
  @media (max-width: 760px) {
    .fin { padding-top: 6.5em; }
    .fin-tiles { grid-template-columns: repeat(2, 1fr); }
    .fin-tile .val { font-size: 1.2rem; }
    .fin-table .hide-sm { display: none; }
  }
</style>

<div class="fin">
  <h1>Household finances</h1>
  <div class="fin-sub">What we earn and spend, every quarter since 2014, and how we split it.</div>

  <div class="fin-controls">
    <div class="fin-group"><span>range</span><div class="fin-seg" id="fin-range">
      <button data-v="all" class="on">all</button><button data-v="10">10y</button><button data-v="5">5y</button><button data-v="2">2y</button>
    </div></div>
    <div class="fin-group"><span>per</span><div class="fin-seg" id="fin-period">
      <button data-v="q" class="on">quarter</button><button data-v="y">year</button>
    </div></div>
    <div class="fin-group"><span>view</span><div class="fin-seg" id="fin-view">
      <button data-v="stack" class="on">amounts</button><button data-v="share">share</button><button data-v="lines">trends</button><button data-v="income">income</button><button data-v="split">split</button>
    </div></div>
    <div class="fin-group" id="fin-whose"><span>whose</span><div class="fin-seg" id="fin-scale">
      <button data-v="all" class="on">household</button><button data-v="mine">my share</button>
    </div></div>
    <label class="fin-check"><input type="checkbox" id="fin-income"> income line</label>
  </div>

  <div class="fin-tiles" id="fin-tiles"></div>

  <div id="fin-cats"><div class="fin-legend" id="fin-legend"></div>
  <div class="fin-hint">click a category to hide it &middot; double-click to show only that one &middot; * partial year</div></div>

  <div id="fin-chart"></div>
  <div class="fin-ov-label">drag across this strip to zoom to any window</div>
  <div id="fin-overview"></div>

  <details class="fin-table-wrap" id="fin-table-wrap">
    <summary>table view</summary>
    <div id="fin-table"></div>
  </details>
</div>
<div class="fin-tip" id="fin-tip"></div>

<script src="https://cdn.jsdelivr.net/npm/d3@7"></script>
<script>
(function () {
  var BASE = "https://docs.google.com/spreadsheets/d/1Yp7CPoeeuPLLBhxKRa4SIzQBT_PXXti8uOfKhQfmndY/gviz/tq?tqx=out:json";
  // Fixed category groups: eight validated hues in a fixed order, plus neutral "other".
  var GROUPS = [
    { id: "rent",   name: "rent",               cats: ["rent"],           color: "#338ced" },
    { id: "child",  name: "childcare",          cats: ["child"],          color: "#e76624" },
    { id: "groc",   name: "groceries",          cats: ["groc"],           color: "#00a888" },
    { id: "rec",    name: "rec",                cats: ["rec"],            color: "#d28e05" },
    { id: "house",  name: "house",              cats: ["house"],          color: "#e24d8b" },
    { id: "med",    name: "medical",            cats: ["med"],            color: "#0aac23" },
    { id: "move",   name: "transport + car",    cats: ["trans", "car"],   color: "#9887ef" },
    { id: "travel", name: "flights + vacation", cats: ["flight", "vac"],  color: "#eb6263" },
    { id: "other",  name: "other",              cats: [],                 color: "#7d7d7d" }
  ];
  var state = { range: "all", lo: 0, hi: 0, period: "q", view: "stack", scale: "all", income: false, hidden: {} };
  var Q = [];          // quarters: {key, date, label, year, cats:{}, income, wInc, wExp}
  var tip = document.getElementById("fin-tip"), P0label = "";
  var fmt = d3.format("$,.0f");
  var fmtK = function (v) { return Math.abs(v) >= 1000 ? "$" + d3.format(",.1~f")(v / 1000) + "k" : fmt(v); };

  function gviz(sheet) {
    return fetch(BASE + (sheet ? "&sheet=" + sheet : "")).then(function (r) { return r.text(); }).then(function (t) {
      return JSON.parse(t.substring(t.indexOf("{"), t.lastIndexOf("}") + 1)).table;
    });
  }
  function ym(c) {
    if (!c) return null;
    var s = String(c.f != null ? c.f : c.v);
    var m = s.match(/^(\d{4})-(\d{1,2})/);
    return m ? +m[1] * 100 + +m[2] : null;
  }
  function num(c) { return c && c.v != null && c.v !== "" ? +c.v || 0 : 0; }

  Promise.all([gviz(""), gviz("Income"), gviz("Split")]).then(function (res) {
    var exp = res[0], inc = res[1], split = res[2];
    var cols = [];
    exp.cols.forEach(function (c, i) {
      if (i === 0 || !c.label) return;
      var used = exp.rows.some(function (r) { return r.c[i] && r.c[i].v != null && r.c[i].v !== ""; });
      if (used) cols.push({ i: i, name: c.label });
    });
    var known = {};
    GROUPS.forEach(function (g) { g.cats.forEach(function (c) { known[c] = g.id; }); });
    var other = GROUPS[GROUPS.length - 1];
    cols.forEach(function (c) { if (!known[c.name]) { other.cats.push(c.name); known[c.name] = "other"; } });

    var incomeBy = {}, splitBy = {};
    inc.rows.forEach(function (r) { var k = ym(r.c[0]); if (k) incomeBy[k] = num(r.c[2]); });
    split.rows.forEach(function (r) { var k = ym(r.c[0]); if (k) splitBy[k] = { i: num(r.c[1]), e: num(r.c[2]) }; });

    exp.rows.forEach(function (r) {
      var k = ym(r.c[0]); if (!k) return;
      var y = Math.floor(k / 100), m = k % 100;
      var q = { key: k, year: y, date: new Date(y, m - 1, 1), label: "Q" + Math.ceil(m / 3) + " " + y, cats: {},
                income: incomeBy[k] || 0, wInc: splitBy[k] ? splitBy[k].i : 0.5, wExp: splitBy[k] ? splitBy[k].e : 0.5 };
      cols.forEach(function (c) { q.cats[c.name] = num(r.c[c.i]); });
      Q.push(q);
    });
    Q.sort(function (a, b) { return a.key - b.key; });
    // The Split sheet holds my share of cumulative income/spending since 2014.
    // Recover each quarter's own share from consecutive cumulative values.
    var cI = 0, cE = 0, pI = 0, pE = 0;
    Q.forEach(function (q) {
      var e = 0; for (var c in q.cats) e += q.cats[c];
      var s = splitBy[q.key], nI = cI + q.income, nE = cE + e;
      if (s) {
        q.wInc = q.income > 0 ? Math.max(0, Math.min(1, (s.i * nI - pI * cI) / q.income)) : s.i;
        q.wExp = e > 0 ? Math.max(0, Math.min(1, (s.e * nE - pE * cE) / e)) : s.e;
        pI = s.i; pE = s.e;
      }
      cI = nI; cE = nE;
    });
    state.lo = 0; state.hi = Q.length - 1;
    var qv = new URLSearchParams(location.search).get("view");
    if (["stack", "share", "lines", "income", "split"].indexOf(qv) >= 0) {
      state.view = qv;
      document.querySelectorAll("#fin-view button").forEach(function (b) { b.classList.toggle("on", b.getAttribute("data-v") === qv); });
    }
    buildControls(); render();
    var lastW = 0;
    window.addEventListener("resize", function () {
      clearTimeout(window.__finT);
      window.__finT = setTimeout(function () {
        var w = document.getElementById("fin-chart").clientWidth;
        if (w !== lastW) { lastW = w; render(); }
      }, 150);
    });
  }).catch(function (e) {
    document.getElementById("fin-chart").innerHTML = '<div class="fin-error">The finance data could not be loaded right now.</div>';
    console.error(e);
  });

  function visibleGroups() { return GROUPS.filter(function (g) { return !state.hidden[g.id]; }); }

  // Periods in the current range, aggregated to quarter or year, scaled by whose share.
  function periods() {
    var out = [], byYear = {};
    for (var i = state.lo; i <= state.hi; i++) {
      var q = Q[i], fE = state.scale === "mine" ? q.wExp : 1, fI = state.scale === "mine" ? q.wInc : 1;
      var row = { label: q.label, date: q.date, n: 1, cats: {}, income: q.income * fI, hI: q.income, mI: q.income * q.wInc, hE: 0, mE: 0 };
      for (var c in q.cats) { row.cats[c] = q.cats[c] * fE; row.hE += q.cats[c]; row.mE += q.cats[c] * q.wExp; }
      if (state.period === "q") { out.push(row); continue; }
      var y = byYear[q.year];
      if (!y) { y = byYear[q.year] = { label: String(q.year), date: new Date(q.year, 0, 1), n: 0, cats: {}, income: 0, hI: 0, mI: 0, hE: 0, mE: 0 }; out.push(y); }
      y.n++; y.income += row.income; y.hI += row.hI; y.mI += row.mI; y.hE += row.hE; y.mE += row.mE;
      for (var c2 in row.cats) y.cats[c2] = (y.cats[c2] || 0) + row.cats[c2];
    }
    var aI = 0, aMI = 0, aE = 0, aME = 0;
    out.forEach(function (p) {
      p.sI = p.hI > 0 ? p.mI / p.hI : null; p.sE = p.hE > 0 ? p.mE / p.hE : null;
      aI += p.hI; aMI += p.mI; aE += p.hE; aME += p.mE;
      p.cumI = aI > 0 ? aMI / aI : null; p.cumE = aE > 0 ? aME / aE : null;
      p.partial = state.period === "y" && p.n < 4;
      p.g = {}; p.total = 0;
      GROUPS.forEach(function (g) {
        var s = 0; g.cats.forEach(function (c) { s += p.cats[c] || 0; });
        p.g[g.id] = s; p.total += s;
      });
      p.shown = 0; visibleGroups().forEach(function (g) { p.shown += p.g[g.id]; });
    });
    return out;
  }

  function buildControls() {
    function seg(id, key, after) {
      var el = document.getElementById(id);
      el.addEventListener("click", function (e) {
        var b = e.target.closest("button"); if (!b) return;
        el.querySelectorAll("button").forEach(function (x) { x.classList.toggle("on", x === b); });
        state[key] = b.getAttribute("data-v");
        if (after) after();
        render();
      });
    }
    seg("fin-range", "range", function () {
      var n = Q.length;
      state.hi = n - 1;
      state.lo = state.range === "all" ? 0 : Math.max(0, n - 4 * +state.range);
    });
    seg("fin-period", "period");
    seg("fin-view", "view", function () {
      var u = new URL(location.href);
      if (state.view === "stack") u.searchParams.delete("view"); else u.searchParams.set("view", state.view);
      history.replaceState(null, "", u);
    }); seg("fin-scale", "scale");
    document.getElementById("fin-income").addEventListener("change", function (e) { state.income = e.target.checked; render(); });

    var leg = document.getElementById("fin-legend");
    GROUPS.forEach(function (g) {
      var b = document.createElement("button");
      b.className = "fin-chip"; b.setAttribute("data-id", g.id);
      var sw = document.createElement("i"); sw.style.background = g.color;
      b.appendChild(sw); b.appendChild(document.createTextNode(g.name));
      b.title = g.cats.join(", ");
      var clickT = null;
      b.addEventListener("click", function () {
        clearTimeout(clickT);
        clickT = setTimeout(function () {
          state.hidden[g.id] = !state.hidden[g.id];
          if (visibleGroups().length === 0) state.hidden = {};
          render();
        }, 220);
      });
      b.addEventListener("dblclick", function () {
        clearTimeout(clickT);
        var only = visibleGroups().length === 1 && !state.hidden[g.id];
        state.hidden = {};
        if (!only) GROUPS.forEach(function (o) { if (o.id !== g.id) state.hidden[o.id] = true; });
        render();
      });
      leg.appendChild(b);
    });
  }

  function render() {
    document.querySelectorAll(".fin-chip").forEach(function (b) { b.classList.toggle("off", !!state.hidden[b.getAttribute("data-id")]); });
    var incv = state.view === "income" || state.view === "split";
    document.getElementById("fin-income").parentNode.style.display = (state.view === "share" || incv) ? "none" : "";
    document.getElementById("fin-cats").style.display = incv ? "none" : "";
    document.getElementById("fin-whose").style.display = state.view === "split" ? "none" : "";
    var P = periods(); P0label = P.length ? P[0].label : "";
    renderTiles(P); renderChart(P); renderOverview(); renderTable(P);
  }

  function renderTiles(P) {
    var spent = d3.sum(P, function (p) { return p.shown; });
    var all = d3.sum(P, function (p) { return p.total; });
    var income = d3.sum(P, function (p) { return p.income; });
    var full = P.filter(function (p) { return !p.partial; });
    var avg = d3.mean(full.length ? full : P, function (p) { return p.shown; }) || 0;
    var saved = income - all;
    var filtered = visibleGroups().length < GROUPS.length;
    var per = state.period === "q" ? "quarter" : "year";
    var span = P.length ? P[0].label + " – " + P[P.length - 1].label : "";
    var tiles = [
      { lbl: filtered ? "spent on selected categories" : "spent", val: fmtK(spent), note: span },
      { lbl: "average per " + per, val: fmtK(avg), note: state.period === "y" ? "full years only" : P.length + " quarters" },
      { lbl: "income", val: fmtK(income), note: state.scale === "mine" ? "my share" : "household" },
      { lbl: "saved", val: fmtK(saved), note: income > 0 ? d3.format(".0%")(saved / income) + " of income, all categories" : "" }
    ];
    if (state.view === "split") {
      var hI = d3.sum(P, function (p) { return p.hI; }), mI = d3.sum(P, function (p) { return p.mI; });
      var hE = d3.sum(P, function (p) { return p.hE; }), mE = d3.sum(P, function (p) { return p.mE; });
      var shI = hI > 0 ? mI / hI : 0, gap = mE - shI * hE, pct = d3.format(".0%");
      tiles = [
        { lbl: "my share of income", val: pct(shI), note: fmtK(mI) + " of " + fmtK(hI) },
        { lbl: "my share of spending", val: pct(hE > 0 ? mE / hE : 0), note: fmtK(mE) + " of " + fmtK(hE) },
        { lbl: gap >= 0 ? "I paid beyond my income share" : "I paid under my income share", val: fmtK(Math.abs(gap)), note: "vs. splitting by income" },
        { lbl: "period", val: P.length + (state.period === "q" ? " qtrs" : " yrs"), note: span }
      ];
    }
    var el = document.getElementById("fin-tiles"); el.innerHTML = "";
    tiles.forEach(function (t) {
      var d = document.createElement("div"); d.className = "fin-tile";
      ["lbl", "val", "note"].forEach(function (k) { var s = document.createElement("div"); s.className = k; s.textContent = t[k]; d.appendChild(s); });
      el.appendChild(d);
    });
  }

  function renderChart(P) {
    var el = document.getElementById("fin-chart"); el.innerHTML = ""; hideTip();
    var W = el.clientWidth, small = W < 600;
    var m = { top: 12, right: 12, bottom: 28, left: small ? 46 : 58 };
    var H = small ? 300 : 420, iw = W - m.left - m.right, ih = H - m.top - m.bottom;
    var vg = visibleGroups();
    var svg = d3.select(el).append("svg").attr("width", W).attr("height", H);
    var g = svg.append("g").attr("transform", "translate(" + m.left + "," + m.top + ")");
    var x = d3.scaleBand().domain(P.map(function (p) { return p.label; })).range([0, iw]).paddingInner(P.length > 30 ? 0.12 : 0.22).paddingOuter(0.05);
    var splitv = state.view === "split";
    var share = state.view === "share" || splitv, lines = state.view === "lines", incv = state.view === "income";
    if (incv) vg = GROUPS;
    var ymax = share ? 1 : lines ? d3.max(P, function (p) { return d3.max(vg, function (gr) { return p.g[gr.id]; }); })
                                 : d3.max(P, function (p) { return p.shown; });
    if (!share && state.income && !lines) ymax = Math.max(ymax, d3.max(P, function (p) { return p.income; }) || 0);
    if (!share && state.income && lines) ymax = Math.max(ymax, d3.max(P, function (p) { return p.income; }) || 0);
    if (incv) ymax = d3.max(P, function (p) { return Math.max(p.income, p.total); });
    var y = d3.scaleLinear().domain([0, (ymax || 1) * (share ? 1 : 1.05)]).nice().range([ih, 0]);
    var yFmt = share ? d3.format(".0%") : fmtK;

    g.append("g").attr("class", "fin-grid").call(d3.axisLeft(y).ticks(5).tickSize(-iw).tickFormat(""));
    g.append("g").attr("class", "fin-axis").call(d3.axisLeft(y).ticks(5).tickFormat(yFmt).tickSizeOuter(0));
    var every = Math.ceil(P.length / (small ? 5 : 10));
    var tickVals = state.period === "y" ? P.filter(function (p, i) { return i % every === 0; }).map(function (p) { return p.label; })
      : P.filter(function (p) { return p.label.indexOf("Q1") === 0; }).filter(function (p, i) { return i % Math.ceil(every / 4 || 1) === 0; }).map(function (p) { return p.label; });
    if (!tickVals.length) tickVals = [P[0].label];
    g.append("g").attr("class", "fin-axis").attr("transform", "translate(0," + ih + ")")
      .call(d3.axisBottom(x).tickValues(tickVals).tickFormat(function (l) { if (state.period === "q") return l.slice(3); var pp = P.find(function (p) { return p.label === l; }); return pp && pp.partial ? l + "*" : l; }).tickSizeOuter(0));

    var cx = function (p) { return x(p.label) + x.bandwidth() / 2; };
    if (splitv) {
      var SER = [["sI", "cumI", "#338ced", "my share of income"], ["sE", "cumE", "#e76624", "my share of spending"]];
      g.append("line").attr("x1", 0).attr("x2", iw).attr("y1", y(0.5)).attr("y2", y(0.5))
        .attr("stroke", "#9a9a9a").attr("stroke-dasharray", "3 4");
      g.append("text").attr("x", 4).attr("y", y(0.5) - 6).attr("fill", "#9a9a9a").style("font-size", "11px").text("even split");
      SER.forEach(function (s2) {
        g.selectAll(null).data(P.filter(function (p) { return p[s2[0]] != null; })).enter().append("circle")
          .attr("cx", cx).attr("cy", function (p) { return y(p[s2[0]]); }).attr("r", 4)
          .attr("fill", s2[2]).attr("fill-opacity", 0.35).style("pointer-events", "none");
        g.append("path").datum(P.filter(function (p) { return p[s2[1]] != null; })).attr("fill", "none").attr("stroke", s2[2]).attr("stroke-width", 2)
          .attr("d", d3.line().x(cx).y(function (p) { return y(p[s2[1]]); }).curve(d3.curveMonotoneX));
      });
      var lp = P[P.length - 1], la = y(lp.cumI || 0), lb = y(lp.cumE || 0);
      if (Math.abs(la - lb) < 16) { if (la <= lb) { la -= 8; lb += 8; } else { la += 8; lb -= 8; } }
      [[la, SER[0][3]], [lb, SER[1][3]]].forEach(function (L, i) {
        var above = i === 0 ? la <= lb : lb < la;
        g.append("text").attr("x", iw).attr("y", above ? L[0] - 8 : L[0] + 16).attr("text-anchor", "end").attr("fill", "#efefef").style("font-size", "12px").text(L[1]);
      });
      g.append("text").attr("x", iw).attr("y", ih - 8).attr("text-anchor", "end").attr("fill", "#9a9a9a").style("font-size", "11px")
        .text("lines: running total since " + P[0].label + " · dots: each " + (state.period === "q" ? "quarter" : "year"));
    } else if (incv) {
      var INC = "#338ced", SPD = "#e76624";
      g.append("path").datum(P).attr("fill", "rgba(255,255,255,.07)")
        .attr("d", d3.area().x(cx).y0(function (p) { return y(p.total); }).y1(function (p) { return y(p.income); }).curve(d3.curveMonotoneX));
      [["income", INC, "income after tax"], ["total", SPD, "spending"]].forEach(function (s2) {
        g.append("path").datum(P).attr("fill", "none").attr("stroke", s2[1]).attr("stroke-width", 2)
          .attr("d", d3.line().x(cx).y(function (p) { return y(p[s2[0]]); }).curve(d3.curveMonotoneX));
      });
      var lastP = P[P.length - 1], yi = y(lastP.income), ys = y(lastP.total);
      if (Math.abs(yi - ys) < 16) { if (yi <= ys) { yi -= 8; ys += 8; } else { yi += 8; ys -= 8; } }
      g.append("text").attr("x", iw).attr("y", yi - 8).attr("text-anchor", "end").attr("fill", "#efefef").style("font-size", "12px").text("income after tax");
      g.append("text").attr("x", iw).attr("y", ys + 16).attr("text-anchor", "end").attr("fill", "#efefef").style("font-size", "12px").text("spending");
    } else if (!lines) {
      P.forEach(function (p) {
        var base = 0, denom = share ? (p.shown || 1) : 1;
        vg.forEach(function (gr) {
          var v = p.g[gr.id] / denom; if (v <= 0) return;
          var y0 = y(base), y1 = y(base + v), h = y0 - y1;
          g.append("rect").attr("x", x(p.label)).attr("width", x.bandwidth())
            .attr("y", y1).attr("height", Math.max(0, h - (h > 3 ? 2 : 0)))
            .attr("fill", gr.color);
          base += v;
        });
      });
    } else {
      vg.forEach(function (gr) {
        g.append("path").datum(P).attr("fill", "none").attr("stroke", gr.color).attr("stroke-width", 2)
          .attr("d", d3.line().x(cx).y(function (p) { return y(p.g[gr.id]); }).curve(d3.curveMonotoneX));
      });
    }
    if (!share && !incv && !splitv && state.income) {
      g.append("path").datum(P).attr("fill", "none").attr("stroke", "#efefef").attr("stroke-width", 2).attr("stroke-dasharray", "5 4")
        .attr("d", d3.line().x(cx).y(function (p) { return y(p.income); }).curve(d3.curveMonotoneX));
      var last = P[P.length - 1];
      g.append("text").attr("x", Math.min(iw - 4, cx(last))).attr("y", y(last.income) - 8).attr("text-anchor", "end")
        .attr("fill", "#efefef").style("font-size", "12px").text("income");
    }

    // hover: one hit target per period, full height
    var hl = g.append("rect").attr("fill", "rgba(255,255,255,.06)").attr("y", 0).attr("height", ih).attr("width", x.step()).style("display", "none").style("pointer-events", "none");
    g.selectAll(".hit").data(P).enter().append("rect").attr("class", "hit")
      .attr("x", function (p) { return x(p.label) - (x.step() - x.bandwidth()) / 2; }).attr("width", x.step())
      .attr("y", 0).attr("height", ih).attr("fill", "transparent").attr("tabindex", 0)
      .on("pointerenter", function (e, p) { hl.style("display", null).attr("x", x(p.label) - (x.step() - x.bandwidth()) / 2); showTip(p, vg); })
      .on("pointermove", function (e) { placeTip(e.clientX, e.clientY); })
      .on("focus", function (e, p) { hl.style("display", null).attr("x", x(p.label) - (x.step() - x.bandwidth()) / 2); showTip(p, vg); var r = this.getBoundingClientRect(); placeTip(r.right, r.top + 40); })
      .on("pointerleave blur", function () { hl.style("display", "none"); hideTip(); });
  }

  function renderOverview() {
    var el = document.getElementById("fin-overview"); el.innerHTML = "";
    var W = el.clientWidth, small = W < 600, m = { top: 4, right: 12, bottom: 20, left: small ? 46 : 58 };
    var H = 64, iw = W - m.left - m.right, ih = H - m.top - m.bottom;
    var svg = d3.select(el).append("svg").attr("width", W).attr("height", H);
    var g = svg.append("g").attr("transform", "translate(" + m.left + "," + m.top + ")");
    var x = d3.scaleLinear().domain([0, Q.length - 1]).range([0, iw]);
    var tot = Q.map(function (q) { var s = 0; for (var c in q.cats) s += q.cats[c]; return s; });
    var y = d3.scaleLinear().domain([0, d3.max(tot)]).range([ih, 0]);
    g.append("path").datum(tot).attr("fill", "#3d3d3d")
      .attr("d", d3.area().x(function (d, i) { return x(i); }).y0(ih).y1(function (d) { return y(d); }).curve(d3.curveMonotoneX));
    var years = Q.map(function (q, i) { return { i: i, q: q }; }).filter(function (d) { return d.q.key % 100 <= 3 && d.q.year % (small ? 4 : 2) === 0; });
    g.append("g").attr("class", "fin-axis").attr("transform", "translate(0," + ih + ")")
      .call(d3.axisBottom(x).tickValues(years.map(function (d) { return d.i; })).tickFormat(function (i) { return Q[i].year; }).tickSizeOuter(0));
    var brush = d3.brushX().extent([[0, 0], [iw, ih]]).on("end", function (e) {
      if (!e.sourceEvent) return;
      if (!e.selection) { state.lo = 0; state.hi = Q.length - 1; }
      else {
        state.lo = Math.max(0, Math.round(x.invert(e.selection[0])));
        state.hi = Math.min(Q.length - 1, Math.round(x.invert(e.selection[1])));
        if (state.hi - state.lo < 3) state.hi = Math.min(Q.length - 1, state.lo + 3);
      }
      document.querySelectorAll("#fin-range button").forEach(function (b) { b.classList.remove("on"); });
      render();
    });
    var bg = g.append("g").call(brush);
    bg.selectAll(".selection").attr("fill", "#7fd3c6").attr("fill-opacity", 0.18).attr("stroke", "#7fd3c6");
    if (state.lo > 0 || state.hi < Q.length - 1) bg.call(brush.move, [x(state.lo), x(state.hi)]);
  }

  function renderTable(P) {
    var el = document.getElementById("fin-table"); el.innerHTML = "";
    var t = document.createElement("table"); t.className = "fin-table";
    var per = state.period === "q" ? "quarter" : "year";
    var head = t.insertRow();
    ["category", "total", "share", "avg / " + per, "latest"].forEach(function (h, i) {
      var th = document.createElement("th"); th.textContent = h; if (i >= 3) th.className = "hide-sm"; head.appendChild(th);
    });
    var all = d3.sum(P, function (p) { return p.total; }) || 1, last = P[P.length - 1];
    function row(name, vals, cls, color) {
      var r = t.insertRow(); if (cls) r.className = cls;
      var c0 = r.insertCell();
      if (color) { var s = document.createElement("span"); s.className = "swatch"; s.style.background = color; c0.appendChild(s); }
      c0.appendChild(document.createTextNode(name));
      vals.forEach(function (v, i) { var c = r.insertCell(); c.textContent = v; if (i >= 2) c.className = "hide-sm"; });
    }
    GROUPS.forEach(function (gr) {
      if (state.hidden[gr.id]) return;
      var tot = d3.sum(P, function (p) { return p.g[gr.id]; });
      row(gr.name, [fmt(tot), d3.format(".1%")(tot / all), fmt(tot / P.length), fmt(last.g[gr.id])], "grp", gr.color);
      if (gr.cats.length > 1) gr.cats.forEach(function (c) {
        var ct = d3.sum(P, function (p) { return p.cats[c] || 0; });
        row(c, [fmt(ct), d3.format(".1%")(ct / all), fmt(ct / P.length), fmt(last.cats[c] || 0)], "subrow");
      });
    });
    el.appendChild(t);
  }

  function showTip(p, vg) {
    tip.innerHTML = "";
    function div(cls, text) { var d = document.createElement("div"); d.className = cls; d.textContent = text; tip.appendChild(d); return d; }
    div("t-head", p.label + (p.partial ? " (partial year)" : ""));
    if (state.view === "split") {
      var pc = function (v) { return v == null ? "–" : d3.format(".0%")(v); };
      div("t-total", "my share this " + (state.period === "q" ? "quarter" : "year"));
      [["#338ced", pc(p.sI), "of income (" + fmt(p.mI) + ")"], ["#e76624", pc(p.sE), "of spending (" + fmt(p.mE) + ")"]].forEach(addRow);
      div("t-sub", "running total since " + P0label + ": " + pc(p.cumI) + " of income, " + pc(p.cumE) + " of spending");
      tip.classList.add("show");
      return;
    }
    if (state.view === "income") {
      div("t-total", fmt(p.income - p.total) + " saved");
      [["#338ced", fmt(p.income), "income after tax"], ["#e76624", fmt(p.total), "spending"],
       [null, p.income > 0 ? d3.format(".0%")((p.income - p.total) / p.income) : "–", "savings rate"]].forEach(function (rw) {
        var r = document.createElement("div"); r.className = "t-row";
        var k = document.createElement("i"); k.className = "t-key"; k.style.background = rw[0] || "transparent";
        var b = document.createElement("b"); b.textContent = rw[1];
        var sp = document.createElement("span"); sp.textContent = rw[2];
        r.appendChild(k); r.appendChild(b); r.appendChild(sp); tip.appendChild(r);
      });
      tip.classList.add("show");
      return;
    }
    div("t-total", fmt(p.shown) + (vg.length < GROUPS.length ? " selected" : " spent"));
    if (p.income) div("t-inc", "income " + fmt(p.income) + " · saved " + fmt(p.income - p.total));
    vg.slice().reverse().forEach(function (gr) {
      var v = p.g[gr.id]; if (!v) return;
      var r = document.createElement("div"); r.className = "t-row";
      var k = document.createElement("i"); k.className = "t-key"; k.style.background = gr.color;
      var b = document.createElement("b"); b.textContent = state.view === "share" ? d3.format(".0%")(v / (p.shown || 1)) : fmt(v);
      var s = document.createElement("span"); s.textContent = gr.name;
      r.appendChild(k); r.appendChild(b); r.appendChild(s); tip.appendChild(r);
      if (gr.cats.length > 1) {
        var parts = gr.cats.filter(function (c) { return p.cats[c] > 0; }).map(function (c) { return c + " " + fmt(p.cats[c]); });
        if (parts.length) div("t-sub", parts.join(" · "));
      }
    });
    tip.classList.add("show");
  }
  function addRow(rw) {
    var r = document.createElement("div"); r.className = "t-row";
    var k = document.createElement("i"); k.className = "t-key"; k.style.background = rw[0] || "transparent";
    var b = document.createElement("b"); b.textContent = rw[1];
    var sp = document.createElement("span"); sp.textContent = rw[2];
    r.appendChild(k); r.appendChild(b); r.appendChild(sp); tip.appendChild(r);
  }
  function placeTip(cx, cy) {
    var r = tip.getBoundingClientRect(), l = cx + 18, t = cy - r.height / 2;
    if (l + r.width > window.innerWidth - 8) l = cx - r.width - 18;
    t = Math.max(8, Math.min(window.innerHeight - r.height - 8, t));
    tip.style.left = Math.max(8, l) + "px"; tip.style.top = t + "px";
  }
  function hideTip() { tip.classList.remove("show"); }
})();
</script>
