/* ============================================================
   FEDI SAYADI — PORTFOLIO CSS
   Premium dark futuristic design
   ============================================================ */

/* ── Variables ─────────────────────────────────────────────── */
:root {
  --bg:        #050810;
  --bg-1:      #080d18;
  --bg-2:      #0c1220;
  --surface:   rgba(255,255,255,.04);
  --surface-h: rgba(255,255,255,.07);
  --border:    rgba(255,255,255,.08);
  --border-h:  rgba(99,179,237,.35);

  --accent:    #4fa3f7;
  --accent-2:  #a78bfa;
  --accent-3:  #34d399;
  --glow:      rgba(79,163,247,.18);
  --glow-2:    rgba(167,139,250,.15);

  --text:      #e8edf5;
  --text-2:    #8b97b0;
  --text-3:    #4e5c73;

  --font-display: 'Syne', sans-serif;
  --font-mono:    'DM Mono', monospace;
  --font-body:    'Outfit', sans-serif;

  --r-sm: 8px;
  --r-md: 14px;
  --r-lg: 20px;

  --shadow: 0 20px 60px rgba(0,0,0,.5);
  --shadow-accent: 0 0 40px rgba(79,163,247,.12);
}

/* ── Reset & Base ──────────────────────────────────────────── */
*, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }

html {
  scroll-behavior: smooth;
  scrollbar-width: thin;
  scrollbar-color: var(--accent) var(--bg-1);
}

::-webkit-scrollbar { width: 4px; }
::-webkit-scrollbar-track { background: var(--bg-1); }
::-webkit-scrollbar-thumb { background: var(--accent); border-radius: 99px; }

body {
  font-family: var(--font-body);
  background: var(--bg);
  color: var(--text);
  line-height: 1.65;
  overflow-x: hidden;
  cursor: none;
}

a { text-decoration: none; color: inherit; }
ul { list-style: none; }
img { display: block; max-width: 100%; }

/* ── Custom Cursor ─────────────────────────────────────────── */
.cursor {
  width: 8px; height: 8px;
  background: var(--accent);
  border-radius: 50%;
  position: fixed; top:0; left:0;
  pointer-events: none; z-index: 9999;
  transform: translate(-50%,-50%);
  transition: transform .1s, width .3s, height .3s, background .3s;
}
.cursor-follower {
  width: 28px; height: 28px;
  border: 1px solid rgba(79,163,247,.4);
  border-radius: 50%;
  position: fixed; top:0; left:0;
  pointer-events: none; z-index: 9998;
  transform: translate(-50%,-50%);
  transition: transform .18s ease, width .3s, height .3s, opacity .3s;
  opacity: .7;
}
body:has(a:hover) .cursor,
body:has(button:hover) .cursor { width:14px; height:14px; background: var(--accent-2); }
body:has(a:hover) .cursor-follower,
body:has(button:hover) .cursor-follower { width:44px; height:44px; opacity:.4; }

@media (pointer: coarse) {
  .cursor, .cursor-follower { display: none; }
  body { cursor: auto; }
  a, button { cursor: pointer; }
}

/* ── Utilities ─────────────────────────────────────────────── */
.container { max-width: 1180px; margin: 0 auto; padding: 0 28px; }
.section { padding: 100px 0; position: relative; }
.glass-card {
  background: var(--surface);
  border: 1px solid var(--border);
  backdrop-filter: blur(14px);
  border-radius: var(--r-lg);
  transition: border-color .3s, box-shadow .3s, transform .3s;
}
.glass-card:hover {
  border-color: var(--border-h);
  box-shadow: var(--shadow-accent);
}

