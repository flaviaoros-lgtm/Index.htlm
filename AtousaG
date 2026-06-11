<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Atousa G — Official Archive</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Space+Mono:wght@400;700&family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet"/>
<style>
  *{box-sizing:border-box;margin:0;padding:0}
  :root{
    --black:#050505;
    --near-black:#0c0c0e;
    --studio-gray:#16161a;
    --silver:#c5c5d0;
    --bright-white:#ffffff;
    --disco-gold:#d4af37;
    --laser-glow:rgba(212, 175, 55, 0.35);
    --dim-text:#666672;
  }
  
  html{scroll-behavior:smooth}
  body{
    background:var(--black);
    color:var(--silver);
    font-family:'Space Mono', monospace;
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
  }

  /* Nightclub Film Grain Overlay */
  body::after{
    content:'';position:fixed;inset:0;
    background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='200' height='200'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events:none;z-index:999;
  }

  /* MONOLITHIC DESIGNER HEADER */
  .brand-monolith {
    padding: 100px 24px 60px;
    text-align: center;
    border-bottom: 1px solid rgba(255,255,255,0.03);
    position: relative;
  }
  .designer-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(64px, 14vw, 130px);
    letter-spacing: 0.08em;
    color: var(--bright-white);
    line-height: 0.85;
    text-transform: uppercase;
    margin-bottom: 10px;
    text-shadow: 0 0 40px rgba(255,255,255,0.05);
  }
  .designer-subtitle {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: clamp(18px, 2.5vw, 24px);
    color: var(--dim-text);
    max-width: 500px;
    margin: 0 auto 40px;
  }

  /* THE TWO LINES SEPARATION GRID */
  .collections-gateway {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2px;
    background: rgba(255,255,255,0.05);
    max-width: 1000px;
    margin: 0 auto;
    border: 1px solid rgba(255,255,255,0.05);
  }
  .gateway-channel {
    background: var(--near-black);
    padding: 40px 20px;
    text-decoration: none;
    transition: all 0.4s cubic-bezier(0.25, 1, 0.5, 1);
    text-align: center;
  }
  .gateway-channel:hover {
    background: var(--studio-gray);
    box-shadow: inset 0 0 30px var(--laser-glow);
  }
  .gateway-channel .line-label {
    font-size: 9px;
    letter-spacing: 0.4em;
    color: var(--disco-gold);
    text-transform: uppercase;
    margin-bottom: 8px;
    display: block;
  }
  .gateway-channel h3 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(28px, 4vw, 42px);
    color: var(--bright-white);
    letter-spacing: 0.05em;
  }
  .gateway-channel p {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 14px;
    color: var(--dim-text);
    margin-top: 4px;
  }

  /* FILTERS */
  .section-context {
    max-width: 1100px;
    margin: 60px auto 20px;
    padding: 0 24px;
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
  }
  .context-label {
    font-size: 10px;
    letter-spacing: 0.3em;
    color: var(--dim-text);
    text-transform: uppercase;
  }
  .filter-deck {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
  }
  .filter-trigger {
    background: transparent;
    border: 1px solid rgba(255,255,255,0.08);
    color: var(--silver);
    font-family: 'Space Mono', monospace;
    font-size: 9px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    padding: 8px 18px;
    cursor: pointer;
    transition: all 0.3s ease;
  }
  .filter-trigger:hover, .filter-trigger.active {
    border-color: var(--disco-gold);
    color: var(--disco-gold);
    background: rgba(214, 175, 55, 0.05);
    text-shadow: 0 0 10px var(--laser-glow);
  }

  /* PRODUCTION GALLERY GRID */
  .gallery-envelope {
    max-width: 1100px;
    margin: 0 auto 100px;
    padding: 0 24px;
  }
  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    gap: 16px;
  }

  /* EXPERIMENTAL STUDIO CARDS */
  .studio-card {
    position: relative;
    background: var(--near-black);
    cursor: pointer;
    overflow: hidden;
    transition: opacity 0.4s ease, transform 0.4s ease, visibility 0.4s;
    opacity: 1;
    transform: scale(1);
    border: 1px solid rgba(255,255,255,0.02);
  }
  .studio-card.hidden {
    opacity: 0;
    transform: scale(0.96);
    position: absolute;
    pointer-events: none;
    visibility: hidden;
  }
  .studio-card img {
    width: 100%;
    aspect-ratio: 3/4;
    object-fit: cover;
    display: block;
    transition: transform 0.7s cubic-bezier(0.25, 1, 0.5, 1);
  }
  .studio-card:hover img {
    transform: scale(1.04);
  }
  .card-meta-strip {
    position: absolute;
    bottom: 0; left: 0; right: 0;
    background: linear-gradient(to top, rgba(0,0,0,0.9) 0%, transparent 100%);
    padding: 40px 16px 16px;
    transition: opacity 0.3s ease;
  }
  .card-overlay-disco {
    position: absolute;
    inset: 0;
    background: linear-gradient(to top, rgba(6,6,6,0.96) 20%, rgba(6,6,6,0.4) 100%);
    opacity: 0;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    padding: 24px;
    transition: opacity 0.3s ease;
    border: 1px solid transparent;
  }
  .studio-card:hover .card-overlay-disco {
    opacity: 1;
    border-color: var(--disco-gold);
    box-shadow: 0 0 30px var(--laser-glow);
  }
  .studio-card:hover .card-meta-strip {
    opacity: 0;
  }
  .tag-mono {
    font-size: 8px;
    color: var(--disco-gold);
    letter-spacing: 0.25em;
    text-transform: uppercase;
    margin-bottom: 4px;
    display: block;
  }
  .title-bebas {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 20px;
    color: var(--bright-white);
    letter-spacing: 0.05em;
  }
  .caption-editorial {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 15px;
    color: var(--silver);
    line-height: 1.4;
    margin-top: 10px;
  }

  /* ASSETS PORTAL */
  .portal-section {
    max-width: 800px;
    margin: 0 auto 100px;
    padding: 0 24px;
  }
  .portal-grid {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .portal-link {
    display: flex;
    align-items: center;
    padding: 24px;
    background: var(--near-black);
    border: 1px solid rgba(255,255,255,0.04);
    text-decoration: none;
    transition: all 0.3s ease;
  }
  .portal-link:hover {
    background: var(--studio-gray);
    border-color: var(--disco-gold);
    transform: translateX(4px);
  }
  .portal-icon { font-size: 24px; margin-right: 20px; }
  .portal-text strong {
    display: block;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 20px;
    color: var(--bright-white);
    letter-spacing: 0.05em;
  }
  .portal-text span {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 13px;
    color: var(--dim-text);
  }
  .portal-arrow {
    margin-left: auto;
    font-size: 12px;
    color: var(--disco-gold);
  }

  /* MONOLITHIC STRIP & FOOTER */
  .disco-strip {
    border-top: 1px solid rgba(255,255,255,0.05);
    border-bottom: 1px solid rgba(255,255,255,0.05);
    background: var(--near-black);
    padding: 80px 24px;
    text-align: center;
  }
  .strip-headline {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 48px;
    letter-spacing: 0.1em;
    color: var(--bright-white);
    margin-bottom: 30px;
  }
  .strip-grid {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px 40px;
    max-width: 900px;
    margin: 0 auto;
  }
  .strip-tag {
    font-size: 14px;
    color: var(--silver);
    letter-spacing: 0.08em;
    text-transform: uppercase;
    transition: all 0.3s ease;
  }
  .strip-tag:hover {
    color: var(--bright-white);
    text-shadow: 0 0 15px var(--disco-gold);
  }
  
  .curated-footer {
    padding: 100px 24px;
    text-align: center;
  }
  .footer-headline {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: clamp(26px, 4vw, 40px);
    color: var(--bright-white);
    margin-bottom: 40px;
  }
  .monolith-btn {
    display: inline-block;
    padding: 18px 50px;
    border: 1px solid var(--disco-gold);
    color: var(--bright-white);
    font-size: 10px;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    text-decoration: none;
    transition: all 0.4s ease;
  }
  .monolith-btn:hover {
    background: var(--disco-gold);
    color: var(--black);
    box-shadow: 0 0 30px var(--laser-glow);
  }

  /* LIGHTBOX WINDOW */
  #lightbox-overlay {
    position: fixed; inset: 0;
    background: rgba(4,4,5,0.98);
    z-index: 1000; display: flex;
    align-items: center; justify-content: center;
    padding: 24px; opacity: 0;
    pointer-events: none; transition: opacity 0.4s ease;
  }
  #lightbox-overlay.active { opacity: 1; pointer-events: auto; }
  .lightbox-vault {
    max-width: 700px; width: 100%;
    background: var(--near-black);
    border: 1px solid rgba(255,255,255,0.05);
    transform: scale(0.96); transition: transform 0.4s ease;
  }
  #lightbox-overlay.active .lightbox-vault { transform: scale(1); }
  .lightbox-vault img { width: 100%; max-height: 65vh; object-fit: cover; display: block; }
  .lightbox-details { padding: 30px; }
  .lightbox-close-trigger {
    display: block; width: 100%; padding: 16px;
    background: rgba(255,255,255,0.01); border: none;
    border-top: 1px solid rgba(255,255,255,0.05);
    color: var(--dim-text); font-family: 'Space Mono', monospace;
    font-size: 10px; letter-spacing: 0.25em; text-transform: uppercase;
    cursor: pointer; transition: all 0.3s ease;
  }
  .lightbox-close-trigger:hover { color: var(--disco-gold); background: rgba(255,255,255,0.03); }

  @media(max-width: 700px) {
    .collections-gateway { grid-template-columns: 1fr; }
    .section-context { flex-direction: column; align-items: flex-start; gap: 20px; }
    .gallery-grid { grid-template-columns: repeat(2, 1fr); gap: 10px; }
    .gallery-envelope { padding: 0 10px; }
  }
