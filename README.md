[index (1).html](https://github.com/user-attachments/files/36356536/index.1.html)
[pin (2).js](https://github.com/user-attachments/files/36356449/pin.2.js)
# asset[tokenlist.js](https://github.com/user-attachments/files/36356450/tokenlist.js)
[index - 2026-12-15T045344.500.html](https://github.com/user-attachments/files/36356453/index.-.2026-12-15T045344.500.html)
[assets.js](https://github.com/user-attachments/files/36356451/assets.js)
<!doctype html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Token Güncelleme Makinesi</title>
<script src="https://cdn.jsdelivr.net/npm/ethers@6.13.4/dist/ethers.umd.min.js"></script>
<style>
:root {
  --bg: #040713; --p: #10183ae8; --a: #6df2ff; --b: #a77dff; --ok: #5df0ae; --bad: #ff6d93; --m: #b2c1e8;
}
* { box-sizing: border-box; }
body {
  margin: 0; min-height: 100vh; color: #f8faff; font: 14px system-ui, sans-serif;
  background: radial-gradient(circle at 50% -10%, #33247c, #070a1d 42%, #02030a);
  overflow-x: hidden;
}

.star {
  position: fixed; inset: 0; pointer-events: none; opacity: .48; z-index: 0;
  background-image: radial-gradient(#fff 1.5px, transparent 1.5px), radial-gradient(#69ebff 1px, transparent 1px);
  background-size: 91px 91px, 157px 157px;
  animation: twinkle 4s infinite alternate ease-in-out;
}
@keyframes twinkle {
  0% { opacity: 0.2; transform: scale(1); }
  50% { opacity: 0.6; transform: scale(1.02); }
  100% { opacity: 0.3; transform: scale(1); }
}

.app { position: relative; max-width: 1340px; margin: auto; padding: 20px; z-index: 10; }
.nav, .card {
  background: linear-gradient(135deg, #fff1, #766cff13); border: 1px solid #a9eaff47;
  border-radius: 20px; backdrop-filter: blur(18px); box-shadow: inset 0 1px #fff4, 0 20px 58px #0008;
}
.nav { display: flex; justify-content: space-between; align-items: center; padding: 13px 17px; gap: 12px; flex-wrap: wrap; }
.brand { font-weight: 900; letter-spacing: 1.2px; display: flex; align-items: center; }
.brand:before { content: '◇'; color: var(--a); font-size: 25px; margin-right: 7px; }
.brand small { display: block; color: var(--m); font-size: 10px; margin-top: 2px; }

.time-machine {
  text-align: right; border-right: 2px solid var(--b); padding-right: 15px; margin-right: 5px;
}
.time-machine-title { font-size: 10px; color: var(--a); letter-spacing: 1px; text-transform: uppercase; margin-bottom: 3px; }
.time-machine-clock { font-size: 18px; font-weight: 900; text-shadow: 0 0 10px var(--a); color: #fff; }
.time-machine-date { font-size: 11px; color: var(--m); }

.lang-select {
  background: #081025; color: #f4f6ff; border: 1px solid #5467a6; border-radius: 10px; padding: 8px 10px;
  font-size: 13px; cursor: pointer; outline: none;
}
.lang-select option { background: #081025; color: #f4f6ff; }

.row, .actions { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
input, button {
  border: 1px solid #475b9a; border-radius: 10px; padding: 10px; background: #081025; color: #f4f6ff; width: 100%;
}

button {
  border: 0; background: linear-gradient(105deg, var(--a), var(--b)); color: #061328; font-weight: 900; cursor: pointer; transition: 0.2s;
}
button:hover { filter: brightness(1.2); box-shadow: 0 0 15px rgba(109, 242, 255, 0.4); }
button.alt { background: #202b58; color: #fff; border: 1px solid #5467a6; }
button.red { background: #8b1e3f; color: #ffd9e5; }
button.red:hover { background: #b91c1c; }
button.green { background: #10b981; color: #fff; }
button.purple { background: linear-gradient(105deg, var(--b), #7c3aed); color: #fff; }

.hero { text-align: center; padding: 43px 10px 25px; }
.hero b { font-size: 11px; letter-spacing: 3px; color: var(--a); }
h1 {
  font-size: clamp(31px, 5vw, 59px); margin: 9px;
  background: linear-gradient(90deg, #fff, #7eefff, #af8dff); color: transparent; background-clip: text;
}
.hero p, .card p, .out { color: var(--m); line-height: 1.6; }
.grid { display: grid; grid-template-columns: repeat(12, 1fr); gap: 14px; }
.card { grid-column: span 4; padding: 17px; overflow: hidden; display: flex; flex-direction: column; }
.wide { grid-column: span 8; }
.all { grid-column: span 12; }
.card h3 { margin: 0 0 12px; border-bottom: 1px solid #a9eaff22; padding-bottom: 8px; color: #fff; }

.drop {
  border: 2px dashed #6cecff9a; border-radius: 15px; text-align: center; padding: 20px;
  cursor: pointer; background: #08132a99; transition: 0.3s; flex-grow: 1; display: flex; flex-direction: column; justify-content: center;
}
.drop:hover { background: #0b1a3899; }
.drop.good { border-color: var(--ok); box-shadow: 0 0 24px #5df0ae35; }
.drop.bad { border-color: var(--bad); }
.tick { display: none; font-size: 26px; color: var(--ok); margin-bottom: 5px; }
.good .tick { display: block; }
.preview { display: none; max-height: 105px; max-width: 105px; border-radius: 16px; margin: 9px auto; box-shadow: 0 5px 15px rgba(0,0,0,0.5); }
.good .preview { display: block; }
.hidden { display: none !important; }

.badge {
  display: inline-block; padding: 3px 10px; border-radius: 20px; font-size: 12px; font-weight: bold; background: #131c36; border: 1px solid #475b9a; color: var(--m);
}
.badge.active { background: #166534; border-color: #22c55e; color: #fff; }
.badge.inactive { background: #8b1e3f; border-color: #ff6d93; color: #ffd9e5; }

.expl { font-size: 10px; color: #94a3b8; display: block; margin-top: 8px; line-height: 1.3; font-weight: normal;}

.gate {
  position: fixed; z-index: 99; inset: 0; display: grid; place-items: center; text-align: center;
  background: radial-gradient(circle, #24206b, #060718 50%, #010207);
}

.ufo {
  width: 260px; height: 95px; border-radius: 50%; margin: auto; position: relative;
  background: radial-gradient(ellipse at top, #e2e8f0 0%, #94a3b8 35%, #475569 70%, #0f172a 100%);
  box-shadow: inset 0 -15px 25px rgba(0,0,0,0.9), 0 35px 50px rgba(0,0,0,0.9), 0 0 45px rgba(109, 242, 255, 0.4);
  border-bottom: 2px solid #1e293b;
  animation: land 1.8s ease-out, hover 2.6s 1.8s ease-in-out infinite;
}
.ufo:before {
  content: ''; position: absolute; width: 110px; height: 60px; left: 75px; top: -42px;
  border: 2px solid rgba(255,255,255,0.4); border-radius: 50% 50% 15% 15%;
  background: linear-gradient(180deg, rgba(175, 240, 255, 0.7) 0%, rgba(50, 150, 200, 0.2) 100%);
  box-shadow: inset 0 12px 25px rgba(255,255,255,0.9), 0 0 25px rgba(109,242,255,0.7); backdrop-filter: blur(8px);
}
.ufo:after {
  content: ''; position: absolute; bottom: -6px; left: 30px; width: 200px; height: 18px; border-radius: 50%;
  background: repeating-conic-gradient(from 0deg, #ff2a6d 0 15deg, #05d9e8 15deg 30deg, #f1c40f 30deg 45deg);
  filter: blur(4px) brightness(1.5); box-shadow: 0 0 20px #05d9e8; animation: rainbow .8s linear infinite;
}

@keyframes land { from { opacity: 0; transform: translateY(-110vh) scale(.4); } }
@keyframes hover { 50% { transform: translateY(-12px); } }
@keyframes rainbow { to { filter: blur(4px) brightness(1.5) hue-rotate(360deg); } }

#toast {
  display: none; position: fixed; z-index: 100; right: 18px; bottom: 18px;
  max-width: 390px; padding: 15px; border-radius: 11px; background: #182756; border: 1px solid var(--a);
  box-shadow: 0 10px 30px rgba(0,0,0,0.8); font-weight: bold; color: #fff; word-break: break-word;
}
.owner { border-color: #a77dff; }
.api-badge { background: #10183a; border: 1px solid #a77dff; padding: 10px; border-radius: 8px; font-size: 12px; color: #d4c4ff; display: inline-block; margin-bottom: 15px;}

/* Audit Log Panel */
.audit-log {
  max-height: 400px; overflow-y: auto; background: rgba(0,0,0,0.4); border-radius: 10px; border: 1px solid #1e293b; padding: 12px;
  font-family: 'Courier New', monospace; font-size: 12px; line-height: 1.7;
}
.audit-entry { padding: 6px 0; border-bottom: 1px solid #1e293b33; display: flex; gap: 8px; align-items: flex-start; }
.audit-entry:last-child { border-bottom: none; }
.audit-time { color: var(--a); white-space: nowrap; min-width: 65px; }
.audit-type { font-weight: bold; white-space: nowrap; min-width: 90px; }
.audit-type.connect { color: var(--ok); }
.audit-type.inspect { color: var(--a); }
.audit-type.pay { color: #f1c40f; }
.audit-type.update { color: var(--b); }
.audit-type.admin { color: #ff6d93; }
.audit-type.send { color: #f97316; }
.audit-type.error { color: #ef4444; }
.audit-type.cancel { color: #ef4444; }
.audit-msg { color: var(--m); word-break: break-word; }
.audit-tx a { color: var(--a); text-decoration: none; word-break: break-all; }
.audit-tx a:hover { text-decoration: underline; }

.admin-section {
  border: 1px solid #a77dff55; border-radius: 15px; padding: 15px; margin-top: 10px; background: rgba(167, 125, 255, 0.05);
}
.admin-section h4 { color: var(--b); margin: 0 0 10px; font-size: 14px; }
.field-group { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; margin-bottom: 10px; }
.field-group input { width: auto; flex: 1; min-width: 200px; }
.field-group button { width: auto; }

.token-info-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 10px; margin-top: 10px; }
.token-info-item { background: rgba(0,0,0,0.3); padding: 10px; border-radius: 8px; border: 1px solid #1e293b; }
.token-info-item label { font-size: 11px; color: var(--a); display: block; margin-bottom: 4px; }
.token-info-item span { color: #fff; font-size: 12px; word-break: break-all; }

@media(max-width:760px) {
  .card, .wide { grid-column: span 12; }
  .app { padding: 11px; }
  .nav { align-items: flex-start; flex-direction: column; }
  .nav .row { justify-content: flex-end; width: 100%; }
  .time-machine { border-right: none; border-bottom: 1px solid var(--b); padding-bottom: 10px; margin-bottom: 10px; width: 100%; text-align: center; }
}
</style>
<style>
.gate{overflow:auto}
#v5Steps{margin:16px auto 0;max-width:400px;text-align:left;font-size:13px}
.v5s{display:flex;gap:10px;padding:7px 0;border-bottom:1px solid #1e293b;color:var(--m)}
.v5s i{width:12px;height:12px;border-radius:50%;margin-top:3px;flex:none;background:#2a3358;box-shadow:inset 0 0 0 1px #5467a6}
.v5s.ok i{background:var(--ok)}.v5s.wait i{background:#ffd166;animation:twinkle 1s infinite alternate}.v5s.bad i{background:var(--bad)}
.v5s.bad span{color:#ffd9e5}.v5s b{color:#fff;min-width:120px;font-weight:600}.v5s span{word-break:break-word}
#v5Note{max-width:400px;margin:14px auto 0;font-size:11px;line-height:1.5;color:#94a3b8}
#v5Prev{display:flex;gap:12px;align-items:flex-end;justify-content:center;margin:8px 0;font-size:10px;color:var(--m)}
#v5Prev img{border-radius:6px;background:#081025;border:1px solid #475b9a}
#v5Wal:not(:empty){display:flex;gap:8px;flex-wrap:wrap;justify-content:center;max-width:420px;margin:12px auto 0}
#v5Wal button{width:auto;padding:8px 14px;display:inline-flex;gap:8px;align-items:center}
#v5Open:empty{display:none}
#v5Open{max-width:420px;margin:16px auto 0;font-size:12px;color:var(--m)}
.v5oh{margin-bottom:10px;line-height:1.5}
.v5or{display:flex;gap:8px;flex-wrap:wrap;justify-content:center}
.v5or button,.v5app{width:auto;padding:10px 14px;border-radius:10px;font-size:13px}
.v5app{display:inline-block;border:1px solid #5467a6;background:#081025;color:#f4f6ff;text-decoration:none;font-weight:700}
.v5app:hover{border-color:var(--a)}
.v5on{margin-top:10px;font-size:11px;line-height:1.5;color:#94a3b8}
#v5Open input{margin-top:8px}
</style>
<style>
/* ===== Resim Oluşturucu kartı · kaynak paneli · cüzdan yetkisi ===== */
#rcCard [hidden]{display:none!important}
.rc-box{display:block;padding:18px 12px;border:2px dashed #6cecff9a;border-radius:14px;background:#08132a99;text-align:center;cursor:pointer;font-size:13px;color:#f4f6ff;transition:.2s}
.rc-box:hover,.rc-box:focus,.rc-box.on{border-color:var(--a);outline:0;background:#0b1a3899}
.rc-row{display:flex;gap:8px;margin:10px 0 4px}
.rc-row input{flex:1;min-width:0}
.rc-row button{width:auto;white-space:nowrap}
#rcM{min-height:20px;margin:6px 0;color:var(--m);font-size:12px;line-height:1.5;word-break:break-word}
#rcM.bad{color:var(--bad)}
#rcBar{display:flex;gap:10px;align-items:center;flex-wrap:wrap;margin:6px 0 4px}
#rcBar label{display:flex;gap:6px;align-items:center;cursor:pointer;font-size:13px}
#rcBar input[type=checkbox]{width:auto}
#rcBar button{width:auto;padding:8px 12px;font-size:12px}
#rcNote{font-size:11px;color:#94a3b8;line-height:1.4;margin:2px 0 6px}
#rcOut{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:10px;margin:8px 0 0}
.rc-it{padding:10px;border:1px solid #1e293b;border-radius:12px;background:rgba(0,0,0,.3);text-align:center;font-size:12px}
.rc-pv{height:100px;display:grid;place-items:center;margin-bottom:6px;border-radius:8px;background:repeating-conic-gradient(#1b2744 0 25%,#142038 0 50%) 0 0/16px 16px}
.rc-it small{display:block;margin:2px 0 8px;color:var(--m);font-size:10px;line-height:1.4}
.rc-bt{display:flex;gap:6px;justify-content:center;flex-wrap:wrap}
.rc-bt a{display:inline-block;padding:6px 10px;border:1px solid var(--a);border-radius:8px;background:var(--a);color:#04202a;font:700 11px system-ui,sans-serif;text-decoration:none}
.rc-bt a.alt{background:transparent;color:var(--a)}
.rc-w{color:#f1c40f}
.src-out{font-size:11px;color:var(--m);line-height:1.5;margin-bottom:8px}
.src-row{display:flex;gap:10px;align-items:center;margin-top:6px;padding:8px;border:1px solid #334155;border-radius:10px;background:#0a1226}
.src-row img{width:44px;height:44px;object-fit:contain;border-radius:10px;background:#000;flex:none}
.src-row .src-no{width:44px;text-align:center;flex:none}
.src-row>div{flex:1;min-width:0;word-break:break-all}
.src-row button{width:auto;padding:6px 10px;font-size:11px;flex:none}
.wl-note{font-size:11px;color:#94a3b8;line-height:1.5;margin:0 0 8px}
#wlOut{font-size:12px;color:var(--m);line-height:1.7;margin-top:6px;word-break:break-word}
</style>
<link rel="icon" type="image/png" sizes="32x32" href="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAAkFBMVEV2ZD5/akGAXiqGc0YAAAByVymHaDLZuXMqHQw1JRCXdTmqiUtLNhjkwnlkTCTx0otYQh64llTIqmt8YjPpyoPDm1BcRiHMpluPd0ehfTzgvnVvVjJuWTisk1+vl2GEbUKBbUKXgFKngj6ji1mHcUeslGDewYBCLhRjRx9jTSt2W0FwZDuVf1GhfkCjjFpdRi5D39rqAAAAMHRSTlMp//8oAP///f/////////////0//7///////8OM9DR/yaI/7tL//7//wwTFYf/wQvyC1EoAAACW0lEQVR42mVTWXbbMAxU2wAQCVLiot27HTt7ev/bdei8xGnLDz+LHAwGwKC6+zovh22SrpO0PTzfbqvPP+uNxNwMFAbKUTbrfwBP7zJl6jP3zD0dwySn1XfAOumglqmhcgLPnDXtb4B72ZHSQORMXRtH1LClndx/AtZCfAwUahxnHH7xYS3J/gOwSju2DeH+wfaL9z0DAxLepacr4F1JA4GafdfidF6Qi5oj6akA1pLnQMYQzwuTLm8/aWQKBlka+QXAZuKMeOPMqNEvKj7aaAIirJ02d9WLNLaBPhOYY1tydG1PjHrCAJ2r6hCZi0BdPHnLADB7Fq8Qyvb8Wm0zExSYKMKdXgHa2TiqQSU5b6tEPTQ7ZinhXdd733rmkXPt8JQqGZggkHsAylsvrRe2Y8+1QdeluoRcJNhO/Gx7T5Gkt7MfOwsRdrhUF0yvNnWUthXIExJvaRy7MQIQ86USV1LUJN3ox0eUIp5m6SEZKewgEGmLyDpF3yaneNKH2HkVU7vGQuQ2a2m0YTTC2xFlQoUsb0VCsLxFo2gmgB8cjT4Rp9ykZQQp+sB8PlTPMANa/fgIL6iSqx3HiHkHMzTaoNUY1hGtRKXTmKzRGBzYeYBEpjKs4icLs3EtdhIWTLHlptOaAJB1McxJGUlcLd4rRqIo1C8RJfCHYe5+px9H+LmWBikyL6STqjq2u7T6MO1eaIYpGezQMJiAohpFguqb7Rldu9l+QOnfbA+OpCUkXxenyYXwr8WB9U8yER3ZKls7U8bqPf2zvPuNnDO4sb/5/P/yXllev9Z/dbv9A/ukMUrPJHZsAAAAAElFTkSuQmCC">
<link rel="apple-touch-icon" href="data:image/png;base64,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">
<meta name="theme-color" content="#2a1d0c">
</head>
<body>
<div class="star"></div>

<div class="gate" id="gate">
  <div>
    <div class="ufo"></div>
    <h2 data-i18n="gateTitle">TOKEN GÜNCELLEME MERKEZİ</h2>
    <p data-i18n="gateDesc">Güç artık sende. Cüzdanını bağla ve kontrolü eline al.</p>
    <button id="gateConnect" style="width: auto; padding: 12px 30px; font-size: 16px;" data-i18n="connectWallet">CÜZDANI BAĞLA</button>
  </div>
</div>

<main class="app">
  <nav class="nav">
    <div>
      <div class="brand">GÜROK SATOSHI</div>
      <small style="color:var(--m); font-size:10px; margin-left:25px;" data-i18n="brandSubtitle">TOKEN LOGO & METADATA GÜNCELLEME MAKİNESİ</small>
    </div>
    
    <div class="row" style="flex:1; justify-content: flex-end;">
      <select class="lang-select" id="langSelect">
        <option value="tr">🇹🇷 Türkçe</option>
        <option value="de">🇩🇪 Deutsch</option>
        <option value="en">🇬🇧 English</option>
        <option value="it">🇮🇹 Italiano</option>
        <option value="es">🇪🇸 Español</option>
        <option value="ru">🇷🇺 Русский</option>
        <option value="ar">🇸🇦 العربية</option>
        <option value="zh">🇨🇳 中文</option>
        <option value="ja">🇯🇵 日本語</option>
      </select>
      <div class="time-machine">
        <div class="time-machine-title" data-i18n="timeMachine">⏳ Zaman Makinesi</div>
        <div class="time-machine-clock" id="tmClock">--:--:--</div>
        <div class="time-machine-date" id="tmDate">-- -- ----</div>
      </div>
      <button class="alt" id="connect" style="width: auto;" data-i18n="walletWaiting">Cüzdan Bekleniyor...</button>
    </div>
  </nav>
  
  <section class="hero">
    <b data-i18n="heroBadge">LOGO · METADATA · WEB SİTESİ · SOSYAL MEDYA · DOKÜMAN</b>
    <h1 data-i18n="heroTitle">Token Güncelleme Makinesi</h1>
    <p data-i18n="heroDesc">Token adresinizi girin, hizmet bedelini ödeyin ve bilgilerinizi zincire işleyin.</p>
  </section>

  <section class="grid">
    <!-- 1. Adım: Token Durumu -->
    <article class="card wide">
      <h3 data-i18n="step1Title">1. Token Durumu & Hizmet Hakkı</h3>
      <p data-i18n="step1Desc">Sözleşme adresini girin, mevcut durumu inceleyin ve aktif hizmet hakkı kazanın.</p>
      <div class="actions" style="margin-bottom: 15px;">
        <input id="token" placeholder="0x... Token Sözleşme Adresi" data-i18n-ph="tokenPlaceholder" style="width: 100%;">
      </div>
      <div class="actions" style="display: flex; gap: 10px;">
        <button id="inspect" style="flex: 1;" data-i18n="inspectBtn">Token Durumunu İncele</button>
        <button id="pay" class="green" style="flex: 1;" data-i18n="payBtn">Hizmet Hakkı Al (<span id="feeBadge">-- USDT</span>)</button>
      </div>

      <!-- İNCELEME BÖLÜMÜ (AÇIKLAMALI) -->
      <div class="out" id="result" style="margin-top: 15px; padding: 15px; background: rgba(0,0,0,0.4); border-radius: 8px; border: 1px solid #1e293b;">
        <div style="display:flex; justify-content:space-between; text-align:center; gap: 10px;">
          <div style="flex: 1;">
            <label style="font-weight: bold; color: #fff;" data-i18n="stRegisteredLabel">Kayıtlı mı?</label>
            <div id="stRegistered" style="margin-top: 5px;"><span class="badge">-</span></div>
            <span class="expl" data-i18n="stRegisteredExpl">Token adresinizin sistemimize daha önce eklenip eklenmediğini gösterir.</span>
          </div>
          <div style="flex: 1; border-left: 1px solid #334155; border-right: 1px solid #334155; padding: 0 10px;">
            <label style="font-weight: bold; color: #fff;" data-i18n="stActiveLabel">Aktif mi?</label>
            <div id="stActive" style="margin-top: 5px;"><span class="badge">-</span></div>
            <span class="expl" data-i18n="stActiveExpl">Token'ın şu anda sistem üzerinde işlem görebilir durumda olup olmadığını belirtir.</span>
          </div>
          <div style="flex: 1;">
            <label style="font-weight: bold; color: #fff;" data-i18n="stRightLabel">Hizmet Hakkı</label>
            <div id="stRight" style="margin-top: 5px;"><span class="badge" data-i18n="stNotChecked">Kontrol edilmedi</span></div>
            <span class="expl" data-i18n="stRightExpl">Bu cüzdanın, seçili token için ödenmiş bir güncelleme yetkisi olup olmadığını gösterir.</span>
          </div>
        </div>
      </div>
      <div class="out" id="ownerOut" style="margin-top: 10px; font-size: 13px; font-weight: bold; color: var(--ok);"></div>
    <div class="card" id="rcCard" style="margin-top:14px;grid-column:auto">
      <h3>🖼️ Resim Oluşturucu</h3>
      <p style="font-size:12px;margin:0 0 10px">Görseli seçin, sürükleyin ya da yapıştırın (Ctrl+V). 32 · 256 · 500 · 512 px olarak PNG ve SVG üretilir. Dosya tarayıcınızdan çıkmaz.</p>
      <label class="rc-box" id="rcDz" tabindex="0">📁 Dosya seç · sürükle-bırak · yapıştır<input id="rcF" type="file" accept="image/*,.svg" hidden></label>
      <div class="rc-row"><input id="rcU" type="url" placeholder="Ya da logo adresi: https://…" aria-label="Logo adresi" autocomplete="off" spellcheck="false"><button class="alt" id="rcGu" type="button">Yükle</button></div>
      <div id="rcM" role="status" aria-live="polite"></div>
      <div id="rcBar" hidden>
        <label><input id="rcFp" type="checkbox" checked> PNG</label>
        <label><input id="rcFs" type="checkbox" checked> SVG</label>
        <button id="rcZip" type="button">⬇ ZIP indir</button>
        <button id="rcUse" type="button" class="alt">⬆ 512 px'i logo yap</button>
      </div>
      <div id="rcNote"></div>
      <div id="rcOut"></div>
    </div>
    </article>

    <!-- 2. Adım: Logo -->
    <article class="card">
      <h3 data-i18n="step2Title">2. Logo (IPFS) & Metadata</h3>
      <div id="drop" class="drop">
        <span class="tick">✓</span>
        <img id="preview" class="preview">
        <b id="dropText" data-i18n="dropText">Logoyu sürükle veya seç</b>
        <p id="logoResult" data-i18n="logoResultDefault">Tam 512×512 px · Max 5 MB</p>
        <input class="hidden" id="file" type="file" accept="image/png,image/jpeg,image/webp">
      </div>
      <button id="btnUserLogo" class="hidden" onclick="userUpdateLogo()" style="margin-top: 12px;" data-i18n="btnLogoUpdate">Logoyu Zincire İşle (IPFS)</button>
      <div style="margin-top:12px;padding:10px;border:1px solid #6df2ff;border-radius:8px;background:#111b30;">
        <label style="font-size:12px;color:#6df2ff;display:block;margin-bottom:6px;">Mevcut IPFS Logo URI (yükleme yapmadan zincire kaydet)</label>
        <input id="existingLogoUri" placeholder="ipfs://Qm..." style="margin-bottom:8px;">
        <button type="button" class="alt" onclick="saveExistingLogoUri()">Mevcut Logo URI'sini Zincire Kaydet</button>
      </div>

      <div id="pinBox" class="hidden" style="margin-top:12px;padding:10px;border:1px solid #a77dff;border-radius:8px;background:#111b30;">
<label style="font-size:12px;color:#d4c4ff;display:block;margin-bottom:6px;">🔑 Pinata JWT (yalnızca yönetici görür · dosya yükleme izni yeter)</label>
<input id="pinJwt" type="password" autocomplete="off" placeholder="eyJ…" style="margin-bottom:8px;">
<label style="font-size:11px;color:var(--m);display:flex;gap:6px;align-items:center;margin-bottom:8px"><input id="pinKeep" type="checkbox" style="width:auto"> Bu tarayıcıda hatırla (ortak cihazda işaretlemeyin)</label>
<button type="button" class="alt" onclick="pinTest()">🔎 Pinata Anahtarını Test Et</button>
<div id="pinOut" style="font-size:12px;margin-top:6px;color:var(--m)"></div></div>
<div style="margin-top: 15px;">
        <label style="font-size: 12px; color: #fff;" data-i18n="metadataLabel">Metadata URI (İsteğe Bağlı)</label>
        <input id="uMetadata" placeholder="ipfs://... veya https://..." style="margin-top: 5px;" data-i18n-ph="metadataPlaceholder">
        <button onclick="userUpdateMetadata()" style="margin-top: 8px;" class="alt" data-i18n="btnMetadataUpdate">Metadata'yı Güncelle</button>
      </div>
    </article>

    <!-- 3. Adım: Linkler -->
    <article class="card wide" style="grid-column:span 12">
      <h3 data-i18n="step3Title">3. Resmi Linkler ve Hizmet Yönetimi</h3>
      <p data-i18n="step3Desc">Web sitesi, sosyal medya ve dokümantasyon adreslerinizi zincire kalıcı olarak ekleyin.</p>
      <div style="display: flex; flex-direction: column; gap: 10px; flex-grow: 1;">
        <input id="uWeb" placeholder="Web Sitesi (https://...)" data-i18n-ph="webPlaceholder">
        <input id="uSocial" placeholder="Sosyal Medya (X / Telegram https://...)" data-i18n-ph="socialPlaceholder">
        <input id="uDocs" placeholder="Dokümantasyon (https://...)" data-i18n-ph="docsPlaceholder">
        <div id="docDrop" class="drop" style="padding:14px;cursor:pointer">
          <b>📁 Teknik belge · dosyayı ya da klasörü buraya sürükle</b>
          <p id="docRes" style="margin:6px 0 0;font-size:12px;color:var(--m);line-height:1.5">PDF · MD · TXT · DOCX ya da klasör (klasör .zip olarak paketlenir) · en çok 4 MB · IPFS’e yüklenir, adresi yukarıdaki Dokümantasyon alanına yazılır.</p>
          <input id="docFile" class="hidden" type="file" multiple>
        </div>
        <div style="border:1px solid #6df2ff;border-radius:10px;padding:12px;background:#111b30">
          <b style="color:#6df2ff;font-size:13px">Logo adresleri</b>
          <p style="font-size:11px;color:var(--m);margin:4px 0 8px;line-height:1.5">Adresi yapıştırın: logo hemen aşağıda görünür. Zincire işlenmeden önce iki adres de gerçekten açılmalıdır. ipfs:// zincirde kalıcı adrestir; MetaMask ise yalnızca https görsel adresi kabul eder, bu yüzden cüzdana kendi alan adınızdaki /logo/CID.png gönderilir (en çok 256 px önerilir).</p>
          <button type="button" id="btnAssets" class="alt" style="margin-bottom:6px">📤 Trust Wallet yoluna yayınla (GitHub · kalıcı https logo)</button>
          <div id="assetsOut" class="src-out"></div>
          <button type="button" id="btnSrc" class="alt" style="margin-bottom:6px">🔎 Kaynaklardan getir (logo + resmi linkler)</button>
          <div id="srcOut" class="src-out"></div>
          <input id="uLogoIpfs" placeholder="ipfs://Qm… veya ipfs://bafy… (IPFS logo adresi)" autocomplete="off" spellcheck="false">
          <input id="uLogoHttp" placeholder="https://… (HTTP logo adresi · doğrudan görsel)" autocomplete="off" spellcheck="false" style="margin-top:8px">
          <div class="lpr"><img id="lpI" alt="ipfs logo"><div><b>ipfs:// logo</b><div id="lpIt">—</div><div id="lpIs"></div></div></div>
          <div class="lpr"><img id="lpH" alt="https logo"><div><b>https:// logo</b><div id="lpHt">—</div><div id="lpHs"></div></div></div>
          <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:10px">
            <button type="button" id="btnLogoAddrs" style="flex:2">Logoyu zincire işle (ipfs + https)</button>
            <button type="button" id="btnLogoMM" class="alt" style="flex:1">🦊 MetaMask’ta göster</button>
          </div>
        </div>

      </div>
      <div style="display: flex; gap: 10px; margin-top: 15px; flex-wrap: wrap;">
        <button onclick="userUpdateLinks()" style="flex: 2;" data-i18n="btnLinksUpdate">Resmi Linkleri Güncelle</button>
        <button onclick="userCancelService()" class="red" style="flex: 1;" data-i18n="btnCancelService">🗑️ Hizmeti Sonlandır (Çıkış Yap)</button>
      </div>
    </article>

  </section>

  <!-- YÖNETİCİ PANELİ (0xA4A6... CÜZDANINA ÖZEL) -->
  <section id="admin" class="grid hidden" style="margin-top:14px">
    <article class="card all owner">
      <div style="display: flex; justify-content: space-between; align-items:flex-start; flex-wrap: wrap;">
        <div style="flex: 1; padding-right: 20px;">
          <h3 style="color: var(--b);" data-i18n="adminTitle">Yönetici Kontrol Merkezi</h3>
          <p data-i18n="adminDesc">Bu alan sadece <b>0xA4A6...335D</b> cüzdanına özeldir. Sistemdeki her işlemi ücretsiz yapabilir, toplanan ücretler doğrudan bu adrese gönderilir. Sadece BNB gas ücreti ödenir.</p>
          
          <!-- Fiyat Güncelleme -->
          <div class="admin-section">
            <h4 data-i18n="adminPriceTitle">Sistem Fiyatı</h4>
            <div class="field-group">
               <input id="newPriceInput" type="number" placeholder="Yeni Hizmet Fiyatı (USDT)" data-i18n-ph="pricePlaceholder" style="width: 250px;">
               <button onclick="updateSystemPrice()" style="width: auto;" class="alt" data-i18n="btnPriceUpdate">Fiyatı Güncelle</button>
            </div>
          </div>

          <!-- Manuel USDT Transfer -->
          <div class="admin-section">
            <h4 data-i18n="adminSendTitle">Manuel USDT Gönder</h4>
            <div class="field-group">
               <input id="sendToAddress" placeholder="Alıcı Adresi (0x...)" data-i18n-ph="sendToPlaceholder">
               <input id="sendAmount" type="number" value="50" placeholder="Miktar (USDT)" data-i18n-ph="sendAmountPlaceholder" style="max-width: 120px;">
               <button onclick="adminSendUsdt()" class="purple" data-i18n="btnSendUsdt">50 USDT Gönder</button>
            </div>
          </div>

          <!-- Token Bilgisi Güncelleme (Herhangi bir token) -->
          <div class="admin-section">
            <h4 data-i18n="adminTokenUpdateTitle">Token Bilgisi Güncelleme</h4>
            <p style="font-size: 12px;" data-i18n="adminTokenUpdateDesc">Sahibi olduğunuz herhangi bir token'ın bilgilerini doğrudan güncelleyin. Hizmet bedeli gerektirmez.</p>
            <div class="field-group">
               <input id="adminTokenAddr" placeholder="Token Adresi (0x...)" data-i18n-ph="adminTokenPlaceholder">
               <button onclick="adminLoadToken()" class="alt" data-i18n="btnLoadToken">Token Bilgilerini Yükle</button>
            </div>
            <div id="adminTokenInfo" class="token-info-grid hidden"></div>
            <div id="adminUpdateFields" class="hidden" style="margin-top: 12px; display: flex; flex-direction: column; gap: 8px;">
               <input id="adminNewLogo" placeholder="Yeni Logo URI (ipfs:// veya https://)" data-i18n-ph="adminLogoPlaceholder">
               <input id="adminNewMetadata" placeholder="Yeni Metadata URI" data-i18n-ph="adminMetadataPlaceholder">
               <input id="adminNewWeb" placeholder="Yeni Web Sitesi" data-i18n-ph="adminWebPlaceholder">
               <input id="adminNewSocial" placeholder="Yeni Sosyal Medya" data-i18n-ph="adminSocialPlaceholder">
               <input id="adminNewDocs" placeholder="Yeni Dokümantasyon" data-i18n-ph="adminDocsPlaceholder">
               <div style="display: flex; gap: 8px; flex-wrap: wrap;">
                 <button onclick="adminUpdateLogo()" class="alt" data-i18n="btnAdminLogo">Logoyu Güncelle</button>
                 <button onclick="adminUpdateMetadata()" class="alt" data-i18n="btnAdminMetadata">Metadata Güncelle</button>
                 <button onclick="adminUpdateLinks()" data-i18n="btnAdminLinks">Linkleri Güncelle</button>
               </div>
            </div>
          </div>

          <!-- Eksikleri Tamamla -->
          <div class="admin-section">
            <h4 data-i18n="adminCompleteTitle">Eksikleri Tamamla</h4>
            <p style="font-size: 12px;" data-i18n="adminCompleteDesc">Yüklü token'da eksik olan bilgileri otomatik tespit edin ve tamamlayın.</p>
            <div id="adminMissingList" style="margin-top: 10px;"></div>
            <button onclick="adminCompleteMissing()" class="green" style="margin-top: 10px; width: auto;" data-i18n="btnCompleteMissing">Eksikleri Otomatik Tamamla</button>
          </div>

          <!-- Onayla / Kaldır -->
          <div class="admin-section">
            <h4 data-i18n="adminApproveTitle">Onay / Kaldır</h4>
            <p style="font-size: 12px;" data-i18n="adminApproveDesc">Token'ın hizmet durumunu yönetin: aktif/pasif yapın veya kaydı kaldırın.</p>
            <div class="field-group">
               <input id="approveTokenAddr" placeholder="Token Adresi (0x...)" data-i18n-ph="approveTokenPlaceholder">
               <button onclick="adminSetTokenActive(true)" class="green" data-i18n="btnApprove">Onayla (Aktif)</button>
               <button onclick="adminSetTokenActive(false)" class="red" data-i18n="btnRemove">Kaldır (Pasif)</button>
            </div>
            <p class="wl-note">Cüzdan adresi ekleyerek o cüzdana <b>manuel yetki</b> verebilir ya da silebilirsiniz. Yetkili cüzdan hizmet bedeli ödemeden kullanır; token adresi alanı yukarıdaki Onayla/Kaldır ve “Sorgula” için aynen kalır.</p>
            <div class="field-group">
               <input id="approveWalletAddr" placeholder="Cüzdan Adresi (0x...)" autocomplete="off" spellcheck="false">
               <button type="button" id="wlCheck" class="alt">🔎 Sorgula</button>
               <button type="button" id="wlGrant" class="green">✔ Yetkilendir</button>
               <button type="button" id="wlRevoke" class="red">🗑 Sil</button>
            </div>
            <div style="display:flex;gap:8px;flex-wrap:wrap;margin:6px 0"><button type="button" id="wlDiag" class="alt" style="width:auto">🧪 Sözleşme teşhisi</button><button type="button" id="wlCopy" class="alt" style="width:auto">📋 Raporu kopyala</button></div>
            <details style="margin:4px 0 6px;font-size:12px;color:var(--m)"><summary style="cursor:pointer">Gelişmiş: yetki fonksiyonunu elle yaz</summary>
              <input id="wlSigOn" placeholder="Yetkilendirme imzası, örn. setFreeUser(address,bool)" style="margin-top:6px" autocomplete="off" spellcheck="false">
              <input id="wlSigOff" placeholder="Silme imzası (aynıysa boş bırakın)" style="margin-top:6px" autocomplete="off" spellcheck="false">
            </details>
            <div id="wlOut"></div>
          </div>
        </div>
        <div class="api-badge" style="text-align: right;">
          🛡️ <span data-i18n="adminSystemOwner">Sistem Sahibi</span>: <b>0xA4A6...335D</b><br>
          ♾️ <span data-i18n="adminUnlimited">Sınırsız ve Ücretsiz Yetki</span>: <b data-i18n="adminActive">Aktif</b><br>
          💰 <span data-i18n="adminTreasury">Hazine Cüzdanı</span>: <b data-i18n="adminConnected">Bağlı</b>
        </div>
      </div>
    </article>

    <!-- İNCELEME / AUDIT LOG -->
    <article class="card all">
      <h3 data-i18n="auditLogTitle">📋 İnceleme & İşlem Geçmişi (HD)</h3>
      <p data-i18n="auditLogDesc">Sistemde gerçekleşen tüm işlemler burada HD ekranda görünür: cüzdan bağlantıları, token incelemeleri, ödemeler, güncellemeler, yönetici işlemleri ve hatalar.</p>
      <div class="audit-log" id="auditLog">
        <div style="color: var(--m); text-align: center; padding: 20px;" data-i18n="auditEmpty">Henüz işlem kaydı yok.</div>
      </div>
      <button onclick="clearAuditLog()" class="alt" style="margin-top: 10px; width: auto;" data-i18n="btnClearLog">Geçmişi Temizle</button>
    </article>
  </section>
</main>
<div id="toast"></div>

<script>
const TOKEN_REGISTRY_CONTRACT = "0xF961EabC452152d3739AD40711c18c301d9bCf7f"; 
const BSC_USDT_ADDRESS = "0x55d398326f99059fF775485246999027B3197955";

// BAŞ YÖNETİCİ CÜZDANI (Her yetkiye sahip, 50 USDT buraya gelir)
const MASTER_ADMIN_WALLET = "0xA4A6c7d8Cd51A4Eed3C93B91Cb7Cb00f4601335D".toLowerCase();

const BACKEND_API_URL = "http://localhost:3000/api/ipfs/file";

const REGISTRY_ABI = [
  "function owner() view returns (address)",
  "function servicePriceUsdt() view returns (uint256)",
  "function freeUser(address) view returns (bool)",
  "function paidService(address customer, address token) view returns (bool)",
  "function payForTokenService(address token) external",
  "function cancelMyServiceRight(address token) external",
  "function registerToken(address token)",
  "function reactivateTokenService(address token)",
  "function updateLogo(address token, string calldata newLogoURI) external",
  "function updateMetadata(address token, string calldata newMetadataURI) external",
  "function updateOfficialLinks(address token, string calldata newWebsiteURI, string calldata newSocialURI, string calldata newDocumentationURI) external",
  "function getTokenService(address token) view returns (tuple(bool registered, bool active, bool logoCancelled, string logoURI, string metadataURI, string websiteURI, string socialURI, string documentationURI, uint256 updatedAt, address registeredBy))",
  "function setServicePriceUsdt(uint256 newPrice) external"
];

const ERC20_ABI = [
  "function allowance(address owner, address spender) view returns (uint256)",
  "function approve(address spender, uint256 amount) returns (bool)",
  "function decimals() view returns (uint8)",
  "function transfer(address to, uint256 amount) returns (bool)",
  "function balanceOf(address account) view returns (uint256)"
];

let provider, signer, reg, usdtContract, account, selectedFile = null;
let currentToken = null;
let hasActiveRight = false;
let isMasterAdmin = false;
let currentLogoIpfsCid = null;
let adminLoadedToken = null;
let currentLang = 'tr';

// ============ i18n ============
const I18N = {
  tr: {
    gateTitle: "TOKEN GÜNCELLEME MERKEZİ",
    gateDesc: "Güç artık sende. Cüzdanını bağla ve kontrolü eline al.",
    connectWallet: "CÜZDANI BAĞLA",
    brandSubtitle: "TOKEN LOGO & METADATA GÜNCELLEME MAKİNESİ",
    timeMachine: "⏳ Zaman Makinesi",
    walletWaiting: "Cüzdan Bekleniyor...",
    heroBadge: "LOGO · METADATA · WEB SİTESİ · SOSYAL MEDYA · DOKÜMAN",
    heroTitle: "Token Güncelleme Makinesi",
    heroDesc: "Token adresinizi girin, hizmet bedelini ödeyin ve bilgilerinizi zincire işleyin.",
    step1Title: "1. Token Durumu & Hizmet Hakkı",
    step1Desc: "Sözleşme adresini girin, mevcut durumu inceleyin ve aktif hizmet hakkı kazanın.",
    tokenPlaceholder: "0x... Token Sözleşme Adresi",
    inspectBtn: "Token Durumunu İncele",
    payBtn: "Hizmet Hakkı Al",
    stRegisteredLabel: "Kayıtlı mı?",
    stRegisteredExpl: "Token adresinizin sistemimize daha önce eklenip eklenmediğini gösterir.",
    stActiveLabel: "Aktif mi?",
    stActiveExpl: "Token'ın şu anda sistem üzerinde işlem görebilir durumda olup olmadığını belirtir.",
    stRightLabel: "Hizmet Hakkı",
    stNotChecked: "Kontrol edilmedi",
    stRightExpl: "Bu cüzdanın, seçili token için ödenmiş bir güncelleme yetkisi olup olmadığını gösterir.",
    step2Title: "2. Logo (IPFS) & Metadata",
    dropText: "Logoyu sürükle veya seç",
    logoResultDefault: "Tam 512×512 px · Max 5 MB",
    btnLogoUpdate: "Logoyu Zincire İşle (IPFS)",
    metadataLabel: "Metadata URI (İsteğe Bağlı)",
    metadataPlaceholder: "ipfs://... veya https://...",
    btnMetadataUpdate: "Metadata'yı Güncelle",
    step3Title: "3. Resmi Linkler ve Hizmet Yönetimi",
    step3Desc: "Web sitesi, sosyal medya ve dokümantasyon adreslerinizi zincire kalıcı olarak ekleyin.",
    webPlaceholder: "Web Sitesi (https://...)",
    socialPlaceholder: "Sosyal Medya (X / Telegram https://...)",
    docsPlaceholder: "Dokümantasyon (https://...)",
    btnLinksUpdate: "Resmi Linkleri Güncelle",
    btnCancelService: "🗑️ Hizmeti Sonlandır (Çıkış Yap)",
    adminTitle: "Yönetici Kontrol Merkezi",
    adminDesc: "Bu alan sadece <b>0xA4A6...335D</b> cüzdanına özeldir. Sistemdeki her işlemi ücretsiz yapabilir, toplanan ücretler doğrudan bu adrese gönderilir. Sadece BNB gas ücreti ödenir.",
    adminPriceTitle: "Sistem Fiyatı",
    pricePlaceholder: "Yeni Hizmet Fiyatı (USDT)",
    btnPriceUpdate: "Fiyatı Güncelle",
    adminSendTitle: "Manuel USDT Gönder",
    sendToPlaceholder: "Alıcı Adresi (0x...)",
    sendAmountPlaceholder: "Miktar (USDT)",
    btnSendUsdt: "50 USDT Gönder",
    adminTokenUpdateTitle: "Token Bilgisi Güncelleme",
    adminTokenUpdateDesc: "Sahibi olduğunuz herhangi bir token'ın bilgilerini doğrudan güncelleyin. Hizmet bedeli gerektirmez.",
    adminTokenPlaceholder: "Token Adresi (0x...)",
    btnLoadToken: "Token Bilgilerini Yükle",
    adminLogoPlaceholder: "Yeni Logo URI (ipfs:// veya https://)",
    adminMetadataPlaceholder: "Yeni Metadata URI",
    adminWebPlaceholder: "Yeni Web Sitesi",
    adminSocialPlaceholder: "Yeni Sosyal Medya",
    adminDocsPlaceholder: "Yeni Dokümantasyon",
    btnAdminLogo: "Logoyu Güncelle",
    btnAdminMetadata: "Metadata Güncelle",
    btnAdminLinks: "Linkleri Güncelle",
    adminCompleteTitle: "Eksikleri Tamamla",
    adminCompleteDesc: "Yüklü token'da eksik olan bilgileri tespit edin, gerçek değerleri girin ve zincire kaydedin. Otomatik yer tutucu değer yazılmaz.",
    btnCompleteMissing: "Girilen Eksikleri Zincire Kaydet",
    adminApproveTitle: "Onay / Kaldır",
    adminApproveDesc: "Token hizmet hakkını yönetin: bağlanan cüzdan için aktive edin veya hizmet hakkını sonlandırın.",
    approveTokenPlaceholder: "Token Adresi (0x...)",
    btnApprove: "Onayla (Aktif)",
    btnRemove: "Kaldır (Pasif)",
    adminSystemOwner: "Sistem Sahibi",
    adminUnlimited: "Sınırsız ve Ücretsiz Yetki",
    adminActive: "Aktif",
    adminTreasury: "Hazine Cüzdanı",
    adminConnected: "Bağlı",
    auditLogTitle: "📋 İnceleme & İşlem Geçmişi (HD)",
    auditLogDesc: "Sistemde gerçekleşen tüm işlemler burada HD ekranda görünür: cüzdan bağlantıları, token incelemeleri, ödemeler, güncellemeler, yönetici işlemleri ve hatalar.",
    auditEmpty: "Henüz işlem kaydı yok.",
    btnClearLog: "Geçmişi Temizle",
    // Messages
    msgWalletConnected: "✅ Cüzdan başarıyla bağlandı.",
    msgWalletConnectedAdmin: "👑 Sistem Yöneticisi Bağlandı. Tüm işlemleriniz ücretsizdir. Hizmet ücretleri bu cüzdana aktarılacaktır.",
    msgServiceRightActive: "✅ Hizmet hakkınız aktif. Güncellemelerinizi aşağıdan yapabilirsiniz.",
    msgServiceRightInactive: "⚠️ Aktif hizmet hakkınız yok. Güncelleme yapmak için hizmet bedelini ödeyin.",
    msgAdminNoPay: "👑 Sistem Yöneticisi olduğunuz için ödeme yapmanıza gerek yoktur, doğrudan yetkilendirildiniz.",
    msgFreeAccess: "Bu cüzdan için ücretsiz erişim hakkı tanımlanmış.",
    msgApproveWaiting: "⏳ MetaMask'tan USDT harcama onayı bekleniyor... Lütfen cüzdanınızı kontrol edin.",
    msgPayWaiting: "⏳ Ödeme işlemi için MetaMask onayı bekleniyor...",
    msgPaySuccess: "✅ İşlem onaylandı! Ödeme başarılı ve hizmet hakkınız tanımlandı.",
    msgPriceWaiting: "⏳ Fiyat güncelleniyor, MetaMask'tan onay verin...",
    msgPriceSuccess: "✅ Sistem fiyatı başarıyla",
    msgPriceSuccess2: "USDT olarak güncellendi.",
    msgCancelConfirm: "Hizmet hakkınızı sonlandırıp çıkış yapacaksınız. Tekrar güncelleme yapmak isterseniz hizmet bedelini yeniden ödemeniz gerekecektir. Onaylıyor musunuz?",
    msgCancelWaiting: "⏳ Hizmet hakkı sonlandırılıyor, cüzdanınızdan onay verin...",
    msgCancelSuccess: "✅ Hizmet hakkınız başarıyla sonlandırıldı.",
    msgUploadWaiting: "⏳ Görsel sunucuya yükleniyor, lütfen bekleyin...",
    msgUploadCached: "⚡ Bu görsel sistemde zaten var, kotanız harcanmadan eşleşme sağlandı.",
    msgLogoWaiting: "⏳ IPFS adresi zincire işleniyor, MetaMask onayını bekliyoruz...",
    msgLogoSuccess: "✅ Logo başarıyla zincire işlendi ve güncellendi.",
    msgMetadataWaiting: "⏳ Metadata zincire işleniyor, MetaMask'tan onay verin...",
    msgMetadataSuccess: "✅ Metadata başarıyla güncellendi.",
    msgLinksWaiting: "⏳ Resmi linkler zincire işleniyor, MetaMask'tan onay verin...",
    msgLinksSuccess: "✅ Resmi linkler başarıyla güncellendi.",
    msgSendWaiting: "⏳ USDT transferi için MetaMask onayı bekleniyor...",
    msgSendSuccess: "✅ USDT transferi başarılı!",
    msgAdminTokenLoaded: "✅ Token bilgileri yüklendi. Eksikleri tamamlayabilirsiniz.",
    msgAdminNoMissing: "✅ Tüm bilgiler tam, eksik bulunamadı.",
    msgAdminCompleting: "⏳ Eksik bilgiler tamamlanıyor...",
    msgAdminCompleteSuccess: "✅ Eksik bilgiler başarıyla tamamlandı.",
    msgAdminApproveWaiting: "⏳ Token durumu güncelleniyor, MetaMask'tan onay verin...",
    msgAdminApproveSuccess: "✅ Token durumu güncellendi.",
    // Errors
    errNoWallet: "MetaMask veya benzeri bir Web3 cüzdanı bulunamadı. Lütfen tarayıcınıza MetaMask kurun.",
    errSwitchBsc: "Lütfen cüzdanınızdan BSC (BNB Smart Chain) ağına geçiş yapın.",
    errInvalidAddress: "Lütfen geçerli bir akıllı sözleşme adresi girin.",
    errConnectWallet: "Lütfen önce cüzdanınızı bağlayın.",
    errNoActiveRight: "Aktif hizmet hakkınız yok. Lütfen inceleme bölümünden ödeme yapın.",
    errNoFile: "Lütfen önce bir logo dosyası seçin.",
    errNoMetadata: "Geçerli bir Metadata URI girmelisiniz.",
    errNoLinks: "Kaydetmek için en az bir link alanı doldurmalısınız.",
    errNotAdmin: "Bu işlemi sadece sistem yöneticisi yapabilir.",
    errInvalidPrice: "Geçerli bir USDT tutarı giriniz.",
    errNoToken: "Lütfen önce token durumunu yükleyin.",
    errServerUpload: "Sunucu yükleme hatası oluştu.",
    errInvalidSendAddress: "Geçerli bir alıcı adresi girin.",
    errInvalidSendAmount: "Geçerli bir USDT miktarı girin.",
    errInsufficientBalance: "Yetersiz USDT bakiyesi.",
    // File checks
    fileSizeError: "✕ Görsel boyutu 5 MB sınırını aşıyor.",
    fileSizeOk: "✓ Tam 512x512 px uyumlu",
    fileSizeWrong: "✕ Hata: Görsel tam olarak 512x512 piksel olmalıdır!",
    // Cancel
    msgActionRejected: "İşlem iptal edildi: MetaMask onayını reddettiniz.",
    msgInsufficientFunds: "İşlem başarısız: Cüzdanınızda yeterli bakiye veya ağ işlem ücreti (BNB) bulunmuyor.",
    msgNetworkError: "Ağ hatası: Lütfen BSC ağında olduğunuzdan emin olun ve tekrar deneyin.",
    msgGenericError: "Bir hata oluştu: ",
    // Audit types
    auditConnect: "BAĞLANTI",
    auditInspect: "İNCELEME",
    auditPay: "ÖDEME",
    auditUpdate: "GÜNCELLEME",
    auditAdmin: "YÖNETİCİ",
    auditSend: "TRANSFER",
    auditError: "HATA",
    auditCancel: "İPTAL",
    auditPrice: "FİYAT",
    auditLogo: "LOGO",
    auditMetadata: "METADATA",
    auditLinks: "LINKLER",
    auditComplete: "TAMAMLAMA",
    auditApprove: "ONAY",
    auditRemove: "KALDIR",
    auditTokenLoad: "TOKEN YÜKLE",
    // Token info labels
    infoLogo: "Logo URI",
    infoMetadata: "Metadata URI",
    infoWeb: "Web Sitesi",
    infoSocial: "Sosyal Medya",
    infoDocs: "Dokümantasyon",
    infoEmpty: "(boş)",
    infoUpdated: "Güncellendi",
    infoRegisteredBy: "Kaydeden",
    // Admin missing
    missingLogo: "Logo eksik",
    missingMetadata: "Metadata eksik",
    missingWeb: "Web sitesi eksik",
    missingSocial: "Sosyal medya eksik",
    missingDocs: "Dokümantasyon eksik",
    msgConfirmSend: "Onayla: Alıcı:",
    msgAmount: "Miktar:",
    msgNetwork: "Ağ:",
    msgAdminFeeNote: "Not: Sistem sahibi sadece BNB gas ücreti öder. Hizmet bedeli ücretsizdir.",
    yes: "Evet",
    no: "Hayır"
  },
  de: {
    gateTitle: "TOKEN-AKTUALISIERUNGSZENTRUM",
    gateDesc: "Die Macht liegt bei dir. Verbinde deine Wallet und übernimm die Kontrolle.",
    connectWallet: "WALLET VERBINDEN",
    brandSubtitle: "TOKEN LOGO & METADATA AKTUALISIERUNGSMASCHINE",
    timeMachine: "⏳ Zeitmaschine",
    walletWaiting: "Wallet wird erwartet...",
    heroBadge: "LOGO · METADATA · WEBSITE · SOZIALE MEDIEN · DOKUMENTATION",
    heroTitle: "Token-Aktualisierungsmaschine",
    heroDesc: "Gib deine Token-Adresse ein, zahle die Servicegebühr und trage deine Daten in die Blockchain ein.",
    step1Title: "1. Token-Status & Serviceberechtigung",
    step1Desc: "Gib die Vertragsadresse ein, überprüfe den aktuellen Status und erwerbe eine aktive Serviceberechtigung.",
    tokenPlaceholder: "0x... Token-Vertragsadresse",
    inspectBtn: "Token-Status prüfen",
    payBtn: "Serviceberechtigung erwerben",
    stRegisteredLabel: "Registriert?",
    stRegisteredExpl: "Zeigt, ob deine Token-Adresse bereits zu unserem System hinzugefügt wurde.",
    stActiveLabel: "Aktiv?",
    stActiveExpl: "Gibt an, ob der Token derzeit im System verarbeitet werden kann.",
    stRightLabel: "Serviceberechtigung",
    stNotChecked: "Nicht geprüft",
    stRightExpl: "Zeigt, ob diese Wallet eine bezahlte Aktualisierungsberechtigung für den ausgewählten Token hat.",
    step2Title: "2. Logo (IPFS) & Metadata",
    dropText: "Logo ziehen oder auswählen",
    logoResultDefault: "Genau 512×512 px · Max 5 MB",
    btnLogoUpdate: "Logo in Blockchain eintragen (IPFS)",
    metadataLabel: "Metadata URI (Optional)",
    metadataPlaceholder: "ipfs://... oder https://...",
    btnMetadataUpdate: "Metadata aktualisieren",
    step3Title: "3. Offizielle Links & Serviceverwaltung",
    step3Desc: "Füge Website, Social Media und Dokumentationsadressen dauerhaft zur Blockchain hinzu.",
    webPlaceholder: "Website (https://...)",
    socialPlaceholder: "Social Media (X / Telegram https://...)",
    docsPlaceholder: "Dokumentation (https://...)",
    btnLinksUpdate: "Offizielle Links aktualisieren",
    btnCancelService: "🗑️ Service beenden (Abmelden)",
    adminTitle: "Administrationskontrollzentrum",
    adminDesc: "Dieser Bereich ist nur für die <b>0xA4A6...335D</b> Wallet. Alle Systemvorgänge sind kostenlos, gesammelte Gebühren gehen direkt an diese Adresse. Nur BNB-Gasgebühr wird gezahlt.",
    adminPriceTitle: "Systempreis",
    pricePlaceholder: "Neuer Servicepreis (USDT)",
    btnPriceUpdate: "Preis aktualisieren",
    adminSendTitle: "Manuelle USDT-Sendung",
    sendToPlaceholder: "Empfängeradresse (0x...)",
    sendAmountPlaceholder: "Betrag (USDT)",
    btnSendUsdt: "50 USDT senden",
    adminTokenUpdateTitle: "Token-Info-Aktualisierung",
    adminTokenUpdateDesc: "Aktualisieren Sie die Informationen eines beliebigen Tokens, den Sie besitzen. Keine Servicegebühr erforderlich.",
    adminTokenPlaceholder: "Token-Adresse (0x...)",
    btnLoadToken: "Token-Infos laden",
    adminLogoPlaceholder: "Neue Logo-URI (ipfs:// oder https://)",
    adminMetadataPlaceholder: "Neue Metadata-URI",
    adminWebPlaceholder: "Neue Website",
    adminSocialPlaceholder: "Neue Social Media",
    adminDocsPlaceholder: "Neue Dokumentation",
    btnAdminLogo: "Logo aktualisieren",
    btnAdminMetadata: "Metadata aktualisieren",
    btnAdminLinks: "Links aktualisieren",
    adminCompleteTitle: "Fehlende vervollständigen",
    adminCompleteDesc: "Erfassen Sie fehlende Informationen des geladenen Tokens, geben Sie echte Werte ein und speichern Sie auf der Blockchain. Es werden keine Platzhalterwerte geschrieben.",
    btnCompleteMissing: "Eingegebene fehlende auf Blockchain speichern",
    adminApproveTitle: "Genehmigen / Entfernen",
    adminApproveDesc: "Verwalten Sie das Service-Recht des Tokens: Aktivieren Sie es für die verbundene Wallet oder kündigen Sie das Service-Recht.",
    approveTokenPlaceholder: "Token-Adresse (0x...)",
    btnApprove: "Genehmigen (Aktiv)",
    btnRemove: "Entfernen (Passiv)",
    adminSystemOwner: "Systemeigentümer",
    adminUnlimited: "Unbegrenzte und kostenlose Berechtigung",
    adminActive: "Aktiv",
    adminTreasury: "Treasury-Wallet",
    adminConnected: "Verbunden",
    auditLogTitle: "📋 Prüfung & Transaktionsverlauf (HD)",
    auditLogDesc: "Alle im System durchgeführten Vorgänge werden hier auf dem HD-Bildschirm angezeigt: Wallet-Verbindungen, Token-Prüfungen, Zahlungen, Aktualisierungen, Administratorvorgänge und Fehler.",
    auditEmpty: "Noch keine Transaktionsaufzeichnungen vorhanden.",
    btnClearLog: "Verlauf löschen",
    msgWalletConnected: "✅ Wallet erfolgreich verbunden.",
    msgWalletConnectedAdmin: "👑 Systemadministrator verbunden. Alle Ihre Vorgänge sind kostenlos. Servicegebühren werden an diese Wallet gesendet.",
    msgServiceRightActive: "✅ Ihre Serviceberechtigung ist aktiv. Sie können Ihre Aktualisierungen unten vornehmen.",
    msgServiceRightInactive: "⚠️ Keine aktive Serviceberechtigung. Zahlen Sie die Servicegebühr, um Aktualisierungen vorzunehmen.",
    msgAdminNoPay: "👑 Als Systemadministrator müssen Sie keine Zahlung leisten, Sie sind direkt berechtigt.",
    msgFreeAccess: "Für diese Wallet wurde ein kostenloser Zugriff gewährt.",
    msgApproveWaiting: "⏳ Warte auf USDT-Ausgabegenehmigung von MetaMask... Bitte überprüfen Sie Ihre Wallet.",
    msgPayWaiting: "⏳ Warte auf MetaMask-Genehmigung für Zahlung...",
    msgPaySuccess: "✅ Transaktion bestätigt! Zahlung erfolgreich und Serviceberechtigung gewährt.",
    msgPriceWaiting: "⏳ Preis wird aktualisiert, bitte bestätigen Sie in MetaMask...",
    msgPriceSuccess: "✅ Systempreis erfolgreich auf",
    msgPriceSuccess2: "USDT aktualisiert.",
    msgCancelConfirm: "Sie werden Ihre Serviceberechtigung beenden und abmelden. Um erneut zu aktualisieren, müssen Sie die Servicegebühr erneut zahlen. Bestätigen Sie?",
    msgCancelWaiting: "⏳ Serviceberechtigung wird beendet, bitte bestätigen Sie in Ihrer Wallet...",
    msgCancelSuccess: "✅ Serviceberechtigung erfolgreich beendet.",
    msgUploadWaiting: "⏳ Bild wird auf den Server hochgeladen, bitte warten...",
    msgUploadCached: "⚡ Dieses Bild existiert bereits im System, Übereinstimmung ohne Kontingentverbrauch gefunden.",
    msgLogoWaiting: "⏳ IPFS-Adresse wird in die Blockchain eingetragen, MetaMask-Bestätigung wird erwartet...",
    msgLogoSuccess: "✅ Logo erfolgreich in die Blockchain eingetragen und aktualisiert.",
    msgMetadataWaiting: "⏳ Metadata wird in die Blockchain eingetragen, MetaMask-Bestätigung abwarten...",
    msgMetadataSuccess: "✅ Metadata erfolgreich aktualisiert.",
    msgLinksWaiting: "⏳ Offizielle Links werden in die Blockchain eingetragen, MetaMask-Bestätigung abwarten...",
    msgLinksSuccess: "✅ Offizielle Links erfolgreich aktualisiert.",
    msgSendWaiting: "⏳ Warte auf MetaMask-Genehmigung für USDT-Transfer...",
    msgSendSuccess: "✅ USDT-Transfer erfolgreich!",
    msgAdminTokenLoaded: "✅ Token-Informationen geladen. Sie können fehlende vervollständigen.",
    msgAdminNoMissing: "✅ Alle Informationen vollständig, keine fehlenden gefunden.",
    msgAdminCompleting: "⏳ Fehlende Informationen werden vervollständigt...",
    msgAdminCompleteSuccess: "✅ Fehlende Informationen erfolgreich vervollständigt.",
    msgAdminApproveWaiting: "⏳ Token-Status wird aktualisiert, MetaMask-Bestätigung abwarten...",
    msgAdminApproveSuccess: "✅ Token-Status aktualisiert.",
    errNoWallet: "Keine MetaMask oder ähnliche Web3-Wallet gefunden. Bitte installieren Sie MetaMask in Ihrem Browser.",
    errSwitchBsc: "Bitte wechseln Sie in Ihrer Wallet zum BSC (BNB Smart Chain) Netzwerk.",
    errInvalidAddress: "Bitte geben Sie eine gültige Smart Contract Adresse ein.",
    errConnectWallet: "Bitte verbinden Sie zuerst Ihre Wallet.",
    errNoActiveRight: "Keine aktive Serviceberechtigung. Bitte zahlen Sie im Prüfungsabschnitt.",
    errNoFile: "Bitte wählen Sie zuerst eine Logo-Datei aus.",
    errNoMetadata: "Sie müssen eine gültige Metadata-URI eingeben.",
    errNoLinks: "Sie müssen mindestens ein Link-Feld ausfüllen, um zu speichern.",
    errNotAdmin: "Dieser Vorgang kann nur vom Systemadministrator ausgeführt werden.",
    errInvalidPrice: "Bitte geben Sie einen gültigen USDT-Betrag ein.",
    errNoToken: "Bitte laden Sie zuerst den Token-Status.",
    errServerUpload: "Server-Upload-Fehler aufgetreten.",
    errInvalidSendAddress: "Bitte geben Sie eine gültige Empfängeradresse ein.",
    errInvalidSendAmount: "Bitte geben Sie einen gültigen USDT-Betrag ein.",
    errInsufficientBalance: "Unzureichendes USDT-Guthaben.",
    fileSizeError: "✕ Bildgröße überschreitet das 5 MB Limit.",
    fileSizeOk: "✓ Genau 512x512 px kompatibel",
    fileSizeWrong: "✕ Fehler: Das Bild muss genau 512x512 Pixel sein!",
    msgActionRejected: "Vorgang abgebrochen: Sie haben die MetaMask-Genehmigung abgelehnt.",
    msgInsufficientFunds: "Vorgang fehlgeschlagen: Nicht genügend Guthaben oder Gasgebühr (BNB) in Ihrer Wallet.",
    msgNetworkError: "Netzwerkfehler: Bitte stellen Sie sicher, dass Sie im BSC-Netzwerk sind und versuchen Sie es erneut.",
    msgGenericError: "Ein Fehler ist aufgetreten: ",
    auditConnect: "VERBINDUNG",
    auditInspect: "PRÜFUNG",
    auditPay: "ZAHLUNG",
    auditUpdate: "AKTUALISIERUNG",
    auditAdmin: "ADMIN",
    auditSend: "TRANSFER",
    auditError: "FEHLER",
    auditCancel: "ABBRECHEN",
    auditPrice: "PREIS",
    auditLogo: "LOGO",
    auditMetadata: "METADATA",
    auditLinks: "LINKS",
    auditComplete: "VERVOLLSTÄNDIGUNG",
    auditApprove: "GENEHMIGEN",
    auditRemove: "ENTFERNEN",
    auditTokenLoad: "TOKEN LADEN",
    infoLogo: "Logo URI",
    infoMetadata: "Metadata URI",
    infoWeb: "Website",
    infoSocial: "Social Media",
    infoDocs: "Dokumentation",
    infoEmpty: "(leer)",
    infoUpdated: "Aktualisiert",
    infoRegisteredBy: "Registriert von",
    missingLogo: "Logo fehlt",
    missingMetadata: "Metadata fehlt",
    missingWeb: "Website fehlt",
    missingSocial: "Social Media fehlt",
    missingDocs: "Dokumentation fehlt",
    msgConfirmSend: "Bestätigen: Empfänger:",
    msgAmount: "Betrag:",
    msgNetwork: "Netzwerk:",
    msgAdminFeeNote: "Hinweis: Der Systemeigentümer zahlt nur BNB-Gasgebühr. Servicegebühr ist kostenlos.",
    yes: "Ja",
    no: "Nein"
  },
  en: {
    gateTitle: "TOKEN UPDATE CENTER",
    gateDesc: "The power is now yours. Connect your wallet and take control.",
    connectWallet: "CONNECT WALLET",
    brandSubtitle: "TOKEN LOGO & METADATA UPDATE MACHINE",
    timeMachine: "⏳ Time Machine",
    walletWaiting: "Awaiting Wallet...",
    heroBadge: "LOGO · METADATA · WEBSITE · SOCIAL MEDIA · DOCUMENTATION",
    heroTitle: "Token Update Machine",
    heroDesc: "Enter your token address, pay the service fee, and record your data on-chain.",
    step1Title: "1. Token Status & Service Right",
    step1Desc: "Enter the contract address, inspect the current status, and earn an active service right.",
    tokenPlaceholder: "0x... Token Contract Address",
    inspectBtn: "Inspect Token Status",
    payBtn: "Get Service Right",
    stRegisteredLabel: "Registered?",
    stRegisteredExpl: "Shows whether your token address has been previously added to our system.",
    stActiveLabel: "Active?",
    stActiveExpl: "Indicates whether the token can currently be processed on the system.",
    stRightLabel: "Service Right",
    stNotChecked: "Not checked",
    stRightExpl: "Shows whether this wallet has a paid update right for the selected token.",
    step2Title: "2. Logo (IPFS) & Metadata",
    dropText: "Drag or select a logo",
    logoResultDefault: "Exactly 512×512 px · Max 5 MB",
    btnLogoUpdate: "Record Logo on-chain (IPFS)",
    metadataLabel: "Metadata URI (Optional)",
    metadataPlaceholder: "ipfs://... or https://...",
    btnMetadataUpdate: "Update Metadata",
    step3Title: "3. Official Links & Service Management",
    step3Desc: "Permanently add website, social media, and documentation addresses to the blockchain.",
    webPlaceholder: "Website (https://...)",
    socialPlaceholder: "Social Media (X / Telegram https://...)",
    docsPlaceholder: "Documentation (https://...)",
    btnLinksUpdate: "Update Official Links",
    btnCancelService: "🗑️ Terminate Service (Logout)",
    adminTitle: "Admin Control Center",
    adminDesc: "This area is exclusive to the <b>0xA4A6...335D</b> wallet. All system operations are free, collected fees are sent directly to this address. Only BNB gas fee is paid.",
    adminPriceTitle: "System Price",
    pricePlaceholder: "New Service Price (USDT)",
    btnPriceUpdate: "Update Price",
    adminSendTitle: "Manual USDT Send",
    sendToPlaceholder: "Recipient Address (0x...)",
    sendAmountPlaceholder: "Amount (USDT)",
    btnSendUsdt: "Send 50 USDT",
    adminTokenUpdateTitle: "Token Info Update",
    adminTokenUpdateDesc: "Update the information of any token you own. No service fee required.",
    adminTokenPlaceholder: "Token Address (0x...)",
    btnLoadToken: "Load Token Info",
    adminLogoPlaceholder: "New Logo URI (ipfs:// or https://)",
    adminMetadataPlaceholder: "New Metadata URI",
    adminWebPlaceholder: "New Website",
    adminSocialPlaceholder: "New Social Media",
    adminDocsPlaceholder: "New Documentation",
    btnAdminLogo: "Update Logo",
    btnAdminMetadata: "Update Metadata",
    btnAdminLinks: "Update Links",
    adminCompleteTitle: "Complete Missing",
    adminCompleteDesc: "Detect missing information on the loaded token, enter real values, and save on-chain. No placeholder values are written.",
    btnCompleteMissing: "Save Entered Missing On-Chain",
    adminApproveTitle: "Approve / Remove",
    adminApproveDesc: "Manage the token's service right: activate it for the connected wallet, or cancel the service right.",
    approveTokenPlaceholder: "Token Address (0x...)",
    btnApprove: "Approve (Active)",
    btnRemove: "Remove (Inactive)",
    adminSystemOwner: "System Owner",
    adminUnlimited: "Unlimited and Free Access",
    adminActive: "Active",
    adminTreasury: "Treasury Wallet",
    adminConnected: "Connected",
    auditLogTitle: "📋 Inspection & Transaction History (HD)",
    auditLogDesc: "All operations performed in the system are displayed here on the HD screen: wallet connections, token inspections, payments, updates, admin operations, and errors.",
    auditEmpty: "No transaction records yet.",
    btnClearLog: "Clear History",
    msgWalletConnected: "✅ Wallet successfully connected.",
    msgWalletConnectedAdmin: "👑 System Administrator connected. All your operations are free. Service fees will be sent to this wallet.",
    msgServiceRightActive: "✅ Your service right is active. You can make your updates below.",
    msgServiceRightInactive: "⚠️ No active service right. Pay the service fee to make updates.",
    msgAdminNoPay: "👑 As System Administrator, you do not need to pay, you are directly authorized.",
    msgFreeAccess: "Free access has been granted for this wallet.",
    msgApproveWaiting: "⏳ Waiting for USDT spending approval from MetaMask... Please check your wallet.",
    msgPayWaiting: "⏳ Waiting for MetaMask approval for payment...",
    msgPaySuccess: "✅ Transaction confirmed! Payment successful and service right granted.",
    msgPriceWaiting: "⏳ Price updating, please confirm in MetaMask...",
    msgPriceSuccess: "✅ System price successfully updated to",
    msgPriceSuccess2: "USDT.",
    msgCancelConfirm: "You will terminate your service right and log out. To update again, you will need to pay the service fee again. Do you confirm?",
    msgCancelWaiting: "⏳ Terminating service right, please confirm in your wallet...",
    msgCancelSuccess: "✅ Service right successfully terminated.",
    msgUploadWaiting: "⏳ Uploading image to server, please wait...",
    msgUploadCached: "⚡ This image already exists in the system, match found without consuming your quota.",
    msgLogoWaiting: "⏳ Recording IPFS address on-chain, awaiting MetaMask approval...",
    msgLogoSuccess: "✅ Logo successfully recorded on-chain and updated.",
    msgMetadataWaiting: "⏳ Recording metadata on-chain, please confirm in MetaMask...",
    msgMetadataSuccess: "✅ Metadata successfully updated.",
    msgLinksWaiting: "⏳ Recording official links on-chain, please confirm in MetaMask...",
    msgLinksSuccess: "✅ Official links successfully updated.",
    msgSendWaiting: "⏳ Waiting for MetaMask approval for USDT transfer...",
    msgSendSuccess: "✅ USDT transfer successful!",
    msgAdminTokenLoaded: "✅ Token info loaded. You can complete missing items.",
    msgAdminNoMissing: "✅ All info complete, no missing found.",
    msgAdminCompleting: "⏳ Completing missing information...",
    msgAdminCompleteSuccess: "✅ Missing information successfully completed.",
    msgAdminApproveWaiting: "⏳ Updating token status, please confirm in MetaMask...",
    msgAdminApproveSuccess: "✅ Token status updated.",
    errNoWallet: "No MetaMask or similar Web3 wallet found. Please install MetaMask in your browser.",
    errSwitchBsc: "Please switch to the BSC (BNB Smart Chain) network in your wallet.",
    errInvalidAddress: "Please enter a valid smart contract address.",
    errConnectWallet: "Please connect your wallet first.",
    errNoActiveRight: "No active service right. Please pay from the inspection section.",
    errNoFile: "Please select a logo file first.",
    errNoMetadata: "You must enter a valid Metadata URI.",
    errNoLinks: "You must fill at least one link field to save.",
    errNotAdmin: "This operation can only be performed by the system administrator.",
    errInvalidPrice: "Please enter a valid USDT amount.",
    errNoToken: "Please load the token status first.",
    errServerUpload: "Server upload error occurred.",
    errInvalidSendAddress: "Please enter a valid recipient address.",
    errInvalidSendAmount: "Please enter a valid USDT amount.",
    errInsufficientBalance: "Insufficient USDT balance.",
    fileSizeError: "✕ Image size exceeds 5 MB limit.",
    fileSizeOk: "✓ Exactly 512x512 px compatible",
    fileSizeWrong: "✕ Error: Image must be exactly 512x512 pixels!",
    msgActionRejected: "Transaction cancelled: You rejected the MetaMask approval.",
    msgInsufficientFunds: "Transaction failed: Insufficient balance or gas fee (BNB) in your wallet.",
    msgNetworkError: "Network error: Please ensure you are on the BSC network and try again.",
    msgGenericError: "An error occurred: ",
    auditConnect: "CONNECT",
    auditInspect: "INSPECT",
    auditPay: "PAYMENT",
    auditUpdate: "UPDATE",
    auditAdmin: "ADMIN",
    auditSend: "TRANSFER",
    auditError: "ERROR",
    auditCancel: "CANCEL",
    auditPrice: "PRICE",
    auditLogo: "LOGO",
    auditMetadata: "METADATA",
    auditLinks: "LINKS",
    auditComplete: "COMPLETE",
    auditApprove: "APPROVE",
    auditRemove: "REMOVE",
    auditTokenLoad: "TOKEN LOAD",
    infoLogo: "Logo URI",
    infoMetadata: "Metadata URI",
    infoWeb: "Website",
    infoSocial: "Social Media",
    infoDocs: "Documentation",
    infoEmpty: "(empty)",
    infoUpdated: "Updated",
    infoRegisteredBy: "Registered by",
    missingLogo: "Logo missing",
    missingMetadata: "Metadata missing",
    missingWeb: "Website missing",
    missingSocial: "Social media missing",
    missingDocs: "Documentation missing",
    msgConfirmSend: "Confirm: Recipient:",
    msgAmount: "Amount:",
    msgNetwork: "Network:",
    msgAdminFeeNote: "Note: System owner only pays BNB gas fee. Service fee is free.",
    yes: "Yes",
    no: "No"
  },
  it: {
    gateTitle: "CENTRO AGGIORNAMENTO TOKEN",
    gateDesc: "Il potere è ora tuo. Collega il tuo wallet e prendi il controllo.",
    connectWallet: "COLLEGA WALLET",
    brandSubtitle: "MACCHINA AGGIORNAMENTO LOGO & METADATA TOKEN",
    timeMachine: "⏳ Macchina del Tempo",
    walletWaiting: "In attesa del Wallet...",
    heroBadge: "LOGO · METADATA · SITO WEB · SOCIAL MEDIA · DOCUMENTAZIONE",
    heroTitle: "Macchina Aggiornamento Token",
    heroDesc: "Inserisci l'indirizzo del token, paga la tariffa di servizio e registra i tuoi dati on-chain.",
    step1Title: "1. Stato Token & Diritto di Servizio",
    step1Desc: "Inserisci l'indirizzo del contratto, ispeziona lo stato attuale e ottieni un diritto di servizio attivo.",
    tokenPlaceholder: "0x... Indirizzo Contratto Token",
    inspectBtn: "Ispeziona Stato Token",
    payBtn: "Ottieni Diritto di Servizio",
    stRegisteredLabel: "Registrato?",
    stRegisteredExpl: "Mostra se il tuo indirizzo token è stato precedentemente aggiunto al nostro sistema.",
    stActiveLabel: "Attivo?",
    stActiveExpl: "Indica se il token può attualmente essere elaborato nel sistema.",
    stRightLabel: "Diritto di Servizio",
    stNotChecked: "Non verificato",
    stRightExpl: "Mostra se questo wallet ha un diritto di aggiornamento pagato per il token selezionato.",
    step2Title: "2. Logo (IPFS) & Metadata",
    dropText: "Trascina o seleziona un logo",
    logoResultDefault: "Esattamente 512×512 px · Max 5 MB",
    btnLogoUpdate: "Registra Logo on-chain (IPFS)",
    metadataLabel: "Metadata URI (Opzionale)",
    metadataPlaceholder: "ipfs://... o https://...",
    btnMetadataUpdate: "Aggiorna Metadata",
    step3Title: "3. Link Ufficiali & Gestione Servizio",
    step3Desc: "Aggiungi permanentemente sito web, social media e indirizzi di documentazione alla blockchain.",
    webPlaceholder: "Sito Web (https://...)",
    socialPlaceholder: "Social Media (X / Telegram https://...)",
    docsPlaceholder: "Documentazione (https://...)",
    btnLinksUpdate: "Aggiorna Link Ufficiali",
    btnCancelService: "🗑️ Termina Servizio (Logout)",
    adminTitle: "Centro di Controllo Admin",
    adminDesc: "Quest'area è esclusiva per il wallet <b>0xA4A6...335D</b>. Tutte le operazioni di sistema sono gratuite, le tariffe raccolte vengono inviate direttamente a questo indirizzo. Solo la tariffa gas BNB viene pagata.",
    adminPriceTitle: "Prezzo di Sistema",
    pricePlaceholder: "Nuovo Prezzo Servizio (USDT)",
    btnPriceUpdate: "Aggiorna Prezzo",
    adminSendTitle: "Invio USDT Manuale",
    sendToPlaceholder: "Indirizzo Destinatario (0x...)",
    sendAmountPlaceholder: "Importo (USDT)",
    btnSendUsdt: "Invia 50 USDT",
    adminTokenUpdateTitle: "Aggiornamento Info Token",
    adminTokenUpdateDesc: "Aggiorna le informazioni di qualsiasi token di cui sei proprietario. Nessuna tariffa di servizio richiesta.",
    adminTokenPlaceholder: "Indirizzo Token (0x...)",
    btnLoadToken: "Carica Info Token",
    adminLogoPlaceholder: "Nuovo Logo URI (ipfs:// o https://)",
    adminMetadataPlaceholder: "Nuovo Metadata URI",
    adminWebPlaceholder: "Nuovo Sito Web",
    adminSocialPlaceholder: "Nuovo Social Media",
    adminDocsPlaceholder: "Nuova Documentazione",
    btnAdminLogo: "Aggiorna Logo",
    btnAdminMetadata: "Aggiorna Metadata",
    btnAdminLinks: "Aggiorna Link",
    adminCompleteTitle: "Completa Mancanti",
    adminCompleteDesc: "Rileva le informazioni mancanti sul token caricato, inserisci valori reali e salva on-chain. Non vengono scritti valori segnaposto.",
    btnCompleteMissing: "Salva Mancanti Inseriti On-Chain",
    adminApproveTitle: "Approva / Rimuovi",
    adminApproveDesc: "Gestisci il diritto di servizio del token: attivalo per il wallet collegato o annulla il diritto di servizio.",
    approveTokenPlaceholder: "Indirizzo Token (0x...)",
    btnApprove: "Approva (Attivo)",
    btnRemove: "Rimuovi (Inattivo)",
    adminSystemOwner: "Proprietario del Sistema",
    adminUnlimited: "Accesso Gratuito e Illimitato",
    adminActive: "Attivo",
    adminTreasury: "Wallet Tesoreria",
    adminConnected: "Collegato",
    auditLogTitle: "📋 Ispezione & Cronologia Transazioni (HD)",
    auditLogDesc: "Tutte le operazioni eseguite nel sistema vengono visualizzate qui sullo schermo HD: connessioni wallet, ispezioni token, pagamenti, aggiornamenti, operazioni admin ed errori.",
    auditEmpty: "Nessun record di transazione ancora.",
    btnClearLog: "Cancella Cronologia",
    msgWalletConnected: "✅ Wallet collegato con successo.",
    msgWalletConnectedAdmin: "👑 Amministratore di Sistema collegato. Tutte le tue operazioni sono gratuite. Le tariffe di servizio verranno inviate a questo wallet.",
    msgServiceRightActive: "✅ Il tuo diritto di servizio è attivo. Puoi effettuare i tuoi aggiornamenti qui sotto.",
    msgServiceRightInactive: "⚠️ Nessun diritto di servizio attivo. Paga la tariffa di servizio per effettuare aggiornamenti.",
    msgAdminNoPay: "👑 Come Amministratore di Sistema, non devi pagare, sei direttamente autorizzato.",
    msgFreeAccess: "È stato concesso l'accesso gratuito per questo wallet.",
    msgApproveWaiting: "⏳ In attesa dell'approvazione di spesa USDT da MetaMask... Controlla il tuo wallet.",
    msgPayWaiting: "⏳ In attesa dell'approvazione MetaMask per il pagamento...",
    msgPaySuccess: "✅ Transazione confermata! Pagamento riuscito e diritto di servizio concesso.",
    msgPriceWaiting: "⏳ Aggiornamento prezzo, conferma in MetaMask...",
    msgPriceSuccess: "✅ Prezzo di sistema aggiornato con successo a",
    msgPriceSuccess2: "USDT.",
    msgCancelConfirm: "Terminerai il tuo diritto di servizio e ti disconnetterai. Per aggiornare di nuovo, dovrai pagare nuovamente la tariffa di servizio. Confermi?",
    msgCancelWaiting: "⏳ Terminazione diritto di servizio, conferma nel tuo wallet...",
    msgCancelSuccess: "✅ Diritto di servizio terminato con successo.",
    msgUploadWaiting: "⏳ Caricamento immagine sul server, attendi...",
    msgUploadCached: "⚡ Questa immagine esiste già nel sistema, corrispondenza trovata senza consumare la tua quota.",
    msgLogoWaiting: "⏳ Registrazione indirizzo IPFS on-chain, in attesa di approvazione MetaMask...",
    msgLogoSuccess: "✅ Logo registrato on-chain e aggiornato con successo.",
    msgMetadataWaiting: "⏳ Registrazione metadata on-chain, conferma in MetaMask...",
    msgMetadataSuccess: "✅ Metadata aggiornato con successo.",
    msgLinksWaiting: "⏳ Registrazione link ufficiali on-chain, conferma in MetaMask...",
    msgLinksSuccess: "✅ Link ufficiali aggiornati con successo.",
    msgSendWaiting: "⏳ In attesa dell'approvazione MetaMask per il trasferimento USDT...",
    msgSendSuccess: "✅ Trasferimento USDT riuscito!",
    msgAdminTokenLoaded: "✅ Info token caricate. Puoi completare gli elementi mancanti.",
    msgAdminNoMissing: "✅ Tutte le info complete, nessun mancante trovato.",
    msgAdminCompleting: "⏳ Completamento informazioni mancanti...",
    msgAdminCompleteSuccess: "✅ Informazioni mancanti completate con successo.",
    msgAdminApproveWaiting: "⏳ Aggiornamento stato token, conferma in MetaMask...",
    msgAdminApproveSuccess: "✅ Stato token aggiornato.",
    errNoWallet: "Nessun MetaMask o wallet Web3 simile trovato. Installa MetaMask nel tuo browser.",
    errSwitchBsc: "Passa alla rete BSC (BNB Smart Chain) nel tuo wallet.",
    errInvalidAddress: "Inserisci un indirizzo smart contract valido.",
    errConnectWallet: "Collega prima il tuo wallet.",
    errNoActiveRight: "Nessun diritto di servizio attivo. Paga dalla sezione ispezione.",
    errNoFile: "Seleziona prima un file logo.",
    errNoMetadata: "Devi inserire un Metadata URI valido.",
    errNoLinks: "Devi compilare almeno un campo link per salvare.",
    errNotAdmin: "Questa operazione può essere eseguita solo dall'amministratore di sistema.",
    errInvalidPrice: "Inserisci un importo USDT valido.",
    errNoToken: "Carica prima lo stato del token.",
    errServerUpload: "Errore di caricamento del server.",
    errInvalidSendAddress: "Inserisci un indirizzo destinatario valido.",
    errInvalidSendAmount: "Inserisci un importo USDT valido.",
    errInsufficientBalance: "Saldo USDT insufficiente.",
    fileSizeError: "✕ La dimensione dell'immagine supera il limite di 5 MB.",
    fileSizeOk: "✓ Esattamente 512x512 px compatibile",
    fileSizeWrong: "✕ Errore: L'immagine deve essere esattamente 512x512 pixel!",
    msgActionRejected: "Transazione annullata: Hai rifiutato l'approvazione MetaMask.",
    msgInsufficientFunds: "Transazione fallita: Saldo o tariffa gas (BNB) insufficiente nel tuo wallet.",
    msgNetworkError: "Errore di rete: Assicurati di essere sulla rete BSC e riprova.",
    msgGenericError: "Si è verificato un errore: ",
    auditConnect: "CONNESSIONE",
    auditInspect: "ISPEZIONE",
    auditPay: "PAGAMENTO",
    auditUpdate: "AGGIORNAMENTO",
    auditAdmin: "ADMIN",
    auditSend: "TRASFERIMENTO",
    auditError: "ERRORE",
    auditCancel: "ANNULLA",
    auditPrice: "PREZZO",
    auditLogo: "LOGO",
    auditMetadata: "METADATA",
    auditLinks: "LINK",
    auditComplete: "COMPLETA",
    auditApprove: "APPROVA",
    auditRemove: "RIMUOVI",
    auditTokenLoad: "CARICA TOKEN",
    infoLogo: "Logo URI",
    infoMetadata: "Metadata URI",
    infoWeb: "Sito Web",
    infoSocial: "Social Media",
    infoDocs: "Documentazione",
    infoEmpty: "(vuoto)",
    infoUpdated: "Aggiornato",
    infoRegisteredBy: "Registrato da",
    missingLogo: "Logo mancante",
    missingMetadata: "Metadata mancante",
    missingWeb: "Sito web mancante",
    missingSocial: "Social media mancante",
    missingDocs: "Documentazione mancante",
    msgConfirmSend: "Conferma: Destinatario:",
    msgAmount: "Importo:",
    msgNetwork: "Rete:",
    msgAdminFeeNote: "Nota: Il proprietario del sistema paga solo la tariffa gas BNB. La tariffa di servizio è gratuita.",
    yes: "Sì",
    no: "No"
  },
  es: {
    gateTitle: "CENTRO DE ACTUALIZACIÓN DE TOKEN",
    gateDesc: "El poder ahora es tuyo. Conecta tu wallet y toma el control.",
    connectWallet: "CONECTAR WALLET",
    brandSubtitle: "MÁQUINA DE ACTUALIZACIÓN DE LOGO Y METADATA DE TOKEN",
    timeMachine: "⏳ Máquina del Tiempo",
    walletWaiting: "Esperando Wallet...",
    heroBadge: "LOGO · METADATA · SITIO WEB · REDES SOCIALES · DOCUMENTACIÓN",
    heroTitle: "Máquina de Actualización de Token",
    heroDesc: "Ingresa la dirección de tu token, paga la tarifa de servicio y registra tus datos on-chain.",
    step1Title: "1. Estado del Token y Derecho de Servicio",
    step1Desc: "Ingresa la dirección del contrato, inspecciona el estado actual y obtén un derecho de servicio activo.",
    tokenPlaceholder: "0x... Dirección del Contrato del Token",
    inspectBtn: "Inspeccionar Estado del Token",
    payBtn: "Obtener Derecho de Servicio",
    stRegisteredLabel: "¿Registrado?",
    stRegisteredExpl: "Muestra si la dirección de tu token ha sido añadida previamente a nuestro sistema.",
    stActiveLabel: "¿Activo?",
    stActiveExpl: "Indica si el token puede procesarse actualmente en el sistema.",
    stRightLabel: "Derecho de Servicio",
    stNotChecked: "No verificado",
    stRightExpl: "Muestra si esta wallet tiene un derecho de actualización pagado para el token seleccionado.",
    step2Title: "2. Logo (IPFS) y Metadata",
    dropText: "Arrastra o selecciona un logo",
    logoResultDefault: "Exactamente 512×512 px · Máx 5 MB",
    btnLogoUpdate: "Registrar Logo on-chain (IPFS)",
    metadataLabel: "Metadata URI (Opcional)",
    metadataPlaceholder: "ipfs://... o https://...",
    btnMetadataUpdate: "Actualizar Metadata",
    step3Title: "3. Enlaces Oficiales y Gestión de Servicio",
    step3Desc: "Añade permanentemente direcciones de sitio web, redes sociales y documentación a la blockchain.",
    webPlaceholder: "Sitio Web (https://...)",
    socialPlaceholder: "Redes Sociales (X / Telegram https://...)",
    docsPlaceholder: "Documentación (https://...)",
    btnLinksUpdate: "Actualizar Enlaces Oficiales",
    btnCancelService: "🗑️ Terminar Servicio (Cerrar Sesión)",
    adminTitle: "Centro de Control Admin",
    adminDesc: "Esta área es exclusiva para la wallet <b>0xA4A6...335D</b>. Todas las operaciones del sistema son gratuitas, las tarifas recaudadas se envían directamente a esta dirección. Solo se paga la tarifa de gas BNB.",
    adminPriceTitle: "Precio del Sistema",
    pricePlaceholder: "Nuevo Precio de Servicio (USDT)",
    btnPriceUpdate: "Actualizar Precio",
    adminSendTitle: "Envío Manual de USDT",
    sendToPlaceholder: "Dirección del Destinatario (0x...)",
    sendAmountPlaceholder: "Cantidad (USDT)",
    btnSendUsdt: "Enviar 50 USDT",
    adminTokenUpdateTitle: "Actualización de Info de Token",
    adminTokenUpdateDesc: "Actualiza la información de cualquier token que poseas. No se requiere tarifa de servicio.",
    adminTokenPlaceholder: "Dirección del Token (0x...)",
    btnLoadToken: "Cargar Info del Token",
    adminLogoPlaceholder: "Nuevo Logo URI (ipfs:// o https://)",
    adminMetadataPlaceholder: "Nuevo Metadata URI",
    adminWebPlaceholder: "Nuevo Sitio Web",
    adminSocialPlaceholder: "Nuevas Redes Sociales",
    adminDocsPlaceholder: "Nueva Documentación",
    btnAdminLogo: "Actualizar Logo",
    btnAdminMetadata: "Actualizar Metadata",
    btnAdminLinks: "Actualizar Enlaces",
    adminCompleteTitle: "Completar Faltantes",
    adminCompleteDesc: "Detecta la información faltante en el token cargado, ingresa valores reales y guarda on-chain. No se escriben valores de marcador de posición.",
    btnCompleteMissing: "Guardar Faltantes Ingresados On-Chain",
    adminApproveTitle: "Aprobar / Eliminar",
    adminApproveDesc: "Gestiona el derecho de servicio del token: actívalo para la wallet conectada o cancela el derecho de servicio.",
    approveTokenPlaceholder: "Dirección del Token (0x...)",
    btnApprove: "Aprobar (Activo)",
    btnRemove: "Eliminar (Inactivo)",
    adminSystemOwner: "Propietario del Sistema",
    adminUnlimited: "Acceso Gratuito e Ilimitado",
    adminActive: "Activo",
    adminTreasury: "Wallet de Tesorería",
    adminConnected: "Conectado",
    auditLogTitle: "📋 Inspección e Historial de Transacciones (HD)",
    auditLogDesc: "Todas las operaciones realizadas en el sistema se muestran aquí en la pantalla HD: conexiones de wallet, inspecciones de token, pagos, actualizaciones, operaciones admin y errores.",
    auditEmpty: "Aún no hay registros de transacciones.",
    btnClearLog: "Borrar Historial",
    msgWalletConnected: "✅ Wallet conectada exitosamente.",
    msgWalletConnectedAdmin: "👑 Administrador del Sistema conectado. Todas sus operaciones son gratuitas. Las tarifas de servicio se enviarán a esta wallet.",
    msgServiceRightActive: "✅ Su derecho de servicio está activo. Puede realizar sus actualizaciones a continuación.",
    msgServiceRightInactive: "⚠️ Sin derecho de servicio activo. Pague la tarifa de servicio para realizar actualizaciones.",
    msgAdminNoPay: "👑 Como Administrador del Sistema, no necesita pagar, está directamente autorizado.",
    msgFreeAccess: "Se ha otorgado acceso gratuito para esta wallet.",
    msgApproveWaiting: "⏳ Esperando aprobación de gasto USDT de MetaMask... Verifique su wallet.",
    msgPayWaiting: "⏳ Esperando aprobación de MetaMask para pago...",
    msgPaySuccess: "✅ ¡Transacción confirmada! Pago exitoso y derecho de servicio otorgado.",
    msgPriceWaiting: "⏳ Actualizando precio, confirme en MetaMask...",
    msgPriceSuccess: "✅ Precio del sistema actualizado exitosamente a",
    msgPriceSuccess2: "USDT.",
    msgCancelConfirm: "Terminará su derecho de servicio y cerrará sesión. Para actualizar nuevamente, deberá pagar la tarifa de servicio nuevamente. ¿Confirma?",
    msgCancelWaiting: "⏳ Terminando derecho de servicio, confirme en su wallet...",
    msgCancelSuccess: "✅ Derecho de servicio terminado exitosamente.",
    msgUploadWaiting: "⏳ Subiendo imagen al servidor, espere...",
    msgUploadCached: "⚡ Esta imagen ya existe en el sistema, coincidencia encontrada sin consumir su cuota.",
    msgLogoWaiting: "⏳ Registrando dirección IPFS on-chain, esperando aprobación de MetaMask...",
    msgLogoSuccess: "✅ Logo registrado exitosamente on-chain y actualizado.",
    msgMetadataWaiting: "⏳ Registrando metadata on-chain, confirme en MetaMask...",
    msgMetadataSuccess: "✅ Metadata actualizada exitosamente.",
    msgLinksWaiting: "⏳ Registrando enlaces oficiales on-chain, confirme en MetaMask...",
    msgLinksSuccess: "✅ Enlaces oficiales actualizados exitosamente.",
    msgSendWaiting: "⏳ Esperando aprobación de MetaMask para transferencia USDT...",
    msgSendSuccess: "✅ ¡Transferencia USDT exitosa!",
    msgAdminTokenLoaded: "✅ Información del token cargada. Puede completar los elementos faltantes.",
    msgAdminNoMissing: "✅ Toda la información está completa, no se encontraron faltantes.",
    msgAdminCompleting: "⏳ Completando información faltante...",
    msgAdminCompleteSuccess: "✅ Información faltante completada exitosamente.",
    msgAdminApproveWaiting: "⏳ Actualizando estado del token, confirme en MetaMask...",
    msgAdminApproveSuccess: "✅ Estado del token actualizado.",
    errNoWallet: "No se encontró MetaMask ni wallet Web3 similar. Instale MetaMask en su navegador.",
    errSwitchBsc: "Cambie a la red BSC (BNB Smart Chain) en su wallet.",
    errInvalidAddress: "Ingrese una dirección de contrato inteligente válida.",
    errConnectWallet: "Conecte su wallet primero.",
    errNoActiveRight: "Sin derecho de servicio activo. Pague desde la sección de inspección.",
    errNoFile: "Seleccione un archivo de logo primero.",
    errNoMetadata: "Debe ingresar un Metadata URI válido.",
    errNoLinks: "Debe completar al menos un campo de enlace para guardar.",
    errNotAdmin: "Esta operación solo puede ser realizada por el administrador del sistema.",
    errInvalidPrice: "Ingrese una cantidad de USDT válida.",
    errNoToken: "Cargue el estado del token primero.",
    errServerUpload: "Error de carga del servidor.",
    errInvalidSendAddress: "Ingrese una dirección de destinatario válida.",
    errInvalidSendAmount: "Ingrese una cantidad de USDT válida.",
    errInsufficientBalance: "Saldo USDT insuficiente.",
    fileSizeError: "✕ El tamaño de la imagen excede el límite de 5 MB.",
    fileSizeOk: "✓ Exactamente 512x512 px compatible",
    fileSizeWrong: "✕ Error: ¡La imagen debe ser exactamente 512x512 píxeles!",
    msgActionRejected: "Transacción cancelada: Rechazó la aprobación de MetaMask.",
    msgInsufficientFunds: "Transacción fallida: Saldo o tarifa de gas (BNB) insuficiente en su wallet.",
    msgNetworkError: "Error de red: Asegúrese de estar en la red BSC e inténtelo de nuevo.",
    msgGenericError: "Ocurrió un error: ",
    auditConnect: "CONEXIÓN",
    auditInspect: "INSPECCIÓN",
    auditPay: "PAGO",
    auditUpdate: "ACTUALIZACIÓN",
    auditAdmin: "ADMIN",
    auditSend: "TRANSFERENCIA",
    auditError: "ERROR",
    auditCancel: "CANCELAR",
    auditPrice: "PRECIO",
    auditLogo: "LOGO",
    auditMetadata: "METADATA",
    auditLinks: "ENLACES",
    auditComplete: "COMPLETAR",
    auditApprove: "APROBAR",
    auditRemove: "ELIMINAR",
    auditTokenLoad: "CARGAR TOKEN",
    infoLogo: "Logo URI",
    infoMetadata: "Metadata URI",
    infoWeb: "Sitio Web",
    infoSocial: "Redes Sociales",
    infoDocs: "Documentación",
    infoEmpty: "(vacío)",
    infoUpdated: "Actualizado",
    infoRegisteredBy: "Registrado por",
    missingLogo: "Logo faltante",
    missingMetadata: "Metadata faltante",
    missingWeb: "Sitio web faltante",
    missingSocial: "Redes sociales faltantes",
    missingDocs: "Documentación faltante",
    msgConfirmSend: "Confirmar: Destinatario:",
    msgAmount: "Cantidad:",
    msgNetwork: "Red:",
    msgAdminFeeNote: "Nota: El propietario del sistema solo paga la tarifa de gas BNB. La tarifa de servicio es gratuita.",
    yes: "Sí",
    no: "No"
  },
  ru: {
    gateTitle: "ЦЕНТР ОБНОВЛЕНИЯ ТОКЕНОВ",
    gateDesc: "Теперь сила в ваших руках. Подключите кошелёк и возьмите контроль.",
    connectWallet: "ПОДКЛЮЧИТЬ КОШЕЛЁК",
    brandSubtitle: "МАШИНА ОБНОВЛЕНИЯ ЛОГОТИПА И МЕТАДАННЫХ ТОКЕНОВ",
    timeMachine: "⏳ Машина Времени",
    walletWaiting: "Ожидание кошелька...",
    heroBadge: "ЛОГОТИП · МЕТАДАННЫЕ · ВЕБ-САЙТ · СОЦИАЛЬНЫЕ СЕТИ · ДОКУМЕНТАЦИЯ",
    heroTitle: "Машина Обновления Токенов",
    heroDesc: "Введите адрес токена, оплатите сервисный сбор и запишите данные в блокчейн.",
    step1Title: "1. Статус Токена и Право на Услугу",
    step1Desc: "Введите адрес контракта, проверьте текущий статус и получите активное право на услугу.",
    tokenPlaceholder: "0x... Адрес контракта токена",
    inspectBtn: "Проверить Статус Токена",
    payBtn: "Получить Право на Услугу",
    stRegisteredLabel: "Зарегистрирован?",
    stRegisteredExpl: "Показывает, был ли адрес вашего токена ранее добавлен в нашу систему.",
    stActiveLabel: "Активен?",
    stActiveExpl: "Указывает, может ли токен в настоящее время обрабатываться в системе.",
    stRightLabel: "Право на Услугу",
    stNotChecked: "Не проверено",
    stRightExpl: "Показывает, есть ли у этого кошелька оплаченное право обновления для выбранного токена.",
    step2Title: "2. Логотип (IPFS) и Метаданные",
    dropText: "Перетащите или выберите логотип",
    logoResultDefault: "Точно 512×512 px · Макс 5 MB",
    btnLogoUpdate: "Записать Логотип в блокчейн (IPFS)",
    metadataLabel: "Metadata URI (Необязательно)",
    metadataPlaceholder: "ipfs://... или https://...",
    btnMetadataUpdate: "Обновить Метаданные",
    step3Title: "3. Официальные Ссылки и Управление Услугой",
    step3Desc: "Навсегда добавьте адреса веб-сайта, социальных сетей и документации в блокчейн.",
    webPlaceholder: "Веб-сайт (https://...)",
    socialPlaceholder: "Социальные сети (X / Telegram https://...)",
    docsPlaceholder: "Документация (https://...)",
    btnLinksUpdate: "Обновить Официальные Ссылки",
    btnCancelService: "🗑️ Прекратить Услугу (Выйти)",
    adminTitle: "Центр Управления Администратора",
    adminDesc: "Эта область exclusiva для кошелька <b>0xA4A6...335D</b>. Все системные операции бесплатны, собранные сборы отправляются напрямую на этот адрес. Оплачивается только газ BNB.",
    adminPriceTitle: "Системная Цена",
    pricePlaceholder: "Новая Цена Услуги (USDT)",
    btnPriceUpdate: "Обновить Цену",
    adminSendTitle: "Ручная Отправка USDT",
    sendToPlaceholder: "Адрес Получателя (0x...)",
    sendAmountPlaceholder: "Сумма (USDT)",
    btnSendUsdt: "Отправить 50 USDT",
    adminTokenUpdateTitle: "Обновление Информации Токена",
    adminTokenUpdateDesc: "Обновляйте информацию любого токена, которым вы владеете. Сервисный сбор не требуется.",
    adminTokenPlaceholder: "Адрес Токена (0x...)",
    btnLoadToken: "Загрузить Информацию Токена",
    adminLogoPlaceholder: "Новый Logo URI (ipfs:// или https://)",
    adminMetadataPlaceholder: "Новый Metadata URI",
    adminWebPlaceholder: "Новый Веб-сайт",
    adminSocialPlaceholder: "Новые Социальные сети",
    adminDocsPlaceholder: "Новая Документация",
    btnAdminLogo: "Обновить Логотип",
    btnAdminMetadata: "Обновить Метаданные",
    btnAdminLinks: "Обновить Ссылки",
    adminCompleteTitle: "Заполнить Пропуски",
    adminCompleteDesc: "Обнаруживайте недостающую информацию о загруженном токене, вводите реальные значения и сохраняйте в блокчейне. Значения-заполнители не записываются.",
    btnCompleteMissing: "Сохранить Введённые Пропуски в Блокчейне",
    adminApproveTitle: "Утвердить / Удалить",
    adminApproveDesc: "Управляйте правом на услугу токена: активируйте для подключённого кошелька или отмените право на услугу.",
    approveTokenPlaceholder: "Адрес Токена (0x...)",
    btnApprove: "Утвердить (Активно)",
    btnRemove: "Удалить (Неактивно)",
    adminSystemOwner: "Владелец Системы",
    adminUnlimited: "Неограниченный и Бесплатный Доступ",
    adminActive: "Активен",
    adminTreasury: "Кошелёк Казны",
    adminConnected: "Подключён",
    auditLogTitle: "📋 Инспекция и История Транзакций (HD)",
    auditLogDesc: "Все операции, выполненные в системе, отображаются здесь на HD-экране: подключения кошелька, проверки токенов, платежи, обновления, административные операции и ошибки.",
    auditEmpty: "Записей транзакций пока нет.",
    btnClearLog: "Очистить Историю",
    msgWalletConnected: "✅ Кошелёк успешно подключён.",
    msgWalletConnectedAdmin: "👑 Администратор Системы подключён. Все ваши операции бесплатны. Сервисные сборы будут отправлены на этот кошелёк.",
    msgServiceRightActive: "✅ Ваше право на услугу активно. Вы можете выполнять обновления ниже.",
    msgServiceRightInactive: "⚠️ Нет активного права на услугу. Оплатите сервисный сбор для обновлений.",
    msgAdminNoPay: "👑 Как Администратор Системы, вам не нужно платить, вы напрямую авторизованы.",
    msgFreeAccess: "Для этого кошелька предоставлен бесплатный доступ.",
    msgApproveWaiting: "⏳ Ожидание одобрения расхода USDT от MetaMask... Проверьте ваш кошелёк.",
    msgPayWaiting: "⏳ Ожидание одобрения MetaMask для платежа...",
    msgPaySuccess: "✅ Транзакция подтверждена! Платёж успешен, право на услугу предоставлено.",
    msgPriceWaiting: "⏳ Обновление цены, подтвердите в MetaMask...",
    msgPriceSuccess: "✅ Системная цена успешно обновлена до",
    msgPriceSuccess2: "USDT.",
    msgCancelConfirm: "Вы прекратите своё право на услугу и выйдете. Для повторного обновления вам нужно будет снова оплатить сервисный сбор. Подтверждаете?",
    msgCancelWaiting: "⏳ Прекращение права на услугу, подтвердите в вашем кошельке...",
    msgCancelSuccess: "✅ Право на услугу успешно прекращено.",
    msgUploadWaiting: "⏳ Загрузка изображения на сервер, подождите...",
    msgUploadCached: "⚡ Это изображение уже существует в системе, совпадение найдено без расхода квоты.",
    msgLogoWaiting: "⏳ Запись IPFS-адреса в блокчейн, ожидание одобрения MetaMask...",
    msgLogoSuccess: "✅ Логотип успешно записан в блокчейн и обновлён.",
    msgMetadataWaiting: "⏳ Запись метаданных в блокчейн, подтвердите в MetaMask...",
    msgMetadataSuccess: "✅ Метаданные успешно обновлены.",
    msgLinksWaiting: "⏳ Запись официальных ссылок в блокчейн, подтвердите в MetaMask...",
    msgLinksSuccess: "✅ Официальные ссылки успешно обновлены.",
    msgSendWaiting: "⏳ Ожидание одобрения MetaMask для перевода USDT...",
    msgSendSuccess: "✅ Перевод USDT успешно выполнен!",
    msgAdminTokenLoaded: "✅ Информация о токене загружена. Вы можете заполнить пропуски.",
    msgAdminNoMissing: "✅ Вся информация полна, пропусков не найдено.",
    msgAdminCompleting: "⏳ Заполнение недостающей информации...",
    msgAdminCompleteSuccess: "✅ Недостающая информация успешно заполнена.",
    msgAdminApproveWaiting: "⏳ Обновление статуса токена, подтвердите в MetaMask...",
    msgAdminApproveSuccess: "✅ Статус токена обновлён.",
    errNoWallet: "MetaMask или аналогичный Web3-кошелёк не найден. Установите MetaMask в ваш браузер.",
    errSwitchBsc: "Переключитесь на сеть BSC (BNB Smart Chain) в вашем кошельке.",
    errInvalidAddress: "Введите действительный адрес смарт-контракта.",
    errConnectWallet: "Сначала подключите ваш кошелёк.",
    errNoActiveRight: "Нет активного права на услугу. Оплатите из раздела инспекции.",
    errNoFile: "Сначала выберите файл логотипа.",
    errNoMetadata: "Вы должны ввести действительный Metadata URI.",
    errNoLinks: "Вы должны заполнить хотя бы одно поле ссылки для сохранения.",
    errNotAdmin: "Эту операцию может выполнять только администратор системы.",
    errInvalidPrice: "Введите действительную сумму USDT.",
    errNoToken: "Сначала загрузите статус токена.",
    errServerUpload: "Произошла ошибка загрузки на сервер.",
    errInvalidSendAddress: "Введите действительный адрес получателя.",
    errInvalidSendAmount: "Введите действительную сумму USDT.",
    errInsufficientBalance: "Недостаточный баланс USDT.",
    fileSizeError: "✕ Размер изображения превышает лимит 5 MB.",
    fileSizeOk: "✓ Точно 512x512 px совместимо",
    fileSizeWrong: "✕ Ошибка: Изображение должно быть точно 512x512 пикселей!",
    msgActionRejected: "Транзакция отменена: Вы отклонили одобрение MetaMask.",
    msgInsufficientFunds: "Транзакция не удалась: Недостаточно баланса или газа (BNB) в вашем кошельке.",
    msgNetworkError: "Сетевая ошибка: Убедитесь, что вы в сети BSC, и попробуйте снова.",
    msgGenericError: "Произошла ошибка: ",
    auditConnect: "ПОДКЛЮЧЕНИЕ",
    auditInspect: "ИНСПЕКЦИЯ",
    auditPay: "ПЛАТЕЖ",
    auditUpdate: "ОБНОВЛЕНИЕ",
    auditAdmin: "АДМИН",
    auditSend: "ПЕРЕВОД",
    auditError: "ОШИБКА",
    auditCancel: "ОТМЕНА",
    auditPrice: "ЦЕНА",
    auditLogo: "ЛОГОТИП",
    auditMetadata: "МЕТАДАННЫЕ",
    auditLinks: "ССЫЛКИ",
    auditComplete: "ЗАПОЛНЕНИЕ",
    auditApprove: "УТВЕРДИТЬ",
    auditRemove: "УДАЛИТЬ",
    auditTokenLoad: "ЗАГРУЗКА ТОКЕНА",
    infoLogo: "Logo URI",
    infoMetadata: "Metadata URI",
    infoWeb: "Веб-сайт",
    infoSocial: "Социальные сети",
    infoDocs: "Документация",
    infoEmpty: "(пусто)",
    infoUpdated: "Обновлено",
    infoRegisteredBy: "Зарегистрировал",
    missingLogo: "Логотип отсутствует",
    missingMetadata: "Метаданные отсутствуют",
    missingWeb: "Веб-сайт отсутствует",
    missingSocial: "Социальные сети отсутствуют",
    missingDocs: "Документация отсутствует",
    msgConfirmSend: "Подтвердить: Получатель:",
    msgAmount: "Сумма:",
    msgNetwork: "Сеть:",
    msgAdminFeeNote: "Примечание: Владелец системы платит только за газ BNB. Сервисный сбор бесплатен.",
    yes: "Да",
    no: "Нет"
  },
  ar: {
    gateTitle: "مركز تحديث التوكن",
    gateDesc: "القوة الآن بين يديك. اربط محفظتك وتحكم.",
    connectWallet: "ربط المحفظة",
    brandSubtitle: "آلة تحديث شعار وبيانات التوكن",
    timeMachine: "⏳ آلة الزمن",
    walletWaiting: "في انتظار المحفظة...",
    heroBadge: "شعار · بيانات · موقع · وسائل التواصل · وثائق",
    heroTitle: "آلة تحديث التوكن",
    heroDesc: "أدخل عنوان التوكن، ادفع رسوم الخدمة، وسجل بياناتك على البلوكتشين.",
    step1Title: "1. حالة التوكن وحق الخدمة",
    step1Desc: "أدخل عنوان العقد، افحص الحالة الحالية، واكسب حق خدمة نشط.",
    tokenPlaceholder: "0x... عنوان عقد التوكن",
    inspectBtn: "فحص حالة التوكن",
    payBtn: "الحصول على حق الخدمة",
    stRegisteredLabel: "مسجل؟",
    stRegisteredExpl: "يوضح ما إذا كان عنوان التوكن قد أُضيف سابقًا إلى نظامنا.",
    stActiveLabel: "نشط؟",
    stActiveExpl: "يشير إلى ما إذا كان التوكن يمكن معالجته حاليًا في النظام.",
    stRightLabel: "حق الخدمة",
    stNotChecked: "غير محدد",
    stRightExpl: "يوضح ما إذا كانت هذه المحفظة لديها حق تحديث مدفوع للتوكن المحدد.",
    step2Title: "2. الشعار (IPFS) والبيانات",
    dropText: "اسحب أو اختر شعارًا",
    logoResultDefault: "بالضبط 512×512 بكسل · بحد أقصى 5 ميجابايت",
    btnLogoUpdate: "تسجيل الشعار على البلوكتشين (IPFS)",
    metadataLabel: "Metadata URI (اختياري)",
    metadataPlaceholder: "ipfs://... أو https://...",
    btnMetadataUpdate: "تحديث البيانات",
    step3Title: "3. الروابط الرسمية وإدارة الخدمة",
    step3Desc: "أضف عناوين موقع الويب ووسائل التواصل الاجتماعي والوثائق بشكل دائم إلى البلوكتشين.",
    webPlaceholder: "موقع الويب (https://...)",
    socialPlaceholder: "وسائل التواصل (X / Telegram https://...)",
    docsPlaceholder: "الوثائق (https://...)",
    btnLinksUpdate: "تحديث الروابط الرسمية",
    btnCancelService: "🗑️ إنهاء الخدمة (تسجيل الخروج)",
    adminTitle: "مركز تحكم المسؤول",
    adminDesc: "هذه المنطقة حصرية لمحفظة <b>0xA4A6...335D</b>. جميع عمليات النظام مجانية، يتم إرسال الرسوم المحصلة مباشرة إلى هذا العنوان. يتم دفع رسوم غاز BNB فقط.",
    adminPriceTitle: "سعر النظام",
    pricePlaceholder: "سعر خدمة جديد (USDT)",
    btnPriceUpdate: "تحديث السعر",
    adminSendTitle: "إرسال USDT يدوي",
    sendToPlaceholder: "عنوان المستلم (0x...)",
    sendAmountPlaceholder: "المبلغ (USDT)",
    btnSendUsdt: "إرسال 50 USDT",
    adminTokenUpdateTitle: "تحديث معلومات التوكن",
    adminTokenUpdateDesc: "قم بتحديث معلومات أي توكن تمتلكه. لا توجد رسوم خدمة مطلوبة.",
    adminTokenPlaceholder: "عنوان التوكن (0x...)",
    btnLoadToken: "تحميل معلومات التوكن",
    adminLogoPlaceholder: "Logo URI جديد (ipfs:// أو https://)",
    adminMetadataPlaceholder: "Metadata URI جديد",
    adminWebPlaceholder: "موقع ويب جديد",
    adminSocialPlaceholder: "وسائل تواصل جديدة",
    adminDocsPlaceholder: "وثائق جديدة",
    btnAdminLogo: "تحديث الشعار",
    btnAdminMetadata: "تحديث البيانات",
    btnAdminLinks: "تحديث الروابط",
    adminCompleteTitle: "إكمال النواقص",
    adminCompleteDesc: "اكتشف المعلومات المفقودة في التوكن المحمل، أدخل قيمًا حقيقية واحفظ على البلوكتشين. لا يتم كتابة قيم العناصر النائبة.",
    btnCompleteMissing: "حفظ النواقص المُدخلة على البلوكتشين",
    adminApproveTitle: "موافقة / إزالة",
    adminApproveDesc: "إدارة حق خدمة التوكن: تفعيله للمحفظة المتصلة أو إلغاء حق الخدمة.",
    approveTokenPlaceholder: "عنوان التوكن (0x...)",
    btnApprove: "موافقة (نشط)",
    btnRemove: "إزالة (غير نشط)",
    adminSystemOwner: "مالك النظام",
    adminUnlimited: "وصول غير محدود ومجاني",
    adminActive: "نشط",
    adminTreasury: "محفظة الخزانة",
    adminConnected: "متصل",
    auditLogTitle: "📋 الفحص وسجل المعاملات (HD)",
    auditLogDesc: "تُعرض جميع العمليات التي تتم في النظام هنا على شاشة HD: اتصالات المحفظة، فحص التوكن، المدفوعات، التحديثات، عمليات المسؤول، والأخطاء.",
    auditEmpty: "لا توجد سجلات معاملات بعد.",
    btnClearLog: "مسح السجل",
    msgWalletConnected: "✅ تم ربط المحفظة بنجاح.",
    msgWalletConnectedAdmin: "👑 تم اتصال مسؤول النظام. جميع عملياتك مجانية. سيتم إرسال رسوم الخدمة إلى هذه المحفظة.",
    msgServiceRightActive: "✅ حق الخدمة الخاص بك نشط. يمكنك إجراء التحديثات أدناه.",
    msgServiceRightInactive: "⚠️ لا يوجد حق خدمة نشط. ادفع رسوم الخدمة لإجراء التحديثات.",
    msgAdminNoPay: "👑 بصفتك مسؤول النظام، لا تحتاج إلى الدفع، أنت مرخص مباشرة.",
    msgFreeAccess: "تم منح وصول مجاني لهذه المحفظة.",
    msgApproveWaiting: "⏳ في انتظار موافقة إنفاق USDT من MetaMask... يرجى التحقق من محفظتك.",
    msgPayWaiting: "⏳ في انتظار موافقة MetaMask للدفع...",
    msgPaySuccess: "✅ تم تأكيد المعاملة! الدفع ناجح وتم منح حق الخدمة.",
    msgPriceWaiting: "⏳ تحديث السعر، يرجى التأكيد في MetaMask...",
    msgPriceSuccess: "✅ تم تحديث سعر النظام بنجاح إلى",
    msgPriceSuccess2: "USDT.",
    msgCancelConfirm: "ستنهي حق الخدمة الخاص بك وتسجل الخروج. للتحديث مرة أخرى، ستحتاج إلى دفع رسوم الخدمة مرة أخرى. هل تؤكد؟",
    msgCancelWaiting: "⏳ إنهاء حق الخدمة، يرجى التأكيد في محفظتك...",
    msgCancelSuccess: "✅ تم إنهاء حق الخدمة بنجاح.",
    msgUploadWaiting: "⏳ جاري تحميل الصورة إلى الخادم، يرجى الانتظار...",
    msgUploadCached: "⚡ هذه الصورة موجودة بالفعل في النظام، تم العثور على تطابق دون استهلاك حصتك.",
    msgLogoWaiting: "⏳ تسجيل عنوان IPFS على البلوكتشين، في انتظار موافقة MetaMask...",
    msgLogoSuccess: "✅ تم تسجيل الشعار بنجاح على البلوكتشين وتحديثه.",
    msgMetadataWaiting: "⏳ تسجيل البيانات على البلوكتشين، يرجى التأكيد في MetaMask...",
    msgMetadataSuccess: "✅ تم تحديث البيانات بنجاح.",
    msgLinksWaiting: "⏳ تسجيل الروابط الرسمية على البلوكتشين، يرجى التأكيد في MetaMask...",
    msgLinksSuccess: "✅ تم تحديث الروابط الرسمية بنجاح.",
    msgSendWaiting: "⏳ في انتظار موافقة MetaMask لتحويل USDT...",
    msgSendSuccess: "✅ تحويل USDT ناجح!",
    msgAdminTokenLoaded: "✅ تم تحميل معلومات التوكن. يمكنك إكمال العناصر المفقودة.",
    msgAdminNoMissing: "✅ جميع المعلومات كاملة، لم يتم العثور على نواقص.",
    msgAdminCompleting: "⏳ جاري إكمال المعلومات المفقودة...",
    msgAdminCompleteSuccess: "✅ تم إكمال المعلومات المفقودة بنجاح.",
    msgAdminApproveWaiting: "⏳ تحديث حالة التوكن، يرجى التأكيد في MetaMask...",
    msgAdminApproveSuccess: "✅ تم تحديث حالة التوكن.",
    errNoWallet: "لم يتم العثور على MetaMask أو محفظة Web3 مماثلة. يرجى تثبيت MetaMask في متصفحك.",
    errSwitchBsc: "يرجى التبديل إلى شبكة BSC (BNB Smart Chain) في محفظتك.",
    errInvalidAddress: "يرجى إدخال عنوان عقد ذكي صالح.",
    errConnectWallet: "يرجى ربط محفظتك أولاً.",
    errNoActiveRight: "لا يوجد حق خدمة نشط. يرجى الدفع من قسم الفحص.",
    errNoFile: "يرجى اختيار ملف شعار أولاً.",
    errNoMetadata: "يجب إدخال Metadata URI صالح.",
    errNoLinks: "يجب ملء حقل رابط واحد على الأقل للحفظ.",
    errNotAdmin: "يمكن فقط لمسؤول النظام تنفيذ هذه العملية.",
    errInvalidPrice: "يرجى إدخال مبلغ USDT صالح.",
    errNoToken: "يرجى تحميل حالة التوكن أولاً.",
    errServerUpload: "حدث خطأ في تحميل الخادم.",
    errInvalidSendAddress: "يرجى إدخال عنوان مستلم صالح.",
    errInvalidSendAmount: "يرجى إدخال مبلغ USDT صالح.",
    errInsufficientBalance: "رصيد USDT غير كافٍ.",
    fileSizeError: "✕ حجم الصورة يتجاوز حد 5 ميجابايت.",
    fileSizeOk: "✓ متوافق تمامًا مع 512x512 بكسل",
    fileSizeWrong: "✕ خطأ: يجب أن تكون الصورة بالضبط 512x512 بكسل!",
    msgActionRejected: "تم إلغاء المعاملة: لقد رفضت موافقة MetaMask.",
    msgInsufficientFunds: "فشلت المعاملة: لا يوجد رصيد كافٍ أو رسوم غاز (BNB) في محفظتك.",
    msgNetworkError: "خطأ في الشبكة: يرجى التأكد من أنك على شبكة BSC وحاول مرة أخرى.",
    msgGenericError: "حدث خطأ: ",
    auditConnect: "اتصال",
    auditInspect: "فحص",
    auditPay: "دفع",
    auditUpdate: "تحديث",
    auditAdmin: "مسؤول",
    auditSend: "تحويل",
    auditError: "خطأ",
    auditCancel: "إلغاء",
    auditPrice: "سعر",
    auditLogo: "شعار",
    auditMetadata: "بيانات",
    auditLinks: "روابط",
    auditComplete: "إكمال",
    auditApprove: "موافقة",
    auditRemove: "إزالة",
    auditTokenLoad: "تحميل توكن",
    infoLogo: "Logo URI",
    infoMetadata: "Metadata URI",
    infoWeb: "موقع الويب",
    infoSocial: "وسائل التواصل",
    infoDocs: "الوثائق",
    infoEmpty: "(فارغ)",
    infoUpdated: "تم التحديث",
    infoRegisteredBy: "سجل بواسطة",
    missingLogo: "الشعار مفقود",
    missingMetadata: "البيانات مفقودة",
    missingWeb: "موقع الويب مفقود",
    missingSocial: "وسائل التواصل مفقودة",
    missingDocs: "الوثائق مفقودة",
    msgConfirmSend: "تأكيد: المستلم:",
    msgAmount: "المبلغ:",
    msgNetwork: "الشبكة:",
    msgAdminFeeNote: "ملاحظة: مالك النظام يدفع فقط رسوم غاز BNB. رسوم الخدمة مجانية.",
    yes: "نعم",
    no: "لا"
  },
  zh: {
    gateTitle: "代币更新中心",
    gateDesc: "力量现在在你手中。连接你的钱包并掌控一切。",
    connectWallet: "连接钱包",
    brandSubtitle: "代币Logo和元数据更新机器",
    timeMachine: "⏳ 时间机器",
    walletWaiting: "等待钱包...",
    heroBadge: "LOGO · 元数据 · 网站 · 社交媒体 · 文档",
    heroTitle: "代币更新机器",
    heroDesc: "输入你的代币地址，支付服务费，并将数据记录在链上。",
    step1Title: "1. 代币状态和服务权",
    step1Desc: "输入合约地址，检查当前状态，并获得活跃服务权。",
    tokenPlaceholder: "0x... 代币合约地址",
    inspectBtn: "检查代币状态",
    payBtn: "获取服务权",
    stRegisteredLabel: "已注册？",
    stRegisteredExpl: "显示你的代币地址是否之前已添加到我们的系统。",
    stActiveLabel: "活跃？",
    stActiveExpl: "指示代币目前是否可以在系统上处理。",
    stRightLabel: "服务权",
    stNotChecked: "未检查",
    stRightExpl: "显示此钱包是否拥有所选代币的已付费更新权。",
    step2Title: "2. Logo (IPFS) 和元数据",
    dropText: "拖拽或选择Logo",
    logoResultDefault: "精确 512×512 px · 最大 5 MB",
    btnLogoUpdate: "将Logo记录在链上 (IPFS)",
    metadataLabel: "Metadata URI (可选)",
    metadataPlaceholder: "ipfs://... 或 https://...",
    btnMetadataUpdate: "更新元数据",
    step3Title: "3. 官方链接和服务管理",
    step3Desc: "永久地将网站、社交媒体和文档地址添加到区块链。",
    webPlaceholder: "网站 (https://...)",
    socialPlaceholder: "社交媒体 (X / Telegram https://...)",
    docsPlaceholder: "文档 (https://...)",
    btnLinksUpdate: "更新官方链接",
    btnCancelService: "🗑️ 终止服务 (退出)",
    adminTitle: "管理员控制中心",
    adminDesc: "此区域仅限 <b>0xA4A6...335D</b> 钱包使用。所有系统操作免费，收集的费用直接发送到此地址。仅支付BNB Gas费。",
    adminPriceTitle: "系统价格",
    pricePlaceholder: "新服务价格 (USDT)",
    btnPriceUpdate: "更新价格",
    adminSendTitle: "手动发送USDT",
    sendToPlaceholder: "接收地址 (0x...)",
    sendAmountPlaceholder: "金额 (USDT)",
    btnSendUsdt: "发送 50 USDT",
    adminTokenUpdateTitle: "代币信息更新",
    adminTokenUpdateDesc: "更新你拥有的任何代币的信息。无需服务费。",
    adminTokenPlaceholder: "代币地址 (0x...)",
    btnLoadToken: "加载代币信息",
    adminLogoPlaceholder: "新 Logo URI (ipfs:// 或 https://)",
    adminMetadataPlaceholder: "新 Metadata URI",
    adminWebPlaceholder: "新网站",
    adminSocialPlaceholder: "新社交媒体",
    adminDocsPlaceholder: "新文档",
    btnAdminLogo: "更新Logo",
    btnAdminMetadata: "更新元数据",
    btnAdminLinks: "更新链接",
    adminCompleteTitle: "补全缺失",
    adminCompleteDesc: "检测已加载代币上缺失的信息，输入真实值并保存在链上。不写入占位符值。",
    btnCompleteMissing: "将输入的缺失保存到链上",
    adminApproveTitle: "批准 / 移除",
    adminApproveDesc: "管理代币的服务权：为已连接钱包激活或取消服务权。",
    approveTokenPlaceholder: "代币地址 (0x...)",
    btnApprove: "批准 (活跃)",
    btnRemove: "移除 (不活跃)",
    adminSystemOwner: "系统所有者",
    adminUnlimited: "无限制免费访问",
    adminActive: "活跃",
    adminTreasury: "金库钱包",
    adminConnected: "已连接",
    auditLogTitle: "📋 检查和交易历史 (HD)",
    auditLogDesc: "系统中执行的所有操作都显示在此HD屏幕上：钱包连接、代币检查、付款、更新、管理员操作和错误。",
    auditEmpty: "暂无交易记录。",
    btnClearLog: "清除历史",
    msgWalletConnected: "✅ 钱包成功连接。",
    msgWalletConnectedAdmin: "👑 系统管理员已连接。您的所有操作免费。服务费将发送到此钱包。",
    msgServiceRightActive: "✅ 您的服务权已激活。您可以在下面进行更新。",
    msgServiceRightInactive: "⚠️ 没有活跃的服务权。支付服务费以进行更新。",
    msgAdminNoPay: "👑 作为系统管理员，您无需付款，您已直接获得授权。",
    msgFreeAccess: "已为此钱包授予免费访问权限。",
    msgApproveWaiting: "⏳ 等待MetaMask的USDT支出批准... 请检查您的钱包。",
    msgPayWaiting: "⏳ 等待MetaMask付款批准...",
    msgPaySuccess: "✅ 交易确认！付款成功，服务权已授予。",
    msgPriceWaiting: "⏳ 价格更新中，请在MetaMask中确认...",
    msgPriceSuccess: "✅ 系统价格成功更新为",
    msgPriceSuccess2: "USDT。",
    msgCancelConfirm: "您将终止您的服务权并退出。要再次更新，您需要重新支付服务费。确认吗？",
    msgCancelWaiting: "⏳ 终止服务权，请在您的钱包中确认...",
    msgCancelSuccess: "✅ 服务权已成功终止。",
    msgUploadWaiting: "⏳ 正在将图片上传到服务器，请稍候...",
    msgUploadCached: "⚡ 此图片已存在于系统中，匹配成功且未消耗您的配额。",
    msgLogoWaiting: "⏳ 正在将IPFS地址记录在链上，等待MetaMask批准...",
    msgLogoSuccess: "✅ Logo已成功记录在链上并更新。",
    msgMetadataWaiting: "⏳ 正在将元数据记录在链上，请在MetaMask中确认...",
    msgMetadataSuccess: "✅ 元数据已成功更新。",
    msgLinksWaiting: "⏳ 正在将官方链接记录在链上，请在MetaMask中确认...",
    msgLinksSuccess: "✅ 官方链接已成功更新。",
    msgSendWaiting: "⏳ 等待MetaMask批准USDT转账...",
    msgSendSuccess: "✅ USDT转账成功！",
    msgAdminTokenLoaded: "✅ 代币信息已加载。您可以补全缺失项。",
    msgAdminNoMissing: "✅ 所有信息完整，未发现缺失。",
    msgAdminCompleting: "⏳ 正在补全缺失信息...",
    msgAdminCompleteSuccess: "✅ 缺失信息已成功补全。",
    msgAdminApproveWaiting: "⏳ 正在更新代币状态，请在MetaMask中确认...",
    msgAdminApproveSuccess: "✅ 代币状态已更新。",
    errNoWallet: "未找到MetaMask或类似的Web3钱包。请在浏览器中安装MetaMask。",
    errSwitchBsc: "请在您的钱包中切换到BSC (BNB Smart Chain) 网络。",
    errInvalidAddress: "请输入有效的智能合约地址。",
    errConnectWallet: "请先连接您的钱包。",
    errNoActiveRight: "没有活跃的服务权。请从检查部分付款。",
    errNoFile: "请先选择Logo文件。",
    errNoMetadata: "您必须输入有效的Metadata URI。",
    errNoLinks: "您必须至少填写一个链接字段才能保存。",
    errNotAdmin: "此操作只能由系统管理员执行。",
    errInvalidPrice: "请输入有效的USDT金额。",
    errNoToken: "请先加载代币状态。",
    errServerUpload: "服务器上传错误。",
    errInvalidSendAddress: "请输入有效的接收地址。",
    errInvalidSendAmount: "请输入有效的USDT金额。",
    errInsufficientBalance: "USDT余额不足。",
    fileSizeError: "✕ 图片大小超过5 MB限制。",
    fileSizeOk: "✓ 精确512x512 px兼容",
    fileSizeWrong: "✕ 错误：图片必须精确为512x512像素！",
    msgActionRejected: "交易已取消：您拒绝了MetaMask批准。",
    msgInsufficientFunds: "交易失败：您的钱包中没有足够的余额或Gas费 (BNB)。",
    msgNetworkError: "网络错误：请确保您在BSC网络上并重试。",
    msgGenericError: "发生错误：",
    auditConnect: "连接",
    auditInspect: "检查",
    auditPay: "付款",
    auditUpdate: "更新",
    auditAdmin: "管理员",
    auditSend: "转账",
    auditError: "错误",
    auditCancel: "取消",
    auditPrice: "价格",
    auditLogo: "LOGO",
    auditMetadata: "元数据",
    auditLinks: "链接",
    auditComplete: "补全",
    auditApprove: "批准",
    auditRemove: "移除",
    auditTokenLoad: "代币加载",
    infoLogo: "Logo URI",
    infoMetadata: "Metadata URI",
    infoWeb: "网站",
    infoSocial: "社交媒体",
    infoDocs: "文档",
    infoEmpty: "(空)",
    infoUpdated: "已更新",
    infoRegisteredBy: "注册者",
    missingLogo: "Logo缺失",
    missingMetadata: "元数据缺失",
    missingWeb: "网站缺失",
    missingSocial: "社交媒体缺失",
    missingDocs: "文档缺失",
    msgConfirmSend: "确认：接收者：",
    msgAmount: "金额：",
    msgNetwork: "网络：",
    msgAdminFeeNote: "注意：系统所有者仅支付BNB Gas费。服务费免费。",
    yes: "是",
    no: "否"
  },
  ja: {
    gateTitle: "トークン更新センター",
    gateDesc: "力は今あなたの手に。ウォレットを接続してコントロールを。",
    connectWallet: "ウォレット接続",
    brandSubtitle: "トークンロゴ＆メタデータ更新マシン",
    timeMachine: "⏳ タイムマシン",
    walletWaiting: "ウォレット待機中...",
    heroBadge: "ロゴ · メタデータ · ウェブサイト · ソーシャルメディア · ドキュメント",
    heroTitle: "トークン更新マシン",
    heroDesc: "トークンアドレスを入力し、サービス料金を支払い、データをオンチェーンに記録します。",
    step1Title: "1. トークンステータス＆サービス権",
    step1Desc: "コントラクトアドレスを入力し、現在のステータスを確認して、アクティブなサービス権を取得します。",
    tokenPlaceholder: "0x... トークンコントラクトアドレス",
    inspectBtn: "トークンステータスを確認",
    payBtn: "サービス権を取得",
    stRegisteredLabel: "登録済み？",
    stRegisteredExpl: "トークンアドレスが以前にシステムに追加されたかどうかを示します。",
    stActiveLabel: "アクティブ？",
    stActiveExpl: "トークンが現在システムで処理できるかどうかを示します。",
    stRightLabel: "サービス権",
    stNotChecked: "未確認",
    stRightExpl: "このウォレットが選択したトークンの有料更新権を持っているかどうかを示します。",
    step2Title: "2. ロゴ (IPFS) ＆メタデータ",
    dropText: "ロゴをドラッグまたは選択",
    logoResultDefault: "正確に512×512 px · 最大5 MB",
    btnLogoUpdate: "ロゴをオンチェーンに記録 (IPFS)",
    metadataLabel: "Metadata URI (オプション)",
    metadataPlaceholder: "ipfs://... または https://...",
    btnMetadataUpdate: "メタデータを更新",
    step3Title: "3. 公式リンク＆サービス管理",
    step3Desc: "ウェブサイト、ソーシャルメディア、ドキュメントのアドレスをブロックチェーンに永続的に追加します。",
    webPlaceholder: "ウェブサイト (https://...)",
    socialPlaceholder: "ソーシャルメディア (X / Telegram https://...)",
    docsPlaceholder: "ドキュメント (https://...)",
    btnLinksUpdate: "公式リンクを更新",
    btnCancelService: "🗑️ サービス終了 (ログアウト)",
    adminTitle: "管理者コントロールセンター",
    adminDesc: "このエリアは<b>0xA4A6...335D</b>ウォレット専用です。すべてのシステム操作は無料で、収集された料金は直接このアドレスに送信されます。BNBガス代のみ支払われます。",
    adminPriceTitle: "システム価格",
    pricePlaceholder: "新しいサービス価格 (USDT)",
    btnPriceUpdate: "価格を更新",
    adminSendTitle: "手動USDT送金",
    sendToPlaceholder: "受取人アドレス (0x...)",
    sendAmountPlaceholder: "金額 (USDT)",
    btnSendUsdt: "50 USDT送金",
    adminTokenUpdateTitle: "トークン情報更新",
    adminTokenUpdateDesc: "あなたが所有する任意のトークンの情報を更新します。サービス料金は不要です。",
    adminTokenPlaceholder: "トークンアドレス (0x...)",
    btnLoadToken: "トークン情報を読み込み",
    adminLogoPlaceholder: "新しいロゴURI (ipfs:// または https://)",
    adminMetadataPlaceholder: "新しいMetadata URI",
    adminWebPlaceholder: "新しいウェブサイト",
    adminSocialPlaceholder: "新しいソーシャルメディア",
    adminDocsPlaceholder: "新しいドキュメント",
    btnAdminLogo: "ロゴを更新",
    btnAdminMetadata: "メタデータを更新",
    btnAdminLinks: "リンクを更新",
    adminCompleteTitle: "不足を補完",
    adminCompleteDesc: "読み込まれたトークンの不足している情報を検出し、実際の値を入力してオンチェーンに保存します。プレースホルダー値は書き込まれません。",
    btnCompleteMissing: "入力された不足をオンチェーンに保存",
    adminApproveTitle: "承認 / 削除",
    adminApproveDesc: "トークンのサービス権を管理します：接続されたウォレットに対してアクティブ化するか、サービス権をキャンセルします。",
    approveTokenPlaceholder: "トークンアドレス (0x...)",
    btnApprove: "承認 (アクティブ)",
    btnRemove: "削除 (非アクティブ)",
    adminSystemOwner: "システム所有者",
    adminUnlimited: "無制限の無料アクセス",
    adminActive: "アクティブ",
    adminTreasury: "トレジャリーウォレット",
    adminConnected: "接続済み",
    auditLogTitle: "📋 検査＆取引履歴 (HD)",
    auditLogDesc: "システムで実行されたすべての操作がここにHD画面で表示されます：ウォレット接続、トークン検査、支払い、更新、管理者操作、エラー。",
    auditEmpty: "まだ取引記録はありません。",
    btnClearLog: "履歴をクリア",
    msgWalletConnected: "✅ ウォレットが正常に接続されました。",
    msgWalletConnectedAdmin: "👑 システム管理者が接続しました。すべての操作は無料です。サービス料金はこのウォレットに送信されます。",
    msgServiceRightActive: "✅ サービス権がアクティブです。以下から更新できます。",
    msgServiceRightInactive: "⚠️ アクティブなサービス権がありません。更新するにはサービス料金をお支払いください。",
    msgAdminNoPay: "👑 システム管理者として、支払いは不要です。直接認可されています。",
    msgFreeAccess: "このウォレットに無料アクセス権が付与されました。",
    msgApproveWaiting: "⏳ MetaMaskからのUSDT支出承認を待っています... ウォレットを確認してください。",
    msgPayWaiting: "⏳ 支払いのMetaMask承認を待っています...",
    msgPaySuccess: "✅ 取引確認！支払い成功、サービス権が付与されました。",
    msgPriceWaiting: "⏳ 価格更新中、MetaMaskで確認してください...",
    msgPriceSuccess: "✅ システム価格が正常に",
    msgPriceSuccess2: "USDTに更新されました。",
    msgCancelConfirm: "サービス権を終了してログアウトします。再び更新するには、サービス料金を再支払いする必要があります。確認しますか？",
    msgCancelWaiting: "⏳ サービス権を終了しています、ウォレットで確認してください...",
    msgCancelSuccess: "✅ サービス権が正常に終了されました。",
    msgUploadWaiting: "⏳ 画像をサーバーにアップロード中、お待ちください...",
    msgUploadCached: "⚡ この画像は既にシステムに存在し、クォータを消費せずに一致が見つかりました。",
    msgLogoWaiting: "⏳ IPFSアドレスをオンチェーンに記録中、MetaMask承認を待っています...",
    msgLogoSuccess: "✅ ロゴが正常にオンチェーンに記録され、更新されました。",
    msgMetadataWaiting: "⏳ メタデータをオンチェーンに記録中、MetaMaskで確認してください...",
    msgMetadataSuccess: "✅ メタデータが正常に更新されました。",
    msgLinksWaiting: "⏳ 公式リンクをオンチェーンに記録中、MetaMaskで確認してください...",
    msgLinksSuccess: "✅ 公式リンクが正常に更新されました。",
    msgSendWaiting: "⏳ USDT転送のMetaMask承認を待っています...",
    msgSendSuccess: "✅ USDT転送成功！",
    msgAdminTokenLoaded: "✅ トークン情報が読み込まれました。不足項目を補完できます。",
    msgAdminNoMissing: "✅ すべての情報が完全です。不足は見つかりませんでした。",
    msgAdminCompleting: "⏳ 不足情報を補完中...",
    msgAdminCompleteSuccess: "✅ 不足情報が正常に補完されました。",
    msgAdminApproveWaiting: "⏳ トークンステータスを更新中、MetaMaskで確認してください...",
    msgAdminApproveSuccess: "✅ トークンステータスが更新されました。",
    errNoWallet: "MetaMaskまたは類似のWeb3ウォレットが見つかりません。ブラウザにMetaMaskをインストールしてください。",
    errSwitchBsc: "ウォレットでBSC (BNB Smart Chain) ネットワークに切り替えてください。",
    errInvalidAddress: "有効なスマートコントラクトアドレスを入力してください。",
    errConnectWallet: "まずウォレットを接続してください。",
    errNoActiveRight: "アクティブなサービス権がありません。検査セクションから支払ってください。",
    errNoFile: "最初にロゴファイルを選択してください。",
    errNoMetadata: "有効なMetadata URIを入力する必要があります。",
    errNoLinks: "保存するには少なくとも1つのリンクフィールドに入力する必要があります。",
    errNotAdmin: "この操作はシステム管理者のみが実行できます。",
    errInvalidPrice: "有効なUSDT金額を入力してください。",
    errNoToken: "最初にトークンステータスを読み込んでください。",
    errServerUpload: "サーバーアップロードエラーが発生しました。",
    errInvalidSendAddress: "有効な受取人アドレスを入力してください。",
    errInvalidSendAmount: "有効なUSDT金額を入力してください。",
    errInsufficientBalance: "USDT残高が不足しています。",
    fileSizeError: "✕ 画像サイズが5 MBの制限を超えています。",
    fileSizeOk: "✓ 正確に512x512 px互換",
    fileSizeWrong: "✕ エラー：画像は正確に512x512ピクセルである必要があります！",
    msgActionRejected: "取引がキャンセルされました：MetaMask承認を拒否しました。",
    msgInsufficientFunds: "取引失敗：ウォレットに十分な残高またはガス代 (BNB) がありません。",
    msgNetworkError: "ネットワークエラー：BSCネットワークにいることを確認して再試行してください。",
    msgGenericError: "エラーが発生しました：",
    auditConnect: "接続",
    auditInspect: "検査",
    auditPay: "支払い",
    auditUpdate: "更新",
    auditAdmin: "管理者",
    auditSend: "転送",
    auditError: "エラー",
    auditCancel: "キャンセル",
    auditPrice: "価格",
    auditLogo: "ロゴ",
    auditMetadata: "メタデータ",
    auditLinks: "リンク",
    auditComplete: "補完",
    auditApprove: "承認",
    auditRemove: "削除",
    auditTokenLoad: "トークン読込",
    infoLogo: "ロゴURI",
    infoMetadata: "Metadata URI",
    infoWeb: "ウェブサイト",
    infoSocial: "ソーシャルメディア",
    infoDocs: "ドキュメント",
    infoEmpty: "(空)",
    infoUpdated: "更新済み",
    infoRegisteredBy: "登録者",
    missingLogo: "ロゴが不足",
    missingMetadata: "メタデータが不足",
    missingWeb: "ウェブサイトが不足",
    missingSocial: "ソーシャルメディアが不足",
    missingDocs: "ドキュメントが不足",
    msgConfirmSend: "確認：受取人：",
    msgAmount: "金額：",
    msgNetwork: "ネットワーク：",
    msgAdminFeeNote: "注意：システム所有者はBNBガス代のみを支払います。サービス料金は無料です。",
    yes: "はい",
    no: "いいえ"
  }
};

function t(key) {
  const lang = I18N[currentLang] || I18N.tr;
  return lang[key] || I18N.tr[key] || key;
}

function getLocale() {
  const localeMap = {
    tr: 'tr-TR', de: 'de-DE', en: 'en-US', it: 'it-IT',
    es: 'es-ES', ru: 'ru-RU', ar: 'ar-SA', zh: 'zh-CN', ja: 'ja-JP'
  };
  return localeMap[currentLang] || 'tr-TR';
}

let currentFeeText = '-- USDT';

function updatePayButton() {
  const payBtn = document.getElementById('pay');
  if (!payBtn) return;
  payBtn.innerHTML = t('payBtn') + ' (<span id="feeBadge">' + currentFeeText + '</span>)';
}

function applyI18n() {
  document.querySelectorAll('[data-i18n]').forEach(el => {
    const key = el.getAttribute('data-i18n');
    const val = t(key);
    // Preserve inner HTML for keys containing HTML tags
    if (val.includes('<')) {
      el.innerHTML = val;
    } else {
      el.textContent = val;
    }
  });
  document.querySelectorAll('[data-i18n-ph]').forEach(el => {
    const key = el.getAttribute('data-i18n-ph');
    el.placeholder = t(key);
  });
  // Update dynamic badge text
  const stRight = document.getElementById('stRight');
  if (stRight && stRight.querySelector('.badge') && stRight.querySelector('.badge').textContent === '-') {
    stRight.querySelector('.badge').textContent = t('stNotChecked');
  }
  // RTL for Arabic
  document.documentElement.dir = currentLang === 'ar' ? 'rtl' : 'ltr';
  document.documentElement.lang = currentLang;
  // Update pay button safely
  updatePayButton();
  // Update audit log empty message
  const auditLog = document.getElementById('auditLog');
  if (auditLog && auditLog.children.length === 1 && auditLog.children[0].getAttribute('data-i18n')) {
    auditLog.children[0].textContent = t('auditEmpty');
  }
}

// Load saved language
try {
  const savedLang = localStorage.getItem('lang');
  if (savedLang && I18N[savedLang]) {
    currentLang = savedLang;
    document.getElementById('langSelect').value = savedLang;
  }
} catch(e) {}

document.getElementById('langSelect').addEventListener('change', e => {
  currentLang = e.target.value;
  try { localStorage.setItem('lang', currentLang); } catch(e) {}
  applyI18n();
});

// ============ Audit Log ============
function escHtml(s){return String(s==null?"":s).replace(/[&<>"']/g,function(c){return {"&":"&amp;","<":"&lt;",">":"&gt;","\"":"&quot;","'":"&#39;"}[c]})}
function addAuditLog(type, message, txHash) {
  const auditLog = document.getElementById('auditLog');
  // Remove empty placeholder
  const empty = auditLog.querySelector('[data-i18n]');
  if (empty) empty.remove();

  const entry = document.createElement('div');
  entry.className = 'audit-entry';
  
  const now = new Date();
  const timeStr = now.toLocaleTimeString(getLocale());
  
  let txHtml = '';
  if (txHash) {
    const txShort = txHash.slice(0, 10) + '...' + txHash.slice(-6);
    txHtml = `<div class="audit-tx"><a href="https://bscscan.com/tx/${txHash}" target="_blank" rel="noopener">${txShort}</a></div>`;
  }

  entry.innerHTML = `
    <span class="audit-time">${timeStr}</span>
    <span class="audit-type ${type.toLowerCase()}">${t('audit' + type.charAt(0).toUpperCase() + type.slice(1)) || type}</span>
    <span class="audit-msg">${escHtml(message)}</span>
    ${txHtml}
  `;
  auditLog.insertBefore(entry, auditLog.firstChild);

  // Keep max 100 entries
  while (auditLog.children.length > 100) {
    auditLog.removeChild(auditLog.lastChild);
  }

  // Save to localStorage
  try {
    const logs = JSON.parse(localStorage.getItem('auditLogs') || '[]');
    logs.unshift({ type, message, txHash, time: now.toISOString(), lang: currentLang });
    if (logs.length > 100) logs.pop();
    localStorage.setItem('auditLogs', JSON.stringify(logs));
  } catch(e) {}
}

function loadAuditLogs() {
  try {
    const logs = JSON.parse(localStorage.getItem('auditLogs') || '[]');
    const auditLog = document.getElementById('auditLog');
    const empty = auditLog.querySelector('[data-i18n]');
    if (empty) empty.remove();
    logs.forEach(log => {
      const entry = document.createElement('div');
      entry.className = 'audit-entry';
      const timeStr = new Date(log.time).toLocaleTimeString(getLocale());
      let txHtml = '';
      if (log.txHash) {
        const txShort = log.txHash.slice(0, 10) + '...' + log.txHash.slice(-6);
        txHtml = `<div class="audit-tx"><a href="https://bscscan.com/tx/${log.txHash}" target="_blank" rel="noopener">${txShort}</a></div>`;
      }
      entry.innerHTML = `
        <span class="audit-time">${timeStr}</span>
        <span class="audit-type ${log.type.toLowerCase()}">${t('audit' + log.type.charAt(0).toUpperCase() + log.type.slice(1)) || log.type}</span>
        <span class="audit-msg">${escHtml(log.message)}</span>
        ${txHtml}
      `;
      auditLog.appendChild(entry);
    });
    if (logs.length === 0) {
      auditLog.innerHTML = `<div style="color: var(--m); text-align: center; padding: 20px;" data-i18n="auditEmpty">${t('auditEmpty')}</div>`;
    }
  } catch(e) {}
}

function clearAuditLog() {
  try { localStorage.removeItem('auditLogs'); } catch(e) {}
  const auditLog = document.getElementById('auditLog');
  auditLog.innerHTML = `<div style="color: var(--m); text-align: center; padding: 20px;" data-i18n="auditEmpty">${t('auditEmpty')}</div>`;
}

const $ = x => document.getElementById(x);

// CÜZDAN HATA YAKALAYICI
function getWalletError(e) {
    let msg = e.message || "";
    if (e.code === 'ACTION_REJECTED' || msg.includes("user rejected") || (e.info && e.info.error && e.info.error.code === 4001)) {
        return t('msgActionRejected');
    }
    if (msg.includes("insufficient funds") || msg.includes("gas required exceeds allowance")) {
        return t('msgInsufficientFunds');
    }
    if (msg.includes("Internal JSON-RPC error")) {
        return t('msgNetworkError');
    }
    return t('msgGenericError') + (e.shortMessage || msg);
}

setInterval(() => {
  let now = new Date();
  const locale = getLocale();
  $('tmClock').textContent = now.toLocaleTimeString(locale);
  $('tmDate').textContent = now.toLocaleDateString(locale, { weekday: 'short', year: 'numeric', month: 'short', day: 'numeric' });
}, 1000);

function msgText(text) { 
  $('toast').textContent = text; 
  $('toast').style.display = 'block'; 
  setTimeout(() => $('toast').style.display = 'none', 7000); 
}

function getAddress(id='token') { 
  let x = $(id).value.trim(); 
  if(!ethers.isAddress(x)) throw Error(t('errInvalidAddress')); 
  return x; 
}

async function inspect() {
  try {
    if(!reg) throw Error(t('errConnectWallet'));
    let tAddress = getAddress('token');
    currentToken = tAddress;

    let svc = await reg.getTokenService(tAddress);
    $('stRegistered').innerHTML = svc.registered ? `<span class="badge active">${t('yes')}</span>` : `<span class="badge">${t('no')}</span>`;
    $('stActive').innerHTML = svc.active ? `<span class="badge active">${t('yes')}</span>` : `<span class="badge">${t('no')}</span>`;

    let hasPaid = false;
    try { hasPaid = await reg.paidService(account, tAddress); } catch(err) { hasPaid = false; }
    
    hasActiveRight = isMasterAdmin ? true : !!hasPaid;

    if(hasActiveRight) {
      $('stRight').innerHTML = `<span class="badge active">${t('msgServiceRightActive')}</span>`;
      msgText(t('msgServiceRightActive'));
      addAuditLog('Inspect', currentToken);
    } else {
      $('stRight').innerHTML = `<span class="badge inactive">${t('msgServiceRightInactive')}</span>`;
      msgText(t('msgServiceRightInactive') + ' - Lütfen önce ödeme yapın.');
        hasActiveRight = false;
      addAuditLog('Inspect', currentToken);
    }

    if(svc.logoURI) {
        currentLogoIpfsCid = svc.logoURI;
        let logoContainer = document.getElementById('drop');
        showIpfsUriBox(logoContainer, svc.logoURI, 'IPFS Logo URI');
    }
    if(svc.websiteURI) $('uWeb').value = svc.websiteURI;
    if(svc.socialURI) $('uSocial').value = svc.socialURI;
    if(svc.documentationURI) $('uDocs').value = svc.documentationURI;
    if(svc.metadataURI) {
        $('uMetadata').value = svc.metadataURI;
        let metaContainer = document.getElementById('uMetadata').parentNode;
        showIpfsUriBox(metaContainer, svc.metadataURI, 'IPFS Metadata URI');
    }

  } catch(e) { 
    msgText(getWalletError(e)); 
  }
}

async function pay() {
  try {
    if(!reg || !usdtContract) throw Error(t('errConnectWallet'));
    let tAddress = getAddress('token');

    if(isMasterAdmin) {
      msgText(t('msgAdminNoPay'));
      addAuditLog('Pay', t('msgAdminNoPay'));
      await inspect();
      return;
    }

    let isFree = false;
    try { isFree = await reg.freeUser(account); } catch(err){}
    if(isFree) {
      msgText(t('msgFreeAccess'));
      addAuditLog('Pay', t('msgFreeAccess'));
      await inspect();
      return;
    }

    let price = await reg.servicePriceUsdt();
    let allowance = await usdtContract.allowance(account, TOKEN_REGISTRY_CONTRACT);
    
    if(allowance < price) {
      msgText(t('msgApproveWaiting'));
      let approveTx = await usdtContract.approve(TOKEN_REGISTRY_CONTRACT, price);
      await approveTx.wait();
    }

    msgText(t('msgPayWaiting'));
    let tx = await reg.payForTokenService(tAddress);
    await tx.wait();
    
    msgText(t('msgPaySuccess'));
    addAuditLog('Pay', tAddress, tx.hash);
    await inspect();
  } catch(e) { 
    msgText(getWalletError(e)); 
  }
}

async function updateSystemPrice() {
    try {
        if(!isMasterAdmin) throw Error(t('errNotAdmin'));
        let newPrice = $('newPriceInput').value;
        if(!newPrice || newPrice <= 0) throw Error(t('errInvalidPrice'));

        let parsedPrice = ethers.parseUnits(newPrice.toString(), 18);
        
        msgText(t('msgPriceWaiting'));
        addAuditLog('Price', newPrice + ' USDT');
        let tx = await reg.setServicePriceUsdt(parsedPrice);
        await tx.wait();
        
        $('feeBadge').textContent = newPrice + ' USDT';
        currentFeeText = newPrice + ' USDT';
        updatePayButton();
        msgText(t('msgPriceSuccess') + ' ' + newPrice + ' ' + t('msgPriceSuccess2'));
        addAuditLog('Price', newPrice + ' USDT', tx.hash);
    } catch(e) {
        msgText(getWalletError(e));
    }
}

// ============ Admin: Manual USDT Send ============
async function adminSendUsdt() {
  try {
    if(!isMasterAdmin) throw Error(t('errNotAdmin'));
    if(!usdtContract) throw Error(t('errConnectWallet'));
    
    let toAddress = $('sendToAddress').value.trim();
    let amount = $('sendAmount').value || '50';
    
    if(!ethers.isAddress(toAddress)) throw Error(t('errInvalidSendAddress'));
    if(!amount || amount <= 0) throw Error(t('errInvalidSendAmount'));

    // Check balance
    let balance = await usdtContract.balanceOf(account);
    let amountWei = ethers.parseUnits(amount.toString(), 18);
    if(balance < amountWei) throw Error(t('errInsufficientBalance'));

    let confirmMsg = `${t('msgConfirmSend')} ${toAddress}\n${t('msgAmount')} ${amount} USDT\n${t('msgNetwork')} BSC\n\n${t('msgAdminFeeNote')}`;
    if(!confirm(confirmMsg)) return;

    msgText(t('msgSendWaiting'));
    addAuditLog('Send', `${amount} USDT → ${toAddress}`);
    
    let tx = await usdtContract.transfer(toAddress, amountWei);
    await tx.wait();
    
    msgText(t('msgSendSuccess'));
    addAuditLog('Send', `${amount} USDT → ${toAddress}`, tx.hash);
  } catch(e) {
    msgText(getWalletError(e));
  }
}

// ============ Admin: Load Token Info ============
async function adminLoadToken() {
  try {
    if(!isMasterAdmin) throw Error(t('errNotAdmin'));
    if(!reg) throw Error(t('errConnectWallet'));
    
    let tokenAddr = $('adminTokenAddr').value.trim();
    if(!ethers.isAddress(tokenAddr)) throw Error(t('errInvalidAddress'));
    
    adminLoadedToken = tokenAddr;
    let svc = await reg.getTokenService(tokenAddr);
    
    let infoDiv = $('adminTokenInfo');
    let fieldsDiv = $('adminUpdateFields');
    
    let fields = [
      { label: 'infoLogo', value: svc.logoURI },
      { label: 'infoMetadata', value: svc.metadataURI },
      { label: 'infoWeb', value: svc.websiteURI },
      { label: 'infoSocial', value: svc.socialURI },
      { label: 'infoDocs', value: svc.documentationURI }
    ];
    
    let html = '';
    fields.forEach(f => {
      let val = f.value || t('infoEmpty');
      html += `<div class="token-info-item"><label>${t(f.label)}</label><span>${escHtml(val)}</span></div>`;
    });
    html += `<div class="token-info-item"><label>${t('infoRegisteredBy')}</label><span>${escHtml(svc.registeredBy || '-')}</span></div>`;
    html += `<div class="token-info-item"><label>${t('infoUpdated')}</label><span>${svc.updatedAt > 0 ? new Date(Number(svc.updatedAt) * 1000).toLocaleString() : '-'}</span></div>`;
    
    infoDiv.innerHTML = html;
    infoDiv.classList.remove('hidden');
    fieldsDiv.classList.remove('hidden');
    
    // Fill update fields with current values
    $('adminNewLogo').value = svc.logoURI || '';
    $('adminNewMetadata').value = svc.metadataURI || '';
    $('adminNewWeb').value = svc.websiteURI || '';
    $('adminNewSocial').value = svc.socialURI || '';
    $('adminNewDocs').value = svc.documentationURI || '';
    
    // Check for missing
    checkMissingItems(svc);
    
    msgText(t('msgAdminTokenLoaded'));
    addAuditLog('TokenLoad', tokenAddr);
  } catch(e) {
    msgText(getWalletError(e));
  }
}

function checkMissingItems(svc) {
  let missing = [];
  if(!svc.logoURI) missing.push('missingLogo');
  if(!svc.metadataURI) missing.push('missingMetadata');
  if(!svc.websiteURI) missing.push('missingWeb');
  if(!svc.socialURI) missing.push('missingSocial');
  if(!svc.documentationURI) missing.push('missingDocs');
  
  let listDiv = $('adminMissingList');
  if(missing.length === 0) {
    listDiv.innerHTML = `<span class="badge active">${t('msgAdminNoMissing')}</span>`;
  } else {
    listDiv.innerHTML = missing.map(m => `<div style="margin: 4px 0;"><span class="badge inactive">${t(m)}</span></div>`).join('');
  }
}

// ============ Admin: Update Token Info ============
async function adminUpdateLogo() {
  try {
    if(!isMasterAdmin) throw Error(t('errNotAdmin'));
    if(!reg) throw Error(t('errConnectWallet'));
    if(!adminLoadedToken) throw Error(t('errNoToken'));
    
    let logo = $('adminNewLogo').value.trim();
    if(!logo) throw Error(t('errNoFile'));
    
    msgText(t('msgLogoWaiting'));
    addAuditLog('Logo', adminLoadedToken);
    let tx = await reg.updateLogo(adminLoadedToken, logo);
    await tx.wait();
    
    msgText(t('msgLogoSuccess'));
    addAuditLog('Logo', adminLoadedToken, tx.hash);
    await adminLoadToken();
  } catch(e) {
    msgText(getWalletError(e));
  }
}

async function adminUpdateMetadata() {
  try {
    if(!isMasterAdmin) throw Error(t('errNotAdmin'));
    if(!reg) throw Error(t('errConnectWallet'));
    if(!adminLoadedToken) throw Error(t('errNoToken'));
    
    let meta = $('adminNewMetadata').value.trim();
    if(!meta) throw Error(t('errNoMetadata'));
    
    msgText(t('msgMetadataWaiting'));
    addAuditLog('Metadata', adminLoadedToken);
    let tx = await reg.updateMetadata(adminLoadedToken, meta);
    await tx.wait();
    
    msgText(t('msgMetadataSuccess') + ' | IPFS: ' + meta);
        let metaContainer = document.getElementById('uMetadata').parentNode;
        showIpfsUriBox(metaContainer, meta, 'IPFS Metadata URI');
    addAuditLog('Metadata', adminLoadedToken, tx.hash);
    await adminLoadToken();
  } catch(e) {
    msgText(getWalletError(e));
  }
}

async function adminUpdateLinks() {
  try {
    if(!isMasterAdmin) throw Error(t('errNotAdmin'));
    if(!reg) throw Error(t('errConnectWallet'));
    if(!adminLoadedToken) throw Error(t('errNoToken'));
    
    let w = $('adminNewWeb').value.trim();
    let s = $('adminNewSocial').value.trim();
    let d = $('adminNewDocs').value.trim();
    
    if(!w && !s && !d) throw Error(t('errNoLinks'));
    
    msgText(t('msgLinksWaiting'));
    addAuditLog('Links', adminLoadedToken);
    let tx = await reg.updateOfficialLinks(adminLoadedToken, w, s, d);
    await tx.wait();
    
    msgText(t('msgLinksSuccess'));
    addAuditLog('Links', adminLoadedToken, tx.hash);
    await adminLoadToken();
  } catch(e) {
    msgText(getWalletError(e));
  }
}

// ============ Admin: Complete Missing ============
async function adminCompleteMissing() {
  try {
    if(!isMasterAdmin) throw Error(t('errNotAdmin'));
    if(!reg) throw Error(t('errConnectWallet'));
    if(!adminLoadedToken) throw Error(t('errNoToken'));
    
    let svc = await reg.getTokenService(adminLoadedToken);
    let missing = [];
    if(!svc.logoURI) missing.push('logo');
    if(!svc.metadataURI) missing.push('metadata');
    if(!svc.websiteURI) missing.push('web');
    if(!svc.socialURI) missing.push('social');
    if(!svc.documentationURI) missing.push('docs');
    
    if(missing.length === 0) {
      msgText(t('msgAdminNoMissing'));
      return;
    }
    
    // Only update fields where the admin entered a real value — do NOT write placeholders on-chain
    let logoVal = $('adminNewLogo').value.trim();
    let metaVal = $('adminNewMetadata').value.trim();
    let webVal = $('adminNewWeb').value.trim();
    let socialVal = $('adminNewSocial').value.trim();
    let docsVal = $('adminNewDocs').value.trim();
    
    let hasAnyValue = logoVal || metaVal || webVal || socialVal || docsVal;
    if(!hasAnyValue) {
      msgText(t('msgAdminCompleting'));
      checkMissingItems(svc);
      return;
    }
    
    msgText(t('msgAdminCompleting'));
    addAuditLog('Complete', adminLoadedToken);
    
    let txHashes = [];
    
    if(missing.includes('logo') && logoVal) {
      let tx = await reg.updateLogo(adminLoadedToken, logoVal);
      await tx.wait();
      txHashes.push(tx.hash);
    }
    if(missing.includes('metadata') && metaVal) {
      let tx = await reg.updateMetadata(adminLoadedToken, metaVal);
      await tx.wait();
      txHashes.push(tx.hash);
    }
    if((missing.includes('web') || missing.includes('social') || missing.includes('docs')) && (webVal || socialVal || docsVal)) {
      let w = webVal || svc.websiteURI || '';
      let s = socialVal || svc.socialURI || '';
      let d = docsVal || svc.documentationURI || '';
      let tx = await reg.updateOfficialLinks(adminLoadedToken, w, s, d);
      await tx.wait();
      txHashes.push(tx.hash);
    }
    
    if(txHashes.length === 0) {
      msgText(t('msgAdminNoMissing'));
    } else {
      msgText(t('msgAdminCompleteSuccess'));
      txHashes.forEach(h => addAuditLog('Complete', adminLoadedToken, h));
    }
    await adminLoadToken();
  } catch(e) {
    msgText(getWalletError(e));
  }
}

// ============ Admin: Approve / Remove ============
// NOTE: The registry contract exposes cancelMyServiceRight(token) and payForTokenService(token).
// These operate on the *connected wallet's* service right, not a global token status.
// Approve = pay/register the service right for this token (admin does not pay the fee, only gas).
// Remove  = cancel the connected wallet's service right for this token.
// If the contract does not expose a direct set-active/inactive function, these are the closest
// available on-chain actions. Both are wallet-signed, transparent, and logged.
async function adminSetTokenActive(makeActive) {
  try {
    if(!isMasterAdmin) throw Error(t('errNotAdmin'));
    if(!reg) throw Error(t('errConnectWallet'));
    
    let tokenAddr = $('approveTokenAddr').value.trim();
    if(!ethers.isAddress(tokenAddr)) throw Error(t('errInvalidAddress'));
    
    msgText(t('msgAdminApproveWaiting'));
    
    if(makeActive) {
      // Admin registers/activates by paying the service fee on-chain.
      // As master admin the contract bypasses the USDT charge (admin is always authorized),
      // so this only costs BNB gas.
      let svc = await reg.getTokenService(tokenAddr);
      if(!svc.registered || !svc.active) {
        let tx = await reg.payForTokenService(tokenAddr);
        await tx.wait();
        addAuditLog('Approve', tokenAddr, tx.hash);
      } else {
        msgText(t('msgAdminApproveSuccess'));
        addAuditLog('Approve', tokenAddr + ' (already active)');
        return;
      }
    } else {
      // Remove: cancel the connected wallet's service right for this token.
      let tx = await reg.cancelMyServiceRight(tokenAddr);
      await tx.wait();
      addAuditLog('Remove', tokenAddr, tx.hash);
    }
    
    msgText(t('msgAdminApproveSuccess'));
  } catch(e) {
    msgText(getWalletError(e));
  }
}

async function userCancelService() {
  try {
    if(!reg) throw Error(t('errConnectWallet'));
    if(!currentToken) throw Error(t('errNoToken'));

    let confirmChoice = confirm(t('msgCancelConfirm'));
    if(!confirmChoice) return;

    msgText(t('msgCancelWaiting'));
    addAuditLog('Cancel', currentToken);
    let tx = await reg.cancelMyServiceRight(currentToken);
    await tx.wait();

    msgText(t('msgCancelSuccess'));
    addAuditLog('Cancel', currentToken, tx.hash);
    
    $('uWeb').value = '';$('uSocial').value = '';
    $('uDocs').value = '';$('uMetadata').value = '';
    await inspect();
  } catch(e) {
    msgText(getWalletError(e));
  }
}

async function uploadToBackend(file) {
    msgText(t('msgUploadWaiting'));
    
    let data = new FormData();
    data.append('file', file);
    if(currentLogoIpfsCid) {
        data.append('oldIpfsCid', currentLogoIpfsCid); 
    }

    let pj = ''; try { pj = PIN_JWT() || ($('pinJwt').value || '').trim(); } catch(e) {}
    if(pj) {
        const pd = new FormData(); pd.append('file', file); pd.append('pinataOptions', JSON.stringify({cidVersion:1}));
        const pr = await fetch('https://api.pinata.cloud/pinning/pinFileToIPFS', { method:'POST', headers:{ Authorization:'Bearer ' + pj }, body: pd });
        if(!pr.ok) throw Error('Pinata yükleme hatası (' + pr.status + ')');
        const pjn = await pr.json(); if(!pjn.IpfsHash) throw Error('CID alınamadı');
        return 'ipfs://' + pjn.IpfsHash;
    }
    if (!/^(localhost|127\.0\.0\.1)$/.test(location.hostname)) throw Error('IPFS yüklemesi için 2. adımdaki Pinata JWT alanını doldurup anahtarı test edin.');
    const res = await fetch(BACKEND_API_URL, { method: 'POST', body: data });
    
    if(!res.ok) {
        const errData = await res.json().catch(() => ({}));
        throw Error(errData.error || t('errServerUpload'));
    }

    const json = await res.json();
    if(json.cached) {
        msgText(t('msgUploadCached'));
    }
    return json.ipfsUri;
}

async function saveExistingLogoUri() {
    try {
        if(!reg) throw Error(t('errConnectWallet'));
        if(!hasActiveRight) throw Error(t('errNoActiveRight'));
        if(!currentToken) currentToken = getAddress('token');
        const ipfsUri = $('existingLogoUri').value.trim();
        if(!/^ipfs:\/\/[^\s/]+/.test(ipfsUri)) throw Error('Geçerli bir ipfs:// logo URI girin.');
        msgText('Logo URI zincire yazılmak üzere MetaMask onayı bekleniyor...');
        addAuditLog('Logo URI', currentToken);
        const tx = await reg.updateLogo(currentToken, ipfsUri);
        await tx.wait();
        currentLogoIpfsCid = ipfsUri;
        showIpfsUriBox(document.getElementById('drop'), ipfsUri, 'IPFS Logo URI');
        msgText('Logo URI zincire başarıyla kaydedildi: ' + ipfsUri);
        addAuditLog('Logo URI', currentToken, tx.hash);
        await inspect();
    } catch(e) {
        msgText(getWalletError(e));
        addAuditLog('Error', getWalletError(e));
    }
}

async function userUpdateLogo() {
    try {
        if(!reg) throw Error(t('errConnectWallet'));
        if(!hasActiveRight) throw Error(t('errNoActiveRight'));
        if(!selectedFile) throw Error(t('errNoFile'));
        
        let ipfsUri = await uploadToBackend(selectedFile);
        
        msgText(t('msgLogoWaiting'));
        addAuditLog('Logo', currentToken);
        let tx = await reg.updateLogo(currentToken, ipfsUri);
        await tx.wait();

        currentLogoIpfsCid = ipfsUri;
        msgText(t('msgLogoSuccess') + ' | IPFS: ' + ipfsUri);
        let logoContainer = document.getElementById('drop');
        showIpfsUriBox(logoContainer, ipfsUri, 'IPFS Logo URI'); 
        msgText(t('msgLogoSuccess'));
        addAuditLog('Logo', currentToken, tx.hash);
    } catch(e) { 
        msgText(getWalletError(e)); 
    }
}

async function userUpdateMetadata() {
    try {
        if(!reg) throw Error(t('errConnectWallet'));
        if(!hasActiveRight) throw Error(t('errNoActiveRight'));
        let meta = $('uMetadata').value.trim();
        if(!meta) throw Error(t('errNoMetadata'));

        msgText(t('msgMetadataWaiting'));
        addAuditLog('Metadata', currentToken);
        let tx = await reg.updateMetadata(currentToken, meta);
        await tx.wait();
        msgText(t('msgMetadataSuccess') + ' | IPFS: ' + meta);
        let metaContainer = document.getElementById('uMetadata').parentNode;
        showIpfsUriBox(metaContainer, meta, 'IPFS Metadata URI');
        addAuditLog('Metadata', currentToken, tx.hash);
    } catch(e) {
        msgText(getWalletError(e));
    }
}

async function userUpdateLinks() {
    try {
        if(!reg) throw Error(t('errConnectWallet'));
        if(!hasActiveRight) throw Error(t('errNoActiveRight'));
        
        let w = $('uWeb').value.trim();
        let s = $('uSocial').value.trim();
        let d = $('uDocs').value.trim();

        if(!w && !s && !d) throw Error(t('errNoLinks'));

        msgText(t('msgLinksWaiting'));
        addAuditLog('Links', currentToken);
        let tx = await reg.updateOfficialLinks(currentToken, w, s, d);
        await tx.wait();
        msgText(t('msgLinksSuccess'));
        addAuditLog('Links', currentToken, tx.hash);
    } catch(e) { 
        msgText(getWalletError(e)); 
    }
}

$('inspect').onclick = inspect; 
$('pay').onclick = pay;
$('drop').onclick = () => $('file').click();$('file').onchange = e => checkFile(e.target.files[0]); 

['dragover','drop'].forEach(event => {
    $('drop').addEventListener(event, e => { 
        e.preventDefault(); 
        if(event === 'drop') checkFile(e.dataTransfer.files[0]); 
    });
});

function checkFile(f) {
  if(!f) return; 
  let d = $('drop'); 
  d.className = 'drop'; 
  
  if(f.size > 5*1024*1024) { 
      d.classList.add('bad'); 
      $('logoResult').textContent = t('fileSizeError'); 
      $('btnUserLogo').classList.add('hidden');
      selectedFile = null;
      return; 
  }
  
  let img = new Image(); 
  img.onload = () => {
    let isOk = img.width === 512 && img.height === 512;
    d.classList.add(isOk ? 'good' : 'bad');
    $('preview').src = URL.createObjectURL(f);
    
    if(isOk) {
        $('logoResult').textContent = t('fileSizeOk');
        selectedFile = f; 
        $('btnUserLogo').classList.remove('hidden');$('dropText').style.display = 'none';
    } else {
        $('logoResult').textContent = t('fileSizeWrong');
        $('btnUserLogo').classList.add('hidden');
        selectedFile = null;
    }
  };
  img.src = URL.createObjectURL(f);
}

// IPFS URI Kopyalama Kutusu
function showIpfsUriBox(container, uri, label) {
    if(!container) return;
    const old = container.querySelector('.ipfs-uri-box'); if(old) old.remove();
    const box = document.createElement('div');
    box.className = 'ipfs-uri-box';
    box.style.cssText = 'margin-top:10px;padding:10px;background:#1a233a;border-radius:8px;border:1px solid #6df2ff;';
    const lb = document.createElement('div');
    lb.style.cssText = 'font-size:11px;color:#6df2ff;margin-bottom:5px;';
    lb.textContent = String(label) + ':';
    const row = document.createElement('div');
    row.style.cssText = 'display:flex;gap:8px;align-items:center;';
    const full = String(uri == null ? '' : uri);
    const inp = document.createElement('input');
    inp.type = 'text'; inp.readOnly = true; inp.value = full.length > 400 ? full.slice(0, 400) + '…' : full;
    inp.style.cssText = 'flex:1;background:#0d1525;border:1px solid #6df2ff;color:#fff;padding:6px;border-radius:4px;font-size:11px;font-family:monospace;';
    const btn = document.createElement('button');
    btn.type = 'button'; btn.textContent = '📋 Kopyala';
    btn.style.cssText = 'background:#6df2ff;color:#000;padding:6px 12px;border-radius:4px;cursor:pointer;font-size:11px;border:none;font-weight:bold;width:auto;';
    btn.onclick = function(){ try{ navigator.clipboard.writeText(full); btn.textContent = '✓ Kopyalandı'; }catch(e){} };
    row.append(inp, btn); box.append(lb, row);
    container.appendChild(box);
}


// Initialize i18n on load
applyI18n();
loadAuditLogs();
</script>
<script>
function PIN_JWT(){ let j = window.__pj || ''; if (!j) { try { j = localStorage.getItem('mc_pin_jwt') || ''; } catch (e) {} } return j; }
async function pinTest(){ const o = $('pinOut'); try{
  const j = ($('pinJwt').value || '').trim() || PIN_JWT(); if (!j) throw Error('Önce Pinata JWT yapıştırın');
  o.textContent = 'Test ediliyor…';
  const r = await fetch('https://api.pinata.cloud/data/testAuthentication', { headers: { Authorization: 'Bearer ' + j } });
  if (!r.ok) throw Error('Pinata anahtarı reddedildi (' + r.status + ')');
  window.__pj = j; const keep = $('pinKeep').checked; if (keep) { try { localStorage.setItem('mc_pin_jwt', j); } catch (e) {} }
  o.textContent = '✅ Pinata anahtarı çalışıyor · ' + (keep ? 'bu tarayıcıda saklandı' : 'yalnızca bu sekmede tutuldu');
} catch (e) { o.textContent = '❌ ' + (e.message || e); } }
</script>
<script>
/* WalletConnect (telefondaki cüzdana QR) için ücretsiz 32 karakterlik Project ID: cloud.reown.com → buraya yapıştırın. Boşsa QR düğmesi çıkmaz, cüzdanda-aç düğmeleri yine çalışır. */
const WC_PROJECT_ID='';
/* ===== GİRİŞ · V5 cüzdan kapısı (index_html.html) → iç mimari: logo_süper_calışan_silme.html ===== */
const CHAINS={56:{id:56,hex:'0x38',name:'BNB Smart Chain',native:'BNB',rpc:'https://bsc-dataseed.binance.org',explorer:'https://bscscan.com',registry:TOKEN_REGISTRY_CONTRACT}};
const CH=CHAINS[56];
let USDT_DEC=18,USDT_SYM='USDT',isFreeUser=false;

/* ===== V5 · profesyonel cüzdan / ağ akışı + çok boyutlu logo (512·256·128·64·32 px) ===== */
(function(){
const g=id=>document.getElementById(id),sh=a=>a.slice(0,6)+'…'+a.slice(-4),SZ=[512,256,128,64,32],W=[];
let busy=false,cur='w',R=null,WCP=null,chosen=null;
const okP=p=>!!p&&typeof p.request==='function';
const MOB=/Android|iPhone|iPad|iPod/i.test(navigator.userAgent);

/* ---- cüzdan keşfi: EIP-6963 (modern) + eski enjekte nesneler. Hiçbir ID / anahtar gerekmez ---- */
window.addEventListener('eip6963:announceProvider',e=>{const d=e.detail;
  if(d&&okP(d.provider)&&!W.some(x=>x.provider===d.provider)){W.push({info:d.info||{name:'Cüzdan'},provider:d.provider});pick();hideOpen()}});
window.dispatchEvent(new Event('eip6963:requestProvider'));
function legacy(){const L=[],e=window.ethereum,
  nm=p=>p.isMetaMask?'MetaMask':(p.isTrust||p.isTrustWallet)?'Trust Wallet':p.isCoinbaseWallet?'Coinbase Wallet':p.isBraveWallet?'Brave Cüzdan':(p.isOkxWallet||p.isOKExWallet)?'OKX Wallet':'Tarayıcı cüzdanı';
  if(e)(Array.isArray(e.providers)&&e.providers.length?e.providers:[e]).forEach(p=>{if(okP(p))L.push([nm(p),p])});
  [['okxwallet','OKX Wallet'],['BinanceChain','Binance Cüzdan'],['trustwallet','Trust Wallet'],['coinbaseWalletExtension','Coinbase Wallet']].forEach(([k,n])=>{
    let p=window[k];if(p&&!okP(p))p=p.ethereum;if(okP(p)&&!L.some(x=>x[1]===p))L.push([n,p])});
  return L}
function prov(){if(WCP)return WCP;if(chosen)return chosen;
  if(W.length){const m=W.find(x=>x.provider===window.ethereum);return(m||W[0]).provider}
  const L=legacy();return L.length?L[0][1]:null}

/* ---- kapıdaki alanlar: cüzdan düğmeleri · "cüzdanda aç" · adımlar · not ---- */
function zone(){let z=g('v5Zone');
  if(!z){z=document.createElement('div');z.id='v5Zone';z.innerHTML='<div id="v5Wal"></div><div id="v5Open"></div><div id="v5Steps"></div><div id="v5Note"></div>';g('gateConnect').after(z)}
  return z}
function pick(){zone();const s=g('v5Wal');s.textContent='';if(W.length<2)return;
  W.forEach(w=>{const b=document.createElement('button');b.type='button';b.className='alt';
    const ic=w.info&&w.info.icon;if(typeof ic==='string'&&/^data:image\//i.test(ic)){const i=new Image();i.src=ic;i.alt='';i.width=i.height=20;b.append(i)}
    b.append(String((w.info&&w.info.name)||'Cüzdan'));b.onclick=()=>connectV5(w.provider);s.append(b)})}
const ST=[['w','Cüzdan'],['n','Ağ'],['r','Kayıt sözleşmesi'],['a','Yetki']];
function ui(){zone();const b=g('v5Steps'),n=g('v5Note');
  if(!n.textContent)n.textContent='Kayıt bu makinenin zincir üstü sözleşmesine yazılır. BscScan, MetaMask, Trust Wallet, DexScreener ve CoinGecko kendi listelerini kullanır; bu kayıt oralarda kendiliğinden görünmez. Üretilen metadata o listelere başvuruyu kolaylaştırır.';
  b.innerHTML=ST.map(s=>'<div class="v5s" id="v5s_'+s[0]+'"><i></i><b>'+s[1]+'</b><span></span></div>').join('')}
function step(k,st,m){const r=g('v5s_'+k);if(r){r.className='v5s '+st;r.lastChild.textContent=m||''}}
const mark=(k,st,m)=>{cur=k;step(k,st,m)};
function why(e){const c=e&&(e.code!=null?e.code:e.info&&e.info.error&&e.info.error.code);
  if(c===4001||c==='ACTION_REJECTED')return'Cüzdanda isteği reddettiniz.';
  if(c===-32002)return'Cüzdanda bekleyen bir istek var; cüzdan penceresini açıp onaylayın.';
  try{return getWalletError(e)}catch(_){return String(e&&e.message||e)}}
function loadEthers(){const u=['https://cdnjs.cloudflare.com/ajax/libs/ethers/6.13.4/ethers.umd.min.js','https://unpkg.com/ethers@6.13.4/dist/ethers.umd.min.js'];
  return u.reduce((p,s)=>p.then(()=>typeof ethers!=='undefined'||new Promise(r=>{const e=document.createElement('script');e.src=s;e.onload=e.onerror=()=>r();document.head.appendChild(e)})),Promise.resolve())
   .then(()=>{if(typeof ethers==='undefined')throw Error('ethers kütüphanesi yüklenemedi (ağ veya reklam engelleyici). Sayfayı yenileyin.')})}

function waitWallet(ms){return new Promise(res=>{if(prov())return res(prov());let iv;
  const fin=()=>{clearInterval(iv);window.removeEventListener('ethereum#initialized',fin);res(prov())};
  iv=setInterval(()=>{if(prov())fin()},150);window.addEventListener('ethereum#initialized',fin,{once:true});setTimeout(fin,ms)})}

/* ---- cüzdan yoksa: tek dokunuşla cüzdan uygulamasında aç (ID gerekmez) ---- */
function openLinks(){const u=location.href,hp=location.host+location.pathname+location.search;
  return[['MetaMask','https://metamask.app.link/dapp/'+hp],
    ['Trust Wallet','https://link.trustwallet.com/open_url?coin_id='+(CH.id===56?20000714:60)+'&url='+encodeURIComponent(u)],
    ['Coinbase Wallet','https://go.cb-w.com/dapp?cb_url='+encodeURIComponent(u)],
    ['OKX Wallet','https://www.okx.com/download?deeplink='+encodeURIComponent('okx://wallet/dapp/url?dappUrl='+encodeURIComponent(u))]]}
function showOpen(){if(!/^https?:$/.test(location.protocol)||window.top!==window.self)return;
  zone();const o=g('v5Open');if(o.firstChild||prov())return;
  const h=document.createElement('div');h.className='v5oh';h.textContent='Cüzdan eklentisi bu tarayıcıda görünmüyor. Sayfayı cüzdan uygulamanda aç; bağlantı orada kendiliğinden kurulur (ID / anahtar gerekmez):';
  const r=document.createElement('div');r.className='v5or';
  openLinks().forEach(([n,u])=>{const a=document.createElement('a');a.href=u;a.className='v5app';a.rel='noopener';a.textContent=n;r.append(a)});
  const c=document.createElement('button');c.type='button';c.className='alt';c.textContent='🔗 Adresi kopyala';
  c.onclick=async()=>{try{await navigator.clipboard.writeText(location.href);c.textContent='✓ Kopyalandı'}catch(e){const i=document.createElement('input');i.readOnly=true;i.value=location.href;o.append(i);i.select()}};
  r.append(c);
  const n=document.createElement('div');n.className='v5on';n.textContent='Binance Web3 Cüzdan, TokenPocket, SafePal, Bitget için: adresi kopyalayıp cüzdanın içindeki dApp tarayıcısına yapıştırın.';
  o.append(h,r,n)}
function hideOpen(){const o=g('v5Open');if(o)o.textContent=''}
function noWallet(){
  const framed=window.top!==window.self,file=location.protocol==='file:';
  step('w','bad','');const sp=g('v5s_w').lastChild;
  const add=t=>{const d=document.createElement('div');d.textContent=t;d.style.marginBottom='6px';sp.append(d)};
  add('Bu sayfada cüzdan bağlantısı görünmüyor.');
  if(framed)add('Sayfa bir önizleme çerçevesinde açık; cüzdan buraya bağlanamaz. Dosyayı indirip tarayıcının kendi sekmesinde açın.');
  else if(file)add('Sayfa dosya olarak (file://) açıldı; tarayıcılar cüzdan eklentisini çoğunlukla bu sayfalara vermez. Chrome/Edge/Brave’de eklenti ayarlarından “Dosya URL’lerine erişime izin ver”i açın ya da dosyayı https ile (ör. Netlify’a index.html olarak yükleyin) veya klasörde “python -m http.server 8000” çalıştırıp http://localhost:8000 adresinden açın.');
  else if(MOB)add('Telefonda aşağıdaki düğmelerden biriyle sayfayı cüzdan uygulamasında açın.');
  else add('Bu tarayıcıda cüzdan yok. Cüzdan eklentisi kurup (MetaMask, Trust Wallet, Binance Wallet) sayfayı yenileyin; ID veya ek bilgi gerekmez. Ya da aşağıdaki düğmelerle telefondaki cüzdan uygulamasında açın.');
  showOpen();wcUi(sp)}

function diag(){const f=n=>window[n]?'var':'yok',b=(navigator.userAgent.match(/(Edg|OPR|Firefox|Chrome|Safari)\/[\d.]+/g)||[]).slice(-1)[0]||'?';
  return 'Teşhis: '+location.protocol+'//'+(location.host||'-')+' · çerçeve:'+(window.top!==window.self?'evet':'hayır')+' · ethereum:'+f('ethereum')+' · BinanceChain:'+f('BinanceChain')+' · trustwallet:'+f('trustwallet')+' · EIP-6963:'+W.length+' · '+b}
/* WalletConnect (telefondaki cüzdana QR) yalnızca ISTEĞE BAĞLI: WalletConnect'in kendi kuralı gereği ücretsiz bir Project ID ister.
   Site sahibi bunu BİR KEZ buraya yazar (cloud.reown.com → ücretsiz, 32 karakter); ziyaretçiden hiçbir şey istenmez.
   Boş bırakılırsa QR düğmesi hiç çıkmaz; MetaMask/Trust/Binance vb. eklenti ve cüzdan-içi tarayıcı bağlantısı yine ID'siz çalışır. */
const WC_ID=(typeof WC_PROJECT_ID!=='undefined')?WC_PROJECT_ID:'';
function wcUi(sp){const w=document.createElement('div');w.style.marginTop='10px';
  if(/^[0-9a-f]{32}$/i.test(WC_ID)){const b=document.createElement('button');b.type='button';b.className='alt';b.textContent='📱 Telefondaki cüzdanla bağlan (QR)';b.onclick=connectWC;w.append(b)}
  const d=document.createElement('div');d.textContent=diag();d.style.cssText='margin-top:8px;font-size:10px;color:#94a3b8;word-break:break-all';w.append(d);sp.append(w)}
function loadScript(urls,ok){return urls.reduce((p,u)=>p.then(()=>ok()||new Promise(r=>{const e=document.createElement('script');e.src=u;e.onload=e.onerror=()=>r();document.head.appendChild(e)})),Promise.resolve())
  .then(()=>{if(!ok())throw Error('WalletConnect kütüphanesi yüklenemedi (ağ veya reklam engelleyici).')})}
async function connectWC(){
  try{const pid=WC_ID;
    step('w','wait','WalletConnect yükleniyor…');
    const K='@walletconnect/ethereum-provider',v='2.17.0';
    await loadScript(['https://cdn.jsdelivr.net/npm/'+K+'@'+v+'/dist/index.umd.js','https://unpkg.com/'+K+'@'+v+'/dist/index.umd.js'],()=>window[K]&&window[K].EthereumProvider);
    const ids=Object.keys(CHAINS).map(Number),rpcMap={};ids.forEach(n=>{rpcMap[n]=CHAINS[n].rpc});
    WCP=await window[K].EthereumProvider.init({projectId:pid,chains:[CH.id],optionalChains:ids.filter(n=>n!==CH.id),rpcMap,showQrModal:true,
      metadata:{name:'Logo Makinesi',description:'Token logo ve metadata kayıt makinesi',url:location.origin,icons:[location.origin+'/icon-192.png']}});
    try{WCP.on('disconnect',()=>location.reload())}catch(e){}
    step('w','wait','QR penceresi açıldı: telefondaki cüzdanla okutun…');
    await WCP.connect();
  }catch(e){WCP=null;step('w','bad',why(e));return}
  connectV5()}

async function connectV5(pw){
  if(busy)return;if(pw&&okP(pw))chosen=pw;busy=true;ui();
  try{
    if(typeof ethers==='undefined'){mark('w','wait','Kütüphane yükleniyor…');await loadEthers()}
    mark('w','wait','Cüzdan aranıyor…');
    const wal=await waitWallet(2500);
    if(!wal){noWallet();return}
    hideOpen();
    mark('w','wait','Cüzdan onayı bekleniyor…');
    const ac=await wal.request({method:'eth_requestAccounts'});if(!ac||!ac.length)throw Error('Cüzdanda hesap seçilmedi.');
    mark('w','ok',sh(ac[0]));
    mark('n','wait',CH.name+' ağı kontrol ediliyor…');
    let id=Number(await wal.request({method:'eth_chainId'}));
    if(id!==CH.id){
      mark('n','wait','Cüzdanda '+CH.name+' ağına geçiş isteniyor…');
      try{await wal.request({method:'wallet_switchEthereumChain',params:[{chainId:CH.hex}]})}
      catch(e){const c=e.code!=null?e.code:e.data&&e.data.originalError&&e.data.originalError.code;
        if(c===4902||c===-32603||/unrecognized|not been added|add .* chain/i.test(e.message||'')){
          mark('n','wait',CH.name+' ağı cüzdana ekleniyor…');
          await wal.request({method:'wallet_addEthereumChain',params:[{chainId:CH.hex,chainName:CH.name,nativeCurrency:{name:CH.native,symbol:CH.native,decimals:18},rpcUrls:[CH.rpc],blockExplorerUrls:[CH.explorer]}]})
        }else throw e}
      id=Number(await wal.request({method:'eth_chainId'}));
      if(id!==CH.id)throw Error('Cüzdan hâlâ '+id+' ağında; '+CH.name+' ağına elle geçip tekrar deneyin.')}
    mark('n','ok',CH.name+' · zincir '+id);
    provider=new ethers.BrowserProvider(wal,'any');signer=await provider.getSigner();account=await signer.getAddress();
    window.__v5Wallet=wal;
    mark('r','wait','Kayıt sözleşmesi okunuyor…');
    if(!CH.registry){reg=null;usdtContract=null;step('r','bad',CH.name+' ağında kayıt sözleşmesi henüz yok. Başka bir ağ seçin ya da Zincir Merkezi’nden V4 adresini ekleyin.');return}
    
    if((await provider.getCode(CH.registry))==='0x')throw Error(sh(CH.registry)+' adresinde bu ağda sözleşme bulunamadı.');
    reg=new ethers.Contract(CH.registry,REGISTRY_ABI,signer);
        let fee='';
    try{usdtContract=new ethers.Contract(BSC_USDT_ADDRESS,ERC20_ABI.concat(['function symbol() view returns (string)']),signer);
      try{USDT_DEC=Number(await usdtContract.decimals())}catch(e){}try{USDT_SYM=await usdtContract.symbol()}catch(e){}
      fee=ethers.formatUnits(await reg.servicePriceUsdt(),USDT_DEC)+' '+USDT_SYM;currentFeeText=fee;updatePayButton()}catch(e){}
    mark('r','ok','Kayıt'+' · '+sh(CH.registry)+(fee?' · '+fee:''));
    mark('a','wait','Yetki kontrol ediliyor…');
    isMasterAdmin=false;isFreeUser=false;hasActiveRight=false;currentToken=null;let note='';
    if(account.toLowerCase()===MASTER_ADMIN_WALLET){let co='';try{co=String(await reg.owner()).toLowerCase()}catch(e){}
      if(co===account.toLowerCase())isMasterAdmin=true;else note=co?'Owner tanınmadı: sözleşmedeki owner() başka bir adres.':'Owner doğrulanamadı: owner() okunamadı.'}
    if(!isMasterAdmin){try{isFreeUser=!!(await reg.freeUser(account))}catch(e){}}
    mark('a','ok',isMasterAdmin?'Owner · ücretsiz'
      :isFreeUser?'Yetkili cüzdan · ücretsiz (owner izin verdi)'
      :'Hizmet ücretlidir'+(fee?' ('+fee+')':'')+' · owner’ın yetki verdiği cüzdan ücretsizdir');
    g('connect').textContent=sh(account);g('gate').classList.add('hidden');
    if(isMasterAdmin){g('ownerOut').textContent=t('msgWalletConnectedAdmin');g('admin').classList.remove('hidden');g('pinBox').classList.remove('hidden');try{loadAuditLogs()}catch(e){}}
    else{g('admin').classList.add('hidden');g('pinBox').classList.add('hidden');g('ownerOut').textContent=note}
    msgText(t('msgWalletConnected'));
    addAuditLog('Connect',account);
    if(!wal.__v5&&wal.on){wal.__v5=1;
      wal.on('chainChanged',h=>{if(account)connectV5()});
      wal.on('accountsChanged',a=>{if(!a||!a.length)location.reload();else if(account&&a[0].toLowerCase()!==account.toLowerCase())connectV5()})}
  }catch(e){const m=why(e);step(cur,'bad',m);try{msgText(m);addAuditLog('Error',m)}catch(_){}}
  finally{busy=false}
}

window.connect=connectV5;
['connect','gateConnect'].forEach(i=>{const b=g(i);if(b)b.onclick=()=>connectV5()});
ui();pick();
/* telefonda cüzdan eklentisi olmaz: düğmeye basılmasını beklemeden "cüzdanında aç" düğmeleri görünsün */
if(MOB){showOpen();setTimeout(()=>{if(!prov())showOpen()},1500)}
})();

</script>
<script>
/* ===== Logo boyutları (512·500·256·32) · ekrana yansıyan önizleme · kamera (iç/dış) ===== */
(function(){
const SIZES=[512,500,256,32],q=id=>document.getElementById(id);let R={},cs=null,face='environment';
const st=document.createElement('style');st.textContent='.szbox{margin:12px 0;padding:10px;border:1px solid #475b9a;border-radius:10px;background:#0b1430}.szh{font-size:12px;color:var(--m);margin-bottom:8px}.szc{display:inline-flex;gap:6px;align-items:center;margin:0 10px 6px 0;font-size:13px;color:#fff;cursor:pointer}.szc input{width:auto;margin:0}.szc.off{opacity:.35;cursor:not-allowed}.szn{font-size:11px;line-height:1.5;color:var(--m);margin-top:4px}#v5Prev{flex-wrap:wrap;margin:12px 0}#v5Prev img{object-fit:contain}';document.head.append(st);
const sq=b=>{const m=Math.min(b.width,b.height),c=document.createElement('canvas');c.width=c.height=m;c.getContext('2d').drawImage(b,(b.width-m)/2,(b.height-m)/2,m,m,0,0,m,m);return c};
const down=(c,s)=>{let u=c;while(u.width>s){const n=document.createElement('canvas');n.width=n.height=Math.max(s,Math.ceil(u.width/2));const x=n.getContext('2d');x.imageSmoothingQuality='high';x.drawImage(u,0,0,n.width,n.height);u=n}return u};
const png=c=>new Promise(r=>c.toBlob(r,'image/png'));
const have=()=>Object.keys(R).map(Number).sort((a,b)=>b-a);
async function rend(f){const b=await createImageBitmap(f),m=Math.min(b.width,b.height);if(m<32)throw Error('Logo en az 32×32 olmalı (önerilen 512×512).');
  const base=sq(b),o={};for(const s of SIZES)if(s<=m)o[s]=await png(down(base,s));return{o,square:b.width===b.height}}
function paint(){const h=have(),def=R[512]?512:h[0];let b=q('szBox');if(!b){b=document.createElement('div');b.id='szBox';b.className='szbox';q('btnUserLogo').before(b)}
  b.innerHTML='<div class="szh">Logo boyutu (birden fazla seçebilirsiniz)</div>'+SIZES.map(s=>'<label class="szc'+(R[s]?'':' off')+'"><input type="checkbox" value="'+s+'"'+(R[s]?(s===def?' checked':''):' disabled')+'> '+s+'×'+s+'</label>').join('')+
  '<div class="szn">Ana logo (zincire yazılan) seçilenlerin en büyüğüdür. 2 veya daha fazla boyut seçilirse hepsi IPFS’e yüklenir ve boyut listesi metadata JSON’una (logos) otomatik yazılır. Kaynak görsel küçükse büyük boyutlar pasif kalır.</div>';
  let p=q('v5Prev');if(!p){p=document.createElement('div');p.id='v5Prev';b.after(p)}p.textContent='';
  h.forEach(s=>{const w=document.createElement('div'),i=new Image(),l=document.createElement('div');i.src=URL.createObjectURL(R[s]);i.width=i.height=Math.min(s,96);l.textContent=s+'×'+s;w.append(i,l);w.style.textAlign='center';p.append(w)})}
window.checkFile=async function(f){if(!f)return;const d=q('drop');d.className='drop';R={};selectedFile=null;q('btnUserLogo').classList.add('hidden');
  if(f.size>5*1024*1024){d.classList.add('bad');q('logoResult').textContent=t('fileSizeError');return}
  try{const r=await rend(f);R=r.o;window.__R=R;selectedFile=f;const pv=q('preview');pv.src=URL.createObjectURL(R[have()[0]]);pv.style.cssText='display:block;margin:8px auto;max-width:160px;max-height:160px';
    d.classList.add('good');q('logoResult').textContent='✓ '+have().map(s=>s+'×'+s).join(' · ')+' hazır'+(r.square?'':' (kare kırpıldı)');paint();q('btnUserLogo').classList.remove('hidden');q('dropText').style.display='none'}
  catch(e){d.classList.add('bad');q('logoResult').textContent=String(e.message||e)}};
window.userUpdateLogo=async function(){try{
  if(!reg)throw Error(t('errConnectWallet'));if(!hasActiveRight)throw Error(t('errNoActiveRight'));
  const sel=[...document.querySelectorAll('#szBox input:checked')].map(i=>+i.value).sort((a,b)=>b-a);
  if(!sel.length||!sel.every(s=>R[s]))throw Error(t('errNoFile'));
  msgText('IPFS’e yükleniyor ('+sel.join(' · ')+' px)…');const ids={};
  for(let k=0;k<sel.length;k++){const s=sel[k],keep=currentLogoIpfsCid;if(k)currentLogoIpfsCid=null;
    try{ids[s]=await window.pinSize(s)}finally{currentLogoIpfsCid=keep}}
  const main=ids[sel[0]];msgText(t('msgLogoWaiting'));addAuditLog('Logo',currentToken);
  if(isMasterAdmin){let sv=await reg.getTokenService(currentToken);
    if(!sv.registered){msgText('Token kayıtlı değil: kaydediliyor…');await(await reg.registerToken(currentToken)).wait();sv=await reg.getTokenService(currentToken)}
    if(sv.registered&&!sv.active){msgText('Token pasif: yeniden etkinleştiriliyor…');await(await reg.reactivateTokenService(currentToken)).wait()}}
  let tx=await reg.updateLogo(currentToken,main);await tx.wait();addAuditLog('Logo',currentToken,tx.hash);currentLogoIpfsCid=main;
  {const gwu=u=>'https://ipfs.io/ipfs/'+String(u).replace(/^ipfs:\/\/(ipfs\/)?/,'');const md={address:currentToken,chainId:56,image:main,logoURI:main,logoHttps:gwu(main),logos:ids,logosHttps:Object.fromEntries(Object.entries(ids).map(([k,v])=>[k,gwu(v)])),links:{website:q('uWeb').value.trim(),social:q('uSocial').value.trim(),documentation:q('uDocs').value.trim()},generatedAt:new Date().toISOString()};
    try{const c=new ethers.Contract(currentToken,['function name() view returns (string)','function symbol() view returns (string)','function decimals() view returns (uint8)'],provider);
      for(const k of['name','symbol','decimals'])try{md[k]=k==='decimals'?Number(await c[k]()):await c[k]()}catch(e){}}catch(e){}
    const mu=await uploadToBackend(new File([JSON.stringify(md,null,2)],'metadata.json',{type:'application/json'}));
    msgText(t('msgMetadataWaiting'));tx=await reg.updateMetadata(currentToken,mu);await tx.wait();addAuditLog('Metadata',currentToken,tx.hash);q('uMetadata').value=mu}
  try{showIpfsUriBox(q('drop'),main,'IPFS Logo URI')}catch(e){}
  msgText(t('msgLogoSuccess')+' · '+sel.map(s=>s+'px').join(', '));try{await window.wlAdd(main)}catch(e){}
}catch(e){msgText(getWalletError(e))}};
/* kamera: iç (ön) ve dış (arka) */
function camBox(){let b=q('camBox');if(b)return b;b=document.createElement('div');b.id='camBox';b.className='hidden';b.style.cssText='position:fixed;inset:0;z-index:200;background:#000d;display:grid;place-items:center';
  b.innerHTML='<div class="card" style="padding:14px;max-width:420px;width:92vw"><video id="camVid" autoplay playsinline muted style="width:100%;border-radius:10px;background:#000"></video><div id="camMsg" style="font-size:12px;margin:8px 0;color:var(--m)"></div><div style="display:flex;gap:8px;flex-wrap:wrap"><button type="button" id="camSnapB" style="width:auto">📸 Çek</button><button type="button" class="alt" id="camFlipB" style="width:auto">🔄 İç / Dış kamera</button><button type="button" class="alt" id="camCloseB" style="width:auto">✕ Kapat</button></div></div>';
  document.body.append(b);q('camSnapB').onclick=camSnap;q('camFlipB').onclick=()=>{face=face==='user'?'environment':'user';camStart()};q('camCloseB').onclick=camClose;return b}
async function camStart(){try{if(!navigator.mediaDevices||!navigator.mediaDevices.getUserMedia)throw Error('Kamera yalnızca https:// veya localhost üzerinde çalışır');
  if(cs)cs.getTracks().forEach(x=>x.stop());
  cs=await navigator.mediaDevices.getUserMedia({video:{facingMode:{ideal:face},width:{ideal:1280},height:{ideal:1280}},audio:false});
  const v=q('camVid');v.srcObject=cs;v.style.transform=face==='user'?'scaleX(-1)':'none';
  q('camMsg').textContent=(face==='user'?'İç (ön) kamera':'Dış (arka) kamera')+' · logoyu kadraja ortalayın, kare (1:1) kırpılır.'}catch(e){msgText('Kamera açılamadı: '+(e.message||e))}}
function camClose(){if(cs){cs.getTracks().forEach(x=>x.stop());cs=null}q('camBox').classList.add('hidden')}
function camSnap(){const v=q('camVid');if(!v.videoWidth)return;const sz=Math.min(v.videoWidth,v.videoHeight),o=Math.min(sz,1024),c=document.createElement('canvas');c.width=c.height=o;
  c.getContext('2d').drawImage(v,(v.videoWidth-sz)/2,(v.videoHeight-sz)/2,sz,sz,0,0,o,o);
  c.toBlob(b=>{if(!b)return;checkFile(new File([b],'kamera-logo.png',{type:'image/png'}));camClose();msgText('Kamera görüntüsü logo olarak eklendi ✓')},'image/png')}
const cb=document.createElement('button');cb.type='button';cb.className='alt';cb.style.cssText='margin-top:10px;width:auto';cb.textContent='📷 Kamera → Logo Ekle (iç / dış)';
cb.onclick=async()=>{camBox().classList.remove('hidden');await camStart()};q('drop').after(cb);
Object.values(I18N).forEach(o=>{o.logoResultDefault='512 · 500 · 256 · 32 px · Max 5 MB'});q('logoResult').textContent='512 · 500 · 256 · 32 px · Max 5 MB';
})();
</script>
<script>
/* ===== Sahiplik doğrulama (token sahibi = bağlı cüzdan) · MetaMask'a logoyla ekleme ===== */
(function(){
const q=id=>document.getElementById(id),SYM=['function symbol() view returns (string)','function decimals() view returns (uint8)'];
const GW=['https://ipfs.io/ipfs/','https://gateway.pinata.cloud/ipfs/','https://dweb.link/ipfs/','https://w3s.link/ipfs/'];
async function ownerGate(){
  const tok=getAddress('token');if(!account||!provider)throw Error(t('errConnectWallet'));if(isMasterAdmin)return;
  const c=new ethers.Contract(tok,['function owner() view returns (address)','function getOwner() view returns (address)'],provider);
  let own=null;for(const f of['owner','getOwner']){try{const v=await c[f]();if(v&&v!==ethers.ZeroAddress){own=v;break}}catch(e){}}
  if(!own)throw Error('Token sahibi okunamadı (owner/getOwner yok ya da sahiplik bırakılmış). Sahiplik doğrulanamadığı için işlem yapılmadı.');
  if(own.toLowerCase()!==account.toLowerCase())throw Error('Bu cüzdan token sahibi değil. Token sahibi: '+own.slice(0,6)+'…'+own.slice(-4)+' · Sahibi olan cüzdanla bağlanın.');
  msgText('Sahiplik doğrulandı ✓ Token sahibi bağlı cüzdan.')}
window.ownerGate=ownerGate;
['pay','userUpdateLogo','userUpdateMetadata','userUpdateLinks','saveExistingLogoUri'].forEach(n=>{const f=window[n];if(typeof f!=='function')return;
  window[n]=async function(){try{await ownerGate()}catch(e){return msgText(String(e.message||e))}return f.apply(this,arguments)}});
q('pay').onclick=window.pay;
const probe=u=>new Promise(r=>{const i=new Image(),tm=setTimeout(()=>r(false),8000);i.onload=()=>{clearTimeout(tm);r(true)};i.onerror=()=>{clearTimeout(tm);r(false)};i.src=u});
window.wlAdd=async function(uri){try{
  const w=window.__v5Wallet||window.ethereum;if(!w||!account||!reg)throw Error(t('errConnectWallet'));
  if(Number(await w.request({method:'eth_chainId'}))!==56)throw Error('Önce BNB Smart Chain ağına geçin');
  const a=getAddress('token');if(typeof uri!=='string'||!uri)uri=(await reg.getTokenService(a)).logoURI;
  if(!uri)throw Error('Bu token için zincirde kayıtlı logo yok. Önce logoyu zincire işleyin.');
  const m=/^ipfs:\/\/(?:ipfs\/)?(.+)$/.exec(uri),cand=m?GW.map(g=>g+m[1]):[uri];let img=cand[0];for(const u of cand){if(await probe(u)){img=u;break}}
  const c=new ethers.Contract(a,SYM,provider),[sy,dc]=await Promise.all([c.symbol(),c.decimals()]);
  const ok=await w.request({method:'wallet_watchAsset',params:{type:'ERC20',options:{address:a,symbol:String(sy).slice(0,11),decimals:Number(dc),image:img}}});
  msgText(ok?'✅ '+sy+' için istek gönderildi (yalnızca bu cüzdanda). Token cüzdanda zaten ekliyse MetaMask genellikle logoyu güncellemez: tokeni kaldırıp yeniden ekleyin.':'Cüzdan isteği reddetti')}catch(e){msgText(String(e.message||getWalletError(e)))}};
const b=document.createElement('button');b.type='button';b.className='alt';b.style.cssText='margin-top:10px;width:auto';b.textContent='🦊 MetaMask’ta logoyla göster';b.onclick=()=>window.wlAdd();q('btnUserLogo').after(b);
})();
</script>
<script>
/* ===== Otomatik IPFS (görsel seçilince) · sunucu yükleme servisi · yönetici için token kaydı ===== */
(function(){
const q=id=>document.getElementById(id);let PINC={},authSig=null;
async function viaFn(file){
  if(!signer)throw Error(t('errConnectWallet'));const tok=getAddress('token'),now=Date.now();
  if(!authSig||now-authSig.ts>8*60*1000){const msg='RSM-IPFS '+now;authSig={ts:now,msg,sig:await signer.signMessage(msg)}}
  const u8=new Uint8Array(await file.arrayBuffer());let bin='';for(let i=0;i<u8.length;i+=32768)bin+=String.fromCharCode.apply(null,u8.subarray(i,i+32768));
  let r;try{r=await fetch('/.netlify/functions/pin',{method:'POST',headers:{'content-type':'application/json'},body:JSON.stringify({name:file.name,type:file.type||'application/octet-stream',data:btoa(bin),token:tok,msg:authSig.msg,sig:authSig.sig})})}catch(e){throw Error('IPFS servisine ulaşılamadı')}
  const j=await r.json().catch(()=>({}));
  if(!r.ok||!j.uri)throw Error(r.status===404?'IPFS servisi (Netlify Function “pin”) yayında değil. Netlify → Functions sekmesinde pin ve logo görünmeli: siteyi netlify/functions klasörü ve package.json ile birlikte yayınlayın (CLI ile yayınlıyorsanız önce npm install). Geçici çözüm: yönetici 2. adımdaki Pinata JWT alanını doldurur.':(j.error||('IPFS servisi hatası '+r.status)));
  return j.uri}
const _up=window.uploadToBackend;
window.uploadToBackend=async function(file){let pj='';try{pj=PIN_JWT()||(q('pinJwt').value||'').trim()}catch(e){}
  if(pj||/^(localhost|127\.0\.0\.1)$/.test(location.hostname))return _up(file);return viaFn(file)};
window.pinSize=function(s){const R=window.__R||{};if(!R[s])return Promise.reject(Error(t('errNoFile')));
  if(!PINC[s])PINC[s]=window.uploadToBackend(new File([R[s]],'logo-'+s+'.png',{type:'image/png'})).catch(e=>{delete PINC[s];throw e});return PINC[s]};
const _cf=window.checkFile;
window.checkFile=async function(f){PINC={};window.__R={};await _cf(f);const R=window.__R||{},h=Object.keys(R).map(Number).sort((a,b)=>b-a);q('logoResult').textContent+=' · IPFS için “IPFS Üret”e basın';return;
  q('logoResult').textContent+=' · IPFS üretiliyor…';
  try{const u=await window.pinSize(R[512]?512:h[0]);q('existingLogoUri').value=u;try{showIpfsUriBox(q('drop'),u,'IPFS Logo URI')}catch(e){}
    q('logoResult').textContent='✓ IPFS hazır: '+u;msgText('✅ '+u)}
  catch(e){q('logoResult').textContent='✕ '+String(e.message||e);msgText(String(e.message||getWalletError(e)))}};
const _in=window.inspect;
window.inspect=async function(){await _in.apply(this,arguments);try{const sv=await reg.getTokenService(currentToken),el=q('existingLogoUri');if(sv&&sv.logoURI&&!Object.keys(PINC).length)el.value=sv.logoURI}catch(e){}};
q('inspect').onclick=window.inspect;
})();
</script>
<script>
/* ===== Dağıtım Paketi: BscScan · DEX token listesi · cüzdan listeleri ===== */
(function(){
const q=id=>document.getElementById(id),gw=u=>'https://ipfs.io/ipfs/'+String(u).replace(/^ipfs:\/\/(ipfs\/)?/,'');
const dl=(n,d,ty)=>{const a=document.createElement('a');a.href=URL.createObjectURL(d instanceof Blob?d:new Blob([d],{type:ty||'application/json'}));a.download=n;document.body.append(a);a.click();a.remove()};
const card=document.createElement('article');card.className='card wide';
card.innerHTML='<h3>5. Dağıtım Paketi · BscScan · DEX · Cüzdan</h3><p style="font-size:12px;color:var(--m);line-height:1.5">Zincirdeki kayıttan https logolu, standart biçimli dosyaları üretir. Her platformun kendi başvuru kanalı vardır; bu paket o başvurular için hazır malzemedir. Önce logo zincire işlenmiş olmalı.</p><button type="button" id="distBtn">📦 Paketi Hazırla</button><div id="distOut" style="margin-top:10px;display:flex;gap:8px;flex-wrap:wrap;font-size:12px;color:var(--m)"></div>';
(document.querySelector('section.grid')||document.body).append(card);
const logoCands=u=>{u=String(u||'');const m=/^ipfs:\/\/(?:ipfs\/)?([^\s?#\/]+)/.exec(u),id=m?m[1]:'',o=[];
  if(id){if(location.protocol==='https:'&&!/^(localhost|127\.)/.test(location.hostname))o.push(location.origin+'/logo/'+id+'.png');
    ['https://gateway.pinata.cloud/ipfs/','https://dweb.link/ipfs/','https://w3s.link/ipfs/','https://4everland.io/ipfs/','https://ipfs.io/ipfs/'].forEach(g=>o.push(g+id))}
  else if(/^https:/.test(u))o.push(u);return o};
async function pngs(urls){let bl=null,src='';for(const u of[].concat(urls)){try{const ct=new AbortController(),tm=setTimeout(()=>ct.abort(),9000),r=await fetch(u,{signal:ct.signal});clearTimeout(tm);if(!r.ok)continue;const b=await r.blob();if(b.size>100){bl=b;src=u;break}}catch(e){}}
  if(!bl)throw Error('Logo hiçbir adresten indirilemedi (/logo/ servisi ve ağ geçitleri denendi). Netlify Functions yayında mı?');const o={src};
  for(const s of[512,256,64,32]){const bm=await createImageBitmap(bl,{resizeWidth:s,resizeHeight:s,resizeQuality:'high'}),c=document.createElement('canvas');c.width=c.height=s;c.getContext('2d').drawImage(bm,0,0);o[s]=await new Promise(res=>c.toBlob(res,'image/png'))}return o}
q('distBtn').onclick=async()=>{const o=q('distOut');try{
  if(!reg||!account)throw Error(t('errConnectWallet'));const a=getAddress('token'),sv=await reg.getTokenService(a);
  if(!sv.logoURI)throw Error('Zincirde bu token için logo yok: önce logoyu zincire işleyin.');
  const c=new ethers.Contract(a,['function name() view returns (string)','function symbol() view returns (string)','function decimals() view returns (uint8)'],provider);
  const [name,symbol,dec]=await Promise.all([c.name(),c.symbol(),c.decimals()]);o.textContent='Paket hazırlanıyor…';
  const S=await pngs(logoCands(sv.logoURI)),https=S.src,d=Number(dec);
  const tl={name:symbol+' Token List',timestamp:new Date().toISOString(),version:{major:1,minor:0,patch:0},tokens:[{chainId:56,address:a,name,symbol,decimals:d,logoURI:https,...(/^ipfs:/.test(sv.logoURI)?{extensions:{logoIpfs:sv.logoURI}}:{})}]};
  const info={name,type:'BEP20',symbol,decimals:d,website:sv.websiteURI||'',explorer:'https://bscscan.com/token/'+a,status:'active',id:a};
  const txt=['BSCSCAN TOKEN GÜNCELLEME BAŞVURUSU (BscScan → Token Update Application Form)','',
   'ÖNCE: 1) Token sözleşmesinin kaynak kodunu BscScan’de yayınlayıp doğrulayın (Verify & Publish)','      2) BscScan hesabınızda adres sahipliğini doğrulayın (Verified Address)','',
   'Sözleşme adresi : '+a,'Sembol / Ad     : '+symbol+' / '+name,'Web sitesi      : '+(sv.websiteURI||'-'),'Sosyal medya    : '+(sv.socialURI||'-'),'Dokümantasyon   : '+(sv.documentationURI||'-'),
   'Logo            : PNG 32×32 (bu pakette logo-32.png). Herkese açık indirilebilir https bağlantısı gerekir; 512 px kaynak: '+https,'','Metadata (zincirde): '+(sv.metadataURI||'-'),'Logo (zincirde)    : '+sv.logoURI].join('\n');
  o.textContent='';[['dagitim-rehberi.txt',()=>dl('dagitim-rehberi.txt',window.__guide(a,sv,symbol,name,https),'text/plain')],['tokenlist.json',()=>dl('tokenlist.json',JSON.stringify(tl,null,2))],['info.json',()=>dl('info.json',JSON.stringify(info,null,2))],
   ...[32,64,256,512].map(s=>['logo-'+s+'.png',()=>dl('logo-'+s+'.png',S[s])]),['bscscan-basvuru.txt',()=>dl('bscscan-basvuru.txt',txt,'text/plain')]]
   .forEach(([n,f])=>{const b=document.createElement('button');b.type='button';b.className='alt';b.style.width='auto';b.textContent='⬇ '+n;b.onclick=f;o.append(b)});
}catch(e){o.textContent='❌ '+String(e.message||e)}};
})();
</script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
<script>
/* ===== v6: logo adresleri (ipfs + https) · teknik belge sürükle-bırak · tek tuşla zincire işle · MetaMask ===== */
(function(){
const q=id=>document.getElementById(id);
const em=e=>e&&e.shortMessage?getWalletError(e):String(e&&e.message||e);
const GWS=['https://ipfs.io/ipfs/','https://gateway.pinata.cloud/ipfs/','https://dweb.link/ipfs/','https://w3s.link/ipfs/','https://4everland.io/ipfs/'];
const cidOf=u=>{const m=/^ipfs:\/\/(?:ipfs\/)?([^\s?#]+)/.exec(u)||/\/ipfs\/([^\s?#]+)/.exec(u);return m?m[1]:''};
const okIpfs=u=>/^ipfs:\/\/(?:ipfs\/)?(?:Qm[1-9A-HJ-NP-Za-km-z]{44}|b[a-z2-7]{50,})(?:\/[^\s]*)?$/.test(u);
const okHttp=u=>{try{return new URL(u).protocol==='https:'}catch(e){return false}};
const load=(im,u)=>new Promise(r=>{const tm=setTimeout(()=>r(0),12000);im.onload=()=>{clearTimeout(tm);r(im.naturalWidth||1)};im.onerror=()=>{clearTimeout(tm);r(0)};im.src=u});
const stl=document.createElement('style');
stl.textContent='.lpr{display:flex;gap:12px;align-items:center;margin-top:8px;padding:8px;border:1px solid #334155;border-radius:10px;background:#0a1226}.lpr img{width:72px;height:72px;object-fit:contain;border-radius:12px;background:#000;flex:none}.lpr>div{min-width:0;font-size:11px;word-break:break-all;line-height:1.5}';
document.head.append(stl);
let S={i:'',h:''},run=0,busy=0;

/* iki logo adresi alt alta önizlenir; ikisi de gerçekten açılmalı */
async function prevAll(auto){
  const my=++run;let ip=q('uLogoIpfs').value.trim(),hp=q('uLogoHttp').value.trim();S={i:'',h:''};
  if(!ip&&okHttp(hp)&&cidOf(hp)){ip='ipfs://'+cidOf(hp);q('uLogoIpfs').value=ip}
  const I=q('lpI'),H=q('lpH'),iS=q('lpIs'),hS=q('lpHs');
  I.removeAttribute('src');H.removeAttribute('src');q('lpIt').textContent=ip||'—';q('lpHt').textContent=hp||'—';iS.textContent=hS.textContent='';
  if(ip){
    if(!okIpfs(ip))iS.textContent='✕ geçersiz ipfs:// adresi';
    else{iS.textContent='⏳ ağ geçitlerinden yükleniyor…';const c=cidOf(ip);
      for(const g of GWS){const w=await load(I,g+c);if(my!==run)return;if(w){S.i=g+c;iS.textContent='✓ görüntülendi ('+w+' px) · '+g.split('/')[2];break}}
      if(!S.i)iS.textContent='✕ hiçbir ağ geçidinden açılmadı (CID yeniyse birkaç dakika bekleyin)'}}
  if(auto&&!hp&&S.i){const oc=cidOf(ip),ow=oc&&location.protocol==='https:'&&!/^(localhost|127\.)/.test(location.hostname)?location.origin+'/logo/'+oc+'.png':'';hp=ow&&await load(new Image(),ow)?ow:S.i;if(my!==run)return;q('uLogoHttp').value=hp;q('lpHt').textContent=hp}
  if(hp){
    if(!okHttp(hp))hS.textContent='✕ https:// ile başlamalı (düz http cüzdanlarda yüklenmez)';
    else{hS.textContent='⏳ yükleniyor…';const w=await load(H,hp);if(my!==run)return;if(w){S.h=hp;hS.textContent='✓ görüntülendi ('+w+' px)'}else hS.textContent='✕ görsel açılmadı (adres yanlış ya da erişilemiyor)'}}
}

/* zincire yaz: logo (+ resmi linkler) (+ iki adresi de içeren metadata). Her adımdan önce sahiplik kapısı. */
async function cw(o){window.__metaErr='';
  if(!reg||!account)throw Error(t('errConnectWallet'));
  if(!hasActiveRight)throw Error(t('errNoActiveRight'));
  const a=getAddress('token');
  if(!currentToken||a.toLowerCase()!==currentToken.toLowerCase())throw Error('Token adresi değişti: önce “Token Durumunu İncele”ye basın.');
  await window.ownerGate();
  const ip=q('uLogoIpfs').value.trim(),hp=q('uLogoHttp').value.trim();
  if(!ip&&!hp)throw Error('En az bir logo adresi girin (ipfs:// ve/veya https://).');
  if(ip&&!okIpfs(ip))throw Error('ipfs:// logo adresi geçersiz. Örnek: ipfs://Qm… ya da ipfs://bafy…');
  if(hp&&!okHttp(hp))throw Error('Logo adresi https:// ile başlamalı.');
  msgText('Logo adresleri denetleniyor…');await prevAll(true);
  if(ip&&!S.i)throw Error('ipfs logo açılmadı; zincire yazılmadı.');
  const I=q('uLogoIpfs').value.trim(),H=q('uLogoHttp').value.trim();
  if(H&&!S.h)throw Error('https logo açılmadı; zincire yazılmadı.');
  const main=I||H;let cur=await reg.getTokenService(a);
  if(isMasterAdmin){
    if(!cur.registered){msgText('Token kayıtlı değil: kaydediliyor…');await(await reg.registerToken(a)).wait()}
    else if(!cur.active){msgText('Token pasif: yeniden etkinleştiriliyor…');await(await reg.reactivateTokenService(a)).wait()}
    cur=await reg.getTokenService(a)}
  if(cur.logoURI!==main){msgText(t('msgLogoWaiting'));const tx=await reg.updateLogo(a,main);await tx.wait();addAuditLog('Logo',a,tx.hash)}
  if(I)currentLogoIpfsCid=I;
  const w=q('uWeb').value.trim(),s=q('uSocial').value.trim(),d=q('uDocs').value.trim();
  if(o.links&&(w||s||d)&&(w!==cur.websiteURI||s!==cur.socialURI||d!==cur.documentationURI)){
    msgText(t('msgLinksWaiting'));const tx=await reg.updateOfficialLinks(a,w,s,d);await tx.wait();addAuditLog('Links',a,tx.hash)}
  if(o.meta){
    const md={address:a,chainId:56,image:I||H,logoURI:I||H,logoIpfs:I,logoHttps:H,links:{website:w,social:s,documentation:d}};
    try{const c=new ethers.Contract(a,['function name() view returns (string)','function symbol() view returns (string)','function decimals() view returns (uint8)'],provider);
      for(const k of['name','symbol','decimals'])try{md[k]=k==='decimals'?Number(await c[k]()):await c[k]()}catch(e){}}catch(e){}
    let mu='';
    try{mu=await window.uploadToBackend(new File([JSON.stringify(md,null,2)],'metadata.json',{type:'application/json'}))}
    catch(e){window.__metaErr=em(e);msgText('Metadata IPFS’e yüklenemedi (logo ve linkler yazıldı): '+em(e))}
    if(mu&&mu!==cur.metadataURI){msgText(t('msgMetadataWaiting'));const tx=await reg.updateMetadata(a,mu);await tx.wait();addAuditLog('Metadata',a,tx.hash);q('uMetadata').value=mu}}
  const v=await reg.getTokenService(a);
  if(v.logoURI!==main)throw Error('Zincirden okunan logo beklenenle aynı değil; işlemi yeniden deneyin.');
  msgText('✅ Zincire işlendi ve zincirden okunarak doğrulandı: '+main);
}
window.chainWrite=async function(o){if(busy)throw Error('Bir işlem sürüyor, bitmesini bekleyin.');busy=1;try{return await cw(o)}finally{busy=0}};

/* MetaMask: boş görünmesin diye yalnızca gerçekten açılan https adresi gönderilir (önce kutudaki https, sonra ağ geçitleri) */
window.wlAdd=async function(uri){try{
  const w=window.__v5Wallet||window.ethereum;if(!w||!account||!reg)throw Error(t('errConnectWallet'));
  if(Number(await w.request({method:'eth_chainId'}))!==56)throw Error('Önce BNB Smart Chain ağına geçin');
  const a=getAddress('token'),sv=await reg.getTokenService(a),c=[],hp=q('uLogoHttp').value.trim();
  if(okHttp(hp)&&!/github\.com\/user-attachments|private-user-images/.test(hp))c.push(hp);
  const lu=(typeof uri==='string'&&uri)||sv.logoURI||q('uLogoIpfs').value.trim();
  if(okHttp(lu))c.push(lu);else if(cidOf(lu))GWS.forEach(g=>c.push(g+cidOf(lu)));{const oc=cidOf(lu)||cidOf(hp);if(oc&&location.protocol==='https:'&&!/^(localhost|127\.)/.test(location.hostname))c.unshift(location.origin+'/logo/'+oc+'.png')}
  {const ru=window.__assetsUrl&&window.__assetsUrl(a);if(ru)c.unshift(ru)}
  c.splice(0,c.length,...c.filter(u=>/^https:\/\//i.test(u)&&!/\.svg(\?|$)/i.test(u)));
  if(!c.length)throw Error('Bu token için https PNG/JPG logo adresi yok (MetaMask ipfs:// ve SVG göstermez). Önce logoyu zincire işleyin.');
  const im=new Image();let img='';for(const u of c){if(await load(im,u)){img=u;break}}
  if(!img)throw Error('Logo hiçbir adresten açılmadı; MetaMask boş gösterirdi. Adresi kontrol edin.');
  const k=new ethers.Contract(a,['function symbol() view returns (string)','function decimals() view returns (uint8)'],provider),[sy,dc]=await Promise.all([k.symbol(),k.decimals()]);
  const ok=await w.request({method:'wallet_watchAsset',params:{type:'ERC20',options:{address:a,symbol:String(sy).slice(0,11),decimals:Number(dc),image:img}}});
  msgText(ok?'✅ MetaMask isteği gönderildi · logo: '+img+' · Token cüzdanda zaten varsa MetaMask logoyu güncellemez: tokeni kaldırıp yeniden ekleyin. Bu logo yalnızca bu cihazdaki MetaMask’ta durur; herkesin cüzdanında kalıcı görünmesi için Trust Wallet assets / CoinGecko / token listesi kaydı gerekir.':'Cüzdan isteği reddetti')
}catch(e){msgText(em(e))}};

/* teknik belge: dosya ya da klasör sürükle-bırak → IPFS → Dokümantasyon alanı */
const dd=q('docDrop'),df=q('docFile');
async function walk(en,p,out){
  if(en.isFile){await new Promise(r=>en.file(f=>{out.push({f,p:p+f.name});r()},r))}
  else if(en.isDirectory){const rd=en.createReader();let b;do{b=await new Promise(r=>rd.readEntries(r,()=>r([])));for(const x of b)await walk(x,p+en.name+'/',out)}while(b.length)}}
async function docs(list){const r=q('docRes');try{
  if(!list.length)return;list=list.map(x=>x.f?x:{f:x,p:x.webkitRelativePath||x.name});
  await window.ownerGate();
  const tot=list.reduce((s,x)=>s+x.f.size,0);if(tot>4*1048576)throw Error('Toplam boyut 4 MB’ı aşıyor ('+(tot/1048576).toFixed(1)+' MB).');
  let file;
  if(list.length===1&&!list[0].p.includes('/'))file=list[0].f;
  else{if(!window.JSZip)throw Error('Zip kütüphanesi yüklenemedi; internet bağlantısını kontrol edin.');const z=new JSZip();list.forEach(x=>z.file(x.p,x.f));
    file=new File([await z.generateAsync({type:'blob',compression:'DEFLATE'})],'teknik-belge.zip',{type:'application/zip'})}
  r.textContent='⏳ IPFS’e yükleniyor: '+file.name;
  const u=await window.uploadToBackend(file);q('uDocs').value=u;
  r.textContent='✓ '+file.name+' → '+u+' · Dokümantasyon alanına yazıldı. Zincire işlemek için “Resmi Linkleri Güncelle” ya da 5. adımdaki düğmeye basın.';
}catch(e){r.textContent='✕ '+em(e)}}
dd.onclick=()=>df.click();
dd.addEventListener('dragover',e=>{e.preventDefault();dd.style.borderColor='#6df2ff'});
dd.addEventListener('dragleave',()=>{dd.style.borderColor=''});
dd.addEventListener('drop',async e=>{e.preventDefault();dd.style.borderColor='';
  const out=[],dt=e.dataTransfer,en=[...(dt.items||[])].map(i=>i.webkitGetAsEntry&&i.webkitGetAsEntry()).filter(Boolean);
  if(en.length)for(const x of en)await walk(x,'',out);else[...dt.files].forEach(f=>out.push({f,p:f.name}));
  docs(out)});
df.onchange=()=>{docs([...df.files]);df.value=''};

/* bağlamalar: yazarken önizleme · inceleyince zincirdeki logoyu doldur · logo yüklenince adresi doldur */
['uLogoIpfs','uLogoHttp'].forEach(id=>{let tm;q(id).addEventListener('input',()=>{clearTimeout(tm);tm=setTimeout(()=>prevAll(id==='uLogoIpfs'),600)})});
async function fill(){
  const sv=await reg.getTokenService(currentToken),L=sv.logoURI||'';
  q('uLogoIpfs').value=okIpfs(L)?L:'';q('uLogoHttp').value=okHttp(L)?L:'';
  const M=sv.metadataURI;
  if(M&&!q('uLogoHttp').value){try{const u=okHttp(M)?M:(cidOf(M)?GWS[0]+cidOf(M):''),ct=new AbortController();setTimeout(()=>ct.abort(),6000);
    if(u){const j=await(await fetch(u,{signal:ct.signal})).json(),h=j.logoHttps||j.logoURI;if(okHttp(h))q('uLogoHttp').value=h}}catch(e){}}
  prevAll(true)}
const _in=window.inspect;window.inspect=async function(){await _in.apply(this,arguments);try{await fill()}catch(e){}};q('inspect').onclick=window.inspect;
const _cf=window.checkFile;window.checkFile=async function(){await _cf.apply(this,arguments);const u=q('existingLogoUri').value.trim();if(okIpfs(u)){q('uLogoIpfs').value=u;q('uLogoHttp').value='';prevAll(true)}};
q('btnLogoAddrs').onclick=async()=>{try{await window.chainWrite({meta:1})}catch(e){msgText(em(e))}};
q('btnLogoMM').onclick=()=>window.wlAdd();

/* 5. adım: tek tuşla tüm bilgiler zincire + paket + rehber */
window.__guide=(a,sv,sy,nm,https)=>{let ck=a;try{ck=ethers.getAddress(a)}catch(e){}
  const g=u=>u?(/^ipfs:/.test(u)?'https://ipfs.io/ipfs/'+u.replace(/^ipfs:\/\/(ipfs\/)?/,''):u):'-';
  return ['DAĞITIM REHBERİ · '+sy+' ('+nm+') · BNB Smart Chain (56)','Token: '+ck,'',
   'ZİNCİRDEKİ KAYIT (kayıt sözleşmesi)','  logo         : '+(sv.logoURI||'-'),'  metadata     : '+(sv.metadataURI||'-'),'  web          : '+(sv.websiteURI||'-'),'  sosyal       : '+(sv.socialURI||'-'),'  teknik belge : '+(sv.documentationURI||'-')+'  →  '+g(sv.documentationURI),'',
   'ÖNEMLİ: Bu kayıt cüzdanlara ve DEX’lere kendiliğinden yansımaz. Aşağıdaki her kanalın kendi onay süreci vardır; bu paketteki dosyalar o başvurular içindir.','',
   '1) BscScan  →  bscscan.com/tokenupdate','   Önce sözleşme kaynak kodunu doğrulayın (Verify & Publish) ve adres sahipliğini doğrulayın. Başvuruda logo-32.png ile bscscan-basvuru.txt içindeki alanları kullanın.','',
   '2) PancakeSwap ve diğer DEX token listeleri  →  tokenlist.json (Uniswap Token Lists biçimi)','   github.com/pancakeswap/token-list deposuna başvurun ya da dosyayı https adresinde yayınlayıp DEX’te “liste içe aktar” ile ekleyin.','',
   '3) Trust Wallet  →  github.com/trustwallet/assets','   blockchains/smartchain/assets/'+ck+'/ klasörüne logo-256.png dosyasını logo.png adıyla ve info.json dosyasını ekleyen bir pull request açın.','',
   '4) MetaMask  →  özel token için sayfadaki “MetaMask’ta göster” düğmesi (yalnızca o cüzdanın kendisi için). Herkese açık MetaMask token listesi MetaMask/Consensys tarafından seçilir.','',
   '5) CoinGecko / CoinMarketCap  →  kendi listeleme formları; web, sosyal, teknik belge ve logo-512.png bu paketten alınır.'].join('\n')};
const dc=q('distBtn'),card=dc.parentNode;
card.querySelector('p').textContent='Tek tuşla logo, resmi linkler ve teknik belge zincire işlenir; ardından BscScan, DEX token listeleri ve cüzdanlar için hazır dosyalar üretilir. Kayıt cüzdanlara ve DEX’lere kendiliğinden yansımaz: her platformun kendi başvuru kanalı vardır, paket o başvuruların hazır malzemesidir (dagitim-rehberi.txt adım adım anlatır).';
const ab=document.createElement('button');ab.type='button';ab.textContent='🚀 Tüm bilgileri zincire işle + paketi hazırla';ab.style.marginBottom='8px';
ab.onclick=async()=>{try{await window.chainWrite({meta:1,links:1});await dc.onclick()}catch(e){msgText(em(e));q('distOut').textContent='❌ '+em(e)}};
dc.before(ab);
})();
</script>
<script>
/* ===== v7: IPFS Üret · Paketi Zincire Ekle (yeşil tikli) · gerçekçi yıldız gökyüzü · Güvenli Çıkış ===== */
(function(){
const q=id=>document.getElementById(id),em=e=>e&&e.shortMessage?getWalletError(e):String(e&&e.message||e);
const cidOf=u=>{const m=/^ipfs:\/\/(?:ipfs\/)?([^\s?#\/]+)/.exec(u);return m?m[1]:''};
const ld=u=>new Promise(r=>{const i=new Image(),tm=setTimeout(()=>r(false),12000);i.onload=()=>{clearTimeout(tm);r(true)};i.onerror=()=>{clearTimeout(tm);r(false)};i.src=u});
const site=c=>c&&location.protocol==='https:'&&!/^(localhost|127\.)/.test(location.hostname)?location.origin+'/logo/'+c+'.png':'';
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
let lastGen='',busy=0;
/* --- IPFS Üret: seçilen logodan ipfs:// adresi üretir, kutucuğa yazar --- */
async function gen(){const R=window.__R||{},h=Object.keys(R).map(Number).sort((a,b)=>b-a);
  if(!h.length)throw Error('Önce bir logo seçin ya da kamerayla çekin.');
  msgText('IPFS adresi üretiliyor…');const u=await window.pinSize(R[512]?512:h[0]);lastGen=u;
  q('uLogoIpfs').value=u;q('existingLogoUri').value=u;const s=site(cidOf(u));q('uLogoHttp').value=s&&await ld(s)?s:'';
  q('uLogoIpfs').dispatchEvent(new Event('input'));msgText('✅ IPFS üretildi: '+u);return u}
const gb=document.createElement('button');gb.type='button';gb.style.cssText='margin-top:8px;width:auto';gb.textContent='🔗 IPFS Üret';
gb.onclick=async()=>{try{await gen()}catch(e){msgText(em(e))}};q('uLogoIpfs').after(gb);
/* --- teknik belge + html bilgi sayfası metadata'ya eklenir (metadata.json yüklenirken) --- */
const page=md=>'<!doctype html><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>'+esc(md.symbol||'Token')+'</title><body style="font-family:system-ui;background:#0b1220;color:#e8eefc;max-width:560px;margin:40px auto;padding:0 16px"><img src="'+esc(md.logoHttps||'')+'" width="96" height="96" alt="" style="border-radius:50%"><h1>'+esc(md.name||'')+' ('+esc(md.symbol||'')+')</h1><p>BNB Smart Chain · '+esc(md.address)+'</p><ul>'+['website','social','documentation'].map(k=>md.links&&md.links[k]?'<li>'+k+': '+esc(md.links[k])+'</li>':'').join('')+'</ul><p><a style="color:#6df2ff" href="https://bscscan.com/token/'+esc(md.address)+'">BscScan</a></p>';
const _u=window.uploadToBackend;
window.uploadToBackend=async function(f){if(f&&f.name==='metadata.json'){try{const md=JSON.parse(await f.text()),d=q('uDocs').value.trim();
  if(d)md.technicalDocument=d;md.infoPage=await _u(new File([page(md)],'token.html',{type:'text/html'}));md.generatedAt=new Date().toISOString();
  f=new File([JSON.stringify(md,null,2)],'metadata.json',{type:'application/json'})}catch(e){}}return _u(f)};
/* --- Paketi Zincire Ekle: tek panel, her adım yeşil tik --- */
const card=q('distBtn').parentNode,ab=card.querySelector('button:not(#distBtn)');card.querySelector('h3').textContent='5. Paketi Zincire Ekle';
q('distBtn').style.display='none';if(ab)ab.style.display='none';
const stl=document.createElement('style');stl.textContent='.pk{display:flex;gap:8px;padding:5px 0;font-size:13px;color:#e8eefc}.pk i{font-style:normal;width:20px;flex:none}.pk.ok i{color:#2bd67b}.pk.bad i{color:#ff6b6b}.pk small{color:var(--m);word-break:break-all}';document.head.append(stl);
const pb=document.createElement('button');pb.type='button';pb.textContent='🚀 Paketi Zincire Ekle';pb.style.marginBottom='8px';
const box=document.createElement('div');box.id='pkgSteps';card.querySelector('p').after(pb,box);
const ST=[['own','Sahiplik doğrulaması'],['ipfs','IPFS logo adresi'],['assets','Trust Wallet yolu (GitHub logo.png)'],['http','https logo adresi'],['doc','Teknik belge (IPFS)'],['logo','Logo zincire işlendi'],['meta','Metadata (belge · html sayfa · linkler) zincirde'],['links','Resmi bağlantılar zincirde'],['mm','MetaMask’a logoyla ekleme'],['dist','Dağıtım dosyaları hazır']];
function mk(){box.textContent='';ST.forEach(([k,n])=>{const r=document.createElement('div');r.className='pk';r.id='pk_'+k;r.innerHTML='<i>○</i><div><b>'+n+'</b> <small></small></div>';box.append(r)})}
function set(k,s,m){const r=q('pk_'+k);r.className='pk '+(s==='ok'&&/^–/.test(m||'')?'':s);r.querySelector('i').textContent={run:'⏳',ok:/^–/.test(m||'')?'–':'✅',bad:'✕'}[s];r.querySelector('small').textContent=m||''}
async function step(k,fn,soft){set(k,'run');try{const m=await fn();set(k,'ok',m||'')}catch(e){set(k,'bad',em(e));if(!soft)throw e}}
async function pkg(){if(busy)return;busy=1;mk();let sv;try{
  await step('own',async()=>{await window.ownerGate();return isMasterAdmin?'yönetici':'token sahibi doğrulandı'});
  await step('ipfs',async()=>{const R=window.__R||{},u=q('uLogoIpfs').value.trim();
    if(Object.keys(R).length&&u!==lastGen)return await gen();if(!u)throw Error('Logo seçip “IPFS Üret”e basın ya da ipfs:// adresi girin.');return u});
  await step('assets',async()=>{const r=await window.__publishAssets();return r.short},1);
  await step('http',async()=>{const c=cidOf(q('uLogoIpfs').value.trim());let h='';const own=window.__assetsRaw||site(c);
    if(own&&await ld(own))h=own;
    else{const g=q('uLogoHttp').value.trim();
      if(/^https:/.test(g)&&!/github\.com\/user-attachments|private-user-images/.test(g)&&await ld(g))h=g;
      else for(const w of['https://gateway.pinata.cloud/ipfs/','https://dweb.link/ipfs/','https://w3s.link/ipfs/','https://4everland.io/ipfs/','https://ipfs.io/ipfs/'])if(await ld(w+c)){h=w+c;break}}
    if(!h)throw Error('https logo açılmadı');q('uLogoHttp').value=h;
    return h+(h===own?'':'  ⚠ kendi alan adınızdaki /logo/ servisi açılmadı (Netlify Functions yayında mı?); yedek adres kullanıldı')});
  await step('doc',async()=>q('uDocs').value.trim()||'– belge eklenmedi (isteğe bağlı)');
  await step('logo',async()=>{await window.chainWrite({meta:1,links:1});sv=await reg.getTokenService(getAddress('token'));return sv.logoURI});
  await step('meta',async()=>{if(window.__metaErr)throw Error('Yeni metadata yüklenemedi, zincirde eski kayıt kaldı: '+window.__metaErr);if(!sv.metadataURI)throw Error('Metadata zincirde görünmüyor');return sv.metadataURI},1);
  await step('links',async()=>{const w=q('uWeb').value.trim(),s=q('uSocial').value.trim(),d=q('uDocs').value.trim();if(!(w||s||d))return '– link girilmedi';
    if(sv.websiteURI!==w||sv.socialURI!==s||sv.documentationURI!==d)throw Error('Zincirdeki linkler formdakiyle aynı değil');return [w,s,d].filter(Boolean).length+' bağlantı zincirden okunarak doğrulandı'});
  await step('mm',async()=>{const w=window.__v5Wallet||window.ethereum,a=getAddress('token'),img=(window.__assetsRaw||q('uLogoHttp').value.trim());
    if(!await ld(img))throw Error('https logo açılmadı; MetaMask boş gösterirdi');
    const k=new ethers.Contract(a,['function symbol() view returns (string)','function decimals() view returns (uint8)'],provider),[sy,dc]=await Promise.all([k.symbol(),k.decimals()]);
    if(!await w.request({method:'wallet_watchAsset',params:{type:'ERC20',options:{address:a,symbol:String(sy).slice(0,11),decimals:Number(dc),image:img}}}))throw Error('Cüzdan isteği reddedildi');
    return 'cüzdan onayladı · '+sy},1);
  await step('dist',async()=>{await q('distBtn').onclick();const n=q('distOut').querySelectorAll('button').length;if(!n)throw Error(q('distOut').textContent||'Paket üretilemedi');return n+' dosya hazır (aşağıdaki düğmeler)'});
  msgText('🎉 Paket zincire eklendi ve zincirden okunarak doğrulandı');
}catch(e){msgText(em(e))}finally{busy=0}}
pb.onclick=pkg;
/* --- gerçekçi yıldızlı gökyüzü --- */
{const st=document.createElement('style');st.textContent='.star{display:none!important}#sky{position:fixed;inset:0;width:100%;height:100%;z-index:0;pointer-events:none}';document.head.append(st);
const c=document.createElement('canvas');c.id='sky';document.body.prepend(c);const x=c.getContext('2d'),rm=matchMedia('(prefers-reduced-motion: reduce)').matches,d=Math.min(devicePixelRatio||1,2);
const col=[[155,176,255],[202,215,255],[248,247,255],[255,244,232],[255,221,180],[255,189,137]];let W,H,S=[],sh=null;
function init(){W=c.width=innerWidth*d;H=c.height=innerHeight*d;S=[];const n=Math.round(innerWidth*innerHeight/2600);
  for(let i=0;i<n;i++){const m=Math.pow(Math.random(),3.2);S.push({x:Math.random()*W,y:Math.random()*H,r:(.35+m*1.9)*d,a:.25+m*.75,c:col[Math.random()<.55?2+((Math.random()*2)|0):(Math.random()*col.length)|0],f:.4+Math.random()*1.6,p:Math.random()*6.28,z:.2+m*.8,tw:.15+Math.random()*.35})}}
function fr(t){x.clearRect(0,0,W,H);const g=x.createLinearGradient(0,H*.15,W,H*.85);g.addColorStop(0,'rgba(60,80,140,0)');g.addColorStop(.5,'rgba(90,110,170,.07)');g.addColorStop(1,'rgba(60,80,140,0)');x.fillStyle=g;x.fillRect(0,0,W,H);
  for(const s of S){const tw=rm?1:1-s.tw+s.tw*Math.sin(t/1000*s.f+s.p),X=(s.x+(rm?0:t/1000*s.z*1.2*d))%W,al=s.a*tw,rg=s.c.join(',');
    x.fillStyle='rgba('+rg+','+al.toFixed(3)+')';x.beginPath();x.arc(X,s.y,s.r,0,6.283);x.fill();
    if(s.r>1.5*d){const gr=x.createRadialGradient(X,s.y,0,X,s.y,s.r*5);gr.addColorStop(0,'rgba('+rg+','+(al*.35).toFixed(3)+')');gr.addColorStop(1,'rgba('+rg+',0)');x.fillStyle=gr;x.beginPath();x.arc(X,s.y,s.r*5,0,6.283);x.fill()}}
  if(!rm){if(!sh&&Math.random()<.0025)sh={x:Math.random()*W*.8,y:Math.random()*H*.4,vx:(9+Math.random()*7)*d,vy:(4+Math.random()*4)*d,l:0};
    if(sh){sh.x+=sh.vx;sh.y+=sh.vy;sh.l++;const gr=x.createLinearGradient(sh.x,sh.y,sh.x-sh.vx*9,sh.y-sh.vy*9);gr.addColorStop(0,'rgba(255,255,255,.9)');gr.addColorStop(1,'rgba(255,255,255,0)');x.strokeStyle=gr;x.lineWidth=1.4*d;x.beginPath();x.moveTo(sh.x,sh.y);x.lineTo(sh.x-sh.vx*9,sh.y-sh.vy*9);x.stroke();if(sh.l>40)sh=null}}
  requestAnimationFrame(fr)}
init();addEventListener('resize',init);requestAnimationFrame(fr)}
/* --- Güvenli Çıkış --- */
const KEYS=["mc_pin_jwt"],lo=document.createElement('button');lo.type='button';lo.className='alt';lo.textContent='🔒 Güvenli Çıkış';lo.style.cssText='width:auto;margin-left:8px';q('connect').after(lo);let arm=0;
lo.onclick=async()=>{if(!arm){arm=1;lo.textContent='⚠ Emin misiniz? Tekrar basın';setTimeout(()=>{arm=0;lo.textContent='🔒 Güvenli Çıkış'},5000);return}
  lo.disabled=true;lo.textContent='Çıkış yapılıyor…';
  try{const w=window.__v5Wallet||window.ethereum;if(w&&w.request)await w.request({method:'wallet_revokePermissions',params:[{eth_accounts:{}}]})}catch(e){}
  try{Object.keys(localStorage).filter(k=>KEYS.includes(k)||/^wc@2|walletconnect/i.test(k)).forEach(k=>localStorage.removeItem(k))}catch(e){}
  try{sessionStorage.clear();sessionStorage.setItem('rsm_bye','1')}catch(e){}location.reload()};
try{if(sessionStorage.getItem('rsm_bye')){sessionStorage.removeItem('rsm_bye');setTimeout(()=>msgText('🔒 Güvenli çıkış yapıldı: cüzdan izni kaldırıldı; Pinata anahtarı ve oturum verileri bu tarayıcıdan silindi.'),500)}}catch(e){}
})();
</script>
<script>
/* ===== Resim Oluşturucu (PNG + SVG, 32/256/500/512) — sayfanın içinde, ek dosya gerektirmez ===== */
(function(){
const SIZES=[32,256,500,512],$=id=>document.getElementById(id);
let items=[],urls=[],run=0;
const say=(t,bad)=>{const m=$('rcM');m.textContent=t;m.className=bad?'bad':''};
const toBlob=c=>new Promise((ok,no)=>c.toBlob(b=>b?ok(b):no(Error('PNG üretilemedi')),'image/png'));
const dataUrl=b=>new Promise((ok,no)=>{const r=new FileReader();r.onload=()=>ok(r.result);r.onerror=()=>no(Error('Dosya okunamadı'));r.readAsDataURL(b)});
const loadImg=u=>new Promise((ok,no)=>{const i=new Image();i.onload=()=>ok(i);i.onerror=()=>no(Error('Görsel çözülemedi (desteklenmeyen biçim olabilir)'));i.src=u});
function toCanvas(im){const w=im.naturalWidth,h=im.naturalHeight;if(!w||!h)throw Error('Görsel boyutu okunamadı');const c=document.createElement('canvas');c.width=w;c.height=h;c.getContext('2d').drawImage(im,0,0);return c}
/* oranı koruyarak n×n saydam kareye sığdır (büyük küçültmelerde kademeli yarıya indirme) */
function fit(src,n){
  const k=n/Math.max(src.width,src.height),tw=Math.max(1,Math.round(src.width*k)),th=Math.max(1,Math.round(src.height*k));
  let c=src;
  while(c.width/2>=tw&&c.height/2>=th){const d=document.createElement('canvas');d.width=Math.round(c.width/2);d.height=Math.round(c.height/2);const x=d.getContext('2d');x.imageSmoothingQuality='high';x.drawImage(c,0,0,d.width,d.height);c=d}
  const o=document.createElement('canvas');o.width=o.height=n;const x=o.getContext('2d');x.imageSmoothingQuality='high';
  x.drawImage(c,Math.round((n-tw)/2),Math.round((n-th)/2),tw,th);return o}
/* SVG kaynağı: gerçek vektör olarak n×n alana ölçeklenir; script/olay öznitelikleri temizlenir */
function svgFit(text,n){
  const d=new DOMParser().parseFromString(text,'image/svg+xml'),r=d.documentElement;
  if(!r||d.querySelector('parsererror')||r.localName!=='svg')throw Error('SVG okunamadı');
  if(r.namespaceURI!=='http://www.w3.org/2000/svg')throw Error('Geçerli bir SVG değil (xmlns eksik)');
  d.querySelectorAll('script,foreignObject').forEach(e=>e.remove());
  d.querySelectorAll('*').forEach(e=>[...e.attributes].forEach(a=>{if(/^on/i.test(a.name)||/^\s*javascript:/i.test(a.value))e.removeAttribute(a.name)}));
  const dim=a=>{const v=r.getAttribute(a);return v&&!/%/.test(v)?parseFloat(v):0};
  let vb=r.getAttribute('viewBox');
  if(!vb&&dim('width')>0&&dim('height')>0)vb='0 0 '+dim('width')+' '+dim('height');
  if(!vb)throw Error('SVG boyutu bulunamadı (viewBox ya da width/height gerekir)');
  r.setAttribute('viewBox',vb);r.setAttribute('width',n);r.setAttribute('height',n);r.setAttribute('preserveAspectRatio','xMidYMid meet');
  return new XMLSerializer().serializeToString(r)}
async function svgToPng(svg,n){
  const u=URL.createObjectURL(new Blob([svg],{type:'image/svg+xml'}));
  try{const im=await loadImg(u),c=document.createElement('canvas');c.width=c.height=n;c.getContext('2d').drawImage(im,0,0,n,n);return await toBlob(c)}
  finally{URL.revokeObjectURL(u)}}
/* raster kaynak: PNG, SVG kabının içine gömülür (gerçek vektör çizim değildir) */
const rasterSvg=(d,n)=>'<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="'+n+'" height="'+n+'" viewBox="0 0 '+n+' '+n+'"><image width="'+n+'" height="'+n+'" xlink:href="'+d+'"/></svg>';
/* küçük ZIP yazıcı (sıkıştırmasız); PNG zaten sıkıştırılmıştır */
const CRC=(()=>{const t=new Uint32Array(256);for(let n=0;n<256;n++){let c=n;for(let k=0;k<8;k++)c=c&1?0xEDB88320^(c>>>1):c>>>1;t[n]=c>>>0}return t})();
const crc32=u=>{let c=0xFFFFFFFF;for(let i=0;i<u.length;i++)c=CRC[(c^u[i])&255]^(c>>>8);return(c^0xFFFFFFFF)>>>0};
function zipOf(list){
  const enc=new TextEncoder(),parts=[],cen=[];let off=0;
  const t=new Date(),dd=((t.getFullYear()-1980)<<9)|((t.getMonth()+1)<<5)|t.getDate(),tt=(t.getHours()<<11)|(t.getMinutes()<<5)|(t.getSeconds()>>1);
  for(const f of list){
    const nm=enc.encode(f.name),crc=crc32(f.data),sz=f.data.length,h=new DataView(new ArrayBuffer(30));
    h.setUint32(0,0x04034b50,true);h.setUint16(4,20,true);h.setUint16(6,0x0800,true);h.setUint16(8,0,true);h.setUint16(10,tt,true);h.setUint16(12,dd,true);
    h.setUint32(14,crc,true);h.setUint32(18,sz,true);h.setUint32(22,sz,true);h.setUint16(26,nm.length,true);h.setUint16(28,0,true);
    parts.push(new Uint8Array(h.buffer),nm,f.data);
    const c=new DataView(new ArrayBuffer(46));
    c.setUint32(0,0x02014b50,true);c.setUint16(4,20,true);c.setUint16(6,20,true);c.setUint16(8,0x0800,true);c.setUint16(10,0,true);c.setUint16(12,tt,true);c.setUint16(14,dd,true);
    c.setUint32(16,crc,true);c.setUint32(20,sz,true);c.setUint32(24,sz,true);c.setUint16(28,nm.length,true);c.setUint32(42,off,true);
    cen.push(new Uint8Array(c.buffer),nm);off+=30+nm.length+sz}
  const cs=cen.reduce((s,a)=>s+a.length,0),e=new DataView(new ArrayBuffer(22));
  e.setUint32(0,0x06054b50,true);e.setUint16(8,list.length,true);e.setUint16(10,list.length,true);e.setUint32(12,cs,true);e.setUint32(16,off,true);
  return new Blob([...parts,...cen,new Uint8Array(e.buffer)],{type:'application/zip'})}
function save(blob,name){const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=name;document.body.append(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(a.href),4000)}
function show(list,info,vector){
  urls.forEach(u=>URL.revokeObjectURL(u));urls=[];items=list;$('rcOut').innerHTML='';
  list.forEach(it=>{
    const pu=URL.createObjectURL(it.png),su=URL.createObjectURL(new Blob([it.svg],{type:'image/svg+xml'})),d=document.createElement('div'),s=Math.min(it.n,88);
    urls.push(pu,su);d.className='rc-it';
    d.innerHTML='<div class="rc-pv"><img alt="" src="'+pu+'" width="'+s+'" height="'+s+'"></div><b>'+it.n+'×'+it.n+'</b><small>PNG '+(it.png.size/1024).toFixed(1)+' KB · SVG '+(it.svg.length/1024).toFixed(1)+' KB'+(it.up?'<br><span class="rc-w">⚠ kaynak küçük, büyütüldü</span>':'')+'</small><div class="rc-bt"><a href="'+pu+'" download="logo-'+it.n+'.png">⬇ PNG</a><a class="alt" href="'+su+'" download="logo-'+it.n+'.svg">⬇ SVG</a></div>';
    $('rcOut').append(d)});
  $('rcBar').hidden=false;
  $('rcNote').textContent=vector?'SVG kaynağı gerçek vektör olarak ölçeklendi.':'SVG çıktısı görseli SVG içine gömer (gerçek vektör değildir); gerçek vektör için SVG dosyası yükleyin.';
  say('Kaynak: '+info+' · '+list.length+' boyut hazır')}
async function loadBlob(b,name){
  const my=++run;say('İşleniyor…');
  try{
    const isSvg=b.type==='image/svg+xml'||/\.svg$/i.test(name||''),list=[];let info;
    if(isSvg){
      const text=await b.text();info='SVG (vektör)';
      for(const n of SIZES){const svg=svgFit(text,n);list.push({n,svg,png:await svgToPng(svg,n)})}
    }else{
      if(b.type&&!/^image\//.test(b.type))throw Error('Bu dosya bir görsel değil');
      const u=URL.createObjectURL(b);let src;
      try{src=toCanvas(await loadImg(u))}finally{URL.revokeObjectURL(u)}
      const big=Math.max(src.width,src.height);info=src.width+'×'+src.height+' px';
      for(const n of SIZES){const png=await toBlob(fit(src,n));list.push({n,png,svg:rasterSvg(await dataUrl(png),n),up:big<n})}
    }
    if(my===run)show(list,info,isSvg)
  }catch(e){if(my===run)say('Hata: '+(e.message||e),1)}}
window.__rcBlob=n=>{const it=items.find(x=>x.n===n);return it?it.png:null};
$('rcZip').onclick=async()=>{
  const p=$('rcFp').checked,s=$('rcFs').checked;
  if(!items.length)return say('Önce bir görsel yükleyin.',1);
  if(!p&&!s)return say('En az bir biçim seçin (PNG ve/veya SVG).',1);
  const enc=new TextEncoder(),list=[];
  for(const it of items){
    if(p)list.push({name:'logo-'+it.n+'.png',data:new Uint8Array(await it.png.arrayBuffer())});
    if(s)list.push({name:'logo-'+it.n+'.svg',data:enc.encode(it.svg)})}
  save(zipOf(list),'logolar.zip');say('✓ logolar.zip indirildi ('+list.length+' dosya)')};
/* 512 px PNG'yi doğrudan 2. adımdaki logo alanına aktar (sayfanın kendi 512×512 denetimi çalışır) */
$('rcUse').onclick=async()=>{
  const it=items.find(x=>x.n===512);if(!it)return say('Önce bir görsel yükleyin.',1);
  try{
    if(typeof window.checkFile!=='function')throw Error('Logo alanı hazır değil');
    await window.checkFile(new File([it.png],'logo-512.png',{type:'image/png'}));
    const d=document.getElementById('drop');if(d)d.scrollIntoView({behavior:'smooth',block:'center'});
    say('✓ 512×512 PNG, 2. adımdaki logo alanına aktarıldı.')
  }catch(e){say('Hata: '+(e.message||e),1)}};
$('rcGu').onclick=async()=>{
  const u=$('rcU').value.trim();
  if(!u)return say('Önce bir görsel adresi yapıştırın.',1);
  say('Adres yükleniyor…');
  try{
    const r=await fetch(u,{mode:'cors'});if(!r.ok)throw Error('HTTP '+r.status);
    const b=await r.blob();if(!/^image\//.test(b.type))throw Error('adres bir görsel döndürmedi');
    await loadBlob(b,u.split('?')[0])
  }catch(e){say('Bu adres tarayıcıdan okunamadı ('+(e.message||e)+'). Sunucu dışarıdan okumaya izin vermiyor olabilir: görseli kaydedip dosya olarak seçin.',1)}};
$('rcU').addEventListener('keydown',e=>{if(e.key==='Enter')$('rcGu').click()});
$('rcF').onchange=e=>{const f=e.target.files[0];if(f)loadBlob(f,f.name);e.target.value=''};
$('rcDz').addEventListener('keydown',e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();$('rcF').click()}});
/* sürükle-bırak yalnızca bu kartta çalışır (sayfadaki diğer bırakma alanlarına karışmaz) */
const card=$('rcCard');
card.addEventListener('dragover',e=>{e.preventDefault();$('rcDz').classList.add('on')});
card.addEventListener('dragleave',e=>{if(!card.contains(e.relatedTarget))$('rcDz').classList.remove('on')});
card.addEventListener('drop',e=>{e.preventDefault();$('rcDz').classList.remove('on');const f=e.dataTransfer&&e.dataTransfer.files[0];if(f)loadBlob(f,f.name)});
/* yapıştırma: yalnızca imleç bu kartın üstündeyken ya da kart odaktayken (başka alanlara adres yapıştırmayı bozmaz) */
document.addEventListener('paste',e=>{
  if(!(card.matches(':hover')||card.contains(document.activeElement)))return;
  const f=e.clipboardData&&e.clipboardData.files[0];if(f){e.preventDefault();loadBlob(f,f.name||'pano.png')}});
})();
</script>
<script>
/* ===== v8: cüzdan yetkisi (Onay / Kaldır) · kaynaklardan logo + resmi link getirme ===== */
(function(){
const q=id=>document.getElementById(id);
const esc=s=>String(s==null?'':s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const em=e=>{try{return e&&e.shortMessage?getWalletError(e):String(e&&e.message||e)}catch(_){return String(e&&e.message||e)}};
const sh=a=>a.slice(0,6)+'…'+a.slice(-4);
const yes='<b style="color:var(--ok)">EVET</b>',no='<b style="color:var(--bad)">HAYIR</b>';

/* ---------- 1) Cüzdan adresi ile manuel yetkilendirme / silme ----------
   Yetkili cüzdan = sözleşmedeki freeUser(adres) listesi (ücretsiz kullanım). Sözleşme ABI'sinde yalnızca okuma
   (freeUser) bulunduğu için yazma imzası aşağıda tanımlıdır; işlem göndermeden önce simüle edilir, sözleşme
   kabul etmezse hiçbir şey gönderilmez. Fonksiyon adı farklıysa yalnızca bu satırı değiştirmek yeter. */
const SETTERS=[['setFreeUser','ab'],['setFree','ab'],['setFreeAccess','ab'],['setFreeUserStatus','ab'],['setUserFree','ab'],['setFreeWallet','ab'],['setWhitelist','ab'],['setWhitelisted','ab'],['setAuthorized','ab'],['setFreeUsers','arr'],['addFreeUser','a+'],['removeFreeUser','a-'],['grantFreeUser','a+'],['revokeFreeUser','a-'],['addToWhitelist','a+'],['removeFromWhitelist','a-']];
const SIG={ab:'(address,bool)',a:'(address)',arr:'(address[],bool)'};
async function findSetter(w,on){
  const tried=[];
  for(const [n,k] of SETTERS){
    if((k==='a+'&&!on)||(k==='a-'&&on))continue;
    const ty=(k==='a+'||k==='a-')?'a':k,c=new ethers.Contract(reg.target,['function '+n+SIG[ty]],reg.runner),args=ty==='ab'?[w,on]:ty==='arr'?[[w],on]:[w];
    try{await c[n].staticCall(...args);return{c,name:n,args}}catch(e){tried.push(n)}}
  throw Error('Islem gonderilmedi: sozlesmede ucretsiz-kullanici yazma fonksiyonu bulunamadi ya da cagriyi kabul etmedi (denenen: '+tried.join(', ')+'). Sozlesmenin ABI veya kaynak kodunu iletin; yeni ad eklemek tek satirdir.')}
const wout=h=>{q('wlOut').innerHTML=h};
let wbusy=0;
function wal(){const v=q('approveWalletAddr').value.trim();if(!ethers.isAddress(v))throw Error('Geçerli bir cüzdan adresi girin (0x…).');return ethers.getAddress(v)}
async function wlCheck(){
  if(!reg)throw Error(t('errConnectWallet'));
  const w=wal(),tk=q('approveTokenAddr').value.trim(),L=[];let free=null;
  try{free=!!(await reg.freeUser(w))}catch(e){}
  L.push('Cüzdan <b>'+sh(w)+'</b> · yetkili (ücretsiz): '+(free==null?'okunamadı':free?yes:no));
  if(ethers.isAddress(tk)){
    let paid=null,sv=null;
    try{paid=!!(await reg.paidService(w,tk))}catch(e){}
    try{sv=await reg.getTokenService(tk)}catch(e){}
    L.push('Token <b>'+sh(ethers.getAddress(tk))+'</b> · bu cüzdanın hizmet hakkı: '+(paid==null?'okunamadı':paid?'<b style="color:var(--ok)">VAR</b>':'<b style="color:var(--bad)">YOK</b>')+(sv?' · kayıtlı: '+(sv.registered?'evet':'hayır')+' · aktif: '+(sv.active?'evet':'hayır'):''))}
  wout(L.join('<br>'));return free}
async function wlSet(on){
  if(!isMasterAdmin)throw Error(t('errNotAdmin'));
  if(!reg)throw Error(t('errConnectWallet'));
  const w=wal(),cur=!!(await reg.freeUser(w).catch(()=>false));
  if(cur===on){wout('ℹ️ <b>'+sh(w)+'</b> zaten '+(on?'yetkili':'yetkili değil')+'; işlem gerekmedi.');return}
  if(!on&&!confirm(sh(w)+' cüzdanının yetkisi silinsin mi?'))return;
  const S=await findSetter(w,on);
  msgText('MetaMask onayi bekleniyor...');wout('⏳ '+esc(S.name)+' cagriliyor, MetaMask onayi bekleniyor...');
  const tx=await S.c[S.name](...S.args);await tx.wait();
  const now=!!(await reg.freeUser(w));
  if(now!==on)throw Error(S.name+' islemi zincirde onaylandi ama freeUser('+sh(w)+') degismedi: bu fonksiyon baska bir listeyi yaziyor olabilir. Sozlesme kaynagini iletin.');
  addAuditLog('Admin',(on?'Yetkilendirildi: ':'Yetki silindi: ')+esc(w),tx.hash);
  msgText(on?'✅ Cüzdan yetkilendirildi (zincirden doğrulandı).':'✅ Cüzdan yetkisi silindi (zincirden doğrulandı).');
  await wlCheck()}
function wrap(fn,arg){return async()=>{if(wbusy)return;wbusy=1;try{await fn(arg)}catch(e){wout('❌ '+esc(em(e)));try{msgText(em(e))}catch(_){}}finally{wbusy=0}}}
q('wlCheck').onclick=wrap(wlCheck);q('wlGrant').onclick=wrap(wlSet,true);q('wlRevoke').onclick=wrap(wlSet,false);

/* ---------- 2) Kaynaklardan logo + resmi bağlantılar ----------
   Diğer platformlar bu bilgiyi nereden alıyor: DexScreener (token profili), CoinGecko (listeleme),
   Trust Wallet assets deposu (PR ile) ve MetaMask’ın kendi listesi. Hepsi tarayıcıdan, sunucusuz sorgulanır. */
const TO=ms=>{const c=new AbortController();setTimeout(()=>c.abort(),ms);return c.signal};
const jget=async u=>{const r=await fetch(u,{signal:TO(9000)});if(!r.ok)throw Error('HTTP '+r.status);return r.json()};
const probe=u=>new Promise(r=>{const i=new Image(),tm=setTimeout(()=>r(0),9000);i.onload=()=>{clearTimeout(tm);r(i.naturalWidth||1)};i.onerror=()=>{clearTimeout(tm);r(0)};i.src=u});
const https=u=>{try{return new URL(u).protocol==='https:'?String(u):''}catch(e){return ''}};
async function getSources(addr){
  const ck=ethers.getAddress(addr),lo=ck.toLowerCase();
  const jobs=[
    (async()=>{let j;try{j=await jget('https://api.dexscreener.com/tokens/v1/bsc/'+ck)}catch(e){j=await jget('https://api.dexscreener.com/latest/dex/tokens/'+ck)}
      const arr=Array.isArray(j)?j:(j&&j.pairs)||[],p=arr.find(x=>x&&x.info&&x.baseToken&&String(x.baseToken.address).toLowerCase()===lo);
      if(!p)return null;const i=p.info,s=i.socials||[],w=i.websites||[];
      const tw=s.find(x=>/^(twitter|x)$/i.test(x.type||'')),tg=s.find(x=>/telegram/i.test(x.type||'')),dc=w.find(x=>/doc|white|paper|gitbook/i.test((x.label||'')+' '+(x.url||'')));
      return{name:'DexScreener',logo:i.imageUrl,web:(w[0]||{}).url,social:(tw||tg||{}).url,docs:(dc||{}).url}})(),
    (async()=>{const j=await jget('https://api.coingecko.com/api/v3/coins/binance-smart-chain/contract/'+lo),L=j.links||{};
      return{name:'CoinGecko',logo:j.image&&(j.image.large||j.image.small),web:(L.homepage||[]).find(Boolean),
        social:L.twitter_screen_name?'https://x.com/'+L.twitter_screen_name:(L.telegram_channel_identifier?'https://t.me/'+L.telegram_channel_identifier:''),docs:L.whitepaper||''}})(),
    (async()=>{const base='https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/smartchain/assets/'+ck+'/';
      let info=null;try{info=await jget(base+'info.json')}catch(e){}
      const ok=await probe(base+'logo.png');if(!ok&&!info)return null;
      const ls=(info&&info.links)||[],f=re=>(ls.find(x=>re.test((x.name||'')+' '+(x.url||'')))||{}).url;
      return{name:'Trust Wallet',logo:ok?base+'logo.png':'',web:info&&info.website,social:f(/twitter|x\.com/i)||f(/telegram|t\.me/i),docs:f(/whitepaper|docs|gitbook/i)}})(),
    (async()=>{const u='https://static.cx.metamask.io/api/v1/tokenIcons/56/'+lo+'.png';return await probe(u)?{name:'MetaMask listesi',logo:u}:null})()
  ];
  const res=await Promise.allSettled(jobs);
  return res.filter(r=>r.status==='fulfilled'&&r.value).map(r=>{const v=r.value;return{name:v.name,logo:https(v.logo),web:https(v.web),social:https(v.social),docs:https(v.docs)}}).filter(v=>v.logo||v.web||v.social||v.docs)}
const pick=(R,k,order)=>{for(const n of order){const r=R.find(x=>x.name===n&&x[k]);if(r)return r[k]}return ''};
let SRC=[];
function render(R){
  const o=q('srcOut');SRC=R;
  if(!R.length){o.innerHTML='Bu token için kaynaklarda (DexScreener · CoinGecko · Trust Wallet · MetaMask listesi) kayıt bulunamadı. Token yeniyse ya da hiçbir listede değilse bu normaldir: logo ve linkleri kendiniz girin.';return}
  o.innerHTML=R.map((r,i)=>'<div class="src-row">'+(r.logo?'<img src="'+esc(r.logo)+'" alt="" referrerpolicy="no-referrer">':'<span class="src-no">—</span>')+
    '<div><b>'+esc(r.name)+'</b><div>'+[['web','Web'],['social','Sosyal'],['docs','Belge']].filter(([k])=>r[k]).map(([k,n])=>n+': '+esc(r[k])).join('<br>')+'</div></div>'+
    (r.logo?'<button type="button" class="alt" data-i="'+i+'">Logoyu kullan</button>':'')+'</div>').join('')}
q('srcOut').addEventListener('click',e=>{const b=e.target.closest('button[data-i]');if(!b)return;const r=SRC[+b.dataset.i];if(!r||!r.logo)return;
  q('uLogoHttp').value=r.logo;q('uLogoHttp').dispatchEvent(new Event('input'));msgText('Logo adresi https alanına yazıldı: '+r.name+'. Zincire işlemeden önce önizlemede açıldığını görün.')});
let sbusy=0;
async function srcRun(addr,auto){
  if(sbusy)return;sbusy=1;
  try{
    if(!auto){q('srcOut').textContent='⏳ Kaynaklar sorgulanıyor…';msgText('Kaynaklar sorgulanıyor…')}
    const R=await getSources(addr);
    if(q('token').value.trim().toLowerCase()!==String(addr).toLowerCase())return;
    render(R);if(!R.length){if(!auto)msgText('Kaynaklarda kayıt bulunamadı.');return}
    const done=[],setIf=(id,v,n)=>{if(v&&!q(id).value.trim()){q(id).value=v;done.push(n);return true}return false};
    if(!q('uLogoIpfs').value.trim()&&setIf('uLogoHttp',pick(R,'logo',['Trust Wallet','CoinGecko','DexScreener','MetaMask listesi']),'logo'))q('uLogoHttp').dispatchEvent(new Event('input'));
    setIf('uWeb',pick(R,'web',['CoinGecko','DexScreener','Trust Wallet']),'web sitesi');
    setIf('uSocial',pick(R,'social',['CoinGecko','DexScreener','Trust Wallet']),'sosyal medya');
    setIf('uDocs',pick(R,'docs',['CoinGecko','DexScreener','Trust Wallet']),'belge');
    if(!auto||done.length)msgText(done.length?'✅ Boş alanlar kaynaklardan dolduruldu: '+done.join(', ')+'. Zincire yazmak için “Logoyu zincire işle” / “Resmi Linkleri Güncelle”ye basın (zincirdeki mevcut değerlerin üzerine yazılmaz).':'Kaynaklar bulundu; alanlar zaten dolu olduğu için değiştirilmedi.');
  }catch(e){if(!auto)msgText(em(e));q('srcOut').textContent=auto?'':'❌ '+em(e)}
  finally{sbusy=0}}
q('btnSrc').onclick=()=>{try{srcRun(getAddress('token'),false)}catch(e){msgText(em(e))}};
/* token incelenince kaynaklar sessizce taranır; yalnızca boş alanlar doldurulur */
const _in=window.inspect;
window.inspect=async function(){await _in.apply(this,arguments);try{if(currentToken)srcRun(currentToken,true).catch(()=>{})}catch(e){}};
q('inspect').onclick=window.inspect;
})();
</script>
<script>
/* ===== v10: GitHub (Trust Wallet yolu) yayını · sözleşme teşhisi ve yetki planı · Onayla/Kaldır ===== */
(function(){
const q=id=>document.getElementById(id);
const esc=s=>String(s==null?'':s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const em=e=>{try{return e&&e.shortMessage?getWalletError(e):String(e&&e.message||e)}catch(_){return String(e&&e.message||e)}};
const why=e=>String((e&&e.revert&&e.revert.name?e.revert.name+' · ':'')+((e&&(e.reason||e.shortMessage||(e.info&&e.info.error&&e.info.error.message)||e.message))||e)).slice(0,200);
const sh=a=>a.slice(0,6)+'…'+a.slice(-4);
const yes='<b style="color:var(--ok)">EVET</b>',no='<b style="color:var(--bad)">HAYIR</b>';
const TO=ms=>{const c=new AbortController();setTimeout(()=>c.abort(),ms);return c.signal};
const probe=u=>new Promise(r=>{const i=new Image(),tm=setTimeout(()=>r(0),9000);i.onload=()=>{clearTimeout(tm);r(i.naturalWidth||1)};i.onerror=()=>{clearTimeout(tm);r(0)};i.src=u+(u.includes('?')?'&':'?')+'_='+Date.now()});
const wout=h=>{q('wlOut').innerHTML=h};

/* ---------- 1) GitHub'a yayınla: Trust Wallet yolu (MetaMask ve diğer cüzdanların okuduğu kalıcı https logo) ---------- */
const ASSETS_REPO=window.ASSETS_REPO||'risasi-hup/assets';
window.__assetsUrl=a=>'https://raw.githubusercontent.com/'+ASSETS_REPO+'/HEAD/blockchains/smartchain/assets/'+ethers.getAddress(a)+'/logo.png';
async function png256(){
  const R=window.__R||{};let b=R[256];
  if(!b){
    const s=R[512]||R[500]||(window.__rcBlob&&(window.__rcBlob(512)||window.__rcBlob(500)||window.__rcBlob(256)));
    if(!s)throw Error('Önce 2. adımda logo seçin ya da Resim Oluşturucu’da “512 px’i logo yap”a basın.');
    const bm=await createImageBitmap(s),c=document.createElement('canvas');c.width=c.height=256;
    const x=c.getContext('2d'),k=256/Math.max(bm.width,bm.height),w=Math.max(1,Math.round(bm.width*k)),h=Math.max(1,Math.round(bm.height*k));
    x.imageSmoothingQuality='high';x.drawImage(bm,Math.round((256-w)/2),Math.round((256-h)/2),w,h);
    b=await new Promise((ok,no)=>c.toBlob(v=>v?ok(v):no(Error('PNG üretilemedi')),'image/png'))}
  return b}
let asig=null;
window.__publishAssets=async function(o){o=o||{};
  if(!signer)throw Error(t('errConnectWallet'));
  const tok=getAddress('token'),blob=await png256(),u8=new Uint8Array(await blob.arrayBuffer());let bin='';
  for(let i=0;i<u8.length;i+=32768)bin+=String.fromCharCode.apply(null,u8.subarray(i,i+32768));
  const now=Date.now();
  if(!asig||now-asig.ts>8*60*1000){const msg='RSM-ASSETS '+now;asig={ts:now,msg,sig:await signer.signMessage(msg)}}
  let r;try{r=await fetch('/.netlify/functions/assets',{method:'POST',headers:{'content-type':'application/json'},body:JSON.stringify({token:tok,logo:btoa(bin),msg:asig.msg,sig:asig.sig})})}
  catch(e){throw Error('Yayın servisine ulaşılamadı')}
  const j=await r.json().catch(()=>({}));
  if(!r.ok||!j.raw)throw Error(r.status===404?'GitHub yayın servisi yok: netlify/functions/assets.js dosyasını ekleyip siteyi functions klasörüyle birlikte yeniden yayınlayın.':(j.error||('Yayın servisi hatası '+r.status)));
  let live=0;for(let i=0;i<6&&!live;i++){live=await probe(j.raw);if(!live)await new Promise(s=>setTimeout(s,3000))}
  window.__assetsRaw=live?j.raw:'';
  const ch=j.changed||{},what=(ch.logo||ch.info||ch.tokenlist)?'yeni dosyalar yazıldı':'dosyalar zaten güncel';
  if(live){const cur=q('uLogoHttp').value.trim();if(cur!==j.raw){q('uLogoHttp').value=j.raw;q('uLogoHttp').dispatchEvent(new Event('input'))}}
  return{raw:j.raw,cdn:j.cdn,live:!!live,repo:j.repo,short:(live?'açıldı · ':'yazıldı ama henüz açılmıyor (birkaç dakika sürebilir) · ')+what+' · '+j.raw}};
q('btnAssets').onclick=async()=>{const o=q('assetsOut');o.textContent='⏳ İmza istenecek, ardından GitHub’a yazılıyor…';
  try{const r=await window.__publishAssets();
    o.innerHTML='✅ '+esc(r.short)+'<br>CDN: '+esc(r.cdn)+'<br>Trust Wallet’a başvuru için bu dosyalar depodaki <b>blockchains/smartchain/assets/…</b> klasöründe hazır; MetaMask’ta “tokeni kaldırıp yeniden ekleyin” (MetaMask’ın tokeni listeye alması kendi tarafında zaman alabilir).';
    msgText(r.live?'✅ Logo GitHub’da yayında ve https alanına yazıldı.':'⚠️ Dosyalar yazıldı; adres henüz açılmıyor, biraz sonra tekrar deneyin.')
  }catch(e){o.textContent='❌ '+em(e);msgText(em(e))}};

/* ---------- 2) Sözleşme teşhisi: bytecode içindeki fonksiyon seçicilerini okur (kaynak kod gerekmez) ---------- */
let SCAN=null;
async function scanFns(force){
  if(!reg)throw Error(t('errConnectWallet'));
  const key=String(reg.target).toLowerCase();if(SCAN&&SCAN.key===key&&!force)return SCAN;
  const code=String(await provider.getCode(reg.target)).toLowerCase().replace(/^0x/,'');
  const sels=new Set(),re=/80(?:63)([0-9a-f]{8})14(?:60[0-9a-f]{2}|61[0-9a-f]{4}|62[0-9a-f]{6})57/g;let m;
  while((m=re.exec(code))){if(m.index%2===0)sels.add('0x'+m[1])}
  const has=sig=>sels.has(ethers.id(sig).slice(0,10));
  SCAN={key,sels,has,size:code.length/2,reliable:has('getTokenService(address)')&&has('servicePriceUsdt()')};return SCAN}
async function lookupNames(list){
  if(!list.length)return{};
  try{const r=await fetch('https://api.openchain.xyz/signature-database/v1/lookup?function='+list.join(',')+'&filter=true',{signal:TO(9000)});
    const j=await r.json(),f=(j&&j.result&&j.result.function)||{},o={};list.forEach(s=>{const a=f[s];if(a&&a.length)o[s]=a[0].name});return o}catch(e){return{}}}
const KNOWN=['owner()','servicePriceUsdt()','freeUser(address)','paidService(address,address)','payForTokenService(address)','cancelMyServiceRight(address)','registerToken(address)','reactivateTokenService(address)','updateLogo(address,string)','updateMetadata(address,string)','updateOfficialLinks(address,string,string,string)','getTokenService(address)','setServicePriceUsdt(uint256)'];
async function diag(){
  const S=await scanFns(true),known=new Set(KNOWN.map(s=>ethers.id(s).slice(0,10)));
  const L=['<b>Kayıt sözleşmesi</b> '+sh(String(reg.target))+' · '+S.size+' bayt · '+S.sels.size+' fonksiyon seçicisi'+(S.reliable?'':' · <span style="color:#f1c40f">⚠ temel fonksiyonlar bulunamadı (proxy olabilir): denetim kapalı, her işlem simülasyonla denenir</span>')];
  L.push('Sayfanın kullandığı fonksiyonlar: '+KNOWN.map(s=>(S.has(s)?'✅ ':'❌ ')+esc(s)).join(' · '));
  const extra=[...S.sels].filter(x=>!known.has(x));
  if(extra.length){const nm=await lookupNames(extra);L.push('<b>Sayfanın bilmediği fonksiyonlar</b> ('+extra.length+'): '+extra.map(x=>esc(nm[x]||x)).join(' · '))}
  else L.push('Sayfanın bilmediği ek fonksiyon yok: sözleşmede cüzdan yetkisini yazan bir fonksiyon bulunmuyor olabilir.');
  window.__wlReport=L.join('\n').replace(/<[^>]+>/g,'');wout(L.join('<br>'));return S}

/* ---------- 3) Yetki planları: yalnızca sözleşmede var olan ve simülasyonu geçen fonksiyon çalıştırılır ---------- */
const FREE=[{on:'setFreeUser(address,bool)'},{on:'setFree(address,bool)'},{on:'setFreeAccess(address,bool)'},{on:'setFreeUserStatus(address,bool)'},{on:'setUserFree(address,bool)'},{on:'setFreeWallet(address,bool)'},{on:'setFreeUsers(address[],bool)'},{on:'setWhitelist(address,bool)'},{on:'setWhitelisted(address,bool)'},{on:'setAuthorized(address,bool)'},{on:'setExempt(address,bool)'},
  {add:'addFreeUser(address)',rem:'removeFreeUser(address)'},{add:'grantFreeUser(address)',rem:'revokeFreeUser(address)'},{add:'addToWhitelist(address)',rem:'removeFromWhitelist(address)'}];
const TOK=[{on:'setPaidService(address,address,bool)'},{on:'setServiceRight(address,address,bool)'},{on:'setTokenService(address,address,bool)'},{add:'grantService(address,address)',rem:'revokeService(address,address)'},{add:'grantServiceRight(address,address)',rem:'revokeServiceRight(address,address)'},{add:'grantTokenService(address,address)',rem:'revokeTokenService(address,address)'}];
const partsOf=sig=>sig.slice(sig.indexOf('(')+1,sig.lastIndexOf(')')).split(',').filter(Boolean);
function argsFor(sig,w,tok,val){let i=0;const ad=[w,tok];
  return partsOf(sig).map(ty=>{
    if(ty==='address'||ty==='address[]'){const v=ad[i++];if(!v)throw Error('Bu fonksiyon token adresini de ister: token alanını doldurun.');return ty==='address'?v:[v]}
    if(ty==='bool')return val;if(ty==='bool[]')return[val];if(/^uint/.test(ty))return val?1:0;throw Error('Desteklenmeyen parametre türü: '+ty)})}
const frag=sig=>{const n=sig.slice(0,sig.indexOf('('));return{n,f:'function '+n+'('+partsOf(sig).map((t,i)=>t+' a'+i).join(', ')+')'}};
async function simulate(sig,args){const {n,f}=frag(sig),c=new ethers.Contract(reg.target,[f],reg.runner);await c.getFunction(n).staticCall(...args)}
function plans(S,hasTok,man){
  const out=[];
  if(man.on||man.off){const a=man.on||man.off,r=man.off||man.on;out.push({on:a,off:r,tok:/address.*address/.test(a)})}
  const pick=(P,tok)=>P.forEach(p=>{const a=p.on||p.add,r=p.on||p.rem;if(!S.reliable||(S.has(a)&&S.has(r)))out.push({on:a,off:r,tok})});
  if(hasTok)pick(TOK,true);pick(FREE,false);return out}
function wal(){const v=q('approveWalletAddr').value.trim();if(!ethers.isAddress(v))throw Error('Geçerli bir cüzdan adresi girin (0x…).');return ethers.getAddress(v)}
async function wlCheck(){
  if(!reg)throw Error(t('errConnectWallet'));
  const w=wal(),tk=q('approveTokenAddr').value.trim(),L=[];let free=null;
  try{free=!!(await reg.freeUser(w))}catch(e){}
  L.push('Cüzdan <b>'+sh(w)+'</b> · yetkili (ücretsiz): '+(free==null?'okunamadı':free?yes:no));
  if(ethers.isAddress(tk)){let paid=null,sv=null;
    try{paid=!!(await reg.paidService(w,tk))}catch(e){}
    try{sv=await reg.getTokenService(tk)}catch(e){}
    L.push('Token <b>'+sh(ethers.getAddress(tk))+'</b> · bu cüzdanın hizmet hakkı: '+(paid==null?'okunamadı':paid?'<b style="color:var(--ok)">VAR</b>':'<b style="color:var(--bad)">YOK</b>')+(sv?' · kayıtlı: '+(sv.registered?'evet':'hayır')+' · aktif: '+(sv.active?'evet':'hayır'):''))}
  wout(L.join('<br>'))}
async function wlSet(on){
  if(!isMasterAdmin)throw Error(t('errNotAdmin'));
  if(!reg)throw Error(t('errConnectWallet'));
  const w=wal(),tk=q('approveTokenAddr').value.trim(),hasTok=ethers.isAddress(tk),tkc=hasTok?ethers.getAddress(tk):'';
  const S=await scanFns(),P=plans(S,hasTok,{on:q('wlSigOn').value.trim(),off:q('wlSigOff').value.trim()});
  if(!P.length)throw Error('Sözleşmede bilinen bir yetki fonksiyonu bulunamadı. “🧪 Sözleşme teşhisi”ne basın: gerçek fonksiyon adlarını listeler; adı “Gelişmiş” alanına yazabilirsiniz.');
  if(!on&&!confirm(sh(w)+' cüzdanının yetkisi silinsin mi?'))return;
  const errs=[];let used=null;
  for(const p of P){const sig=on?p.on:p.off;
    try{const args=argsFor(sig,w,p.tok?tkc:'',on);await simulate(sig,args);used={p,sig,args};break}catch(e){errs.push(sig.split('(')[0]+' → '+why(e))}}
  if(!used)throw Error('İşlem gönderilmedi: hiçbir yetki fonksiyonu simülasyonu geçemedi ('+errs.slice(0,3).join(' | ')+(errs.length>3?' …':'')+'). “🧪 Sözleşme teşhisi” ile gerçek fonksiyon adını bulun.');
  wout('⏳ <b>'+esc(used.sig)+'</b> '+(used.p.tok?'(bu cüzdan + bu token)':'(cüzdan geneli)')+' çağrılıyor… MetaMask’tan onay verin.');msgText('⏳ MetaMask’tan onay verin…');
  const {n,f}=frag(used.sig),tx=await new ethers.Contract(reg.target,[f],reg.runner).getFunction(n)(...used.args);await tx.wait();
  let ok=null;try{ok=used.p.tok?!!(await reg.paidService(w,tkc)):!!(await reg.freeUser(w))}catch(e){}
  addAuditLog('Admin',(on?'Yetkilendirildi: ':'Yetki silindi: ')+w+' · '+used.sig.split('(')[0],tx.hash);
  if(ok===on){msgText(on?'✅ Cüzdan yetkilendirildi (zincirden doğrulandı).':'✅ Cüzdan yetkisi silindi (zincirden doğrulandı).');await wlCheck()}
  else{wout('⚠️ İşlem onaylandı (<b>'+esc(used.sig)+'</b>) ama zincirden okunan durum değişmedi: bu fonksiyon “'+(used.p.tok?'paidService':'freeUser')+'” değerini etkilemiyor olabilir. “🧪 Sözleşme teşhisi” çıktısını iletin.');msgText('⚠️ İşlem onaylandı ama durum değişmedi.')}}
let wbusy=0;
const wrap=(fn,arg)=>async()=>{if(wbusy)return;wbusy=1;try{await fn(arg)}catch(e){wout('❌ '+esc(em(e)));try{msgText(em(e))}catch(_){}}finally{wbusy=0}};
q('wlCheck').onclick=wrap(wlCheck);q('wlGrant').onclick=wrap(wlSet,true);q('wlRevoke').onclick=wrap(wlSet,false);
q('wlDiag').onclick=wrap(async()=>{wout('⏳ Sözleşme taranıyor…');await diag()});
q('wlCopy').onclick=async()=>{const b=q('wlCopy');try{await navigator.clipboard.writeText(window.__wlReport||'');b.textContent='✓ Kopyalandı'}catch(e){b.textContent='Kopyalanamadı'}setTimeout(()=>b.textContent='📋 Raporu kopyala',2000)};

/* ---------- 4) Token Onayla (Aktif) / Kaldır (Pasif): yönetici fonksiyonları önce, yedekler sonra; hepsi önce simüle edilir ---------- */
window.adminSetTokenActive=async function(makeActive){
  try{
    if(!isMasterAdmin)throw Error(t('errNotAdmin'));
    if(!reg)throw Error(t('errConnectWallet'));
    const tk=q('approveTokenAddr').value.trim();if(!ethers.isAddress(tk))throw Error(t('errInvalidAddress'));
    const tkc=ethers.getAddress(tk);msgText(t('msgAdminApproveWaiting'));
    const svc=await reg.getTokenService(tkc),S=await scanFns();let cands;
    if(makeActive){
      if(svc.registered&&svc.active){msgText('ℹ️ Token zaten kayıtlı ve aktif.');return}
      cands=svc.registered?['reactivateTokenService(address)','payForTokenService(address)']:['registerToken(address)','payForTokenService(address)']}
    else cands=['deactivateTokenService(address)','disableTokenService(address)','deactivateToken(address)','removeToken(address)','unregisterToken(address)','cancelMyServiceRight(address)'];
    const errs=[];let used=null;
    for(const sig of cands){if(S.reliable&&!S.has(sig))continue;try{await simulate(sig,[tkc]);used=sig;break}catch(e){errs.push(sig.split('(')[0]+' → '+why(e))}}
    if(!used)throw Error('İşlem gönderilmedi: '+(errs.length?errs.slice(0,3).join(' | '):'sözleşmede uygun fonksiyon yok')+'. “🧪 Sözleşme teşhisi” ile gerçek fonksiyon adlarına bakın.');
    const {n,f}=frag(used),tx=await new ethers.Contract(reg.target,[f],reg.runner).getFunction(n)(tkc);
    msgText('⏳ '+n+' · işlem bekleniyor…');await tx.wait();
    addAuditLog('Approve',tkc+' · '+n,tx.hash);
    const a=await reg.getTokenService(tkc),st=' · kayıtlı '+(a.registered?'evet':'hayır')+' · aktif '+(a.active?'evet':'hayır');
    msgText(makeActive?(a.registered&&a.active?'✅ Token kayıtlı ve aktif (zincirden doğrulandı).':'⚠️ İşlem onaylandı ama token hâlâ aktif görünmüyor'+st):'✅ '+n+' onaylandı'+st);
  }catch(e){msgText(em(e))}};
})();
</script>
</body>
</html>
