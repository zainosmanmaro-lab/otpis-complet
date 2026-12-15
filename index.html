<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>أتوبيس كمبليت</title>
  <style>
    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, Tahoma, sans-serif;
    }
    body {
      margin: 0;
      background: #121212;
      color: #ffffff;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      align-items: center;
      padding: 18px;
      text-align: center;
      overflow-x: hidden;
    }
    .screen {
      width: 100%;
      max-width: 440px;
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      position: relative;
      z-index: 2;
    }
    .hidden {
      display: none !important;
    }
    h1 {
      font-size: 2.2rem;
      margin-bottom: 10px;
      color: #ffcc00;
    }
    .subtitle {
      color: #bbbbbb;
      margin-bottom: 24px;
      font-size: 0.95rem;
    }
    .btn {
      background: #ffcc00;
      color: #121212;
      border: none;
      padding: 14px 24px;
      font-size: 1.1rem;
      font-weight: bold;
      border-radius: 12px;
      cursor: pointer;
      width: 100%;
      max-width: 300px;
      margin-top: 10px;
      transition: transform 0.1s ease, opacity 0.2s ease;
    }
    .btn:active {
      transform: scale(0.97);
    }
    .btn-secondary {
      background: #2b2b2b;
      color: #ffffff;
    }
    .btn-small {
      padding: 8px 12px;
      font-size: 0.85rem;
      width: auto;
      margin-top: 0;
      border-radius: 9px;
    }
    .top-bar {
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 10px;
    }
    .stat-box {
      background: #1f1f1f;
      border: 2px solid #ffcc00;
      border-radius: 12px;
      padding: 8px 12px;
      font-size: 1rem;
      font-weight: bold;
      flex: 1;
    }
    .stat-box span {
      color: #ffcc00;
      font-size: 1.3rem;
      display: block;
    }
    .timer-box span {
      color: #4ade80;
      font-variant-numeric: tabular-nums;
    }
    .timer-box.warning {
      border-color: #ef4444;
    }
    .timer-box.warning span {
      color: #ef4444;
    }
    .total-bar {
      width: 100%;
      background: #191919;
      border: 1px solid #2e2e2e;
      border-radius: 10px;
      padding: 8px 12px;
      margin-bottom: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.95rem;
      color: #dddddd;
    }
    .total-bar strong {
      color: #ffcc00;
      font-size: 1.05rem;
    }
    .fields {
      width: 100%;
      display: flex;
      flex-direction: column;
      gap: 9px;
      text-align: right;
    }
    .field-group {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }
    label {
      font-size: 0.92rem;
      color: #dddddd;
      font-weight: bold;
    }
    input {
      width: 100%;
      padding: 11px 12px;
      border-radius: 10px;
      border: 1.5px solid #333;
      background: #1e1e1e;
      color: #fff;
      font-size: 1rem;
      outline: none;
      transition: border-color 0.2s ease, background-color 0.2s ease;
    }
    input:focus {
      border-color: #ffcc00;
    }
    input:disabled {
      opacity: 0.85;
      cursor: not-allowed;
    }
    input.valid-ans {
      border-color: #22c55e;
      background: rgba(34, 197, 94, 0.14);
    }
    input.invalid-ans {
      border-color: #ef4444;
      background: rgba(239, 68, 68, 0.14);
    }
    .result-box {
      margin-top: 14px;
      width: 100%;
      padding: 12px 14px;
      border-radius: 12px;
      font-weight: bold;
      line-height: 1.6;
      background: #191919;
      border: 1px solid #2d2d2d;
      color: #4ade80;
      font-size: 1.05rem;
    }
    .result-box.celebrate {
      background: linear-gradient(135deg, rgba(255, 204, 0, 0.22), rgba(74, 222, 128, 0.2));
      border: 2px solid #ffcc00;
      color: #ffe066;
      box-shadow: 0 0 24px rgba(255, 204, 0, 0.35);
      animation: popCelebration 0.45s ease;
    }
    .result-box.zero-roast {
      background: rgba(239, 68, 68, 0.12);
      border: 1.5px solid #ef4444;
      color: #ff8a8a;
      animation: shakeZero 0.4s ease;
    }
    .roast-boss {
      display: block;
      color: #ffcc00;
      font-size: 1.25rem;
      letter-spacing: 1px;
      margin-top: 4px;
    }
    .roast-retry {
      display: block;
      color: #ffffff;
      font-size: 1.05rem;
      margin-top: 4px;
    }
    @keyframes popCelebration {
      0% { transform: scale(0.88); }
      60% { transform: scale(1.05); }
      100% { transform: scale(1); }
    }
    @keyframes shakeZero {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-6px); }
      75% { transform: translateX(6px); }
    }
    .confetti-layer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 20;
    }
    .confetti-piece {
      position: absolute;
      top: -16px;
      width: 10px;
      height: 16px;
      border-radius: 2px;
      animation: fallConfetti linear forwards;
    }
    @keyframes fallConfetti {
      0% {
        transform: translateY(0) rotate(0deg);
        opacity: 1;
      }
      100% {
        transform: translateY(105vh) rotate(720deg);
        opacity: 0;
      }
    }
    footer {
      width: 100%;
      padding-top: 14px;
      font-size: 0.95rem;
      color: #aaaaaa;
      letter-spacing: 1px;
      position: relative;
      z-index: 2;
    }
  </style>