</style>
</head>
<body>

<!-- ARCHITECTURE HEADER -->
<header class="brand-monolith">
  <h1 class="designer-title">ATOUSA G</h1>
  <p class="designer-subtitle">High-fashion preservation, texturized capsules, and electronic nightlife operations.</p>
  
  <!-- DUAL BRAND LINES GATEWAY -->
  <div class="collections-gateway">
    <a href="#grid-focus" class="gateway-channel">
      <span class="line-label">Line One // Creative Archive</span>
      <h3>HOUSE OF G$</h3>
      <p>The Eclectic Club Archives & Pop-Up Experiences</p>
    </a>
    <a href="mailto:press@atousag.com" class="gateway-channel">
      <span class="line-label">Line Two // Digital Stream</span>
      <h3>A LINE CALLED K</h3>
      <p>The Most Streamlined & Accessible Online Edit</p>
    </a>
  </div>
</header>

<!-- NAVIGATION & CONTEXT -->
<div class="section-context" id="grid-focus">
  <span class="context-label">Collection Index</span>
  <div class="filter-deck">
    <button class="filter-trigger active" data-filter="all">All Pieces</button>
    <button class="filter-trigger" data-filter="space">The Space</button>
    <button class="filter-trigger" data-filter="collection">Collection</button>
    <button class="filter-trigger" data-filter="editorial">Editorial</button>
    <button class="filter-trigger" data-filter="event">Events</button>
  </div>