.accent-text {
  background: linear-gradient(135deg, var(--accent), var(--accent-2));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* ── Scroll Reveal ─────────────────────────────────────────── */
.reveal-up, .reveal-left, .reveal-right {
  opacity: 0;
  transition: opacity .7s ease, transform .7s ease;
  transition-delay: var(--delay, 0s);
}
.reveal-up    { transform: translateY(40px); }
.reveal-left  { transform: translateX(-40px); }
.reveal-right { transform: translateX(40px); }
.revealed.reveal-up,
.revealed.reveal-left,
.revealed.reveal-right { opacity:1; transform: none; }

/* ── Section Header ────────────────────────────────────────── */
.section-header { margin-bottom: 60px; }
.section-tag {
  font-family: var(--font-mono);
  font-size: .75rem;
  color: var(--accent);
  letter-spacing: .18em;
  text-transform: uppercase;
  display: block;
  margin-bottom: 12px;
}
.section-title {
  font-family: var(--font-display);
  font-size: clamp(2rem, 4vw, 3.2rem);
  font-weight: 800;
  line-height: 1.1;
  letter-spacing: -.02em;
}

/* ── Buttons ───────────────────────────────────────────────── */
.btn {
  display: inline-flex; align-items: center; gap: 10px;
  padding: 14px 28px;
  border-radius: 99px;
  font-family: var(--font-body);
  font-size: .95rem;
  font-weight: 600;
  cursor: pointer;
  transition: all .3s;
  position: relative; overflow: hidden;
  border: none;
}
.btn::after {
  content:''; position:absolute; inset:0;
  background: rgba(255,255,255,.08);
  opacity:0; transition: opacity .3s;
}
.btn:hover::after { opacity:1; }

.btn svg { width:16px; height:16px; transition: transform .3s; }
.btn:hover svg { transform: translate(3px,0); }

.btn-primary {
  background: linear-gradient(135deg, var(--accent), var(--accent-2));
  color: #fff;
  box-shadow: 0 0 30px rgba(79,163,247,.3);
}
.btn-primary:hover { box-shadow: 0 0 50px rgba(79,163,247,.5); transform: translateY(-2px); }

.btn-secondary {
  background: transparent;
  color: var(--text);
  border: 1px solid var(--border-h);
}
.btn-secondary:hover { border-color: var(--accent); color: var(--accent); transform: translateY(-2px); }

/* ── NAVBAR ────────────────────────────────────────────────── */
.navbar {
  position: fixed; top: 0; left: 0; right: 0;
  z-index: 1000;
  padding: 20px 0;
  transition: padding .4s, background .4s, box-shadow .4s;
}
.navbar.scrolled {
  padding: 12px 0;
  background: rgba(5,8,16,.85);
  backdrop-filter: blur(20px);
  box-shadow: 0 1px 0 rgba(255,255,255,.05);
}
.nav-inner {
  max-width: 1180px; margin: 0 auto; padding: 0 28px;
  display: flex; align-items: center; gap: 40px;
}
.nav-logo {
  font-family: var(--font-display);
  font-size: 1.3rem;
  font-weight: 800;
  letter-spacing: -.02em;
  margin-right: auto;
}
.logo-bracket { color: var(--accent); }

.nav-links { display: flex; gap: 8px; }
.nav-link {
  font-size: .88rem;
  font-weight: 500;
  color: var(--text-2);
  padding: 8px 14px;
  border-radius: 99px;
  transition: color .3s, background .3s;
}
.nav-link:hover, .nav-link.active {
  color: var(--text);
  background: rgba(255,255,255,.06);
}
.nav-link.active { color: var(--accent); }

.nav-cta {
  font-size: .85rem;
  font-weight: 600;
  padding: 9px 22px;
  border-radius: 99px;
  background: linear-gradient(135deg, var(--accent), var(--accent-2));
  color: #fff;
  transition: box-shadow .3s, transform .3s;
}
.nav-cta:hover { box-shadow: 0 0 30px rgba(79,163,247,.4); transform: translateY(-1px); }

.hamburger {
  display: none;
  flex-direction: column; gap: 5px;
  cursor: pointer; background: none; border: none;
  padding: 4px;
}
.hamburger span {
  display: block; width: 24px; height: 2px;
  background: var(--text);
  border-radius: 2px;
  transition: all .3s;
}
.hamburger.open span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
.hamburger.open span:nth-child(2) { opacity:0; }
.hamburger.open span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }

/* ── HERO ──────────────────────────────────────────────────── */
.hero {
  min-height: 100vh;
  display: flex; align-items: center; justify-content: center;
  position: relative; overflow: hidden;
  padding: 140px 28px 80px;
}
.hero-canvas {
  position: absolute; inset: 0;
  width: 100%; height: 100%;
  z-index: 0; opacity: .55;
}
.hero-bg-orb {
  position: absolute; border-radius: 50%;
  filter: blur(120px);
  pointer-events: none; z-index: 0;
}
.orb-1 { width: 600px; height: 600px; background: rgba(79,163,247,.12); top:-100px; right:-100px; animation: floatOrb 8s ease-in-out infinite; }
.orb-2 { width: 500px; height: 500px; background: rgba(167,139,250,.08); bottom:0; left:-100px; animation: floatOrb 11s ease-in-out infinite reverse; }
.orb-3 { width: 300px; height: 300px; background: rgba(52,211,153,.07); top:40%; left:40%; animation: floatOrb 6s ease-in-out infinite 2s; }

