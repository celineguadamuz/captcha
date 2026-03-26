[captcha (4).html](https://github.com/user-attachments/files/26287085/captcha.4.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Human Check</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=Syne+Mono&display=swap');

*, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }

:root {
  --cream: #f5f0e8;
  --ink: #1a1614;
  --mid: #8a7f72;
  --dot: #1a1614;
  --accent: #e8533a;
  --accent2: #3a7ee8;
  --ok: #2d8a4e;
  --card: #faf7f2;
}

body {
  min-height: 100vh;
  background: var(--cream);
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Syne', sans-serif;
  overflow: hidden;
}

/* subtle noise texture on bg */
body::before {
  content: '';
  position: fixed; inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='200' height='200'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4'/%3E%3C/filter%3E%3Crect width='200' height='200' filter='url(%23n)' opacity='0.035'/%3E%3C/svg%3E");
  pointer-events: none; z-index: 0;
}

/* ── WRAPPER ── */
.wrap {
  position: relative; z-index: 1;
  display: flex; flex-direction: column; align-items: center;
  gap: 0;
}

/* ── TOP LABEL ── */
.top-label {
  align-self: flex-start;
  margin-left: 2px;
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  gap: 10px;
}
.top-label-text {
  font-family: 'Syne Mono', monospace;
  font-size: 9px;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: var(--mid);
}
.top-label-line {
  width: 40px; height: 1px;
  background: var(--mid);
  opacity: 0.75;
}

/* ── CARD ── */
.card {
  width: 580px;
  background: var(--card);
  border: 1.5px solid var(--ink);
  box-shadow: 6px 6px 0 var(--ink);
  position: relative;
  overflow: hidden;
}

/* ── CARD HEADER ── */
.card-header {
  border-bottom: 1.5px solid var(--ink);
  padding: 0 20px;
  height: 46px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: var(--ink);
}

.card-header-title {
  font-family: 'Syne Mono', monospace;
  font-size: 9px;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: var(--cream);
  min-width: 0;
  overflow: hidden;
  white-space: nowrap;
}

.card-header-right {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-shrink: 0;
}

.session-id {
  font-family: 'Syne Mono', monospace;
  font-size: 7px;
  letter-spacing: 2px;
  color: rgba(245,240,232,0.35);
}

/* ── REFRESH BTN ── */
.refresh-btn {
  background: transparent;
  border: 1px solid rgba(245,240,232,0.3);
  color: rgba(245,240,232,0.5);
  width: 24px; height: 24px;
  font-size: 14px;
  cursor: pointer;
  outline: none;
  display: flex; align-items: center; justify-content: center;
  transition: all 0.2s;
  line-height: 1;
}
.refresh-btn:hover {
  border-color: var(--cream);
  color: var(--cream);
}
.refresh-btn.spinning { animation: spin 0.4s linear; }
@keyframes spin { from{transform:rotate(0deg)} to{transform:rotate(-360deg)} }

/* ── STATUS CHIP ── */
.status-chip {
  position: absolute;
  top: 58px; right: 20px;
  font-family: 'Syne Mono', monospace;
  font-size: 7px;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--mid);
  transition: color 0.3s;
  z-index: 10;
}
.status-chip.on { color: var(--accent); }

/* ── CANVAS AREA ── */
.canvas {
  width: 100%;
  height: 380px;
  position: relative;
  overflow: hidden;
}

/* ── DOTS ── */
.dot {
  width: 4px; height: 4px;
  background: var(--dot);
  position: absolute;
  will-change: left, top;
  transition:
    left  1.2s cubic-bezier(0.65,0,0.2,1),
    top   1.2s cubic-bezier(0.65,0,0.2,1);
}
.dot.floating {
  animation: drift var(--dur,12s) ease-in-out infinite alternate;
  animation-delay: var(--delay,0s);
}
@keyframes drift {
  0%   { transform: translate(0,0); }
  33%  { transform: translate(var(--dx,30px), var(--dy,-20px)); }
  66%  { transform: translate(var(--dx2,-20px), var(--dy2,30px)); }
  100% { transform: translate(var(--dx3,40px), var(--dy3,15px)); }
}

/* ── I AM HUMAN BUTTON ── */
.hbtn {
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%,-50%);
  background: var(--ink);
  color: var(--cream);
  border: none;
  padding: 16px 40px;
  font-family: 'Syne', sans-serif;
  font-weight: 700;
  font-size: 12px;
  letter-spacing: 3px;
  text-transform: uppercase;
  cursor: pointer;
  z-index: 20;
  outline: none;
  transition: all 0.2s;
  box-shadow: 4px 4px 0 var(--accent);
}
.hbtn:hover {
  transform: translate(-52%,-52%);
  box-shadow: 6px 6px 0 var(--accent);
}
.hbtn:active {
  transform: translate(-49%,-49%);
  box-shadow: 2px 2px 0 var(--accent);
}

/* ── QUESTION AREA ── */
.qarea {
  position: absolute;
  bottom: 32px; left: 50%;
  transform: translateX(-50%);
  text-align: center;
  opacity: 0; pointer-events: none;
  transition: opacity 0.6s 0.2s;
  z-index: 20;
  width: 360px;
}
.qarea.visible { opacity:1; pointer-events:all; }

.qtxt {
  font-family: 'Syne', sans-serif;
  font-weight: 600;
  font-size: 10px;
  letter-spacing: 4px;
  text-transform: uppercase;
  color: var(--ink);
  margin-bottom: 14px;
}

.opts {
  display: flex;
  gap: 10px;
  justify-content: center;
}

.opt-btn {
  flex: 1;
  border: 1.5px solid var(--ink);
  background: var(--card);
  color: var(--ink);
  font-family: 'Syne Mono', monospace;
  font-size: 10px;
  letter-spacing: 2px;
  text-transform: uppercase;
  padding: 12px 8px;
  cursor: pointer;
  outline: none;
  box-shadow: 3px 3px 0 var(--ink);
  transition: all 0.15s;
}
.opt-btn:hover:not(:disabled) {
  background: var(--ink);
  color: var(--cream);
  transform: translate(-1px, -1px);
  box-shadow: 4px 4px 0 var(--accent);
}
.opt-btn:active:not(:disabled) {
  transform: translate(1px,1px);
  box-shadow: 1px 1px 0 var(--ink);
}
.opt-btn.correct {
  background: var(--ok);
  color: #fff;
  border-color: var(--ok);
  box-shadow: 3px 3px 0 #1a5c30;
}
.opt-btn.wrong {
  background: var(--accent);
  color: #fff;
  border-color: var(--accent);
  box-shadow: 3px 3px 0 #8a2010;
}
.opt-btn:disabled { cursor: default; }

.res {
  margin-top: 12px;
  font-family: 'Syne Mono', monospace;
  font-size: 8px;
  letter-spacing: 2px;
  text-transform: uppercase;
  height: 16px;
  color: transparent;
  transition: color 0.3s;
}
.res.ok { color: var(--ok); }
.res.no { color: var(--accent); }

/* ── PROGRESS BAR ── */
.pbar {
  position: absolute;
  bottom: 0; left: 0;
  height: 3px;
  background: var(--ink);
  width: 0%;
  transition: width 2.8s cubic-bezier(0.7,0,0.15,1);
}

/* ── SCAN LINE ── */
.sline {
  position: absolute;
  left: 0; right: 0; height: 1px;
  background: var(--accent);
  pointer-events: none;
  z-index: 30;
  opacity: 0;
}
.sline.run { animation: sd 0.8s ease-in forwards; }
@keyframes sd { 0%{top:46px;opacity:0.7} 100%{top:100%;opacity:0} }

/* ── CORNER ACCENTS ── */
.corner {
  position: absolute;
  width: 12px; height: 12px;
  border-color: var(--mid);
  border-style: solid; border-width: 0;
  opacity: 0.75;
}
.corner.tl { top:58px; left:10px;  border-top-width:1px; border-left-width:1px; }
.corner.tr { top:58px; right:10px; border-top-width:1px; border-right-width:1px; }
.corner.bl { bottom:10px; left:10px;  border-bottom-width:1px; border-left-width:1px; }
.corner.br { bottom:10px; right:10px; border-bottom-width:1px; border-right-width:1px; }

/* ── FOOTER BAR ── */
.card-footer {
  border-top: 1.5px solid var(--ink);
  padding: 10px 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: var(--cream);
}
.footer-left {
  font-family: 'Syne Mono', monospace;
  font-size: 7px;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--mid);
  transition: color 0.3s;
}
.footer-left.lit { color: var(--ink); }
.footer-badge {
  display: flex; align-items: center; gap: 8px;
}
.badge-pill {
  padding: 3px 10px;
  border: 1px solid var(--mid);
  font-family: 'Syne Mono', monospace;
  font-size: 7px;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--mid);
  transition: all 0.3s;
}
.badge-pill.verified {
  border-color: var(--ok);
  color: var(--ok);
  background: rgba(45,138,78,0.06);
}

/* ── BOTTOM META ── */
.bottom-meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 580px;
  margin-top: 14px;
  padding: 0 2px;
}
.meta-text {
  font-family: 'Syne Mono', monospace;
  font-size: 7px;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--mid);
  opacity: 0.6;
}

/* cursor */
.cursor-blink {
  display: inline-block;
  width: 2px; height: 10px;
  background: var(--cream);
  vertical-align: middle;
  margin-left: 3px;
  animation: cursor-blink 0.9s step-end infinite;
}
@keyframes cursor-blink { 0%,100%{opacity:1} 50%{opacity:0} }

/* ── BACKGROUND FLOATING DOTS ── */
.bg-dot {
  position: fixed;
  width: 4px; height: 4px;
  background: #000;
  opacity: 0.75;
  border-radius: 0;
  pointer-events: none;
  z-index: 1;
  animation: fdrift var(--fdur, 18s) ease-in-out infinite alternate;
  animation-delay: var(--fdelay, 0s);
}
@keyframes fdrift {
  0%   { transform: translate(0px, 0px); }
  33%  { transform: translate(var(--fx1, 40px), var(--fy1, -30px)); }
  66%  { transform: translate(var(--fx2, -30px), var(--fy2, 50px)); }
  100% { transform: translate(var(--fx3, 50px), var(--fy3, 20px)); }
}

