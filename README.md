<!doctype html>
<html lang="th">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Face Scan Roll ป.1–ป.6 — โรงเรียนวัดหนองตะเฆ่</title>
  <style>
    * { box-sizing:border-box; }
    body {
      margin:0; padding:16px; min-height:100vh; color:#e2e8f0;
      font-family: system-ui, -apple-system, "Noto Sans Thai", sans-serif;
      background:#090d16;
    }
    .wrap { max-width:920px; margin:auto; display:grid; gap:12px; }
    .stage {
      position:relative; aspect-ratio:16/9; border-radius:18px; overflow:hidden;
      background:#0f172a; border:2px solid #1e293b;
    }
    video, canvas { position:absolute; inset:0; width:100%; height:100%; object-fit:cover; }
    canvas { pointer-events:none; }
    .controls { display:flex; flex-wrap:wrap; gap:8px; align-items:center; justify-content:space-between; }
    .group { display:flex; flex-wrap:wrap; gap:8px; align-items:center; }
    select, button {
      padding:10px 14px; border-radius:10px; font-weight:700; font-size:14px; cursor:pointer;
      border:1px solid #334155; background:#1e293b; color:#f8fafc;
    }
    .btn-go { background:#16a34a; border-color:#16a34a; color:#fff; }
    .btn-scan { background:#0284c7; border-color:#0284c7; color:#fff; }
    .btn-warn { background:#78350f; border-color:#b45309; color:#fef3c7; }
    .toggle { display:flex; align-items:center; gap:6px; font-size:14px; font-weight:700; }
    .status {
      background:#0f172a; border:1px solid #1e293b; border-radius:14px;
      padding:14px; text-align:center; font-size:24px; font-weight:800; color:#f8fafc;
    }
    .status.ok { border-color:#22c55e; color:#86efac; }
    .hint { color:#94a3b8; font-size:13px; }
    .roster { display:grid; grid-template-columns:repeat(auto-fill, minmax(220px, 1fr)); gap:8px; }
    .stu {
      display:flex; align-items:center; justify-content:space-between; gap:8px;
      padding:10px 12px; border-radius:10px; background:#0f172a; border:1px solid #334155;
      color:#f1f5f9; font-size:14px; font-weight:700; text-align:left; cursor:pointer;
    }
    .stu.picked { border-color:#22c55e; background:#052e16; }
    .stu.absent { opacity:.5; border-style:dashed; border-color:#f59e0b; }
    .tag { font-size:11px; padding:2px 8px; border-radius:999px; background:#1e293b; color:#cbd5e1; white-space:nowrap; }
    .stu.picked .tag { background:#16a34a; color:#fff; }
    .stu.absent .tag { background:#d97706; color:#fff; }
    .history { display:grid; grid-template-columns:repeat(auto-fill, minmax(150px, 1fr)); gap:8px; }
    .hcard { background:#0f172a; border:1px solid #334155; border-radius:12px; overflow:hidden; }
    .hcard img { width:100%; aspect-ratio:4/3; object-fit:cover; display:block; background:#1e293b; }
    .hcard div { padding:6px 8px; font-size:13px; font-weight:700; text-align:center; color:#e2e8f0; }
    .modal {
      position:fixed; inset:0; background:rgba(2,6,23,.72); display:none;
      align-items:center; justify-content:center; padding:16px; z-index:60;
    }
    .modal.show { display:flex; }
    .card { width:min(420px,100%); background:#0f172a; border:2px solid #22c55e; border-radius:18px; overflow:hidden; }
    .card img { width:100%; aspect-ratio:4/3; object-fit:cover; display:block; background:#1e293b; }
    .card-body { padding:16px; display:grid; gap:10px; text-align:center; }
    .card-title { font-size:32px; font-weight:900; color:#f8fafc; }
    details { background:#0f172a; border:1px solid #1e293b; border-radius:12px; padding:10px 12px; }
    summary { cursor:pointer; font-weight:700; }
    textarea { width:100%; min-height:140px; margin-top:8px; border-radius:10px; padding:10px; background:#020617; color:#e2e8f0; border:1px solid #334155; }
  </style>
</head>
<body data-build="GH_P1_P6_V4">
  <div class="wrap">
    <div class="stage">
      <video id="video" playsinline muted></video>
      <canvas id="overlay"></canvas>
    </div>

    <div class="controls">
      <div class="group">
        <select id="gradeSelect">
          <option value="ป.1">ป.1</option>
          <option value="ป.2">ป.2</option>
          <option value="ป.3" selected>ป.3</option>
          <option value="ป.4">ป.4</option>
          <option value="ป.5">ป.5</option>
          <option value="ป.6">ป.6</option>
        </select>
        <button id="btnStart" class="btn-go">เปิดกล้อง</button>
        <button id="btnFlip">สลับกล้อง</button>
        <button id="btnPick" class="btn-scan">สแกนสุ่มเลขที่</button>
        <button id="btnReset" class="btn-warn">ล้างรอบที่สุ่ม</button>
      </div>
      <label class="toggle">
        <input id="noRepeat" type="checkbox" checked /> ไม่ให้ซ้ำในรอบนี้
      </label>
    </div>

    <div id="status" class="status">ยังไม่พบใบหน้าในกล้อง</div>
    <div class="hint">แตะที่ชื่อนักเรียนเพื่อสลับสถานะ: ลา/ขาด (ระบบจะข้ามคนลาอัตโนมัติ)</div>
    <div id="roster" class="roster"></div>
    <div id="pickedLine" class="hint">สุ่มแล้ว: -</div>

    <div class="hint">การ์ดภาพที่แคปในรอบนี้</div>
    <div id="history" class="history"></div>

    <details>
      <summary>แก้ไขรายชื่อ / สำรองข้อมูล JSON</summary>
      <textarea id="jsonEditor"></textarea>
      <div class="group" style="margin-top:8px;">
        <button id="btnSaveJson" class="btn-go">บันทึกรายชื่อชั้นนี้</button>
      </div>
    </details>
  </div>

  <div id="modal" class="modal">
    <div class="card">
      <img id="mImg" alt="ภาพที่แคปตอนสุ่ม" />
      <div class="card-body">
        <div id="mSub" style="color:#86efac;font-weight:800;">ป.3</div>
        <div id="mTitle" class="card-title">-</div>
        <button id="btnCloseModal" class="btn-go">คนถัดไป</button>
      </div>
    </div>
  </div>

  <canvas id="snap" style="display:none;"></canvas>

  <script>
    const GRADES = ["ป.1", "ป.2", "ป.3", "ป.4", "ป.5", "ป.6"];
    const STORAGE_KEY = "face_roll_grades_v4";
    const DEFAULT_ROSTERS = {
      "ป.1": Array.from({ length: 15 }, (_, i) => ({ no: i + 1, name: `นักเรียน ป.1 คนที่ ${i + 1}`, absent: false })),
      "ป.2": Array.from({ length: 15 }, (_, i) => ({ no: i + 1, name: `นักเรียน ป.2 คนที่ ${i + 1}`, absent: false })),
      "ป.3": [
        { no: 1, name: "เกรซ", absent: false },
        { no: 2, name: "ภีมชาย", absent: false },
        { no: 3, name: "พริมหญิง", absent: false },
        { no: 4, name: "กวิน", absent: false },
        { no: 5, name: "เชฟ", absent: false },
        { no: 6, name: "เจ้านาย", absent: false },
        { no: 7, name: "เอมีน", absent: false },
        { no: 8, name: "เอิร์ธ", absent: false },
        { no: 9, name: "ศิลา", absent: false },
        { no: 10, name: "ยอดเงิน", absent: false },
        { no: 11, name: "สิงโต", absent: false }
      ],
      "ป.4": Array.from({ length: 15 }, (_, i) => ({ no: i + 1, name: `นักเรียน ป.4 คนที่ ${i + 1}`, absent: false })),
      "ป.5": Array.from({ length: 15 }, (_, i) => ({ no: i + 1, name: `นักเรียน ป.5 คนที่ ${i + 1}`, absent: false })),
      "ป.6": Array.from({ length: 15 }, (_, i) => ({ no: i + 1, name: `นักเรียน ป.6 คนที่ ${i + 1}`, absent: false }))
    };

    const video = document.getElementById("video");
    const canvas = document.getElementById("overlay");
    const ctx = canvas.getContext("2d");
    const snap = document.getElementById("snap");
    const gradeSelect = document.getElementById("gradeSelect");
    const statusEl = document.getElementById("status");
    const rosterEl = document.getElementById("roster");
    const pickedLine = document.getElementById("pickedLine");
    const historyEl = document.getElementById("history");
    const jsonEditor = document.getElementById("jsonEditor");
    const noRepeatEl = document.getElementById("noRepeat");
    const modal = document.getElementById("modal");

    let stream = null, facingMode = "user", faceCount = 0, cards = [];

    function cloneList(g) {
      return (DEFAULT_ROSTERS[g] || []).map(x => ({ ...x }));
    }

    function loadState() {
      try {
        const parsed = JSON.parse(localStorage.getItem(STORAGE_KEY));
        if (parsed && parsed.grades && GRADES.every(g => parsed.grades[g])) {
          return parsed;
        }
      } catch {}
      return {
        currentGrade: "ป.3",
        grades: Object.fromEntries(GRADES.map(g => [g, { list: cloneList(g), picked: [] }]))
      };
    }

    let state = loadState();
    function saveState() { try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch {} }
    function curGrade() {
      const g = gradeSelect.value;
      if (!state.grades[g]) state.grades[g] = { list: cloneList(g), picked: [] };
      return state.grades[g];
    }

    function updateFaceStatus(textOverride) {
      if (textOverride) {
        statusEl.textContent = textOverride;
        statusEl.classList.toggle("ok", faceCount > 0);
        return;
      }
      if (faceCount > 0) {
        statusEl.textContent = `พบใบหน้าในกล้องแล้ว (${faceCount} คน) — พร้อมสุ่ม`;
        statusEl.classList.add("ok");
      } else {
        statusEl.textContent = "ยังไม่พบใบหน้าในกล้อง";
        statusEl.classList.remove("ok");
      }
    }

    function makeSnap(grade, student) {
      try {
        if (stream && video.videoWidth > 0 && video.videoHeight > 0) {
          const w = 480, h = Math.round((video.videoHeight / video.videoWidth) * w);
          snap.width = w; snap.height = h;
          const s = snap.getContext("2d");
          if (facingMode === "user") { s.translate(w, 0); s.scale(-1, 1); }
          s.drawImage(video, 0, 0, w, h);
          return snap.toDataURL("image/jpeg", 0.78);
        }
      } catch {}
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 360">
        <rect width="480" height="360" fill="#0f172a"/>
        <text x="240" y="160" text-anchor="middle" font-size="30" fill="#86efac" font-family="sans-serif">${grade}</text>
        <text x="240" y="215" text-anchor="middle" font-size="40" font-weight="bold" fill="#fff" font-family="sans-serif">${student.no}. ${student.name}</text>
      </svg>`;
      return "data:image/svg+xml;charset=utf-8," + encodeURIComponent(svg);
    }

    function render() {
      const g = gradeSelect.value, d = curGrade(), pickedSet = new Set(d.picked);
      rosterEl.innerHTML = d.list.map(s => {
        const cls = s.absent ? "absent" : pickedSet.has(s.no) ? "picked" : "";
        const tag = s.absent ? "ลา/ขาด" : pickedSet.has(s.no) ? "สุ่มแล้ว" : "พร้อม";
        return `<button class="stu ${cls}" data-no="${s.no}"><span>${s.no}. ${s.name}</span><span class="tag">${tag}</span></button>`;
      }).join("");

      rosterEl.querySelectorAll(".stu").forEach(btn => {
        btn.onclick = () => {
          const no = Number(btn.dataset.no);
          const item = d.list.find(x => x.no === no);
          if (!item) return;
          item.absent = !item.absent;
          saveState(); render();
        };
      });

      const pickedNames = d.picked.map(no => d.list.find(x => x.no === no)).filter(Boolean).map(x => `${x.no}. ${x.name}`);
      pickedLine.textContent = `สุ่มแล้ว (${g}): ${pickedNames.length ? pickedNames.join(", ") : "-"}`;

      historyEl.innerHTML = cards.filter(c => c.grade === g)
        .map(c => `<div class="hcard"><img src="${c.img}" alt="${c.label}" /><div>${c.grade} • ${c.label}</div></div>`).join("");

      jsonEditor.value = JSON.stringify(d.list, null, 2);
    }

    async function startCamera() {
      try {
        if (stream) stream.getTracks().forEach(t => t.stop());
        stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode }, audio: false });
        video.srcObject = stream;
        video.style.transform = facingMode === "user" ? "scaleX(-1)" : "none";
        canvas.style.transform = video.style.transform;
        await video.play();
        updateFaceStatus("เปิดกล้องแล้ว กำลังตรวจจับใบหน้า...");
      } catch {
        updateFaceStatus("เปิดกล้องไม่ได้ (ยังใช้โหมดสุ่ม + การ์ดได้)");
      }
    }

    gradeSelect.value = GRADES.includes(state.currentGrade) ? state.currentGrade : "ป.3";
    gradeSelect.onchange = () => { state.currentGrade = gradeSelect.value; saveState(); render(); };
    document.getElementById("btnStart").onclick = startCamera;
    document.getElementById("btnFlip").onclick = async () => { facingMode = facingMode === "user" ? "environment" : "user"; if (stream) await startCamera(); };

    document.getElementById("btnPick").onclick = () => {
      const g = gradeSelect.value, d = curGrade(), pickedSet = new Set(d.picked);
      let pool = d.list.filter(s => !s.absent);
      if (noRepeatEl.checked) pool = pool.filter(s => !pickedSet.has(s.no));
      if (!pool.length) { updateFaceStatus(`${g} สุ่มครบทุกคนในรอบนี้แล้ว`); return; }
      const chosen = pool[Math.floor(Math.random() * pool.length)];
      if (!d.picked.includes(chosen.no)) d.picked.push(chosen.no);
      saveState();

      const label = `${chosen.no}. ${chosen.name}`;
      const img = makeSnap(g, chosen);
      cards.unshift({ grade: g, label, img });

      updateFaceStatus(`สุ่มได้: ${label}`);
      document.getElementById("mSub").textContent = g;
      document.getElementById("mTitle").textContent = label;
      document.getElementById("mImg").src = img;
      modal.classList.add("show");
      render();
    };

    document.getElementById("btnCloseModal").onclick = () => modal.classList.remove("show");
    modal.onclick = (e) => { if (e.target === modal) modal.classList.remove("show"); };

    document.getElementById("btnReset").onclick = () => {
      const g = gradeSelect.value;
      curGrade().picked = [];
      cards = cards.filter(c => c.grade !== g);
      saveState(); render(); updateFaceStatus();
    };

    document.getElementById("btnSaveJson").onclick = () => {
      try {
        const list = JSON.parse(jsonEditor.value);
        if (!Array.isArray(list)) return;
        curGrade().list = list;
        saveState(); render(); updateFaceStatus("บันทึกรายชื่อเรียบร้อย");
      } catch {
        updateFaceStatus("รูปแบบ JSON ไม่ถูกต้อง");
      }
    };

    render();
  </script>

  <script type="module">
    try {
      const { FaceDetector, FilesetResolver } = await import("https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/wasm");
      const vision = await FilesetResolver.forVisionTasks("https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/wasm");
      const detector = await FaceDetector.createFromOptions(vision, {
        baseOptions: {
          modelAssetPath: "https://storage.googleapis.com/mediapipe-models/face_detector/blaze_face_short_range/float16/1/blaze_face_short_range.tflite",
          delegate: "GPU"
        },
        runningMode: "VIDEO"
      });
      const loop = () => {
        if (stream && !video.paused && video.readyState >= 2) {
          canvas.width = video.videoWidth; canvas.height = video.videoHeight;
          const det = detector.detectForVideo(video, performance.now());
          ctx.clearRect(0, 0, canvas.width, canvas.height);
          faceCount = det.detections.length;
          ctx.strokeStyle = "#22c55e"; ctx.lineWidth = 5;
          for (const d of det.detections) {
            const b = d.boundingBox;
            ctx.strokeRect(b.originX, b.originY, b.width, b.height);
          }
          updateFaceStatus();
        }
        requestAnimationFrame(loop);
      };
      requestAnimationFrame(loop);
    } catch {}
  </script>
</body>
</html>
