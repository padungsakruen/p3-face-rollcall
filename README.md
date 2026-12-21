<!doctype html>
<html lang="th">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>สุ่มเลขที่ห้องเรียน — โรงเรียนวัดหนองตะเฆ่</title>
  <style>
    * { box-sizing:border-box; }
    body {
      margin:0; padding:16px; min-height:100vh; color:#0f172a;
      font-family: system-ui, -apple-system, "Noto Sans Thai", sans-serif;
      background: linear-gradient(155deg, #e0f2fe 0%, #fef9c3 52%, #dcfce7 100%);
    }
    .wrap { max-width:920px; margin:auto; display:grid; gap:12px; }
    .box {
      background:rgba(255,255,255,.92); border:2px solid #fff; border-radius:18px;
      padding:12px 14px; box-shadow:0 8px 22px rgba(15,23,42,.08);
    }
    .head { display:flex; flex-wrap:wrap; gap:10px; align-items:center; justify-content:space-between; }
    .head h1 { margin:0; font-size:19px; }
    .head small { color:#475569; font-weight:700; }
    .stats { display:flex; gap:8px; flex-wrap:wrap; font-size:13px; font-weight:800; }
    .stats span { background:#fff; border:1.5px solid #bae6fd; border-radius:12px; padding:5px 10px; }

    .stage {
      position:relative; aspect-ratio:16/9; border-radius:20px; overflow:hidden;
      border:3px solid #fff; background:#e0f2fe;
    }
    .stage-bg, video { position:absolute; inset:0; width:100%; height:100%; }
    .stage-bg svg { width:100%; height:100%; display:block; }
    video { object-fit:cover; display:none; }
    .stage.cam-on .stage-bg { display:none; }
    .stage.cam-on video { display:block; }

    .row { display:flex; flex-wrap:wrap; gap:8px; align-items:center; }
    select, input[type="number"] {
      padding:9px 11px; border-radius:10px; border:1.5px solid #94a3b8;
      background:#fff; font-weight:800; font-size:14px;
    }
    button {
      padding:10px 14px; border:0; border-radius:12px; font-weight:800; font-size:14px; cursor:pointer;
    }
    .go { background:#16a34a; color:#fff; }
    .pick { background:#0284c7; color:#fff; font-size:15px; }
    .soft { background:#fff; color:#0f172a; border:1.5px solid #cbd5e1; }
    .warn { background:#fef3c7; color:#92400e; border:1.5px solid #f59e0b; }

    .banner { text-align:center; font-size:26px; font-weight:900; padding:12px; }
    .grid { display:grid; grid-template-columns:repeat(auto-fill, minmax(76px, 1fr)); gap:7px; margin-top:8px; }
    .num { padding:9px 4px; border-radius:10px; border:1.5px solid #cbd5e1; background:#fff; font-weight:800; }
    .num.picked { background:#dcfce7; border-color:#16a34a; color:#14532d; }
    .num.absent { background:#fef3c7; border-style:dashed; border-color:#d97706; color:#92400e; opacity:.75; }

    .history { display:grid; grid-template-columns:repeat(auto-fill, minmax(140px, 1fr)); gap:8px; margin-top:8px; }
    .hcard { background:#fff; border:1.5px solid #e2e8f0; border-radius:12px; overflow:hidden; }
    .hcard img { width:100%; aspect-ratio:4/3; object-fit:cover; display:block; background:#e0f2fe; }
    .hcard div { padding:6px; text-align:center; font-weight:800; font-size:13px; color:#0369a1; }

    .modal {
      position:fixed; inset:0; background:rgba(15,23,42,.55); display:none;
      align-items:center; justify-content:center; padding:16px; z-index:50;
    }
    .modal.show { display:flex; }
    .card { width:min(420px,100%); background:#fff; border:3px solid #38bdf8; border-radius:20px; overflow:hidden; }
    .card img { width:100%; aspect-ratio:4/3; object-fit:cover; display:block; background:#e0f2fe; }
    .card-body { padding:16px; text-align:center; display:grid; gap:10px; }
    .card-title { font-size:38px; font-weight:900; }
  </style>
</head>
<body data-build="GH_PAGES_CLASSIC_V1">
  <div class="wrap">
    <div class="box head">
      <div>
        <h1>สุ่มเลขที่ห้องเรียน</h1>
        <small id="sub">โรงเรียนวัดหนองตะเฆ่ • ป.3</small>
      </div>
      <div class="stats">
        <span>พร้อม: <b id="sReady">-</b></span>
        <span>สุ่มแล้ว: <b id="sPicked">0</b></span>
        <span>ข้าม: <b id="sAbsent">0</b></span>
      </div>
    </div>

    <div id="stage" class="stage">
      <div id="stageBg" class="stage-bg"></div>
      <video id="video" playsinline muted></video>
    </div>

    <div class="box row">
      <select id="grade">
        <option value="ป.1">ป.1</option>
        <option value="ป.2">ป.2</option>
        <option value="ป.3" selected>ป.3</option>
        <option value="ป.6">ป.6</option>
      </select>
      <label>จำนวนเผื่อ <input id="count" type="number" min="1" max="100" value="30" style="width:70px;" /></label>
      <button id="btnCam" class="go">เปิดกล้อง</button>
      <button id="btnFlip" class="soft">สลับกล้อง</button>
      <button id="btnPick" class="pick">สุ่ม + แคปการ์ด</button>
      <label><input id="noRepeat" type="checkbox" checked /> ไม่ซ้ำ</label>
      <button id="btnReset" class="warn">ล้างรอบชั้นนี้</button>
    </div>

    <div id="banner" class="box banner">เลือกชั้นแล้วกดสุ่มได้เลย</div>

    <div class="box">
      <div class="row" style="justify-content:space-between;">
        <small style="color:#475569;font-weight:700;">แตะเลขที่เพื่อสลับ ข้าม/ลา</small>
        <div class="row">
          <label>มาจริงถึง <input id="maxActive" type="number" min="1" max="100" value="11" style="width:66px;" /></label>
          <button id="btnTrim" class="soft">ปรับหน้างาน</button>
          <button id
