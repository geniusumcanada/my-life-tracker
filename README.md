<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="theme-color" content="#1a1a2e">
<title>나의 하루</title>
<link rel="manifest" href="manifest.json">
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
<style>
:root {
  --bg: #0f0f1a;
  --bg2: #1a1a2e;
  --bg3: #252540;
  --card: #1e1e35;
  --border: rgba(255,255,255,0.08);
  --text: #f0f0f8;
  --text2: #9090b0;
  --text3: #5a5a7a;
  --purple: #7c6fe0;
  --purple-light: #a89af0;
  --purple-bg: rgba(124,111,224,0.15);
  --green: #4ecca3;
  --green-bg: rgba(78,204,163,0.12);
  --amber: #f0a500;
  --amber-bg: rgba(240,165,0,0.12);
  --blue: #4da6ff;
  --blue-bg: rgba(77,166,255,0.12);
  --red: #ff6b6b;
  --red-bg: rgba(255,107,107,0.12);
  --radius: 16px;
  --radius-sm: 10px;
}
* { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
html, body { height: 100%; overflow: hidden; }
body { background: var(--bg); color: var(--text); font-family: -apple-system, 'Apple SD Gothic Neo', BlinkMacSystemFont, 'Noto Sans KR', sans-serif; }

/* APP SHELL */
.app { display: flex; flex-direction: column; height: 100vh; max-width: 430px; margin: 0 auto; }
.content { flex: 1; overflow-y: auto; padding: 16px 16px 80px; scrollbar-width: none; }
.content::-webkit-scrollbar { display: none; }

/* NAV */
.bottom-nav { position: fixed; bottom: 0; left: 50%; transform: translateX(-50%); width: 100%; max-width: 430px; background: var(--bg2); border-top: 1px solid var(--border); display: flex; z-index: 100; padding-bottom: env(safe-area-inset-bottom); }
.nav-item { flex: 1; display: flex; flex-direction: column; align-items: center; padding: 10px 0 8px; cursor: pointer; gap: 4px; }
.nav-icon { font-size: 22px; color: var(--text3); transition: color 0.2s; }
.nav-label { font-size: 10px; color: var(--text3); transition: color 0.2s; }
.nav-item.active .nav-icon, .nav-item.active .nav-label { color: var(--purple-light); }

/* PAGES */
.page { display: none; }
.page.active { display: block; }

/* HEADER */
.page-header { padding: 20px 0 12px; }
.page-header h1 { font-size: 22px; font-weight: 700; color: var(--text); }
.page-header p { font-size: 13px; color: var(--text2); margin-top: 2px; }

/* CARDS */
.card { background: var(--card); border: 1px solid var(--border); border-radius: var(--radius); padding: 16px; margin-bottom: 12px; }
.card-title { font-size: 11px; font-weight: 600; color: var(--text3); text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 12px; }

/* STAT ROW */
.stat-row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 12px; }
.stat-card { background: var(--card); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 14px; }
.stat-label { font-size: 11px; color: var(--text3); margin-bottom: 4px; }
.stat-val { font-size: 22px; font-weight: 700; }
.stat-sub { font-size: 11px; color: var(--text2); margin-top: 2px; }

/* BIG BUTTONS */
.big-btn { width: 100%; background: var(--card); border: 1px solid var(--border); border-radius: var(--radius); padding: 18px 16px; display: flex; align-items: center; gap: 14px; cursor: pointer; transition: all 0.2s; margin-bottom: 10px; }
.big-btn:active { transform: scale(0.98); opacity: 0.85; }
.big-btn.on { border-width: 1.5px; }
.big-btn.sleep-on { border-color: var(--purple); background: rgba(124,111,224,0.1); }
.big-btn.uber-on { border-color: var(--green); background: rgba(78,204,163,0.1); }
.btn-icon { width: 46px; height: 46px; border-radius: 14px; display: flex; align-items: center; justify-content: center; font-size: 22px; flex-shrink: 0; }
.btn-body { flex: 1; text-align: left; }
.btn-title { font-size: 15px; font-weight: 600; color: var(--text); }
.btn-sub { font-size: 12px; color: var(--text2); margin-top: 3px; }
.btn-badge { font-size: 12px; font-weight: 600; padding: 4px 10px; border-radius: 20px; }
.badge-purple { background: var(--purple-bg); color: var(--purple-light); }
.badge-green { background: var(--green-bg); color: var(--green); }

/* WATER */
.water-row { display: flex; align-items: center; gap: 10px; }
.water-glasses { display: flex; gap: 6px; flex-wrap: wrap; flex: 1; }
.glass { width: 30px; height: 30px; border-radius: 8px; border: 1.5px solid var(--border); display: flex; align-items: center; justify-content: center; font-size: 16px; transition: all 0.2s; }
.glass.filled { background: var(--blue-bg); border-color: var(--blue); }
.water-btn { width: 44px; height: 44px; border-radius: 12px; background: var(--blue-bg); border: 1px solid var(--blue); display: flex; align-items: center; justify-content: center; font-size: 22px; cursor: pointer; flex-shrink: 0; color: var(--blue); font-weight: 700; }

