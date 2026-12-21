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
          <button id="btnOpenAll" class="soft">เปิดทั้งหมด</button>
        </div>
      </div>
      <div id="grid" class="grid"></div>
    </div>

    <div class="box">
      <small style="color:#475569;font-weight:700;">การ์ดที่แคปในรอบนี้</small>
      <div id="history" class="history"></div>
    </div>
  </div>

  <div id="modal" class="modal">
    <div class="card">
      <img id="mImg" alt="การ์ดนักเรียน" />
      <div class="card-body">
        <div id="mGrade" style="font-weight:800;color:#15803d;">ป.3</div>
        <div id="mTitle" class="card-title">เลขที่ -</div>
        <button id="mClose" class="go">คนถัดไป</button>
      </div>
    </div>
  </div>

  <canvas id="snap" style="display:none;"></canvas>

  <script>
    const KEY = "gh_classic_roll_v1";
    const META = {
      "ป.1": { text: "เด็กเล็ก ป.1", bg: "#ffe4e6", sun: "#fef08a", shirt: "#fb7185", headR: 46, bodyH: 92 },
      "ป.2": { text: "ประถมต้น ป.2", bg: "#e0f2fe", sun: "#bbf7d0", shirt: "#38bdf8", headR: 43, bodyH: 112 },
      "ป.3": { text: "ประถมกลาง ป.3", bg: "#e0e7ff", sun: "#fde68a", shirt: "#6366f1", headR: 40, bodyH: 132 },
      "ป.6": { text: "เด็กโต ป.6", bg: "#ccfbf1", sun: "#dbeafe", shirt: "#0f766e", headR: 38, bodyH: 160 }
    };

    const stage = document.getElementById("stage"), stageBg = document.getElementById("stageBg"), video = document.getElementById("video");
    const snap = document.getElementById("snap"), gradeEl = document.getElementById("grade"), countEl = document.getElementById("count");
    const maxActiveEl = document.getElementById("maxActive"), noRepeatEl = document.getElementById("noRepeat"), banner = document.getElementById("banner");
    const grid = document.getElementById("grid"), historyEl = document.getElementById("history");
    const modal = document.getElementById("modal"), mImg = document.getElementById("mImg"), mGrade = document.getElementById("mGrade"), mTitle = document.getElementById("mTitle");

    let stream = null, facing = "user", cards = [];
    const defStore = () => ({
      current: "ป.3",
      grades: {
        "ป.1": { count: 30, picked: [], absent: [] },
        "ป.2": { count: 30, picked: [], absent: [] },
        "ป.3": { count: 30, picked: [], absent: Array.from({ length: 19 }, (_, i) => i + 12) },
        "ป.6": { count: 30, picked: [], absent: [] }
      }
    });
    let store = (() => { try { return JSON.parse(localStorage.getItem(KEY)) || defStore(); } catch { return defStore(); } })();
    const save = () => { try { localStorage.setItem(KEY, JSON.stringify(store)); } catch {} };
    const cur = () => store.grades[gradeEl.value] || (store.grades[gradeEl.value] = { count: 30, picked: [], absent: [] });

    function kidSVG(g) {
      const m = META[g] || META["ป.3"];
      const cx = 400, ground = 475, bodyY = ground - m.bodyH, headY = bodyY - m.headR + 6;
      return `<svg viewBox="0 0 800 450" preserveAspectRatio="xMidYMid slice">
        <rect width="800" height="450" fill="${m.bg}"/>
        <circle cx="660" cy="95" r="115" fill="${m.sun}"/>
        <rect x="0" y="385" width="800" height="65" fill="#fff" opacity=".72"/>
        <rect x="${cx - 90}" y="${bodyY - 45}" width="180" height="${m.bodyH + 55}" rx="32" fill="${m.shirt}"/>
        <circle cx="${cx}" cy="${headY - 45}" r="${m.headR}" fill="#fde68a" stroke="#d97706" stroke-width="5"/>
        <path d="M${cx - m.headR} ${headY - 51} Q${cx} ${headY - m.headR - 92} ${cx + m.headR} ${headY - 51} Z" fill="#0f172a"/>
        <circle cx="${cx - 14}" cy="${headY - 43}" r="6" fill="#0f172a"/><circle cx="${cx + 14}" cy="${headY - 43}" r="6" fill="#0f172a"/>
        <path d="M${cx - 14} ${headY - 27} Q${cx} ${headY - 13} ${cx + 14} ${headY - 27}" fill="none" stroke="#be123c" stroke-width="5" stroke-linecap="round"/>
        <rect x="26" y="24" width="280" height="54" rx="16" fill="#fff" opacity=".92"/>
        <text x="44" y="60" font-size="26" font-weight="900" fill="#0f172a">${g} • ${m.text}</text>
      </svg>`;
    }

    function fallbackImg(g, n) {
      const m = META[g] || META["ป.3"];
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 480"><rect width="640" height="480" fill="${m.bg}"/><circle cx="320" cy="200" r="105" fill="${m.shirt}"/><circle cx="320" cy="175" r="62" fill="#fde68a"/><text x="320" y="425" text-anchor="middle" font-size="54" font-weight="900">${g} เลขที่ ${n}</text></svg>`;
      return "data:image/svg+xml;charset=utf-8," + encodeURIComponent(svg);
    }

    function makeCard(g, n) {
      try {
        if (stream && video.videoWidth > 0 && video.videoHeight > 0) {
          const w = 520, h = Math.round((video.videoHeight / video.videoWidth) * w);
          snap.width = w; snap.height = h;
          const s = snap.getContext("2d");
          if (facing === "user") { s.translate(w, 0); s.scale(-1, 1); }
          s.drawImage(video, 0, 0, w, h);
          return snap.toDataURL("image/jpeg", 0.78);
        }
      } catch {}
      return fallbackImg(g, n);
    }

    function render() {
      const g = gradeEl.value, d = cur(), m = META[g] || META["ป.3"];
      stageBg.innerHTML = kidSVG(g);
      document.getElementById("sub").textContent = `โรงเรียนวัดหนองตะเฆ่ • ${g} (${m.text})`;
      countEl.value = d.count;
      const picked = new Set(d.picked.filter(n => n <= d.count)), absent = new Set(d.absent.filter(n => n <= d.count));
      document.getElementById("sReady").textContent = Array.from({ length: d.count }, (_, i) => i + 1).filter(n => !absent.has(n) && !picked.has(n)).length;
      document.getElementById("sPicked").textContent = picked.size;
      document.getElementById("sAbsent").textContent = absent.size;

      grid.innerHTML = Array.from({ length: d.count }, (_, i) => i + 1).map(n => {
        const cls = absent.has(n) ? "absent" : picked.has(n) ? "picked" : "";
        const tag = absent.has(n) ? "ข้าม" : picked.has(n) ? "✓" : "";
        return `<button class="num ${cls}" data-n="${n}">#${n} ${tag}</button>`;
      }).join("");
      grid.querySelectorAll(".num").forEach(b => b.onclick = () => {
        const n = Number(b.dataset.n);
        d.absent = d.absent.includes(n) ? d.absent.filter(x => x !== n) : [...d.absent, n];
        save(); render();
      });
      historyEl.innerHTML = cards.filter(c => c.g === g).map(c => `<div class="hcard"><img src="${c.img}" /><div>${c.g} • เลขที่ ${c.n}</div></div>`).join("");
    }

    async function startCam() {
      try {
        if (stream) stream.getTracks().forEach(t => t.stop());
        stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: facing }, audio: false });
        video.srcObject = stream;
        video.style.transform = facing === "user" ? "scaleX(-1)" : "none";
        await video.play();
        stage.classList.add("cam-on");
        banner.textContent = "เปิดกล้องแล้ว กดสุ่มได้เลย";
      } catch { banner.textContent = "เปิดกล้องไม่ได้ (โหมดสุ่ม + การ์ดยังใช้ได้)"; }
    }

    gradeEl.value = store.current || "ป.3";
    gradeEl.onchange = () => { store.current = gradeEl.value; save(); render(); };
    countEl.onchange = () => { cur().count = Math.max(1, Math.min(100, Number(countEl.value) || 1)); save(); render(); };
    document.getElementById("btnTrim").onclick = () => {
      const d = cur(), maxN = Math.max(1, Math.min(d.count, Number(maxActiveEl.value) || 1));
      d.absent = [...new Set([...d.absent, ...Array.from({ length: d.count - maxN }, (_, i) => i + maxN + 1)])];
      save(); render(); banner.textContent = `${gradeEl.value} ปรับหน้างานเป็น 1–${maxN} แล้ว`;
    };
    document.getElementById("btnOpenAll").onclick = () => { cur().absent = []; save(); render(); };
    document.getElementById("btnCam").onclick = startCam;
    document.getElementById("btnFlip").onclick = async () => { facing = facing === "user" ? "environment" : "user"; if (stream) await startCam(); };
    document.getElementById("btnPick").onclick = () => {
      const g = gradeEl.value, d = cur(), absent = new Set(d.absent), picked = new Set(d.picked);
      let pool = Array.from({ length: d.count }, (_, i) => i + 1).filter(n => !absent.has(n));
      if (noRepeatEl.checked) pool = pool.filter(n => !picked.has(n));
      if (!pool.length) { banner.textContent = `${g} สุ่มครบแล้ว`; return; }
      const n = pool[Math.floor(Math.random() * pool.length)];
      const img = makeCard(g, n);
      if (!d.picked.includes(n)) d.picked.push(n);
      save();
      cards.unshift({ g, n, img });
      banner.textContent = `${g} — เลขที่ ${n}`;
      mGrade.textContent = g; mTitle.textContent = `เลขที่ ${n}`; mImg.src = img;
      modal.classList.add("show"); render();
    };
    document.getElementById("mClose").onclick = () => modal.classList.remove("show");
    modal.onclick = (e) => { if (e.target === modal) modal.classList.remove("show"); };
    document.getElementById("btnReset").onclick = () => {
      const g = gradeEl.value; cur().picked = []; cards = cards.filter(c => c.g !== g);
      save(); banner.textContent = `ล้างรอบ ${g} แล้ว`; render();
    };
    render();
  </script>
</body>
</html>
