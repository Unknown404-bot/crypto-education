# HTML Quiz Template

> **Purpose**: One flexible quiz generator that supports multiple choice, calculation, open-ended, and chart-reading questions. Configure via JavaScript — swap questions, enable/disable features. For Phase Reviews, Cumulative Reviews, and spaced repetition.

## When to Use

Generate when assessment protocol calls for an interactive quiz. For simple 3-5 question reviews, use conversation instead.

## Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Phase X Review</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">
<style>
  body { max-width: 700px; margin: 0 auto; padding: 1.5rem; }
  .q-block { margin: 1.5rem 0; padding: 1.2rem; background: var(--pico-card-background-color); border-radius: 8px; }
  .q-block h3 { margin: 0 0 0.5rem; }
  .opts { display: flex; flex-direction: column; gap: 0.3rem; margin-top: 0.5rem; }
  .opts label { display: flex; align-items: center; gap: 0.4rem; padding: 0.6rem; border: 1px solid var(--pico-muted-border-color); border-radius: 6px; cursor: pointer; }
  .opts label:hover { background: var(--pico-secondary-hover-background); }
  .opts input { margin: 0; }
  input[type="number"], textarea { width: 100%; margin-top: 0.5rem; }
  textarea { min-height: 60px; }
  .correct { border-color: #2e7d32 !important; background: #e8f5e9 !important; }
  .incorrect { border-color: #c62828 !important; background: #fbe9e7 !important; }
  .feedback { margin-top: 0.5rem; padding: 0.5rem; border-radius: 6px; display: none; font-weight: 500; }
  .feedback.show { display: block; }
  .feedback.ok { background: #e8f5e9; border: 1px solid #2e7d32; }
  .feedback.no { background: #fbe9e7; border: 1px solid #c62828; }
  .feedback.hint { background: #fff3e0; border: 1px solid #ef6c00; }
  #result { text-align: center; font-size: 1.3rem; padding: 1.5rem; margin-top: 1.5rem; border-radius: 8px; display: none; }
  .chart-wrap { background: #fafafa; padding: 1rem; border-radius: 6px; margin: 0.5rem 0; }
  .chart-wrap canvas { max-width: 100%; max-height: 200px; }
</style>
</head>
<body>
<main class="container">
  <h1>📝 Phase X: Topic Review</h1>
  <p id="instructions">Answer each question. Take your time!</p>
  <div id="quiz"></div>
  <button id="submit">Submit Answers</button>
  <div id="result"></div>
</main>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4"></script>
<script>
// ── CONFIGURE QUIZ HERE ──────────────────────────────
const quizTitle = "Phase 1: Crypto Foundations Review";
const instructions = "Answer each question. Take your time!";
const passThreshold = 80; // percentage for "pass"

// Types: 'mc' (multiple choice), 'calc' (numeric), 'open' (text), 'chart' (chart reading)
const questions = [
  {type:'mc', q:"What does BTC stand for?",
   options:["Bitcoin","Blockchain Token Coin","Binary Trading Coin","Bank Transfer Credit"],
   answer:0, hint:"It's the original cryptocurrency created in 2009."},
  
  {type:'mc', q:"A K-line shows how many prices?",
   options:["2","3","4","5"], answer:2,
   hint:"Think about open, close, high, and low."},
  
  {type:'calc', q:"You have 100 USDT. You buy BTC at 50,000 per coin. How much BTC do you get?",
   answer:0.002, unit:"BTC", tolerance:0.0001,
   hint:"Divide your USDT by the price per BTC."},
  
  {type:'open', q:"In your own words, explain what 'decentralized' means and why it matters for Bitcoin.",
   rubric:"Should mention: no single authority controls it, distributed network, no central point of failure."},
  
  {type:'chart', q:"Look at this price chart. What trend do you see?",
   chartData:[100,102,105,103,108,110,112,115,113,118,120,122],
   options:["Uptrend (higher highs & lows)","Downtrend","Sideways"],
   answer:0, hint:"Follow the peaks and valleys — are they going up, down, or staying flat?"},
];
// ── END CONFIG ───────────────────────────────────────

document.title = quizTitle;
document.querySelector('h1').textContent = '📝 ' + quizTitle;
document.getElementById('instructions').textContent = instructions;

const quizDiv = document.getElementById('quiz');
const submitBtn = document.getElementById('submit');
const resultDiv = document.getElementById('result');
let charts = [];

questions.forEach((item, i) => {
  const div = document.createElement('div');
  div.className = 'q-block';
  let html = `<h3>Q${i+1}. ${item.q}</h3>`;
  
  if (item.type === 'mc' || (item.type === 'chart' && item.options)) {
    html += `<div class="opts">${item.options.map((opt,j) =>
      `<label id="q${i}l${j}"><input type="radio" name="q${i}" value="${j}"> ${opt}</label>`
    ).join('')}</div>`;
  } else if (item.type === 'calc') {
    html += `<input type="number" id="a${i}" placeholder="Enter number" step="any"> <small>${item.unit||''}</small>`;
  } else if (item.type === 'open') {
    html += `<textarea id="a${i}" placeholder="Type your answer..."></textarea>`;
  } else if (item.type === 'chart') {
    html += `<div class="chart-wrap"><canvas id="chart${i}"></canvas></div>`;
    if (item.options) html += `<div class="opts">${item.options.map((opt,j) =>
      `<label id="q${i}l${j}"><input type="radio" name="q${i}" value="${j}"> ${opt}</label>`
    ).join('')}</div>`;
  }
  
  html += `<div class="feedback" id="f${i}"></div>`;
  div.innerHTML = html;
  quizDiv.appendChild(div);
  
  if (item.type === 'chart') setTimeout(() => {
    const ctx = document.getElementById(`chart${i}`).getContext('2d');
    const c = new Chart(ctx, {
      type: 'line', data: { labels: item.chartData.map((_,k)=>`D${k+1}`), datasets: [{label:'Price',data:item.chartData,borderColor:'#017fc0',tension:0.2,pointRadius:3}] },
      options: { responsive:true, plugins:{legend:{display:false}}, scales:{y:{beginAtZero:false}} }
    });
    charts.push(c);
  }, 50);
});

submitBtn.onclick = () => {
  let correct = 0, total = questions.length;
  
  questions.forEach((item, i) => {
    const fb = document.getElementById(`f${i}`);
    let isCorrect = false;
    
    if (item.type === 'mc' || (item.type === 'chart' && item.options)) {
      const sel = document.querySelector(`input[name="q${i}"]:checked`);
      if (!sel) { fb.textContent = `⚠️ Not answered. ${item.hint||''}`; fb.className = 'feedback show hint'; return; }
      isCorrect = parseInt(sel.value) === item.answer;
      fb.textContent = isCorrect ? '✅ Correct!' : `❌ Incorrect. ${item.hint||''}`;
      fb.className = `feedback show ${isCorrect ? 'ok' : 'no'}`;
      if (!isCorrect) document.getElementById(`q${i}l${item.answer}`).classList.add('correct');
    } else if (item.type === 'calc') {
      const val = parseFloat(document.getElementById(`a${i}`).value);
      isCorrect = !isNaN(val) && Math.abs(val - item.answer) < (item.tolerance || 0.01);
      fb.textContent = isCorrect ? `✅ Correct!` : `❌ Answer: ${item.answer} ${item.unit||''}. ${item.hint||''}`;
      fb.className = `feedback show ${isCorrect ? 'ok' : 'no'}`;
    } else if (item.type === 'open') {
      const val = document.getElementById(`a${i}`).value.trim();
      isCorrect = val.length > 10;
      fb.textContent = val.length > 10 ? `📝 Noted. Rubric: ${item.rubric}` : '⚠️ Write more detail.';
      fb.className = `feedback show ${val.length > 10 ? 'ok' : 'hint'}`;
    }
    
    if (isCorrect) correct++;
    document.querySelectorAll(`input[name="q${i}"]`).forEach(r => r.disabled = true);
    if (item.type === 'calc') document.getElementById(`a${i}`).disabled = true;
    if (item.type === 'open') document.getElementById(`a${i}`).disabled = true;
  });
  
  submitBtn.style.display = 'none';
  resultDiv.style.display = 'block';
  const pct = Math.round(correct/total*100);
  resultDiv.style.background = pct >= passThreshold ? '#e8f5e9' : pct >= 50 ? '#fff3e0' : '#fbe9e7';
  resultDiv.style.color = '#333';
  resultDiv.innerHTML = `<strong>${correct}/${total} — ${pct}%</strong><br><small>
    ${pct >= passThreshold ? '✅ Solid! Ready to move on.' : pct >= 50 ? '⚠️ Decent. Review the missed ones.' : '🔄 These need more practice. Let\'s revisit them together.'}</small>`;
};

// ── Flash Card Mode (toggle by adding ?mode=flash to URL) ──
if (location.search.includes('flash')) {
  document.querySelector('h1').textContent = '🃏 ' + quizTitle;
  document.getElementById('instructions').textContent = 'Self-test: think of the answer, then reveal.';
  quizDiv.innerHTML = '';
  submitBtn.textContent = 'Reveal All';
  let revealed = false;
  
  const mcOnly = questions.filter(q => q.type === 'mc');
  mcOnly.forEach((q, i) => {
    const div = document.createElement('div');
    div.className = 'q-block';
    div.innerHTML = `<h3>${i+1}. ${q.q}</h3><p style="color:var(--pico-muted-color);display:none;" class="reveal">→ ${q.options[q.answer]}</p>`;
    div.onclick = () => { div.querySelector('.reveal').style.display = 'block'; };
    quizDiv.appendChild(div);
  });
  
  submitBtn.onclick = () => {
    if (!revealed) { document.querySelectorAll('.reveal').forEach(el => el.style.display = 'block'); submitBtn.textContent = 'Done'; revealed = true; }
    else { resultDiv.style.display = 'block'; resultDiv.style.background = '#e8f5e9'; resultDiv.style.color = '#333'; resultDiv.innerHTML = `Reviewed ${mcOnly.length} cards. ✅`; submitBtn.style.display = 'none'; }
  };
}
</script>
</body>
</html>
```

## Usage

1. **Replace** the `questions` array with actual questions generated from the phase curriculum
2. **Set** `quizTitle` and `instructions` for context
3. **Optional**: append `?mode=flash` to URL to activate flash card mode (MC-only, self-test)

### Question Config Reference

| Field | Types | Description |
|-------|-------|-------------|
| `type` | all | `"mc"` `"calc"` `"open"` `"chart"` |
| `q` | all | Question text |
| `options` | mc, chart | Array of answer choices |
| `answer` | mc, chart, calc | Correct answer index (mc) or numeric value (calc) |
| `hint` | all | Shown when answer is wrong or skipped |
| `unit` | calc | Display unit (e.g., "BTC", "USD") |
| `tolerance` | calc | Acceptable numeric error margin (default 0.01) |
| `rubric` | open | Grading criteria shown after submission |
| `chartData` | chart | Array of numbers for line chart |