@keyframes floatOrb {
  0%,100% { transform: translate(0,0); }
  33%      { transform: translate(20px,-30px); }
  66%      { transform: translate(-15px,20px); }
}

.hero-content {
  position: relative; z-index: 2;
  max-width: 760px;
}

.hero-badge {
  display: inline-flex; align-items: center; gap: 10px;
  padding: 8px 18px;
  background: rgba(52,211,153,.1);
  border: 1px solid rgba(52,211,153,.25);
  border-radius: 99px;
  font-family: var(--font-mono);
  font-size: .78rem;
  color: var(--accent-3);
  margin-bottom: 28px;
}
.badge-dot {
  width: 7px; height: 7px;
  background: var(--accent-3);
  border-radius: 50%;
  animation: pulse 2s infinite;
}
@keyframes pulse {
  0%,100% { opacity:1; transform: scale(1); }
  50%      { opacity:.5; transform: scale(1.4); }
}

.hero-name {
  font-family: var(--font-display);
  font-size: clamp(3.5rem, 9vw, 8rem);
  font-weight: 800;
  line-height: .96;
  letter-spacing: -.04em;
  margin-bottom: 24px;
}
.name-line { display: block; }

.hero-subtitle {
  font-family: var(--font-mono);
  font-size: clamp(.95rem, 2vw, 1.2rem);
  color: var(--text-2);
  margin-bottom: 20px;
  min-height: 1.6em;
}
.typing-prefix { color: var(--accent); }
.typing-cursor {
  color: var(--accent);
  animation: blink .8s step-end infinite;
}
@keyframes blink { 0%,100%{opacity:1} 50%{opacity:0} }

.hero-desc {
  color: var(--text-2);
  font-size: 1rem;
  max-width: 520px;
  margin-bottom: 36px;
  line-height: 1.75;
}

.hero-actions { display: flex; gap: 14px; flex-wrap: wrap; margin-bottom: 56px; }

.hero-stats {
  display: flex; align-items: center; gap: 32px;
  flex-wrap: wrap;
}
.stat { text-align: center; }
.stat-num {
  display: block;
  font-family: var(--font-display);
  font-size: 2.4rem;
  font-weight: 800;
  background: linear-gradient(135deg, var(--accent), var(--accent-2));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  line-height: 1;
  margin-bottom: 4px;
}
.stat-label { font-size: .78rem; color: var(--text-3); font-family: var(--font-mono); letter-spacing: .05em; }
.stat-divider { width: 1px; height: 40px; background: var(--border); }

.hero-scroll-hint {
  position: absolute;
  bottom: 36px; left: 50%;
  transform: translateX(-50%);
  display: flex; flex-direction: column; align-items: center; gap: 8px;
  color: var(--text-3); font-size: .72rem; font-family: var(--font-mono);
  letter-spacing: .12em;
  z-index: 2;
}
.scroll-line {
  width: 1px; height: 50px;
  background: linear-gradient(to bottom, var(--accent), transparent);
  animation: scrollDown 2s ease-in-out infinite;
}
@keyframes scrollDown {
  0%,100% { transform: scaleY(1); transform-origin: top; }
  50%      { transform: scaleY(.6); transform-origin: bottom; }
}

/* ── ABOUT ─────────────────────────────────────────────────── */
.about { background: linear-gradient(180deg, var(--bg) 0%, var(--bg-1) 100%); }
.about-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px,1fr));
  gap: 20px;
}
.about-card {
  padding: 32px;
  display: flex; flex-direction: column; gap: 14px;
}
.about-card-icon {
  width: 48px; height: 48px;
  background: linear-gradient(135deg, rgba(79,163,247,.15), rgba(167,139,250,.1));
  border-radius: var(--r-md);
  display: flex; align-items: center; justify-content: center;
  border: 1px solid rgba(79,163,247,.2);
}
.about-card-icon svg { width: 22px; height: 22px; color: var(--accent); }
.about-card h3 {
  font-family: var(--font-display);
  font-size: 1.1rem;
  font-weight: 700;
}
.about-card p { color: var(--text-2); font-size: .92rem; line-height: 1.7; }

