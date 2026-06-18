<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>FORM BY DANA — ליווי כושר ותזונה אונליין לנשים</title>
<meta name="description" content="ליווי אונליין אישי לנשים — מבוסס מדע, בעברית, מותאם לחיים שלך. בלי הרעבות, בלי טרנדים. מחזור ראשון, מקומות מוגבלים.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Heebo:wght@400;500;700;800;900&family=Assistant:wght@300;400;500;600;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root {
    --ink: #16120D;
    --ink-2: #1E1812;
    --ink-3: #271F16;
    --bone: #F6F1E8;
    --sand: #ECE3D3;
    --line-warm: #D9CDB7;
    --line-dark: rgba(246,241,232,0.10);
    --ember: #FF5A1F;
    --ember-deep: #D6420A;
    --clay: #7C2D12;
    --cream-text: #F6F1E8;
    --muted-dark: #A8997F;
    --ink-text: #1A140D;
    --muted-light: #6E6048;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }

  body {
    background: var(--ink);
    color: var(--cream-text);
    font-family: 'Assistant', sans-serif;
    font-weight: 400;
    line-height: 1.7;
    overflow-x: hidden;
    direction: rtl;
    -webkit-font-smoothing: antialiased;
  }

  ::selection { background: var(--ember); color: #fff; }

  a { text-decoration: none; color: inherit; }

  /* ── shared layout ── */
  .wrap { max-width: 1180px; margin: 0 auto; padding: 0 2rem; }
  .band { padding: 6.5rem 0; }
  .band-dark { background: var(--ink); }
  .band-darker { background: #100D09; }
  .band-light { background: var(--bone); color: var(--ink-text); }

  .eyebrow {
    display: flex; align-items: center; gap: 0.85rem;
    flex-direction: row-reverse; justify-content: flex-end;
    font-size: 0.78rem; font-weight: 600; letter-spacing: 0.04em;
    color: var(--ember);
    margin-bottom: 1.4rem;
  }
  .eyebrow::after {
    content: ''; display: block; width: 2.2rem; height: 2px;
    background: var(--ember); border-radius: 2px; flex-shrink: 0;
  }
  .band-light .eyebrow { color: var(--ember-deep); }

  h2.display {
    font-family: 'Heebo', sans-serif;
    font-weight: 900;
    font-size: clamp(2rem, 4.6vw, 3.5rem);
    line-height: 1.05;
    letter-spacing: -0.01em;
    margin-bottom: 1.3rem;
    text-align: right;
  }
  h2.display em { font-style: normal; color: var(--ember); }

  .lead {
    font-size: 1.08rem; line-height: 1.85;
    color: var(--muted-dark); max-width: 600px;
    text-align: right;
  }
  .band-light .lead { color: var(--muted-light); }

  /* ── buttons ── */
  .btn {
    display: inline-flex; align-items: center; gap: 0.6rem;
    font-family: 'Heebo', sans-serif; font-weight: 800;
    font-size: 1rem; letter-spacing: 0.01em;
    padding: 1.05rem 2.1rem; border-radius: 4px; border: none;
    cursor: pointer; transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
    line-height: 1;
  }
  .btn-fill {
    background: var(--ember); color: #fff;
    box-shadow: 0 8px 24px -8px rgba(255,90,31,0.6);
  }
  .btn-fill:hover { background: var(--ember-deep); transform: translateY(-2px); box-shadow: 0 14px 30px -10px rgba(255,90,31,0.65); }
  .btn-ghost {
    background: transparent; color: var(--cream-text);
    border-bottom: 2px solid rgba(246,241,232,0.25); border-radius: 0;
    padding: 1rem 0; font-weight: 600;
  }
  .band-light .btn-ghost { color: var(--ink-text); border-bottom-color: rgba(26,20,13,0.2); }
  .btn-ghost:hover { color: var(--ember); border-bottom-color: var(--ember); }
  .btn-ghost .ar { transition: transform 0.2s ease; }
  .btn-ghost:hover .ar { transform: translateX(-5px); }

  /* ── NAV ── */
  nav {
    position: fixed; inset: 0 0 auto 0; z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    padding: 1.1rem 2rem;
    background: rgba(22,18,13,0.6);
    backdrop-filter: blur(14px);
    border-bottom: 1px solid var(--line-dark);
    transition: background 0.3s ease, padding 0.3s ease;
  }
  nav.scrolled { background: rgba(16,13,9,0.95); padding: 0.8rem 2rem; }
  .brand {
    font-family: 'Space Mono', monospace; font-weight: 700;
    font-size: 0.95rem; letter-spacing: 0.06em; color: var(--cream-text);
  }
  .brand b { color: var(--ember); }
  .nav-links { display: flex; gap: 2rem; align-items: center; flex-direction: row-reverse; }
  .nav-links a {
    font-size: 0.92rem; font-weight: 500; color: rgba(246,241,232,0.7);
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--ember); }
  .nav-links .nav-btn {
    background: var(--ember); color: #fff; font-weight: 700;
    padding: 0.55rem 1.2rem; border-radius: 4px;
  }
  .nav-links .nav-btn:hover { background: var(--ember-deep); color: #fff; }
  .nav-toggle { display: none; }

  /* ── HERO ── */
  .hero {
    position: relative; min-height: 100vh;
    display: flex; align-items: center;
    padding: 9rem 0 5rem;
    overflow: hidden;
  }
  .hero-bg {
    position: absolute; inset: 0; z-index: 0;
    background:
      radial-gradient(120% 90% at 85% 12%, rgba(255,90,31,0.16) 0%, transparent 45%),
      radial-gradient(90% 70% at 5% 95%, rgba(124,45,18,0.30) 0%, transparent 50%),
      var(--ink);
  }
  .hero-grid {
    position: absolute; inset: 0; z-index: 0; opacity: 0.5;
    background-image:
      linear-gradient(rgba(255,90,31,0.05) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255,90,31,0.05) 1px, transparent 1px);
    background-size: 64px 64px;
    -webkit-mask-image: radial-gradient(circle at 80% 20%, #000 0%, transparent 70%);
            mask-image: radial-gradient(circle at 80% 20%, #000 0%, transparent 70%);
  }
  .ghost-word {
    position: absolute; left: -4%; bottom: -6%; z-index: 0;
    font-family: 'Heebo', sans-serif; font-weight: 900;
    font-size: clamp(11rem, 30vw, 28rem); line-height: 0.8;
    color: transparent; -webkit-text-stroke: 1.5px rgba(255,90,31,0.10);
    pointer-events: none; user-select: none; letter-spacing: -0.02em;
  }
  .hero-inner { position: relative; z-index: 2; max-width: 760px; }

  .scarcity-tag {
    display: inline-flex; align-items: center; gap: 0.6rem;
    flex-direction: row-reverse;
    background: rgba(255,90,31,0.12); border: 1px solid rgba(255,90,31,0.35);
    color: var(--ember); font-weight: 600; font-size: 0.82rem;
    padding: 0.45rem 0.95rem; border-radius: 100px; margin-bottom: 1.8rem;
  }
  .scarcity-tag .dot {
    width: 7px; height: 7px; border-radius: 50%; background: var(--ember);
    box-shadow: 0 0 0 0 rgba(255,90,31,0.6); animation: pulse 2.2s infinite;
  }
  .scarcity-tag .mono { font-family: 'Space Mono', monospace; font-weight: 700; }
  @keyframes pulse {
    0% { box-shadow: 0 0 0 0 rgba(255,90,31,0.55); }
    70% { box-shadow: 0 0 0 9px rgba(255,90,31,0); }
    100% { box-shadow: 0 0 0 0 rgba(255,90,31,0); }
  }

  .hero h1 {
    font-family: 'Heebo', sans-serif; font-weight: 900;
    font-size: clamp(2.6rem, 6.4vw, 5.4rem); line-height: 1.0;
    letter-spacing: -0.02em; margin-bottom: 1.6rem; text-align: right;
  }
  .hero h1 em { font-style: normal; color: var(--ember); display: inline-block; }
  .hero-sub {
    font-size: 1.18rem; line-height: 1.8; color: rgba(246,241,232,0.72);
    max-width: 560px; margin-bottom: 2.4rem; text-align: right;
  }
  .hero-cta { display: flex; align-items: center; gap: 1.6rem; flex-wrap: wrap; }
  .hero-assure {
    margin-top: 1.6rem; font-size: 0.88rem; color: var(--muted-dark);
    display: flex; gap: 0.9rem; flex-wrap: wrap; flex-direction: row-reverse;
    justify-content: flex-end;
  }
  .hero-assure span { display: flex; align-items: center; gap: 0.4rem; flex-direction: row-reverse; }
  .hero-assure .tick { color: var(--ember); font-weight: 800; }

  /* ── CONTRAST / WHY ── */
  .why-grid {
    display: grid; grid-template-columns: 1.1fr 0.9fr; gap: 4rem; align-items: center;
  }
  .vs-list { display: flex; flex-direction: column; gap: 1rem; margin-top: 0.5rem; }
  .vs-row {
    display: grid; grid-template-columns: 1fr 1fr; gap: 1rem;
  }
  .vs-cell {
    border-radius: 8px; padding: 1.05rem 1.2rem; font-weight: 600; font-size: 0.97rem;
    display: flex; align-items: center; gap: 0.7rem; flex-direction: row-reverse;
    text-align: right;
  }
  .vs-no {
    background: #fff; border: 1px solid var(--line-warm); color: var(--muted-light);
    text-decoration: line-through; text-decoration-color: rgba(110,96,72,0.4);
  }
  .vs-yes {
    background: var(--ink); color: var(--cream-text);
  }
  .vs-yes .ic { color: var(--ember); font-weight: 800; flex-shrink: 0; }
  .vs-no .ic { color: #C9B79A; flex-shrink: 0; }

  /* ── OFFER ── */
  .offer-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; align-items: start; }
  .includes { list-style: none; margin-top: 1.6rem; }
  .includes li {
    display: flex; align-items: flex-start; gap: 0.85rem; flex-direction: row-reverse;
    padding: 0.85rem 0; border-bottom: 1px solid var(--line-dark);
    font-size: 1.02rem; color: rgba(246,241,232,0.88); text-align: right;
  }
  .includes li .chk {
    flex-shrink: 0; width: 22px; height: 22px; border-radius: 50%;
    background: rgba(255,90,31,0.14); color: var(--ember);
    display: grid; place-items: center; font-size: 0.7rem; font-weight: 800;
    margin-top: 0.25rem;
  }
  .steps { display: flex; flex-direction: column; gap: 1.1rem; }
  .step {
    display: flex; gap: 1.2rem; flex-direction: row-reverse; align-items: flex-start;
    background: var(--ink-2); border: 1px solid var(--line-dark);
    border-radius: 10px; padding: 1.4rem 1.5rem; transition: border-color 0.25s, transform 0.25s;
  }
  .step:hover { border-color: rgba(255,90,31,0.4); transform: translateX(-4px); }
  .step-num {
    font-family: 'Space Mono', monospace; font-weight: 700; font-size: 1.1rem;
    color: var(--ember); flex-shrink: 0; padding-top: 0.1rem;
  }
  .step h4 { font-family: 'Heebo'; font-weight: 800; font-size: 1.1rem; margin-bottom: 0.3rem; text-align: right; }
  .step p { font-size: 0.95rem; color: var(--muted-dark); text-align: right; line-height: 1.6; }
  .offer-cta { margin-top: 2.2rem; }

  /* ── ABOUT ── */
  .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 4.5rem; align-items: center; }
  .about-text p { color: var(--muted-light); font-size: 1.04rem; line-height: 1.9; margin-bottom: 1.15rem; text-align: right; }
  .about-text p strong { color: var(--ink-text); font-weight: 700; }
  .about-card {
    background: var(--ink); color: var(--cream-text); border-radius: 14px;
    padding: 2.6rem; position: relative; overflow: hidden;
  }
  .about-card::before {
    content: ''; position: absolute; inset: 0;
    background: radial-gradient(80% 60% at 90% 0%, rgba(255,90,31,0.18), transparent 55%);
  }
  .about-quote {
    position: relative; font-family: 'Heebo'; font-weight: 700;
    font-size: 1.3rem; line-height: 1.6; margin-bottom: 1.4rem; text-align: right;
  }
  .about-quote .mk { color: var(--ember); }
  .about-sign { position: relative; font-size: 0.85rem; color: var(--muted-dark); font-weight: 600; letter-spacing: 0.04em; }
  .chips { position: relative; display: flex; flex-wrap: wrap; gap: 0.6rem; margin-top: 2rem; }
  .chip {
    font-size: 0.82rem; font-weight: 600; padding: 0.45rem 0.9rem; border-radius: 100px;
    background: rgba(255,90,31,0.1); border: 1px solid rgba(255,90,31,0.28); color: var(--ember);
  }

  /* ── COMMITMENT ── */
  .commit-grid { display: grid; grid-template-columns: repeat(4,1fr); gap: 1.2rem; margin-top: 1rem; }
  .commit-card {
    background: var(--ink-2); border: 1px solid var(--line-dark); border-radius: 12px;
    padding: 1.8rem 1.5rem; transition: border-color 0.25s, transform 0.25s; text-align: right;
  }
  .commit-card:hover { border-color: rgba(255,90,31,0.4); transform: translateY(-4px); }
  .commit-card .ci {
    width: 44px; height: 44px; border-radius: 10px; background: rgba(255,90,31,0.12);
    display: grid; place-items: center; margin-bottom: 1.1rem;
  }
  .commit-card .ci svg { width: 22px; height: 22px; stroke: var(--ember); fill: none; stroke-width: 2; }
  .commit-card h4 { font-family: 'Heebo'; font-weight: 800; font-size: 1.05rem; margin-bottom: 0.4rem; }
  .commit-card p { font-size: 0.92rem; color: var(--muted-dark); line-height: 1.6; }
  .commit-note {
    margin-top: 2.6rem; text-align: center; font-size: 1.05rem; color: rgba(246,241,232,0.8);
  }
  .commit-note b { color: var(--ember); }

  /* ── FAQ ── */
  .faq-list { max-width: 860px; margin: 1rem auto 0; }
  .faq-item { border-bottom: 1px solid var(--line-warm); }
  .faq-q {
    width: 100%; background: none; border: none; cursor: pointer;
    display: flex; align-items: center; justify-content: space-between; gap: 1rem;
    flex-direction: row-reverse; padding: 1.4rem 0; text-align: right;
    font-family: 'Heebo'; font-weight: 700; font-size: 1.08rem; color: var(--ink-text);
  }
  .faq-q .pm {
    flex-shrink: 0; width: 30px; height: 30px; border-radius: 50%;
    border: 1.5px solid var(--line-warm); display: grid; place-items: center;
    color: var(--ember-deep); font-size: 1.2rem; transition: transform 0.25s, background 0.25s, border-color 0.25s;
  }
  .faq-item.open .faq-q .pm { transform: rotate(45deg); background: var(--ember); color: #fff; border-color: var(--ember); }
  .faq-a {
    max-height: 0; overflow: hidden; transition: max-height 0.3s ease;
    color: var(--muted-light); font-size: 1rem; line-height: 1.8; text-align: right;
  }
  .faq-a-inner { padding: 0 0 1.4rem; }

  /* ── CONTACT ── */
  .contact-grid { display: grid; grid-template-columns: 0.95fr 1.05fr; gap: 4rem; align-items: start; }
  .contact-left .lead { margin-bottom: 1.6rem; }
  .info-row { display: flex; gap: 0.9rem; flex-direction: row-reverse; align-items: baseline; padding: 0.7rem 0; }
  .info-row .k { font-size: 0.8rem; font-weight: 700; color: var(--ember); min-width: 5.5rem; text-align: right; letter-spacing: 0.03em; }
  .info-row .v { font-size: 0.98rem; color: rgba(246,241,232,0.8); }
  .assure-box {
    margin-top: 1.8rem; background: var(--ink-2); border: 1px solid rgba(255,90,31,0.25);
    border-radius: 10px; padding: 1.2rem 1.4rem; font-size: 0.95rem; color: rgba(246,241,232,0.85);
    line-height: 1.6;
  }
  .assure-box b { color: var(--ember); }

  .form-card {
    background: var(--bone); color: var(--ink-text); border-radius: 14px; padding: 2.3rem;
  }
  .form-card h3 { font-family: 'Heebo'; font-weight: 900; font-size: 1.5rem; margin-bottom: 0.4rem; }
  .form-card .fc-sub { font-size: 0.95rem; color: var(--muted-light); margin-bottom: 1.6rem; }
  .fg { display: flex; flex-direction: column; gap: 0.4rem; margin-bottom: 1rem; }
  .fg label { font-size: 0.8rem; font-weight: 700; color: var(--muted-light); letter-spacing: 0.02em; }
  .fg input, .fg select, .fg textarea {
    background: #fff; border: 1.5px solid var(--line-warm); border-radius: 7px;
    padding: 0.8rem 0.95rem; font-family: 'Assistant'; font-size: 0.98rem; color: var(--ink-text);
    outline: none; transition: border-color 0.2s, box-shadow 0.2s; direction: rtl; text-align: right;
    -webkit-appearance: none; appearance: none;
  }
  .fg input:focus, .fg select:focus, .fg textarea:focus {
    border-color: var(--ember); box-shadow: 0 0 0 3px rgba(255,90,31,0.15);
  }
  .fg textarea { resize: vertical; min-height: 96px; }
  .fg-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
  .form-submit {
    width: 100%; background: var(--ember); color: #fff; border: none; border-radius: 7px;
    padding: 1.05rem; font-family: 'Heebo'; font-weight: 800; font-size: 1.05rem; cursor: pointer;
    transition: background 0.2s, transform 0.2s; margin-top: 0.4rem;
  }
  .form-submit:hover { background: var(--ember-deep); transform: translateY(-2px); }
  .form-fine { font-size: 0.82rem; color: var(--muted-light); margin-top: 0.9rem; text-align: center; line-height: 1.6; }

  /* ── FOOTER ── */
  footer {
    background: #100D09; border-top: 1px solid var(--line-dark);
    padding: 2.4rem 0;
  }
  .foot-inner { display: flex; align-items: center; justify-content: space-between; gap: 1.5rem; flex-wrap: wrap; }
  .foot-links { display: flex; gap: 1.6rem; flex-direction: row-reverse; }
  .foot-links a { font-size: 0.88rem; color: var(--muted-dark); transition: color 0.2s; }
  .foot-links a:hover { color: var(--ember); }
  .foot-copy { font-size: 0.78rem; color: rgba(168,153,127,0.55); }

  /* ── reveal anim ── */
  .reveal { opacity: 0; transform: translateY(26px); transition: opacity 0.7s ease, transform 0.7s ease; }
  .reveal.in { opacity: 1; transform: none; }
  .rd1 { transition-delay: 0.08s; } .rd2 { transition-delay: 0.16s; } .rd3 { transition-delay: 0.24s; } .rd4 { transition-delay: 0.32s; }

  @keyframes fadeUp { from { opacity: 0; transform: translateY(28px); } to { opacity: 1; transform: none; } }
  .hero-inner > * { animation: fadeUp 0.8s ease both; }
  .hero-inner > *:nth-child(1) { animation-delay: 0.05s; }
  .hero-inner > *:nth-child(2) { animation-delay: 0.18s; }
  .hero-inner > *:nth-child(3) { animation-delay: 0.30s; }
  .hero-inner > *:nth-child(4) { animation-delay: 0.42s; }
  .hero-inner > *:nth-child(5) { animation-delay: 0.54s; }

  /* ── MOBILE ── */
  @media (max-width: 900px) {
    .wrap { padding: 0 1.3rem; }
    .band { padding: 4.5rem 0; }
    nav { padding: 1rem 1.3rem; }
    .nav-links {
      position: fixed; inset: 0 0 0 30%; flex-direction: column; justify-content: center;
      gap: 1.6rem; background: rgba(16,13,9,0.98); backdrop-filter: blur(10px);
      transform: translateX(100%); transition: transform 0.3s ease; padding: 2rem;
    }
    .nav-links.open { transform: translateX(0); }
    .nav-links a { font-size: 1.1rem; }
    .nav-toggle {
      display: flex; flex-direction: column; gap: 5px; background: none; border: none;
      cursor: pointer; z-index: 110; padding: 4px;
    }
    .nav-toggle span { width: 24px; height: 2px; background: var(--cream-text); border-radius: 2px; transition: 0.25s; }
    .nav-toggle.x span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
    .nav-toggle.x span:nth-child(2) { opacity: 0; }
    .nav-toggle.x span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }
    .hero { padding: 7.5rem 0 4rem; min-height: auto; }
    .why-grid, .offer-grid, .about-grid, .contact-grid { grid-template-columns: 1fr; gap: 2.6rem; }
    .commit-grid { grid-template-columns: 1fr 1fr; }
    .fg-row { grid-template-columns: 1fr; }
    .vs-row { grid-template-columns: 1fr; }
    .vs-no { display: none; }
    .foot-inner { flex-direction: column; text-align: center; }
    .hero-assure { font-size: 0.82rem; }
  }
  @media (max-width: 480px) {
    .commit-grid { grid-template-columns: 1fr; }
  }

  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { animation: none !important; transition: none !important; }
    .reveal { opacity: 1; transform: none; }
    html { scroll-behavior: auto; }
  }

  :focus-visible { outline: 3px solid var(--ember); outline-offset: 3px; border-radius: 3px; }
</style>
</head>
<body>

<!-- NAV -->
<nav id="nav">
  <span class="brand">FORM <b>BY</b> DANA</span>
  <div class="nav-links" id="navLinks">
    <a href="#why">למה</a>
    <a href="#offer">מה מקבלים</a>
    <a href="#about">עליי</a>
    <a href="#faq">שאלות</a>
    <a href="#contact" class="nav-btn">לשיחת היכרות</a>
  </div>
  <button class="nav-toggle" id="navToggle" aria-label="תפריט">
    <span></span><span></span><span></span>
  </button>
</nav>

<!-- HERO -->
<header class="hero">
  <div class="hero-bg"></div>
  <div class="hero-grid"></div>
  <div class="ghost-word">FORM</div>
  <div class="wrap">
    <div class="hero-inner">
      <span class="scarcity-tag"><span class="dot"></span> מחזור ראשון · <span class="mono">מקומות מוגבלים</span></span>
      <h1>מספיק עם הדיאטות הקיצוניות.<br>בואי נבנה גוף ש<em>נשאר</em>.</h1>
      <p class="hero-sub">ליווי אונליין אישי לנשים — מבוסס מדע, בעברית, ומותאם בדיוק לחיים שלך. בלי הרעבות, בלי טרנדים, בלי הבטחות באוויר. רק תוכנית ברורה ומישהי שנמצאת איתך כל הדרך.</p>
      <div class="hero-cta">
        <a href="#contact" class="btn btn-fill">לשיחת היכרות חינם</a>
        <a href="#offer" class="btn btn-ghost">איך זה עובד <span class="ar">←</span></a>
      </div>
      <div class="hero-assure">
        <span><span class="tick">✓</span> שיחה ראשונה ללא עלות</span>
        <span><span class="tick">✓</span> בלי התחייבות</span>
        <span><span class="tick">✓</span> בלי חוזה</span>
      </div>
    </div>
  </div>
</header>

<!-- WHY -->
<section class="band band-light" id="why">
  <div class="wrap">
    <div class="why-grid">
      <div class="reveal">
        <div class="eyebrow">למה רוב הדיאטות נכשלות</div>
        <h2 class="display">בזבזת מספיק כסף על <em>״תוכניות קסם״</em>.</h2>
        <p class="lead">רוב התוכניות נכשלות לא כי לא השקעת — אלא כי הן קיצוניות, גנריות ולא בנויות סביב החיים האמיתיים שלך. אחרי שבועיים של רעב חוזרים לאיפה שהתחלנו, והתסכול נשאר. אני עובדת אחרת: לאט, מדויק, ולפי מה שאפשר באמת לקיים.</p>
      </div>
      <div class="vs-list reveal rd1">
        <div class="vs-row">
          <div class="vs-cell vs-no"><span class="ic">✕</span> דיאטות רעב</div>
          <div class="vs-cell vs-yes"><span class="ic">✓</span> אכילה מאוזנת</div>
        </div>
        <div class="vs-row">
          <div class="vs-cell vs-no"><span class="ic">✕</span> תוכנית גנרית</div>
          <div class="vs-cell vs-yes"><span class="ic">✓</span> מותאם רק לך</div>
        </div>
        <div class="vs-row">
          <div class="vs-cell vs-no"><span class="ic">✕</span> הבטחות בן־לילה</div>
          <div class="vs-cell vs-yes"><span class="ic">✓</span> תהליך הדרגתי</div>
        </div>
        <div class="vs-row">
          <div class="vs-cell vs-no"><span class="ic">✕</span> מתחילות לבד</div>
          <div class="vs-cell vs-yes"><span class="ic">✓</span> ליווי צמוד</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- OFFER -->
<section class="band band-dark" id="offer">
  <div class="wrap">
    <div class="offer-grid">
      <div class="reveal">
        <div class="eyebrow">מה את מקבלת</div>
        <h2 class="display">ליווי אמיתי,<br>לא <em>PDF גנרי</em>.</h2>
        <p class="lead">לא קובץ אחד שנשלח אלייך ונעלם. תוכנית חיה שמשתנה איתך, עם מישהי שעוברת על מה שעשית בכל שבוע.</p>
        <ul class="includes">
          <li><span class="chk">✓</span> תוכנית אימון מותאמת אישית — לחדר כושר או לבית</li>
          <li><span class="chk">✓</span> הכוונה תזונתית לפי המטרה (בלי תפריטי רעב)</li>
          <li><span class="chk">✓</span> מעקב שבועי ומשוב אישי על ההתקדמות</li>
          <li><span class="chk">✓</span> בדיקת טכניקה לפי סרטונים שאת שולחת</li>
          <li><span class="chk">✓</span> זמינות בוואטסאפ לשאלות לאורך הדרך</li>
          <li><span class="chk">✓</span> התאמות שוטפות — כי החיים משתנים</li>
        </ul>
      </div>
      <div class="reveal rd1">
        <div class="eyebrow">איך מתחילות</div>
        <div class="steps">
          <div class="step">
            <span class="step-num">01</span>
            <div>
              <h4>משאירה פרטים</h4>
              <p>ממלאת את הטופס למטה — לוקח דקה, בלי שום התחייבות.</p>
            </div>
          </div>
          <div class="step">
            <span class="step-num">02</span>
            <div>
              <h4>שיחת היכרות + שאלון</h4>
              <p>נדבר על המטרות, הזמינות ונקודת ההתחלה שלך, ונראה אם זה מתאים לשתינו.</p>
            </div>
          </div>
          <div class="step">
            <span class="step-num">03</span>
            <div>
              <h4>מקבלת תוכנית ומתחילות</h4>
              <p>אני בונה לך תוכנית אישית, ויוצאות לדרך — עם ליווי בכל שלב.</p>
            </div>
          </div>
        </div>
        <div class="offer-cta">
          <a href="#contact" class="btn btn-fill">אני רוצה להתחיל</a>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section class="band band-light" id="about">
  <div class="wrap">
    <div class="about-grid">
      <div class="about-text reveal">
        <div class="eyebrow">אם עדיין לא הכרנו</div>
        <h2 class="display">נעים מאוד, אני <em>דנה</em>.</h2>
        <p>גם אני עברתי את כל הטעויות — דיאטות קיצוניות, ספירת קלוריות אובססיבית, והתחושה המתסכלת שאני עושה הכל ״נכון״ ושום דבר לא זז.</p>
        <p>מה ששינה לי את הכל היה להפסיק לנחש ולהתחיל <strong>ללמוד את זה ברצינות</strong> — איך הגוף באמת עובד, מה המחקר אומר על תזונה ואימון, ומה מתוך כל הרעש באמת משנה. משם זה הפך לדבר שאני הכי אוהבת.</p>
        <p>היום אני בונה את הליווי שאני בעצמי הייתי רוצה לקבל: מבוסס מדע, בלי קשקושים, בעברית ובגובה העיניים. <strong>אני בתחילת הדרך כמאמנת — וזו בדיוק הסיבה שתקבלי ממני יחס שמאמנת עם מאות לקוחות כבר לא יכולה לתת.</strong> מעט מקומות, הרבה תשומת לב, ומחיר הוגן של מי שבונה את השם שלה עכשיו.</p>
      </div>
      <div class="reveal rd1">
        <div class="about-card">
          <p class="about-quote"><span class="mk">״</span>אני לא מבטיחה לך קסמים. אני מבטיחה תוכנית שמבוססת על מה שבאמת עובד — והרבה תשומת לב אישית בדרך.<span class="mk">״</span></p>
          <div class="about-sign">— דנה הלטר־רוס</div>
          <div class="chips">
            <span class="chip">מבוסס מחקר</span>
            <span class="chip">מתאמנת בעצמי</span>
            <span class="chip">בגובה העיניים</span>
            <span class="chip">ליווי צמוד</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- COMMITMENT (honest trust — replaces invented testimonials) -->
<section class="band band-darker" id="commitment">
  <div class="wrap">
    <div class="reveal" style="text-align:center; max-width:640px; margin:0 auto 1rem;">
      <div class="eyebrow" style="justify-content:center;">ההבטחה שלי</div>
      <h2 class="display" style="text-align:center;">בלי סיכון <em>מצדך</em>.</h2>
    </div>
    <div class="commit-grid">
      <div class="commit-card reveal">
        <div class="ci"><svg viewBox="0 0 24 24"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg></div>
        <h4>שיחה ראשונה חינם</h4>
        <p>מכירות, שומעות, ומחליטות יחד אם זה מתאים. בלי לחץ.</p>
      </div>
      <div class="commit-card reveal rd1">
        <div class="ci"><svg viewBox="0 0 24 24"><path d="M18 6 6 18M6 6l12 12"/></svg></div>
        <h4>בלי חוזה</h4>
        <p>אין התחייבות לתקופה. אפשר לעצור מתי שרוצים.</p>
      </div>
      <div class="commit-card reveal rd2">
        <div class="ci"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg></div>
        <h4>תשובה מהירה</h4>
        <p>חוזרת אלייך תוך 24–48 שעות מרגע הפנייה.</p>
      </div>
      <div class="commit-card reveal rd3">
        <div class="ci"><svg viewBox="0 0 24 24"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg></div>
        <h4>מעט מקומות</h4>
        <p>מספר לקוחות מוגבל — כדי שכל אחת תקבל יחס אמיתי.</p>
      </div>
    </div>
    <p class="commit-note">את יכולה להיות מבין <b>הראשונות</b> שמצטרפות למחזור — ולהתחיל בתנאים של מי שנכנסה בהתחלה.</p>
  </div>

  <!--
    ════════════════════════════════════════════════════════════
    דנה — כאן מקום לביקורות אמיתיות.
    כשיהיו לך לקוחות אמיתיות עם משוב אמיתי, בקשי מהן רשות והוסיפי
    אותן כאן (שם פרטי + אות, מה השיגו, כמה זמן). אל תמציאי ביקורות —
    זה הדבר היחיד באתר שיכול לפגוע באמון ברגע שמישהי בודקת.
    ביקורת אמיתית אחת שווה יותר מעשר מומצאות.
    ════════════════════════════════════════════════════════════
  -->
</section>

<!-- FAQ -->
<section class="band band-light" id="faq">
  <div class="wrap">
    <div class="reveal" style="text-align:center; max-width:640px; margin:0 auto;">
      <div class="eyebrow" style="justify-content:center;">שאלות נפוצות</div>
      <h2 class="display" style="text-align:center;">תשובות, <em>בכנות</em>.</h2>
    </div>
    <div class="faq-list reveal rd1">
      <div class="faq-item">
        <button class="faq-q">צריך ניסיון קודם באימונים? <span class="pm">+</span></button>
        <div class="faq-a"><div class="faq-a-inner">בכלל לא. אני עובדת עם מתחילות לגמרי ועם נשים שכבר מתאמנות. התוכנית תמיד מתחילה מאיפה שאת נמצאת עכשיו — לא מאיפה ש״צריך״ להיות.</div></div>
      </div>
      <div class="faq-item">
        <button class="faq-q">הרמת משקולות תהפוך אותי ל״שרירית״? <span class="pm">+</span></button>
        <div class="faq-a"><div class="faq-a-inner">לא — זה מיתוס נפוץ. אצל נשים רמות הטסטוסטרון נמוכות, ובניית שריר היא תהליך איטי ומבוקר. אימוני כוח דווקא בונים גוף חזק, יציב ומחוטב — לא ״מנופח״.</div></div>
      </div>
      <div class="faq-item">
        <button class="faq-q">אני צריכה חדר כושר? <span class="pm">+</span></button>
        <div class="faq-a"><div class="faq-a-inner">לא בהכרח. אפשר לבנות תוכנית לבית עם ציוד מינימלי, או לחדר כושר מאובזר — לפי מה שיש לך גישה אליו ומה שנוח לך.</div></div>
      </div>
      <div class="faq-item">
        <button class="faq-q">כמה זמן בשבוע זה דורש? <span class="pm">+</span></button>
        <div class="faq-a"><div class="faq-a-inner">בונות את זה סביב הלו״ז שלך. לרוב 2–3 אימונים בשבוע מספיקים כדי להתקדם יפה. אני מתאימה את ההיקף למה שריאלי עבורך — לא להפך.</div></div>
      </div>
      <div class="faq-item">
        <button class="faq-q">למה אונליין ולא מאמנת פרונטלית? <span class="pm">+</span></button>
        <div class="faq-a"><div class="faq-a-inner">כי זה גמיש וזמין יותר — את מתאמנת מתי שנוח לך, בלי להיות תלויה בלו״ז של מישהי אחרת, ובמחיר נגיש בהרבה מאימון אישי. וחשוב מזה: את רוכשת כלים וידע שנשארים איתך גם אחרי.</div></div>
      </div>
      <div class="faq-item">
        <button class="faq-q">מה אם שבוע מסוים אני לא מצליחה להתאמן? <span class="pm">+</span></button>
        <div class="faq-a"><div class="faq-a-inner">החיים קורים — זה לגיטימי לחלוטין. נתאים את השבוע או נעשה שינוי קטן. התהליך אמור להשתלב בחיים שלך, לא להלחיץ אותך.</div></div>
      </div>
      <div class="faq-item">
        <button class="faq-q">איך אדע שאני מתאימה לעבוד איתך? <span class="pm">+</span></button>
        <div class="faq-a"><div class="faq-a-inner">בדיוק בשביל זה יש שיחת היכרות. נכיר, תספרי לי מה חשוב לך, ונראה אם הגישה שלי מתאימה לך — בלי שום התחייבות מצדך.</div></div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="band band-dark" id="contact">
  <div class="wrap">
    <div class="contact-grid">
      <div class="contact-left reveal">
        <div class="eyebrow">בואי נדבר</div>
        <h2 class="display">מוכנה להתחיל <em>ביחד</em>?</h2>
        <p class="lead">אני מקבלת מספר מצומצם של לקוחות במחזור הזה כדי לתת לכל אחת תשומת לב מלאה. מלאי את הטופס ואחזור אלייך תוך 24–48 שעות לשיחת היכרות קצרה.</p>
        <div>
          <div class="info-row"><span class="k">אימייל</span><span class="v">dhalterross@gmail.com</span></div>
          <div class="info-row"><span class="k">טלפון</span><span class="v">053-339-3133</span></div>
          <div class="info-row"><span class="k">זמן תגובה</span><span class="v">תוך 24–48 שעות</span></div>
          <div class="info-row"><span class="k">זמינות</span><span class="v">מחזור ראשון · מקומות מוגבלים</span></div>
        </div>
        <div class="assure-box">השיחה הראשונה היא <b>ללא עלות וללא התחייבות</b> — פשוט הזדמנות להכיר, לשמוע על המטרות שלך, ולראות אם זה מתאים לשתינו.</div>
      </div>

      <div class="form-card reveal rd1">
        <h3>נתחיל מכאן</h3>
        <p class="fc-sub">משאירה פרטים, ואני חוזרת אלייך לשיחת היכרות.</p>
        <form action="https://formsubmit.co/dhalterross@gmail.com" method="POST">
          <input type="hidden" name="_subject" value="פנייה חדשה מאתר FORM BY DANA">
          <input type="hidden" name="_captcha" value="false">
          <input type="hidden" name="_template" value="table">

          <div class="fg-row">
            <div class="fg">
              <label>שם פרטי</label>
              <input type="text" name="שם_פרטי" placeholder="השם שלך" required>
            </div>
            <div class="fg">
              <label>טלפון</label>
              <input type="tel" name="טלפון" placeholder="050-000-0000" dir="ltr" style="text-align:left;" required>
            </div>
          </div>
          <div class="fg">
            <label>אימייל</label>
            <input type="email" name="email" placeholder="your@email.com" dir="ltr" style="text-align:left;" required>
          </div>
          <div class="fg">
            <label>כמה זמן את מתאמנת?</label>
            <select name="ניסיון" required>
              <option value="" disabled selected>בחרי</option>
              <option>מתחילה לחלוטין</option>
              <option>פחות משנה</option>
              <option>1–3 שנים</option>
              <option>3+ שנים</option>
            </select>
          </div>
          <div class="fg">
            <label>מה המטרה שלך?</label>
            <textarea name="מטרה" placeholder="ספרי לי בקצרה מה את רוצה להשיג ומה חשוב לך. אין צורך בפרטים — נדבר על זה בשיחה." required></textarea>
          </div>
          <button type="submit" class="form-submit">שלחי פנייה ←</button>
          <p class="form-fine">בשליחת הטופס את לא מתחייבת לכלום. זה רק הצעד הראשון כדי שנדבר.</p>
        </form>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="wrap foot-inner">
    <span class="brand">FORM <b>BY</b> DANA</span>
    <div class="foot-links">
      <a href="#why">למה</a>
      <a href="#offer">מה מקבלים</a>
      <a href="#about">עליי</a>
      <a href="#contact">צור קשר</a>
    </div>
    <span class="foot-copy">© 2025 FORM BY DANA · דנה הלטר־רוס. כל הזכויות שמורות.</span>
  </div>
</footer>

<script>
  // nav scroll state
  const nav = document.getElementById('nav');
  addEventListener('scroll', () => nav.classList.toggle('scrolled', scrollY > 50));

  // mobile menu
  const toggle = document.getElementById('navToggle');
  const links = document.getElementById('navLinks');
  toggle.addEventListener('click', () => {
    toggle.classList.toggle('x');
    links.classList.toggle('open');
  });
  links.querySelectorAll('a').forEach(a => a.addEventListener('click', () => {
    toggle.classList.remove('x'); links.classList.remove('open');
  }));

  // FAQ accordion
  document.querySelectorAll('.faq-q').forEach(q => {
    q.addEventListener('click', () => {
      const item = q.parentElement;
      const a = q.nextElementSibling;
      const open = item.classList.contains('open');
      document.querySelectorAll('.faq-item.open').forEach(i => {
        i.classList.remove('open');
        i.querySelector('.faq-a').style.maxHeight = null;
      });
      if (!open) {
        item.classList.add('open');
        a.style.maxHeight = a.scrollHeight + 'px';
      }
    });
  });

  // scroll reveal
  const io = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('in'); io.unobserve(e.target); } });
  }, { threshold: 0.12 });
  document.querySelectorAll('.reveal').forEach(el => io.observe(el));
</script>
</body>
</html>
