<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#0b1020">
<title>Wild Trading</title>
<script src="https://unpkg.com/lightweight-charts@4.1.3/dist/lightweight-charts.standalone.production.js"></script>
<style>
  body { margin:0; background:#0b1020; color:#e8ecf7; font-family:system-ui,sans-serif; }
  header { display:flex; gap:6px; padding:8px; align-items:center; flex-wrap:wrap; background:#151b30; }
  select, button, input, textarea { background:#1e2640; color:#e8ecf7; border:1px solid #333; border-radius:6px; padding:6px; font-size:14px; }
  button { cursor:pointer; }
  #chart { width:100%; height:55vh; }
  #status { font-size:12px; opacity:.7; padding:4px 8px; }
  .tabs { display:flex; gap:6px; padding:6px 8px; }
  #editor { width:calc(100% - 16px); margin:0 8px; height:25vh; font-family:monospace; font-size:13px; box-sizing:border-box; }
  #log { font-size:12px; padding:6px 8px; white-space:pre-wrap; color:#f5b400; min-height:1em; }
</style>
</head>
<body>

<header>
  <select id="sym">
    <option value="cryBTCUSD">BTC/USD</option>
    <option value="frxXAUUSD">XAU/USD (Or)</option>
    <option value="R_100">Volatility 100</option>
  </select>
  <select id="gran">
    <option value="60">1 min</option>
    <option value="300">5 min</option>
    <option value="900">15 min</option>
    <option value="3600">1 h</option>
  </select>
  <input id="appid" placeholder="app_id Deriv" size="8" value="1089">
  <button id="go">Connecter</button>
</header>

<div id="status">Déconnecté</div>
<div id="chart"></div>

<div class="tabs">
  <button id="runInd">Appliquer l'indicateur</button>
  <button id="clearInd">Effacer</button>
</div>

<textarea id="editor" spellcheck="false">
// Votre indicateur : la fonction doit s'appeler indicator.
// Elle reçoit "candles" (tableau de {time, open, high, low, close})
// et doit retourner un tableau de {time, value}.
function indicator(candles) {
  const n = 20, out = [];
  for (let i = n - 1; i < candles.length; i++) {
    let s = 0;
    for (let j = i - n + 1; j <= i; j++) s += candles[j].close;
    out.push({ time: candles[i].time, value: s / n });
  }
  return out;
}
</textarea>
<div id="log"></div>

<script>
  const chart = LightweightCharts.createChart(document.getElementById('chart'), {
    layout: { background: { color: '#0b1020' }, textColor: '#e8ecf7' },
    grid: { vertLines: { color: '#1e2640' }, horzLines: { color: '#1e2640' } },
    timeScale: { timeVisible: true, secondsVisible: false }
  });
  const candleSeries = chart.addCandlestickSeries({
    upColor: '#2ecc71', downColor: '#e74c3c',
    wickUpColor: '#2ecc71', wickDownColor: '#e74c3c', borderVisible: false
  });

  let candles = [];
  let indSeries = null;
  let ws = null;

  const $ = id => document.getElementById(id);
  const setStatus = t => $('status').textContent = t;
  const log = t => $('log').textContent = t;

  function connect() {
    if (ws) ws.close();
    const sym = $('sym').value;
    const gran = +$('gran').value;
    const appid = $('appid').value.trim() || '1089';
    candles = [];
    candleSeries.setData([]);
    setStatus('Connexion...');

    ws = new WebSocket('wss://ws.derivws.com/websockets/v3?app_id=' + encodeURIComponent(appid));

    ws.onopen = () => {
      setStatus('Connecté, chargement...');
      ws.send(JSON.stringify({
        ticks_history: sym, adjust_start_time: 1, count: 300,
        end: 'latest', start: 1, style: 'candles',
        granularity: gran, subscribe: 1
      }));
    };

    ws.onmessage = e => {
      const m = JSON.parse(e.data);
      if (m.error) { setStatus('Erreur : ' + m.error.message); return; }

      if (m.msg_type === 'candles') {
        candles = m.candles.map(c => ({
          time: c.epoch, open: +c.open, high: +c.high, low: +c.low, close: +c.close
        }));
        candleSeries.setData(candles);
        setStatus('En direct : ' + sym);
        if (indSeries) applyIndicator(false);
      }

      if (m.msg_type === 'ohlc') {
        const o = m.ohlc;
        const c = { time: +o.open_time, open: +o.open, high: +o.high, low: +o.low, close: +o.close };
        const last = candles[candles.length - 1];
        if (last && last.time === c.time) candles[candles.length - 1] = c;
        else candles.push(c);
        candleSeries.update(c);
        if (indSeries) applyIndicator(false);
      }
    };

    ws.onclose = () => setStatus('Déconnecté');
    ws.onerror = () => setStatus('Erreur de connexion');
  }

  function applyIndicator(showLog = true) {
    try {
      const code = $('editor').value;
      const fn = new Function(code + '\nreturn indicator;')();
      const data = fn(candles);
      if (!indSeries) indSeries = chart.addLineSeries({ color: '#f5b400', lineWidth: 2 });
      indSeries.setData(data);
      if (showLog) log('Indicateur appliqué (' + data.length + ' points)');
    } catch (err) {
      log('Erreur dans le code : ' + err.message);
    }
  }

  function clearIndicator() {
    if (indSeries) { chart.removeSeries(indSeries); indSeries = null; }
    log('');
  }

  $('go').addEventListener('click', connect);
  $('runInd').addEventListener('click', () => applyIndicator(true));
  $('clearInd').addEventListener('click', clearIndicator);

  window.addEventListener('resize', () =>
    chart.applyOptions({ width: $('chart').clientWidth }));

  connect();
</script>
</body>
</html>
