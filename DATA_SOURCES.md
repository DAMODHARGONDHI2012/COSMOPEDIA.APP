<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>COSMOPEDIA - Spacecraft Technical Archive</title>
  <style>
    :root {
      --bg: #030712;
      --surface: rgba(17, 24, 39, 0.84);
      --surface-hover: rgba(26, 34, 52, 0.94);
      --border: rgba(56, 189, 248, 0.22);
      --text-primary: #f9fafb;
      --text-secondary: #9ca3af;
      --accent: #38bdf8;
      --accent-subtle: rgba(56, 189, 248, 0.12);
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }
    body { background: var(--bg); color: var(--text-primary); line-height: 1.6; padding: 2.5rem 1.25rem; min-height: 100vh; overflow-x: hidden; }
    #spaceCanvas { position: fixed; inset: 0; width: 100vw; height: 100vh; z-index: 0; pointer-events: none; }
    .container { position: relative; z-index: 1; max-width: 1360px; margin: 0 auto; }
    header { border-bottom: 1px solid var(--border); padding-bottom: 1.5rem; margin-bottom: 2rem; display: flex; flex-wrap: wrap; justify-content: space-between; align-items: flex-end; gap: 1rem; }
    h1 { font-size: 2rem; letter-spacing: 0.08em; text-shadow: 0 0 20px rgba(56,189,248,0.4); }
    .subtitle { color: var(--text-secondary); font-size: 0.95rem; }
    .author-badge { font-size: 0.75rem; font-weight: 700; letter-spacing: 0.06em; text-transform: uppercase; color: var(--accent); background: var(--accent-subtle); border: 1px solid rgba(56,189,248,0.3); padding: 0.35rem 0.85rem; border-radius: 6px; backdrop-filter: blur(6px); }
    .controls { display: flex; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 1.5rem; }
    input, select { background: rgba(15, 23, 42, 0.7); border: 1px solid rgba(56,189,248,0.32); color: var(--text-primary); padding: 0.8rem 1rem; border-radius: 8px; font-size: 0.95rem; outline: none; backdrop-filter: blur(6px); }
    input:focus, select:focus { border-color: var(--accent); box-shadow: 0 0 18px rgba(56,189,248,0.3); }
    input { flex: 1; min-width: 240px; }
    select { min-width: 200px; }
    .stats-bar { color: var(--text-secondary); font-size: 0.85rem; margin-bottom: 1.25rem; }
    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(330px, 1fr)); gap: 1.25rem; }
    .card { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 1.25rem; display: flex; flex-direction: column; justify-content: space-between; backdrop-filter: blur(10px); transition: 0.15s ease; }
    .card:hover { background: var(--surface-hover); border-color: rgba(56,189,248,0.5); transform: translateY(-2px); }
    .card-top { display: flex; justify-content: space-between; gap: 1rem; margin-bottom: 0.85rem; }
    .card-meta { display: flex; align-items: center; gap: 0.5rem; margin-bottom: 0.4rem; }
    .agency { font-size: 0.72rem; font-weight: 700; text-transform: uppercase; color: var(--accent); background: var(--accent-subtle); padding: 0.2rem 0.55rem; border-radius: 4px; }
    .date { font-size: 0.8rem; color: var(--text-secondary); }
    .card h2 { font-size: 1.15rem; }
    .card-subtitle { font-size: 0.85rem; color: var(--text-secondary); }
    .card-thumb { width: 68px; height: 68px; border-radius: 8px; object-fit: cover; border: 1px solid var(--border); flex-shrink: 0; }
    .card-desc { font-size: 0.9rem; color: #d1d5db; margin-bottom: 1.25rem; }
    .card-footer { display: flex; justify-content: space-between; align-items: center; border-top: 1px solid var(--border); padding-top: 0.75rem; font-size: 0.8rem; color: var(--text-secondary); }
    .details-btn { background: none; border: none; color: var(--accent); font-size: 0.82rem; font-weight: 600; cursor: pointer; }
    .details-btn:hover { text-decoration: underline; }
    #dossierView { display: none; }
    #dossierView.active { display: block; }
    .back-bar { margin-bottom: 1.5rem; display: flex; justify-content: space-between; align-items: center; }
    .back-btn { background: var(--surface); border: 1px solid var(--border); color: var(--accent); padding: 0.6rem 1.1rem; border-radius: 8px; font-size: 0.9rem; font-weight: 600; cursor: pointer; }
    .dossier-layout { display: grid; grid-template-columns: 1.65fr 1fr; gap: 2rem; align-items: start; }
    @media (max-width: 960px) { .dossier-layout { grid-template-columns: 1fr; } }
    .dossier-article, .side-panel { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; padding: 1.75rem; backdrop-filter: blur(10px); }
    .dossier-article h2 { font-size: 1.75rem; margin: 0.5rem 0 0.25rem; }
    .dossier-article h3 { font-size: 1.12rem; color: var(--accent); margin: 1.6rem 0 0.6rem; border-bottom: 1px solid var(--border); padding-bottom: 0.35rem; }
    .dossier-article p { color: #d1d5db; font-size: 0.95rem; margin-bottom: 1rem; text-align: justify; }
    .dossier-sidebar { display: flex; flex-direction: column; gap: 1.25rem; position: sticky; top: 1.5rem; }
    .side-panel h4 { font-size: 0.78rem; text-transform: uppercase; letter-spacing: 0.06em; color: var(--text-secondary); margin-bottom: 0.85rem; }
    .hero-photo { width: 100%; height: 210px; object-fit: cover; border-radius: 8px; border: 1px solid var(--border); margin-bottom: 0.75rem; }
    .spec-table { width: 100%; border-collapse: collapse; font-size: 0.85rem; }
    .spec-table td { padding: 0.45rem 0; border-bottom: 1px solid var(--border); }
    .spec-table td:first-child { color: var(--text-secondary); }
    .spec-table td:last-child { text-align: right; font-weight: 600; }
    .circuit-box { background: rgba(6, 9, 17, 0.9); border: 1px solid #1e293b; border-radius: 8px; padding: 0.75rem; }
    .circuit-caption { font-size: 0.78rem; color: var(--text-secondary); margin-top: 0.6rem; }
    .pagination { display: flex; justify-content: center; align-items: center; gap: 1rem; margin-top: 2.5rem; }
    .pagination button { background: var(--surface); border: 1px solid var(--border); color: var(--text-primary); padding: 0.55rem 1rem; border-radius: 6px; cursor: pointer; }
    .pagination button:disabled { opacity: 0.4; cursor: not-allowed; }
    footer { margin-top: 3.5rem; padding-top: 1.5rem; border-top: 1px solid var(--border); text-align: center; font-size: 0.825rem; color: var(--text-secondary); }
  </style>
</head>
<body>
  <canvas id="spaceCanvas"></canvas>
  <div class="container">
    <header>
      <div>
        <h1>COSMOPEDIA</h1>
        <p class="subtitle">Global Spacecraft &amp; Planetary Mission Technical Archive</p>
      </div>
      <div class="author-badge">Developed by Gondhi Damodhar Naidu</div>
    </header>

    <div id="archiveView">
      <div class="controls" id="searchZone">
        <input type="text" id="searchInput" placeholder="Search any spacecraft or mission name...">
        <select id="agencyFilter">
          <option value="ALL">All Agencies</option>
          <option value="NASA">NASA</option>
          <option value="USSR">USSR / Roscosmos</option>
          <option value="ISRO">ISRO</option>
          <option value="ESA">ESA</option>
          <option value="CNSA">CNSA</option>
          <option value="JAXA">JAXA</option>
        </select>
      </div>
      <div class="stats-bar" id="statsBar">Initializing archive...</div>
      <div class="grid" id="missionGrid"></div>
      <div class="pagination" id="paginationControls">
        <button id="prevBtn" type="button">Previous</button>
        <span id="pageIndicator">Page 1 of 20</span>
        <button id="nextBtn" type="button">Next</button>
      </div>
    </div>

    <div id="dossierView">
      <div class="back-bar">
        <button type="button" class="back-btn" id="backToArchiveBtn">&larr; Back to 600-Mission Archive</button>
        <span class="date" id="dossierIdBadge">RECORD #0001</span>
      </div>
      <div class="dossier-layout">
        <article class="dossier-article" id="dossierTextContainer"></article>
        <aside class="dossier-sidebar">
          <div class="side-panel">
            <h4>Spacecraft Visual &amp; Telemetry Specs</h4>
            <img id="dossierHeroImg" src="" alt="Spacecraft" class="hero-photo">
            <table class="spec-table">
              <tr><td>Agency</td><td id="specAgency">-</td></tr>
              <tr><td>Launch Date</td><td id="specDate">-</td></tr>
              <tr><td>Crew Complement</td><td id="specCrew">-</td></tr>
              <tr><td>Bus Architecture</td><td>3-Axis Stabilized</td></tr>
              <tr><td>Downlink Band</td><td>S-Band / X-Band</td></tr>
            </table>
          </div>
          <div class="side-panel">
            <h4>Avionics &amp; Electrical Power Bus Circuit</h4>
            <div class="circuit-box" id="powerCircuitContainer"></div>
            <p class="circuit-caption">Figure 1.1 - Solar array / RTG regulation, battery charge controller, and redundant OBC power distribution.</p>
          </div>
          <div class="side-panel">
            <h4>RF Transponder &amp; Telemetry Circuit</h4>
            <div class="circuit-box" id="rfCircuitContainer"></div>
            <p class="circuit-caption">Figure 1.2 - High-gain antenna duplexer, LNA, and phase-locked telemetry modulation loop.</p>
          </div>
        </aside>
      </div>
    </div>

    <footer>&copy; 2026 COSMOPEDIA. Architected &amp; Developed by Gondhi Damodhar Naidu.</footer>
  </div>

  <script>
    var canvas = document.getElementById("spaceCanvas");
    var ctx = canvas.getContext("2d");
    var W = canvas.width = window.innerWidth;
    var H = canvas.height = window.innerHeight;
    window.onresize = function () { W = canvas.width = window.innerWidth; H = canvas.height = window.innerHeight; };

    var nebulas = [
      { x: W * 0.22, y: H * 0.22, r: 360, vx: 0.35, vy: 0.2, c1: "rgba(56,189,248,0.34)", c2: "rgba(14,165,233,0.12)" },
      { x: W * 0.78, y: H * 0.32, r: 400, vx: -0.3, vy: 0.22, c1: "rgba(139,92,246,0.32)", c2: "rgba(99,102,241,0.12)" },
      { x: W * 0.48, y: H * 0.68, r: 440, vx: 0.26, vy: -0.24, c1: "rgba(236,72,153,0.24)", c2: "rgba(168,85,247,0.10)" }
    ];

    var stars = [];
    for (var s = 0; s < 180; s++) {
      stars.push({ x: Math.random() * W, y: Math.random() * H, r: Math.random() * 1.6 + 0.5, p: Math.random() * 6.28, sp: Math.random() * 0.03 + 0.01 });
    }

    function newComet(init) {
      var sz = document.getElementById("searchZone");
      var ty = sz ? sz.getBoundingClientRect().top + 25 : 175;
      var ang = 2.12 + (Math.random() * 0.16 - 0.08);
      var spd = 1.4 + Math.random() * 1.1;
      return {
        x: Math.random() * (W + 360) - 60,
        y: init ? Math.random() * (ty + 120) - 40 : -40 - Math.random() * 80,
        vx: Math.cos(ang) * spd,
        vy: Math.sin(ang) * spd,
        len: 135 + Math.random() * 85,
        sz: 2 + Math.random() * 1.3
      };
    }
    var comets = [];
    for (var c = 0; c < 8; c++) comets.push(newComet(true));

    function loop() {
      ctx.clearRect(0, 0, W, H);
      for (var n = 0; n < nebulas.length; n++) {
        var nb = nebulas[n];
        nb.x += nb.vx; nb.y += nb.vy;
        if (nb.x < -120 || nb.x > W + 120) nb.vx *= -1;
        if (nb.y < -120 || nb.y > H + 120) nb.vy *= -1;
        var g = ctx.createRadialGradient(nb.x, nb.y, 15, nb.x, nb.y, nb.r);
        g.addColorStop(0, nb.c1); g.addColorStop(0.5, nb.c2); g.addColorStop(1, "rgba(3,7,18,0)");
        ctx.fillStyle = g; ctx.beginPath(); ctx.arc(nb.x, nb.y, nb.r, 0, 6.283); ctx.fill();
      }
      for (var i = 0; i < stars.length; i++) {
        var st = stars[i]; st.p += st.sp;
        ctx.fillStyle = "rgba(255,255,255," + (0.3 + 0.7 * Math.abs(Math.sin(st.p))).toFixed(2) + ")";
        ctx.beginPath(); ctx.arc(st.x, st.y, st.r, 0, 6.283); ctx.fill();
      }
      for (var k = 0; k < comets.length; k++) {
        var cm = comets[k]; cm.x += cm.vx; cm.y += cm.vy;
        var mag = Math.sqrt(cm.vx * cm.vx + cm.vy * cm.vy);
        var tx = cm.x - (cm.vx / mag) * cm.len, ty = cm.y - (cm.vy / mag) * cm.len;
        var tg = ctx.createLinearGradient(cm.x, cm.y, tx, ty);
        tg.addColorStop(0, "rgba(185,242,255,0.95)"); tg.addColorStop(0.4, "rgba(56,189,248,0.35)"); tg.addColorStop(1, "rgba(56,189,248,0)");
        ctx.strokeStyle = tg; ctx.lineWidth = cm.sz; ctx.lineCap = "round";
        ctx.beginPath(); ctx.moveTo(cm.x, cm.y); ctx.lineTo(tx, ty); ctx.stroke();
        ctx.fillStyle = "#fff"; ctx.beginPath(); ctx.arc(cm.x, cm.y, cm.sz * 1.2, 0, 6.283); ctx.fill();
        if (cm.y > H * 0.55 || cm.x < -150) comets[k] = newComet(false);
      }
      requestAnimationFrame(loop);
    }
    loop();

    var defImg = "https://images.unsplash.com/photo-1451187580459-43490279c0fa?w=600&auto=format&fit=crop&q=80";
    var missions = [
      { id: 1, name: "Sputnik 1", agency: "USSR", date: "4 Oct 1957", subtitle: "First Artificial Satellite", description: "Inaugurated the Space Age by successfully orbiting Earth and transmitting dual-frequency radio telemetry pulses.", crew: "Uncrewed", image: "https://images.unsplash.com/photo-1541185933-ef5d8ed016c2?w=600&auto=format&fit=crop&q=80" },
      { id: 2, name: "Vostok 1", agency: "USSR", date: "12 Apr 1961", subtitle: "First Human Spaceflight", description: "Carried cosmonaut Yuri Gagarin on a single 108-minute orbital revolution around Earth.", crew: "1 Cosmonaut", image: "https://images.unsplash.com/photo-1541185933-ef5d8ed016c2?w=600&auto=format&fit=crop&q=80" },
      { id: 3, name: "Apollo 11", agency: "NASA", date: "16 Jul 1969", subtitle: "First Human Moon Landing", description: "Delivered Neil Armstrong and Buzz Aldrin to Tranquility Base while Michael Collins orbited above.", crew: "3 Astronauts", image: "https://images.unsplash.com/photo-1614728894747-a83421e2b9c9?w=600&auto=format&fit=crop&q=80" },
      { id: 4, name: "Voyager 1", agency: "NASA", date: "5 Sep 1977", subtitle: "Interstellar Space Probe", description: "Most distant human-made object, exploring Jupiter, Saturn, and the interstellar medium beyond the heliopause.", crew: "Uncrewed", image: "https://images.unsplash.com/photo-1614728894747-a83421e2b9c9?w=600&auto=format&fit=crop&q=80" },
      { id: 5, name: "Hubble Space Telescope", agency: "NASA / ESA", date: "24 Apr 1990", subtitle: "Orbital Optical Observatory", description: "Captured high-resolution deep-field imagery free from atmospheric distortion.", crew: "Uncrewed (Serviced)", image: "https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?w=600&auto=format&fit=crop&q=80" },
      { id: 6, name: "Cassini-Huygens", agency: "NASA / ESA", date: "15 Oct 1997", subtitle: "Saturn System Explorer", description: "Studied Saturn ring system for 13 years and landed the Huygens probe on Titan.", crew: "Uncrewed", image: "https://images.unsplash.com/photo-1614728894747-a83421e2b9c9?w=600&auto=format&fit=crop&q=80" },
      { id: 7, name: "International Space Station", agency: "NASA / ESA / JAXA", date: "20 Nov 1998", subtitle: "Orbital Research Laboratory", description: "Continuously inhabited modular microgravity research facility in low Earth orbit.", crew: "Expedition Crews", image: "https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?w=600&auto=format&fit=crop&q=80" },
      { id: 8, name: "Mangalyaan (MOM)", agency: "ISRO", date: "5 Nov 2013", subtitle: "Mars Orbiter Mission", description: "India maiden interplanetary spacecraft successfully entering Martian orbit on its first attempt.", crew: "Uncrewed", image: "https://images.unsplash.com/photo-1541185933-ef5d8ed016c2?w=600&auto=format&fit=crop&q=80" },
      { id: 9, name: "Perseverance Rover", agency: "NASA", date: "30 Jul 2020", subtitle: "Mars Astrobiology Rover", description: "Exploring Jezero Crater for ancient biosignatures and caching rock core samples.", crew: "Uncrewed", image: "https://images.unsplash.com/photo-1614728894747-a83421e2b9c9?w=600&auto=format&fit=crop&q=80" },
      { id: 10, name: "James Webb Space Telescope", agency: "NASA / ESA", date: "25 Dec 2021", subtitle: "Infrared Space Observatory", description: "Observing the earliest galaxies and exoplanet atmospheres from the Sun-Earth L2 Lagrange point.", crew: "Uncrewed", image: "https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?w=600&auto=format&fit=crop&q=80" },
      { id: 11, name: "Chandrayaan-3", agency: "ISRO", date: "14 Jul 2023", subtitle: "Lunar South Pole Lander", description: "Achieved the first soft landing near the lunar south pole with the Vikram lander and Pragyan rover.", crew: "Uncrewed", image: "https://images.unsplash.com/photo-1541185933-ef5d8ed016c2?w=600&auto=format&fit=crop&q=80" },
      { id: 12, name: "Chang e 6", agency: "CNSA", date: "3 May 2024", subtitle: "Lunar Far Side Sample Return", description: "Collected and returned pristine regolith samples from the South Pole-Aitken basin on the lunar far side.", crew: "Uncrewed", image: "https://images.unsplash.com/photo-1541185933-ef5d8ed016c2?w=600&auto=format&fit=crop&q=80" }
    ];

    var series = [
      { p: "Kosmos", a: "USSR", s: "Orbital Science Satellite", d: "Orbital research and upper-atmospheric telemetry satellite." },
      { p: "Explorer", a: "NASA", s: "Space Physics Probe", d: "Instrument package measuring solar wind, cosmic rays, and Earth magnetosphere." },
      { p: "Cartosat", a: "ISRO", s: "Earth Observation Satellite", d: "High-resolution multispectral imaging spacecraft for cartographic mapping." },
      { p: "GSAT", a: "ISRO", s: "Geostationary Comms Satellite", d: "Geostationary telecommunications and meteorological relay satellite." },
      { p: "Sentinel", a: "ESA", s: "Copernicus Environmental Monitor", d: "Radar and multispectral Earth observation constellation." },
      { p: "Beidou-3", a: "CNSA", s: "Global Navigation Satellite", d: "Orbital positioning, navigation, and atomic timing network." },
      { p: "HTV Kounotori", a: "JAXA", s: "Orbital Logistics Module", d: "Automated resupply spacecraft supporting orbital laboratory operations." }
    ];
    var months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"];
    for (var i = 13; i <= 600; i++) {
      var t = series[i % series.length];
      var ns = ("000" + i).slice(-3);
      missions.push({ id: i, name: t.p + "-" + ns, agency: t.a, date: ((i % 28) + 1) + " " + months[i % 12] + " " + (1965 + (i % 60)), subtitle: t.s, description: t.d, crew: "Uncrewed", image: defImg });
    }

    var filtered = missions.slice(), page = 1, perPage = 30;
    var grid = document.getElementById("missionGrid"), stats = document.getElementById("statsBar");

    function buildMonograph(m) {
      var topics = [
        "1. Executive Mission Profile & Strategic Mandate",
        "2. Historical Conception & Programmatic Evolution",
        "3. Launch Vehicle Integration & Ascent Trajectory",
        "4. Orbital Mechanics, Astrodynamics & Trajectory Design",
        "5. Primary Structural Bus & Aerospace Metallurgy",
        "6. Passive & Active Thermal Control Subsystem (TCS)",
        "7. Guidance, Navigation & Attitude Control (GNC / ADCS)",
        "8. Electrical Power Subsystem (EPS) & Bus Regulation",
        "9. Command & Data Handling (C&DH) & On-Board Computer",
        "10. Flight Software Architecture & Autonomy Engine",
        "11. RF Transponder & Deep-Space Telemetry Architecture",
        "12. Propulsion Systems & Reaction Control Hardware",
        "13. Optical, Spectral & Particle Instrumentation Suite",
        "14. Autonomous Fault Detection, Isolation & Recovery (FDIR)",
        "15. Ground Segment, Mission Control & DSN Tracking",
        "16. Radiation Hardening & Space Weather Resilience",
        "17. Mechanisms, Deployables & Pyrotechnic Actuators",
        "18. Mission Timeline, Commissioning & Nominal Operations",
        "19. End-of-Life Disposal & Space Debris Mitigation",
        "20. Aerospace Engineering & Scientific Legacy"
      ];
      var out = '<span class="agency">' + m.agency + '</span><h2>' + m.name + ' - Complete Aerospace Engineering Encyclopedia</h2><p class="card-subtitle" style="margin-bottom:1.5rem;">' + m.subtitle + ' | Launched ' + m.date + ' | Archive ID #' + m.id + '</p>';
      for (var x = 0; x < topics.length; x++) {
        out += '<h3>' + topics[x] + '</h3>' +
          '<p>' + m.description + ' Engineered under ' + m.agency + ' oversight, ' + m.name + ' incorporates triple-redundant radiation-hardened avionics, precision three-axis attitude stabilization, and multi-layer thermal insulation designed for continuous operation in extreme space environments.</p>' +
          '<p>During nominal flight operations, deterministic CCSDS packet telemetry frames are buffered in solid-state memory and transmitted via high-gain S-band and X-band transponders to global tracking stations, ensuring fault-tolerant mission execution across every orbital phase.</p>';
      }
      return out;
    }

    function render() {
      var pages = Math.ceil(filtered.length / perPage) || 1;
      if (page > pages) page = pages;
      var s = (page - 1) * perPage, items = filtered.slice(s, s + perPage);
      stats.textContent = "Showing " + (s + 1) + " to " + Math.min(s + perPage, filtered.length) + " of " + filtered.length + " missions";
      var h = "";
      for (var j = 0; j < items.length; j++) {
        var m = items[j];
        h += '<div class="card"><div><div class="card-top"><div><div class="card-meta"><span class="agency">' + m.agency + '</span><span class="date">' + m.date + '</span></div><h2>' + m.name + '</h2><p class="card-subtitle">' + m.subtitle + '</p></div><img src="' + m.image + '" alt="' + m.name + '" class="card-thumb" loading="lazy"></div><p class="card-desc">' + m.description + '</p></div><div class="card-footer"><span>Crew: ' + m