/* EXERCISE CHIPS */
.chip-row { display: flex; gap: 8px; flex-wrap: wrap; }
.chip { padding: 8px 14px; border-radius: 20px; border: 1px solid var(--border); background: var(--bg3); font-size: 13px; color: var(--text2); cursor: pointer; transition: all 0.2s; display: flex; align-items: center; gap: 6px; }
.chip:active { transform: scale(0.96); }
.chip.selected { border-color: var(--green); background: var(--green-bg); color: var(--green); }
.chip-duration { display: flex; align-items: center; gap: 8px; margin-top: 12px; }
.chip-duration label { font-size: 13px; color: var(--text2); }
.chip-duration input { flex: 1; background: var(--bg3); border: 1px solid var(--border); border-radius: 8px; padding: 8px 12px; color: var(--text); font-size: 14px; }

/* FOOD */
.food-upload { width: 100%; background: var(--bg3); border: 1.5px dashed var(--border); border-radius: var(--radius); padding: 20px; display: flex; flex-direction: column; align-items: center; gap: 8px; cursor: pointer; }
.food-upload-icon { font-size: 32px; }
.food-upload p { font-size: 13px; color: var(--text2); }
.food-upload strong { font-size: 14px; color: var(--text); font-weight: 600; }
#food-file { display: none; }
.food-item { display: flex; align-items: center; gap: 12px; padding: 12px 0; border-bottom: 1px solid var(--border); }
.food-item:last-child { border-bottom: none; }
.food-emoji { font-size: 26px; width: 42px; text-align: center; }
.food-info { flex: 1; }
.food-name { font-size: 14px; font-weight: 600; color: var(--text); }
.food-time { font-size: 11px; color: var(--text3); margin-top: 2px; }
.food-cal-badge { font-size: 13px; font-weight: 600; color: var(--amber); background: var(--amber-bg); padding: 4px 10px; border-radius: 8px; }
.cal-total { text-align: right; font-size: 13px; color: var(--text2); padding-top: 10px; }
.cal-total strong { color: var(--amber); font-size: 16px; }

/* AI LOADING */
.ai-loading { display: flex; align-items: center; gap: 10px; padding: 12px; background: var(--purple-bg); border-radius: var(--radius-sm); margin-top: 10px; }
.ai-loading p { font-size: 13px; color: var(--purple-light); }
.dot-anim span { display: inline-block; animation: dots 1.2s infinite; }
.dot-anim span:nth-child(2) { animation-delay: 0.2s; }
.dot-anim span:nth-child(3) { animation-delay: 0.4s; }
@keyframes dots { 0%,80%,100%{opacity:0.2} 40%{opacity:1} }

/* INSIGHT CARD */
.insight-card { background: linear-gradient(135deg, rgba(124,111,224,0.2), rgba(78,204,163,0.1)); border: 1px solid rgba(124,111,224,0.3); border-radius: var(--radius); padding: 16px; margin-bottom: 12px; }
.insight-label { font-size: 11px; color: var(--purple-light); font-weight: 600; margin-bottom: 8px; }
.insight-text { font-size: 14px; color: var(--text); line-height: 1.6; }
.insight-score { display: flex; align-items: baseline; gap: 6px; margin-top: 10px; }
.score-num { font-size: 32px; font-weight: 700; color: var(--purple-light); }
.score-label { font-size: 13px; color: var(--text2); }

/* CHART */
.chart-wrap { position: relative; height: 180px; margin: 8px 0; }
.chart-tabs { display: flex; gap: 6px; margin-bottom: 12px; }
.chart-tab { padding: 6px 14px; border-radius: 20px; font-size: 12px; border: 1px solid var(--border); background: none; color: var(--text2); cursor: pointer; }
.chart-tab.active { background: var(--purple-bg); border-color: var(--purple); color: var(--purple-light); }

/* SLEEP QUALITY */
.quality-row { display: flex; gap: 8px; margin-top: 10px; }
.quality-btn { flex: 1; padding: 10px; border-radius: 10px; border: 1px solid var(--border); background: var(--bg3); cursor: pointer; text-align: center; font-size: 20px; transition: all 0.2s; }
.quality-btn.selected { border-color: var(--purple); background: var(--purple-bg); }
.quality-label { font-size: 10px; color: var(--text3); margin-top: 4px; }

/* PULSE ANIM */
.pulse { animation: pulse 2s infinite; }
@keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.5} }

/* MODAL */
.modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.7); z-index: 200; display: flex; align-items: flex-end; justify-content: center; opacity: 0; pointer-events: none; transition: opacity 0.25s; }
.modal-overlay.show { opacity: 1; pointer-events: all; }
.modal { background: var(--bg2); border-radius: 24px 24px 0 0; padding: 20px; width: 100%; max-width: 430px; max-height: 80vh; overflow-y: auto; transform: translateY(100%); transition: transform 0.3s cubic-bezier(0.34,1.56,0.64,1); }
.modal-overlay.show .modal { transform: translateY(0); }
.modal-handle { width: 40px; height: 4px; background: var(--border); border-radius: 2px; margin: 0 auto 16px; }
.modal-title { font-size: 18px; font-weight: 700; margin-bottom: 16px; }

/* AI ADVICE */
.advice-box { background: var(--bg3); border-radius: var(--radius-sm); padding: 14px; font-size: 13px; color: var(--text); line-height: 1.7; margin-top: 10px; }
.advice-tag { display: inline-block; padding: 3px 8px; border-radius: 6px; font-size: 11px; font-weight: 600; margin-right: 6px; margin-bottom: 8px; }
.tag-warn { background: var(--red-bg); color: var(--red); }
.tag-good { background: var(--green-bg); color: var(--green); }
.tag-tip { background: var(--blue-bg); color: var(--blue); }
</style>
</head>
<body>

