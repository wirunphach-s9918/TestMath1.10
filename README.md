<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>สวนสนุกคณิตศาสตร์ AR รถไฟเหาะ | ป.1 บทที่ 10 (ครูตาว)</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Prompt:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary: #ff5e7e;
      --primary-dark: #d93b5c;
      --secondary: #38bdf8;
      --secondary-dark: #0284c7;
      --accent: #fbbf24;
      --accent-dark: #d97706;
      --success: #22c55e;
      --success-dark: #15803d;
      --purple: #a855f7;
      --purple-dark: #7e22ce;
      --bg-card: rgba(255, 255, 255, 0.94);
      --text-main: #1e293b;
      --text-muted: #64748b;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    body, html {
      width: 100%;
      height: 100dvh;
      overflow: hidden;
      font-family: 'Prompt', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
      color: var(--text-main);
      background: #0f172a;
    }

    /* AR Camera Video Layer */
    #arVideo {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      z-index: 0;
      display: none;
    }
    body.ar-active #arVideo {
      display: block;
    }

    /* 3D Roller Coaster Canvas Layer */
    #coasterCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
      display: block;
    }

    /* UI Overlay Layer */
    #uiLayer {
      position: fixed;
      inset: 0;
      z-index: 10;
      display: flex;
      flex-direction: column;
      pointer-events: none;
    }

    .pointer-auto {
      pointer-events: auto;
    }

    /* Top Navigation / HUD Bar */
    .top-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 14px;
      gap: 8px;
      flex-wrap: wrap;
    }

    .pill-group {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .hud-pill {
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(8px);
      border: 2px solid rgba(255, 255, 255, 0.8);
      border-radius: 999px;
      padding: 6px 14px;
      font-weight: 700;
      font-size: 0.92rem;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      box-shadow: 0 4px 12px rgba(15, 23, 42, 0.18);
      color: var(--text-main);
    }

    .icon-btn {
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(8px);
      border: 2px solid #e2e8f0;
      border-bottom: 4px solid #cbd5e1;
      border-radius: 999px;
      padding: 6px 12px;
      font-family: inherit;
      font-weight: 700;
      font-size: 0.85rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      color: var(--text-main);
      transition: transform 0.1s, background 0.2s;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.12);
    }
    .icon-btn:active {
      transform: translateY(2px);
      border-bottom-width: 2px;
    }
    .icon-btn.active {
      background: #fef08a;
      border-color: #f59e0b;
      border-bottom-color: #d97706;
      color: #78350f;
    }
    .icon-btn.ar-on {
      background: #dcfce7;
      border-color: #22c55e;
      border-bottom-color: #15803d;
      color: #14532d;
    }

    /* Screens */
    .screen {
      flex: 1;
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 12px 16px 20px;
      overflow-y: auto;
    }
    .screen.active {
      display: flex;
    }

    /* Lobby Card */
    .lobby-card {
      background: var(--bg-card);
      backdrop-filter: blur(12px);
      border-radius: 28px;
      border: 4px solid #ffffff;
      box-shadow: 0 20px 45px rgba(15, 23, 42, 0.28);
      max-width: 820px;
      width: 100%;
      padding: 22px 24px;
      text-align: center;
      animation: popIn 0.45s cubic-bezier(0.34, 1.56, 0.64, 1);
      max-height: calc(100dvh - 80px);
      overflow-y: auto;
    }

    @keyframes popIn {
      0% { opacity: 0; transform: scale(0.88) translateY(18px); }
      100% { opacity: 1; transform: scale(1) translateY(0); }
    }

    .park-badge {
      display: inline-block;
      background: linear-gradient(135deg, #ff5e7e, #ff9a44);
      color: #fff;
      font-weight: 700;
      font-size: 0.85rem;
      padding: 5px 14px;
      border-radius: 999px;
      margin-bottom: 8px;
      box-shadow: 0 4px 12px rgba(255, 94, 126, 0.35);
    }

    .lobby-title {
      font-size: clamp(1.45rem, 3.6vw, 2.2rem);
      font-weight: 800;
      background: linear-gradient(135deg, #1d4ed8, #9333ea, #ec4899);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      line-height: 1.2;
      margin-bottom: 6px;
    }

    .lobby-subtitle {
      font-size: 0.98rem;
      color: #475569;
      font-weight: 500;
      margin-bottom: 16px;
    }

    /* Difficulty Level Cards */
    .levels-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin-bottom: 16px;
    }

    @media (max-width: 700px) {
      .levels-grid {
        grid-template-columns: 1fr;
      }
    }

    .level-card {
      background: #ffffff;
      border-radius: 20px;
      padding: 14px 12px;
      border: 3px solid #e2e8f0;
      border-bottom: 6px solid #cbd5e1;
      cursor: pointer;
      transition: transform 0.15s, box-shadow 0.15s;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      position: relative;
    }
    .level-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 24px rgba(15, 23, 42, 0.12);
    }
    .level-card:active {
      transform: translateY(2px);
      border-bottom-width: 3px;
    }

    .level-card.easy { border-color: #4ade80; border-bottom-color: #16a34a; background: linear-gradient(180deg, #f0fdf4, #ffffff); }
    .level-card.medium { border-color: #fbbf24; border-bottom-color: #d97706; background: linear-gradient(180deg, #fffbeb, #ffffff); }
    .level-card.hard { border-color: #f43f5e; border-bottom-color: #be123c; background: linear-gradient(180deg, #fff1f2, #ffffff); }

    .level-icon {
      font-size: 2.2rem;
      margin-bottom: 4px;
    }
    .level-tag {
      font-size: 0.78rem;
      font-weight: 700;
      padding: 2px 10px;
      border-radius: 999px;
      margin-bottom: 6px;
    }
    .easy .level-tag { background: #dcfce7; color: #166534; }
    .medium .level-tag { background: #fef3c7; color: #92400e; }
    .hard .level-tag { background: #ffe4e6; color: #9f1239; }

    .level-name {
      font-size: 1.05rem;
      font-weight: 800;
      color: var(--text-main);
      margin-bottom: 4px;
    }
    .level-desc {
      font-size: 0.8rem;
      color: var(--text-muted);
      line-height: 1.35;
      margin-bottom: 8px;
      flex: 1;
    }
    .level-stars {
      font-size: 1.05rem;
      letter-spacing: 2px;
      background: #f8fafc;
      padding: 3px 10px;
      border-radius: 999px;
      border: 1px solid #e2e8f0;
    }

    /* Author Credit Box */
    .credit-box {
      background: linear-gradient(135deg, #eff6ff, #f5f3ff);
      border: 2px dashed #93c5fd;
      border-radius: 16px;
      padding: 10px 16px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      flex-wrap: wrap;
    }
    .credit-avatar {
      width: 42px;
      height: 42px;
      border-radius: 50%;
      background: linear-gradient(135deg, #6366f1, #ec4899);
      color: white;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.3rem;
      flex-shrink: 0;
      box-shadow: 0 4px 10px rgba(99, 102, 241, 0.3);
    }
    .credit-text {
      text-align: left;
      font-size: 0.85rem;
      line-height: 1.35;
    }
    .credit-text strong {
      color: #1e3a8a;
      font-size: 0.92rem;
    }

    /* Game Screen Layout */
    #gameScreen {
      justify-content: space-between;
      padding-top: 4px;
      padding-bottom: 14px;
    }

    .coaster-status-banner {
      background: rgba(15, 23, 42, 0.72);
      backdrop-filter: blur(6px);
      color: #fff;
      padding: 6px 18px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.92rem;
      border: 2px solid rgba(255, 255, 255, 0.25);
      display: inline-flex;
      align-items: center;
      gap: 8px;
      transition: transform 0.2s;
    }

    .progress-track {
      width: min(360px, 85vw);
      height: 12px;
      background: rgba(255, 255, 255, 0.35);
      border-radius: 999px;
      overflow: hidden;
      border: 2px solid rgba(255, 255, 255, 0.8);
      margin-top: 6px;
    }
    .progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #4ade80, #fbbf24, #ff5e7e);
      border-radius: 999px;
      transition: width 0.4s ease;
    }

    /* Question Panel */
    .question-container {
      width: 100%;
      max-width: 720px;
      margin: auto auto 0;
      background: rgba(255, 255, 255, 0.93);
      backdrop-filter: blur(12px);
      border-radius: 26px;
      border: 4px solid #ffffff;
      box-shadow: 0 18px 40px rgba(15, 23, 42, 0.32);
      padding: 16px 18px;
      transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1), opacity 0.25s;
    }
    .question-container.riding-hide {
      opacity: 0;
      transform: translateY(60px) scale(0.92);
      pointer-events: none;
    }

    .q-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 8px;
    }
    .q-topic-badge {
      background: #e0f2fe;
      color: #0369a1;
      font-weight: 700;
      font-size: 0.78rem;
      padding: 4px 10px;
      border-radius: 999px;
    }

    .speak-btn {
      background: #fef3c7;
      border: 2px solid #f59e0b;
      border-bottom: 3px solid #d97706;
      color: #92400e;
      border-radius: 999px;
      padding: 4px 10px;
      font-family: inherit;
      font-weight: 700;
      font-size: 0.8rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 4px;
    }
    .speak-btn:active {
      transform: translateY(1px);
    }

    .q-text {
      font-size: clamp(1.08rem, 2.6vw, 1.35rem);
      font-weight: 700;
      color: #0f172a;
      text-align: center;
      line-height: 1.35;
      margin-bottom: 10px;
    }
    .q-text-en {
      font-size: 0.88rem;
      font-weight: 600;
      color: #6366f1;
      text-align: center;
      margin-top: -6px;
      margin-bottom: 10px;
    }

    /* Visual IPST Manipulatives Box */
    .visual-stage {
      background: #f8fafc;
      border: 2px solid #e2e8f0;
      border-radius: 18px;
      padding: 10px 12px;
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-wrap: wrap;
      gap: 10px;
      min-height: 76px;
    }

    /* Tens rod & unit cubes */
    .tens-rod {
      display: flex;
      flex-direction: column;
      gap: 1px;
      background: #0284c7;
      padding: 3px;
      border-radius: 5px;
      box-shadow: 0 3px 0 #0369a1;
    }
    .ten-cell {
      width: 14px;
      height: 5px;
      background: #38bdf8;
      border-radius: 1px;
    }
    .units-group {
      display: flex;
      flex-wrap: wrap;
      gap: 4px;
      max-width: 90px;
      align-items: flex-end;
    }
    .unit-cube {
      width: 15px;
      height: 15px;
      background: #fbbf24;
      border: 2px solid #d97706;
      border-radius: 4px;
      box-shadow: 0 2px 0 #b45309;
    }

    /* Bundle of 10 balloons */
    .ten-bundle {
      background: linear-gradient(135deg, #fce7f3, #fbcfe8);
      border: 2px solid #f472b6;
      border-radius: 14px;
      padding: 6px 10px;
      font-weight: 800;
      color: #be185d;
      font-size: 0.95rem;
      display: inline-flex;
      flex-direction: column;
      align-items: center;
      box-shadow: 0 3px 0 #ec4899;
    }

    /* Big Number Display / Compare / Pattern */
    .big-math-box {
      font-size: clamp(1.5rem, 4vw, 2.2rem);
      font-weight: 800;
      color: #1e293b;
      background: #ffffff;
      border: 3px solid #cbd5e1;
      border-radius: 16px;
      padding: 6px 18px;
      box-shadow: 0 4px 0 #cbd5e1;
    }
    .compare-slot {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 50px;
      height: 50px;
      border: 3px dashed #f59e0b;
      border-radius: 14px;
      background: #fef3c7;
      color: #d97706;
      font-weight: 800;
      font-size: 1.6rem;
    }
    .train-car {
      background: linear-gradient(180deg, #38bdf8, #0284c7);
      color: white;
      font-weight: 800;
      font-size: 1.25rem;
      padding: 8px 14px;
      border-radius: 14px;
      border-bottom: 4px solid #0369a1;
      position: relative;
    }
    .train-car.mystery {
      background: linear-gradient(180deg, #fbbf24, #d97706);
      border-bottom-color: #b45309;
      animation: pulse 1.2s infinite;
    }
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.07); }
    }

    /* Choices Grid */
    .choices-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
    }
    .choices-grid.cols-3 {
      grid-template-columns: repeat(3, 1fr);
    }

    .choice-btn {
      background: #ffffff;
      border: 3px solid #cbd5e1;
      border-bottom: 6px solid #94a3b8;
      border-radius: 18px;
      padding: 12px 10px;
      font-family: inherit;
      font-size: clamp(1.02rem, 2.5vw, 1.28rem);
      font-weight: 700;
      color: #1e293b;
      cursor: pointer;
      transition: transform 0.1s, background 0.15s;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      min-height: 54px;
    }
    .choice-btn:hover:not(:disabled) {
      background: #f0f9ff;
      border-color: #38bdf8;
      border-bottom-color: #0284c7;
    }
    .choice-btn:active:not(:disabled) {
      transform: translateY(3px);
      border-bottom-width: 3px;
    }
    .choice-btn.correct {
      background: #dcfce7 !important;
      border-color: #22c55e !important;
      border-bottom-color: #15803d !important;
      color: #14532d !important;
    }
    .choice-btn.wrong {
      background: #ffe4e6 !important;
      border-color: #f43f5e !important;
      border-bottom-color: #be123c !important;
      color: #881337 !important;
      animation: shake 0.35s;
    }
    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-6px); }
      75% { transform: translateX(6px); }
    }

    /* Feedback Banner */
    .feedback-box {
      margin-top: 10px;
      padding: 8px 14px;
      border-radius: 14px;
      font-weight: 600;
      font-size: 0.92rem;
      text-align: center;
      display: none;
    }
    .feedback-box.ok {
      display: block;
      background: #dcfce7;
      color: #166534;
      border: 2px solid #86efac;
    }
    .feedback-box.err {
      display: block;
      background: #fff7ed;
      color: #9a3412;
      border: 2px solid #fdba74;
    }

    /* Result Modal */
    .result-card {
      background: var(--bg-card);
      backdrop-filter: blur(12px);
      border-radius: 28px;
      border: 4px solid #ffffff;
      box-shadow: 0 20px 45px rgba(15, 23, 42, 0.3);
      max-width: 520px;
      width: 100%;
      padding: 24px;
      text-align: center;
      animation: popIn 0.45s cubic-bezier(0.34, 1.56, 0.64, 1);
    }
    .result-stars {
      font-size: 3rem;
      margin: 8px 0;
      letter-spacing: 6px;
    }
    .stats-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin: 14px 0 18px;
    }
    .stat-box {
      background: #f8fafc;
      border: 2px solid #e2e8f0;
      border-radius: 16px;
      padding: 10px 6px;
    }
    .stat-val {
      font-size: 1.35rem;
      font-weight: 800;
      color: #0284c7;
    }
    .stat-lbl {
      font-size: 0.75rem;
      color: #64748b;
      font-weight: 600;
    }

    .action-btns {
      display: flex;
      gap: 10px;
      justify-content: center;
      flex-wrap: wrap;
    }
    .btn-primary {
      background: linear-gradient(135deg, #ff5e7e, #f43f5e);
      color: white;
      border: none;
      border-bottom: 5px solid #be123c;
      border-radius: 16px;
      padding: 12px 22px;
      font-family: inherit;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
    }
    .btn-primary:active { transform: translateY(2px); border-bottom-width: 3px; }

    .btn-secondary {
      background: #e2e8f0;
      color: #1e293b;
      border: none;
      border-bottom: 5px solid #94a3b8;
      border-radius: 16px;
      padding: 12px 22px;
      font-family: inherit;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
    }
    .btn-secondary:active { transform: translateY(2px); border-bottom-width: 3px; }

    /* Toast Notification */
    #toast {
      position: fixed;
      top: 64px;
      left: 50%;
      transform: translateX(-50%) translateY(-20px);
      background: rgba(15, 23, 42, 0.9);
      color: #fff;
      padding: 8px 18px;
      border-radius: 999px;
      font-size: 0.88rem;
      font-weight: 600;
      z-index: 100;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s, transform 0.25s;
      text-align: center;
      max-width: 90vw;
    }
    #toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    .hidden { display: none !important; }
  </style>
