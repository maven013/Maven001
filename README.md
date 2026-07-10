<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Maven 001 | Virtual Assistant, PowerPoint, Research & Canva Services</title>
  <meta name="description" content="Professional PowerPoint presentations, research assistance, CV writing, Canva designs and virtual assistant services in Nigeria. Delivery within 24 hours.">

  <!-- Open Graph -->
  <meta property="og:title" content="Maven 001 | Virtual Assistant & Presentation Services">
  <meta property="og:description" content="Professional PowerPoint, research, CV and Canva design services — delivered fast.">
  <meta property="og:type" content="website">
  <meta property="og:image" content="images/cover.jpg">

  <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><rect width=%22100%22 height=%22100%22 rx=%2222%22 fill=%22%231a3bbd%22/><text x=%2250%22 y=%2266%22 font-size=%2255%22 font-family=%22sans-serif%22 font-weight=%22800%22 fill=%22white%22 text-anchor=%22middle%22>M</text></svg>">

  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">

  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --ink:     #0d0f14;
      --off:     #f7f8fc;
      --mid:     #6b7280;
      --blue:    #1a3bbd;
      --green:   #16a34a;
      --green-lt:#dcfce7;
      --border:  #e2e5ef;
      --white:   #ffffff;
      --radius:  14px;
      --amber:   #f59e0b;
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'Inter', sans-serif;
      background: var(--off);
      color: var(--ink);
      line-height: 1.6;
    }

    a:focus-visible, button:focus-visible, input:focus-visible, textarea:focus-visible {
      outline: 2.5px solid var(--blue);
      outline-offset: 2px;
    }

    svg.icon { width: 1em; height: 1em; stroke: currentColor; fill: none; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; vertical-align: -0.15em; }

    /* ── scroll reveal ── */
    .reveal { opacity: 0; transform: translateY(18px); transition: opacity .6s ease, transform .6s ease; }
    .reveal.in-view { opacity: 1; transform: translateY(0); }
    @media (prefers-reduced-motion: reduce) {
      .reveal { opacity: 1; transform: none; transition: none; }
      html { scroll-behavior: auto; }
    }

    /* ── NAV ── */
    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 18px 32px;
      background: var(--white);
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      z-index: 100;
    }
    .nav-logo {
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: 20px;
      color: var(--blue);
      letter-spacing: -0.5px;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .status-dot {
      width: 8px; height: 8px; border-radius: 50%;
      background: #22c55e;
      box-shadow: 0 0 0 3px #dcfce7;
      flex-shrink: 0;
    }
    .nav-cta {
      background: var(--blue);
      color: var(--white);
      padding: 9px 20px;
      border-radius: 8px;
      font-size: 14px;
      font-weight: 600;
      text-decoration: none;
      border: none;
      cursor: pointer;
      transition: opacity .15s;
    }
    .nav-cta:hover { opacity: .85; }

    /* ── HERO ── */
    .hero {
      background: var(--blue);
      color: var(--white);
      padding: 90px 24px 80px;
      text-align: center;
      position: relative;
      overflow: hidden;
    }
    .hero::before {
      content: '';
      position: absolute;
      inset: 0;
      background: radial-gradient(ellipse 70% 60% at 50% 0%, rgba(255,255,255,.07) 0%, transparent 70%);
      pointer-events: none;
    }
    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: rgba(255,255,255,.12);
      border: 1px solid rgba(255,255,255,.2);
      color: rgba(255,255,255,.9);
      font-size: 12px;
      font-weight: 600;
      letter-spacing: .06em;
      text-transform: uppercase;
      padding: 5px 14px;
      border-radius: 50px;
      margin-bottom: 22px;
    }
    .pulse-dot {
      width: 7px; height: 7px; border-radius: 50%; background: #86efac;
      animation: pulse 1.8s ease-in-out infinite;
    }
    @keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: .3; } }

    .hero h1 {
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: clamp(28px, 5vw, 50px);
      line-height: 1.15;
      max-width: 720px;
      margin: 0 auto 16px;
      letter-spacing: -1px;
    }
    .hero h1 span { color: #86efac; }
    .hero p {
      font-size: 17px;
      opacity: .8;
      max-width: 520px;
      margin: 0 auto 32px;
    }
    .hero-btns { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
    .btn {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 13px 22px;
      border-radius: 9px;
      font-size: 15px;
      font-weight: 600;
      text-decoration: none;
      cursor: pointer;
      border: none;
      transition: transform .15s, opacity .15s, box-shadow .15s;
    }
    .btn:hover { transform: translateY(-1px); opacity: .92; }
    .btn:active { transform: translateY(0) scale(.98); }
    .btn-green  { background: #22c55e; color: #fff; }
    .btn-outline { background: rgba(255,255,255,.1); color: #fff; border: 1.5px solid rgba(255,255,255,.3); }

    /* ── TRUST BAR ── */
    .trust-bar {
      background: var(--white);
      border-bottom: 1px solid var(--border);
      padding: 14px 24px;
      display: flex;
      justify-content: center;
      gap: 32px;
      flex-wrap: wrap;
    }
    .trust-item {
      font-size: 13px;
      color: var(--mid);
      display: flex;
      align-items: center;
      gap: 6px;
      font-weight: 500;
    }
    .trust-item svg { color: var(--blue); }

    /* ── SECTIONS ── */
    .section { max-width: 900px; margin: 0 auto; padding: 60px 24px; }
    .section-label {
      font-size: 11px;
      font-weight: 700;
      letter-spacing: .1em;
      text-transform: uppercase;
      color: var(--blue);
      margin-bottom: 10px;
    }
    .section-title {
      font-family: 'Syne', sans-serif;
      font-size: clamp(24px, 3.5vw, 34px);
      font-weight: 800;
      color: var(--ink);
      letter-spacing: -.5px;
      margin-bottom: 8px;
    }
    .section-sub { font-size: 16px; color: var(--mid); margin-bottom: 36px; }

    /* ── ABOUT ── */
    .about-box {
      background: var(--white);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 32px;
      display: flex;
      gap: 24px;
      align-items: flex-start;
    }
    .about-avatar {
      width: 56px; height: 56px; border-radius: 50%;
      background: var(--blue); color: #fff;
      display: flex; align-items: center; justify-content: center;
      font-family: 'Syne', sans-serif; font-weight: 800; font-size: 22px;
      flex-shrink: 0;
    }
    .about-box p { font-size: 15px; color: #374151; }
    .about-box p + p { margin-top: 10px; }

    /* ── SERVICES ── */
    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 14px;
    }
    .service-card {
      background: var(--white);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 20px;
      transition: box-shadow .2s, transform .2s;
    }
    .service-card:hover { box-shadow: 0 6px 24px rgba(26,59,189,.08); transform: translateY(-2px); }
    .service-icon {
      width: 40px; height: 40px; border-radius: 10px;
      background: #eef1fc; color: var(--blue);
      display: flex; align-items: center; justify-content: center;
      font-size: 19px; margin-bottom: 12px;
    }
    .service-card h3 { font-size: 15px; font-weight: 600; margin-bottom: 4px; }
    .service-card p { font-size: 13px; color: var(--mid); margin-bottom: 10px; }
    .delivery-badge {
      display: inline-flex; align-items: center; gap: 5px;
      font-size: 11.5px; font-weight: 600; color: var(--green);
      background: var(--green-lt); padding: 3px 9px; border-radius: 50px;
    }

    /* ── PORTFOLIO ── */
    .portfolio-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 16px;
    }
    .portfolio-card {
      background: var(--white);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      transition: box-shadow .2s, transform .2s;
    }
    .portfolio-card:hover { box-shadow: 0 8px 28px rgba(26,59,189,.1); transform: translateY(-2px); }
    .portfolio-thumb {
      height: 140px;
      background: linear-gradient(135deg, #1a3bbd 0%, #3454d1 100%);
      display: flex; align-items: center; justify-content: center;
      color: rgba(255,255,255,.85);
      position: relative;
    }
    .portfolio-thumb.alt1 { background: linear-gradient(135deg, #0d0f14 0%, #2d3147 100%); }
    .portfolio-thumb.alt2 { background: linear-gradient(135deg, #16a34a 0%, #15803d 100%); }
    .portfolio-thumb.alt3 { background: linear-gradient(135deg, #6b21a8 0%, #9333ea 100%); }
    .portfolio-thumb svg { width: 34px; height: 34px; }
    .portfolio-body { padding: 14px 16px; }
    .portfolio-body h4 { font-size: 14px; font-weight: 600; margin-bottom: 3px; }
    .portfolio-body p { font-size: 12.5px; color: var(--mid); }
    .portfolio-note {
      font-size: 13px; color: var(--mid); margin-top: 18px; text-align: center;
      background: var(--white); border: 1px dashed var(--border); border-radius: 10px; padding: 12px;
    }

    /* ── TESTIMONIALS ── */
    .testimonial-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 16px;
    }
    .testimonial-card {
      background: var(--white);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 22px;
    }
    .stars { color: var(--amber); font-size: 14px; margin-bottom: 10px; letter-spacing: 2px; }
    .testimonial-card p.quote { font-size: 14px; color: #374151; margin-bottom: 14px; font-style: italic; }
    .testimonial-who { display: flex; align-items: center; gap: 10px; }
    .who-dot { width: 30px; height: 30px; border-radius: 50%; background: #eef1fc; color: var(--blue); display: flex; align-items: center; justify-content: center; font-size: 12px; font-weight: 700; font-family: 'Syne', sans-serif; }
    .who-name { font-size: 13px; font-weight: 600; }
    .who-role { font-size: 12px; color: var(--mid); }

    /* ── PROCESS ── */
    .process-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 14px;
      counter-reset: step;
    }
    .process-step {
      background: var(--white);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 20px 16px;
      position: relative;
    }
    .process-num {
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: 22px;
      color: var(--blue);
      opacity: .3;
      margin-bottom: 10px;
    }
    .process-step h4 { font-size: 14px; font-weight: 600; margin-bottom: 4px; }
    .process-step p { font-size: 12.5px; color: var(--mid); }

    /* ── FAQ ── */
    .faq-item {
      background: var(--white);
      border: 1px solid var(--border);
      border-radius: 10px;
      margin-bottom: 10px;
      overflow: hidden;
    }
    .faq-q {
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 16px 18px;
      background: none;
      border: none;
      cursor: pointer;
      font-size: 14.5px;
      font-weight: 600;
      color: var(--ink);
      text-align: left;
      font-family: 'Inter', sans-serif;
    }
    .faq-q svg { transition: transform .2s; flex-shrink: 0; color: var(--mid); }
    .faq-item.open .faq-q svg { transform: rotate(45deg); }
    .faq-a {
      max-height: 0;
      overflow: hidden;
      transition: max-height .25s ease, padding .25s ease;
      padding: 0 18px;
      font-size: 13.5px;
      color: var(--mid);
    }
    .faq-item.open .faq-a { max-height: 200px; padding: 0 18px 16px; }

    /* ── PRICING ── */
    .pricing-bg { background: var(--ink); }
    .pricing-bg .section-title,
    .pricing-bg .section-label { color: #fff; }
    .pricing-bg .section-label { color: #86efac; }
    .pricing-bg .section-sub { color: #9ca3af; }

    .pricing-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 16px;
    }
    .price-card {
      background: #1a1d27;
      border: 1px solid #2d3147;
      border-radius: var(--radius);
      padding: 28px 24px;
      position: relative;
      transition: border-color .2s;
    }
    .price-card:hover { border-color: #4a5568; }
    .price-card.featured {
      border-color: #22c55e;
      background: #111827;
    }
    .featured-tag {
      position: absolute;
      top: -12px;
      left: 50%;
      transform: translateX(-50%);
      background: #22c55e;
      color: #fff;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: .06em;
      text-transform: uppercase;
      padding: 4px 14px;
      border-radius: 50px;
      white-space: nowrap;
    }
    .price-tier {
      font-size: 12px;
      font-weight: 700;
      letter-spacing: .08em;
      text-transform: uppercase;
      color: #6b7280;
      margin-bottom: 10px;
    }
    .price-amount {
      font-family: 'Syne', sans-serif;
      font-size: 30px;
      font-weight: 800;
      color: #fff;
      line-height: 1;
      margin-bottom: 4px;
    }
    .price-amount sub { font-size: 13px; font-weight: 400; color: #9ca3af; vertical-align: middle; }
    .price-desc { font-size: 13px; color: #9ca3af; margin-bottom: 18px; }
    .price-features { list-style: none; }
    .price-features li {
      font-size: 13.5px;
      color: #d1d5db;
      padding: 6px 0;
      border-bottom: 1px solid #2d3147;
      display: flex;
      align-items: flex-start;
      gap: 8px;
    }
    .price-features li:last-child { border-bottom: none; }
    .price-features li::before { content: '✓'; color: #22c55e; font-weight: 700; flex-shrink: 0; }
    .price-btn {
      display: block;
      width: 100%;
      margin-top: 22px;
      padding: 12px;
      border-radius: 9px;
      font-size: 14px;
      font-weight: 600;
      text-align: center;
      cursor: pointer;
      border: none;
      transition: opacity .15s;
    }
    .price-btn:hover { opacity: .85; }
    .price-btn-default { background: #1f2937; color: #e5e7eb; border: 1px solid #374151; }
    .price-btn-featured { background: #22c55e; color: #fff; }

    /* ── PAYMENT METHODS ── */
    .payment-row {
      display: flex; flex-wrap: wrap; gap: 10px; justify-content: center; margin-top: 28px;
    }
    .payment-chip {
      display: flex; align-items: center; gap: 6px;
      background: #1a1d27; border: 1px solid #2d3147; color: #d1d5db;
      font-size: 12.5px; font-weight: 600; padding: 8px 14px; border-radius: 50px;
    }
    .payment-chip svg { color: #86efac; }

    /* ── CTA STRIP ── */
    .cta-strip {
      background: #f0fdf4;
      border-top: 1px solid #bbf7d0;
      border-bottom: 1px solid #bbf7d0;
      text-align: center;
      padding: 56px 24px;
    }
    .cta-strip h2 {
      font-family: 'Syne', sans-serif;
      font-size: clamp(22px, 3vw, 32px);
      font-weight: 800;
      color: var(--ink);
      letter-spacing: -.5px;
      margin-bottom: 10px;
    }
    .cta-strip p { color: var(--mid); margin-bottom: 24px; font-size: 16px; }

    /* ── FOOTER ── */
    footer {
      text-align: center;
      padding: 28px;
      font-size: 12px;
      color: var(--mid);
      background: var(--white);
      border-top: 1px solid var(--border);
      padding-bottom: 90px;
    }

    /* ── WHATSAPP FLOAT (desktop) ── */
    .whatsapp-float {
      position: fixed;
      bottom: 24px;
      right: 24px;
      background: #25d366;
      color: #fff;
      padding: 14px 20px;
      border-radius: 50px;
      font-size: 14px;
      font-weight: 700;
      text-decoration: none;
      box-shadow: 0 4px 20px rgba(37,211,102,.4);
      display: flex;
      align-items: center;
      gap: 8px;
      z-index: 200;
      transition: transform .2s;
    }
    .whatsapp-float:hover { transform: scale(1.04); }

    /* ── STICKY MOBILE BAR ── */
    .sticky-mobile-cta {
      display: none;
      position: fixed;
      left: 0; right: 0; bottom: 0;
      background: var(--white);
      border-top: 1px solid var(--border);
      padding: 10px 14px;
      z-index: 250;
      box-shadow: 0 -4px 16px rgba(0,0,0,.06);
      gap: 8px;
    }
    .sticky-mobile-cta .btn { flex: 1; justify-content: center; font-size: 14px; padding: 12px; }

    /* ── MODAL ── */
    .modal-overlay {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,.55);
      backdrop-filter: blur(3px);
      justify-content: center;
      align-items: center;
      z-index: 300;
      padding: 20px;
    }
    .modal-box {
      background: var(--white);
      border-radius: 18px;
      padding: 32px;
      width: 100%;
      max-width: 420px;
      box-shadow: 0 24px 60px rgba(0,0,0,.2);
    }
    .modal-box h3 {
      font-family: 'Syne', sans-serif;
      font-size: 22px;
      font-weight: 800;
      margin-bottom: 6px;
    }
    .modal-box p { font-size: 14px; color: var(--mid); margin-bottom: 20px; }
    .modal-box label { font-size: 13px; font-weight: 600; display: block; margin-bottom: 5px; margin-top: 14px; }
    .modal-box input,
    .modal-box textarea {
      width: 100%;
      padding: 11px 14px;
      border: 1.5px solid var(--border);
      border-radius: 9px;
      font-size: 14px;
      font-family: 'Inter', sans-serif;
      outline: none;
      transition: border-color .15s;
    }
    .modal-box input:focus,
    .modal-box textarea:focus { border-color: var(--blue); }
    .field-error { font-size: 12px; color: #dc2626; margin-top: 4px; display: none; }
    .modal-actions { display: flex; gap: 10px; margin-top: 20px; }
    .modal-actions .btn { flex: 1; justify-content: center; }
    .btn-close-modal { background: var(--off); color: var(--ink); border: 1px solid var(--border); }
    .btn[disabled] { opacity: .6; cursor: not-allowed; transform: none; }

    @media (max-width: 600px) {
      nav { padding: 14px 18px; }
      .trust-bar { gap: 16px; }
      .modal-actions { flex-direction: column; }
      .about-box { flex-direction: column; }
      .whatsapp-float { display: none; }
      .sticky-mobile-cta { display: flex; }
      footer { padding-bottom: 100px; }
    }
  </style>
</head>
<body>

  <!-- NAV -->
  <nav>
    <div class="nav-logo"><span class="status-dot" aria-hidden="true"></span> Maven 001</div>
    <button class="nav-cta btn" onclick="openModal()" aria-label="Open service request form">Request Service</button>
  </nav>

  <!-- HERO -->
  <div class="hero">
    <div class="hero-badge"><span class="pulse-dot" aria-hidden="true"></span> Available for new projects</div>
    <h1>Professional presentations, research &amp; VA support — <span>delivered within 24 hours</span></h1>
    <p>Helping students, professionals and businesses in Nigeria save time with polished PowerPoints, research, CVs and Canva designs.</p>
    <div class="hero-btns">
      <button class="btn btn-green" onclick="openModal()">
        <svg class="icon" viewBox="0 0 24 24"><path d="M9 11l3 3L22 4"/><path d="M21 12v7a2 2 0 01-2 2H5a2 2 0 01-2-2V5a2 2 0 012-2h11"/></svg>
        Request Service
      </button>
      <a class="btn btn-outline" href="mailto:p46927765@gmail.com">
        <svg class="icon" viewBox="0 0 24 24"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="M2 7l10 6 10-6"/></s