<div class="app">
  <div class="content" id="content">

    <!-- PAGE: 오늘 -->
    <div class="page active" id="page-today">
      <div class="page-header">
        <h1 id="greeting">좋은 저녁이에요 👋</h1>
        <p id="today-date"></p>
      </div>

      <!-- 요약 통계 -->
      <div class="stat-row">
        <div class="stat-card">
          <div class="stat-label">어젯밤 수면</div>
          <div class="stat-val" id="stat-sleep" style="color:var(--purple-light)">—</div>
          <div class="stat-sub" id="stat-sleep-sub">기록 없음</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">오늘 칼로리</div>
          <div class="stat-val" id="stat-cal" style="color:var(--amber)">—</div>
          <div class="stat-sub">kcal</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">물</div>
          <div class="stat-val" id="stat-water" style="color:var(--blue)">0</div>
          <div class="stat-sub">잔 / 목표 8잔</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">우버 근무</div>
          <div class="stat-val" id="stat-uber" style="color:var(--green)">—</div>
          <div class="stat-sub" id="stat-uber-sub">오늘</div>
        </div>
      </div>

      <!-- 수면 버튼 -->
      <div class="card">
        <div class="card-title">😴 수면</div>
        <button class="big-btn" id="sleep-btn" onclick="toggleSleep()">
          <div class="btn-icon" style="background:var(--purple-bg); font-size:24px">🌙</div>
          <div class="btn-body">
            <div class="btn-title" id="sleep-btn-title">수면 시작</div>
            <div class="btn-sub" id="sleep-btn-sub">탭하면 취침 시간 기록</div>
          </div>
          <span class="btn-badge badge-purple pulse" id="sleep-badge" style="display:none">진행중</span>
        </button>
        <div style="font-size:12px;color:var(--text3);margin-top:4px;padding-left:4px" id="sleep-log-text"></div>

        <!-- 수면 질 -->
        <div id="quality-section" style="display:none;margin-top:12px">
          <div style="font-size:12px;color:var(--text2);margin-bottom:8px">오늘 아침 컨디션은?</div>
          <div class="quality-row">
            <button class="quality-btn" onclick="setQuality(1)"><div>😫</div><div class="quality-label">최악</div></button>
            <button class="quality-btn" onclick="setQuality(2)"><div>😞</div><div class="quality-label">나쁨</div></button>
            <button class="quality-btn" onclick="setQuality(3)"><div>😐</div><div class="quality-label">보통</div></button>
            <button class="quality-btn" onclick="setQuality(4)"><div>🙂</div><div class="quality-label">좋음</div></button>
            <button class="quality-btn" onclick="setQuality(5)"><div>😄</div><div class="quality-label">최고</div></button>
          </div>
        </div>
      </div>

      <!-- 우버 버튼 -->
      <div class="card">
        <div class="card-title">🚗 우버 운행</div>
        <button class="big-btn" id="uber-btn" onclick="toggleUber()">
          <div class="btn-icon" style="background:var(--green-bg); font-size:24px">🚗</div>
          <div class="btn-body">
            <div class="btn-title" id="uber-btn-title">운행 시작</div>
            <div class="btn-sub" id="uber-btn-sub">탭하면 근무 시작</div>
          </div>
          <span class="btn-badge badge-green pulse" id="uber-badge" style="display:none">운행중</span>
        </button>
        <div style="font-size:12px;color:var(--text3);margin-top:4px;padding-left:4px" id="uber-log-text"></div>
      </div>

      <!-- 물 -->
      <div class="card">
        <div class="card-title">💧 물 마시기</div>
        <div class="water-row">
          <div class="water-glasses" id="water-glasses"></div>
          <button class="water-btn" onclick="addWater()">+</button>
        </div>
        <div style="font-size:12px;color:var(--text2);margin-top:10px" id="water-label">오늘 0잔 마셨어요</div>
      </div>

      <!-- 운동 -->
      <div class="card">
        <div class="card-title">💪 운동</div>
        <div class="chip-row">
          <button class="chip" onclick="toggleExercise('러닝머신')" id="ex-러닝머신">🏃 러닝머신</button>
          <button class="chip" onclick="toggleExercise('기구근력')" id="ex-기구근력">🏋️ 기구 근력</button>
          <button class="chip" onclick="toggleExercise('매트운동')" id="ex-매트운동">🧘 매트 운동</button>
          <button class="chip" onclick="toggleExercise('스트레칭')" id="ex-스트레칭">🤸 스트레칭</button>
        </div>
        <div class="chip-duration" id="duration-row" style="display:none">
          <label>운동 시간</label>
          <input type="number" id="ex-duration" placeholder="분" min="0" max="300" onchange="saveExercise()">
          <span style="font-size:13px;color:var(--text2)">분</span>
        </div>
      </div>

      <!-- 음식 -->
      <div class="card">
        <div class="card-title">🍽 음식 & 칼로리</div>
        <label class="food-upload" for="food-file">
          <div class="food-upload-icon">📷</div>
          <strong>사진 찍어서 추가</strong>
          <p>AI가 음식을 인식하고 칼로리를 자동 분석해요</p>
        </label>
        <input type="file" id="food-file" accept="image/*" capture="environment" onchange="analyzeFood(event)">
        <div id="ai-analyzing" class="ai-loading" style="display:none">
          <span>🤖</span>
          <p>AI가 분석 중이에요<span class="dot-anim"><span>.</span><span>.</span><span>.</span></span></p>
        </div>
        <div id="food-list" style="margin-top:4px"></div>
        <div class="cal-total" id="cal-total" style="display:none">오늘 총 <strong id="cal-total-num">0</strong> kcal</div>
      </div>

      <!-- 오늘의 한줄평 -->
      <div class="card" id="daily-comment-card" style="display:none">
        <div class="card-title">✨ 오늘의 한줄평</div>
        <div class="advice-box" id="daily-comment"></div>
      </div>

      <button onclick="getDailyComment()" style="width:100%;padding:14px;border-radius:var(--radius);background:var(--purple-bg);border:1px solid var(--purple);color:var(--purple-light);font-size:14px;font-weight:600;cursor:pointer;margin-bottom:10px">
        🤖 AI 한줄평 받기
      </button>
    </div>

    <!-- PAGE: 분석 -->
    <div class="page" id="page-analysis">
      <div class="page-header">
        <h1>생활패턴 분석</h1>
        <p>지난 7일 기록 기반</p>
      </div>

      <div class="insight-card">
        <div class="insight-label">🤖 AI 종합 분석</div>
        <div class="insight-text" id="ai-insight-text">오늘 기록을 더 쌓으면 AI가 맞춤 분석을 해드릴게요.</div>
        <div class="insight-score">
          <div class="score-num" id="ai-score">—</div>
          <div class="score-label">/ 100점<br><span style="font-size:11px;color:var(--text3)">오늘의 생활점수</span></div>
        </div>
      </div>

      <!-- 수면 차트 -->
      <div class="card">
        <div class="card-title">😴 수면 패턴</div>
        <div class="chart-tabs">
          <button class="chart-tab active" onclick="switchChart('sleep','hours')">수면 시간</button>
          <button class="chart-tab" onclick="switchChart('sleep','quality')">수면 질</button>
        </div>
        <div class="chart-wrap"><canvas id="sleep-chart"></canvas></div>
        <div id="sleep-insight" class="advice-box" style="margin-top:8px;font-size:12px"></div>
      </div>

      <!-- 칼로리 차트 -->
      <div class="card">
        <div class="card-title">🍽 칼로리 추이</div>
        <div class="chart-wrap"><canvas id="cal-chart"></canvas></div>
      </div>

      <!-- 물 차트 -->
      <div class="card">
        <div class="card-title">💧 수분 섭취</div>
        <div class="chart-wrap"><canvas id="water-chart"></canvas></div>
      </div>

      <!-- 우버 차트 -->
      <div class="card">
        <div class="card-title">🚗 우버 근무시간</div>
        <div class="chart-wrap"><canvas id="uber-chart"></canvas></div>
      </div>

      <button onclick="getDetailedAdvice()" style="width:100%;padding:14px;border-radius:var(--radius);background:var(--purple-bg);border:1px solid var(--purple);color:var(--purple-light);font-size:14px;font-weight:600;cursor:pointer;margin-bottom:10px">
        🤖 맞춤 조언 받기
      </button>

      <div id="detailed-advice" style="display:none" class="card">
        <div class="card-title">🤖 AI 맞춤 조언</div>
        <div class="advice-box" id="advice-content"></div>
      </div>
    </div>

    <!-- PAGE: 기록 -->
    <div class="page" id="page-history">
      <div class="page-header">
        <h1>기록 히스토리</h1>
        <p>지난 기록 모아보기</p>
      </div>
      <div id="history-list"></div>
    </div>

  </div>

  <!-- 하단 네비게이션 -->
  <nav class="bottom-nav">
    <div class="nav-item active" onclick="showPage('today',this)">
      <div class="nav-icon">🏠</div>
      <div class="nav-label">오늘</div>
    </div>
    <div class="nav-item" onclick="showPage('analysis',this)">
      <div class="nav-icon">📊</div>
      <div class="nav-label">분석</div>
    </div>
    <div class="nav-item" onclick="showPage('history',this)">
      <div class="nav-icon">📅</div>
      <div class="nav-label">기록</div>
    </div>
  </nav>
