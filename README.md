# color-swatch-widget
Color swatch widget for Notion
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Color Swatch Widget</title>
  <style>
    :root{--bg:#f6f7fb;--radius:12px}
    html,body{height:100%;margin:0;background:var(--bg);font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial}
    .wrap{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:28px}
    .card{width:100%;max-width:480px;background:none;border-radius:var(--radius);padding:0}
    .row{display:flex;gap:10px;align-items:center}
    label{font-size:13px;color:#333;margin-bottom:6px;display:block}
    input[type=text]{flex:1;padding:10px 12px;border-radius:8px;border:1px solid #e6e9f0;font-size:14px}
    button{padding:6px 10px;border-radius:8px;border:0;background:#111;color:#fff;font-weight:600;cursor:pointer}
    .swatch{width:100%;padding-top:100%;position:relative;border-radius:8px;margin-top:16px}
    .swatch-inner{position:absolute;top:0;left:0;right:0;bottom:0;border-radius:8px}
    .color-details{margin-top:20px;text-align:center}
    .color-name{font-size:18px;font-weight:600;margin-bottom:12px;color:#222}
    .editable{border:none;border-bottom:1px dashed #ccc;outline:none;text-align:center;background:transparent;font-size:18px;font-weight:600;color:#222;margin-bottom:12px}
    .lock-btn{margin-bottom:12px;background:none;color:#999;font-size:18px;padding:0;cursor:pointer}
    .values{display:flex;justify-content:center;gap:14px;font-size:14px;color:#333;margin-top:4px;flex-wrap:wrap;margin-bottom:28px}
    .values div{padding:4px 10px;background:#fff;border-radius:8px;border:1px solid #e6e9f0}
    footer{margin-top:14px;font-size:12px;color:#667;text-align:center}
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card" role="application" aria-label="Color swatch widget">
      <div>
        <label for="hex">Enter HEX color</label>
        <div class="row">
          <input id="hex" type="text" inputmode="text" placeholder="#00aaff or 00aaff" aria-label="Hex color input">
          <button id="apply">Show</button>
        </div>
      </div>

      <div class="swatch">
        <div id="swatchInner" class="swatch-inner" style="background:#f6f7fb"></div>
      </div>

      <div class="color-details">
        <button id="lockBtn" class="lock-btn">🔓</button>
        <input id="colorName" class="editable" value="Color Name" aria-label="Editable color name" />
        <div class="values">
          <div id="hexValue">HEX: —</div>
          <div id="rgbValue">RGB: —</div>
          <div id="cmykValue">CMYK: —</div>
        </div>
      </div>

      <footer>Embed this hosted HTML into Notion via /embed.</footer>
    </div>
  </div>

  <script>
    function normalizeHex(raw){
      if(!raw) return null;
      raw = raw.trim();
      if(raw.startsWith('#')) raw = raw.slice(1);
      if(raw.length === 3) raw = raw.split('').map(c=>c+c).join('');
      if(!/^[0-9a-fA-F]{6}$/.test(raw)) return null;
      return raw.toLowerCase();
    }
    function hexToRgb(hex){
      const h = hex.match(/.{2}/g).map(x=>parseInt(x,16));
      return {r:h[0],g:h[1],b:h[2]};
    }
    function rgbToCmyk({r,g,b}){
      const c = 1 - (r / 255);
      const m = 1 - (g / 255);
      const y = 1 - (b / 255);
      const k = Math.min(c, m, y);
      const cmyk = {
        c: Math.round(((c - k) / (1 - k)) * 100) || 0,
        m: Math.round(((m - k) / (1 - k)) * 100) || 0,
        y: Math.round(((y - k) / (1 - k)) * 100) || 0,
        k: Math.round(k * 100)
      };
      return cmyk;
    }

    const input = document.getElementById('hex');
    const apply = document.getElementById('apply');
    const swatchInner = document.getElementById('swatchInner');
    const hexValue = document.getElementById('hexValue');
    const rgbValue = document.getElementById('rgbValue');
    const cmykValue = document.getElementById('cmykValue');
    const colorName = document.getElementById('colorName');
    const lockBtn = document.getElementById('lockBtn');

    let locked = false;
    lockBtn.addEventListener('click', () => {
      locked = !locked;
      colorName.disabled = locked;
      input.disabled = locked;
      lockBtn.textContent = locked ? '🔒' : '🔓';
    });

    function applyHex(raw){
      const norm = normalizeHex(raw);
      if(!norm){
        hexValue.textContent = 'HEX: Invalid'; rgbValue.textContent = 'RGB: —'; cmykValue.textContent = 'CMYK: —';
        swatchInner.style.background = ''; return;
      }
      const rgb = hexToRgb(norm);
      const cmyk = rgbToCmyk(rgb);
      swatchInner.style.background = `#${norm}`;
      hexValue.textContent = `HEX: #${norm}`;
      rgbValue.textContent = `RGB: ${rgb.r}, ${rgb.g}, ${rgb.b}`;
      cmykValue.textContent = `CMYK: ${cmyk.c}%, ${cmyk.m}%, ${cmyk.y}%, ${cmyk.k}%`;
    }

    apply.addEventListener('click', ()=>{ if(!locked) applyHex(input.value); });
    input.addEventListener('keydown', (e)=>{ if(e.key==='Enter' && !locked) applyHex(input.value); });

    (function init(){
      const params = new URLSearchParams(location.search);
      const seed = params.get('hex') || params.get('color');
      if(seed){ input.value = seed; applyHex(seed); }
    })();
  </script>
</body>
</html>
