<!doctype html>
<html lang="th">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>สแกนหน้าสุ่มเลขที่ — โรงเรียนวัดหนองตะเฆ่</title>
  <style>
    :root { --ink:#0f172a; --muted:#475569; --sky:#0284c7; }
    * { box-sizing:border-box; }
    body {
      font-family: system-ui, -apple-system, "Noto Sans Thai", sans-serif;
      margin:0; padding:16px; min-height:100vh; color:var(--ink);
      background: linear-gradient(155deg, #e0f2fe 0%, #fef9c3 52%, #dcfce7 100%);
    }
    .wrap { max-width:960px; margin:auto; display:grid; gap:14px; }
    .topbar, .controls, .panel {
      background:rgba(255,255,255,.92); border:2px solid #fff; border-radius:20px;
      padding:12px 16px; box-shadow:0 10px 26px rgba(15,23,42,.08);
    }
    .topbar { display:flex; flex-wrap:wrap; gap:10px; align-items:center; justify-content:space-between; }
    .brand { display:flex; align-items:center; gap:12px; }
    .mascot-box { width:58px; height:58px; border-radius:16px; overflow:hidden; border:2px solid #fff; background:#f0f9ff; }
    .mascot-box svg { width:100%; height:100%; display:block; }
    .brand h1 { margin:0; font-size:19px; }
    .brand small { color:var(--muted); font-weight:700; }
    .stats { display:flex; gap:8px; flex-wrap:wrap; }
    .stat { background:#fff; border:1.5px solid #bae6fd; border-radius:14px; padding:6px 12px; font-size:13px; font-weight:800; }
    .stat span { color:var(--sky); }

    .stage {
      position:relative; aspect-ratio:16/10; border-radius:24px; overflow:hidden;
      border:4px solid #fff; background:#e0f2fe; box-shadow:0 18px 40px rgba(15,23,42,.16);
    }
    .stage-bg { position:absolute; inset:0; z-index:1; }
    .stage-bg svg { width:100%; height:100%; display:block; }
    video, canvas { position:absolute; inset:0; width:100%; height:100%; object-fit:cover; display:none; }
    .stage.cam-on .stage-bg { display:none; }
    .stage.cam-on video, .stage.cam-on canvas { display:block; }
    video { z-index:2; } canvas { z-index:3; pointer-events:none; }

    .controls { display:flex; flex-wrap:wrap; gap:8px; align-items:center; justify-content:space-between; }
    .group { display:flex; flex-wrap:wrap; gap:8px; align-items:center; }
    select, input[type="number"] { padding:10px 12px; border-radius:12px; border:1.5px solid #94a3b8; background:#fff; font-weight:800; font-size:15px; }
    button { padding:11px 15px; border:0; border-radius:14px; font-weight:800; font-size:14px; cursor:pointer; }
    .btn-go { background:linear-gradient(135deg,#22c55e,#16a34a); color:#fff; }
    .btn-scan { background:linear-gradient(135deg,#0ea5e9,#6366f1); color:#fff; font-size:16px; padding:12px 18px; }
    .btn-soft { background:#fff; color:var(--ink); border:1.5px solid #cbd5e1; }
    .btn-warn { background:#fef3c7; color:#92400e; border:1.5px solid #f59e0b; }
    .toggle { display:flex; align-items:center; gap:6px; font-weight:700; font-size:14px; }

    .banner {
      background:linear-gradient(90deg,#fff,#e0f2fe,#fce7f3); border:2px solid #fff;
      border-radius:20px; padding:14px 18px; text-align:center; font-size:26px; font-weight:900;
    }
    .panel { display:grid; gap:10px; }
    .panel-head { display:flex; flex-wrap:wrap; gap:8px; align-items:center; justify-content:space-between; }
    .panel-head small { color:var(--muted); font-weight:700; }
    .num-grid { display:grid; grid-template-columns:repeat(auto-fill, minmax(84px, 1fr)); gap:8px; }
    .num-btn { padding:10px 6px; border-radius:12px; background:#fff; border:1.5px solid #cbd5e1; font-weight:800; }
    .num-btn.picked { background:#dcfce7; border-color:#16a34a; color:#14532d; }
    .num-btn.absent { background:#fef3c7; border-style:dashed; border-color:#d97706; color:#92400e; opacity:.75; }

    .history-grid { display:grid; grid-template-columns:repeat(auto-fill, minmax(148px, 1fr)); gap:10px; }
    .h-card { background:#fff; border:2px solid #e2e8f0; border-radius:16px; overflow:hidden; }
    .h-card img { width:100%; aspect-ratio:4/3; object-fit:cover; display:block; background:#e0f2fe; }
    .h-card div { padding:8px; font-size:14px; font-weight:900; text-align:center; color:#0369a1; background:#f0f9ff; }

    .modal { position:fixed; inset:0; background:rgba(15,23,42,.55); display:none; align-items:center; justify-content:center; padding:16px; z-index:60; }
    .modal.show { display:flex; }
    .card { width:min(450px,100%); background:#fff; border:4px solid #38bdf8; border-radius:26px; overflow:hidden; }
    .card img { width:100%; aspect-ratio:4/3; object-fit:cover; display:block; background:#e0f2fe; }
    .card-body { padding:18px; display:grid; gap:10px; text-align:center; }
    .pill { display:inline-block; margin:auto; padding:5px 14px; border-radius:999px; background:#dcfce7; color:#15803d; font-weight:900; }
    .card-title { font-size:42px; font-weight:900; }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="topbar">
      <div class="brand">
        <div id="topMascot" class="mascot-box"></div>
        <div>
          <h1>สแกนหน้าสุ่มเลขที่</h1>
          <small id="gradeCaption">โรงเรียนวัดหนองตะเฆ่ • ป.3</small>
        </div>
      </div>
      <div class="stats">
        <div class="stat">พร้อมสุ่ม: <span id="statReady">-</span></div>
        <div class="stat">สุ่มแล้ว: <span id="statPicked">0</span></div>
        <div class="stat">ข้าม/ลา: <span id="statAbsent">0</span></div>
      </div>
    </div>

    <div id="stage" class="stage">
      <div id="stageBg" class="stage-bg"></div>
      <video id="video" playsinline muted></video>
      <canvas id="overlay"></canvas>
    </div>

    <div class="controls">
      <div class="group">
        <select id="gradeSelect">
          <option value="ป.1">ป.1</option>
          <option value="ป.2">ป.2</option>
          <option value="ป.3" selected>ป.3</option>
          <option value="ป.6">ป.6</option>
        </select>
        <label class="toggle">จำนวนเผื่อ: <input id="countInput" type="number" min="1" max="100" value="30" style="width:76px;" /></label>
        <button id="btnStart" class="btn-go">เปิดกล้อง</button>
        <button id="btnFlip" class="btn-soft">สลับกล้อง</button>
        <button id="btnPick" class="btn-scan">สแกน + ขึ้นการ์ด</button>
      </div>
      <div class="group">
        <label class="toggle"><input type="checkbox" id="noRepeat" checked /> ไม่ให้ซ้ำ</label>
        <button id="btnResetGrade" class="btn-warn">ล้างรอบชั้นนี้</button>
      </div>
    </div>

    <div id="result" class="banner">พร้อมลุย! เลือกชั้นแล้วกดสแกนได้เลย</div>

    <div class="panel">
      <div class="panel-head">
        <small>แตะเลขที่เพื่อสลับ <strong>ข้าม/ลา</strong> • ตั้งช่วงหน้างานด่วน:</small>
        <div class="group">
          <label class="toggle">มาจริงถึงเลขที่: <input id="activeMaxInput" type="number" min="1" max="100" value="11" style="width:72px;" /></label>
          <button id="btnTrimActive" class="btn-soft">ปรับหน้างาน</button>
          <button id="btnClearAbsent" class="btn-soft">เปิดทั้งหมด</button>
        </div>
      </div>
      <div id="numGrid" class="num-grid"></div>
    </div>

    <div class="panel">
      <div class="panel-head"><small>การ์ดภาพที่แคปในรอบนี้</small></div>
      <div id="historyGrid" class="history-grid"></div>
    </div>
  </div>

  <div id="cardModal" class="modal">
    <div class="card">
      <img id="cardPhoto" alt="ภาพการ์ด" />
      <div class="card-body">
        <div id="cardTag" class="pill">ป.3</div>
        <div id="cardTitle" class="card-title">เลขที่ -</div>
        <button id="btnCloseCard" class="btn-go">สแกนคนถัดไป</button>
      </div>
    </div>
  </div>

  <canvas id="snapCanvas" style="display:none;"></canvas>

  <script>
    const KEY = "roll_fresh_v1";
    const GRADE_META = {
      "ป.1": { label: "เด็กเล็ก ป.1", bg: "#ffe4e6", accent: "#fef08a", shirt: "#fb7185", headR: 46, bodyH: 95 },
      "ป.2": { label: "ประถมต้น ป.2", bg: "#e0f2fe", accent: "#bbf7d0", shirt: "#38bdf8", headR: 43, bodyH: 115 },
      "ป.3": { label: "ประถมกลาง ป.3", bg: "#e0e7ff", accent: "#fde68a", shirt: "#6366f1", headR: 40, bodyH: 135 },
      "ป.6": { label: "เด็กโต ป.6", bg: "#ccfbf1", accent: "#dbeafe", shirt: "#0f766e", headR: 38, bodyH: 165 }
    };

    const stage = document.getElementById("stage"), stageBg = document.getElementById("stageBg");
    const video = document.getElementById("video"), canvas = document.getElementById("overlay"), ctx = canvas.getContext("2d");
    const snapCanvas = document.getElementById("snapCanvas");
    const gradeSelect = document.getElementById("gradeSelect"), countInput = document.getElementById("countInput");
    const activeMaxInput = document.getElementById("activeMaxInput"), noRepeatEl = document.getElementById("noRepeat");
    const resultEl = document.getElementById("result"), numGrid = document.getElementById("numGrid"), historyGrid = document.getElementById("historyGrid");
    const cardModal = document.getElementById("cardModal"), cardPhoto = document.getElementById("cardPhoto"), cardTag = document.getElementById("cardTag"), cardTitle = document.getElementById("cardTitle");

    let stream = null, facingMode = "user", sessionCards = [];
    const defaultStore = () => ({
      currentGrade: "ป.3",
      grades: {
        "ป.1": { count: 30, picked: [], absent: [] },
        "ป.2": { count: 30, picked: [], absent: [] },
        "ป.3": { count: 30, picked: [], absent: Array.from({ length: 19 }, (_, i) => i + 12) },
        "ป.6": { count: 30, picked: [], absent: [] }
      }
    });
    let store = (() => { try { return JSON.parse(localStorage.getItem(KEY)) || defaultStore(); } catch { return defaultStore(); } })();
    const save = () => { try { localStorage.setItem(KEY, JSON.stringify(store)); } catch {} };
    const cur = () => store.grades[gradeSelect.value] || (store.grades[gradeSelect.value] = { count: 30, picked: [], absent: [] });

    function bgSVG(grade) {
      const m = GRADE_META[grade] || GRADE_META["ป.3"];
      const cx = 400, ground = 475, bodyY = ground - m.bodyH, headY = bodyY - m.headR + 6;
      return `<svg viewBox="0 0 800 500" preserveAspectRatio="xMidYMid slice">
        <rect width="800" height="500" fill="${m.bg}"/>
        <circle cx="650" cy="110" r="130" fill="${m.accent}"/>
        <rect x="0" y="425" width="800" height="75" fill="#fff" opacity=".7"/>
        <rect x="${cx - 95}" y="${bodyY}" width="190" height="${m.bodyH + 20}" rx="34" fill="${m.shirt}"/>
        <circle cx="${cx}" cy="${headY}" r="${m.headR}" fill="#fde68a" stroke="#d97706" stroke-width="5"/>
        <path d="M${cx - m.headR} ${headY - 6} Q${cx} ${headY - m.headR - 44} ${cx + m.headR} ${headY - 6} Z" fill="#0f172a"/>
        <circle cx="${cx - 14}" cy="${headY + 2}" r="6" fill="#0f172a"/><circle cx="${cx + 14}" cy="${headY + 2}" r="6" fill="#0f172a"/>
        <path d="M${cx - 14} ${headY + 18} Q${cx} ${headY + 32} ${cx + 14} ${headY + 18}" fill="none" stroke="#be123c" stroke-width="5" stroke-linecap="round"/>
        <rect x="30" y="28" width="320" height="60" rx="18" fill="#fff" opacity=".92"/>
        <text x="50" y="68" font-size="30" font-weight="900" fill="#0f172a">${grade} • ${m.label}</text>
      </svg>`;
    }

    function snap(grade, num) {
      try {
        if (stream && video.videoWidth > 0 && video.videoHeight > 0) {
          const w = 520, h = Math.round((video.videoHeight / video.videoWidth) * w);
          snapCanvas.width = w; snapCanvas.height = h;
          const s = snapCanvas.getContext("2d");
          if (facingMode === "user") { s.translate(w, 0); s.scale(-1, 1); }
          s.drawImage(video, 0, 0, w, h);
          return snapCanvas.toDataURL("image/jpeg", 0.78);
        }
      } catch {}
      const m = GRADE_META[grade] || GRADE_META["ป.3"];
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 480"><rect width="640" height="480" fill="${m.bg}"/><circle cx="320" cy="210" r="110" fill="${m.shirt}"/><circle cx="320" cy="180" r="64" fill="#fde68a"/><text x="320" y="425" text-anchor="middle" font-size="56" font-weight="900">${grade} เลขที่ ${num}</text></svg>`;
      return "data:image/svg+xml;charset=utf-8," + encodeURIComponent(svg);
    }

    function render() {
      const g = gradeSelect.value, d = cur(), m = GRADE_META[g] || GRADE_META["ป.3"];
      stageBg.innerHTML = bgSVG(g);
      document.getElementById("topMascot").innerHTML = `<svg viewBox="0 0 100 100"><rect width="100" height="100" fill="${m.accent}"/><circle cx="50" cy="68" r="32" fill="${m.shirt}"/><circle cx="50" cy="40" r="22" fill="#fde68a"/></svg>`;
      document.getElementById("gradeCaption").textContent = `โรงเรียนวัดหนองตะเฆ่ • ${m.label}`;
      countInput.value = d.count;
      const picked = new Set(d.picked.filter(n => n <= d.count)), absent = new Set(d.absent.filter(n => n <= d.count));
      document.getElementById("statReady").textContent = Array.from({ length: d.count }, (_, i) => i + 1).filter(n => !absent.has(n) && !picked.has(n)).length;
      document.getElementById("statPicked").textContent = picked.size;
      document.getElementById("statAbsent").textContent = absent.size;

      numGrid.innerHTML = Array.from({ length: d.count }, (_, i) => i + 1).map(n => {
        const cls = absent.has(n) ? "absent" : picked.has(n) ? "picked" : "";
        const tag = absent.has(n) ? "ข้าม" : picked.has(n) ? "✓" : "";
        return `<button class="num-btn ${cls}" data-n="${n}">#${n} ${tag}</button>`;
      }).join("");
      numGrid.querySelectorAll(".num-btn").forEach(b => b.onclick = () => {
        const n = Number(b.dataset.n);
        d.absent = d.absent.includes(n) ? d.absent.filter(x => x !== n) : [...d.absent, n];
        save(); render();
      });
      historyGrid.innerHTML = sessionCards.filter(c => c.grade === g).map(c => `<div class="h-card"><img src="${c.photo}" /><div>${c.grade} • เลขที่ ${c.num}</div></div>`).join("");
    }

    async function startCam() {
      try {
        if (stream) stream.getTracks().forEach(t => t.stop());
        stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode }, audio: false });
        video.srcObject = stream;
        video.style.transform = facingMode === "user" ? "scaleX(-1)" : "none";
        canvas.style.transform = video.style.transform;
        await video.play();
        stage.classList.add("cam-on");
        resultEl.textContent = "เปิดกล้องแล้ว กดสแกนได้เลย";
      } catch { resultEl.textContent = "เปิดกล้องไม่ได้ (สุ่ม + การ์ดยังใช้ได้)"; }
    }

    gradeSelect.value = store.currentGrade || "ป.3";
    gradeSelect.onchange = () => { store.currentGrade = gradeSelect.value; save(); render(); };
    countInput.onchange = () => { cur().count = Math.max(1, Math.min(100, Number(countInput.value) || 1)); save(); render(); };
    document.getElementById("btnTrimActive").onclick = () => {
      const d = cur(), maxN = Math.max(1, Math.min(d.count, Number(activeMaxInput.value) || 1));
      d.absent = [...new Set([...d.absent, ...Array.from({ length: d.count - maxN }, (_, i) => i + maxN + 1)])];
      save(); render(); resultEl.textContent = `${gradeSelect.value} ปรับหน้างานเป็น 1–${maxN} แล้ว`;
    };
    document.getElementById("btnClearAbsent").onclick = () => { cur().absent = []; save(); render(); };
    document.getElementById("btnStart").onclick = startCam;
    document.getElementById("btnFlip").onclick = async () => { facingMode = facingMode === "user" ? "environment" : "user"; if (stream) await startCam(); };
    document.getElementById("btnPick").onclick = () => {
      const g = gradeSelect.value, d = cur(), absent = new Set(d.absent), picked = new Set(d.picked);
      let pool = Array.from({ length: d.count }, (_, i) => i + 1).filter(n => !absent.has(n));
      if (noRepeatEl.checked) pool = pool.filter(n => !picked.has(n));
      if (!pool.length) { resultEl.textContent = `${g} สุ่มครบแล้ว`; return; }
      const num = pool[Math.floor(Math.random() * pool.length)];
      const photo = snap(g, num);
      if (!d.picked.includes(num)) d.picked.push(num);
      save();
      sessionCards.unshift({ grade: g, num, photo });
      resultEl.textContent = `${g} — เลขที่ ${num}`;
      cardTag.textContent = g; cardTitle.textContent = `เลขที่ ${num}`; cardPhoto.src = photo;
      cardModal.classList.add("show"); render();
    };
    document.getElementById("btnCloseCard").onclick = () => cardModal.classList.remove("show");
    cardModal.onclick = (e) => { if (e.target === cardModal) cardModal.classList.remove("show"); };
    document.getElementById("btnResetGrade").onclick = () => {
      const g = gradeSelect.value; cur().picked = []; sessionCards = sessionCards.filter(c => c.grade !== g);
      save(); resultEl.textContent = `ล้างรอบ ${g} แล้ว`; render();
    };
    render();
  </script>

  <script type="module">
    try {
      const { FaceDetector, FilesetResolver } = await import("https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/wasm");
      const vision = await FilesetResolver.forVisionTasks("https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/wasm");
      const det = await FaceDetector.createFromOptions(vision, {
        baseOptions: { modelAssetPath: "https://storage.googleapis.com/mediapipe-models/face_detector/blaze_face_short_range/float16/1/blaze_face_short_range.tflite", delegate: "GPU" },
        runningMode: "VIDEO"
      });
      const loop = () => {
        if (stream && !video.paused && video.readyState >= 2) {
          canvas.width = video.videoWidth; canvas.height = video.videoHeight;
          const res = det.detectForVideo(video, performance.now());
          ctx.clearRect(0, 0, canvas.width, canvas.height);
          ctx.strokeStyle = "#22c55e"; ctx.lineWidth = 5;
          for (const d of res.detections) { const b = d.boundingBox; ctx.strokeRect(b.originX, b.originY, b.width, b.height); }
        }
        requestAnimationFrame(loop);
      };
      requestAnimationFrame(loop);
    } catch {}
  </script>
</body>
</html>