</div>

<!-- DYNAMIC STUDIO GALLERY -->
<main class="gallery-envelope">
  <div class="gallery-grid">

    <!-- Card 1 -->
    <div class="studio-card" data-type="space"
         data-tag="The Sign" data-venue="Halcyon · Level Two · SF"
         data-caption="She set up the sign herself. 'UPSTAIRS. ATOUSA G. HOUSE OF G$. POP UP SHOP.' — and that was the entire marketing campaign."
         data-src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/IMG_4953.webp?resize=700%2C900&ssl=1">
      <img src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/IMG_4953.webp?resize=700%2C900&ssl=1" alt="The Sign" loading="lazy"/>
      <div class="card-meta-strip"><span class="tag-mono">The Sign</span><span class="title-bebas">Halcyon · SF</span></div>
      <div class="card-overlay-disco"><span class="tag-mono">The Sign · Halcyon SF</span><span class="title-bebas">The Sign</span><p class="caption-editorial">The entire marketing campaign captured in a single letter board layout.</p></div>
    </div>

    <!-- Card 2 -->
    <div class="studio-card" data-type="space"
         data-tag="The Racks" data-venue="House of G$ · Opening Night"
         data-caption="Sequins against black curtain. Neons against metallics. A whole archive moved from LA and hung under club lights."
         data-src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/IMG_4945.jpg?resize=700%2C900&ssl=1">
      <img src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/IMG_4945.jpg?resize=700%2C900&ssl=1" alt="The Racks" loading="lazy"/>
      <div class="card-meta-strip"><span class="tag-mono">The Racks</span><span class="title-bebas">Opening Night</span></div>
      <div class="card-overlay-disco"><span class="tag-mono">The Racks · Opening Night</span><span class="title-bebas">The Racks</span><p class="caption-editorial">Sequins against black curtain. An entire LA archive relocated and suspended under pure venue lighting.</p></div>
    </div>

    <!-- Card 3 -->
    <div class="studio-card" data-type="space"
         data-tag="The Lounge" data-venue="The Whole World · Upstairs"
         data-caption="Two racks. A geometric ottoman. LED strips on the floor. Mirror panels above reflecting everything back at you. This is where you come upstairs."
         data-src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/Screenshot-2026-01-19-at-9.05.51-PM.png?fit=700%2C900&ssl=1">
      <img src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/Screenshot-2026-01-19-at-9.05.51-PM.png?fit=700%2C900&ssl=1" alt="The Lounge" loading="lazy"/>
      <div class="card-meta-strip"><span class="tag-mono">The Lounge</span><span class="title-bebas">Upstairs Space</span></div>
      <div class="card-overlay-disco"><span class="tag-mono">The Lounge · Upstairs Space</span><span class="title-bebas">The Lounge</span><p class="caption-editorial">Geometric layouts, low-profile LED strips, and deep mirror panel detailing.</p></div>
    </div>

    <!-- Card 4 -->
    <div class="studio-card" data-type="collection"
         data-tag="The Hats" data-venue="Accessories · House of G$"
         data-caption="Looking down through the railing to the Halcyon floor below. Two worlds, one staircase, one building."
         data-src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/IMG_5008.jpg?fit=700%2C900&ssl=1">
      <img src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/IMG_5008.jpg?fit=700%2C900&ssl=1" alt="The Hats" loading="lazy"/>
      <div class="card-meta-strip"><span class="tag-mono">The Hats</span><span class="title-bebas">Accessories</span></div>
      <div class="card-overlay-disco"><span class="tag-mono">The Hats · Accessories</span><span class="title-bebas">The Hats</span><p class="caption-editorial">Looking through the mezzanine framework onto the dancefloor below. Two realities divided by a staircase.</p></div>
    </div>

    <!-- Card 5 -->
    <div class="studio-card" data-type="editorial"
         data-tag="The Piece" data-venue="A Line Called K · Statement Hat"
         data-caption="Gold chain fringe. Wide brim. Cascades over the face and hides nothing. One of those pieces that ends conversations and starts nights."
         data-src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/IMG_4950.jpg?resize=700%2C900&ssl=1">
      <img src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/IMG_4950.jpg?resize=700%2C900&ssl=1" alt="The Piece" loading="lazy"/>
      <div class="card-meta-strip"><span class="tag-mono">The Piece</span><span class="title-bebas">Statement Hat</span></div>
      <div class="card-overlay-disco"><span class="tag-mono">The Piece · A Line Called K</span><span class="title-bebas">The Piece</span><p class="caption-editorial">Heavy gold chain fringe spilling from a structured brim. Engineered to finalize conversations.</p></div>
    </div>

    <!-- Card 6 -->
    <div class="studio-card" data-type="event"
         data-tag="Downstairs" data-venue="Halcyon Main Floor · SF"
         data-caption="Laser beams through smoke haze. The HALCYON sign glowing blue-white. The world you come from — before you find the lounge upstairs."
         data-src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/IMG_4956.jpg?resize=700%2C900&ssl=1">
      <img src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/IMG_4956.jpg?resize=700%2C900&ssl=1" alt="Halcyon Floor" loading="lazy"/>
      <div class="card-meta-strip"><span class="tag-mono">Downstairs</span><span class="title-bebas">Halcyon Main Floor</span></div>
      <div class="card-overlay-disco"><span class="tag-mono">Downstairs · Halcyon Main Floor</span><span class="title-bebas">Downstairs</span><p class="caption-editorial">Coherent laser fields slicing through dense atmosphere. The ambient starting point.</p></div>
    </div>

    <!-- Card 7 -->
    <div class="studio-card" data-type="editorial"
         data-tag="A2SA × Kastle" data-venue="Collaboration · Limited Capsule"
         data-caption="Two creative forces. One limited capsule. The crossover that felt inevitable once it happened."
         data-src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/IMG_4955.jpg?resize=700%2C900&ssl=1">
      <img src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/IMG_4955.jpg?resize=700%2C900&ssl=1" alt="Collaboration" loading="lazy"/>
      <div class="card-meta-strip"><span class="tag-mono">A2SA × Kastle</span><span class="title-bebas">Limited Capsule</span></div>
      <div class="card-overlay-disco"><span class="tag-mono">Collaboration · Capsule</span><span class="title-bebas">A2SA × Kastle</span><p class="caption-editorial">An inevitable crossover execution. Textile collision at its peak.</p></div>
    </div>

    <!-- Card 8 -->
    <div class="studio-card" data-type="collection"
         data-tag="New Drop" data-venue="LA Archive → SF"
         data-caption="Straight from the LA archive. Limited. Sequins, metallics, movement. Meant for one woman each."
         data-src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/IMG_8286-scaled.jpeg?resize=700%2C900&ssl=1">
      <img src="https://i0.wp.com/pem.sdy.mybluehost.me/wp-content/uploads/2026/01/IMG_8286-scaled.jpeg?resize=700%2C900&ssl=1" alt="New Drop" loading="lazy"/>
      <div class="card-meta-strip"><span class="tag-mono">New Drop</span><span class="title-bebas">LA Archive Edit</span></div>
      <div class="card-overlay-disco"><span class="tag-mono">LA Archive → SF</span><span class="title-bebas">New Drop</span><p class="caption-editorial">Pure structural metallic movement. Singularly allocated pieces.</p></div>
    </div>

  </div>
