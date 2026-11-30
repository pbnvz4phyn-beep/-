.# -<!DOCTYPE html>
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
      font-size