</head>
<body>

  <!-- Live AR Camera Feed -->
  <video id="arVideo" autoplay playsinline muted></video>

  <!-- 3D Roller Coaster & Amusement Park Canvas -->
  <canvas id="coasterCanvas"></canvas>

  <!-- Toast Message -->
  <div id="toast"></div>

  <!-- UI Overlay -->
  <div id="uiLayer">
    <!-- Top HUD -->
    <div class="top-bar pointer-auto">
      <div class="pill-group">
        <button id="homeBtn" class="icon-btn hidden" onclick="goHome()">🏠 กลับหน้าหลัก</button>
        <div id="hudStats" class="pill-group hidden">
          <div class="hud-pill">❤️ <span id="heartsVal">3</span></div>
          <div class="hud-pill">⭐ <span id="scoreVal">0</span></div>
          <div class="hud-pill" id="comboPill">🔥 x<span id="comboVal">0</span></div>
        </div>
      </div>

      <div class="pill-group">
        <button id="arToggleBtn" class="icon-btn" onclick="toggleAR()">📷 เปิดกล้อง AR</button>
        <button id="mepToggleBtn" class="icon-btn" onclick="toggleMEP()">🇬🇧 MEP: ปิด</button>
        <button id="soundToggleBtn" class="icon-btn active" onclick="toggleSound()">🔊 เสียง: เปิด</button>
      </div>
    </div>

    <!-- LOBBY SCREEN -->
    <div id="lobbyScreen" class="screen active">
      <div class="lobby-card pointer-auto">
        <div class="park-badge">🎢 สวนสนุกคณิตศาสตร์ AR | หลักสูตร สสวท. ป.1 บทที่ 10</div>
        <h1 class="lobby-title">รถไฟเหาะตะลุยจำนวนนับ 1–100</h1>
        <p class="lobby-subtitle" id="lobbySubtitle">
          เลือกขบวนรถไฟเหาะตามระดับความยากง่าย แล้วตอบคำถามเพื่อเร่งความเร็วตีลังกา!
        </p>

        <div class="levels-grid">
          <!-- Easy -->
          <div class="level-card easy" onclick="startGame('easy')">
            <div class="level-icon">🚂</div>
            <span class="level-tag">ระดับง่าย • Easy</span>
            <div class="level-name">ด่าน 1: รถไฟเหาะแสนสนุก</div>
            <div class="level-desc">
              • การนับทีละ 10 และ 1–100<br>
              • ตัวเลขฮินดูอารบิก เลขไทย ตัวหนังสือ<br>
              • จำนวนก่อนหน้าและถัดไป
            </div>
            <div class="level-stars" id="stars-easy">☆☆☆</div>
          </div>

          <!-- Medium -->
          <div class="level-card medium" onclick="startGame('medium')">
            <div class="level-icon">🎢</div>
            <span class="level-tag">ระดับปานกลาง • Medium</span>
            <div class="level-name">ด่าน 2: ตีลังกาท้าทาย</div>
            <div class="level-desc">
              • หลักสิบ หลักหน่วย และค่าของเลขโดด<br>
              • การเขียนในรูปกระจาย (เช่น 50 + 8)<br>
              • การเปรียบเทียบจำนวน (&lt;, &gt;, =)
            </div>
            <div class="level-stars" id="stars-medium">☆☆☆</div>
          </div>

          <!-- Hard -->
          <div class="level-card hard" onclick="startGame('hard')">
            <div class="level-icon">🚀</div>
            <span class="level-tag">ระดับยาก • Hard</span>
            <div class="level-name">ด่าน 3: ซุปเปอร์เอ็กซ์ตรีม</div>
            <div class="level-desc">
              • การเรียงลำดับจำนวน 1–100<br>
              • แบบรูปของจำนวน (±1 และ ±10)<br>
              • โจทย์ปัญหาและปริศนาจำนวนนับ
            </div>
            <div class="level-stars" id="stars-hard">☆☆☆</div>
          </div>
        </div>

        <!-- Author Credit -->
        <div class="credit-box">
          <div class="credit-avatar">👩‍🏫</div>
          <div class="credit-text">
            <strong>ผู้จัดทำ: นางวิรัลพัชษ์ สว่างเดือน</strong><br>
            ครูผู้สอนวิชาคณิตศาสตร์ สาย MEP • ชั้นประถมศึกษาปีที่ 1 (บทที่ 10 ตามหลักสูตร สสวท.)
          </div>
        </div>
      </div>
    </div>

    <!-- GAMEPLAY SCREEN -->
    <div id="gameScreen" class="screen">
      <div style="display:flex; flex-direction:column; align-items:center;">
        <div class="coaster-status-banner" id="rideBanner">
          🎢 สถานีที่ <span id="qIndexVal">1</span> / <span id="qTotalVal">10</span> • ความเร็ว <span id="speedVal">45</span> กม./ชม.
        </div>
        <div class="progress-track">
          <div class="progress-fill" id="progressFill"></div>
        </div>
      </div>

      <div class="question-container pointer-auto" id="questionCard">
        <div class="q-header">
          <span class="q-topic-badge" id="qTopic">การนับทีละ 10</span>
          <button class="speak-btn" onclick="speakCurrentQuestion()">🔊 ฟังโจทย์</button>
        </div>

        <div class="q-text" id="qText">กำลังเตรียมรางรถไฟเหาะ...</div>
        <div class="q-text-en hidden" id="qTextEn"></div>

        <div class="visual-stage" id="visualStage"></div>

        <div class="choices-grid" id="choicesGrid"></div>

        <div class="feedback-box" id="feedbackBox"></div>
      </div>
    </div>

    <!-- RESULT SCREEN -->
    <div id="resultScreen" class="screen">
      <div class="result-card pointer-auto">
        <div class="park-badge" id="resultBadge">🏁 จบการเดินทาง!</div>
        <h2 style="font-size:1.6rem; font-weight:800; color:#0f172a;" id="resultTitle">ยอดเยี่ยมมาก!</h2>
        <div class="result-stars" id="resultStars">⭐⭐⭐</div>
        <p style="color:#475569; font-size:0.95rem;" id="resultMsg">ขบวนรถไฟเหาะเข้าสู่สถานีอย่างปลอดภัย!</p>

        <div class="stats-row">
          <div class="stat-box">
            <div class="stat-val" id="resScore">0</div>
            <div class="stat-lbl">คะแนนรวม</div>
          </div>
          <div class="stat-box">
            <div class="stat-val" id="resCorrect">0/10</div>
            <div class="stat-lbl">ตอบถูก</div>
          </div>
          <div class="stat-box">
            <div class="stat-val" id="resBestCombo">0</div>
            <div class="stat-lbl">คอมโบสูงสุด</div>
          </div>
        </div>

        <div class="action-btns">
          <button class="btn-primary" onclick="replayLevel()">🔄 เล่นด่านนี้อีกครั้ง</button>
          <button class="btn-secondary" onclick="goHome()">🎢 เลือกด่านอื่น</button>
        </div>

        <div style="margin-top:14px; font-size:0.78rem; color:#64748b;">
          ผู้จัดทำ: นางวิรัลพัชษ์ สว่างเดือน (ครูผู้สอนวิชาคณิตศาสตร์ สาย MEP)
        </div>
      </div>
    </div>
  </div>

