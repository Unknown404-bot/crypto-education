# HTML Visualization Specs

## Core Requirements

- **Single self-contained file**: Double-click to open, zero local dependencies
- **CDN-first**: All CSS/JS libraries load from CDN; write custom code only when CDN can't satisfy
- **One concept per file**: Don't cram unrelated topics into one HTML
- **Output path**: `storage/../demos/` — resolved via `references/persistence.md` (e.g., `~/.crypto-edu/demos/` in Tier 2). Survives across conversations.
- **Naming**: `<concept>_lesson<number>.html` (e.g., `price_movement_lesson01.html`, `kline_basics_lesson05.html`)
- **Language**: Set `<html lang="...">` to match the student's language. Translate visible text (titles, labels, buttons) into the student's language. Code comments stay in English.

## Tech Stack

| Need | Primary | CDN URL |
|------|---------|---------|
| Page styling | Pico.css v2 | `cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css` |
| Line/bar/pie charts | Chart.js v4 | `cdn.jsdelivr.net/npm/chart.js@4` |
| Candlestick (K-line) | Lightweight Charts v4 | `unpkg.com/lightweight-charts@4.1.3/dist/lightweight-charts.standalone.production.js` |
| Icons | Font Awesome v6 | `cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css` |
| Complex interactivity | Alpine.js | `cdn.jsdelivr.net/npm/alpinejs@3` — see Template 6 |
| Simple interactivity | Vanilla JS | — |

## When to Generate HTML

| Scenario | Tool |
|----------|------|
| K-line / candlestick explanation | Lightweight Charts |
| Moving averages / trend lines | Lightweight Charts or Chart.js |
| Price comparison / indicators | Chart.js |
| Process / strategy walkthrough | Plain HTML + Pico.css |
| Interactive exercises (guess the move, etc.) | Vanilla JS + Pico.css |
| Options payoff diagrams | Chart.js (line with specific shapes) |
| Liquidation price visualization | Chart.js (multi-line + annotation) |
| DeFi pool illustration | Plain HTML + CSS + Pico.css |

## When NOT to Generate HTML

- Pure concepts (dialogue + analogy is enough)
- Features already in Binance App (let student open the app)
- Review of already-understood material (dialogue confirmation is enough)
- Text-based explanations that need no visuals

---

## Template 1: Concept Showcase

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lesson X — Concept Name</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">
<style>
  body { max-width: 800px; margin: 0 auto; padding: 1rem; }
  .card { background: var(--pico-card-background-color); padding: 1.5rem; border-radius: 8px; margin: 1rem 0; }
</style>
</head>
<body>
<main class="container">
  <h1>📈 Lesson X: Concept Name</h1>
  <article class="card">
    <h2>Core Idea</h2>
    <p>Explain it in one sentence</p>
  </article>
  <section>
    <h3>🛒 Real-Life Analogy</h3>
    <p>...</p>
  </section>
  <section>
    <h3>💰 In Trading</h3>
    <p>...</p>
  </section>
</main>
</body>
</html>
```

## Template 2: Chart.js — Line / Bar / Pie

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lesson X — Chart</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">
<style>
  body { max-width: 900px; margin: 0 auto; padding: 1rem; }
  .chart-wrap { position: relative; width: 100%; min-height: 350px; }
</style>
</head>
<body>
<main class="container">
  <h1>📊 Lesson X: Title</h1>
  <p>One-sentence explanation</p>
  <div class="chart-wrap"><canvas id="chart"></canvas></div>
</main>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4"></script>
<script>
new Chart(document.getElementById('chart'), {
  type: 'line',  // 'line' | 'bar' | 'pie'
  data: {
    labels: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri'],
    datasets: [{
      label: 'Price (USD)',
      data: [5, 8, 8, 3, 4],
      borderColor: '#017fc0',
      backgroundColor: 'rgba(1,127,192,0.1)',
      tension: 0.3,
      pointRadius: 5,
    }]
  },
  options: {
    responsive: true,
    maintainAspectRatio: false,
    plugins: { legend: { position: 'top' } },
    scales: {
      y: { beginAtZero: false, title: { display: true, text: 'Price (USD)' } },
      x: { title: { display: true, text: 'Time' } }
    }
  }
});
</script>
</body>
</html>
```

## Template 3: Lightweight Charts — Candlestick (K-Line)

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lesson X — K-Line Chart</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">
<style>
  body { max-width: 1000px; margin: 0 auto; padding: 1rem; }
  #chart { width: 100%; height: 500px; }
</style>
</head>
<body>
<main class="container">
  <h1>🕯️ Lesson X: K-Line Chart</h1>
  <div id="chart"></div>
</main>
<script src="https://unpkg.com/lightweight-charts@4.1.3/dist/lightweight-charts.standalone.production.js"></script>
<script>
const chart = LightweightCharts.createChart(document.getElementById('chart'), {
  width: document.getElementById('chart').clientWidth,
  height: 500,
  layout: { background: { color: '#ffffff' }, textColor: '#333' },
  grid: { vertLines: { color: '#f0f0f0' }, horzLines: { color: '#f0f0f0' } },
  timeScale: { timeVisible: true },
});

const candleSeries = chart.addCandlestickSeries({
  upColor: '#26a69a', downColor: '#ef5350',
  borderUpColor: '#26a69a', borderDownColor: '#ef5350',
  wickUpColor: '#26a69a', wickDownColor: '#ef5350',
});

