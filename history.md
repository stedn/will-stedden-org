---
layout: footerless
---

<style>
  .history-page { max-width: 1120px; margin: 0 auto; padding: 5.5em 16px 4em; overflow-x: hidden; }
  .history-intro { max-width: 680px; margin: 0 auto; font-weight: 300; font-size: 1rem; line-height: 1.65; color: #b5b5b5; }
  .history-intro a { color: #7fd3c6; }
  .history-title { margin: 2.2em 0 .3em; font-weight: 300; font-size: 1.7rem; color: #e8e8e8; letter-spacing: .02em; }
  .history-title .info { display: inline-block; width: 1.15em; height: 1.15em; line-height: 1.1em; margin-left: .35em; border: 1px solid #777; border-radius: 50%; font-size: .55em; vertical-align: middle; color: #aaa; text-decoration: none; }
  .history-title .info:hover { color: #fff; border-color: #fff; }
  .history-hint { font-weight: 300; font-size: .85rem; color: #777; margin-bottom: 1.2em; }
  #chart { position: relative; text-align: left; min-height: 60vh; }
  #chart svg { display: block; overflow: visible; }
  .band { cursor: default; transition: opacity .15s; }
  .band.linked { cursor: pointer; }
  .chart-dim .band { opacity: .28; }
  .chart-dim .band.active { opacity: 1; }
  .band-label { pointer-events: none; font-weight: 700; transition: opacity .15s; }
  .chart-dim .band-label { opacity: .25; }
  .chart-dim .band-label.active { opacity: 1; }
  .grid line { stroke: rgba(255,255,255,.07); shape-rendering: crispEdges; }
  .grid text { fill: #8a8a8a; font-weight: 300; font-size: 13px; }
  .grid text.now { fill: #7fd3c6; font-weight: 700; }
  .proj-tip { position: fixed; z-index: 30; max-width: 280px; padding: 10px 12px; background: rgba(20,20,20,.96); border: 1px solid #3a3a3a; border-radius: 8px; box-shadow: 0 8px 24px rgba(0,0,0,.5); text-align: left; pointer-events: none; opacity: 0; transition: opacity .12s; }
  .proj-tip.show { opacity: 1; }
  .proj-tip .tip-name { color: #f2f2f2; font-size: 1rem; display: flex; align-items: center; gap: 8px; }
  .proj-tip .tip-swatch { width: 11px; height: 11px; border-radius: 3px; flex: none; }
  .proj-tip .tip-desc { color: #d2d2d2; font-weight: 300; font-size: .88rem; margin-top: 3px; line-height: 1.4; }
  .proj-tip .tip-meta { color: #9a9a9a; font-weight: 300; font-size: .78rem; margin-top: 6px; }
  .chart-error { color: #c88; font-weight: 300; padding: 3em 0; text-align: center; }
  @media (max-width: 600px) {
    .history-page { padding: 6.5em 10px 3em; }
    .history-intro { font-size: .92rem; }
    .history-title { font-size: 1.4rem; }
    .grid text { font-size: 11px; }
  }
</style>

<div class="history-page">
  <p class="history-intro">Below is a visualization of the major projects I've worked on through my career. The graph is an attempt to display the myriad parallel activities going on concurrently across my professional and personal interests. The width at any point along the timeline represents the self-reported attention I gave to each project at that point in my career. Click on a segment to see the project if it's public. For a more standard view on my professional history you can view my <a href="/resume_stedden.pdf">conventional resume</a>.</p>

  <h4 class="history-title">Project Timeline<a class="info mytooltip" href="https://opus.stedden.org/2020/05/timeline-streamgraph-google-sheet/" tlite="s" title="<p style=&quot;margin-bottom:0;font-size:1.2em;text-align:center&quot;>Displays concurrent projects I've worked on. <br/> Width indicates how much time I spent on each project. <br/> Time runs vertical with most recent work at the top.</p>">i</a></h4>
  <div class="history-hint">most recent at the top &middot; scroll down to go back in time</div>

  <div id="loading-bar-spinner" class="spinner"><div class="spinner-icon"></div></div>
  <div id="chart"></div>
</div>
<div class="proj-tip" id="proj-tip"></div>

<script src="https://d3js.org/d3.v3.min.js"></script>
<script>
(function () {
  var SHEET = "https://docs.google.com/spreadsheets/d/1WmkDCeImSR7k5JnNn7HE4ZiDH3j4X-iIarkBrbbPvQ8/gviz/tq?tqx=out:json&sheet=";
  var monthNames = ["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"];
  var shortFmt = d3.time.format("%m/%d/%y");
  var tip = document.getElementById("proj-tip");
  var canHover = window.matchMedia("(hover: hover)").matches;
  var layers = null, lastWidth = 0, tipFor = null;

  function gviz(name) {
    return fetch(SHEET + name).then(function (r) { return r.text(); }).then(function (t) {
      return JSON.parse(t.substring(t.indexOf("{"), t.lastIndexOf("}") + 1)).table.rows;
    });
  }
  function cell(row, i) { return row.c && row.c[i] ? row.c[i] : null; }
  function parseDate(c) {
    if (!c) return null;
    var m = typeof c.v === "string" && c.v.match(/Date\((\d+),(\d+),(\d+)/);
    var d = m ? new Date(+m[1], +m[2], 1) : (c.f ? shortFmt.parse(c.f) : null);
    return d ? new Date(d.getFullYear(), d.getMonth(), 1) : null;
  }
  function textColor(hex) {
    hex = (hex || "#111").replace("#", "");
    if (hex.length === 3) hex = hex.split("").map(function (h) { return h + h; }).join("");
    var rgb = [0, 2, 4].map(function (i) {
      var c = parseInt(hex.substr(i, 2), 16) / 255;
      return c <= 0.03928 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4);
    });
    var L = 0.2126 * rgb[0] + 0.7152 * rgb[1] + 0.0722 * rgb[2];
    return L > 0.25 ? "#1b1b1b" : "#f4f4f4";
  }
  function goodLink(l) { return l && l !== "#" && l.trim() !== ""; }

  Promise.all([gviz("links"), gviz("history")]).then(function (res) {
    var meta = {};
    res[0].forEach(function (r) {
      var p = cell(r, 0); if (!p || p.v == null) return;
      meta[p.v] = {
        color: cell(r, 1) ? cell(r, 1).v : "#888",
        link: cell(r, 2) ? cell(r, 2).v : "#",
        order: cell(r, 3) ? +cell(r, 3).v : 9,
        description: cell(r, 4) ? cell(r, 4).v || "" : ""
      };
    });

    var byProject = {}, minD = null, maxD = null;
    res[1].forEach(function (r) {
      var p = cell(r, 0), v = cell(r, 1), d = parseDate(cell(r, 2));
      if (!p || p.v == null || !d || !v || v.v == null) return;
      var key = +d;
      byProject[p.v] = byProject[p.v] || {};
      byProject[p.v][key] = (byProject[p.v][key] || 0) + (+v.v);
      if (!minD || d < minD) minD = d;
      if (!maxD || d > maxD) maxD = d;
    });
    var months = d3.time.months(minD, d3.time.month.offset(maxD, 1));

    var names = Object.keys(byProject);
    var firstSeen = {};
    names.forEach(function (n) { firstSeen[n] = d3.min(Object.keys(byProject[n]).map(Number)); });
    names.sort(function (a, b) {
      var oa = meta[a] ? meta[a].order : 9, ob = meta[b] ? meta[b].order : 9;
      return oa - ob || firstSeen[a] - firstSeen[b];
    });

    var raw = names.map(function (n) {
      var m = meta[n] || { color: "#888", link: "#", order: 9, description: "" };
      var vals = months.map(function (d) { return { date: d, value: byProject[n][+d] || 0 }; });
      var active = vals.filter(function (v) { return v.value > 0; });
      return {
        project: n, color: m.color, link: m.link, description: m.description,
        from: active.length ? active[0].date : null,
        to: active.length ? active[active.length - 1].date : null,
        values: vals
      };
    });

    layers = d3.layout.stack().offset("silhouette")
      .values(function (d) { return d.values; })
      .x(function (d) { return d.date; })
      .y(function (d) { return d.value; })(raw);

    document.getElementById("loading-bar-spinner").style.display = "none";
    draw();
    window.addEventListener("resize", function () {
      clearTimeout(window.__histT);
      window.__histT = setTimeout(function () {
        if (document.getElementById("chart").clientWidth !== lastWidth) draw();
      }, 150);
    });
  }).catch(function (e) {
    document.getElementById("loading-bar-spinner").style.display = "none";
    document.getElementById("chart").innerHTML = '<div class="chart-error">The timeline data could not be loaded right now.</div>';
    console.error(e);
  });

  function draw() {
    var el = document.getElementById("chart");
    el.innerHTML = "";
    hideTip();
    var W = el.clientWidth; lastWidth = W;
    var small = W < 600;
    var margin = { top: 28, right: small ? 4 : 12, bottom: 24, left: small ? 40 : 56 };
    var innerW = W - margin.left - margin.right;
    var monthPx = small ? 16 : 24;
    var dates = layers[0].values.map(function (v) { return v.date; });
    var innerH = (dates.length - 1) * monthPx;

    var y = d3.time.scale().domain(d3.extent(dates)).range([innerH, 0]);
    var x = d3.scale.linear()
      .domain([0, d3.max(layers, function (l) { return d3.max(l.values, function (v) { return v.y0 + v.y; }); })])
      .range([0, innerW]);

    var svg = d3.select(el).append("svg")
      .attr("width", W).attr("height", innerH + margin.top + margin.bottom);
    var g = svg.append("g").attr("transform", "translate(" + margin.left + "," + margin.top + ")");

    // year grid
    var grid = g.append("g").attr("class", "grid");
    var years = d3.time.years(dates[0], dates[dates.length - 1]);
    grid.selectAll("line").data(years).enter().append("line")
      .attr("x1", -margin.left + 4).attr("x2", innerW)
      .attr("y1", y).attr("y2", y);
    grid.selectAll("text.yr").data(years).enter().append("text").attr("class", "yr")
      .attr("x", -8).attr("y", function (d) { return y(d) - 6; })
      .attr("text-anchor", "end")
      .text(function (d) { return d.getFullYear(); });
    var last = dates[dates.length - 1];
    grid.append("text").attr("class", "now")
      .attr("x", -8).attr("y", -10).attr("text-anchor", "end")
      .text(monthNames[last.getMonth()] + " " + last.getFullYear());

    var area = d3.svg.area().interpolate("basis")
      .y(function (d) { return y(d.date); })
      .x0(function (d) { return x(d.y0); })
      .x1(function (d) { return x(d.y0 + d.y); });

    var bands = g.append("g").selectAll("path").data(layers).enter().append("path")
      .attr("class", function (d) { return "band" + (goodLink(d.link) ? " linked" : ""); })
      .attr("d", function (d) { return area(d.values); })
      .style("fill", function (d) { return d.color; })
      .style("stroke", "#222").style("stroke-width", 0.6);

    // labels: one per continuous stretch of activity, placed where the text
    // fits inside the band as actually drawn (the basis curve, not the raw points)
    var lab = g.append("g");
    var maxFs = small ? 20 : 30, minFs = small ? 8 : 9;
    var n = dates.length;
    function basisAt(arr, t) {
      var i = Math.floor(t), c = function (k) { return arr[Math.max(0, Math.min(n - 1, k))]; };
      if (t === i) return (i === 0 || i === n - 1) ? arr[i] : (c(i - 1) + 4 * c(i) + c(i + 1)) / 6;
      return (c(i - 1) + 23 * c(i) + 23 * c(i + 1) + c(i + 2)) / 48;
    }
    var stepPx = monthPx / 2, nS = 2 * (n - 1) + 1;
    layers.forEach(function (layer, li) {
      var lo = layer.values.map(function (v) { return x(v.y0); });
      var hi = layer.values.map(function (v) { return x(v.y0 + v.y); });
      var L = [], R = [];
      for (var k = 0; k < nS; k++) { L.push(basisAt(lo, k / 2)); R.push(basisAt(hi, k / 2)); }

      var runs = [], cur = null;
      layer.values.forEach(function (v, i) {
        if (v.value > 0) { if (!cur) { cur = [i, i]; runs.push(cur); } else cur[1] = i; } else cur = null;
      });
      if (!runs.length) return;
      var t = lab.append("text").style("font-size", "10px").text(layer.project);
      var per = t.node().getComputedTextLength() / 10;
      t.remove();

      runs.forEach(function (run) {
        var best = null;
        for (var c = 2 * run[0]; c <= 2 * run[1]; c++) {
          for (var fs = maxFs; fs >= minFs; fs--) {
            var h = Math.ceil(fs * 0.5 / stepPx);
            var mL = -Infinity, mR = Infinity;
            for (var k = Math.max(0, c - h); k <= Math.min(nS - 1, c + h); k++) { if (L[k] > mL) mL = L[k]; if (R[k] < mR) mR = R[k]; }
            var room = mR - mL - per * fs;
            if (room >= Math.max(6, fs * 0.5)) {
              if (!best || fs > best.fs || (fs === best.fs && room > best.room))
                best = { fs: fs, room: room, x: (mL + mR) / 2, y: innerH - c * stepPx };
              break;
            }
          }
        }
        if (!best) return;
        lab.append("text").attr("class", "band-label").attr("data-li", li)
          .attr("text-anchor", "middle").attr("dominant-baseline", "central")
          .style("font-size", best.fs + "px").style("fill", textColor(layer.color))
          .attr("x", best.x).attr("y", best.y).text(layer.project);
      });
    });

    // bottom fade into the background
    var defs = svg.append("defs").append("linearGradient").attr("id", "hist-fade")
      .attr("x1", 0).attr("y1", 0).attr("x2", 0).attr("y2", 1);
    defs.append("stop").attr("offset", "0%").attr("stop-color", "#222").attr("stop-opacity", 0);
    defs.append("stop").attr("offset", "100%").attr("stop-color", "#222").attr("stop-opacity", 1);
    g.append("rect").attr("x", -margin.left).attr("width", W).attr("y", innerH - 160).attr("height", 162)
      .style("fill", "url(#hist-fade)").style("pointer-events", "none");

    function activate(li) {
      el.classList.add("chart-dim");
      bands.classed("active", function (d, i) { return i === li; });
      lab.selectAll("text").classed("active", function () { return +this.getAttribute("data-li") === li; });
    }
    function deactivate() {
      el.classList.remove("chart-dim");
      bands.classed("active", false);
      lab.selectAll("text").classed("active", false);
    }

    bands
      .on("mouseenter", function (d, i) { if (canHover) { activate(i); showTip(d); } })
      .on("mousemove", function () { if (canHover) placeTip(d3.event.clientX, d3.event.clientY); })
      .on("mouseleave", function () { if (canHover) { deactivate(); hideTip(); } })
      .on("click", function (d, i) {
        if (!canHover && tipFor !== d) {
          activate(i); showTip(d); placeTip(d3.event.clientX, d3.event.clientY);
          return;
        }
        if (goodLink(d.link)) window.location.href = d.link;
      });
    if (!canHover) {
      document.addEventListener("click", function (e) {
        if (!e.target.classList || !e.target.classList.contains("band")) { deactivate(); hideTip(); }
      });
    }

    svg.style("opacity", 0).transition().duration(600).style("opacity", 1);
  }

  function span(d) {
    if (!d.from) return "";
    var a = d.from.getFullYear(), b = d.to.getFullYear();
    return a === b ? String(a) : a + " – " + b;
  }
  function showTip(d) {
    tipFor = d;
    tip.innerHTML =
      '<div class="tip-name"><span class="tip-swatch" style="background:' + d.color + '"></span>' + d.project + '</div>' +
      (d.description ? '<div class="tip-desc">' + d.description + '</div>' : '') +
      '<div class="tip-meta">' + span(d) + (goodLink(d.link) ? (canHover ? ' · click to open' : ' · tap again to open') : '') + '</div>';
    tip.classList.add("show");
  }
  function placeTip(cx, cy) {
    var r = tip.getBoundingClientRect();
    var left = cx + 16, top = cy + 16;
    if (left + r.width > window.innerWidth - 8) left = cx - r.width - 16;
    if (left < 8) left = 8;
    if (top + r.height > window.innerHeight - 8) top = cy - r.height - 16;
    tip.style.left = left + "px"; tip.style.top = top + "px";
  }
  function hideTip() { tipFor = null; tip.classList.remove("show"); }
})();
</script>