</main>

<!-- ASSETS HUB PORTAL -->
<section class="portal-section">
  <div class="portal-grid">
    <a class="portal-link" href="https://drive.google.com/file/d/1TaikUTr0R8ZHuiPVkiTy0m1J013Lb4Rg/view" target="_blank">
      <span class="portal-icon">📖</span>
      <div class="portal-text"><strong>2026 Lookbook Dossier</strong><span>Full collection visual layout, high editorial</span></div>
      <span class="portal-arrow">↗</span>
    </a>
    <a class="portal-link" href="https://drive.google.com/file/d/1pMhoxjIGRVAyXpfIUGV5Dcs4kTzFQcC3/view" target="_blank">
      <span class="portal-icon">📁</span>
      <div class="portal-text"><strong>Corporate Press Assets</strong><span>Brand manifests, physical product telemetry, hi-res source files</span></div>
      <span class="portal-arrow">↗</span>
    </a>
  </div>
</section>

<!-- MONOLITHIC DISCO VENUE STRIP -->
<div class="disco-strip">
  <h2 class="strip-headline">SEEN AT BRANDS &amp; OPERATIONAL VENUES</h2>
  <div class="strip-grid">
    <span class="strip-tag">Halcyon · SF</span>
    <span class="strip-tag">Do Not Sit On The Furniture · Miami</span>
    <span class="strip-tag">Great Northern · SF</span>
    <span class="strip-tag">Monarch · SF</span>
    <span class="strip-tag">BPM Festival</span>
    <span class="strip-tag">Sunset Campout</span>
    <span class="strip-tag">SXM Festival</span>
    <span class="strip-tag">Symbiosis</span>
  </div>