</div>

<script>
// ============ STATE ============
let state = loadState();

function loadState() {
  try {
    const s = localStorage.getItem('life-tracker-state');
    if (s) return JSON.parse(s);
  } catch(e) {}
  return {
    today: todayKey(),
    sleepStart: null,
    sleepEnd: null,
    sleepQuality: null,
    uberStart: null,
    uberEnd: null,
    water: 0,
    exercise: [],
    exerciseDuration: 0,
    foods: [],
    history: []
  };
}

function saveState() {
  localStorage.setItem('life-tracker-state', JSON.stringify(state));
}

function todayKey() {
  return new Date().toISOString().slice(0,10);
}

// Check if new day
function checkNewDay() {
  const today = todayKey();
  if (state.today !== today) {
    // Archive yesterday
    archiveDay();
    state.today = today;
    state.sleepStart = null;
    state.sleepEnd = null;
    state.sleepQuality = null;
    state.uberStart = null;
    state.uberEnd = null;
    state.water = 0;
    state.exercise = [];
    state.exerciseDuration = 0;
    state.foods = [];
    saveState();
  }
}

function archiveDay() {
  const entry = {
    date: state.today,
    sleepStart: state.sleepStart,
    sleepEnd: state.sleepEnd,
    sleepQuality: state.sleepQuality,
    sleepHours: calcSleepHours(),
    uberStart: state.uberStart,
    uberEnd: state.uberEnd,
    uberHours: calcUberHours(),
    water: state.water,
    exercise: state.exercise,
    exerciseDuration: state.exerciseDuration,
    foods: state.foods,
    totalCal: state.foods.reduce((a,f) => a+f.cal, 0)
  };
  if (!state.history) state.history = [];
  state.history.unshift(entry);
  if (state.history.length > 30) state.history = state.history.slice(0,30);
}

