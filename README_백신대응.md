# 백신대응판 안내 — 2주차 목업 `w2-classifier`

이 폴더는 다른 수강생이 받은 목업과 **같은 분류기**입니다.
백신이 `index.html` 을 악성으로 잘못 보고 지우는 일이 있어서, 의심받던 두 군데만 다르게 만들었습니다.
**화면 · 버튼 이름 · 채점 결과 · 결과 파일 이름은 모두 같습니다.** 교재와 수업 지시를 그대로 따라가면 됩니다.

이 안내는 세 가지를 담고 있습니다.

1. 다른 수강생과 무엇이 다른가
2. 이번 주에 내가 만들 파일 — 다른 수강생과 똑같습니다
3. 백신이 파일을 또 지웠을 때 똑같이 다시 만드는 법

---

## 1. 다른 수강생과 다른 곳

다른 곳은 아래 세 파일뿐입니다. 이번 주 수업에서 이 세 파일을 고치는 단계는 없습니다(7-15에서 `app.js` 맨 아래에 주석을 한 줄 넣었다 지우는 것은 똑같이 합니다).

| 파일 | 다른 수강생 | 이 판 | 결과 |
|---|---|---|---|
| `index.html` | «AI 채점 결과 내려받기»가 버튼 | 같은 글자의 **링크** | 누르면 똑같이 `ai_채점결과.json` 이 받아진다 |
| `index.html` | 화면 맨 아래 «전화번호·이름·생년월일·주소를 가립니다» | «개인정보를 가립니다» | 가리는 일은 똑같다(`mask.js` 는 그대로) |
| `app.js` | 내려받을 파일을 스크립트가 만들어 몰래 눌러 받는다 | 채점이 끝나면 링크에 결과를 걸어 두고, 내가 누른다 | 받은 파일의 내용은 같다 |
| `style.css` | — | 링크가 버튼과 같은 모양으로 보이게 두 줄 더함 | 보이는 모양은 같다 |

나머지 13개 파일(`mask.js` · `criteria.json` · `rules.js` · `api/classify.py` · `data/` · `.claude/` 등)은 다른 수강생 것과 **글자 하나까지 같습니다.** 박사 키우기 퀘스트도 똑같이 확인됩니다.

---

## 2. 받아서 할 일 — 화요일 5-8

1. 압축을 풀고, 안의 `w2-classifier` 폴더를 `C:\edata9-work` 안에 복사합니다.
2. 이름을 `classifier` 로 바꿉니다. **다른 수강생과 같은 이름입니다.** 이후 교재 · 퀘스트 · 스냅샷이 모두 `classifier` 를 찾습니다.
3. 그 폴더에서 Claude Code를 켜고 아래를 보냅니다.

```
@README_백신대응.md 의 «파일 목록과 지문» 표대로 이 폴더에 파일이 모두 있는지 확인해줘.
지문은 줄 끝을 LF로 맞춘 뒤의 SHA-256 앞 12자리로 비교해. 아무 파일도 고치지 마.
────────────────────────────
[확인할 것]  표의 16개가 모두 «있음 · 지문 같음»인가. 없는 파일이 있으면 4절로 간다
```

### 파일 목록과 지문

| 파일 | 지문 | 이 판에서 |
|---|---|---|
| `.env.example` | `5e950c00fb4e` | 같음 |
| `.gitignore` | `092d5a955074` | 같음 |
| `.vercelignore` | `8b2f07ab6e3e` | 같음 |
| `README.md` | `9c6f8338fdcd` | 같음 |
| `app.js` | `1f41fb94c8f7` | **다름** (1절) |
| `criteria.json` | `8bd4c80feeb0` | 같음 |
| `index.html` | `ba475f289ace` | **다름** (1절) |
| `mask.js` | `b446637f08e9` | 같음 |
| `rules.js` | `901c851184c0` | 같음 |
| `style.css` | `993eb6a515fd` | **다름** (1절) |
| `.claude/settings.json` | `6f0bfdb7a445` | 같음 |
| `api/classify.py` | `8895a6592ae9` | 같음 |
| `data/answer100.json` | `b49079515ba6` | 같음 |
| `data/practice200.json` | `28627ac009d3` | 같음 |
| `tools/score_rules.js` | `b4ea71344a1f` | 같음 |
| `.claude/hooks/block_secrets.py` | `c46779ce8317` | 같음 |