<script>
/* =========================================================
   1. AUDIO ENGINE (Web Audio API - Zero external files)
   ========================================================= */
let audioCtx = null;
let soundEnabled = true;

function initAudio() {
  if (!audioCtx) {
    const AudioContext = window.AudioContext || window.webkitAudioContext;
    if (AudioContext) audioCtx = new AudioContext();
  }
  if (audioCtx && audioCtx.state === 'suspended') {
    audioCtx.resume();
  }
}

function playTone(freq, type, duration, vol = 0.15, delay = 0) {
  if (!soundEnabled) return;
  initAudio();
  if (!audioCtx) return;
  const now = audioCtx.currentTime + delay;
  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();
  osc.type = type;
  osc.frequency.setValueAtTime(freq, now);
  gain.gain.setValueAtTime(vol, now);
  gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
  osc.connect(gain);
  gain.connect(audioCtx.destination);
  osc.start(now);
  osc.stop(now + duration);
}

function sfxCorrect() {
  playTone(523.25, 'triangle', 0.12, 0.18, 0);
  playTone(659.25, 'triangle', 0.12, 0.18, 0.08);
  playTone(783.99, 'triangle', 0.18, 0.2, 0.16);
  playTone(1046.5, 'sine', 0.3, 0.2, 0.25);
}

function sfxWrong() {
  playTone(260, 'sawtooth', 0.16, 0.1, 0);
  playTone(210, 'sawtooth', 0.22, 0.1, 0.14);
}

function sfxBoost() {
  if (!soundEnabled) return;
  initAudio();
  if (!audioCtx) return;
  const now = audioCtx.currentTime;
  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();
  osc.type = 'sine';
  osc.frequency.setValueAtTime(180, now);
  osc.frequency.exponentialRampToValueAtTime(640, now + 0.55);
  gain.gain.setValueAtTime(0.12, now);
  gain.gain.exponentialRampToValueAtTime(0.001, now + 0.6);
  osc.connect(gain);
  gain.connect(audioCtx.destination);
  osc.start(now);
  osc.stop(now + 0.6);
}

function sfxWin() {
  const notes = [523.25, 659.25, 783.99, 1046.5, 783.99, 1046.5];
  const times = [0, 0.12, 0.24, 0.36, 0.52, 0.65];
  notes.forEach((n, i) => playTone(n, 'triangle', 0.25, 0.18, times[i]));
}