// ============ INIT ============
checkNewDay();
initUI();

function initUI() {
  // Date/greeting
  const now = new Date();
  const h = now.getHours();
  const greetings = h < 6 ? '새벽이네요 🌃' : h < 12 ? '좋은 아침이에요 ☀️' : h < 18 ? '좋은 오후예요 🌤' : '좋은 저녁이에요 🌙';
  document.getElementById('greeting').textContent = greetings;

  const days = ['일','월','화','수','목','금','토'];
  document.getElementById('today-date').textContent = `${now.getFullYear()}년 ${now.getMonth()+1}월 ${now.getDate()}일 (${days[now.getDay()]})`;

  renderWater();
  renderFoods();
  renderStats();
  renderExercise();
  renderSleepUI();
  renderUberUI();
}

// ============ SLEEP ============
function toggleSleep() {
  const now = new Date().toISOString();
  if (!state.sleepStart) {
    state.sleepStart = now;
    saveState();
    renderSleepUI();
  } else if (!state.sleepEnd) {
    state.sleepEnd = now;
    saveState();
    renderSleepUI();
    document.getElementById('quality-section').style.display = 'block';
  }
}

function renderSleepUI() {
  const btn = document.getElementById('sleep-btn');
  const title = document.getElementById('sleep-btn-title');
  const sub = document.getElementById('sleep-btn-sub');
  const badge = document.getElementById('sleep-badge');
  const log = document.getElementById('sleep-log-text');

  if (!state.sleepStart) {
    btn.className = 'big-btn';
    title.textContent = '수면 시작';
    sub.textContent = '탭하면 취침 시간 기록';
    badge.style.display = 'none';
    log.textContent = '';
  } else if (!state.sleepEnd) {
    btn.className = 'big-btn sleep-on';
    title.textContent = '자는 중... (탭하면 기상)';
    sub.textContent = fmt(state.sleepStart) + ' 취침';
    badge.style.display = 'inline-block';
    log.textContent = '';
  } else {
    btn.className = 'big-btn';
    title.textContent = '수면 완료 ✓';
    sub.textContent = fmt(state.sleepStart) + ' ~ ' + fmt(state.sleepEnd);
    badge.style.display = 'none';
    const h = calcSleepHours();
    log.textContent = h ? `총 ${h.toFixed(1)}시간 수면` : '';
    document.getElementById('quality-section').style.display = state.sleepQuality ? 'none' : 'block';
  }
  renderStats();
}

function setQuality(q) {
  state.sleepQuality = q;
  saveState();
  document.querySelectorAll('.quality-btn').forEach((b,i) => b.classList.toggle('selected', i+1 === q));
  setTimeout(() => { document.getElementById('quality-section').style.display = 'none'; }, 500);
}

function calcSleepHours() {
  if (!state.sleepStart || !state.sleepEnd) return null;
  return (new Date(state.sleepEnd) - new Date(state.sleepStart)) / 3600000;
}

// ============ UBER ============
function toggleUber() {
  const now = new Date().toISOString();
  if (!state.uberStart) {
    state.uberStart = now;
    saveState();
    renderUberUI();
  } else if (!state.uberEnd) {
    state.uberEnd = now;
    saveState();
    renderUberUI();
  } else {
    // New shift
    archiveUberShift();
    state.uberStart = now;
    state.uberEnd = null;
    saveState();
    renderUberUI();
  }
}

function archiveUberShift() {}

function renderUberUI() {
  const btn = document.getElementById('uber-btn');
  const title = document.getElementById('uber-btn-title');
  const sub = document.getElementById('uber-btn-sub');
  const badge = document.getElementById('uber-badge');
  const log = document.getElementById('uber-log-text');

  if (!state.uberStart) {
    btn.className = 'big-btn';
    title.textContent = '운행 시작';
    sub.textContent = '탭하면 근무 시작';
    badge.style.display = 'none';
    log.textContent = '';
  } else if (!state.uberEnd) {
    btn.className = 'big-btn uber-on';
    title.textContent = '운행 중... (탭하면 종료)';
    sub.textContent = fmt(state.uberStart) + ' 시작';
    badge.style.display = 'inline-block';
    log.textContent = '';
  } else {
    btn.className = 'big-btn';
    title.textContent = '운행 완료 ✓  (탭하면 새 운행)';
    sub.textContent = fmt(state.uberStart) + ' ~ ' + fmt(state.uberEnd);
    badge.style.display = 'none';
    const h = calcUberHours();
    log.textContent = h ? `총 ${h.toFixed(1)}시간 근무` : '';
  }
  renderStats();
}

function calcUberHours() {
  if (!state.uberStart || !state.uberEnd) return null;
  return (new Date(state.uberEnd) - new Date(state.uberStart)) / 3600000;
}

// ============ WATER ============
function addWater() {
  if (state.water < 12) {
    state.water++;
    saveState();
    renderWater();
    renderStats();
  }
}