/* ── SKILLS ────────────────────────────────────────────────── */
.skills { background: var(--bg-1); }
.skills-wrapper {
  display: grid;
  grid-template-columns: 260px 1fr;
  gap: 32px;
  margin-bottom: 56px;
  align-items: start;
}
.skills-categories { display: flex; flex-direction: column; gap: 4px; }
.skill-cat {
  display: flex; align-items: center; gap: 12px;
  padding: 14px 18px;
  border-radius: var(--r-md);
  font-size: .9rem;
  font-weight: 600;
  color: var(--text-2);
  cursor: pointer;
  transition: all .25s;
  border: 1px solid transparent;
}
.skill-cat:hover { color: var(--text); background: var(--surface); }
.skill-cat.active {
  color: var(--accent);
  background: rgba(79,163,247,.08);
  border-color: rgba(79,163,247,.2);
}
.cat-num {
  font-family: var(--font-mono);
  font-size: .7rem;
  color: var(--text-3);
}
.skill-cat.active .cat-num { color: var(--accent); }

.skills-bars {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--r-lg);
  padding: 32px;
}
.skills-panel { display: none; flex-direction: column; gap: 20px; }
.skills-panel.active { display: flex; }

.skill-bar-item { display: flex; flex-direction: column; gap: 8px; }
.skill-info {
  display: flex; justify-content: space-between;
  font-size: .88rem; font-weight: 500;
}
.skill-pct { color: var(--accent); font-family: var(--font-mono); font-size: .8rem; }
.skill-bar {
  height: 5px;
  background: rgba(255,255,255,.06);
  border-radius: 99px; overflow: hidden;
}
.skill-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--accent), var(--accent-2));
  border-radius: 99px;
  width: 0;
  transition: width 1s cubic-bezier(.4,0,.2,1);
  box-shadow: 0 0 8px rgba(79,163,247,.5);
}

.tech-pills {
  display: flex; flex-wrap: wrap; gap: 10px;
  justify-content: center;
}
.pill {
  padding: 7px 16px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 99px;
  font-size: .8rem;
  font-family: var(--font-mono);
  color: var(--text-2);
  transition: all .25s;
}
.pill:hover {
  border-color: var(--accent);
  color: var(--accent);
  background: rgba(79,163,247,.07);
  transform: translateY(-2px);
}

/* ── PROJECTS ──────────────────────────────────────────────── */
.projects { background: var(--bg); }
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
  gap: 24px;
}
.project-card {
  display: flex; flex-direction: column;
  overflow: hidden;
  transition: transform .3s, box-shadow .3s, border-color .3s;
}
.project-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 24px 60px rgba(0,0,0,.5), 0 0 40px rgba(79,163,247,.1);
}

.project-header {
  display: flex; justify-content: space-between; align-items: center;
  padding: 20px 24px 0;
}
.project-number {
  font-family: var(--font-mono);
  font-size: .7rem;
  color: var(--text-3);
  letter-spacing: .1em;
}
.project-links { display: flex; gap: 8px; }
.project-link {
  width: 32px; height: 32px;
  display: flex; align-items: center; justify-content: center;
  border-radius: var(--r-sm);
  background: var(--surface-h);
  color: var(--text-2);
  transition: all .25s;
}
.project-link svg { width: 15px; height: 15px; }
.project-link:hover { color: var(--accent); background: rgba(79,163,247,.12); }