</head>
<body>

  <div id="confettiLayer" class="confetti-layer"></div>

  <!-- شاشة البداية -->
  <div id="startScreen" class="screen">
    <h1>اتوبيس كمبليت</h1>
    <div class="subtitle">6 خانات • عدّاد 2:30 • احتفالات ومفاجآت</div>
    <button class="btn" onclick="startGame()">ابدا اللعبه يمعلم</button>
  </div>

  <!-- شاشة اللعب -->
  <div id="gameScreen" class="screen hidden">
    <div class="top-bar">
      <div class="stat-box">
        الحرف
        <span id="currentLetter">أ</span>
      </div>
      <div id="timerBox" class="stat-box timer-box">
        الوقت
        <span id="timerText">02:30</span>
      </div>
    </div>

    <div class="total-bar">
      <div>مجموع النقط: <strong id="totalScoreText">0</strong></div>
      <button class="btn btn-secondary btn-small" onclick="resetTotalScore()">تصفير النقط</button>
    </div>

    <div class="fields">
      <div class="field-group">
        <label for="boy">اسم ولد</label>
        <input type="text" id="boy" placeholder="اكتب اسم ولد..." />
      </div>
      <div class="field-group">
        <label for="girl">اسم بنت</label>
        <input type="text" id="girl" placeholder="اكتب اسم بنت..." />
      </div>
      <div class="field-group">
        <label for="plant">نبات</label>
        <input type="text" id="plant" placeholder="اكتب نبات..." />
      </div>
      <div class="field-group">
        <label for="country">بلاد</label>
        <input type="text" id="country" placeholder="اكتب بلد..." />
      </div>
      <div class="field-group">
        <label for="animal">حيوان</label>
        <input type="text" id="animal" placeholder="اكتب حيوان..." />
      </div>
      <div class="field-group">
        <label for="object">جماد</label>
        <input type="text" id="object" placeholder="اكتب جماد..." />
      </div>
    </div>

    <button class="btn" onclick="finishRound(false)">اتوبيس كمبليت!</button>
    <button class="btn btn-secondary" onclick="newLetter()">حرف تاني</button>
    <div id="resultText" class="result-box hidden"></div>
  </div>

  <!-- الفوتر الثابت تحت في الشاشة -->
  <footer>زيـــنو &nbsp;&nbsp;&nbsp;&nbsp; للمـــتعه</footer>

  <script>
    const letters = ["أ", "ب", "ت", "ث", "ج", "ح", "خ", "د", "ر", "ز", "س", "ش", "ص", "ط", "ع", "غ", "ف", "ق", "ك", "ل", "م", "ن", "هـ", "و", "ي"];
    const fieldIds = ["boy", "girl", "plant", "country", "animal", "object"];
    const ROUND_SECONDS = 150; // دقيقتين ونص

    let activeLetter = "";
    let timeLeft = ROUND_SECONDS;
    let timerInterval = null;
    let roundFinished = false;
    let totalScore = 0;
    let audioCtx = null;

    function playTone(freq = 520, duration = 0.16, type = "sine", delay = 0) {
      try {
        if (!audioCtx) {
          const AudioContextClass = window.AudioContext || window.webkitAudioContext;
          if (!AudioContextClass) return;
          audioCtx = new AudioContextClass();
        }
        if (audioCtx.state === "suspended") {
          audioCtx.resume();
        }
        const startTime = audioCtx.currentTime + delay;
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = type;
        osc.frequency.value = freq;
        gain.gain.setValueAtTime(0.12, startTime);
        gain.gain.exponentialRampToValueAtTime(0.001, startTime + duration);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start(startTime);
        osc.stop(startTime + duration);
      } catch (_) {}
    }

    function playCelebrationFanfare() {
      playTone(523.25, 0.14, "triangle", 0);
      playTone(659.25, 0.14, "triangle", 0.12);
      playTone(783.99, 0.16, "triangle", 0.24);
      playTone(1046.5, 0.35, "sine", 0.38);
    }

    function spawnConfetti() {
      const layer = document.getElementById("confettiLayer");
      layer.innerHTML = "";
      const colors = ["#ffcc00", "#22c55e", "#38bdf8", "#f472b6", "#fb923c", "#a78bfa"];
      const count = 55;

      for (let i = 0; i < count; i++) {
        const piece = document.createElement("div");
        piece.className = "confetti-piece";
        piece.style.left = `${Math.random() * 100}%`;
        piece.style.backgroundColor = colors[i % colors.length];
        piece.style.animationDuration = `${1.8 + Math.random() * 1.6}s`;
        piece.style.animationDelay = `${Math.random() * 0.35}s`;
        piece.style.width = `${8 + Math.random() * 7}px`;
        piece.style.height = `${12 + Math.random() * 10}px`;
        layer.appendChild(piece);
      }

      setTimeout(() => {
        layer.innerHTML = "";
      }, 4000);
    }

    function formatTime(seconds) {
      const mins = Math.floor(seconds / 60);
      const secs = seconds % 60;
      return `${String(mins).padStart(2, "0")}:${String(secs).padStart(2, "0")}`;
    }

    function setInputsDisabled(disabled) {
      fieldIds.forEach(id => {
        document.getElementById(id).disabled = disabled;
      });
    }

    function clearInputColors() {
      fieldIds.forEach(id => {
        const el = document.getElementById(id);
        el.classList.remove("valid-ans", "invalid-ans");
      });
    }

    function updateTotalScoreUI() {
      document.getElementById("totalScoreText").textContent = totalScore;
    }

    function resetTotalScore() {
      totalScore = 0;
      updateTotalScoreUI();
      playTone(360, 0.12, "triangle");
    }

    function updateTimerUI() {
      const timerBox = document.getElementById("timerBox");
      const timerText = document.getElementById("timerText");
      timerText.textContent = formatTime(timeLeft);

      if (timeLeft <= 20) {
        timerBox.classList.add("warning");
        if (timeLeft > 0 && timeLeft <= 10) {
          playTone(760, 0.08, "square");
        }
      } else {
        timerBox.classList.remove("warning");
      }
    }

    function startTimer() {
      clearInterval(timerInterval);
      timeLeft = ROUND_SECONDS;
      roundFinished = false;
      setInputsDisabled(false);
      clearInputColors();
      updateTimerUI();

      timerInterval = setInterval(() => {
        timeLeft--;
        updateTimerUI();

        if (timeLeft <= 0) {
          clearInterval(timerInterval);
          timeLeft = 0;
          updateTimerUI();
          finishRound(true);
        }
      }, 1000);
    }

    function pickLetter() {
      const randomIndex = Math.floor(Math.random() * letters.length);
      activeLetter = letters[randomIndex];
      document.getElementById("currentLetter").textContent = activeLetter;
    }

    function clearInputs() {
      fieldIds.forEach(id => {
        document.getElementById(id).value = "";
      });
      const resBox = document.getElementById("resultText");
      resBox.textContent = "";
      resBox.classList.add("hidden");
      resBox.classList.remove("celebrate", "zero-roast");
    }

    function startGame() {
      document.getElementById("startScreen").classList.add("hidden");
      document.getElementById("gameScreen").classList.remove("hidden");
      playTone(580, 0.14, "sine");
      newLetter();
    }

    function newLetter() {
      clearInputs();
      pickLetter();
      startTimer();
    }

    function normalizeArabic(text) {
      return text.trim().replace(/^[أإآ]/, "ا").replace(/^هـ/, "ه");
    }

    function finishRound(isTimeUp) {
      if (roundFinished) return;
      roundFinished = true;
      clearInterval(timerInterval);
      setInputsDisabled(true);

      const target = normalizeArabic(activeLetter);
      let roundScore = 0;

      fieldIds.forEach(id => {
        const inputEl = document.getElementById(id);
        const val = normalizeArabic(inputEl.value);
        inputEl.classList.remove("valid-ans", "invalid-ans");

        if (val.length > 1 && val.startsWith(target)) {
          roundScore += 10;
          inputEl.classList.add("valid-ans");
        } else {
          inputEl.classList.add("invalid-ans");
        }
      });

      totalScore += roundScore;
      updateTotalScoreUI();

      const resBox = document.getElementById("resultText");
      resBox.classList.remove("hidden", "celebrate", "zero-roast");

      if (roundScore === 60) {
        resBox.classList.add("celebrate");
        resBox.innerHTML = `🎉 مبروك يا وحش! جبت 60 من 60! 🎉`;
        spawnConfetti();
        playCelebrationFanfare();
      } else if (roundScore === 0) {
        resBox.classList.add("zero-roast");
        resBox.innerHTML = `
          <div>جبت 0 من 60</div>
          <span class="roast-boss">زيـــنو &nbsp;&nbsp;&nbsp;&nbsp; عمــڪ</span>
          <span class="roast-retry">حاول مرا واخري يعم</span>
        `;
        playTone(250, 0.25, "sawtooth", 0);
        playTone(190, 0.3, "sawtooth", 0.2);
      } else {
        const prefix = isTimeUp ? "الوقت خلص! " : "أتوبيس كمبليت! ";
        const loseNote = (isTimeUp || roundScore < 30) ? `<br><span class="roast-retry">حاول مرا واخري يعم</span>` : "";
        resBox.innerHTML = `${prefix}جبت ${roundScore} من 60 نقطة في الجولة دي.${loseNote}`;
        playTone(isTimeUp ? 300 : 620, 0.18, isTimeUp ? "sawtooth" : "sine");
      }
    }
  </script>
</body>
</html>