function renderWater() {
  const container = document.getElementById('water-glasses');
  container.innerHTML = '';
  for (let i = 0; i < 8; i++) {
    const g = document.createElement('div');
    g.className = 'glass' + (i < state.water ? ' filled' : '');
    g.textContent = i < state.water ? '💧' : '';
    container.appendChild(g);
  }
  document.getElementById('water-label').textContent = `오늘 ${state.water}잔 마셨어요${state.water >= 8 ? ' 🎉 목표 달성!' : ` · ${8 - state.water}잔 더 마셔요`}`;
}

// ============ EXERCISE ============
function toggleExercise(type) {
  const idx = state.exercise.indexOf(type);
  if (idx === -1) state.exercise.push(type);
  else state.exercise.splice(idx, 1);
  saveState();
  renderExercise();
}

function saveExercise() {
  state.exerciseDuration = parseInt(document.getElementById('ex-duration').value) || 0;
  saveState();
}

function renderExercise() {
  ['러닝머신','기구근력','매트운동','스트레칭'].forEach(t => {
    const el = document.getElementById('ex-' + t);
    if (el) el.className = 'chip' + (state.exercise.includes(t) ? ' selected' : '');
  });
  const durRow = document.getElementById('duration-row');
  if (durRow) durRow.style.display = state.exercise.length > 0 ? 'flex' : 'none';
  const durInput = document.getElementById('ex-duration');
  if (durInput && state.exerciseDuration) durInput.value = state.exerciseDuration;
}

// ============ FOOD / AI ============
async function analyzeFood(event) {
  const file = event.target.files[0];
  if (!file) return;
  event.target.value = '';

  document.getElementById('ai-analyzing').style.display = 'flex';

  const base64 = await toBase64(file);
  const mediaType = file.type;

  try {
    const res = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: 'claude-sonnet-4-20250514',
        max_tokens: 400,
        messages: [{
          role: 'user',
          content: [
            { type: 'image', source: { type: 'base64', media_type: mediaType, data: base64 } },
            { type: 'text', text: '이 음식 사진을 분석해서 JSON으로만 답해줘. 다른 텍스트 없이 JSON만: {"name":"음식이름","calories":숫자,"emoji":"이모지"}. 여러 음식이면 가장 주된 것 기준으로. 칼로리는 1인분 기준 정수.' }
          ]
        }]
      })
    });
    const data = await res.json();
    const text = data.content?.[0]?.text || '{}';
    const clean = text.replace(/```json|```/g,'').trim();
    const food = JSON.parse(clean);
    food.time = new Date().toLocaleTimeString('ko-KR', {hour:'2-digit', minute:'2-digit'});
    food.cal = food.calories || 0;
    state.foods.push(food);
    saveState();
    renderFoods();
    renderStats();
  } catch(e) {
    // Fallback
    const fallback = { name: '음식', cal: 300, emoji: '🍽', time: new Date().toLocaleTimeString('ko-KR', {hour:'2-digit', minute:'2-digit'}) };
    state.foods.push(fallback);
    saveState();
    renderFoods();
    renderStats();
  }
  document.getElementById('ai-analyzing').style.display = 'none';
}

function renderFoods() {
  const list = document.getElementById('food-list');
  list.innerHTML = '';
  let total = 0;
  state.foods.forEach(f => {
    total += f.cal || 0;
    list.innerHTML += `<div class="food-item">
      <div class="food-emoji">${f.emoji || '🍽'}</div>
      <div class="food-info">
        <div class="food-name">${f.name || '음식'}</div>
        <div class="food-time">${f.time || ''}</div>
      </div>
      <div class="food-cal-badge">${f.cal} kcal</div>
    </div>`;
  });
  const calTotal = document.getElementById('cal-total');
  if (total > 0) {
    calTotal.style.display = 'block';
    document.getElementById('cal-total-num').textContent = total;
  } else {
    calTotal.style.display = 'none';
  }
}

// ============ STATS ============
function renderStats() {
  const sh = calcSleepHours();
  document.getElementById('stat-sleep').textContent = sh ? `${Math.floor(sh)}h ${Math.round((sh%1)*60)}m` : '—';
  document.getElementById('stat-sleep-sub').textContent = sh ? (sh < 6 ? '⚠️ 부족해요' : sh < 7 ? '조금 부족' : '✓ 충분해요') : '기록 없음';

  const totalCal = state.foods.reduce((a,f) => a+f.cal, 0);
  document.getElementById('stat-cal').textContent = totalCal || '—';
  document.getElementById('stat-water').textContent = state.water;

  const uh = calcUberHours();
  document.getElementById('stat-uber').textContent = uh ? `${Math.floor(uh)}h ${Math.round((uh%1)*60)}m` : '—';
  document.getElementById('stat-uber-sub').textContent = state.uberStart && !state.uberEnd ? '🟢 운행중' : '오늘';
}

// ============ AI COMMENT ============
async function getDailyComment() {
  const card = document.getElementById('daily-comment-card');
  const box = document.getElementById('daily-comment');
  card.style.display = 'block';
  box.textContent = '분석 중...';

  const summary = buildSummary();
  try {
    const res = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: 'claude-sonnet-4-20250514',
        max_tokens: 200,
        messages: [{
          role: 'user',
          content: `오늘 생활 데이터: ${summary}\n\n이 사람은 입면장애가 있고 운동하면 더 잠을 못 잠. 우버 기사임. 따뜻하고 솔직하게 한줄평(2-3문장)을 한국어로 써줘. 수면이 부족하면 조심스럽게 언급. 칭찬할 부분은 칭찬.`
        }]
      })
    });
    const data = await res.json();
    box.textContent = data.content?.[0]?.text || '오늘도 수고하셨어요!';
  } catch(e) {
    box.textContent = '오늘도 정말 수고하셨어요. 기록을 꾸준히 쌓으면 더 좋은 분석을 해드릴 수 있어요 💪';
  }
}

