<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>1分ミッション</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", sans-serif;
      background: #111318;
      color: #f5f7fa;
      padding: 20px;
    }
    .app {
      max-width: 600px;
      margin: 0 auto;
    }
    .card {
      background: #1b1f27;
      border: 1px solid #2c3240;
      border-radius: 16px;
      padding: 18px;
      margin-bottom: 16px;
    }
    h1 {
      margin: 0 0 8px;
      font-size: 22px;
    }
    .mission-box {
      background: #252b38;
      border-radius: 12px;
      padding: 14px;
      margin: 12px 0;
      font-size: 18px;
      font-weight: 700;
    }
    .timer {
      font-size: 40px;
      font-weight: 800;
      font-variant-numeric: tabular-nums;
      margin: 10px 0 14px;
      color: #4ade80;
    }
    .timer.urgent {
      color: #f87171;
    }
    button {
      border: none;
      border-radius: 10px;
      padding: 10px 16px;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
      background: #3b82f6;
      color: #fff;
      margin-right: 8px;
      margin-bottom: 8px;
    }
    button.secondary {
      background: #333a4a;
      color: #e5e7eb;
    }
    button.danger {
      background: #dc2626;
      color: #fff;
    }
    input[type="text"] {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid #384152;
      background: #111318;
      color: #fff;
      font-size: 15px;
      margin-bottom: 10px;
    }
    .tabs {
      display: flex;
      gap: 8px;
      margin-bottom: 12px;
    }
    .tab.active {
      background: #3b82f6;
    }
    .tab:not(.active) {
      background: #262c3a;
    }
    .post {
      background: #151820;
      border: 1px solid #2a303d;
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 12px;
    }
    .post img {
      width: 100%;
      max-height: 360px;
      object-fit: cover;
      border-radius: 10px;
      margin-bottom: 10px;
      display: block;
    }
    .meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 13px;
      color: #9ca3af;
    }
    .note {
      font-size: 13px;
      color: #9ca3af;
      margin-top: 6px;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="card">
      <h1>1分ミッション</h1>
      <div class="note">制限時間 01:00（60秒）以内に写真を撮って投稿しよう</div>

      <div class="mission-box" id="missionText">今日一番テンションが上がったものを撮る</div>
      <div class="timer" id="timerDisplay">01:00</div>

      <div>
        <button id="startBtn" type="button">1分スタート</button>
        <button id="resetBtn" class="secondary" type="button">リセット</button>
      </div>

      <div style="margin-top: 12px;">
        <input id="cameraInput" type="file" accept="image/*" capture="environment" />
      </div>
      <div class="note" id="statusText">カメラで撮影するか画像を選んでください。</div>
    </div>

    <div class="card">
      <div class="tabs">
        <button id="tabFriends" class="tab active" type="button">友達</button>
        <button id="tabWorld" class="tab" type="button">世界中</button>
      </div>
      <div id="feedList"></div>
    </div>

    <div class="card">
      <strong>1位特典：次のお題を設定</strong>
      <div class="note">お題を更新すると上のミッションに反映されます。</div>
      <div style="margin-top: 10px;">
        <input id="nextMissionInput" type="text" placeholder="例：一番好きな飲み物を撮る" />
        <button id="setMissionBtn" type="button">お題を変更</button>
      </div>
    </div>
  </div>

  <script>
    const INITIAL_SECONDS = 60;
    let remainingSeconds = INITIAL_SECONDS;
    let timerId = null;
    let currentTab = "friends";
    let currentMission = "今日一番テンションが上がったものを撮る";

    const posts = [
      {
        id: 1,
        scope: "friends",
        mission: "今日一番テンションが上がったものを撮る",
        imageUrl: "https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?auto=format&fit=crop&w=800&q=60",
        votes: 3,
        createdAt: "たった今"
      },
      {
        id: 2,
        scope: "world",
        mission: "今日一番テンションが上がったものを撮る",
        imageUrl: "https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=800&q=60",
        votes: 5,
        createdAt: "5分前"
      }
    ];

    const missionTextEl = document.getElementById("missionText");
    const timerDisplayEl = document.getElementById("timerDisplay");
    const startBtn = document.getElementById("startBtn");
    const resetBtn = document.getElementById("resetBtn");
    const cameraInput = document.getElementById("cameraInput");
    const statusTextEl = document.getElementById("statusText");
    const feedListEl = document.getElementById("feedList");
    const tabFriendsEl = document.getElementById("tabFriends");
    const tabWorldEl = document.getElementById("tabWorld");
    const nextMissionInputEl = document.getElementById("nextMissionInput");
    const setMissionBtn = document.getElementById("setMissionBtn");

    function formatTime(sec) {
      const safe = Math.max(0, sec);
      const m = String(Math.floor(safe / 60)).padStart(2, "0");
      const s = String(safe % 60).padStart(2, "0");
      return `${m}:${s}`;
    }

    function renderTimer() {
      timerDisplayEl.textContent = formatTime(remainingSeconds);
      timerDisplayEl.classList.toggle("urgent", remainingSeconds <= 10 && remainingSeconds > 0);
    }

    function stopTimer() {
      if (timerId !== null) {
        clearInterval(timerId);
        timerId = null;
      }
    }

    function compressImage(file) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = () => {
          const img = new Image();
          img.onload = () => {
            const maxWidth = 900;
            const scale = img.width > maxWidth ? maxWidth / img.width : 1;
            const canvas = document.createElement("canvas");
            canvas.width = Math.round(img.width * scale);
            canvas.height = Math.round(img.height * scale);
            const ctx = canvas.getContext("2d");
            ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
            resolve(canvas.toDataURL("image/jpeg", 0.75));
          };
          img.onerror = reject;
          img.src = reader.result;
        };
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    function renderFeed() {
      const filtered = posts.filter((p) => p.scope === currentTab);
      if (filtered.length === 0) {
        feedListEl.innerHTML = '<div class="note">まだ投稿がありません。</div>';
        return;
      }
      feedListEl.innerHTML = filtered
        .map(
          (p) => `
          <div class="post" data-id="${p.id}">
            <div class="note" style="margin-top:0;margin-bottom:8px;">お題：${escapeHtml(p.mission)}</div>
            <img src="${p.imageUrl}" alt="投稿画像" />
            <div class="meta">
              <span>${p.createdAt}</span>
              <div>
                <button type="button" class="secondary vote-btn" data-id="${p.id}">👍 ${p.votes}</button>
                <button type="button" class="danger report-btn" data-id="${p.id}">通報</button>
              </div>
            </div>
          </div>
        `
        )
        .join("");

      feedListEl.querySelectorAll(".vote-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          const id = Number(btn.dataset.id);
          const target = posts.find((item) => item.id === id);
          if (target) {
            target.votes += 1;
            renderFeed();
          }
        });
      });

      feedListEl.querySelectorAll(".report-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          const id = Number(btn.dataset.id);
          const idx = posts.findIndex((item) => item.id === id);
          if (idx !== -1) {
            posts.splice(idx, 1);
            statusTextEl.textContent = "投稿を通報して非表示にしました。";
            renderFeed();
          }
        });
      });
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    startBtn.addEventListener("click", () => {
      if (timerId !== null) return;
      if (remainingSeconds <= 0) remainingSeconds = INITIAL_SECONDS;
      statusTextEl.textContent = "タイマー作動中！1分以内に撮影してください。";
      timerId = setInterval(() => {
        remainingSeconds -= 1;
        renderTimer();
        if (remainingSeconds <= 0) {
          stopTimer();
          statusTextEl.textContent = "時間切れ（00:00）！リセットして再挑戦できます。";
        }
      }, 1000);
    });

    resetBtn.addEventListener("click", () => {
      stopTimer();
      remainingSeconds = INITIAL_SECONDS;
      renderTimer();
      statusTextEl.textContent = "01:00 にリセットしました。";
    });

    cameraInput.addEventListener("change", async (e) => {
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      statusTextEl.textContent = "画像を処理中...";
      try {
        const compressedDataUrl = await compressImage(file);
        posts.unshift({
          id: Date.now(),
          scope: currentTab,
          mission: currentMission,
          imageUrl: compressedDataUrl,
          votes: 0,
          createdAt: "たった今"
        });
        stopTimer();
        remainingSeconds = INITIAL_SECONDS;
        renderTimer();
        renderFeed();
        cameraInput.value = "";
        statusTextEl.textContent = "投稿を追加しました！";
      } catch (err) {
        statusTextEl.textContent = "画像の読み込みに失敗しました。";
      }
    });

    tabFriendsEl.addEventListener("click", () => {
      currentTab = "friends";
      tabFriendsEl.classList.add("active");
      tabWorldEl.classList.remove("active");
      renderFeed();
    });

    tabWorldEl.addEventListener("click", () => {
      currentTab = "world";
      tabWorldEl.classList.add("active");
      tabFriendsEl.classList.remove("active");
      renderFeed();
    });

    setMissionBtn.addEventListener("click", () => {
      const val = nextMissionInputEl.value.trim();
      if (!val) return;
      currentMission = val;
      missionTextEl.textContent = currentMission;
      nextMissionInputEl.value = "";
      statusTextEl.textContent = "お題を更新しました！";
    });

    missionTextEl.textContent = currentMission;
    renderTimer();
    renderFeed();
  </script>
</body>
</html>