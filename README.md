# Saving-in-2027
The 2027 is savings app build it
<!DOCTYPE html>
<html lang="ta">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0b0f19" />
  <title>365 நாள் சேமிப்பு சவால் — Pro Edition</title>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Tamil:wght@400;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #0b0f19;
      --card: #131b2e;
      --card-2: #1c2742;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #00f2fe;
      --accent-2: #4facfe;
      --success: #10b981;
      --warning: #f59e0b;
      --danger: #ef4444;
      --border: rgba(255,255,255,0.08);
      --glow: 0 0 20px rgba(0, 242, 254, 0.25);
    }

    [data-theme="gold"] {
      --bg: #0f0d0a;
      --card: #1c1812;
      --card-2: #2a2319;
      --accent: #f59e0b;
      --accent-2: #fde047;
      --glow: 0 0 20px rgba(245, 158, 11, 0.25);
    }

    [data-theme="ocean"] {
      --bg: #05131c;
      --card: #0a2233;
      --card-2: #12334a;
      --accent: #38bdf8;
      --accent-2: #2dd4bf;
      --glow: 0 0 20px rgba(56, 189, 248, 0.25);
    }

    [data-theme="minimal"] {
      --bg: #121212;
      --card: #1e1e1e;
      --card-2: #2a2a2a;
      --accent: #a78bfa;
      --accent-2: #c4b5fd;
      --glow: 0 0 15px rgba(167, 139, 250, 0.2);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Noto Sans Tamil', sans-serif; -webkit-tap-highlight-color: transparent; }
    body { background: var(--bg); color: var(--text); min-height: 100vh; padding: 14px; padding-bottom: 90px; transition: background 0.3s, color 0.3s; }
    .container { max-width: 540px; margin: 0 auto; }

    /* Header */
    .header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; }
    .title-area h1 { font-size: 1.25rem; font-weight: 800; background: linear-gradient(90deg, var(--accent), var(--accent-2)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
    .title-area p { font-size: 0.78rem; color: var(--muted); }
    .theme-btn { background: var(--card-2); border: 1px solid var(--border); color: var(--text); padding: 7px 12px; border-radius: 12px; font-size: 0.78rem; cursor: pointer; font-weight: 600; }

    /* Main Vault Card */
    .vault-card {
      background: linear-gradient(145deg, var(--card), var(--card-2));
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 18px;
      box-shadow: var(--glow);
      margin-bottom: 14px;
      position: relative;
      overflow: hidden;
    }
    .vault-top { display: flex; justify-content: space-between; align-items: center; }
    .amount-label { font-size: 0.8rem; color: var(--muted); }
    .total-amount { font-size: 2rem; font-weight: 800; margin: 2px 0; letter-spacing: 0.5px; }
    .piggy-icon { font-size: 2.8rem; filter: drop-shadow(0 0 10px rgba(255,255,255,0.2)); transition: transform 0.3s cubic-bezier(.17,.67,.35,1.5); }
    .piggy-bounce { transform: scale(1.3) rotate(-10deg); }

    .progress-wrap { margin-top: 12px; }
    .progress-info { display: flex; justify-content: space-between; font-size: 0.78rem; color: var(--muted); margin-bottom: 6px; }
    .progress-bar { height: 12px; background: rgba(255,255,255,0.08); border-radius: 99px; overflow: hidden; }
    .progress-fill { height: 100%; width: 0%; background: linear-gradient(90deg, var(--accent), var(--success)); border-radius: 99px; transition: width 0.5s ease; }

    .stats-row { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-top: 14px; }
    .stat-box { background: rgba(0,0,0,0.25); padding: 10px; border-radius: 14px; text-align: center; border: 1px solid var(--border); }
    .stat-val { font-size: 1rem; font-weight: 800; color: var(--accent); }
    .stat-lbl { font-size: 0.7rem; color: var(--muted); margin-top: 2px; }

    /* Smart Deposit */
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 18px; padding: 14px; margin-bottom: 14px; }
    .card h2 { font-size: 0.95rem; font-weight: 700; margin-bottom: 10px; display: flex; justify-content: space-between; align-items: center; }
    .input-row { display: flex; gap: 8px; }
    .input-row input {
      flex: 1; background: var(--bg); border: 1px solid var(--border); color: var(--text);
      padding: 12px; border-radius: 12px; font-size: 1rem; outline: none; font-weight: 700;
    }
    .btn {
      background: linear-gradient(135deg, var(--accent), var(--accent-2)); color: #000;
      border: none; padding: 12px 16px; border-radius: 12px; font-weight: 800; font-size: 0.9rem; cursor: pointer;
    }
    .btn-sec { background: var(--card-2); color: var(--text); border: 1px solid var(--border); padding: 8px 12px; border-radius: 10px; font-size: 0.78rem; font-weight: 600; cursor: pointer; }
    .extra-note { font-size: 0.76rem; color: var(--warning); margin-top: 8px; }

    /* Badges & Actions */
    .badges-row { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 4px; }
    .badge { min-width: 92px; background: var(--bg); border: 1px solid var(--border); border-radius: 14px; padding: 8px; text-align: center; opacity: 0.4; transition: 0.3s; }
    .badge.unlocked { opacity: 1; border-color: var(--accent); box-shadow: 0 0 10px rgba(0,242,254,0.2); }
    .badge .icon { font-size: 1.5rem; }
    .badge .bname { font-size: 0.68rem; font-weight: 700; margin-top: 4px; }

    /* Filters */
    .month-filters { display: flex; gap: 6px; overflow-x: auto; padding-bottom: 8px; margin-bottom: 8px; }
    .m-btn { background: var(--card); border: 1px solid var(--border); color: var(--muted); padding: 7px 12px; border-radius: 10px; font-size: 0.78rem; font-weight: 700; white-space: nowrap; cursor: pointer; }
    .m-btn.active { background: var(--accent); color: #000; border-color: var(--accent); }

    /* Day Grid */
    .grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; }
    .day-box {
      background: var(--card); border: 1px solid var(--border); border-radius: 14px;
      padding: 10px 6px; text-align: center; cursor: pointer; position: relative; transition: 0.2s;
    }
    .day-box:active { transform: scale(0.95); }
    .day-box.done { background: linear-gradient(145deg, rgba(16,185,129,0.25), rgba(16,185,129,0.1)); border-color: var(--success); }
    .day-num { font-size: 0.7rem; color: var(--muted); }
    .day-amt { font-size: 0.95rem; font-weight: 800; margin-top: 2px; }
    .day-box.done .day-amt { color: #34d399; }
    .note-dot { position: absolute; top: 5px; right: 6px; width: 6px; height: 6px; background: var(--warning); border-radius: 50%; }

    /* Bottom Tools */
    .tools-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 8px; }
    canvas#confetti { position: fixed; inset: 0; pointer-events: none; z-index: 999; }

    /* Modal */
    .modal-bg { position: fixed; inset: 0; background: rgba(0,0,0,0.75); display: none; justify-content: center; align-items: center; z-index: 1000; padding: 16px; }
    .modal { background: var(--card); border: 1px solid var(--border); border-radius: 20px; padding: 18px; width: 100%; max-width: 380px; }
    .modal textarea { width: 100%; background: var(--bg); border: 1px solid var(--border); color: var(--text); border-radius: 12px; padding: 10px; margin: 10px 0; min-height: 75px; }
  </style>
</head>
<body>
  <canvas id="confetti"></canvas>
  <div class="container">
    <div class="header">
      <div class="title-area">
        <h1>🔥 365 நாள் சேமிப்பு சவால்</h1>
        <p>₹2 → ₹730 | இலக்கு: ₹1,33,590</p>
      </div>
      <button class="theme-btn" id="themeBtn">🎨 தீம்</button>
    </div>

    <!-- Main Vault -->
    <div class="vault-card">
      <div class="vault-top">
        <div>
          <div class="amount-label">மொத்த சேமிப்பு</div>
          <div class="total-amount" id="totalSaved">₹0</div>
          <div class="amount-label">கூடுதல் சில்லறை: <b id="extraSaved" style="color:var(--warning)">₹0</b></div>
        </div>
        <div class="piggy-icon" id="piggyIcon">🐷</div>
      </div>

      <div class="progress-wrap">
        <div class="progress-info">
          <span id="daysDoneText">0 / 365 நாட்கள்</span>
          <span id="percentText">0%</span>
        </div>
        <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
      </div>

      <div class="stats-row">
        <div class="stat-box">
          <div class="stat-val" id="streakVal">0🔥</div>
          <div class="stat-lbl">ஸ்ட்ரீக்</div>
        </div>
        <div class="stat-box">
          <div class="stat-val" id="freezeVal">2❄️</div>
          <div class="stat-lbl">ஃப்ரீஸ்</div>
        </div>
        <div class="stat-box">
          <div class="stat-val" id="remainVal">₹1,33,590</div>
          <div class="stat-lbl">மீதம்</div>
        </div>
      </div>
    </div>

    <!-- Smart Deposit -->
    <div class="card">
      <h2>⚡ ஸ்மார்ட் பணம் சேர்</h2>
      <div class="input-row">
        <input type="number" id="smartInput" placeholder="தொகை (எ.கா: 500)" min="1" />
        <button class="btn" id="smartBtn">சேர் & டிக்</button>
      </div>
      <div class="extra-note" id="forecastText">தினமும் சேமித்தால் 365 நாளில் ₹1,33,590 உறுதி!</div>
    </div>

    <!-- Badges -->
    <div class="card">
      <h2>🏆 சாதனை பேட்ஜ்கள்</h2>
      <div class="badges-row" id="badgesRow"></div>
    </div>

    <!-- Month Filter & Grid -->
    <div class="month-filters" id="monthFilters"></div>
    <div class="grid" id="daysGrid"></div>

    <!-- Tools -->
    <div class="card" style="margin-top: 14px;">
      <h2>🛠️ பேக்கப் & கட்டுப்பாடுகள்</h2>
      <div class="tools-grid">
        <button class="btn-sec" id="freezeBtn">❄️ ஃப்ரீஸ் பயன்படுத்து</button>
        <button class="btn-sec" id="exportBtn">📥 பேக்கப் எடு (JSON)</button>
        <button class="btn-sec" id="importBtn">📤 பேக்கப் ஏற்று</button>
        <button class="btn-sec" id="resetBtn" style="color:var(--danger)">🗑️ ரீசெட்</button>
      </div>
      <input type="file" id="importFile" accept=".json" style="display:none" />
    </div>
  </div>

  <!-- Day Note Modal -->
  <div class="modal-bg" id="noteModal">
    <div class="modal">
      <h3 id="modalTitle">நாள் 1 (₹2)</h3>
      <textarea id="noteInput" placeholder="குறிப்பு எழுதுங்கள் (எ.கா: பாக்கெட் மணி, பரிசு...)"></textarea>
      <div style="display:flex; gap:8px; justify-content:flex-end;">
        <button class="btn-sec" id="closeModalBtn">மூடு</button>
        <button class="btn-sec" id="toggleDayBtn" style="background:var(--success); color:#000; font-weight:800;">டிக் / எடு</button>
        <button class="btn" id="saveNoteBtn">குறிப்பு சேமி</button>
      </div>
    </div>
  </div>

  <script>
    const TOTAL_DAYS = 365;
    const TARGET_TOTAL = 133590;
    const THEMES = ['cyber', 'gold', 'ocean', 'minimal'];
    const KEY = 'ultimate_savings_365_v1';

    let state = JSON.parse(localStorage.getItem(KEY)) || {
      done: {},
      notes: {},
      extra: 0,
      freezes: 2,
      themeIdx: 0,
      streak: 0
    };

    let currentMonth = 1;
    let activeDay = null;

    const badgesDef = [
      { id: 'b1', icon: '🥉', name: 'ஆரம்பம் (1 நாள்)', check: (d, t) => d >= 1 },
      { id: 'b2', icon: '🔥', name: 'வாரம் (7 நாட்கள்)', check: (d, t) => d >= 7 },
      { id: 'b3', icon: '🥈', name: '₹10,000 இலக்கு', check: (d, t) => t >= 10000 },
      { id: 'b4', icon: '🥇', name: '₹50,000 கிங்', check: (d, t) => t >= 50000 },
      { id: 'b5', icon: '👑', name: 'லட்சாதிபதி ₹1L', check: (d, t) => t >= 100000 }
    ];

    function save() {
      localStorage.setItem(KEY, JSON.stringify(state));
      render();
    }

    function applyTheme() {
      const t = THEMES[state.themeIdx % THEMES.length];
      document.documentElement.setAttribute('data-theme', t === 'cyber' ? '' : t);
    }

    function dayAmount(d) { return d * 2; }

    function calcTotals() {
      let sum = 0, count = 0;
      for (let i = 1; i <= TOTAL_DAYS; i++) {
        if (state.done[i]) { sum += dayAmount(i); count++; }
      }
      const total = sum + state.extra;
      return { sum, count, total };
    }

    function calcStreak() {
      let s = 0;
      for (let i = 1; i <= TOTAL_DAYS; i++) {
        if (state.done[i]) s++;
        else break;
      }
      return s;
    }

    function triggerConfetti() {
      const piggy = document.getElementById('piggyIcon');
      piggy.classList.add('piggy-bounce');
      setTimeout(() => piggy.classList.remove('piggy-bounce'), 350);

      const canvas = document.getElementById('confetti');
      const ctx = canvas.getContext('2d');
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
      const pieces = Array.from({ length: 45 }, () => ({
        x: Math.random() * canvas.width,
        y: -10,
        r: Math.random() * 6 + 3,
        c: ['#00f2fe', '#10b981', '#f59e0b', '#ec4899', '#a78bfa'][Math.floor(Math.random() * 5)],
        vy: Math.random() * 4 + 3,
        vx: (Math.random() - 0.5) * 4
      }));
      let frames = 0;
      function anim() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        pieces.forEach(p => {
          p.x += p.vx; p.y += p.vy;
          ctx.fillStyle = p.c;
          ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2); ctx.fill();
        });
        if (++frames < 55) requestAnimationFrame(anim);
        else ctx.clearRect(0, 0, canvas.width, canvas.height);
      }
      anim();
    }

    function renderMonths() {
      const wrap = document.getElementById('monthFilters');
      wrap.innerHTML = '';
      for (let m = 1; m <= 12; m++) {
        const b = document.createElement('button');
        b.className = 'm-btn' + (m === currentMonth ? ' active' : '');
        b.textContent = `மாதம் ${m}`;
        b.onclick = () => { currentMonth = m; render(); };
        wrap.appendChild(b);
      }
    }

    function renderGrid() {
      const grid = document.getElementById('daysGrid');
      grid.innerHTML = '';
      const start = (currentMonth - 1) * 31 + 1;
      const end = Math.min(currentMonth * 31, TOTAL_DAYS);
      for (let d = start; d <= end; d++) {
        const box = document.createElement('div');
        box.className = 'day-box' + (state.done[d] ? ' done' : '');
        box.innerHTML = `${state.notes[d] ? '<div class="note-dot"></div>' : ''}
          <div class="day-num">நாள் ${d}</div>
          <div class="day-amt">₹${dayAmount(d)}</div>`;
        box.onclick = () => openDayModal(d);
        grid.appendChild(box);
      }
    }

    function openDayModal(d) {
      activeDay = d;
      document.getElementById('modalTitle').textContent = `நாள் ${d} — ₹${dayAmount(d)}`;
      document.getElementById('noteInput').value = state.notes[d] || '';
      document.getElementById('toggleDayBtn').textContent = state.done[d] ? 'டிக் எடு' : 'டிக் செய் ✓';
      document.getElementById('noteModal').style.display = 'flex';
    }

    function render() {
      applyTheme();
      const { count, total } = calcTotals();
      const pct = Math.min(100, (total / TARGET_TOTAL) * 100);
      const remain = Math.max(0, TARGET_TOTAL - total);

      document.getElementById('totalSaved').textContent = `₹${total.toLocaleString('en-IN')}`;
      document.getElementById('extraSaved').textContent = `₹${state.extra.toLocaleString('en-IN')}`;
      document.getElementById('daysDoneText').textContent = `${count} / 365 நாட்கள்`;
      document.getElementById('percentText').textContent = `${pct.toFixed(1)}%`;
      document.getElementById('progressFill').style.width = `${pct}%`;
      document.getElementById('remainVal').textContent = `₹${remain.toLocaleString('en-IN')}`;
      document.getElementById('streakVal').textContent = `${calcStreak()}🔥`;
      document.getElementById('freezeVal').textContent = `${state.freezes}❄️`;

      // Badges
      const bRow = document.getElementById('badgesRow');
      bRow.innerHTML = badgesDef.map(b => `
        <div class="badge ${b.check(count, total) ? 'unlocked' : ''}">
          <div class="icon">${b.icon}</div>
          <div class="bname">${b.name}</div>
        </div>
      `).join('');

      renderMonths();
      renderGrid();
    }

    // Events
    document.getElementById('themeBtn').onclick = () => {
      state.themeIdx = (state.themeIdx + 1) % THEMES.length;
      save();
    };

    document.getElementById('smartBtn').onclick = () => {
      let amt = parseInt(document.getElementById('smartInput').value || '0', 10);
      if (amt <= 0) return;
      amt += state.extra;
      let ticked = 0;
      for (let d = 1; d <= TOTAL_DAYS; d++) {
        if (!state.done[d] && amt >= dayAmount(d)) {
          amt -= dayAmount(d);
          state.done[d] = true;
          ticked++;
        }
      }
      state.extra = amt;
      document.getElementById('smartInput').value = '';
      if (ticked > 0) triggerConfetti();
      save();
    };

    document.getElementById('closeModalBtn').onclick = () => {
      document.getElementById('noteModal').style.display = 'none';
    };

    document.getElementById('toggleDayBtn').onclick = () => {
      if (!activeDay) return;
      state.done[activeDay] = !state.done[activeDay];
      if (state.done[activeDay]) triggerConfetti();
      document.getElementById('noteModal').style.display = 'none';
      save();
    };

    document.getElementById('saveNoteBtn').onclick = () => {
      if (!activeDay) return;
      state.notes[activeDay] = document.getElementById('noteInput').value.trim();
      document.getElementById('noteModal').style.display = 'none';
      save();
    };

    document.getElementById('freezeBtn').onclick = () => {
      if (state.freezes > 0) {
        state.freezes--;
        alert('ஃப்ரீஸ் பயன்படுத்தப்பட்டது! உங்கள் ஸ்ட்ரீக் பாதுகாப்பாக உள்ளது.');
        save();
      } else {
        alert('ஃப்ரீஸ் வாய்ப்பு முடிந்துவிட்டது.');
      }
    };

    document.getElementById('exportBtn').onclick = () => {
      const blob = new Blob([JSON.stringify(state)], { type: 'application/json' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'savings_backup.json';
      a.click();
    };

    document.getElementById('importBtn').onclick = () => document.getElementById('importFile').click();
    document.getElementById('importFile').onchange = (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const r = new FileReader();
      r.onload = () => {
        try {
          state = JSON.parse(r.result);
          save();
          alert('பேக்கப் வெற்றிகரமாக ஏற்றப்பட்டது!');
        } catch { alert('தவறான ஃபைல்.'); }
      };
      r.readAsText(file);
    };

    document.getElementById('resetBtn').onclick = () => {
      if (confirm('எல்லாத் தரவையும் அழிக்க வேண்டுமா?')) {
        localStorage.removeItem(KEY);
        state = { done: {}, notes: {}, extra: 0, freezes: 2, themeIdx: 0, streak: 0 };
        save();
      }
    };

    render();
  </script>
</body>
</html>
