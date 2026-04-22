
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FORMA — Your Body, Refined</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
:root {
  --cream: #FAF7F2;
  --blush: #E8C4B0;
  --rose: #C97B63;
  --deep: #3D2B24;
  --muted: #8A7570;
  --sage: #8FA68B;
  --sage-light: #D4E3D1;
  --white: #FFFFFF;
  --card: rgba(255,255,255,0.75);
  --border: rgba(61,43,36,0.1);
  --shadow: 0 4px 32px rgba(61,43,36,0.08);
}

* { margin:0; padding:0; box-sizing:border-box; }

body {
  font-family: 'DM Sans', sans-serif;
  background: var(--cream);
  color: var(--deep);
  min-height: 100vh;
  font-size: 14px;
  line-height: 1.6;
}

/* ── NAV ── */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  background: rgba(250,247,242,0.92);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
  display: flex; align-items: center; justify-content: space-between;
  padding: 0 24px; height: 60px;
}
.nav-logo {
  font-family: 'Cormorant Garamond', serif;
  font-size: 22px; font-weight: 600; letter-spacing: 3px;
  color: var(--rose);
}
.nav-tabs {
  display: flex; gap: 4px;
  overflow-x: auto; -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
}
.nav-tabs::-webkit-scrollbar { display: none; }
.nav-tab {
  padding: 6px 14px; border-radius: 20px; border: none;
  background: transparent; color: var(--muted); cursor: pointer;
  font-family: 'DM Sans', sans-serif; font-size: 12px; font-weight: 500;
  letter-spacing: 0.5px; white-space: nowrap;
  transition: all 0.2s;
}
.nav-tab.active, .nav-tab:hover {
  background: var(--rose); color: white;
}

/* ── PAGES ── */
.page { display: none; padding: 80px 20px 100px; max-width: 780px; margin: 0 auto; }
.page.active { display: block; }

/* ── SECTION TITLE ── */
.section-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 32px; font-weight: 300; letter-spacing: 1px;
  color: var(--deep); margin-bottom: 4px;
}
.section-subtitle {
  color: var(--muted); font-size: 13px; margin-bottom: 28px;
}

/* ── CARDS ── */
.card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 22px;
  box-shadow: var(--shadow);
  margin-bottom: 16px;
}
.card-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 18px; font-weight: 600; margin-bottom: 12px;
  color: var(--deep);
}

/* ── DASHBOARD ── */
.stats-grid {
  display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px;
  margin-bottom: 16px;
}
.stat-card {
  background: white; border: 1px solid var(--border);
  border-radius: 16px; padding: 16px 12px; text-align: center;
}
.stat-value { font-size: 22px; font-weight: 500; color: var(--rose); }
.stat-label { font-size: 11px; color: var(--muted); margin-top: 2px; letter-spacing: 0.5px; }
.stat-goal { font-size: 10px; color: var(--sage); margin-top: 3px; }

.progress-bar-wrap { margin-bottom: 14px; }
.progress-label { display: flex; justify-content: space-between; font-size: 12px; margin-bottom: 5px; color: var(--muted); }
.progress-label span:first-child { color: var(--deep); font-weight: 500; }
.progress-bar { background: var(--sage-light); border-radius: 100px; height: 8px; overflow: hidden; }
.progress-fill { height: 100%; border-radius: 100px; background: linear-gradient(90deg, var(--rose), var(--blush)); transition: width 0.8s; }

.today-badge {
  display: inline-flex; align-items: center; gap: 6px;
  background: var(--rose); color: white;
  padding: 4px 12px; border-radius: 20px; font-size: 11px; font-weight: 500;
  margin-bottom: 10px; letter-spacing: 0.5px;
}
.today-badge::before { content: '●'; font-size: 8px; }

.workout-preview {
  display: flex; flex-direction: column; gap: 8px;
}
.exercise-row {
  display: flex; align-items: center; gap: 12px;
  padding: 10px 14px; background: var(--cream);
  border-radius: 12px; font-size: 13px;
}
.exercise-icon {
  width: 36px; height: 36px; border-radius: 10px;
  background: linear-gradient(135deg, var(--blush), var(--rose));
  display: flex; align-items: center; justify-content: center;
  font-size: 16px; flex-shrink: 0;
}
.exercise-name { font-weight: 500; flex: 1; }
.exercise-sets { color: var(--rose); font-size: 12px; font-weight: 500; }

