<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Boreddy Likitha — AI/ML Engineer</title>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600;700&family=Syne:wght@400;600;700;800&display=swap" rel="stylesheet"/>
<style>
  :root {
    --bg: #0d1117;
    --surface: #161b22;
    --surface2: #21262d;
    --border: #30363d;
    --text: #e6edf3;
    --muted: #8b949e;
    --accent: #58a6ff;
    --green: #3fb950;
    --gold: #e3b341;
    --orange: #f0883e;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Syne', sans-serif;
    line-height: 1.6;
  }

  /* ── TOP FILE BADGE ── */
  .top-badge {
    padding: 28px 40px 0;
  }
  .file-pill {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: var(--surface);
    border: 0.5px solid var(--border);
    border-radius: 20px;
    padding: 5px 16px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    color: var(--green);
  }
  .file-pill::before {
    content: '';
    width: 8px; height: 8px;
    border-radius: 50%;
    background: var(--green);
    box-shadow: 0 0 6px var(--green);
    flex-shrink: 0;
  }

  /* ── HERO ── */
  .hero {
    padding: 22px 40px 0;
  }
  .hero h1 {
    font-size: 56px;
    font-weight: 800;
    letter-spacing: -2px;
    line-height: 1.05;
    margin-bottom: 10px;
  }
  .hero h1 .last { color: var(--accent); }

  .hero-roles {
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px;
    color: var(--muted);
    margin-bottom: 18px;
  }
  .hero-roles span { color: var(--accent); }

  .hero-bio {
    font-size: 15px;
    color: #c9d1d9;
    max-width: 580px;
    line-height: 1.75;
    margin-bottom: 28px;
  }

  /* ── BUTTONS ── */
  .btn-row {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-bottom: 20px;
  }
  .btn {
    display: inline-flex;
    align-items: center;
    gap: 7px;
    padding: 9px 20px;
    border-radius: 8px;
    font-family: 'Syne', sans-serif;
    font-size: 13px;
    font-weight: 700;
    text-decoration: none;
    border: 1px solid var(--border);
    background: var(--surface);
    color: var(--text);
    cursor: pointer;
    transition: border-color 0.15s, background 0.15s, transform 0.12s;
  }
  .btn:hover { border-color: var(--accent); background: var(--surface2); transform: translateY(-1px); }
  .btn.primary { background: #1f6feb; border-color: #1f6feb; color: #fff; }
  .btn.primary:hover { background: #388bfd; border-color: #388bfd; }

  /* ── TAGS ── */
  .tag-row {
    display: flex;
    flex-wrap: wrap;
    gap: 9px;
    margin-bottom: 40px;
    padding: 0 40px;
  }
  .tag {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    padding: 5px 14px;
    border-radius: 20px;
    border: 1px solid;
    font-weight: 600;
  }
  .tag.ai   { color: var(--accent); border-color: #1f3a5e; background: #0d1f35; }
  .tag.full { color: var(--green);  border-color: #1a3d20; background: #0d2010; }
  .tag.open { color: var(--gold);   border-color: #3d2e00; background: #1f1800; }

  /* ── DIVIDER ── */
  .divider {
    border: none;
    border-top: 0.5px solid var(--border);
    margin: 0 40px 32px;
  }

  /* ── SECTION LABEL ── */
  .section-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    color: var(--accent);
    letter-spacing: 2.5px;
    text-transform: uppercase;
    margin: 0 40px 20px;
    display: flex;
    align-items: center;
    gap: 12px;
  }
  .section-label::after {
    content: '';
    flex: 1;
    height: 0.5px;
    background: var(--border);
  }

  /* ── SKILLS GRID ── */
  .skills-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin: 0 40px 40px;
  }
  .skill-card {
    background: var(--surface);
    border: 0.5px solid var(--border);
    border-radius: 12px;
    padding: 18px 20px;
    display: flex;
    align-items: flex-start;
    gap: 14px;
    transition: border-color 0.2s, transform 0.15s;
  }
  .skill-card:hover { border-color: var(--accent); transform: translateY(-2px); }
  .skill-icon {
    font-size: 22px;
    width: 42px;
    height: 42px;
    border-radius: 10px;
    background: var(--surface2);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }
  .skill-info .sk-title {
    font-size: 14px;
    font-weight: 700;
    color: var(--text);
    margin-bottom: 4px;
  }
  .skill-info .sk-desc {
    font-size: 12px;
    color: var(--muted);
    line-height: 1.5;
  }

  /* ── PROJECTS ── */
  .projects {
    display: flex;
    flex-direction: column;
    gap: 16px;
    margin: 0 40px 40px;
  }
  .project-card {
    background: var(--surface);
    border: 0.5px solid var(--border);
    border-radius: 14px;
    padding: 22px 24px;
    position: relative;
    transition: border-color 0.2s, transform 0.15s;
  }
  .project-card:hover { border-color: #444; transform: translateX(3px); }
  .project-card.featured {
    border-color: #1f4080;
    background: linear-gradient(135deg, #161b22 0%, #0d1f35 100%);
  }
  .project-card.featured:hover { border-color: var(--accent); }

  .featured-badge {
    position: absolute;
    top: 18px; right: 20px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    letter-spacing: 1px;
    text-transform: uppercase;
    background: #0d1f35;
    color: var(--accent);
    border: 0.5px solid #1f4080;
    border-radius: 5px;
    padding: 3px 10px;
  }

  .proj-icon { font-size: 22px; margin-bottom: 10px; }
  .proj-title {
    font-size: 17px;
    font-weight: 700;
    color: var(--text);
    margin-bottom: 10px;
    padding-right: 80px;
  }
  .proj-desc {
    font-size: 13px;
    color: var(--muted);
    line-height: 1.65;
    margin-bottom: 16px;
  }
  .chips {
    display: flex;
    flex-wrap: wrap;
    gap: 7px;
  }
  .chip {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    padding: 4px 11px;
    border-radius: 6px;
    background: var(--bg);
    border: 0.5px solid var(--border);
    color: var(--muted);
    transition: border-color 0.15s, color 0.15s;
    cursor: default;
  }
  .chip:hover { border-color: var(--accent); color: var(--accent); }

  /* ── TECH STACK ── */
  .stack-grid {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 14px;
    margin: 0 40px 40px;
  }
  .stack-col {
    background: var(--surface);
    border: 0.5px solid var(--border);
    border-radius: 12px;
    padding: 18px 20px;
  }
  .stack-col-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 14px;
    padding-bottom: 10px;
    border-bottom: 0.5px solid var(--border);
  }
  .stack-item {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 13px;
    color: var(--muted);
    padding: 5px 0;
    border-bottom: 0.5px solid #1a1f27;
    transition: color 0.15s;
  }
  .stack-item:last-child { border-bottom: none; }
  .stack-item:hover { color: var(--text); }
  .stack-item::before { content: '●'; color: var(--accent); font-size: 6px; flex-shrink: 0; }

  /* ── FOOTER ── */
  .footer {
    background: var(--surface);
    border-top: 0.5px solid var(--border);
    padding: 22px 40px;
    text-align: center;
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    color: var(--muted);
    letter-spacing: 1px;
  }
  .footer .hl { color: var(--gold); }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to   { opacity: 1; transform: translateY(0); }
  }
  .hero         { animation: fadeUp 0.5s ease both; }
  .btn-row      { animation: fadeUp 0.5s 0.1s ease both; opacity: 0; animation-fill-mode: forwards; }
  .tag-row      { animation: fadeUp 0.5s 0.2s ease both; opacity: 0; animation-fill-mode: forwards; }
  .skills-grid  { animation: fadeUp 0.5s 0.3s ease both; opacity: 0; animation-fill-mode: forwards; }
  .projects     { animation: fadeUp 0.5s 0.4s ease both; opacity: 0; animation-fill-mode: forwards; }
  .stack-grid   { animation: fadeUp 0.5s 0.5s ease both; opacity: 0; animation-fill-mode: forwards; }

  @media (max-width: 640px) {
    .hero h1 { font-size: 36px; }
    .hero, .top-badge, .divider, .section-label, .tag-row { padding-left: 20px; padding-right: 20px; margin-left: 0; margin-right: 0; }
    .skills-grid, .stack-grid { grid-template-columns: 1fr; margin: 0 20px 32px; }
    .projects { margin: 0 20px 32px; }
    .btn-row { padding: 0 20px; }
    .stack-grid { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<!-- TOP FILE BADGE -->
<div class="top-badge">
  <span class="file-pill">open_to_opportunities.py</span>
</div>

<!-- HERO -->
<div class="hero" style="padding:22px 40px 28px;">
  <h1>Boreddy <span class="last">Likitha</span></h1>
  <div class="hero-roles">AI/ML Engineer · <span>Data Scientist</span> · Full Stack Developer</div>
  <p class="hero-bio">
    CS undergrad passionate about intelligent systems — building AI-powered
    applications, data analytics dashboards, and production-grade LLM pipelines.
    Learning by building, one real problem at a time.
  </p>
  <div class="btn-row">
    <a href="#" class="btn primary">🔗 LinkedIn</a>
    <a href="#" class="btn">□ Portfolio</a>
    <a href="#" class="btn">✉ Email</a>
    <a href="#" class="btn">⌨ Resume</a>
  </div>
</div>

<!-- TAGS -->
<div class="tag-row">
  <span class="tag ai">🤖 AI · LLM · Data Science</span>
  <span class="tag full">Full Stack Builder</span>
  <span class="tag open">Open to Internships</span>
</div>

<!-- 01 ABOUT -->
<hr class="divider"/>
<div class="section-label">01 — About</div>
<div class="skills-grid">
  <div class="skill-card">
    <div class="skill-icon">🧠</div>
    <div class="skill-info">
      <div class="sk-title">AI / LLM Systems</div>
      <div class="sk-desc">RAG pipelines, LLM fine-tuning, multi-agent systems, semantic search</div>
    </div>
  </div>
  <div class="skill-card">
    <div class="skill-icon">📊</div>
    <div class="skill-info">
      <div class="sk-title">Data Science & BI</div>
      <div class="sk-desc">EDA, Power BI dashboards, DAX measures, business intelligence</div>
    </div>
  </div>
  <div class="skill-card">
    <div class="skill-icon">✈️</div>
    <div class="skill-info">
      <div class="sk-title">AI Agent Development</div>
      <div class="sk-desc">Autonomous travel agents, LLM orchestration, tool-use pipelines</div>
    </div>
  </div>
  <div class="skill-card">
    <div class="skill-icon">🌐</div>
    <div class="skill-info">
      <div class="sk-title">Full Stack</div>
      <div class="sk-desc">Next.js · Node.js · Docker · microservices architecture</div>
    </div>
  </div>
</div>

<!-- 02 PROJECTS -->
<hr class="divider"/>
<div class="section-label">02 — Projects</div>
<div class="projects">

  <!-- Featured -->
  <div class="project-card featured">
    <div class="featured-badge">FEATURED</div>
    <div class="proj-icon">🚀</div>
    <div class="proj-title">AI Mock Interview Trainer — Placement Assistant</div>
    <p class="proj-desc">
      Production-grade AI-native platform that simulates real technical interviews with voice interaction, dynamic DSA
      challenges, and ATS resume intelligence. Microservices architecture with Kong API Gateway — 5 specialised
      services (Auth, Resume, Interview, DSA, AI Engine) backed by PostgreSQL, Redis, and MongoDB. RAG-powered
      semantic retrieval for personalised, grounded feedback.
    </p>
    <div class="chips">
      <span class="chip">LLM + RAG</span>
      <span class="chip">Vector Store</span>
      <span class="chip">Microservices</span>
      <span class="chip">Kong Gateway</span>
      <span class="chip">Next.js</span>
      <span class="chip">Docker / K8s</span>
      <span class="chip">PostgreSQL · Redis · MongoDB</span>
      <span class="chip">Python · FastAPI</span>
    </div>
  </div>

  <!-- AI Travel Agent -->
  <div class="project-card">
    <div class="proj-icon">✈️</div>
    <div class="proj-title">AI Travel Agent</div>
    <p class="proj-desc">
      Autonomous LLM-powered travel planning agent that understands natural language trip requests and orchestrates
      search, booking, and itinerary generation. Uses tool-calling to fetch live data, reason over options, and produce
      personalised travel plans end-to-end.
    </p>
    <div class="chips">
      <span class="chip">LLM Agents</span>
      <span class="chip">Tool Calling</span>
      <span class="chip">Orchestration</span>
      <span class="chip">Python</span>
      <span class="chip">Itinerary Generation</span>
    </div>
  </div>

  <!-- Pizza -->
  <div class="project-card">
    <div class="proj-icon">🍕</div>
    <div class="proj-title">Pizza Sales Analytics — Power BI Dashboard</div>
    <p class="proj-desc">
      End-to-end business intelligence dashboard analysing pizza sales performance — revenue trends, best-selling
      categories, order volume by size, and top/bottom performing products. Built with Power BI Desktop using DAX
      calculated measures, interactive slicers, and clean data modelling from a real-world sales dataset.
    </p>
    <div class="chips">
      <span class="chip">Power BI</span>
      <span class="chip">DAX</span>
      <span class="chip">Data Modelling</span>
      <span class="chip">Business Intelligence</span>
      <span class="chip">Sales Analytics</span>
    </div>
  </div>

</div>

<!-- 03 TECH STACK -->
<hr class="divider"/>
<div class="section-label">03 — Tech Stack</div>
<div class="stack-grid">

  <div class="stack-col">
    <div class="stack-col-label">AI · ML · LLM</div>
    <div class="stack-item">PyTorch · HuggingFace</div>
    <div class="stack-item">LangChain · RAG</div>
    <div class="stack-item">LLM Fine-tuning</div>
    <div class="stack-item">Scikit-Learn · OpenCV</div>
    <div class="stack-item">Pandas · NumPy</div>
  </div>

  <div class="stack-col">
    <div class="stack-col-label">Backend · DevOps</div>
    <div class="stack-item">Python · FastAPI</div>
    <div class="stack-item">Java · Spring Boot</div>
    <div class="stack-item">Docker · Kubernetes</div>
    <div class="stack-item">PostgreSQL · Oracle DB</div>
    <div class="stack-item">Redis · MongoDB</div>
  </div>

  <div class="stack-col">
    <div class="stack-col-label">Frontend · Analytics</div>
    <div class="stack-item">React · Next.js</div>
    <div class="stack-item">JavaScript · HTML · CSS</div>
    <div class="stack-item">Power BI · DAX</div>
    <div class="stack-item">Git · Linux</div>
    <div class="stack-item">Postman · VS Code</div>
  </div>

</div>

<!-- FOOTER -->
<div class="footer">
  <span class="hl">⚡</span>
  Open to AI/ML · Data Science · Internships · Collaborations
  <span class="hl">⚡</span>
</div>

</body>
</html>