/* ── FAIL OVERLAY ANIMATIONS ── */
@keyframes fail-bg-pulse {
  0%,100% { background: #0e0c0a; }
  50%      { background: #1a0a08; }
}
@keyframes fail-text-in {
  0%   { opacity:0; transform: scale(1.3); filter: blur(8px); }
  100% { opacity:1; transform: scale(1);   filter: blur(0); }
}
@keyframes fail-label-in {
  0%   { opacity:0; letter-spacing: 20px; }
  100% { opacity:1; letter-spacing: 6px; }
}
@keyframes fail-line-in {
  0%   { width:0; }
  100% { width:60px; }
}
@keyframes fail-sub-in {
  0%   { opacity:0; transform: translateY(10px); }
  100% { opacity:1; transform: translateY(0); }
}
@keyframes fail-btn-in {
  0%   { opacity:0; transform: translateY(20px); }
  100% { opacity:1; transform: translateY(0); }
}
@keyframes fail-glitch {
  0%,95%,100% { clip-path: none; transform: none; }
  96% { clip-path: inset(20% 0 60% 0); transform: translateX(-4px); }
  97% { clip-path: inset(60% 0 10% 0); transform: translateX(4px); }
  98% { clip-path: inset(40% 0 30% 0); transform: translateX(-2px); }
  99% { clip-path: none; transform: translateX(2px); }
}
@keyframes scanline-sweep {
  0%   { top: -4px; }
  100% { top: 100%; }
}
.fail-overlay-active {
  /* bg handled by JS */
}
#fail-label    { opacity:0; }
#fail-heading  { opacity:0; }
#fail-line     { width:0; }
#fail-sub      { opacity:0; }
#fail-btn      { opacity:0; }
#fail-scanline {
  position: absolute;
  left:0; right:0;
  height: 3px;
  background: rgba(232,83,58,0.18);
  pointer-events: none;
  /* scanline handled by JS */
}
</style>
</head>
<body>



  <!-- ROUND 1 SUCCESS OVERLAY -->
  <div id="round1SuccessOverlay" style="
    display:none;
    position:fixed;inset:0;z-index:200;
    background:var(--cream);
    flex-direction:column;
    align-items:center;justify-content:center;
    gap:28px;
    font-family:'Syne',sans-serif;
    overflow:hidden;
  ">
    <div style="font-family:'Syne Mono',monospace;font-size:8px;letter-spacing:6px;text-transform:uppercase;color:var(--mid);">Round 1 Complete</div>
    <div style="font-size:52px;font-weight:800;color:var(--ink);letter-spacing:-2px;line-height:0.95;text-align:center;text-transform:uppercase;">Identity<br>Confirmed</div>
    <div style="width:50px;height:2px;background:var(--ok);"></div>
    <div style="font-family:'Syne Mono',monospace;font-size:9px;letter-spacing:3px;text-transform:uppercase;color:var(--mid);text-align:center;max-width:340px;line-height:1.8;">Proceed to final verification</div>
    <button id="round2Btn" style="
      background:var(--ink);color:var(--cream);
      border:none;padding:16px 44px;
      font-family:'Syne',sans-serif;font-weight:700;
      font-size:10px;letter-spacing:4px;text-transform:uppercase;
      cursor:pointer;margin-top:8px;transition:all 0.15s;outline:none;
      box-shadow:4px 4px 0 var(--ok);
    " onmouseover="this.style.transform='translate(-1px,-1px)';this.style.boxShadow='6px 6px 0 var(--ok)'"
       onmouseout="this.style.transform='';this.style.boxShadow='4px 4px 0 var(--ok)'"
    >Begin Final Round</button>
  </div>

  <!-- HUMAN VERIFIED OVERLAY -->
  <div id="humanVerifiedOverlay" style="
    display:none;
    position:fixed;inset:0;z-index:200;
    background:var(--cream);
    flex-direction:column;
    align-items:center;justify-content:center;
    gap:28px;
    font-family:'Syne',sans-serif;
    overflow:hidden;
  ">
    <div style="font-family:'Syne Mono',monospace;font-size:8px;letter-spacing:6px;text-transform:uppercase;color:var(--mid);">Verification Complete</div>
    <div style="font-size:52px;font-weight:800;color:var(--ink);letter-spacing:-2px;line-height:0.95;text-align:center;text-transform:uppercase;">Human<br>Verified</div>
    <div style="width:50px;height:2px;background:var(--ok);"></div>
    <div style="font-family:'Syne Mono',monospace;font-size:9px;letter-spacing:3px;text-transform:uppercase;color:var(--mid);text-align:center;max-width:340px;line-height:1.8;">You have been confirmed as human.<br>Welcome.</div>
    <button onclick="sessionStorage.removeItem('captchaRound');location.reload();" style="
      margin-top:4px;
      background:transparent;
      color:var(--mid);
      border:1.5px solid var(--mid);
      padding:10px 28px;
      font-family:'Syne Mono',monospace;
      font-size:8px;
      letter-spacing:3px;
      text-transform:uppercase;
      cursor:pointer;
      outline:none;
      transition:all 0.2s;
      box-shadow:2px 2px 0 rgba(0,0,0,0.08);
    " onmouseover="this.style.borderColor='var(--ink)';this.style.color='var(--ink)';this.style.boxShadow='3px 3px 0 rgba(0,0,0,0.15)'"
       onmouseout="this.style.borderColor='var(--mid)';this.style.color='var(--mid)';this.style.boxShadow='2px 2px 0 rgba(0,0,0,0.08)'"
    >↺ &nbsp;Restart</button>
  </div>
  <!-- TRY AGAIN OVERLAY -->
  <div id="tryAgainOverlay" style="
    display:none;
    position:fixed;inset:0;z-index:200;
    background:#0e0c0a;
    flex-direction:column;
    align-items:center;justify-content:center;
    gap:32px;
    font-family:'Syne',sans-serif;
    overflow:hidden;
  ">
    <div id="fail-scanline"></div>
    <div id="fail-label" style="font-family:'Syne Mono',monospace;font-size:8px;letter-spacing:6px;text-transform:uppercase;color:#4a3a30;">ACCESS DENIED</div>
    <div id="fail-heading" style="font-size:72px;font-weight:800;color:#f5f0e8;letter-spacing:-3px;line-height:0.9;text-align:center;text-transform:uppercase;position:relative;">VERIFICATION<br>FAILED</div>
    <div id="fail-line" style="height:2px;background:var(--accent);width:0;"></div>
    <div id="fail-sub" style="font-family:'Syne Mono',monospace;font-size:9px;letter-spacing:3px;text-transform:uppercase;color:#4a3a30;text-align:center;">YOU HAVE BEEN FLAGGED AS NON-HUMAN</div>
    <button id="tryAgainBtn" style="
      background:transparent;color:#f5f0e8;
      border:1px solid #f5f0e8;
      padding:16px 44px;
      font-family:'Syne',sans-serif;font-weight:700;
      font-size:10px;letter-spacing:4px;text-transform:uppercase;
      cursor:pointer;
      margin-top:8px;
      transition:all 0.15s;
      outline:none;
    " id="fail-btn" onmouseover="this.style.background='#f5f0e8';this.style.color='#0e0c0a'"
       onmouseout="this.style.background='transparent';this.style.color='#f5f0e8'"
    >TRY AGAIN</button>
  </div>
<div class="wrap">

  <div class="top-label">
    <span class="top-label-line"></span>
    <span class="top-label-text">Human Verification</span>
    <span class="top-label-line"></span>
  </div>

  <div class="card" id="card">
    <!-- header -->
    <div class="card-header">
      <span class="card-header-title" id="hdrTitle">Verify you are human<span class="cursor-blink"></span></span>
      <div class="card-header-right">
        <span class="session-id" id="sessionId">T-V2.1 / ?</span>
        <button class="refresh-btn" id="refreshBtn" title="New challenge">↺</button>
      </div>
    </div>

    <!-- canvas -->
    <div class="canvas" id="screen">
      <div class="content" style="position:absolute;inset:0;z-index:10;">
        <div class="corner tl"></div><div class="corner tr"></div>
        <div class="corner bl"></div><div class="corner br"></div>
        <span class="status-chip" id="statusLine">Awaiting input</span>

        <button class="hbtn" id="hbtn">I am Human</button>

        <div class="qarea" id="qarea">
          <div class="qtxt" id="qtxt">What is this?</div>
          <div class="opts" id="opts"></div>
          <div class="res" id="res"></div>
        </div>

        <div class="sline" id="sline"></div>
        <div class="pbar" id="pbar"></div>
      </div>
    </div>

    <!-- footer -->
    <div class="card-footer">
      <span class="footer-left" id="bootLine">Press the button to begin</span>
      <div class="footer-badge">
        <span class="badge-pill" id="badgePill">Unverified</span>
      </div>
    </div>
  </div>

  <div class="bottom-meta">
    <span class="meta-text">Turing protocol · 2025</span>
    <span class="meta-text">Pixel captcha system</span>
  </div>

</div>

<script>
const SHAPES = {
  star: [
    {x:216,y:128},{x:220,y:128},{x:224,y:128},{x:224,y:132},{x:228,y:128},{x:228,y:132},{x:228,y:136},{x:232,y:128},
    {x:232,y:132},{x:232,y:136},{x:232,y:140},{x:236,y:128},{x:236,y:132},{x:236,y:136},{x:236,y:140},{x:240,y:128},
    {x:240,y:132},{x:240,y:136},{x:240,y:140},{x:240,y:144},{x:240,y:192},{x:240,y:196},{x:244,y:128},{x:244,y:132},
    {x:244,y:136},{x:244,y:140},{x:244,y:144},{x:244,y:148},{x:244,y:180},{x:244,y:184},{x:244,y:188},{x:244,y:192},
    {x:248,y:128},{x:248,y:132},{x:248,y:136},{x:248,y:140},{x:248,y:144},{x:248,y:148},{x:248,y:152},{x:248,y:164},
    {x:248,y:168},{x:248,y:172},{x:248,y:176},{x:248,y:180},{x:248,y:184},{x:248,y:188},{x:252,y:128},{x:252,y:132},
    {x:252,y:136},{x:252,y:140},{x:252,y:144},{x:252,y:148},{x:252,y:152},{x:252,y:156},{x:252,y:160},{x:252,y:164},
    {x:252,y:168},{x:252,y:172},{x:252,y:176},{x:252,y:180},{x:252,y:184},{x:252,y:188},{x:256,y:128},{x:256,y:132},
    {x:256,y:136},{x:256,y:140},{x:256,y:144},{x:256,y:148},{x:256,y:152},{x:256,y:156},{x:256,y:160},{x:256,y:164},
    {x:256,y:168},{x:256,y:172},{x:256,y:176},{x:256,y:180},{x:256,y:184},{x:260,y:128},{x:260,y:132},{x:260,y:136},
    {x:260,y:140},{x:260,y:144},{x:260,y:148},{x:260,y:152},{x:260,y:156},{x:260,y:160},{x:260,y:164},{x:260,y:168},
    {x:260,y:172},{x:260,y:176},{x:260,y:180},{x:260,y:184},{x:264,y:120},{x:264,y:124},{x:264,y:128},{x:264,y:132},
    {x:264,y:136},{x:264,y:140},{x:264,y:144},{x:264,y:148},{x:264,y:152},{x:264,y:156},{x:264,y:160},{x:264,y:164},
    {x:264,y:168},{x:264,y:172},{x:264,y:176},{x:264,y:180},{x:268,y:108},{x:268,y:112},{x:268,y:116},{x:268,y:120},
    {x:268,y:124},{x:268,y:128},{x:268,y:132},{x:268,y:136},{x:268,y:140},{x:268,y:144},{x:268,y:148},{x:268,y:152},
    {x:268,y:156},{x:268,y:160},{x:268,y:164},{x:268,y:168},{x:268,y:172},{x:268,y:176},{x:272,y:100},{x:272,y:104},
    {x:272,y:108},{x:272,y:112},{x:272,y:116},{x:272,y:120},{x:272,y:124},{x:272,y:128},{x:272,y:132},{x:272,y:136},
    {x:272,y:140},{x:272,y:144},{x:272,y:148},{x:272,y:152},{x:272,y:156},{x:272,y:160},{x:272,y:164},{x:272,y:168},
    {x:272,y:172},{x:272,y:176},{x:276,y:88},{x:276,y:92},{x:276,y:96},{x:276,y:100},{x:276,y:104},{x:276,y:108},
    {x:276,y:112},{x:276,y:116},{x:276,y:120},{x:276,y:124},{x:276,y:128},{x:276,y:132},{x:276,y:136},{x:276,y:140},
    {x:276,y:144},{x:276,y:148},{x:276,y:152},{x:276,y:156},{x:276,y:160},{x:276,y:164},{x:276,y:168},{x:276,y:172},
    {x:280,y:88},{x:280,y:92},{x:280,y:96},{x:280,y:100},{x:280,y:104},{x:280,y:108},{x:280,y:112},{x:280,y:116},
    {x:280,y:120},{x:280,y:124},{x:280,y:128},{x:280,y:132},{x:280,y:136},{x:280,y:140},{x:280,y:144},{x:280,y:148},
    {x:280,y:152},{x:280,y:156},{x:280,y:160},{x:280,y:164},{x:280,y:168},{x:280,y:172},{x:284,y:100},{x:284,y:104},
    {x:284,y:108},{x:284,y:112},{x:284,y:116},{x:284,y:120},{x:284,y:124},{x:284,y:128},{x:284,y:132},{x:284,y:136},
    {x:284,y:140},{x:284,y:144},{x:284,y:148},{x:284,y:152},{x:284,y:156},{x:284,y:160},{x:284,y:164},{x:284,y:168},
    {x:284,y:172},{x:284,y:176},{x:288,y:108},{x:288,y:112},{x:288,y:116},{x:288,y:120},{x:288,y:124},{x:288,y:128},
    {x:288,y:132},{x:288,y:136},{x:288,y:140},{x:288,y:144},{x:288,y:148},{x:288,y:152},{x:288,y:156},{x:288,y:160},
    {x:288,y:164},{x:288,y:168},{x:288,y:172},{x:288,y:176},{x:292,y:120},{x:292,y:124},{x:292,y:128},{x:292,y:132},
    {x:292,y:136},{x:292,y:140},{x:292,y:144},{x:292,y:148},{x:292,y:152},{x:292,y:156},{x:292,y:160},{x:292,y:164},
    {x:292,y:168},{x:292,y:172},{x:292,y:176},{x:292,y:180},{x:296,y:128},{x:296,y:132},{x:296,y:136},{x:296,y:140},
    {x:296,y:144},{x:296,y:148},{x:296,y:152},{x:296,y:156},{x:296,y:160},{x:296,y:164},{x:296,y:168},{x:296,y:172},
    {x:296,y:176},{x:296,y:180},{x:296,y:184},{x:300,y:128},{x:300,y:132},{x:300,y:136},{x:300,y:140},{x:300,y:144},
    {x:300,y:148},{x:300,y:152},{x:300,y:156},{x:300,y:160},{x:300,y:164},{x:300,y:168},{x:300,y:172},{x:300,y:176},
    {x:300,y:180},{x:300,y:184},{x:304,y:128},{x:304,y:132},{x:304,y:136},{x:304,y:140},{x:304,y:144},{x:304,y:148},
    {x:304,y:152},{x:304,y:156},{x:304,y:160},{x:304,y:164},{x:304,y:168},{x:304,y:172},{x:304,y:176},{x:304,y:180},
    {x:304,y:184},{x:304,y:188},{x:308,y:128},{x:308,y:132},{x:308,y:136},{x:308,y:140},{x:308,y:144},{x:308,y:148},
    {x:308,y:152},{x:308,y:164},{x:308,y:168},{x:308,y:172},{x:308,y:176},{x:308,y:180},{x:308,y:184},{x:308,y:188},
    {x:312,y:128},{x:312,y:132},{x:312,y:136},{x:312,y:140},{x:312,y:144},{x:312,y:148},{x:312,y:180},{x:312,y:184},
    {x:312,y:188},{x:312,y:192},{x:316,y:128},{x:316,y:132},{x:316,y:136},{x:316,y:140},{x:316,y:144},{x:316,y:192},
    {x:316,y:196},{x:320,y:128},{x:320,y:132},{x:320,y:136},{x:320,y:140},{x:324,y:128},{x:324,y:132},{x:324,y:136},
    {x:324,y:140},{x:328,y:128},{x:328,y:132},{x:328,y:136},{x:332,y:128},{x:332,y:132},{x:336,y:128},{x:340,y:128},
  ],
  bone: [
    {x:220,y:132},{x:220,y:136},{x:220,y:156},{x:220,y:160},{x:224,y:128},{x:224,y:132},{x:224,y:136},{x:224,y:140},
    {x:224,y:152},{x:224,y:156},{x:224,y:160},{x:224,y:164},{x:228,y:124},{x:228,y:128},{x:228,y:132},{x:228,y:136},
    {x:228,y:140},{x:228,y:152},{x:228,y:156},{x:228,y:160},{x:228,y:164},{x:228,y:168},{x:232,y:124},{x:232,y:128},
    {x:232,y:132},{x:232,y:136},{x:232,y:140},{x:232,y:144},{x:232,y:148},{x:232,y:152},{x:232,y:156},{x:232,y:160},
    {x:232,y:164},{x:232,y:168},{x:236,y:124},{x:236,y:128},{x:236,y:132},{x:236,y:136},{x:236,y:140},{x:236,y:144},
    {x:236,y:148},{x:236,y:152},{x:236,y:156},{x:236,y:160},{x:236,y:164},{x:236,y:168},{x:240,y:124},{x:240,y:128},
    {x:240,y:132},{x:240,y:136},{x:240,y:140},{x:240,y:144},{x:240,y:148},{x:240,y:152},{x:240,y:156},{x:240,y:160},
    {x:240,y:164},{x:240,y:168},{x:244,y:124},{x:244,y:128},{x:244,y:132},{x:244,y:136},{x:244,y:140},{x:244,y:144},
    {x:244,y:148},{x:244,y:152},{x:244,y:156},{x:244,y:160},{x:244,y:164},{x:244,y:168},{x:248,y:128},{x:248,y:132},
    {x:248,y:136},{x:248,y:140},{x:248,y:144},{x:248,y:148},{x:248,y:152},{x:248,y:156},{x:248,y:160},{x:248,y:164},
    {x:252,y:132},{x:252,y:136},{x:252,y:140},{x:252,y:144},{x:252,y:148},{x:252,y:152},{x:252,y:156},{x:252,y:160},
    {x:256,y:136},{x:256,y:140},{x:256,y:144},{x:256,y:148},{x:256,y:152},{x:256,y:156},{x:260,y:140},{x:260,y:144},
    {x:260,y:148},{x:260,y:152},{x:264,y:140},{x:264,y:144},{x:264,y:148},{x:264,y:152},{x:268,y:140},{x:268,y:144},
    {x:268,y:148},{x:268,y:152},{x:272,y:140},{x:272,y:144},{x:272,y:148},{x:272,y:152},{x:276,y:140},{x:276,y:144},
    {x:276,y:148},{x:276,y:152},{x:280,y:140},{x:280,y:144},{x:280,y:148},{x:280,y:152},{x:284,y:140},{x:284,y:144},
    {x:284,y:148},{x:284,y:152},{x:288,y:140},{x:288,y:144},{x:288,y:148},{x:288,y:152},{x:292,y:140},{x:292,y:144},
    {x:292,y:148},{x:292,y:152},{x:296,y:136},{x:296,y:140},{x:296,y:144},{x:296,y:148},{x:296,y:152},{x:296,y:156},
    {x:300,y:132},{x:300,y:136},{x:300,y:140},{x:300,y:144},{x:300,y:148},{x:300,y:152},{x:300,y:156},{x:300,y:160},
    {x:304,y:128},{x:304,y:132},{x:304,y:136},{x:304,y:140},{x:304,y:144},{x:304,y:148},{x:304,y:152},{x:304,y:156},
    {x:304,y:160},{x:304,y:164},{x:308,y:124},{x:308,y:128},{x:308,y:132},{x:308,y:136},{x:308,y:140},{x:308,y:144},
    {x:308,y:148},{x:308,y:152},{x:308,y:156},{x:308,y:160},{x:308,y:164},{x:308,y:168},{x:312,y:124},{x:312,y:128},
    {x:312,y:132},{x:312,y:136},{x:312,y:140},{x:312,y:144},{x:312,y:148},{x:312,y:152},{x:312,y:156},{x:312,y:160},
    {x:312,y:164},{x:312,y:168},{x:316,y:124},{x:316,y:128},{x:316,y:132},{x:316,y:136},{x:316,y:140},{x:316,y:144},
    {x:316,y:148},{x:316,y:152},{x:316,y:156},{x:316,y:160},{x:316,y:164},{x:316,y:168},{x:320,y:124},{x:320,y:128},
    {x:320,y:132},{x:320,y:136},{x:320,y:140},{x:320,y:144},{x:320,y:148},{x:320,y:152},{x:320,y:156},{x:320,y:160},
    {x:320,y:164},{x:320,y:168},{x:324,y:124},{x:324,y:128},{x:324,y:132},{x:324,y:136},{x:324,y:140},{x:324,y:144},
    {x:324,y:148},{x:324,y:152},{x:324,y:156},{x:324,y:160},{x:324,y:164},{x:324,y:168},{x:328,y:128},{x:328,y:132},
    {x:328,y:136},{x:328,y:140},{x:328,y:152},{x:328,y:156},{x:328,y:160},{x:328,y:164},{x:332,y:132},{x:332,y:136},
    {x:332,y:156},{x:332,y:160}
  ],
  heart: [
    {x:212,y:118},{x:212,y:122},{x:212,y:126},{x:212,y:130},{x:216,y:110},{x:216,y:114},{x:216,y:118},{x:216,y:122},
    {x:216,y:126},{x:216,y:130},{x:216,y:134},{x:216,y:138},{x:220,y:106},{x:220,y:110},{x:220,y:114},{x:220,y:118},
    {x:220,y:122},{x:220,y:126},{x:220,y:130},{x:220,y:134},{x:220,y:138},{x:220,y:142},{x:224,y:102},{x:224,y:106},
    {x:224,y:110},{x:224,y:114},{x:224,y:118},{x:224,y:122},{x:224,y:126},{x:224,y:130},{x:224,y:134},{x:224,y:138},
    {x:224,y:142},{x:224,y:146},{x:228,y:98},{x:228,y:102},{x:228,y:106},{x:228,y:110},{x:228,y:114},{x:228,y:118},
    {x:228,y:122},{x:228,y:126},{x:228,y:130},{x:228,y:134},{x:228,y:138},{x:228,y:142},{x:228,y:146},{x:228,y:150},
    {x:232,y:98},{x:232,y:102},{x:232,y:106},{x:232,y:110},{x:232,y:114},{x:232,y:118},{x:232,y:122},{x:232,y:126},
    {x:232,y:130},{x:232,y:134},{x:232,y:138},{x:232,y:142},{x:232,y:146},{x:232,y:150},{x:232,y:154},{x:236,y:98},
    {x:236,y:102},{x:236,y:106},{x:236,y:110},{x:236,y:114},{x:236,y:118},{x:236,y:122},{x:236,y:126},{x:236,y:130},
    {x:236,y:134},{x:236,y:138},{x:236,y:142},{x:236,y:146},{x:236,y:150},{x:236,y:154},{x:236,y:158},{x:240,y:98},
    {x:240,y:102},{x:240,y:106},{x:240,y:110},{x:240,y:114},{x:240,y:118},{x:240,y:122},{x:240,y:126},{x:240,y:130},
    {x:240,y:134},{x:240,y:138},{x:240,y:142},{x:240,y:146},{x:240,y:150},{x:240,y:154},{x:240,y:158},{x:240,y:162},
    {x:244,y:98},{x:244,y:102},{x:244,y:106},{x:244,y:110},{x:244,y:114},{x:244,y:118},{x:244,y:122},{x:244,y:126},
    {x:244,y:130},{x:244,y:134},{x:244,y:138},{x:244,y:142},{x:244,y:146},{x:244,y:150},{x:244,y:154},{x:244,y:158},
    {x:244,y:162},{x:244,y:166},{x:248,y:98},{x:248,y:102},{x:248,y:106},{x:248,y:110},{x:248,y:114},{x:248,y:118},
    {x:248,y:122},{x:248,y:126},{x:248,y:130},{x:248,y:134},{x:248,y:138},{x:248,y:142},{x:248,y:146},{x:248,y:150},
    {x:248,y:154},{x:248,y:158},{x:248,y:162},{x:248,y:166},{x:248,y:170},{x:252,y:98},{x:252,y:102},{x:252,y:106},
    {x:252,y:110},{x:252,y:114},{x:252,y:118},{x:252,y:122},{x:252,y:126},{x:252,y:130},{x:252,y:134},{x:252,y:138},
    {x:252,y:142},{x:252,y:146},{x:252,y:150},{x:252,y:154},{x:252,y:158},{x:252,y:162},{x:252,y:166},{x:252,y:170},
    {x:252,y:174},{x:256,y:98},{x:256,y:102},{x:256,y:106},{x:256,y:110},{x:256,y:114},{x:256,y:118},{x:256,y:122},
    {x:256,y:126},{x:256,y:130},{x:256,y:134},{x:256,y:138},{x:256,y:142},{x:256,y:146},{x:256,y:150},{x:256,y:154},
    {x:256,y:158},{x:256,y:162},{x:256,y:166},{x:256,y:170},{x:256,y:174},{x:256,y:178},{x:260,y:102},{x:260,y:106},
    {x:260,y:110},{x:260,y:114},{x:260,y:118},{x:260,y:122},{x:260,y:126},{x:260,y:130},{x:260,y:134},{x:260,y:138},
    {x:260,y:142},{x:260,y:146},{x:260,y:150},{x:260,y:154},{x:260,y:158},{x:260,y:162},{x:260,y:166},{x:260,y:170},
    {x:260,y:174},{x:260,y:178},{x:260,y:182},{x:264,y:102},{x:264,y:106},{x:264,y:110},{x:264,y:114},{x:264,y:118},
    {x:264,y:122},{x:264,y:126},{x:264,y:130},{x:264,y:134},{x:264,y:138},{x:264,y:142},{x:264,y:146},{x:264,y:150},
    {x:264,y:154},{x:264,y:158},{x:264,y:162},{x:264,y:166},{x:264,y:170},{x:264,y:174},{x:264,y:178},{x:264,y:182},
    {x:264,y:186},{x:268,y:106},{x:268,y:110},{x:268,y:114},{x:268,y:118},{x:268,y:122},{x:268,y:126},{x:268,y:130},
    {x:268,y:134},{x:268,y:138},{x:268,y:142},{x:268,y:146},{x:268,y:150},{x:268,y:154},{x:268,y:158},{x:268,y:162},
    {x:268,y:166},{x:268,y:170},{x:268,y:174},{x:268,y:178},{x:268,y:182},{x:268,y:186},{x:268,y:190},{x:272,y:110},
    {x:272,y:114},{x:272,y:118},{x:272,y:122},{x:272,y:126},{x:272,y:130},{x:272,y:134},{x:272,y:138},{x:272,y:142},
    {x:272,y:146},{x:272,y:150},{x:272,y:154},{x:272,y:158},{x:272,y:162},{x:272,y:166},{x:272,y:170},{x:272,y:174},
    {x:272,y:178},{x:272,y:182},{x:272,y:186},{x:272,y:190},{x:272,y:194},{x:276,y:106},{x:276,y:110},{x:276,y:114},
    {x:276,y:118},{x:276,y:122},{x:276,y:126},{x:276,y:130},{x:276,y:134},{x:276,y:138},{x:276,y:142},{x:276,y:146},
    {x:276,y:150},{x:276,y:154},{x:276,y:158},{x:276,y:162},{x:276,y:166},{x:276,y:170},{x:276,y:174},{x:276,y:178},
    {x:276,y:182},{x:276,y:186},{x:276,y:190},{x:276,y:194},{x:280,y:102},{x:280,y:106},{x:280,y:110},{x:280,y:114},
    {x:280,y:118},{x:280,y:122},{x:280,y:126},{x:280,y:130},{x:280,y:134},{x:280,y:138},{x:280,y:142},{x:280,y:146},
    {x:280,y:150},{x:280,y:154},{x:280,y:158},{x:280,y:162},{x:280,y:166},{x:280,y:170},{x:280,y:174},{x:280,y:178},
    {x:280,y:182},{x:280,y:186},{x:280,y:190},{x:284,y:102},{x:284,y:106},{x:284,y:110},{x:284,y:114},{x:284,y:118},
    {x:284,y:122},{x:284,y:126},{x:284,y:130},{x:284,y:134},{x:284,y:138},{x:284,y:142},{x:284,y:146},{x:284,y:150},
    {x:284,y:154},{x:284,y:158},{x:284,y:162},{x:284,y:166},{x:284,y:170},{x:284,y:174},{x:284,y:178},{x:284,y:182},
    {x:284,y:186},{x:288,y:98},{x:288,y:102},{x:288,y:106},{x:288,y:110},{x:288,y:114},{x:288,y:118},{x:288,y:122},
    {x:288,y:126},{x:288,y:130},{x:288,y:134},{x:288,y:138},{x:288,y:142},{x:288,y:146},{x:288,y:150},{x:288,y:154},
    {x:288,y:158},{x:288,y:162},{x:288,y:166},{x:288,y:170},{x:288,y:174},{x:288,y:178},{x:288,y:182},{x:292,y:98},
    {x:292,y:102},{x:292,y:106},{x:292,y:110},{x:292,y:114},{x:292,y:118},{x:292,y:122},{x:292,y:126},{x:292,y:130},
    {x:292,y:134},{x:292,y:138},{x:292,y:142},{x:292,y:146},{x:292,y:150},{x:292,y:154},{x:292,y:158},{x:292,y:162},
    {x:292,y:166},{x:292,y:170},{x:292,y:174},{x:292,y:178},{x:296,y:98},{x:296,y:102},{x:296,y:106},{x:296,y:110},
    {x:296,y:114},{x:296,y:118},{x:296,y:122},{x:296,y:126},{x:296,y:130},{x:296,y:134},{x:296,y:138},{x:296,y:142},
    {x:296,y:146},{x:296,y:150},{x:296,y:154},{x:296,y:158},{x:296,y:162},{x:296,y:166},{x:296,y:170},{x:296,y:174},
    {x:300,y:98},{x:300,y:102},{x:300,y:106},{x:300,y:110},{x:300,y:114},{x:300,y:118},{x:300,y:122},{x:300,y:126},
    {x:300,y:130},{x:300,y:134},{x:300,y:138},{x:300,y:142},{x:300,y:146},{x:300,y:150},{x:300,y:154},{x:300,y:158},
    {x:300,y:162},{x:300,y:166},{x:300,y:170},{x:304,y:98},{x:304,y:102},{x:304,y:106},{x:304,y:110},{x:304,y:114},
    {x:304,y:118},{x:304,y:122},{x:304,y:126},{x:304,y:130},{x:304,y:134},{x:304,y:138},{x:304,y:142},{x:304,y:146},
    {x:304,y:150},{x:304,y:154},{x:304,y:158},{x:304,y:162},{x:304,y:166},{x:308,y:98},{x:308,y:102},{x:308,y:106},
    {x:308,y:110},{x:308,y:114},{x:308,y:118},{x:308,y:122},{x:308,y:126},{x:308,y:130},{x:308,y:134},{x:308,y:138},
    {x:308,y:142},{x:308,y:146},{x:308,y:150},{x:308,y:154},{x:308,y:158},{x:308,y:162},{x:312,y:98},{x:312,y:102},
    {x:312,y:106},{x:312,y:110},{x:312,y:114},{x:312,y:118},{x:312,y:122},{x:312,y:126},{x:312,y:130},{x:312,y:134},
    {x:312,y:138},{x:312,y:142},{x:312,y:146},{x:312,y:150},{x:312,y:154},{x:312,y:158},{x:316,y:98},{x:316,y:102},
    {x:316,y:106},{x:316,y:110},{x:316,y:114},{x:316,y:118},{x:316,y:122},{x:316,y:126},{x:316,y:130},{x:316,y:134},
    {x:316,y:138},{x:316,y:142},{x:316,y:146},{x:316,y:150},{x:316,y:154},{x:320,y:102},{x:320,y:106},{x:320,y:110},
    {x:320,y:114},{x:320,y:118},{x:320,y:122},{x:320,y:126},{x:320,y:130},{x:320,y:134},{x:320,y:138},{x:320,y:142},
    {x:320,y:146},{x:320,y:150},{x:324,y:102},{x:324,y:106},{x:324,y:110},{x:324,y:114},{x:324,y:118},{x:324,y:122},
    {x:324,y:126},{x:324,y:130},{x:324,y:134},{x:324,y:138},{x:324,y:142},{x:324,y:146},{x:328,y:106},{x:328,y:110},
    {x:328,y:114},{x:328,y:118},{x:328,y:122},{x:328,y:126},{x:328,y:130},{x:328,y:134},{x:328,y:138},{x:328,y:142},
    {x:332,y:110},{x:332,y:114},{x:332,y:118},{x:332,y:122},{x:332,y:126},{x:332,y:130},{x:332,y:134},{x:332,y:138},
    {x:336,y:118},{x:336,y:122},{x:336,y:126},{x:336,y:130}
  ],
  moon: [
    {x:212,y:132},{x:212,y:136},{x:212,y:140},{x:212,y:144},{x:212,y:148},{x:212,y:152},{x:212,y:156},{x:212,y:160},
    {x:216,y:120},{x:216,y:124},{x:216,y:128},{x:216,y:132},{x:216,y:136},{x:216,y:140},{x:216,y:144},{x:216,y:148},
    {x:216,y:152},{x:216,y:156},{x:216,y:160},{x:216,y:164},{x:216,y:168},{x:216,y:172},{x:220,y:112},{x:220,y:116},
    {x:220,y:120},{x:220,y:124},{x:220,y:128},{x:220,y:132},{x:220,y:136},{x:220,y:140},{x:220,y:144},{x:220,y:148},
    {x:220,y:152},{x:220,y:156},{x:220,y:160},{x:220,y:164},{x:220,y:168},{x:220,y:172},{x:220,y:176},{x:220,y:180},
    {x:224,y:108},{x:224,y:112},{x:224,y:116},{x:224,y:120},{x:224,y:124},{x:224,y:128},{x:224,y:132},{x:224,y:136},
    {x:224,y:140},{x:224,y:144},{x:224,y:148},{x:224,y:152},{x:224,y:156},{x:224,y:160},{x:224,y:164},{x:224,y:168},
    {x:224,y:172},{x:224,y:176},{x:224,y:180},{x:224,y:184},{x:228,y:100},{x:228,y:104},{x:228,y:108},{x:228,y:112},
    {x:228,y:116},{x:228,y:120},{x:228,y:124},{x:228,y:128},{x:228,y:132},{x:228,y:136},{x:228,y:140},{x:228,y:144},
    {x:228,y:148},{x:228,y:152},{x:228,y:156},{x:228,y:160},{x:228,y:164},{x:228,y:168},{x:228,y:172},{x:228,y:176},
    {x:228,y:180},{x:228,y:184},{x:228,y:188},{x:228,y:192},{x:232,y:96},{x:232,y:100},{x:232,y:104},{x:232,y:108},
    {x:232,y:112},{x:232,y:116},{x:232,y:120},{x:232,y:124},{x:232,y:128},{x:232,y:132},{x:232,y:136},{x:232,y:140},
    {x:232,y:144},{x:232,y:148},{x:232,y:152},{x:232,y:156},{x:232,y:160},{x:232,y:164},{x:232,y:168},{x:232,y:172},
    {x:232,y:176},{x:232,y:180},{x:232,y:184},{x:232,y:188},{x:232,y:192},{x:232,y:196},{x:236,y:96},{x:236,y:100},
    {x:236,y:104},{x:236,y:108},{x:236,y:112},{x:236,y:116},{x:236,y:120},{x:236,y:124},{x:236,y:128},{x:236,y:132},
    {x:236,y:136},{x:236,y:140},{x:236,y:144},{x:236,y:148},{x:236,y:152},{x:236,y:156},{x:236,y:160},{x:236,y:164},
    {x:236,y:168},{x:236,y:172},{x:236,y:176},{x:236,y:180},{x:236,y:184},{x:236,y:188},{x:236,y:192},{x:236,y:196},
    {x:240,y:92},{x:240,y:96},{x:240,y:100},{x:240,y:104},{x:240,y:108},{x:240,y:112},{x:240,y:116},{x:240,y:120},
    {x:240,y:124},{x:240,y:128},{x:240,y:132},{x:240,y:136},{x:240,y:140},{x:240,y:144},{x:240,y:148},{x:240,y:152},
    {x:240,y:156},{x:240,y:160},{x:240,y:164},{x:240,y:168},{x:240,y:172},{x:240,y:176},{x:240,y:180},{x:240,y:184},
    {x:240,y:188},{x:240,y:192},{x:240,y:196},{x:240,y:200},{x:244,y:88},{x:244,y:92},{x:244,y:96},{x:244,y:100},
    {x:244,y:104},{x:244,y:108},{x:244,y:112},{x:244,y:116},{x:244,y:120},{x:244,y:124},{x:244,y:128},{x:244,y:132},
    {x:244,y:136},{x:244,y:140},{x:244,y:144},{x:244,y:148},{x:244,y:152},{x:244,y:156},{x:244,y:160},{x:244,y:164},
    {x:244,y:168},{x:244,y:172},{x:244,y:176},{x:244,y:180},{x:244,y:184},{x:244,y:188},{x:244,y:192},{x:244,y:196},
    {x:244,y:200},{x:244,y:204},{x:248,y:88},{x:248,y:92},{x:248,y:96},{x:248,y:100},{x:248,y:104},{x:248,y:108},
    {x:248,y:112},{x:248,y:116},{x:248,y:120},{x:248,y:124},{x:248,y:128},{x:248,y:132},{x:248,y:136},{x:248,y:140},
    {x:248,y:144},{x:248,y:148},{x:248,y:152},{x:248,y:156},{x:248,y:160},{x:248,y:164},{x:248,y:168},{x:248,y:172},
    {x:248,y:176},{x:248,y:180},{x:248,y:184},{x:248,y:188},{x:248,y:192},{x:248,y:196},{x:248,y:200},{x:248,y:204},
    {x:252,y:84},{x:252,y:88},{x:252,y:92},{x:252,y:96},{x:252,y:100},{x:252,y:104},{x:252,y:108},{x:252,y:112},
    {x:252,y:116},{x:252,y:120},{x:252,y:124},{x:252,y:128},{x:252,y:164},{x:252,y:168},{x:252,y:172},{x:252,y:176},
    {x:252,y:180},{x:252,y:184},{x:252,y:188},{x:252,y:192},{x:252,y:196},{x:252,y:200},{x:252,y:204},{x:252,y:208},
    {x:256,y:84},{x:256,y:88},{x:256,y:92},{x:256,y:96},{x:256,y:100},{x:256,y:104},{x:256,y:108},{x:256,y:112},
    {x:256,y:116},{x:256,y:176},{x:256,y:180},{x:256,y:184},{x:256,y:188},{x:256,y:192},{x:256,y:196},{x:256,y:200},
    {x:256,y:204},{x:256,y:208},{x:260,y:84},{x:260,y:88},{x:260,y:92},{x:260,y:96},{x:260,y:100},{x:260,y:104},
    {x:260,y:108},{x:260,y:112},{x:260,y:180},{x:260,y:184},{x:260,y:188},{x:260,y:192},{x:260,y:196},{x:260,y:200},
    {x:260,y:204},{x:260,y:208},{x:264,y:80},{x:264,y:84},{x:264,y:88},{x:264,y:92},{x:264,y:96},{x:264,y:100},
    {x:264,y:104},{x:264,y:188},{x:264,y:192},{x:264,y:196},{x:264,y:200},{x:264,y:204},{x:264,y:208},{x:264,y:212},
    {x:268,y:80},{x:268,y:84},{x:268,y:88},{x:268,y:92},{x:268,y:96},{x:268,y:100},{x:268,y:192},{x:268,y:196},
    {x:268,y:200},{x:268,y:204},{x:268,y:208},{x:268,y:212},{x:272,y:80},{x:272,y:84},{x:272,y:88},{x:272,y:92},
    {x:272,y:96},{x:272,y:100},{x:272,y:192},{x:272,y:196},{x:272,y:200},{x:272,y:204},{x:272,y:208},{x:272,y:212},
    {x:276,y:80},{x:276,y:84},{x:276,y:88},{x:276,y:92},{x:276,y:96},{x:276,y:196},{x:276,y:200},{x:276,y:204},
    {x:276,y:208},{x:276,y:212},{x:280,y:80},{x:280,y:84},{x:280,y:88},{x:280,y:92},{x:280,y:200},{x:280,y:204},
    {x:280,y:208},{x:280,y:212},{x:284,y:80},{x:284,y:84},{x:284,y:88},{x:284,y:92},{x:284,y:200},{x:284,y:204},
    {x:284,y:208},{x:284,y:212},{x:288,y:80},{x:288,y:84},{x:288,y:88},{x:288,y:204},{x:288,y:208},{x:288,y:212},
    {x:292,y:80},{x:292,y:84},{x:292,y:88},{x:292,y:204},{x:292,y:208},{x:292,y:212},{x:296,y:84},{x:296,y:88},
    {x:296,y:204},{x:296,y:208},{x:300,y:84},{x:300,y:88},{x:300,y:204},{x:300,y:208},{x:304,y:84},{x:304,y:88},
    {x:304,y:204},{x:304,y:208},{x:308,y:88},{x:308,y:204},{x:312,y:88},{x:312,y:204}
  ],
  sun: [
    {x:216,y:144},{x:216,y:148},{x:220,y:140},{x:220,y:144},{x:220,y:148},{x:220,y:152},{x:224,y:140},{x:224,y:144},
    {x:224,y:148},{x:224,y:152},{x:228,y:140},{x:228,y:144},{x:228,y:148},{x:228,y:152},{x:232,y:100},{x:232,y:104},
    {x:232,y:188},{x:232,y:192},{x:236,y:100},{x:236,y:104},{x:236,y:108},{x:236,y:112},{x:236,y:116},{x:236,y:136},
    {x:236,y:140},{x:236,y:144},{x:236,y:148},{x:236,y:152},{x:236,y:156},{x:236,y:176},{x:236,y:180},{x:236,y:184},
    {x:236,y:188},{x:236,y:192},{x:240,y:104},{x:240,y:108},{x:240,y:112},{x:240,y:116},{x:240,y:124},{x:240,y:128},
    {x:240,y:132},{x:240,y:136},{x:240,y:140},{x:240,y:144},{x:240,y:148},{x:240,y:152},{x:240,y:156},{x:240,y:160},
    {x:240,y:164},{x:240,y:168},{x:240,y:176},{x:240,y:180},{x:240,y:184},{x:240,y:188},{x:244,y:104},{x:244,y:108},
    {x:244,y:112},{x:244,y:120},{x:244,y:124},{x:244,y:128},{x:244,y:132},{x:244,y:136},{x:244,y:140},{x:244,y:144},
    {x:244,y:148},{x:244,y:152},{x:244,y:156},{x:244,y:160},{x:244,y:164},{x:244,y:168},{x:244,y:172},{x:244,y:180},
    {x:244,y:184},{x:244,y:188},{x:248,y:104},{x:248,y:108},{x:248,y:116},{x:248,y:120},{x:248,y:124},{x:248,y:128},
    {x:248,y:132},{x:248,y:136},{x:248,y:140},{x:248,y:144},{x:248,y:148},{x:248,y:152},{x:248,y:156},{x:248,y:160},
    {x:248,y:164},{x:248,y:168},{x:248,y:172},{x:248,y:176},{x:248,y:184},{x:248,y:188},{x:252,y:112},{x:252,y:116},
    {x:252,y:120},{x:252,y:124},{x:252,y:128},{x:252,y:132},{x:252,y:136},{x:252,y:140},{x:252,y:144},{x:252,y:148},
    {x:252,y:152},{x:252,y:156},{x:252,y:160},{x:252,y:164},{x:252,y:168},{x:252,y:172},{x:252,y:176},{x:252,y:180},
    {x:256,y:108},{x:256,y:112},{x:256,y:116},{x:256,y:120},{x:256,y:124},{x:256,y:128},{x:256,y:132},{x:256,y:136},
    {x:256,y:140},{x:256,y:144},{x:256,y:148},{x:256,y:152},{x:256,y:156},{x:256,y:160},{x:256,y:164},{x:256,y:168},
    {x:256,y:172},{x:256,y:176},{x:256,y:180},{x:256,y:184},{x:260,y:108},{x:260,y:112},{x:260,y:116},{x:260,y:120},
    {x:260,y:124},{x:260,y:128},{x:260,y:132},{x:260,y:136},{x:260,y:140},{x:260,y:144},{x:260,y:148},{x:260,y:152},
    {x:260,y:156},{x:260,y:160},{x:260,y:164},{x:260,y:168},{x:260,y:172},{x:260,y:176},{x:260,y:180},{x:260,y:184},
    {x:264,y:108},{x:264,y:112},{x:264,y:116},{x:264,y:120},{x:264,y:124},{x:264,y:128},{x:264,y:132},{x:264,y:136},
    {x:264,y:140},{x:264,y:144},{x:264,y:148},{x:264,y:152},{x:264,y:156},{x:264,y:160},{x:264,y:164},{x:264,y:168},
    {x:264,y:172},{x:264,y:176},{x:264,y:180},{x:264,y:184},{x:268,y:104},{x:268,y:108},{x:268,y:112},{x:268,y:116},
    {x:268,y:120},{x:268,y:124},{x:268,y:128},{x:268,y:132},{x:268,y:136},{x:268,y:140},{x:268,y:144},{x:268,y:148},
    {x:268,y:152},{x:268,y:156},{x:268,y:160},{x:268,y:164},{x:268,y:168},{x:268,y:172},{x:268,y:176},{x:268,y:180},
    {x:268,y:184},{x:268,y:188},{x:272,y:88},{x:272,y:92},{x:272,y:96},{x:272,y:104},{x:272,y:108},{x:272,y:112},
    {x:272,y:116},{x:272,y:120},{x:272,y:124},{x:272,y:128},{x:272,y:132},{x:272,y:136},{x:272,y:140},{x:272,y:144},
    {x:272,y:148},{x:272,y:152},{x:272,y:156},{x:272,y:160},{x:272,y:164},{x:272,y:168},{x:272,y:172},{x:272,y:176},
    {x:272,y:180},{x:272,y:184},{x:272,y:188},{x:272,y:196},{x:272,y:200},{x:272,y:204},{x:276,y:84},{x:276,y:88},
    {x:276,y:92},{x:276,y:96},{x:276,y:104},{x:276,y:108},{x:276,y:112},{x:276,y:116},{x:276,y:120},{x:276,y:124},
    {x:276,y:128},{x:276,y:132},{x:276,y:136},{x:276,y:140},{x:276,y:144},{x:276,y:148},{x:276,y:152},{x:276,y:156},
    {x:276,y:160},{x:276,y:164},{x:276,y:168},{x:276,y:172},{x:276,y:176},{x:276,y:180},{x:276,y:184},{x:276,y:188},
    {x:276,y:196},{x:276,y:200},{x:276,y:204},{x:276,y:208},{x:280,y:84},{x:280,y:88},{x:280,y:92},{x:280,y:96},
    {x:280,y:104},{x:280,y:108},{x:280,y:112},{x:280,y:116},{x:280,y:120},{x:280,y:124},{x:280,y:128},{x:280,y:132},
    {x:280,y:136},{x:280,y:140},{x:280,y:144},{x:280,y:148},{x:280,y:152},{x:280,y:156},{x:280,y:160},{x:280,y:164},
    {x:280,y:168},{x:280,y:172},{x:280,y:176},{x:280,y:180},{x:280,y:184},{x:280,y:188},{x:280,y:196},{x:280,y:200},
    {x:280,y:204},{x:280,y:208},{x:284,y:88},{x:284,y:92},{x:284,y:96},{x:284,y:104},{x:284,y:108},{x:284,y:112},
    {x:284,y:116},{x:284,y:120},{x:284,y:124},{x:284,y:128},{x:284,y:132},{x:284,y:136},{x:284,y:140},{x:284,y:144},
    {x:284,y:148},{x:284,y:152},{x:284,y:156},{x:284,y:160},{x:284,y:164},{x:284,y:168},{x:284,y:172},{x:284,y:176},
    {x:284,y:180},{x:284,y:184},{x:284,y:188},{x:284,y:196},{x:284,y:200},{x:284,y:204},{x:288,y:104},{x:288,y:108},
    {x:288,y:112},{x:288,y:116},{x:288,y:120},{x:288,y:124},{x:288,y:128},{x:288,y:132},{x:288,y:136},{x:288,y:140},
    {x:288,y:144},{x:288,y:148},{x:288,y:152},{x:288,y:156},{x:288,y:160},{x:288,y:164},{x:288,y:168},{x:288,y:172},
    {x:288,y:176},{x:288,y:180},{x:288,y:184},{x:288,y:188},{x:292,y:108},{x:292,y:112},{x:292,y:116},{x:292,y:120},
    {x:292,y:124},{x:292,y:128},{x:292,y:132},{x:292,y:136},{x:292,y:140},{x:292,y:144},{x:292,y:148},{x:292,y:152},
    {x:292,y:156},{x:292,y:160},{x:292,y:164},{x:292,y:168},{x:292,y:172},{x:292,y:176},{x:292,y:180},{x:292,y:184},
    {x:296,y:108},{x:296,y:112},{x:296,y:116},{x:296,y:120},{x:296,y:124},{x:296,y:128},{x:296,y:132},{x:296,y:136},
    {x:296,y:140},{x:296,y:144},{x:296,y:148},{x:296,y:152},{x:296,y:156},{x:296,y:160},{x:296,y:164},{x:296,y:168},
    {x:296,y:172},{x:296,y:176},{x:296,y:180},{x:296,y:184},{x:300,y:108},{x:300,y:112},{x:300,y:116},{x:300,y:120},
    {x:300,y:124},{x:300,y:128},{x:300,y:132},{x:300,y:136},{x:300,y:140},{x:300,y:144},{x:300,y:148},{x:300,y:152},
    {x:300,y:156},{x:300,y:160},{x:300,y:164},{x:300,y:168},{x:300,y:172},{x:300,y:176},{x:300,y:180},{x:300,y:184},
    {x:304,y:112},{x:304,y:116},{x:304,y:120},{x:304,y:124},{x:304,y:128},{x:304,y:132},{x:304,y:136},{x:304,y:140},
    {x:304,y:144},{x:304,y:148},{x:304,y:152},{x:304,y:156},{x:304,y:160},{x:304,y:164},{x:304,y:168},{x:304,y:172},
    {x:304,y:176},{x:304,y:180},{x:308,y:104},{x:308,y:108},{x:308,y:116},{x:308,y:120},{x:308,y:124},{x:308,y:128},
    {x:308,y:132},{x:308,y:136},{x:308,y:140},{x:308,y:144},{x:308,y:148},{x:308,y:152},{x:308,y:156},{x:308,y:160},
    {x:308,y:164},{x:308,y:168},{x:308,y:172},{x:308,y:176},{x:308,y:184},{x:308,y:188},{x:312,y:104},{x:312,y:108},
    {x:312,y:112},{x:312,y:120},{x:312,y:124},{x:312,y:128},{x:312,y:132},{x:312,y:136},{x:312,y:140},{x:312,y:144},
    {x:312,y:148},{x:312,y:152},{x:312,y:156},{x:312,y:160},{x:312,y:164},{x:312,y:168},{x:312,y:172},{x:312,y:180},
    {x:312,y:184},{x:312,y:188},{x:316,y:104},{x:316,y:108},{x:316,y:112},{x:316,y:116},{x:316,y:124},{x:316,y:128},
    {x:316,y:132},{x:316,y:136},{x:316,y:140},{x:316,y:144},{x:316,y:148},{x:316,y:152},{x:316,y:156},{x:316,y:160},
    {x:316,y:164},{x:316,y:168},{x:316,y:176},{x:316,y:180},{x:316,y:184},{x:316,y:188},{x:320,y:100},{x:320,y:104},
    {x:320,y:108},{x:320,y:112},{x:320,y:116},{x:320,y:136},{x:320,y:140},{x:320,y:144},{x:320,y:148},{x:320,y:152},
    {x:320,y:156},{x:320,y:176},{x:320,y:180},{x:320,y:184},{x:320,y:188},{x:320,y:192},{x:324,y:100},{x:324,y:104},
    {x:324,y:188},{x:324,y:192},{x:328,y:140},{x:328,y:144},{x:328,y:148},{x:328,y:152},{x:332,y:140},{x:332,y:144},
    {x:332,y:148},{x:332,y:152},{x:336,y:140},{x:336,y:144},{x:336,y:148},{x:336,y:152},{x:340,y:144},{x:340,y:148},
  ],
  tree: [
    {x:220,y:176},{x:224,y:144},{x:224,y:172},{x:224,y:176},{x:228,y:140},{x:228,y:144},{x:228,y:168},{x:228,y:172},
    {x:228,y:176},{x:232,y:136},{x:232,y:140},{x:232,y:144},{x:232,y:164},{x:232,y:168},{x:232,y:172},{x:232,y:176},
    {x:236,y:116},{x:236,y:132},{x:236,y:136},{x:236,y:140},{x:236,y:144},{x:236,y:160},{x:236,y:164},{x:236,y:168},
    {x:236,y:172},{x:236,y:176},{x:240,y:112},{x:240,y:116},{x:240,y:128},{x:240,y:132},{x:240,y:136},{x:240,y:140},
    {x:240,y:144},{x:240,y:156},{x:240,y:160},{x:240,y:164},{x:240,y:168},{x:240,y:172},{x:240,y:176},{x:244,y:108},
    {x:244,y:112},{x:244,y:116},{x:244,y:124},{x:244,y:128},{x:244,y:132},{x:244,y:136},{x:244,y:140},{x:244,y:144},
    {x:244,y:152},{x:244,y:156},{x:244,y:160},{x:244,y:164},{x:244,y:168},{x:244,y:172},{x:244,y:176},{x:248,y:104},
    {x:248,y:108},{x:248,y:112},{x:248,y:116},{x:248,y:120},{x:248,y:124},{x:248,y:128},{x:248,y:132},{x:248,y:136},
    {x:248,y:140},{x:248,y:144},{x:248,y:148},{x:248,y:152},{x:248,y:156},{x:248,y:160},{x:248,y:164},{x:248,y:168},
    {x:248,y:172},{x:248,y:176},{x:252,y:100},{x:252,y:104},{x:252,y:108},{x:252,y:112},{x:252,y:116},{x:252,y:120},
    {x:252,y:124},{x:252,y:128},{x:252,y:132},{x:252,y:136},{x:252,y:140},{x:252,y:144},{x:252,y:148},{x:252,y:152},
    {x:252,y:156},{x:252,y:160},{x:252,y:164},{x:252,y:168},{x:252,y:172},{x:252,y:176},{x:252,y:200},{x:252,y:204},
    {x:256,y:96},{x:256,y:100},{x:256,y:104},{x:256,y:108},{x:256,y:112},{x:256,y:116},{x:256,y:120},{x:256,y:124},
    {x:256,y:128},{x:256,y:132},{x:256,y:136},{x:256,y:140},{x:256,y:144},{x:256,y:148},{x:256,y:152},{x:256,y:156},
    {x:256,y:160},{x:256,y:164},{x:256,y:168},{x:256,y:172},{x:256,y:176},{x:256,y:180},{x:256,y:184},{x:256,y:188},
    {x:256,y:192},{x:256,y:196},{x:256,y:200},{x:256,y:204},{x:256,y:208},{x:260,y:92},{x:260,y:96},{x:260,y:100},
    {x:260,y:104},{x:260,y:108},{x:260,y:112},{x:260,y:116},{x:260,y:120},{x:260,y:124},{x:260,y:128},{x:260,y:132},
    {x:260,y:136},{x:260,y:140},{x:260,y:144},{x:260,y:148},{x:260,y:152},{x:260,y:156},{x:260,y:160},{x:260,y:164},
    {x:260,y:168},{x:260,y:172},{x:260,y:176},{x:260,y:180},{x:260,y:184},{x:260,y:188},{x:260,y:192},{x:260,y:196},
    {x:260,y:200},{x:260,y:204},{x:260,y:208},{x:264,y:88},{x:264,y:92},{x:264,y:96},{x:264,y:100},{x:264,y:104},
    {x:264,y:108},{x:264,y:112},{x:264,y:116},{x:264,y:120},{x:264,y:124},{x:264,y:128},{x:264,y:132},{x:264,y:136},
    {x:264,y:140},{x:264,y:144},{x:264,y:148},{x:264,y:152},{x:264,y:156},{x:264,y:160},{x:264,y:164},{x:264,y:168},
    {x:264,y:172},{x:264,y:176},{x:264,y:180},{x:264,y:184},{x:264,y:188},{x:264,y:192},{x:264,y:196},{x:264,y:200},
    {x:264,y:204},{x:264,y:208},{x:268,y:84},{x:268,y:88},{x:268,y:92},{x:268,y:96},{x:268,y:100},{x:268,y:104},
    {x:268,y:108},{x:268,y:112},{x:268,y:116},{x:268,y:120},{x:268,y:124},{x:268,y:128},{x:268,y:132},{x:268,y:136},
    {x:268,y:140},{x:268,y:144},{x:268,y:148},{x:268,y:152},{x:268,y:156},{x:268,y:160},{x:268,y:164},{x:268,y:168},
    {x:268,y:172},{x:268,y:176},{x:268,y:180},{x:268,y:184},{x:268,y:188},{x:268,y:192},{x:268,y:196},{x:268,y:200},
    {x:268,y:204},{x:268,y:208},{x:272,y:84},{x:272,y:88},{x:272,y:92},{x:272,y:96},{x:272,y:100},{x:272,y:104},
    {x:272,y:108},{x:272,y:112},{x:272,y:116},{x:272,y:120},{x:272,y:124},{x:272,y:128},{x:272,y:132},{x:272,y:136},
    {x:272,y:140},{x:272,y:144},{x:272,y:148},{x:272,y:152},{x:272,y:156},{x:272,y:160},{x:272,y:164},{x:272,y:168},
    {x:272,y:172},{x:272,y:176},{x:272,y:180},{x:272,y:184},{x:272,y:188},{x:272,y:192},{x:272,y:196},{x:272,y:200},
    {x:272,y:204},{x:272,y:208},{x:276,y:88},{x:276,y:92},{x:276,y:96},{x:276,y:100},{x:276,y:104},{x:276,y:108},
    {x:276,y:112},{x:276,y:116},{x:276,y:120},{x:276,y:124},{x:276,y:128},{x:276,y:132},{x:276,y:136},{x:276,y:140},
    {x:276,y:144},{x:276,y:148},{x:276,y:152},{x:276,y:156},{x:276,y:160},{x:276,y:164},{x:276,y:168},{x:276,y:172},
    {x:276,y:176},{x:276,y:180},{x:276,y:184},{x:276,y:188},{x:276,y:192},{x:276,y:196},{x:276,y:200},{x:276,y:204},
    {x:276,y:208},{x:280,y:92},{x:280,y:96},{x:280,y:100},{x:280,y:104},{x:280,y:108},{x:280,y:112},{x:280,y:116},
    {x:280,y:120},{x:280,y:124},{x:280,y:128},{x:280,y:132},{x:280,y:136},{x:280,y:140},{x:280,y:144},{x:280,y:148},
    {x:280,y:152},{x:280,y:156},{x:280,y:160},{x:280,y:164},{x:280,y:168},{x:280,y:172},{x:280,y:176},{x:280,y:180},
    {x:280,y:184},{x:280,y:188},{x:280,y:192},{x:280,y:196},{x:280,y:200},{x:280,y:204},{x:280,y:208},{x:284,y:96},
    {x:284,y:100},{x:284,y:104},{x:284,y:108},{x:284,y:112},{x:284,y:116},{x:284,y:120},{x:284,y:124},{x:284,y:128},
    {x:284,y:132},{x:284,y:136},{x:284,y:140},{x:284,y:144},{x:284,y:148},{x:284,y:152},{x:284,y:156},{x:284,y:160},
    {x:284,y:164},{x:284,y:168},{x:284,y:172},{x:284,y:176},{x:284,y:200},{x:284,y:204},{x:288,y:100},{x:288,y:104},
    {x:288,y:108},{x:288,y:112},{x:288,y:116},{x:288,y:120},{x:288,y:124},{x:288,y:128},{x:288,y:132},{x:288,y:136},
    {x:288,y:140},{x:288,y:144},{x:288,y:148},{x:288,y:152},{x:288,y:156},{x:288,y:160},{x:288,y:164},{x:288,y:168},
    {x:288,y:172},{x:288,y:176},{x:292,y:104},{x:292,y:108},{x:292,y:112},{x:292,y:116},{x:292,y:120},{x:292,y:124},
    {x:292,y:128},{x:292,y:132},{x:292,y:136},{x:292,y:140},{x:292,y:144},{x:292,y:148},{x:292,y:152},{x:292,y:156},
    {x:292,y:160},{x:292,y:164},{x:292,y:168},{x:292,y:172},{x:292,y:176},{x:296,y:108},{x:296,y:112},{x:296,y:116},
    {x:296,y:124},{x:296,y:128},{x:296,y:132},{x:296,y:136},{x:296,y:140},{x:296,y:144},{x:296,y:152},{x:296,y:156},
    {x:296,y:160},{x:296,y:164},{x:296,y:168},{x:296,y:172},{x:296,y:176},{x:300,y:112},{x:300,y:116},{x:300,y:128},
    {x:300,y:132},{x:300,y:136},{x:300,y:140},{x:300,y:144},{x:300,y:156},{x:300,y:160},{x:300,y:164},{x:300,y:168},
    {x:300,y:172},{x:300,y:176},{x:304,y:116},{x:304,y:132},{x:304,y:136},{x:304,y:140},{x:304,y:144},{x:304,y:160},
    {x:304,y:164},{x:304,y:168},{x:304,y:172},{x:304,y:176},{x:308,y:136},{x:308,y:140},{x:308,y:144},{x:308,y:164},
    {x:308,y:168},{x:308,y:172},{x:308,y:176},{x:312,y:140},{x:312,y:144},{x:312,y:168},{x:312,y:172},{x:312,y:176},
    {x:316,y:144},{x:316,y:172},{x:316,y:176},{x:320,y:176}
  ],
  house: [
    {x:214,y:138},{x:218,y:134},{x:218,y:138},{x:218,y:142},{x:222,y:130},{x:222,y:134},{x:222,y:138},{x:222,y:142},
    {x:222,y:146},{x:222,y:150},{x:222,y:154},{x:222,y:158},{x:222,y:162},{x:222,y:166},{x:222,y:170},{x:222,y:174},
    {x:222,y:178},{x:222,y:182},{x:222,y:186},{x:222,y:190},{x:222,y:194},{x:226,y:126},{x:226,y:130},{x:226,y:134},
    {x:226,y:138},{x:226,y:142},{x:226,y:146},{x:226,y:150},{x:226,y:154},{x:226,y:158},{x:226,y:162},{x:226,y:166},
    {x:226,y:170},{x:226,y:174},{x:226,y:178},{x:226,y:182},{x:226,y:186},{x:226,y:190},{x:226,y:194},{x:230,y:122},
    {x:230,y:126},{x:230,y:130},{x:230,y:134},{x:230,y:138},{x:230,y:142},{x:230,y:146},{x:230,y:150},{x:230,y:154},
    {x:230,y:158},{x:230,y:162},{x:230,y:166},{x:230,y:170},{x:230,y:174},{x:230,y:178},{x:230,y:182},{x:230,y:186},
    {x:230,y:190},{x:230,y:194},{x:234,y:118},{x:234,y:122},{x:234,y:126},{x:234,y:130},{x:234,y:134},{x:234,y:138},
    {x:234,y:142},{x:234,y:146},{x:234,y:150},{x:234,y:154},{x:234,y:158},{x:234,y:162},{x:234,y:166},{x:234,y:170},
    {x:234,y:174},{x:234,y:178},{x:234,y:182},{x:234,y:186},{x:234,y:190},{x:234,y:194},{x:238,y:114},{x:238,y:118},
    {x:238,y:122},{x:238,y:126},{x:238,y:130},{x:238,y:134},{x:238,y:138},{x:238,y:142},{x:238,y:146},{x:238,y:150},
    {x:238,y:154},{x:238,y:158},{x:238,y:162},{x:238,y:166},{x:238,y:170},{x:238,y:174},{x:238,y:178},{x:238,y:182},
    {x:238,y:186},{x:238,y:190},{x:238,y:194},{x:242,y:110},{x:242,y:114},{x:242,y:118},{x:242,y:122},{x:242,y:126},
    {x:242,y:130},{x:242,y:134},{x:242,y:138},{x:242,y:142},{x:242,y:146},{x:242,y:150},{x:242,y:154},{x:242,y:158},
    {x:242,y:162},{x:242,y:166},{x:242,y:170},{x:242,y:174},{x:242,y:178},{x:242,y:182},{x:242,y:186},{x:242,y:190},
    {x:242,y:194},{x:246,y:106},{x:246,y:110},{x:246,y:114},{x:246,y:118},{x:246,y:122},{x:246,y:126},{x:246,y:130},
    {x:246,y:134},{x:246,y:138},{x:246,y:142},{x:246,y:146},{x:246,y:150},{x:246,y:154},{x:246,y:158},{x:246,y:162},
    {x:246,y:166},{x:246,y:170},{x:246,y:174},{x:246,y:178},{x:246,y:182},{x:246,y:186},{x:246,y:190},{x:246,y:194},
    {x:250,y:102},{x:250,y:106},{x:250,y:110},{x:250,y:114},{x:250,y:118},{x:250,y:122},{x:250,y:126},{x:250,y:130},
    {x:250,y:134},{x:250,y:138},{x:250,y:142},{x:250,y:146},{x:250,y:150},{x:250,y:154},{x:250,y:158},{x:250,y:162},
    {x:250,y:166},{x:250,y:170},{x:250,y:174},{x:250,y:178},{x:250,y:182},{x:250,y:186},{x:250,y:190},{x:250,y:194},
    {x:254,y:98},{x:254,y:102},{x:254,y:106},{x:254,y:110},{x:254,y:114},{x:254,y:118},{x:254,y:122},{x:254,y:126},
    {x:254,y:130},{x:254,y:134},{x:254,y:138},{x:254,y:142},{x:254,y:146},{x:254,y:150},{x:254,y:154},{x:254,y:158},
    {x:254,y:162},{x:254,y:190},{x:254,y:194},{x:258,y:98},{x:258,y:102},{x:258,y:106},{x:258,y:110},{x:258,y:114},
    {x:258,y:118},{x:258,y:122},{x:258,y:126},{x:258,y:130},{x:258,y:134},{x:258,y:138},{x:258,y:142},{x:258,y:146},
    {x:258,y:150},{x:258,y:154},{x:258,y:158},{x:258,y:162},{x:258,y:190},{x:258,y:194},{x:262,y:98},{x:262,y:102},
    {x:262,y:106},{x:262,y:110},{x:262,y:114},{x:262,y:118},{x:262,y:122},{x:262,y:126},{x:262,y:130},{x:262,y:134},
    {x:262,y:138},{x:262,y:142},{x:262,y:146},{x:262,y:150},{x:262,y:154},{x:262,y:158},{x:262,y:162},{x:262,y:190},
    {x:262,y:194},{x:266,y:98},{x:266,y:102},{x:266,y:106},{x:266,y:110},{x:266,y:114},{x:266,y:118},{x:266,y:122},
    {x:266,y:126},{x:266,y:130},{x:266,y:134},{x:266,y:138},{x:266,y:142},{x:266,y:146},{x:266,y:150},{x:266,y:154},
    {x:266,y:158},{x:266,y:162},{x:266,y:190},{x:266,y:194},{x:270,y:102},{x:270,y:106},{x:270,y:110},{x:270,y:114},
    {x:270,y:118},{x:270,y:122},{x:270,y:126},{x:270,y:130},{x:270,y:134},{x:270,y:138},{x:270,y:142},{x:270,y:146},
    {x:270,y:150},{x:270,y:154},{x:270,y:158},{x:270,y:162},{x:270,y:190},{x:270,y:194},{x:274,y:106},{x:274,y:110},
    {x:274,y:114},{x:274,y:118},{x:274,y:122},{x:274,y:126},{x:274,y:130},{x:274,y:134},{x:274,y:138},{x:274,y:142},
    {x:274,y:146},{x:274,y:150},{x:274,y:154},{x:274,y:158},{x:274,y:162},{x:274,y:190},{x:274,y:194},{x:278,y:110},
    {x:278,y:114},{x:278,y:118},{x:278,y:122},{x:278,y:126},{x:278,y:130},{x:278,y:134},{x:278,y:138},{x:278,y:142},
    {x:278,y:146},{x:278,y:150},{x:278,y:154},{x:278,y:158},{x:278,y:162},{x:278,y:190},{x:278,y:194},{x:282,y:114},
    {x:282,y:118},{x:282,y:122},{x:282,y:126},{x:282,y:130},{x:282,y:134},{x:282,y:138},{x:282,y:142},{x:282,y:146},
    {x:282,y:150},{x:282,y:154},{x:282,y:158},{x:282,y:162},{x:282,y:190},{x:282,y:194},{x:286,y:118},{x:286,y:122},
    {x:286,y:126},{x:286,y:130},{x:286,y:134},{x:286,y:138},{x:286,y:142},{x:286,y:146},{x:286,y:150},{x:286,y:154},
    {x:286,y:158},{x:286,y:162},{x:286,y:190},{x:286,y:194},{x:290,y:122},{x:290,y:126},{x:290,y:130},{x:290,y:134},
    {x:290,y:138},{x:290,y:142},{x:290,y:146},{x:290,y:150},{x:290,y:154},{x:290,y:158},{x:290,y:162},{x:290,y:166},
    {x:290,y:170},{x:290,y:174},{x:290,y:178},{x:290,y:182},{x:290,y:186},{x:290,y:190},{x:290,y:194},{x:294,y:126},
    {x:294,y:130},{x:294,y:134},{x:294,y:138},{x:294,y:142},{x:294,y:146},{x:294,y:150},{x:294,y:154},{x:294,y:158},
    {x:294,y:162},{x:294,y:166},{x:294,y:170},{x:294,y:174},{x:294,y:178},{x:294,y:182},{x:294,y:186},{x:294,y:190},
    {x:294,y:194},{x:298,y:130},{x:298,y:134},{x:298,y:138},{x:298,y:142},{x:298,y:146},{x:298,y:150},{x:298,y:154},
    {x:298,y:158},{x:298,y:162},{x:298,y:166},{x:298,y:170},{x:298,y:174},{x:298,y:178},{x:298,y:182},{x:298,y:186},
    {x:298,y:190},{x:298,y:194},{x:302,y:134},{x:302,y:138},{x:302,y:142},{x:306,y:138}
  ],
  _abstract_1: [
    {x:228,y:152},{x:228,y:156},{x:228,y:160},{x:228,y:164},{x:228,y:168},{x:228,y:172},{x:228,y:176},{x:232,y:120},
    {x:232,y:124},{x:232,y:128},{x:232,y:132},{x:232,y:136},{x:232,y:140},{x:232,y:144},{x:232,y:148},{x:232,y:152},
    {x:232,y:156},{x:232,y:160},{x:232,y:164},{x:232,y:168},{x:232,y:172},{x:232,y:176},{x:232,y:180},{x:232,y:184},
    {x:236,y:112},{x:236,y:116},{x:236,y:120},{x:236,y:124},{x:236,y:128},{x:236,y:132},{x:236,y:136},{x:236,y:140},
    {x:236,y:144},{x:236,y:148},{x:236,y:152},{x:236,y:156},{x:236,y:160},{x:236,y:164},{x:236,y:168},{x:236,y:172},
    {x:236,y:176},{x:236,y:180},{x:236,y:184},{x:236,y:188},{x:240,y:108},{x:240,y:112},{x:240,y:116},{x:240,y:120},
    {x:240,y:124},{x:240,y:128},{x:240,y:132},{x:240,y:136},{x:240,y:140},{x:240,y:144},{x:240,y:148},{x:240,y:152},
    {x:240,y:156},{x:240,y:160},{x:240,y:164},{x:240,y:168},{x:240,y:172},{x:240,y:176},{x:240,y:180},{x:240,y:184},
    {x:240,y:188},{x:240,y:192},{x:244,y:104},{x:244,y:108},{x:244,y:112},{x:244,y:116},{x:244,y:120},{x:244,y:124},
    {x:244,y:128},{x:244,y:132},{x:244,y:136},{x:244,y:140},{x:244,y:144},{x:244,y:148},{x:244,y:152},{x:244,y:156},
    {x:244,y:160},{x:244,y:164},{x:244,y:168},{x:244,y:172},{x:244,y:176},{x:244,y:180},{x:244,y:184},{x:244,y:188},
    {x:244,y:192},{x:248,y:100},{x:248,y:104},{x:248,y:108},{x:248,y:112},{x:248,y:116},{x:248,y:120},{x:248,y:124},
    {x:248,y:128},{x:248,y:132},{x:248,y:136},{x:248,y:140},{x:248,y:144},{x:248,y:148},{x:248,y:152},{x:248,y:156},
    {x:248,y:160},{x:248,y:164},{x:248,y:168},{x:248,y:172},{x:248,y:176},{x:248,y:180},{x:248,y:184},{x:248,y:188},
    {x:248,y:192},{x:252,y:100},{x:252,y:104},{x:252,y:108},{x:252,y:112},{x:252,y:116},{x:252,y:120},{x:252,y:124},
    {x:252,y:128},{x:252,y:132},{x:252,y:136},{x:252,y:140},{x:252,y:144},{x:252,y:148},{x:252,y:152},{x:252,y:156},
    {x:252,y:160},{x:252,y:164},{x:252,y:168},{x:252,y:172},{x:252,y:176},{x:252,y:180},{x:252,y:184},{x:252,y:188},
    {x:252,y:192},{x:256,y:96},{x:256,y:100},{x:256,y:104},{x:256,y:108},{x:256,y:112},{x:256,y:116},{x:256,y:120},
    {x:256,y:124},{x:256,y:128},{x:256,y:132},{x:256,y:136},{x:256,y:140},{x:256,y:144},{x:256,y:148},{x:256,y:152},
    {x:256,y:156},{x:256,y:160},{x:256,y:164},{x:256,y:168},{x:256,y:172},{x:256,y:176},{x:256,y:180},{x:256,y:184},
    {x:256,y:188},{x:256,y:192},{x:260,y:92},{x:260,y:96},{x:260,y:100},{x:260,y:104},{x:260,y:108},{x:260,y:112},
    {x:260,y:116},{x:260,y:120},{x:260,y:124},{x:260,y:128},{x:260,y:132},{x:260,y:136},{x:260,y:140},{x:260,y:144},
    {x:260,y:148},{x:260,y:152},{x:260,y:156},{x:260,y:160},{x:260,y:164},{x:260,y:168},{x:260,y:172},{x:260,y:176},
    {x:260,y:180},{x:260,y:184},{x:260,y:188},{x:260,y:192},{x:264,y:88},{x:264,y:92},{x:264,y:96},{x:264,y:100},
    {x:264,y:104},{x:264,y:108},{x:264,y:112},{x:264,y:116},{x:264,y:120},{x:264,y:124},{x:264,y:128},{x:264,y:132},
    {x:264,y:136},{x:264,y:140},{x:264,y:144},{x:264,y:148},{x:264,y:152},{x:264,y:156},{x:264,y:160},{x:264,y:164},
    {x:264,y:168},{x:264,y:172},{x:264,y:176},{x:264,y:180},{x:264,y:184},{x:264,y:188},{x:264,y:192},{x:268,y:88},
    {x:268,y:92},{x:268,y:96},{x:268,y:100},{x:268,y:104},{x:268,y:108},{x:268,y:112},{x:268,y:116},{x:268,y:120},
    {x:268,y:124},{x:268,y:128},{x:268,y:132},{x:268,y:136},{x:268,y:140},{x:268,y:144},{x:268,y:148},{x:268,y:152},
    {x:268,y:156},{x:268,y:160},{x:268,y:164},{x:268,y:168},{x:268,y:172},{x:268,y:176},{x:268,y:180},{x:268,y:184},
    {x:268,y:188},{x:268,y:192},{x:272,y:80},{x:272,y:84},{x:272,y:88},{x:272,y:92},{x:272,y:96},{x:272,y:100},
    {x:272,y:104},{x:272,y:108},{x:272,y:112},{x:272,y:116},{x:272,y:120},{x:272,y:124},{x:272,y:128},{x:272,y:132},
    {x:272,y:136},{x:272,y:140},{x:272,y:144},{x:272,y:148},{x:272,y:152},{x:272,y:156},{x:272,y:160},{x:272,y:164},
    {x:272,y:168},{x:272,y:172},{x:272,y:176},{x:272,y:180},{x:272,y:184},{x:272,y:188},{x:272,y:192},{x:276,y:80},
    {x:276,y:84},{x:276,y:88},{x:276,y:92},{x:276,y:96},{x:276,y:100},{x:276,y:104},{x:276,y:108},{x:276,y:112},
    {x:276,y:116},{x:276,y:120},{x:276,y:124},{x:276,y:128},{x:276,y:132},{x:276,y:136},{x:276,y:140},{x:276,y:144},
    {x:276,y:148},{x:276,y:152},{x:276,y:156},{x:276,y:160},{x:276,y:164},{x:276,y:168},{x:276,y:172},{x:276,y:176},
    {x:276,y:180},{x:276,y:184},{x:276,y:188},{x:276,y:192},{x:280,y:72},{x:280,y:76},{x:280,y:80},{x:280,y:84},
    {x:280,y:88},{x:280,y:92},{x:280,y:96},{x:280,y:100},{x:280,y:104},{x:280,y:108},{x:280,y:112},{x:280,y:116},
    {x:280,y:120},{x:280,y:124},{x:280,y:128},{x:280,y:132},{x:280,y:136},{x:280,y:140},{x:280,y:144},{x:280,y:148},
    {x:280,y:152},{x:280,y:156},{x:280,y:160},{x:280,y:164},{x:280,y:168},{x:280,y:172},{x:280,y:176},{x:280,y:180},
    {x:280,y:184},{x:280,y:188},{x:284,y:72},{x:284,y:76},{x:284,y:80},{x:284,y:84},{x:284,y:88},{x:284,y:92},
    {x:284,y:96},{x:284,y:100},{x:284,y:104},{x:284,y:108},{x:284,y:112},{x:284,y:116},{x:284,y:120},{x:284,y:124},
    {x:284,y:128},{x:284,y:132},{x:284,y:136},{x:284,y:140},{x:284,y:144},{x:284,y:148},{x:284,y:152},{x:284,y:156},
    {x:284,y:160},{x:284,y:164},{x:284,y:168},{x:284,y:172},{x:284,y:176},{x:284,y:180},{x:284,y:184},{x:284,y:188},
    {x:288,y:72},{x:288,y:76},{x:288,y:80},{x:288,y:84},{x:288,y:88},{x:288,y:92},{x:288,y:96},{x:288,y:100},
    {x:288,y:104},{x:288,y:108},{x:288,y:112},{x:288,y:116},{x:288,y:120},{x:288,y:124},{x:288,y:128},{x:288,y:132},
    {x:288,y:136},{x:288,y:140},{x:288,y:144},{x:288,y:148},{x:288,y:152},{x:288,y:156},{x:288,y:160},{x:288,y:164},
    {x:288,y:168},{x:288,y:172},{x:288,y:176},{x:288,y:180},{x:288,y:184},{x:288,y:188},{x:288,y:192},{x:292,y:72},
    {x:292,y:76},{x:292,y:80},{x:292,y:84},{x:292,y:88},{x:292,y:92},{x:292,y:96},{x:292,y:100},{x:292,y:104},
    {x:292,y:108},{x:292,y:112},{x:292,y:116},{x:292,y:120},{x:292,y:124},{x:292,y:128},{x:292,y:132},{x:292,y:136},
    {x:292,y:140},{x:292,y:144},{x:292,y:148},{x:292,y:152},{x:292,y:156},{x:292,y:160},{x:292,y:164},{x:292,y:168},
    {x:292,y:172},{x:292,y:176},{x:292,y:180},{x:292,y:184},{x:292,y:188},{x:292,y:192},{x:296,y:68},{x:296,y:72},
    {x:296,y:76},{x:296,y:80},{x:296,y:84},{x:296,y:88},{x:296,y:92},{x:296,y:96},{x:296,y:100},{x:296,y:104},
    {x:296,y:108},{x:296,y:112},{x:296,y:116},{x:296,y:120},{x:296,y:124},{x:296,y:128},{x:296,y:132},{x:296,y:136},
    {x:296,y:140},{x:296,y:144},{x:296,y:148},{x:296,y:152},{x:296,y:156},{x:296,y:160},{x:296,y:164},{x:296,y:168},
    {x:296,y:172},{x:296,y:176},{x:296,y:180},{x:296,y:184},{x:296,y:188},{x:296,y:192},{x:300,y:72},{x:300,y:76},
    {x:300,y:80},{x:300,y:84},{x:300,y:88},{x:300,y:92},{x:300,y:96},{x:300,y:100},{x:300,y:104},{x:300,y:108},
    {x:300,y:112},{x:300,y:116},{x:300,y:120},{x:300,y:124},{x:300,y:128},{x:300,y:132},{x:300,y:136},{x:300,y:140},
    {x:300,y:144},{x:300,y:148},{x:300,y:152},{x:300,y:156},{x:300,y:160},{x:300,y:164},{x:300,y:168},{x:300,y:172},
    {x:300,y:176},{x:300,y:180},{x:300,y:184},{x:300,y:188},{x:300,y:192},{x:300,y:196},{x:304,y:72},{x:304,y:76},
    {x:304,y:80},{x:304,y:84},{x:304,y:88},{x:304,y:92},{x:304,y:96},{x:304,y:100},{x:304,y:104},{x:304,y:108},
    {x:304,y:112},{x:304,y:116},{x:304,y:120},{x:304,y:124},{x:304,y:128},{x:304,y:132},{x:304,y:136},{x:304,y:140},
    {x:304,y:144},{x:304,y:148},{x:304,y:152},{x:304,y:156},{x:304,y:160},{x:304,y:164},{x:304,y:168},{x:304,y:172},
    {x:304,y:176},{x:304,y:180},{x:304,y:184},{x:304,y:188},{x:304,y:192},{x:304,y:196},{x:304,y:200},{x:308,y:72},
    {x:308,y:76},{x:308,y:80},{x:308,y:84},{x:308,y:88},{x:308,y:92},{x:308,y:96},{x:308,y:100},{x:308,y:104},
    {x:308,y:108},{x:308,y:112},{x:308,y:116},{x:308,y:120},{x:308,y:124},{x:308,y:128},{x:308,y:132},{x:308,y:136},
    {x:308,y:140},{x:308,y:144},{x:308,y:148},{x:308,y:152},{x:308,y:156},{x:308,y:160},{x:308,y:164},{x:308,y:168},
    {x:308,y:172},{x:308,y:176},{x:308,y:180},{x:308,y:184},{x:308,y:188},{x:308,y:192},{x:308,y:196},{x:308,y:200},
    {x:312,y:72},{x:312,y:76},{x:312,y:80},{x:312,y:84},{x:312,y:88},{x:312,y:92},{x:312,y:96},{x:312,y:100},
    {x:312,y:104},{x:312,y:108},{x:312,y:112},{x:312,y:116},{x:312,y:120},{x:312,y:124},{x:312,y:128},{x:312,y:132},
    {x:312,y:136},{x:312,y:140},{x:312,y:144},{x:312,y:148},{x:312,y:152},{x:312,y:156},{x:312,y:160},{x:312,y:164},
    {x:312,y:168},{x:312,y:172},{x:312,y:176},{x:312,y:180},{x:312,y:184},{x:312,y:188},{x:312,y:192},{x:312,y:196},
    {x:312,y:200},{x:316,y:80},{x:316,y:84},{x:316,y:88},{x:316,y:92},{x:316,y:96},{x:316,y:100},{x:316,y:104},
    {x:316,y:108},{x:316,y:112},{x:316,y:116},{x:316,y:120},{x:316,y:124},{x:316,y:128},{x:316,y:132},{x:316,y:136},
    {x:316,y:140},{x:316,y:144},{x:316,y:148},{x:316,y:152},{x:316,y:156},{x:316,y:160},{x:316,y:164},{x:316,y:168},
    {x:316,y:172},{x:316,y:176},{x:316,y:180},{x:316,y:184},{x:316,y:188},{x:316,y:192},{x:316,y:196},{x:316,y:200},
    {x:320,y:84},{x:320,y:88},{x:320,y:92},{x:320,y:96},{x:320,y:100},{x:320,y:104},{x:320,y:108},{x:320,y:112},
    {x:320,y:116},{x:320,y:120},{x:320,y:124},{x:320,y:128},{x:320,y:132},{x:320,y:136},{x:320,y:140},{x:320,y:144},
    {x:320,y:148},{x:320,y:152},{x:320,y:156},{x:320,y:160},{x:320,y:164},{x:320,y:168},{x:320,y:172},{x:320,y:176},
    {x:320,y:180},{x:320,y:184},{x:320,y:188},{x:320,y:192},{x:320,y:196},{x:320,y:200},{x:324,y:96},{x:324,y:100},
    {x:324,y:104},{x:324,y:108},{x:324,y:112},{x:324,y:116},{x:324,y:120},{x:324,y:124},{x:324,y:128},{x:324,y:132},
    {x:324,y:136},{x:324,y:140},{x:324,y:144},{x:324,y:148},{x:324,y:152},{x:324,y:156},{x:324,y:160},{x:324,y:164},
    {x:324,y:168},{x:324,y:172},{x:324,y:176},{x:324,y:180},{x:324,y:184},{x:324,y:188},{x:324,y:192},{x:324,y:196},
    {x:324,y:200},{x:328,y:112},{x:328,y:116},{x:328,y:120},{x:328,y:124},{x:328,y:128},{x:328,y:132},{x:328,y:136},
    {x:328,y:140},{x:328,y:144},{x:328,y:148},{x:328,y:152},{x:328,y:156},{x:328,y:160},{x:328,y:164},{x:328,y:168},
    {x:328,y:172},{x:328,y:176},{x:328,y:180},{x:328,y:184},{x:328,y:188},{x:328,y:192},{x:328,y:196},{x:328,y:200},
    {x:332,y:132},{x:332,y:136},{x:332,y:140},{x:332,y:144},{x:332,y:148},{x:332,y:152},{x:332,y:156},{x:332,y:160},
    {x:332,y:164},{x:332,y:168},{x:332,y:172},{x:332,y:176},{x:332,y:180},{x:332,y:184},{x:332,y:188},{x:332,y:192},
    {x:336,y:136},{x:336,y:140},{x:336,y:144},{x:336,y:148},{x:336,y:152},{x:336,y:156},{x:336,y:160},{x:336,y:164},
    {x:336,y:168},{x:336,y:172},{x:336,y:176},{x:336,y:180},{x:336,y:184},{x:336,y:188},{x:336,y:192},{x:340,y:152},
    {x:340,y:156},{x:340,y:160},{x:340,y:164},{x:340,y:168},{x:340,y:172},{x:340,y:176},{x:340,y:180},{x:340,y:184},
    {x:344,y:160},{x:344,y:164},{x:344,y:168},{x:344,y:172},{x:344,y:176}
  ],
  _abstract_2: [
    {x:208,y:120},{x:208,y:124},{x:208,y:128},{x:208,y:132},{x:208,y:136},{x:208,y:140},{x:208,y:144},{x:212,y:120},
    {x:212,y:124},{x:212,y:128},{x:212,y:132},{x:212,y:136},{x:212,y:140},{x:212,y:144},{x:216,y:112},{x:216,y:116},
    {x:216,y:120},{x:216,y:124},{x:216,y:128},{x:216,y:132},{x:216,y:136},{x:216,y:140},{x:216,y:144},{x:220,y:112},
    {x:220,y:116},{x:220,y:120},{x:220,y:124},{x:220,y:128},{x:220,y:132},{x:220,y:136},{x:220,y:140},{x:220,y:144},
    {x:224,y:108},{x:224,y:112},{x:224,y:116},{x:224,y:120},{x:224,y:124},{x:224,y:128},{x:224,y:132},{x:224,y:136},
    {x:224,y:140},{x:224,y:144},{x:228,y:108},{x:228,y:112},{x:228,y:116},{x:228,y:120},{x:228,y:124},{x:228,y:128},
    {x:228,y:132},{x:228,y:136},{x:228,y:140},{x:228,y:144},{x:232,y:104},{x:232,y:108},{x:232,y:112},{x:232,y:116},
    {x:232,y:120},{x:232,y:124},{x:232,y:128},{x:232,y:132},{x:232,y:136},{x:232,y:140},{x:232,y:144},{x:232,y:168},
    {x:232,y:172},{x:232,y:176},{x:232,y:180},{x:232,y:184},{x:232,y:188},{x:232,y:192},{x:236,y:104},{x:236,y:108},
    {x:236,y:112},{x:236,y:116},{x:236,y:120},{x:236,y:124},{x:236,y:128},{x:236,y:132},{x:236,y:136},{x:236,y:140},
    {x:236,y:144},{x:236,y:160},{x:236,y:164},{x:236,y:168},{x:236,y:172},{x:236,y:176},{x:236,y:180},{x:236,y:184},
    {x:236,y:188},{x:236,y:192},{x:236,y:196},{x:236,y:200},{x:240,y:104},{x:240,y:108},{x:240,y:112},{x:240,y:116},
    {x:240,y:120},{x:240,y:124},{x:240,y:128},{x:240,y:132},{x:240,y:136},{x:240,y:140},{x:240,y:144},{x:240,y:148},
    {x:240,y:152},{x:240,y:156},{x:240,y:160},{x:240,y:164},{x:240,y:168},{x:240,y:172},{x:240,y:176},{x:240,y:180},
    {x:240,y:184},{x:240,y:188},{x:240,y:192},{x:240,y:196},{x:240,y:200},{x:240,y:204},{x:240,y:208},{x:244,y:104},
    {x:244,y:108},{x:244,y:112},{x:244,y:116},{x:244,y:120},{x:244,y:124},{x:244,y:128},{x:244,y:132},{x:244,y:136},
    {x:244,y:140},{x:244,y:144},{x:244,y:148},{x:244,y:152},{x:244,y:156},{x:244,y:160},{x:244,y:164},{x:244,y:168},
    {x:244,y:172},{x:244,y:176},{x:244,y:180},{x:244,y:184},{x:244,y:188},{x:244,y:192},{x:244,y:196},{x:244,y:200},
    {x:244,y:204},{x:244,y:208},{x:248,y:104},{x:248,y:108},{x:248,y:112},{x:248,y:116},{x:248,y:120},{x:248,y:124},
    {x:248,y:128},{x:248,y:132},{x:248,y:136},{x:248,y:140},{x:248,y:144},{x:248,y:148},{x:248,y:152},{x:248,y:156},
    {x:248,y:160},{x:248,y:164},{x:248,y:168},{x:248,y:172},{x:248,y:176},{x:248,y:180},{x:248,y:184},{x:248,y:188},
    {x:248,y:192},{x:248,y:196},{x:248,y:200},{x:248,y:204},{x:248,y:208},{x:248,y:212},{x:252,y:104},{x:252,y:108},
    {x:252,y:112},{x:252,y:116},{x:252,y:120},{x:252,y:124},{x:252,y:128},{x:252,y:132},{x:252,y:136},{x:252,y:140},
    {x:252,y:144},{x:252,y:148},{x:252,y:152},{x:252,y:156},{x:252,y:160},{x:252,y:164},{x:252,y:168},{x:252,y:172},
    {x:252,y:176},{x:252,y:180},{x:252,y:184},{x:252,y:188},{x:252,y:192},{x:252,y:196},{x:252,y:200},{x:252,y:204},
    {x:252,y:208},{x:252,y:212},{x:256,y:104},{x:256,y:108},{x:256,y:112},{x:256,y:116},{x:256,y:120},{x:256,y:124},
    {x:256,y:128},{x:256,y:132},{x:256,y:136},{x:256,y:140},{x:256,y:144},{x:256,y:148},{x:256,y:152},{x:256,y:156},
    {x:256,y:160},{x:256,y:164},{x:256,y:168},{x:256,y:172},{x:256,y:176},{x:256,y:180},{x:256,y:184},{x:256,y:188},
    {x:256,y:192},{x:256,y:196},{x:256,y:200},{x:256,y:204},{x:256,y:208},{x:256,y:212},{x:260,y:104},{x:260,y:108},
    {x:260,y:112},{x:260,y:116},{x:260,y:120},{x:260,y:124},{x:260,y:128},{x:260,y:132},{x:260,y:136},{x:260,y:140},
    {x:260,y:144},{x:260,y:148},{x:260,y:152},{x:260,y:156},{x:260,y:160},{x:260,y:164},{x:260,y:168},{x:260,y:172},
    {x:260,y:176},{x:260,y:180},{x:260,y:184},{x:260,y:188},{x:260,y:192},{x:260,y:196},{x:260,y:200},{x:260,y:204},
    {x:260,y:208},{x:260,y:212},{x:264,y:96},{x:264,y:100},{x:264,y:104},{x:264,y:108},{x:264,y:112},{x:264,y:116},
    {x:264,y:120},{x:264,y:124},{x:264,y:128},{x:264,y:132},{x:264,y:136},{x:264,y:140},{x:264,y:144},{x:264,y:148},
    {x:264,y:152},{x:264,y:156},{x:264,y:160},{x:264,y:164},{x:264,y:168},{x:264,y:172},{x:264,y:176},{x:264,y:180},
    {x:264,y:184},{x:264,y:188},{x:264,y:192},{x:264,y:196},{x:264,y:200},{x:264,y:204},{x:264,y:208},{x:264,y:212},
    {x:268,y:96},{x:268,y:100},{x:268,y:104},{x:268,y:108},{x:268,y:112},{x:268,y:116},{x:268,y:120},{x:268,y:124},
    {x:268,y:128},{x:268,y:132},{x:268,y:136},{x:268,y:140},{x:268,y:144},{x:268,y:148},{x:268,y:152},{x:268,y:156},
    {x:268,y:160},{x:268,y:164},{x:268,y:168},{x:268,y:172},{x:268,y:176},{x:268,y:180},{x:268,y:184},{x:268,y:188},
    {x:268,y:192},{x:268,y:196},{x:268,y:200},{x:268,y:204},{x:268,y:208},{x:268,y:212},{x:272,y:88},{x:272,y:92},
    {x:272,y:96},{x:272,y:100},{x:272,y:104},{x:272,y:108},{x:272,y:112},{x:272,y:116},{x:272,y:120},{x:272,y:124},
    {x:272,y:128},{x:272,y:132},{x:272,y:136},{x:272,y:140},{x:272,y:144},{x:272,y:148},{x:272,y:152},{x:272,y:156},
    {x:272,y:160},{x:272,y:164},{x:272,y:168},{x:272,y:172},{x:272,y:176},{x:272,y:180},{x:272,y:184},{x:272,y:188},
    {x:272,y:192},{x:272,y:196},{x:272,y:200},{x:272,y:204},{x:272,y:208},{x:276,y:88},{x:276,y:92},{x:276,y:96},
    {x:276,y:100},{x:276,y:104},{x:276,y:108},{x:276,y:112},{x:276,y:116},{x:276,y:120},{x:276,y:124},{x:276,y:128},
    {x:276,y:132},{x:276,y:136},{x:276,y:140},{x:276,y:144},{x:276,y:148},{x:276,y:152},{x:276,y:156},{x:276,y:160},
    {x:276,y:164},{x:276,y:168},{x:276,y:172},{x:276,y:176},{x:276,y:180},{x:276,y:184},{x:276,y:188},{x:276,y:192},
    {x:276,y:196},{x:276,y:200},{x:276,y:204},{x:276,y:208},{x:280,y:80},{x:280,y:84},{x:280,y:88},{x:280,y:92},
    {x:280,y:96},{x:280,y:100},{x:280,y:104},{x:280,y:108},{x:280,y:112},{x:280,y:116},{x:280,y:120},{x:280,y:124},
    {x:280,y:128},{x:280,y:132},{x:280,y:136},{x:280,y:140},{x:280,y:144},{x:280,y:148},{x:280,y:152},{x:280,y:156},
    {x:280,y:160},{x:280,y:164},{x:280,y:168},{x:280,y:172},{x:280,y:176},{x:280,y:180},{x:280,y:184},{x:280,y:188},
    {x:280,y:192},{x:280,y:196},{x:280,y:200},{x:280,y:204},{x:280,y:208},{x:284,y:80},{x:284,y:84},{x:284,y:88},
    {x:284,y:92},{x:284,y:96},{x:284,y:100},{x:284,y:104},{x:284,y:108},{x:284,y:112},{x:284,y:116},{x:284,y:120},
    {x:284,y:124},{x:284,y:128},{x:284,y:132},{x:284,y:136},{x:284,y:140},{x:284,y:144},{x:284,y:148},{x:284,y:152},
    {x:284,y:156},{x:284,y:160},{x:284,y:164},{x:284,y:168},{x:284,y:172},{x:284,y:176},{x:284,y:180},{x:284,y:184},
    {x:284,y:188},{x:284,y:192},{x:284,y:196},{x:284,y:200},{x:284,y:204},{x:284,y:208},{x:288,y:80},{x:288,y:84},
    {x:288,y:88},{x:288,y:92},{x:288,y:96},{x:288,y:100},{x:288,y:104},{x:288,y:108},{x:288,y:112},{x:288,y:116},
    {x:288,y:120},{x:288,y:124},{x:288,y:128},{x:288,y:132},{x:288,y:136},{x:288,y:140},{x:288,y:144},{x:288,y:148},
    {x:288,y:152},{x:288,y:156},{x:288,y:160},{x:288,y:164},{x:288,y:168},{x:288,y:172},{x:288,y:176},{x:288,y:180},
    {x:288,y:184},{x:288,y:188},{x:288,y:192},{x:288,y:196},{x:288,y:200},{x:288,y:204},{x:288,y:208},{x:292,y:80},
    {x:292,y:84},{x:292,y:88},{x:292,y:92},{x:292,y:96},{x:292,y:100},{x:292,y:104},{x:292,y:108},{x:292,y:112},
    {x:292,y:116},{x:292,y:120},{x:292,y:124},{x:292,y:128},{x:292,y:132},{x:292,y:136},{x:292,y:140},{x:292,y:144},
    {x:292,y:148},{x:292,y:152},{x:292,y:156},{x:292,y:160},{x:292,y:164},{x:292,y:168},{x:292,y:172},{x:292,y:176},
    {x:292,y:180},{x:292,y:184},{x:292,y:188},{x:292,y:192},{x:292,y:196},{x:292,y:200},{x:292,y:204},{x:292,y:208},
    {x:296,y:84},{x:296,y:88},{x:296,y:92},{x:296,y:96},{x:296,y:100},{x:296,y:104},{x:296,y:108},{x:296,y:112},
    {x:296,y:116},{x:296,y:120},{x:296,y:124},{x:296,y:128},{x:296,y:132},{x:296,y:136},{x:296,y:140},{x:296,y:144},
    {x:296,y:148},{x:296,y:152},{x:296,y:156},{x:296,y:160},{x:296,y:164},{x:296,y:168},{x:296,y:172},{x:296,y:176},
    {x:296,y:180},{x:296,y:184},{x:296,y:188},{x:296,y:192},{x:296,y:196},{x:296,y:200},{x:296,y:204},{x:296,y:208},
    {x:300,y:92},{x:300,y:96},{x:300,y:100},{x:300,y:104},{x:300,y:108},{x:300,y:112},{x:300,y:116},{x:300,y:120},
    {x:300,y:124},{x:300,y:128},{x:300,y:132},{x:300,y:136},{x:300,y:140},{x:300,y:144},{x:300,y:148},{x:300,y:152},
    {x:300,y:156},{x:300,y:160},{x:300,y:164},{x:300,y:168},{x:300,y:172},{x:300,y:176},{x:300,y:180},{x:300,y:184},
    {x:300,y:188},{x:300,y:192},{x:300,y:196},{x:300,y:200},{x:300,y:204},{x:300,y:208},{x:300,y:212},{x:304,y:104},
    {x:304,y:108},{x:304,y:112},{x:304,y:132},{x:304,y:136},{x:304,y:140},{x:304,y:144},{x:304,y:148},{x:304,y:152},
    {x:304,y:156},{x:304,y:160},{x:304,y:164},{x:304,y:168},{x:304,y:172},{x:304,y:176},{x:304,y:180},{x:304,y:184},
    {x:304,y:188},{x:304,y:192},{x:304,y:196},{x:304,y:200},{x:304,y:204},{x:304,y:208},{x:304,y:212},{x:308,y:136},
    {x:308,y:140},{x:308,y:144},{x:308,y:148},{x:308,y:152},{x:308,y:156},{x:308,y:160},{x:308,y:164},{x:308,y:168},
    {x:308,y:172},{x:308,y:176},{x:308,y:180},{x:308,y:184},{x:308,y:188},{x:308,y:192},{x:308,y:196},{x:308,y:200},
    {x:308,y:204},{x:308,y:208},{x:308,y:212},{x:312,y:136},{x:312,y:140},{x:312,y:144},{x:312,y:148},{x:312,y:152},
    {x:312,y:156},{x:312,y:160},{x:312,y:164},{x:312,y:168},{x:312,y:172},{x:312,y:176},{x:312,y:180},{x:312,y:184},
    {x:312,y:188},{x:312,y:192},{x:312,y:196},{x:312,y:200},{x:312,y:204},{x:312,y:208},{x:312,y:212},{x:316,y:144},
    {x:316,y:148},{x:316,y:152},{x:316,y:156},{x:316,y:160},{x:316,y:164},{x:316,y:168},{x:316,y:172},{x:316,y:176},
    {x:316,y:180},{x:316,y:184},{x:316,y:188},{x:316,y:192},{x:316,y:196},{x:316,y:200},{x:316,y:204},{x:316,y:208},
    {x:320,y:144},{x:320,y:148},{x:320,y:152},{x:320,y:156},{x:320,y:160},{x:320,y:164},{x:320,y:168},{x:320,y:172},
    {x:320,y:176},{x:320,y:180},{x:320,y:184},{x:320,y:188},{x:320,y:192},{x:320,y:196},{x:320,y:200},{x:320,y:204},
    {x:320,y:208},{x:324,y:148},{x:324,y:152},{x:324,y:156},{x:324,y:160},{x:324,y:164},{x:324,y:168},{x:324,y:172},
    {x:324,y:176},{x:324,y:180},{x:324,y:184},{x:324,y:188},{x:324,y:192},{x:324,y:196},{x:324,y:200},{x:324,y:204},
    {x:324,y:208},{x:328,y:152},{x:328,y:156},{x:328,y:160},{x:328,y:164},{x:328,y:168},{x:328,y:172},{x:328,y:176},
    {x:328,y:180},{x:328,y:184},{x:328,y:188},{x:328,y:192},{x:328,y:196},{x:328,y:200},{x:328,y:204},{x:328,y:208},
    {x:332,y:160},{x:332,y:164},{x:332,y:168},{x:332,y:172},{x:332,y:176},{x:332,y:180},{x:332,y:184},{x:332,y:188},
    {x:332,y:192},{x:332,y:196},{x:332,y:200},{x:336,y:164},{x:336,y:168},{x:336,y:172},{x:336,y:176},{x:336,y:180},
    {x:336,y:184},{x:336,y:188},{x:336,y:192},{x:336,y:196},{x:336,y:200}
  ],
  _abstract_3: [
    {x:236,y:120},{x:236,y:124},{x:236,y:128},{x:236,y:132},{x:236,y:136},{x:236,y:144},{x:236,y:148},{x:236,y:152},
    {x:236,y:156},{x:236,y:160},{x:236,y:164},{x:236,y:168},{x:240,y:104},{x:240,y:108},{x:240,y:112},{x:240,y:116},
    {x:240,y:120},{x:240,y:124},{x:240,y:128},{x:240,y:132},{x:240,y:136},{x:240,y:140},{x:240,y:144},{x:240,y:148},
    {x:240,y:152},{x:240,y:156},{x:240,y:160},{x:240,y:164},{x:240,y:168},{x:240,y:172},{x:240,y:176},{x:240,y:180},
    {x:244,y:104},{x:244,y:108},{x:244,y:112},{x:244,y:116},{x:244,y:120},{x:244,y:124},{x:244,y:128},{x:244,y:132},
    {x:244,y:136},{x:244,y:140},{x:244,y:144},{x:244,y:148},{x:244,y:152},{x:244,y:156},{x:244,y:160},{x:244,y:164},
    {x:244,y:168},{x:244,y:172},{x:244,y:176},{x:244,y:180},{x:244,y:184},{x:248,y:100},{x:248,y:104},{x:248,y:108},
    {x:248,y:112},{x:248,y:116},{x:248,y:120},{x:248,y:124},{x:248,y:128},{x:248,y:132},{x:248,y:136},{x:248,y:140},
    {x:248,y:144},{x:248,y:148},{x:248,y:152},{x:248,y:156},{x:248,y:160},{x:248,y:164},{x:248,y:168},{x:248,y:172},
    {x:248,y:176},{x:248,y:180},{x:248,y:184},{x:252,y:96},{x:252,y:100},{x:252,y:104},{x:252,y:108},{x:252,y:112},
    {x:252,y:116},{x:252,y:120},{x:252,y:124},{x:252,y:128},{x:252,y:132},{x:252,y:136},{x:252,y:140},{x:252,y:144},
    {x:252,y:148},{x:252,y:152},{x:252,y:156},{x:252,y:160},{x:252,y:164},{x:252,y:168},{x:252,y:172},{x:252,y:176},
    {x:252,y:180},{x:252,y:184},{x:256,y:96},{x:256,y:100},{x:256,y:104},{x:256,y:108},{x:256,y:112},{x:256,y:116},
    {x:256,y:120},{x:256,y:124},{x:256,y:128},{x:256,y:132},{x:256,y:136},{x:256,y:140},{x:256,y:144},{x:256,y:148},
    {x:256,y:152},{x:256,y:156},{x:256,y:160},{x:256,y:164},{x:256,y:168},{x:256,y:172},{x:256,y:176},{x:256,y:180},
    {x:256,y:184},{x:260,y:92},{x:260,y:96},{x:260,y:100},{x:260,y:104},{x:260,y:108},{x:260,y:112},{x:260,y:116},
    {x:260,y:120},{x:260,y:124},{x:260,y:128},{x:260,y:132},{x:260,y:136},{x:260,y:140},{x:260,y:144},{x:260,y:148},
    {x:260,y:152},{x:260,y:156},{x:260,y:160},{x:260,y:164},{x:260,y:168},{x:260,y:172},{x:260,y:176},{x:260,y:180},
    {x:260,y:184},{x:264,y:88},{x:264,y:92},{x:264,y:96},{x:264,y:100},{x:264,y:104},{x:264,y:108},{x:264,y:112},
    {x:264,y:116},{x:264,y:120},{x:264,y:124},{x:264,y:128},{x:264,y:132},{x:264,y:136},{x:264,y:140},{x:264,y:144},
    {x:264,y:148},{x:264,y:152},{x:264,y:156},{x:264,y:160},{x:264,y:164},{x:264,y:168},{x:264,y:172},{x:264,y:176},
    {x:264,y:180},{x:264,y:184},{x:268,y:88},{x:268,y:92},{x:268,y:96},{x:268,y:100},{x:268,y:104},{x:268,y:108},
    {x:268,y:112},{x:268,y:116},{x:268,y:120},{x:268,y:124},{x:268,y:128},{x:268,y:132},{x:268,y:136},{x:268,y:140},
    {x:268,y:144},{x:268,y:148},{x:268,y:152},{x:268,y:156},{x:268,y:160},{x:268,y:164},{x:268,y:168},{x:268,y:172},
    {x:268,y:176},{x:268,y:180},{x:268,y:184},{x:272,y:80},{x:272,y:84},{x:272,y:88},{x:272,y:92},{x:272,y:96},
    {x:272,y:100},{x:272,y:104},{x:272,y:108},{x:272,y:112},{x:272,y:116},{x:272,y:120},{x:272,y:124},{x:272,y:128},
    {x:272,y:132},{x:272,y:136},{x:272,y:140},{x:272,y:144},{x:272,y:148},{x:272,y:152},{x:272,y:156},{x:272,y:160},
    {x:272,y:164},{x:272,y:168},{x:272,y:172},{x:272,y:176},{x:272,y:180},{x:272,y:184},{x:276,y:80},{x:276,y:84},
    {x:276,y:88},{x:276,y:92},{x:276,y:96},{x:276,y:100},{x:276,y:104},{x:276,y:108},{x:276,y:112},{x:276,y:116},
    {x:276,y:120},{x:276,y:124},{x:276,y:128},{x:276,y:132},{x:276,y:136},{x:276,y:140},{x:276,y:144},{x:276,y:148},
    {x:276,y:152},{x:276,y:156},{x:276,y:160},{x:276,y:164},{x:276,y:168},{x:276,y:172},{x:276,y:176},{x:276,y:180},
    {x:280,y:72},{x:280,y:76},{x:280,y:80},{x:280,y:84},{x:280,y:88},{x:280,y:92},{x:280,y:96},{x:280,y:100},
    {x:280,y:104},{x:280,y:108},{x:280,y:112},{x:280,y:116},{x:280,y:120},{x:280,y:124},{x:280,y:128},{x:280,y:132},
    {x:280,y:136},{x:280,y:140},{x:280,y:144},{x:280,y:148},{x:280,y:152},{x:280,y:156},{x:280,y:160},{x:280,y:164},
    {x:280,y:168},{x:280,y:172},{x:280,y:176},{x:284,y:68},{x:284,y:72},{x:284,y:76},{x:284,y:80},{x:284,y:84},
    {x:284,y:88},{x:284,y:92},{x:284,y:96},{x:284,y:100},{x:284,y:104},{x:284,y:108},{x:284,y:112},{x:284,y:116},
    {x:284,y:120},{x:284,y:124},{x:284,y:128},{x:284,y:132},{x:284,y:136},{x:284,y:140},{x:284,y:144},{x:284,y:148},
    {x:284,y:152},{x:284,y:156},{x:284,y:160},{x:284,y:164},{x:284,y:168},{x:284,y:172},{x:284,y:176},{x:288,y:64},
    {x:288,y:68},{x:288,y:72},{x:288,y:76},{x:288,y:80},{x:288,y:84},{x:288,y:88},{x:288,y:92},{x:288,y:96},
    {x:288,y:100},{x:288,y:104},{x:288,y:108},{x:288,y:112},{x:288,y:116},{x:288,y:120},{x:288,y:124},{x:288,y:128},
    {x:288,y:132},{x:288,y:136},{x:288,y:140},{x:288,y:144},{x:288,y:148},{x:288,y:152},{x:288,y:156},{x:288,y:160},
    {x:288,y:164},{x:288,y:168},{x:288,y:172},{x:288,y:176},{x:292,y:64},{x:292,y:68},{x:292,y:72},{x:292,y:76},
    {x:292,y:80},{x:292,y:84},{x:292,y:88},{x:292,y:92},{x:292,y:96},{x:292,y:100},{x:292,y:104},{x:292,y:108},
    {x:292,y:112},{x:292,y:116},{x:292,y:120},{x:292,y:124},{x:292,y:128},{x:292,y:132},{x:292,y:136},{x:292,y:140},
    {x:292,y:144},{x:292,y:148},{x:292,y:152},{x:292,y:156},{x:292,y:160},{x:292,y:164},{x:292,y:168},{x:292,y:172},
    {x:292,y:176},{x:292,y:180},{x:296,y:64},{x:296,y:68},{x:296,y:72},{x:296,y:76},{x:296,y:80},{x:296,y:84},
    {x:296,y:88},{x:296,y:92},{x:296,y:96},{x:296,y:100},{x:296,y:104},{x:296,y:108},{x:296,y:112},{x:296,y:116},
    {x:296,y:120},{x:296,y:124},{x:296,y:128},{x:296,y:132},{x:296,y:136},{x:296,y:140},{x:296,y:144},{x:296,y:148},
    {x:296,y:152},{x:296,y:156},{x:296,y:160},{x:296,y:164},{x:296,y:168},{x:296,y:172},{x:296,y:176},{x:296,y:180},
    {x:296,y:184},{x:300,y:60},{x:300,y:64},{x:300,y:68},{x:300,y:72},{x:300,y:76},{x:300,y:80},{x:300,y:84},
    {x:300,y:88},{x:300,y:92},{x:300,y:96},{x:300,y:100},{x:300,y:104},{x:300,y:108},{x:300,y:112},{x:300,y:116},
    {x:300,y:120},{x:300,y:124},{x:300,y:128},{x:300,y:132},{x:300,y:136},{x:300,y:140},{x:300,y:144},{x:300,y:148},
    {x:300,y:152},{x:300,y:156},{x:300,y:160},{x:300,y:164},{x:300,y:168},{x:300,y:172},{x:300,y:176},{x:300,y:180},
    {x:300,y:184},{x:304,y:60},{x:304,y:64},{x:304,y:68},{x:304,y:72},{x:304,y:76},{x:304,y:80},{x:304,y:84},
    {x:304,y:88},{x:304,y:92},{x:304,y:96},{x:304,y:100},{x:304,y:104},{x:304,y:108},{x:304,y:112},{x:304,y:116},
    {x:304,y:120},{x:304,y:124},{x:304,y:128},{x:304,y:132},{x:304,y:136},{x:304,y:140},{x:304,y:144},{x:304,y:148},
    {x:304,y:152},{x:304,y:156},{x:304,y:160},{x:304,y:164},{x:304,y:168},{x:304,y:172},{x:304,y:176},{x:304,y:180},
    {x:304,y:184},{x:304,y:188},{x:308,y:64},{x:308,y:68},{x:308,y:72},{x:308,y:76},{x:308,y:80},{x:308,y:84},
    {x:308,y:88},{x:308,y:92},{x:308,y:96},{x:308,y:100},{x:308,y:104},{x:308,y:108},{x:308,y:112},{x:308,y:116},
    {x:308,y:120},{x:308,y:124},{x:308,y:128},{x:308,y:132},{x:308,y:136},{x:308,y:140},{x:308,y:144},{x:308,y:148},
    {x:308,y:152},{x:308,y:156},{x:308,y:160},{x:308,y:164},{x:308,y:168},{x:308,y:172},{x:308,y:176},{x:308,y:180},
    {x:308,y:184},{x:308,y:188},{x:312,y:64},{x:312,y:68},{x:312,y:72},{x:312,y:76},{x:312,y:80},{x:312,y:84},
    {x:312,y:88},{x:312,y:92},{x:312,y:96},{x:312,y:100},{x:312,y:104},{x:312,y:108},{x:312,y:112},{x:312,y:116},
    {x:312,y:120},{x:312,y:124},{x:312,y:128},{x:312,y:132},{x:312,y:136},{x:312,y:140},{x:312,y:144},{x:312,y:148},
    {x:312,y:152},{x:312,y:156},{x:312,y:160},{x:312,y:164},{x:312,y:168},{x:312,y:172},{x:312,y:176},{x:312,y:180},
    {x:312,y:184},{x:312,y:188},{x:316,y:68},{x:316,y:72},{x:316,y:76},{x:316,y:80},{x:316,y:84},{x:316,y:88},
    {x:316,y:92},{x:316,y:96},{x:316,y:100},{x:316,y:104},{x:316,y:108},{x:316,y:112},{x:316,y:116},{x:316,y:120},
    {x:316,y:124},{x:316,y:128},{x:316,y:132},{x:316,y:136},{x:316,y:140},{x:316,y:144},{x:316,y:148},{x:316,y:152},
    {x:316,y:156},{x:316,y:160},{x:316,y:164},{x:316,y:168},{x:316,y:172},{x:316,y:176},{x:316,y:180},{x:316,y:184},
    {x:316,y:188},{x:320,y:72},{x:320,y:76},{x:320,y:80},{x:320,y:84},{x:320,y:88},{x:320,y:92},{x:320,y:96},
    {x:320,y:100},{x:320,y:104},{x:320,y:108},{x:320,y:112},{x:320,y:116},{x:320,y:120},{x:320,y:124},{x:320,y:128},
    {x:320,y:132},{x:320,y:136},{x:320,y:140},{x:320,y:144},{x:320,y:148},{x:320,y:152},{x:320,y:156},{x:320,y:160},
    {x:320,y:164},{x:320,y:168},{x:320,y:172},{x:320,y:176},{x:320,y:180},{x:320,y:184},{x:320,y:188},{x:324,y:88},
    {x:324,y:92},{x:324,y:96},{x:324,y:100},{x:324,y:140},{x:324,y:144},{x:324,y:148},{x:324,y:152},{x:324,y:156},
    {x:324,y:160},{x:324,y:164},{x:324,y:168},{x:324,y:172},{x:324,y:176},{x:324,y:180},{x:324,y:184},{x:328,y:144},
    {x:328,y:148},{x:328,y:152},{x:328,y:156},{x:328,y:160},{x:328,y:164},{x:328,y:168},{x:328,y:172},{x:328,y:176},
    {x:328,y:180},{x:328,y:184},{x:332,y:160},{x:332,y:164},{x:332,y:168},{x:332,y:172},{x:332,y:176}
  ],
  _abstract_4: [
    {x:240,y:152},{x:240,y:156},{x:240,y:160},{x:244,y:152},{x:244,y:156},{x:244,y:160},{x:244,y:164},{x:244,y:168},
    {x:248,y:112},{x:248,y:116},{x:248,y:120},{x:248,y:124},{x:248,y:128},{x:248,y:132},{x:248,y:136},{x:248,y:140},
    {x:248,y:152},{x:248,y:156},{x:248,y:160},{x:248,y:164},{x:248,y:168},{x:248,y:172},{x:252,y:104},{x:252,y:108},
    {x:252,y:112},{x:252,y:116},{x:252,y:120},{x:252,y:124},{x:252,y:128},{x:252,y:132},{x:252,y:136},{x:252,y:140},
    {x:252,y:144},{x:252,y:152},{x:252,y:156},{x:252,y:160},{x:252,y:164},{x:252,y:168},{x:252,y:172},{x:256,y:104},
    {x:256,y:108},{x:256,y:112},{x:256,y:116},{x:256,y:120},{x:256,y:124},{x:256,y:128},{x:256,y:132},{x:256,y:136},
    {x:256,y:140},{x:256,y:144},{x:256,y:148},{x:256,y:152},{x:256,y:156},{x:256,y:160},{x:256,y:164},{x:256,y:168},
    {x:256,y:172},{x:256,y:176},{x:260,y:100},{x:260,y:104},{x:260,y:108},{x:260,y:112},{x:260,y:116},{x:260,y:120},
    {x:260,y:124},{x:260,y:128},{x:260,y:132},{x:260,y:136},{x:260,y:140},{x:260,y:144},{x:260,y:148},{x:260,y:152},
    {x:260,y:156},{x:260,y:160},{x:260,y:164},{x:260,y:168},{x:260,y:172},{x:260,y:176},{x:264,y:100},{x:264,y:104},
    {x:264,y:108},{x:264,y:112},{x:264,y:116},{x:264,y:120},{x:264,y:124},{x:264,y:128},{x:264,y:132},{x:264,y:136},
    {x:264,y:140},{x:264,y:144},{x:264,y:148},{x:264,y:152},{x:264,y:156},{x:264,y:160},{x:264,y:164},{x:264,y:168},
    {x:264,y:172},{x:264,y:176},{x:268,y:100},{x:268,y:104},{x:268,y:108},{x:268,y:112},{x:268,y:116},{x:268,y:120},
    {x:268,y:124},{x:268,y:128},{x:268,y:132},{x:268,y:136},{x:268,y:140},{x:268,y:144},{x:268,y:148},{x:268,y:152},
    {x:268,y:156},{x:268,y:160},{x:268,y:164},{x:268,y:168},{x:268,y:172},{x:268,y:176},{x:272,y:100},{x:272,y:104},
    {x:272,y:108},{x:272,y:112},{x:272,y:116},{x:272,y:120},{x:272,y:124},{x:272,y:128},{x:272,y:132},{x:272,y:136},
    {x:272,y:140},{x:272,y:144},{x:272,y:148},{x:272,y:152},{x:272,y:156},{x:272,y:160},{x:272,y:164},{x:272,y:168},
    {x:272,y:172},{x:272,y:176},{x:276,y:100},{x:276,y:104},{x:276,y:108},{x:276,y:112},{x:276,y:116},{x:276,y:120},
    {x:276,y:124},{x:276,y:128},{x:276,y:132},{x:276,y:136},{x:276,y:140},{x:276,y:144},{x:276,y:148},{x:276,y:152},
    {x:276,y:156},{x:276,y:160},{x:276,y:164},{x:276,y:168},{x:276,y:172},{x:276,y:176},{x:280,y:100},{x:280,y:104},
    {x:280,y:108},{x:280,y:112},{x:280,y:116},{x:280,y:120},{x:280,y:124},{x:280,y:128},{x:280,y:132},{x:280,y:136},
    {x:280,y:140},{x:280,y:144},{x:280,y:148},{x:280,y:152},{x:280,y:156},{x:280,y:160},{x:280,y:164},{x:280,y:168},
    {x:280,y:172},{x:280,y:176},{x:284,y:100},{x:284,y:104},{x:284,y:108},{x:284,y:112},{x:284,y:116},{x:284,y:120},
    {x:284,y:124},{x:284,y:128},{x:284,y:132},{x:284,y:136},{x:284,y:140},{x:284,y:144},{x:284,y:148},{x:284,y:152},
    {x:284,y:156},{x:284,y:160},{x:284,y:164},{x:284,y:168},{x:284,y:172},{x:284,y:176},{x:284,y:180},{x:288,y:100},
    {x:288,y:104},{x:288,y:108},{x:288,y:112},{x:288,y:116},{x:288,y:120},{x:288,y:124},{x:288,y:128},{x:288,y:132},
    {x:288,y:136},{x:288,y:140},{x:288,y:144},{x:288,y:148},{x:288,y:152},{x:288,y:156},{x:288,y:160},{x:288,y:164},
    {x:288,y:168},{x:288,y:172},{x:288,y:176},{x:288,y:180},{x:288,y:184},{x:288,y:188},{x:292,y:96},{x:292,y:100},
    {x:292,y:104},{x:292,y:108},{x:292,y:112},{x:292,y:116},{x:292,y:120},{x:292,y:124},{x:292,y:128},{x:292,y:132},
    {x:292,y:136},{x:292,y:140},{x:292,y:144},{x:292,y:148},{x:292,y:152},{x:292,y:156},{x:292,y:160},{x:292,y:164},
    {x:292,y:168},{x:292,y:172},{x:292,y:176},{x:292,y:180},{x:292,y:184},{x:292,y:188},{x:292,y:192},{x:296,y:96},
    {x:296,y:100},{x:296,y:104},{x:296,y:108},{x:296,y:112},{x:296,y:116},{x:296,y:120},{x:296,y:124},{x:296,y:128},
    {x:296,y:132},{x:296,y:136},{x:296,y:140},{x:296,y:144},{x:296,y:148},{x:296,y:152},{x:296,y:156},{x:296,y:160},
    {x:296,y:164},{x:296,y:168},{x:296,y:172},{x:296,y:176},{x:296,y:180},{x:296,y:184},{x:296,y:188},{x:296,y:192},
    {x:296,y:196},{x:300,y:96},{x:300,y:100},{x:300,y:104},{x:300,y:108},{x:300,y:112},{x:300,y:116},{x:300,y:120},
    {x:300,y:124},{x:300,y:128},{x:300,y:132},{x:300,y:136},{x:300,y:140},{x:300,y:144},{x:300,y:148},{x:300,y:152},
    {x:300,y:156},{x:300,y:160},{x:300,y:164},{x:300,y:168},{x:300,y:172},{x:300,y:176},{x:300,y:180},{x:300,y:184},
    {x:300,y:188},{x:300,y:192},{x:300,y:196},{x:300,y:200},{x:304,y:96},{x:304,y:100},{x:304,y:104},{x:304,y:108},
    {x:304,y:112},{x:304,y:116},{x:304,y:120},{x:304,y:124},{x:304,y:128},{x:304,y:132},{x:304,y:136},{x:304,y:140},
    {x:304,y:144},{x:304,y:148},{x:304,y:152},{x:304,y:156},{x:304,y:160},{x:304,y:164},{x:304,y:168},{x:304,y:172},
    {x:304,y:176},{x:304,y:180},{x:304,y:184},{x:304,y:188},{x:304,y:192},{x:304,y:196},{x:304,y:200},{x:308,y:96},
    {x:308,y:100},{x:308,y:104},{x:308,y:108},{x:308,y:112},{x:308,y:116},{x:308,y:120},{x:308,y:124},{x:308,y:128},
    {x:308,y:132},{x:308,y:136},{x:308,y:140},{x:308,y:144},{x:308,y:148},{x:308,y:152},{x:308,y:156},{x:308,y:160},
    {x:308,y:164},{x:308,y:168},{x:308,y:172},{x:308,y:176},{x:308,y:180},{x:308,y:184},{x:308,y:188},{x:308,y:192},
    {x:308,y:196},{x:308,y:200},{x:312,y:96},{x:312,y:100},{x:312,y:104},{x:312,y:108},{x:312,y:112},{x:312,y:116},
    {x:312,y:120},{x:312,y:124},{x:312,y:128},{x:312,y:132},{x:312,y:136},{x:312,y:140},{x:312,y:144},{x:312,y:148},
    {x:312,y:152},{x:312,y:156},{x:312,y:160},{x:312,y:164},{x:312,y:168},{x:312,y:172},{x:312,y:176},{x:312,y:180},
    {x:312,y:184},{x:312,y:188},{x:312,y:192},{x:312,y:196},{x:312,y:200},{x:316,y:96},{x:316,y:100},{x:316,y:104},
    {x:316,y:108},{x:316,y:112},{x:316,y:116},{x:316,y:120},{x:316,y:124},{x:316,y:128},{x:316,y:132},{x:316,y:136},
    {x:316,y:140},{x:316,y:144},{x:316,y:148},{x:316,y:152},{x:316,y:156},{x:316,y:160},{x:316,y:164},{x:316,y:168},
    {x:316,y:172},{x:316,y:176},{x:316,y:180},{x:316,y:184},{x:316,y:188},{x:316,y:192},{x:316,y:196},{x:316,y:200},
    {x:320,y:96},{x:320,y:100},{x:320,y:104},{x:320,y:108},{x:320,y:112},{x:320,y:116},{x:320,y:120},{x:320,y:124},
    {x:320,y:128},{x:320,y:132},{x:320,y:136},{x:320,y:140},{x:320,y:144},{x:320,y:148},{x:320,y:152},{x:320,y:156},
    {x:320,y:160},{x:320,y:164},{x:320,y:168},{x:320,y:172},{x:320,y:176},{x:320,y:180},{x:320,y:184},{x:320,y:188},
    {x:320,y:192},{x:320,y:196},{x:320,y:200},{x:324,y:96},{x:324,y:100},{x:324,y:104},{x:324,y:108},{x:324,y:112},
    {x:324,y:116},{x:324,y:120},{x:324,y:124},{x:324,y:128},{x:324,y:132},{x:324,y:136},{x:324,y:140},{x:324,y:144},
    {x:324,y:148},{x:324,y:152},{x:324,y:156},{x:324,y:160},{x:324,y:164},{x:324,y:168},{x:324,y:172},{x:324,y:176},
    {x:324,y:180},{x:324,y:184},{x:324,y:188},{x:324,y:192},{x:324,y:196},{x:324,y:200},{x:328,y:96},{x:328,y:100},
    {x:328,y:104},{x:328,y:108},{x:328,y:112},{x:328,y:116},{x:328,y:120},{x:328,y:124},{x:328,y:128},{x:328,y:132},
    {x:328,y:136},{x:328,y:140},{x:328,y:144},{x:328,y:148},{x:328,y:152},{x:328,y:156},{x:328,y:160},{x:328,y:164},
    {x:328,y:168},{x:328,y:172},{x:328,y:176},{x:328,y:180},{x:328,y:184},{x:328,y:188},{x:328,y:192},{x:328,y:196},
    {x:328,y:200},{x:332,y:104},{x:332,y:108},{x:332,y:112},{x:332,y:116},{x:332,y:120},{x:332,y:124},{x:332,y:128},
    {x:332,y:132},{x:332,y:136},{x:332,y:140},{x:332,y:144},{x:332,y:148},{x:332,y:152},{x:332,y:156},{x:332,y:160},
    {x:332,y:164},{x:332,y:168},{x:332,y:172},{x:332,y:176},{x:332,y:180},{x:332,y:184},{x:332,y:188},{x:332,y:192},
    {x:336,y:104},{x:336,y:108},{x:336,y:112},{x:336,y:116},{x:336,y:120},{x:336,y:124},{x:336,y:128},{x:336,y:132},
    {x:336,y:136},{x:336,y:140},{x:336,y:144},{x:336,y:148},{x:336,y:152},{x:336,y:156},{x:336,y:160},{x:336,y:164},
    {x:336,y:168},{x:336,y:172},{x:336,y:176},{x:336,y:180},{x:336,y:184},{x:336,y:188},{x:336,y:192},{x:340,y:112},
    {x:340,y:116},{x:340,y:120},{x:340,y:124},{x:340,y:128},{x:340,y:132},{x:340,y:136},{x:340,y:140},{x:340,y:144},
    {x:340,y:148},{x:340,y:152},{x:340,y:156},{x:340,y:160},{x:340,y:164},{x:340,y:168},{x:340,y:172},{x:340,y:176},
    {x:340,y:180},{x:344,y:116},{x:344,y:120},{x:344,y:124},{x:344,y:128},{x:344,y:132},{x:344,y:136},{x:344,y:140},
    {x:344,y:144},{x:344,y:148},{x:344,y:152},{x:344,y:156},{x:344,y:160},{x:344,y:164},{x:344,y:168},{x:344,y:172},
  ],
  _abstract_5: [
    {x:224,y:136},{x:228,y:132},{x:228,y:136},{x:228,y:140},{x:228,y:144},{x:228,y:148},{x:228,y:152},{x:228,y:156},
    {x:228,y:160},{x:232,y:120},{x:232,y:124},{x:232,y:128},{x:232,y:132},{x:232,y:136},{x:232,y:140},{x:232,y:144},
    {x:232,y:148},{x:232,y:152},{x:232,y:156},{x:232,y:160},{x:232,y:164},{x:232,y:168},{x:232,y:172},{x:232,y:176},
    {x:236,y:112},{x:236,y:116},{x:236,y:120},{x:236,y:124},{x:236,y:128},{x:236,y:132},{x:236,y:136},{x:236,y:140},
    {x:236,y:144},{x:236,y:148},{x:236,y:152},{x:236,y:156},{x:236,y:160},{x:236,y:164},{x:236,y:168},{x:236,y:172},
    {x:236,y:176},{x:236,y:180},{x:240,y:96},{x:240,y:100},{x:240,y:104},{x:240,y:108},{x:240,y:112},{x:240,y:116},
    {x:240,y:120},{x:240,y:124},{x:240,y:128},{x:240,y:132},{x:240,y:136},{x:240,y:140},{x:240,y:144},{x:240,y:148},
    {x:240,y:152},{x:240,y:156},{x:240,y:160},{x:240,y:164},{x:240,y:168},{x:240,y:172},{x:240,y:176},{x:240,y:180},
    {x:240,y:184},{x:244,y:92},{x:244,y:96},{x:244,y:100},{x:244,y:104},{x:244,y:108},{x:244,y:112},{x:244,y:116},
    {x:244,y:120},{x:244,y:124},{x:244,y:128},{x:244,y:132},{x:244,y:136},{x:244,y:140},{x:244,y:144},{x:244,y:148},
    {x:244,y:152},{x:244,y:156},{x:244,y:160},{x:244,y:164},{x:244,y:168},{x:244,y:172},{x:244,y:176},{x:244,y:180},
    {x:244,y:184},{x:244,y:188},{x:248,y:88},{x:248,y:92},{x:248,y:96},{x:248,y:100},{x:248,y:104},{x:248,y:108},
    {x:248,y:112},{x:248,y:116},{x:248,y:120},{x:248,y:124},{x:248,y:128},{x:248,y:132},{x:248,y:136},{x:248,y:140},
    {x:248,y:144},{x:248,y:148},{x:248,y:152},{x:248,y:156},{x:248,y:160},{x:248,y:164},{x:248,y:168},{x:248,y:172},
    {x:248,y:176},{x:248,y:180},{x:248,y:184},{x:248,y:188},{x:252,y:84},{x:252,y:88},{x:252,y:92},{x:252,y:96},
    {x:252,y:100},{x:252,y:104},{x:252,y:108},{x:252,y:112},{x:252,y:116},{x:252,y:120},{x:252,y:124},{x:252,y:128},
    {x:252,y:132},{x:252,y:136},{x:252,y:140},{x:252,y:144},{x:252,y:148},{x:252,y:152},{x:252,y:156},{x:252,y:160},
    {x:252,y:164},{x:252,y:168},{x:252,y:172},{x:252,y:176},{x:252,y:180},{x:252,y:184},{x:252,y:188},{x:256,y:80},
    {x:256,y:84},{x:256,y:88},{x:256,y:92},{x:256,y:96},{x:256,y:100},{x:256,y:104},{x:256,y:108},{x:256,y:112},
    {x:256,y:116},{x:256,y:120},{x:256,y:124},{x:256,y:128},{x:256,y:132},{x:256,y:136},{x:256,y:140},{x:256,y:144},
    {x:256,y:148},{x:256,y:152},{x:256,y:156},{x:256,y:160},{x:256,y:164},{x:256,y:168},{x:256,y:172},{x:256,y:176},
    {x:256,y:180},{x:256,y:184},{x:256,y:188},{x:260,y:80},{x:260,y:84},{x:260,y:88},{x:260,y:92},{x:260,y:96},
    {x:260,y:100},{x:260,y:104},{x:260,y:108},{x:260,y:112},{x:260,y:116},{x:260,y:120},{x:260,y:124},{x:260,y:128},
    {x:260,y:132},{x:260,y:136},{x:260,y:140},{x:260,y:144},{x:260,y:148},{x:260,y:152},{x:260,y:156},{x:260,y:160},
    {x:260,y:164},{x:260,y:168},{x:260,y:172},{x:260,y:176},{x:260,y:180},{x:260,y:184},{x:260,y:188},{x:264,y:80},
    {x:264,y:84},{x:264,y:88},{x:264,y:92},{x:264,y:96},{x:264,y:100},{x:264,y:104},{x:264,y:108},{x:264,y:112},
    {x:264,y:116},{x:264,y:120},{x:264,y:124},{x:264,y:128},{x:264,y:132},{x:264,y:136},{x:264,y:140},{x:264,y:144},
    {x:264,y:148},{x:264,y:152},{x:264,y:156},{x:264,y:160},{x:264,y:164},{x:264,y:168},{x:264,y:172},{x:264,y:176},
    {x:264,y:180},{x:264,y:184},{x:268,y:80},{x:268,y:84},{x:268,y:88},{x:268,y:92},{x:268,y:96},{x:268,y:100},
    {x:268,y:104},{x:268,y:108},{x:268,y:112},{x:268,y:116},{x:268,y:120},{x:268,y:124},{x:268,y:128},{x:268,y:132},
    {x:268,y:136},{x:268,y:140},{x:268,y:144},{x:268,y:148},{x:268,y:152},{x:268,y:156},{x:268,y:160},{x:268,y:164},
    {x:268,y:168},{x:268,y:172},{x:268,y:176},{x:268,y:180},{x:268,y:184},{x:272,y:84},{x:272,y:88},{x:272,y:92},
    {x:272,y:96},{x:272,y:100},{x:272,y:104},{x:272,y:108},{x:272,y:112},{x:272,y:116},{x:272,y:120},{x:272,y:124},
    {x:272,y:128},{x:272,y:132},{x:272,y:136},{x:272,y:140},{x:272,y:144},{x:272,y:148},{x:272,y:152},{x:272,y:156},
    {x:272,y:160},{x:272,y:164},{x:272,y:168},{x:272,y:172},{x:272,y:176},{x:272,y:180},{x:276,y:88},{x:276,y:92},
    {x:276,y:96},{x:276,y:100},{x:276,y:104},{x:276,y:108},{x:276,y:112},{x:276,y:116},{x:276,y:120},{x:276,y:124},
    {x:276,y:128},{x:276,y:132},{x:276,y:136},{x:276,y:140},{x:276,y:144},{x:276,y:148},{x:276,y:152},{x:276,y:156},
    {x:276,y:160},{x:276,y:164},{x:276,y:168},{x:276,y:172},{x:276,y:176},{x:280,y:88},{x:280,y:92},{x:280,y:96},
    {x:280,y:100},{x:280,y:104},{x:280,y:108},{x:280,y:112},{x:280,y:116},{x:280,y:120},{x:280,y:124},{x:280,y:128},
    {x:280,y:132},{x:280,y:136},{x:280,y:140},{x:280,y:144},{x:280,y:148},{x:280,y:152},{x:280,y:156},{x:280,y:160},
    {x:280,y:164},{x:280,y:168},{x:280,y:172},{x:280,y:176},{x:284,y:96},{x:284,y:100},{x:284,y:104},{x:284,y:108},
    {x:284,y:112},{x:284,y:116},{x:284,y:120},{x:284,y:124},{x:284,y:128},{x:284,y:132},{x:284,y:136},{x:284,y:140},
    {x:284,y:144},{x:284,y:148},{x:284,y:152},{x:284,y:156},{x:284,y:160},{x:284,y:164},{x:284,y:168},{x:284,y:172},
    {x:288,y:100},{x:288,y:104},{x:288,y:108},{x:288,y:112},{x:288,y:116},{x:288,y:120},{x:288,y:124},{x:288,y:128},
    {x:288,y:132},{x:288,y:136},{x:288,y:140},{x:288,y:144},{x:288,y:148},{x:288,y:152},{x:288,y:156},{x:288,y:160},
    {x:288,y:164},{x:288,y:168},{x:288,y:172},{x:292,y:104},{x:292,y:108},{x:292,y:112},{x:292,y:116},{x:292,y:120},
    {x:292,y:124},{x:292,y:128},{x:292,y:132},{x:292,y:136},{x:292,y:140},{x:292,y:144},{x:292,y:148},{x:292,y:152},
    {x:292,y:156},{x:292,y:160},{x:292,y:164},{x:292,y:168},{x:292,y:172},{x:296,y:108},{x:296,y:112},{x:296,y:116},
    {x:296,y:120},{x:296,y:124},{x:296,y:128},{x:296,y:132},{x:296,y:136},{x:296,y:140},{x:296,y:144},{x:296,y:148},
    {x:296,y:152},{x:296,y:156},{x:296,y:160},{x:296,y:164},{x:296,y:168},{x:300,y:112},{x:300,y:116},{x:300,y:120},
    {x:300,y:124},{x:300,y:128},{x:300,y:132},{x:300,y:136},{x:300,y:140},{x:300,y:144},{x:300,y:148},{x:300,y:152},
    {x:300,y:156},{x:300,y:160},{x:300,y:164},{x:300,y:168},{x:304,y:116},{x:304,y:120},{x:304,y:124},{x:304,y:128},
    {x:304,y:132},{x:304,y:136},{x:304,y:140},{x:304,y:144},{x:304,y:148},{x:304,y:152},{x:304,y:156},{x:304,y:160},
    {x:304,y:164},{x:304,y:168},{x:308,y:120},{x:308,y:124},{x:308,y:128},{x:308,y:132},{x:308,y:136},{x:308,y:140},
    {x:308,y:144},{x:308,y:148},{x:308,y:152},{x:308,y:156},{x:308,y:160},{x:312,y:124},{x:312,y:128},{x:312,y:132},
    {x:312,y:136},{x:312,y:140},{x:312,y:144},{x:312,y:148},{x:312,y:152},{x:312,y:156},{x:312,y:160},{x:316,y:136},
    {x:316,y:140},{x:316,y:144}
  ],
  _abstract_6: [
    {x:232,y:152},{x:232,y:156},{x:232,y:160},{x:236,y:152},{x:236,y:156},{x:236,y:160},{x:240,y:144},{x:240,y:148},
    {x:240,y:152},{x:240,y:156},{x:240,y:160},{x:244,y:136},{x:244,y:140},{x:244,y:144},{x:244,y:148},{x:244,y:152},
    {x:244,y:156},{x:244,y:160},{x:244,y:164},{x:248,y:124},{x:248,y:128},{x:248,y:132},{x:248,y:136},{x:248,y:140},
    {x:248,y:144},{x:248,y:148},{x:248,y:152},{x:248,y:156},{x:248,y:160},{x:248,y:164},{x:248,y:168},{x:248,y:176},
    {x:248,y:180},{x:248,y:184},{x:248,y:188},{x:248,y:192},{x:248,y:196},{x:248,y:200},{x:248,y:204},{x:248,y:208},
    {x:252,y:120},{x:252,y:124},{x:252,y:128},{x:252,y:132},{x:252,y:136},{x:252,y:140},{x:252,y:144},{x:252,y:148},
    {x:252,y:152},{x:252,y:156},{x:252,y:160},{x:252,y:164},{x:252,y:168},{x:252,y:172},{x:252,y:176},{x:252,y:180},
    {x:252,y:184},{x:252,y:188},{x:252,y:192},{x:252,y:196},{x:252,y:200},{x:252,y:204},{x:252,y:208},{x:252,y:212},
    {x:256,y:116},{x:256,y:120},{x:256,y:124},{x:256,y:128},{x:256,y:132},{x:256,y:136},{x:256,y:140},{x:256,y:144},
    {x:256,y:148},{x:256,y:152},{x:256,y:156},{x:256,y:160},{x:256,y:164},{x:256,y:168},{x:256,y:172},{x:256,y:176},
    {x:256,y:180},{x:256,y:184},{x:256,y:188},{x:256,y:192},{x:256,y:196},{x:256,y:200},{x:256,y:204},{x:256,y:208},
    {x:256,y:212},{x:256,y:216},{x:256,y:220},{x:260,y:112},{x:260,y:116},{x:260,y:120},{x:260,y:124},{x:260,y:128},
    {x:260,y:132},{x:260,y:136},{x:260,y:140},{x:260,y:144},{x:260,y:148},{x:260,y:152},{x:260,y:156},{x:260,y:160},
    {x:260,y:164},{x:260,y:168},{x:260,y:172},{x:260,y:176},{x:260,y:180},{x:260,y:184},{x:260,y:188},{x:260,y:192},
    {x:260,y:196},{x:260,y:200},{x:260,y:204},{x:260,y:208},{x:260,y:212},{x:260,y:216},{x:260,y:220},{x:260,y:224},
    {x:264,y:112},{x:264,y:116},{x:264,y:120},{x:264,y:124},{x:264,y:128},{x:264,y:132},{x:264,y:136},{x:264,y:140},
    {x:264,y:144},{x:264,y:148},{x:264,y:152},{x:264,y:156},{x:264,y:160},{x:264,y:164},{x:264,y:168},{x:264,y:172},
    {x:264,y:176},{x:264,y:180},{x:264,y:184},{x:264,y:188},{x:264,y:192},{x:264,y:196},{x:264,y:200},{x:264,y:204},
    {x:264,y:208},{x:264,y:212},{x:264,y:216},{x:264,y:220},{x:264,y:224},{x:268,y:112},{x:268,y:116},{x:268,y:120},
    {x:268,y:124},{x:268,y:128},{x:268,y:132},{x:268,y:136},{x:268,y:140},{x:268,y:144},{x:268,y:148},{x:268,y:152},
    {x:268,y:156},{x:268,y:160},{x:268,y:164},{x:268,y:168},{x:268,y:172},{x:268,y:176},{x:268,y:180},{x:268,y:184},
    {x:268,y:188},{x:268,y:192},{x:268,y:196},{x:268,y:200},{x:268,y:204},{x:268,y:208},{x:268,y:212},{x:268,y:216},
    {x:268,y:220},{x:268,y:224},{x:272,y:112},{x:272,y:116},{x:272,y:120},{x:272,y:124},{x:272,y:128},{x:272,y:132},
    {x:272,y:136},{x:272,y:140},{x:272,y:144},{x:272,y:148},{x:272,y:152},{x:272,y:156},{x:272,y:160},{x:272,y:164},
    {x:272,y:168},{x:272,y:172},{x:272,y:176},{x:272,y:180},{x:272,y:184},{x:272,y:188},{x:272,y:192},{x:272,y:196},
    {x:272,y:200},{x:272,y:204},{x:272,y:208},{x:272,y:212},{x:272,y:216},{x:272,y:220},{x:272,y:224},{x:276,y:116},
    {x:276,y:120},{x:276,y:124},{x:276,y:128},{x:276,y:132},{x:276,y:136},{x:276,y:140},{x:276,y:144},{x:276,y:148},
    {x:276,y:152},{x:276,y:156},{x:276,y:160},{x:276,y:164},{x:276,y:168},{x:276,y:172},{x:276,y:176},{x:276,y:180},
    {x:276,y:184},{x:276,y:188},{x:276,y:192},{x:276,y:196},{x:276,y:200},{x:276,y:204},{x:276,y:208},{x:276,y:212},
    {x:276,y:216},{x:276,y:220},{x:276,y:224},{x:280,y:116},{x:280,y:120},{x:280,y:124},{x:280,y:128},{x:280,y:132},
    {x:280,y:136},{x:280,y:140},{x:280,y:144},{x:280,y:148},{x:280,y:152},{x:280,y:156},{x:280,y:160},{x:280,y:164},
    {x:280,y:168},{x:280,y:172},{x:280,y:176},{x:280,y:180},{x:280,y:184},{x:280,y:188},{x:280,y:192},{x:280,y:196},
    {x:280,y:200},{x:280,y:204},{x:280,y:208},{x:280,y:212},{x:280,y:216},{x:280,y:220},{x:280,y:224},{x:284,y:124},
    {x:284,y:128},{x:284,y:132},{x:284,y:136},{x:284,y:140},{x:284,y:144},{x:284,y:148},{x:284,y:152},{x:284,y:156},
    {x:284,y:160},{x:284,y:164},{x:284,y:168},{x:284,y:172},{x:284,y:176},{x:284,y:180},{x:284,y:184},{x:284,y:188},
    {x:284,y:192},{x:284,y:196},{x:284,y:200},{x:284,y:204},{x:284,y:208},{x:284,y:212},{x:284,y:216},{x:288,y:128},
    {x:288,y:132},{x:288,y:136},{x:288,y:140},{x:288,y:144},{x:288,y:148},{x:288,y:152},{x:288,y:156},{x:288,y:160},
    {x:288,y:164},{x:288,y:168},{x:288,y:172},{x:288,y:176},{x:288,y:180},{x:288,y:184},{x:288,y:188},{x:288,y:192},
    {x:288,y:196},{x:288,y:200},{x:288,y:204},{x:288,y:208},{x:288,y:212},{x:292,y:132},{x:292,y:136},{x:292,y:140},
    {x:292,y:144},{x:292,y:148},{x:292,y:152},{x:292,y:156},{x:292,y:160},{x:292,y:164},{x:292,y:168},{x:292,y:172},
    {x:292,y:176},{x:292,y:180},{x:292,y:184},{x:292,y:188},{x:292,y:192},{x:292,y:196},{x:292,y:200},{x:292,y:204},
    {x:296,y:136},{x:296,y:140},{x:296,y:144},{x:296,y:148},{x:296,y:152},{x:296,y:156},{x:296,y:160},{x:296,y:164},
    {x:296,y:168},{x:296,y:172},{x:296,y:176},{x:296,y:180},{x:296,y:184},{x:296,y:188},{x:296,y:192},{x:296,y:196},
    {x:296,y:200},{x:300,y:140},{x:300,y:144},{x:300,y:148},{x:300,y:152},{x:300,y:156},{x:300,y:160},{x:300,y:164},
    {x:300,y:168},{x:300,y:172},{x:300,y:176},{x:300,y:180},{x:300,y:184},{x:304,y:144},{x:304,y:148},{x:304,y:152},
    {x:304,y:156},{x:304,y:160},{x:304,y:164},{x:304,y:168},{x:304,y:172},{x:304,y:176},{x:304,y:180}
  ],
  _abstract_7: [
    {x:212,y:124},{x:212,y:128},{x:212,y:132},{x:212,y:136},{x:212,y:140},{x:212,y:144},{x:212,y:148},{x:216,y:116},
    {x:216,y:120},{x:216,y:124},{x:216,y:128},{x:216,y:132},{x:216,y:136},{x:216,y:140},{x:216,y:144},{x:216,y:148},
    {x:216,y:152},{x:220,y:112},{x:220,y:116},{x:220,y:120},{x:220,y:124},{x:220,y:128},{x:220,y:132},{x:220,y:136},
    {x:220,y:140},{x:220,y:144},{x:220,y:148},{x:220,y:152},{x:224,y:112},{x:224,y:116},{x:224,y:120},{x:224,y:124},
    {x:224,y:128},{x:224,y:132},{x:224,y:136},{x:224,y:140},{x:224,y:144},{x:224,y:148},{x:224,y:152},{x:228,y:108},
    {x:228,y:112},{x:228,y:116},{x:228,y:120},{x:228,y:124},{x:228,y:128},{x:228,y:132},{x:228,y:136},{x:228,y:140},
    {x:228,y:144},{x:228,y:148},{x:228,y:152},{x:232,y:108},{x:232,y:112},{x:232,y:116},{x:232,y:120},{x:232,y:124},
    {x:232,y:128},{x:232,y:132},{x:232,y:136},{x:232,y:140},{x:232,y:144},{x:232,y:148},{x:232,y:152},{x:232,y:156},
    {x:232,y:160},{x:232,y:164},{x:232,y:168},{x:232,y:172},{x:232,y:176},{x:232,y:180},{x:232,y:184},{x:236,y:108},
    {x:236,y:112},{x:236,y:116},{x:236,y:120},{x:236,y:124},{x:236,y:128},{x:236,y:132},{x:236,y:136},{x:236,y:140},
    {x:236,y:144},{x:236,y:148},{x:236,y:152},{x:236,y:156},{x:236,y:160},{x:236,y:164},{x:236,y:168},{x:236,y:172},
    {x:236,y:176},{x:236,y:180},{x:236,y:184},{x:236,y:188},{x:236,y:192},{x:240,y:108},{x:240,y:112},{x:240,y:116},
    {x:240,y:120},{x:240,y:124},{x:240,y:128},{x:240,y:132},{x:240,y:136},{x:240,y:140},{x:240,y:144},{x:240,y:148},
    {x:240,y:152},{x:240,y:156},{x:240,y:160},{x:240,y:164},{x:240,y:168},{x:240,y:172},{x:240,y:176},{x:240,y:180},
    {x:240,y:184},{x:240,y:188},{x:240,y:192},{x:240,y:196},{x:240,y:200},{x:244,y:108},{x:244,y:112},{x:244,y:116},
    {x:244,y:120},{x:244,y:124},{x:244,y:128},{x:244,y:132},{x:244,y:136},{x:244,y:140},{x:244,y:144},{x:244,y:148},
    {x:244,y:152},{x:244,y:156},{x:244,y:160},{x:244,y:164},{x:244,y:168},{x:244,y:172},{x:244,y:176},{x:244,y:180},
    {x:244,y:184},{x:244,y:188},{x:244,y:192},{x:244,y:196},{x:244,y:200},{x:244,y:204},{x:248,y:108},{x:248,y:112},
    {x:248,y:116},{x:248,y:120},{x:248,y:124},{x:248,y:128},{x:248,y:132},{x:248,y:136},{x:248,y:140},{x:248,y:144},
    {x:248,y:148},{x:248,y:152},{x:248,y:156},{x:248,y:160},{x:248,y:164},{x:248,y:168},{x:248,y:172},{x:248,y:176},
    {x:248,y:180},{x:248,y:184},{x:248,y:188},{x:248,y:192},{x:248,y:196},{x:248,y:200},{x:248,y:204},{x:248,y:208},
    {x:252,y:112},{x:252,y:116},{x:252,y:120},{x:252,y:124},{x:252,y:128},{x:252,y:132},{x:252,y:136},{x:252,y:140},
    {x:252,y:144},{x:252,y:148},{x:252,y:152},{x:252,y:156},{x:252,y:160},{x:252,y:164},{x:252,y:168},{x:252,y:172},
    {x:252,y:176},{x:252,y:180},{x:252,y:184},{x:252,y:188},{x:252,y:192},{x:252,y:196},{x:252,y:200},{x:252,y:204},
    {x:252,y:208},{x:252,y:212},{x:256,y:112},{x:256,y:116},{x:256,y:120},{x:256,y:124},{x:256,y:128},{x:256,y:132},
    {x:256,y:136},{x:256,y:140},{x:256,y:144},{x:256,y:148},{x:256,y:152},{x:256,y:156},{x:256,y:160},{x:256,y:164},
    {x:256,y:168},{x:256,y:172},{x:256,y:176},{x:256,y:180},{x:256,y:184},{x:256,y:188},{x:256,y:192},{x:256,y:196},
    {x:256,y:200},{x:256,y:204},{x:256,y:208},{x:256,y:212},{x:256,y:216},{x:260,y:112},{x:260,y:116},{x:260,y:120},
    {x:260,y:124},{x:260,y:128},{x:260,y:132},{x:260,y:136},{x:260,y:140},{x:260,y:144},{x:260,y:148},{x:260,y:152},
    {x:260,y:156},{x:260,y:160},{x:260,y:164},{x:260,y:168},{x:260,y:172},{x:260,y:176},{x:260,y:180},{x:260,y:184},
    {x:260,y:188},{x:260,y:192},{x:260,y:196},{x:260,y:200},{x:260,y:204},{x:260,y:208},{x:260,y:212},{x:260,y:216},
    {x:264,y:112},{x:264,y:116},{x:264,y:120},{x:264,y:124},{x:264,y:128},{x:264,y:132},{x:264,y:136},{x:264,y:140},
    {x:264,y:144},{x:264,y:148},{x:264,y:152},{x:264,y:156},{x:264,y:160},{x:264,y:164},{x:264,y:168},{x:264,y:172},
    {x:264,y:176},{x:264,y:180},{x:264,y:184},{x:264,y:188},{x:264,y:192},{x:264,y:196},{x:264,y:200},{x:264,y:204},
    {x:264,y:208},{x:264,y:212},{x:264,y:216},{x:264,y:220},{x:268,y:116},{x:268,y:120},{x:268,y:124},{x:268,y:128},
    {x:268,y:132},{x:268,y:136},{x:268,y:140},{x:268,y:144},{x:268,y:148},{x:268,y:152},{x:268,y:156},{x:268,y:160},
    {x:268,y:164},{x:268,y:168},{x:268,y:172},{x:268,y:176},{x:268,y:180},{x:268,y:184},{x:268,y:188},{x:268,y:192},
    {x:268,y:196},{x:268,y:200},{x:268,y:204},{x:268,y:208},{x:268,y:212},{x:268,y:216},{x:268,y:220},{x:272,y:116},
    {x:272,y:120},{x:272,y:124},{x:272,y:128},{x:272,y:132},{x:272,y:136},{x:272,y:140},{x:272,y:144},{x:272,y:148},
    {x:272,y:152},{x:272,y:156},{x:272,y:160},{x:272,y:164},{x:272,y:168},{x:272,y:172},{x:272,y:176},{x:272,y:180},
    {x:272,y:184},{x:272,y:188},{x:272,y:192},{x:272,y:196},{x:272,y:200},{x:272,y:204},{x:272,y:208},{x:272,y:212},
    {x:272,y:216},{x:272,y:220},{x:276,y:112},{x:276,y:116},{x:276,y:120},{x:276,y:124},{x:276,y:128},{x:276,y:132},
    {x:276,y:136},{x:276,y:140},{x:276,y:144},{x:276,y:148},{x:276,y:152},{x:276,y:156},{x:276,y:160},{x:276,y:164},
    {x:276,y:168},{x:276,y:172},{x:276,y:176},{x:276,y:180},{x:276,y:184},{x:276,y:188},{x:276,y:192},{x:276,y:196},
    {x:276,y:200},{x:276,y:204},{x:276,y:208},{x:276,y:212},{x:276,y:216},{x:276,y:220},{x:280,y:108},{x:280,y:112},
    {x:280,y:116},{x:280,y:120},{x:280,y:124},{x:280,y:128},{x:280,y:132},{x:280,y:136},{x:280,y:140},{x:280,y:144},
    {x:280,y:148},{x:280,y:152},{x:280,y:156},{x:280,y:160},{x:280,y:164},{x:280,y:168},{x:280,y:172},{x:280,y:176},
    {x:280,y:180},{x:280,y:184},{x:280,y:188},{x:280,y:192},{x:280,y:196},{x:280,y:200},{x:280,y:204},{x:280,y:208},
    {x:280,y:212},{x:280,y:216},{x:280,y:220},{x:284,y:104},{x:284,y:108},{x:284,y:112},{x:284,y:116},{x:284,y:120},
    {x:284,y:124},{x:284,y:128},{x:284,y:132},{x:284,y:136},{x:284,y:140},{x:284,y:144},{x:284,y:148},{x:284,y:152},
    {x:284,y:156},{x:284,y:160},{x:284,y:164},{x:284,y:168},{x:284,y:172},{x:284,y:176},{x:284,y:180},{x:284,y:184},
    {x:284,y:188},{x:284,y:192},{x:284,y:196},{x:284,y:200},{x:284,y:204},{x:284,y:208},{x:284,y:212},{x:284,y:216},
    {x:288,y:104},{x:288,y:108},{x:288,y:112},{x:288,y:116},{x:288,y:120},{x:288,y:124},{x:288,y:128},{x:288,y:132},
    {x:288,y:136},{x:288,y:140},{x:288,y:144},{x:288,y:148},{x:288,y:152},{x:288,y:156},{x:288,y:160},{x:288,y:164},
    {x:288,y:168},{x:288,y:172},{x:288,y:176},{x:288,y:180},{x:288,y:184},{x:288,y:188},{x:288,y:192},{x:288,y:196},
    {x:288,y:200},{x:288,y:204},{x:288,y:208},{x:288,y:212},{x:288,y:216},{x:292,y:100},{x:292,y:104},{x:292,y:108},
    {x:292,y:112},{x:292,y:116},{x:292,y:120},{x:292,y:124},{x:292,y:128},{x:292,y:132},{x:292,y:136},{x:292,y:140},
    {x:292,y:144},{x:292,y:148},{x:292,y:152},{x:292,y:156},{x:292,y:160},{x:292,y:164},{x:292,y:168},{x:292,y:172},
    {x:292,y:176},{x:292,y:180},{x:292,y:184},{x:292,y:188},{x:292,y:192},{x:292,y:196},{x:292,y:200},{x:292,y:204},
    {x:292,y:208},{x:292,y:212},{x:292,y:216},{x:296,y:100},{x:296,y:104},{x:296,y:108},{x:296,y:112},{x:296,y:116},
    {x:296,y:120},{x:296,y:124},{x:296,y:128},{x:296,y:132},{x:296,y:136},{x:296,y:140},{x:296,y:144},{x:296,y:148},
    {x:296,y:152},{x:296,y:156},{x:296,y:160},{x:296,y:164},{x:296,y:168},{x:296,y:172},{x:296,y:176},{x:296,y:180},
    {x:296,y:184},{x:296,y:188},{x:296,y:192},{x:296,y:196},{x:296,y:200},{x:296,y:204},{x:296,y:208},{x:296,y:212},
    {x:300,y:100},{x:300,y:104},{x:300,y:108},{x:300,y:112},{x:300,y:116},{x:300,y:120},{x:300,y:124},{x:300,y:128},
    {x:300,y:132},{x:300,y:136},{x:300,y:140},{x:300,y:144},{x:300,y:148},{x:300,y:152},{x:300,y:156},{x:300,y:160},
    {x:300,y:164},{x:300,y:168},{x:300,y:172},{x:300,y:176},{x:300,y:180},{x:300,y:184},{x:300,y:188},{x:300,y:192},
    {x:300,y:196},{x:300,y:200},{x:300,y:204},{x:304,y:96},{x:304,y:100},{x:304,y:104},{x:304,y:108},{x:304,y:112},
    {x:304,y:116},{x:304,y:120},{x:304,y:124},{x:304,y:128},{x:304,y:132},{x:304,y:136},{x:304,y:140},{x:304,y:144},
    {x:304,y:148},{x:304,y:152},{x:304,y:156},{x:304,y:160},{x:304,y:164},{x:304,y:168},{x:304,y:172},{x:304,y:176},
    {x:304,y:180},{x:304,y:184},{x:304,y:188},{x:304,y:192},{x:304,y:196},{x:304,y:200},{x:308,y:100},{x:308,y:104},
    {x:308,y:108},{x:308,y:112},{x:308,y:116},{x:308,y:120},{x:308,y:124},{x:308,y:128},{x:308,y:132},{x:308,y:136},
    {x:308,y:140},{x:308,y:144},{x:308,y:148},{x:308,y:152},{x:308,y:156},{x:308,y:160},{x:308,y:164},{x:308,y:168},
    {x:308,y:172},{x:308,y:176},{x:308,y:180},{x:308,y:184},{x:312,y:100},{x:312,y:104},{x:312,y:108},{x:312,y:112},
    {x:312,y:116},{x:312,y:120},{x:312,y:124},{x:312,y:128},{x:312,y:132},{x:312,y:136},{x:312,y:140},{x:312,y:144},
    {x:312,y:148},{x:312,y:152},{x:312,y:156},{x:312,y:160},{x:312,y:164},{x:312,y:168},{x:312,y:172},{x:312,y:176},
    {x:316,y:104},{x:316,y:108},{x:316,y:112},{x:316,y:116},{x:316,y:120},{x:316,y:124},{x:316,y:128},{x:316,y:132},
    {x:316,y:136},{x:316,y:140},{x:316,y:144},{x:316,y:148},{x:316,y:152},{x:316,y:156},{x:316,y:160},{x:316,y:164},
    {x:320,y:104},{x:320,y:108},{x:320,y:112},{x:320,y:116},{x:320,y:120},{x:320,y:124},{x:320,y:128},{x:320,y:132},
    {x:320,y:136},{x:320,y:140},{x:320,y:144},{x:320,y:148},{x:320,y:152},{x:320,y:156},{x:320,y:160},{x:324,y:112},
    {x:324,y:116},{x:324,y:120},{x:324,y:124},{x:324,y:128},{x:324,y:132},{x:324,y:136},{x:324,y:140},{x:324,y:144},
    {x:324,y:148},{x:328,y:120},{x:328,y:124},{x:328,y:128},{x:328,y:132},{x:328,y:136}
  ],
  _abstract_8: [
    {x:216,y:144},{x:216,y:148},{x:216,y:152},{x:220,y:136},{x:220,y:140},{x:220,y:144},{x:220,y:148},{x:220,y:152},
    {x:224,y:128},{x:224,y:132},{x:224,y:136},{x:224,y:140},{x:224,y:144},{x:224,y:148},{x:224,y:152},{x:228,y:124},
    {x:228,y:128},{x:228,y:132},{x:228,y:136},{x:228,y:140},{x:228,y:144},{x:228,y:148},{x:228,y:152},{x:232,y:116},
    {x:232,y:120},{x:232,y:124},{x:232,y:128},{x:232,y:132},{x:232,y:136},{x:232,y:140},{x:232,y:144},{x:232,y:148},
    {x:232,y:152},{x:236,y:112},{x:236,y:116},{x:236,y:120},{x:236,y:124},{x:236,y:128},{x:236,y:132},{x:236,y:136},
    {x:236,y:140},{x:236,y:144},{x:236,y:148},{x:236,y:152},{x:240,y:108},{x:240,y:112},{x:240,y:116},{x:240,y:120},
    {x:240,y:124},{x:240,y:128},{x:240,y:132},{x:240,y:136},{x:240,y:140},{x:240,y:144},{x:240,y:148},{x:240,y:152},
    {x:240,y:156},{x:240,y:160},{x:240,y:164},{x:240,y:168},{x:240,y:172},{x:240,y:176},{x:240,y:180},{x:240,y:184},
    {x:240,y:188},{x:240,y:192},{x:240,y:196},{x:240,y:200},{x:240,y:204},{x:240,y:208},{x:240,y:212},{x:244,y:104},
    {x:244,y:108},{x:244,y:112},{x:244,y:116},{x:244,y:120},{x:244,y:124},{x:244,y:128},{x:244,y:132},{x:244,y:136},
    {x:244,y:140},{x:244,y:144},{x:244,y:148},{x:244,y:152},{x:244,y:156},{x:244,y:160},{x:244,y:164},{x:244,y:168},
    {x:244,y:172},{x:244,y:176},{x:244,y:180},{x:244,y:184},{x:244,y:188},{x:244,y:192},{x:244,y:196},{x:244,y:200},
    {x:244,y:204},{x:244,y:208},{x:244,y:212},{x:244,y:216},{x:244,y:220},{x:248,y:100},{x:248,y:104},{x:248,y:108},
    {x:248,y:112},{x:248,y:116},{x:248,y:120},{x:248,y:124},{x:248,y:128},{x:248,y:132},{x:248,y:136},{x:248,y:140},
    {x:248,y:144},{x:248,y:148},{x:248,y:152},{x:248,y:156},{x:248,y:160},{x:248,y:164},{x:248,y:168},{x:248,y:172},
    {x:248,y:176},{x:248,y:180},{x:248,y:184},{x:248,y:188},{x:248,y:192},{x:248,y:196},{x:248,y:200},{x:248,y:204},
    {x:248,y:208},{x:248,y:212},{x:248,y:216},{x:248,y:220},{x:248,y:224},{x:248,y:228},{x:252,y:96},{x:252,y:100},
    {x:252,y:104},{x:252,y:108},{x:252,y:112},{x:252,y:116},{x:252,y:120},{x:252,y:124},{x:252,y:128},{x:252,y:132},
    {x:252,y:136},{x:252,y:140},{x:252,y:144},{x:252,y:148},{x:252,y:152},{x:252,y:156},{x:252,y:160},{x:252,y:164},
    {x:252,y:168},{x:252,y:172},{x:252,y:176},{x:252,y:180},{x:252,y:184},{x:252,y:188},{x:252,y:192},{x:252,y:196},
    {x:252,y:200},{x:252,y:204},{x:252,y:208},{x:252,y:212},{x:252,y:216},{x:252,y:220},{x:252,y:224},{x:252,y:228},
    {x:252,y:232},{x:256,y:96},{x:256,y:100},{x:256,y:104},{x:256,y:108},{x:256,y:112},{x:256,y:116},{x:256,y:120},
    {x:256,y:124},{x:256,y:128},{x:256,y:132},{x:256,y:136},{x:256,y:140},{x:256,y:144},{x:256,y:148},{x:256,y:152},
    {x:256,y:156},{x:256,y:160},{x:256,y:164},{x:256,y:168},{x:256,y:172},{x:256,y:176},{x:256,y:180},{x:256,y:184},
    {x:256,y:188},{x:256,y:192},{x:256,y:196},{x:256,y:200},{x:256,y:204},{x:256,y:208},{x:256,y:212},{x:256,y:216},
    {x:256,y:220},{x:256,y:224},{x:256,y:228},{x:256,y:232},{x:256,y:236},{x:260,y:92},{x:260,y:96},{x:260,y:100},
    {x:260,y:104},{x:260,y:108},{x:260,y:112},{x:260,y:116},{x:260,y:120},{x:260,y:124},{x:260,y:128},{x:260,y:132},
    {x:260,y:136},{x:260,y:140},{x:260,y:144},{x:260,y:148},{x:260,y:152},{x:260,y:156},{x:260,y:160},{x:260,y:164},
    {x:260,y:168},{x:260,y:172},{x:260,y:176},{x:260,y:180},{x:260,y:184},{x:260,y:188},{x:260,y:192},{x:260,y:196},
    {x:260,y:200},{x:260,y:204},{x:260,y:208},{x:260,y:212},{x:260,y:216},{x:260,y:220},{x:260,y:224},{x:260,y:228},
    {x:260,y:232},{x:260,y:236},{x:264,y:88},{x:264,y:92},{x:264,y:96},{x:264,y:100},{x:264,y:104},{x:264,y:108},
    {x:264,y:112},{x:264,y:116},{x:264,y:120},{x:264,y:124},{x:264,y:128},{x:264,y:132},{x:264,y:136},{x:264,y:140},
    {x:264,y:144},{x:264,y:148},{x:264,y:152},{x:264,y:156},{x:264,y:160},{x:264,y:164},{x:264,y:168},{x:264,y:172},
    {x:264,y:176},{x:264,y:180},{x:264,y:184},{x:264,y:188},{x:264,y:192},{x:264,y:196},{x:264,y:200},{x:264,y:204},
    {x:264,y:208},{x:264,y:212},{x:264,y:216},{x:264,y:220},{x:264,y:224},{x:264,y:228},{x:264,y:232},{x:264,y:236},
    {x:264,y:240},{x:268,y:88},{x:268,y:92},{x:268,y:96},{x:268,y:100},{x:268,y:104},{x:268,y:108},{x:268,y:112},
    {x:268,y:116},{x:268,y:120},{x:268,y:124},{x:268,y:128},{x:268,y:132},{x:268,y:136},{x:268,y:140},{x:268,y:144},
    {x:268,y:148},{x:268,y:152},{x:268,y:156},{x:268,y:160},{x:268,y:164},{x:268,y:168},{x:268,y:172},{x:268,y:176},
    {x:268,y:180},{x:268,y:184},{x:268,y:188},{x:268,y:192},{x:268,y:196},{x:268,y:200},{x:268,y:204},{x:268,y:208},
    {x:268,y:212},{x:268,y:216},{x:268,y:220},{x:268,y:224},{x:268,y:228},{x:268,y:232},{x:268,y:236},{x:268,y:240},
    {x:272,y:88},{x:272,y:92},{x:272,y:96},{x:272,y:100},{x:272,y:104},{x:272,y:108},{x:272,y:112},{x:272,y:116},
    {x:272,y:120},{x:272,y:124},{x:272,y:128},{x:272,y:132},{x:272,y:136},{x:272,y:140},{x:272,y:144},{x:272,y:148},
    {x:272,y:152},{x:272,y:156},{x:272,y:160},{x:272,y:164},{x:272,y:168},{x:272,y:172},{x:272,y:176},{x:272,y:180},
    {x:272,y:184},{x:272,y:188},{x:272,y:192},{x:272,y:196},{x:272,y:200},{x:272,y:204},{x:272,y:208},{x:272,y:212},
    {x:272,y:216},{x:272,y:220},{x:272,y:224},{x:272,y:228},{x:272,y:232},{x:272,y:236},{x:272,y:240},{x:276,y:88},
    {x:276,y:92},{x:276,y:96},{x:276,y:100},{x:276,y:104},{x:276,y:108},{x:276,y:112},{x:276,y:116},{x:276,y:120},
    {x:276,y:124},{x:276,y:128},{x:276,y:132},{x:276,y:136},{x:276,y:140},{x:276,y:144},{x:276,y:148},{x:276,y:152},
    {x:276,y:156},{x:276,y:160},{x:276,y:164},{x:276,y:168},{x:276,y:172},{x:276,y:176},{x:276,y:180},{x:276,y:184},
    {x:276,y:188},{x:276,y:192},{x:276,y:196},{x:276,y:200},{x:276,y:204},{x:276,y:208},{x:276,y:212},{x:276,y:216},
    {x:276,y:220},{x:276,y:224},{x:276,y:228},{x:276,y:232},{x:276,y:236},{x:276,y:240},{x:280,y:88},{x:280,y:92},
    {x:280,y:96},{x:280,y:100},{x:280,y:104},{x:280,y:108},{x:280,y:112},{x:280,y:116},{x:280,y:120},{x:280,y:124},
    {x:280,y:128},{x:280,y:132},{x:280,y:136},{x:280,y:140},{x:280,y:144},{x:280,y:148},{x:280,y:152},{x:280,y:156},
    {x:280,y:160},{x:280,y:164},{x:280,y:168},{x:280,y:172},{x:280,y:176},{x:280,y:180},{x:280,y:184},{x:280,y:188},
    {x:280,y:192},{x:280,y:196},{x:280,y:200},{x:280,y:204},{x:280,y:208},{x:280,y:212},{x:280,y:216},{x:280,y:220},
    {x:280,y:224},{x:280,y:228},{x:280,y:232},{x:280,y:236},{x:280,y:240},{x:284,y:88},{x:284,y:92},{x:284,y:96},
    {x:284,y:100},{x:284,y:104},{x:284,y:108},{x:284,y:112},{x:284,y:116},{x:284,y:120},{x:284,y:124},{x:284,y:128},
    {x:284,y:132},{x:284,y:136},{x:284,y:140},{x:284,y:144},{x:284,y:148},{x:284,y:152},{x:284,y:156},{x:284,y:160},
    {x:284,y:164},{x:284,y:168},{x:284,y:172},{x:284,y:176},{x:284,y:180},{x:284,y:184},{x:284,y:188},{x:284,y:192},
    {x:284,y:196},{x:284,y:200},{x:284,y:204},{x:284,y:208},{x:284,y:212},{x:284,y:216},{x:284,y:220},{x:284,y:224},
    {x:284,y:228},{x:284,y:232},{x:284,y:236},{x:288,y:92},{x:288,y:96},{x:288,y:100},{x:288,y:104},{x:288,y:108},
    {x:288,y:112},{x:288,y:116},{x:288,y:120},{x:288,y:124},{x:288,y:128},{x:288,y:132},{x:288,y:136},{x:288,y:140},
    {x:288,y:144},{x:288,y:148},{x:288,y:152},{x:288,y:156},{x:288,y:160},{x:288,y:164},{x:288,y:168},{x:288,y:172},
    {x:288,y:176},{x:288,y:180},{x:288,y:184},{x:288,y:188},{x:288,y:192},{x:288,y:196},{x:288,y:200},{x:288,y:204},
    {x:288,y:208},{x:288,y:212},{x:288,y:216},{x:288,y:220},{x:288,y:224},{x:288,y:228},{x:288,y:232},{x:292,y:96},
    {x:292,y:100},{x:292,y:104},{x:292,y:108},{x:292,y:112},{x:292,y:116},{x:292,y:120},{x:292,y:124},{x:292,y:128},
    {x:292,y:132},{x:292,y:136},{x:292,y:140},{x:292,y:144},{x:292,y:148},{x:292,y:152},{x:292,y:156},{x:292,y:160},
    {x:292,y:164},{x:292,y:168},{x:292,y:172},{x:292,y:176},{x:292,y:180},{x:292,y:184},{x:292,y:188},{x:292,y:192},
    {x:292,y:196},{x:292,y:200},{x:292,y:204},{x:292,y:208},{x:292,y:212},{x:292,y:216},{x:292,y:220},{x:292,y:224},
    {x:292,y:228},{x:296,y:96},{x:296,y:100},{x:296,y:104},{x:296,y:108},{x:296,y:112},{x:296,y:116},{x:296,y:120},
    {x:296,y:124},{x:296,y:128},{x:296,y:132},{x:296,y:136},{x:296,y:140},{x:296,y:144},{x:296,y:148},{x:296,y:152},
    {x:296,y:156},{x:296,y:160},{x:296,y:164},{x:296,y:168},{x:296,y:172},{x:296,y:176},{x:296,y:180},{x:296,y:184},
    {x:296,y:188},{x:296,y:192},{x:296,y:196},{x:296,y:200},{x:296,y:204},{x:296,y:208},{x:296,y:212},{x:296,y:216},
    {x:296,y:220},{x:296,y:224},{x:300,y:96},{x:300,y:100},{x:300,y:104},{x:300,y:108},{x:300,y:112},{x:300,y:116},
    {x:300,y:120},{x:300,y:124},{x:300,y:128},{x:300,y:132},{x:300,y:136},{x:300,y:140},{x:300,y:144},{x:300,y:148},
    {x:300,y:152},{x:300,y:156},{x:300,y:160},{x:300,y:164},{x:300,y:168},{x:300,y:172},{x:300,y:176},{x:300,y:180},
    {x:300,y:184},{x:300,y:188},{x:300,y:192},{x:300,y:196},{x:300,y:200},{x:300,y:204},{x:300,y:208},{x:300,y:212},
    {x:300,y:216},{x:300,y:220},{x:304,y:100},{x:304,y:104},{x:304,y:108},{x:304,y:112},{x:304,y:116},{x:304,y:120},
    {x:304,y:124},{x:304,y:128},{x:304,y:132},{x:304,y:136},{x:304,y:140},{x:304,y:144},{x:304,y:148},{x:304,y:152},
    {x:304,y:156},{x:304,y:160},{x:304,y:164},{x:304,y:168},{x:304,y:172},{x:304,y:176},{x:304,y:180},{x:304,y:184},
    {x:304,y:188},{x:304,y:192},{x:304,y:196},{x:304,y:200},{x:304,y:204},{x:304,y:208},{x:304,y:212},{x:304,y:216},
    {x:308,y:104},{x:308,y:108},{x:308,y:112},{x:308,y:116},{x:308,y:120},{x:308,y:124},{x:308,y:128},{x:308,y:132},
    {x:308,y:136},{x:308,y:140},{x:308,y:144},{x:308,y:148},{x:308,y:152},{x:308,y:156},{x:308,y:160},{x:308,y:164},
    {x:308,y:168},{x:308,y:172},{x:308,y:176},{x:308,y:180},{x:308,y:184},{x:308,y:188},{x:308,y:192},{x:308,y:196},
    {x:308,y:200},{x:308,y:204},{x:308,y:208},{x:312,y:108},{x:312,y:112},{x:312,y:116},{x:312,y:120},{x:312,y:124},
    {x:312,y:128},{x:312,y:132},{x:312,y:136},{x:312,y:140},{x:312,y:144},{x:312,y:148},{x:312,y:152},{x:312,y:156},
    {x:312,y:160},{x:312,y:164},{x:312,y:168},{x:312,y:172},{x:312,y:176},{x:312,y:180},{x:312,y:184},{x:312,y:188},
    {x:312,y:192},{x:312,y:196},{x:312,y:200},{x:312,y:204},{x:312,y:208},{x:316,y:112},{x:316,y:116},{x:316,y:120},
    {x:316,y:124},{x:316,y:128},{x:316,y:132},{x:316,y:136},{x:316,y:140},{x:316,y:144},{x:316,y:148},{x:316,y:152},
    {x:316,y:156},{x:316,y:160},{x:316,y:164},{x:316,y:168},{x:316,y:172},{x:316,y:176},{x:316,y:180},{x:316,y:184},
    {x:316,y:188},{x:316,y:192},{x:316,y:196},{x:316,y:200},{x:320,y:112},{x:320,y:116},{x:320,y:120},{x:320,y:124},
    {x:320,y:128},{x:320,y:132},{x:320,y:136},{x:320,y:140},{x:320,y:144},{x:320,y:148},{x:320,y:152},{x:320,y:156},
    {x:320,y:160},{x:320,y:164},{x:320,y:168},{x:320,y:172},{x:320,y:176},{x:320,y:180},{x:320,y:184},{x:320,y:188},
    {x:320,y:192},{x:320,y:196},{x:324,y:120},{x:324,y:124},{x:324,y:128},{x:324,y:132},{x:324,y:136},{x:324,y:140},
    {x:324,y:144},{x:324,y:148},{x:324,y:152},{x:324,y:156},{x:324,y:160},{x:324,y:164},{x:324,y:168},{x:324,y:172},
    {x:324,y:176},{x:324,y:180},{x:324,y:184},{x:324,y:188},{x:328,y:120},{x:328,y:124},{x:328,y:128},{x:328,y:132},
    {x:328,y:136},{x:328,y:140},{x:328,y:144},{x:328,y:148},{x:328,y:152},{x:328,y:156},{x:328,y:160},{x:328,y:164},
    {x:328,y:168},{x:328,y:172},{x:328,y:176},{x:328,y:180},{x:328,y:184},{x:332,y:132},{x:332,y:136},{x:332,y:140},
    {x:332,y:144},{x:332,y:148},{x:332,y:152},{x:332,y:156},{x:332,y:160},{x:332,y:164},{x:332,y:168},{x:332,y:172},
    {x:332,y:176},{x:336,y:136},{x:336,y:140},{x:336,y:144},{x:336,y:148},{x:336,y:152},{x:336,y:156},{x:336,y:160},
    {x:336,y:164},{x:336,y:168}
  ],
  _abstract_9: [
    {x:232,y:116},{x:232,y:120},{x:232,y:124},{x:232,y:128},{x:232,y:132},{x:232,y:136},{x:232,y:140},{x:232,y:144},
    {x:236,y:112},{x:236,y:116},{x:236,y:120},{x:236,y:124},{x:236,y:128},{x:236,y:132},{x:236,y:136},{x:236,y:140},
    {x:236,y:144},{x:236,y:148},{x:240,y:108},{x:240,y:112},{x:240,y:116},{x:240,y:120},{x:240,y:124},{x:240,y:128},
    {x:240,y:132},{x:240,y:136},{x:240,y:140},{x:240,y:144},{x:240,y:148},{x:240,y:152},{x:240,y:156},{x:240,y:160},
    {x:240,y:164},{x:240,y:168},{x:240,y:172},{x:240,y:176},{x:240,y:180},{x:244,y:108},{x:244,y:112},{x:244,y:116},
    {x:244,y:120},{x:244,y:124},{x:244,y:128},{x:244,y:132},{x:244,y:136},{x:244,y:140},{x:244,y:144},{x:244,y:148},
    {x:244,y:152},{x:244,y:156},{x:244,y:160},{x:244,y:164},{x:244,y:168},{x:244,y:172},{x:244,y:176},{x:244,y:180},
    {x:244,y:184},{x:248,y:108},{x:248,y:112},{x:248,y:116},{x:248,y:120},{x:248,y:124},{x:248,y:128},{x:248,y:132},
    {x:248,y:136},{x:248,y:140},{x:248,y:144},{x:248,y:148},{x:248,y:152},{x:248,y:156},{x:248,y:160},{x:248,y:164},
    {x:248,y:168},{x:248,y:172},{x:248,y:176},{x:248,y:180},{x:248,y:184},{x:248,y:188},{x:248,y:192},{x:252,y:108},
    {x:252,y:112},{x:252,y:116},{x:252,y:120},{x:252,y:124},{x:252,y:128},{x:252,y:132},{x:252,y:136},{x:252,y:140},
    {x:252,y:144},{x:252,y:148},{x:252,y:152},{x:252,y:156},{x:252,y:160},{x:252,y:164},{x:252,y:168},{x:252,y:172},
    {x:252,y:176},{x:252,y:180},{x:252,y:184},{x:252,y:188},{x:252,y:192},{x:256,y:108},{x:256,y:112},{x:256,y:116},
    {x:256,y:120},{x:256,y:124},{x:256,y:128},{x:256,y:132},{x:256,y:136},{x:256,y:140},{x:256,y:144},{x:256,y:148},
    {x:256,y:152},{x:256,y:156},{x:256,y:160},{x:256,y:164},{x:256,y:168},{x:256,y:172},{x:256,y:176},{x:256,y:180},
    {x:256,y:184},{x:256,y:188},{x:256,y:192},{x:260,y:108},{x:260,y:112},{x:260,y:116},{x:260,y:120},{x:260,y:124},
    {x:260,y:128},{x:260,y:132},{x:260,y:136},{x:260,y:140},{x:260,y:144},{x:260,y:148},{x:260,y:152},{x:260,y:156},
    {x:260,y:160},{x:260,y:164},{x:260,y:168},{x:260,y:172},{x:260,y:176},{x:260,y:180},{x:260,y:184},{x:260,y:188},
    {x:260,y:192},{x:264,y:108},{x:264,y:112},{x:264,y:116},{x:264,y:120},{x:264,y:124},{x:264,y:128},{x:264,y:132},
    {x:264,y:136},{x:264,y:140},{x:264,y:144},{x:264,y:148},{x:264,y:152},{x:264,y:156},{x:264,y:160},{x:264,y:164},
    {x:264,y:168},{x:264,y:172},{x:264,y:176},{x:264,y:180},{x:264,y:184},{x:264,y:188},{x:264,y:192},{x:268,y:112},
    {x:268,y:116},{x:268,y:120},{x:268,y:124},{x:268,y:128},{x:268,y:132},{x:268,y:136},{x:268,y:140},{x:268,y:144},
    {x:268,y:148},{x:268,y:152},{x:268,y:156},{x:268,y:160},{x:268,y:164},{x:268,y:168},{x:268,y:172},{x:268,y:176},
    {x:268,y:180},{x:268,y:184},{x:268,y:188},{x:268,y:192},{x:272,y:112},{x:272,y:116},{x:272,y:120},{x:272,y:124},
    {x:272,y:128},{x:272,y:132},{x:272,y:136},{x:272,y:140},{x:272,y:144},{x:272,y:148},{x:272,y:152},{x:272,y:156},
    {x:272,y:160},{x:272,y:164},{x:272,y:168},{x:272,y:172},{x:272,y:176},{x:272,y:180},{x:272,y:184},{x:272,y:188},
    {x:272,y:192},{x:276,y:112},{x:276,y:116},{x:276,y:120},{x:276,y:124},{x:276,y:128},{x:276,y:132},{x:276,y:136},
    {x:276,y:140},{x:276,y:144},{x:276,y:148},{x:276,y:152},{x:276,y:156},{x:276,y:160},{x:276,y:164},{x:276,y:168},
    {x:276,y:172},{x:276,y:176},{x:276,y:180},{x:276,y:184},{x:276,y:188},{x:276,y:192},{x:280,y:108},{x:280,y:112},
    {x:280,y:116},{x:280,y:120},{x:280,y:124},{x:280,y:128},{x:280,y:132},{x:280,y:136},{x:280,y:140},{x:280,y:144},
    {x:280,y:148},{x:280,y:152},{x:280,y:156},{x:280,y:160},{x:280,y:164},{x:280,y:168},{x:280,y:172},{x:280,y:176},
    {x:280,y:180},{x:280,y:184},{x:280,y:188},{x:284,y:104},{x:284,y:108},{x:284,y:112},{x:284,y:116},{x:284,y:120},
    {x:284,y:124},{x:284,y:128},{x:284,y:132},{x:284,y:136},{x:284,y:140},{x:284,y:144},{x:284,y:148},{x:284,y:152},
    {x:284,y:156},{x:284,y:160},{x:284,y:164},{x:284,y:168},{x:284,y:172},{x:284,y:176},{x:284,y:180},{x:284,y:184},
    {x:284,y:188},{x:284,y:192},{x:288,y:96},{x:288,y:100},{x:288,y:104},{x:288,y:108},{x:288,y:112},{x:288,y:116},
    {x:288,y:120},{x:288,y:124},{x:288,y:128},{x:288,y:132},{x:288,y:136},{x:288,y:140},{x:288,y:144},{x:288,y:148},
    {x:288,y:152},{x:288,y:156},{x:288,y:160},{x:288,y:164},{x:288,y:168},{x:288,y:172},{x:288,y:176},{x:288,y:180},
    {x:288,y:184},{x:288,y:188},{x:288,y:192},{x:288,y:196},{x:292,y:96},{x:292,y:100},{x:292,y:104},{x:292,y:108},
    {x:292,y:112},{x:292,y:116},{x:292,y:120},{x:292,y:124},{x:292,y:128},{x:292,y:132},{x:292,y:136},{x:292,y:140},
    {x:292,y:144},{x:292,y:148},{x:292,y:152},{x:292,y:156},{x:292,y:160},{x:292,y:164},{x:292,y:168},{x:292,y:172},
    {x:292,y:176},{x:292,y:180},{x:292,y:184},{x:292,y:188},{x:292,y:192},{x:292,y:196},{x:296,y:88},{x:296,y:92},
    {x:296,y:96},{x:296,y:100},{x:296,y:104},{x:296,y:108},{x:296,y:112},{x:296,y:116},{x:296,y:120},{x:296,y:124},
    {x:296,y:128},{x:296,y:132},{x:296,y:136},{x:296,y:140},{x:296,y:144},{x:296,y:148},{x:296,y:152},{x:296,y:156},
    {x:296,y:160},{x:296,y:164},{x:296,y:168},{x:296,y:172},{x:296,y:176},{x:296,y:180},{x:296,y:184},{x:296,y:188},
    {x:296,y:192},{x:296,y:196},{x:296,y:200},{x:300,y:88},{x:300,y:92},{x:300,y:96},{x:300,y:100},{x:300,y:104},
    {x:300,y:108},{x:300,y:112},{x:300,y:116},{x:300,y:120},{x:300,y:124},{x:300,y:128},{x:300,y:132},{x:300,y:136},
    {x:300,y:140},{x:300,y:144},{x:300,y:148},{x:300,y:152},{x:300,y:156},{x:300,y:160},{x:300,y:164},{x:300,y:168},
    {x:300,y:172},{x:300,y:176},{x:300,y:180},{x:300,y:184},{x:300,y:188},{x:300,y:192},{x:300,y:196},{x:300,y:200},
    {x:304,y:84},{x:304,y:88},{x:304,y:92},{x:304,y:96},{x:304,y:100},{x:304,y:104},{x:304,y:108},{x:304,y:112},
    {x:304,y:116},{x:304,y:120},{x:304,y:124},{x:304,y:128},{x:304,y:132},{x:304,y:136},{x:304,y:140},{x:304,y:144},
    {x:304,y:148},{x:304,y:152},{x:304,y:156},{x:304,y:160},{x:304,y:164},{x:304,y:168},{x:304,y:172},{x:304,y:176},
    {x:304,y:180},{x:304,y:184},{x:304,y:188},{x:304,y:192},{x:304,y:196},{x:304,y:200},{x:304,y:204},{x:308,y:84},
    {x:308,y:88},{x:308,y:92},{x:308,y:96},{x:308,y:100},{x:308,y:104},{x:308,y:108},{x:308,y:112},{x:308,y:116},
    {x:308,y:120},{x:308,y:124},{x:308,y:128},{x:308,y:132},{x:308,y:136},{x:308,y:140},{x:308,y:144},{x:308,y:148},
    {x:308,y:156},{x:308,y:160},{x:308,y:164},{x:308,y:168},{x:308,y:172},{x:308,y:176},{x:308,y:180},{x:308,y:184},
    {x:308,y:188},{x:308,y:192},{x:308,y:196},{x:308,y:200},{x:308,y:204},{x:312,y:84},{x:312,y:88},{x:312,y:92},
    {x:312,y:96},{x:312,y:100},{x:312,y:104},{x:312,y:108},{x:312,y:112},{x:312,y:116},{x:312,y:120},{x:312,y:124},
    {x:312,y:128},{x:312,y:132},{x:312,y:136},{x:312,y:140},{x:312,y:144},{x:312,y:160},{x:312,y:164},{x:312,y:168},
    {x:312,y:172},{x:312,y:176},{x:312,y:180},{x:312,y:184},{x:312,y:188},{x:312,y:192},{x:312,y:196},{x:312,y:200},
    {x:312,y:204},{x:316,y:84},{x:316,y:88},{x:316,y:92},{x:316,y:96},{x:316,y:100},{x:316,y:104},{x:316,y:108},
    {x:316,y:112},{x:316,y:116},{x:316,y:120},{x:316,y:124},{x:316,y:128},{x:316,y:132},{x:316,y:136},{x:316,y:168},
    {x:316,y:172},{x:316,y:176},{x:316,y:180},{x:316,y:184},{x:316,y:188},{x:316,y:192},{x:316,y:196},{x:316,y:200},
    {x:320,y:84},{x:320,y:88},{x:320,y:92},{x:320,y:96},{x:320,y:100},{x:320,y:104},{x:320,y:108},{x:320,y:112},
    {x:320,y:116},{x:320,y:120},{x:320,y:124},{x:320,y:128},{x:320,y:132},{x:320,y:136},{x:320,y:176},{x:320,y:180},
    {x:320,y:184},{x:320,y:188},{x:320,y:192},{x:320,y:196},{x:320,y:200},{x:324,y:88},{x:324,y:92},{x:324,y:96},
    {x:324,y:100},{x:324,y:104},{x:324,y:108},{x:324,y:112},{x:324,y:116},{x:324,y:120},{x:324,y:124},{x:328,y:96},
    {x:328,y:100},{x:328,y:104},{x:328,y:108},{x:328,y:112},{x:328,y:116},{x:328,y:120}
  ],
  _abstract_10: [
    {x:220,y:120},{x:220,y:124},{x:220,y:128},{x:220,y:132},{x:220,y:136},{x:220,y:140},{x:220,y:144},{x:224,y:104},
    {x:224,y:108},{x:224,y:112},{x:224,y:116},{x:224,y:120},{x:224,y:124},{x:224,y:128},{x:224,y:132},{x:224,y:136},
    {x:224,y:140},{x:224,y:144},{x:224,y:148},{x:224,y:152},{x:228,y:104},{x:228,y:108},{x:228,y:112},{x:228,y:116},
    {x:228,y:120},{x:228,y:124},{x:228,y:128},{x:228,y:132},{x:228,y:136},{x:228,y:140},{x:228,y:144},{x:228,y:148},
    {x:228,y:152},{x:232,y:96},{x:232,y:100},{x:232,y:104},{x:232,y:108},{x:232,y:112},{x:232,y:116},{x:232,y:120},
    {x:232,y:124},{x:232,y:128},{x:232,y:132},{x:232,y:136},{x:232,y:140},{x:232,y:144},{x:232,y:148},{x:232,y:152},
    {x:232,y:160},{x:232,y:164},{x:232,y:168},{x:232,y:172},{x:232,y:176},{x:232,y:180},{x:232,y:184},{x:232,y:188},
    {x:232,y:192},{x:232,y:196},{x:232,y:200},{x:232,y:204},{x:232,y:208},{x:232,y:212},{x:236,y:92},{x:236,y:96},
    {x:236,y:100},{x:236,y:104},{x:236,y:108},{x:236,y:112},{x:236,y:116},{x:236,y:120},{x:236,y:124},{x:236,y:128},
    {x:236,y:132},{x:236,y:136},{x:236,y:140},{x:236,y:144},{x:236,y:148},{x:236,y:152},{x:236,y:156},{x:236,y:160},
    {x:236,y:164},{x:236,y:168},{x:236,y:172},{x:236,y:176},{x:236,y:180},{x:236,y:184},{x:236,y:188},{x:236,y:192},
    {x:236,y:196},{x:236,y:200},{x:236,y:204},{x:236,y:208},{x:236,y:212},{x:236,y:216},{x:240,y:88},{x:240,y:92},
    {x:240,y:96},{x:240,y:100},{x:240,y:104},{x:240,y:108},{x:240,y:112},{x:240,y:116},{x:240,y:120},{x:240,y:124},
    {x:240,y:128},{x:240,y:132},{x:240,y:136},{x:240,y:140},{x:240,y:144},{x:240,y:148},{x:240,y:152},{x:240,y:156},
    {x:240,y:160},{x:240,y:164},{x:240,y:168},{x:240,y:172},{x:240,y:176},{x:240,y:180},{x:240,y:184},{x:240,y:188},
    {x:240,y:192},{x:240,y:196},{x:240,y:200},{x:240,y:204},{x:240,y:208},{x:240,y:212},{x:240,y:216},{x:240,y:220},
    {x:240,y:224},{x:244,y:88},{x:244,y:92},{x:244,y:96},{x:244,y:100},{x:244,y:104},{x:244,y:108},{x:244,y:112},
    {x:244,y:116},{x:244,y:120},{x:244,y:124},{x:244,y:128},{x:244,y:132},{x:244,y:136},{x:244,y:140},{x:244,y:144},
    {x:244,y:148},{x:244,y:152},{x:244,y:156},{x:244,y:160},{x:244,y:164},{x:244,y:168},{x:244,y:172},{x:244,y:176},
    {x:244,y:180},{x:244,y:184},{x:244,y:188},{x:244,y:192},{x:244,y:196},{x:244,y:200},{x:244,y:204},{x:244,y:208},
    {x:244,y:212},{x:244,y:216},{x:244,y:220},{x:244,y:224},{x:244,y:228},{x:248,y:84},{x:248,y:88},{x:248,y:92},
    {x:248,y:96},{x:248,y:100},{x:248,y:104},{x:248,y:108},{x:248,y:112},{x:248,y:116},{x:248,y:120},{x:248,y:124},
    {x:248,y:128},{x:248,y:132},{x:248,y:136},{x:248,y:140},{x:248,y:144},{x:248,y:148},{x:248,y:152},{x:248,y:156},
    {x:248,y:160},{x:248,y:164},{x:248,y:168},{x:248,y:172},{x:248,y:176},{x:248,y:180},{x:248,y:184},{x:248,y:188},
    {x:248,y:192},{x:248,y:196},{x:248,y:200},{x:248,y:204},{x:248,y:208},{x:248,y:212},{x:248,y:216},{x:248,y:220},
    {x:248,y:224},{x:248,y:228},{x:248,y:232},{x:252,y:84},{x:252,y:88},{x:252,y:92},{x:252,y:96},{x:252,y:100},
    {x:252,y:104},{x:252,y:108},{x:252,y:112},{x:252,y:116},{x:252,y:120},{x:252,y:124},{x:252,y:128},{x:252,y:132},
    {x:252,y:136},{x:252,y:140},{x:252,y:144},{x:252,y:148},{x:252,y:152},{x:252,y:156},{x:252,y:160},{x:252,y:164},
    {x:252,y:168},{x:252,y:172},{x:252,y:176},{x:252,y:180},{x:252,y:184},{x:252,y:188},{x:252,y:192},{x:252,y:196},
    {x:252,y:200},{x:252,y:204},{x:252,y:208},{x:252,y:212},{x:252,y:216},{x:252,y:220},{x:252,y:224},{x:252,y:228},
    {x:252,y:232},{x:256,y:80},{x:256,y:84},{x:256,y:88},{x:256,y:92},{x:256,y:96},{x:256,y:100},{x:256,y:104},
    {x:256,y:108},{x:256,y:112},{x:256,y:116},{x:256,y:120},{x:256,y:124},{x:256,y:128},{x:256,y:132},{x:256,y:136},
    {x:256,y:140},{x:256,y:144},{x:256,y:148},{x:256,y:152},{x:256,y:156},{x:256,y:160},{x:256,y:164},{x:256,y:168},
    {x:256,y:172},{x:256,y:176},{x:256,y:180},{x:256,y:184},{x:256,y:188},{x:256,y:192},{x:256,y:196},{x:256,y:200},
    {x:256,y:204},{x:256,y:208},{x:256,y:212},{x:256,y:216},{x:256,y:220},{x:256,y:224},{x:256,y:228},{x:256,y:232},
    {x:260,y:80},{x:260,y:84},{x:260,y:88},{x:260,y:92},{x:260,y:96},{x:260,y:100},{x:260,y:104},{x:260,y:108},
    {x:260,y:112},{x:260,y:116},{x:260,y:120},{x:260,y:124},{x:260,y:128},{x:260,y:132},{x:260,y:136},{x:260,y:140},
    {x:260,y:144},{x:260,y:148},{x:260,y:152},{x:260,y:156},{x:260,y:160},{x:260,y:164},{x:260,y:168},{x:260,y:172},
    {x:260,y:176},{x:260,y:180},{x:260,y:184},{x:260,y:188},{x:260,y:192},{x:260,y:196},{x:260,y:200},{x:260,y:204},
    {x:260,y:208},{x:260,y:212},{x:260,y:216},{x:260,y:220},{x:260,y:224},{x:260,y:228},{x:260,y:232},{x:264,y:80},
    {x:264,y:84},{x:264,y:88},{x:264,y:92},{x:264,y:96},{x:264,y:100},{x:264,y:104},{x:264,y:108},{x:264,y:112},
    {x:264,y:116},{x:264,y:120},{x:264,y:124},{x:264,y:128},{x:264,y:132},{x:264,y:136},{x:264,y:140},{x:264,y:144},
    {x:264,y:148},{x:264,y:152},{x:264,y:156},{x:264,y:160},{x:264,y:164},{x:264,y:168},{x:264,y:172},{x:264,y:176},
    {x:264,y:180},{x:264,y:184},{x:264,y:188},{x:264,y:192},{x:264,y:196},{x:264,y:200},{x:264,y:204},{x:264,y:208},
    {x:264,y:212},{x:264,y:216},{x:264,y:220},{x:264,y:224},{x:264,y:228},{x:264,y:232},{x:264,y:236},{x:268,y:80},
    {x:268,y:84},{x:268,y:88},{x:268,y:92},{x:268,y:96},{x:268,y:100},{x:268,y:104},{x:268,y:108},{x:268,y:112},
    {x:268,y:116},{x:268,y:120},{x:268,y:124},{x:268,y:128},{x:268,y:132},{x:268,y:136},{x:268,y:140},{x:268,y:144},
    {x:268,y:148},{x:268,y:152},{x:268,y:156},{x:268,y:160},{x:268,y:164},{x:268,y:168},{x:268,y:172},{x:268,y:176},
    {x:268,y:180},{x:268,y:184},{x:268,y:188},{x:268,y:192},{x:268,y:196},{x:268,y:200},{x:268,y:204},{x:268,y:208},
    {x:268,y:212},{x:268,y:216},{x:268,y:220},{x:268,y:224},{x:268,y:228},{x:268,y:232},{x:272,y:80},{x:272,y:84},
    {x:272,y:88},{x:272,y:92},{x:272,y:96},{x:272,y:100},{x:272,y:104},{x:272,y:108},{x:272,y:112},{x:272,y:116},
    {x:272,y:120},{x:272,y:124},{x:272,y:128},{x:272,y:132},{x:272,y:136},{x:272,y:140},{x:272,y:144},{x:272,y:148},
    {x:272,y:152},{x:272,y:156},{x:272,y:160},{x:272,y:164},{x:272,y:168},{x:272,y:172},{x:272,y:176},{x:272,y:180},
    {x:272,y:184},{x:272,y:188},{x:272,y:192},{x:272,y:196},{x:272,y:200},{x:272,y:204},{x:272,y:208},{x:272,y:212},
    {x:272,y:216},{x:272,y:220},{x:272,y:224},{x:272,y:228},{x:272,y:232},{x:276,y:80},{x:276,y:84},{x:276,y:88},
    {x:276,y:92},{x:276,y:96},{x:276,y:100},{x:276,y:104},{x:276,y:108},{x:276,y:112},{x:276,y:116},{x:276,y:120},
    {x:276,y:124},{x:276,y:128},{x:276,y:132},{x:276,y:136},{x:276,y:140},{x:276,y:144},{x:276,y:148},{x:276,y:152},
    {x:276,y:156},{x:276,y:160},{x:276,y:164},{x:276,y:168},{x:276,y:172},{x:276,y:176},{x:276,y:180},{x:276,y:184},
    {x:276,y:188},{x:276,y:192},{x:276,y:196},{x:276,y:200},{x:276,y:204},{x:276,y:208},{x:276,y:212},{x:276,y:216},
    {x:276,y:220},{x:276,y:224},{x:276,y:228},{x:276,y:232},{x:280,y:80},{x:280,y:84},{x:280,y:88},{x:280,y:92},
    {x:280,y:96},{x:280,y:100},{x:280,y:104},{x:280,y:108},{x:280,y:112},{x:280,y:116},{x:280,y:120},{x:280,y:124},
    {x:280,y:128},{x:280,y:132},{x:280,y:136},{x:280,y:140},{x:280,y:144},{x:280,y:148},{x:280,y:152},{x:280,y:156},
    {x:280,y:160},{x:280,y:164},{x:280,y:168},{x:280,y:172},{x:280,y:176},{x:280,y:180},{x:280,y:184},{x:280,y:188},
    {x:280,y:192},{x:280,y:196},{x:280,y:200},{x:280,y:204},{x:280,y:208},{x:280,y:212},{x:280,y:216},{x:280,y:220},
    {x:280,y:224},{x:280,y:228},{x:280,y:232},{x:284,y:84},{x:284,y:88},{x:284,y:92},{x:284,y:96},{x:284,y:100},
    {x:284,y:104},{x:284,y:108},{x:284,y:112},{x:284,y:116},{x:284,y:120},{x:284,y:124},{x:284,y:128},{x:284,y:132},
    {x:284,y:136},{x:284,y:140},{x:284,y:144},{x:284,y:148},{x:284,y:152},{x:284,y:156},{x:284,y:160},{x:284,y:164},
    {x:284,y:168},{x:284,y:172},{x:284,y:176},{x:284,y:180},{x:284,y:184},{x:284,y:188},{x:284,y:192},{x:284,y:196},
    {x:284,y:200},{x:284,y:204},{x:284,y:208},{x:284,y:212},{x:284,y:216},{x:284,y:220},{x:284,y:224},{x:288,y:88},
    {x:288,y:92},{x:288,y:96},{x:288,y:100},{x:288,y:104},{x:288,y:108},{x:288,y:112},{x:288,y:116},{x:288,y:120},
    {x:288,y:124},{x:288,y:128},{x:288,y:132},{x:288,y:136},{x:288,y:140},{x:288,y:144},{x:288,y:148},{x:288,y:152},
    {x:288,y:156},{x:288,y:160},{x:288,y:164},{x:288,y:168},{x:288,y:172},{x:288,y:176},{x:288,y:180},{x:288,y:184},
    {x:288,y:188},{x:288,y:192},{x:288,y:196},{x:288,y:200},{x:288,y:204},{x:288,y:208},{x:288,y:212},{x:288,y:216},
    {x:288,y:220},{x:288,y:224},{x:292,y:88},{x:292,y:92},{x:292,y:96},{x:292,y:100},{x:292,y:104},{x:292,y:108},
    {x:292,y:112},{x:292,y:116},{x:292,y:120},{x:292,y:124},{x:292,y:128},{x:292,y:132},{x:292,y:136},{x:292,y:140},
    {x:292,y:144},{x:292,y:148},{x:292,y:152},{x:292,y:156},{x:292,y:160},{x:292,y:164},{x:292,y:168},{x:292,y:172},
    {x:292,y:176},{x:292,y:180},{x:292,y:184},{x:292,y:188},{x:292,y:192},{x:292,y:196},{x:292,y:200},{x:292,y:204},
    {x:292,y:208},{x:292,y:212},{x:292,y:216},{x:296,y:92},{x:296,y:96},{x:296,y:100},{x:296,y:104},{x:296,y:108},
    {x:296,y:112},{x:296,y:116},{x:296,y:120},{x:296,y:124},{x:296,y:128},{x:296,y:132},{x:296,y:136},{x:296,y:140},
    {x:296,y:144},{x:296,y:148},{x:296,y:152},{x:296,y:156},{x:296,y:160},{x:296,y:164},{x:296,y:168},{x:296,y:172},
    {x:296,y:176},{x:296,y:180},{x:296,y:184},{x:296,y:188},{x:296,y:192},{x:296,y:196},{x:296,y:200},{x:296,y:204},
    {x:296,y:208},{x:296,y:212},{x:300,y:96},{x:300,y:100},{x:300,y:104},{x:300,y:108},{x:300,y:112},{x:300,y:116},
    {x:300,y:120},{x:300,y:124},{x:300,y:128},{x:300,y:132},{x:300,y:136},{x:300,y:140},{x:300,y:144},{x:300,y:148},
    {x:300,y:152},{x:300,y:156},{x:300,y:160},{x:300,y:164},{x:300,y:168},{x:300,y:172},{x:300,y:176},{x:300,y:180},
    {x:300,y:184},{x:300,y:188},{x:300,y:192},{x:300,y:196},{x:300,y:200},{x:304,y:96},{x:304,y:100},{x:304,y:104},
    {x:304,y:108},{x:304,y:112},{x:304,y:116},{x:304,y:120},{x:304,y:124},{x:304,y:128},{x:304,y:132},{x:304,y:136},
    {x:304,y:140},{x:304,y:144},{x:304,y:148},{x:304,y:152},{x:304,y:156},{x:304,y:160},{x:304,y:164},{x:304,y:168},
    {x:304,y:172},{x:304,y:176},{x:304,y:180},{x:304,y:184},{x:304,y:188},{x:308,y:104},{x:308,y:108},{x:308,y:112},
    {x:308,y:116},{x:308,y:120},{x:308,y:124},{x:308,y:128},{x:308,y:132},{x:308,y:136},{x:308,y:140},{x:308,y:144},
    {x:308,y:148},{x:308,y:152},{x:308,y:156},{x:308,y:160},{x:308,y:164},{x:312,y:108},{x:312,y:112},{x:312,y:116},
    {x:312,y:120},{x:312,y:124},{x:312,y:128},{x:312,y:132},{x:312,y:136},{x:312,y:140},{x:312,y:144},{x:312,y:148},
    {x:312,y:152},{x:312,y:156},{x:316,y:128},{x:316,y:132},{x:316,y:136}
  ],
  _abstract_11: [
    {x:224,y:160},{x:224,y:164},{x:224,y:168},{x:224,y:172},{x:224,y:176},{x:224,y:180},{x:224,y:184},{x:228,y:160},
    {x:228,y:164},{x:228,y:168},{x:228,y:172},{x:228,y:176},{x:228,y:180},{x:228,y:184},{x:228,y:188},{x:228,y:192},
    {x:232,y:160},{x:232,y:164},{x:232,y:168},{x:232,y:172},{x:232,y:176},{x:232,y:180},{x:232,y:184},{x:232,y:188},
    {x:232,y:192},{x:232,y:196},{x:236,y:160},{x:236,y:164},{x:236,y:168},{x:236,y:172},{x:236,y:176},{x:236,y:180},
    {x:236,y:184},{x:236,y:188},{x:236,y:192},{x:236,y:196},{x:236,y:200},{x:240,y:160},{x:240,y:164},{x:240,y:168},
    {x:240,y:172},{x:240,y:176},{x:240,y:180},{x:240,y:184},{x:240,y:188},{x:240,y:192},{x:240,y:196},{x:240,y:200},
    {x:244,y:104},{x:244,y:108},{x:244,y:160},{x:244,y:164},{x:244,y:168},{x:244,y:172},{x:244,y:176},{x:244,y:180},
    {x:244,y:184},{x:244,y:188},{x:244,y:192},{x:244,y:196},{x:244,y:200},{x:244,y:204},{x:248,y:84},{x:248,y:88},
    {x:248,y:92},{x:248,y:96},{x:248,y:100},{x:248,y:104},{x:248,y:108},{x:248,y:112},{x:248,y:116},{x:248,y:120},
    {x:248,y:124},{x:248,y:128},{x:248,y:132},{x:248,y:156},{x:248,y:160},{x:248,y:164},{x:248,y:168},{x:248,y:172},
    {x:248,y:176},{x:248,y:180},{x:248,y:184},{x:248,y:188},{x:248,y:192},{x:248,y:196},{x:248,y:200},{x:248,y:204},
    {x:252,y:80},{x:252,y:84},{x:252,y:88},{x:252,y:92},{x:252,y:96},{x:252,y:100},{x:252,y:104},{x:252,y:108},
    {x:252,y:112},{x:252,y:116},{x:252,y:120},{x:252,y:124},{x:252,y:128},{x:252,y:132},{x:252,y:136},{x:252,y:140},
    {x:252,y:152},{x:252,y:156},{x:252,y:160},{x:252,y:164},{x:252,y:168},{x:252,y:172},{x:252,y:176},{x:252,y:180},
    {x:252,y:184},{x:252,y:188},{x:252,y:192},{x:252,y:196},{x:252,y:200},{x:252,y:204},{x:252,y:208},{x:256,y:76},
    {x:256,y:80},{x:256,y:84},{x:256,y:88},{x:256,y:92},{x:256,y:96},{x:256,y:100},{x:256,y:104},{x:256,y:108},
    {x:256,y:112},{x:256,y:116},{x:256,y:120},{x:256,y:124},{x:256,y:128},{x:256,y:132},{x:256,y:136},{x:256,y:140},
    {x:256,y:144},{x:256,y:148},{x:256,y:152},{x:256,y:156},{x:256,y:160},{x:256,y:164},{x:256,y:168},{x:256,y:172},
    {x:256,y:176},{x:256,y:180},{x:256,y:184},{x:256,y:188},{x:256,y:192},{x:256,y:196},{x:256,y:200},{x:256,y:204},
    {x:256,y:208},{x:260,y:76},{x:260,y:80},{x:260,y:84},{x:260,y:88},{x:260,y:92},{x:260,y:96},{x:260,y:100},
    {x:260,y:104},{x:260,y:108},{x:260,y:112},{x:260,y:116},{x:260,y:120},{x:260,y:124},{x:260,y:128},{x:260,y:132},
    {x:260,y:136},{x:260,y:140},{x:260,y:144},{x:260,y:148},{x:260,y:152},{x:260,y:156},{x:260,y:160},{x:260,y:164},
    {x:260,y:168},{x:260,y:172},{x:260,y:176},{x:260,y:180},{x:260,y:184},{x:260,y:188},{x:260,y:192},{x:260,y:196},
    {x:260,y:200},{x:260,y:204},{x:260,y:208},{x:264,y:76},{x:264,y:80},{x:264,y:84},{x:264,y:88},{x:264,y:92},
    {x:264,y:96},{x:264,y:100},{x:264,y:104},{x:264,y:108},{x:264,y:112},{x:264,y:116},{x:264,y:120},{x:264,y:124},
    {x:264,y:128},{x:264,y:132},{x:264,y:136},{x:264,y:140},{x:264,y:144},{x:264,y:148},{x:264,y:152},{x:264,y:156},
    {x:264,y:160},{x:264,y:164},{x:264,y:168},{x:264,y:172},{x:264,y:176},{x:264,y:180},{x:264,y:184},{x:264,y:188},
    {x:264,y:192},{x:264,y:196},{x:264,y:200},{x:264,y:204},{x:264,y:208},{x:268,y:80},{x:268,y:84},{x:268,y:88},
    {x:268,y:92},{x:268,y:96},{x:268,y:100},{x:268,y:104},{x:268,y:108},{x:268,y:112},{x:268,y:116},{x:268,y:120},
    {x:268,y:124},{x:268,y:128},{x:268,y:132},{x:268,y:136},{x:268,y:140},{x:268,y:144},{x:268,y:148},{x:268,y:152},
    {x:268,y:156},{x:268,y:160},{x:268,y:164},{x:268,y:168},{x:268,y:172},{x:268,y:176},{x:268,y:180},{x:268,y:184},
    {x:268,y:188},{x:268,y:192},{x:268,y:196},{x:268,y:200},{x:268,y:204},{x:268,y:208},{x:272,y:80},{x:272,y:84},
    {x:272,y:88},{x:272,y:92},{x:272,y:96},{x:272,y:100},{x:272,y:104},{x:272,y:108},{x:272,y:112},{x:272,y:116},
    {x:272,y:120},{x:272,y:124},{x:272,y:128},{x:272,y:132},{x:272,y:136},{x:272,y:140},{x:272,y:144},{x:272,y:148},
    {x:272,y:152},{x:272,y:156},{x:272,y:160},{x:272,y:164},{x:272,y:168},{x:272,y:172},{x:272,y:176},{x:272,y:180},
    {x:272,y:184},{x:272,y:188},{x:272,y:192},{x:272,y:196},{x:272,y:200},{x:272,y:204},{x:272,y:208},{x:276,y:84},
    {x:276,y:88},{x:276,y:92},{x:276,y:96},{x:276,y:100},{x:276,y:104},{x:276,y:108},{x:276,y:112},{x:276,y:116},
    {x:276,y:120},{x:276,y:124},{x:276,y:128},{x:276,y:132},{x:276,y:136},{x:276,y:140},{x:276,y:144},{x:276,y:148},
    {x:276,y:152},{x:276,y:156},{x:276,y:160},{x:276,y:164},{x:276,y:168},{x:276,y:172},{x:276,y:176},{x:276,y:180},
    {x:276,y:184},{x:276,y:188},{x:276,y:192},{x:276,y:196},{x:276,y:200},{x:276,y:204},{x:280,y:88},{x:280,y:92},
    {x:280,y:96},{x:280,y:100},{x:280,y:104},{x:280,y:108},{x:280,y:112},{x:280,y:116},{x:280,y:120},{x:280,y:124},
    {x:280,y:128},{x:280,y:132},{x:280,y:136},{x:280,y:140},{x:280,y:144},{x:280,y:148},{x:280,y:152},{x:280,y:156},
    {x:280,y:160},{x:280,y:164},{x:280,y:168},{x:280,y:172},{x:280,y:176},{x:280,y:180},{x:280,y:184},{x:280,y:188},
    {x:280,y:192},{x:280,y:196},{x:280,y:200},{x:280,y:204},{x:284,y:104},{x:284,y:108},{x:284,y:112},{x:284,y:116},
    {x:284,y:120},{x:284,y:124},{x:284,y:128},{x:284,y:132},{x:284,y:136},{x:284,y:140},{x:284,y:144},{x:284,y:148},
    {x:284,y:152},{x:284,y:156},{x:284,y:160},{x:284,y:164},{x:284,y:168},{x:284,y:172},{x:284,y:176},{x:284,y:180},
    {x:284,y:184},{x:284,y:188},{x:284,y:192},{x:288,y:112},{x:288,y:116},{x:288,y:120},{x:288,y:124},{x:288,y:128},
    {x:288,y:132},{x:288,y:136},{x:288,y:140},{x:288,y:144},{x:288,y:148},{x:288,y:152},{x:288,y:156},{x:288,y:160},
    {x:288,y:164},{x:288,y:168},{x:288,y:172},{x:288,y:176},{x:288,y:180},{x:288,y:184},{x:288,y:188},{x:292,y:128},
    {x:292,y:132},{x:292,y:136},{x:292,y:140},{x:292,y:144},{x:292,y:148},{x:292,y:152},{x:292,y:156},{x:292,y:160},
    {x:292,y:164},{x:292,y:168},{x:292,y:172},{x:292,y:176},{x:292,y:180},{x:292,y:184},{x:296,y:132},{x:296,y:136},
    {x:296,y:140},{x:296,y:144},{x:296,y:148},{x:296,y:152},{x:296,y:156},{x:296,y:160},{x:296,y:164},{x:296,y:168},
    {x:296,y:172},{x:296,y:176},{x:296,y:180},{x:296,y:184},{x:300,y:132},{x:300,y:136},{x:300,y:140},{x:300,y:144},
    {x:300,y:148},{x:300,y:152},{x:300,y:156},{x:300,y:160},{x:300,y:164},{x:300,y:168},{x:300,y:172},{x:300,y:176},
    {x:300,y:180},{x:304,y:132},{x:304,y:136},{x:304,y:140},{x:304,y:144},{x:304,y:148},{x:304,y:152},{x:304,y:156},
    {x:304,y:160},{x:304,y:164},{x:304,y:168},{x:304,y:172},{x:304,y:176},{x:304,y:180},{x:308,y:136},{x:308,y:140},
    {x:308,y:144},{x:308,y:148},{x:308,y:152},{x:308,y:156},{x:308,y:160},{x:308,y:164},{x:308,y:168},{x:308,y:172},
    {x:308,y:176},{x:312,y:136},{x:312,y:140},{x:312,y:144},{x:312,y:148},{x:312,y:152},{x:312,y:156},{x:312,y:160},
    {x:312,y:164},{x:312,y:168},{x:312,y:172},{x:312,y:176},{x:316,y:136},{x:316,y:140},{x:316,y:144},{x:316,y:148},
    {x:316,y:152},{x:316,y:156},{x:316,y:160},{x:316,y:164},{x:316,y:168},{x:316,y:172},{x:316,y:176},{x:320,y:140},
    {x:320,y:144},{x:320,y:148},{x:320,y:152},{x:320,y:156},{x:320,y:160},{x:320,y:164},{x:320,y:168},{x:320,y:172},
    {x:324,y:144},{x:324,y:148},{x:324,y:152},{x:324,y:156},{x:324,y:160},{x:324,y:164},{x:324,y:168},{x:328,y:152},
    {x:328,y:156},{x:328,y:160}
  ],
  _abstract_12: [
    {x:240,y:144},{x:244,y:136},{x:244,y:140},{x:244,y:144},{x:248,y:112},{x:248,y:116},{x:248,y:120},{x:248,y:124},
    {x:248,y:128},{x:248,y:132},{x:248,y:136},{x:248,y:140},{x:248,y:144},{x:248,y:148},{x:248,y:152},{x:252,y:104},
    {x:252,y:108},{x:252,y:112},{x:252,y:116},{x:252,y:120},{x:252,y:124},{x:252,y:128},{x:252,y:132},{x:252,y:136},
    {x:252,y:140},{x:252,y:144},{x:252,y:148},{x:252,y:152},{x:256,y:92},{x:256,y:96},{x:256,y:100},{x:256,y:104},
    {x:256,y:108},{x:256,y:112},{x:256,y:116},{x:256,y:120},{x:256,y:124},{x:256,y:128},{x:256,y:132},{x:256,y:136},
    {x:256,y:140},{x:256,y:144},{x:256,y:148},{x:256,y:152},{x:256,y:156},{x:256,y:160},{x:256,y:164},{x:256,y:168},
    {x:256,y:172},{x:256,y:176},{x:256,y:180},{x:256,y:184},{x:260,y:88},{x:260,y:92},{x:260,y:96},{x:260,y:100},
    {x:260,y:104},{x:260,y:108},{x:260,y:112},{x:260,y:116},{x:260,y:120},{x:260,y:124},{x:260,y:128},{x:260,y:132},
    {x:260,y:136},{x:260,y:140},{x:260,y:144},{x:260,y:148},{x:260,y:152},{x:260,y:156},{x:260,y:160},{x:260,y:164},
    {x:260,y:168},{x:260,y:172},{x:260,y:176},{x:260,y:180},{x:260,y:184},{x:260,y:188},{x:260,y:192},{x:264,y:80},
    {x:264,y:84},{x:264,y:88},{x:264,y:92},{x:264,y:96},{x:264,y:100},{x:264,y:104},{x:264,y:108},{x:264,y:112},
    {x:264,y:116},{x:264,y:120},{x:264,y:124},{x:264,y:128},{x:264,y:132},{x:264,y:136},{x:264,y:140},{x:264,y:144},
    {x:264,y:148},{x:264,y:152},{x:264,y:156},{x:264,y:160},{x:264,y:164},{x:264,y:168},{x:264,y:172},{x:264,y:176},
    {x:264,y:180},{x:264,y:184},{x:264,y:188},{x:264,y:192},{x:264,y:196},{x:264,y:200},{x:264,y:204},{x:268,y:80},
    {x:268,y:84},{x:268,y:88},{x:268,y:92},{x:268,y:96},{x:268,y:100},{x:268,y:104},{x:268,y:108},{x:268,y:112},
    {x:268,y:116},{x:268,y:120},{x:268,y:124},{x:268,y:128},{x:268,y:132},{x:268,y:136},{x:268,y:140},{x:268,y:144},
    {x:268,y:148},{x:268,y:152},{x:268,y:156},{x:268,y:160},{x:268,y:164},{x:268,y:168},{x:268,y:172},{x:268,y:176},
    {x:268,y:180},{x:268,y:184},{x:268,y:188},{x:268,y:192},{x:268,y:196},{x:268,y:200},{x:268,y:204},{x:268,y:208},
    {x:272,y:76},{x:272,y:80},{x:272,y:84},{x:272,y:88},{x:272,y:92},{x:272,y:96},{x:272,y:100},{x:272,y:104},
    {x:272,y:108},{x:272,y:112},{x:272,y:116},{x:272,y:120},{x:272,y:124},{x:272,y:128},{x:272,y:132},{x:272,y:136},
    {x:272,y:140},{x:272,y:144},{x:272,y:148},{x:272,y:152},{x:272,y:156},{x:272,y:160},{x:272,y:164},{x:272,y:168},
    {x:272,y:172},{x:272,y:176},{x:272,y:180},{x:272,y:184},{x:272,y:188},{x:272,y:192},{x:272,y:196},{x:272,y:200},
    {x:272,y:204},{x:272,y:208},{x:276,y:72},{x:276,y:76},{x:276,y:80},{x:276,y:84},{x:276,y:88},{x:276,y:92},
    {x:276,y:96},{x:276,y:100},{x:276,y:104},{x:276,y:108},{x:276,y:112},{x:276,y:116},{x:276,y:120},{x:276,y:124},
    {x:276,y:128},{x:276,y:132},{x:276,y:136},{x:276,y:140},{x:276,y:144},{x:276,y:148},{x:276,y:152},{x:276,y:156},
    {x:276,y:160},{x:276,y:164},{x:276,y:168},{x:276,y:172},{x:276,y:176},{x:276,y:180},{x:276,y:184},{x:276,y:188},
    {x:276,y:192},{x:276,y:196},{x:276,y:200},{x:276,y:204},{x:276,y:208},{x:280,y:72},{x:280,y:76},{x:280,y:80},
    {x:280,y:84},{x:280,y:88},{x:280,y:92},{x:280,y:96},{x:280,y:100},{x:280,y:104},{x:280,y:108},{x:280,y:112},
    {x:280,y:116},{x:280,y:120},{x:280,y:124},{x:280,y:128},{x:280,y:132},{x:280,y:136},{x:280,y:140},{x:280,y:144},
    {x:280,y:148},{x:280,y:152},{x:280,y:156},{x:280,y:160},{x:280,y:164},{x:280,y:168},{x:280,y:172},{x:280,y:176},
    {x:280,y:180},{x:280,y:184},{x:280,y:188},{x:280,y:192},{x:280,y:196},{x:280,y:200},{x:280,y:204},{x:280,y:208},
    {x:284,y:72},{x:284,y:76},{x:284,y:80},{x:284,y:84},{x:284,y:88},{x:284,y:92},{x:284,y:96},{x:284,y:100},
    {x:284,y:104},{x:284,y:108},{x:284,y:112},{x:284,y:116},{x:284,y:120},{x:284,y:124},{x:284,y:128},{x:284,y:132},
    {x:284,y:136},{x:284,y:140},{x:284,y:144},{x:284,y:148},{x:284,y:152},{x:284,y:156},{x:284,y:160},{x:284,y:164},
    {x:284,y:168},{x:284,y:172},{x:284,y:176},{x:284,y:180},{x:284,y:184},{x:284,y:188},{x:284,y:192},{x:284,y:196},
    {x:284,y:200},{x:284,y:204},{x:284,y:208},{x:288,y:72},{x:288,y:76},{x:288,y:80},{x:288,y:84},{x:288,y:88},
    {x:288,y:92},{x:288,y:96},{x:288,y:100},{x:288,y:104},{x:288,y:108},{x:288,y:112},{x:288,y:116},{x:288,y:120},
    {x:288,y:124},{x:288,y:128},{x:288,y:132},{x:288,y:136},{x:288,y:140},{x:288,y:144},{x:288,y:148},{x:288,y:152},
    {x:288,y:156},{x:288,y:160},{x:288,y:164},{x:288,y:168},{x:288,y:172},{x:288,y:176},{x:288,y:180},{x:288,y:184},
    {x:288,y:188},{x:288,y:192},{x:288,y:196},{x:288,y:200},{x:288,y:204},{x:288,y:208},{x:292,y:72},{x:292,y:76},
    {x:292,y:80},{x:292,y:84},{x:292,y:88},{x:292,y:92},{x:292,y:96},{x:292,y:100},{x:292,y:104},{x:292,y:108},
    {x:292,y:112},{x:292,y:116},{x:292,y:120},{x:292,y:124},{x:292,y:128},{x:292,y:132},{x:292,y:136},{x:292,y:140},
    {x:292,y:144},{x:292,y:148},{x:292,y:152},{x:292,y:156},{x:292,y:160},{x:292,y:164},{x:292,y:168},{x:292,y:172},
    {x:292,y:176},{x:292,y:180},{x:292,y:184},{x:292,y:188},{x:292,y:192},{x:292,y:196},{x:292,y:200},{x:292,y:204},
    {x:296,y:72},{x:296,y:76},{x:296,y:80},{x:296,y:84},{x:296,y:88},{x:296,y:92},{x:296,y:96},{x:296,y:100},
    {x:296,y:104},{x:296,y:108},{x:296,y:112},{x:296,y:116},{x:296,y:120},{x:296,y:124},{x:296,y:128},{x:296,y:132},
    {x:296,y:136},{x:296,y:140},{x:296,y:144},{x:296,y:148},{x:296,y:152},{x:296,y:156},{x:296,y:160},{x:296,y:164},
    {x:296,y:168},{x:296,y:172},{x:296,y:176},{x:296,y:180},{x:296,y:184},{x:296,y:188},{x:296,y:192},{x:296,y:196},
    {x:296,y:200},{x:300,y:72},{x:300,y:76},{x:300,y:80},{x:300,y:84},{x:300,y:88},{x:300,y:92},{x:300,y:96},
    {x:300,y:100},{x:300,y:104},{x:300,y:108},{x:300,y:112},{x:300,y:116},{x:300,y:120},{x:300,y:124},{x:300,y:128},
    {x:300,y:132},{x:300,y:136},{x:300,y:140},{x:300,y:144},{x:300,y:148},{x:300,y:152},{x:300,y:156},{x:300,y:160},
    {x:300,y:164},{x:300,y:168},{x:300,y:172},{x:300,y:176},{x:300,y:180},{x:300,y:184},{x:300,y:188},{x:300,y:192},
    {x:300,y:196},{x:300,y:200},{x:304,y:76},{x:304,y:80},{x:304,y:84},{x:304,y:88},{x:304,y:92},{x:304,y:96},
    {x:304,y:100},{x:304,y:104},{x:304,y:108},{x:304,y:112},{x:304,y:116},{x:304,y:120},{x:304,y:124},{x:304,y:128},
    {x:304,y:132},{x:304,y:136},{x:304,y:140},{x:304,y:144},{x:304,y:148},{x:304,y:152},{x:304,y:156},{x:304,y:160},
    {x:304,y:164},{x:304,y:168},{x:304,y:172},{x:304,y:176},{x:304,y:180},{x:304,y:184},{x:304,y:188},{x:304,y:192},
    {x:304,y:196},{x:308,y:80},{x:308,y:84},{x:308,y:88},{x:308,y:92},{x:308,y:96},{x:308,y:100},{x:308,y:104},
    {x:308,y:108},{x:308,y:112},{x:308,y:116},{x:308,y:120},{x:308,y:124},{x:308,y:128},{x:308,y:132},{x:308,y:136},
    {x:308,y:140},{x:308,y:144},{x:308,y:148},{x:308,y:152},{x:308,y:156},{x:308,y:160},{x:308,y:164},{x:308,y:168},
    {x:308,y:172},{x:308,y:176},{x:308,y:180},{x:308,y:184},{x:308,y:188},{x:308,y:192},{x:312,y:80},{x:312,y:84},
    {x:312,y:88},{x:312,y:92},{x:312,y:96},{x:312,y:100},{x:312,y:104},{x:312,y:108},{x:312,y:112},{x:312,y:116},
    {x:312,y:120},{x:312,y:124},{x:312,y:128},{x:312,y:132},{x:312,y:136},{x:312,y:140},{x:312,y:144},{x:312,y:148},
    {x:312,y:152},{x:312,y:156},{x:312,y:160},{x:312,y:164},{x:312,y:168},{x:312,y:172},{x:312,y:176},{x:312,y:180},
    {x:312,y:184},{x:312,y:188},{x:312,y:192},{x:316,y:84},{x:316,y:88},{x:316,y:92},{x:316,y:96},{x:316,y:100},
    {x:316,y:104},{x:316,y:108},{x:316,y:112},{x:316,y:116},{x:316,y:120},{x:316,y:124},{x:316,y:128},{x:316,y:132},
    {x:316,y:136},{x:316,y:140},{x:316,y:144},{x:316,y:148},{x:316,y:152},{x:316,y:156},{x:316,y:160},{x:316,y:164},
    {x:316,y:168},{x:316,y:172},{x:316,y:176},{x:316,y:180},{x:316,y:184},{x:316,y:188},{x:316,y:192},{x:320,y:88},
    {x:320,y:92},{x:320,y:96},{x:320,y:100},{x:320,y:104},{x:320,y:108},{x:320,y:112},{x:320,y:116},{x:320,y:120},
    {x:320,y:124},{x:320,y:128},{x:320,y:132},{x:320,y:136},{x:320,y:140},{x:320,y:144},{x:320,y:148},{x:320,y:152},
    {x:320,y:156},{x:320,y:160},{x:320,y:164},{x:320,y:168},{x:320,y:172},{x:320,y:176},{x:320,y:180},{x:320,y:184},
    {x:320,y:188},{x:320,y:192},{x:324,y:92},{x:324,y:96},{x:324,y:100},{x:324,y:104},{x:324,y:108},{x:324,y:112},
    {x:324,y:116},{x:324,y:120},{x:324,y:124},{x:324,y:128},{x:324,y:132},{x:324,y:136},{x:324,y:140},{x:324,y:144},
    {x:324,y:148},{x:324,y:152},{x:324,y:156},{x:324,y:160},{x:324,y:164},{x:324,y:168},{x:324,y:172},{x:324,y:176},
    {x:324,y:180},{x:324,y:184},{x:324,y:188},{x:328,y:96},{x:328,y:100},{x:328,y:104},{x:328,y:108},{x:328,y:112},
    {x:328,y:116},{x:328,y:120},{x:328,y:124},{x:328,y:128},{x:328,y:132},{x:328,y:136},{x:328,y:140},{x:328,y:144},
    {x:328,y:148},{x:328,y:152},{x:328,y:156},{x:328,y:160},{x:328,y:164},{x:328,y:168},{x:328,y:172},{x:328,y:176},
    {x:328,y:180},{x:328,y:184},{x:332,y:104},{x:332,y:108},{x:332,y:112},{x:332,y:116},{x:332,y:120},{x:332,y:124},
    {x:332,y:128},{x:332,y:132},{x:332,y:136},{x:332,y:140},{x:332,y:144},{x:332,y:148},{x:332,y:152},{x:332,y:156},
    {x:332,y:160},{x:332,y:164},{x:332,y:168},{x:332,y:172},{x:332,y:176},{x:332,y:180},{x:332,y:184},{x:336,y:104},
    {x:336,y:108},{x:336,y:112},{x:336,y:116},{x:336,y:120},{x:336,y:124},{x:336,y:128},{x:336,y:132},{x:336,y:136},
    {x:336,y:140},{x:336,y:144},{x:336,y:148},{x:336,y:152},{x:336,y:156},{x:336,y:160},{x:336,y:164},{x:336,y:168},
    {x:336,y:172},{x:336,y:176},{x:336,y:180},{x:340,y:116},{x:340,y:120},{x:340,y:124},{x:340,y:128},{x:340,y:132},
    {x:340,y:136},{x:340,y:140},{x:340,y:144},{x:340,y:148},{x:340,y:152},{x:340,y:156},{x:340,y:160},{x:340,y:164},
    {x:340,y:168},{x:340,y:172},{x:340,y:176},{x:344,y:120},{x:344,y:124},{x:344,y:128},{x:344,y:132},{x:344,y:136},
    {x:344,y:140},{x:344,y:144},{x:344,y:148},{x:344,y:152},{x:344,y:156},{x:344,y:160},{x:344,y:164},{x:344,y:168},
    {x:348,y:136},{x:348,y:140},{x:348,y:144},{x:348,y:148},{x:348,y:152},{x:348,y:156}
  ],
};
const SHAPE_NAMES = Object.keys(SHAPES);
const abstractNames = SHAPE_NAMES.filter(n => n.startsWith('_abstract_'));

// Round 1: bone, heart, tree, sun, moon, star — no abstract
const ROUND1_SHAPES = ['bone','heart','tree','star'];
// Round 2: all other real shapes (house, flower, etc.) + abstract 10%
const ROUND2_SHAPES = SHAPE_NAMES.filter(n => !n.startsWith('_abstract_') && !ROUND1_SHAPES.includes(n));

// Extra decoy-only answers (not real shapes, just labels for wrong options)
// Cloud never used for abstract. 'none' stays for abstract only.
const DECOY_LABELS = ['book','cup','cloud','bird','butterfly','flower'];
const DECOY_NO_ABSTRACT = ['book','cup','bird','butterfly','flower']; // no cloud for abstract

const currentRound = parseInt(sessionStorage.getItem('captchaRound') || '1');

function pickShape() {
  // Abstract only in round 2
  if (currentRound === 2 && Math.random() < 0.10) {
    return abstractNames[Math.floor(Math.random() * abstractNames.length)];
  }
  const pool = currentRound === 1 ? ROUND1_SHAPES : ROUND2_SHAPES;
  return pool[Math.floor(Math.random() * pool.length)];
}

const chosenName = pickShape();
const SHAPE = SHAPES[chosenName];
const isAbstractShape = chosenName.startsWith('_abstract_');
const VALID = isAbstractShape
  ? new Set(['none'])
  : new Set([chosenName, 'a ' + chosenName, 'the ' + chosenName, chosenName + 's']);


const FW=580, FH=380;
const screen = document.getElementById('screen');
const hbtn   = document.getElementById('hbtn');
const hdrTitle= document.getElementById('hdrTitle');
const statusLine = document.getElementById('statusLine');
const qarea  = document.getElementById('qarea');

const res    = document.getElementById('res');
const pbar   = document.getElementById('pbar');
const sline  = document.getElementById('sline');
const bootLine = document.getElementById('bootLine');
const badgePill = document.getElementById('badgePill');

// Seeded RNG
const rng=(()=>{ let s=42; return()=>{ s^=s<<13;s^=s>>17;s^=s<<5;return(s>>>0)/4294967295; }; })();

const dots=[];
const N=SHAPE.length;

for(let i=0;i<N;i++){
  const el=document.createElement('div');
  el.className='dot floating';
  el.style.setProperty('--dx', ((rng()-.5)*80)+'px');
  el.style.setProperty('--dy', ((rng()-.5)*70)+'px');
  el.style.setProperty('--dx2',((rng()-.5)*70)+'px');
  el.style.setProperty('--dy2',((rng()-.5)*80)+'px');
  el.style.setProperty('--dx3',((rng()-.5)*90)+'px');
  el.style.setProperty('--dy3',((rng()-.5)*60)+'px');
  el.style.setProperty('--dur',(10+rng()*10)+'s');
  el.style.setProperty('--delay',(-rng()*12)+'s');
  let x,y;
  do{ x=30+rng()*(FW-60); y=50+rng()*(FH-120); }
  while(Math.abs(x-FW/2)<110 && Math.abs(y-FH/2)<45);
  el.style.left=(x-2)+'px';
  el.style.top =(y-2)+'px';
  screen.querySelector('.content').appendChild(el);
  dots.push({el});
}

function typeText(el, txt, spd=38){
  el.innerHTML='<span class="cursor-blink"></span>'; // keep cursor
  let i=0, built='';
  const iv=setInterval(()=>{
    if(i>=txt.length){ clearInterval(iv); return; }
    built+=txt[i++];
    el.innerHTML=built+'<span class="cursor-blink"></span>';
  }, spd);
}

function triggerScan(color){
  const col = color || 'var(--phosphor)';
  sline.style.background=`linear-gradient(90deg,transparent,${col},transparent)`;
  sline.classList.remove('run'); void sline.offsetWidth; sline.classList.add('run');
}

let fired=false;

function runAssembly() {
  if(fired) return; fired=true;

  triggerScan();
  hbtn.style.opacity='0'; hbtn.style.pointerEvents='none';
  statusLine.classList.add('on');
  statusLine.textContent='Processing...';
  typeText(hdrTitle,'Analysing pattern...',38);
  bootLine.classList.add('lit');
  bootLine.textContent='PATTERN SCAN · RUNNING · 0%';

  const targets=[...SHAPE].sort(()=>rng()-.5);

  let pct=0;
  const pctIv=setInterval(()=>{
    pct=Math.min(pct+Math.floor(rng()*18+4),100);
    bootLine.textContent='Scanning · '+pct+'%';
    if(pct>=100) clearInterval(pctIv);
  },120);

  setTimeout(()=>{
    dots.forEach(d=>{ d.el.classList.remove('floating'); d.el.style.animation='none'; });
    dots.forEach((dot,i)=>{
      const t=targets[i];
      setTimeout(()=>{ dot.el.style.left=(t.x-2)+'px'; dot.el.style.top=(t.y-2)+'px'; },i*3);
    });
    pbar.style.width='100%';
    setTimeout(()=>{
      typeText(hdrTitle, currentRound === 1 ? 'Image detected — identify:' : 'Final verification — identify:',38);
      statusLine.textContent='Image ready';
      bootLine.textContent='Scan complete · 100%';
    },1400);
    setTimeout(()=>{
      qarea.classList.add('visible');
      buildOptions();
      startDeterioration();
    },2800);
  },160);
}

// ── REFRESH ──────────────────────────────────────────────────────────────
const refreshBtn = document.getElementById('refreshBtn');
refreshBtn.addEventListener('click', () => {
  refreshBtn.classList.remove('spinning');
  void refreshBtn.offsetWidth;
  refreshBtn.classList.add('spinning');
  setTimeout(() => { sessionStorage.removeItem('captchaRound'); location.reload(); }, 300);
});

if (currentRound === 2) {
  // Round 2: hide button, auto-start after short delay
  hbtn.style.display = 'none';
  setTimeout(runAssembly, 800);
} else {
  hbtn.addEventListener('click', runAssembly);
}



function buildOptions(){
  const opts = document.getElementById('opts');
  opts.innerHTML = '';
  const isAbstract = chosenName.startsWith('_abstract_');

  // All real shape names from both rounds as potential wrong answers
  const allRealNames = [...ROUND1_SHAPES, ...ROUND2_SHAPES].filter(n => n !== chosenName);
  // Decoy labels (text-only, not real shapes)
  const decoyPool = isAbstract ? [...DECOY_NO_ABSTRACT] : [...DECOY_LABELS];
  decoyPool.sort(() => Math.random() - 0.5);

  // Build a combined wrong pool: real shapes + decoys, shuffled
  const combinedWrong = [...allRealNames, ...decoyPool].sort(() => Math.random() - 0.5);

  let choices;
  if (isAbstract) {
    // Correct = 'none', 2 wrong from combined (no cloud)
    choices = ['none', combinedWrong[0], combinedWrong[1]].sort(() => Math.random() - 0.5);
  } else {
    choices = [chosenName, combinedWrong[0], combinedWrong[1]].sort(() => Math.random() - 0.5);
  }
  choices.forEach(name => {
    const btn = document.createElement('button');
    btn.className = 'opt-btn';
    btn.textContent = name.replace(/_/g,' ');
    btn.addEventListener('click', () => pick(name, btn, Array.from(opts.querySelectorAll('.opt-btn'))));
    opts.appendChild(btn);
  });
}

function pick(name, btn, allBtns){
  allBtns.forEach(b => b.disabled = true);
  res.classList.remove('ok','no'); void res.offsetWidth;
  if(VALID.has(name)){
    btn.classList.add('correct');
    res.classList.add('ok');
    triggerScan('#2d8a4e');

    if (currentRound === 1) {
      stopDeterioration();
      res.textContent = '✓  Round 1 passed';
      typeText(hdrTitle,'Round 1 complete',38);
      statusLine.textContent='Round 1 ✓';
      bootLine.textContent='Proceeding to final round...';
      setTimeout(() => {
        document.getElementById('round1SuccessOverlay').style.display = 'flex';
      }, 800);
    } else {
      stopDeterioration();
      res.textContent = '✓  Verified — you are human';
      typeText(hdrTitle,'Access granted',38);
      statusLine.textContent='Verified ✓';
      bootLine.textContent='Verification complete · Welcome!';
      badgePill.textContent='Verified';
      badgePill.classList.add('verified');
      setTimeout(() => {
        document.getElementById('humanVerifiedOverlay').style.display = 'flex';
        runHumanVerifiedAnimation();
      }, 800);
    }
  } else {
    triggerScan('#e8533a');
    setTimeout(() => {
      const ov = document.getElementById('tryAgainOverlay');
      ov.style.display = 'flex';
      runFailAnimation();
    }, 500);
  }
}

document.getElementById('tryAgainBtn').addEventListener('click', () => {
  sessionStorage.removeItem('captchaRound');
  location.reload();
});

// ── BACKGROUND FLOATING DOTS ──
(function(){
  const COUNT = 35;
  const rr = (scale) => ((Math.random() - 0.5) * 2 * scale) + 'px';
  for(let i = 0; i < COUNT; i++){
    const d = document.createElement('div');
    d.className = 'bg-dot';
    d.style.left = (Math.random() * 95) + 'vw';
    d.style.top  = (Math.random() * 95) + 'vh';
    d.style.setProperty('--fdur',  (12 + Math.random()*16) + 's');
    d.style.setProperty('--fdelay', (-Math.random()*16) + 's');
    d.style.setProperty('--fx1', rr(70)); d.style.setProperty('--fy1', rr(60));
    d.style.setProperty('--fx2', rr(60)); d.style.setProperty('--fy2', rr(70));
    d.style.setProperty('--fx3', rr(80)); d.style.setProperty('--fy3', rr(50));
    document.body.appendChild(d);
  }
})();

function runFailAnimation() {
  const ov       = document.getElementById('tryAgainOverlay');
  const label    = document.getElementById('fail-label');
  const heading  = document.getElementById('fail-heading');
  const line     = document.getElementById('fail-line');
  const sub      = document.getElementById('fail-sub');
  const btn      = document.getElementById('tryAgainBtn') || document.getElementById('fail-btn');
  const scanline = document.getElementById('fail-scanline');

  function fadeIn(el, delay, dur) {
    setTimeout(() => {
      el.style.transition = `opacity ${dur}ms ease, transform ${dur}ms ease, letter-spacing ${dur}ms ease, filter ${dur}ms ease`;
      el.style.opacity = '1';
      el.style.transform = 'none';
      el.style.filter = 'none';
      el.style.letterSpacing = '';
    }, delay);
  }

  // Initial states
  label.style.opacity = '0';
  label.style.letterSpacing = '28px';
  heading.style.opacity = '0';
  heading.style.transform = 'scale(1.15)';
  heading.style.filter = 'blur(10px)';
  line.style.width = '0';
  sub.style.opacity = '0';
  sub.style.transform = 'translateY(14px)';
  btn.style.opacity = '0';
  btn.style.transform = 'translateY(20px)';

  // Full sequence completes in ~3s
  fadeIn(label,     0,  400);
  fadeIn(heading, 300,  500);
  setTimeout(() => {
    line.style.transition = 'width 400ms ease';
    line.style.width = '60px';
  }, 700);
  fadeIn(sub,  1000, 400);
  fadeIn(btn,  1600, 400);

  // Background flash
  setTimeout(() => {
    ov.style.transition = 'background 200ms ease';
    ov.style.background = '#1a0808';
  }, 150);
  setTimeout(() => {
    ov.style.transition = 'background 600ms ease';
    ov.style.background = '#0e0c0a';
  }, 450);



  // Scanline: single sweep in 2.5s
  if (scanline) {
    scanline.style.top = '-4px';
    scanline.style.opacity = '1';
    scanline.style.transition = 'top 2.5s linear';
    setTimeout(() => {
      scanline.style.top = '100%';
      setTimeout(() => { scanline.style.opacity = '0'; }, 2500);
    }, 100);
  }
}


let deteriorationStopped = false;

function stopDeterioration() { deteriorationStopped = true; }

function startDeterioration() {
  const DELAY_BEFORE_START = 2000;

  setTimeout(() => {
    const shuffled = [...dots].sort(() => Math.random() - 0.5);
    let idx = 0;
    let tick = 0;

    function removeBatch() {
      if (deteriorationStopped) return;
      if (idx >= shuffled.length) {
        setTimeout(() => {
          if (deteriorationStopped) return;
          const ov = document.getElementById('tryAgainOverlay');
          ov.style.display = 'flex';
          runFailAnimation();
        }, 700);
        return;
      }

      // Batch size grows: 1 dot → up to 12 dots per tick
      const batch = Math.min(1 + Math.floor(tick / 6), 12);
      // Interval shrinks: 220ms → 40ms
      const nextInterval = Math.max(220 - tick * 8, 40);
      // Fade duration shrinks too
      const fadeDur = Math.max(500 - tick * 15, 100);

      for (let b = 0; b < batch && idx < shuffled.length; b++, idx++) {
        const d = shuffled[idx].el;
        d.style.transition = `opacity ${fadeDur}ms ease, transform ${fadeDur}ms ease`;
        d.style.opacity = '0';
        d.style.transform = 'scale(0.2)';
        setTimeout(() => { if (d.parentNode) d.parentNode.removeChild(d); }, fadeDur + 50);
      }

      tick++;
      setTimeout(removeBatch, nextInterval);
    }

    removeBatch();
  }, DELAY_BEFORE_START);
}


document.addEventListener('DOMContentLoaded', () => {
  const r2btn = document.getElementById('round2Btn');
  if (r2btn) {
    r2btn.addEventListener('click', () => {
      sessionStorage.setItem('captchaRound', '2');
      location.reload();
    });
  }
});

function runHumanVerifiedAnimation() {
  const ov = document.getElementById('humanVerifiedOverlay');
  const children = Array.from(ov.children).filter(el => el.id !== 'verifiedRestartBtn');
  children.forEach((el, i) => {
    el.style.opacity = '0';
    el.style.transform = 'translateY(12px)';
    setTimeout(() => {
      el.style.transition = 'opacity 600ms ease, transform 600ms ease';
      el.style.opacity = '1';
      el.style.transform = 'none';
    }, 200 + i * 300);
  });
  // Show restart button after 5 seconds
  setTimeout(() => {
    const btn = document.getElementById('verifiedRestartBtn');
    if (btn) btn.style.opacity = '1';
  }, 5000);
}

// Show current round in header
const sidEl = document.getElementById('sessionId');
if (sidEl) sidEl.textContent = 'ROUND ' + currentRound + ' / 2';

</script>