// ============ ANALYSIS PAGE ============
let charts = {};

function initCharts() {
  const labels = getLast7Days();
  const history = state.history || [];

  function getVal(key, idx) {
    const entry = history[history.length - 1 - idx];
    return entry ? (entry[key] || 0) : 0;
  }

  const chartDefaults = {
    responsive: true,
    maintainAspectRatio: false,
    plugins: { legend: { display: false } },
    scales: {
      x: { ticks: { color: '#9090b0', font: { size: 11 } }, grid: { color: 'rgba(255,255,255,0.05)' } },
      y: { ticks: { color: '#9090b0', font: { size: 11 } }, grid: { color: 'rgba(255,255,255,0.05)' } }
    }
  };

  // Sleep
  const sleepData = labels.map((_,i) => parseFloat((getVal('sleepHours', labels.length-1-i)||0).toFixed(1)));
  // Add today if exists
  const sh = calcSleepHours();
  if (sh) sleepData[sleepData.length-1] = parseFloat(sh.toFixed(1));

  if (charts.sleep) charts.sleep.destroy();
  charts.sleep = new Chart(document.getElementById('sleep-chart'), {
    type: 'bar',
    data: {
      labels,
      datasets: [{
        data: sleepData,
        backgroundColor: sleepData.map(v => v >= 7 ? 'rgba(124,111,224,0.7)' : v >= 6 ? 'rgba(124,111,224,0.4)' : 'rgba(255,107,107,0.5)'),
        borderRadius: 6
      }]
    },
    options: { ...chartDefaults, scales: { ...chartDefaults.scales, y: { ...chartDefaults.scales.y, min: 0, max: 10, ticks: { ...chartDefaults.scales.y.ticks, callback: v => v+'h' } } } }
  });

  // Calories
  const calData = labels.map((_,i) => getVal('totalCal', labels.length-1-i));
  const todayCal = state.foods.reduce((a,f) => a+f.cal, 0);
  if (todayCal) calData[calData.length-1] = todayCal;

  if (charts.cal) charts.cal.destroy();
  charts.cal = new Chart(document.getElementById('cal-chart'), {
    type: 'line',
    data: {
      labels,
      datasets: [{
        data: calData,
        borderColor: '#f0a500',
        backgroundColor: 'rgba(240,165,0,0.1)',
        fill: true,
        tension: 0.4,
        pointBackgroundColor: '#f0a500',
        pointRadius: 4
      }]
    },
    options: { ...chartDefaults, scales: { ...chartDefaults.scales, y: { ...chartDefaults.scales.y, ticks: { ...chartDefaults.scales.y.ticks, callback: v => v+'kcal' } } } }
  });

  // Water
  const waterData = labels.map((_,i) => getVal('water', labels.length-1-i));
  if (state.water) waterData[waterData.length-1] = state.water;

  if (charts.water) charts.water.destroy();
  charts.water = new Chart(document.getElementById('water-chart'), {
    type: 'bar',
    data: {
      labels,
      datasets: [{
        data: waterData,
        backgroundColor: waterData.map(v => v >= 8 ? 'rgba(77,166,255,0.7)' : 'rgba(77,166,255,0.3)'),
        borderRadius: 6
      }]
    },
    options: { ...chartDefaults, scales: { ...chartDefaults.scales, y: { ...chartDefaults.scales.y, min: 0, max: 12 } } }
  });

  // Uber hours
  const uberData = labels.map((_,i) => parseFloat((getVal('uberHours', labels.length-1-i)||0).toFixed(1)));
  const uh = calcUberHours();
  if (uh) uberData[uberData.length-1] = parseFloat(uh.toFixed(1));

  if (charts.uber) charts.uber.destroy();
  charts.uber = new Chart(document.getElementById('uber-chart'), {
    type: 'bar',
    data: {
      labels,
      datasets: [{
        data: uberData,
        backgroundColor: 'rgba(78,204,163,0.5)',
        borderRadius: 6
      }]
    },
    options: { ...chartDefaults, scales: { ...chartDefaults.scales, y: { ...chartDefaults.scales.y, ticks: { ...chartDefaults.scales.y.ticks, callback: v => v+'h' } } } }
  });

  // AI insight
  updateSleepInsight(sleepData);
  updateAIScore();
}

function updateSleepInsight(data) {
  const avg = data.filter(v=>v>0).reduce((a,b)=>a+b,0) / (data.filter(v=>v>0).length || 1);
  const el = document.getElementById('sleep-insight');
  if (avg < 6) el.textContent = `⚠️ 최근 평균 수면이 ${avg.toFixed(1)}시간으로 많이 부족해요. 입면장애가 있으시니 취침 1-2시간 전 강한 빛과 화면을 줄여보세요.`;
  else if (avg < 7) el.textContent = `평균 ${avg.toFixed(1)}시간 수면 중이에요. 조금 더 자면 좋겠지만 나쁘지 않아요!`;
  else el.textContent = `✓ 평균 ${avg.toFixed(1)}시간으로 충분한 수면을 취하고 계세요!`;
}

