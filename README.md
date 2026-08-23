# Tj13
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="theme-color" content="#0a0a0a">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>IRON LIFE — Build Yourself</title>
<style>
/* ===== IRON LIFE CSS ===== */
:root {
  --bg: #0a0a0a;
  --bg-card: #141414;
  --bg-card-hover: #1a1a1a;
  --bg-input: #1e1e1e;
  --bg-elevated: #1c1c1c;
  --text: #e8e8e8;
  --text-secondary: #888;
  --text-muted: #555;
  --accent: #e84520;
  --accent-hover: #ff5a30;
  --gold: #d4a017;
  --gold-light: #f0c040;
  --green: #2ecc71;
  --green-dark: #27ae60;
  --red: #e74c3c;
  --blue: #3498db;
  --border: #2a2a2a;
  --border-light: #333;
  --radius: 12px;
  --radius-sm: 8px;
  --radius-lg: 16px;
  --nav-height: 68px;
  --header-height: 56px;
  --safe-bottom: env(safe-area-inset-bottom, 0px);
}
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { font-size: 16px; -webkit-text-size-adjust: 100%; }
body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, sans-serif;
  background: var(--bg);
  color: var(--text);
  min-height: 100vh;
  min-height: 100dvh;
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
  padding-bottom: calc(var(--nav-height) + var(--safe-bottom));
}
input, textarea, select, button { font-family: inherit; font-size: inherit; color: inherit; }
input[type="number"], input[type="text"], input[type="date"], input[type="time"], textarea, select {
  background: var(--bg-input);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  padding: 12px 14px;
  color: var(--text);
  width: 100%;
  outline: none;
  -webkit-appearance: none;
}
input:focus, textarea:focus, select:focus { border-color: var(--accent); }
textarea { resize: vertical; min-height: 80px; }
button {
  cursor: pointer;
  border: none;
  outline: none;
  -webkit-tap-highlight-color: transparent;
}
a { color: var(--accent); text-decoration: none; }

/* Scrollbar */
::-webkit-scrollbar { width: 4px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: var(--border); border-radius: 2px; }

/* Header */
.app-header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: var(--bg);
  border-bottom: 1px solid var(--border);
  padding: 12px 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: var(--header-height);
}
.app-header h1 {
  font-size: 1.3rem;
  font-weight: 800;
  letter-spacing: 3px;
  text-transform: uppercase;
  background: linear-gradient(135deg, var(--accent), var(--gold));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.app-header .subtitle {
  font-size: 0.65rem;
  letter-spacing: 4px;
  color: var(--text-muted);
  text-transform: uppercase;
  margin-top: -2px;
}
.header-actions { display: flex; gap: 8px; }
.header-btn {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  padding: 8px 12px;
  color: var(--text-secondary);
  font-size: 0.8rem;
}

/* Bottom Navigation */
.bottom-nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 200;
  background: #111;
  border-top: 1px solid var(--border);
  display: flex;
  justify-content: space-around;
  align-items: center;
  padding: 6px 4px;
  padding-bottom: calc(6px + var(--safe-bottom));
  height: calc(var(--nav-height) + var(--safe-bottom));
}
.nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  padding: 6px 8px;
  border-radius: var(--radius-sm);
  background: none;
  color: var(--text-muted);
  font-size: 0.6rem;
  letter-spacing: 1px;
  text-transform: uppercase;
  font-weight: 600;
  transition: color 0.2s;
  min-width: 48px;
}
.nav-item.active { color: var(--accent); }
.nav-item svg { width: 22px; height: 22px; }

/* Views */
.view { display: none; padding: 16px; padding-bottom: 24px; animation: fadeIn 0.2s ease; }
.view.active { display: block; }
@keyframes fadeIn { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: translateY(0); } }

/* Cards */
.card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 16px;
  margin-bottom: 12px;
}
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}
.card-title {
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--text-secondary);
}

/* Buttons */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 14px 20px;
  border-radius: var(--radius-sm);
  font-weight: 700;
  font-size: 0.85rem;
  letter-spacing: 1px;
  text-transform: uppercase;
  transition: all 0.15s;
  min-height: 48px;
}
.btn-primary {
  background: var(--accent);
  color: #fff;
}
.btn-primary:active { background: var(--accent-hover); transform: scale(0.97); }
.btn-secondary {
  background: var(--bg-input);
  border: 1px solid var(--border);
  color: var(--text);
}
.btn-secondary:active { background: var(--border); }
.btn-gold {
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  color: #000;
}
.btn-danger {
  background: var(--red);
  color: #fff;
}
.btn-success {
  background: var(--green);
  color: #fff;
}
.btn-full { width: 100%; }
.btn-sm { padding: 8px 14px; font-size: 0.75rem; min-height: 36px; }
.btn-lg { padding: 18px 24px; font-size: 1rem; }

/* Quick Actions Grid */
.quick-actions {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}
.quick-action {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 16px 12px;
  text-align: center;
  color: var(--text);
  transition: all 0.15s;
}
.quick-action:active { transform: scale(0.96); border-color: var(--accent); }
.quick-action .qa-icon { font-size: 1.5rem; margin-bottom: 6px; }
.quick-action .qa-label { font-size: 0.7rem; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; }
.quick-action .qa-sub { font-size: 0.6rem; color: var(--text-muted); margin-top: 2px; }
.quick-action.accent { border-color: var(--accent); background: linear-gradient(135deg, rgba(232,69,32,0.1), rgba(232,69,32,0.02)); }

/* Stats Grid */
.stats-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}
.stat-box {
  background: var(--bg-input);
  border-radius: var(--radius-sm);
  padding: 14px;
  text-align: center;
}
.stat-value {
  font-size: 1.6rem;
  font-weight: 800;
  color: var(--gold);
  line-height: 1;
}
.stat-value.accent { color: var(--accent); }
.stat-value.green { color: var(--green); }
.stat-label {
  font-size: 0.6rem;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  color: var(--text-muted);
  margin-top: 6px;
}

/* XP Bar */
.xp-bar-container {
  background: var(--bg-input);
  border-radius: 20px;
  height: 24px;
  overflow: hidden;
  position: relative;
  margin: 8px 0;
}
.xp-bar {
  height: 100%;
  background: linear-gradient(90deg, var(--accent), var(--gold));
  border-radius: 20px;
  transition: width 0.5s ease;
  min-width: 2px;
}
.xp-bar-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 0.65rem;
  font-weight: 700;
  letter-spacing: 1px;
  color: #fff;
  text-shadow: 0 1px 3px rgba(0,0,0,0.5);
}

/* Level Badge */
.level-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: linear-gradient(135deg, rgba(212,160,23,0.2), rgba(212,160,23,0.05));
  border: 1px solid rgba(212,160,23,0.3);
  border-radius: 20px;
  padding: 6px 14px;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 1px;
  text-transform: uppercase;
  color: var(--gold);
}

/* Calendar */
.calendar-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 3px;
}
.cal-day {
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 4px;
  font-size: 0.7rem;
  font-weight: 600;
  background: var(--bg-input);
  position: relative;
}
.cal-day.today { border: 1px solid var(--accent); }
.cal-day.has-workout::after {
  content: '';
  position: absolute;
  bottom: 2px;
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: var(--green);
}
.cal-day.has-relapse { background: rgba(231,76,60,0.2); }
.cal-day.has-clean { background: rgba(46,204,113,0.15); }
.cal-day-label {
  font-size: 0.6rem;
  color: var(--text-muted);
  text-align: center;
  padding: 4px;
  font-weight: 600;
  letter-spacing: 1px;
}

/* Lists */
.list-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  margin-bottom: 8px;
  transition: all 0.15s;
}
.list-item:active { background: var(--bg-card-hover); }
.list-item-icon {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-sm);
  background: var(--bg-input);
  font-size: 1.2rem;
  flex-shrink: 0;
}
.list-item-content { flex: 1; min-width: 0; }
.list-item-title { font-weight: 600; font-size: 0.9rem; }
.list-item-sub { font-size: 0.75rem; color: var(--text-secondary); margin-top: 2px; }
.list-item-actions { display: flex; gap: 6px; flex-shrink: 0; }

/* Modal / Sheet */
.modal-overlay {
  display: none;
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0,0,0,0.7);
  z-index: 500;
  align-items: flex-end;
  justify-content: center;
}
.modal-overlay.active { display: flex; }
.modal-sheet {
  background: var(--bg-elevated);
  border-top: 1px solid var(--border);
  border-radius: 20px 20px 0 0;
  width: 100%;
  max-width: 500px;
  max-height: 90vh;
  overflow-y: auto;
  padding: 20px 16px;
  padding-bottom: calc(20px + var(--safe-bottom));
  animation: slideUp 0.25s ease;
}
@keyframes slideUp { from { transform: translateY(100%); } to { transform: translateY(0); } }
.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}
.modal-title {
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 1px;
  text-transform: uppercase;
}
.modal-close {
  background: var(--bg-input);
  border: none;
  color: var(--text-secondary);
  width: 36px;
  height: 36px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
}

/* Tags / Chips */
.chip {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 0.7rem;
  font-weight: 600;
  background: var(--bg-input);
  border: 1px solid var(--border);
  color: var(--text-secondary);
  cursor: pointer;
}
.chip.active { background: var(--accent); border-color: var(--accent); color: #fff; }
.chip-row { display: flex; flex-wrap: wrap; gap: 6px; }

/* Form Group */
.form-group { margin-bottom: 14px; }
.form-label {
  display: block;
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 1px;
  text-transform: uppercase;
  color: var(--text-secondary);
  margin-bottom: 6px;
}

/* Intervention Timer */
.intervention-timer {
  font-size: 5rem;
  font-weight: 900;
  text-align: center;
  font-variant-numeric: tabular-nums;
  letter-spacing: -2px;
  background: linear-gradient(135deg, var(--accent), var(--gold));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin: 24px 0;
  line-height: 1;
}
.intervention-stage {
  text-align: center;
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--gold);
  margin-bottom: 8px;
}
.intervention-message {
  text-align: center;
  font-size: 0.9rem;
  color: var(--text-secondary);
  line-height: 1.5;
  margin-bottom: 20px;
  font-style: italic;
}

/* Workout Set Row */
.set-row {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px;
  background: var(--bg-input);
  border-radius: var(--radius-sm);
  margin-bottom: 6px;
}
.set-row.completed { opacity: 0.5; background: rgba(46,204,113,0.08); }
.set-number {
  width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background: var(--border);
  font-size: 0.7rem;
  font-weight: 700;
  flex-shrink: 0;
}
.set-input {
  width: 60px;
  padding: 8px;
  text-align: center;
  font-size: 0.85rem;
  font-weight: 600;
}
.set-check {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: 2px solid var(--border);
  background: none;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  color: transparent;
  font-size: 1rem;
}
.set-check.checked {
  background: var(--green);
  border-color: var(--green);
  color: #fff;
}

/* Progress Bar */
.progress-bar {
  background: var(--bg-input);
  border-radius: 10px;
  height: 8px;
  overflow: hidden;
}
.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--accent), var(--gold));
  border-radius: 10px;
  transition: width 0.3s;
}

/* Empty State */
.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: var(--text-muted);
}
.empty-state .es-icon { font-size: 3rem; margin-bottom: 12px; }
.empty-state .es-text { font-size: 0.85rem; margin-bottom: 16px; }

/* Toast */
.toast {
  position: fixed;
  bottom: calc(var(--nav-height) + var(--safe-bottom) + 16px);
  left: 50%;
  transform: translateX(-50%) translateY(100px);
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 12px 20px;
  font-size: 0.8rem;
  font-weight: 600;
  z-index: 1000;
  transition: transform 0.3s ease;
  max-width: 90%;
  text-align: center;
}
.toast.show { transform: translateX(-50%) translateY(0); }
.toast.success { border-color: var(--green); }
.toast.error { border-color: var(--red); }

/* Streak Display */
.streak-display {
  display: flex;
  align-items: center;
  gap: 4px;
}
.streak-fire { font-size: 1.2rem; }
.streak-count { font-size: 1.4rem; font-weight: 800; color: var(--gold); }

/* Section Header */
.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 20px 0 12px;
}
.section-title {
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--text-secondary);
}

/* PR Badge */
.pr-badge {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 3px 8px;
  border-radius: 10px;
  font-size: 0.6rem;
  font-weight: 800;
  letter-spacing: 1px;
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  color: #000;
}

/* Toggle */
.toggle-container { display: flex; align-items: center; gap: 10px; }
.toggle {
  width: 48px;
  height: 28px;
  background: var(--bg-input);
  border: 1px solid var(--border);
  border-radius: 14px;
  position: relative;
  cursor: pointer;
  transition: background 0.2s;
  flex-shrink: 0;
}
.toggle.active { background: var(--accent); border-color: var(--accent); }
.toggle::after {
  content: '';
  width: 22px;
  height: 22px;
  background: #fff;
  border-radius: 50%;
  position: absolute;
  top: 2px;
  left: 2px;
  transition: transform 0.2s;
}
.toggle.active::after { transform: translateX(20px); }

/* Confirm Dialog */
.confirm-overlay {
  display: none;
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0,0,0,0.8);
  z-index: 600;
  align-items: center;
  justify-content: center;
  padding: 20px;
}
.confirm-overlay.active { display: flex; }
.confirm-box {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 24px;
  max-width: 340px;
  width: 100%;
  text-align: center;
}
.confirm-title { font-size: 1rem; font-weight: 700; margin-bottom: 8px; }
.confirm-message { font-size: 0.85rem; color: var(--text-secondary); margin-bottom: 20px; line-height: 1.5; }
.confirm-actions { display: flex; gap: 10px; }
.confirm-actions .btn { flex: 1; }

/* Tabs */
.tabs {
  display: flex;
  gap: 0;
  border-bottom: 1px solid var(--border);
  margin-bottom: 16px;
  overflow-x: auto;
}
.tab {
  padding: 10px 16px;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 1px;
  text-transform: uppercase;
  color: var(--text-muted);
  border-bottom: 2px solid transparent;
  background: none;
  white-space: nowrap;
  flex-shrink: 0;
}
.tab.active { color: var(--accent); border-bottom-color: var(--accent); }

/* Chart placeholder using bars */
.bar-chart {
  display: flex;
  align-items: flex-end;
  gap: 4px;
  height: 120px;
  padding: 8px 0;
}
.bar-col {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-end;
  height: 100%;
}
.bar {
  width: 100%;
  max-width: 30px;
  background: linear-gradient(180deg, var(--accent), var(--gold));
  border-radius: 3px 3px 0 0;
  min-height: 2px;
  transition: height 0.3s;
}
.bar-label {
  font-size: 0.55rem;
  color: var(--text-muted);
  margin-top: 4px;
  text-align: center;
}

/* Responsive */
@media (min-width: 500px) {
  .view { max-width: 480px; margin: 0 auto; }
  .bottom-nav { max-width: 500px; left: 50%; transform: translateX(-50%); border-radius: 20px 20px 0 0; }
}

/* Breathing circle */
.breathing-circle {
  width: 140px;
  height: 140px;
  border-radius: 50%;
  border: 3px solid var(--accent);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 20px auto;
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--gold);
  animation: breathe 12s ease-in-out infinite;
}
@keyframes breathe {
  0%, 100% { transform: scale(0.8); border-color: var(--text-muted); }
  25% { transform: scale(1.1); border-color: var(--accent); }
  50% { transform: scale(1.1); border-color: var(--gold); }
  75% { transform: scale(0.8); border-color: var(--text-muted); }
}

/* Habit icon circle */
.habit-check-btn {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  border: 2px solid var(--border);
  background: none;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  flex-shrink: 0;
  transition: all 0.2s;
}
.habit-check-btn.done {
  background: var(--green);
  border-color: var(--green);
}

/* Exercise item in library */
.exercise-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 14px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  margin-bottom: 6px;
}
.exercise-name { font-weight: 600; font-size: 0.85rem; }
.exercise-cat { font-size: 0.65rem; color: var(--text-muted); }