function toggleSound() {
  soundEnabled = !soundEnabled;
  const btn = document.getElementById('soundToggleBtn');
  btn.textContent = soundEnabled ? '🔊 เสียง: เปิด' : '🔇 เสียง: ปิด';
  btn.classList.toggle('active', soundEnabled);
  if (!soundEnabled && 'speechSynthesis' in window) {
    window.speechSynthesis.cancel();
  }
}

/* =========================================================
   2. THAI & MEP SPEECH SYNTHESIS
   ========================================================= */
let mepMode = false;

function toggleMEP() {
  mepMode = !mepMode;
  const btn = document.getElementById('mepToggleBtn');
  btn.textContent = mepMode ? '🇬🇧 MEP: เปิด (TH+EN)' : '🇬🇧 MEP: ปิด';
  btn.classList.toggle('active', mepMode);

  const sub = document.getElementById('lobbySubtitle');
  sub.textContent = mepMode
    ? 'เลือกขบวนรถไฟเหาะตามระดับความยากง่าย • Choose your Roller Coaster level (Counting 1–100)!'
    : 'เลือกขบวนรถไฟเหาะตามระดับความยากง่าย แล้วตอบคำถามเพื่อเร่งความเร็วตีลังกา!';

  if (currentQuestion && document.getElementById('gameScreen').classList.contains('active')) {
    const enEl = document.getElementById('qTextEn');
    if (mepMode && currentQuestion.textEn) {
      enEl.textContent = currentQuestion.textEn;
      enEl.classList.remove('hidden');
    } else {
      enEl.classList.add('hidden');
    }
  }
}

function speakText(text, lang = 'th-TH') {
  if (!soundEnabled || !('speechSynthesis' in window)) return;
  try {
    window.speechSynthesis.cancel();
    const u = new SpeechSynthesisUtterance(text);
    u.lang = lang;
    u.rate = 0.95;
    window.speechSynthesis.speak(u);
  } catch (e) {}
}

function speakCurrentQuestion() {
  if (!currentQuestion) return;
  const clean = currentQuestion.speakTh || currentQuestion.textTh.replace(/[<>=?]/g, ' ');
  speakText(clean, 'th-TH');
}

/* =========================================================
   3. AR CAMERA & DEVICE PARALLAX
   ========================================================= */
let arStream = null;
let arActive = false;
let lookOffsetX = 0;
let lookOffsetY = 0;

window.addEventListener('mousemove', (e) => {
  lookOffsetX = ((e.clientX / window.innerWidth) - 0.5) * 40;
  lookOffsetY = ((e.clientY / window.innerHeight) - 0.5) * 24;
});

if (window.DeviceOrientationEvent) {
  window.addEventListener('deviceorientation', (e) => {
    if (e.gamma !== null && e.beta !== null) {
      lookOffsetX = Math.max(-45, Math.min(45, e.gamma * 1.2));
      lookOffsetY = Math.max(-25, Math.min(25, (e.beta - 45) * 0.8));
    }
  });
}

async function toggleAR() {
  const btn = document.getElementById('arToggleBtn');
  const video = document.getElementById('arVideo');

  if (arActive) {
    if (arStream) {
      arStream.getTracks().forEach(t => t.stop());
      arStream = null;
    }
    video.srcObject = null;
    arActive = false;
    document.body.classList.remove('ar-active');
    btn.textContent = '📷 เปิดกล้อง AR';
    btn.classList.remove('ar-on');
    showToast('สลับเป็นโหมดสวนสนุกเสมือน 3D แล้ว');
    return;
  }

  if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
    showToast('อุปกรณ์หรือเบราว์เซอร์นี้ไม่รองรับกล้อง AR (กำลังใช้โหมดสวนสนุก 3D)');
    return;
  }

  try {
    arStream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: { ideal: 'environment' } },
      audio: false
    });
    video.srcObject = arStream;
    await video.play();
    arActive = true;
    document.body.classList.add('ar-active');
    btn.textContent = '📷 กล้อง AR: เปิดอยู่';
    btn.classList.add('ar-on');
    showToast('เปิดกล้อง AR สำเร็จ! ส่องไปรอบห้องเพื่อดูรถไฟเหาะได้เลย');
  } catch (err) {
    showToast('ไม่สามารถเปิดกล้องได้ (ต้องอนุญาตสิทธิ์กล้อง หรือใช้งานผ่าน HTTPS)');
  }
}

function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  clearTimeout(t._timer);
  t._timer = setTimeout(() => t.classList.remove('show'), 3200);
}

/* =========================================================
   4. 3D ROLLER COASTER & AMUSEMENT PARK CANVAS ENGINE
   ========================================================= */
const canvas = document.getElementById('coasterCanvas');
const ctx = canvas.getContext('2d');

let cw = 0, ch = 0, dpr = 1;
function resizeCanvas() {
  dpr = Math.min(window.devicePixelRatio || 1, 2);
  cw = window.innerWidth;
  ch = window.innerHeight;
  canvas.width = cw * dpr;
  canvas.height = ch * dpr;
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
}
window.addEventListener('resize', resizeCanvas);
resizeCanvas();

// Coaster physics state
const coaster = {
  s: 0,
  speed: 0.22,
  targetSpeed: 0.22,
  boostTimer: 0,
  loopPhase: 0,
  isRidingBetweenQuestions: false,
  particles: [],
  clouds: Array.from({ length: 7 }, (_, i) => ({
    x: Math.random() * 1400,
    y: 50 + Math.random() * 150,
    scale: 0.6 + Math.random() * 0.8,
    speed: 0.2 + Math.random() * 0.25
  })),
  balloons: Array.from({ length: 6 }, (_, i) => ({
    x: 0.1 + i * 0.16,
    y: 0.2 + (i % 3) * 0.1,
    color: ['#ff5e7e', '#fbbf24', '#38bdf8', '#a855f7', '#4ade80', '#fb923c'][i],
    phase: i * 1.1
  }))
};

function trackX(s) {
  return Math.sin(s * 0.11) * 6.5 + Math.sin(s * 0.045) * 4.5;
}
function trackY(s) {
  return Math.sin(s * 0.14) * 3.8 + Math.cos(s * 0.06) * 2.2;
}

function spawnConfetti(count = 36) {
  const colors = ['#ff5e7e', '#fbbf24', '#38bdf8', '#4ade80', '#a855f7', '#ffffff'];
  for (let i = 0; i < count; i++) {
    coaster.particles.push({
      x: cw * 0.5 + (Math.random() - 0.5) * 160,
      y: ch * 0.45 + (Math.random() - 0.5) * 80,
      vx: (Math.random() - 0.5) * 14,
      vy: -Math.random() * 12 - 3,
      size: 6 + Math.random() * 7,
      color: colors[i % colors.length],
      life: 1,
      rot: Math.random() * Math.PI * 2
    });
  }
}

