[2027_command_center.html](https://github.com/user-attachments/files/36891759/2027_command_center.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <!-- iOS Home Screen / Mobile Web App Meta Tags -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="2027 HQ" />
  <meta name="theme-color" content="#0b0f17" />
  <title>2027 Command Center</title>

  <style>
    /* ===== CSS VARIABLES & THEME ===== */
    :root {
      --bg: #0b0f17;
      --bg-elevated: #111827;
      --card: #131b2c;
      --card-hover: #192338;
      --border: rgba(255, 255, 255, 0.08);
      --border-strong: rgba(255, 255, 255, 0.14);
      --text: #f3f4f6;
      --text-muted: #94a3b8;
      --text-dim: #64748b;
      --emerald: #10b981;
      --emerald-dim: rgba(16, 185, 129, 0.14);
      --cyan: #06b6d4;
      --cyan-dim: rgba(6, 182, 212, 0.14);
      --amber: #f59e0b;
      --amber-dim: rgba(245, 158, 11, 0.14);
      --rose: #f43f5e;
      --rose-dim: rgba(244, 63, 94, 0.14);
      --radius: 16px;
      --radius-sm: 12px;
      --nav-height: 70px;
      --safe-top: env(safe-area-inset-top, 0px);
      --safe-bottom: env(safe-area-inset-bottom, 0px);
      --font: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Inter", "Segoe UI", Roboto, sans-serif;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      background-color: var(--bg);
      color: var(--text);
      font-family: var(--font);
      font-size: 15px;
      line-height: 1.45;
      min-height: 100vh;
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
    }

    /* ===== LAYOUT ===== */
    .app-header {
      position: sticky;
      top: 0;
      z-index: 40;
      background: rgba(11, 15, 23, 0.85);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border);
      padding: calc(12px + var(--safe-top)) 16px 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .header-left h1 {
      font-size: 1.15rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .header-left p {
      font-size: 0.78rem;
      color: var(--text-muted);
      margin-top: 2px;
    }

    .icon-btn {
      background: var(--card);
      border: 1px solid var(--border);
      color: var(--text);
      width: 40px;
      height: 40px;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: background 0.15s, transform 0.1s;
    }
    .icon-btn:active { transform: scale(0.94); background: var(--card-hover); }

    .container {
      max-width: 640px;
      margin: 0 auto;
      padding: 16px 16px calc(var(--nav-height) + var(--safe-bottom) + 28px);
    }

    .tab-panel {
      display: none;
      animation: fadeIn 0.2s ease;
    }
    .tab-panel.active { display: block; }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* ===== CARDS & TYPOGRAPHY ===== */
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
      margin-bottom: 14px;
    }

    .card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 12px;
      gap: 10px;
    }

    .card-title {
      font-size: 0.96rem;
      font-weight: 700;
      letter-spacing: -0.01em;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .card-subtitle {
      font-size: 0.78rem;
      color: var(--text-muted);
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-size: 0.72rem;
      font-weight: 600;
      padding: 3px 8px;
      border-radius: 999px;
      white-space: nowrap;
    }
    .badge-emerald { background: var(--emerald-dim); color: var(--emerald); }
    .badge-cyan { background: var(--cyan-dim); color: var(--cyan); }
    .badge-amber { background: var(--amber-dim); color: var(--amber); }
    .badge-rose { background: var(--rose-dim); color: var(--rose); }

    /* ===== PROGRESS RING (TAB 1) ===== */
    .hero-card {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      background: linear-gradient(135deg, #131b2c 0%, #0f172a 100%);
      border: 1px solid var(--border-strong);
    }

    .hero-info h2 {
      font-size: 1.25rem;
      font-weight: 700;
      letter-spacing: -0.02em;
    }
    .hero-info p {
      font-size: 0.82rem;
      color: var(--text-muted);
      margin-top: 4px;
    }
    .hero-stats {
      display: flex;
      gap: 12px;
      margin-top: 10px;
      flex-wrap: wrap;
    }
    .mini-stat {
      font-size: 0.76rem;
      color: var(--text-muted);
      background: rgba(255,255,255,0.04);
      border: 1px solid var(--border);
      padding: 4px 10px;
      border-radius: 999px;
    }
    .mini-stat strong { color: var(--text); }

    .ring-wrap {
      position: relative;
      width: 78px;
      height: 78px;
      flex-shrink: 0;
    }
    .ring-wrap svg {
      transform: rotate(-90deg);
      width: 78px;
      height: 78px;
    }
    .ring-text {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-weight: 700;
      font-size: 1.05rem;
    }
    .ring-text span {
      font-size: 0.62rem;
      font-weight: 500;
      color: var(--text-muted);
      text-transform: uppercase;
    }

    /* ===== CHECKLIST ITEMS ===== */
    .checklist {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .check-item {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 13px;
      background: rgba(255, 255, 255, 0.025);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      cursor: pointer;
      transition: background 0.15s, border-color 0.15s;
      user-select: none;
    }
    .check-item:active { background: rgba(255, 255, 255, 0.05); }
    .check-item.done {
      border-color: rgba(16, 185, 129, 0.35);
      background: rgba(16, 185, 129, 0.06);
    }

    .checkbox {
      width: 24px;
      height: 24px;
      border-radius: 8px;
      border: 2px solid var(--text-dim);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      transition: all 0.15s;
    }
    .check-item.done .checkbox {
      background: var(--emerald);
      border-color: var(--emerald);
    }
    .checkbox svg {
      width: 14px;
      height: 14px;
      stroke: #042f2e;
      stroke-width: 3;
      opacity: 0;
      transform: scale(0.7);
      transition: all 0.15s;
    }
    .check-item.done .checkbox svg {
      opacity: 1;
      transform: scale(1);
    }

    .check-content {
      flex: 1;
      min-width: 0;
    }
    .check-title {
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--text);
    }
    .check-item.done .check-title {
      text-decoration: line-through;
      color: var(--text-muted);
    }
    .check-sub {
      font-size: 0.76rem;
      color: var(--text-muted);
      margin-top: 2px;
    }

    .quick-action-btn {
      background: var(--cyan-dim);
      color: var(--cyan);
      border: 1px solid rgba(6, 182, 212, 0.3);
      padding: 6px 12px;
      border-radius: 10px;
      font-size: 0.78rem;
      font-weight: 700;
      cursor: pointer;
      flex-shrink: 0;
    }
    .quick-action-btn:active { transform: scale(0.95); }

    /* ===== BUTTONS & INPUTS ===== */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 11px 16px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: var(--card-hover);
      color: var(--text);
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      transition: transform 0.1s, opacity 0.15s;
    }
    .btn:active { transform: scale(0.96); }
    .btn-primary {
      background: var(--emerald);
      color: #022c22;
      border-color: var(--emerald);
    }
    .btn-cyan {
      background: var(--cyan);
      color: #083344;
      border-color: var(--cyan);
    }
    .btn-amber {
      background: var(--amber);
      color: #451a03;
      border-color: var(--amber);
    }
    .btn-danger {
      background: var(--rose-dim);
      color: var(--rose);
      border-color: rgba(244, 63, 94, 0.3);
    }
    .btn-sm {
      padding: 7px 11px;
      font-size: 0.78rem;
      border-radius: 10px;
    }

    input[type="text"],
    input[type="number"],
    input[type="time"],
    textarea,
    select {
      width: 100%;
      background: var(--bg);
      border: 1px solid var(--border-strong);
      color: var(--text);
      border-radius: 12px;
      padding: 10px 12px;
      font-family: var(--font);
      font-size: 0.9rem;
      outline: none;
      transition: border-color 0.15s;
    }
    input:focus, textarea:focus, select:focus {
      border-color: var(--cyan);
    }
    textarea {
      resize: vertical;
      min-height: 76px;
    }

    /* ===== TIMER ===== */
    .timer-display {
      font-size: 2.8rem;
      font-weight: 800;
      text-align: center;
      letter-spacing: 0.04em;
      font-variant-numeric: tabular-nums;
      margin: 8px 0 4px;
      color: var(--cyan);
    }
    .timer-hint {
      text-align: center;
      font-size: 0.76rem;
      color: var(--amber);
      margin-bottom: 14px;
    }
    .timer-controls {
      display: flex;
      gap: 8px;
      justify-content: center;
      flex-wrap: wrap;
    }
    .pill-group {
      display: flex;
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 3px;
      gap: 3px;
    }
    .pill-btn {
      flex: 1;
      padding: 7px 10px;
      border: none;
      background: transparent;
      color: var(--text-muted);
      font-size: 0.8rem;
      font-weight: 600;
      border-radius: 9px;
      cursor: pointer;
      transition: all 0.15s;
      white-space: nowrap;
    }
    .pill-btn.active {
      background: var(--card-hover);
      color: var(--text);
      box-shadow: 0 1px 4px rgba(0,0,0,0.4);
    }

    /* ===== PROGRESS BARS ===== */
    .progress-track {
      width: 100%;
      height: 10px;
      background: rgba(255, 255, 255, 0.06);
      border-radius: 999px;
      overflow: hidden;
      margin: 10px 0 8px;
    }
    .progress-fill {
      height: 100%;
      border-radius: 999px;
      transition: width 0.35s ease;
    }
    .fill-emerald { background: linear-gradient(90deg, #059669, #34d399); }
    .fill-cyan { background: linear-gradient(90deg, #0891b2, #22d3ee); }
    .fill-amber { background: linear-gradient(90deg, #d97706, #fbbf24); }
    .fill-rose { background: linear-gradient(90deg, #e11d48, #fb7185); }

    .progress-labels {
      display: flex;
      justify-content: space-between;
      font-size: 0.78rem;
      color: var(--text-muted);
    }
    .progress-labels strong { color: var(--text); }

    /* ===== DAY PILLS (SCHEDULE) ===== */
    .day-pills {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 6px;
      margin-bottom: 14px;
    }
    .day-pill {
      background: var(--card);
      border: 1px solid var(--border);
      color: var(--text-muted);
      border-radius: 12px;
      padding: 10px 2px;
      text-align: center;
      font-size: 0.78rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.15s;
    }
    .day-pill.active {
      background: var(--cyan);
      color: #083344;
      border-color: var(--cyan);
    }

    .schedule-block {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 12px;
      background: rgba(255,255,255,0.025);
      border: 1px solid var(--border);
      border-radius: 12px;
      margin-bottom: 8px;
    }
    .schedule-block.done {
      border-color: rgba(16, 185, 129, 0.35);
      background: rgba(16, 185, 129, 0.06);
    }
    .schedule-time {
      font-size: 0.76rem;
      font-weight: 700;
      color: var(--cyan);
      min-width: 78px;
      font-variant-numeric: tabular-nums;
    }
    .schedule-block.done .schedule-title {
      text-decoration: line-through;
      color: var(--text-muted);
    }

    /* ===== EXERCISE SETS ===== */
    .exercise-card {
      background: rgba(255,255,255,0.025);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 10px;
    }
    .exercise-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
      gap: 8px;
    }
    .set-row {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 8px;
    }
    .set-btn {
      width: 44px;
      height: 36px;
      border-radius: 9px;
      border: 1px solid var(--border-strong);
      background: var(--bg);
      color: var(--text-muted);
      font-size: 0.8rem;
      font-weight: 700;
      cursor: pointer;
    }
    .set-btn.done {
      background: var(--emerald);
      border-color: var(--emerald);
      color: #022c22;
    }

    /* ===== ACCORDION (ROADMAP) ===== */
    .accordion-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      cursor: pointer;
      user-select: none;
    }
    .accordion-body {
      margin-top: 12px;
      padding-top: 12px;
      border-top: 1px solid var(--border);
      display: none;
    }
    .accordion-body.open { display: block; }

    /* ===== SCOREBOARD CONTROLS ===== */
    .stat-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-top: 10px;
      flex-wrap: wrap;
    }
    .big-num {
      font-size: 1.55rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      font-variant-numeric: tabular-nums;
    }
    .stepper {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    /* ===== MINI BAR CHART ===== */
    .weight-chart {
      display: flex;
      align-items: flex-end;
      gap: 6px;
      height: 80px;
      padding: 8px 4px 0;
      margin-top: 10px;
      border-bottom: 1px solid var(--border);
    }
    .chart-bar-wrap {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 4px;
      height: 100%;
      justify-content: flex-end;
    }
    .chart-bar {
      width: 100%;
      max-width: 28px;
      background: linear-gradient(180deg, #22d3ee, #0891b2);
      border-radius: 6px 6px 0 0;
      min-height: 8px;
      transition: height 0.3s;
    }
    .chart-label {
      font-size: 0.65rem;
      color: var(--text-dim);
    }

    /* ===== NETWORK / LOG LISTS ===== */
    .list-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 10px 12px;
      background: rgba(255,255,255,0.025);
      border: 1px solid var(--border);
      border-radius: 10px;
      margin-top: 8px;
      font-size: 0.85rem;
    }

    /* ===== REWARD CARDS ===== */
    .reward-card {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 14px;
      border-radius: 14px;
      border: 1px solid var(--border);
      background: rgba(255,255,255,0.025);
      margin-bottom: 10px;
      cursor: pointer;
    }
    .reward-card.unlocked {
      border-color: rgba(245, 158, 11, 0.5);
      background: rgba(245, 158, 11, 0.08);
    }
    .reward-icon {
      font-size: 1.6rem;
      width: 44px;
      height: 44px;
      border-radius: 12px;
      background: rgba(255,255,255,0.05);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    /* ===== BOTTOM NAV ===== */
    .bottom-nav {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      z-index: 50;
      background: rgba(11, 15, 23, 0.92);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border-top: 1px solid var(--border);
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      padding: 8px 6px calc(8px + var(--safe-bottom));
    }
    .nav-btn {
      background: none;
      border: none;
      color: var(--text-dim);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 4px;
      font-size: 0.68rem;
      font-weight: 600;
      padding: 6px 2px;
      cursor: pointer;
      transition: color 0.15s;
    }
    .nav-btn svg {
      width: 22px;
      height: 22px;
      stroke: currentColor;
      stroke-width: 1.8;
      fill: none;
    }
    .nav-btn.active {
      color: var(--cyan);
    }

    /* ===== MODAL ===== */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 100;
      background: rgba(0, 0, 0, 0.72);
      backdrop-filter: blur(6px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      width: 100%;
      max-width: 440px;
      background: var(--bg-elevated);
      border: 1px solid var(--border-strong);
      border-radius: 18px;
      padding: 18px;
      max-height: 85vh;
      overflow-y: auto;
    }
    .modal-title {
      font-size: 1.05rem;
      font-weight: 700;
      margin-bottom: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .form-group { margin-bottom: 12px; }
    .form-group label {
      display: block;
      font-size: 0.78rem;
      color: var(--text-muted);
      margin-bottom: 5px;
      font-weight: 600;
    }

    /* ===== TOAST ===== */
    .toast {
      position: fixed;
      top: calc(74px + var(--safe-top));
      left: 50%;
      transform: translateX(-50%) translateY(-10px);
      background: #1e293b;
      color: var(--text);
      border: 1px solid var(--border-strong);
      padding: 9px 16px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
      z-index: 120;
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s ease;
      box-shadow: 0 8px 24px rgba(0,0,0,0.4);
      white-space: nowrap;
    }
    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    .row-flex {
      display: flex;
      gap: 8px;
      align-items: center;
    }
    .mt-2 { margin-top: 8px; }
    .mt-3 { margin-top: 12px; }
    .text-muted { color: var(--text-muted); font-size: 0.8rem; }
  </style>
</head>
<body>

  <!-- ===== HEADER ===== -->
  <header class="app-header">
    <div class="header-left">
      <h1>⚡ 2027 Command Center</h1>
      <p id="liveDate">Loading date...</p>
    </div>
    <button class="icon-btn" id="openSettingsBtn" aria-label="Backup & Settings" title="Backup & Settings">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <circle cx="12" cy="12" r="3"></circle>
        <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9c.26.604.852.997 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"></path>
      </svg>
    </button>
  </header>

  <main class="container">

    <!-- ==================== TAB 1: TODAY ==================== -->
    <section id="tab-today" class="tab-panel active">
      <div class="card hero-card">
        <div class="hero-info">
          <h2 id="greetingText">Hey, Wallace</h2>
          <p id="birthdayCountdown">Lock in today — build the life you want.</p>
          <div class="hero-stats">
            <div class="mini-stat">🥶 Showers: <strong id="heroColdCount">120</strong></div>
            <div class="mini-stat">🔥 Streak: <strong id="heroDayStreak">0d</strong></div>
          </div>
        </div>
        <div class="ring-wrap">
          <svg viewBox="0 0 80 80">
            <circle cx="40" cy="40" r="34" fill="none" stroke="rgba(255,255,255,0.08)" stroke-width="7"></circle>
            <circle id="progressRingCircle" cx="40" cy="40" r="34" fill="none" stroke="#10b981" stroke-width="7" stroke-linecap="round" stroke-dasharray="213.6" stroke-dashoffset="213.6"></circle>
          </svg>
          <div class="ring-text">
            <div id="ringPct">0%</div>
            <span>Today</span>
          </div>
        </div>
      </div>

      <!-- Daily Non-Negotiables -->
      <div class="card">
        <div class="card-header">
          <div>
            <div class="card-title">Daily Non-Negotiables</div>
            <div class="card-subtitle">Auto-resets every new day • History saved</div>
          </div>
          <span class="badge badge-emerald" id="dailyCountBadge">0 / 6</span>
        </div>
        <div class="checklist" id="dailyChecklist"></div>
      </div>

      <!-- Deep Work Timer -->
      <div class="card">
        <div class="card-header">
          <div class="card-title">⏱️ Deep Work Focus Timer</div>
          <div class="pill-group">
            <button class="pill-btn active" data-timer-min="60" id="timer60Btn">60m</button>
            <button class="pill-btn" data-timer-min="120" id="timer120Btn">120m</button>
          </div>
        </div>
        <div class="timer-display" id="timerDisplay">60:00</div>
        <div class="timer-hint">⚠️ Hard cutoff — don't burn out coding at 2 a.m.</div>
        <div class="timer-controls">
          <button class="btn btn-cyan" id="timerStartBtn">Start</button>
          <button class="btn" id="timerPauseBtn">Pause</button>
          <button class="btn" id="timerResetBtn">Reset</button>
        </div>
      </div>

      <!-- Daily Notes -->
      <div class="card">
        <div class="card-header">
          <div class="card-title">📝 Daily Notes / Quick Log</div>
          <span class="badge badge-cyan">Auto-saved</span>
        </div>
        <textarea id="dailyNoteInput" placeholder="Wins today, outreach notes, Kinetic bugs, or thoughts..."></textarea>
      </div>
    </section>

    <!-- ==================== TAB 2: SCHEDULE ==================== -->
    <section id="tab-schedule" class="tab-panel">
      <div class="day-pills" id="dayPills"></div>

      <div class="card">
        <div class="card-header">
          <div>
            <div class="card-title" id="selectedDayTitle">Monday Schedule</div>
            <div class="card-subtitle" id="selectedDaySubtitle">King's Christian College + Deep Work</div>
          </div>
          <button class="btn btn-sm btn-cyan" id="openAddBlockBtn">+ Block</button>
        </div>
        <div id="scheduleList"></div>
      </div>
    </section>

    <!-- ==================== TAB 3: BODY ==================== -->
    <section id="tab-body" class="tab-panel">
      <!-- Weight Gain Card -->
      <div class="card">
        <div class="card-header">
          <div>
            <div class="card-title">⚖️ Weight Gain Tracker</div>
            <div class="card-subtitle">60kg start → 72–75kg target (80kg stretch)</div>
          </div>
          <span class="badge badge-cyan" id="currentWeightBadge">60.0 kg</span>
        </div>
        <div class="progress-track">
          <div class="progress-fill fill-cyan" id="weightProgressBar" style="width: 0%;"></div>
        </div>
        <div class="progress-labels">
          <span>Start: <strong>60kg</strong></span>
          <span id="weightToGoText"><strong>15.0kg</strong> to 75kg</span>
          <span>Goal: <strong>75kg</strong></span>
        </div>
        <div class="row-flex mt-3">
          <input type="number" step="0.1" id="weightInput" placeholder="Log weight (kg)" />
          <button class="btn btn-cyan" id="logWeightBtn" style="flex-shrink:0;">Log</button>
        </div>
        <div class="weight-chart" id="weightChart"></div>
        <div id="weightHistoryList" class="mt-2"></div>
      </div>

      <!-- Daily Calorie/Protein Toggle -->
      <div class="card">
        <div class="check-item" id="bodyCalorieToggle">
          <div class="checkbox">
            <svg viewBox="0 0 24 24" fill="none"><polyline points="20 6 9 17 4 12"></polyline></svg>
          </div>
          <div class="check-content">
            <div class="check-title">Daily Calorie Surplus & Protein Hit</div>
            <div class="check-sub">Eat above maintenance every day to build lean muscle at home</div>
          </div>
        </div>
      </div>

      <!-- 4-Day Home Calisthenics Split -->
      <div class="card">
        <div class="card-header">
          <div>
            <div class="card-title">💪 Home Calisthenics Split</div>
            <div class="card-subtitle">No gym needed • Tap sets to check off</div>
          </div>
          <button class="btn btn-sm" id="resetWorkoutSetsBtn">Reset Sets</button>
        </div>
        <div class="pill-group" id="splitPills" style="margin-bottom: 12px; overflow-x:auto;"></div>
        <div id="exerciseList"></div>
      </div>

      <!-- Height & Sleep -->
      <div class="card">
        <div class="card-header">
          <div class="card-title">📏 Height & Sleep Log</div>
          <span class="badge badge-amber">183cm → 190cm stretch</span>
        </div>
        <div class="row-flex">
          <input type="number" step="0.5" id="heightInput" placeholder="Height (cm)" />
          <input type="number" step="0.5" id="sleepInput" placeholder="Sleep hrs" />
          <button class="btn btn-sm btn-primary" id="saveHeightSleepBtn" style="flex-shrink:0;">Save</button>
        </div>
        <p class="text-muted mt-2" id="heightSleepSummary">Current: 183cm • Last sleep logged: 8 hrs</p>
      </div>
    </section>

    <!-- ==================== TAB 4: SCOREBOARD ==================== -->
    <section id="tab-scoreboard" class="tab-panel">
      <!-- 1. Savings & Car Fund -->
      <div class="card">
        <div class="card-header">
          <div>
            <div class="card-title">🚗 Savings & Car Fund</div>
            <div class="card-subtitle">Buy P-plate car (~$8k–$9k) Apr 2027 • Keep $2k–$3k buffer</div>
          </div>
          <span class="badge badge-emerald" id="savingsPctBadge">100%</span>
        </div>
        <div class="stat-row">
          <div class="big-num" id="savingsVal">$11,000</div>
          <div class="stepper">
            <button class="btn btn-sm" data-score="savings" data-delta="-500">-$500</button>
            <button class="btn btn-sm btn-primary" data-score="savings" data-delta="500">+$500</button>
          </div>
        </div>
        <div class="progress-track">
          <div class="progress-fill fill-emerald" id="savingsBar" style="width:100%;"></div>
        </div>
        <div class="progress-labels">
          <span>AUD Saved</span>
          <span>Target: <strong>$11,000+</strong></span>
        </div>
      </div>

      <!-- 2. Different Media Monthly Revenue -->
      <div class="card">
        <div class="card-header">
          <div>
            <div class="card-title">💰 Different Media (Monthly Rev)</div>
            <div class="card-subtitle">Priority #1: $5k/mo → Stretch: $10k/mo</div>
          </div>
          <span class="badge badge-amber" id="revBadge">$0 / $5k</span>
        </div>
        <div class="stat-row">
          <div class="big-num" id="revVal">$0</div>
          <div class="stepper">
            <button class="btn btn-sm" data-score="revenue" data-delta="-250">-$250</button>
            <button class="btn btn-sm btn-amber" data-score="revenue" data-delta="500">+$500</button>
          </div>
        </div>
        <div class="progress-track">
          <div class="progress-fill fill-amber" id="revBar" style="width:0%;"></div>
        </div>
        <div class="progress-labels">
          <span>$0</span>
          <span>Milestone: <strong>$5,000</strong></span>
          <span>Stretch: <strong>$10,000</strong></span>
        </div>
      </div>

      <!-- 3. Kinetic App Downloads -->
      <div class="card">
        <div class="card-header">
          <div>
            <div class="card-title">📱 Kinetic App Downloads</div>
            <div class="card-subtitle">Rule: No second app until 10,000 downloads</div>
          </div>
          <span class="badge badge-cyan" id="kineticBadge">0%</span>
        </div>
        <div class="stat-row">
          <div class="big-num" id="kineticVal">0</div>
          <div class="stepper">
            <button class="btn btn-sm" data-score="kinetic" data-delta="-50">-50</button>
            <button class="btn btn-sm btn-cyan" data-score="kinetic" data-delta="100">+100</button>
            <button class="btn btn-sm" data-score="kinetic" data-delta="500">+500</button>
          </div>
        </div>
        <div class="progress-track">
          <div class="progress-fill fill-cyan" id="kineticBar" style="width:0%;"></div>
        </div>
        <div class="progress-labels">
          <span>0</span>
          <span>Goal: <strong>10,000 downloads</strong></span>
        </div>
        <div class="checklist mt-3">
          <div class="check-item" id="kineticV2Toggle">
            <div class="checkbox"><svg viewBox="0 0 24 24" fill="none"><polyline points="20 6 9 17 4 12"></polyline></svg></div>
            <div class="check-content"><div class="check-title">Kinetic V2 Live</div><div class="check-sub">Peer accountability/messaging + mini-game</div></div>
          </div>
          <div class="check-item" id="kineticAndroidToggle">
            <div class="checkbox"><svg viewBox="0 0 24 24" fill="none"><polyline points="20 6 9 17 4 12"></polyline></svg></div>
            <div class="check-content"><div class="check-title">Android Release Live</div><div class="check-sub">Published on Google Play Store</div></div>
          </div>
        </div>
      </div>

      <!-- 4. TikTok Followers -->
      <div class="card">
        <div class="card-header">
          <div>
            <div class="card-title">🎬 TikTok Followers</div>
            <div class="card-subtitle">Mid-year: 1,000 → Dec 2027: 10,000</div>
          </div>
          <span class="badge badge-rose" id="tiktokBadge">0 / 10k</span>
        </div>
        <div class="stat-row">
          <div class="big-num" id="tiktokVal">0</div>
          <div class="stepper">
            <button class="btn btn-sm" data-score="tiktok" data-delta="-10">-10</button>
            <button class="btn btn-sm btn-primary" data-score="tiktok" data-delta="25">+25</button>
            <button class="btn btn-sm" data-score="tiktok" data-delta="100">+100</button>
          </div>
        </div>
        <div class="progress-track">
          <div class="progress-fill fill-rose" id="tiktokBar" style="width:0%;"></div>
        </div>
        <div class="progress-labels">
          <span>0</span>
          <span>Q2: <strong>1,000</strong></span>
          <span>Q4: <strong>10,000</strong></span>
        </div>
      </div>

      <!-- 5. Founder / Dev Networking -->
      <div class="card">
        <div class="card-header">
          <div>
            <div class="card-title">🤝 Founder / Dev Networking</div>
            <div class="card-subtitle">Goal: 3–5 real connections</div>
          </div>
          <span class="badge badge-emerald" id="networkCountBadge">0 / 5</span>
        </div>
        <div class="row-flex">
          <input type="text" id="networkNameInput" placeholder="Name / @handle" />
          <input type="text" id="networkNoteInput" placeholder="What they build" />
          <button class="btn btn-sm btn-primary" id="addNetworkBtn" style="flex-shrink:0;">Add</button>
        </div>
        <div id="networkList"></div>
      </div>
    </section>

    <!-- ==================== TAB 5: ROADMAP ==================== -->
    <section id="tab-roadmap" class="tab-panel">
      <!-- Cold Shower Lifetime Counter -->
      <div class="card hero-card">
        <div>
          <div class="card-title">🥶 Lifetime Cold Showers</div>
          <p class="card-subtitle" style="margin-top:4px;">No streak guilt — only total reps done.</p>
          <div class="big-num mt-2" id="roadmapColdTotal">120</div>
        </div>
        <div class="stepper">
          <button class="btn btn-sm" id="coldMinusBtn">-1</button>
          <button class="btn btn-cyan" id="coldPlusBtn">+1 Shower</button>
        </div>
      </div>

      <!-- Q1-Q4 Accordions -->
      <div id="roadmapAccordions"></div>

      <!-- Personal Rewards -->
      <div class="card">
        <div class="card-header">
          <div>
            <div class="card-title">🏆 Personal Rewards (Earned Only)</div>
            <div class="card-subtitle">Tap to mark unlocked</div>
          </div>
        </div>
        <div id="rewardsList"></div>
      </div>
    </section>

  </main>

  <!-- ===== BOTTOM NAVIGATION ===== -->
  <nav class="bottom-nav">
    <button class="nav-btn active" data-tab="today">
      <svg viewBox="0 0 24 24"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"></path><polyline points="9 22 9 12 15 12 15 22"></polyline></svg>
      Today
    </button>
    <button class="nav-btn" data-tab="schedule">
      <svg viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect><line x1="16" y1="2" x2="16" y2="6"></line><line x1="8" y1="2" x2="8" y2="6"></line><line x1="3" y1="10" x2="21" y2="10"></line></svg>
      Schedule
    </button>
    <button class="nav-btn" data-tab="body">
      <svg viewBox="0 0 24 24"><path d="M6.5 6.5l11 11"></path><path d="M21 21l-1-1"></path><path d="M3 3l1 1"></path><path d="M18 22l4-4"></path><path d="M2 6l4-4"></path><path d="M3 10l7-7"></path><path d="M14 21l7-7"></path></svg>
      Body
    </button>
    <button class="nav-btn" data-tab="scoreboard">
      <svg viewBox="0 0 24 24"><line x1="18" y1="20" x2="18" y2="10"></line><line x1="12" y1="20" x2="12" y2="4"></line><line x1="6" y1="20" x2="6" y2="14"></line></svg>
      Scoreboard
    </button>
    <button class="nav-btn" data-tab="roadmap">
      <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"></circle><polygon points="16.24 7.76 14.12 14.12 7.76 16.24 9.88 9.88 16.24 7.76"></polygon></svg>
      Roadmap
    </button>
  </nav>

  <!-- ===== SETTINGS / BACKUP MODAL ===== -->
  <div class="modal-backdrop" id="settingsModal">
    <div class="modal">
      <div class="modal-title">
        <span>Backup & Data</span>
        <button class="icon-btn" id="closeSettingsBtn" style="width:32px;height:32px;">✕</button>
      </div>
      <p class="text-muted">All data auto-saves on this iPhone using localStorage. Export a JSON backup anytime to move or protect your progress.</p>
      <div class="form-group mt-3">
        <button class="btn btn-cyan" id="exportJsonBtn" style="width:100%;">Copy JSON Backup to Clipboard</button>
      </div>
      <div class="form-group">
        <label for="importJsonTextarea">Paste JSON Backup to Restore</label>
        <textarea id="importJsonTextarea" placeholder='{"coldShowers":120,...}'></textarea>
      </div>
      <div class="row-flex">
        <button class="btn btn-primary" id="importJsonBtn" style="flex:1;">Import Data</button>
        <button class="btn btn-danger" id="resetAllDataBtn">Reset</button>
      </div>
    </div>
  </div>

  <!-- ===== ADD/EDIT SCHEDULE BLOCK MODAL ===== -->
  <div class="modal-backdrop" id="blockModal">
    <div class="modal">
      <div class="modal-title">
        <span id="blockModalTitle">Add Schedule Block</span>
        <button class="icon-btn" id="closeBlockModalBtn" style="width:32px;height:32px;">✕</button>
      </div>
      <div class="form-group">
        <label for="blockTimeInput">Time Range (e.g. 19:00–20:30)</label>
        <input type="text" id="blockTimeInput" placeholder="19:00–20:30" />
      </div>
      <div class="form-group">
        <label for="blockTitleInput">Task / Block Title</label>
        <input type="text" id="blockTitleInput" placeholder="Different Media Outreach" />
      </div>
      <div class="row-flex">
        <button class="btn btn-primary" id="saveBlockBtn" style="flex:1;">Save Block</button>
        <button class="btn btn-danger" id="deleteBlockBtn" style="display:none;">Delete</button>
      </div>
    </div>
  </div>

  <!-- ===== TOAST ===== -->
  <div class="toast" id="toast">Saved</div>

  <script>
    (function () {
      "use strict";

      const STORAGE_KEY = "wallace_2027_command_center_v1";
      const DAYS = ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"];
      const DAY_NAMES = { Mon: "Monday", Tue: "Tuesday", Wed: "Wednesday", Thu: "Thursday", Fri: "Friday", Sat: "Saturday", Sun: "Sunday" };

      function getTodayKey() {
        const d = new Date();
        return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
      }

      function getDefaultState() {
        const today = getTodayKey();
        return {
          lastActiveDate: today,
          coldShowers: 120,
          dayStreak: 0,
          daily: {
            school: false,
            deepWork: false,
            coldShower: false,
            workout: false,
            tiktok: false,
            calories: false
          },
          dailyNotes: {},
          schedule: {
            Mon: [
              { id: "m1", time: "08:30–15:10", title: "King's Christian College (Aim 80%+ homework done)", done: false },
              { id: "m2", time: "15:45–16:30", title: "Afternoon Reset + Home Workout (Push)", done: false },
              { id: "m3", time: "18:30–20:30", title: "Deep Work: Different Media outreach & clients", done: false }
            ],
            Tue: [
              { id: "t1", time: "08:30–15:10", title: "King's Christian College (Aim 80%+ homework done)", done: false },
              { id: "t2", time: "15:45–16:30", title: "Afternoon Reset + Home Workout (Pull)", done: false },
              { id: "t3", time: "18:30–20:30", title: "Deep Work: Kinetic V2 coding", done: false }
            ],
            Wed: [
              { id: "w1", time: "08:30–15:10", title: "King's Christian College (Aim 80%+ homework done)", done: false },
              { id: "w2", time: "15:45–16:30", title: "Afternoon Reset + Rest / Mobility", done: false },
              { id: "w3", time: "18:30–20:30", title: "Deep Work: Different Media outreach & clients", done: false }
            ],
            Thu: [
              { id: "th1", time: "08:30–15:10", title: "King's Christian College (Aim 80%+ homework done)", done: false },
              { id: "th2", time: "15:45–16:30", title: "Afternoon Reset + Home Workout (Legs & Core)", done: false },
              { id: "th3", time: "18:30–20:30", title: "Deep Work: Kinetic V2 coding", done: false }
            ],
            Fri: [
              { id: "f1", time: "08:30–15:10", title: "King's Christian College (Aim 80%+ homework done)", done: false },
              { id: "f2", time: "15:45–16:30", title: "Afternoon Reset + Home Workout (Full Body)", done: false },
              { id: "f3", time: "18:30–20:30", title: "Deep Work: Different Media follow-ups & TikTok", done: false }
            ],
            Sat: [
              { id: "s1", time: "09:00–12:00", title: "Batch Cold-Calling with Xander (Target 100 calls)", done: false },
              { id: "s2", time: "13:30–15:30", title: "TikTok Filming & Editing (3 hooks)", done: false },
              { id: "s3", time: "16:00–17:30", title: "Kinetic V2 Sprint / Polish", done: false }
            ],
            Sun: [
              { id: "su1", time: "10:00–12:00", title: "Batch Outreach & Agency Prep with Xander", done: false },
              { id: "su2", time: "16:00–17:00", title: "Weekly Review & Plan Next Week", done: false }
            ]
          },
          body: {
            currentWeight: 60.0,
            weightHistory: [{ date: today, weight: 60.0 }],
            height: 183,
            sleep: 8,
            activeSplit: "Push",
            splits: {
              Push: [
                { name: "Push-up Variations (Standard/Diamond)", target: "3×12–15", sets: [false, false, false] },
                { name: "Chair / Parallel Dips", target: "3×10–12", sets: [false, false, false] },
                { name: "Pike Push-ups", target: "3×8–10", sets: [false, false, false] },
                { name: "Plank Hold", target: "3×60s", sets: [false, false, false] }
              ],
              Pull: [
                { name: "Pull-ups / Inverted Rows", target: "3×6–10", sets: [false, false, false] },
                { name: "Wide-Grip Rows (Table/Bar)", target: "3×10–12", sets: [false, false, false] },
                { name: "Superman Holds", target: "3×30s", sets: [false, false, false] },
                { name: "Dead Hang / Grip Hold", target: "2×45s", sets: [false, false] }
              ],
              "Legs & Core": [
                { name: "Bulgarian Split Squats", target: "3×10/leg", sets: [false, false, false] },
                { name: "Tempo Bodyweight Squats", target: "3×15–20", sets: [false, false, false] },
                { name: "Hanging / Floor Leg Raises", target: "3×12", sets: [false, false, false] },
                { name: "Side Plank", target: "2×40s/side", sets: [false, false] }
              ],
              "Full Body": [
                { name: "Burpees / Explosives", target: "3×10", sets: [false, false, false] },
                { name: "Push-ups", target: "3×12", sets: [false, false, false] },
                { name: "Inverted Rows / Pull-ups", target: "3×8", sets: [false, false, false] },
                { name: "Lunges", target: "3×12/leg", sets: [false, false, false] }
              ]
            }
          },
          scoreboard: {
            savings: 11000,
            revenue: 0,
            kineticDownloads: 0,
            kineticV2Live: false,
            kineticAndroidLive: false,
            tiktokFollowers: 0,
            network: []
          },
          roadmap: [
            {
              quarter: "Q1 (Jan–Mar): Systems & First Cash",
              open: true,
              items: [
                { id: "q1_1", text: "Dial in King's 80% homework system (protect night hours)", done: false },
                { id: "q1_2", text: "Different Media hitting $2k–$3k/mo", done: false },
                { id: "q1_3", text: "Kinetic V1 polish & lock down V2 feature spec", done: false },
                { id: "q1_4", text: "Test 3 TikTok hooks/week (break past 100 views)", done: false }
              ]
            },
            {
              quarter: "Q2 (Apr–Jun): P-Plates & $5k Month",
              open: false,
              items: [
                { id: "q2_1", text: "Turn 17 (April 27), get QLD P-plates & buy car (keep buffer)", done: false },
                { id: "q2_2", text: "Hit first $5,000 month with Different Media", done: false },
                { id: "q2_3", text: "Start coding Kinetic V2 on weeknights", done: false },
                { id: "q2_4", text: "Hit 1,000 TikTok followers", done: false }
              ]
            },
            {
              quarter: "Q3 (Jul–Sep): Kinetic V2 & Scaling",
              open: false,
              items: [
                { id: "q3_1", text: "Launch Kinetic V2 + Android release live", done: false },
                { id: "q3_2", text: "Push Kinetic past 5,000+ downloads", done: false },
                { id: "q3_3", text: "Push Different Media toward $10,000/mo", done: false },
                { id: "q3_4", text: "Body check-in: ~68–70kg lean muscle", done: false }
              ]
            },
            {
              quarter: "Q4 (Oct–Dec): The Payoff",
              open: false,
              items: [
                { id: "q4_1", text: "Cross 10,000 Kinetic downloads", done: false },
                { id: "q4_2", text: "Push toward 10,000 TikTok followers", done: false },
                { id: "q4_3", text: "Review financial independence & net income for 2028", done: false }
              ]
            }
          ],
          rewards: [
            { id: "r_parents", icon: "🎁", title: "Parents' Christmas Gift", sub: "Bought with 2027 earned cash (December)", unlocked: false },
            { id: "r_japan", icon: "🇯🇵", title: "Japan Trip / Solo Travel at 17", sub: "Unlocked ONLY after hitting $5k/mo + keeping savings buffer", unlocked: false }
          ]
        };
      }

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return getDefaultState();
          const parsed = JSON.parse(raw);
          // Merge safely with defaults in case of missing keys
          const def = getDefaultState();
          return Object.assign({}, def, parsed, {
            daily: Object.assign({}, def.daily, parsed.daily),
            body: Object.assign({}, def.body, parsed.body),
            scoreboard: Object.assign({}, def.scoreboard, parsed.scoreboard)
          });
        } catch (e) {
          return getDefaultState();
        }
      }

      let state = loadState();

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (e) {
          showToast("Storage full — export backup!");
        }
      }

      // Check for new day auto-reset
      const todayKey = getTodayKey();
      if (state.lastActiveDate !== todayKey) {
        const doneCount = Object.values(state.daily).filter(Boolean).length;
        if (doneCount >= 4) {
          state.dayStreak = (state.dayStreak || 0) + 1;
        }
        state.daily = { school: false, deepWork: false, coldShower: false, workout: false, tiktok: false, calories: false };
        state.lastActiveDate = todayKey;
        saveState();
      }

      // UI State
      const jsDayIndex = (new Date().getDay() + 6) % 7; // Mon=0 ... Sun=6
      let selectedDay = DAYS[jsDayIndex];
      let editingBlockId = null;

      // Toast helper
      let toastTimeout;
      function showToast(msg) {
        const t = document.getElementById("toast");
        t.textContent = msg;
        t.classList.add("show");
        clearTimeout(toastTimeout);
        toastTimeout = setTimeout(() => t.classList.remove("show"), 2000);
      }

      // Header Date & Birthday Countdown
      function updateHeader() {
        const now = new Date();
        document.getElementById("liveDate").textContent = now.toLocaleDateString("en-AU", {
          weekday: "short", day: "numeric", month: "short", year: "numeric"
        });
        const bday = new Date(2027, 3, 27); // April 27, 2027
        const diffDays = Math.ceil((bday - now) / (1000 * 60 * 60 * 24));
        const bEl = document.getElementById("birthdayCountdown");
        if (diffDays > 0) {
          bEl.textContent = `${diffDays} days until you turn 17 & P-plates.`;
        } else if (diffDays === 0) {
          bEl.textContent = `Happy 17th Birthday, Wallace! P-plate time!`;
        } else {
          bEl.textContent = `17 • Gold Coast QLD • Execute every day.`;
        }
      }

      // Navigation Tabs
      document.querySelectorAll(".nav-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          document.querySelectorAll(".nav-btn").forEach((b) => b.classList.remove("active"));
          document.querySelectorAll(".tab-panel").forEach((p) => p.classList.remove("active"));
          btn.classList.add("active");
          document.getElementById(`tab-${btn.dataset.tab}`).classList.add("active");
          window.scrollTo({ top: 0, behavior: "smooth" });
        });
      });

      // ===== TAB 1: TODAY =====
      function getTodayWorkoutLabel() {
        const map = { Mon: "Push", Tue: "Pull", Wed: "Rest/Mobility", Thu: "Legs & Core", Fri: "Full Body", Sat: "Optional", Sun: "Rest" };
        return map[DAYS[jsDayIndex]] || "Bodyweight";
      }

      function renderToday() {
        const items = [
          { key: "school", title: "School & Homework (Aim 80%+)", sub: "Protects evening hours & honors parents' investment" },
          { key: "deepWork", title: "1–2 hr Deep Work Block", sub: "Different Media outreach/clients OR Kinetic V2 coding" },
          { key: "coldShower", title: `Cold Shower (Total: ${state.coldShowers})`, sub: "No streak guilt — just stack total reps", isCold: true },
          { key: "workout", title: `Home Workout (${getTodayWorkoutLabel()})`, sub: "No gym needed — bodyweight progression" },
          { key: "tiktok", title: "1 TikTok Idea Drafted or Posted", sub: "Focus on the first 2-second hook" },
          { key: "calories", title: "Calorie Surplus & Protein Hit", sub: "Fuel the climb from 60kg → 75kg" }
        ];

        const container = document.getElementById("dailyChecklist");
        container.innerHTML = "";
        let doneCount = 0;

        items.forEach((item) => {
          const isDone = !!state.daily[item.key];
          if (isDone) doneCount++;
          const el = document.createElement("div");
          el.className = `check-item${isDone ? " done" : ""}`;
          el.innerHTML = `
            <div class="checkbox">
              <svg viewBox="0 0 24 24" fill="none"><polyline points="20 6 9 17 4 12"></polyline></svg>
            </div>
            <div class="check-content">
              <div class="check-title">${item.title}</div>
              <div class="check-sub">${item.sub}</div>
            </div>
            ${item.isCold ? `<button class="quick-action-btn" data-cold-add="1">+1</button>` : ""}
          `;
          el.addEventListener("click", (e) => {
            if (e.target.closest("[data-cold-add]")) {
              state.coldShowers++;
              state.daily.coldShower = true;
              saveState();
              renderToday();
              renderRoadmapCold();
              showToast(`Cold shower #${state.coldShowers} logged!`);
              return;
            }
            state.daily[item.key] = !state.daily[item.key];
            if (item.isCold && state.daily.coldShower) {
              state.coldShowers++;
              showToast(`Cold shower #${state.coldShowers} logged!`);
            }
            saveState();
            renderToday();
            renderBody();
            renderRoadmapCold();
          });
          container.appendChild(el);
        });

        const pct = Math.round((doneCount / items.length) * 100);
        document.getElementById("dailyCountBadge").textContent = `${doneCount} / ${items.length}`;
        document.getElementById("ringPct").textContent = `${pct}%`;
        const circumference = 213.6;
        document.getElementById("progressRingCircle").style.strokeDashoffset = circumference - (pct / 100) * circumference;
        document.getElementById("heroColdCount").textContent = state.coldShowers;
        document.getElementById("heroDayStreak").textContent = `${state.dayStreak || 0}d`;

        const noteEl = document.getElementById("dailyNoteInput");
        noteEl.value = state.dailyNotes[todayKey] || "";
      }

      document.getElementById("dailyNoteInput").addEventListener("input", (e) => {
        state.dailyNotes[todayKey] = e.target.value;
        saveState();
      });

      // Focus Timer
      let timerDurationSec = 60 * 60;
      let timerRemainingSec = 60 * 60;
      let timerInterval = null;

      function updateTimerDisplay() {
        const m = Math.floor(timerRemainingSec / 60);
        const s = timerRemainingSec % 60;
        document.getElementById("timerDisplay").textContent = `${String(m).padStart(2, "0")}:${String(s).padStart(2, "0")}`;
      }

      document.getElementById("timer60Btn").addEventListener("click", () => {
        clearInterval(timerInterval); timerInterval = null;
        timerDurationSec = 60 * 60; timerRemainingSec = timerDurationSec;
        document.getElementById("timer60Btn").classList.add("active");
        document.getElementById("timer120Btn").classList.remove("active");
        updateTimerDisplay();
      });
      document.getElementById("timer120Btn").addEventListener("click", () => {
        clearInterval(timerInterval); timerInterval = null;
        timerDurationSec = 120 * 60; timerRemainingSec = timerDurationSec;
        document.getElementById("timer120Btn").classList.add("active");
        document.getElementById("timer60Btn").classList.remove("active");
        updateTimerDisplay();
      });
      document.getElementById("timerStartBtn").addEventListener("click", () => {
        if (timerInterval) return;
        timerInterval = setInterval(() => {
          if (timerRemainingSec > 0) {
            timerRemainingSec--;
            updateTimerDisplay();
          } else {
            clearInterval(timerInterval);
            timerInterval = null;
            showToast("Deep Work block complete! Wrap up.");
          }
        }, 1000);
        showToast("Timer started — stay locked in.");
      });
      document.getElementById("timerPauseBtn").addEventListener("click", () => {
        clearInterval(timerInterval);
        timerInterval = null;
      });
      document.getElementById("timerResetBtn").addEventListener("click", () => {
        clearInterval(timerInterval);
        timerInterval = null;
        timerRemainingSec = timerDurationSec;
        updateTimerDisplay();
      });

      // ===== TAB 2: SCHEDULE =====
      function renderSchedule() {
        const pillsEl = document.getElementById("dayPills");
        pillsEl.innerHTML = "";
        DAYS.forEach((d) => {
          const btn = document.createElement("button");
          btn.className = `day-pill${d === selectedDay ? " active" : ""}`;
          btn.textContent = d;
          btn.addEventListener("click", () => {
            selectedDay = d;
            renderSchedule();
          });
          pillsEl.appendChild(btn);
        });

        document.getElementById("selectedDayTitle").textContent = `${DAY_NAMES[selectedDay]} Schedule`;
        document.getElementById("selectedDaySubtitle").textContent =
          (selectedDay === "Sat" || selectedDay === "Sun")
            ? "Weekend Outreach & Growth with Xander"
            : "King's Christian College + Evening Deep Work";

        const listEl = document.getElementById("scheduleList");
        listEl.innerHTML = "";
        const blocks = state.schedule[selectedDay] || [];

        if (!blocks.length) {
          listEl.innerHTML = `<p class="text-muted">No blocks scheduled. Tap "+ Block" to add one.</p>`;
          return;
        }

        blocks.forEach((blk) => {
          const row = document.createElement("div");
          row.className = `schedule-block${blk.done ? " done" : ""}`;
          row.innerHTML = `
            <div class="checkbox" data-toggle-blk="${blk.id}" style="cursor:pointer;">
              <svg viewBox="0 0 24 24" fill="none"><polyline points="20 6 9 17 4 12"></polyline></svg>
            </div>
            <div style="flex:1;min-width:0;cursor:pointer;" data-edit-blk="${blk.id}">
              <div class="schedule-time">${blk.time}</div>
              <div class="schedule-title" style="font-size:0.9rem;font-weight:600;">${blk.title}</div>
            </div>
          `;
          row.querySelector(`[data-toggle-blk]`).addEventListener("click", () => {
            blk.done = !blk.done;
            saveState();
            renderSchedule();
          });
          row.querySelector(`[data-edit-blk]`).addEventListener("click", () => {
            openBlockModal(blk);
          });
          listEl.appendChild(row);
        });
      }

      const blockModal = document.getElementById("blockModal");
      function openBlockModal(blk = null) {
        editingBlockId = blk ? blk.id : null;
        document.getElementById("blockModalTitle").textContent = blk ? "Edit Schedule Block" : `Add Block (${selectedDay})`;
        document.getElementById("blockTimeInput").value = blk ? blk.time : "";
        document.getElementById("blockTitleInput").value = blk ? blk.title : "";
        document.getElementById("deleteBlockBtn").style.display = blk ? "inline-flex" : "none";
        blockModal.classList.add("open");
      }

      document.getElementById("openAddBlockBtn").addEventListener("click", () => openBlockModal(null));
      document.getElementById("closeBlockModalBtn").addEventListener("click", () => blockModal.classList.remove("open"));
      document.getElementById("saveBlockBtn").addEventListener("click", () => {
        const time = document.getElementById("blockTimeInput").value.trim() || "TBD";
        const title = document.getElementById("blockTitleInput").value.trim();
        if (!title) return showToast("Enter a block title");
        const arr = state.schedule[selectedDay];
        if (editingBlockId) {
          const target = arr.find((b) => b.id === editingBlockId);
          if (target) { target.time = time; target.title = title; }
        } else {
          arr.push({ id: `blk_${Date.now()}`, time, title, done: false });
        }
        saveState();
        blockModal.classList.remove("open");
        renderSchedule();
        showToast("Schedule updated");
      });
      document.getElementById("deleteBlockBtn").addEventListener("click", () => {
        state.schedule[selectedDay] = state.schedule[selectedDay].filter((b) => b.id !== editingBlockId);
        saveState();
        blockModal.classList.remove("open");
        renderSchedule();
        showToast("Block deleted");
      });

      // ===== TAB 3: BODY =====
      function renderBody() {
        const w = Number(state.body.currentWeight) || 60;
        const pct = Math.max(0, Math.min(100, ((w - 60) / (75 - 60)) * 100));
        document.getElementById("currentWeightBadge").textContent = `${w.toFixed(1)} kg`;
        document.getElementById("weightProgressBar").style.width = `${pct}%`;
        const toGo = Math.max(0, 75 - w);
        document.getElementById("weightToGoText").innerHTML = toGo > 0
          ? `<strong>${toGo.toFixed(1)}kg</strong> to 75kg`
          : `<strong>75kg Goal Hit!</strong>`;

        // Chart (last 7 entries)
        const chartEl = document.getElementById("weightChart");
        const hist = state.body.weightHistory.slice(-7);
        chartEl.innerHTML = "";
        hist.forEach((entry) => {
          const hPct = Math.max(12, Math.min(100, ((entry.weight - 55) / (82 - 55)) * 100));
          const wrap = document.createElement("div");
          wrap.className = "chart-bar-wrap";
          wrap.innerHTML = `
            <div class="chart-bar" style="height:${hPct}%;" title="${entry.weight}kg on ${entry.date}"></div>
            <div class="chart-label">${entry.weight}</div>
          `;
          chartEl.appendChild(wrap);
        });

        // Recent list
        const hList = document.getElementById("weightHistoryList");
        hList.innerHTML = "";
        state.body.weightHistory.slice(-4).reverse().forEach((e) => {
          const row = document.createElement("div");
          row.className = "list-item";
          row.innerHTML = `<span>${e.date}</span><strong>${e.weight.toFixed(1)} kg</strong>`;
          hList.appendChild(row);
        });

        // Calorie toggle
        const calEl = document.getElementById("bodyCalorieToggle");
        calEl.classList.toggle("done", !!state.daily.calories);

        // Splits
        const splitPills = document.getElementById("splitPills");
        splitPills.innerHTML = "";
        Object.keys(state.body.splits).forEach((splitName) => {
          const btn = document.createElement("button");
          btn.className = `pill-btn${state.body.activeSplit === splitName ? " active" : ""}`;
          btn.textContent = splitName;
          btn.addEventListener("click", () => {
            state.body.activeSplit = splitName;
            saveState();
            renderBody();
          });
          splitPills.appendChild(btn);
        });

        const exList = document.getElementById("exerciseList");
        exList.innerHTML = "";
        const exercises = state.body.splits[state.body.activeSplit] || [];
        exercises.forEach((ex, exIdx) => {
          const card = document.createElement("div");
          card.className = "exercise-card";
          const setsHtml = ex.sets.map((s, sIdx) =>
            `<button class="set-btn${s ? " done" : ""}" data-ex="${exIdx}" data-set="${sIdx}">S${sIdx + 1}</button>`
          ).join("");
          card.innerHTML = `
            <div class="exercise-top">
              <strong style="font-size:0.9rem;">${ex.name}</strong>
              <span class="badge badge-cyan">${ex.target}</span>
            </div>
            <div class="set-row">${setsHtml}</div>
          `;
          card.querySelectorAll(".set-btn").forEach((btn) => {
            btn.addEventListener("click", () => {
              const i = Number(btn.dataset.ex);
              const j = Number(btn.dataset.set);
              exercises[i].sets[j] = !exercises[i].sets[j];
              saveState();
              renderBody();
            });
          });
          exList.appendChild(card);
        });

        document.getElementById("heightSleepSummary").textContent =
          `Current: ${state.body.height}cm • Last sleep logged: ${state.body.sleep} hrs`;
      }

      document.getElementById("logWeightBtn").addEventListener("click", () => {
        const val = parseFloat(document.getElementById("weightInput").value);
        if (isNaN(val) || val < 30 || val > 200) return showToast("Enter valid kg");
        state.body.currentWeight = val;
        state.body.weightHistory.push({ date: getTodayKey(), weight: val });
        document.getElementById("weightInput").value = "";
        saveState();
        renderBody();
        showToast(`Logged ${val.toFixed(1)} kg`);
      });

      document.getElementById("bodyCalorieToggle").addEventListener("click", () => {
        state.daily.calories = !state.daily.calories;
        saveState();
        renderBody();
        renderToday();
      });

      document.getElementById("resetWorkoutSetsBtn").addEventListener("click", () => {
        const exercises = state.body.splits[state.body.activeSplit] || [];
        exercises.forEach((ex) => { ex.sets = ex.sets.map(() => false); });
        saveState();
        renderBody();
        showToast("Sets reset");
      });

      document.getElementById("saveHeightSleepBtn").addEventListener("click", () => {
        const h = parseFloat(document.getElementById("heightInput").value);
        const s = parseFloat(document.getElementById("sleepInput").value);
        if (!isNaN(h)) state.body.height = h;
        if (!isNaN(s)) state.body.sleep = s;
        document.getElementById("heightInput").value = "";
        document.getElementById("sleepInput").value = "";
        saveState();
        renderBody();
        showToast("Height & sleep saved");
      });

      // ===== TAB 4: SCOREBOARD =====
      function renderScoreboard() {
        const sb = state.scoreboard;

        // Savings
        document.getElementById("savingsVal").textContent = `$${sb.savings.toLocaleString()}`;
        const savPct = Math.max(0, Math.min(100, Math.round((sb.savings / 11000) * 100)));
        document.getElementById("savingsPctBadge").textContent = `${savPct}%`;
        document.getElementById("savingsBar").style.width = `${savPct}%`;

        // Revenue
        document.getElementById("revVal").textContent = `$${sb.revenue.toLocaleString()}`;
        document.getElementById("revBadge").textContent = `$${sb.revenue.toLocaleString()} / $5k`;
        const revPct = Math.max(0, Math.min(100, (sb.revenue / 10000) * 100));
        document.getElementById("revBar").style.width = `${revPct}%`;

        // Kinetic
        document.getElementById("kineticVal").textContent = sb.kineticDownloads.toLocaleString();
        const kPct = Math.max(0, Math.min(100, Math.round((sb.kineticDownloads / 10000) * 100)));
        document.getElementById("kineticBadge").textContent = `${kPct}%`;
        document.getElementById("kineticBar").style.width = `${kPct}%`;
        document.getElementById("kineticV2Toggle").classList.toggle("done", !!sb.kineticV2Live);
        document.getElementById("kineticAndroidToggle").classList.toggle("done", !!sb.kineticAndroidLive);

        // TikTok
        document.getElementById("tiktokVal").textContent = sb.tiktokFollowers.toLocaleString();
        document.getElementById("tiktokBadge").textContent = `${sb.tiktokFollowers.toLocaleString()} / 10k`;
        const ttPct = Math.max(0, Math.min(100, (sb.tiktokFollowers / 10000) * 100));
        document.getElementById("tiktokBar").style.width = `${ttPct}%`;

        // Networking
        document.getElementById("networkCountBadge").textContent = `${sb.network.length} / 5`;
        const netList = document.getElementById("networkList");
        netList.innerHTML = "";
        sb.network.forEach((n, idx) => {
          const row = document.createElement("div");
          row.className = "list-item";
          row.innerHTML = `
            <div><strong>${n.name}</strong><div class="text-muted">${n.note || ""}</div></div>
            <button class="btn btn-sm btn-danger" data-del-net="${idx}">✕</button>
          `;
          row.querySelector("[data-del-net]").addEventListener("click", () => {
            sb.network.splice(idx, 1);
            saveState();
            renderScoreboard();
          });
          netList.appendChild(row);
        });
      }

      document.querySelectorAll("[data-score]").forEach((btn) => {
        btn.addEventListener("click", () => {
          const key = btn.dataset.score;
          const delta = Number(btn.dataset.delta);
          if (key === "savings") state.scoreboard.savings = Math.max(0, state.scoreboard.savings + delta);
          if (key === "revenue") state.scoreboard.revenue = Math.max(0, state.scoreboard.revenue + delta);
          if (key === "kinetic") state.scoreboard.kineticDownloads = Math.max(0, state.scoreboard.kineticDownloads + delta);
          if (key === "tiktok") state.scoreboard.tiktokFollowers = Math.max(0, state.scoreboard.tiktokFollowers + delta);
          saveState();
          renderScoreboard();
        });
      });

      document.getElementById("kineticV2Toggle").addEventListener("click", () => {
        state.scoreboard.kineticV2Live = !state.scoreboard.kineticV2Live;
        saveState();
        renderScoreboard();
      });
      document.getElementById("kineticAndroidToggle").addEventListener("click", () => {
        state.scoreboard.kineticAndroidLive = !state.scoreboard.kineticAndroidLive;
        saveState();
        renderScoreboard();
      });
      document.getElementById("addNetworkBtn").addEventListener("click", () => {
        const name = document.getElementById("networkNameInput").value.trim();
        const note = document.getElementById("networkNoteInput").value.trim();
        if (!name) return showToast("Enter a name or @handle");
        state.scoreboard.network.push({ name, note });
        document.getElementById("networkNameInput").value = "";
        document.getElementById("networkNoteInput").value = "";
        saveState();
        renderScoreboard();
        showToast("Connection added");
      });

      // ===== TAB 5: ROADMAP =====
      function renderRoadmapCold() {
        document.getElementById("roadmapColdTotal").textContent = state.coldShowers;
      }

      function renderRoadmap() {
        renderRoadmapCold();
        const accContainer = document.getElementById("roadmapAccordions");
        accContainer.innerHTML = "";

        state.roadmap.forEach((q, qIdx) => {
          const doneCount = q.items.filter((i) => i.done).length;
          const card = document.createElement("div");
          card.className = "card";
          card.innerHTML = `
            <div class="accordion-header" data-acc="${qIdx}">
              <div>
                <div class="card-title">${q.quarter}</div>
                <div class="card-subtitle">${doneCount} / ${q.items.length} milestones complete</div>
              </div>
              <span class="badge ${doneCount === q.items.length ? "badge-emerald" : "badge-cyan"}">${q.open ? "▲" : "▼"}</span>
            </div>
            <div class="accordion-body${q.open ? " open" : ""}">
              <div class="checklist" id="qChecklist-${qIdx}"></div>
            </div>
          `;
          card.querySelector("[data-acc]").addEventListener("click", () => {
            q.open = !q.open;
            saveState();
            renderRoadmap();
          });
          const list = card.querySelector(`#qChecklist-${qIdx}`);
          q.items.forEach((item) => {
            const el = document.createElement("div");
            el.className = `check-item${item.done ? " done" : ""}`;
            el.innerHTML = `
              <div class="checkbox"><svg viewBox="0 0 24 24" fill="none"><polyline points="20 6 9 17 4 12"></polyline></svg></div>
              <div class="check-content"><div class="check-title">${item.text}</div></div>
            `;
            el.addEventListener("click", () => {
              item.done = !item.done;
              saveState();
              renderRoadmap();
            });
            list.appendChild(el);
          });
          accContainer.appendChild(card);
        });

        // Rewards
        const rewList = document.getElementById("rewardsList");
        rewList.innerHTML = "";
        state.rewards.forEach((r) => {
          const el = document.createElement("div");
          el.className = `reward-card${r.unlocked ? " unlocked" : ""}`;
          el.innerHTML = `
            <div class="reward-icon">${r.icon}</div>
            <div style="flex:1;">
              <div style="font-weight:700;font-size:0.92rem;">${r.title}</div>
              <div class="text-muted">${r.sub}</div>
            </div>
            <span class="badge ${r.unlocked ? "badge-amber" : "badge-cyan"}">${r.unlocked ? "Unlocked" : "Locked"}</span>
          `;
          el.addEventListener("click", () => {
            r.unlocked = !r.unlocked;
            saveState();
            renderRoadmap();
            showToast(r.unlocked ? `${r.title} unlocked! 🔥` : `${r.title} locked`);
          });
          rewList.appendChild(el);
        });
      }

      document.getElementById("coldPlusBtn").addEventListener("click", () => {
        state.coldShowers++;
        state.daily.coldShower = true;
        saveState();
        renderRoadmapCold();
        renderToday();
        showToast(`Cold shower #${state.coldShowers}!`);
      });
      document.getElementById("coldMinusBtn").addEventListener("click", () => {
        state.coldShowers = Math.max(0, state.coldShowers - 1);
        saveState();
        renderRoadmapCold();
        renderToday();
      });

      // ===== SETTINGS / BACKUP MODAL =====
      const settingsModal = document.getElementById("settingsModal");
      document.getElementById("openSettingsBtn").addEventListener("click", () => settingsModal.classList.add("open"));
      document.getElementById("closeSettingsBtn").addEventListener("click", () => settingsModal.classList.remove("open"));

      document.getElementById("exportJsonBtn").addEventListener("click", () => {
        const json = JSON.stringify(state);
        const ta = document.getElementById("importJsonTextarea");
        ta.value = json;
        ta.select();
        ta.setSelectionRange(0, 999999);
        try {
          document.execCommand("copy");
          showToast("Backup JSON copied!");
        } catch (e) {
          showToast("Select & copy JSON below");
        }
      });

      document.getElementById("importJsonBtn").addEventListener("click", () => {
        const raw = document.getElementById("importJsonTextarea").value.trim();
        if (!raw) return showToast("Paste JSON first");
        try {
          const parsed = JSON.parse(raw);
          if (!parsed || typeof parsed !== "object") throw new Error("Invalid");
          state = parsed;
          saveState();
          renderAll();
          settingsModal.classList.remove("open");
          showToast("Backup restored!");
        } catch (e) {
          showToast("Invalid JSON format");
        }
      });

      document.getElementById("resetAllDataBtn").addEventListener("click", () => {
        state = getDefaultState();
        saveState();
        renderAll();
        settingsModal.classList.remove("open");
        showToast("All data reset to defaults");
      });

      function renderAll() {
        updateHeader();
        renderToday();
        renderSchedule();
        renderBody();
        renderScoreboard();
        renderRoadmap();
      }

      // Close modals on backdrop tap
      [settingsModal, blockModal].forEach((m) => {
        m.addEventListener("click", (e) => {
          if (e.target === m) m.classList.remove("open");
        });
      });

      // Boot
      renderAll();
    })();
  </script>
</body>
</html>