/* Project Preview area */
.project-preview {
  margin: 16px 24px;
  border-radius: var(--r-md);
  overflow: hidden;
  height: 130px;
  position: relative;
  display: flex; flex-direction: column;
}
.preview-dots {
  display: flex; gap: 5px;
  padding: 8px 10px;
  background: rgba(0,0,0,.3);
  border-bottom: 1px solid rgba(255,255,255,.05);
}
.preview-dots span {
  width: 7px; height: 7px; border-radius: 50%;
}
.preview-dots span:nth-child(1) { background: #ff5f57; }
.preview-dots span:nth-child(2) { background: #ffbd2e; }
.preview-dots span:nth-child(3) { background: #28c940; }
.preview-content {
  flex: 1; padding: 14px;
  display: flex; flex-direction: column; gap: 8px;
}
.preview-bar {
  height: 6px;
  border-radius: 99px;
  background: rgba(255,255,255,.12);
}
.w80 { width: 80%; }
.w70 { width: 70%; }
.w60 { width: 60%; }
.w55 { width: 55%; }
.w50 { width: 50%; }
.w40 { width: 40%; }

/* Preview theme colours */
.shopflow-preview { background: linear-gradient(135deg, rgba(79,163,247,.08), rgba(167,139,250,.05)); }
.sayzen-preview   { background: linear-gradient(135deg, rgba(52,211,153,.08), rgba(79,163,247,.05)); }
.kanzy-preview    { background: linear-gradient(135deg, rgba(251,191,36,.06), rgba(239,68,68,.05)); }
.airways-preview  { background: linear-gradient(135deg, rgba(99,179,237,.08), rgba(52,211,153,.05)); }
.portfolio-preview{ background: linear-gradient(135deg, rgba(167,139,250,.08), rgba(79,163,247,.05)); }

.preview-cards { display: flex; gap: 8px; margin-top: 2px; }
.preview-card-mini {
  flex: 1; height: 36px;
  background: rgba(255,255,255,.06);
  border-radius: 6px;
  border: 1px solid rgba(255,255,255,.05);
}

/* Bank preview */
.preview-card-bank {
  background: linear-gradient(135deg, rgba(52,211,153,.2), rgba(79,163,247,.15));
  border-radius: 8px;
  padding: 10px 14px;
  border: 1px solid rgba(52,211,153,.2);
  margin-bottom: 4px;
}
.bank-number { font-family: var(--font-mono); font-size: .72rem; color: rgba(255,255,255,.7); letter-spacing: .15em; }
.bank-name   { font-family: var(--font-mono); font-size: .65rem; color: rgba(255,255,255,.5); margin-top: 4px; }
.bank-stats  { display: flex; flex-direction: column; gap: 5px; }
.bank-stat   { display: flex; }

/* Phone frame */
.phone-frame {
  display: flex; justify-content: center; align-items: flex-start;
  height: 100%; padding-top: 4px;
}
.phone-screen {
  width: 60px;
  background: rgba(251,191,36,.08);
  border: 1px solid rgba(251,191,36,.2);
  border-radius: 10px;
  padding: 8px;
  display: flex; flex-direction: column; gap: 5px;
}
.phone-bar { height: 4px; border-radius: 99px; background: rgba(255,255,255,.12); }
.phone-bar.w60 { width: 60%; }
.phone-bar.w40 { width: 40%; }
.phone-img {
  height: 28px;
  background: rgba(251,191,36,.12);
  border-radius: 5px;
  margin-top: 2px;
}

/* Flight preview */
.flight-row {
  display: flex; align-items: center; gap: 8px;
  padding: 8px 0;
}
.flight-city {
  font-family: var(--font-mono); font-size: .75rem;
  color: var(--accent-3); font-weight: 700;
}
.flight-line { flex: 1; color: rgba(255,255,255,.3); }
.flight-line svg { width: 100%; }

/* Code preview */
.preview-code {
  font-family: var(--font-mono);
  font-size: .68rem;
  line-height: 1.8;
  display: flex; flex-direction: column; gap: 0;
}
.code-line { display: block; }
.code-line.indent { padding-left: 14px; }
.code-tag  { color: var(--accent); }
.code-attr { color: var(--accent-2); }
.code-val  { color: var(--accent-3); }

.project-body { padding: 16px 24px 24px; flex: 1; display: flex; flex-direction: column; gap: 10px; }
.project-body h3 {
  font-family: var(--font-display);
  font-size: 1.1rem; font-weight: 700;
}
.project-body p { color: var(--text-2); font-size: .88rem; line-height: 1.65; flex: 1; }
.project-tags { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 4px; }
.project-tags span {
  padding: 4px 10px;
  background: rgba(79,163,247,.08);
  border: 1px solid rgba(79,163,247,.15);
  border-radius: 99px;
  font-family: var(--font-mono);
  font-size: .7rem;
  color: var(--accent);
}

/* ── EXPERIENCE ────────────────────────────────────────────── */
.experience { background: var(--bg-1); }
.timeline {
  position: relative;
  max-width: 900px; margin: 0 auto 60px;
  padding: 0 0 0 20px;
}
.timeline::before {
  content: '';
  position: absolute;
  left: 20px; top: 0; bottom: 0;
  width: 1px;
  background: linear-gradient(to bottom, var(--accent), transparent);
}
.timeline-item {
  position: relative;
  padding: 0 0 40px 48px;
}
.timeline-item.right { padding-left: 48px; }
.timeline-dot {
  position: absolute;
  left: -5px; top: 4px;
  width: 11px; height: 11px;
  border-radius: 50%;
  background: var(--accent);
  box-shadow: 0 0 12px rgba(79,163,247,.6);
  z-index: 1;
}
.timeline-content {
  padding: 24px 28px;
  border-radius: var(--r-lg);
}
.timeline-date {
  font-family: var(--font-mono);
  font-size: .72rem;
  color: var(--accent);
  letter-spacing: .08em;
  margin-bottom: 8px;
}
.timeline-badge {
  display: inline-block;
  padding: 3px 10px;
  border-radius: 99px;
  font-size: .7rem;
  font-family: var(--font-mono);
  margin-bottom: 10px;
}
.timeline-badge.education { background: rgba(79,163,247,.12); color: var(--accent); border: 1px solid rgba(79,163,247,.2); }
.timeline-badge.work      { background: rgba(52,211,153,.12); color: var(--accent-3); border: 1px solid rgba(52,211,153,.2); }
.timeline-badge.hack      { background: rgba(167,139,250,.12); color: var(--accent-2); border: 1px solid rgba(167,139,250,.2); }
.timeline-content h3 { font-family: var(--font-display); font-size: 1.05rem; font-weight: 700; margin-bottom: 4px; }
.timeline-place { font-size: .82rem; color: var(--accent); margin-bottom: 8px; font-family: var(--font-mono); }
.timeline-content p { color: var(--text-2); font-size: .88rem; line-height: 1.65; }

.certs-title {
  font-family: var(--font-display);
  font-size: 1.4rem; font-weight: 700;
  margin-bottom: 20px;
  text-align: center;
}
.certs-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px,1fr));
  gap: 16px;
}
.cert-card {
  padding: 18px 22px;
  display: flex; align-items: center; gap: 14px;
  border-radius: var(--r-md);
}
.cert-icon { font-size: 1.6rem; flex-shrink: 0; }
.cert-name { font-size: .88rem; font-weight: 600; margin-bottom: 2px; }
.cert-org  { font-size: .75rem; color: var(--text-2); font-family: var(--font-mono); }

