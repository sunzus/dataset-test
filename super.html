<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Superstore Overview Dashboard</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500;600;700&family=Space+Mono:wght@400;700&display=swap');

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: #0f1117;
    color: #e8eaf0;
    min-height: 100vh;
    padding: 28px 32px;
  }

  .header {
    display: flex;
    align-items: baseline;
    gap: 14px;
    margin-bottom: 28px;
    border-bottom: 1px solid #1e2235;
    padding-bottom: 18px;
  }
  .header h1 {
    font-family: 'Space Mono', monospace;
    font-size: 22px;
    font-weight: 700;
    color: #fff;
    letter-spacing: -0.5px;
  }
  .header .badge {
    font-size: 11px;
    color: #5a5f7a;
    background: #1a1d2e;
    padding: 3px 12px;
    border-radius: 20px;
    border: 1px solid #1e2235;
  }
  .header .live-dot {
    width: 7px; height: 7px;
    border-radius: 50%;
    background: #22d3a0;
    box-shadow: 0 0 8px #22d3a0;
    display: inline-block;
    margin-right: 6px;
  }

  /* KPI Cards */
  .kpi-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 14px;
    margin-bottom: 20px;
  }
  .kpi-card {
    background: #151822;
    border: 1px solid #1e2235;
    border-radius: 14px;
    padding: 20px 22px;
    position: relative;
    overflow: hidden;
    transition: transform 0.2s, border-color 0.2s;
    cursor: default;
  }
  .kpi-card:hover { transform: translateY(-2px); border-color: #2e3450; }
  .kpi-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
  }
  .kpi-card.blue::before  { background: linear-gradient(90deg,#4f8ef7,#7eb8ff); }
  .kpi-card.green::before { background: linear-gradient(90deg,#22d3a0,#4fffcb); }
  .kpi-card.orange::before{ background: linear-gradient(90deg,#f7934f,#ffbe7e); }
  .kpi-card.purple::before{ background: linear-gradient(90deg,#a96df7,#d4a8ff); }

  .kpi-card::after {
    content: '';
    position: absolute;
    bottom: -30px; right: -20px;
    width: 80px; height: 80px;
    border-radius: 50%;
    opacity: 0.04;
  }
  .kpi-card.blue::after  { background: #4f8ef7; }
  .kpi-card.green::after { background: #22d3a0; }
  .kpi-card.orange::after{ background: #f7934f; }
  .kpi-card.purple::after{ background: #a96df7; }

  .kpi-icon { font-size: 20px; margin-bottom: 10px; }
  .kpi-label { font-size: 10px; color: #4a5070; text-transform: uppercase; letter-spacing: 1.2px; margin-bottom: 8px; font-weight: 600; }
  .kpi-value { font-family: 'Space Mono', monospace; font-size: 28px; font-weight: 700; color: #fff; line-height: 1; }
  .kpi-sub { font-size: 11px; margin-top: 8px; }

  /* Charts layout */
  .row { display: grid; gap: 14px; margin-bottom: 14px; }
  .row-2-1 { grid-template-columns: 2fr 1fr; }
  .row-3   { grid-template-columns: 1fr 1fr 1fr; }

  .card {
    background: #151822;
    border: 1px solid #1e2235;
    border-radius: 14px;
    padding: 22px;
  }
  .card-title {
    font-size: 10px;
    color: #6065808;
    text-transform: uppercase;
    letter-spacing: 1px;
    margin-bottom: 18px;
    font-weight: 700;
    color: #606580;
  }

  /* Bar chart */
  .bar-list { display: flex; flex-direction: column; gap: 9px; }
  .bar-row  { display: flex; align-items: center; gap: 10px; }
  .bar-lbl  { font-size: 10px; color: #6065a0; width: 72px; text-align: right; flex-shrink: 0; }
  .bar-track{ flex: 1; height: 20px; background: #1a1e30; border-radius: 4px; overflow: hidden; }
  .bar-fill {
    height: 100%; border-radius: 4px;
    display: flex; align-items: center;
    padding-left: 8px;
    font-size: 9px; font-family: 'Space Mono', monospace;
    color: rgba(255,255,255,0.85);
    white-space: nowrap;
  }

  /* Donut */
  .donut-wrap { position: relative; width: 148px; height: 148px; margin: 0 auto 18px; }
  .donut-wrap svg { transform: rotate(-90deg); }
  .donut-center { position: absolute; top: 50%; left: 50%; transform: translate(-50%,-50%); text-align: center; }
  .donut-center .big { font-family: 'Space Mono', monospace; font-size: 17px; font-weight: 700; color: #fff; line-height: 1.2; }
  .donut-center .sm  { font-size: 9px; color: #4a5070; margin-top: 2px; }
  .donut-legend { display: flex; flex-direction: column; gap: 8px; }
  .legend-row { display: flex; align-items: center; gap: 8px; font-size: 11px; color: #8085a0; }
  .legend-dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; }
  .legend-pct { margin-left: auto; font-family: 'Space Mono', monospace; font-size: 10px; }

  canvas { display: block; }

  .section-sep {
    height: 1px;
    background: #1e2235;
    margin: 6px 0 14px;
  }

  /* Responsive */
  @media (max-width: 900px) {
    .kpi-grid { grid-template-columns: repeat(2, 1fr); }
    .row-2-1, .row-3 { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<div class="header">
  <h1>📦 Superstore Dashboard</h1>
  <div class="badge"><span class="live-dot"></span>Overview (ภาพรวม)</div>
  <div class="badge">2014 – 2017 · US Market</div>
</div>

<!-- KPI Row -->
<div class="kpi-grid">
  <div class="kpi-card blue">
    <div class="kpi-icon">💰</div>
    <div class="kpi-label">Total Sales</div>
    <div class="kpi-value">$2.30M</div>
    <div class="kpi-sub" style="color:#4f8ef7">ยอดขายรวมทั้งหมด</div>
  </div>
  <div class="kpi-card green">
    <div class="kpi-icon">📈</div>
    <div class="kpi-label">Total Profit</div>
    <div class="kpi-value">$286K</div>
    <div class="kpi-sub" style="color:#22d3a0">Margin 12.5%</div>
  </div>
  <div class="kpi-card orange">
    <div class="kpi-icon">🛒</div>
    <div class="kpi-label">Total Orders</div>
    <div class="kpi-value">5,009</div>
    <div class="kpi-sub" style="color:#f7934f">คำสั่งซื้อทั้งหมด</div>
  </div>
  <div class="kpi-card purple">
    <div class="kpi-icon">⚡</div>
    <div class="kpi-label">Avg Order Value</div>
    <div class="kpi-value">$459</div>
    <div class="kpi-sub" style="color:#a96df7">มูลค่าเฉลี่ย / order</div>
  </div>
</div>

<!-- Row 1: Line chart + Regions/Years -->
<div class="row row-2-1">
  <div class="card">
    <div class="card-title">Monthly Sales Trend — 2014 to 2017</div>
    <canvas id="lineChart" width="560" height="190"></canvas>
  </div>
  <div class="card">
    <div class="card-title">Sales by Region</div>
    <div class="bar-list">
      <div class="bar-row">
        <div class="bar-lbl">West</div>
        <div class="bar-track"><div class="bar-fill" style="width:100%;background:linear-gradient(90deg,#4f8ef7,#7eb8ff)">$725K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">East</div>
        <div class="bar-track"><div class="bar-fill" style="width:93%;background:linear-gradient(90deg,#4f8ef7,#7eb8ff)">$679K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">Central</div>
        <div class="bar-track"><div class="bar-fill" style="width:69%;background:linear-gradient(90deg,#4f8ef7,#7eb8ff)">$501K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">South</div>
        <div class="bar-track"><div class="bar-fill" style="width:54%;background:linear-gradient(90deg,#4f8ef7,#7eb8ff)">$392K</div></div>
      </div>
    </div>
    <div class="section-sep"></div>
    <div class="card-title" style="margin-bottom:14px">Sales by Year</div>
    <div class="bar-list">
      <div class="bar-row">
        <div class="bar-lbl">2014</div>
        <div class="bar-track"><div class="bar-fill" style="width:66%;background:linear-gradient(90deg,#22d3a0,#4fffcb)">$484K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">2015</div>
        <div class="bar-track"><div class="bar-fill" style="width:64%;background:linear-gradient(90deg,#22d3a0,#4fffcb)">$471K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">2016</div>
        <div class="bar-track"><div class="bar-fill" style="width:83%;background:linear-gradient(90deg,#22d3a0,#4fffcb)">$609K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">2017</div>
        <div class="bar-track"><div class="bar-fill" style="width:100%;background:linear-gradient(90deg,#22d3a0,#4fffcb)">$733K</div></div>
      </div>
    </div>
  </div>
</div>

<!-- Row 2: Category, Segment donut, Sub-Category -->
<div class="row row-3">
  <div class="card">
    <div class="card-title">Sales by Category</div>
    <div class="bar-list" style="margin-bottom:20px">
      <div class="bar-row">
        <div class="bar-lbl">Technology</div>
        <div class="bar-track"><div class="bar-fill" style="width:100%;background:linear-gradient(90deg,#f7934f,#ffbe7e)">$836K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">Furniture</div>
        <div class="bar-track"><div class="bar-fill" style="width:89%;background:linear-gradient(90deg,#f7934f,#ffbe7e)">$742K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">Office Sup.</div>
        <div class="bar-track"><div class="bar-fill" style="width:86%;background:linear-gradient(90deg,#f7934f,#ffbe7e)">$719K</div></div>
      </div>
    </div>
    <div class="section-sep"></div>
    <div class="card-title" style="margin-bottom:14px">Profit by Category</div>
    <div class="bar-list">
      <div class="bar-row">
        <div class="bar-lbl">Technology</div>
        <div class="bar-track"><div class="bar-fill" style="width:100%;background:linear-gradient(90deg,#a96df7,#d4a8ff)">$145K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">Office Sup.</div>
        <div class="bar-track"><div class="bar-fill" style="width:84%;background:linear-gradient(90deg,#a96df7,#d4a8ff)">$122K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">Furniture</div>
        <div class="bar-track"><div class="bar-fill" style="width:13%;background:linear-gradient(90deg,#a96df7,#d4a8ff)">$18K</div></div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-title">Sales by Segment</div>
    <div class="donut-wrap">
      <svg width="148" height="148" viewBox="0 0 148 148">
        <circle cx="74" cy="74" r="54" fill="none" stroke="#1a1e30" stroke-width="22"/>
        <circle cx="74" cy="74" r="54" fill="none" stroke="#4f8ef7" stroke-width="22"
          stroke-dasharray="172.8 339.3" stroke-dashoffset="0"/>
        <circle cx="74" cy="74" r="54" fill="none" stroke="#22d3a0" stroke-width="22"
          stroke-dasharray="104.2 339.3" stroke-dashoffset="-172.8"/>
        <circle cx="74" cy="74" r="54" fill="none" stroke="#f7934f" stroke-width="22"
          stroke-dasharray="62.3 339.3" stroke-dashoffset="-277.0"/>
      </svg>
      <div class="donut-center">
        <div class="big">$2.30M</div>
        <div class="sm">Total Sales</div>
      </div>
    </div>
    <div class="donut-legend">
      <div class="legend-row">
        <div class="legend-dot" style="background:#4f8ef7"></div>
        Consumer
        <div class="legend-pct" style="color:#4f8ef7">$1.16M · 50.6%</div>
      </div>
      <div class="legend-row">
        <div class="legend-dot" style="background:#22d3a0"></div>
        Corporate
        <div class="legend-pct" style="color:#22d3a0">$706K · 30.7%</div>
      </div>
      <div class="legend-row">
        <div class="legend-dot" style="background:#f7934f"></div>
        Home Office
        <div class="legend-pct" style="color:#f7934f">$430K · 18.7%</div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-title">Top Sub-Categories (Sales)</div>
    <div class="bar-list">
      <div class="bar-row">
        <div class="bar-lbl">Phones</div>
        <div class="bar-track"><div class="bar-fill" style="width:100%;background:linear-gradient(90deg,#22d3a0,#4fffcb)">$330K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">Chairs</div>
        <div class="bar-track"><div class="bar-fill" style="width:99%;background:linear-gradient(90deg,#22d3a0,#4fffcb)">$328K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">Storage</div>
        <div class="bar-track"><div class="bar-fill" style="width:68%;background:linear-gradient(90deg,#22d3a0,#4fffcb)">$224K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">Tables</div>
        <div class="bar-track"><div class="bar-fill" style="width:63%;background:linear-gradient(90deg,#22d3a0,#4fffcb)">$207K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">Binders</div>
        <div class="bar-track"><div class="bar-fill" style="width:62%;background:linear-gradient(90deg,#22d3a0,#4fffcb)">$203K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">Machines</div>
        <div class="bar-track"><div class="bar-fill" style="width:57%;background:linear-gradient(90deg,#22d3a0,#4fffcb)">$189K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">Accessori.</div>
        <div class="bar-track"><div class="bar-fill" style="width:51%;background:linear-gradient(90deg,#22d3a0,#4fffcb)">$167K</div></div>
      </div>
      <div class="bar-row">
        <div class="bar-lbl">Copiers</div>
        <div class="bar-track"><div class="bar-fill" style="width:45%;background:linear-gradient(90deg,#22d3a0,#4fffcb)">$150K</div></div>
      </div>
    </div>
  </div>
</div>

<script>
const canvas = document.getElementById('lineChart');
const ctx = canvas.getContext('2d');
const W = canvas.width, H = canvas.height;

const monthly = [14237,4520,55691,28295,23648,34595,33946,27909,81777,31453,78629,69546,18174,11951,38726,34195,30132,24797,28765,36898,64596,31405,75973,74920,18542,22979,51716,38750,56988,40345,39262,31115,73410,59688,79412,96999,43971,20301,58872,36522,44261,52982,45264,63121,87867,77777,118448,83829];

const maxVal = Math.max(...monthly);
const pad = { top: 16, right: 16, bottom: 28, left: 48 };
const cW = W - pad.left - pad.right;
const cH = H - pad.top - pad.bottom;

// Grid
ctx.strokeStyle = '#1a1e30';
ctx.lineWidth = 1;
for (let i = 0; i <= 4; i++) {
  const y = pad.top + cH - (i/4)*cH;
  ctx.beginPath(); ctx.moveTo(pad.left, y); ctx.lineTo(pad.left+cW, y); ctx.stroke();
  ctx.fillStyle = '#3a3f5c';
  ctx.font = '9px monospace';
  ctx.textAlign = 'right';
  ctx.fillText('$'+Math.round(maxVal*(i/4)/1000)+'K', pad.left-5, y+3);
}

// Year markers
[0,12,24,36].forEach((idx, i) => {
  const x = pad.left + (idx/(monthly.length-1))*cW;
  ctx.strokeStyle = '#252a40'; ctx.setLineDash([3,4]);
  ctx.beginPath(); ctx.moveTo(x, pad.top); ctx.lineTo(x, pad.top+cH); ctx.stroke();
  ctx.setLineDash([]);
  ctx.fillStyle = '#5a5f7a'; ctx.font = '9px monospace'; ctx.textAlign = 'left';
  ctx.fillText(2014+i, x+3, pad.top+cH+16);
});

// Gradient fill
const grad = ctx.createLinearGradient(0, pad.top, 0, pad.top+cH);
grad.addColorStop(0, 'rgba(79,142,247,0.25)');
grad.addColorStop(1, 'rgba(79,142,247,0)');
ctx.beginPath();
monthly.forEach((v,i) => {
  const x = pad.left + (i/(monthly.length-1))*cW;
  const y = pad.top + cH - (v/maxVal)*cH;
  i===0 ? ctx.moveTo(x,y) : ctx.lineTo(x,y);
});
ctx.lineTo(pad.left+cW, pad.top+cH); ctx.lineTo(pad.left, pad.top+cH); ctx.closePath();
ctx.fillStyle = grad; ctx.fill();

// Line
ctx.beginPath(); ctx.strokeStyle='#4f8ef7'; ctx.lineWidth=2;
monthly.forEach((v,i) => {
  const x = pad.left + (i/(monthly.length-1))*cW;
  const y = pad.top + cH - (v/maxVal)*cH;
  i===0 ? ctx.moveTo(x,y) : ctx.lineTo(x,y);
});
ctx.stroke();

// Peaks
monthly.map((v,i)=>({v,i})).sort((a,b)=>b.v-a.v).slice(0,4).forEach(({v,i}) => {
  const x = pad.left + (i/(monthly.length-1))*cW;
  const y = pad.top + cH - (v/maxVal)*cH;
  ctx.beginPath(); ctx.arc(x,y,4,0,Math.PI*2);
  ctx.fillStyle='#7eb8ff'; ctx.fill();
  ctx.beginPath(); ctx.arc(x,y,2,0,Math.PI*2);
  ctx.fillStyle='#fff'; ctx.fill();
});
</script>
</body>
</html>