</div>

<!-- POLISHED FOOTER -->
<footer class="curated-footer">
  <p class="footer-headline">Press collaboration matrices, bespoke curation &amp; archive requests.</p>
  <a href="mailto:press@atousag.com" class="monolith-btn">Secure Studio Access</a>
</footer>
<div class="bottom-rule"></div>

<!-- LIGHTBOX EXTRACTION SYSTEM -->
<div id="lightbox-overlay">
  <div class="lightbox-vault">
    <img id="lb-frame" src="" alt=""/>
    <div class="lightbox-details">
      <span class="tag-mono" id="lb-data-meta"></span>
      <p class="caption-editorial" id="lb-data-caption" style="font-size:22px; color:var(--bright-white)"></p>
    </div>
    <button class="lightbox-close-trigger" onclick="closeLightbox()">Exit Archive ✕</button>
  </div>
</div>

<script>
  // SMOOTH FILTERING CONTROLLER
  document.querySelectorAll('.filter-trigger').forEach(btn => {
    btn.addEventListener('click', () => {
      document.querySelectorAll('.filter-trigger').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      const f = btn.dataset.filter;
      
      document.querySelectorAll('.studio-card').forEach(card => {
        if (f === 'all' || card.dataset.type === f) {
          card.classList.remove('hidden');
        } else {
          card.classList.add('hidden');
        }
      });
    });
  });

  // LIGHTBOX ARCHIVE DISPLAY
  document.querySelectorAll('.studio-card').forEach(card => {
    card.addEventListener('click', () => {
      if (card.classList.contains('hidden')) return;
      
      const overlay = document.getElementById('lightbox-overlay');
      document.getElementById('lb-frame').src = card.dataset.src;
      document.getElementById('lb-data-meta').textContent = card.dataset.tag + ' // ' + card.dataset.venue;
      document.getElementById('lb-data-caption').textContent = card.dataset.caption;
      overlay.classList.add('active');
      document.body.style.overflow = 'hidden';
    });
  });

  function closeLightbox() {
    document.getElementById('lightbox-overlay').classList.remove('active');
    document.body.style.overflow = '';
  }
  document.getElementById('lightbox-overlay').addEventListener('click', function(e) {
    if (e.target === this) closeLightbox();
  });
  document.addEventListener('keydown', e => { if (e.key === 'Escape') closeLightbox(); });
</script>
</body>
</html>