/* Day selector */
.day-selector {
  display: flex;
  gap: 4px;
  overflow-x: auto;
  padding: 4px 0;
  margin-bottom: 12px;
}
.day-btn {
  padding: 8px 12px;
  border-radius: var(--radius-sm);
  background: var(--bg-input);
  border: 1px solid var(--border);
  color: var(--text-secondary);
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 1px;
  text-transform: uppercase;
  white-space: nowrap;
  flex-shrink: 0;
}
.day-btn.active { background: var(--accent); border-color: var(--accent); color: #fff; }
</style>
</head>
<body>

<!-- HEADER -->
<header class="app-header">
  <div>
    <h1>IRON LIFE</h1>
    <div class="subtitle">BUILD YOURSELF</div>
  </div>
  <div class="header-actions">
    <button class="header-btn" onclick="App.showExport()">↑</button>
  </div>
</header>

<!-- VIEWS -->
<div id="view-home" class="view active"></div>
<div id="view-workout" class="view"></div>
<div id="view-habits" class="view"></div>
<div id="view-discipline" class="view"></div>
<div id="view-progress" class="view"></div>
<div id="view-history" class="view"></div>
<div id="view-settings" class="view"></div>
<div id="view-intervention" class="view"></div>
<div id="view-journal" class="view"></div>
<div id="view-bodyweight" class="view"></div>
<div id="view-workout-active" class="view"></div>
<div id="view-workout-builder" class="view"></div>
<div id="view-exercise-library" class="view"></div>

<!-- MODAL -->
<div id="modal-overlay" class="modal-overlay" onclick="if(event.target===this)App.closeModal()">
  <div id="modal-sheet" class="modal-sheet"></div>
</div>

<!-- CONFIRM DIALOG -->
<div id="confirm-overlay" class="confirm-overlay">
  <div class="confirm-box">
    <div id="confirm-title" class="confirm-title"></div>
    <div id="confirm-message" class="confirm-message"></div>
    <div class="confirm-actions">
      <button class="btn btn-secondary" onclick="App.confirmCancel()">Cancel</button>
      <button class="btn btn-danger" id="confirm-ok" onclick="App.confirmOk()">Confirm</button>
    </div>
  </div>
</div>

<!-- TOAST -->
<div id="toast" class="toast"></div>

<!-- BOTTOM NAV -->
<nav class="bottom-nav">
  <button class="nav-item active" data-view="home" onclick="App.navigate('home')">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>
    Home
  </button>
  <button class="nav-item" data-view="workout" onclick="App.navigate('workout')">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6.5 6.5h11M6.5 17.5h11M3 12h18"/><rect x="2" y="8" width="4" height="8" rx="1"/><rect x="18" y="8" width="4" height="8" rx="1"/></svg>
    Workout
  </button>
  <button class="nav-item" data-view="habits" onclick="App.navigate('habits')">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 11.08V12a10 10 0 11-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>
    Habits
  </button>
  <button class="nav-item" data-view="discipline" onclick="App.navigate('discipline')">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2L2 7l10 5 10-5-10-5z"/><path d="M2 17l10 5 10-5"/><path d="M2 12l10 5 10-5"/></svg>
    Discipline
  </button>
  <button class="nav-item" data-view="progress" onclick="App.navigate('progress')">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>
    Progress
  </button>
  <button class="nav-item" data-view="history" onclick="App.navigate('history')">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
    History
  </button>
  <button class="nav-item" data-view="settings" onclick="App.navigate('settings')">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 00.33 1.82l.06.06a2 2 0 010 2.83 2 2 0 01-2.83 0l-.06-.06a1.65 1.65 0 00-1.82-.33 1.65 1.65 0 00-1 1.51V21a2 2 0 01-4 0v-.09A1.65 1.65 0 009 19.4a1.65 1.65 0 00-1.82.33l-.06.06a2 2 0 01-2.83 0 2 2 0 010-2.83l.06-.06A1.65 1.65 0 004.68 15a1.65 1.65 0 00-1.51-1H3a2 2 0 010-4h.09A1.65 1.65 0 004.6 9a1.65 1.65 0 00-.33-1.82l-.06-.06a2 2 0 012.83-2.83l.06.06A1.65 1.65 0 009 4.68a1.65 1.65 0 001-1.51V3a2 2 0 014 0v.09a1.65 1.65 0 001 1.51 1.65 1.65 0 001.82-.33l.06-.06a2 2 0 012.83 2.83l-.06.06A1.65 1.65 0 0019.4 9a1.65 1.65 0 001.51 1H21a2 2 0 010 4h-.09a1.65 1.65 0 00-1.51 1z"/></svg>
    Settings
  </button>
</nav>

<script>
// ===== IRON LIFE APP =====
'use strict';

// ===== UTILITY =====
const uid = () => Date.now().toString(36) + Math.random().toString(36).substr(2, 9);
const today = () => new Date().toISOString().split('T')[0];
const now = () => Date.now();
const clamp = (v, min, max) => Math.max(min, Math.min(max, v));
const deepClone = o => JSON.parse(JSON.stringify(o));

// ===== STORAGE LAYER =====
const Store = {
  _key: 'ironlife_v1',
  _data: null,

  _default() {
    return {
      version: 1,
      profile: { name: '', unit: 'kg', created: today(), disciplineLabel: 'Discipline', interventionDuration: 5 },
      xpEvents: [],
      exercises: [],
      exerciseCategories: ['Chest','Back','Shoulders','Biceps','Triceps','Legs','Glutes','Core','Cardio','Full Body','Other'],
      workoutPrograms: [],
      completedWorkouts: [],
      habits: [],
      habitCompletions: [],
      disciplineCheckins: [],
      urges: [],
      interventions: [],
      relapses: [],
      bodyweight: [],
      journal: [],
      settings: { theme: 'dark', notifications: false },
      _processedXpEvents: {}
    };
  },

  load() {
    try {
      const raw = localStorage.getItem(this._key);
      if (!raw) { this._data = this._default(); this.save(); return this._data; }
      const d = JSON.parse(raw);
      if (!d || typeof d !== 'object') throw new Error('corrupt');
      // Migrate: merge defaults for missing keys
      const def = this._default();
      for (const k of Object.keys(def)) {
        if (d[k] === undefined) d[k] = def[k];
      }
      if (!d.profile.interventionDuration) d.profile.interventionDuration = 5;
      if (!d.profile.disciplineLabel) d.profile.disciplineLabel = 'Discipline';
      this._data = d;
      return d;
    } catch(e) {
      console.error('Store load error:', e);
      this._data = this._default();
      this.save();
      return this._data;
    }
  },

  save() {
    try {
      localStorage.setItem(this._key, JSON.stringify(this._data));
      return true;
    } catch(e) {
      console.error('Store save error:', e);
      App.toast('Storage error: data may not persist', 'error');
      return false;
    }
  },

  get data() {
    if (!this._data) this.load();
    return this._data;
  },

  reset() {
    this._data = this._default();
    this.save();
  },

  exportJSON() {
    return JSON.stringify(this._data, null, 2);
  },

  importJSON(json) {
    try {
      const d = JSON.parse(json);
      if (!d || typeof d !== 'object' || !d.version) throw new Error('Invalid format');
      const def = this._default();
      for (const k of Object.keys(def)) {
        if (d[k] === undefined) d[k] = def[k];
      }
      this._data = d;
      this.save();
      return true;
    } catch(e) {
      console.error('Import error:', e);
      return false;
    }
  }
};

// ===== XP SYSTEM =====
const XP = {
  levels: [
    { name: 'Rookie', xp: 0 },
    { name: 'Iron Apprentice', xp: 500 },
    { name: 'Iron Disciple', xp: 1500 },
    { name: 'Iron Warrior', xp: 3500 },
    { name: 'Iron Elite', xp: 7000 },
    { name: 'Iron Master', xp: 12000 },
    { name: 'Iron Legend', xp: 20000 },
    { name: 'Iron Titan', xp: 35000 },
    { name: 'Iron Immortal', xp: 60000 },
  ],

  getLevel(totalXP) {
    let lvl = this.levels[0];
    for (const l of this.levels) {
      if (totalXP >= l.xp) lvl = l;
      else break;
    }
    return lvl;
  },

  getNextLevel(totalXP) {
    for (const l of this.levels) {
      if (totalXP < l.xp) return l;
    }
    return null;
  },

  totalXP() {
    return Store.data.xpEvents.reduce((s, e) => s + (e.amount || 0), 0);
  },

  todayXP() {
    const t = today();
    return Store.data.xpEvents.filter(e => e.date === t).reduce((s, e) => s + (e.amount || 0), 0);
  },

  weekXP() {
    const d = new Date();
    const day = d.getDay();
    const monday = new Date(d);
    monday.setDate(d.getDate() - ((day + 6) % 7));
    const mondayStr = monday.toISOString().split('T')[0];
    return Store.data.xpEvents.filter(e => e.date >= mondayStr).reduce((s, e) => s + (e.amount || 0), 0);
  },

  addEvent(amount, reason, sourceId) {
    const d = Store.data;
    const key = sourceId ? `${sourceId}_${reason}` : null;
    if (key && d._processedXpEvents[key]) return false;
    d.xpEvents.push({ id: uid(), amount, reason, date: today(), timestamp: now(), sourceId: sourceId || null });
    if (key) d._processedXpEvents[key] = true;
    Store.save();
    return true;
  }
};

// ===== STREAKS =====
const Streaks = {
  discipline() {
    const checkins = Store.data.disciplineCheckins.sort((a,b) => b.date.localeCompare(a.date));
    if (!checkins.length) return { current: 0, best: 0 };
    let current = 0, best = 0, temp = 0;
    const t = today();
    const last = checkins[0];
    
    // Calculate best streak
    const sorted = [...checkins].sort((a,b) => a.date.localeCompare(b.date));
    for (let i = 0; i < sorted.length; i++) {
      if (sorted[i].status === 'clean' || sorted[i].status === 'urge_resisted') {
        if (i === 0) { temp = 1; }
        else {
          const prev = new Date(sorted[i-1].date);
          const cur = new Date(sorted[i].date);
          const diff = (cur - prev) / (1000*60*60*24);
          temp = diff <= 1 ? temp + 1 : 1;
        }
        best = Math.max(best, temp);
      } else {
        temp = 0;
      }
    }

    // Calculate current streak from today backwards
    const byDate = {};
    for (const c of checkins) {
      if (!byDate[c.date]) byDate[c.date] = c.status;
    }
    current = 0;
    let d2 = new Date();
    // Check if today is logged
    const todayStatus = byDate[t];
    if (!todayStatus) {
      // Check yesterday
      d2.setDate(d2.getDate() - 1);
    }
    while (true) {
      const ds = d2.toISOString().split('T')[0];
      const status = byDate[ds];
      if (status === 'clean' || status === 'urge_resisted') {
        current++;
        d2.setDate(d2.getDate() - 1);
      } else {
        break;
      }
    }
    best = Math.max(best, current);
    return { current, best };
  },

  workout() {
    const completed = Store.data.completedWorkouts.sort((a,b) => b.date.localeCompare(a.date));
    if (!completed.length) return { current: 0, best: 0 };
    const dates = [...new Set(completed.map(w => w.date))].sort();
    let best = 0, temp = 1;
    for (let i = 1; i < dates.length; i++) {
      const prev = new Date(dates[i-1]);
      const cur = new Date(dates[i]);
      const diff = (cur - prev) / (1000*60*60*24);
      if (diff <= 1) { temp++; } else { best = Math.max(best, temp); temp = 1; }
    }
    best = Math.max(best, temp);
    // Current streak
    let current = 0;
    const t = today();
    const byDate = new Set(completed.map(w => w.date));
    let d2 = new Date();
    if (!byDate.has(t)) d2.setDate(d2.getDate() - 1);
    while (true) {
      const ds = d2.toISOString().split('T')[0];
      if (byDate.has(ds)) { current++; d2.setDate(d2.getDate() - 1); } else break;
    }
    return { current, best };
  },

  habit(habitId) {
    const completions = Store.data.habitCompletions.filter(c => c.habitId === habitId);
    if (!completions.length) return { current: 0, best: 0 };
    const dates = [...new Set(completions.map(c => c.date))].sort();
    let best = 0, temp = 1;
    for (let i = 1; i < dates.length; i++) {
      const prev = new Date(dates[i-1]);
      const cur = new Date(dates[i]);
      const diff = (cur - prev) / (1000*60*60*24);
      if (diff <= 1) { temp++; } else { best = Math.max(best, temp); temp = 1; }
    }
    best = Math.max(best, temp);
    let current = 0;
    const t = today();
    const byDate = new Set(completions.map(c => c.date));
    let d2 = new Date();
    if (!byDate.has(t)) d2.setDate(d2.getDate() - 1);
    while (true) {
      const ds = d2.toISOString().split('T')[0];
      if (byDate.has(ds)) { current++; d2.setDate(d2.getDate() - 1); } else break;
    }
    return { current, best };
  }
};

// ===== DISCIPLINE STATS =====
const DisciplineStats = {
  get() {
    const d = Store.data;
    const streaks = Streaks.discipline();
    const checkins = d.disciplineCheckins;
    const urges = d.urges;
    const interventions = d.interventions;
    const relapses = d.relapses;
    
    const cleanDays = checkins.filter(c => c.status === 'clean' || c.status === 'urge_resisted').length;
    const totalRelapses = relapses.length;
    const totalUrges = urges.length;
    const resisted = urges.filter(u => u.resisted).length;
    const pct = totalUrges > 0 ? Math.round((resisted / totalUrges) * 100) : 100;
    
    // Trigger analysis
    const triggers = {};
    for (const u of urges) {
      if (u.trigger) {
        triggers[u.trigger] = (triggers[u.trigger] || 0) + 1;
      }
    }
    const topTriggers = Object.entries(triggers).sort((a,b) => b[1] - a[1]).slice(0, 5);
    
    // Days since last relapse
    const sortedRelapses = relapses.sort((a,b) => b.date.localeCompare(a.date));
    let daysSince = null;
    if (sortedRelapses.length) {
      const last = new Date(sortedRelapses[0].date);
      const diff = (new Date(today()) - last) / (1000*60*60*24);
      daysSince = Math.floor(diff);
    }

    return {
      currentStreak: streaks.current,
      bestStreak: streaks.best,
      cleanDays,
      totalRelapses,
      totalUrges,
      resistedUrges: resisted,
      resistancePct: pct,
      daysSinceRelapse: daysSince,
      topTriggers
    };
  }
};

// ===== MAIN APP =====
const App = {
  currentView: 'home',
  _confirmCallback: null,
  _activeIntervention: null,
  _interventionTimer: null,
  _workoutTimer: null,
  _workoutStartTime: null,

  init() {
    Store.load();
    this.renderAll();
    this.restoreIntervention();
    // Prevent double-tap zoom
    document.addEventListener('dblclick', e => e.preventDefault(), { passive: false });
  },

  navigate(view) {
    this.currentView = view;
    document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
    document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
    const el = document.getElementById(`view-${view}`);
    if (el) el.classList.add('active');
    const navBtn = document.querySelector(`.nav-item[data-view="${view}"]`);
    if (navBtn) navBtn.classList.add('active');
    this.renderView(view);
    window.scrollTo(0, 0);
  },

  renderAll() {
    this.renderView(this.currentView);
  },

  renderView(view) {
    switch(view) {
      case 'home': this.renderHome(); break;
      case 'workout': this.renderWorkout(); break;
      case 'habits': this.renderHabits(); break;
      case 'discipline': this.renderDiscipline(); break;
      case 'progress': this.renderProgress(); break;
      case 'history': this.renderHistory(); break;
      case 'settings': this.renderSettings(); break;
      case 'journal': this.renderJournal(); break;
      case 'bodyweight': this.renderBodyweight(); break;
      case 'workout-active': if (this._activeWorkout) this.renderActiveWorkout(); break;
      case 'intervention': this.renderIntervention(); break;
      case 'exercise-library': this.renderExerciseLibrary(); break;
    }
  },

  toast(msg, type='') {
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.className = 'toast ' + type;
    requestAnimationFrame(() => t.classList.add('show'));
    setTimeout(() => t.classList.remove('show'), 2500);
  },

  confirm(title, message, callback) {
    document.getElementById('confirm-title').textContent = title;
    document.getElementById('confirm-message').textContent = message;
    document.getElementById('confirm-overlay').classList.add('active');
    this._confirmCallback = callback;
  },
  confirmOk() {
    document.getElementById('confirm-overlay').classList.remove('active');
    if (this._confirmCallback) this._confirmCallback();
    this._confirmCallback = null;
  },
  confirmCancel() {
    document.getElementById('confirm-overlay').classList.remove('active');
    this._confirmCallback = null;
  },

  openModal(html) {
    document.getElementById('modal-sheet').innerHTML = html;
    document.getElementById('modal-overlay').classList.add('active');
  },
  closeModal() {
    document.getElementById('modal-overlay').classList.remove('active');
  },

  // ===== HOME =====
  renderHome() {
    const d = Store.data;
    const totalXP = XP.totalXP();
    const level = XP.getLevel(totalXP);
    const nextLevel = XP.getNextLevel(totalXP);
    const todayXP = XP.todayXP();
    const weekXP = XP.weekXP();
    const ds = Streaks.discipline();
    const ws = Streaks.workout();
    
    // Today's status
    const todayStr = today();
    const todayWorkout = d.completedWorkouts.some(w => w.date === todayStr);
    const todayHabits = d.habits.map(h => {
      const done = d.habitCompletions.some(c => c.habitId === h.id && c.date === todayStr);
      return { ...h, done };
    });
    const habitsDone = todayHabits.filter(h => h.done).length;
    const habitsTotal = todayHabits.length;
    const todayCheckin = d.disciplineCheckins.find(c => c.date === todayStr);

    let xpBarPct = 0;
    let xpBarText = '';
    if (nextLevel) {
      const currentLevelXP = totalXP - level.xp;
      const needed = nextLevel.xp - level.xp;
      xpBarPct = Math.min(100, (currentLevelXP / needed) * 100);
      xpBarText = `${totalXP - level.xp} / ${needed} XP`;
    } else {
      xpBarPct = 100;
      xpBarText = `MAX LEVEL`;
    }

    // Last 7 days mini calendar
    let miniCal = '';
    for (let i = 6; i >= 0; i--) {
      const dt = new Date();
      dt.setDate(dt.getDate() - i);
      const ds2 = dt.toISOString().split('T')[0];
      const hasWorkout = d.completedWorkouts.some(w => w.date === ds2);
      const checkin = d.disciplineCheckins.find(c => c.date === ds2);
      const habitsComplete = d.habits.length > 0 && d.habits.every(h => d.habitCompletions.some(c => c.habitId === h.id && c.date === ds2));
      let cls = 'cal-day';
      if (i === 0) cls += ' today';
      if (hasWorkout) cls += ' has-workout';
      if (checkin?.status === 'relapse') cls += ' has-relapse';
      else if (checkin?.status === 'clean' || checkin?.status === 'urge_resisted') cls += ' has-clean';
      const dayLabel = dt.toLocaleDateString('en', { weekday: 'short' }).charAt(0);
      miniCal += `<div class="${cls}" title="${ds2}">${dayLabel}</div>`;
    }

    const label = d.profile.disciplineLabel || 'Discipline';

    document.getElementById('view-home').innerHTML = `
      <!-- Level & XP -->
      <div class="card">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
          <div class="level-badge">⚔ ${level.name}</div>
          <div style="font-size:0.75rem;color:var(--text-muted);">TOTAL: <span style="color:var(--gold);font-weight:800;">${totalXP}</span> XP</div>
        </div>
        <div class="xp-bar-container">
          <div class="xp-bar" style="width:${xpBarPct}%"></div>
          <div class="xp-bar-text">${xpBarText}</div>
        </div>
        <div style="display:flex;justify-content:space-between;margin-top:8px;font-size:0.7rem;color:var(--text-muted);">
          <span>Today: <span style="color:var(--gold)">${todayXP} XP</span></span>
          <span>This Week: <span style="color:var(--gold)">${weekXP} XP</span></span>
        </div>
      </div>

      <!-- Today's Status -->
      <div class="card">
        <div class="card-title" style="margin-bottom:10px;">Today's Status</div>
        <div class="stats-grid">
          <div class="stat-box">
            <div class="stat-value ${todayWorkout ? 'green' : ''}">${todayWorkout ? '✓' : '—'}</div>
            <div class="stat-label">Workout</div>
          </div>
          <div class="stat-box">
            <div class="stat-value ${habitsDone === habitsTotal && habitsTotal > 0 ? 'green' : ''}">${habitsDone}/${habitsTotal}</div>
            <div class="stat-label">Habits</div>
          </div>
          <div class="stat-box">
            <div class="stat-value">${ds.current}<span style="font-size:0.9rem;"> 🔥</span></div>
            <div class="stat-label">${label} Streak</div>
          </div>
          <div class="stat-box">
            <div class="stat-value">${ws.current}</div>
            <div class="stat-label">Workout Streak</div>
          </div>
        </div>
        ${todayCheckin ? `<div style="margin-top:10px;font-size:0.75rem;color:var(--text-secondary);">${label} today: <span style="color:${todayCheckin.status === 'clean' ? 'var(--green)' : todayCheckin.status === 'relapse' ? 'var(--red)' : 'var(--gold)'}">${todayCheckin.status.replace('_',' ').toUpperCase()}</span></div>` : ''}
      </div>

      <!-- Quick Actions -->
      <div class="section-header"><div class="section-title">Quick Actions</div></div>
      <div class="quick-actions">
        <button class="quick-action accent" onclick="App.startTodaysWorkout()">
          <div class="qa-icon">🏋️</div>
          <div class="qa-label">Start Workout</div>
          <div class="qa-sub">${todayWorkout ? 'Completed ✓' : "Today's session"}</div>
        </button>
        <button class="quick-action" onclick="App.quickCompleteHabits()">
          <div class="qa-icon">✓</div>
          <div class="qa-label">Complete Habits</div>
          <div class="qa-sub">${habitsDone}/${habitsTotal} done</div>
        </button>
        <button class="quick-action accent" onclick="App.startIntervention()">
          <div class="qa-icon">🛡</div>
          <div class="qa-label">Break The Urge</div>
          <div class="qa-sub">5-minute reset</div>
        </button>
        <button class="quick-action" onclick="App.navigate('bodyweight')">
          <div class="qa-icon">⚖</div>
          <div class="qa-label">Log Bodyweight</div>
          <div class="qa-sub">Track progress</div>
        </button>
        <button class="quick-action" onclick="App.navigate('journal')">
          <div class="qa-icon">📝</div>
          <div class="qa-label">Journal</div>
          <div class="qa-sub">Daily reflection</div>
        </button>
        <button class="quick-action" onclick="App.quickDisciplineCheckin()">
          <div class="qa-icon">⚡</div>
          <div class="qa-label">Log ${label}</div>
          <div class="qa-sub">Daily check-in</div>
        </button>
      </div>

      <!-- Last 7 Days -->
      <div class="section-header"><div class="section-title">Last 7 Days</div></div>
      <div class="card">
        <div class="calendar-grid">${miniCal}</div>
        <div style="display:flex;gap:12px;margin-top:8px;font-size:0.6rem;color:var(--text-muted);">
          <span><span style="display:inline-block;width:8px;height:8px;border-radius:50%;background:var(--green);"></span> Workout</span>
          <span><span style="display:inline-block;width:8px;height:8px;border-radius:2px;background:rgba(46,204,113,0.3);"></span> Clean</span>
          <span><span style="display:inline-block;width:8px;height:8px;border-radius:2px;background:rgba(231,76,60,0.3);"></span> Relapse</span>
        </div>
      </div>
    `;
  },

  // ===== WORKOUT =====
  renderWorkout() {
    const d = Store.data;
    const programs = d.workoutPrograms;
    const todayStr = today();
    const todayWorkout = d.completedWorkouts.find(w => w.date === todayStr);
    const dayOfWeek = new Date().getDay(); // 0=Sun
    const dayNames = ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
    const todayName = dayNames[dayOfWeek];

    // Find today's planned workout
    let todaysPlan = null;
    for (const prog of programs) {
      const dayPlan = prog.days?.find(d => d.day === todayName);
      if (dayPlan && dayPlan.exercises?.length) {
        todaysPlan = { program: prog, day: dayPlan };
        break;
      }
    }

    let html = `<div class="section-header"><div class="section-title">Workouts</div>
      <button class="btn btn-sm btn-secondary" onclick="App.navigate('exercise-library')">Library</button></div>`;

    if (todayWorkout) {
      html += `<div class="card" style="border-color:var(--green);">
        <div class="card-title" style="color:var(--green);">✓ Today's Workout Complete</div>
        <div style="font-size:0.85rem;margin-top:4px;">${todayWorkout.name}</div>
        <div style="font-size:0.75rem;color:var(--text-muted);margin-top:4px;">
          ${todayWorkout.exercises?.length || 0} exercises • ${todayWorkout.totalVolume || 0} kg vol
        </div>
      </div>`;
    } else if (todaysPlan) {
      html += `<div class="card" style="border-color:var(--accent);">
        <div class="card-title">Today: ${todayName}</div>
        <div style="font-size:1rem;font-weight:700;margin:8px 0;">${todaysPlan.day.name || todayName + ' Workout'}</div>
        <div style="font-size:0.8rem;color:var(--text-secondary);">${todaysPlan.day.exercises?.length || 0} exercises from ${todaysPlan.program.name}</div>
        <button class="btn btn-primary btn-full" style="margin-top:12px;" onclick="App.startWorkoutFromPlan('${todaysPlan.program.id}','${todayName}')">START WORKOUT</button>
      </div>`;
    } else {
      html += `<div class="card">
        <div class="empty-state">
          <div class="es-icon">🏋️</div>
          <div class="es-text">No workout planned for ${todayName}.<br>Create a program or start a quick workout.</div>
          <button class="btn btn-primary" onclick="App.createQuickWorkout()">QUICK WORKOUT</button>
        </div>
      </div>`;
    }

    // Programs list
    html += `<div class="section-header"><div class="section-title">Programs</div>
      <button class="btn btn-sm btn-primary" onclick="App.createProgram()">+ New</button></div>`;

    if (programs.length === 0) {
      html += `<div class="empty-state"><div class="es-icon">📋</div><div class="es-text">No programs yet. Create your first workout program.</div></div>`;
    } else {
      for (const prog of programs) {
        const dayCount = prog.days?.length || 0;
        html += `<div class="list-item" onclick="App.editProgram('${prog.id}')">
          <div class="list-item-icon">📋</div>
          <div class="list-item-content">
            <div class="list-item-title">${this.esc(prog.name)}</div>
            <div class="list-item-sub">${dayCount} day${dayCount !== 1 ? 's' : ''} planned</div>
          </div>
          <div class="list-item-actions">
            <button class="btn btn-sm btn-secondary" onclick="event.stopPropagation();App.duplicateProgram('${prog.id}')">⧉</button>
            <button class="btn btn-sm btn-secondary" onclick="event.stopPropagation();App.deleteProgram('${prog.id}')">✕</button>
          </div>
        </div>`;
      }
    }

    // Import
    html += `<div class="section-header"><div class="section-title">Import</div></div>
      <div class="card">
        <button class="btn btn-secondary btn-full" onclick="App.showImportWorkout()">Import Workout Plan (JSON/CSV/Text)</button>
      </div>`;

    // Recent workouts
    const recent = d.completedWorkouts.slice(-5).reverse();
    if (recent.length) {
      html += `<div class="section-header"><div class="section-title">Recent Workouts</div></div>`;
      for (const w of recent) {
        html += `<div class="list-item" onclick="App.viewCompletedWorkout('${w.id}')">
          <div class="list-item-icon">💪</div>
          <div class="list-item-content">
            <div class="list-item-title">${this.esc(w.name)}</div>
            <div class="list-item-sub">${w.date} • ${(w.exercises||[]).length} exercises • ${w.totalVolume || 0} vol</div>
          </div>
        </div>`;
      }
    }

    document.getElementById('view-workout').innerHTML = html;
  },

  esc(s) {
    const div = document.createElement('div');
    div.textContent = s || '';
    return div.innerHTML;
  },

  createProgram() {
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">New Program</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div class="form-group">
        <label class="form-label">Program Name</label>
        <input type="text" id="prog-name" placeholder="e.g. Push Pull Legs">
      </div>
      <button class="btn btn-primary btn-full" onclick="App.saveNewProgram()">CREATE PROGRAM</button>
    `);
  },

  saveNewProgram() {
    const name = document.getElementById('prog-name').value.trim();
    if (!name) { this.toast('Enter a name', 'error'); return; }
    const prog = { id: uid(), name, days: [] };
    Store.data.workoutPrograms.push(prog);
    Store.save();
    this.closeModal();
    this.renderWorkout();
    this.toast('Program created');
  },

  editProgram(progId) {
    const prog = Store.data.workoutPrograms.find(p => p.id === progId);
    if (!prog) return;
    const dayNames = ['Monday','Tuesday','Wednesday','Thursday','Friday','Saturday','Sunday'];
    
    let daysHtml = '';
    for (const dn of dayNames) {
      const day = prog.days?.find(d => d.day === dn);
      const exCount = day?.exercises?.length || 0;
      daysHtml += `<div class="list-item" onclick="App.editProgramDay('${progId}','${dn}')">
        <div class="list-item-icon">${exCount ? '💪' : '📅'}</div>
        <div class="list-item-content">
          <div class="list-item-title">${dn}</div>
          <div class="list-item-sub">${exCount} exercise${exCount !== 1 ? 's' : ''}${day ? ' — ' + this.esc(day.name || '') : ''}</div>
        </div>
      </div>`;
    }

    this.navigate('workout-builder');
    document.getElementById('view-workout-builder').innerHTML = `
      <div class="section-header">
        <button class="btn btn-sm btn-secondary" onclick="App.navigate('workout')">← Back</button>
        <div class="section-title">${this.esc(prog.name)}</div>
        <div></div>
      </div>
      <div class="form-group" style="margin:12px 0;">
        <label class="form-label">Program Name</label>
        <input type="text" id="edit-prog-name" value="${this.esc(prog.name)}" onchange="App.renameProgram('${progId}')">
      </div>
      <div class="section-header"><div class="section-title">Workout Days</div></div>
      ${daysHtml}
      <div style="margin-top:16px;">
        <button class="btn btn-secondary btn-full" onclick="App.showImportToProgram('${progId}')">Import Exercises</button>
      </div>
    `;
  },

  renameProgram(progId) {
    const prog = Store.data.workoutPrograms.find(p => p.id === progId);
    if (!prog) return;
    prog.name = document.getElementById('edit-prog-name').value.trim() || prog.name;
    Store.save();
  },

  editProgramDay(progId, dayName) {
    const prog = Store.data.workoutPrograms.find(p => p.id === progId);
    if (!prog) return;
    if (!prog.days) prog.days = [];
    let day = prog.days.find(d => d.day === dayName);
    if (!day) {
      day = { id: uid(), day: dayName, name: dayName + ' Workout', exercises: [] };
      prog.days.push(day);
      Store.save();
    }

    let exercisesHtml = '';
    for (const ex of (day.exercises || [])) {
      const setsHtml = (ex.sets || []).map((s, i) => 
        `<span style="font-size:0.7rem;color:var(--text-muted);">${s.reps || '?'}×${s.weight || 0}${s.weight ? 'kg' : ''}</span>`
      ).join(' · ');
      exercisesHtml += `<div class="list-item">
        <div class="list-item-content">
          <div class="list-item-title">${this.esc(ex.name)}</div>
          <div class="list-item-sub">${(ex.sets||[]).length} sets: ${setsHtml}</div>
        </div>
        <div class="list-item-actions">
          <button class="btn btn-sm btn-secondary" onclick="App.editExerciseInDay('${progId}','${dayName}','${ex.id}')">✎</button>
          <button class="btn btn-sm btn-secondary" onclick="App.removeExerciseFromDay('${progId}','${dayName}','${ex.id}')">✕</button>
        </div>
      </div>`;
    }

    this.navigate('workout-builder');
    document.getElementById('view-workout-builder').innerHTML = `
      <div class="section-header">
        <button class="btn btn-sm btn-secondary" onclick="App.editProgram('${progId}')">← Back</button>
        <div class="section-title">${dayName}</div>
        <div></div>
      </div>
      <div class="form-group" style="margin:12px 0;">
        <label class="form-label">Day Name</label>
        <input type="text" id="day-name" value="${this.esc(day.name)}" onchange="App.renameDay('${progId}','${dayName}')">
      </div>
      <div class="section-header"><div class="section-title">Exercises</div></div>
      ${exercisesHtml || '<div class="empty-state"><div class="es-text">No exercises added yet</div></div>'}
      <div style="margin-top:12px;display:flex;gap:8px;">
        <button class="btn btn-primary" style="flex:1;" onclick="App.addExerciseToDay('${progId}','${dayName}')">+ Add Exercise</button>
        <button class="btn btn-secondary" style="flex:1;" onclick="App.addExerciseToDayFromLibrary('${progId}','${dayName}')">From Library</button>
      </div>
    `;
  },

  renameDay(progId, dayName) {
    const prog = Store.data.workoutPrograms.find(p => p.id === progId);
    if (!prog) return;
    const day = prog.days?.find(d => d.day === dayName);
    if (!day) return;
    day.name = document.getElementById('day-name').value.trim() || day.name;
    Store.save();
  },

  addExerciseToDay(progId, dayName) {
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Add Exercise</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div class="form-group">
        <label class="form-label">Exercise Name</label>
        <input type="text" id="new-ex-name" placeholder="e.g. Bench Press">
      </div>
      <div class="form-group">
        <label class="form-label">Category</label>
        <select id="new-ex-cat">
          ${Store.data.exerciseCategories.map(c => `<option value="${c}">${c}</option>`).join('')}
        </select>
      </div>
      <div class="form-group">
        <label class="form-label">Sets</label>
        <input type="number" id="new-ex-sets" value="3" min="1" max="20">
      </div>
      <div class="form-group">
        <label class="form-label">Reps per set</label>
        <input type="number" id="new-ex-reps" value="10" min="1" max="100">
      </div>
      <div class="form-group">
        <label class="form-label">Weight (kg)</label>
        <input type="number" id="new-ex-weight" value="0" min="0" step="0.5">
      </div>
      <button class="btn btn-primary btn-full" onclick="App.saveNewExerciseToDay('${progId}','${dayName}')">ADD EXERCISE</button>
    `);
  },

  saveNewExerciseToDay(progId, dayName) {
    const name = document.getElementById('new-ex-name').value.trim();
    if (!name) { this.toast('Enter exercise name', 'error'); return; }
    const sets = parseInt(document.getElementById('new-ex-sets').value) || 3;
    const reps = parseInt(document.getElementById('new-ex-reps').value) || 10;
    const weight = parseFloat(document.getElementById('new-ex-weight').value) || 0;
    const cat = document.getElementById('new-ex-cat').value;

    const prog = Store.data.workoutPrograms.find(p => p.id === progId);
    if (!prog) return;
    const day = prog.days?.find(d => d.day === dayName);
    if (!day) return;
    if (!day.exercises) day.exercises = [];

    const exercise = {
      id: uid(),
      name,
      category: cat,
      sets: Array.from({length: sets}, () => ({ id: uid(), reps, weight, completed: false })),
      restTime: 90,
      notes: ''
    };

    day.exercises.push(exercise);

    // Add to library if not exists
    if (!Store.data.exercises.find(e => e.name.toLowerCase() === name.toLowerCase())) {
      Store.data.exercises.push({ id: uid(), name, category: cat, notes: '' });
    }

    Store.save();
    this.closeModal();
    this.editProgramDay(progId, dayName);
    this.toast('Exercise added');
  },

  addExerciseToDayFromLibrary(progId, dayName) {
    const exercises = Store.data.exercises;
    if (!exercises.length) {
      this.toast('Library is empty. Add exercises first.', 'error');
      return;
    }
    // Store context for all pick operations
    this._libContext = { progId, dayName };
    let listHtml = exercises.map(e => `
      <div class="exercise-item" onclick="App.pickLibraryExercise('${e.id}')">
        <div>
          <div class="exercise-name">${this.esc(e.name)}</div>
          <div class="exercise-cat">${e.category || 'Other'}</div>
        </div>
        <span style="color:var(--accent);">+</span>
      </div>
    `).join('');

    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Select Exercise</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <input type="text" id="lib-search" placeholder="Search..." oninput="App.filterLibrary(this.value)" style="margin-bottom:12px;">
      <div id="lib-list">${listHtml}</div>
    `);
  },

  filterLibrary(query) {
    const q = query.toLowerCase();
    const ctx = this._libContext || {};
    const filtered = Store.data.exercises.filter(e => e.name.toLowerCase().includes(q));
    document.getElementById('lib-list').innerHTML = filtered.map(e => `
      <div class="exercise-item" onclick="App.pickLibraryExercise('${e.id}')">
        <div>
          <div class="exercise-name">${this.esc(e.name)}</div>
          <div class="exercise-cat">${e.category || 'Other'}</div>
        </div>
        <span style="color:var(--accent);">+</span>
      </div>
    `).join('');
  },

  pickLibraryExercise(exLibId) {
    this._tempLibExId = exLibId;
    const libEx = Store.data.exercises.find(e => e.id === exLibId);
    if (!libEx) return;

    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">${this.esc(libEx.name)}</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div class="form-group">
        <label class="form-label">Sets</label>
        <input type="number" id="lib-sets" value="3" min="1" max="20">
      </div>
      <div class="form-group">
        <label class="form-label">Reps per set</label>
        <input type="number" id="lib-reps" value="10" min="1" max="100">
      </div>
      <div class="form-group">
        <label class="form-label">Weight (kg)</label>
        <input type="number" id="lib-weight" value="0" min="0" step="0.5">
      </div>
      <button class="btn btn-primary btn-full" onclick="App.confirmLibExercise()">ADD</button>
    `);
  },

  confirmLibExercise() {
    const libEx = Store.data.exercises.find(e => e.id === this._tempLibExId);
    const ctx = this._libContext || {};
    if (!libEx || !ctx.progId) return;
    const sets = parseInt(document.getElementById('lib-sets').value) || 3;
    const reps = parseInt(document.getElementById('lib-reps').value) || 10;
    const weight = parseFloat(document.getElementById('lib-weight').value) || 0;

    const prog = Store.data.workoutPrograms.find(p => p.id === ctx.progId);
    const day = prog?.days?.find(d => d.day === ctx.dayName);
    if (!day) return;
    if (!day.exercises) day.exercises = [];

    day.exercises.push({
      id: uid(), name: libEx.name, category: libEx.category,
      sets: Array.from({length: sets}, () => ({ id: uid(), reps, weight, completed: false })),
      restTime: 90, notes: ''
    });
    Store.save();
    this.closeModal();
    this.editProgramDay(ctx.progId, ctx.dayName);
    this.toast('Exercise added');
  },

  removeExerciseFromDay(progId, dayName, exId) {
    this.confirm('Remove Exercise', 'Remove this exercise from the template?', () => {
      const prog = Store.data.workoutPrograms.find(p => p.id === progId);
      const day = prog?.days?.find(d => d.day === dayName);
      if (!day) return;
      day.exercises = (day.exercises || []).filter(e => e.id !== exId);
      Store.save();
      this.editProgramDay(progId, dayName);
      this.toast('Exercise removed');
    });
  },

  editExerciseInDay(progId, dayName, exId) {
    const prog = Store.data.workoutPrograms.find(p => p.id === progId);
    const day = prog?.days?.find(d => d.day === dayName);
    const ex = day?.exercises?.find(e => e.id === exId);
    if (!ex) return;

    let setsHtml = (ex.sets || []).map((s, i) => `
      <div class="set-row">
        <div class="set-number">${i+1}</div>
        <input class="set-input" type="number" value="${s.reps || ''}" placeholder="Reps" min="0" id="edit-set-reps-${i}">
        <input class="set-input" type="number" value="${s.weight || ''}" placeholder="kg" min="0" step="0.5" id="edit-set-weight-${i}">
        <button class="btn btn-sm btn-secondary" onclick="App.removeSetFromTemplate('${progId}','${dayName}','${exId}',${i})">✕</button>
      </div>
    `).join('');

    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">${this.esc(ex.name)}</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div class="form-group">
        <label class="form-label">Exercise Name</label>
        <input type="text" id="edit-ex-name" value="${this.esc(ex.name)}">
      </div>
      <div class="section-header"><div class="section-title">Sets</div></div>
      ${setsHtml}
      <button class="btn btn-sm btn-secondary btn-full" style="margin:8px 0;" onclick="App.addSetToTemplate('${progId}','${dayName}','${exId}')">+ Add Set</button>
      <div class="form-group">
        <label class="form-label">Rest Time (seconds)</label>
        <input type="number" id="edit-ex-rest" value="${ex.restTime || 90}" min="0">
      </div>
      <div class="form-group">
        <label class="form-label">Notes</label>
        <textarea id="edit-ex-notes">${this.esc(ex.notes || '')}</textarea>
      </div>
      <button class="btn btn-primary btn-full" onclick="App.saveExerciseEdit('${progId}','${dayName}','${exId}')">SAVE</button>
    `);
  },

  addSetToTemplate(progId, dayName, exId) {
    const prog = Store.data.workoutPrograms.find(p => p.id === progId);
    const day = prog?.days?.find(d => d.day === dayName);
    const ex = day?.exercises?.find(e => e.id === exId);
    if (!ex) return;
    if (!ex.sets) ex.sets = [];
    const lastSet = ex.sets[ex.sets.length - 1] || { reps: 10, weight: 0 };
    ex.sets.push({ id: uid(), reps: lastSet.reps, weight: lastSet.weight, completed: false });
    Store.save();
    this.editExerciseInDay(progId, dayName, exId);
  },

  removeSetFromTemplate(progId, dayName, exId, setIdx) {
    const prog = Store.data.workoutPrograms.find(p => p.id === progId);
    const day = prog?.days?.find(d => d.day === dayName);
    const ex = day?.exercises?.find(e => e.id === exId);
    if (!ex || !ex.sets) return;
    ex.sets.splice(setIdx, 1);
    Store.save();
    this.editExerciseInDay(progId, dayName, exId);
  },

  saveExerciseEdit(progId, dayName, exId) {
    const prog = Store.data.workoutPrograms.find(p => p.id === progId);
    const day = prog?.days?.find(d => d.day === dayName);
    const ex = day?.exercises?.find(e => e.id === exId);
    if (!ex) return;
    ex.name = document.getElementById('edit-ex-name').value.trim() || ex.name;
    ex.restTime = parseInt(document.getElementById('edit-ex-rest').value) || 90;
    ex.notes = document.getElementById('edit-ex-notes').value;
    // Update sets
    (ex.sets || []).forEach((s, i) => {
      const repsEl = document.getElementById(`edit-set-reps-${i}`);
      const weightEl = document.getElementById(`edit-set-weight-${i}`);
      if (repsEl) s.reps = parseInt(repsEl.value) || 0;
      if (weightEl) s.weight = parseFloat(weightEl.value) || 0;
    });
    Store.save();
    this.closeModal();
    this.editProgramDay(progId, dayName);
    this.toast('Exercise saved');
  },

  deleteProgram(progId) {
    this.confirm('Delete Program', 'This will delete the program template. Completed workouts will be preserved.', () => {
      Store.data.workoutPrograms = Store.data.workoutPrograms.filter(p => p.id !== progId);
      Store.save();
      this.renderWorkout();
      this.toast('Program deleted');
    });
  },

  duplicateProgram(progId) {
    const prog = Store.data.workoutPrograms.find(p => p.id === progId);
    if (!prog) return;
    const dup = deepClone(prog);
    dup.id = uid();
    dup.name = prog.name + ' (Copy)';
    // Regenerate IDs
    for (const day of dup.days || []) {
      day.id = uid();
      for (const ex of day.exercises || []) {
        ex.id = uid();
        for (const s of ex.sets || []) s.id = uid();
      }
    }
    Store.data.workoutPrograms.push(dup);
    Store.save();
    this.renderWorkout();
    this.toast('Program duplicated');
  },

  // ACTIVE WORKOUT
  startTodaysWorkout() {
    const d = Store.data;
    const todayStr = today();
    if (d.completedWorkouts.some(w => w.date === todayStr)) {
      this.toast('Already completed today\'s workout');
      return;
    }
    const dayOfWeek = new Date().getDay();
    const dayNames = ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
    const todayName = dayNames[dayOfWeek];

    for (const prog of d.workoutPrograms) {
      const dayPlan = prog.days?.find(d => d.day === todayName);
      if (dayPlan && dayPlan.exercises?.length) {
        this.startWorkoutFromPlan(prog.id, todayName);
        return;
      }
    }
    this.createQuickWorkout();
  },

  startWorkoutFromPlan(progId, dayName) {
    const prog = Store.data.workoutPrograms.find(p => p.id === progId);
    if (!prog) return;
    const dayPlan = prog.days?.find(d => d.day === dayName);
    if (!dayPlan) return;

    // Create a deep copy of the exercises for this session
    const sessionExercises = deepClone(dayPlan.exercises || []);
    // Reset completions
    for (const ex of sessionExercises) {
      for (const s of (ex.sets || [])) s.completed = false;
    }

    this._activeWorkout = {
      id: uid(),
      programId: progId,
      name: dayPlan.name || dayName + ' Workout',
      date: today(),
      startTime: now(),
      exercises: sessionExercises,
      notes: ''
    };
    this._workoutStartTime = now();
    this.renderActiveWorkout();
    this.navigate('workout-active');
  },

  createQuickWorkout() {
    this._activeWorkout = {
      id: uid(),
      programId: null,
      name: 'Quick Workout',
      date: today(),
      startTime: now(),
      exercises: [],
      notes: ''
    };
    this._workoutStartTime = now();
    this.renderActiveWorkout();
    this.navigate('workout-active');
  },

  renderActiveWorkout() {
    const w = this._activeWorkout;
    if (!w) return;
    const elapsed = Math.floor((now() - (w.startTime || now())) / 1000);
    const mins = Math.floor(elapsed / 60);
    const secs = elapsed % 60;
    const totalSets = w.exercises.reduce((s, e) => s + (e.sets?.length || 0), 0);
    const completedSets = w.exercises.reduce((s, e) => s + (e.sets?.filter(st => st.completed).length || 0), 0);
    const totalVolume = w.exercises.reduce((s, e) => {
      return s + (e.sets || []).filter(st => st.completed).reduce((vs, st) => vs + ((st.weight || 0) * (st.reps || 0)), 0);
    }, 0);
    const pct = totalSets > 0 ? Math.round((completedSets / totalSets) * 100) : 0;

    let exercisesHtml = '';
    for (let ei = 0; ei < w.exercises.length; ei++) {
      const ex = w.exercises[ei];
      let setsHtml = '';
      for (let si = 0; si < (ex.sets || []).length; si++) {
        const s = ex.sets[si];
        setsHtml += `
          <div class="set-row ${s.completed ? 'completed' : ''}">
            <div class="set-number">${si+1}</div>
            <input class="set-input" type="number" value="${s.weight || ''}" placeholder="kg" min="0" step="0.5"
              onchange="App.updateActiveSet(${ei},${si},'weight',this.value)">
            <span style="font-size:0.7rem;color:var(--text-muted);">×</span>
            <input class="set-input" type="number" value="${s.reps || ''}" placeholder="reps" min="0"
              onchange="App.updateActiveSet(${ei},${si},'reps',this.value)">
            <button class="set-check ${s.completed ? 'checked' : ''}" onclick="App.toggleSetComplete(${ei},${si})">✓</button>
          </div>`;
      }
      exercisesHtml += `
        <div class="card">
          <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
            <div style="font-weight:700;">${this.esc(ex.name)}</div>
            <button class="btn btn-sm btn-secondary" onclick="App.removeExerciseFromActive(${ei})">✕</button>
          </div>
          ${setsHtml}
          <button class="btn btn-sm btn-secondary" style="margin-top:6px;" onclick="App.addSetToActive(${ei})">+ Add Set</button>
        </div>`;
    }

    document.getElementById('view-workout-active').innerHTML = `
      <div class="card" style="border-color:var(--accent);">
        <div style="display:flex;justify-content:space-between;align-items:center;">
          <div>
            <div style="font-weight:800;font-size:1.1rem;">${this.esc(w.name)}</div>
            <div style="font-size:0.8rem;color:var(--text-muted);margin-top:2px;">${mins}:${secs.toString().padStart(2,'0')} elapsed</div>
          </div>
          <button class="btn btn-sm btn-danger" onclick="App.cancelWorkout()">✕</button>
        </div>
        <div style="display:flex;gap:12px;margin-top:10px;font-size:0.75rem;">
          <span>Sets: <strong>${completedSets}/${totalSets}</strong></span>
          <span>Volume: <strong>${totalVolume} kg</strong></span>
          <span>Progress: <strong>${pct}%</strong></span>
        </div>
        <div class="progress-bar" style="margin-top:8px;"><div class="progress-fill" style="width:${pct}%"></div></div>
      </div>

      ${exercisesHtml}

      <div style="display:flex;gap:8px;margin:12px 0;">
        <button class="btn btn-secondary" style="flex:1;" onclick="App.addExerciseToActive()">+ Add Exercise</button>
        <button class="btn btn-secondary" style="flex:1;" onclick="App.addExerciseToActiveFromLib()">From Library</button>
      </div>

      <div class="form-group">
        <label class="form-label">Notes</label>
        <textarea id="workout-notes" onchange="App._activeWorkout.notes=this.value">${this.esc(w.notes || '')}</textarea>
      </div>

      <button class="btn btn-gold btn-full btn-lg" onclick="App.finishWorkout()">FINISH WORKOUT</button>
    `;

    // Timer update
    if (this._workoutTimer) clearInterval(this._workoutTimer);
    this._workoutTimer = setInterval(() => {
      if (this.currentView === 'workout-active') this.renderActiveWorkout();
    }, 10000);
  },

  updateActiveSet(ei, si, field, val) {
    if (!this._activeWorkout) return;
    const ex = this._activeWorkout.exercises[ei];
    if (!ex) return;
    const s = ex.sets[si];
    if (!s) return;
    s[field] = field === 'weight' ? (parseFloat(val) || 0) : (parseInt(val) || 0);
  },

  toggleSetComplete(ei, si) {
    if (!this._activeWorkout) return;
    const ex = this._activeWorkout.exercises[ei];
    if (!ex) return;
    const s = ex.sets[si];
    if (!s) return;
    s.completed = !s.completed;
    this.renderActiveWorkout();
  },

  addSetToActive(ei) {
    if (!this._activeWorkout) return;
    const ex = this._activeWorkout.exercises[ei];
    if (!ex) return;
    if (!ex.sets) ex.sets = [];
    const last = ex.sets[ex.sets.length - 1] || { reps: 10, weight: 0 };
    ex.sets.push({ id: uid(), reps: last.reps, weight: last.weight, completed: false });
    this.renderActiveWorkout();
  },

  removeExerciseFromActive(ei) {
    if (!this._activeWorkout) return;
    this._activeWorkout.exercises.splice(ei, 1);
    this.renderActiveWorkout();
  },

  addExerciseToActive() {
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Add Exercise</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div class="form-group">
        <label class="form-label">Exercise Name</label>
        <input type="text" id="quick-ex-name" placeholder="e.g. Push-ups">
      </div>
      <div class="form-group">
        <label class="form-label">Sets</label>
        <input type="number" id="quick-ex-sets" value="3" min="1" max="20">
      </div>
      <div class="form-group">
        <label class="form-label">Reps</label>
        <input type="number" id="quick-ex-reps" value="10" min="0">
      </div>
      <div class="form-group">
        <label class="form-label">Weight (kg)</label>
        <input type="number" id="quick-ex-weight" value="0" min="0" step="0.5">
      </div>
      <button class="btn btn-primary btn-full" onclick="App.saveQuickExercise()">ADD</button>
    `);
  },

  saveQuickExercise() {
    const name = document.getElementById('quick-ex-name').value.trim();
    if (!name) { this.toast('Enter name', 'error'); return; }
    const sets = parseInt(document.getElementById('quick-ex-sets').value) || 3;
    const reps = parseInt(document.getElementById('quick-ex-reps').value) || 10;
    const weight = parseFloat(document.getElementById('quick-ex-weight').value) || 0;
    if (!this._activeWorkout) return;
    this._activeWorkout.exercises.push({
      id: uid(), name, category: 'Other',
      sets: Array.from({length: sets}, () => ({ id: uid(), reps, weight, completed: false })),
      restTime: 90, notes: ''
    });
    // Add to library
    if (!Store.data.exercises.find(e => e.name.toLowerCase() === name.toLowerCase())) {
      Store.data.exercises.push({ id: uid(), name, category: 'Other', notes: '' });
      Store.save();
    }
    this.closeModal();
    this.renderActiveWorkout();
  },

  addExerciseToActiveFromLib() {
    const exercises = Store.data.exercises;
    if (!exercises.length) { this.addExerciseToActive(); return; }
    let listHtml = exercises.map(e => `
      <div class="exercise-item" onclick="App.addFromLibToActive('${e.id}')">
        <div>
          <div class="exercise-name">${this.esc(e.name)}</div>
          <div class="exercise-cat">${e.category || 'Other'}</div>
        </div>
        <span style="color:var(--accent);">+</span>
      </div>
    `).join('');
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Select Exercise</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <input type="text" placeholder="Search..." oninput="App.filterActiveLib(this.value)" style="margin-bottom:12px;">
      <div id="active-lib-list">${listHtml}</div>
    `);
  },

  filterActiveLib(q) {
    const filtered = Store.data.exercises.filter(e => e.name.toLowerCase().includes(q.toLowerCase()));
    document.getElementById('active-lib-list').innerHTML = filtered.map(e => `
      <div class="exercise-item" onclick="App.addFromLibToActive('${e.id}')">
        <div>
          <div class="exercise-name">${this.esc(e.name)}</div>
          <div class="exercise-cat">${e.category || 'Other'}</div>
        </div>
        <span style="color:var(--accent);">+</span>
      </div>
    `).join('');
  },

  addFromLibToActive(exId) {
    const libEx = Store.data.exercises.find(e => e.id === exId);
    if (!libEx || !this._activeWorkout) return;
    this.closeModal();
    this._activeWorkout.exercises.push({
      id: uid(), name: libEx.name, category: libEx.category,
      sets: [{ id: uid(), reps: 10, weight: 0, completed: false }],
      restTime: 90, notes: ''
    });
    this.renderActiveWorkout();
  },

  cancelWorkout() {
    this.confirm('Cancel Workout', 'Discard this workout without saving?', () => {
      this._activeWorkout = null;
      if (this._workoutTimer) clearInterval(this._workoutTimer);
      this.navigate('workout');
    });
  },

  finishWorkout() {
    if (!this._activeWorkout) return;
    const w = this._activeWorkout;
    w.endTime = now();
    w.duration = Math.floor((w.endTime - w.startTime) / 1000);
    w.notes = document.getElementById('workout-notes')?.value || '';

    // Calculate volume
    w.totalVolume = w.exercises.reduce((s, e) => {
      return s + (e.sets || []).filter(st => st.completed).reduce((vs, st) => vs + ((st.weight || 0) * (st.reps || 0)), 0);
    }, 0);
    w.totalSets = w.exercises.reduce((s, e) => s + (e.sets?.length || 0), 0);
    w.completedSets = w.exercises.reduce((s, e) => s + (e.sets?.filter(st => st.completed).length || 0), 0);

    // Check for PRs
    const prs = [];
    for (const ex of w.exercises) {
      for (const s of (ex.sets || [])) {
        if (!s.completed) continue;
        const prev = this.getExercisePR(ex.name);
        if (s.weight > (prev.maxWeight || 0)) prs.push(`${ex.name}: New max weight ${s.weight}kg`);
        const vol = (s.weight || 0) * (s.reps || 0);
        if (vol > (prev.maxVolume || 0)) prs.push(`${ex.name}: New max set volume ${vol}kg`);
      }
    }

    // Save
    Store.data.completedWorkouts.push(deepClone(w));
    
    // Update PRs
    for (const ex of w.exercises) {
      for (const s of (ex.sets || [])) {
        if (!s.completed) continue;
        this.updateExercisePR(ex.name, s.weight, s.reps);
      }
    }

    // XP
    const completedSetCount = w.completedSets || 0;
    const xpAmount = Math.max(10, completedSetCount * 5);
    XP.addEvent(xpAmount, 'workout_completed', w.id);

    this._activeWorkout = null;
    if (this._workoutTimer) clearInterval(this._workoutTimer);

    this.closeModal();
    
    let msg = `Workout saved! +${xpAmount} XP`;
    if (prs.length) msg += ` | ${prs.length} NEW PR${prs.length>1?'S':''}!`;
    this.toast(msg, 'success');

    this.navigate('home');
  },

  getExercisePR(exerciseName) {
    const d = Store.data;
    if (!d._exercisePRs) d._exercisePRs = {};
    return d._exercisePRs[exerciseName] || { maxWeight: 0, maxReps: 0, maxVolume: 0, est1RM: 0 };
  },

  updateExercisePR(exerciseName, weight, reps) {
    const d = Store.data;
    if (!d._exercisePRs) d._exercisePRs = {};
    const pr = d._exercisePRs[exerciseName] || { maxWeight: 0, maxReps: 0, maxVolume: 0, est1RM: 0 };
    if (weight > pr.maxWeight) pr.maxWeight = weight;
    if (reps > pr.maxReps) pr.maxReps = reps;
    const vol = (weight || 0) * (reps || 0);
    if (vol > pr.maxVolume) pr.maxVolume = vol;
    // Epley 1RM estimate
    const est1RM = weight > 0 ? Math.round(weight * (1 + reps / 30)) : 0;
    if (est1RM > pr.est1RM) pr.est1RM = est1RM;
    pr.lastWeight = weight;
    pr.lastReps = reps;
    pr.lastDate = today();
    d._exercisePRs[exerciseName] = pr;
    Store.save();
  },

  viewCompletedWorkout(wId) {
    const w = Store.data.completedWorkouts.find(x => x.id === wId);
    if (!w) return;
    let exHtml = (w.exercises || []).map(ex => {
      const setsHtml = (ex.sets || []).map((s, i) => 
        `<div style="font-size:0.8rem;color:var(--text-secondary);">Set ${i+1}: ${s.weight || 0}kg × ${s.reps || 0} ${s.completed ? '✓' : ''}</div>`
      ).join('');
      return `<div style="margin-bottom:10px;"><div style="font-weight:600;">${this.esc(ex.name)}</div>${setsHtml}</div>`;
    }).join('');

    const dur = w.duration ? `${Math.floor(w.duration/60)}m ${w.duration%60}s` : '—';
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">${this.esc(w.name)}</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div style="font-size:0.8rem;color:var(--text-muted);margin-bottom:12px;">${w.date} • ${dur} • ${w.totalVolume || 0}kg volume</div>
      ${exHtml || '<div style="color:var(--text-muted);">No exercises recorded</div>'}
      ${w.notes ? `<div style="margin-top:12px;font-size:0.8rem;color:var(--text-secondary);"><strong>Notes:</strong> ${this.esc(w.notes)}</div>` : ''}
    `);
  },

  showImportWorkout() {
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Import Workout</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div class="form-group">
        <label class="form-label">Paste JSON, CSV, or text workout plan</label>
        <textarea id="import-workout-text" rows="8" placeholder='JSON: {"name":"PPL","days":[...]}
CSV: Exercise,Sets,Reps,Weight
Text: Bench Press 3x10x60kg'></textarea>
      </div>
      <div class="form-group">
        <label class="form-label">Program Name</label>
        <input type="text" id="import-prog-name" placeholder="Imported Workout">
      </div>
      <button class="btn btn-primary btn-full" onclick="App.doImportWorkout()">IMPORT</button>
    `);
  },

  doImportWorkout() {
    const text = document.getElementById('import-workout-text').value.trim();
    const progName = document.getElementById('import-prog-name').value.trim() || 'Imported Workout';
    if (!text) { this.toast('Paste workout data', 'error'); return; }

    try {
      let parsed = null;
      // Try JSON first
      try {
        parsed = JSON.parse(text);
      } catch(e) {}

      const dayNames = ['Monday','Tuesday','Wednesday','Thursday','Friday','Saturday','Sunday'];
      const prog = { id: uid(), name: progName, days: [] };

      if (parsed && parsed.days) {
        // Structured JSON import
        for (let i = 0; i < parsed.days.length && i < 7; i++) {
          const d = parsed.days[i];
          const dayName = d.day || dayNames[i] || dayNames[0];
          const exercises = (d.exercises || []).map(ex => ({
            id: uid(),
            name: ex.name || 'Exercise',
            category: ex.category || 'Other',
            sets: (ex.sets || Array.from({length: ex.setsCount || 3}, () => ({ reps: ex.reps || 10, weight: ex.weight || 0 }))).map(s => ({
              id: uid(), reps: s.reps || 10, weight: s.weight || 0, completed: false
            })),
            restTime: 90, notes: ''
          }));
          prog.days.push({ id: uid(), day: dayName, name: d.name || dayName, exercises });
        }
      } else {
        // Try CSV/text parsing
        const lines = text.split('\n').filter(l => l.trim());
        const exercises = [];
        for (const line of lines) {
          const parts = line.split(/[,\t]+/).map(s => s.trim());
          if (parts.length >= 1) {
            const name = parts[0];
            const setsMatch = line.match(/(\d+)\s*[xX×]\s*(\d+)\s*(?:[xX×]\s*(\d+(?:\.\d+)?))?/);
            let sets = 3, reps = 10, weight = 0;
            if (setsMatch) {
              sets = parseInt(setsMatch[1]) || 3;
              reps = parseInt(setsMatch[2]) || 10;
              weight = parseFloat(setsMatch[3]) || 0;
            } else if (parts.length >= 4) {
              sets = parseInt(parts[1]) || 3;
              reps = parseInt(parts[2]) || 10;
              weight = parseFloat(parts[3]) || 0;
            }
            exercises.push({
              id: uid(), name, category: 'Other',
              sets: Array.from({length: sets}, () => ({ id: uid(), reps, weight, completed: false })),
              restTime: 90, notes: ''
            });
          }
        }
        if (exercises.length) {
          prog.days.push({ id: uid(), day: 'Monday', name: 'Workout', exercises });
        }
      }

      if (prog.days.length === 0 || prog.days.every(d => !d.exercises?.length)) {
        this.toast('Could not parse workout data', 'error');
        return;
      }

      // Add exercises to library
      for (const day of prog.days) {
        for (const ex of day.exercises || []) {
          if (!Store.data.exercises.find(e => e.name.toLowerCase() === ex.name.toLowerCase())) {
            Store.data.exercises.push({ id: uid(), name: ex.name, category: ex.category || 'Other', notes: '' });
          }
        }
      }

      Store.data.workoutPrograms.push(prog);
      Store.save();
      this.closeModal();
      this.renderWorkout();
      this.toast('Workout imported successfully!', 'success');
    } catch(e) {
      console.error('Import error:', e);
      this.toast('Import failed: ' + e.message, 'error');
    }
  },

  showImportToProgram(progId) {
    this._editContext = { progId, dayName: '' };
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Import to Program</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div class="form-group">
        <label class="form-label">Select Day</label>
        <select id="import-day-select">
          ${['Monday','Tuesday','Wednesday','Thursday','Friday','Saturday','Sunday'].map(d => `<option value="${d}">${d}</option>`).join('')}
        </select>
      </div>
      <div class="form-group">
        <label class="form-label">Paste exercises (one per line: Name Sets×Reps×Weight)</label>
        <textarea id="import-ex-text" rows="6" placeholder="Bench Press 3×10×60&#10;Squat 4×8×80&#10;Deadlift 3×5×100"></textarea>
      </div>
      <button class="btn btn-primary btn-full" onclick="App.doImportToProgram('${progId}')">IMPORT</button>
    `);
  },

  doImportToProgram(progId) {
    const dayName = document.getElementById('import-day-select').value;
    const text = document.getElementById('import-ex-text').value.trim();
    if (!text) { this.toast('Paste exercise data', 'error'); return; }

    const prog = Store.data.workoutPrograms.find(p => p.id === progId);
    if (!prog) return;
    if (!prog.days) prog.days = [];
    let day = prog.days.find(d => d.day === dayName);
    if (!day) {
      day = { id: uid(), day: dayName, name: dayName + ' Workout', exercises: [] };
      prog.days.push(day);
    }
    if (!day.exercises) day.exercises = [];

    const lines = text.split('\n').filter(l => l.trim());
    for (const line of lines) {
      const setsMatch = line.match(/^(.+?)\s+(\d+)\s*[xX×]\s*(\d+)\s*(?:[xX×]\s*(\d+(?:\.\d+)?))?/);
      if (setsMatch) {
        const name = setsMatch[1].trim();
        const sets = parseInt(setsMatch[2]) || 3;
        const reps = parseInt(setsMatch[3]) || 10;
        const weight = parseFloat(setsMatch[4]) || 0;
        day.exercises.push({
          id: uid(), name, category: 'Other',
          sets: Array.from({length: sets}, () => ({ id: uid(), reps, weight, completed: false })),
          restTime: 90, notes: ''
        });
        if (!Store.data.exercises.find(e => e.name.toLowerCase() === name.toLowerCase())) {
          Store.data.exercises.push({ id: uid(), name, category: 'Other', notes: '' });
        }
      }
    }

    Store.save();
    this.closeModal();
    this.editProgramDay(progId, dayName);
    this.toast('Exercises imported');
  },

  // ===== EXERCISE LIBRARY =====
  renderExerciseLibrary() {
    const exercises = Store.data.exercises;
    const categories = Store.data.exerciseCategories;

    let exList = exercises.map(e => `
      <div class="exercise-item">
        <div>
          <div class="exercise-name">${this.esc(e.name)}</div>
          <div class="exercise-cat">${e.category || 'Other'}</div>
        </div>
        <div style="display:flex;gap:4px;">
          <button class="btn btn-sm btn-secondary" onclick="App.editLibraryExercise('${e.id}')">✎</button>
          <button class="btn btn-sm btn-secondary" onclick="App.deleteLibraryExercise('${e.id}')">✕</button>
        </div>
      </div>
    `).join('');

    document.getElementById('view-exercise-library').innerHTML = `
      <div class="section-header">
        <button class="btn btn-sm btn-secondary" onclick="App.navigate('workout')">← Back</button>
        <div class="section-title">Exercise Library</div>
        <button class="btn btn-sm btn-primary" onclick="App.addLibraryExercise()">+</button>
      </div>
      <input type="text" placeholder="Search exercises..." oninput="App.filterLibExercises(this.value)" style="margin-bottom:12px;" id="lib-ex-search">
      <div class="chip-row" style="margin-bottom:12px;">
        <button class="chip active" onclick="App.filterLibCat(this,'')">All</button>
        ${categories.map(c => `<button class="chip" onclick="App.filterLibCat(this,'${c}')">${c}</button>`).join('')}
      </div>
      <div id="lib-exercises-list">${exList || '<div class="empty-state"><div class="es-text">No exercises in library yet</div></div>'}</div>
    `;
  },

  _libFilterCat: '',
  _libFilterSearch: '',

  filterLibExercises(q) {
    this._libFilterSearch = q.toLowerCase();
    this._refreshLibList();
  },
  filterLibCat(el, cat) {
    document.querySelectorAll('#view-exercise-library .chip').forEach(c => c.classList.remove('active'));
    el.classList.add('active');
    this._libFilterCat = cat;
    this._refreshLibList();
  },
  _refreshLibList() {
    let list = Store.data.exercises;
    if (this._libFilterCat) list = list.filter(e => e.category === this._libFilterCat);
    if (this._libFilterSearch) list = list.filter(e => e.name.toLowerCase().includes(this._libFilterSearch));
    document.getElementById('lib-exercises-list').innerHTML = list.length ? list.map(e => `
      <div class="exercise-item">
        <div>
          <div class="exercise-name">${this.esc(e.name)}</div>
          <div class="exercise-cat">${e.category || 'Other'}</div>
        </div>
        <div style="display:flex;gap:4px;">
          <button class="btn btn-sm btn-secondary" onclick="App.editLibraryExercise('${e.id}')">✎</button>
          <button class="btn btn-sm btn-secondary" onclick="App.deleteLibraryExercise('${e.id}')">✕</button>
        </div>
      </div>
    `).join('') : '<div class="empty-state"><div class="es-text">No exercises found</div></div>';
  },

  addLibraryExercise() {
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Add Exercise</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div class="form-group">
        <label class="form-label">Name</label>
        <input type="text" id="lib-add-name" placeholder="Exercise name">
      </div>
      <div class="form-group">
        <label class="form-label">Category</label>
        <select id="lib-add-cat">
          ${Store.data.exerciseCategories.map(c => `<option value="${c}">${c}</option>`).join('')}
        </select>
      </div>
      <div class="form-group">
        <label class="form-label">Notes</label>
        <textarea id="lib-add-notes" placeholder="Optional notes"></textarea>
      </div>
      <button class="btn btn-primary btn-full" onclick="App.saveLibraryExercise()">ADD</button>
    `);
  },

  saveLibraryExercise() {
    const name = document.getElementById('lib-add-name').value.trim();
    if (!name) { this.toast('Enter name', 'error'); return; }
    const cat = document.getElementById('lib-add-cat').value;
    const notes = document.getElementById('lib-add-notes').value;
    Store.data.exercises.push({ id: uid(), name, category: cat, notes });
    Store.save();
    this.closeModal();
    this.renderExerciseLibrary();
    this.toast('Exercise added');
  },

  editLibraryExercise(exId) {
    const ex = Store.data.exercises.find(e => e.id === exId);
    if (!ex) return;
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Edit Exercise</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div class="form-group">
        <label class="form-label">Name</label>
        <input type="text" id="lib-edit-name" value="${this.esc(ex.name)}">
      </div>
      <div class="form-group">
        <label class="form-label">Category</label>
        <select id="lib-edit-cat">
          ${Store.data.exerciseCategories.map(c => `<option value="${c}" ${c===ex.category?'selected':''}>${c}</option>`).join('')}
        </select>
      </div>
      <div class="form-group">
        <label class="form-label">Notes</label>
        <textarea id="lib-edit-notes">${this.esc(ex.notes || '')}</textarea>
      </div>
      <button class="btn btn-primary btn-full" onclick="App.saveLibraryEdit('${exId}')">SAVE</button>
    `);
  },

  saveLibraryEdit(exId) {
    const ex = Store.data.exercises.find(e => e.id === exId);
    if (!ex) return;
    ex.name = document.getElementById('lib-edit-name').value.trim() || ex.name;
    ex.category = document.getElementById('lib-edit-cat').value;
    ex.notes = document.getElementById('lib-edit-notes').value;
    Store.save();
    this.closeModal();
    this.renderExerciseLibrary();
  },

  deleteLibraryExercise(exId) {
    this.confirm('Delete Exercise', 'Remove this exercise from the library?', () => {
      Store.data.exercises = Store.data.exercises.filter(e => e.id !== exId);
      Store.save();
      this.renderExerciseLibrary();
      this.toast('Exercise deleted');
    });
  },

  // ===== HABITS =====
  renderHabits() {
    const d = Store.data;
    const todayStr = today();
    const habits = d.habits;

    let habitsHtml = '';
    for (const h of habits) {
      const done = d.habitCompletions.some(c => c.habitId === h.id && c.date === todayStr);
      const streak = Streaks.habit(h.id);
      habitsHtml += `
        <div class="list-item">
          <div class="list-item-icon">${h.icon || '✓'}</div>
          <div class="list-item-content">
            <div class="list-item-title">${this.esc(h.name)}</div>
            <div class="list-item-sub">Streak: ${streak.current} 🔥 | Best: ${streak.best}</div>
          </div>
          <div style="display:flex;gap:6px;align-items:center;">
            <button class="habit-check-btn ${done ? 'done' : ''}" onclick="App.toggleHabit('${h.id}')">
              ${done ? '✓' : ''}
            </button>
            <button class="btn btn-sm btn-secondary" onclick="App.editHabit('${h.id}')">✎</button>
          </div>
        </div>`;
    }

    document.getElementById('view-habits').innerHTML = `
      <div class="section-header">
        <div class="section-title">Daily Habits</div>
        <button class="btn btn-sm btn-primary" onclick="App.createHabit()">+ New</button>
      </div>
      ${habitsHtml || '<div class="empty-state"><div class="es-icon">✓</div><div class="es-text">No habits yet. Create your first habit to start tracking.</div></div>'}
      
      <!-- Habit Stats -->
      ${habits.length > 0 ? `
      <div class="section-header"><div class="section-title">Today's Progress</div></div>
      <div class="card">
        <div class="stats-grid">
          <div class="stat-box">
            <div class="stat-value green">${habits.filter(h => d.habitCompletions.some(c => c.habitId === h.id && c.date === todayStr)).length}/${habits.length}</div>
            <div class="stat-label">Completed</div>
          </div>
          <div class="stat-box">
            <div class="stat-value">${habits.length > 0 ? Math.round((habits.filter(h => d.habitCompletions.some(c => c.habitId === h.id && c.date === todayStr)).length / habits.length) * 100) : 0}%</div>
            <div class="stat-label">Today</div>
          </div>
        </div>
      </div>` : ''}
    `;
  },

  toggleHabit(habitId) {
    const d = Store.data;
    const todayStr = today();
    const existing = d.habitCompletions.findIndex(c => c.habitId === habitId && c.date === todayStr);
    if (existing >= 0) {
      d.habitCompletions.splice(existing, 1);
    } else {
      d.habitCompletions.push({ id: uid(), habitId, date: todayStr, timestamp: now() });
      XP.addEvent(5, 'habit_completed', `${habitId}_${todayStr}`);
    }
    Store.save();
    this.renderHabits();
  },

  createHabit() {
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">New Habit</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div class="form-group">
        <label class="form-label">Habit Name</label>
        <input type="text" id="habit-name" placeholder="e.g. Read 20 minutes">
      </div>
      <div class="form-group">
        <label class="form-label">Icon (emoji)</label>
        <input type="text" id="habit-icon" value="✓" maxlength="4">
      </div>
      <div class="form-group">
        <label class="form-label">Frequency</label>
        <select id="habit-freq">
          <option value="daily">Daily</option>
          <option value="weekdays">Weekdays</option>
          <option value="weekends">Weekends</option>
        </select>
      </div>
      <button class="btn btn-primary btn-full" onclick="App.saveHabit()">CREATE HABIT</button>
    `);
  },

  saveHabit() {
    const name = document.getElementById('habit-name').value.trim();
    if (!name) { this.toast('Enter habit name', 'error'); return; }
    const icon = document.getElementById('habit-icon').value || '✓';
    const freq = document.getElementById('habit-freq').value;
    Store.data.habits.push({ id: uid(), name, icon, frequency: freq, created: today() });
    Store.save();
    this.closeModal();
    this.renderHabits();
    this.toast('Habit created');
  },

  editHabit(habitId) {
    const h = Store.data.habits.find(x => x.id === habitId);
    if (!h) return;
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Edit Habit</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div class="form-group">
        <label class="form-label">Name</label>
        <input type="text" id="edit-habit-name" value="${this.esc(h.name)}">
      </div>
      <div class="form-group">
        <label class="form-label">Icon</label>
        <input type="text" id="edit-habit-icon" value="${h.icon || '✓'}" maxlength="4">
      </div>
      <div class="form-group">
        <label class="form-label">Frequency</label>
        <select id="edit-habit-freq">
          <option value="daily" ${h.frequency==='daily'?'selected':''}>Daily</option>
          <option value="weekdays" ${h.frequency==='weekdays'?'selected':''}>Weekdays</option>
          <option value="weekends" ${h.frequency==='weekends'?'selected':''}>Weekends</option>
        </select>
      </div>
      <div style="display:flex;gap:8px;">
        <button class="btn btn-primary" style="flex:1;" onclick="App.saveHabitEdit('${habitId}')">SAVE</button>
        <button class="btn btn-danger" style="flex:1;" onclick="App.deleteHabit('${habitId}')">DELETE</button>
      </div>
    `);
  },

  saveHabitEdit(habitId) {
    const h = Store.data.habits.find(x => x.id === habitId);
    if (!h) return;
    h.name = document.getElementById('edit-habit-name').value.trim() || h.name;
    h.icon = document.getElementById('edit-habit-icon').value || '✓';
    h.frequency = document.getElementById('edit-habit-freq').value;
    Store.save();
    this.closeModal();
    this.renderHabits();
    this.toast('Habit saved');
  },

  deleteHabit(habitId) {
    this.confirm('Delete Habit', 'This habit and its history will be removed.', () => {
      Store.data.habits = Store.data.habits.filter(h => h.id !== habitId);
      Store.data.habitCompletions = Store.data.habitCompletions.filter(c => c.habitId !== habitId);
      Store.save();
      this.closeModal();
      this.renderHabits();
      this.toast('Habit deleted');
    });
  },

  quickCompleteHabits() {
    const d = Store.data;
    const todayStr = today();
    const undone = d.habits.filter(h => !d.habitCompletions.some(c => c.habitId === h.id && c.date === todayStr));
    if (!undone.length) { this.toast('All habits completed!'); return; }
    if (undone.length === 1) {
      this.toggleHabit(undone[0].id);
      return;
    }
    // Show all undone habits for quick completion
    let html = undone.map(h => `
      <div class="list-item">
        <div class="list-item-icon">${h.icon || '✓'}</div>
        <div class="list-item-content"><div class="list-item-title">${this.esc(h.name)}</div></div>
        <button class="btn btn-sm btn-success" onclick="App.toggleHabit('${h.id}');App.closeModal();setTimeout(()=>App.quickCompleteHabits(),100);">✓</button>
      </div>
    `).join('');
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Complete Habits</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      ${html}
      <button class="btn btn-primary btn-full" style="margin-top:12px;" onclick="App.completeAllHabits()">COMPLETE ALL</button>
    `);
  },

  completeAllHabits() {
    const d = Store.data;
    const todayStr = today();
    for (const h of d.habits) {
      if (!d.habitCompletions.some(c => c.habitId === h.id && c.date === todayStr)) {
        d.habitCompletions.push({ id: uid(), habitId: h.id, date: todayStr, timestamp: now() });
        XP.addEvent(5, 'habit_completed', `${h.id}_${todayStr}`);
      }
    }
    Store.save();
    this.closeModal();
    this.renderHabits();
    this.toast('All habits completed!');
  },

  // ===== DISCIPLINE =====
  renderDiscipline() {
    const d = Store.data;
    const label = d.profile.disciplineLabel || 'Discipline';
    const stats = DisciplineStats.get();
    const todayStr = today();
    const todayCheckin = d.disciplineCheckins.find(c => c.date === todayStr);

    // Recent urges
    const recentUrges = d.urges.slice(-5).reverse();
    let urgesHtml = recentUrges.map(u => `
      <div class="list-item">
        <div class="list-item-icon">${u.resisted ? '🛡' : '⚡'}</div>
        <div class="list-item-content">
          <div class="list-item-title">Intensity: ${u.intensity}/10 ${u.resisted ? '— RESISTED ✓' : ''}</div>
          <div class="list-item-sub">${u.date} ${u.time || ''} • ${u.trigger || 'No trigger'} ${u.location ? '• ' + this.esc(u.location) : ''}</div>
        </div>
      </div>
    `).join('');

    // Recent interventions
    const recentInt = d.interventions.slice(-3).reverse();

    document.getElementById('view-discipline').innerHTML = `
      <div class="section-header"><div class="section-title">${this.esc(label)}</div></div>

      <!-- Status Card -->
      <div class="card" style="border-color:${todayCheckin?.status === 'clean' || todayCheckin?.status === 'urge_resisted' ? 'var(--green)' : todayCheckin?.status === 'relapse' ? 'var(--red)' : 'var(--border)'};">
        <div style="text-align:center;margin-bottom:12px;">
          <div style="font-size:3rem;font-weight:900;color:var(--gold);line-height:1;">${stats.currentStreak}</div>
          <div style="font-size:0.7rem;letter-spacing:2px;text-transform:uppercase;color:var(--text-muted);">Day Streak 🔥</div>
          <div style="font-size:0.75rem;color:var(--text-secondary);margin-top:4px;">Best: ${stats.bestStreak} days</div>
        </div>
        
        ${todayCheckin ? `<div style="text-align:center;font-size:0.8rem;color:var(--text-secondary);">Today: <strong style="color:${todayCheckin.status === 'clean' ? 'var(--green)' : todayCheckin.status === 'relapse' ? 'var(--red)' : 'var(--gold)'};">${todayCheckin.status.replace('_',' ').toUpperCase()}</strong></div>` : ''}
      </div>

      <!-- Quick Actions -->
      <div class="quick-actions" style="margin-bottom:12px;">
        <button class="quick-action accent" onclick="App.startIntervention()">
          <div class="qa-icon">🛡</div>
          <div class="qa-label">Break The Urge</div>
          <div class="qa-sub">5-min reset</div>
        </button>
        <button class="quick-action" onclick="App.logUrge()">
          <div class="qa-icon">⚡</div>
          <div class="qa-label">Log Urge</div>
          <div class="qa-sub">Track & resist</div>
        </button>
        <button class="quick-action" onclick="App.disciplineCheckin('clean')">
          <div class="qa-icon">✓</div>
          <div class="qa-label">Clean Today</div>
          <div class="qa-sub">${todayCheckin?.status === 'clean' ? 'Done ✓' : 'Check in'}</div>
        </button>
        <button class="quick-action" onclick="App.disciplineCheckin('relapse')">
          <div class="qa-icon">↺</div>
          <div class="qa-label">Log Relapse</div>
          <div class="qa-sub">Reset & restart</div>
        </button>
      </div>

      <!-- Stats -->
      <div class="stats-grid">
        <div class="stat-box">
          <div class="stat-value">${stats.totalUrges}</div>
          <div class="stat-label">Total Urges</div>
        </div>
        <div class="stat-box">
          <div class="stat-value green">${stats.resistancePct}%</div>
          <div class="stat-label">Resisted</div>
        </div>
        <div class="stat-box">
          <div class="stat-value">${stats.cleanDays}</div>
          <div class="stat-label">Clean Days</div>
        </div>
        <div class="stat-box">
          <div class="stat-value accent">${stats.totalRelapses}</div>
          <div class="stat-label">Relapses</div>
        </div>
      </div>

      ${stats.daysSinceRelapse !== null ? `<div style="text-align:center;font-size:0.75rem;color:var(--text-secondary);margin:8px 0;">Days since last relapse: <strong>${stats.daysSinceRelapse}</strong></div>` : ''}

      ${stats.topTriggers.length ? `
      <div class="section-header"><div class="section-title">Common Triggers</div></div>
      <div class="card">
        ${stats.topTriggers.map(([t, c]) => `<div style="display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px solid var(--border);"><span style="font-size:0.8rem;">${this.esc(t)}</span><span style="font-size:0.75rem;color:var(--gold);">${c}×</span></div>`).join('')}
      </div>` : ''}

      <!-- Recent Urges -->
      ${recentUrges.length ? `
      <div class="section-header"><div class="section-title">Recent Urges</div></div>
      ${urgesHtml}` : ''}
    `;
  },

  disciplineCheckin(status) {
    const d = Store.data;
    const todayStr = today();
    const label = d.profile.disciplineLabel || 'Discipline';
    
    if (status === 'relapse') {
      this.confirm('Log Relapse', 'This will record a relapse and reset your current streak. Your history will be preserved.', () => {
        // Remove existing clean checkin for today
        d.disciplineCheckins = d.disciplineCheckins.filter(c => c.date !== todayStr);
        d.disciplineCheckins.push({ id: uid(), date: todayStr, status: 'relapse', timestamp: now() });
        d.relapses.push({ id: uid(), date: todayStr, timestamp: now() });
        // Small XP deduction but not devastating
        XP.addEvent(-5, 'relapse', `relapse_${todayStr}`);
        Store.save();
        this.renderDiscipline();
        this.toast('Recorded. Every setback is a setup for a comeback.', '');
      });
    } else {
      // Clean check-in
      d.disciplineCheckins = d.disciplineCheckins.filter(c => c.date !== todayStr);
      d.disciplineCheckins.push({ id: uid(), date: todayStr, status: 'clean', timestamp: now() });
      XP.addEvent(10, 'clean_day', `clean_${todayStr}`);
      Store.save();
      this.renderDiscipline();
      this.toast('Clean day logged! +10 XP', 'success');
    }
  },

  quickDisciplineCheckin() {
    const d = Store.data;
    const todayStr = today();
    const todayCheckin = d.disciplineCheckins.find(c => c.date === todayStr);
    if (todayCheckin) {
      this.toast(`Already logged: ${todayCheckin.status.replace('_',' ').toUpperCase()}`);
      this.navigate('discipline');
      return;
    }
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">${this.esc(d.profile.disciplineLabel || 'Discipline')} Check-in</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div style="text-align:center;margin-bottom:16px;">
        <div style="font-size:0.85rem;color:var(--text-secondary);">How is today going?</div>
      </div>
      <div style="display:flex;flex-direction:column;gap:10px;">
        <button class="btn btn-success btn-full" onclick="App.closeModal();App.disciplineCheckin('clean')">✓ CLEAN TODAY</button>
        <button class="btn btn-secondary btn-full" onclick="App.closeModal();App.logUrge()">⚡ HAD AN URGE (LOG IT)</button>
        <button class="btn btn-danger btn-full" onclick="App.closeModal();App.disciplineCheckin('relapse')">↺ RELAPSED</button>
      </div>
    `);
  },

  logUrge() {
    const triggers = ['Boredom','Stress','Loneliness','Social media','Being alone','Late night','Procrastination','Anxiety','Habit/routine','Sexual content online','Other'];
    
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Log Urge</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div class="form-group">
        <label class="form-label">Intensity (1-10)</label>
        <input type="range" id="urge-intensity" min="1" max="10" value="5" style="width:100%;" oninput="document.getElementById('urge-int-val').textContent=this.value">
        <div style="text-align:center;font-size:1.5rem;font-weight:800;color:var(--gold);" id="urge-int-val">5</div>
      </div>
      <div class="form-group">
        <label class="form-label">Trigger</label>
        <div class="chip-row" id="urge-triggers">
          ${triggers.map(t => `<button class="chip" onclick="App.selectTrigger(this,'${t}')">${t}</button>`).join('')}
        </div>
      </div>
      <div class="form-group">
        <label class="form-label">Location (optional)</label>
        <input type="text" id="urge-location" placeholder="e.g. Bedroom, bathroom">
      </div>
      <div class="form-group">
        <label class="form-label">Mood (optional)</label>
        <input type="text" id="urge-mood" placeholder="e.g. Anxious, bored">
      </div>
      <div class="form-group">
        <label class="form-label">Did you resist?</label>
        <div style="display:flex;gap:8px;">
          <button class="btn btn-success" style="flex:1;" onclick="App.saveUrge(true)">✓ YES, RESISTED</button>
          <button class="btn btn-secondary" style="flex:1;" onclick="App.saveUrge(false)">Not yet</button>
        </div>
      </div>
      <div class="form-group">
        <label class="form-label">What did you do instead? (optional)</label>
        <textarea id="urge-action" placeholder="e.g. Did push-ups, went for a walk"></textarea>
      </div>
    `);
    this._selectedTrigger = '';
  },

  selectTrigger(el, trigger) {
    document.querySelectorAll('#urge-triggers .chip').forEach(c => c.classList.remove('active'));
    el.classList.add('active');
    this._selectedTrigger = trigger;
  },

  saveUrge(resisted) {
    const d = Store.data;
    const intensity = parseInt(document.getElementById('urge-intensity').value) || 5;
    const urge = {
      id: uid(),
      date: today(),
      time: new Date().toTimeString().slice(0,5),
      timestamp: now(),
      intensity,
      trigger: this._selectedTrigger || '',
      location: document.getElementById('urge-location').value.trim(),
      mood: document.getElementById('urge-mood').value.trim(),
      action: document.getElementById('urge-action').value.trim(),
      resisted
    };
    d.urges.push(urge);
    
    if (resisted) {
      XP.addEvent(15, 'urge_resisted', urge.id);
      // Log clean checkin
      d.disciplineCheckins = d.disciplineCheckins.filter(c => c.date !== today());
      d.disciplineCheckins.push({ id: uid(), date: today(), status: 'urge_resisted', timestamp: now() });
    }

    Store.save();
    this.closeModal();

    // High intensity shortcut
    if (intensity >= 8 && !resisted) {
      this.confirm('High Urge Detected', 'Start a 5-minute intervention?', () => {
        this.startIntervention();
      });
    } else {
      this.renderDiscipline();
      this.toast(resisted ? 'Urge resisted! +15 XP' : 'Urge logged', resisted ? 'success' : '');
    }
  },

  // ===== INTERVENTION =====
  startIntervention() {
    const d = Store.data;
    const duration = (d.profile.interventionDuration || 5) * 60; // seconds
    const intervention = {
      id: uid(),
      startTime: now(),
      duration,
      status: 'active',
      completedAt: null,
      outcome: null
    };
    d.interventions.push(intervention);
    Store.save();
    this._activeIntervention = intervention;
    this.navigate('intervention');
    this.renderIntervention();
  },

  restoreIntervention() {
    const d = Store.data;
    const active = d.interventions.find(i => i.status === 'active');
    if (active) {
      const elapsed = Math.floor((now() - active.startTime) / 1000);
      if (elapsed < active.duration) {
        this._activeIntervention = active;
      } else {
        // Timer expired while away
        active.status = 'expired';
        Store.save();
      }
    }
  },

  renderIntervention() {
    const intv = this._activeIntervention;
    if (!intv) { this.navigate('home'); return; }

    const elapsed = Math.floor((now() - intv.startTime) / 1000);
    const remaining = Math.max(0, intv.duration - elapsed);
    const mins = Math.floor(remaining / 60);
    const secs = remaining % 60;

    // Determine current stage
    const totalMins = intv.duration / 60;
    const currentMin = Math.floor(elapsed / 60);
    let stage = '', stageMsg = '', stageInstruction = '';
    const pct = elapsed / (totalMins * 1);

    if (currentMin < 1) {
      stage = 'STOP';
      stageMsg = "You don't have to act on this urge. Just get through the next few minutes.";
      stageInstruction = '• Put your phone down\n• Stand up\n• Take 10 slow breaths';
    } else if (currentMin < 2) {
      stage = 'CHANGE ENVIRONMENT';
      stageMsg = 'Move to a different room. Put distance between yourself and the device.';
      stageInstruction = '• Leave the room\n• Go somewhere open or public\n• Be around people if possible';
    } else if (currentMin < 3) {
      stage = 'MOVE';
      stageMsg = 'Physical activity changes your brain chemistry. Move your body now.';
      stageInstruction = '• 20 push-ups\n• 20 squats\n• Walk around\n• Stretch';
    } else if (currentMin < 4) {
      stage = 'RESET — BREATHING';
      stageMsg = 'Focus on your breath. Inhale 4 seconds. Hold 2. Exhale 6.';
      stageInstruction = '• Inhale: 4 seconds\n• Hold: 2 seconds\n• Exhale: 6 seconds\n• Repeat';
    } else {
      stage = 'CHOOSE';
      stageMsg = 'The urge is passing. Choose your next action wisely.';
      stageInstruction = '• Start a workout\n• Go for a walk\n• Open your journal\n• Call someone';
    }

    const done = remaining <= 0;

    if (done && intv.status === 'active') {
      intv.status = 'completed';
      Store.save();
    }

    document.getElementById('view-intervention').innerHTML = `
      <div style="text-align:center;padding-top:20px;">
        <div style="font-size:0.8rem;font-weight:700;letter-spacing:3px;text-transform:uppercase;color:var(--text-muted);">Break The Urge</div>
        
        ${done ? `
          <div style="margin:40px 0;">
            <div style="font-size:2.5rem;font-weight:900;color:var(--green);">URGE INTERRUPTED</div>
            <div style="font-size:0.9rem;color:var(--text-secondary);margin-top:12px;">You made it through. Now choose your outcome.</div>
          </div>
          <div style="display:flex;flex-direction:column;gap:10px;margin-top:20px;">
            <button class="btn btn-success btn-lg btn-full" onclick="App.interventionOutcome('resisted')">✓ YES — I RESISTED</button>
            <button class="btn btn-secondary btn-lg btn-full" onclick="App.interventionOutcome('still_there')">THE URGE IS STILL THERE</button>
            <button class="btn btn-danger btn-lg btn-full" onclick="App.interventionOutcome('relapsed')">I RELAPSED</button>
          </div>
        ` : `
          <div class="intervention-timer">${mins}:${secs.toString().padStart(2,'0')}</div>
          <div class="intervention-stage">${stage}</div>
          <div class="intervention-message">"${stageMsg}"</div>
          
          ${currentMin >= 3 && currentMin < 4 ? '<div class="breathing-circle">BREATHE</div>' : ''}
          
          <div class="card" style="text-align:left;white-space:pre-line;font-size:0.85rem;line-height:1.8;color:var(--text-secondary);">${stageInstruction}</div>

          <!-- Quick Actions -->
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:16px;">
            <button class="btn btn-secondary btn-sm" onclick="App.iaction('phone')">📱 Phone Down</button>
            <button class="btn btn-secondary btn-sm" onclick="App.iaction('room')">🚪 Leave Room</button>
            <button class="btn btn-secondary btn-sm" onclick="App.iaction('water')">💧 Drink Water</button>
            <button class="btn btn-secondary btn-sm" onclick="App.iaction('pushups')">💪 20 Push-ups</button>
            <button class="btn btn-secondary btn-sm" onclick="App.iaction('walk')">🚶 Go Walking</button>
            <button class="btn btn-secondary btn-sm" onclick="App.iaction('breath')">🫁 Deep Breathing</button>
            <button class="btn btn-secondary btn-sm" onclick="App.iaction('workout')">🏋️ Start Workout</button>
            <button class="btn btn-secondary btn-sm" onclick="App.iaction('journal')">📝 Open Journal</button>
          </div>
          
          <button class="btn btn-sm btn-secondary btn-full" style="margin-top:16px;opacity:0.7;" onclick="App.skipIntervention()">End Early</button>
        `}
      </div>
    `;

    if (!done) {
      if (this._interventionTimer) clearInterval(this._interventionTimer);
      this._interventionTimer = setInterval(() => {
        if (this.currentView === 'intervention') this.renderIntervention();
        else clearInterval(this._interventionTimer);
      }, 1000);
    }
  },

  iaction(action) {
    switch(action) {
      case 'workout':
        this._activeIntervention = null; // Pause intervention context
        this.startTodaysWorkout();
        break;
      case 'journal':
        this.navigate('journal');
        break;
      default:
        this.toast(action === 'phone' ? 'Put your phone down now.' :
                   action === 'room' ? 'Get up and leave the room.' :
                   action === 'water' ? 'Go drink a glass of water.' :
                   action === 'pushups' ? 'Drop and give me 20!' :
                   action === 'walk' ? 'Get up and start walking.' :
                   action === 'breath' ? 'Focus on slow, deep breaths.' : 'Good choice.', 'success');
    }
  },

  skipIntervention() {
    if (this._activeIntervention) {
      this._activeIntervention.status = 'skipped';
      Store.save();
    }
    if (this._interventionTimer) clearInterval(this._interventionTimer);
    this._activeIntervention = null;
    this.navigate('discipline');
  },

  interventionOutcome(outcome) {
    const d = Store.data;
    const intv = this._activeIntervention;
    if (!intv) { this.navigate('home'); return; }
    
    if (this._interventionTimer) clearInterval(this._interventionTimer);

    if (outcome === 'resisted') {
      intv.outcome = 'resisted';
      XP.addEvent(20, 'intervention_success', intv.id);
      
      // Ask optional details
      this.closeModal();
      this._activeIntervention = null;
      
      this.openModal(`
        <div class="modal-header">
          <div class="modal-title" style="color:var(--green);">🛡 URGE RESISTED!</div>
          <button class="modal-close" onclick="App.closeModal()">✕</button>
        </div>
        <div style="text-align:center;margin-bottom:16px;">
          <div style="font-size:1.2rem;font-weight:700;color:var(--green);">+20 XP</div>
          <div style="font-size:0.8rem;color:var(--text-secondary);">You proved you're stronger than the urge.</div>
        </div>
        <div class="form-group">
          <label class="form-label">How strong was the urge? (optional)</label>
          <input type="range" id="post-urge-int" min="1" max="10" value="5" oninput="document.getElementById('post-urge-val').textContent=this.value" style="width:100%;">
          <div style="text-align:center;font-size:1.2rem;font-weight:700;color:var(--gold);" id="post-urge-val">5</div>
        </div>
        <div class="form-group">
          <label class="form-label">Trigger (optional)</label>
          <input type="text" id="post-urge-trigger" placeholder="What triggered it?">
        </div>
        <div class="form-group">
          <label class="form-label">Notes (optional)</label>
          <textarea id="post-urge-notes" placeholder="What helped?"></textarea>
        </div>
        <button class="btn btn-primary btn-full" onclick="App.savePostIntervention(true)">SAVE & CONTINUE</button>
        <button class="btn btn-secondary btn-full" style="margin-top:8px;" onclick="App.savePostIntervention(false)">SKIP</button>
      `);
    } else if (outcome === 'still_there') {
      intv.outcome = 'still_there';
      Store.save();
      this._activeIntervention = null;
      this.toast('That\'s okay. Let\'s try again.');
      // Start another intervention
      setTimeout(() => this.startIntervention(), 500);
    } else if (outcome === 'relapsed') {
      intv.outcome = 'relapsed';
      Store.save();
      this._activeIntervention = null;
      // Go to relapse logging
      this.confirm('Log Relapse', 'This will record a relapse. Your streak will reset but all your progress history is preserved. You can restart right now.', () => {
        const todayStr = today();
        d.disciplineCheckins = d.disciplineCheckins.filter(c => c.date !== todayStr);
        d.disciplineCheckins.push({ id: uid(), date: todayStr, status: 'relapse', timestamp: now() });
        d.relapses.push({ id: uid(), date: todayStr, timestamp: now(), interventionId: intv.id });
        XP.addEvent(-5, 'relapse', `relapse_${todayStr}`);
        Store.save();
        this.navigate('discipline');
        this.toast('Recorded. Get back up. Every champion has fallen.');
      });
    }
    Store.save();
  },

  savePostIntervention(save) {
    if (save) {
      const intensity = parseInt(document.getElementById('post-urge-int').value) || 5;
      const trigger = document.getElementById('post-urge-trigger').value.trim();
      const notes = document.getElementById('post-urge-notes').value.trim();
      Store.data.urges.push({
        id: uid(), date: today(), time: new Date().toTimeString().slice(0,5),
        timestamp: now(), intensity, trigger, resisted: true,
        action: '5-minute intervention', notes
      });
      Store.save();
    }
    this.closeModal();
    this.navigate('home');
  },

  // ===== JOURNAL =====
  renderJournal() {
    const d = Store.data;
    const todayStr = today();
    const todayEntry = d.journal.find(j => j.date === todayStr);
    
    // Recent entries
    const recent = d.journal.slice(-10).reverse();

    let recentHtml = recent.map(j => `
      <div class="list-item" onclick="App.viewJournalEntry('${j.id}')">
        <div class="list-item-icon">${j.mood === 'great' ? '😄' : j.mood === 'good' ? '😊' : j.mood === 'okay' ? '😐' : j.mood === 'bad' ? '😞' : '📝'}</div>
        <div class="list-item-content">
          <div class="list-item-title">${j.date}</div>
          <div class="list-item-sub">${j.wins ? this.esc(j.wins.substring(0, 50)) + '...' : 'Journal entry'}</div>
        </div>
      </div>
    `).join('');

    document.getElementById('view-journal').innerHTML = `
      <div class="section-header">
        <div class="section-title">Journal</div>
        <button class="btn btn-sm btn-primary" onclick="App.writeJournalEntry()">✎ Write</button>
      </div>

      ${todayEntry ? `
        <div class="card" style="border-color:var(--gold);">
          <div class="card-title" style="color:var(--gold);">Today's Entry</div>
          <div style="font-size:0.8rem;color:var(--text-secondary);margin-top:4px;">
            ${todayEntry.wins ? '<strong>Wins:</strong> ' + this.esc(todayEntry.wins) + '<br>' : ''}
            ${todayEntry.mood ? 'Mood: ' + todayEntry.mood : ''}
          </div>
          <button class="btn btn-sm btn-secondary" style="margin-top:8px;" onclick="App.writeJournalEntry('${todayEntry.id}')">Edit</button>
        </div>
      ` : `
        <div class="card">
          <div style="text-align:center;">
            <div style="font-size:0.85rem;color:var(--text-secondary);margin-bottom:12px;">No entry for today yet.</div>
            <button class="btn btn-primary" onclick="App.writeJournalEntry()">WRITE TODAY'S ENTRY</button>
          </div>
        </div>
      `}

      ${recent.length > 0 ? `
        <div class="section-header"><div class="section-title">Recent Entries</div></div>
        ${recentHtml}
      ` : ''}
    `;
  },

  writeJournalEntry(entryId) {
    const entry = entryId ? Store.data.journal.find(j => j.id === entryId) : null;
    const date = entry?.date || today();
    
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">${entry ? 'Edit' : 'New'} Journal Entry</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div style="font-size:0.8rem;color:var(--text-muted);margin-bottom:12px;">${date}</div>
      <div class="form-group">
        <label class="form-label">Mood</label>
        <select id="j-mood">
          <option value="">Select...</option>
          <option value="great" ${entry?.mood==='great'?'selected':''}>😄 Great</option>
          <option value="good" ${entry?.mood==='good'?'selected':''}>😊 Good</option>
          <option value="okay" ${entry?.mood==='okay'?'selected':''}>😐 Okay</option>
          <option value="bad" ${entry?.mood==='bad'?'selected':''}>😞 Bad</option>
          <option value="terrible" ${entry?.mood==='terrible'?'selected':''}>😫 Terrible</option>
        </select>
      </div>
      <div class="form-group">
        <label class="form-label">Energy (1-10)</label>
        <input type="number" id="j-energy" value="${entry?.energy || 5}" min="1" max="10">
      </div>
      <div class="form-group">
        <label class="form-label">Wins today</label>
        <textarea id="j-wins" placeholder="What went well?">${this.esc(entry?.wins || '')}</textarea>
      </div>
      <div class="form-group">
        <label class="form-label">Challenges</label>
        <textarea id="j-problems" placeholder="What was difficult?">${this.esc(entry?.problems || '')}</textarea>
      </div>
      <div class="form-group">
        <label class="form-label">Lessons</label>
        <textarea id="j-lessons" placeholder="What did you learn?">${this.esc(entry?.lessons || '')}</textarea>
      </div>
      <div class="form-group">
        <label class="form-label">Tomorrow's improvement</label>
        <textarea id="j-tomorrow" placeholder="One thing to improve tomorrow">${this.esc(entry?.tomorrow || '')}</textarea>
      </div>
      <div class="form-group">
        <label class="form-label">Free notes</label>
        <textarea id="j-notes" placeholder="Anything else...">${this.esc(entry?.notes || '')}</textarea>
      </div>
      <button class="btn btn-primary btn-full" onclick="App.saveJournalEntry('${entryId || ''}')">SAVE ENTRY</button>
    `);
  },

  saveJournalEntry(entryId) {
    const d = Store.data;
    const data = {
      date: entryId ? d.journal.find(j => j.id === entryId)?.date || today() : today(),
      mood: document.getElementById('j-mood').value,
      energy: parseInt(document.getElementById('j-energy').value) || 5,
      wins: document.getElementById('j-wins').value.trim(),
      problems: document.getElementById('j-problems').value.trim(),
      lessons: document.getElementById('j-lessons').value.trim(),
      tomorrow: document.getElementById('j-tomorrow').value.trim(),
      notes: document.getElementById('j-notes').value.trim(),
      timestamp: now()
    };

    if (entryId) {
      const idx = d.journal.findIndex(j => j.id === entryId);
      if (idx >= 0) {
        d.journal[idx] = { ...d.journal[idx], ...data };
      }
    } else {
      // Replace if already exists for today
      d.journal = d.journal.filter(j => j.date !== data.date);
      d.journal.push({ id: uid(), ...data });
    }

    Store.save();
    this.closeModal();
    this.renderJournal();
    this.toast('Journal saved', 'success');
  },

  viewJournalEntry(entryId) {
    const j = Store.data.journal.find(x => x.id === entryId);
    if (!j) return;
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">${j.date}</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      ${j.mood ? `<div style="font-size:0.85rem;margin-bottom:8px;">Mood: ${j.mood} | Energy: ${j.energy || '—'}/10</div>` : ''}
      ${j.wins ? `<div style="margin-bottom:10px;"><strong style="color:var(--gold);font-size:0.75rem;">WINS</strong><div style="font-size:0.85rem;color:var(--text-secondary);">${this.esc(j.wins)}</div></div>` : ''}
      ${j.problems ? `<div style="margin-bottom:10px;"><strong style="color:var(--accent);font-size:0.75rem;">CHALLENGES</strong><div style="font-size:0.85rem;color:var(--text-secondary);">${this.esc(j.problems)}</div></div>` : ''}
      ${j.lessons ? `<div style="margin-bottom:10px;"><strong style="color:var(--blue);font-size:0.75rem;">LESSONS</strong><div style="font-size:0.85rem;color:var(--text-secondary);">${this.esc(j.lessons)}</div></div>` : ''}
      ${j.tomorrow ? `<div style="margin-bottom:10px;"><strong style="color:var(--green);font-size:0.75rem;">TOMORROW</strong><div style="font-size:0.85rem;color:var(--text-secondary);">${this.esc(j.tomorrow)}</div></div>` : ''}
      ${j.notes ? `<div style="margin-bottom:10px;"><strong style="font-size:0.75rem;">NOTES</strong><div style="font-size:0.85rem;color:var(--text-secondary);">${this.esc(j.notes)}</div></div>` : ''}
      <button class="btn btn-secondary btn-full" style="margin-top:12px;" onclick="App.closeModal();App.writeJournalEntry('${j.id}')">Edit Entry</button>
    `);
  },

  // ===== BODYWEIGHT =====
  renderBodyweight() {
    const d = Store.data;
    const entries = d.bodyweight.sort((a,b) => a.date.localeCompare(b.date));
    const current = entries.length ? entries[entries.length - 1] : null;
    const previous = entries.length > 1 ? entries[entries.length - 2] : null;
    const unit = d.profile.unit || 'kg';

    // Weekly change
    let weeklyChange = null;
    if (entries.length >= 2) {
      const weekAgo = new Date();
      weekAgo.setDate(weekAgo.getDate() - 7);
      const weekStr = weekAgo.toISOString().split('T')[0];
      const weekEntry = entries.filter(e => e.date <= weekStr).pop();
      if (weekEntry && current) {
        weeklyChange = (current.weight - weekEntry.weight).toFixed(1);
      }
    }

    // Chart data (last 14 entries)
    const chartData = entries.slice(-14);
    const maxW = Math.max(...chartData.map(e => e.weight));
    const minW = Math.min(...chartData.map(e => e.weight));
    const range = maxW - minW || 1;

    let chartHtml = chartData.map(e => {
      const h = Math.max(10, ((e.weight - minW) / range) * 100);
      const label = e.date.slice(5); // MM-DD
      return `<div class="bar-col"><div class="bar" style="height:${h}%"></div><div class="bar-label">${label}</div></div>`;
    }).join('');

    // History
    let historyHtml = entries.slice().reverse().slice(0, 10).map(e => `
      <div class="list-item">
        <div class="list-item-content">
          <div class="list-item-title">${e.weight} ${unit}</div>
          <div class="list-item-sub">${e.date}</div>
        </div>
        <div style="display:flex;gap:4px;">
          <button class="btn btn-sm btn-secondary" onclick="App.editBodyweight('${e.id}')">✎</button>
          <button class="btn btn-sm btn-secondary" onclick="App.deleteBodyweight('${e.id}')">✕</button>
        </div>
      </div>
    `).join('');

    document.getElementById('view-bodyweight').innerHTML = `
      <div class="section-header"><div class="section-title">Bodyweight</div></div>
      
      <div class="card">
        <div class="stats-grid">
          <div class="stat-box">
            <div class="stat-value">${current ? current.weight : '—'}</div>
            <div class="stat-label">Current (${unit})</div>
          </div>
          <div class="stat-box">
            <div class="stat-value accent">${previous ? previous.weight : '—'}</div>
            <div class="stat-label">Previous</div>
          </div>
          <div class="stat-box">
            <div class="stat-value ${weeklyChange !== null ? (weeklyChange < 0 ? 'green' : weeklyChange > 0 ? 'accent' : '') : ''}">${weeklyChange !== null ? (weeklyChange > 0 ? '+' : '') + weeklyChange : '—'}</div>
            <div class="stat-label">Weekly Change</div>
          </div>
          <div class="stat-box">
            <div class="stat-value">${entries.length}</div>
            <div class="stat-label">Entries</div>
          </div>
        </div>
      </div>

      ${chartData.length > 1 ? `
      <div class="card">
        <div class="card-title">Progress</div>
        <div class="bar-chart">${chartHtml}</div>
      </div>` : ''}

      <div class="card">
        <div class="form-group" style="display:flex;gap:8px;">
          <input type="number" id="bw-weight" placeholder="Weight" step="0.1" min="20" max="300" style="flex:1;">
          <input type="date" id="bw-date" value="${today()}" style="flex:1;">
          <button class="btn btn-primary" onclick="App.addBodyweight()">+</button>
        </div>
      </div>

      ${historyHtml ? `
      <div class="section-header"><div class="section-title">History</div></div>
      ${historyHtml}` : ''}
    `;
  },

  addBodyweight() {
    const weight = parseFloat(document.getElementById('bw-weight').value);
    const date = document.getElementById('bw-date').value || today();
    if (!weight || weight < 20 || weight > 300) { this.toast('Enter a valid weight', 'error'); return; }
    
    // Check for duplicate date
    const existing = Store.data.bodyweight.findIndex(e => e.date === date);
    if (existing >= 0) {
      Store.data.bodyweight[existing].weight = weight;
    } else {
      Store.data.bodyweight.push({ id: uid(), date, weight, timestamp: now() });
    }
    Store.save();
    this.renderBodyweight();
    this.toast('Weight recorded');
  },

  editBodyweight(entryId) {
    const e = Store.data.bodyweight.find(x => x.id === entryId);
    if (!e) return;
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Edit Weight</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div class="form-group">
        <label class="form-label">Weight (${Store.data.profile.unit || 'kg'})</label>
        <input type="number" id="edit-bw-weight" value="${e.weight}" step="0.1">
      </div>
      <div class="form-group">
        <label class="form-label">Date</label>
        <input type="date" id="edit-bw-date" value="${e.date}">
      </div>
      <button class="btn btn-primary btn-full" onclick="App.saveBodyweightEdit('${entryId}')">SAVE</button>
    `);
  },

  saveBodyweightEdit(entryId) {
    const e = Store.data.bodyweight.find(x => x.id === entryId);
    if (!e) return;
    e.weight = parseFloat(document.getElementById('edit-bw-weight').value) || e.weight;
    e.date = document.getElementById('edit-bw-date').value || e.date;
    Store.save();
    this.closeModal();
    this.renderBodyweight();
  },

  deleteBodyweight(entryId) {
    this.confirm('Delete Entry', 'Remove this weight entry?', () => {
      Store.data.bodyweight = Store.data.bodyweight.filter(e => e.id !== entryId);
      Store.save();
      this.renderBodyweight();
      this.toast('Entry deleted');
    });
  },

  // ===== PROGRESS =====
  renderProgress() {
    const d = Store.data;
    const totalXP = XP.totalXP();
    const ds = DisciplineStats.get();
    const ws = Streaks.workout();

    // Workout stats
    const totalWorkouts = d.completedWorkouts.length;
    const totalSets = d.completedWorkouts.reduce((s, w) => s + (w.totalSets || 0), 0);
    const totalVolume = d.completedWorkouts.reduce((s, w) => s + (w.totalVolume || 0), 0);

    // Habit stats
    const totalHabitCompletions = d.habitCompletions.length;
    const habitRate = d.habits.length > 0 ? Math.round((totalHabitCompletions / Math.max(1, d.habits.length * Math.max(1, Math.ceil((now() - Math.min(...d.habits.map(h => new Date(h.created).getTime())) / 86400000))) * 1000) * 100)) : 0;

    // PRs
    const prs = d._exercisePRs || {};
    const prList = Object.entries(prs).filter(([name, pr]) => pr.maxWeight > 0).sort((a,b) => b[1].maxWeight - a[1].maxWeight).slice(0, 10);

    // XP chart (last 7 days)
    let xpChart = '';
    for (let i = 6; i >= 0; i--) {
      const dt = new Date();
      dt.setDate(dt.getDate() - i);
      const ds2 = dt.toISOString().split('T')[0];
      const dayXP = d.xpEvents.filter(e => e.date === ds2).reduce((s, e) => s + e.amount, 0);
      const maxXP = Math.max(1, ...Array.from({length: 7}, (_, j) => {
        const dt2 = new Date(); dt2.setDate(dt2.getDate() - (6-j));
        return d.xpEvents.filter(e => e.date === dt2.toISOString().split('T')[0]).reduce((s, e) => s + e.amount, 0);
      }));
      const h = Math.max(4, (dayXP / maxXP) * 100);
      const label = dt.toLocaleDateString('en', { weekday: 'short' }).charAt(0);
      xpChart += `<div class="bar-col"><div class="bar" style="height:${h}%"></div><div class="bar-label">${label}</div></div>`;
    }

    document.getElementById('view-progress').innerHTML = `
      <div class="section-header"><div class="section-title">Progress & Analytics</div></div>

      <!-- XP -->
      <div class="card">
        <div class="card-title">XP & Level</div>
        <div class="stats-grid" style="margin-top:8px;">
          <div class="stat-box">
            <div class="stat-value">${totalXP}</div>
            <div class="stat-label">Total XP</div>
          </div>
          <div class="stat-box">
            <div class="stat-value">${XP.getLevel(totalXP).name}</div>
            <div class="stat-label">Level</div>
          </div>
          <div class="stat-box">
            <div class="stat-value accent">${XP.todayXP()}</div>
            <div class="stat-label">Today</div>
          </div>
          <div class="stat-box">
            <div class="stat-value">${XP.weekXP()}</div>
            <div class="stat-label">This Week</div>
          </div>
        </div>
        <div class="bar-chart" style="margin-top:12px;">${xpChart}</div>
      </div>

      <!-- Fitness -->
      <div class="card">
        <div class="card-title">Fitness</div>
        <div class="stats-grid" style="margin-top:8px;">
          <div class="stat-box">
            <div class="stat-value green">${totalWorkouts}</div>
            <div class="stat-label">Workouts</div>
          </div>
          <div class="stat-box">
            <div class="stat-value">${totalSets}</div>
            <div class="stat-label">Total Sets</div>
          </div>
          <div class="stat-box">
            <div class="stat-value">${totalVolume}</div>
            <div class="stat-label">Volume (kg)</div>
          </div>
          <div class="stat-box">
            <div class="stat-value">${ws.current} 🔥</div>
            <div class="stat-label">Streak</div>
          </div>
        </div>
      </div>

      <!-- Discipline -->
      <div class="card">
        <div class="card-title">${this.esc(d.profile.disciplineLabel || 'Discipline')}</div>
        <div class="stats-grid" style="margin-top:8px;">
          <div class="stat-box">
            <div class="stat-value">${ds.currentStreak} 🔥</div>
            <div class="stat-label">Current Streak</div>
          </div>
          <div class="stat-box">
            <div class="stat-value">${ds.bestStreak}</div>
            <div class="stat-label">Best Streak</div>
          </div>
          <div class="stat-box">
            <div class="stat-value green">${ds.resistancePct}%</div>
            <div class="stat-label">Resisted</div>
          </div>
          <div class="stat-box">
            <div class="stat-value accent">${ds.totalRelapses}</div>
            <div class="stat-label">Relapses</div>
          </div>
        </div>
      </div>

      <!-- Habits -->
      <div class="card">
        <div class="card-title">Habits</div>
        <div class="stats-grid" style="margin-top:8px;">
          <div class="stat-box">
            <div class="stat-value">${d.habits.length}</div>
            <div class="stat-label">Active Habits</div>
          </div>
          <div class="stat-box">
            <div class="stat-value green">${totalHabitCompletions}</div>
            <div class="stat-label">Completions</div>
          </div>
        </div>
      </div>

      <!-- PRs -->
      ${prList.length ? `
      <div class="section-header"><div class="section-title">Personal Records</div></div>
      <div class="card">
        ${prList.map(([name, pr]) => `
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border);">
            <div>
              <div style="font-weight:600;font-size:0.85rem;">${this.esc(name)}</div>
              <div style="font-size:0.7rem;color:var(--text-muted);">Est. 1RM: ${pr.est1RM}kg | Last: ${pr.lastDate}</div>
            </div>
            <div style="text-align:right;">
              <div class="pr-badge">PR</div>
              <div style="font-size:0.85rem;font-weight:700;color:var(--gold);margin-top:4px;">${pr.maxWeight}kg</div>
            </div>
          </div>
        `).join('')}
      </div>` : ''}
    `;
  },

  // ===== HISTORY / CALENDAR =====
  renderHistory() {
    const d = Store.data;
    const now2 = new Date();
    const year = now2.getFullYear();
    const month = now2.getMonth();
    const firstDay = new Date(year, month, 1).getDay();
    const daysInMonth = new Date(year, month + 1, 0).getDate();
    const monthName = now2.toLocaleDateString('en', { month: 'long', year: 'numeric' });

    // Build calendar
    const dayLabels = ['Su','Mo','Tu','We','Th','Fr','Sa'];
    let calHtml = dayLabels.map(l => `<div class="cal-day-label">${l}</div>`).join('');
    
    // Empty cells for offset
    for (let i = 0; i < firstDay; i++) {
      calHtml += '<div class="cal-day" style="opacity:0;"></div>';
    }

    const todayStr = today();
    for (let day = 1; day <= daysInMonth; day++) {
      const dateStr = `${year}-${String(month+1).padStart(2,'0')}-${String(day).padStart(2,'0')}`;
      const hasWorkout = d.completedWorkouts.some(w => w.date === dateStr);
      const checkin = d.disciplineCheckins.find(c => c.date === dateStr);
      const hasJournal = d.journal.some(j => j.date === dateStr);
      const hasBW = d.bodyweight.some(b => b.date === dateStr);
      const hasHabits = d.habits.length > 0 && d.habits.every(h => d.habitCompletions.some(c => c.habitId === h.id && c.date === dateStr));

      let cls = 'cal-day';
      if (dateStr === todayStr) cls += ' today';
      if (hasWorkout) cls += ' has-workout';
      if (checkin?.status === 'relapse') cls += ' has-relapse';
      else if (checkin?.status === 'clean' || checkin?.status === 'urge_resisted') cls += ' has-clean';

      const dots = [];
      if (hasWorkout) dots.push('🏋️');
      if (hasJournal) dots.push('📝');
      if (hasBW) dots.push('⚖');

      calHtml += `<div class="${cls}" onclick="App.viewDay('${dateStr}')" style="cursor:pointer;flex-direction:column;font-size:0.65rem;">
        ${day}
        ${dots.length ? `<div style="font-size:0.5rem;line-height:1;">${dots.join('')}</div>` : ''}
      </div>`;
    }

    document.getElementById('view-history').innerHTML = `
      <div class="section-header"><div class="section-title">Calendar — ${monthName}</div></div>
      <div class="card">
        <div class="calendar-grid">${calHtml}</div>
      </div>
      <div style="display:flex;gap:12px;font-size:0.6rem;color:var(--text-muted);padding:4px 8px;">
        <span><span style="display:inline-block;width:8px;height:8px;border-radius:50%;background:var(--green);"></span> Workout</span>
        <span><span style="display:inline-block;width:8px;height:8px;border-radius:2px;background:rgba(46,204,113,0.3);"></span> Clean</span>
        <span><span style="display:inline-block;width:8px;height:8px;border-radius:2px;background:rgba(231,76,60,0.3);"></span> Relapse</span>
      </div>

      <!-- Recent Activity -->
      <div class="section-header"><div class="section-title">Recent Activity</div></div>
      ${this.renderRecentActivity()}
    `;
  },

  renderRecentActivity() {
    const d = Store.data;
    let items = [];
    
    // Last 10 workouts
    for (const w of d.completedWorkouts.slice(-5).reverse()) {
      items.push({ date: w.date, icon: '🏋️', title: w.name, sub: `${w.totalVolume || 0}kg • ${w.completedSets || 0} sets`, type: 'workout', id: w.id });
    }
    // Last 5 journal
    for (const j of d.journal.slice(-3).reverse()) {
      items.push({ date: j.date, icon: '📝', title: 'Journal', sub: j.mood || '', type: 'journal', id: j.id });
    }

    items.sort((a,b) => b.date.localeCompare(a.date));
    items = items.slice(0, 15);

    return items.map(it => `
      <div class="list-item" onclick="${it.type === 'workout' ? `App.viewCompletedWorkout('${it.id}')` : it.type === 'journal' ? `App.viewJournalEntry('${it.id}')` : ''}">
        <div class="list-item-icon">${it.icon}</div>
        <div class="list-item-content">
          <div class="list-item-title">${this.esc(it.title)}</div>
          <div class="list-item-sub">${it.date} ${it.sub ? '• ' + this.esc(it.sub) : ''}</div>
        </div>
      </div>
    `).join('') || '<div class="empty-state"><div class="es-text">No activity recorded yet</div></div>';
  },

  viewDay(dateStr) {
    const d = Store.data;
    const workouts = d.completedWorkouts.filter(w => w.date === dateStr);
    const checkin = d.disciplineCheckins.find(c => c.date === dateStr);
    const journal = d.journal.find(j => j.date === dateStr);
    const bw = d.bodyweight.filter(b => b.date === dateStr);
    const habitsDone = d.habits.filter(h => d.habitCompletions.some(c => c.habitId === h.id && c.date === dateStr));
    const urges = d.urges.filter(u => u.date === dateStr);
    const interventions = d.interventions.filter(i => {
      const iDate = new Date(i.startTime).toISOString().split('T')[0];
      return iDate === dateStr;
    });

    let html = `<div style="font-size:0.9rem;font-weight:700;margin-bottom:12px;">${dateStr}</div>`;
    
    if (workouts.length) {
      html += `<div style="margin-bottom:8px;"><strong style="color:var(--green);font-size:0.75rem;">🏋️ WORKOUTS</strong>`;
      for (const w of workouts) {
        html += `<div style="font-size:0.8rem;padding:4px 0;">${this.esc(w.name)} — ${w.totalVolume || 0}kg</div>`;
      }
      html += `</div>`;
    }
    if (checkin) {
      const color = checkin.status === 'clean' ? 'var(--green)' : checkin.status === 'relapse' ? 'var(--red)' : 'var(--gold)';
      html += `<div style="margin-bottom:8px;"><strong style="font-size:0.75rem;">⚡ DISCIPLINE</strong><div style="font-size:0.8rem;color:${color};">${checkin.status.replace('_',' ').toUpperCase()}</div></div>`;
    }
    if (habitsDone.length) {
      html += `<div style="margin-bottom:8px;"><strong style="font-size:0.75rem;">✓ HABITS</strong><div style="font-size:0.8rem;">${habitsDone.map(h => this.esc(h.name)).join(', ')}</div></div>`;
    }
    if (urges.length) {
      html += `<div style="margin-bottom:8px;"><strong style="font-size:0.75rem;">⚡ URGES</strong><div style="font-size:0.8rem;">${urges.length} urge(s), ${urges.filter(u=>u.resisted).length} resisted</div></div>`;
    }
    if (interventions.length) {
      html += `<div style="margin-bottom:8px;"><strong style="font-size:0.75rem;">🛡 INTERVENTIONS</strong><div style="font-size:0.8rem;">${interventions.length} session(s)</div></div>`;
    }
    if (bw.length) {
      html += `<div style="margin-bottom:8px;"><strong style="font-size:0.75rem;">⚖ WEIGHT</strong><div style="font-size:0.8rem;">${bw.map(b => b.weight + (d.profile.unit||'kg')).join(', ')}</div></div>`;
    }
    if (journal) {
      html += `<div style="margin-bottom:8px;"><strong style="font-size:0.75rem;">📝 JOURNAL</strong><div style="font-size:0.8rem;">${journal.mood || 'Entry saved'}</div></div>`;
    }

    if (!workouts.length && !checkin && !habitsDone.length && !urges.length && !bw.length && !journal) {
      html += '<div style="font-size:0.85rem;color:var(--text-muted);">No activity recorded for this day.</div>';
    }

    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Day Details</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      ${html}
    `);
  },

  // ===== SETTINGS =====
  renderSettings() {
    const d = Store.data;
    const label = d.profile.disciplineLabel || 'Discipline';

    document.getElementById('view-settings').innerHTML = `
      <div class="section-header"><div class="section-title">Settings</div></div>

      <!-- Profile -->
      <div class="card">
        <div class="card-title">Profile</div>
        <div class="form-group" style="margin-top:8px;">
          <label class="form-label">Name</label>
          <input type="text" id="set-name" value="${this.esc(d.profile.name || '')}" placeholder="Your name">
        </div>
        <div class="form-group">
          <label class="form-label">Weight Unit</label>
          <select id="set-unit">
            <option value="kg" ${d.profile.unit==='kg'?'selected':''}>Kilograms (kg)</option>
            <option value="lb" ${d.profile.unit==='lb'?'selected':''}>Pounds (lb)</option>
          </select>
        </div>
        <button class="btn btn-sm btn-primary" onclick="App.saveProfile()">SAVE PROFILE</button>
      </div>

      <!-- Discipline Settings -->
      <div class="card">
        <div class="card-title">${this.esc(label)} Settings</div>
        <div class="form-group" style="margin-top:8px;">
          <label class="form-label">Section Name (discreet naming)</label>
          <select id="set-disc-label" onchange="App.saveDiscLabel()">
            <option value="Discipline" ${label==='Discipline'?'selected':''}>Discipline</option>
            <option value="Focus" ${label==='Focus'?'selected':''}>Focus</option>
            <option value="Self-Control" ${label==='Self-Control'?'selected':''}>Self-Control</option>
            <option value="Private Habit" ${label==='Private Habit'?'selected':''}>Private Habit</option>
          </select>
        </div>
        <div class="form-group">
          <label class="form-label">Intervention Duration</label>
          <select id="set-int-duration">
            <option value="3" ${d.profile.interventionDuration==3?'selected':''}>3 minutes</option>
            <option value="5" ${d.profile.interventionDuration==5||!d.profile.interventionDuration?'selected':''}>5 minutes</option>
            <option value="10" ${d.profile.interventionDuration==10?'selected':''}>10 minutes</option>
          </select>
        </div>
        <button class="btn btn-sm btn-primary" onclick="App.saveInterventionSettings()">SAVE</button>
      </div>

      <!-- Data -->
      <div class="card">
        <div class="card-title">Data Management</div>
        <div style="display:flex;flex-direction:column;gap:8px;margin-top:8px;">
          <button class="btn btn-secondary btn-full" onclick="App.showExport()">↑ EXPORT ALL DATA</button>
          <button class="btn btn-secondary btn-full" onclick="App.showImport()">↓ IMPORT DATA</button>
          <button class="btn btn-danger btn-full" onclick="App.resetAllData()">⚠ RESET ALL DATA</button>
        </div>
      </div>

      <!-- Storage Info -->
      <div class="card">
        <div class="card-title">Storage</div>
        <div style="font-size:0.75rem;color:var(--text-secondary);margin-top:8px;line-height:1.6;">
          Data is stored in your browser's localStorage.<br>
          <strong>Important:</strong> Clearing browser data or using incognito mode will delete your data.<br>
          Use <strong>Export</strong> regularly to back up your progress.<br>
          Data size: ~${(JSON.stringify(d).length / 1024).toFixed(1)} KB
        </div>
      </div>

      <!-- About -->
      <div class="card" style="text-align:center;">
        <div style="font-size:1.1rem;font-weight:800;letter-spacing:3px;background:linear-gradient(135deg,var(--accent),var(--gold));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;">IRON LIFE</div>
        <div style="font-size:0.6rem;letter-spacing:4px;color:var(--text-muted);margin-top:2px;">BUILD YOURSELF</div>
        <div style="font-size:0.7rem;color:var(--text-muted);margin-top:8px;">v1.0 • Personal Self-Improvement System</div>
      </div>
    `;
  },

  saveProfile() {
    Store.data.profile.name = document.getElementById('set-name').value.trim();
    Store.data.profile.unit = document.getElementById('set-unit').value;
    Store.save();
    this.toast('Profile saved');
  },

  saveDiscLabel() {
    Store.data.profile.disciplineLabel = document.getElementById('set-disc-label').value;
    Store.save();
    this.toast('Label updated');
  },

  saveInterventionSettings() {
    Store.data.profile.interventionDuration = parseInt(document.getElementById('set-int-duration').value) || 5;
    Store.save();
    this.toast('Settings saved');
  },

  showExport() {
    const json = Store.exportJSON();
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Export Data</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div style="font-size:0.8rem;color:var(--text-secondary);margin-bottom:12px;">Copy the data below or download as a file. Keep this safe — it's your backup.</div>
      <textarea readonly style="height:200px;font-size:0.7rem;font-family:monospace;" id="export-data">${this.esc(json)}</textarea>
      <div style="display:flex;gap:8px;margin-top:12px;">
        <button class="btn btn-primary" style="flex:1;" onclick="App.copyExport()">COPY</button>
        <button class="btn btn-secondary" style="flex:1;" onclick="App.downloadExport()">DOWNLOAD</button>
      </div>
    `);
  },

  copyExport() {
    const el = document.getElementById('export-data');
    el.select();
    navigator.clipboard?.writeText(el.value).then(() => this.toast('Copied!')).catch(() => {
      document.execCommand('copy');
      this.toast('Copied!');
    });
  },

  downloadExport() {
    const json = Store.exportJSON();
    const blob = new Blob([json], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `ironlife-backup-${today()}.json`;
    a.click();
    URL.revokeObjectURL(url);
    this.toast('Download started');
  },

  showImport() {
    this.openModal(`
      <div class="modal-header">
        <div class="modal-title">Import Data</div>
        <button class="modal-close" onclick="App.closeModal()">✕</button>
      </div>
      <div style="font-size:0.8rem;color:var(--text-secondary);margin-bottom:12px;">Paste your exported JSON data below. This will replace all current data after confirmation.</div>
      <textarea id="import-data" rows="8" placeholder="Paste JSON data here..." style="font-size:0.7rem;font-family:monospace;"></textarea>
      <div style="display:flex;gap:8px;margin-top:12px;">
        <button class="btn btn-secondary" style="flex:1;" onclick="App.loadImportFile()">LOAD FILE</button>
        <button class="btn btn-primary" style="flex:1;" onclick="App.doImport()">IMPORT</button>
      </div>
      <input type="file" id="import-file" accept=".json" style="display:none;" onchange="App.handleImportFile(this)">
    `);
  },

  loadImportFile() {
    document.getElementById('import-file').click();
  },

  handleImportFile(input) {
    const file = input.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = (e) => {
      document.getElementById('import-data').value = e.target.result;
      this.toast('File loaded. Click IMPORT to proceed.');
    };
    reader.readAsText(file);
  },

  doImport() {
    const json = document.getElementById('import-data').value.trim();
    if (!json) { this.toast('Paste or load data first', 'error'); return; }
    this.confirm('Import Data', 'This will REPLACE all your current data with the imported data. Are you sure?', () => {
      const success = Store.importJSON(json);
      if (success) {
        this.closeModal();
        this.renderAll();
        this.toast('Data imported successfully!', 'success');
      } else {
        this.toast('Import failed: invalid data format', 'error');
      }
    });
  },

  resetAllData() {
    this.confirm('⚠ Reset All Data', 'This will permanently delete ALL your data including workouts, habits, discipline records, journal, and XP. This cannot be undone. Export your data first if you want to keep it.', () => {
      Store.reset();
      this.renderAll();
      this.toast('All data has been reset');
    });
  }
};

// Override navigate to handle special sub-views
const _origNavigate = App.navigate;
App.navigate = function(view) {
  // Handle sub-views that don't have nav buttons
  const subViews = ['exercise-library', 'journal', 'bodyweight', 'workout-active', 'workout-builder', 'intervention'];
  if (subViews.includes(view)) {
    this.currentView = view;
    document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
    document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
    const el = document.getElementById(`view-${view}`);
    if (el) el.classList.add('active');
    // Highlight parent nav item where applicable
    const parentMap = { 'exercise-library': 'workout', 'journal': 'home', 'bodyweight': 'home', 'workout-active': 'workout', 'workout-builder': 'workout', 'intervention': 'discipline' };
    const parentNav = parentMap[view];
    if (parentNav) {
      const navBtn = document.querySelector(`.nav-item[data-view="${parentNav}"]`);
      if (navBtn) navBtn.classList.add('active');
    }
    this.renderView(view);
    window.scrollTo(0, 0);
    return;
  }
  _origNavigate.call(this, view);
};

// Init
document.addEventListener('DOMContentLoaded', () => App.init());
if (document.readyState !== 'loading') App.init();
</script>
</body>
</html>
