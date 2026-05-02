<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="簡易スキー解析" />
  <title>簡易スキー解析</title>

  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/pose"></script>
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/drawing_utils"></script>

  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif;
      text-align: center;
      margin: 0;
      padding: 16px;
      background: #fafafa;
      color: #222;
    }
    h2 {
      margin: 8px 0 16px;
      font-size: 20px;
    }
    .wrap {
      max-width: 520px;
      margin: 0 auto;
    }
    .controls {
      margin-bottom: 12px;
    }
    input[type="file"] {
      width: 100%;
      max-width: 360px;
    }
    canvas {
      width: 100%;
      max-width: 480px;
      border: 1px solid #ccc;
      border-radius: 8px;
      background: #000;
    }
    .info {
      margin-top: 12px;
      padding: 12px;
      background: #fff;
      border: 1px solid #ddd;
      border-radius: 8px;
      text-align: left;
      max-width: 480px;
      margin-left: auto;
      margin-right: auto;
    }
    .info p {
      margin: 6px 0;
      font-size: 16px;
    }
    .hint {
      font-size: 13px;
      color: #666;
      margin-top: 10px;
      line-height: 1.5;
    }
    video {
      display: none;
    }
    .btn {
      display: inline-block;
      margin-top: 10px;
      padding: 10px 14px;
      border: none;
      border-radius: 8px;
      background: #1e88e5;
      color: #fff;
      font-size: 15px;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <h2>🎿 簡易スキー解析（正面）</h2>

    <div class="controls">
      <input type="file" id="videoInput" accept="video/*" />
      <button class="btn" id="playBtn" type="button">再生 / 解析開始</button>
    </div>

    <video id="video" playsinline webkit-playsinline muted preload="auto"></video>
    <canvas id="canvas" width="480" height="360"></canvas>

    <div class="info">
      <p>膝角度：<span id="knee">-</span></p>
      <p>股関節：<span id="hip">-</span></p>
      <p>肩の傾き：<span id="shoulder">-</span></p>
    </div>

    <div class="hint">
      iPhoneではSafariで開いて使ってください。ホーム画面に追加すると、アプリのように起動できます。
    </div>
  </div>

  <script>
    const video = document.getElementById('video');
    const canvas = document.getElementById('canvas');
    const ctx = canvas.getContext('2d');

    const kneeText = document.getElementById('knee');
    const hipText = document.getElementById('hip');
    const shoulderText = document.getElementById('shoulder');
    const playBtn = document.getElementById('playBtn');
    const videoInput = document.getElementById('videoInput');

    const pose = new Pose({
      locateFile: file => `https://cdn.jsdelivr.net/npm/@mediapipe/pose/${file}`
    });

    pose.setOptions({
      modelComplexity: 0,
      smoothLandmarks: true,
      selfieMode: true
    });

    function angle(a, b, c) {
      const ab = [a.x - b.x, a.y - b.y];
      const cb = [c.x - b.x, c.y - b.y];
      const dot = ab[0] * cb[0] + ab[1] * cb[1];
      const magA = Math.hypot(ab[0], ab[1]);
      const magC = Math.hypot(cb[0], cb[1]);
      const denom = magA * magC;
      if (!denom) return 0;
      const cos = Math.max(-1, Math.min(1, dot / denom));
      return Math.acos(cos) * (180 / Math.PI);
    }

    function shoulderTilt(lm) {
      const dx = lm[12].x - lm[11].x;
      const dy = lm[12].y - lm[11].y;
      return Math.atan2(dy, dx) * (180 / Math.PI);
    }

    pose.onResults(results => {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.drawImage(results.image, 0, 0, canvas.width, canvas.height);

      if (results.poseLandmarks) {
        const lm = results.poseLandmarks;
        drawConnectors(ctx, lm, POSE_CONNECTIONS);
        drawLandmarks(ctx, lm);

        const knee = angle(lm[24], lm[26], lm[28]);
        const hip = angle(lm[12], lm[24], lm[26]);
        const shoulder = shoulderTilt(lm);

        kneeText.textContent = knee.toFixed(1) + '°';
        hipText.textContent = hip.toFixed(1) + '°';
        shoulderText.textContent = shoulder.toFixed(1) + '°';
      }
    });

    async function startAnalysis() {
      if (!video.src) return;
      try {
        await video.play();
      } catch (e) {}
      while (!video.paused && !video.ended) {
        await pose.send({ image: video });
      }
    }

    playBtn.addEventListener('click', startAnalysis);

    video.addEventListener('loadedmetadata', () => {
      canvas.width = video.videoWidth || 480;
      canvas.height = video.videoHeight || 360;
      startAnalysis();
    });

    video.addEventListener('ended', () => {
      kneeText.textContent = '-';
      hipText.textContent = '-';
      shoulderText.textContent = '-';
    });

    videoInput.addEventListener('change', e => {
      const file = e.target.files[0];
      if (file) {
        video.pause();
        video.src = URL.createObjectURL(file);
        video.load();
      }
    });
  </script>
</body>
</html>
