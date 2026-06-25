<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Team Board</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Inter', sans-serif;
      background-color: #0f1117;
      color: #e2e8f0;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    header {
      width: 100%;
      padding: 28px 40px 0;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-direction: column;
      gap: 6px;
    }

    .logo-row {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      display: inline-block;
    }
    .dot-red    { background: #f33b5e; }
    .dot-yellow { background: #ffcb00; }
    .dot-green  { background: #00ca72; }

    h1 {
      font-size: 1.5rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      color: #f1f5f9;
    }

    .subtitle {
      font-size: 0.85rem;
      color: #64748b;
      font-weight: 400;
      letter-spacing: 0.04em;
      text-transform: uppercase;
    }

    .divider {
      width: 48px;
      height: 2px;
      background: linear-gradient(90deg, #6c63ff, #00ca72);
      border-radius: 2px;
      margin: 14px auto 0;
    }

    main {
      flex: 1;
      width: 100%;
      max-width: 900px;
      padding: 32px 20px 48px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 16px;
    }

    .widget-card {
      background: #1a1d27;
      border: 1px solid #2a2d3a;
      border-radius: 16px;
      padding: 24px;
      width: 100%;
      display: flex;
      justify-content: center;
      box-shadow: 0 8px 40px rgba(0,0,0,0.5);
    }

    .widget-card iframe {
      width: 100%;
      max-width: 770px;
      height: 500px;
      border: 0;
      border-radius: 8px;
      box-shadow: 5px 5px 56px 0px rgba(0,0,0,0.45);
    }

    .status-bar {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.78rem;
      color: #475569;
    }

    .live-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: #00ca72;
      animation: pulse 2s infinite;
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.3; }
    }

    footer {
      padding: 20px;
      font-size: 0.75rem;
      color: #334155;
      text-align: center;
    }

    @media (max-width: 600px) {
      h1 { font-size: 1.2rem; }
      .widget-card { padding: 12px; }
      .widget-card iframe { height: 400px; }
    }
  </style>
</head>
<body>

  <header>
    <div class="logo-row">
      <span class="dot dot-red"></span>
      <span class="dot dot-yellow"></span>
      <span class="dot dot-green"></span>
      <h1>Team Board</h1>
    </div>
    <p class="subtitle">Live Monday.com View</p>
    <div class="divider"></div>
  </header>

  <main>
    <div class="widget-card">
      <iframe
        src="https://view.monday.com/embed/5029436676-134c7595075836baeb9917b30595bcb9?r=apse2"
        width="770"
        height="500"
        style="border: 0; box-shadow: 5px 5px 56px 0px rgba(0,0,0,0.25);"
        allowfullscreen>
      </iframe>
    </div>
    <div class="status-bar">
      <span class="live-dot"></span>
      <span>Live data from monday.com</span>
    </div>
  </main>

  <footer>
    &copy; 2026 Your Team &mdash; Internal Use Only
  </footer>

</body>
</html>