/* ── CONTACT ───────────────────────────────────────────────── */
.contact { background: var(--bg); }
.contact-wrapper {
  display: grid;
  grid-template-columns: 1fr 1.4fr;
  gap: 48px;
  align-items: start;
}
.contact-lead {
  font-size: 1rem; line-height: 1.75;
  color: var(--text-2);
  margin-bottom: 28px;
}
.contact-lead strong { color: var(--accent); }
.contact-items { display: flex; flex-direction: column; gap: 12px; }
.contact-item {
  display: flex; align-items: center; gap: 14px;
  padding: 16px 20px;
  border-radius: var(--r-md);
  transition: all .3s;
}
.contact-item:hover { transform: translateX(4px); border-color: var(--border-h); }
.contact-item-icon {
  width: 40px; height: 40px;
  background: rgba(79,163,247,.1);
  border: 1px solid rgba(79,163,247,.2);
  border-radius: var(--r-sm);
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
}
.contact-item-icon svg { width: 18px; height: 18px; color: var(--accent); }
.contact-label { display: block; font-size: .72rem; color: var(--text-3); font-family: var(--font-mono); margin-bottom: 2px; }
.contact-value { font-size: .88rem; font-weight: 500; }

/* Form */
.contact-form { padding: 36px; border-radius: var(--r-lg); display: flex; flex-direction: column; gap: 18px; }
.form-group { display: flex; flex-direction: column; gap: 7px; }
.form-group label { font-size: .82rem; color: var(--text-2); font-weight: 500; }
.form-group input,
.form-group textarea {
  background: rgba(255,255,255,.04);
  border: 1px solid var(--border);
  border-radius: var(--r-sm);
  padding: 12px 16px;
  color: var(--text);
  font-family: var(--font-body);
  font-size: .92rem;
  transition: border-color .3s, box-shadow .3s;
  outline: none;
  resize: none;
}
.form-group input::placeholder,
.form-group textarea::placeholder { color: var(--text-3); }
.form-group input:focus,
.form-group textarea:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(79,163,247,.12);
}
.form-submit { width: 100%; justify-content: center; border-radius: var(--r-sm); padding: 14px; }
.form-success {
  display: none;
  align-items: center; gap: 10px;
  padding: 12px 16px;
  background: rgba(52,211,153,.1);
  border: 1px solid rgba(52,211,153,.25);
  border-radius: var(--r-sm);
  color: var(--accent-3);
  font-size: .88rem;
}
.form-success svg { width: 16px; height: 16px; }
.form-success.show { display: flex; }

