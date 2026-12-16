---
permalink: /
layout: single
author_profile: false
sidebar: false
toc: false
classes: wide
redirect_from:
  - /about/
  - /about.html
---

<style>
/* Homepage-only styles. Shared layout lives in _sass/custom.scss. */

/* ===== Hero ===== */
.home-hero {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 225px;
  gap: 3rem;
  align-items: center;
}
.hero-name { margin: 0 0 .25rem; color: var(--text); font-size: 2.1rem; font-weight: 600; line-height: 1.05; }
.hero-meta { margin: 0 0 1.3rem; color: var(--text-soft); font-size: 0.97rem; line-height: 1.55; }
.hero-meta a { text-decoration: underline; text-decoration-color: #9db0bf; text-underline-offset: 2px; }
.hero-title {
  max-width: 760px;
  margin: 0 0 .8rem;
  padding: 0 !important;
  border: 0 !important;
  color: var(--gt-navy);
  font-size: 1.45rem;
  font-weight: 600;
  line-height: 1.3;
}
.hero-description { max-width: 760px; margin: 0; color: #1f2429; font-size: 1.04rem !important; line-height: 1.65; }
.hero-links { margin: 1.2rem 0 0; color: var(--muted); font-size: 0.97rem; }
.hero-links a { font-weight: 400 !important; text-decoration: underline !important; text-decoration-color: #9db0bf; padding: .15rem 0; text-decoration-thickness: 1px; text-underline-offset: 3px; }
.hero-links .sep { margin: 0 .45rem; color: #c2c8ce; }
.hero-photo-wrap { width: 225px; height: 300px; overflow: hidden; border-radius: 3px; justify-self: end; }
.hero-photo { width: 100%; height: 100%; display: block; object-fit: contain; }

/* ===== Shared section rhythm ===== */
.home-section { border-top: 1px solid var(--line); padding-top: 2rem !important; }
.section-lede { max-width: 820px; margin: -.3rem 0 1.6rem; color: var(--text-soft); font-size: 1rem; line-height: 1.6; }

/* ===== Research: memo flow ===== */
.memo-flow { display: grid; grid-template-columns: minmax(0,1fr) 56px minmax(0,1fr) 56px minmax(0,1fr); align-items: stretch; margin-top: .6rem; }
.memo { position: relative; padding: 1.6rem 1.3rem 1.2rem; border-radius: 3px;
  box-shadow: 0 1px 1px rgba(0,0,0,.05), 0 10px 20px -12px rgba(0,0,0,.28); transition: transform .2s ease; }
.memo--1 { background: #fff6cc; transform: rotate(-1.1deg); }
.memo--2 { background: #e5effb; transform: rotate(.8deg); }
.memo--3 { background: #e7f4ea; transform: rotate(-.6deg); }
.memo:hover { transform: rotate(0) translateY(-3px); }
.memo::before { content: ""; position: absolute; top: -10px; left: 50%; width: 68px; height: 20px;
  transform: translateX(-50%) rotate(-2deg); background: rgba(255,255,255,.7); box-shadow: 0 1px 2px rgba(0,0,0,.08); }
.memo-step { display: block; color: var(--muted); font-size: .72rem; font-weight: 600; letter-spacing: .1em !important; text-transform: uppercase; }
.memo h3 { margin: .25rem 0 .3rem; color: var(--text); font-size: 1.15rem; font-weight: 600; line-height: 1.3; }
.memo-q { margin: 0 0 .75rem; padding-bottom: .65rem; border-bottom: 1px solid rgba(0,0,0,.08); color: var(--text-soft); font-size: .9rem; line-height: 1.45; }
.memo ul { margin: 0; padding-left: 1.05rem; }
.memo li { margin: 0 0 .35rem; color: #1f2429; font-size: .9rem; line-height: 1.5; }
.memo-tag { display: inline-block; margin-left: .2rem; padding: 0 .5rem; border: 1px solid rgba(0,0,0,.08); border-radius: 99px;
  background: rgba(255,255,255,.75); color: #294e6d; font-size: .72rem; font-weight: 500; white-space: nowrap; }
.memo-arrow { display: flex; align-items: center; justify-content: center; }
.memo-arrow svg { width: 50px; height: 40px; overflow: visible; }
.memo-arrow path { fill: none; stroke: #3b4350; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
.memo-next { margin: 1.6rem 0 0; padding: .7rem 1rem; border: 1.5px dashed #c3c9d0; border-radius: 6px;
  color: var(--text-soft); font-size: .93rem; text-align: center; }
.memo-next b { color: var(--text); }

.apps { display: grid; grid-template-columns: repeat(3, minmax(0,1fr)); gap: 1.2rem; margin-top: 1.6rem; }
.app { padding: .9rem 1.1rem; border-top: 3px solid var(--gt-navy); background: #f7f8fa; border-radius: 0 0 6px 6px; }
.app h4 { margin: 0 0 .25rem; color: var(--text); font-size: 1rem; font-weight: 600; }
.app p { margin: 0; color: var(--text-soft); font-size: .9rem; line-height: 1.5; }
.app .with { margin-top: .45rem; color: var(--muted); font-size: .82rem; }

/* ===== Selected publications ===== */
.sel-pub { margin: 0 0 1rem; }
.sel-pub .t { margin: 0; color: var(--text); font-size: 0.97rem; font-weight: 600; line-height: 1.35; }
.sel-pub .a { margin: .12rem 0 0; color: var(--text-soft); font-size: 0.88rem; line-height: 1.4; }
.sel-pub .a strong { color: var(--text); }
.sel-pub .v { margin: .08rem 0 0; color: var(--muted); font-size: 0.88rem; }
.sel-pub .v em { color: #294e6d; }
.more-link { font-size: 0.97rem; font-weight: 600; }

@media (max-width: 980px) {
  .home-hero { grid-template-columns: minmax(0, 1fr) 190px; gap: 2rem; }
  .hero-photo-wrap { width: 190px; height: 253px; }
  .memo-flow { grid-template-columns: 1fr; }
  .memo-arrow { height: 46px; }
  .memo-arrow svg { transform: rotate(90deg); }
  .apps { grid-template-columns: 1fr; }
}
@media (max-width: 760px) {
  .home-hero { grid-template-columns: 1fr; gap: 1.2rem; }
  .hero-photo-wrap { grid-row: 1; justify-self: start; width: 150px; height: 200px; }
  .hero-name { font-size: 1.8rem; }
  .hero-title { font-size: 1.25rem; }
}
</style>

<section class="home-hero l-shell">
  <div>
    <h1 class="hero-name">Yeonju Lee</h1>
    <p class="hero-meta">
      Ph.D. Student in Machine Learning, Georgia Institute of Technology<br>
      H. Milton Stewart School of Industrial &amp; Systems Engineering · Advisor: <a href="https://isye.gatech.edu/users/jing-li" target="_blank" rel="noopener">Prof. Jing Li</a>
    </p>

    <h2 class="hero-title">Knowledge-Informed AI for Autonomous Systems</h2>

    <p class="hero-description">
      As AI advances from monitoring to autonomous decision-making and control, it must understand physical systems
      and anticipate their responses under changing conditions. I integrate domain knowledge into AI to advance
      the computational layer of physical AI and autonomous systems.
    </p>

    <p class="hero-links">
      <a href="/files/Yeonju_Lee_CV.pdf">CV</a><span class="sep">|</span>
      <a href="https://scholar.google.com/citations?user=5iO-_XgAAAAJ&hl=en&oi=ao" target="_blank" rel="noopener">Google Scholar</a><span class="sep">|</span>
      <a href="https://www.linkedin.com/in/ylee845" target="_blank" rel="noopener">LinkedIn</a><span class="sep">|</span>
      <a href="mailto:ylee845@gatech.edu">ylee845@gatech.edu</a>
    </p>
  </div>

  <div class="hero-photo-wrap">
    <img class="hero-photo" src="/images/prof_headshot7.jpg" alt="Portrait of Yeonju Lee">
  </div>
</section>

<section class="l-shell home-section">
  <h2 class="section-title">Research</h2>
  <p class="section-lede">
    Acting on a physical system requires AI to characterize its current state, interpret its behavior, and anticipate its response to future actions. My research develops knowledge-informed methods for each of these steps.
  </p>

  <div class="memo-flow">
    <div class="memo memo--1">
      <span class="memo-step">01 &middot; Perceive</span>
      <h3>System Perception</h3>
      <p class="memo-q">Characterizing systems from limited observations</p>
      <ul>
        <li>Learning from limited annotations <span class="memo-tag">IEEE T-ASE &rsquo;25</span></li>
        <li>Counterfactual &ldquo;what-if&rdquo; MRI generation <span class="memo-tag">IISE THSE &rsquo;26</span></li>
      </ul>
    </div>

    <div class="memo-arrow" aria-hidden="true">
      <svg viewBox="0 0 52 40"><path d="M3 22 C 16 14, 30 28, 46 19"/><path d="M38 12 L47 19 L38 26"/></svg>
    </div>

    <div class="memo memo--2">
      <span class="memo-step">02 &middot; Interpret</span>
      <h3>System Interpretation</h3>
      <p class="memo-q">Understanding system behavior with foundation models and scientific knowledge</p>
      <ul>
        <li>Zero-shot anomaly detection and attribution in sensor time series <span class="memo-tag">SPADE</span></li>
        <li>Foundation model cascades for manufacturing quality monitoring <span class="memo-tag">Cytotherapy &rsquo;26</span></li>
      </ul>
    </div>

    <div class="memo-arrow" aria-hidden="true">
      <svg viewBox="0 0 52 40"><path d="M3 18 C 18 26, 30 12, 46 20"/><path d="M38 13 L47 20 L38 27"/></svg>
    </div>

    <div class="memo memo--3">
      <span class="memo-step">03 &middot; Predict &amp; Control</span>
      <h3>System Prediction &amp; Control</h3>
      <p class="memo-q">Adaptive world models for decision-making under changing conditions</p>
      <ul>
        <li>Knowledge-informed world model adaptation</li>
        <li>Predictive control under environmental shifts <span class="memo-tag">KIWIC</span></li>
      </ul>
    </div>
  </div>

  <p class="memo-next"><b>Future direction:</b> autonomous world model development &mdash; knowledge-informed data acquisition, mechanism discovery, and world model design.</p>

  <div class="apps">
    <div class="app">
      <h4>Healthcare</h4>
      <p>Dental CBCT diagnosis &middot; brain tumor MRI</p>
      <p class="with">University of Pennsylvania &middot; Mayo Clinic</p>
    </div>
    <div class="app">
      <h4>Agriculture</h4>
      <p>Soil-moisture sensing &middot; irrigation control</p>
      <p class="with">University of Nebraska&ndash;Lincoln</p>
    </div>
    <div class="app">
      <h4>Manufacturing</h4>
      <p>Cell therapy quality monitoring &middot; PCB production</p>
      <p class="with">SK hynix &middot; Georgia Tech cell therapy researchers</p>
    </div>
  </div>

  <p style="margin:1.6rem 0 0;"><a class="more-link" href="/research/">More about my research &rarr;</a></p>
</section>

<section class="l-shell home-section">
  <h2 class="section-title">Selected Publications</h2>
  <div class="sel-pub">
    <p class="t">Knowledge-Informed World Model Adaptation for Predictive Irrigation Control under Environmental Shifts</p>
    <p class="a"><strong>Y. Lee</strong>, X. Qiao, Y. Chen, J. Li</p>
    <p class="v"><em>IISE Transactions</em> (submitted).</p>
  </div>
  <div class="sel-pub">
    <p class="t">SPADE: A Large Language Model Framework for Soil Moisture Pattern Recognition and Anomaly Detection in Precision Agriculture</p>
    <p class="a"><strong>Y. Lee</strong>, R.Q. Chen, X. Qiao, Y. Shi, W. Liang, Y. Chen, J. Li</p>
    <p class="v"><em>Computers and Electronics in Agriculture</em> (revised paper under second-round review).</p>
  </div>
  <div class="sel-pub">
    <p class="t">BrainNormalizer: Anatomy-Informed Pseudo-Healthy Brain Reconstruction from Tumor MRI via Edge-Guided ControlNet</p>
    <p class="a">M.G. Kwak, <strong>Y. Lee</strong>, H. Wang, J. Li</p>
    <p class="v"><em>IISE Transactions on Healthcare Systems Engineering</em>, 16(4), 474&ndash;486, 2026.</p>
  </div>
  <div class="sel-pub">
    <p class="t">Foundation Model Cascades Enable Zero-Shot Microscopy Image Analysis for Cell Therapy Manufacturing</p>
    <p class="a">R.Q. Chen, <strong>Y. Lee</strong>, B. Joffe, P.C. Costa, C. Filan, B. Wang, S. Balakirsky, F. Robles, K. Roy, J. Li</p>
    <p class="v"><em>Cytotherapy</em>, 28(5), 102078, 2026.</p>
  </div>
  <div class="sel-pub">
    <p class="t">Oral-Anatomical Knowledge-Informed Semi-Supervised Learning for 3D Dental CBCT Segmentation and Lesion Detection</p>
    <p class="a"><strong>Y. Lee</strong>, M.G. Kwak, R.Q. Chen, H. Yan, M. Mupparapu, F. Lure, F.C. Setzer, J. Li</p>
    <p class="v"><em>IEEE Transactions on Automation Science and Engineering</em>, 22, 11205&ndash;11218, 2025. IISE DAIS Best Paper Finalist, 2024.</p>
  </div>
  <p style="margin:.4rem 0 0;"><a class="more-link" href="/publications/">All publications &rarr;</a></p>
</section>