.cycle-banner {
  background: linear-gradient(135deg, #F5D5CB, #F9E8E2);
  border: 1px solid #E8C4B0; border-radius: 16px; padding: 16px;
  margin-bottom: 16px; display: flex; align-items: center; gap: 12px;
}
.cycle-icon { font-size: 28px; }
.cycle-text h4 { font-size: 14px; font-weight: 500; color: var(--deep); }
.cycle-text p { font-size: 12px; color: var(--muted); }

/* ── WEEK PLAN ── */
.day-tabs {
  display: flex; gap: 6px; overflow-x: auto; padding-bottom: 8px; margin-bottom: 20px;
  scrollbar-width: none;
}
.day-tabs::-webkit-scrollbar { display: none; }
.day-btn {
  flex-shrink: 0; padding: 8px 16px; border-radius: 20px; border: 1.5px solid var(--border);
  background: white; color: var(--muted); cursor: pointer;
  font-family: 'DM Sans', sans-serif; font-size: 12px; font-weight: 500;
  transition: all 0.2s;
}
.day-btn.active { background: var(--deep); color: white; border-color: var(--deep); }
.day-btn.rest-day { border-color: var(--sage-light); color: var(--sage); }
.day-content { display: none; }
.day-content.active { display: block; }

.exercise-card {
  background: white; border: 1px solid var(--border);
  border-radius: 20px; padding: 20px; margin-bottom: 14px;
  transition: box-shadow 0.2s;
}
.exercise-card:hover { box-shadow: 0 8px 32px rgba(201,123,99,0.12); }

.ex-header { display: flex; gap: 14px; align-items: flex-start; margin-bottom: 14px; }
.ex-visual {
  width: 70px; height: 70px; border-radius: 14px; flex-shrink: 0;
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  font-size: 28px; position: relative; overflow: hidden;
}
.ex-visual.glute { background: linear-gradient(135deg, #F5D5CB, #E8A090); }
.ex-visual.upper { background: linear-gradient(135deg, #D4E3D1, #A8C4A4); }
.ex-visual.core { background: linear-gradient(135deg, #D6CCF0, #B8A8DC); }
.ex-visual.cardio { background: linear-gradient(135deg, #FFE4B5, #F4C56A); }

.ex-info h3 { font-size: 15px; font-weight: 500; margin-bottom: 4px; }
.ex-meta { display: flex; gap: 8px; flex-wrap: wrap; }
.ex-tag {
  padding: 2px 10px; border-radius: 20px; font-size: 11px; font-weight: 500;
}
.ex-tag.sets { background: #FFF0EB; color: var(--rose); }
.ex-tag.muscle { background: var(--sage-light); color: #4A7046; }

.ex-sets-detail {
  display: grid; grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
  gap: 8px; margin-bottom: 14px;
}
.set-item {
  text-align: center; padding: 8px; background: var(--cream);
  border-radius: 10px;
}
.set-num { font-size: 11px; color: var(--muted); }
.set-val { font-weight: 500; font-size: 13px; color: var(--deep); }

.cue-box {
  background: linear-gradient(135deg, #FFF5F2, #FFF0EB);
  border-left: 3px solid var(--rose);
  border-radius: 0 12px 12px 0;
  padding: 10px 14px; font-size: 12px; color: var(--deep); line-height: 1.6;
}
.cue-box strong { color: var(--rose); }

/* ── MUSCLE DIAGRAM ── */
.body-diagram {
  display: flex; justify-content: center; gap: 30px; margin: 20px 0;
}
.body-figure { text-align: center; }
.body-svg { width: 120px; height: 200px; }
.body-label { font-size: 11px; color: var(--muted); margin-top: 4px; }

/* ── LIBRARY ── */
.lib-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
.lib-card {
  background: white; border: 1px solid var(--border); border-radius: 16px;
  overflow: hidden; cursor: pointer; transition: all 0.2s;
}
.lib-card:hover { transform: translateY(-2px); box-shadow: var(--shadow); }
.lib-thumb {
  height: 100px; display: flex; align-items: center; justify-content: center; font-size: 40px;
}
.lib-thumb.glute { background: linear-gradient(135deg, #F5D5CB, #E8A090); }
.lib-thumb.upper { background: linear-gradient(135deg, #D4E3D1, #A8C4A4); }
.lib-thumb.core { background: linear-gradient(135deg, #D6CCF0, #B8A8DC); }
.lib-thumb.legs { background: linear-gradient(135deg, #D4E8F5, #90B8D4); }
.lib-info { padding: 12px; }
.lib-name { font-weight: 500; font-size: 13px; margin-bottom: 3px; }
.lib-muscle { font-size: 11px; color: var(--muted); }

.lib-detail { display: none; }
.lib-detail.active { display: block; }
.back-btn {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 8px 14px; border-radius: 20px; border: 1px solid var(--border);
  background: white; cursor: pointer; font-size: 12px; color: var(--muted);
  margin-bottom: 16px; font-family: 'DM Sans', sans-serif;
}
.muscle-chips { display: flex; flex-wrap: wrap; gap: 6px; margin: 12px 0; }
.muscle-chip {
  padding: 4px 12px; border-radius: 20px; font-size: 11px; font-weight: 500;
  background: var(--sage-light); color: #4A7046;
}
.muscle-chip.primary { background: #FFF0EB; color: var(--rose); }
.steps-list { counter-reset: steps; }
.steps-list li {
  counter-increment: steps; padding: 10px 0; border-bottom: 1px solid var(--border);
  font-size: 13px; display: flex; gap: 12px; align-items: flex-start;
}
.steps-list li::before {
  content: counter(steps); min-width: 24px; height: 24px;
  background: var(--rose); color: white; border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-size: 11px; font-weight: 600; flex-shrink: 0; margin-top: 1px;
}

/* ── CARDIO ── */
.cardio-card {
  background: linear-gradient(135deg, #3D2B24, #5A3D33);
  color: white; border-radius: 24px; padding: 28px; margin-bottom: 16px;
  position: relative; overflow: hidden;
}
.cardio-card::before {
  content: ''; position: absolute; top: -40px; right: -40px;
  width: 180px; height: 180px; border-radius: 50%;
  background: rgba(232,196,176,0.12);
}
.cardio-card h3 { font-family: 'Cormorant Garamond', serif; font-size: 22px; margin-bottom: 20px; }
.cardio-metrics { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-bottom: 20px; }
.cardio-metric { text-align: center; }
.cardio-val { font-size: 28px; font-weight: 300; color: var(--blush); }
.cardio-unit { font-size: 11px; opacity: 0.7; }
.cardio-label { font-size: 12px; margin-top: 4px; opacity: 0.8; }

.phase-cards { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; }
.phase-card {
  background: white; border: 1px solid var(--border); border-radius: 14px; padding: 14px;
}
.phase-tag { font-size: 10px; color: var(--rose); font-weight: 600; letter-spacing: 1px; margin-bottom: 4px; }
.phase-title { font-weight: 500; font-size: 13px; margin-bottom: 6px; }
.phase-desc { font-size: 12px; color: var(--muted); line-height: 1.5; }

/* ── NUTRITION ── */
.macro-ring-wrap {
  display: flex; align-items: center; gap: 20px; padding: 20px;
  background: white; border-radius: 20px; margin-bottom: 16px;
  border: 1px solid var(--border);
}
.ring-chart { position: relative; width: 90px; height: 90px; flex-shrink: 0; }
.ring-chart svg { transform: rotate(-90deg); }
.ring-center {
  position: absolute; inset: 0; display: flex; flex-direction: column;
  align-items: center; justify-content: center;
}
.ring-kcal { font-size: 16px; font-weight: 500; color: var(--deep); }
.ring-unit { font-size: 9px; color: var(--muted); }
.macro-list { flex: 1; }
.macro-item { display: flex; justify-content: space-between; align-items: center; padding: 5px 0; }
.macro-dot { width: 8px; height: 8px; border-radius: 50%; margin-right: 8px; display: inline-block; }
.macro-name { font-size: 12px; color: var(--muted); }
.macro-g { font-weight: 500; font-size: 13px; }

.timing-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 16px; }
.timing-card {
  background: white; border: 1px solid var(--border); border-radius: 14px; padding: 14px;
  text-align: center;
}
.timing-icon { font-size: 24px; margin-bottom: 6px; }
.timing-time { font-size: 10px; color: var(--rose); font-weight: 600; letter-spacing: 0.5px; margin-bottom: 3px; }
.timing-title { font-size: 12px; font-weight: 500; margin-bottom: 4px; }
.timing-desc { font-size: 11px; color: var(--muted); line-height: 1.4; }

.meal-ideas { display: flex; flex-direction: column; gap: 10px; }
.meal-item {
  display: flex; gap: 12px; align-items: center;
  background: white; border: 1px solid var(--border); border-radius: 14px; padding: 14px;
}
.meal-emoji { font-size: 28px; }
.meal-info h4 { font-size: 13px; font-weight: 500; margin-bottom: 2px; }
.meal-info p { font-size: 11px; color: var(--muted); }
.meal-macros { margin-left: auto; text-align: right; }
.meal-macros span { display: block; font-size: 11px; color: var(--rose); font-weight: 500; }
.meal-macros small { font-size: 10px; color: var(--muted); }

/* ── CYCLE ── */
.cycle-phase-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-bottom: 16px; }
.cycle-phase {
  border-radius: 18px; padding: 18px; position: relative; overflow: hidden;
}
.cycle-phase.follicular { background: linear-gradient(135deg, #FFF0EB, #F5D5CB); border: 1px solid #E8C4B0; }
.cycle-phase.ovulation { background: linear-gradient(135deg, #FFF8E7, #FFE4B5); border: 1px solid #F4C56A; }
.cycle-phase.luteal { background: linear-gradient(135deg, #F0F5FF, #D6CCF0); border: 1px solid #B8A8DC; }
.cycle-phase.menstrual { background: linear-gradient(135deg, #F5F5F5, #E8E8E8); border: 1px solid #D0D0D0; }
.phase-name { font-family: 'Cormorant Garamond', serif; font-size: 16px; font-weight: 600; margin-bottom: 3px; }
.phase-days { font-size: 11px; opacity: 0.7; margin-bottom: 8px; }
.phase-intensity {
  display: inline-block; padding: 2px 10px; border-radius: 20px;
  font-size: 10px; font-weight: 600; letter-spacing: 0.5px; margin-bottom: 8px;
}
.phase-intensity.high { background: var(--rose); color: white; }
.phase-intensity.med { background: #F4C56A; color: #5A4000; }
.phase-intensity.low { background: #B8A8DC; color: #3D2B5A; }
.phase-intensity.rest { background: #D0D0D0; color: #555; }
.phase-tips { list-style: none; }
.phase-tips li { font-size: 12px; padding: 3px 0; opacity: 0.85; }
.phase-tips li::before { content: '→ '; color: var(--rose); }

.cycle-selector {
  display: flex; gap: 10px; margin-bottom: 20px; flex-wrap: wrap;
}
.phase-select-btn {
  padding: 8px 16px; border-radius: 20px; border: 1.5px solid var(--border);
  background: white; color: var(--muted); cursor: pointer;
  font-family: 'DM Sans', sans-serif; font-size: 12px; font-weight: 500;
  transition: all 0.2s;
}
.phase-select-btn.active { background: var(--rose); color: white; border-color: var(--rose); }
.cycle-workout-card { display: none; }
.cycle-workout-card.active { display: block; }

/* ── BOTTOM NAV (mobile) ── */
.bottom-nav {
  display: none; position: fixed; bottom: 0; left: 0; right: 0;
  background: white; border-top: 1px solid var(--border);
  padding: 8px 0 env(safe-area-inset-bottom);
  z-index: 100;
}
.bottom-nav-inner { display: flex; justify-content: space-around; }
.bn-btn {
  display: flex; flex-direction: column; align-items: center; gap: 3px;
  background: none; border: none; cursor: pointer;
  font-family: 'DM Sans', sans-serif; font-size: 10px; color: var(--muted);
  padding: 4px 8px; border-radius: 12px; transition: color 0.2s;
}
.bn-btn.active { color: var(--rose); }
.bn-icon { font-size: 20px; }

/* ── RESPONSIVE ── */
@media (max-width: 600px) {
  nav { display: none; }
  .bottom-nav { display: block; }
  .page { padding: 20px 16px 90px; }
  .stats-grid { grid-template-columns: repeat(3, 1fr); gap: 8px; }
  .lib-grid { grid-template-columns: repeat(2, 1fr); }
  .phase-cards { grid-template-columns: 1fr; }
  .timing-grid { grid-template-columns: repeat(3, 1fr); }
  .cycle-phase-grid { grid-template-columns: 1fr 1fr; }
}
@media (min-width: 601px) {
  .bottom-nav { display: none; }
}

/* ── ANIMATIONS ── */
.page.active .card, .page.active .exercise-card,
.page.active .lib-card, .page.active .cycle-phase {
  animation: fadeUp 0.4s ease both;
}
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(16px); }
  to { opacity: 1; transform: translateY(0); }
}
.page.active .card:nth-child(2) { animation-delay: 0.05s; }
.page.active .card:nth-child(3) { animation-delay: 0.1s; }
.page.active .card:nth-child(4) { animation-delay: 0.15s; }

/* ── WORKOUT TIMER ── */
.timer-badge {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 4px 12px; background: var(--sage-light); color: #4A7046;
  border-radius: 20px; font-size: 11px; font-weight: 500; margin-top: 8px;
}

/* ── INPUT LOGGER ── */
.log-inputs { display: flex; gap: 8px; margin-top: 12px; }
.log-input {
  flex: 1; padding: 8px 12px; border: 1px solid var(--border);
  border-radius: 10px; font-size: 13px; font-family: 'DM Sans', sans-serif;
  background: var(--cream); color: var(--deep);
}
.log-btn {
  padding: 8px 16px; background: var(--rose); color: white;
  border: none; border-radius: 10px; cursor: pointer;
  font-family: 'DM Sans', sans-serif; font-size: 12px; font-weight: 500;
}

/* ── DECORATIVE ── */
.hero-accent {
  font-family: 'Cormorant Garamond', serif; font-style: italic;
  font-size: 13px; color: var(--rose); margin-bottom: 6px; display: block;
}

.divider {
  height: 1px; background: var(--border); margin: 20px 0;
}

.tip-pill {
  display: inline-flex; align-items: center; gap: 6px;
  background: var(--sage-light); color: #4A7046;
  padding: 6px 14px; border-radius: 20px; font-size: 12px; margin-bottom: 12px;
}
</style>
</head>
<body>

<!-- TOP NAV (desktop) -->
<nav>
  <div class="nav-logo">FORMA</div>
  <div class="nav-tabs">
    <button class="nav-tab active" onclick="showPage('dashboard',this)">Dashboard</button>
    <button class="nav-tab" onclick="showPage('workout',this)">Workout Plan</button>
    <button class="nav-tab" onclick="showPage('library',this)">Exercise Library</button>
    <button class="nav-tab" onclick="showPage('cardio',this)">Cardio</button>
    <button class="nav-tab" onclick="showPage('nutrition',this)">Nutrition</button>
    <button class="nav-tab" onclick="showPage('cycle',this)">Cycle Mode</button>
  </div>
</nav>

<!-- ═══════════════════════════════════════════
     PAGE 1: DASHBOARD
════════════════════════════════════════════ -->
<div id="dashboard" class="page active">
  <span class="hero-accent">Good morning, gorgeous 🌸</span>
  <h1 class="section-title">Your Dashboard</h1>
  <p class="section-subtitle">Week 1 · Hourglass Program</p>

  <!-- Stats -->
  <div class="stats-grid">
    <div class="stat-card">
      <div class="stat-value">56.4</div>
      <div class="stat-label">WEIGHT kg</div>
    </div>
    <div class="stat-card">
      <div class="stat-value">30.4%</div>
      <div class="stat-label">BODY FAT</div>
      <div class="stat-goal">goal: 22%</div>
    </div>
    <div class="stat-card">
      <div class="stat-value">27"</div>
      <div class="stat-label">WAIST</div>
      <div class="stat-goal">goal: 24"</div>
    </div>
    <div class="stat-card">
      <div class="stat-value">27.3%</div>
      <div class="stat-label">MUSCLE</div>
    </div>
    <div class="stat-card">
      <div class="stat-value">37.5"</div>
      <div class="stat-label">HIPS</div>
      <div class="stat-goal">keep ≥36"</div>
    </div>
    <div class="stat-card">
      <div class="stat-value">4</div>
      <div class="stat-label">VISCERAL</div>
      <div class="stat-goal">goal: 1</div>
    </div>
  </div>

  <!-- Progress Bars -->
  <div class="card">
    <div class="card-title">Body Composition Goals</div>
    <div class="progress-bar-wrap">
      <div class="progress-label"><span>Body Fat</span><span>30.4% → 22%</span></div>
      <div class="progress-bar"><div class="progress-fill" style="width:10%"></div></div>
    </div>
    <div class="progress-bar-wrap">
      <div class="progress-label"><span>Waist Measurement</span><span>27" → 24"</span></div>
      <div class="progress-bar"><div class="progress-fill" style="width:8%"></div></div>
    </div>
    <div class="progress-bar-wrap">
      <div class="progress-label"><span>Muscle Mass</span><span>27.3% → 32%</span></div>
      <div class="progress-bar"><div class="progress-fill" style="width:12%"></div></div>
    </div>
    <div class="progress-bar-wrap">
      <div class="progress-label"><span>Body Age</span><span>32 → 18</span></div>
      <div class="progress-bar"><div class="progress-fill" style="width:5%"></div></div>
    </div>
  </div>

  <!-- Today's workout -->
  <div class="card">
    <div class="today-badge">TODAY — DAY 1</div>
    <div class="card-title">Glute Focus + Leg Press</div>
    <div class="workout-preview">
      <div class="exercise-row">
        <div class="exercise-icon">🍑</div>
        <div class="exercise-name">Smith Machine Hip Thrust</div>
        <div class="exercise-sets">4×12</div>
      </div>
      <div class="exercise-row">
        <div class="exercise-icon">🦵</div>
        <div class="exercise-name">Leg Press (Feet High)</div>
        <div class="exercise-sets">4×15</div>
      </div>
      <div class="exercise-row">
        <div class="exercise-icon">💎</div>
        <div class="exercise-name">Romanian Deadlift</div>
        <div class="exercise-sets">3×12</div>
      </div>
      <div class="exercise-row">
        <div class="exercise-icon">🔥</div>
        <div class="exercise-name">Cable Kickbacks</div>
        <div class="exercise-sets">3×15</div>
      </div>
      <div class="exercise-row">
        <div class="exercise-icon">🚶</div>
        <div class="exercise-name">Incline Walk (Post-workout)</div>
        <div class="exercise-sets">30 min</div>
      </div>
    </div>
  </div>

  <!-- Cycle banner -->
  <div class="cycle-banner">
    <div class="cycle-icon">🌸</div>
    <div class="cycle-text">
      <h4>Cycle Mode Active</h4>
      <p>Log your period start date in Cycle Mode to auto-adjust intensity.</p>
    </div>
  </div>

  <!-- Log -->
  <div class="card">
    <div class="card-title">Log Today's Weight</div>
    <div class="log-inputs">
      <input type="number" class="log-input" placeholder="e.g. 56.2 kg" id="weightInput">
      <input type="text" class="log-input" placeholder="Waist (inches)" id="waistInput">
      <button class="log-btn" onclick="logData()">Save</button>
    </div>
    <div id="logMsg" style="font-size:12px;color:var(--sage);margin-top:8px;"></div>
  </div>
</div>

<!-- ═══════════════════════════════════════════
     PAGE 2: WORKOUT PLAN
════════════════════════════════════════════ -->
<div id="workout" class="page">
  <h1 class="section-title">Weekly Plan</h1>
  <p class="section-subtitle">Hourglass · 4-Day Program · Fat Loss + Glute Build</p>

  <div class="day-tabs">
    <button class="day-btn active" onclick="showDay('d1',this)">Day 1 🍑</button>
    <button class="day-btn" onclick="showDay('d2',this)">Day 2 💪</button>
    <button class="day-btn" onclick="showDay('d3',this)">Day 3 🔥</button>
    <button class="day-btn" onclick="showDay('d4',this)">Day 4 ⭐</button>
    <button class="day-btn rest-day" onclick="showDay('d5',this)">Day 5 Rest</button>
  </div>

  <!-- DAY 1: GLUTES -->
  <div id="d1" class="day-content active">
    <div class="tip-pill">🍑 Priority: Glute Build + Lower Body</div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual glute">🍑</div>
        <div class="ex-info">
          <h3>Smith Machine Hip Thrust</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">4 Sets × 12 Reps</span>
            <span class="ex-tag muscle">Glutes Max</span>
          </div>
        </div>
      </div>
      <div class="ex-sets-detail">
        <div class="set-item"><div class="set-num">Warm-up</div><div class="set-val">2×15 light</div></div>
        <div class="set-item"><div class="set-num">Working</div><div class="set-val">4×12 heavy</div></div>
        <div class="set-item"><div class="set-num">Rest</div><div class="set-val">90 sec</div></div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Drive hips up by squeezing glutes HARD at the top — hold 1 second. Feet flat, shoulder-width apart. Chin tucked, ribs down. <em>Think: push the floor away with your heels.</em> Keep upper back on bench, don't hyperextend your lower back.
      </div>
      <div class="timer-badge">⏱ 90 sec rest between sets</div>
    </div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual glute">🦵</div>
        <div class="ex-info">
          <h3>Leg Press — High Foot Placement</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">4 Sets × 15 Reps</span>
            <span class="ex-tag muscle">Glutes + Hamstrings</span>
          </div>
        </div>
      </div>
      <div class="ex-sets-detail">
        <div class="set-item"><div class="set-num">Position</div><div class="set-val">Feet High</div></div>
        <div class="set-item"><div class="set-num">Width</div><div class="set-val">Hip-width</div></div>
        <div class="set-item"><div class="set-num">Rest</div><div class="set-val">90 sec</div></div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Place feet in the TOP third of the platform, hip-width apart. Lower slowly (3 counts), press through heels — NOT toes. Don't lock knees at top. This foot position shifts load from quads to glutes/hamstrings.
      </div>
    </div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual glute">💎</div>
        <div class="ex-info">
          <h3>Romanian Deadlift (Dumbbells)</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">3 Sets × 12 Reps</span>
            <span class="ex-tag muscle">Hamstrings + Glutes</span>
          </div>
        </div>
      </div>
      <div class="ex-sets-detail">
        <div class="set-item"><div class="set-num">Tempo</div><div class="set-val">3-1-1</div></div>
        <div class="set-item"><div class="set-num">Range</div><div class="set-val">Below knee</div></div>
        <div class="set-item"><div class="set-num">Rest</div><div class="set-val">75 sec</div></div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Hinge at hips — send your bum BACKWARD, not down. Keep dumbbells close to legs, soft knee bend. Feel the stretch in hamstrings, then squeeze glutes to stand. Flat back the whole way.
      </div>
    </div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual glute">🔥</div>
        <div class="ex-info">
          <h3>Cable Kickbacks (Dual Cable Cross)</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">3 Sets × 15 Reps each</span>
            <span class="ex-tag muscle">Glute Max</span>
          </div>
        </div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Attach ankle cuff to low cable. Lean forward slightly holding the machine. Kick leg straight back — squeeze hard at top. Control the return. No hip swinging! Quality > weight.
      </div>
      <div class="timer-badge">💡 Finish with 3-min glute stretch each side</div>
    </div>
  </div>

  <!-- DAY 2: UPPER BODY -->
  <div id="d2" class="day-content">
    <div class="tip-pill">💪 Upper Body — Chest + Back + Shoulders</div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual upper">🏋️</div>
        <div class="ex-info">
          <h3>Smith Machine Incline Press</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">4 Sets × 10 Reps</span>
            <span class="ex-tag muscle">Upper Chest</span>
          </div>
        </div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Set bench to 30°. Grip slightly wider than shoulder-width. Lower bar to upper chest slowly (2 sec), press up powerfully. Maintain chest-up posture. <em>Lifts and shapes upper chest without reducing size.</em>
      </div>
    </div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual upper">🦅</div>
        <div class="ex-info">
          <h3>Lat Pulldown (Wide Grip)</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">4 Sets × 12 Reps</span>
            <span class="ex-tag muscle">Lats + Rear Delts</span>
          </div>
        </div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Lean back 15°, pull bar to upper chest by driving elbows DOWN and BACK. Squeeze shoulder blades. Slow release (3 sec). Creates the V-taper that makes the waist look smaller!
      </div>
    </div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual upper">💫</div>
        <div class="ex-info">
          <h3>Cable Lateral Raises</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">3 Sets × 15 Reps</span>
            <span class="ex-tag muscle">Side Delts</span>
          </div>
        </div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Use low cable, slight forward lean. Lead with elbows, raise to shoulder height. Pause at top. <em>Wide shoulders = smaller-looking waist. This is your hourglass secret weapon.</em>
      </div>
    </div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual upper">🌊</div>
        <div class="ex-info">
          <h3>Cable Face Pulls</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">3 Sets × 15 Reps</span>
            <span class="ex-tag muscle">Rear Delts + Traps</span>
          </div>
        </div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Set cable at eye level with rope attachment. Pull toward face, elbows high and wide. Externally rotate hands at end. Builds posture + rear delts for that rounded shoulder look.
      </div>
    </div>
  </div>

  <!-- DAY 3: CORE + WAIST -->
  <div id="d3" class="day-content">
    <div class="tip-pill">🔥 Core Sculpt + Waist Cinch</div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual core">⚡</div>
        <div class="ex-info">
          <h3>Roman Chair Oblique Crunches</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">4 Sets × 20 Reps</span>
            <span class="ex-tag muscle">Obliques</span>
          </div>
        </div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> On Roman chair/hyperextension bench, bend sideways. Feel the oblique stretch, then crunch up. No hip rotation — pure side bend. <em>This carves the waist from the sides.</em>
      </div>
    </div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual core">🌀</div>
        <div class="ex-info">
          <h3>Cable Wood Chops</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">3 Sets × 15 Reps each</span>
            <span class="ex-tag muscle">Obliques + Rotators</span>
          </div>
        </div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Set cable high. Pull diagonally across body to opposite hip. Rotate through torso — hips follow AFTER. Controlled return. Both sides. Builds rotational definition that narrows waist visually.
      </div>
    </div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual core">💪</div>
        <div class="ex-info">
          <h3>Plank with Hip Dips</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">3 Sets × 30 sec</span>
            <span class="ex-tag muscle">Deep Core + Obliques</span>
          </div>
        </div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Forearm plank, hips dip side to side 2–3 inches. Core braced the ENTIRE time. Breathe steadily. Engages the deep transverse abdominis — your internal corset.
      </div>
    </div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual core">🎯</div>
        <div class="ex-info">
          <h3>Hanging Leg Raises</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">3 Sets × 12 Reps</span>
            <span class="ex-tag muscle">Lower Abs</span>
          </div>
        </div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Hang from lat pulldown bar. Raise knees to chest — don't swing! Exhale on the way up. Lower slowly. <em>Targets lower belly, the hardest spot.</em>
      </div>
    </div>
  </div>

  <!-- DAY 4: FULL GLUTE + LEGS -->
  <div id="d4" class="day-content">
    <div class="tip-pill">⭐ Full Glute + Leg Day 2</div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual glute">🔱</div>
        <div class="ex-info">
          <h3>Smith Machine Bulgarian Split Squat</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">4 Sets × 10 Reps each</span>
            <span class="ex-tag muscle">Glutes + Quads</span>
          </div>
        </div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Rear foot on bench, front foot forward. Drop straight down — front shin stays vertical. Drive up through front heel. Lean torso slightly forward to bias glutes MORE. This is the QUEEN of glute exercises.
      </div>
    </div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual glute">🌟</div>
        <div class="ex-info">
          <h3>Cable Pull-Through</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">4 Sets × 15 Reps</span>
            <span class="ex-tag muscle">Glutes + Hamstrings</span>
          </div>
        </div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Face away from low cable, rope between legs. Hinge forward, feel hamstring stretch, then drive hips forward explosively — SQUEEZE glutes. Not a squat, it's a hinge!
      </div>
    </div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual glute">🦋</div>
        <div class="ex-info">
          <h3>Dumbbell Sumo Squat (Pause)</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">3 Sets × 15 Reps</span>
            <span class="ex-tag muscle">Glutes + Inner Thigh</span>
          </div>
        </div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Wide stance, toes out 45°. Hold one dumbbell vertically. Squat deep — pause 2 sec at bottom. Drive up. Wide stance targets glutes AND inner thighs for rounder look from behind.
      </div>
    </div>

    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual glute">🎪</div>
        <div class="ex-info">
          <h3>Abduction Machine / Cable Abduction</h3>
          <div class="ex-meta">
            <span class="ex-tag sets">4 Sets × 20 Reps</span>
            <span class="ex-tag muscle">Glute Medius</span>
          </div>
        </div>
      </div>
      <div class="cue-box">
        <strong>Coach's Cue:</strong> Side cable or use dual cable. Push leg out to side, lead with heel. Hold 1 sec. Don't hike hip! Glute medius builds that shelf shape — the fullness at the top of the glute.
      </div>
    </div>
  </div>

  <!-- DAY 5: REST -->
  <div id="d5" class="day-content">
    <div class="card" style="text-align:center; padding:40px 20px;">
      <div style="font-size:48px; margin-bottom:12px;">🌸</div>
      <h3 style="font-family:'Cormorant Garamond',serif; font-size:22px; margin-bottom:8px;">Active Recovery Day</h3>
      <p style="color:var(--muted); font-size:13px; max-width:300px; margin:0 auto 20px;">Rest is where your muscles actually GROW. Use today to recover fully.</p>
      <div style="text-align:left; display:inline-block;">
        <div class="exercise-row" style="margin-bottom:8px;">
          <div class="exercise-icon">🧘</div>
          <div class="exercise-name">Yoga or gentle stretching — 20 min</div>
        </div>
        <div class="exercise-row" style="margin-bottom:8px;">
          <div class="exercise-icon">🚶</div>
          <div class="exercise-name">Leisurely walk — 20–30 min</div>
        </div>
        <div class="exercise-row" style="margin-bottom:8px;">
          <div class="exercise-icon">💆</div>
          <div class="exercise-name">Foam roll glutes + hamstrings</div>
        </div>
        <div class="exercise-row">
          <div class="exercise-icon">💧</div>
          <div class="exercise-name">Hydrate — aim for 2.5L water</div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════
     PAGE 3: EXERCISE LIBRARY
════════════════════════════════════════════ -->
<div id="library" class="page">
  <h1 class="section-title">Exercise Library</h1>
  <p class="section-subtitle">Tap any exercise for full guide</p>

  <div id="lib-grid-view">
    <div class="lib-grid">
      <div class="lib-card" onclick="showExercise('hipthrust')">
        <div class="lib-thumb glute">🍑</div>
        <div class="lib-info">
          <div class="lib-name">Hip Thrust</div>
          <div class="lib-muscle">Glutes Max · Priority</div>
        </div>
      </div>
      <div class="lib-card" onclick="showExercise('rdl')">
        <div class="lib-thumb glute">💎</div>
        <div class="lib-info">
          <div class="lib-name">Romanian Deadlift</div>
          <div class="lib-muscle">Hamstrings · Glutes</div>
        </div>
      </div>
      <div class="lib-card" onclick="showExercise('legpress')">
        <div class="lib-thumb legs">🦵</div>
        <div class="lib-info">
          <div class="lib-name">Leg Press</div>
          <div class="lib-muscle">Glutes · Quads · Hams</div>
        </div>
      </div>
      <div class="lib-card" onclick="showExercise('latpull')">
        <div class="lib-thumb upper">🦅</div>
        <div class="lib-info">
          <div class="lib-name">Lat Pulldown</div>
          <div class="lib-muscle">Lats · Biceps</div>
        </div>
      </div>
      <div class="lib-card" onclick="showExercise('lateral')">
        <div class="lib-thumb upper">💫</div>
        <div class="lib-info">
          <div class="lib-name">Cable Lateral Raise</div>
          <div class="lib-muscle">Side Delts</div>
        </div>
      </div>
      <div class="lib-card" onclick="showExercise('woodchop')">
        <div class="lib-thumb core">🌀</div>
        <div class="lib-info">
          <div class="lib-name">Cable Wood Chop</div>
          <div class="lib-muscle">Obliques · Core</div>
        </div>
      </div>
      <div class="lib-card" onclick="showExercise('kickback')">
        <div class="lib-thumb glute">🔥</div>
        <div class="lib-info">
          <div class="lib-name">Cable Kickback</div>
          <div class="lib-muscle">Glutes Max</div>
        </div>
      </div>
      <div class="lib-card" onclick="showExercise('bss')">
        <div class="lib-thumb glute">🔱</div>
        <div class="lib-info">
          <div class="lib-name">Bulgarian Split Squat</div>
          <div class="lib-muscle">Glutes · Quads</div>
        </div>
      </div>
    </div>
  </div>

  <!-- EXERCISE DETAIL VIEW -->
  <div id="lib-detail-view" class="lib-detail">
    <button class="back-btn" onclick="hideExercise()">← Back to Library</button>
    <div id="lib-detail-content"></div>
  </div>
</div>

<!-- ═══════════════════════════════════════════
     PAGE 4: CARDIO
════════════════════════════════════════════ -->
<div id="cardio" class="page">
  <h1 class="section-title">Daily Cardio</h1>
  <p class="section-subtitle">Incline walking — best for fat loss without losing muscle</p>

  <div class="cardio-card">
    <h3>Daily Incline Walk</h3>
    <div class="cardio-metrics">
      <div class="cardio-metric">
        <div class="cardio-val">10–12</div>
        <div class="cardio-unit">%</div>
        <div class="cardio-label">Incline</div>
      </div>
      <div class="cardio-metric">
        <div class="cardio-val">5.5</div>
        <div class="cardio-unit">km/h</div>
        <div class="cardio-label">Speed</div>
      </div>
      <div class="cardio-metric">
        <div class="cardio-val">30</div>
        <div class="cardio-unit">min</div>
        <div class="cardio-label">Duration</div>
      </div>
    </div>
    <div style="font-size:12px; opacity:0.8; line-height:1.6;">
      ✓ Do AFTER strength training, not before<br>
      ✓ Targets visceral fat efficiently<br>
      ✓ Preserves muscle while burning fat<br>
      ✓ Hold posture — don't grip the handles!
    </div>
  </div>

  <div class="card">
    <div class="card-title">Phase Protocol</div>
    <div class="phase-cards">
      <div class="phase-card">
        <div class="phase-tag">WARM-UP — 5 MIN</div>
        <div class="phase-title">Flat Walk</div>
        <div class="phase-desc">5% incline, 4.5 km/h. Warm up hips and prepare body for incline.</div>
      </div>
      <div class="phase-card">
        <div class="phase-tag">MAIN — 20 MIN</div>
        <div class="phase-title">Incline Burn</div>
        <div class="phase-desc">10–12% incline, 5.5 km/h. Stay in fat-burning zone (60–70% HR max).</div>
      </div>
      <div class="phase-card">
        <div class="phase-tag">PUSH — 5 MIN</div>
        <div class="phase-title">Peak Burn</div>
        <div class="phase-desc">15% incline, 5 km/h. Push it! Great for glute activation.</div>
      </div>
      <div class="phase-card">
        <div class="phase-tag">COOL DOWN — 5 MIN</div>
        <div class="phase-title">Recovery Walk</div>
        <div class="phase-desc">Flat, 4 km/h. Lower heart rate gradually.</div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-title">Why Incline Walking?</div>
    <div style="font-size:13px; line-height:1.8; color:var(--muted);">
      <div style="margin-bottom:8px;">🍑 <strong style="color:var(--deep);">Activates glutes</strong> — more than flat running, building that round shape</div>
      <div style="margin-bottom:8px;">🔥 <strong style="color:var(--deep);">Burns visceral fat</strong> — especially effective for reducing waist measurement</div>
      <div style="margin-bottom:8px;">💪 <strong style="color:var(--deep);">Preserves muscle</strong> — low-impact, no cortisol spike like HIIT</div>
      <div>📉 <strong style="color:var(--deep);">Calorie deficit friendly</strong> — sustainable daily without overtraining</div>
    </div>
  </div>

  <div class="card">
    <div class="card-title">Heart Rate Guide</div>
    <div style="font-size:13px; margin-bottom:12px; color:var(--muted);">Your age-based target heart rate zones:</div>
    <div class="progress-bar-wrap">
      <div class="progress-label"><span>🟢 Fat Burn Zone (60–70%)</span><span>114–133 BPM</span></div>
      <div class="progress-bar"><div class="progress-fill" style="width:65%; background:linear-gradient(90deg,var(--sage),var(--sage-light))"></div></div>
    </div>
    <div class="progress-bar-wrap">
      <div class="progress-label"><span>🟡 Cardio Zone (70–80%)</span><span>133–152 BPM</span></div>
      <div class="progress-bar"><div class="progress-fill" style="width:75%"></div></div>
    </div>
    <p style="font-size:11px; color:var(--muted); margin-top:8px;">Stay in fat burn zone during incline walks for maximum fat loss without muscle loss.</p>
  </div>
</div>

<!-- ═══════════════════════════════════════════
     PAGE 5: NUTRITION
════════════════════════════════════════════ -->
<div id="nutrition" class="page">
  <h1 class="section-title">Nutrition Plan</h1>
  <p class="section-subtitle">Fueling fat loss + glute growth · Flexible, not strict</p>

  <!-- Macro Ring -->
  <div class="macro-ring-wrap">
    <div class="ring-chart">
      <svg width="90" height="90" viewBox="0 0 90 90">
        <circle cx="45" cy="45" r="35" fill="none" stroke="#F5EDE8" stroke-width="10"/>
        <!-- Protein 35% -->
        <circle cx="45" cy="45" r="35" fill="none" stroke="#C97B63" stroke-width="10"
          stroke-dasharray="77 143" stroke-dashoffset="0"/>
        <!-- Carbs 40% -->
        <circle cx="45" cy="45" r="35" fill="none" stroke="#8FA68B" stroke-width="10"
          stroke-dasharray="88 132" stroke-dashoffset="-77"/>
        <!-- Fat 25% -->
        <circle cx="45" cy="45" r="35" fill="none" stroke="#E8C4B0" stroke-width="10"
          stroke-dasharray="55 165" stroke-dashoffset="-165"/>
      </svg>
      <div class="ring-center">
        <div class="ring-kcal">~1450</div>
        <div class="ring-unit">kcal/day</div>
      </div>
    </div>
    <div class="macro-list">
      <div class="macro-item">
        <span><span class="macro-dot" style="background:var(--rose)"></span><span class="macro-name">Protein</span></span>
        <span class="macro-g">115–120g</span>
      </div>
      <div class="macro-item">
        <span><span class="macro-dot" style="background:var(--sage)"></span><span class="macro-name">Carbs</span></span>
        <span class="macro-g">145–160g</span>
      </div>
      <div class="macro-item">
        <span><span class="macro-dot" style="background:var(--blush)"></span><span class="macro-name">Fat</span></span>
        <span class="macro-g">45–50g</span>
      </div>
    </div>
  </div>

  <!-- Timing -->
  <div class="card">
    <div class="card-title">Nutrient Timing</div>
    <div class="timing-grid">
      <div class="timing-card">
        <div class="timing-icon">🌅</div>
        <div class="timing-time">60–90 MIN PRE</div>
        <div class="timing-title">Pre-Workout</div>
        <div class="timing-desc">Complex carbs + protein. Rice + chicken, oats + eggs.</div>
      </div>
      <div class="timing-card">
        <div class="timing-icon">⚡</div>
        <div class="timing-time">DURING</div>
        <div class="timing-title">Training</div>
        <div class="timing-desc">Sip water + electrolytes. Optional: banana if >90 min session.</div>
      </div>
      <div class="timing-card">
        <div class="timing-icon">🌙</div>
        <div class="timing-time">30–60 MIN POST</div>
        <div class="timing-title">Post-Workout</div>
        <div class="timing-desc">Protein + fast carbs. Shake + fruit, or Greek yogurt + rice.</div>
      </div>
    </div>
  </div>

  <!-- Meal Ideas -->
  <div class="card">
    <div class="card-title">Flexible Meal Ideas</div>
    <div class="meal-ideas">
      <div class="meal-item">
        <div class="meal-emoji">🍳</div>
        <div class="meal-info">
          <h4>Breakfast</h4>
          <p>3 eggs + 2 whites, toast, half avo + coffee</p>
        </div>
        <div class="meal-macros"><span>~32g protein</span><small>~380 kcal</small></div>
      </div>
      <div class="meal-item">
        <div class="meal-emoji">🍱</div>
        <div class="meal-info">
          <h4>Lunch (Pre-Workout)</h4>
          <p>Grilled chicken 150g, jasmine rice ¾ cup, veggies</p>
        </div>
        <div class="meal-macros"><span>~42g protein</span><small>~480 kcal</small></div>
      </div>
      <div class="meal-item">
        <div class="meal-emoji">🥤</div>
        <div class="meal-info">
          <h4>Post-Workout Snack</h4>
          <p>Whey protein shake + banana or Greek yogurt + fruit</p>
        </div>
        <div class="meal-macros"><span>~30g protein</span><small>~250 kcal</small></div>
      </div>
      <div class="meal-item">
        <div class="meal-emoji">🐟</div>
        <div class="meal-info">
          <h4>Dinner</h4>
          <p>Salmon 150g, sweet potato, steamed greens + olive oil</p>
        </div>
        <div class="meal-macros"><span>~38g protein</span><small>~420 kcal</small></div>
      </div>
      <div class="meal-item">
        <div class="meal-emoji">🧁</div>
        <div class="meal-info">
          <h4>Evening Snack (Optional)</h4>
          <p>Cottage cheese 150g + honey, or casein pudding</p>
        </div>
        <div class="meal-macros"><span>~22g protein</span><small>~180 kcal</small></div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-title">Coach's Nutrition Notes</div>
    <div style="font-size:13px; line-height:1.8; color:var(--muted);">
      <div style="margin-bottom:6px;">💧 <strong style="color:var(--deep);">Hydration:</strong> 2.0–2.5L water daily. Add electrolytes on workout days.</div>
      <div style="margin-bottom:6px;">🥩 <strong style="color:var(--deep);">Protein priority:</strong> ~2g per kg bodyweight. Every meal should have a palm-size protein source.</div>
      <div style="margin-bottom:6px;">🍚 <strong style="color:var(--deep);">Carb timing:</strong> Eat most carbs around workouts. Lower carbs on rest days.</div>
      <div style="margin-bottom:6px;">🥑 <strong style="color:var(--deep);">Healthy fats:</strong> Avocado, olive oil, nuts, salmon. Support hormones + fat loss.</div>
      <div>🎉 <strong style="color:var(--deep);">80/20 rule:</strong> Eat well 80% of the time. Flexible treats = sustainable lifestyle.</div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════
     PAGE 6: CYCLE MODE
════════════════════════════════════════════ -->
<div id="cycle" class="page">
  <h1 class="section-title">Cycle Mode</h1>
  <p class="section-subtitle">Auto-adjust your training to your hormones</p>

  <div class="card" style="background:linear-gradient(135deg,#FFF5F2,#FFF0EB); border-color:var(--blush);">
    <div style="font-size:13px; line-height:1.7; color:var(--deep);">
      🌸 <strong>Train WITH your cycle, not against it.</strong> Your hormones fluctuate over 28 days, affecting energy, strength, and recovery. This guide helps you use each phase to your advantage.
    </div>
  </div>

  <div class="cycle-phase-grid">
    <div class="cycle-phase follicular">
      <div class="phase-name">Follicular</div>
      <div class="phase-days">Days 1–14</div>
      <span class="phase-intensity high">HIGH INTENSITY</span>
      <ul class="phase-tips">
        <li>Estrogen rises — energy peaks</li>
        <li>Best time for heavy lifting</li>
        <li>Push PR attempts here</li>
        <li>Full glute + upper days</li>
      </ul>
    </div>
    <div class="cycle-phase ovulation">
      <div class="phase-name">Ovulation</div>
      <div class="phase-days">Day 14–16</div>
      <span class="phase-intensity high">PEAK POWER</span>
      <ul class="phase-tips">
        <li>Testosterone + estrogen peak</li>
        <li>Strongest you'll feel!</li>
        <li>Go heavy on hip thrusts</li>
        <li>Joints more lax — be careful</li>
      </ul>
    </div>
    <div class="cycle-phase luteal">
      <div class="phase-name">Luteal</div>
      <div class="phase-days">Days 15–28</div>
      <span class="phase-intensity med">MODERATE</span>
      <ul class="phase-tips">
        <li>Progesterone rises, energy dips</li>
        <li>Reduce weights by 10–15%</li>
        <li>More rest between sets</li>
        <li>Focus on form, not PRs</li>
        <li>Cravings normal — add carbs</li>
      </ul>
    </div>
    <div class="cycle-phase menstrual">
      <div class="phase-name">Menstrual</div>
      <div class="phase-days">Days 1–5</div>
      <span class="phase-intensity rest">RECOVERY</span>
      <ul class="phase-tips">
        <li>Light movement or rest</li>
        <li>Gentle yoga/stretching</li>
        <li>Incline walk at lower pace</li>
        <li>Prioritize sleep + nutrition</li>
        <li>Iron-rich foods (red meat, spinach)</li>
      </ul>
    </div>
  </div>

  <!-- Phase-adjusted workouts -->
  <div class="card">
    <div class="card-title">Cycle-Adjusted Workout</div>
    <p style="font-size:12px; color:var(--muted); margin-bottom:14px;">Select your current phase to see adjusted plan:</p>
    <div class="cycle-selector">
      <button class="phase-select-btn active" onclick="showCyclePhase('follicular',this)">Follicular</button>
      <button class="phase-select-btn" onclick="showCyclePhase('ovulation',this)">Ovulation</button>
      <button class="phase-select-btn" onclick="showCyclePhase('luteal',this)">Luteal (PMS)</button>
      <button class="phase-select-btn" onclick="showCyclePhase('menstrual',this)">Period</button>
    </div>

    <div id="phase-follicular" class="cycle-workout-card active">
      <div class="exercise-row" style="margin-bottom:8px;"><div class="exercise-icon">🍑</div><div class="exercise-name">Hip Thrust — Full weight</div><div class="exercise-sets">4×12</div></div>
      <div class="exercise-row" style="margin-bottom:8px;"><div class="exercise-icon">🦵</div><div class="exercise-name">Leg Press — Full weight</div><div class="exercise-sets">4×15</div></div>
      <div class="exercise-row" style="margin-bottom:8px;"><div class="exercise-icon">💎</div><div class="exercise-name">RDL — Go heavy</div><div class="exercise-sets">4×10</div></div>
      <div class="exercise-row"><div class="exercise-icon">🚶</div><div class="exercise-name">Incline walk</div><div class="exercise-sets">30 min</div></div>
    </div>

    <div id="phase-ovulation" class="cycle-workout-card">
      <div class="exercise-row" style="margin-bottom:8px;"><div class="exercise-icon">🔱</div><div class="exercise-name">Bulgarian Split Squat — PR attempt</div><div class="exercise-sets">4×10</div></div>
      <div class="exercise-row" style="margin-bottom:8px;"><div class="exercise-icon">🍑</div><div class="exercise-name">Hip Thrust — Heavy</div><div class="exercise-sets">5×8</div></div>
      <div class="exercise-row" style="margin-bottom:8px;"><div class="exercise-icon">🌟</div><div class="exercise-name">Cable Pull-Through</div><div class="exercise-sets">4×15</div></div>
      <div class="exercise-row"><div class="exercise-icon">🚶</div><div class="exercise-name">Incline walk</div><div class="exercise-sets">30 min</div></div>
    </div>

    <div id="phase-luteal" class="cycle-workout-card">
      <div class="tip-pill" style="margin-bottom:12px;">⚠️ Reduce loads by 10–15% this week</div>
      <div class="exercise-row" style="margin-bottom:8px;"><div class="exercise-icon">🍑</div><div class="exercise-name">Hip Thrust — Lighter weight</div><div class="exercise-sets">3×15</div></div>
      <div class="exercise-row" style="margin-bottom:8px;"><div class="exercise-icon">🦋</div><div class="exercise-name">Sumo Squat</div><div class="exercise-sets">3×15</div></div>
      <div class="exercise-row" style="margin-bottom:8px;"><div class="exercise-icon">💆</div><div class="exercise-name">Foam rolling + stretching</div><div class="exercise-sets">10 min</div></div>
      <div class="exercise-row"><div class="exercise-icon">🚶</div><div class="exercise-name">Incline walk — 20 min only</div><div class="exercise-sets">20 min</div></div>
    </div>

    <div id="phase-menstrual" class="cycle-workout-card">
      <div class="tip-pill" style="margin-bottom:12px;">🌸 Listen to your body. Rest is valid.</div>
      <div class="exercise-row" style="margin-bottom:8px;"><div class="exercise-icon">🧘</div><div class="exercise-name">Yoga / gentle stretching</div><div class="exercise-sets">20 min</div></div>
      <div class="exercise-row" style="margin-bottom:8px;"><div class="exercise-icon">🚶</div><div class="exercise-name">Easy flat walk (no incline if cramping)</div><div class="exercise-sets">20 min</div></div>
      <div class="exercise-row"><div class="exercise-icon">💤</div><div class="exercise-name">Prioritize 8h sleep</div><div class="exercise-sets">Priority</div></div>
    </div>
  </div>
</div>

<!-- BOTTOM NAV (mobile) -->
<nav class="bottom-nav">
  <div class="bottom-nav-inner">
    <button class="bn-btn active" onclick="showPage('dashboard',this,'bn')">
      <span class="bn-icon">📊</span>Dashboard
    </button>
    <button class="bn-btn" onclick="showPage('workout',this,'bn')">
      <span class="bn-icon">💪</span>Workout
    </button>
    <button class="bn-btn" onclick="showPage('library',this,'bn')">
      <span class="bn-icon">📚</span>Library
    </button>
    <button class="bn-btn" onclick="showPage('cardio',this,'bn')">
      <span class="bn-icon">🏃</span>Cardio
    </button>
    <button class="bn-btn" onclick="showPage('nutrition',this,'bn')">
      <span class="bn-icon">🥗</span>Nutrition
    </button>
    <button class="bn-btn" onclick="showPage('cycle',this,'bn')">
      <span class="bn-icon">🌸</span>Cycle
    </button>
  </div>
</nav>

<script>
// ── EXERCISE DATA ──
const exercises = {
  hipthrust: {
    name: 'Smith Machine Hip Thrust',
    icon: '🍑', type: 'glute',
    primary: ['Gluteus Maximus'],
    secondary: ['Hamstrings', 'Core'],
    steps: [
      'Set up a flat bench behind the Smith machine bar, positioned at hip height.',
      'Sit on the floor with your upper back against the bench edge. Place bar across hips with a pad for comfort.',
      'Plant both feet flat on the floor, shoulder-width apart, about 12–14 inches from your bum.',
      'Drive through your heels to lift your hips upward. Think: push the floor away.',
      'Squeeze your glutes HARD at the top — hold for 1 full second.',
      'Lower slowly (2–3 seconds) back to just above the floor.',
      'Repeat without resting hips on floor between reps for continuous tension.'
    ],
    tip: 'Keep your chin tucked and ribs down throughout. Avoid hyperextending your lower back at the top.'
  },
  rdl: {
    name: 'Romanian Deadlift',
    icon: '💎', type: 'glute',
    primary: ['Hamstrings', 'Gluteus Maximus'],
    secondary: ['Lower Back', 'Core'],
    steps: [
      'Stand hip-width apart holding dumbbells in front of thighs, palms facing you.',
      'Soft bend in knees (not a squat!) — keep this throughout.',
      'Hinge forward by pushing hips BACKWARD. Think: close a car door with your bum.',
      'Lower dumbbells close to your shins. Feel the hamstring stretch — go until your back starts rounding.',
      'Drive hips forward to return to standing, squeezing glutes at top.',
      'Tempo: 3 seconds down, 1 second up.'
    ],
    tip: 'This is a HIP HINGE, not a squat. The movement comes from your hips going back, not your knees bending.'
  },
  legpress: {
    name: 'Leg Press — Glute Focus',
    icon: '🦵', type: 'legs',
    primary: ['Gluteus Maximus', 'Hamstrings'],
    secondary: ['Quadriceps', 'Calves'],
    steps: [
      'Place feet in the UPPER portion of the platform, hip-width apart, toes slightly turned out.',
      'This high foot position shifts load from quads to glutes and hamstrings.',
      'Lower the platform slowly (3 seconds) until knees reach 90°.',
      'Press through your HEELS — not your toes or the ball of your foot.',
      'Extend legs without locking knees at the top.',
      'Control the weight back down — no bouncing!'
    ],
    tip: 'The higher your feet, the more glutes. The lower your feet, the more quads. Aim for top third of platform.'
  },
  latpull: {
    name: 'Lat Pulldown (Wide Grip)',
    icon: '🦅', type: 'upper',
    primary: ['Latissimus Dorsi'],
    secondary: ['Biceps', 'Rear Delts', 'Core'],
    steps: [
      'Sit at the lat pulldown machine, thighs tucked under the pad. Grip bar wider than shoulder-width, overhand grip.',
      'Lean back slightly (about 15°) — maintain this throughout.',
      'Pull the bar down toward your upper chest by driving elbows DOWN and BACK.',
      'Squeeze shoulder blades together at the bottom — hold 1 second.',
      'Slowly extend arms back up (3-second count). Feel the lat stretch at top.',
      'Don\'t shrug shoulders or use momentum.'
    ],
    tip: 'Wide lats create the V-shape that makes your waist appear smaller — this is your hourglass secret!'
  },
  lateral: {
    name: 'Cable Lateral Raise',
    icon: '💫', type: 'upper',
    primary: ['Medial Deltoid'],
    secondary: ['Supraspinatus', 'Upper Traps'],
    steps: [
      'Set cable to lowest position. Stand sideways to the cable, holding handle in the far hand.',
      'Slight forward lean at the waist (about 10°).',
      'Lead with your elbow — raise arm to shoulder height in a sweeping arc.',
      'Pinky slightly higher than thumb at the top (like pouring a jug).',
      'Hold 1 second at top, lower slowly (3 seconds).',
      'Keep core braced, don\'t sway your torso.'
    ],
    tip: 'Wide shoulders visually narrow the waist. This is one of the most important hourglass exercises!'
  },
  woodchop: {
    name: 'Cable Wood Chop',
    icon: '🌀', type: 'core',
    primary: ['External Obliques', 'Internal Obliques'],
    secondary: ['Transverse Abdominis', 'Glutes'],
    steps: [
      'Set cable to high position. Stand sideways, feet shoulder-width.',
      'Grip rope/handle with both hands, arms extended toward cable.',
      'Rotate torso diagonally, pulling cable down and across body toward opposite hip.',
      'Pivot the back foot as you rotate — full range of motion.',
      'Control the return slowly — don\'t let cable snap back.',
      'Complete all reps on one side, then switch.'
    ],
    tip: 'Oblique training is how you carve the sides of your waist and create that hourglass curve.'
  },
  kickback: {
    name: 'Cable Kickback',
    icon: '🔥', type: 'glute',
    primary: ['Gluteus Maximus'],
    secondary: ['Hamstrings', 'Core stability'],
    steps: [
      'Attach ankle cuff to low cable. Face the machine, hold frame for support.',
      'Lean forward slightly from hips — keep back flat.',
      'Kick your leg straight back, squeezing the glute hard at the top.',
      'Hold the peak contraction for 1 second.',
      'Lower leg slowly — don\'t let it swing forward past standing position.',
      'Complete all reps one side, then switch. Quality over weight!'
    ],
    tip: 'Keep the movement slow and controlled. This is an isolation exercise — heavy weight often leads to hip swinging which takes tension OFF the glute.'
  },
  bss: {
    name: 'Bulgarian Split Squat',
    icon: '🔱', type: 'glute',
    primary: ['Gluteus Maximus', 'Quadriceps'],
    secondary: ['Hamstrings', 'Hip Flexors', 'Core'],
    steps: [
      'Stand about 2 feet in front of a bench. Place rear foot on bench top (laces down).',
      'Front foot is far enough forward that your shin stays vertical as you lower.',
      'Hold dumbbells at sides or use Smith machine for stability.',
      'Lower your body straight DOWN — don\'t let front knee cave inward.',
      'To maximize glute involvement, lean your torso slightly forward as you descend.',
      'Drive through your front heel to stand — squeeze glute at top.',
      'Complete all reps one leg, then switch.'
    ],
    tip: 'The front foot position and forward torso lean are KEY to hitting glutes rather than quads. This is the single BEST unilateral glute exercise.'
  }
};

// ── PAGE NAV ──
function showPage(page, btn, navType) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById(page).classList.add('active');

  if (navType === 'bn') {
    document.querySelectorAll('.bn-btn').forEach(b => b.classList.remove('active'));
  } else {
    document.querySelectorAll('.nav-tab').forEach(b => b.classList.remove('active'));
  }
  if (btn) btn.classList.add('active');
  window.scrollTo(0,0);
}

// ── DAY TABS ──
function showDay(day, btn) {
  document.querySelectorAll('.day-content').forEach(d => d.classList.remove('active'));
  document.querySelectorAll('.day-btn').forEach(b => b.classList.remove('active'));
  document.getElementById(day).classList.add('active');
  btn.classList.add('active');
}

// ── EXERCISE LIBRARY ──
function showExercise(id) {
  const ex = exercises[id];
  if (!ex) return;
  document.getElementById('lib-grid-view').style.display = 'none';
  document.getElementById('lib-detail-view').classList.add('active');

  const primary = ex.primary.map(m => `<span class="muscle-chip primary">${m}</span>`).join('');
  const secondary = ex.secondary.map(m => `<span class="muscle-chip">${m}</span>`).join('');
  const steps = ex.steps.map(s => `<li><span>${s}</span></li>`).join('');

  document.getElementById('lib-detail-content').innerHTML = `
    <div class="exercise-card">
      <div class="ex-header">
        <div class="ex-visual ${ex.type}" style="width:80px;height:80px;font-size:36px;">${ex.icon}</div>
        <div class="ex-info">
          <h3 style="font-size:18px;font-family:'Cormorant Garamond',serif;">${ex.name}</h3>
        </div>
      </div>
      <div style="font-size:12px;color:var(--muted);margin-bottom:4px;font-weight:600;letter-spacing:0.5px;">PRIMARY MUSCLES</div>
      <div class="muscle-chips">${primary}</div>
      <div style="font-size:12px;color:var(--muted);margin-bottom:4px;font-weight:600;letter-spacing:0.5px;">SECONDARY MUSCLES</div>
      <div class="muscle-chips">${secondary}</div>
      <div class="divider"></div>
      <div class="card-title">How to Perform</div>
      <ol class="steps-list">${steps}</ol>
      <div class="divider"></div>
      <div class="cue-box"><strong>Coach's Tip:</strong> ${ex.tip}</div>
    </div>
  `;
}

function hideExercise() {
  document.getElementById('lib-grid-view').style.display = 'block';
  document.getElementById('lib-detail-view').classList.remove('active');
}

// ── CYCLE PHASE ──
function showCyclePhase(phase, btn) {
  document.querySelectorAll('.cycle-workout-card').forEach(c => c.classList.remove('active'));
  document.querySelectorAll('.phase-select-btn').forEach(b => b.classList.remove('active'));
  document.getElementById('phase-' + phase).classList.add('active');
  btn.classList.add('active');
}

// ── LOG DATA ──
function logData() {
  const w = document.getElementById('weightInput').value;
  const wa = document.getElementById('waistInput').value;
  const msg = document.getElementById('logMsg');
  if (w || wa) {
    msg.textContent = `✓ Logged: ${w ? w + ' kg' : ''} ${wa ? '| Waist: ' + wa + '"' : ''} — Keep going! 🌸`;
    document.getElementById('weightInput').value = '';
    document.getElementById('waistInput').value = '';
  } else {
    msg.textContent = 'Please enter at least one measurement.';
  }
}
</script>
</body>
</html>
