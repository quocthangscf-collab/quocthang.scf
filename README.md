<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Báo cáo kho cuối ngày</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/be-vietnam-pro@5/400.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/be-vietnam-pro@5/600.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/be-vietnam-pro@5/800.css">
<style>
  :root{
    --ink:#0f1b2d; --muted:#6b7a90; --line:#e3e8f0; --bg:#eef2f7;
    --navy:#0b2545; --blue:#1f6feb; --green:#12a150; --orange:#e8590c;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  body{font-family:"Be Vietnam Pro",system-ui,-apple-system,"Segoe UI",sans-serif;background:var(--bg);color:var(--ink);padding:40px 16px}
  .sheet{max-width:860px;margin:0 auto;background:#fff;border-radius:18px;overflow:hidden;box-shadow:0 20px 50px -20px rgba(11,37,69,.35)}

  /* Header */
  .head{background:linear-gradient(135deg,#0b2545 0%,#13315c 60%,#1f6feb 140%);color:#fff;padding:34px 40px 30px;position:relative;overflow:hidden}
  .head::after{content:"";position:absolute;right:-60px;top:-60px;width:240px;height:240px;border-radius:50%;background:rgba(255,255,255,.06)}
  .head::before{content:"";position:absolute;right:60px;bottom:-90px;width:180px;height:180px;border-radius:50%;background:rgba(255,255,255,.05)}
  .head-top{display:flex;justify-content:space-between;align-items:center;gap:20px;position:relative;z-index:1}
  .logo{background:#fff;border-radius:14px;padding:8px 12px;box-shadow:0 8px 24px -8px rgba(0,0,0,.4);flex-shrink:0}
  .logo img{display:block;height:78px;width:auto}
  .head{border-bottom:4px solid transparent;border-image:linear-gradient(90deg,#fde047,#ff6a00) 1}
  .tag{display:inline-flex;align-items:center;gap:8px;font-size:12px;letter-spacing:.14em;text-transform:uppercase;opacity:.8}
  .tag i{width:8px;height:8px;border-radius:50%;background:#4ade80;box-shadow:0 0 0 4px rgba(74,222,128,.2)}
  h1{font-size:30px;font-weight:800;margin:10px 0 4px;letter-spacing:-.01em}
  .sub{opacity:.75;font-size:14px}
  .meta{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:24px;position:relative;z-index:1}
  .meta label{display:block;font-size:11px;text-transform:uppercase;letter-spacing:.1em;opacity:.7;margin-bottom:6px}
  .meta input{width:100%;background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.2);color:#fff;border-radius:10px;padding:10px 12px;font:inherit;font-size:14px;outline:none}
  .meta input:focus{background:rgba(255,255,255,.18);border-color:rgba(255,255,255,.5)}
  .meta input::-webkit-calendar-picker-indicator{filter:invert(1)}

  .body{padding:34px 40px 40px}

  /* KPI cards */
  .kpis{display:grid;grid-template-columns:1fr 1fr;gap:18px}
  .card{border:1px solid var(--line);border-radius:16px;padding:22px 24px;position:relative;overflow:hidden}
  .card::before{content:"";position:absolute;left:0;top:0;bottom:0;width:5px;background:var(--c)}
  .card.ok{--c:var(--green);--soft:#e8f7ee}
  .card.left{--c:var(--orange);--soft:#fff1e8}
  .card-top{display:flex;align-items:center;gap:12px}
  .ico{width:42px;height:42px;border-radius:12px;background:var(--soft);display:grid;place-items:center;color:var(--c)}
  .ico svg{width:22px;height:22px}
  .card h3{font-size:15px;font-weight:600}
  .card p{font-size:12px;color:var(--muted)}
  .num{display:flex;align-items:baseline;gap:10px;margin-top:18px}
  .num input{width:100%;border:none;border-bottom:2px dashed var(--line);font:inherit;font-size:44px;font-weight:800;color:var(--c);padding:2px 0;outline:none;background:transparent}
  .num input:focus{border-bottom-color:var(--c)}
  .num input::placeholder{color:#d5dce6}
  .num span{font-size:14px;color:var(--muted);white-space:nowrap}

  /* Progress */
  .bar-wrap{margin-top:22px;border:1px solid var(--line);border-radius:14px;padding:16px 20px}
  .bar-label{display:flex;justify-content:space-between;font-size:13px;color:var(--muted);margin-bottom:10px}
  .bar-label b{color:var(--ink)}
  .bar{height:10px;border-radius:99px;background:#fff1e8;overflow:hidden}
  .bar i{display:block;height:100%;width:0;background:linear-gradient(90deg,#12a150,#4ade80);border-radius:99px;transition:width .4s}

  /* Reasons */
  .sec{margin-top:30px}
  .sec-title{display:flex;align-items:center;gap:10px;font-size:13px;font-weight:600;text-transform:uppercase;letter-spacing:.1em;color:var(--navy);margin-bottom:14px}
  .sec-title::after{content:"";flex:1;height:1px;background:var(--line)}
  table{width:100%;border-collapse:separate;border-spacing:0;border:1px solid var(--line);border-radius:14px;overflow:hidden;font-size:14px}
  th{background:#f6f8fb;text-align:left;font-weight:600;color:var(--muted);font-size:12px;text-transform:uppercase;letter-spacing:.06em;padding:12px 14px;border-bottom:1px solid var(--line)}
  td{padding:0;border-bottom:1px solid var(--line)}
  tr:last-child td{border-bottom:none}
  td.stt{width:52px;text-align:center;color:var(--muted);font-weight:600;padding:12px 0}
  td input{width:100%;border:none;font:inherit;padding:13px 14px;outline:none;background:transparent}
  td input:focus{background:#f3f7ff}
  td.qty{width:130px;border-left:1px solid var(--line)}
  td.qty input{text-align:center;font-weight:600}
  .add{margin-top:10px;background:none;border:1px dashed #b9c5d6;color:var(--blue);border-radius:10px;padding:9px 14px;font:inherit;font-size:13px;cursor:pointer}
  .add:hover{background:#f3f7ff}

  textarea{width:100%;min-height:96px;border:1px solid var(--line);border-radius:14px;padding:14px 16px;font:inherit;font-size:14px;resize:vertical;outline:none}
  textarea:focus{border-color:var(--blue)}

  /* Signatures */
  .sign{display:grid;grid-template-columns:1fr 1fr;gap:24px;margin-top:36px;text-align:center}
  .sign b{display:block;font-size:14px}
  .sign small{color:var(--muted);font-size:12px}
  .sign .space{height:70px}
  .sign input{border:none;border-top:1px solid var(--line);width:80%;text-align:center;font:inherit;padding-top:8px;outline:none}

  .toolbar{max-width:860px;margin:0 auto 16px;display:flex;justify-content:flex-end;gap:10px}
  .btn{background:var(--navy);color:#fff;border:none;border-radius:10px;padding:10px 18px;font:inherit;font-size:14px;font-weight:600;cursor:pointer}
  .btn.ghost{background:#fff;color:var(--navy);border:1px solid var(--line)}


  .send{margin-top:36px;padding-top:28px;border-top:1px dashed var(--line);text-align:center}
  .send-btn{display:inline-flex;align-items:center;gap:10px;background:linear-gradient(90deg,#ff8a00,#ff5e00);color:#fff;border:none;border-radius:14px;padding:16px 42px;font:inherit;font-size:17px;font-weight:800;letter-spacing:.02em;cursor:pointer;box-shadow:0 12px 28px -10px rgba(255,94,0,.7);transition:transform .15s,box-shadow .15s}
  .send-btn:hover{transform:translateY(-2px);box-shadow:0 16px 32px -10px rgba(255,94,0,.8)}
  .send-btn:disabled{opacity:.6;cursor:wait;transform:none}
  .send-btn svg{width:20px;height:20px}
  .send-note{margin-top:10px;font-size:13px;color:var(--muted)}
  .toast{position:fixed;left:50%;bottom:28px;transform:translateX(-50%) translateY(120px);background:#0f1b2d;color:#fff;padding:14px 22px;border-radius:12px;font-size:14px;box-shadow:0 12px 30px -10px rgba(0,0,0,.5);transition:transform .3s;z-index:99;max-width:90vw}
  .toast.show{transform:translateX(-50%) translateY(0)}
  .toast.ok{background:#12a150}.toast.err{background:#d9480f}
  @media (max-width:640px){
    .meta,.kpis,.sign{grid-template-columns:1fr}
    .head-top{flex-direction:column-reverse;align-items:flex-start}
    .head,.body{padding-left:22px;padding-right:22px}
  }
  @media print{
    body{background:#fff;padding:0}
    .sheet{box-shadow:none;border-radius:0}
    .toolbar,.add,.send,.toast{display:none}
    .head{-webkit-print-color-adjust:exact;print-color-adjust:exact}
    *{-webkit-print-color-adjust:exact;print-color-adjust:exact}
  }
</style>
</head>
<body>

<div class="toolbar">
  <button class="btn ghost" onclick="clearAll()">Xoá trắng</button>
  <button class="btn" onclick="window.print()">In / Lưu PDF</button>
</div>

<div class="sheet">
  <div class="head">
    <div class="head-top">
      <div>
        <div class="tag"><i></i>Warehouse Daily Report</div>
        <h1>BÁO CÁO KHO CUỐI NGÀY</h1>
        <div class="sub">Tình hình bàn giao đơn hàng cho đơn vị vận chuyển</div>
      </div>
      <div class="logo"><img src="data:image/jpeg;base64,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" alt="Quốc Đạt Computer"></div>
    </div>
    <div class="meta">
      <div><label>Ngày báo cáo</label><input id="ngay" type="date"></div>
      <div><label>Kho</label><input id="kho" type="text" value="KHO ECOM QUỐC ĐẠT"></div>
      <div><label>Người báo cáo</label><input id="nguoi" type="text"></div>
    </div>
  </div>

  <div class="body">
    <div class="kpis">
      <div class="card ok">
        <div class="card-top">
          <div class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg></div>
          <div><h3>Tổng đơn đã bàn giao</h3><p>Trong ngày</p></div>
        </div>
        <div class="num"><input id="done" type="number" min="0" placeholder="0" oninput="calc()"><span>đơn</span></div>
      </div>
      <div class="card left">
        <div class="card-top">
          <div class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg></div>
          <div><h3>Tổng đơn còn lại</h3><p>Chưa bàn giao</p></div>
        </div>
        <div class="num"><input id="left" type="number" min="0" placeholder="0" oninput="calc()"><span>đơn</span></div>
      </div>
    </div>

    <div class="bar-wrap">
      <div class="bar-label"><span>Tỷ lệ hoàn thành</span><b id="pct">—</b></div>
      <div class="bar"><i id="fill"></i></div>
    </div>

    <div class="sec">
      <div class="sec-title">Lý do đơn còn lại</div>
      <table>
        <thead><tr><th style="text-align:center">STT</th><th>Lý do</th><th style="text-align:center">Số đơn</th></tr></thead>
        <tbody id="reasons"></tbody>
      </table>
      <button class="add" onclick="addRow()">+ Thêm dòng</button>
    </div>

    <div class="sec">
      <div class="sec-title">Ghi chú / Đề xuất</div>
      <textarea id="ghichu"></textarea>
    </div>

    <div class="sign">
      <div><b>Người lập báo cáo</b><small>(Ký, ghi rõ họ tên)</small><div class="space"></div><input id="kylap" type="text"></div>
      <div><b>Quản lý kho</b><small>(Ký, ghi rõ họ tên)</small><div class="space"></div><input id="kyql" type="text"></div>
    </div>

    <div class="send">
      <button id="sendBtn" class="send-btn" onclick="sendReport()">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 2 11 13"/><path d="M22 2 15 22l-4-9-9-4 20-7z"/></svg>
        <span>Gửi báo cáo</span>
      </button>
      <div class="send-note">Báo cáo sẽ được gửi tới <b>quocthangscf@gmail.com</b></div>
    </div>
  </div>
</div>

<div id="toast" class="toast"></div>

<script>
  const tbody = document.getElementById('reasons');
  function addRow(){
    const n = tbody.children.length + 1;
    const tr = document.createElement('tr');
    tr.innerHTML = '<td class="stt">'+n+'</td><td><input type="text"></td><td class="qty"><input type="number" min="0"></td>';
    tbody.appendChild(tr);
  }
  for(let i=0;i<4;i++) addRow();

  function setDefaults(){
    const d = new Date();
    const pad = n => String(n).padStart(2,'0');
    document.getElementById('ngay').value = d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate());
    document.getElementById('kho').value = 'KHO ECOM QUỐC ĐẠT';
  }
  setDefaults();

  function calc(){
    const d = +document.getElementById('done').value || 0;
    const l = +document.getElementById('left').value || 0;
    const t = d + l;
    const p = t ? Math.round(d / t * 100) : 0;
    document.getElementById('pct').textContent = t ? p + '%  (' + d + '/' + t + ' đơn)' : '—';
    document.getElementById('fill').style.width = p + '%';
  }

  function clearAll(){
    if(!confirm('Xoá toàn bộ nội dung đã nhập?')) return;
    document.querySelectorAll('input,textarea').forEach(e => e.value = '');
    setDefaults();
    calc();
  }

  const MAIL_TO = 'quocthangscf@gmail.com';
  const val = id => document.getElementById(id).value.trim();

  function toast(msg, type){
    const t = document.getElementById('toast');
    t.textContent = msg; t.className = 'toast show ' + (type||'');
    clearTimeout(t._h); t._h = setTimeout(() => t.className = 'toast', 5000);
  }

  function collect(){
    const ngay = val('ngay') ? val('ngay').split('-').reverse().join('/') : '';
    const done = val('done'), left = val('left');
    const total = (+done||0) + (+left||0);
    const pct = total ? Math.round((+done||0)/total*100) + '%' : '—';
    const reasons = [...tbody.querySelectorAll('tr')].map((tr,i) => {
      const [r,q] = tr.querySelectorAll('input');
      return r.value.trim() ? (i+1)+'. '+r.value.trim()+(q.value ? ' — '+q.value+' đơn' : '') : null;
    }).filter(Boolean);
    return {ngay, done, left, pct, reasons};
  }

  function buildText(d){
    return 'BÁO CÁO KHO CUỐI NGÀY\n'
      + 'Ngày: ' + d.ngay + '\n'
      + 'Kho: ' + val('kho') + '\n'
      + 'Người báo cáo: ' + val('nguoi') + '\n\n'
      + 'Tổng đơn đã bàn giao trong ngày: ' + d.done + ' đơn\n'
      + 'Tổng đơn còn lại: ' + d.left + ' đơn\n'
      + 'Tỷ lệ hoàn thành: ' + d.pct + '\n\n'
      + 'Lý do đơn còn lại:\n' + (d.reasons.length ? d.reasons.join('\n') : '(không có)') + '\n\n'
      + 'Ghi chú / Đề xuất:\n' + (val('ghichu') || '(không có)') + '\n\n'
      + 'Người lập: ' + val('kylap') + '\n'
      + 'Quản lý kho: ' + val('kyql');
  }

  async function sendReport(){
    const d = collect();
    if(d.done === '' || d.left === ''){ toast('Vui lòng nhập Tổng đơn đã bàn giao và Tổng đơn còn lại', 'err'); return; }
    if(!val('nguoi')){ toast('Vui lòng nhập tên Người báo cáo', 'err'); document.getElementById('nguoi').focus(); return; }

    const subject = 'Báo cáo kho ' + val('kho') + ' - ' + d.ngay;
    const btn = document.getElementById('sendBtn');
    btn.disabled = true; btn.querySelector('span').textContent = 'Đang gửi...';

    try{
      const res = await fetch('https://formsubmit.co/ajax/' + MAIL_TO, {
        method:'POST',
        headers:{'Content-Type':'application/json','Accept':'application/json'},
        body: JSON.stringify({
          _subject: subject,
          _template: 'table',
          _captcha: 'false',
          'Ngày báo cáo': d.ngay,
          'Kho': val('kho'),
          'Người báo cáo': val('nguoi'),
          'Tổng đơn đã bàn giao': d.done + ' đơn',
          'Tổng đơn còn lại': d.left + ' đơn',
          'Tỷ lệ hoàn thành': d.pct,
          'Lý do đơn còn lại': d.reasons.length ? d.reasons.join(' | ') : '(không có)',
          'Ghi chú / Đề xuất': val('ghichu') || '(không có)',
          'Người lập': val('kylap'),
          'Quản lý kho': val('kyql')
        })
      });
      const j = await res.json().catch(() => ({}));
      if(res.ok && String(j.success) === 'true'){
        toast('Đã gửi báo cáo thành công tới ' + MAIL_TO, 'ok');
      } else {
        throw new Error(j.message || 'Gửi thất bại');
      }
    }catch(e){
      toast('Không gửi tự động được, đang mở ứng dụng mail để gửi thủ công...', 'err');
      setTimeout(() => {
        location.href = 'mailto:' + MAIL_TO + '?subject=' + encodeURIComponent(subject) + '&body=' + encodeURIComponent(buildText(d));
      }, 1200);
    }finally{
      btn.disabled = false; btn.querySelector('span').textContent = 'Gửi báo cáo';
    }
  }
</script>
</body>
</html>
