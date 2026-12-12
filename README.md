<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=1280, initial-scale=1.0" />
  <title>E-Commerce Sales & Profit Analysis Banner</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Inter, -apple-system, BlinkMacSystemFont, sans-serif;
    }

    body {
      background: #060a12;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
    }

    .banner {
      position: relative;
      width: 1280px;
      height: 640px;
      background: linear-gradient(180deg, #0b1221 0%, #131d35 100%);
      overflow: hidden;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 56px 60px;
      color: #f8fafc;
    }

    /* Top Gradient Accent Bar */
    .banner::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 6px;
      background: linear-gradient(90deg, #38bdf8 0%, #10b981 100%);
      z-index: 3;
    }

    /* Subtle Architectural Grid */
    .grid-bg {
      position: absolute;
      inset: 0;
      background-image:
        linear-gradient(to right, rgba(30, 41, 59, 0.45) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(30, 41, 59, 0.45) 1px, transparent 1px);
      background-size: 48px 48px;
      pointer-events: none;
    }

    /* Ambient Glow Behind Dashboard */
    .glow {
      position: absolute;
      right: 40px;
      top: 40px;
      width: 580px;
      height: 560px;
      background: radial-gradient(circle, rgba(56, 189, 248, 0.14) 0%, rgba(99, 102, 241, 0.1) 45%, transparent 72%);
      pointer-events: none;
    }

    /* Left Column */
    .left-col {
      position: relative;
      z-index: 2;
      width: 545px;
      height: 100%;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .top-pill {
      display: inline-block;
      width: fit-content;
      padding: 8px 18px;
      border-radius: 999px;
      background: rgba(15, 23, 42, 0.9);
      border: 1.5px solid #38bdf8;
      color: #38bdf8;
      font-size: 13px;
      font-weight: 700;
      letter-spacing: 0.6px;
    }

    .title-group h1 {
      font-size: 44px;
      line-height: 1.22;
      font-weight: 800;
      margin-top: 22px;
      color: #f8fafc;
    }

    .title-group h1 span {
      display: block;
      color: #38bdf8;
    }

    .subtitle {
      margin-top: 18px;
      font-size: 19px;
      color: #e2e8f0;
    }

    .workflow {
      margin-top: 10px;
      font-size: 15px;
      color: #94a3b8;
    }

    .tool-pills {
      display: flex;
      gap: 14px;
      margin-top: 32px;
    }

    .pill {
      padding: 10px 18px;
      border-radius: 999px;
      font-size: 15px;
      font-weight: 700;
    }

    .pill.excel {
      background: rgba(16, 124, 65, 0.25);
      border: 1.5px solid #22c55e;
      color: #dcfce7;
    }

    .pill.sql {
      background: rgba(2, 132, 199, 0.25);
      border: 1.5px solid #38bdf8;
      color: #e0f2fe;
    }

    .pill.powerbi {
      background: rgba(217, 119, 6, 0.25);
      border: 1.5px solid #f59e0b;
      color: #fef3c7;
    }

    .author-footer {
      border-top: 1.5px solid rgba(51, 65, 85, 0.8);
      padding-top: 16px;
    }

    .author-name {
      font-size: 16px;
      font-weight: 700;
      color: #f1f5f9;
    }

    .author-url {
      margin-top: 4px;
      font-size: 14.5px;
      color: #38bdf8;
    }

    /* Right Column: Dashboard Window */
    .dashboard-card {
      position: relative;
      z-index: 2;
      width: 580px;
      height: 528px;
      background: rgba(22, 31, 48, 0.96);
      border: 1.5px solid #334155;
      border-radius: 18px;
      padding: 18px 20px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .window-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .window-title {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 15px;
      font-weight: 700;
      color: #e2e8f0;
    }

    .dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
    }
    .dot.red { background: #ef4444; }
    .dot.yellow { background: #f59e0b; }
    .dot.green { background: #10b981; margin-right: 8px; }

    .filter-box {
      background: #0f172a;
      border: 1px solid #334155;
      border-radius: 8px;
      padding: 5px 12px;
      font-size: 12px;
      color: #94a3b8;
    }

    /* KPI Row */
    .kpi-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
    }

    .kpi-box {
      background: #0f172a;
      border-radius: 12px;
      padding: 12px 14px;
    }

    .kpi-box.cyan { border: 1.5px solid #38bdf8; }
    .kpi-box.green { border: 1.5px solid #10b981; }
    .kpi-box.amber { border: 1.5px solid #f59e0b; }

    .kpi-label {
      font-size: 11px;
      font-weight: 700;
      color: #94a3b8;
      letter-spacing: 0.4px;
    }

    .kpi-value {
      margin-top: 6px;
      font-size: 20px;
      font-weight: 800;
    }

    .kpi-box.cyan .kpi-value { color: #38bdf8; }
    .kpi-box.green .kpi-value { color: #10b981; }
    .kpi-box.amber .kpi-value { color: #f59e0b; }

    /* Charts Grid */
    .charts-row {
      display: grid;
      grid-template-columns: 1.62fr 1fr;
      gap: 12px;
      height: 306px;
    }

    .chart-panel {
      background: #0f172a;
      border: 1px solid #334155;
      border-radius: 12px;
      padding: 14px 16px;
      display: flex;
      flex-direction: column;
    }

    .chart-title {
      font-size: 13px;
      font-weight: 700;
      color: #cbd5e1;
      margin-bottom: 12px;
    }

    .bar-list {
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      flex: 1;
    }

    .bar-item {
      display: flex;
      align-items: center;
      font-size: 12px;
    }

    .city-name {
      width: 78px;
      text-align: right;
      padding-right: 10px;
      color: #e2e8f0;
    }

    .bar-track {
      flex: 1;
      display: flex;
      align-items: center;
      border-left: 1px solid #334155;
      padding-left: 2px;
    }

    .bar-fill {
      height: 18px;
      background: #38bdf8;
      border-radius: 2px;
    }

    .bar-fill.top { background: #f59e0b; }

    .bar-val {
      margin-left: 8px;
      font-size: 11.5px;
      font-weight: 700;
      color: #f8fafc;
    }

    /* Donut Chart */
    .donut-wrap {
      flex: 1;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .card-footer {
      background: #0f172a;
      border-radius: 8px;
      padding: 8px;
      text-align: center;
      font-size: 12.5px;
      font-weight: 700;
      color: #94a3b8;
    }
  </style>
</head>
<body>
  <div class="banner">
    <div class="grid-bg"></div>
    <div class="glow"></div>

    <!-- Left Content -->
    <div class="left-col">
      <div>
        <div class="top-pill">PORTFOLIO PROJECT &nbsp;•&nbsp; DATA ANALYTICS</div>
        <div class="title-group">
          <h1>E-Commerce Sales &amp; <span>Profit Analysis</span></h1>
          <p class="subtitle">End-to-End Business Intelligence Solution</p>
          <p class="workflow">Data Cleaning &nbsp;•&nbsp; SQL Querying &nbsp;•&nbsp; Interactive Dashboard</p>
        </div>
        <div class="tool-pills">
          <div class="pill excel">Microsoft Excel</div>
          <div class="pill sql">SQL (SQLite)</div>
          <div class="pill powerbi">Power BI</div>
        </div>
      </div>

      <div class="author-footer">
        <div class="author-name">Md Adib Akter Nahid</div>
        <div class="author-url">github.com/mdadibakternahid/Data-Analytics-Portfolio</div>
      </div>
    </div>

    <!-- Right Dashboard Preview -->
    <div class="dashboard-card">
      <div class="window-header">
        <div class="window-title">
          <span class="dot red"></span>
          <span class="dot yellow"></span>
          <span class="dot green"></span>
          Executive Sales Dashboard
        </div>
        <div class="filter-box">City: All Cities &nbsp;▾</div>
      </div>

      <div class="kpi-row">
        <div class="kpi-box cyan">
          <div class="kpi-label">TOTAL REVENUE</div>
          <div class="kpi-value">64,050 BDT</div>
        </div>
        <div class="kpi-box green">
          <div class="kpi-label">NET PROFIT</div>
          <div class="kpi-value">20,000 BDT</div>
        </div>
        <div class="kpi-box amber">
          <div class="kpi-label">PROFIT MARGIN</div>
          <div class="kpi-value">31.2%</div>
        </div>
      </div>

      <div class="charts-row">
        <!-- Horizontal Bar Chart -->
        <div class="chart-panel">
          <div class="chart-title" style="padding-left: 78px;">Revenue by City (BDT)</div>
          <div class="bar-list">
            <div class="bar-item">
              <span class="city-name">Dhaka</span>
              <div class="bar-track"><div class="bar-fill top" style="width: 74%;"></div><span class="bar-val">27,950</span></div>
            </div>
            <div class="bar-item">
              <span class="city-name">Sylhet</span>
              <div class="bar-track"><div class="bar-fill" style="width: 23%;"></div><span class="bar-val">8,650</span></div>
            </div>
            <div class="bar-item">
              <span class="city-name">Chittagong</span>
              <div class="bar-track"><div class="bar-fill" style="width: 21.8%;"></div><span class="bar-val">8,200</span></div>
            </div>
            <div class="bar-item">
              <span class="city-name">Rajshahi</span>
              <div class="bar-track"><div class="bar-fill" style="width: 15.4%;"></div><span class="bar-val">5,800</span></div>
            </div>
            <div class="bar-item">
              <span class="city-name">Barishal</span>
              <div class="bar-track"><div class="bar-fill" style="width: 15.4%;"></div><span class="bar-val">5,800</span></div>
            </div>
            <div class="bar-item">
              <span class="city-name">Khulna</span>
              <div class="bar-track"><div class="bar-fill" style="width: 13.5%;"></div><span class="bar-val">5,100</span></div>
            </div>
            <div class="bar-item">
              <span class="city-name">Rangpur</span>
              <div class="bar-track"><div class="bar-fill" style="width: 6.8%;"></div><span class="bar-val">2,550</span></div>
            </div>
          </div>
        </div>

        <!-- Supplier Share Donut Chart -->
        <div class="chart-panel">
          <div class="chart-title" style="text-align: center;">Supplier Share</div>
          <div class="donut-wrap">
            <svg width="150" height="150" viewBox="0 0 42 42">
              <circle cx="21" cy="21" r="15.915" fill="transparent" stroke="#38bdf8" stroke-width="5.5" stroke-dasharray="36.7 63.3" stroke-dashoffset="25"></circle>
              <circle cx="21" cy="21" r="15.915" fill="transparent" stroke="#10b981" stroke-width="5.5" stroke-dasharray="23.9 76.1" stroke-dashoffset="-11.7"></circle>
              <circle cx="21" cy="21" r="15.915" fill="transparent" stroke="#f59e0b" stroke-width="5.5" stroke-dasharray="13.7 86.3" stroke-dashoffset="-35.6"></circle>
              <circle cx="21" cy="21" r="15.915" fill="transparent" stroke="#818cf8" stroke-width="5.5" stroke-dasharray="10.3 89.7" stroke-dashoffset="-49.3"></circle>
              <circle cx="21" cy="21" r="15.915" fill="transparent" stroke="#f472b6" stroke-width="5.5" stroke-dasharray="8.4 91.6" stroke-dashoffset="-59.6"></circle>
              <circle cx="21" cy="21" r="15.915" fill="transparent" stroke="#64748b" stroke-width="5.5" stroke-dasharray="7.0 93.0" stroke-dashoffset="-68.0"></circle>
              <text x="21" y="20.5" text-anchor="middle" fill="#f8fafc" font-size="4.6" font-weight="bold">6</text>
              <text x="21" y="24.5" text-anchor="middle" fill="#94a3b8" font-size="2.3">Suppliers</text>
            </svg>
          </div>
        </div>
      </div>

      <div class="card-footer">
        20 Orders &nbsp;&nbsp;•&nbsp;&nbsp; 10 Products &nbsp;&nbsp;•&nbsp;&nbsp; 7 Cities &nbsp;&nbsp;•&nbsp;&nbsp; 6 Suppliers
      </div>
    </div>
  </div>
</body>
</html>