/* ── FOOTER ────────────────────────────────────────────────── */
.footer {
  padding: 36px 0;
  border-top: 1px solid var(--border);
  background: var(--bg-1);
}
.footer-inner {
  display: flex; align-items: center; flex-wrap: wrap; gap: 16px;
  justify-content: space-between;
}
.footer-logo {
  font-family: var(--font-display);
  font-size: 1.1rem;
  font-weight: 800;
}
.footer-copy { font-size: .8rem; color: var(--text-3); font-family: var(--font-mono); }
.footer-links { display: flex; gap: 14px; }
.footer-links a {
  width: 34px; height: 34px;
  display: flex; align-items: center; justify-content: center;
  border-radius: var(--r-sm);
  background: var(--surface);
  border: 1px solid var(--border);
  color: var(--text-2);
  transition: all .3s;
}
.footer-links a svg { width: 15px; height: 15px; }
.footer-links a:hover { color: var(--accent); border-color: rgba(79,163,247,.3); background: rgba(79,163,247,.08); }

/* ── BACK TO TOP ───────────────────────────────────────────── */
.back-top {
  position: fixed;
  bottom: 32px; right: 32px;
  width: 44px; height: 44px;
  background: linear-gradient(135deg, var(--accent), var(--accent-2));
  border-radius: 50%;
  border: none; cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  color: #fff;
  opacity: 0; transform: translateY(10px);
  transition: opacity .35s, transform .35s, box-shadow .3s;
  z-index: 900;
  box-shadow: 0 4px 20px rgba(79,163,247,.3);
}
.back-top svg { width: 18px; height: 18px; }
.back-top.visible { opacity:1; transform: translateY(0); }
.back-top:hover { box-shadow: 0 6px 30px rgba(79,163,247,.5); transform: translateY(-3px); }

/* ── RESPONSIVE ────────────────────────────────────────────── */
@media (max-width: 900px) {
  .skills-wrapper { grid-template-columns: 1fr; }
  .skills-categories { flex-direction: row; flex-wrap: wrap; gap: 6px; }
  .skill-cat { padding: 10px 14px; font-size: .82rem; }
  .contact-wrapper { grid-template-columns: 1fr; }
  .timeline::before { left: 12px; }
  .timeline { padding-left: 10px; }
  .timeline-item { padding-left: 36px; }
  .timeline-dot { left: -5px; }
}

@media (max-width: 768px) {
  .nav-links, .nav-cta { display: none; }
  .hamburger { display: flex; }

  .nav-links.open {
    display: flex;
    flex-direction: column;
    position: fixed;
    inset: 0; top: 60px;
    background: rgba(5,8,16,.97);
    backdrop-filter: blur(24px);
    align-items: center; justify-content: center;
    gap: 24px;
    z-index: 999;
  }
  .nav-links.open .nav-link { font-size: 1.4rem; }
  .nav-links.open .nav-cta { display: block; font-size: 1rem; }

  .hero-content { text-align: center; }
  .hero-desc { margin: 0 auto 36px; }
  .hero-actions { justify-content: center; }
  .hero-stats { justify-content: center; gap: 20px; }
  .about-grid { grid-template-columns: 1fr; }
  .projects-grid { grid-template-columns: 1fr; }
  .footer-inner { flex-direction: column; text-align: center; }
}