// Replace dates below with actual lesson dates
candleSeries.setData([
  { time: '2026-01-05', open: 100, high: 110, low: 95,  close: 108 },
  { time: '2026-01-06', open: 108, high: 115, low: 105, close: 112 },
  { time: '2026-01-07', open: 112, high: 113, low: 100, close: 102 },
  { time: '2026-01-08', open: 102, high: 108, low: 98,  close: 106 },
  { time: '2026-01-09', open: 106, high: 120, low: 104, close: 118 },
]);

// Add a moving average line (optional)
// const maLine = chart.addLineSeries({ color: '#2962FF', lineWidth: 2 });
// maLine.setData([...]);
</script>
</body>
</html>
```

## Template 4: Interactive Exercise

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lesson X — Interactive</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">
<style>
  body { max-width: 700px; margin: 0 auto; padding: 1rem; }
  .result { font-size: 1.5rem; text-align: center; padding: 1.5rem; margin: 1rem 0; border-radius: 8px; }
  .up { background: #e8f5e9; color: #2e7d32; }
  .down { background: #fbe9e7; color: #c62828; }
</style>
</head>
<body>
<main class="container">
  <h1>🎮 Lesson X: Interactive Title</h1>
  <p>Instructions for the student</p>
  <div class="grid">
    <button id="btnBuy">Buy</button>
    <button id="btnSell" class="contrast">Sell</button>
  </div>
  <div id="result" class="result">Click a button to start</div>
</main>
<script>
let price = 100;
function act(action) {
  const change = Math.floor(Math.random() * 15);
  price += action === 'buy' ? change : -change;
  const el = document.getElementById('result');
  el.className = `result ${action === 'buy' ? 'up' : 'down'}`;
  el.textContent = `${action === 'buy' ? 'After buying' : 'After selling'}, price is now ${price}`;
}
document.getElementById('btnBuy').onclick = () => act('buy');
document.getElementById('btnSell').onclick = () => act('sell');
</script>
</body>
</html>
```

## Template 5: Options Payoff Diagram (Chart.js)

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lesson X — Options Payoff</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">
<style>
  body { max-width: 800px; margin: 0 auto; padding: 1rem; }
  .chart-wrap { position: relative; width: 100%; min-height: 350px; }
</style>
</head>
<body>
<main class="container">
  <h1>📈 Lesson X: Options Payoff</h1>
  <p>How profit/loss changes with the underlying price at expiry</p>
  <div class="chart-wrap"><canvas id="payoff"></canvas></div>
</main>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4"></script>
<script>
// Call option payoff at expiry: premium=5, strike=100
const strike = 100, premium = 5;
const prices = [80, 85, 90, 95, 100, 105, 110, 115, 120];
const payoff = prices.map(p => Math.max(0, p - strike) - premium);

new Chart(document.getElementById('payoff'), {
  type: 'line',
  data: {
    labels: prices,
    datasets: [{
      label: 'Call Option P&L',
      data: payoff,
      borderColor: '#017fc0',
      backgroundColor: 'rgba(1,127,192,0.1)',
      fill: true,
      pointRadius: 4,
    }]
  },
  options: {
    responsive: true,
    maintainAspectRatio: false,
    plugins: {
      title: { display: true, text: 'Call Option Payoff at Expiry' }
    },
    scales: {
      x: { title: { display: true, text: 'Underlying Price at Expiry' } },
      y: { title: { display: true, text: 'Profit / Loss' } }
    }
  }
});
</script>
</body>
</html>
```

## Template 6: Alpine.js — Position Size Calculator

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lesson X — Position Size Calculator</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">
<style>
  body { max-width: 600px; margin: 0 auto; padding: 1rem; }
  .result { font-size: 1.2rem; text-align: center; padding: 1rem; margin: 1rem 0; border-radius: 8px; background: var(--pico-card-background-color); }
</style>
</head>
<body x-data="calculator()">
<main class="container">
  <h1>🧮 Position Size Calculator</h1>
  <p>Enter your trade details to see the recommended position size.</p>

  <label>Account Balance (USD)
    <input type="number" x-model.number="balance" placeholder="e.g. 5000">
  </label>
  <label>Risk Per Trade (%)
    <input type="number" x-model.number="riskPercent" placeholder="e.g. 2">
  </label>
  <label>Entry Price (USD)
    <input type="number" x-model.number="entryPrice" placeholder="e.g. 100">
  </label>
  <label>Stop-Loss Price (USD)
    <input type="number" x-model.number="stopPrice" placeholder="e.g. 95">
  </label>

  <div class="result" x-show="positionSize > 0">
    <strong>Position Size:</strong>
    <span x-text="positionSize.toFixed(2)"></span> units
    <br>
    <small>Max Risk: $<span x-text="maxRisk.toFixed(2)"></span></small>
  </div>
</main>
<script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3"></script>
<script>
function calculator() {
  return {
    balance: 5000,
    riskPercent: 2,
    entryPrice: 100,
    stopPrice: 95,
    get maxRisk() {
      return this.balance * (this.riskPercent / 100);
    },
    get positionSize() {
      const riskPerUnit = Math.abs(this.entryPrice - this.stopPrice);
      return riskPerUnit > 0 ? this.maxRisk / riskPerUnit : 0;
    }
  };
}
</script>
</body>
</html>
```