function drawFerrisWheel(cx, cy, radius, angle) {
  ctx.save();
  ctx.translate(cx, cy);

  // Support legs
  ctx.strokeStyle = arActive ? 'rgba(255,255,255,0.85)' : '#475569';
  ctx.lineWidth = 4;
  ctx.beginPath();
  ctx.moveTo(0, 0);
  ctx.lineTo(-radius * 0.55, radius * 1.15);
  ctx.moveTo(0, 0);
  ctx.lineTo(radius * 0.55, radius * 1.15);
  ctx.stroke();

  // Outer rim
  ctx.strokeStyle = '#ff5e7e';
  ctx.lineWidth = 5;
  ctx.beginPath();
  ctx.arc(0, 0, radius, 0, Math.PI * 2);
  ctx.stroke();

  ctx.strokeStyle = '#fbbf24';
  ctx.lineWidth = 2.5;
  ctx.beginPath();
  ctx.arc(0, 0, radius * 0.72, 0, Math.PI * 2);
  ctx.stroke();

  // Spokes & Cabins
  const spokes = 10;
  const cabinColors = ['#38bdf8', '#fbbf24', '#4ade80', '#a855f7', '#ff5e7e'];
  for (let i = 0; i < spokes; i++) {
    const a = angle + (i * Math.PI * 2) / spokes;
    const gx = Math.cos(a) * radius;
    const gy = Math.sin(a) * radius;

    ctx.strokeStyle = 'rgba(255,255,255,0.8)';
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(0, 0);
    ctx.lineTo(gx, gy);
    ctx.stroke();

    // Gondola cabin
    ctx.fillStyle = cabinColors[i % cabinColors.length];
    ctx.beginPath();
    ctx.roundRect(gx - 7, gy, 14, 12, 4);
    ctx.fill();
  }

  ctx.fillStyle = '#fbbf24';
  ctx.beginPath();
  ctx.arc(0, 0, 8, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();
}

function renderCoasterFrame(time) {
  const t = time * 0.001;

  // Update coaster speed & position
  coaster.speed += (coaster.targetSpeed - coaster.speed) * 0.08;
  coaster.s += coaster.speed;

  if (coaster.boostTimer > 0) {
    coaster.boostTimer -= 0.016;
    coaster.loopPhase = Math.sin((1 - coaster.boostTimer / 1.4) * Math.PI) * 0.28;
  } else {
    coaster.loopPhase *= 0.9;
  }

  // Clear or Draw Sky
  ctx.clearRect(0, 0, cw, ch);

  if (!arActive) {
    // Cheerful Amusement Park Sky Gradient
    const skyGrad = ctx.createLinearGradient(0, 0, 0, ch);
    skyGrad.addColorStop(0, '#38bdf8');
    skyGrad.addColorStop(0.55, '#bae6fd');
    skyGrad.addColorStop(0.62, '#fde68a');
    skyGrad.addColorStop(1, '#4ade80');
    ctx.fillStyle = skyGrad;
    ctx.fillRect(0, 0, cw, ch);

    // Sun
    const sunX = cw * 0.82 - lookOffsetX * 0.4;
    const sunY = ch * 0.16 - lookOffsetY * 0.3;
    ctx.fillStyle = 'rgba(254, 240, 138, 0.4)';
    ctx.beginPath();
    ctx.arc(sunX, sunY, 54, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = '#fde047';
    ctx.beginPath();
    ctx.arc(sunX, sunY, 36, 0, Math.PI * 2);
    ctx.fill();

    // Drifting Clouds
    ctx.fillStyle = 'rgba(255,255,255,0.85)';
    coaster.clouds.forEach(c => {
      c.x = (c.x + c.speed) % (cw + 220);
      const cx = c.x - 110 - lookOffsetX * 0.5;
      const cy = c.y - lookOffsetY * 0.3;
      ctx.beginPath();
      ctx.arc(cx, cy, 24 * c.scale, 0, Math.PI * 2);
      ctx.arc(cx + 22 * c.scale, cy - 8 * c.scale, 28 * c.scale, 0, Math.PI * 2);
      ctx.arc(cx + 46 * c.scale, cy, 22 * c.scale, 0, Math.PI * 2);
      ctx.fill();
    });

    // Distant Rolling Park Hills
    const horizonY = ch * 0.58 - lookOffsetY * 0.6;
    ctx.fillStyle = '#86efac';
    ctx.beginPath();
    ctx.moveTo(0, ch);
    for (let x = 0; x <= cw + 40; x += 40) {
      ctx.lineTo(x, horizonY + Math.sin(x * 0.008 + coaster.s * 0.02) * 18);
    }
    ctx.lineTo(cw, ch);
    ctx.closePath();
    ctx.fill();
  }

  // Amusement Park Ferris Wheel & Balloons (visible in both AR & Virtual mode!)
  const horizonBase = ch * 0.56 - lookOffsetY * 0.6;
  drawFerrisWheel(cw * 0.16 - lookOffsetX * 0.8, horizonBase - 35, Math.min(cw, ch) * 0.12, t * 0.35);

  // Floating Hot Air Balloons
  coaster.balloons.forEach((b, idx) => {
    const bx = cw * b.x - lookOffsetX * 0.7 + Math.sin(t * 0.6 + b.phase) * 14;
    const by = ch * b.y - lookOffsetY * 0.5 + Math.cos(t * 0.9 + b.phase) * 10;
    ctx.save();
    ctx.fillStyle = b.color;
    ctx.beginPath();
    ctx.arc(bx, by, 16, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = 'rgba(255,255,255,0.35)';
    ctx.beginPath();
    ctx.arc(bx - 5, by - 5, 5, 0, Math.PI * 2);
    ctx.fill();
    ctx.strokeStyle = '#78350f';
    ctx.lineWidth = 1.5;
    ctx.beginPath();
    ctx.moveTo(bx - 5, by + 15);
    ctx.lineTo(bx - 3, by + 23);
    ctx.moveTo(bx + 5, by + 15);
    ctx.lineTo(bx + 3, by + 23);
    ctx.stroke();
    ctx.fillStyle = '#b45309';
    ctx.fillRect(bx - 5, by + 23, 10, 7);
    ctx.restore();
  });

  // 3D Roller Coaster Track Projection
  const camS = coaster.s;
  const camX = trackX(camS);
  const camY = trackY(camS) + 1.45;
  const nextX = trackX(camS + 1.5);
  const nextY = trackY(camS + 1.5) + 1.45;
  const yaw = Math.atan2(nextX - camX, 1.5);
  const pitch = Math.atan2(nextY - camY, 1.5);
  const bank = (nextX - camX) * -0.09 + coaster.loopPhase;

  const fov = Math.min(cw, ch) * 0.88;
  const halfTrack = 1.05;
  const segments = 38;
  const step = 1.3;
  const projected = [];

  for (let i = 1; i <= segments; i++) {
    const dist = i * step;
    const ws = camS + dist;
    const wx = trackX(ws);
    const wy = trackY(ws);

    // Relative to camera
    let dx = wx - camX;
    let dy = wy - camY;
    let dz = dist;

    // Rotate by camera yaw
    const cosY = Math.cos(-yaw), sinY = Math.sin(-yaw);
    const rx = dx * cosY - dz * sinY;
    const rz = dx * sinY + dz * cosY;

    // Rotate by camera pitch
    const cosP = Math.cos(-pitch), sinP = Math.sin(-pitch);
    const ry = dy * cosP - rz * sinP;
    const rz2 = dy * sinP + rz * cosP;

    if (rz2 <= 0.6) continue;
    const scale = fov / rz2;

    // Left & right rails with banking
    const bankCos = Math.cos(bank), bankSin = Math.sin(bank);
    const ldx = rx - halfTrack * bankCos;
    const ldy = ry - halfTrack * bankSin;
    const rdx = rx + halfTrack * bankCos;
    const rdy = ry + halfTrack * bankSin;

    const cxScreen = cw * 0.5 - lookOffsetX;
    const cyScreen = ch * 0.56 - lookOffsetY;

    projected.push({
      s: ws,
      z: rz2,
      scale,
      lx: cxScreen + ldx * scale,
      ly: cyScreen - ldy * scale,
      rx: cxScreen + rdx * scale,
      ry: cyScreen - rdy * scale,
      mx: cxScreen + rx * scale,
      my: cyScreen - ry * scale
    });
  }

  // Draw Track Back-to-Front
  for (let i = projected.length - 1; i >= 0; i--) {
    const p = projected[i];
    const next = projected[i - 1];

    // Support pillars every 4 units
    if (Math.floor(p.s) % 4 === 0) {
      ctx.strokeStyle = arActive ? 'rgba(226,232,240,0.55)' : 'rgba(100,116,139,0.55)';
      ctx.lineWidth = Math.max(2, p.scale * 0.16);
      ctx.beginPath();
      ctx.moveTo(p.mx, p.my);
      ctx.lineTo(p.mx, ch);
      ctx.stroke();
    }

    // Wooden/Steel Cross-Ties
    ctx.strokeStyle = '#f59e0b';
    ctx.lineWidth = Math.max(2, p.scale * 0.14);
    ctx.beginPath();
    ctx.moveTo(p.lx, p.ly);
    ctx.lineTo(p.rx, p.ry);
    ctx.stroke();

    // Cheerful Park Archway Gate every 24 units
    if (Math.floor(p.s) % 24 === 0 && p.z > 4) {
      const archH = p.scale * 2.6;
      ctx.strokeStyle = '#ec4899';
      ctx.lineWidth = Math.max(3, p.scale * 0.22);
      ctx.beginPath();
      ctx.moveTo(p.lx, p.ly);
      ctx.lineTo(p.lx, p.ly - archH * 0.65);
      ctx.quadraticCurveTo(p.mx, p.my - archH * 1.25, p.rx, p.ry - archH * 0.65);
      ctx.lineTo(p.rx, p.ry);
      ctx.stroke();
    }

    // Connect Twin Rails
    if (next) {
      ctx.strokeStyle = '#e11d48';
      ctx.lineWidth = Math.max(3, p.scale * 0.18);
      ctx.beginPath();
      ctx.moveTo(p.lx, p.ly);
      ctx.lineTo(next.lx, next.ly);
      ctx.moveTo(p.rx, p.ry);
      ctx.lineTo(next.rx, next.ry);
      ctx.stroke();

      // Inner rail highlight
      ctx.strokeStyle = '#fda4af';
      ctx.lineWidth = Math.max(1, p.scale * 0.06);
      ctx.beginPath();
      ctx.moveTo(p.lx, p.ly);
      ctx.lineTo(next.lx, next.ly);
      ctx.moveTo(p.rx, p.ry);
      ctx.lineTo(next.rx, next.ry);
      ctx.stroke();
    }
  }

  // Front Roller Coaster Cart Hood / Safety Bar at bottom of screen
  const vib = Math.sin(t * 24) * (coaster.speed * 8);
  ctx.save();
  ctx.translate(0, vib);
  const hoodW = Math.min(460, cw * 0.72);
  const hoodH = 44;
  const hoodX = (cw - hoodW) / 2;
  const hoodY = ch - hoodH + 8;

  const cartGrad = ctx.createLinearGradient(0, hoodY, 0, ch);
  cartGrad.addColorStop(0, '#ff5e7e');
  cartGrad.addColorStop(1, '#be123c');
  ctx.fillStyle = cartGrad;
  ctx.beginPath();
  ctx.roundRect(hoodX, hoodY, hoodW, hoodH + 10, [26, 26, 0, 0]);
  ctx.fill();
  ctx.lineWidth = 4;
  ctx.strokeStyle = '#fde047';
  ctx.stroke();

  // Speed lines during boost!
  if (coaster.boostTimer > 0) {
    ctx.strokeStyle = 'rgba(255, 255, 255, 0.55)';
    ctx.lineWidth = 3;
    for (let i = 0; i < 10; i++) {
      const a = (i / 10) * Math.PI * 2 + t * 4;
      const r1 = Math.min(cw, ch) * 0.34;
      const r2 = Math.min(cw, ch) * 0.55;
      ctx.beginPath();
      ctx.moveTo(cw / 2 + Math.cos(a) * r1, ch / 2 + Math.sin(a) * r1);
      ctx.lineTo(cw / 2 + Math.cos(a) * r2, ch / 2 + Math.sin(a) * r2);
      ctx.stroke();
    }
  }
  ctx.restore();

  // Confetti Particles
  for (let i = coaster.particles.length - 1; i >= 0; i--) {
    const pt = coaster.particles[i];
    pt.x += pt.vx;
    pt.y += pt.vy;
    pt.vy += 0.35;
    pt.life -= 0.018;
    pt.rot += 0.15;
    if (pt.life <= 0) {
      coaster.particles.splice(i, 1);
      continue;
    }
    ctx.save();
    ctx.globalAlpha = pt.life;
    ctx.translate(pt.x, pt.y);
    ctx.rotate(pt.rot);
    ctx.fillStyle = pt.color;
    ctx.fillRect(-pt.size / 2, -pt.size / 2, pt.size, pt.size * 0.65);
    ctx.restore();
  }

  requestAnimationFrame(renderCoasterFrame);
}
requestAnimationFrame(renderCoasterFrame);

/* =========================================================
   5. THAI NUMBER HELPERS (สสวท. ป.1 Standard)
   ========================================================= */
const THAI_DIGITS = ['๐', '๑', '๒', '๓', '๔', '๕', '๖', '๗', '๘', '๙'];
const THAI_WORDS = ['ศูนย์', 'หนึ่ง', 'สอง', 'สาม', 'สี่', 'ห้า', 'หก', 'เจ็ด', 'แปด', 'เก้า'];

function toThaiNumeral(n) {
  return String(n).split('').map(ch => THAI_DIGITS[Number(ch)] ?? ch).join('');
}

function toThaiWord(n) {
  if (n === 0) return 'ศูนย์';
  if (n === 100) return 'หนึ่งร้อย';
  if (n < 10) return THAI_WORDS[n];
  const t = Math.floor(n / 10);
  const u = n % 10;
  let res = '';
  if (t === 1) res = 'สิบ';
  else if (t === 2) res = 'ยี่สิบ';
  else res = THAI_WORDS[t] + 'สิบ';

  if (u === 1) res += 'เอ็ด';
  else if (u > 1) res += THAI_WORDS[u];
  return res;
}

function randInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

function shuffle(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

function uniqueChoices(correct, poolGenerator) {
  const set = new Set([String(correct)]);
  let guard = 0;
  while (set.size < 4 && guard < 60) {
    guard++;
    const cand = String(poolGenerator());
    if (cand && cand !== String(correct)) set.add(cand);
  }
  return shuffle(Array.from(set));
}

function renderBase10Blocks(n) {
  const t = Math.floor(n / 10);
  const u = n % 10;
  let html = '';
  for (let i = 0; i < t; i++) {
    html += `<div class="tens-rod">${'<div class="ten-cell"></div>'.repeat(10)}</div>`;
  }
  if (u > 0) {
    html += `<div class="units-group">${'<div class="unit-cube"></div>'.repeat(u)}</div>`;
  }
  return html;
}

/* =========================================================
   6. QUESTION GENERATORS (สสวท. ป.1 บทที่ 10)
   ========================================================= */
function generateQuestions(difficulty) {
  const qs = [];
  const total = 10;

  for (let i = 0; i < total; i++) {
    if (difficulty === 'easy') {
      const type = i % 4;
      if (type === 0) {
        // Counting by 10s
        const tens = randInt(2, 10);
        const ans = tens * 10;
        let visual = '';
        for (let b = 0; b < tens; b++) {
          visual += `<div class="ten-bundle">🎈 10</div>`;
        }
        qs.push({
          topic: 'การนับทีละ 10',
          textTh: 'มีลูกโป่งทั้งหมดกี่ลูก? (ลองนับทีละ 10)',
          textEn: 'How many balloons in total? (Count by 10s)',
          visualHtml: visual,
          choices: uniqueChoices(ans, () => randInt(1, 10) * 10),
          answer: String(ans),
          explain: `นับทีละ 10 จำนวน ${tens} กลุ่ม ได้ ${ans} (${toThaiWord(ans)})`
        });
      } else if (type === 1) {
        // Base-10 blocks (11-99)
        const n = randInt(12, 89);
        const swapped = (n % 10) * 10 + Math.floor(n / 10);
        qs.push({
          topic: 'นับจำนวน 1–100',
          textTh: 'จากรูป แท่งสิบและหน่วยแสดงจำนวนใด?',
          textEn: 'Which number do these base-10 blocks show?',
          visualHtml: renderBase10Blocks(n),
          choices: uniqueChoices(n, () => Math.random() < 0.4 && swapped >= 10 ? swapped : randInt(10, 99)),
          answer: String(n),
          explain: `มี ${Math.floor(n / 10)} สิบ กับ ${n % 10} หน่วย เท่ากับ ${n}`
        });
      } else if (type === 2) {
        // Thai Numeral <-> Arabic
        const n = randInt(21, 99);
        const askThaiDigit = Math.random() < 0.5;
        if (askThaiDigit) {
          const ans = toThaiNumeral(n);
          qs.push({
            topic: 'ตัวเลขฮินดูอารบิกและเลขไทย',
            textTh: `ข้อใดคือตัวเลขไทยของจำนวน ${n}?`,
            textEn: `Which is the Thai numeral for ${n}?`,
            visualHtml: `<div class="big-math-box">${n}</div>`,
            choices: uniqueChoices(ans, () => toThaiNumeral(randInt(20, 99))),
            answer: ans,
            explain: `${n} เขียนเป็นเลขไทยได้ว่า ${ans}`
          });
        } else {
          const ans = toThaiWord(n);
          qs.push({
            topic: 'การอ่านตัวหนังสือ',
            textTh: `จำนวน ${toThaiNumeral(n)} อ่านว่าอย่างไร?`,
            textEn: `How do you read ${n} in Thai words?`,
            visualHtml: `<div class="big-math-box">${toThaiNumeral(n)}</div>`,
            choices: uniqueChoices(ans, () => toThaiWord(randInt(20, 99))),
            answer: ans,
            explain: `${toThaiNumeral(n)} (${n}) อ่านว่า "${ans}"`
          });
        }
      } else {
        // Before / After by 1 (1-100)
        const n = randInt(15, 98);
        const askNext = Math.random() < 0.5;
        const ans = askNext ? n + 1 : n - 1;
        qs.push({
          topic: 'จำนวนนับเพิ่ม/ลดทีละ 1',
          textTh: askNext ? `จำนวนที่อยู่ถัดจาก ${n} คือจำนวนใด?` : `จำนวนที่อยู่ก่อนหน้า ${n} คือจำนวนใด?`,
          textEn: askNext ? `What number comes right after ${n}?` : `What number comes right before ${n}?`,
          visualHtml: askNext
            ? `<div class="train-car">${n}</div><div style="font-size:1.4rem">➡️</div><div class="train-car mystery">?</div>`
            : `<div class="train-car mystery">?</div><div style="font-size:1.4rem">➡️</div><div class="train-car">${n}</div>`,
          choices: uniqueChoices(ans, () => ans + randInt(-3, 3)),
          answer: String(ans),
          explain: askNext ? `นับต่อจาก ${n} ทีละ 1 คือ ${ans}` : `นับถอยหลังจาก ${n} ทีละ 1 คือ ${ans}`
        });
      }
    } else if (difficulty === 'medium') {
      const type = i % 4;
      if (type === 0) {
        // Place Value & Digit Value
        const t = randInt(2, 9);
        let u = randInt(1, 9);
        if (u === t) u = (u % 9) + 1;
        const n = t * 10 + u;
        const askTens = Math.random() < 0.5;
        const targetDigit = askTens ? t : u;
        const ans = askTens ? `หลักสิบ มีค่า ${t * 10}` : `หลักหน่วย มีค่า ${u}`;
        const pool = [
          `หลักสิบ มีค่า ${t * 10}`,
          `หลักหน่วย มีค่า ${t}`,
          `หลักสิบ มีค่า ${u * 10}`,
          `หลักหน่วย มีค่า ${u}`,
          `หลักสิบ มีค่า ${targetDigit}`
        ];
        const choices = shuffle([ans, ...shuffle(pool.filter(x => x !== ans)).slice(0, 3)]);
        qs.push({
          topic: 'หลักและค่าของเลขโดด',
          textTh: `เลขโดด ${targetDigit} ในจำนวน ${n} อยู่ในหลักใด และมีค่าเท่าไร?`,
          textEn: `What is the place and value of digit ${targetDigit} in ${n}?`,
          visualHtml: `<div class="big-math-box">${n}</div>`,
          choices,
          answer: ans,
          explain: `ในจำนวน ${n} เลข ${targetDigit} อยู่ใน${ans}`
        });
      } else if (type === 1) {
        // Expanded Form
        const t = randInt(2, 9);
        const u = randInt(1, 9);
        const n = t * 10 + u;
        const ans = `${t * 10} + ${u}`;
        const wrongPool = [`${t} + ${u}`, `${u * 10} + ${t}`, `${t * 10} + ${u * 10}`, `${t * 10 - 10} + ${u}`];
        const choices = shuffle([ans, ...wrongPool.slice(0, 3)]);
        qs.push({
          topic: 'การเขียนในรูปกระจาย',
          textTh: `ข้อใดเขียน ${n} ในรูปกระจายได้ถูกต้อง?`,
          textEn: `Which is the correct expanded form of ${n}?`,
          visualHtml: `<div class="big-math-box">${n} = ?</div>`,
          choices,
          answer: ans,
          explain: `${n} มี ${t} สิบ (${t * 10}) กับ ${u} หน่วย (${u}) จึงเขียนได้เป็น ${ans}`
        });
      } else if (type === 2) {
        // Comparing Numbers <, >, =
        let a = randInt(21, 95);
        let b = randInt(21, 95);
        const mode = randInt(0, 2);
        if (mode === 0) b = a; // equal
        else if (mode === 1 && a === b) b = a + 5;
        const ans = a > b ? '>' : (a < b ? '<' : '=');
        qs.push({
          topic: 'การเปรียบเทียบจำนวน',
          textTh: `ควรเติมเครื่องหมายใดลงในช่องว่าง?`,
          textEn: `Compare the two numbers (<, >, or =):`,
          visualHtml: `<div class="big-math-box">${a}</div><div class="compare-slot">?</div><div class="big-math-box">${b}</div>`,
          choices: ['<', '>', '='],
          cols: 3,
          answer: ans,
          explain: a === b ? `${a} เท่ากับ ${b} ใช้เครื่องหมาย =` : `${a} ${ans === '>' ? 'มากกว่า' : 'น้อยกว่า'} ${b} จึงใช้ ${ans}`
        });
      } else {
        // Reverse Expanded Form
        const t = randInt(3, 9);
        const u = randInt(1, 9);
        const ans = t * 10 + u;
        const swapped = u * 10 + t;
        qs.push({
          topic: 'รูปกระจายเป็นจำนวน',
          textTh: `${t * 10} + ${u} เท่ากับจำนวนใด?`,
          textEn: `What number equals ${t * 10} + ${u}?`,
          visualHtml: `<div class="big-math-box">${t * 10} + ${u} = ?</div>`,
          choices: uniqueChoices(ans, () => Math.random() < 0.5 ? swapped : randInt(21, 99)),
          answer: String(ans),
          explain: `${t * 10} รวมกับ ${u} เท่ากับ ${ans}`
        });
      }
    } else {
      // HARD LEVEL
      const type = i % 4;
      if (type === 0) {
        // Ordering 4 numbers
        const numsSet = new Set();
        while (numsSet.size < 4) numsSet.add(randInt(21, 99));
        const nums = Array.from(numsSet);
        const asc = Math.random() < 0.5;
        const sorted = [...nums].sort((a, b) => asc ? a - b : b - a);
        const ans = sorted.join(', ');
        const choiceSet = new Set([ans]);
        let guard = 0;
        while (choiceSet.size < 4 && guard < 40) {
          guard++;
          choiceSet.add(shuffle(nums).join(', '));
        }
        qs.push({
          topic: 'การเรียงลำดับจำนวน',
          textTh: asc ? 'ข้อใดเรียงลำดับจาก น้อยไปมาก ได้ถูกต้อง?' : 'ข้อใดเรียงลำดับจาก มากไปน้อย ได้ถูกต้อง?',
          textEn: asc ? 'Order the numbers from LEAST to GREATEST:' : 'Order the numbers from GREATEST to LEAST:',
          visualHtml: nums.map(x => `<div class="train-car">${x}</div>`).join(''),
          choices: shuffle(Array.from(choiceSet)),
          answer: ans,
          explain: `เรียงจาก${asc ? 'น้อยไปมาก' : 'มากไปน้อย'}ได้เป็น ${ans}`
        });
      } else if (type === 1) {
        // Pattern ±10
        const up = Math.random() < 0.5;
        const start = up ? randInt(11, 55) : randInt(55, 98);
        const step = up ? 10 : -10;
        const seq = [start, start + step, start + step * 2, start + step * 3, start + step * 4];
        const missIdx = randInt(1, 3);
        const ans = seq[missIdx];
        qs.push({
          topic: 'แบบรูปจำนวน (±10)',
          textTh: 'เติมจำนวนที่หายไปในขบวนรถไฟ:',
          textEn: 'Find the missing number in the pattern (±10):',
          visualHtml: seq.map((v, idx) => idx === missIdx
            ? `<div class="train-car mystery">?</div>`
            : `<div class="train-car">${v}</div>`
          ).join(''),
          choices: uniqueChoices(ans, () => ans + randInt(-2, 2) * 10 + (Math.random() < 0.3 ? 1 : 0)),
          answer: String(ans),
          explain: `เป็นแบบรูปที่${up ? 'เพิ่มขึ้นทีละ 10' : 'ลดลงทีละ 10'} จำนวนที่หายไปคือ ${ans}`
        });
      } else if (type === 2) {
        // Pattern ±1 across tens boundary
        const up = Math.random() < 0.5;
        const boundary = randInt(3, 9) * 10;
        const start = up ? boundary - 2 : boundary + 2;
        const step = up ? 1 : -1;
        const seq = [start, start + step, start + step * 2, start + step * 3, start + step * 4];
        const missIdx = 2; // right on the boundary!
        const ans = seq[missIdx];
        qs.push({
          topic: 'แบบรูปจำนวน (±1)',
          textTh: 'จำนวนในตู้รถไฟสีเหลืองคือจำนวนใด?',
          textEn: 'What number belongs in the yellow mystery car?',
          visualHtml: seq.map((v, idx) => idx === missIdx
            ? `<div class="train-car mystery">?</div>`
            : `<div class="train-car">${v}</div>`
          ).join(''),
          choices: uniqueChoices(ans, () => ans + randInt(-3, 3)),
          answer: String(ans),
          explain: `แบบรูป${up ? 'เพิ่มขึ้นทีละ 1' : 'ลดลงทีละ 1'} ต่อจาก ${seq[missIdx - 1]} คือ ${ans}`
        });
      } else {
        // Word problem / Number riddle
        const riddles = [
          () => {
            const t = randInt(4, 9);
            const u = randInt(1, 9);
            const ans = t * 10 + u;
            return {
              topic: 'ปริศนาจำนวนนับ',
              textTh: `ฉันมี ${t} อยู่ในหลักสิบ และมี ${u} อยู่ในหลักหน่วย ฉันคือจำนวนใด?`,
              textEn: `I have ${t} in the tens place and ${u} in the ones place. What number am I?`,
              visualHtml: `<div class="big-math-box">❓ ${t} สิบ กับ ${u} หน่วย</div>`,
              choices: uniqueChoices(ans, () => Math.random() < 0.5 ? u * 10 + t : randInt(20, 99)),
              answer: String(ans),
              explain: `${t} สิบ กับ ${u} หน่วย คือ ${ans}`
            };
          },
          () => {
            const ten = randInt(3, 9) * 10;
            return {
              topic: 'ปริศนาจำนวนนับ',
              textTh: `ฉันมีค่ามากกว่า ${ten - 2} แต่น้อยกว่า ${ten + 1} และหลักหน่วยเป็น 0 ฉันคือจำนวนใด?`,
              textEn: `I am greater than ${ten - 2}, less than ${ten + 1}, and end in 0. Who am I?`,
              visualHtml: `<div class="big-math-box">${ten - 2} &lt; ❓ &lt; ${ten + 1}</div>`,
              choices: uniqueChoices(ten, () => ten + randInt(-2, 2)),
              answer: String(ten),
              explain: `จำนวนระหว่าง ${ten - 2} กับ ${ten + 1} ที่มีหลักหน่วยเป็น 0 คือ ${ten}`
            };
          }
        ];
        qs.push(riddles[randInt(0, riddles.length - 1)]());
      }
    }
  }
  return qs;
}

/* =========================================================
   7. GAMEPLAY STATE & LOOP
   ========================================================= */
let currentDifficulty = 'easy';
let questions = [];
let qIdx = 0;
let currentQuestion = null;
let hearts = 3;
let score = 0;
let combo = 0;
let bestCombo = 0;
let correctCount = 0;
let locked = false;

function loadStars() {
  ['easy', 'medium', 'hard'].forEach(lvl => {
    const s = Number(localStorage.getItem(`math_coaster_stars_${lvl}`) || 0);
    document.getElementById(`stars-${lvl}`).textContent = '⭐'.repeat(s) + '☆'.repeat(3 - s);
  });
}
loadStars();

function showScreen(id) {
  document.querySelectorAll('.screen').forEach(el => el.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}

function goHome() {
  if ('speechSynthesis' in window) window.speechSynthesis.cancel();
  coaster.targetSpeed = 0.22;
  document.getElementById('homeBtn').classList.add('hidden');
  document.getElementById('hudStats').classList.add('hidden');
  loadStars();
  showScreen('lobbyScreen');
}

function startGame(difficulty) {
  initAudio();
  sfxBoost();
  currentDifficulty = difficulty;
  questions = generateQuestions(difficulty);
  qIdx = 0;
  hearts = 3;
  score = 0;
  combo = 0;
  bestCombo = 0;
  correctCount = 0;
  locked = false;

  document.getElementById('homeBtn').classList.remove('hidden');
  document.getElementById('hudStats').classList.remove('hidden');
  updateHUD();
  showScreen('gameScreen');

  // Short thrilling launch ride before Q1
  rideToNextQuestion(true);
}

function replayLevel() {
  startGame(currentDifficulty);
}

function updateHUD() {
  document.getElementById('heartsVal').textContent = hearts;
  document.getElementById('scoreVal').textContent = score;
  document.getElementById('comboVal').textContent = combo;
  const baseSpeed = currentDifficulty === 'easy' ? 45 : currentDifficulty === 'medium' ? 70 : 95;
  document.getElementById('speedVal').textContent = baseSpeed + combo * 8;
}

function rideToNextQuestion(isFirst = false) {
  const card = document.getElementById('questionCard');
  card.classList.add('riding-hide');
  coaster.targetSpeed = currentDifficulty === 'hard' ? 0.65 : 0.48;
  coaster.boostTimer = isFirst ? 0.7 : 1.15;

  setTimeout(() => {
    if (qIdx >= questions.length || hearts <= 0) {
      finishGame();
      return;
    }
    coaster.targetSpeed = 0.14; // Slow down smoothly at the question gate
    renderQuestion();
    card.classList.remove('riding-hide');
  }, isFirst ? 650 : 1200);
}

function renderQuestion() {
  locked = false;
  currentQuestion = questions[qIdx];
  document.getElementById('qIndexVal').textContent = qIdx + 1;
  document.getElementById('qTotalVal').textContent = questions.length;
  document.getElementById('progressFill').style.width = `${(qIdx / questions.length) * 100}%`;

  document.getElementById('qTopic').textContent = currentQuestion.topic;
  document.getElementById('qText').textContent = currentQuestion.textTh;

  const enEl = document.getElementById('qTextEn');
  if (mepMode && currentQuestion.textEn) {
    enEl.textContent = currentQuestion.textEn;
    enEl.classList.remove('hidden');
  } else {
    enEl.classList.add('hidden');
  }

  document.getElementById('visualStage').innerHTML = currentQuestion.visualHtml;

  const grid = document.getElementById('choicesGrid');
  grid.innerHTML = '';
  grid.classList.toggle('cols-3', currentQuestion.cols === 3);

  currentQuestion.choices.forEach(choice => {
    const btn = document.createElement('button');
    btn.className = 'choice-btn';
    btn.textContent = choice;
    btn.onclick = () => submitAnswer(btn, choice);
    grid.appendChild(btn);
  });

  const fb = document.getElementById('feedbackBox');
  fb.className = 'feedback-box';
  fb.textContent = '';
}

function submitAnswer(btn, choice) {
  if (locked) return;
  locked = true;
  initAudio();

  const isCorrect = String(choice) === String(currentQuestion.answer);
  const allBtns = Array.from(document.querySelectorAll('.choice-btn'));
  const fb = document.getElementById('feedbackBox');

  if (isCorrect) {
    btn.classList.add('correct');
    sfxCorrect();
    sfxBoost();
    spawnConfetti(40);
    combo++;
    if (combo > bestCombo) bestCombo = combo;
    correctCount++;
    score += 100 + combo * 20;
    fb.className = 'feedback-box ok';
    fb.textContent = `🎉 ถูกต้อง! ${currentQuestion.explain} (+${100 + combo * 20} คะแนน)`;
  } else {
    btn.classList.add('wrong');
    allBtns.forEach(b => {
      if (String(b.textContent) === String(currentQuestion.answer)) b.classList.add('correct');
    });
    sfxWrong();
    combo = 0;
    hearts = Math.max(0, hearts - 1);
    fb.className = 'feedback-box err';
    fb.textContent = `💡 คำตอบที่ถูกคือ "${currentQuestion.answer}" — ${currentQuestion.explain}`;
  }

  allBtns.forEach(b => b.disabled = true);
  updateHUD();
  document.getElementById('progressFill').style.width = `${((qIdx + 1) / questions.length) * 100}%`;

  setTimeout(() => {
    qIdx++;
    rideToNextQuestion(false);
  }, isCorrect ? 1350 : 2100);
}

function finishGame() {
  if ('speechSynthesis' in window) window.speechSynthesis.cancel();
  coaster.targetSpeed = 0.2;
  showScreen('resultScreen');

  const won = hearts > 0;
  let stars = 0;
  if (won) {
    if (correctCount >= 9) stars = 3;
    else if (correctCount >= 6) stars = 2;
    else stars = 1;
    sfxWin();
    spawnConfetti(70);
  } else {
    sfxWrong();
  }

  const prev = Number(localStorage.getItem(`math_coaster_stars_${currentDifficulty}`) || 0);
  if (stars > prev) {
    localStorage.setItem(`math_coaster_stars_${currentDifficulty}`, stars);
  }

  document.getElementById('resultBadge').textContent = won ? '🏁 พิชิตด่านสำเร็จ!' : '🎢 พลังหมดกลางทาง!';
  document.getElementById('resultTitle').textContent =
    stars === 3 ? 'สุดยอดแชมป์รถไฟเหาะ!' :
    stars === 2 ? 'เก่งมากเลย!' :
    stars === 1 ? 'ผ่านด่านแล้ว พยายามต่อนะ!' : 'มาลองใหม่อีกครั้งนะ!';
  document.getElementById('resultStars').textContent = '⭐'.repeat(stars) + '☆'.repeat(3 - stars);
  document.getElementById('resultMsg').textContent = won
    ? `น้องตอบถูก ${correctCount} จาก ${questions.length} ข้อ ในด่านนี้!`
    : 'อย่าเพิ่งท้อนะ ลองทบทวนเรื่องหลักสิบ หลักหน่วย แล้วนั่งรถไฟเหาะใหม่อีกครั้ง!';

  document.getElementById('resScore').textContent = score;
  document.getElementById('resCorrect').textContent = `${correctCount}/${questions.length}`;
  document.getElementById('resBestCombo').textContent = `x${bestCombo}`;
}
</script>
</body>
</html>