`README_백신대응.md`(이 안내)는 표에 넣지 않았습니다. 이 안내까지 폴더에는 파일이 17개 있습니다.

---

## 3. 이번 주에 내가 만들 파일 — 다른 수강생과 똑같다

이 판을 받았다고 따로 만들 파일은 없습니다. 아래는 모든 수강생이 이번 주에 `classifier`(와 `my-wiki`)에 남기는 것입니다. 교재의 절을 따라가면 그대로 생깁니다.

| 요일 | 교재 | 만들거나 고치는 것 | 다 됐는지 보는 법 |
|---|---|---|---|
| 화 | 5-8 | `C:\edata9-work\classifier` (이 폴더를 복사해 이름 바꾸기) | `classifier\criteria.json` 이 있다 |
| 화 | 5-10 | `mask.js` 에 가림 규칙 **하나 더하기** | `mask.js` 가 받았을 때와 다르다 |
| 화 | 5-11 | `my-wiki\CLAUDE.md` (위키를 열고 AI에게 규칙 주기) | 새 대화가 «절대 하지 않을 것»을 읊는다 |
| 수 | 6-11 | `criteria.json` — `owner` 를 내 문장으로, `version` 을 2 이상으로, 정의를 내 기준으로. **칸 이름 여섯 개는 바꾸지 않는다** | 기준을 고친 저장 지점이 있다 |
| 목 | 7-11 | `classifier` 를 GitHub에 올리고 Vercel에 연결. 열쇠는 Vercel 설정에만 | GitHub 주소가 붙어 있다 · 코드 어디에도 `AIza` 가 없다 |
| 목 | 7-14 | `.claude\settings.json` 의 `deny` 셋 — `Read(.env)` · `Read(.env.*)` · `Read(!.env.example)` | `/permissions` 에 셋이 보인다 |
| 목 | 7-15 | `.claude\settings.json` 에 검문 훅(`block_secrets.py`) 걸기 | 가짜 열쇠 주석을 넣고 저장 지점을 남기면 막힌다 → 주석을 지운다 |
| 금 | 8-9 | `ai_채점결과.json` — 채점 탭의 **«AI 채점 결과 내려받기»** 를 눌러 받아 `classifier` 폴더에 둔다 · `my-wiki\log\` 에 날짜 기록 | `classifier\ai_채점결과.json` 이 있다 |
| 금 | 8-12 | `data\fresh20.json` (처음 보는 문장 20개) | `classifier\data\fresh20.json` 이 있다 |
| 토 | 혼자 해보기 | `classifier` 에 저장 지점 하나 이상 | 토요일 뒤 저장 지점이 있다 |

**8-9에서 하나만 다릅니다.** 이 판의 «AI 채점 결과 내려받기»는 링크라서, AI 채점이 다 끝난 뒤에야 나타납니다. 누르면 받아지는 파일과 내용은 다른 수강생 것과 같습니다. 브라우저가 «저장할 위치»를 물으면 `classifier` 폴더를 고릅니다.

### 따라잡기(스냅샷)를 받을 때

강사가 주는 따라잡기 폴더의 `index.html` · `app.js` · `style.css` 는 **다른 수강생 판**입니다. 받은 뒤 백신이 다시 지울 수 있습니다. 따라잡기를 받았다면 이 세 파일만 4절의 원문으로 바꿔 넣습니다. 나머지 파일은 따라잡기 그대로 씁니다.

```
따라잡기로 받은 classifier 폴더에서 index.html · app.js · style.css 세 파일만
@README_백신대응.md 4절의 원문 그대로 다시 써줘. 다른 파일은 건드리지 마.
다 쓰면 세 파일의 지문(줄 끝을 LF로 맞춘 뒤 SHA-256 앞 12자리)이 2절 표와 같은지 확인해줘.
────────────────────────────
[확인할 것]  세 파일 모두 «같음»인가 · 다른 파일은 그대로인가
```

---

## 4. 백신이 파일을 또 지웠을 때

지워진 파일을 아래 원문 그대로 다시 만듭니다. 손으로 옮겨 적지 말고 Claude Code에게 시킵니다.

```
@README_백신대응.md 4절에서 «(지워진 파일 이름)» 원문을 찾아, 이 폴더의 같은 자리에 글자 하나 바꾸지 말고 그대로 만들어줘.
다 만들면 2절 표의 지문(줄 끝을 LF로 맞춘 뒤 SHA-256 앞 12자리)과 같은지 확인해줘. 다른 파일은 건드리지 마.
────────────────────────────
[확인할 것]  지문이 «같음»인가
```

그래도 다시 지워지면 **백신 이름**(V3 · 알약 · Windows 보안 등)과 알림에 뜬 **진단명**을 캡처해 강사에게 보냅니다. 그 사이에는 강사 화면 공유를 보며 따라가고, 규칙 채점(«규칙으로 채점»)은 로컬에서 그대로 할 수 있습니다.

### 원문 — `index.html`

지문 `ba475f289ace`

````html
<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>고객 한마디 분류기</title>
<meta name="description" content="고객 문의 한 줄을 넣으면 분류·감정·긴급도를 붙입니다. 기준은 사람이 정했습니다.">
<link rel="stylesheet" href="style.css">
</head>
<body>
<main id="app">

  <header class="top">
    <div class="badge">2주차 · 목업</div>
    <h1>고객 한마디 분류기</h1>
    <p class="muted">문의 한 줄을 넣으면 <b>분류 · 감정 · 긴급도</b>를 붙입니다.
      기준은 <b>사람이 정했고</b>, AI는 그 기준을 따릅니다.</p>
  </header>

  <nav class="tabs" role="tablist">
    <button role="tab" data-tab="try" aria-selected="true">분류해 보기</button>
    <button role="tab" data-tab="score" aria-selected="false">채점</button>
    <button role="tab" data-tab="rules" aria-selected="false">기준</button>
  </nav>

  <!-- 분류해 보기 ─────────────────────────────── -->
  <section id="tab-try" class="panel">
    <label for="input" class="label">고객 문의</label>
    <textarea id="input" rows="4" placeholder="예) 앱 로그인이 사흘째 안 돼요. 고쳐지긴 하나요?"></textarea>
    <div class="row">
      <button id="btn-sample" class="ghost">예시 문장 넣기</button>
      <button id="btn-classify" class="primary">분류하기</button>
    </div>

    <div id="sent" class="sent" hidden>
      <div class="label">AI에 보낸 문장 <span class="muted small">— 내 컴퓨터에서 가린 뒤</span></div>
      <p id="sent-text"></p>
      <p id="sent-found" class="small"></p>
    </div>

    <div id="result" hidden>
      <div class="card" id="card-main">
        <div class="by" id="main-by"></div>
        <div class="chips" id="main-chips"></div>
        <p class="reason" id="main-reason"></p>
      </div>
      <div class="card sub" id="card-rule">
        <div class="by">규칙이라면</div>
        <div class="chips" id="rule-chips"></div>
        <p class="reason small" id="rule-reason"></p>
      </div>
      <p id="note" class="note" hidden></p>
    </div>
  </section>

  <!-- 채점 ───────────────────────────────────── -->
  <section id="tab-score" class="panel" hidden>
    <p class="muted">정답을 붙여 둔 <b>100건</b>으로 채점합니다. 정답도 사람이 붙였습니다.</p>
    <div class="row">
      <button id="btn-score-rule" class="primary">규칙으로 채점</button>
      <button id="btn-score-ai" class="ghost">AI로 채점</button>
    </div>
    <p id="score-msg" class="note" hidden></p>

    <table id="score-table" class="score" hidden>
      <thead><tr><th></th><th>규칙</th><th>AI</th></tr></thead>
      <tbody>
        <tr><th>분류</th><td data-k="rule-category">—</td><td data-k="ai-category">—</td></tr>
        <tr><th>감정</th><td data-k="rule-sentiment">—</td><td data-k="ai-sentiment">—</td></tr>
        <tr><th>긴급도</th><td data-k="rule-urgency">—</td><td data-k="ai-urgency">—</td></tr>
        <tr><th>셋 다 맞음</th><td data-k="rule-all">—</td><td data-k="ai-all">—</td></tr>
      </tbody>
    </table>

    <div id="wrong" hidden>
      <h3>틀린 문장 <span id="wrong-who" class="muted small"></span></h3>
      <ol id="wrong-list" class="wrong"></ol>
    </div>
    <a id="btn-download" class="ghost" download="ai_채점결과.json" hidden>AI 채점 결과 내려받기</a>
  </section>

  <!-- 기준 ───────────────────────────────────── -->
  <section id="tab-rules" class="panel" hidden>
    <p id="owner" class="note"></p>
    <h3>분류</h3>
    <table class="crit"><tbody id="crit-cats"></tbody></table>
    <p class="small"><b>여러 분류에 걸치면</b> <span id="crit-priority"></span></p>
    <p class="small muted" id="crit-priority-reason"></p>
    <h3>감정</h3>
    <p class="small" id="crit-sent"></p>
    <h3>긴급도</h3>
    <p class="small" id="crit-urg"></p>
  </section>

  <footer class="fineprint">
    문장은 모두 만들어낸 것입니다. 실제 고객은 없습니다.
    AI에 보내기 전 개인정보를 <b>브라우저 안에서</b> 가립니다.
  </footer>
</main>

<script src="rules.js"></script>
<script src="mask.js"></script>
<script src="app.js"></script>
</body>
</html>
````

### 원문 — `app.js`

지문 `1f41fb94c8f7`

````js
/* 고객 한마디 분류기 — 화면.
 *
 * 흐름: 문장 → 가림(mask.js, 브라우저 안) → AI(api/classify) → 실패하면 규칙(rules.js)
 * 채점: 정답 100건을 규칙으로, 또는 AI로(20건씩 다섯 번) 돌려 맞힌 비율을 잰다.
 */
(function () {
  "use strict";
  const $ = s => document.querySelector(s);
  const S = { criteria: null, test: [], practice: [], aiResults: null };

  async function load() {
    const [c, t, p] = await Promise.all([
      fetch("criteria.json").then(r => r.json()),
      fetch("data/answer100.json").then(r => r.json()),
      fetch("data/practice200.json").then(r => r.json()),
    ]);
    S.criteria = c; S.test = t; S.practice = p;
    renderCriteria();
  }

  // ── 탭 ──────────────────────────────────────────────
  document.querySelectorAll(".tabs button").forEach(b => b.addEventListener("click", () => {
    document.querySelectorAll(".tabs button").forEach(x => x.setAttribute("aria-selected", x === b));
    ["try", "score", "rules"].forEach(k => { $("#tab-" + k).hidden = k !== b.dataset.tab; });
  }));

  // ── AI 호출 ─────────────────────────────────────────
  async function askAI(maskedTexts) {
    try {
      const r = await fetch("api/classify", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ texts: maskedTexts, criteria: S.criteria }),
      });
      if (!r.ok) return { results: null, reason: `서버 함수가 없습니다 (${r.status}) — 배포하면 생깁니다` };
      return await r.json();
    } catch (e) {
      return { results: null, reason: "서버 함수에 닿지 못했습니다" };
    }
  }

  function chips(el, res) {
    el.innerHTML = ["category", "sentiment", "urgency"]
      .map(k => `<span class="chip ${res[k]}">${res[k]}</span>`).join("");
  }

  // ── 분류해 보기 ─────────────────────────────────────
  $("#btn-sample").addEventListener("click", () => {
    const r = S.practice[Math.floor(Math.random() * S.practice.length)];
    $("#input").value = r.text;
  });

  $("#btn-classify").addEventListener("click", async () => {
    const text = $("#input").value.trim();
    if (!text) return;
    const btn = $("#btn-classify");
    btn.disabled = true; btn.textContent = "분류 중…";

    const m = Mask.mask(text);
    $("#sent").hidden = false;
    $("#sent-text").textContent = m.masked;
    $("#sent-found").innerHTML = m.found.length
      ? m.found.map(f => `<span class="tag">${f.type} 가림</span>`).join("")
      : `<span class="muted">가린 것 없음</span>`;

    const rule = Rules.classify(m.masked, S.criteria);
    const ai = await askAI([m.masked]);
    const got = ai.results && ai.results[0];

    $("#result").hidden = false;
    if (got) {
      $("#main-by").textContent = "AI · " + (ai.model || "");
      chips($("#main-chips"), got);
      $("#main-reason").textContent = got.reason || "";
      $("#note").hidden = true;
    } else {
      $("#main-by").textContent = "규칙";
      chips($("#main-chips"), rule);
      $("#main-reason").textContent = `분류: ${rule.why.category} · 감정: ${rule.why.sentiment} · 긴급도: ${rule.why.urgency}`;
      $("#note").hidden = false;
      $("#note").textContent = `AI 없이 규칙으로만 분류했습니다 — ${ai.reason || "AI 응답 없음"}`;
    }
    chips($("#rule-chips"), rule);
    $("#rule-reason").textContent = `분류: ${rule.why.category}`;
    $("#card-rule").hidden = !got;

    btn.disabled = false; btn.textContent = "분류하기";
  });

  // ── 채점 ───────────────────────────────────────────
  function pct(x) { return x.toFixed(x % 1 ? 1 : 0) + "%"; }

  function showScore(who, s) {
    $("#score-table").hidden = false;
    for (const k of ["category", "sentiment", "urgency"]) {
      document.querySelector(`[data-k="${who}-${k}"]`).textContent = pct(s.accuracy[k]);
    }
    document.querySelector(`[data-k="${who}-all"]`).textContent = `${s.n - s.wrong.length} / ${s.n}`;
    $("#wrong").hidden = false;
    $("#wrong-who").textContent = (who === "ai" ? "— AI" : "— 규칙") + " · 정답 → 판정";
    $("#wrong-list").innerHTML = s.wrong.slice(0, 15).map(w => {
      const diff = ["category", "sentiment", "urgency"].filter(k => w.got[k] !== w.want[k])
        .map(k => `${w.want[k]}→${w.got[k]}`).join(" · ");
      return `<li><span class="t">${w.text}</span><br><span class="d">${diff}${w.note ? " · " + w.note : ""}</span></li>`;
    }).join("") + (s.wrong.length > 15 ? `<li class="d">… 외 ${s.wrong.length - 15}건</li>` : "");
  }

  $("#btn-score-rule").addEventListener("click", () => {
    const s = Rules.score(S.test, r => Rules.classify(Mask.mask(r.text).masked, S.criteria));
    showScore("rule", s);
    $("#score-msg").hidden = true;
  });

  $("#btn-score-ai").addEventListener("click", async () => {
    const btn = $("#btn-score-ai");
    btn.disabled = true;
    const masked = S.test.map(r => Mask.mask(r.text).masked);
    const results = [];
    for (let i = 0; i < masked.length; i += 20) {
      btn.textContent = `AI 채점 중… ${i}/${masked.length}`;
      const r = await askAI(masked.slice(i, i + 20));
      if (!r.results) {
        $("#score-msg").hidden = false;
        $("#score-msg").textContent = `AI로 채점하지 못했습니다 — ${r.reason}`;
        btn.disabled = false; btn.textContent = "AI로 채점";
        return;
      }
      results.push(...r.results);
    }
    // 답을 못 받은 문장은 «오답»으로 센다 — 빠진 것을 빼고 세면 점수가 부풀려진다
    const miss = { category: "-", sentiment: "-", urgency: "-" };
    S.aiResults = results;
    const s = Rules.score(S.test, (r, i) => results[i] || miss);
    showScore("ai", s);
    const blank = results.filter(x => !x).length;
    $("#score-msg").hidden = !blank;
    if (blank) $("#score-msg").textContent = `AI가 답하지 않은 문장 ${blank}건은 오답으로 셌습니다.`;
    // 결과 파일은 학생이 직접 누르는 링크로 내려받는다
    const rows = S.test.map((r, i) => ({ id: r.id, text: r.text, 정답: r, AI: S.aiResults[i] }));
    $("#btn-download").href = "data:application/json;charset=utf-8," + encodeURIComponent(JSON.stringify(rows, null, 1));
    $("#btn-download").hidden = false;
    btn.disabled = false; btn.textContent = "AI로 채점";
  });

  // ── 기준 ───────────────────────────────────────────
  function renderCriteria() {
    const c = S.criteria;
    $("#owner").textContent = c.owner;
    $("#crit-cats").innerHTML = c.categories
      .map(x => `<tr><td>${x.name}</td><td>${x.definition}</td></tr>`).join("");
    $("#crit-priority").textContent = c.priority.join(" → ") + " 순서로 먼저 봅니다.";
    $("#crit-priority-reason").textContent = c.priority_reason;
    $("#crit-sent").textContent = c.sentiment.guide;
    $("#crit-urg").textContent = c.urgency.guide;
  }

  load();
})();
````

### 원문 — `style.css`

지문 `993eb6a515fd`

````css
:root {
  --bg: #f6f7f9; --panel: #ffffff; --ink: #14171c; --body: #3a404b; --dim: #7c838f;
  --line: #e3e6eb; --accent: #4f46e5; --accent-soft: #eef0ff;
  --ok: #2e7d32; --ok-soft: #e9f5ea; --warn: #b26a00; --warn-soft: #fdf3e3;
  --bad: #c62828; --bad-soft: #fdecec;
  --radius: 12px;
}
* { box-sizing: border-box; }
body {
  margin: 0; background: var(--bg); color: var(--body);
  font-family: Pretendard, "Apple SD Gothic Neo", "Malgun Gothic", system-ui, sans-serif;
  -webkit-font-smoothing: antialiased; line-height: 1.6;
}
#app { max-width: 640px; margin: 0 auto; padding: 20px 16px 48px; }
h1 { font-size: 24px; color: var(--ink); margin: 6px 0 4px; letter-spacing: -0.4px; }
h3 { font-size: 15px; color: var(--ink); margin: 22px 0 8px; }
.badge { display: inline-block; font-size: 11px; font-weight: 700; color: var(--accent);
  background: var(--accent-soft); padding: 3px 9px; border-radius: 999px; }
.muted { color: var(--dim); } .small { font-size: 13px; }
.top p { margin: 4px 0 16px; }

.tabs { display: flex; gap: 6px; background: var(--panel); border: 1px solid var(--line);
  border-radius: var(--radius); padding: 5px; margin-bottom: 14px; }
.tabs button { flex: 1; border: 0; background: transparent; padding: 9px 4px; border-radius: 8px;
  font: inherit; font-weight: 700; font-size: 14px; color: var(--dim); cursor: pointer; }
.tabs button[aria-selected="true"] { background: var(--accent-soft); color: var(--accent); }

.panel { background: var(--panel); border: 1px solid var(--line); border-radius: var(--radius);
  padding: 16px; }
.label { font-size: 12px; font-weight: 700; color: var(--dim); margin-bottom: 6px; display: block; }
textarea { width: 100%; font: inherit; font-size: 15px; padding: 12px; border: 1px solid var(--line);
  border-radius: 10px; resize: vertical; background: #fff; color: var(--ink); }
textarea:focus { outline: 2px solid var(--accent-soft); border-color: var(--accent); }
.row { display: flex; gap: 8px; margin: 10px 0 4px; }
button.primary, button.ghost, a.ghost { flex: 1; text-align: center; text-decoration: none; font: inherit; font-weight: 700; font-size: 14px;
  padding: 11px 12px; border-radius: 10px; cursor: pointer; }
button.primary { background: var(--accent); color: #fff; border: 1px solid var(--accent); }
button.ghost, a.ghost { background: #fff; color: var(--ink); border: 1px solid var(--line); }
a.ghost { display: block; margin-top: 10px; }
a.ghost[hidden] { display: none; }
button:disabled { opacity: .5; cursor: default; }

.sent { margin-top: 14px; padding: 12px; border-radius: 10px; background: #fafbfc;
  border: 1px dashed var(--line); }
.sent p { margin: 4px 0 0; color: var(--ink); }
.tag { display: inline-block; font-size: 11px; font-weight: 700; padding: 2px 7px; border-radius: 6px;
  background: var(--warn-soft); color: var(--warn); margin: 2px 4px 0 0; }

.card { margin-top: 12px; padding: 14px; border-radius: var(--radius); border: 1px solid var(--line);
  background: #fff; box-shadow: 0 1px 2px rgba(20,23,28,.04); }
.card.sub { background: #fafbfc; }
.by { font-size: 11px; font-weight: 800; letter-spacing: .06em; color: var(--dim); margin-bottom: 8px; }
.chips { display: flex; flex-wrap: wrap; gap: 6px; }
.chip { font-size: 13px; font-weight: 700; padding: 5px 10px; border-radius: 8px;
  background: var(--accent-soft); color: var(--accent); }
.chip.부정, .chip.높음 { background: var(--bad-soft); color: var(--bad); }
.chip.긍정, .chip.낮음 { background: var(--ok-soft); color: var(--ok); }
.chip.중립, .chip.보통 { background: #f1f2f4; color: var(--body); }
.reason { margin: 10px 0 0; font-size: 14px; color: var(--body); }
.note { margin: 12px 0 0; padding: 10px 12px; border-radius: 10px; background: var(--warn-soft);
  color: var(--warn); font-size: 13px; }

table { width: 100%; border-collapse: collapse; font-size: 14px; }
table.score { margin-top: 14px; }
table.score th, table.score td { padding: 10px 8px; border-bottom: 1px solid var(--line); text-align: left; }
table.score td { font-variant-numeric: tabular-nums; font-weight: 700; color: var(--ink); }
table.score thead th { font-size: 12px; color: var(--dim); }
table.crit td { padding: 8px 6px; border-bottom: 1px solid var(--line); vertical-align: top; font-size: 13px; }
table.crit td:first-child { font-weight: 800; color: var(--ink); white-space: nowrap; }

ol.wrong { padding-left: 18px; font-size: 13px; }
ol.wrong li { margin: 0 0 10px; }
ol.wrong .t { color: var(--ink); }
ol.wrong .d { color: var(--dim); }

.fineprint { margin-top: 18px; font-size: 12px; color: var(--dim); text-align: center; }
````

### 원문 — `.claude/hooks/block_secrets.py`

지문 `c46779ce8317`

````python
# -*- coding: utf-8 -*-
"""검문 훅 — 열쇠가 섞인 채 저장 지점을 남기거나 올리지 못하게 막는다 (2부 7-15).

언제 도나
    Claude Code가 명령을 실행하기 직전(PreToolUse). 그 명령에 git commit · push · add 가 있을 때만 검사한다.

무엇을 보나
    그 명령의 글자 자체 — 파일에 열쇠를 써 넣으면서 같은 줄에서 바로 저장하는 경우를 잡는다.
    올라갈 수 있는 파일 — 이미 담아 둔 것(staged) · 고친 것 · 새로 생긴 것(제외 목록에 든 것은 빼고).
    push 라면 저장소에 든 파일 전부.

무엇을 하나
    열쇠 모양의 값이 있으면 exit 2 로 그 명령을 막고, 어느 파일 몇째 줄인지 알려 준다.
    찾은 값은 앞 네 글자만 보여 준다 — 검문이 열쇠를 대화에 옮겨 적으면 안 되니까.

무엇을 하지 않나
    파일을 고치거나 지우지 않는다. 밖으로 아무것도 보내지 않는다. 검사 말고는 아무 일도 하지 않는다.

설정 (.claude/settings.json)
    "hooks": { "PreToolUse": [ { "matcher": "Bash|PowerShell",
        "hooks": [ { "type": "command", "command": "python",
                     "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/block_secrets.py"] } ] } ] }
"""
import json
import os
import re
import subprocess
import sys

# 열쇠 모양 — 이름, 무늬
PATTERNS = [
    ("Gemini/Google API 키", re.compile(r"AIza[0-9A-Za-z_\-]{20,}")),
    ("Anthropic 키", re.compile(r"sk-ant-[0-9A-Za-z_\-]{20,}")),
    ("OpenAI 키", re.compile(r"sk-(?:proj-)?[0-9A-Za-z]{20,}")),
    ("GitHub 토큰", re.compile(r"gh[pousr]_[0-9A-Za-z]{30,}")),
    ("디스코드 웹훅 주소", re.compile(r"https://(?:ptb\.|canary\.)?discord(?:app)?\.com/api/webhooks/\d+/[\w\-]+")),
    ("코드에 적힌 비밀 값", re.compile(r"(?i)\b(?:api[_-]?key|secret|token|password)\b\s*[:=]\s*[\"'][^\"'\s]{16,}[\"']")),
]
GIT_ACTION = re.compile(r"\bgit\b(?:\s+-\S+(?:\s+\S+)?)*\s+(commit|push|add)\b")
MAX_BYTES = 2_000_000          # 이보다 큰 파일은 데이터로 보고 건너뛴다


def git(root, *args):
    r = subprocess.run(["git", "-c", "core.quotepath=false", *args], cwd=root,
                       capture_output=True, text=True, encoding="utf-8", errors="replace")
    return r.stdout if r.returncode == 0 else ""


def candidates(root, action):
    names = set()
    names.update(git(root, "diff", "--cached", "--name-only", "-z").split("\0"))
    names.update(git(root, "ls-files", "-m", "-o", "--exclude-standard", "-z").split("\0"))
    if action == "push":
        names.update(git(root, "ls-files", "-z").split("\0"))
    return sorted(n for n in names if n)


def scan(root, rel):
    path = os.path.join(root, rel)
    try:
        if not os.path.isfile(path) or os.path.getsize(path) > MAX_BYTES:
            return []
        with open(path, "rb") as f:
            raw = f.read()
    except OSError:
        return []
    if b"\0" in raw[:8000]:            # 그림 · 압축 파일 같은 바이너리
        return []
    found = []
    for no, line in enumerate(raw.decode("utf-8", errors="ignore").splitlines(), 1):
        for label, pat in PATTERNS:
            m = pat.search(line)
            if m:
                found.append((rel, no, label, m.group(0)[:4] + "…"))
                break
    return found


def main():
    # 윈도우의 기본 문자표(cp949)로는 «—» 같은 글자를 못 써서, 알림을 쓰다 죽으면 막지 못하고 통과된다.
    # 들어오는 것도 나가는 것도 UTF-8 로 못 박는다.
    try:
        sys.stderr.reconfigure(encoding="utf-8", errors="replace")
    except Exception:
        pass
    try:
        data = json.loads(sys.stdin.buffer.read().decode("utf-8", errors="replace"))
    except Exception:
        return 0                        # 읽을 수 없는 입력이면 막지 않는다
    command = str((data.get("tool_input") or {}).get("command") or "")
    m = GIT_ACTION.search(command)
    if not m:
        return 0
    # 명령 한 줄 안에서 파일에 열쇠를 써 넣고 곧바로 저장하면(… >> app.js && git commit),
    # 이 훅이 도는 순간에는 열쇠가 아직 파일에 없다. 그래서 명령 글자 자체도 본다 (2026-10-22 실측).
    for label, pat in PATTERNS:
        cm = pat.search(command)
        if cm:
            print("검문 훅이 막았습니다 — 저장하거나 올리는 명령 안에 열쇠로 보이는 값이 함께 적혀 있습니다.\n"
                  f"  명령  {label}  {cm.group(0)[:4]}…\n"
                  "열쇠는 코드에 두지 않고 배포 서비스의 설정에만 둡니다(7-5).", file=sys.stderr)
            return 2
    root = data.get("cwd") or os.environ.get("CLAUDE_PROJECT_DIR") or os.getcwd()
    top = git(root, "rev-parse", "--show-toplevel").strip()
    if not top:
        return 0                        # 저장소가 아니면 검사할 것이 없다
    hits = []
    for rel in candidates(top, m.group(1)):
        hits.extend(scan(top, rel))
    if not hits:
        return 0
    lines = ["검문 훅이 막았습니다 — 열쇠로 보이는 값이 올라갈 수 있는 파일에 있습니다."]
    for rel, no, label, head in hits[:10]:
        lines.append(f"  {rel}:{no}  {label}  {head}")
    if len(hits) > 10:
        lines.append(f"  … 외 {len(hits) - 10}곳")
    lines.append("열쇠는 코드에 두지 않고 배포 서비스의 설정에만 둡니다(7-5). 그 줄을 지운 뒤 다시 시키십시오.")
    lines.append("이미 저장 지점에 들어갔거나 올라갔다면, 그 열쇠를 먼저 폐기합니다(7-6).")
    print("\n".join(lines), file=sys.stderr)
    return 2


if __name__ == "__main__":
    sys.exit(main())
````

