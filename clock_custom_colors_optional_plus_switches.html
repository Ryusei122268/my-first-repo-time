<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
  <title>横向き時計（配色＋秒/和暦/年非表示スイッチ）</title>
  <style>
    :root{
      --bg:#000000;   /* 背景色（初期値：黒） */
      --fg:#ffffff;   /* 時刻・曜日の色（初期値：白） */
      --muted:#b9bdc7;/* 日付の色（控えめ） */
      --rail:#0e0f14; /* 広告レール背景 */
      --rail-border: rgba(255,255,255,.12);
    }
    html, body {
      margin:0; height:100%;
      background:var(--bg); color:var(--fg);
      font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,"Hiragino Kaku Gothic ProN","Meiryo","Noto Sans JP",sans-serif;
      overflow:hidden;
    }
    .app{ display:flex; flex-direction:column; height:100%; width:100%; }
    #clock{ flex:1; display:flex; flex-direction:column; justify-content:center; align-items:center; padding:0 2vw; text-align:center;}
    #time{ font-weight:800; letter-spacing:.02em; line-height:1; font-variant-numeric:tabular-nums; font-size:10vw; color:var(--fg); }
    #date{ font-weight:600; color:var(--muted); font-size:5vw; margin-top:.6em; }
    @media (min-width:1025px){ #time{ font-size:6vw; } #date{ font-size:3vw; } }
    #adRail{ background:var(--rail); border-top:1px solid var(--rail-border); min-height:56px; display:flex; align-items:center; justify-content:center; padding:6px 8px; }
    /* 設定ボタン（任意で使える。触らなければ色は変わらない） */
    #gear{ position:fixed; right:12px; top:12px; z-index:10000; background:rgba(255,255,255,.08); border:1px solid rgba(255,255,255,.2); color:var(--fg);
      border-radius:999px; padding:8px 12px; cursor:pointer; backdrop-filter: blur(6px); }
    #panel{ position:fixed; right:12px; top:54px; z-index:10000; display:none; background:rgba(20,24,38,.98); color:#e9edf6;
      border:1px solid rgba(255,255,255,.15); border-radius:12px; padding:12px; width:300px; }
    #panel.show{ display:block; }
    .row{ display:flex; align-items:center; justify-content:space-between; gap:10px; margin:8px 0; }
    .row label{ font-size:14px; }
    input[type="color"]{ width:48px; height:28px; border:none; background:transparent; padding:0; }
    .btn{ width:100%; padding:8px; border:none; border-radius:8px; cursor:pointer; margin-top:8px; }
    .btn.reset{ background:#ff5f57; color:#fff; }
    .btn.close{ background:#4da3ff; color:#fff; }
    .switchGroup{ display:flex; flex-direction:column; gap:8px; font-size:14px; }
    .switchGroup label{ display:flex; align-items:center; justify-content:space-between; gap:10px; }
    #fallbackBanner{ display:none; width:100%; max-width:960px; height:56px; background:linear-gradient(135deg,#1a2236,#0f1526);
      border:1px dashed rgba(255,255,255,.25); border-radius:8px; color:#cdd3e0; font-size:14px; align-items:center; justify-content:center; text-decoration:none; }
    #noteLocal{ position:fixed; left:8px; bottom:64px; color:#bbb; font-size:12px; opacity:.7; pointer-events:none; }
  </style>

  <!-- AdSense ローダ（※IDは本物に置き換えてください。ローカルfile://では表示されません） -->
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>
</head>
<body>
  <!-- 任意の配色設定（触らなければ何も変わらない） -->
  <button id="gear" title="配色・表示設定（任意）">🎨 設定</button>
  <div id="panel" role="dialog" aria-label="配色・表示設定（任意）">
    <div class="row"><label>背景</label><input type="color" id="bgPicker" value="#000000"></div>
    <div class="row"><label>時間・曜日</label><input type="color" id="fgPicker" value="#ffffff"></div>
    <div class="row"><label>日付（控えめ）</label><input type="color" id="mutedPicker" value="#b9bdc7"></div>

    <div class="switchGroup">
      <label>秒を隠す <input type="checkbox" id="hideSec"></label>
      <label>年を和暦（令和など）で表示 <input type="checkbox" id="useWareki"></label>
      <label>年を表示しない <input type="checkbox" id="hideYear"></label>
    </div>

    <button class="btn reset" id="resetBtn">デフォルトに戻す</button>
    <button class="btn close" id="closeBtn">閉じる</button>
  </div>

  <div class="app">
    <div id="clock">
      <div id="time">--:--:--</div>
      <div id="date">----年--月--日(---)</div>
    </div>
    <div id="adRail">
      <!-- AdSense枠（IDは置き換える） -->
      <ins class="adsbygoogle" style="display:block"
           data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
           data-ad-slot="1234567890"
           data-ad-format="auto"
           data-full-width-responsive="true"></ins>
      <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
      <!-- no-fill時のフォールバック -->
      <a id="fallbackBanner" href="#" target="_blank" rel="noopener">広告が表示されない場合の告知枠（サンプル）</a>
    </div>
  </div>

  <div id="noteLocal">* Adsは file:// では表示されません。必ず https で公開してテストしてください。</div>

  <script>
    // ==== 時計 ====
    function pad2(n){ return String(n).padStart(2,'0'); }
    function weekdayJa(d){ return ['日','月','火','水','木','金','土'][d.getDay()]; }

    // 和暦（令和/平成/昭和/大正）を求める
    function toWareki(date){
      const eras = [
        {name:'令和', start:new Date(2019,4-1,1)},          // 2019-05-01
        {name:'平成', start:new Date(1989,0,8)},            // 1989-01-08
        {name:'昭和', start:new Date(1926,11,25)},          // 1926-12-25
        {name:'大正', start:new Date(1912,6,30)},           // 1912-07-30
      ];
      for(const era of eras){
        if(date >= era.start){
          const g = date.getFullYear();
          const y = g - era.start.getFullYear() + (date.getMonth() > era.start.getMonth() || (date.getMonth()===era.start.getMonth() && date.getDate()>=era.start.getDate()) ? 0 : -1) + 1;
          const yearStr = (y===1 ? '元' : String(y));
          return era.name + yearStr + '年';
        }
      }
      // それ以前は西暦
      return date.getFullYear() + '年';
    }

    function formatDate(now, opts){
      const m = pad2(now.getMonth()+1);
      const d = pad2(now.getDate());
      const w = weekdayJa(now);
      if(opts.hideYear){
        return m + '月' + d + '日(' + w + ')';
      }
      const yearPart = opts.useWareki ? toWareki(now) : now.getFullYear() + '年';
      return yearPart + m + '月' + d + '日(' + w + ')';
    }

    function getOpts(){
      return {
        hideSec: document.getElementById('hideSec').checked,
        useWareki: document.getElementById('useWareki').checked,
        hideYear: document.getElementById('hideYear').checked,
      };
    }

    function updateClock(){
      const now = new Date();
      const o = getOpts();
      const hh = pad2(now.getHours());
      const mm = pad2(now.getMinutes());
      const ss = pad2(now.getSeconds());
      document.getElementById('time').textContent = o.hideSec ? (hh + ':' + mm) : (hh + ':' + mm + ':' + ss);
      document.getElementById('date').textContent = formatDate(now, o);
    }
    setInterval(updateClock, 250); updateClock();

    // ==== デバイス最適化 ====
    function adjustForDevice(){
      const isMobile = /Mobi|Android|iPhone|iPad|iPod/i.test(navigator.userAgent);
      if(isMobile){
        document.getElementById('time').style.fontSize = '10vw';
        document.getElementById('date').style.fontSize = '5vw';
      } else {
        document.getElementById('time').style.fontSize = 'min(14vh, 220px)';
        document.getElementById('date').style.fontSize = 'min(5.5vh, 64px)';
      }
    }
    adjustForDevice();
    addEventListener('resize', adjustForDevice);

    // ==== 配色・表示設定の保存 ====
    const root = document.documentElement;
    const STORE_KEY = 'clock.theme.plus';
    function applyTheme({bg, fg, muted}){
      if(bg){ root.style.setProperty('--bg', bg); }
      if(fg){ root.style.setProperty('--fg', fg); document.getElementById('time').style.color = fg; }
      if(muted){ root.style.setProperty('--muted', muted); document.getElementById('date').style.color = muted; }
      // 背景の明るさでレールの境界色を調整
      const isLight = bg ? isColorLight(bg) : false;
      root.style.setProperty('--rail-border', isLight ? 'rgba(0,0,0,.15)' : 'rgba(255,255,255,.12)');
    }
    function saveSettings(){
      const theme = { bg: bgPicker.value, fg: fgPicker.value, muted: mutedPicker.value };
      const toggles = getOpts();
      const payload = Object.assign({}, theme, toggles);
      try{ localStorage.setItem(STORE_KEY, JSON.stringify(payload)); }catch(e){}
    }
    function loadSettings(){
      try{ return JSON.parse(localStorage.getItem(STORE_KEY)) || null; }catch(e){ return null; }
    }
    function isColorLight(hex){
      if(!hex || hex.length < 7) return false;
      const r = parseInt(hex.substr(1,2),16);
      const g = parseInt(hex.substr(3,2),16);
      const b = parseInt(hex.substr(5,2),16);
      const y = 0.2126*r + 0.7152*g + 0.0722*b;
      return y > 180;
    }

    const bgPicker = document.getElementById('bgPicker');
    const fgPicker = document.getElementById('fgPicker');
    const mutedPicker = document.getElementById('mutedPicker');
    const hideSec = document.getElementById('hideSec');
    const useWareki = document.getElementById('useWareki');
    const hideYear = document.getElementById('hideYear');

    const saved = loadSettings();
    if(saved){
      applyTheme(saved);
      bgPicker.value = saved.bg || bgPicker.value;
      fgPicker.value = saved.fg || fgPicker.value;
      mutedPicker.value = saved.muted || mutedPicker.value;
      hideSec.checked = !!saved.hideSec;
      useWareki.checked = !!saved.useWareki;
      hideYear.checked = !!saved.hideYear;
      updateClock();
    }

    function onChangeAll(){
      applyTheme({ bg:bgPicker.value, fg:fgPicker.value, muted:mutedPicker.value });
      saveSettings();
      updateClock();
    }
    bgPicker.addEventListener('input', onChangeAll);
    fgPicker.addEventListener('input', onChangeAll);
    mutedPicker.addEventListener('input', onChangeAll);
    hideSec.addEventListener('change', onChangeAll);
    useWareki.addEventListener('change', onChangeAll);
    hideYear.addEventListener('change', onChangeAll);

    // ==== パネル開閉 ====
    const gear = document.getElementById('gear');
    const panel = document.getElementById('panel');
    gear.addEventListener('click', ()=> panel.classList.toggle('show'));
    document.getElementById('closeBtn').addEventListener('click', ()=> panel.classList.remove('show'));
    document.addEventListener('click', (e)=>{
      if(panel.classList.contains('show') && !panel.contains(e.target) && e.target!==gear){ panel.classList.remove('show'); }
    });

    // ==== リセット ====
    document.getElementById('resetBtn').addEventListener('click', ()=>{
      const theme = { bg:'#000000', fg:'#ffffff', muted:'#b9bdc7' };
      applyTheme(theme);
      bgPicker.value = theme.bg; fgPicker.value = theme.fg; mutedPicker.value = theme.muted;
      hideSec.checked = false; useWareki.checked = false; hideYear.checked = false;
      saveSettings(); updateClock();
    });

    // ==== Ad no-fill フォールバック ====
    setTimeout(()=>{
      try{
        const ins = document.querySelector('ins.adsbygoogle');
        const fb = document.getElementById('fallbackBanner');
        if(ins && fb && ins.offsetHeight === 0){ fb.style.display = 'flex'; }
      }catch(e){}
    }, 3000);

    if(location.protocol === 'file:'){
      console.warn('AdSenseは file:// では表示されません。httpsで公開して確認してください。');
    }
  </script>
</body>
</html>
