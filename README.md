# Math
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Math Idle — Stage 1</title>
  <style>
    :root {
      --bg: #0b0b10; --card:#15151d; --card2:#1b1b26; --ink:#e9e9f1; --muted:#9aa0b4; --accent:#6ee7b7; --accent2:#a78bfa; --danger:#ef4444; --line:#2a2a39;
    }
    * { box-sizing: border-box; }
    body { margin: 0; font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, "Helvetica Neue", Arial, "Noto Sans", "Apple Color Emoji", "Segoe UI Emoji"; background: var(--bg); color: var(--ink); }
    .wrap { max-width: 960px; margin: 0 auto; padding: 24px; display: grid; gap: 16px; }
    header { display:flex; align-items:end; justify-content:space-between; gap:16px; }
    h1 { margin:0; font-size: 24px; }
    .muted { color: var(--muted); font-size: 12px; }
    .bar { display:grid; grid-template-columns: repeat(3,minmax(0,1fr)); gap:12px; }
    .card { background: var(--card); border:1px solid var(--line); border-radius: 14px; padding: 14px; }
    .value { font-size: 22px; font-weight: 800; }
    .pps { font-size: 12px; color: var(--muted); }
    .grid { display:grid; gap:12px; }
    .cols { grid-template-columns: 2fr 1fr; }
    .btn { cursor:pointer; background: var(--card2); color: var(--ink); border:1px solid var(--line); border-radius: 12px; padding: 10px 14px; font-weight: 700; }
    .btn:hover { filter: brightness(1.1); }
    .btn[disabled] { opacity: .45; cursor:not-allowed; }
    .primary { background: #2563eb; border-color:#1d4ed8; }
    .accent { background: #065f46; border-color:#064e3b; }
    .danger { background: #7f1d1d; border-color:#7f1d1d; }
    .row { display:flex; gap:8px; flex-wrap: wrap; align-items:center; }
    .label { font-size:12px; color: var(--muted); }
    .title { font-weight: 800; }
    .sectionTitle { font-size: 16px; font-weight: 800; margin-bottom:6px; }
    .right { text-align:right; }
    .notice { background:#064e3b; border:1px solid #065f46; color:#d1fae5; padding:8px 12px; border-radius:10px; font-size:12px; }
    code { background:#0f172a; padding:2px 6px; border-radius:6px; }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div>
        <h1>Math Idle — Stage 1</h1>
        <div class="muted">Core currencies: <b>Numbers</b>, <b>Ideas</b>, <b>Funding</b>. Tools → Scratch Paper (Ideas/sec). Methods → coming soon.</div>
      </div>
      <div class="row">
        <button class="btn" id="exportBtn">Export</button>
        <button class="btn" id="importBtn">Import</button>
        <button class="btn danger" id="wipeBtn">Wipe</button>
      </div>
    </header>

    <section class="bar">
      <div class="card">
        <div class="label">Numbers (N)</div>
        <div class="value" id="numbers">0</div>
        <div class="pps" id="numbersPps">+0/s</div>
      </div>
      <div class="card">
        <div class="label">Ideas (I)</div>
        <div class="value" id="ideas">0</div>
        <div class="pps" id="ideasPps">+0/s</div>
      </div>
      <div class="card">
        <div class="label">Funding (F)</div>
        <div class="value" id="funding">0</div>
        <div class="pps" id="fundingPps">+0/s</div>
      </div>
    </section>

    <section class="grid cols">
      <div class="card">
        <div class="sectionTitle">Counting</div>
        <div class="row">
          <button class="btn primary" id="countBtn">Count +1 Number</button>
          <span class="muted">(Clicking matters for just the first minutes, then automation takes over.)</span>
        </div>
      </div>

      <div class="card right">
        <div class="sectionTitle">Stats</div>
        <div class="label">Autosave: <span id="lastSave">—</span></div>
        <div class="label">Version: <code>v0.1a</code></div>
      </div>
    </section>

    <section class="grid cols">
      <div class="card">
        <div class="sectionTitle">Tools</div>
        <div class="row" style="justify-content:space-between; margin-bottom:4px;">
          <div>
            <div class="title">Scratch Paper</div>
            <div class="muted">Doodle math to produce a trickle of <b>Ideas</b>.</div>
            <div class="label">Per unit: <b id="spRate">0.03</b> Ideas/sec</div>
          </div>
          <div class="right">
            <div class="label">Owned</div>
            <div class="value" id="spOwned">0</div>
          </div>
        </div>
        <div class="row">
          <button class="btn accent" id="buySp1">Buy 1 • <span id="spCost1">25</span> N</button>
          <button class="btn" id="buySp10">Buy 10 • <span id="spCost10">—</span> N</button>
          <button class="btn" id="buySpMax">Buy Max (<span id="spMax">0</span>)</button>
        </div>
      </div>

      <div class="card">
        <div class="sectionTitle">Methods</div>
        <div class="notice">No methods unlocked yet. Spend <b>Ideas</b> and <b>Funding</b> here later to learn math techniques that reshape your economy.</div>
      </div>
    </section>

    <footer class="muted">Prototype: Numbers clicker + Scratch Paper → Ideas. Saving to localStorage every 3s. Balance knobs are in code comments.</footer>
  </div>

  <script>
    // ======= Balance knobs (easy to tweak) =======
    const SCRATCH_BASE_COST = 25;     // Numbers for first paper
    const SCRATCH_COST_MULT = 1.15;   // cost scales by 15% per purchase
    const SCRATCH_IDEAS_RATE = 0.03;  // Ideas/sec per paper

    // ======= State =======
    const defaultState = {
      version: 1,
      n: 0,   // Numbers
      i: 0,   // Ideas
      f: 0,   // Funding
      sp: 0,  // Scratch Paper owned
      lastSavedAt: Date.now(),
    };

    /** @type {typeof defaultState} */
    let S = load() || { ...defaultState };

    // ======= Utilities =======
    function fmt(n) {
      if (!isFinite(n)) return "∞";
      const abs = Math.abs(n);
      if (abs < 1e3) return n.toFixed(abs < 10 ? 2 : abs < 100 ? 1 : 0);
      const units = ["K","M","B","T","Qa","Qi","Sx","Sp","Oc","No","Dc"]; let u=0;
      while (n >= 1000 && u < units.length) { n/=1000; u++; }
      return `${n.toFixed(2)}${units[u-1]||''}`;
    }

    function spNextCost(owned){ return SCRATCH_BASE_COST * Math.pow(SCRATCH_COST_MULT, owned); }
    function spCostFor(n){
      // geometric series: base*r^owned * (r^n - 1)/(r - 1)
      const r = SCRATCH_COST_MULT;
      const owned = S.sp;
      return SCRATCH_BASE_COST * Math.pow(r, owned) * (Math.pow(r, n) - 1) / (r - 1);
    }
    function spMaxAffordable(){
      const r = SCRATCH_COST_MULT;
      const b = SCRATCH_BASE_COST * Math.pow(r, S.sp);
      const rhs = 1 + (r - 1) * (S.n / Math.max(1e-12, b));
      if (rhs <= 1) return 0;
      return Math.max(0, Math.floor(Math.log(rhs) / Math.log(r)));
    }

    // ======= DOM =======
    const el = (id)=>document.getElementById(id);
    const numbersEl = el('numbers');
    const ideasEl = el('ideas');
    const fundingEl = el('funding');
    const numbersPpsEl = el('numbersPps');
    const ideasPpsEl = el('ideasPps');
    const fundingPpsEl = el('fundingPps');
    const countBtn = el('countBtn');
    const spOwnedEl = el('spOwned');
    const spCost1El = el('spCost1');
    const spCost10El = el('spCost10');
    const spMaxEl = el('spMax');
    const buySp1Btn = el('buySp1');
    const buySp10Btn = el('buySp10');
    const buySpMaxBtn = el('buySpMax');
    const lastSaveEl = el('lastSave');
    const exportBtn = el('exportBtn');
    const importBtn = el('importBtn');
    const wipeBtn = el('wipeBtn');
    el('spRate').textContent = SCRATCH_IDEAS_RATE.toFixed(2);

    // ======= Loop =======
    let last = performance.now();
    function frame(now){
      const dt = Math.min(0.5, (now - last)/1000); // cap huge spikes
      last = now;
      // produce ideas from scratch paper
      S.i += S.sp * SCRATCH_IDEAS_RATE * dt;
      render();
      requestAnimationFrame(frame);
    }

    // ======= Interactions =======
    countBtn.addEventListener('click', ()=>{ S.n += 1; render(); });

    function buyScratch(n){
      if (n <= 0) return;
      const cost = spCostFor(n);
      if (S.n >= cost){ S.n -= cost; S.sp += n; render(); }
    }
    buySp1Btn.addEventListener('click', ()=>buyScratch(1));
    buySp10Btn.addEventListener('click', ()=>buyScratch(10));
    buySpMaxBtn.addEventListener('click', ()=>buyScratch(spMaxAffordable()));

    exportBtn.addEventListener('click', ()=>{
      const blob = btoa(unescape(encodeURIComponent(JSON.stringify(S))));
      navigator.clipboard?.writeText(blob);
      alert('Save copied to clipboard.');
    });
    importBtn.addEventListener('click', ()=>{
      const s = prompt('Paste save string:');
      if (!s) return;
      try {
        const obj = JSON.parse(decodeURIComponent(escape(atob(s))));
        S = { ...defaultState, ...obj };
        render();
        alert('Save imported.');
      } catch(e){ alert('Invalid save.'); }
    });
    wipeBtn.addEventListener('click', ()=>{
      if (!confirm('Wipe save?')) return;
      S = { ...defaultState };
      save();
      render();
    });

    // ======= Save/Load =======
    function save(){
      S.lastSavedAt = Date.now();
      localStorage.setItem('math-idle-v01', JSON.stringify(S));
      lastSaveEl.textContent = new Date(S.lastSavedAt).toLocaleTimeString();
    }
    function load(){
      try{
        const raw = localStorage.getItem('math-idle-v01');
        return raw ? JSON.parse(raw) : null;
      }catch(e){ return null; }
    }
    setInterval(save, 3000);

    // ======= Render =======
    function render(){
      numbersEl.textContent = fmt(S.n);
      ideasEl.textContent = fmt(S.i);
      fundingEl.textContent = fmt(S.f);
      // PPS display (Numbers have no passive yet in Stage 1)
      numbersPpsEl.textContent = '+0/s';
      const ideasPps = S.sp * SCRATCH_IDEAS_RATE;
      ideasPpsEl.textContent = `+${fmt(ideasPps)}/s`;
      fundingPpsEl.textContent = '+0/s';

      spOwnedEl.textContent = S.sp;
      spCost1El.textContent = fmt(spNextCost(S.sp));
      spCost10El.textContent = fmt(spCostFor(10));
      spMaxEl.textContent = spMaxAffordable();

      // enable/disable buttons based on affordability
      buySp1Btn.disabled = S.n < spNextCost(S.sp);
      buySp10Btn.disabled = S.n < spCostFor(10);
      buySpMaxBtn.disabled = spMaxAffordable() <= 0;
    }

    render();
    requestAnimationFrame(frame);
  </script>
</body>
</html>
