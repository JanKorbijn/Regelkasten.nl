<!doctype html>
<html lang="nl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="robots" content="noindex, nofollow" />
  <meta name="generator" content="Regelkasten.nl publicatiepakket v1.0" />
  <meta name="description" content="Regelkasten.nl ontwerpt, bouwt, test en documenteert regelkasten voor klimaatinstallaties en gebouwgebonden techniek." />
  <title>Regelkasten.nl — Engineering, bouw, testen en documentatie</title>
  <style>
    :root {
      --ink: #12202c;
      --muted: #617080;
      --line: #dce4e9;
      --paper: #ffffff;
      --soft: #f4f7f8;
      --soft-blue: #eaf4f8;
      --navy: #0c2b3c;
      --blue: #087eaa;
      --blue-2: #0ca8c9;
      --accent: #ffb000;
      --green: #1b9768;
      --red: #c94e4e;
      --radius: 18px;
      --shadow: 0 18px 50px rgba(10, 43, 60, .12);
      --container: 1180px;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      color: var(--ink);
      background: var(--paper);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      line-height: 1.6;
    }
    body.modal-open { overflow: hidden; }
    a { color: inherit; text-decoration: none; }
    button, input, select, textarea { font: inherit; }
    img, svg { max-width: 100%; }
    :focus-visible { outline: 3px solid rgba(255,176,0,.5); outline-offset: 3px; }

    .container { width: min(calc(100% - 32px), var(--container)); margin-inline: auto; }
    .section { padding: 92px 0; }
    .section.tight { padding: 64px 0; }
    .section.soft { background: var(--soft); }
    .section.dark { background: var(--navy); color: #fff; }
    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 9px;
      text-transform: uppercase;
      letter-spacing: .14em;
      font-size: .76rem;
      font-weight: 800;
      color: var(--blue);
    }
    .eyebrow::before { content: ""; width: 22px; height: 3px; border-radius: 4px; background: var(--accent); }
    .dark .eyebrow { color: #86d9ee; }
    h1, h2, h3 { line-height: 1.12; margin: 0 0 18px; letter-spacing: -.025em; }
    h1 { font-size: clamp(2.5rem, 6vw, 5.4rem); }
    h2 { font-size: clamp(2rem, 4vw, 3.5rem); }
    h3 { font-size: 1.35rem; }
    p { margin: 0 0 18px; }
    .lead { font-size: clamp(1.05rem, 1.7vw, 1.3rem); color: var(--muted); max-width: 760px; }
    .dark .lead { color: #c8d9e1; }
    .center { text-align: center; }
    .center .lead { margin-inline: auto; }
    .grid { display: grid; gap: 24px; }
    .grid-2 { grid-template-columns: repeat(2, minmax(0,1fr)); }
    .grid-3 { grid-template-columns: repeat(3, minmax(0,1fr)); }
    .grid-4 { grid-template-columns: repeat(4, minmax(0,1fr)); }
    .stack { display: grid; gap: 18px; }
    .btn-row { display: flex; flex-wrap: wrap; gap: 12px; align-items: center; }
    .btn {
      border: 0;
      border-radius: 12px;
      padding: 13px 20px;
      font-weight: 800;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 9px;
      transition: transform .18s ease, box-shadow .18s ease, background .18s ease;
    }
    .btn:hover { transform: translateY(-2px); }
    .btn-primary { background: var(--accent); color: #2d2600; box-shadow: 0 10px 24px rgba(255,176,0,.25); }
    .btn-secondary { background: var(--blue); color: #fff; }
    .btn-ghost { background: transparent; color: inherit; border: 1px solid currentColor; }
    .btn-soft { background: var(--soft-blue); color: var(--navy); }
    .btn-small { padding: 9px 13px; font-size: .9rem; }
    .tag { display: inline-flex; align-items: center; gap: 7px; font-size: .82rem; font-weight: 800; border-radius: 99px; padding: 7px 11px; background: var(--soft-blue); color: var(--navy); }
    .tag.green { background: #e8f7f1; color: #156b4d; }
    .tag.orange { background: #fff5da; color: #7b5700; }

    /* Header */
    .topbar { background: #071c27; color: #d7e5eb; font-size: .86rem; }
    .topbar-inner { min-height: 38px; display: flex; justify-content: space-between; align-items: center; gap: 16px; }
    .topbar-links { display: flex; gap: 20px; flex-wrap: wrap; }
    .site-header {
      position: sticky;
      top: 0;
      z-index: 30;
      background: rgba(255,255,255,.94);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid rgba(12,43,60,.08);
    }
    .nav { min-height: 78px; display: flex; align-items: center; justify-content: space-between; gap: 20px; }
    .brand { display: flex; align-items: center; gap: 12px; font-weight: 900; font-size: 1.2rem; color: var(--navy); }
    .brand-mark { width: 42px; height: 42px; border-radius: 10px; background: var(--navy); display: grid; place-items: center; box-shadow: inset 0 0 0 2px rgba(255,255,255,.08); }
    .brand-mark svg { width: 31px; }
    .brand span { color: var(--blue); }
    .nav-links { display: flex; gap: 21px; align-items: center; font-size: .94rem; font-weight: 750; }
    .nav-links a:hover { color: var(--blue); }
    .menu-btn { display: none; border: 0; background: var(--soft); border-radius: 10px; width: 44px; height: 44px; cursor: pointer; }

    /* Hero */
    .hero { overflow: hidden; background: linear-gradient(120deg, #f4f8f9 0%, #fff 48%, #e8f5f8 100%); }
    .hero-grid { min-height: 680px; display: grid; grid-template-columns: 1.05fr .95fr; align-items: center; gap: 38px; padding: 66px 0; }
    .hero-copy h1 strong { color: var(--blue); }
    .hero-copy .lead { margin-bottom: 28px; }
    .hero-meta { display: flex; flex-wrap: wrap; gap: 14px 24px; margin-top: 28px; color: var(--muted); font-weight: 700; font-size: .95rem; }
    .hero-meta span { display: flex; align-items: center; gap: 8px; }
    .check { width: 19px; height: 19px; border-radius: 50%; background: #dff5ec; color: var(--green); display: inline-grid; place-items: center; font-size: .75rem; }
    .cabinet-wrap { position: relative; min-height: 540px; display: grid; place-items: center; }
    .cabinet-glow { position: absolute; inset: 12% 2% 5% 10%; border-radius: 50%; background: radial-gradient(circle, rgba(12,168,201,.32), rgba(12,168,201,0) 65%); filter: blur(10px); }
    .cabinet-card { position: relative; width: min(460px, 94%); filter: drop-shadow(0 30px 35px rgba(12,43,60,.22)); }
    .float-card { position: absolute; background: rgba(255,255,255,.95); border: 1px solid rgba(12,43,60,.09); border-radius: 14px; padding: 14px 16px; box-shadow: var(--shadow); font-weight: 800; font-size: .9rem; }
    .float-card small { display: block; color: var(--muted); font-weight: 650; margin-top: 2px; }
    .float-one { left: 0; top: 16%; }
    .float-two { right: 0; bottom: 11%; }
    .signal-dot { display: inline-block; width: 9px; height: 9px; border-radius: 50%; background: var(--green); box-shadow: 0 0 0 5px rgba(27,151,104,.12); margin-right: 8px; }

    /* trust */
    .trust-strip { border-block: 1px solid var(--line); background: #fff; }
    .trust-grid { display: grid; grid-template-columns: repeat(5,1fr); }
    .trust-item { padding: 24px 18px; border-right: 1px solid var(--line); display: flex; align-items: center; gap: 12px; font-weight: 800; font-size: .92rem; }
    .trust-item:last-child { border-right: 0; }
    .trust-icon { width: 38px; height: 38px; display: grid; place-items: center; border-radius: 10px; background: var(--soft-blue); color: var(--blue); flex: 0 0 auto; }

    /* cards */
    .card { background: #fff; border: 1px solid var(--line); border-radius: var(--radius); padding: 26px; box-shadow: 0 8px 24px rgba(12,43,60,.05); }
    .card.hover { transition: transform .2s ease, box-shadow .2s ease, border-color .2s ease; }
    .card.hover:hover { transform: translateY(-5px); box-shadow: var(--shadow); border-color: rgba(8,126,170,.3); }
    .icon-box { width: 50px; height: 50px; border-radius: 14px; display: grid; place-items: center; background: var(--soft-blue); color: var(--blue); margin-bottom: 22px; }
    .icon-box svg { width: 26px; }
    .link-arrow { font-weight: 850; color: var(--blue); display: inline-flex; align-items: center; gap: 8px; }

    /* Process */
    .process { counter-reset: process; }
    .process-step { position: relative; padding: 28px 24px 24px 76px; background: rgba(255,255,255,.07); border: 1px solid rgba(255,255,255,.14); border-radius: 16px; min-height: 165px; }
    .process-step::before { counter-increment: process; content: counter(process); position: absolute; left: 22px; top: 25px; width: 38px; height: 38px; border-radius: 50%; background: var(--accent); color: #332600; display: grid; place-items: center; font-weight: 900; }
    .process-step p { color: #c4d7df; margin: 0; }

    /* Sector visual */
    .sector-card { position: relative; overflow: hidden; min-height: 260px; padding: 0; }
    .sector-art { height: 150px; display: grid; place-items: center; background: linear-gradient(135deg,#dff0f5,#f7fbfc); border-bottom: 1px solid var(--line); }
    .sector-art svg { width: 72%; height: 120px; }
    .sector-copy { padding: 22px; }

    /* Projects */
    .project-card { overflow: hidden; padding: 0; }
    .project-image { height: 210px; position: relative; display: grid; place-items: center; background: linear-gradient(135deg,#0c2b3c,#0d799c); color: white; }
    .project-image svg { width: 75%; height: 170px; }
    .project-image .tag { position: absolute; top: 16px; left: 16px; }
    .project-body { padding: 25px; }
    .project-specs { display: grid; grid-template-columns: repeat(3,1fr); border-top: 1px solid var(--line); margin-top: 20px; padding-top: 18px; gap: 14px; }
    .project-specs strong { display: block; font-size: 1.06rem; }
    .project-specs small { color: var(--muted); }

    /* Quality split */
    .quality-panel { background: linear-gradient(145deg,#0c2b3c,#104c63); color: #fff; border-radius: 28px; padding: 42px; overflow: hidden; position: relative; }
    .quality-panel::after { content: ""; position: absolute; width: 280px; height: 280px; border: 50px solid rgba(255,255,255,.04); border-radius: 50%; right: -100px; bottom: -120px; }
    .check-list { list-style: none; padding: 0; margin: 24px 0 0; display: grid; gap: 13px; }
    .check-list li { display: flex; gap: 11px; align-items: flex-start; }
    .check-list li::before { content: "✓"; color: var(--accent); font-weight: 900; }
    .document-grid { display: grid; grid-template-columns: repeat(2,1fr); gap: 14px; }
    .doc-item { border: 1px solid var(--line); border-radius: 14px; padding: 17px; font-weight: 800; background: #fff; display: flex; align-items: center; gap: 11px; }
    .doc-item span { color: var(--blue); }

    /* GACS */
    .gacs-wrap { display: grid; grid-template-columns: .9fr 1.1fr; gap: 45px; align-items: center; }
    .dashboard-art { background: #071c27; border-radius: 22px; padding: 16px; box-shadow: var(--shadow); }
    .screen { background: #f2f6f7; border-radius: 12px; min-height: 380px; padding: 18px; }
    .screen-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; }
    .screen-dots { display: flex; gap: 6px; }
    .screen-dots i { width: 8px; height: 8px; border-radius: 50%; background: #b6c5cc; }
    .screen-grid { display: grid; grid-template-columns: repeat(2,1fr); gap: 12px; }
    .screen-tile { border-radius: 10px; background: #fff; border: 1px solid #dfe8eb; padding: 14px; min-height: 112px; }
    .mini-chart { height: 50px; margin-top: 8px; display: flex; align-items: end; gap: 5px; }
    .mini-chart i { flex: 1; background: var(--blue-2); border-radius: 3px 3px 0 0; }

    /* Knowledge */
    .article-card { display: grid; grid-template-columns: 90px 1fr; gap: 18px; align-items: start; }
    .article-number { font-size: 2.2rem; font-weight: 900; line-height: 1; color: #c9dce4; }

    /* CTA */
    .cta { background: linear-gradient(110deg,#087eaa,#0ca8c9); color: #fff; border-radius: 28px; padding: 45px; display: flex; justify-content: space-between; gap: 25px; align-items: center; box-shadow: var(--shadow); }
    .cta h2 { max-width: 700px; margin-bottom: 8px; }
    .cta p { color: #e3f7fb; margin: 0; }

    /* Footer */
    footer { background: #071c27; color: #cbd9df; padding: 70px 0 28px; }
    .footer-grid { display: grid; grid-template-columns: 1.35fr repeat(3,1fr); gap: 35px; }
    footer h3 { color: #fff; font-size: 1rem; margin-bottom: 14px; }
    footer ul { list-style: none; padding: 0; margin: 0; display: grid; gap: 10px; }
    footer a:hover { color: #fff; }
    .footer-bottom { margin-top: 42px; padding-top: 22px; border-top: 1px solid rgba(255,255,255,.12); display: flex; justify-content: space-between; gap: 18px; font-size: .85rem; }

    /* Modal */
    .modal { position: fixed; inset: 0; z-index: 100; display: none; }
    .modal.show { display: grid; place-items: center; }
    .modal-backdrop { position: absolute; inset: 0; background: rgba(4,18,25,.72); backdrop-filter: blur(5px); }
    .modal-panel { position: relative; width: min(960px, calc(100% - 24px)); max-height: calc(100vh - 24px); overflow: auto; background: #fff; border-radius: 22px; box-shadow: 0 35px 90px rgba(0,0,0,.32); }
    .modal-head { position: sticky; top: 0; z-index: 4; background: #fff; display: flex; justify-content: space-between; align-items: center; gap: 15px; padding: 21px 24px; border-bottom: 1px solid var(--line); }
    .modal-head h2 { font-size: 1.55rem; margin: 0; }
    .close-btn { width: 42px; height: 42px; border: 0; border-radius: 50%; background: var(--soft); cursor: pointer; font-size: 1.35rem; }
    .modal-body { padding: 26px; }

    /* Wizard */
    .wizard-steps { display: grid; grid-template-columns: repeat(5,1fr); gap: 8px; margin-bottom: 28px; }
    .wizard-step { text-align: center; color: var(--muted); font-size: .78rem; font-weight: 800; }
    .wizard-step i { width: 30px; height: 30px; border-radius: 50%; background: #e8eef1; display: grid; place-items: center; margin: 0 auto 6px; font-style: normal; }
    .wizard-step.active { color: var(--blue); }
    .wizard-step.active i, .wizard-step.done i { background: var(--blue); color: white; }
    .form-page { display: none; }
    .form-page.active { display: block; animation: fade .18s ease; }
    @keyframes fade { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: none; } }
    .form-grid { display: grid; grid-template-columns: repeat(2,1fr); gap: 17px; }
    .field { display: grid; gap: 7px; }
    .field.full { grid-column: 1 / -1; }
    label { font-weight: 800; font-size: .91rem; }
    input, select, textarea { width: 100%; border: 1px solid #cbd8de; border-radius: 11px; padding: 12px 13px; color: var(--ink); background: #fff; }
    textarea { min-height: 110px; resize: vertical; }
    .checkbox-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 10px; }
    .check-card { display: flex; gap: 9px; align-items: flex-start; border: 1px solid var(--line); border-radius: 12px; padding: 12px; cursor: pointer; background: #fff; }
    .check-card:has(input:checked) { border-color: var(--blue); background: var(--soft-blue); }
    .check-card input { width: auto; margin-top: 4px; }
    .file-drop { border: 2px dashed #b7c9d1; border-radius: 16px; padding: 28px; text-align: center; background: var(--soft); }
    .file-list { display: grid; gap: 8px; margin-top: 14px; }
    .file-pill { background: #fff; border: 1px solid var(--line); border-radius: 10px; padding: 9px 12px; display: flex; justify-content: space-between; gap: 12px; font-size: .88rem; }
    .wizard-actions { display: flex; justify-content: space-between; gap: 14px; margin-top: 26px; padding-top: 20px; border-top: 1px solid var(--line); }
    .summary-box { background: var(--soft); border-radius: 16px; padding: 20px; }
    .summary-grid { display: grid; grid-template-columns: repeat(2,1fr); gap: 14px; }
    .summary-item small { display: block; color: var(--muted); }
    .success-box { text-align: center; padding: 35px 15px; }
    .success-icon { width: 70px; height: 70px; border-radius: 50%; background: #e3f7ef; color: var(--green); display: grid; place-items: center; font-size: 2rem; margin: 0 auto 17px; }

    /* Portal */
    .portal-shell { background: var(--soft); border-radius: 18px; padding: 18px; }
    .portal-top { display: flex; justify-content: space-between; align-items: center; gap: 16px; margin-bottom: 18px; }
    .progress-track { display: grid; grid-template-columns: repeat(7,1fr); gap: 5px; margin: 24px 0; }
    .progress-node { position: relative; text-align: center; font-size: .72rem; font-weight: 800; color: var(--muted); }
    .progress-node i { display: grid; place-items: center; width: 29px; height: 29px; border-radius: 50%; background: #dfe8eb; margin: 0 auto 7px; font-style: normal; position: relative; z-index: 2; }
    .progress-node.done i { background: var(--green); color: white; }
    .progress-node.active i { background: var(--accent); color: #463600; }
    .portal-grid { display: grid; grid-template-columns: 1.3fr .7fr; gap: 18px; }
    .portal-card { background: #fff; border: 1px solid var(--line); border-radius: 14px; padding: 18px; }
    .portal-card h3 { font-size: 1.05rem; }
    .doc-row { display: flex; justify-content: space-between; align-items: center; gap: 12px; padding: 11px 0; border-bottom: 1px solid var(--line); }
    .doc-row:last-child { border-bottom: 0; }
    .approval { display: grid; gap: 11px; }
    .approval-item { border: 1px solid var(--line); border-radius: 11px; padding: 12px; }

    /* Toast */
    .toast { position: fixed; right: 18px; bottom: 18px; z-index: 200; background: #071c27; color: #fff; border-radius: 12px; padding: 13px 16px; box-shadow: var(--shadow); transform: translateY(30px); opacity: 0; pointer-events: none; transition: .2s ease; }
    .toast.show { transform: none; opacity: 1; }

    /* Mobile */
    @media (max-width: 980px) {
      .nav-links { display: none; position: absolute; left: 16px; right: 16px; top: 74px; background: #fff; border: 1px solid var(--line); border-radius: 16px; padding: 18px; box-shadow: var(--shadow); flex-direction: column; align-items: stretch; }
      .nav-links.open { display: flex; }
      .menu-btn { display: inline-grid; place-items: center; }
      .hero-grid, .gacs-wrap { grid-template-columns: 1fr; }
      .hero-grid { min-height: auto; }
      .hero-copy { padding-top: 18px; }
      .cabinet-wrap { min-height: 470px; }
      .trust-grid { grid-template-columns: repeat(2,1fr); }
      .trust-item { border-bottom: 1px solid var(--line); }
      .grid-4 { grid-template-columns: repeat(2,1fr); }
      .grid-3 { grid-template-columns: repeat(2,1fr); }
      .footer-grid { grid-template-columns: repeat(2,1fr); }
      .portal-grid { grid-template-columns: 1fr; }
    }
    @media (max-width: 680px) {
      .topbar { display: none; }
      .section { padding: 68px 0; }
      .grid-2, .grid-3, .grid-4, .form-grid, .summary-grid { grid-template-columns: 1fr; }
      .trust-grid { grid-template-columns: 1fr; }
      .trust-item { border-right: 0; }
      .cabinet-wrap { min-height: 370px; }
      .float-one { top: 8%; }
      .float-two { bottom: 1%; }
      .quality-panel, .cta { padding: 28px; border-radius: 20px; }
      .cta { display: grid; }
      .document-grid { grid-template-columns: 1fr; }
      .footer-grid { grid-template-columns: 1fr; }
      .footer-bottom { display: grid; }
      .checkbox-grid { grid-template-columns: 1fr; }
      .wizard-steps { grid-template-columns: repeat(5, minmax(42px,1fr)); overflow-x: auto; }
      .wizard-step span { display: none; }
      .project-specs { grid-template-columns: 1fr; }
      .screen { min-height: 320px; }
      .progress-track { overflow-x: auto; grid-template-columns: repeat(7,110px); padding-bottom: 10px; }
      h1 { font-size: 2.75rem; }
    }
  </style>
</head>
<body>
  <div class="topbar">
    <div class="container topbar-inner">
      <div>Regelkasten voor klimaatinstallaties en gebouwgebonden techniek</div>
      <div class="topbar-links"><a href="tel:+31186700000">0186 70 00 00</a><a href="mailto:projecten@regelkasten.nl">projecten@regelkasten.nl</a></div>
    </div>
  </div>

  <header class="site-header">
    <div class="container nav">
      <a class="brand" href="#top" aria-label="Regelkasten.nl home">
        <span class="brand-mark" aria-hidden="true">
          <svg viewBox="0 0 46 46" fill="none"><rect x="7" y="4" width="32" height="38" rx="3" stroke="#fff" stroke-width="2"/><path d="M13 11h20M13 17h20M13 23h20" stroke="#6bd8ef" stroke-width="2"/><circle cx="15" cy="33" r="2.5" fill="#ffb000"/><circle cx="23" cy="33" r="2.5" fill="#6bd8ef"/><circle cx="31" cy="33" r="2.5" fill="#65d2a8"/></svg>
        </span>
        REGELKASTEN<span>.NL</span>
      </a>
      <nav class="nav-links" id="navLinks" aria-label="Hoofdnavigatie">
        <a href="#diensten">Diensten</a>
        <a href="#werkwijze">Werkwijze</a>
        <a href="#sectoren">Sectoren</a>
        <a href="#projecten">Projecten</a>
        <a href="#kwaliteit">Kwaliteit</a>
        <a href="#gacs">GACS-ready</a>
        <button class="btn btn-primary btn-small" data-open="requestModal">Upload uw aanvraag</button>
      </nav>
      <button class="menu-btn" id="menuBtn" aria-label="Menu openen" aria-expanded="false">☰</button>
    </div>
  </header>

  <main id="top">
    <section class="hero">
      <div class="container hero-grid">
        <div class="hero-copy">
          <span class="eyebrow">Engineering • Bouw • Testen • Documentatie</span>
          <h1>Regelkasten die <strong>kloppen.</strong></h1>
          <p class="lead">Wij ondersteunen installateurs en regelfirma’s met regelkasten voor klimaatinstallaties: van bouwen op aangeleverd schema tot complete engineering, FAT-test en digitaal opleverdossier.</p>
          <div class="btn-row">
            <button class="btn btn-primary" data-open="requestModal">Upload uw aanvraag <span aria-hidden="true">→</span></button>
            <button class="btn btn-ghost" data-open="portalModal">Bekijk klantportaal</button>
          </div>
          <div class="hero-meta">
            <span><i class="check">✓</i> Gericht op utiliteit en HVAC</span>
            <span><i class="check">✓</i> Duidelijke scope en planning</span>
            <span><i class="check">✓</i> Revisiedossier per kast</span>
          </div>
        </div>
        <div class="cabinet-wrap" aria-label="Illustratie van een regelkast">
          <div class="cabinet-glow"></div>
          <div class="float-card float-one"><span class="signal-dot"></span>FAT gereed<small>Alle I/O-punten gecontroleerd</small></div>
          <svg class="cabinet-card" viewBox="0 0 460 560" role="img" aria-label="Open regelkast met componenten">
            <defs>
              <linearGradient id="cab" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#eff5f7"/><stop offset="1" stop-color="#b9c9cf"/></linearGradient>
              <linearGradient id="door" x1="0" y1="0" x2="1" y2="0"><stop stop-color="#d8e3e7"/><stop offset="1" stop-color="#f8fbfc"/></linearGradient>
              <filter id="shadow"><feDropShadow dx="0" dy="9" stdDeviation="10" flood-opacity=".22"/></filter>
            </defs>
            <g filter="url(#shadow)">
              <path d="M110 36h290v486H110z" fill="url(#cab)" stroke="#6f858f" stroke-width="4"/>
              <path d="M42 56l68-20v486l-68-29z" fill="url(#door)" stroke="#879aa2" stroke-width="4"/>
              <path d="M55 82l39-11v395l-39-16z" fill="#eef4f6" stroke="#a4b4ba" stroke-width="2"/>
              <rect x="132" y="60" width="246" height="430" rx="3" fill="#f9fbfc" stroke="#9aadb5" stroke-width="2"/>
              <g stroke="#9fb2ba" stroke-width="3"><path d="M146 116h217M146 189h217M146 274h217M146 363h217M146 441h217"/></g>
              <g>
                <rect x="151" y="75" width="63" height="31" rx="3" fill="#15384b"/><rect x="219" y="75" width="57" height="31" rx="3" fill="#087eaa"/><rect x="282" y="75" width="71" height="31" rx="3" fill="#e7c74e"/>
                <rect x="151" y="128" width="42" height="48" rx="3" fill="#ecf0f2" stroke="#91a5ae"/><rect x="198" y="128" width="42" height="48" rx="3" fill="#ecf0f2" stroke="#91a5ae"/><rect x="245" y="128" width="42" height="48" rx="3" fill="#ecf0f2" stroke="#91a5ae"/><rect x="292" y="128" width="61" height="48" rx="3" fill="#16394d"/>
                <circle cx="322" cy="151" r="8" fill="#65d2a8"/>
                <rect x="151" y="202" width="92" height="59" rx="4" fill="#0f5e7d"/><rect x="251" y="202" width="102" height="59" rx="4" fill="#1b2f3b"/>
                <rect x="164" y="216" width="37" height="18" rx="2" fill="#bce8f2"/><circle cx="331" cy="231" r="7" fill="#ffb000"/>
                <g fill="#e8ecee" stroke="#98abb3"><rect x="151" y="287" width="30" height="62" rx="2"/><rect x="185" y="287" width="30" height="62" rx="2"/><rect x="219" y="287" width="30" height="62" rx="2"/><rect x="253" y="287" width="30" height="62" rx="2"/><rect x="287" y="287" width="30" height="62" rx="2"/><rect x="321" y="287" width="30" height="62" rx="2"/></g>
                <g fill="#0e8bb5"><rect x="151" y="379" width="40" height="47" rx="3"/><rect x="197" y="379" width="40" height="47" rx="3"/><rect x="243" y="379" width="40" height="47" rx="3"/></g>
                <rect x="291" y="379" width="62" height="47" rx="3" fill="#283d48"/>
                <g fill="#f6d766" stroke="#b89924"><rect x="151" y="454" width="22" height="20"/><rect x="176" y="454" width="22" height="20"/><rect x="201" y="454" width="22" height="20"/><rect x="226" y="454" width="22" height="20"/><rect x="251" y="454" width="22" height="20"/><rect x="276" y="454" width="22" height="20"/><rect x="301" y="454" width="22" height="20"/><rect x="326" y="454" width="22" height="20"/></g>
              </g>
              <g fill="none" stroke-width="2.2"><path d="M172 176v22M220 176v18M266 176v24M321 176v20" stroke="#e14b4b"/><path d="M171 261v23M205 261v23M268 261v23M315 261v23" stroke="#1d77b8"/><path d="M170 349v27M216 349v27M263 349v27M310 349v27" stroke="#262f35"/></g>
              <rect x="47" y="250" width="8" height="52" rx="3" fill="#81949c"/>
            </g>
          </svg>
          <div class="float-card float-two">Digitaal kastdossier<small>Schema’s, testen en revisies bijeen</small></div>
        </div>
      </div>
    </section>

    <section class="trust-strip" aria-label="Onze zekerheden">
      <div class="container trust-grid">
        <div class="trust-item"><span class="trust-icon">⌁</span>Technisch gecontroleerd</div>
        <div class="trust-item"><span class="trust-icon">▦</span>Overzichtelijk gebouwd</div>
        <div class="trust-item"><span class="trust-icon">✓</span>Uitgebreid getest</div>
        <div class="trust-item"><span class="trust-icon">▤</span>Compleet gedocumenteerd</div>
        <div class="trust-item"><span class="trust-icon">◷</span>Duidelijke planning</div>
      </div>
    </section>

    <section class="section" id="diensten">
      <div class="container">
        <div class="center" style="margin-bottom:42px">
          <span class="eyebrow">Van productie tot totaaltraject</span>
          <h2>Waarmee kunnen wij u helpen?</h2>
          <p class="lead">Kies precies welk deel van het regelkasttraject u wilt uitbesteden. Wij sluiten aan op uw eigen engineering, software en projectorganisatie.</p>
        </div>
        <div class="grid grid-4">
          <article class="card hover">
            <div class="icon-box">▥</div>
            <h3>Bouwen op schema</h3>
            <p>U levert schema’s en materiaallijst aan. Wij verzorgen inkoop, assemblage, bedrading, controle en levering.</p>
            <button class="link-arrow" data-open="requestModal">Project uploaden →</button>
          </article>
          <article class="card hover">
            <div class="icon-box">⌘</div>
            <h3>Engineering & bouw</h3>
            <p>Van I/O-lijst en principeschema naar kastselectie, warmteberekening, schema’s, productie en FAT.</p>
            <a class="link-arrow" href="#werkwijze">Bekijk werkwijze →</a>
          </article>
          <article class="card hover">
            <div class="icon-box">↻</div>
            <h3>Renovatie</h3>
            <p>Bestaande kasten opnemen, gefaseerd vervangen, uitbreiden of moderniseren met minimale installatiestop.</p>
            <a class="link-arrow" href="#projecten">Bekijk voorbeelden →</a>
          </article>
          <article class="card hover">
            <div class="icon-box">⚡</div>
            <h3>Extra capaciteit</h3>
            <p>Tijdelijk of structureel productie uitbesteden wanneer uw eigen werkplaats of projectplanning volloopt.</p>
            <button class="link-arrow" data-open="requestModal">Capaciteit bespreken →</button>
          </article>
        </div>
      </div>
    </section>

    <section class="section dark" id="werkwijze">
      <div class="container">
        <div style="max-width:800px;margin-bottom:42px">
          <span class="eyebrow">Transparant van aanvraag tot oplevering</span>
          <h2>Zo houden we ieder project beheersbaar</h2>
          <p class="lead">De opdrachtgever ziet vooraf welke gegevens nodig zijn, wat binnen de scope valt en waar het project zich bevindt.</p>
        </div>
        <div class="grid grid-3 process">
          <div class="process-step"><h3>Aanvraag uploaden</h3><p>Bestek, principeschema, I/O-lijst, foto’s of materiaallijst worden centraal aangeleverd.</p></div>
          <div class="process-step"><h3>Technische controle</h3><p>We controleren de uitgangspunten, risico’s en ontbrekende informatie vóór de calculatie.</p></div>
          <div class="process-step"><h3>Calculatie & planning</h3><p>U ontvangt een heldere aanbieding met scope, uitsluitingen, planning en levermoment.</p></div>
          <div class="process-step"><h3>Engineering</h3><p>Schema’s, kastindeling, componentselectie en warmtehuishouding worden uitgewerkt.</p></div>
          <div class="process-step"><h3>Productie & FAT</h3><p>De kast wordt opgebouwd, bedraad, visueel gecontroleerd en functioneel getest.</p></div>
          <div class="process-step"><h3>Levering & dossier</h3><p>De kast wordt geleverd met de overeengekomen revisie-, test- en componentdocumentatie.</p></div>
        </div>
        <div class="btn-row" style="margin-top:34px">
          <button class="btn btn-primary" data-open="portalModal">Bekijk demo projectstatus</button>
          <button class="btn btn-ghost" data-open="requestModal">Start een aanvraag</button>
        </div>
      </div>
    </section>

    <section class="section soft" id="sectoren">
      <div class="container">
        <div class="center" style="margin-bottom:40px">
          <span class="eyebrow">Gebouwgebonden techniek</span>
          <h2>Herkenbaar voor uw installatie</h2>
          <p class="lead">Geen generieke machinebesturing, maar regelkasten die aansluiten op de praktijk van klimaat- en gebouwinstallaties.</p>
        </div>
        <div class="grid grid-4">
          <article class="card sector-card hover"><div class="sector-art"><svg viewBox="0 0 220 120" fill="none"><rect x="20" y="27" width="180" height="72" rx="7" fill="#fff" stroke="#4f8193" stroke-width="3"/><circle cx="68" cy="63" r="24" stroke="#087eaa" stroke-width="5"/><path d="M68 42c10 9 12 18 0 21M89 63c-9 10-18 12-21 0M68 84c-10-9-12-18 0-21M47 63c9-10 18-12 21 0" stroke="#0ca8c9" stroke-width="4"/><path d="M112 47h66M112 63h50M112 79h58" stroke="#9db6c0" stroke-width="4" stroke-linecap="round"/></svg></div><div class="sector-copy"><h3>Luchtbehandeling</h3><p>Regeling van ventilatoren, kleppen, filters, warmtewisselaars en nabehandeling.</p></div></article>
          <article class="card sector-card hover"><div class="sector-art"><svg viewBox="0 0 220 120" fill="none"><path d="M35 94V45l75-28 75 28v49" fill="#fff" stroke="#4f8193" stroke-width="3"/><path d="M77 94V62h65v32" stroke="#087eaa" stroke-width="5"/><path d="M49 57h18M153 57h18M49 73h18M153 73h18" stroke="#0ca8c9" stroke-width="4"/><path d="M20 95h180" stroke="#4f8193" stroke-width="4"/></svg></div><div class="sector-copy"><h3>Scholen & kantoren</h3><p>Compacte energiecentrales, naregelingen en gebouwbeheerkoppelingen.</p></div></article>
          <article class="card sector-card hover"><div class="sector-art"><svg viewBox="0 0 220 120" fill="none"><rect x="25" y="30" width="170" height="66" rx="12" fill="#fff" stroke="#4f8193" stroke-width="3"/><path d="M25 68h170" stroke="#087eaa" stroke-width="4"/><path d="M37 78c15-10 30 10 45 0s30 10 45 0 30 10 45 0" stroke="#0ca8c9" stroke-width="4"/><circle cx="63" cy="50" r="9" fill="#ffb000"/><path d="M92 50h74" stroke="#9db6c0" stroke-width="4" stroke-linecap="round"/></svg></div><div class="sector-copy"><h3>Zwembaden</h3><p>Complexe warmte-, vocht-, water- en energieregelingen in één overzichtelijke kast.</p></div></article>
          <article class="card sector-card hover"><div class="sector-art"><svg viewBox="0 0 220 120" fill="none"><path d="M44 97V27h132v70" fill="#fff" stroke="#4f8193" stroke-width="3"/><path d="M63 45h35v17H63zM122 45h35v17h-35zM63 72h35v17H63zM122 72h35v17h-35z" fill="#d9f0f5" stroke="#087eaa" stroke-width="3"/><path d="M24 98h172" stroke="#4f8193" stroke-width="4"/><path d="M110 15v19M100 24h20" stroke="#c94e4e" stroke-width="5"/></svg></div><div class="sector-copy"><h3>Zorggebouwen</h3><p>Betrouwbare installatiebesturing met aandacht voor continuïteit en beheerbaarheid.</p></div></article>
        </div>
      </div>
    </section>

    <section class="section" id="projecten">
      <div class="container">
        <div style="display:flex;justify-content:space-between;gap:25px;align-items:end;flex-wrap:wrap;margin-bottom:38px">
          <div style="max-width:760px"><span class="eyebrow">Voorbeeldprojecten</span><h2>Niet alleen een kast, maar een beheersbaar resultaat</h2></div>
          <button class="btn btn-soft" data-open="requestModal">Bespreek vergelijkbaar project</button>
        </div>
        <div class="grid grid-3">
          <article class="card project-card hover">
            <div class="project-image"><span class="tag green">Nieuwbouw</span><svg viewBox="0 0 300 180" fill="none"><rect x="65" y="14" width="170" height="152" rx="5" fill="#eaf1f3" stroke="#fff" stroke-width="4"/><rect x="82" y="33" width="136" height="112" fill="#fff"/><path d="M91 57h118M91 84h118M91 111h118" stroke="#7da4b3" stroke-width="3"/><rect x="95" y="41" width="35" height="13" rx="2" fill="#0ca8c9"/><rect x="138" y="41" width="35" height="13" rx="2" fill="#ffb000"/><rect x="95" y="65" width="24" height="16" fill="#263e4b"/><rect x="124" y="65" width="24" height="16" fill="#263e4b"/><rect x="153" y="65" width="52" height="16" fill="#087eaa"/><g fill="#ddd06c"><rect x="95" y="118" width="14" height="14"/><rect x="112" y="118" width="14" height="14"/><rect x="129" y="118" width="14" height="14"/><rect x="146" y="118" width="14" height="14"/><rect x="163" y="118" width="14" height="14"/><rect x="180" y="118" width="14" height="14"/></g></svg></div>
            <div class="project-body"><h3>Schoolgebouw — luchtbehandeling</h3><p>Complete engineering en bouw van de regelkast voor een luchtbehandelingskast en verwarmingsgroepen.</p><div class="project-specs"><div><strong>186</strong><small>I/O-punten</small></div><div><strong>7 weken</strong><small>Doorlooptijd</small></div><div><strong>FAT</strong><small>Inclusief</small></div></div></div>
          </article>
          <article class="card project-card hover">
            <div class="project-image" style="background:linear-gradient(135deg,#144634,#1b9768)"><span class="tag orange">Renovatie</span><svg viewBox="0 0 300 180" fill="none"><rect x="53" y="16" width="194" height="148" rx="6" fill="#e7eeeb" stroke="#fff" stroke-width="4"/><rect x="70" y="33" width="160" height="114" fill="#fff"/><path d="M79 58h142M79 87h142M79 116h142" stroke="#81a297" stroke-width="3"/><rect x="83" y="40" width="55" height="14" rx="2" fill="#1b9768"/><rect x="145" y="40" width="72" height="14" rx="2" fill="#263e4b"/><rect x="83" y="67" width="31" height="16" fill="#f2d36c"/><rect x="120" y="67" width="31" height="16" fill="#f2d36c"/><rect x="157" y="67" width="60" height="16" fill="#087eaa"/><path d="M84 125h133" stroke="#d15b5b" stroke-width="4" stroke-dasharray="6 5"/></svg></div>
            <div class="project-body"><h3>Zwembad — gefaseerde renovatie</h3><p>Opname, nieuwe schema’s en ombouw van een bestaande regelkast met beperkte installatiestop.</p><div class="project-specs"><div><strong>2 fasen</strong><small>Omschakeling</small></div><div><strong>38%</strong><small>Hergebruik</small></div><div><strong>1 dag</strong><small>Installatiestop</small></div></div></div>
          </article>
          <article class="card project-card hover">
            <div class="project-image" style="background:linear-gradient(135deg,#373145,#765f91)"><span class="tag">GACS-ready</span><svg viewBox="0 0 300 180" fill="none"><rect x="51" y="18" width="198" height="144" rx="8" fill="#eae7ed" stroke="#fff" stroke-width="4"/><rect x="70" y="36" width="160" height="107" rx="3" fill="#fff"/><rect x="83" y="49" width="54" height="36" rx="4" fill="#0c2b3c"/><rect x="145" y="49" width="72" height="36" rx="4" fill="#087eaa"/><path d="M89 106h123" stroke="#7b6b91" stroke-width="4"/><circle cx="96" cy="121" r="8" fill="#ffb000"/><circle cx="121" cy="121" r="8" fill="#0ca8c9"/><circle cx="146" cy="121" r="8" fill="#65d2a8"/><path d="M175 121h37" stroke="#8499a2" stroke-width="5" stroke-linecap="round"/></svg></div>
            <div class="project-body"><h3>Kantoor — energiecentrale</h3><p>Regelkast voorbereid op energiemeting, dataverzameling, remote service en toekomstige uitbreiding.</p><div class="project-specs"><div><strong>12</strong><small>Energiemeters</small></div><div><strong>4</strong><small>Protocollen</small></div><div><strong>20%</strong><small>Vrije ruimte</small></div></div></div>
          </article>
        </div>
      </div>
    </section>

    <section class="section soft" id="kwaliteit">
      <div class="container grid grid-2" style="align-items:center">
        <div class="quality-panel">
          <span class="eyebrow">Kwaliteit die zichtbaar wordt</span>
          <h2>Een testbare kast, geen black box</h2>
          <p class="lead">Per project leggen we vast wat is gecontroleerd, welke documenten worden geleverd en welke keuzes tijdens engineering zijn gemaakt.</p>
          <ul class="check-list">
            <li>Visuele controle van componenten, coderingen en bedrading</li>
            <li>Controle van voedings- en beveiligingsketens</li>
            <li>I/O- en functietest volgens overeengekomen FAT-protocol</li>
            <li>Vastlegging van afwijkingen en restpunten</li>
            <li>Revisiebeheer per regelkast en project</li>
          </ul>
        </div>
        <div>
          <span class="eyebrow">Digitaal opleverdossier</span>
          <h2>Alles terug te vinden per kast</h2>
          <p class="lead" style="margin-bottom:25px">De exacte inhoud wordt per opdracht afgesproken. Deze demo laat zien hoe het dossier overzichtelijk kan worden aangeboden.</p>
          <div class="document-grid">
            <div class="doc-item"><span>▤</span>Elektrische schema’s</div>
            <div class="doc-item"><span>▦</span>Kastindeling</div>
            <div class="doc-item"><span>✓</span>FAT-protocol</div>
            <div class="doc-item"><span>≡</span>Materiaallijst</div>
            <div class="doc-item"><span>⌁</span>Klemmenlijst</div>
            <div class="doc-item"><span>◫</span>Revisiefoto’s</div>
            <div class="doc-item"><span>↻</span>Wijzigingshistorie</div>
            <div class="doc-item"><span>i</span>Componentdocumentatie</div>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="gacs">
      <div class="container gacs-wrap">
        <div class="dashboard-art" aria-label="Voorbeeld digitaal GACS-dashboard">
          <div class="screen">
            <div class="screen-top"><strong>RK-02 • Energiecentrale</strong><div class="screen-dots"><i></i><i></i><i></i></div></div>
            <div class="screen-grid">
              <div class="screen-tile"><small>Communicatie</small><h3 style="margin:4px 0;color:var(--green)">Online</h3><span class="tag green">BACnet/IP</span></div>
              <div class="screen-tile"><small>Energiemeting</small><h3 style="margin:4px 0">12 meters</h3><span class="tag">Modbus TCP</span></div>
              <div class="screen-tile"><small>Dataprestatie</small><div class="mini-chart"><i style="height:35%"></i><i style="height:54%"></i><i style="height:48%"></i><i style="height:72%"></i><i style="height:66%"></i><i style="height:89%"></i><i style="height:77%"></i></div></div>
              <div class="screen-tile"><small>Uitbreidingsruimte</small><h3 style="margin:4px 0;color:var(--blue)">20%</h3><span class="tag orange">Gereserveerd</span></div>
              <div class="screen-tile" style="grid-column:1/-1"><small>Voorbereid op</small><div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:10px"><span class="tag">Energiemonitoring</span><span class="tag">Remote service</span><span class="tag">Trenddata</span><span class="tag">Uitbreiding</span></div></div>
            </div>
          </div>
        </div>
        <div>
          <span class="eyebrow">Onderscheidend in gebouwtechniek</span>
          <h2>GACS-ready regelkasten</h2>
          <p class="lead">Bereid nieuwe en gerenoveerde regelkasten voor op energiemeting, dataverzameling, communicatie, monitoring en toekomstige uitbreiding.</p>
          <ul class="check-list" style="color:var(--ink)">
            <li>Ruimte en voeding voor energiemeters en communicatiecomponenten</li>
            <li>Heldere netwerk- en protocolarchitectuur</li>
            <li>Gestructureerde datapuntcodering en documentatie</li>
            <li>Voorbereiding op remote toegang en trendregistratie</li>
          </ul>
          <div class="card" style="margin-top:24px;background:#fff8e8;border-color:#f4d88e"><strong>Belangrijk:</strong> een GACS-ready regelkast draagt bij aan een toekomstbestendige installatie, maar maakt een gebouw op zichzelf niet automatisch GACS-compliant.</div>
        </div>
      </div>
    </section>

    <section class="section soft" id="kennis">
      <div class="container">
        <div class="center" style="margin-bottom:40px"><span class="eyebrow">Kennisbank</span><h2>Goed voorbereid aanvragen</h2><p class="lead">Praktische informatie waarmee installateurs sneller tot een complete en vergelijkbare aanvraag komen.</p></div>
        <div class="grid grid-2">
          <article class="card article-card hover"><div class="article-number">01</div><div><h3>Welke gegevens zijn nodig voor een offerte?</h3><p>Van principeschema en I/O-lijst tot kastlocatie, omgevingstemperatuur en gewenste leverdatum.</p><a class="link-arrow" href="#" onclick="demoArticle(event)">Lees artikel →</a></div></article>
          <article class="card article-card hover"><div class="article-number">02</div><div><h3>Wanneer is een warmteberekening nodig?</h3><p>Hoe kastafmetingen, interne verliezen, omgevingstemperatuur en koeling elkaar beïnvloeden.</p><a class="link-arrow" href="#" onclick="demoArticle(event)">Lees artikel →</a></div></article>
          <article class="card article-card hover"><div class="article-number">03</div><div><h3>Wat wordt tijdens een FAT gecontroleerd?</h3><p>Maak vooraf duidelijke afspraken over visuele inspectie, elektrische controle en functietesten.</p><a class="link-arrow" href="#" onclick="demoArticle(event)">Lees artikel →</a></div></article>
          <article class="card article-card hover"><div class="article-number">04</div><div><h3>Renoveren of volledig vervangen?</h3><p>Een praktische afweging op basis van veiligheid, beschikbaarheid, documentatie en installatiestop.</p><a class="link-arrow" href="#" onclick="demoArticle(event)">Lees artikel →</a></div></article>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="container">
        <div class="cta">
          <div><h2>Heeft u al een bestek, schema of materiaallijst?</h2><p>Upload de beschikbare projectinformatie. De demo maakt direct een overzicht van uw aanvraag.</p></div>
          <div class="btn-row"><button class="btn btn-primary" data-open="requestModal">Aanvraag starten</button><button class="btn btn-ghost" data-open="portalModal">Klantportaal bekijken</button></div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <div class="footer-grid">
        <div><a class="brand" href="#top" style="color:#fff"><span class="brand-mark"><svg viewBox="0 0 46 46" fill="none"><rect x="7" y="4" width="32" height="38" rx="3" stroke="#fff" stroke-width="2"/><path d="M13 11h20M13 17h20M13 23h20" stroke="#6bd8ef" stroke-width="2"/><circle cx="15" cy="33" r="2.5" fill="#ffb000"/><circle cx="23" cy="33" r="2.5" fill="#6bd8ef"/><circle cx="31" cy="33" r="2.5" fill="#65d2a8"/></svg></span>REGELKASTEN<span>.NL</span></a><p style="margin-top:18px;max-width:360px">De digitale productiespecialist voor HVAC- en gebouwgebonden regelkasten.</p></div>
        <div><h3>Diensten</h3><ul><li><a href="#diensten">Bouwen op schema</a></li><li><a href="#diensten">Engineering & bouw</a></li><li><a href="#diensten">Renovatie</a></li><li><a href="#kwaliteit">FAT & documentatie</a></li></ul></div>
        <div><h3>Voor opdrachtgevers</h3><ul><li><a href="#werkwijze">Werkwijze</a></li><li><a href="#projecten">Projecten</a></li><li><a href="#kennis">Kennisbank</a></li><li><button class="link-arrow" data-open="portalModal">Klantportaal</button></li></ul></div>
        <div><h3>Contact</h3><ul><li>Numansdorp</li><li><a href="tel:+31186700000">0186 70 00 00</a></li><li><a href="mailto:projecten@regelkasten.nl">projecten@regelkasten.nl</a></li><li>Ma–vr 08:00–17:00</li></ul></div>
      </div>
      <div class="footer-bottom"><span>© <span id="year"></span> Regelkasten.nl — demonstratieversie</span><span>Privacy • Voorwaarden • Disclaimer</span></div>
    </div>
  </footer>

  <!-- Aanvraagwizard -->
  <div class="modal" id="requestModal" role="dialog" aria-modal="true" aria-labelledby="requestTitle">
    <div class="modal-backdrop" data-close></div>
    <div class="modal-panel">
      <div class="modal-head"><div><span class="eyebrow">Technische intake</span><h2 id="requestTitle">Upload uw aanvraag</h2></div><button class="close-btn" data-close aria-label="Sluiten">×</button></div>
      <div class="modal-body">
        <div class="wizard-steps" id="wizardSteps">
          <div class="wizard-step active"><i>1</i><span>Project</span></div><div class="wizard-step"><i>2</i><span>Werkzaamheden</span></div><div class="wizard-step"><i>3</i><span>Techniek</span></div><div class="wizard-step"><i>4</i><span>Bestanden</span></div><div class="wizard-step"><i>5</i><span>Controle</span></div>
        </div>
        <form id="requestForm">
          <section class="form-page active" data-page="1">
            <h3>Projectgegevens</h3><p>Vertel kort om welk project het gaat.</p>
            <div class="form-grid">
              <div class="field"><label for="company">Bedrijfsnaam *</label><input id="company" name="company" required placeholder="Bijvoorbeeld Installatiebedrijf B.V." /></div>
              <div class="field"><label for="contact">Contactpersoon *</label><input id="contact" name="contact" required placeholder="Voor- en achternaam" /></div>
              <div class="field"><label for="email">E-mailadres *</label><input id="email" name="email" type="email" required placeholder="naam@bedrijf.nl" /></div>
              <div class="field"><label for="phone">Telefoonnummer</label><input id="phone" name="phone" type="tel" placeholder="06 12 34 56 78" /></div>
              <div class="field"><label for="projectName">Projectnaam *</label><input id="projectName" name="projectName" required placeholder="Bijvoorbeeld Renovatie gemeentehuis" /></div>
              <div class="field"><label for="location">Projectlocatie</label><input id="location" name="location" placeholder="Plaats" /></div>
              <div class="field"><label for="projectType">Type project</label><select id="projectType" name="projectType"><option>Nieuwbouw</option><option>Renovatie</option><option>Uitbreiding</option><option>Vervanging</option><option>Extra productiecapaciteit</option></select></div>
              <div class="field"><label for="delivery">Gewenste leverdatum</label><input id="delivery" name="delivery" type="date" /></div>
            </div>
          </section>

          <section class="form-page" data-page="2">
            <h3>Gevraagde werkzaamheden</h3><p>Selecteer alles wat u binnen deze aanvraag wilt laten uitvoeren.</p>
            <div class="checkbox-grid">
              <label class="check-card"><input type="checkbox" name="services" value="Calculatie" checked /><span><strong>Calculatie</strong><br><small>Prijs en scope</small></span></label>
              <label class="check-card"><input type="checkbox" name="services" value="Hardware-engineering" /><span><strong>Hardware-engineering</strong><br><small>Ontwerp en selectie</small></span></label>
              <label class="check-card"><input type="checkbox" name="services" value="Elektrische schema's" /><span><strong>Elektrische schema’s</strong><br><small>Nieuwe of revisie</small></span></label>
              <label class="check-card"><input type="checkbox" name="services" value="Warmteberekening" /><span><strong>Warmteberekening</strong><br><small>Kastklimaat</small></span></label>
              <label class="check-card"><input type="checkbox" name="services" value="Componentinkoop" /><span><strong>Componentinkoop</strong><br><small>Merken volgens afspraak</small></span></label>
              <label class="check-card"><input type="checkbox" name="services" value="Kastbouw" checked /><span><strong>Kastbouw</strong><br><small>Assemblage en bedrading</small></span></label>
              <label class="check-card"><input type="checkbox" name="services" value="FAT-test" checked /><span><strong>FAT-test</strong><br><small>Controle en rapportage</small></span></label>
              <label class="check-card"><input type="checkbox" name="services" value="Plaatsing" /><span><strong>Plaatsing</strong><br><small>Transport en positionering</small></span></label>
              <label class="check-card"><input type="checkbox" name="services" value="Revisiedossier" checked /><span><strong>Revisiedossier</strong><br><small>Digitaal per kast</small></span></label>
            </div>
            <div class="field" style="margin-top:18px"><label for="scopeNotes">Toelichting op de scope</label><textarea id="scopeNotes" name="scopeNotes" placeholder="Wat verzorgt u zelf en wat verwacht u van Regelkasten.nl?"></textarea></div>
          </section>

          <section class="form-page" data-page="3">
            <h3>Technische gegevens</h3><p>Een eerste indicatie is voldoende. Onbekende gegevens kunnen later worden aangevuld.</p>
            <div class="form-grid">
              <div class="field"><label for="cabinetCount">Aantal regelkasten</label><input id="cabinetCount" name="cabinetCount" type="number" min="1" value="1" /></div>
              <div class="field"><label for="application">Installatie</label><select id="application" name="application"><option>Luchtbehandeling</option><option>Energiecentrale</option><option>Zwembadinstallatie</option><option>Warmtepompinstallatie</option><option>Ruimteregeling</option><option>Overig</option></select></div>
              <div class="field"><label for="voltage">Voedingsspanning</label><select id="voltage" name="voltage"><option>3×400 V + N + PE</option><option>1×230 V + N + PE</option><option>Nog te bepalen</option></select></div>
              <div class="field"><label for="ioCount">Indicatief aantal I/O-punten</label><input id="ioCount" name="ioCount" type="number" min="0" placeholder="Bijvoorbeeld 180" /></div>
              <div class="field"><label for="controller">Gewenst regelmerk</label><input id="controller" name="controller" placeholder="Bijvoorbeeld Priva, Siemens, WAGO" /></div>
              <div class="field"><label for="cabinetBrand">Gewenst kastmerk</label><input id="cabinetBrand" name="cabinetBrand" placeholder="Vrij of voorgeschreven merk" /></div>
              <div class="field"><label for="placement">Opstelling</label><select id="placement" name="placement"><option>Binnenopstelling</option><option>Buitenopstelling</option><option>Technische ruimte met verhoogde temperatuur</option></select></div>
              <div class="field"><label for="ipClass">Beschermingsgraad</label><select id="ipClass" name="ipClass"><option>IP54</option><option>IP55</option><option>IP65</option><option>Nog te bepalen</option></select></div>
              <div class="field"><label for="ambient">Maximale omgevingstemperatuur °C</label><input id="ambient" name="ambient" type="number" value="35" /></div>
              <div class="field"><label for="freeSpace">Gewenste vrije ruimte</label><select id="freeSpace" name="freeSpace"><option>10%</option><option selected>20%</option><option>25%</option><option>30%</option></select></div>
              <div class="field full"><label for="technicalNotes">Aanvullende technische informatie</label><textarea id="technicalNotes" name="technicalNotes" placeholder="Vermogenscomponenten, communicatieprotocollen, afmetingen, bijzonderheden of voorkeuren"></textarea></div>
            </div>
          </section>

          <section class="form-page" data-page="4">
            <h3>Bestanden uploaden</h3><p>Bestanden worden in deze offline demo alleen lokaal getoond en niet verzonden.</p>
            <div class="file-drop">
              <div style="font-size:2rem">⇧</div><strong>Sleep bestanden hierheen of kies bestanden</strong><p style="color:var(--muted);margin:6px 0 15px">PDF, XLSX, DWG, EPLAN, foto’s of ZIP</p>
              <input id="files" name="files" type="file" multiple hidden />
              <button type="button" class="btn btn-soft" onclick="document.getElementById('files').click()">Bestanden kiezen</button>
            </div>
            <div class="file-list" id="fileList"></div>
            <div class="field" style="margin-top:18px"><label for="fileNotes">Wat ontbreekt mogelijk nog?</label><textarea id="fileNotes" name="fileNotes" placeholder="Bijvoorbeeld: definitieve I/O-lijst volgt over twee weken"></textarea></div>
          </section>

          <section class="form-page" data-page="5">
            <h3>Controleer de aanvraag</h3><p>Onderstaand overzicht wordt automatisch samengesteld.</p>
            <div class="summary-box" id="requestSummary"></div>
            <label class="check-card" style="margin-top:18px"><input type="checkbox" id="consent" required /><span><strong>Akkoord met verwerking van de aanvraag</strong><br><small>Dit is een demonstratie; er worden geen gegevens naar een server verstuurd.</small></span></label>
          </section>

          <section class="form-page" data-page="6">
            <div class="success-box"><div class="success-icon">✓</div><h2>Aanvraag lokaal opgeslagen</h2><p class="lead" style="margin-inline:auto">De demo heeft een uniek aanvraagnummer aangemaakt. U kunt het overzicht downloaden of het project in het klantportaal bekijken.</p><div id="requestNumber" class="tag green" style="font-size:1rem;margin-bottom:22px"></div><div class="btn-row" style="justify-content:center"><button class="btn btn-primary" type="button" id="downloadRequest">Download aanvraagoverzicht</button><button class="btn btn-soft" type="button" data-open="portalModal">Open klantportaal</button></div></div>
          </section>

          <div class="wizard-actions" id="wizardActions"><button class="btn btn-soft" type="button" id="prevBtn">Vorige</button><button class="btn btn-secondary" type="button" id="nextBtn">Volgende</button></div>
        </form>
      </div>
    </div>
  </div>

  <!-- Portal modal -->
  <div class="modal" id="portalModal" role="dialog" aria-modal="true" aria-labelledby="portalTitle">
    <div class="modal-backdrop" data-close></div>
    <div class="modal-panel">
      <div class="modal-head"><div><span class="eyebrow">Demo klantomgeving</span><h2 id="portalTitle">Projectportaal</h2></div><button class="close-btn" data-close aria-label="Sluiten">×</button></div>
      <div class="modal-body">
        <div class="portal-shell">
          <div class="portal-top"><div><strong id="portalProjectName">Demo MenRtech — RK-02 Energiecentrale</strong><div style="color:var(--muted);font-size:.9rem" id="portalRequestNo">Project RK-2026-0147</div></div><span class="tag green">Planning op schema</span></div>
          <div class="progress-track">
            <div class="progress-node done"><i>✓</i>Aanvraag</div><div class="progress-node done"><i>✓</i>Calculatie</div><div class="progress-node done"><i>✓</i>Engineering</div><div class="progress-node active"><i>4</i>Productie</div><div class="progress-node"><i>5</i>FAT</div><div class="progress-node"><i>6</i>Levering</div><div class="progress-node"><i>7</i>Dossier</div>
          </div>
          <div class="portal-grid">
            <div class="stack">
              <div class="portal-card"><h3>Laatste projectupdate</h3><p><strong>Productie gestart</strong></p><p style="color:var(--muted)">Montageplaat is voorbereid. De vermogenscomponenten zijn geplaatst; bedrading van de regelcomponenten start volgens planning.</p><div class="tag">Verwachte FAT: 18 september 2026</div></div>
              <div class="portal-card"><h3>Documenten</h3><div class="doc-row"><span>Elektrisch schema v0.3</span><button class="btn btn-soft btn-small" onclick="toast('Demo: document geopend')">Open</button></div><div class="doc-row"><span>Kastindeling v0.2</span><button class="btn btn-soft btn-small" onclick="toast('Demo: document geopend')">Open</button></div><div class="doc-row"><span>Materiaallijst v1.0</span><button class="btn btn-soft btn-small" onclick="toast('Demo: document geopend')">Open</button></div><div class="doc-row"><span>Warmteberekening</span><button class="btn btn-soft btn-small" onclick="toast('Demo: document geopend')">Open</button></div></div>
            </div>
            <div class="stack">
              <div class="portal-card"><h3>Goedkeuringen</h3><div class="approval"><div class="approval-item"><strong>Elektrisch schema</strong><br><span class="tag green">Goedgekeurd</span></div><div class="approval-item"><strong>Kastindeling</strong><br><span class="tag orange">Opmerking verwerkt</span></div><div class="approval-item"><strong>FAT-protocol</strong><br><span class="tag">Nog te beoordelen</span></div></div></div>
              <div class="portal-card"><h3>Projectgegevens</h3><p><small>Contactpersoon</small><br><strong id="portalContact">Hugo de Heus</strong></p><p><small>Aantal kasten</small><br><strong id="portalCount">2</strong></p><p><small>Regelmerk</small><br><strong id="portalController">Priva</strong></p></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="toast" id="toast">Melding</div>

  <script>
    const $ = (s, p=document) => p.querySelector(s);
    const $$ = (s, p=document) => [...p.querySelectorAll(s)];
    document.getElementById('year').textContent = new Date().getFullYear();

    // Navigation
    const menuBtn = $('#menuBtn');
    const navLinks = $('#navLinks');
    menuBtn.addEventListener('click', () => {
      const open = navLinks.classList.toggle('open');
      menuBtn.setAttribute('aria-expanded', open);
      menuBtn.textContent = open ? '×' : '☰';
    });
    $$('#navLinks a').forEach(a => a.addEventListener('click', () => { navLinks.classList.remove('open'); menuBtn.textContent='☰'; }));

    // Modal utilities
    function openModal(id) {
      $$('.modal').forEach(m => m.classList.remove('show'));
      const modal = document.getElementById(id);
      if (!modal) return;
      modal.classList.add('show');
      document.body.classList.add('modal-open');
      const focusable = modal.querySelector('button, input, select, textarea');
      setTimeout(() => focusable?.focus(), 50);
    }
    function closeModal(modal) {
      modal.classList.remove('show');
      if (!document.querySelector('.modal.show')) document.body.classList.remove('modal-open');
    }
    $$('[data-open]').forEach(el => el.addEventListener('click', () => openModal(el.dataset.open)));
    $$('[data-close]').forEach(el => el.addEventListener('click', () => closeModal(el.closest('.modal'))));
    document.addEventListener('keydown', e => { if (e.key === 'Escape') $$('.modal.show').forEach(closeModal); });

    // Toast
    let toastTimer;
    function toast(message) {
      const el = $('#toast'); el.textContent = message; el.classList.add('show');
      clearTimeout(toastTimer); toastTimer = setTimeout(() => el.classList.remove('show'), 2600);
    }
    window.toast = toast;
    function demoArticle(e) { e.preventDefault(); toast('Kennisartikel is in deze demo nog niet uitgewerkt.'); }
    window.demoArticle = demoArticle;

    // Wizard
    const form = $('#requestForm');
    const pages = $$('.form-page', form);
    const stepEls = $$('.wizard-step');
    const prevBtn = $('#prevBtn');
    const nextBtn = $('#nextBtn');
    const actions = $('#wizardActions');
    let page = 1;
    let selectedFiles = [];
    let lastRequest = null;

    function showPage(n) {
      page = n;
      pages.forEach(p => p.classList.toggle('active', Number(p.dataset.page) === page));
      stepEls.forEach((s, i) => {
        s.classList.toggle('active', i === page - 1);
        s.classList.toggle('done', i < page - 1);
      });
      prevBtn.style.visibility = page === 1 ? 'hidden' : 'visible';
      nextBtn.textContent = page === 5 ? 'Aanvraag opslaan' : 'Volgende';
      actions.style.display = page === 6 ? 'none' : 'flex';
      if (page === 5) buildSummary();
    }

    function validatePage(n) {
      const active = pages.find(p => Number(p.dataset.page) === n);
      const required = $$('[required]', active);
      for (const field of required) {
        if (!field.checkValidity()) { field.reportValidity(); return false; }
      }
      return true;
    }

    prevBtn.addEventListener('click', () => { if (page > 1) showPage(page - 1); });
    nextBtn.addEventListener('click', () => {
      if (!validatePage(page)) return;
      if (page < 5) showPage(page + 1);
      else saveRequest();
    });

    $('#files').addEventListener('change', e => {
      selectedFiles = [...e.target.files];
      renderFiles();
    });
    function renderFiles() {
      const list = $('#fileList');
      list.innerHTML = selectedFiles.length ? selectedFiles.map((f,i) => `<div class="file-pill"><span>${escapeHtml(f.name)} <small>(${formatBytes(f.size)})</small></span><button type="button" class="btn btn-small btn-soft" onclick="removeFile(${i})">Verwijder</button></div>`).join('') : '<div style="color:var(--muted);text-align:center">Nog geen bestanden gekozen.</div>';
    }
    function removeFile(i) { selectedFiles.splice(i,1); renderFiles(); }
    window.removeFile = removeFile;
    function formatBytes(bytes) { if (!bytes) return '0 B'; const k=1024, sizes=['B','KB','MB','GB']; const i=Math.floor(Math.log(bytes)/Math.log(k)); return `${(bytes/Math.pow(k,i)).toFixed(i?1:0)} ${sizes[i]}`; }
    function escapeHtml(v='') { return String(v).replace(/[&<>'"]/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;',"'":'&#39;','"':'&quot;'}[c])); }

    function formDataObject() {
      const fd = new FormData(form);
      const obj = {};
      for (const [k,v] of fd.entries()) {
        if (k === 'files') continue;
        if (obj[k]) obj[k] = Array.isArray(obj[k]) ? [...obj[k],v] : [obj[k],v]; else obj[k] = v;
      }
      obj.services = fd.getAll('services');
      obj.files = selectedFiles.map(f => ({name:f.name,size:f.size,type:f.type}));
      return obj;
    }
    function buildSummary() {
      const d = formDataObject();
      $('#requestSummary').innerHTML = `<div class="summary-grid">
        <div class="summary-item"><small>Bedrijf</small><strong>${escapeHtml(d.company || '—')}</strong></div>
        <div class="summary-item"><small>Contactpersoon</small><strong>${escapeHtml(d.contact || '—')}</strong></div>
        <div class="summary-item"><small>Project</small><strong>${escapeHtml(d.projectName || '—')}</strong></div>
        <div class="summary-item"><small>Type project</small><strong>${escapeHtml(d.projectType || '—')}</strong></div>
        <div class="summary-item"><small>Aantal kasten</small><strong>${escapeHtml(d.cabinetCount || '—')}</strong></div>
        <div class="summary-item"><small>Installatie</small><strong>${escapeHtml(d.application || '—')}</strong></div>
        <div class="summary-item"><small>Regelmerk</small><strong>${escapeHtml(d.controller || 'Nog te bepalen')}</strong></div>
        <div class="summary-item"><small>I/O-punten</small><strong>${escapeHtml(d.ioCount || 'Nog te bepalen')}</strong></div>
        <div class="summary-item" style="grid-column:1/-1"><small>Werkzaamheden</small><strong>${(d.services || []).map(escapeHtml).join(', ') || '—'}</strong></div>
        <div class="summary-item" style="grid-column:1/-1"><small>Bestanden</small><strong>${selectedFiles.length ? selectedFiles.map(f=>escapeHtml(f.name)).join(', ') : 'Geen bestanden toegevoegd'}</strong></div>
      </div>`;
    }
    function saveRequest() {
      if (!$('#consent').checked) { $('#consent').reportValidity(); return; }
      const data = formDataObject();
      const no = `RK-${new Date().getFullYear()}-${String(Math.floor(Math.random()*9000)+1000)}`;
      data.requestNumber = no;
      data.createdAt = new Date().toISOString();
      lastRequest = data;
      try { localStorage.setItem('regelkastenDemoRequest', JSON.stringify(data)); } catch (e) { /* Opslag kan bij lokale bestanden door de browser zijn geblokkeerd. */ }
      $('#requestNumber').textContent = no;
      updatePortal(data);
      showPage(6);
      toast('Aanvraag lokaal opgeslagen');
    }
    function updatePortal(d) {
      if (!d) return;
      $('#portalProjectName').textContent = `${d.projectName || 'Nieuw project'} — ${d.application || 'Regelkast'}`;
      $('#portalRequestNo').textContent = `Aanvraag ${d.requestNumber || ''}`;
      $('#portalContact').textContent = d.contact || 'Nog te bepalen';
      $('#portalCount').textContent = d.cabinetCount || '1';
      $('#portalController').textContent = d.controller || 'Nog te bepalen';
    }
    $('#downloadRequest').addEventListener('click', () => {
      let stored = null; try { stored = JSON.parse(localStorage.getItem('regelkastenDemoRequest') || 'null'); } catch (e) {}
      const data = lastRequest || stored;
      if (!data) return toast('Geen aanvraag gevonden');
      const lines = [
        'REGELKASTEN.NL — AANVRAAGOVERZICHT',
        '====================================',
        `Aanvraagnummer: ${data.requestNumber}`,
        `Aangemaakt: ${new Date(data.createdAt).toLocaleString('nl-NL')}`,
        '',
        `Bedrijf: ${data.company || ''}`,
        `Contactpersoon: ${data.contact || ''}`,
        `E-mail: ${data.email || ''}`,
        `Telefoon: ${data.phone || ''}`,
        '',
        `Project: ${data.projectName || ''}`,
        `Locatie: ${data.location || ''}`,
        `Type: ${data.projectType || ''}`,
        `Gewenste leverdatum: ${data.delivery || ''}`,
        '',
        `Werkzaamheden: ${(data.services || []).join(', ')}`,
        `Aantal regelkasten: ${data.cabinetCount || ''}`,
        `Installatie: ${data.application || ''}`,
        `Voeding: ${data.voltage || ''}`,
        `I/O-punten: ${data.ioCount || ''}`,
        `Regelmerk: ${data.controller || ''}`,
        `Kastmerk: ${data.cabinetBrand || ''}`,
        `Opstelling: ${data.placement || ''}`,
        `IP-klasse: ${data.ipClass || ''}`,
        `Omgevingstemperatuur: ${data.ambient || ''} °C`,
        `Vrije ruimte: ${data.freeSpace || ''}`,
        '',
        `Bestanden: ${(data.files || []).map(f=>f.name).join(', ') || 'Geen'}`,
        '',
        `Scope-opmerkingen: ${data.scopeNotes || ''}`,
        `Technische opmerkingen: ${data.technicalNotes || ''}`,
        `Opmerkingen bestanden: ${data.fileNotes || ''}`,
        '',
        'Dit bestand is gegenereerd met de offline demonstratie van Regelkasten.nl.'
      ];
      const blob = new Blob([lines.join('\n')], {type:'text/plain;charset=utf-8'});
      const url = URL.createObjectURL(blob); const a=document.createElement('a'); a.href=url; a.download=`${data.requestNumber}-aanvraag.txt`; a.click(); URL.revokeObjectURL(url);
    });

    // Restore saved demo request
    try { const saved = JSON.parse(localStorage.getItem('regelkastenDemoRequest') || 'null'); if (saved) { lastRequest=saved; updatePortal(saved); } } catch(e) {}
    showPage(1); renderFiles();
  </script>
</body>
</html>