function updateAIScore() {
  const sh = calcSleepHours();
  const water = state.water;
  const cal = state.foods.reduce((a,f)=>a+f.cal,0);
  let score = 50;
  if (sh) { if (sh >= 7) score += 20; else if (sh >= 6) score += 10; else score -= 10; }
  if (water >= 8) score += 15; else score += Math.round(water/8*15);
  if (cal > 0 && cal < 2500) score += 15;
  if (state.exercise.length > 0) score += 10;
  score = Math.min(100, Math.max(0, score));
  document.getElementById('ai-score').textContent = score;

  const texts = [
    score >= 80 ? '오늘 정말 잘 하셨어요! 수면과 생활 패턴이 안정적이에요. 이 페이스 유지해요 💪' :
    score >= 60 ? '나쁘지 않은 하루예요. 물 섭취량과 수면을 조금 더 챙기면 더 좋을 것 같아요.' :
    '오늘 좀 힘드셨나요? 우버 일도 하시면서 쉽지 않으시죠. 작은 것부터 하나씩 챙겨봐요.'
  ];
  document.getElementById('ai-insight-text').textContent = texts[0];
}

async function getDetailedAdvice() {
  const box = document.getElementById('advice-content');
  document.getElementById('detailed-advice').style.display = 'block';
  box.textContent = 'AI가 분석 중이에요...';

  const summary = buildSummary();
  try {
    const res = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: 'claude-sonnet-4-20250514',
        max_tokens: 500,
        messages: [{
          role: 'user',
          content: `생활 데이터: ${summary}\n\n이 사람은 입면장애가 있고, 저녁 운동하면 더 잠을 못 잠. 우버 기사로 야간 근무도 함. 커피 안 마심. 이 데이터를 바탕으로 맞춤 조언을 한국어로 3-4문장으로 써줘. 구체적이고 실용적으로, 따뜻한 톤으로.`
        }]
      })
    });
    const data = await res.json();
    box.textContent = data.content?.[0]?.text || '기록을 더 쌓으면 더 좋은 조언을 드릴 수 있어요!';
  } catch(e) {
    box.textContent = '네트워크 오류가 발생했어요. 다시 시도해주세요.';
  }
}

function getLast7Days() {
  const labels = [];
  for (let i = 6; i >= 0; i--) {
    const d = new Date();
    d.setDate(d.getDate() - i);
    labels.push(`${d.getMonth()+1}/${d.getDate()}`);
  }
  return labels;
}

function buildSummary() {
  const sh = calcSleepHours();
  const uh = calcUberHours();
  const cal = state.foods.reduce((a,f)=>a+f.cal,0);
  return JSON.stringify({
    수면시간: sh ? `${sh.toFixed(1)}시간` : '없음',
    수면질: state.sleepQuality ? `${state.sleepQuality}/5` : '미평가',
    물: `${state.water}잔`,
    칼로리: `${cal}kcal`,
    운동: state.exercise.length ? state.exercise.join(',') + ` ${state.exerciseDuration}분` : '없음',
    우버근무: uh ? `${uh.toFixed(1)}시간` : '없음'
  });
}

// ============ HISTORY PAGE ============
function renderHistory() {
  const list = document.getElementById('history-list');
  const history = state.history || [];
  if (history.length === 0) {
    list.innerHTML = '<div style="text-align:center;color:var(--text3);padding:40px 0;font-size:14px">아직 기록이 없어요.<br>오늘부터 시작해봐요! 🌱</div>';
    return;
  }
  list.innerHTML = history.map(entry => `
    <div class="card" style="margin-bottom:10px">
      <div style="font-size:12px;color:var(--text3);margin-bottom:10px;font-weight:600">${entry.date}</div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;font-size:13px">
        <div>😴 수면 <strong style="color:var(--purple-light)">${entry.sleepHours ? entry.sleepHours.toFixed(1)+'h' : '—'}</strong></div>
        <div>💧 물 <strong style="color:var(--blue)">${entry.water}잔</strong></div>
        <div>🍽 칼로리 <strong style="color:var(--amber)">${entry.totalCal ? entry.totalCal+'kcal' : '—'}</strong></div>
        <div>🚗 우버 <strong style="color:var(--green)">${entry.uberHours ? entry.uberHours.toFixed(1)+'h' : '—'}</strong></div>
        ${entry.exercise && entry.exercise.length ? `<div style="grid-column:span 2">💪 ${entry.exercise.join(' · ')}</div>` : ''}
      </div>
    </div>
  `).join('');
}

// ============ NAV ============
function showPage(name, el) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  document.getElementById('page-' + name).classList.add('active');
  el.classList.add('active');

  if (name === 'analysis') {
    setTimeout(initCharts, 100);
  } else if (name === 'history') {
    renderHistory();
  }

  document.getElementById('content').scrollTop = 0;
}

function switchChart(type, metric) {
  document.querySelectorAll('.chart-tab').forEach((t,i) => t.classList.toggle('active', i === (metric === 'hours' ? 0 : 1)));
}

// ============ UTILS ============
function fmt(isoStr) {
  if (!isoStr) return '';
  const d = new Date(isoStr);
  return d.toLocaleTimeString('ko-KR', { hour: '2-digit', minute: '2-digit' });
}

function toBase64(file) {
  return new Promise((res, rej) => {
    const r = new FileReader();
    r.onload = () => res(r.result.split(',')[1]);
    r.onerror = rej;
    r.readAsDataURL(file);
  });
}
</script>
</body>
</html>