@media (max-width: 480px) {
  .section { padding: 70px 0; }
  .container { padding: 0 18px; }
  .hero { padding: 120px 18px 60px; }
  .hero-stats { flex-direction: column; gap: 16px; }
  .stat-divider { display: none; }
  .certs-grid { grid-template-columns: 1fr; }
  .contact-form { padding: 22px; }
}

/* ── HERO PHOTO LAYOUT ─────────────────────────────────────── */
.hero-layout {
  display: flex;
  align-items: center;
  gap: 80px;
  width: 100%;
  max-width: 1180px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}

.hero-photo-col {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero-photo-wrap {
  position: relative;
  width: 320px;
  height: 380px;
}

.hero-photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center top;
  border-radius: 28px;
  position: relative;
  z-index: 2;
  border: 1px solid rgba(79,163,247,.2);
  box-shadow: 0 30px 80px rgba(0,0,0,.6), 0 0 60px rgba(79,163,247,.1);
  filter: contrast(1.02) brightness(1.01);
}

.hero-photo-ring {
  position: absolute;
  inset: -12px;
  border-radius: 36px;
  border: 1px solid rgba(79,163,247,.15);
  z-index: 1;
  animation: ringPulse 3s ease-in-out infinite;
}

.hero-photo-ring.ring-2 {
  inset: -24px;
  border-color: rgba(167,139,250,.08);
  animation-delay: -1.5s;
}

@keyframes ringPulse {
  0%, 100% { opacity: 0.5; transform: scale(1); }
  50% { opacity: 1; transform: scale(1.015); }
}

.hero-photo-badge {
  position: absolute;
  bottom: -16px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(5,8,16,.9);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(52,211,153,.3);
  border-radius: 99px;
  padding: 8px 18px;
  font-size: .78rem;
  font-family: var(--font-mono);
  color: var(--accent-3);
  display: flex;
  align-items: center;
  gap: 8px;
  white-space: nowrap;
  z-index: 3;
  box-shadow: 0 8px 24px rgba(0,0,0,.4);
}

.hero-photo-badge .badge-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--accent-3);
  box-shadow: 0 0 8px var(--accent-3);
  animation: blink 1.4s ease-in-out infinite;
}

.hero-content {
  flex: 1;
  min-width: 0;
}

/* Remove the old hero-badge since we moved badge to photo */
.hero .hero-badge { margin-bottom: 20px; }

/* Responsive photo */
@media (max-width: 960px) {
  .hero-layout {
    flex-direction: column-reverse;
    gap: 50px;
    text-align: center;
  }
  .hero-photo-wrap {
    width: 220px;
    height: 260px;
  }
  .hero-content { text-align: center; }
  .hero-desc { margin: 0 auto 36px; }
  .hero-actions { justify-content: center; }
  .hero-stats { justify-content: center; gap: 20px; }
}

@media (max-width: 480px) {
  .hero-photo-wrap {
    width: 180px;
    height: 215px;
  }
}

/* ── PROJECT LINKS REDESIGN ────────────────────────────────── */
.project-links {
  display: flex;
  gap: 8px;
  align-items: center;
}

.project-link {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 5px 12px;
  border-radius: 99px;
  font-size: .72rem;
  font-family: var(--font-mono);
  font-weight: 500;
  transition: all .25s;
  text-decoration: none;
  border: 1px solid transparent;
}

.project-link-gh {
  background: rgba(255,255,255,.05);
  border-color: rgba(255,255,255,.1);
  color: var(--text-2);
}
.project-link-gh:hover {
  background: rgba(255,255,255,.1);
  border-color: rgba(255,255,255,.2);
  color: var(--text);
  transform: translateY(-1px);
}

.project-link-live {
  background: rgba(79,163,247,.1);
  border-color: rgba(79,163,247,.25);
  color: var(--accent);
}
.project-link-live:hover {
  background: rgba(79,163,247,.2);
  border-color: rgba(79,163,247,.5);
  box-shadow: 0 0 16px rgba(79,163,247,.2);
  transform: translateY(-1px);
}

.project-link svg { flex-shrink: 0; }

/* Taller preview for SVG illustrations */
.project-preview {
  margin: 0 !important;
  border-radius: 0 !important;
  height: 140px !important;
  border-top: 1px solid rgba(255,255,255,.05);
  border-bottom: 1px solid rgba(255,255,255,.05);
}

.project-preview svg { display: block; }

.project-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 20px 14px;
}
