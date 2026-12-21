# apex-swell
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="theme-color" content="#041322">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>Apex Swell: Big Wave Odyssey</title>
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='14' fill='%230284c7'/%3E%3Cpath d='M0 44C12 18 36 10 54 26 42 24 32 30 32 42 42 42 52 46 64 52V64H0Z' fill='%2338bdf8'/%3E%3Cpath d='M22 22C32 14 44 16 54 26 44 22 34 22 26 28Z' fill='%23fff'/%3E%3C/svg%3E">
<style>
/* =========================================================================
   APEX SWELL: BIG WAVE ODYSSEY — v1.0.5 Google Play Store Final .AAB Build
   Zero External CDNs · Android 16 Edge-to-Edge Safe Areas · RTL-Safe HUD
   ========================================================================= */
:root {
    --safe-t: var(--safe-area-inset-top, env(safe-area-inset-top, 0px));
    --safe-r: var(--safe-area-inset-right, env(safe-area-inset-right, 0px));
    --safe-b: var(--safe-area-inset-bottom, env(safe-area-inset-bottom, 0px));
    --safe-l: var(--safe-area-inset-left, env(safe-area-inset-left, 0px));
    --bg: #041322;
    --panel: rgba(6, 28, 48, 0.90);
    --panel-strong: rgba(5, 22, 39, 0.96);
    --border: rgba(125, 211, 252, 0.28);
    --accent: #38bdf8;
    --gold: #facc15;
    --emerald: #34d399;
    --rose: #fb7185;
    --text: #f0f9ff;
    --muted: #94a3b8;
    --btn-scale: 1;
}
body.hud-sz-s { --btn-scale: 0.88; }
body.hud-sz-m { --btn-scale: 1.00; }
body.hud-sz-l { --btn-scale: 1.12; }
body.gfx-low * { backdrop-filter: none !important; -webkit-backdrop-filter: none !important; }

* { box-sizing: border-box; -webkit-tap-highlight-color: transparent; user-select: none; -webkit-user-select: none; }
input, textarea, select { user-select: text; -webkit-user-select: text; }

html, body {
    margin: 0; padding: 0; width: 100%; height: 100dvh; overflow: hidden;
    background: var(--bg); color: var(--text);
    font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    overscroll-behavior: none; touch-action: none;
}

#game-wrap { position: relative; width: 100%; height: 100dvh; overflow: hidden; direction: ltr; }
canvas { display: block; width: 100%; height: 100%; background: var(--bg); touch-action: none; }

/* Utilities */
.hidden { display: none !important; }
.flex { display: flex; }
.flex-col { flex-direction: column; }
.flex-wrap { flex-wrap: wrap; }
.items-center { align-items: center; }
.justify-between { justify-content: space-between; }
.justify-center { justify-content: center; }
.gap-1 { gap: 4px; } .gap-2 { gap: 8px; } .gap-3 { gap: 12px; }
.w-full { width: 100%; }
.text-center { text-align: center; }
.grid { display: grid; }
.grid-cols-1 { grid-template-columns: 1fr; }
.grid-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.grid-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
.grid-4 { grid-template-columns: repeat(4, minmax(0, 1fr)); }
@media (min-width: 640px) {
    .sm-grid-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .sm-grid-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
    .sm-grid-4 { grid-template-columns: repeat(4, minmax(0, 1fr)); }
}
@media (max-width: 520px) {
    #pet-grid, #logbook-grid { grid-template-columns: repeat(2, minmax(0, 1fr)) !important; }
}

/* Overlays & Modals */
.overlay {
    position: absolute; inset: 0; z-index: 40;
    display: flex; align-items: center; justify-content: center;
    padding: calc(10px + var(--safe-t)) calc(12px + var(--safe-r)) calc(10px + var(--safe-b)) calc(12px + var(--safe-l));
    background: rgba(2, 12, 24, 0.70);
    backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px);
}
.overlay-soft { background: rgba(2, 12, 24, 0.28); backdrop-filter: none; -webkit-backdrop-filter: none; }
.modal-card {
    width: 100%; max-width: 860px; max-height: 92dvh; overflow-y: auto;
    background: var(--panel-strong); border: 1px solid var(--border);
    border-radius: 20px; padding: 16px;
    box-shadow: 0 24px 60px rgba(0, 0, 0, 0.6);
    touch-action: pan-y;
}
.modal-sm { max-width: 540px; }
.card {
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(148, 163, 184, 0.20);
    border-radius: 14px; padding: 11px;
}
.pill {
    display: inline-flex; align-items: center; gap: 5px;
    padding: 4px 10px; border-radius: 999px; font-size: 11px; font-weight: 800;
    background: rgba(14, 165, 233, 0.20); border: 1px solid rgba(56, 189, 248, 0.35); color: #e0f2fe;
}
.pill-gold { background: rgba(250, 204, 21, 0.16); border-color: rgba(250, 204, 21, 0.45); color: #fef08a; }
.pill-green { background: rgba(16, 185, 129, 0.18); border-color: rgba(52, 211, 153, 0.42); color: #a7f3d0; }
.pill-rose { background: rgba(244, 63, 94, 0.20); border-color: rgba(251, 113, 133, 0.45); color: #fecdd3; }

/* Buttons */
.btn {
    border: 1px solid rgba(148, 163, 184, 0.30); border-radius: 12px;
    background: rgba(15, 42, 68, 0.90); color: #f8fafc;
    font-weight: 800; font-size: 13px; padding: 9px 13px; min-height: 40px;
    display: inline-flex; align-items: center; justify-content: center; gap: 6px;
    cursor: pointer; transition: transform 0.08s ease, border-color 0.12s ease, background 0.12s ease;
}
.btn:hover { border-color: rgba(125, 211, 252, 0.70); background: rgba(22, 60, 96, 0.95); }
.btn:active { transform: scale(0.95); }
.btn:focus-visible { outline: 2px solid #38bdf8; outline-offset: 2px; }
.btn-primary {
    background: linear-gradient(135deg, #0ea5e9, #0284c7); border-color: #7dd3fc;
    box-shadow: 0 8px 20px rgba(2, 132, 199, 0.38);
}
.btn-gold {
    background: linear-gradient(135deg, #facc15, #f59e0b); color: #0f172a; border-color: #fef08a;
    box-shadow: 0 8px 20px rgba(245, 158, 11, 0.35);
}
.btn-green {
    background: linear-gradient(135deg, #10b981, #059669); border-color: #6ee7b7;
}
.btn-danger {
    background: rgba(190, 18, 60, 0.85); border-color: rgba(251, 113, 133, 0.65); color: #fff;
}
.btn-tab {
    flex: 1; background: rgba(255, 255, 255, 0.05); border-color: rgba(148, 163, 184, 0.22);
    font-size: 12px; padding: 8px 10px;
}
.btn-tab.active {
    background: linear-gradient(135deg, #0284c7, #0369a1); border-color: #7dd3fc; color: #fff;
}
.btn-chip {
    padding: 6px 9px; min-height: 34px; font-size: 11px; border-radius: 10px;
    background: rgba(255, 255, 255, 0.06); border: 1px solid rgba(148, 163, 184, 0.25);
    color: #e2e8f0; font-weight: 700; cursor: pointer;
}
.btn-chip.active { background: rgba(14, 165, 233, 0.34); border-color: #38bdf8; color: #fff; }
.btn-sm { padding: 6px 10px; min-height: 34px; font-size: 11px; border-radius: 10px; }

/* Inputs & Dark-Mode WebView Select Fix */
.text-input {
    width: 100%; background: rgba(2, 16, 30, 0.92); color: #f0f9ff;
    border: 1px solid rgba(125, 211, 252, 0.35); border-radius: 10px;
    padding: 9px 11px; font-size: 13px; font-weight: 700;
}
select.text-input option {
    background: #06213c;
    color: #f0f9ff;
}
.text-input:focus { outline: 2px solid #38bdf8; border-color: #38bdf8; }

/* Title Splash */
#title-splash { flex-direction: column; justify-content: space-between; text-align: center; padding: calc(18px + var(--safe-t)) calc(18px + var(--safe-r)) calc(20px + var(--safe-b)) calc(18px + var(--safe-l)); }
.splash-logo {
    font-size: clamp(32px, 7.5vw, 66px); font-weight: 900; letter-spacing: 0.04em; line-height: 0.98;
    background: linear-gradient(180deg, #ffffff 10%, #bae6fd 58%, #38bdf8 100%);
    -webkit-background-clip: text; background-clip: text; color: transparent;
    filter: drop-shadow(0 8px 24px rgba(2, 132, 199, 0.55));
    margin: 0;
}
.splash-sub { font-size: clamp(12px, 2.2vw, 15px); letter-spacing: 0.22em; text-transform: uppercase; color: #fde047; font-weight: 800; margin-top: 6px; }

/* HUD */
#hud {
    position: absolute; inset: 0; pointer-events: none; z-index: 20;
    direction: ltr;
    padding: calc(8px + var(--safe-t)) calc(10px + var(--safe-r)) calc(8px + var(--safe-b)) calc(10px + var(--safe-l));
    display: flex; flex-direction: column; justify-content: space-between;
}
.hud-row { display: flex; align-items: flex-start; justify-content: space-between; gap: 8px; width: 100%; }
.hud-box {
    background: rgba(4, 22, 40, 0.72); border: 1px solid rgba(125, 211, 252, 0.28);
    border-radius: 13px; padding: 6px 10px;
    backdrop-filter: blur(8px); -webkit-backdrop-filter: blur(8px);
}
.hud-interactive { pointer-events: auto; }
.hud-icon-btn {
    pointer-events: auto; min-width: 40px; min-height: 40px; border-radius: 12px;
    border: 1px solid rgba(125, 211, 252, 0.32); background: rgba(4, 22, 40, 0.78);
    color: #f8fafc; font-size: 16px; font-weight: 800; display: inline-flex; align-items: center; justify-content: center;
    cursor: pointer; padding: 0 9px;
}
.hud-icon-btn:active { transform: scale(0.92); }
.meter-bg { width: 92px; height: 8px; background: rgba(15, 23, 42, 0.85); border-radius: 999px; overflow: hidden; border: 1px solid rgba(148, 163, 184, 0.28); }
.meter-fill { height: 100%; width: 100%; background: linear-gradient(90deg, #0ea5e9, #34d399); border-radius: 999px; transition: width 0.08s linear; }
.meter-fill-p2 { background: linear-gradient(90deg, #f97316, #facc15); }
.prog-bg { width: 100%; height: 6px; background: rgba(15, 23, 42, 0.7); border-radius: 999px; overflow: hidden; margin-top: 4px; }
.prog-fill { height: 100%; width: 0%; background: linear-gradient(90deg, #38bdf8, #facc15, #34d399); }

/* Bottom Controls */
#bottom-controls { display: flex; align-items: flex-end; justify-content: space-between; width: 100%; gap: 8px; }
.action-cluster { display: flex; align-items: center; gap: 7px; pointer-events: auto; flex-wrap: nowrap; }
.act-btn {
    min-width: calc(56px * var(--btn-scale)); min-height: calc(50px * var(--btn-scale));
    padding: 6px 10px; border-radius: 15px;
    border: 2px solid rgba(125, 211, 252, 0.45);
    background: linear-gradient(180deg, rgba(12, 74, 110, 0.88), rgba(6, 36, 62, 0.94));
    color: #fff; font-weight: 900; font-size: calc(11px * var(--btn-scale));
    display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px;
    cursor: pointer; box-shadow: 0 6px 16px rgba(0, 0, 0, 0.42);
    transition: transform 0.07s ease, box-shadow 0.12s ease;
}
.act-btn:active, .act-btn.ai-ring { transform: scale(0.92); }
.act-btn.ai-ring { border-color: #fde047 !important; box-shadow: 0 0 0 3px #facc15, 0 0 22px rgba(250, 204, 21, 0.85) !important; }
.act-jump { border-color: #7dd3fc; background: linear-gradient(180deg, #0284c7, #0369a1); }
.act-boost { border-color: #6ee7b7; background: linear-gradient(180deg, #059669, #047857); }
.act-speed { border-color: #fde047; background: linear-gradient(180deg, #ca8a04, #a16207); }
.act-kick { border-color: #c4b5fd; background: linear-gradient(180deg, #6d28d9, #5b21b6); }
.act-craft { border-color: #fdba74; background: linear-gradient(180deg, #c2410c, #9a3412); }

/* Mystery Surprise Dock */
.surprise-dock { display: flex; gap: 6px; pointer-events: auto; align-items: center; }
.sup-slot {
    width: 42px; height: 42px; border-radius: 12px;
    background: rgba(6, 26, 46, 0.84); border: 1.5px solid rgba(148, 163, 184, 0.35);
    color: #fff; font-weight: 900; font-size: 11px; position: relative;
    display: flex; align-items: center; justify-content: center; cursor: pointer;
}
.sup-slot.ready { border-color: #facc15; box-shadow: 0 0 12px rgba(250, 204, 21, 0.35); }
.sup-slot .sup-key { position: absolute; top: 2px; left: 4px; font-size: 8px; color: #94a3b8; font-weight: 800; }

/* Left-handed mirror */
body.hud-left #bottom-controls { flex-direction: row-reverse; }

/* Floating Virtual Joystick */
#vjoy-base {
    position: absolute; width: 108px; height: 108px; border-radius: 50%;
    border: 2px solid rgba(125, 211, 252, 0.55); background: rgba(14, 165, 233, 0.14);
    pointer-events: none; z-index: 25; transform: translate(-50%, -50%);
}
#vjoy-knob {
    position: absolute; width: 44px; height: 44px; border-radius: 50%; left: 50%; top: 50%;
    transform: translate(-50%, -50%);
    background: radial-gradient(circle at 35% 35%, #ffffff, #38bdf8);
    box-shadow: 0 4px 14px rgba(0, 0, 0, 0.45);
}

/* Captions, Callouts, Hold-Down */
#caption-bar {
    position: absolute; left: 50%; top: calc(68px + var(--safe-t)); transform: translateX(-50%);
    z-index: 26; pointer-events: none; text-align: center; max-width: 90vw;
    padding: 5px 14px; border-radius: 999px; font-size: 12px; font-weight: 800;
    background: rgba(3, 18, 34, 0.84); border: 1px solid rgba(250, 204, 21, 0.45); color: #fef08a;
}
#callout-banner {
    position: absolute; left: 50%; top: 26%; transform: translateX(-50%);
    z-index: 26; pointer-events: none; text-align: center;
    font-size: clamp(20px, 4vw, 34px); font-weight: 900; letter-spacing: 0.04em;
    color: #fff; text-shadow: 0 4px 18px rgba(0, 0, 0, 0.75);
}
#holddown-ui {
    position: absolute; inset: 0; z-index: 30; pointer-events: auto;
    display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 12px;
    background: rgba(2, 24, 48, 0.45);
}
#toast-bar {
    position: absolute; bottom: calc(82px + var(--safe-b)); left: 50%; transform: translateX(-50%);
    z-index: 60; padding: 8px 16px; border-radius: 999px; font-size: 12px; font-weight: 800;
    background: rgba(5, 22, 39, 0.96); border: 1px solid #38bdf8; color: #fff; pointer-events: none;
    box-shadow: 0 10px 26px rgba(0, 0, 0, 0.5);
}

/* Rotate prompt */
#rotate-prompt {
    position: absolute; inset: 0; z-index: 55;
    display: flex; align-items: center; justify-content: center; padding: 20px;
    background: rgba(2, 12, 24, 0.94); text-align: center;
}

/* Compact landscape mobile (640x360, 568x320) */
@media (max-height: 430px) {
    .modal-card { padding: 12px; }
    .hud-icon-btn { min-width: 38px; min-height: 38px; font-size: 14px; }
    #btn-stop-resume { display: none !important; }
    body.hud-sz-s .act-btn, body.hud-sz-m .act-btn, body.hud-sz-l .act-btn {
        min-width: 48px; min-height: 44px; font-size: 10px; padding: 4px 7px; border-radius: 12px;
    }
    .sup-slot { width: 34px; height: 34px; border-radius: 10px; }
}
@media (min-width: 520px) and (max-width: 680px) {
    #bottom-controls { gap: 4px; }
    .action-cluster { gap: 4px; }
    .surprise-dock { gap: 4px; }
}

/* RTL Support for text cards only (HUD & Canvas stay LTR) */
.rtl-text { direction: rtl; text-align: right; }
.rtl-text ol { padding-right: 20px; padding-left: 0; }
.sticker-card {
    background: rgba(255, 255, 255, 0.05); border: 1px solid rgba(148, 163, 184, 0.25);
    border-radius: 14px; padding: 8px; text-align: center; cursor: pointer;
    transition: transform 0.1s ease, border-color 0.12s ease;
}
.sticker-card:hover { border-color: #38bdf8; transform: translateY(-2px); }
.sticker-card.locked { opacity: 0.45; filter: grayscale(0.85); }
.sticker-svg { width: 100%; height: 48px; display: block; margin: 0 auto 4px; }
.tour-dot {
    width: 11px; height: 11px; border-radius: 50%; border: 1px solid rgba(255, 255, 255, 0.4);
    background: rgba(255, 255, 255, 0.16); cursor: pointer; padding: 0;
}
.tour-dot.active { background: #38bdf8; border-color: #fff; transform: scale(1.25); }
.tour-dot.done { background: #34d399; border-color: #a7f3d0; }
.cover-img { width: 100%; max-width: 310px; border-radius: 14px; border: 2px solid #facc15; box-shadow: 0 12px 30px rgba(0, 0, 0, 0.55); display: block; margin: 0 auto; }
</style>
</head>
<body class="hud-sz-m">
<div id="game-wrap">
    <canvas id="game-canvas" aria-label="Apex Swell surfing game canvas"></canvas>

    <!-- Floating Virtual Joystick -->
    <div id="vjoy-base" class="hidden"><div id="vjoy-knob"></div></div>

    <!-- Live Captions & Callouts -->
    <div id="caption-bar" class="hidden" aria-live="polite"></div>
    <div id="callout-banner" class="hidden" aria-live="polite"></div>
    <div id="toast-bar" class="hidden" aria-live="polite"></div>

    <!-- Hold-Down Breath Mini-Event -->
    <div id="holddown-ui" class="hidden">
        <div class="pill pill-rose" style="font-size:14px;">🫧 HOLD-DOWN!</div>
        <div id="holddown-hint" style="font-size:18px;font-weight:900;text-shadow:0 2px 10px #000;">TAP / SPACE TO BREATHE</div>
        <div class="meter-bg" style="width:220px;height:14px;"><div id="holddown-bar" class="meter-fill" style="background:linear-gradient(90deg,#fb7185,#38bdf8);"></div></div>
        <button id="btn-holddown-tap" class="btn btn-primary" style="min-width:170px;font-size:15px;">BREATHE ▲</button>
    </div>

    <!-- In-Game HUD -->
    <div id="hud" class="hidden">
        <div style="width:100%;">
            <div class="hud-row">
                <!-- Left Score & Hearts -->
                <div class="hud-box" style="min-width:138px;">
                    <div class="flex items-center justify-between gap-2">
                        <span id="hud-score" style="font-size:18px;font-weight:900;color:#fff;">0</span>
                        <span id="hud-combo" class="pill pill-gold" style="padding:2px 7px;font-size:10px;">x1.0</span>
                    </div>
                    <div class="flex items-center justify-between gap-2" style="margin-top:3px;">
                        <span id="hud-hearts" style="display:inline-flex;gap:3px;align-items:center;" aria-label="Hearts"></span>
                        <span id="hud-pearls" style="font-size:11px;font-weight:800;color:#fde047;display:inline-flex;align-items:center;gap:3px;">0</span>
                    </div>
                    <div class="flex items-center gap-2" style="margin-top:4px;">
                        <div class="meter-bg"><div id="hud-boost-bar" class="meter-fill"></div></div>
                        <span id="hud-kts" style="font-size:10px;font-weight:800;color:#7dd3fc;">18 kt</span>
                    </div>
                    <!-- P2 HUD -->
                    <div id="hud-p2-wrap" class="hidden" style="margin-top:4px;padding-top:4px;border-top:1px solid rgba(255,255,255,0.14);">
                        <div class="flex items-center justify-between gap-2" style="font-size:10px;font-weight:800;color:#fdba74;">
                            <span id="hud-p2-score">P2: 0</span>
                            <div class="meter-bg" style="width:58px;height:6px;"><div id="hud-p2-boost-bar" class="meter-fill meter-fill-p2"></div></div>
                        </div>
                    </div>
                </div>

                <!-- Center Stage & Progress -->
                <div class="hud-box text-center" style="flex:1;max-width:310px;">
                    <div class="flex items-center justify-center gap-2" style="font-size:11px;font-weight:800;">
                        <span id="hud-stage">Sultans Atoll</span>
                        <span id="hud-mode-badge" class="pill" style="padding:1px 6px;font-size:9px;">ODYSSEY</span>
                    </div>
                    <div class="prog-bg"><div id="hud-prog-bar" class="prog-fill"></div></div>
                    <div class="flex items-center justify-between" style="font-size:10px;color:#cbd5e1;font-weight:700;margin-top:3px;">
                        <span id="hud-dist">0%</span>
                        <span id="hud-heat-box" class="hidden" style="color:#fde047;">HEAT: 0.0</span>
                        <span id="hud-meg-badge" class="hidden" style="color:#fb7185;display:inline-flex;align-items:center;gap:3px;">
                            <svg width="12" height="10" viewBox="0 0 12 10" aria-hidden="true"><path d="M1 9C3 2 7 1 10 1 8 4 8 6 11 9Z" fill="#fb7185"/></svg>
                            <span id="hud-meg-dist">40m</span>
                        </span>
                        <span id="hud-time">0:00</span>
                    </div>
                </div>

                <!-- Right Utility Controls -->
                <div class="flex items-center gap-1" style="flex-wrap:nowrap;">
                    <button id="btn-audio-prompt" class="hud-icon-btn hidden" aria-label="Tap for sound" title="Enable Sound">🔇</button>
                    <button id="btn-mute" class="hud-icon-btn" aria-label="Toggle Mute" title="Mute / Unmute">🔊</button>
                    <button id="btn-fs" class="hud-icon-btn web-only" aria-label="Fullscreen" title="Fullscreen">⛶</button>
                    <button id="btn-help" class="hud-icon-btn" aria-label="Controls Help" title="Controls">❓</button>
                    <button id="btn-settings-hud" class="hud-icon-btn" aria-label="Settings" title="Settings">⚙️</button>
                    <button id="btn-stop-resume" class="hud-icon-btn" aria-label="Stop or Resume" title="Stop / Resume">⏹</button>
                    <button id="btn-pause" class="hud-icon-btn" aria-label="Pause" title="Pause">⏸</button>
                </div>
            </div>
        </div>

        <!-- Bottom Action Cluster -->
        <div id="bottom-controls">
            <div class="surprise-dock" id="surprise-dock" aria-label="Mystery Surprises">
                <button class="sup-slot" data-slot="0" aria-label="Surprise Slot 1"><span class="sup-key">1</span><span class="sup-ico">—</span></button>
                <button class="sup-slot" data-slot="1" aria-label="Surprise Slot 2"><span class="sup-key">2</span><span class="sup-ico">—</span></button>
                <button class="sup-slot" data-slot="2" aria-label="Surprise Slot 3"><span class="sup-key">3</span><span class="sup-ico">—</span></button>
                <button class="sup-slot" data-slot="3" aria-label="Surprise Slot 4"><span class="sup-key">4</span><span class="sup-ico">—</span></button>
            </div>
            <div class="action-cluster">
                <button id="btn-craft-toggle" class="act-btn act-craft" aria-label="Toggle Eco-Ski"><span id="craft-ico">🚤</span><span id="craft-lbl">SKI</span></button>
                <button id="btn-speed" class="act-btn act-speed" aria-label="Speed Gear"><span>⏩</span><span id="speed-lbl">1.0x</span></button>
                <button id="btn-kickout" class="act-btn act-kick" aria-label="Kick Out"><span>↗</span><span id="kick-lbl">KICK</span></button>
                <button id="btn-boost" class="act-btn act-boost" aria-label="Hydro Boost"><span>⚡</span><span id="boost-lbl">BOOST</span></button>
                <button id="btn-jump" class="act-btn act-jump" aria-label="Jump or Air Trick"><span>▲</span><span id="jump-lbl">JUMP</span></button>
            </div>
        </div>
    </div>

    <!-- Animated Title Splash -->
    <div id="title-splash" class="overlay overlay-soft">
        <div class="flex justify-between items-center w-full" style="max-width:960px;">
            <span class="pill">v1.0.6 · 12 Breaks · 20 Species</span>
            <div class="flex items-center gap-2">
                <button id="btn-splash-install" class="btn btn-sm web-only">📲 Download / Install</button>
                <button id="btn-splash-privacy" class="btn btn-sm">🔒 Privacy</button>
            </div>
        </div>
        <div>
            <h1 class="splash-logo">APEX SWELL</h1>
            <div class="splash-sub">Big Wave Odyssey</div>
            <div class="flex justify-center flex-wrap gap-2" style="margin-top:22px;">
                <button id="btn-splash-play" class="btn btn-primary" style="font-size:16px;padding:12px 28px;">🏄 PLAY</button>
                <button id="btn-splash-resume" class="btn btn-gold hidden" style="font-size:15px;padding:12px 20px;">▶ RESUME RUN</button>
                <button id="btn-splash-menu" class="btn" style="font-size:15px;padding:12px 20px;">⚙️ TOUR &amp; QUIVER</button>
            </div>
            <div style="margin-top:12px;font-size:12px;color:#e0f2fe;font-weight:700;text-shadow:0 2px 8px rgba(0,0,0,0.8);" id="splash-hint">
                Tap PLAY or press Space / Enter · Offline Ready
            </div>
        </div>
        <div style="font-size:11px;color:#cbd5e1;font-weight:700;text-shadow:0 1px 6px #000;">
            12 World Breaks · Thruster / Twin / Quad · 11 Languages · Zero Ads
        </div>
    </div>

    <!-- Main 3-Tab Menu Overlay -->
    <div id="menu-overlay" class="overlay hidden">
        <div class="modal-card">
            <div class="flex justify-between items-center flex-wrap gap-2">
                <div>
                    <h1 style="margin:0;font-size:20px;font-weight:900;color:#fff;">APEX SWELL <span style="font-size:11px;color:#7dd3fc;">v1.0.5</span></h1>
                </div>
                <div class="flex items-center gap-2 flex-wrap">
                    <span class="pill pill-gold" id="menu-pearls">0 Pearls</span>
                    <span class="pill pill-green" id="menu-stars">0 / 36 ⭐</span>
                    <button id="btn-menu-install" class="btn btn-sm web-only">📲 Install</button>
                    <button id="btn-menu-settings" class="btn btn-sm" aria-label="Settings">⚙️</button>
                    <button id="btn-menu-close" class="btn btn-sm" aria-label="Back to Splash">✕</button>
                </div>
            </div>

            <!-- 3 Clean Tabs -->
            <div class="flex gap-2" style="margin:12px 0;">
                <button class="btn btn-tab active" data-tab="play" id="tab-btn-play">🌊 Play &amp; Tour</button>
                <button class="btn btn-tab" data-tab="quiver" id="tab-btn-quiver">🎨 Quiver &amp; Fins</button>
                <button class="btn btn-tab" data-tab="records" id="tab-btn-records">🏆 Scoreboard &amp; Bounties</button>
            </div>

            <!-- TAB 1: PLAY & TOUR -->
            <div id="tab-play">
                <div class="card" style="margin-bottom:10px;background:linear-gradient(135deg,rgba(14,165,233,0.18),rgba(5,28,50,0.9));">
                    <div class="flex justify-between items-center flex-wrap gap-2">
                        <div>
                            <div id="rep-name" style="font-size:17px;font-weight:900;color:#fff;">Sultans Atoll · Maldives</div>
                            <div id="rep-meta" style="font-size:12px;color:#bae6fd;font-weight:700;">RIGHT · REEF · 16–22 ft @ 14s · 29°C · Best: 0</div>
                        </div>
                        <div class="flex items-center gap-1" id="tour-dots"></div>
                    </div>
                    <div class="flex gap-2 flex-wrap" style="margin-top:8px;">
                        <select id="sel-stage" class="text-input" style="flex:1;min-width:170px;" aria-label="Select World Break"></select>
                        <select id="sel-mode" class="text-input" style="flex:1;min-width:155px;" aria-label="Select Game Mode">
                            <option value="odyssey">Odyssey (~5m Crossing)</option>
                            <option value="blitz">Blitz (~1.5m Sprint)</option>
                            <option value="heat">Pro Heat (10-Pt Judge)</option>
                            <option value="daily">Daily Swell (UTC Seed)</option>
                            <option value="zen">Zen (Relaxed Cruise)</option>
                        </select>
                        <select id="sel-lang" class="text-input" style="width:155px;" aria-label="Select Language"></select>
                    </div>
                </div>

                <!-- Launch Buttons -->
                <div id="launch-grid" class="grid grid-2 sm-grid-4 gap-2" style="margin-bottom:10px;">
                    <button id="btn-start-run" class="btn btn-primary" style="font-size:14px;min-height:46px;">🏄 TOW IN &amp; START</button>
                    <button id="btn-auto-preview" class="btn btn-green" style="font-size:13px;min-height:46px;">🤖 AUTO PREVIEW</button>
                    <button id="btn-tutorial" class="btn" style="font-size:13px;min-height:46px;">🎓 30s TUTORIAL</button>
                    <button id="btn-party-2p" class="btn btn-gold" style="font-size:13px;min-height:46px;">👥 2P DUEL</button>
                </div>

                <!-- Active Bounties Preview -->
                <div class="card">
                    <div style="font-size:12px;font-weight:900;color:#fde047;margin-bottom:6px;" id="lbl-bounties-title">🎯 ACTIVE BOUNTIES (+35 Pearls each — banked instantly!)</div>
                    <div id="menu-bounties" class="grid grid-cols-1 sm-grid-3 gap-2"></div>
                </div>
            </div>

            <!-- TAB 2: QUIVER & FINS -->
            <div id="tab-quiver" class="hidden">
                <div class="grid grid-cols-1 sm-grid-2 gap-2" style="margin-bottom:10px;">
                    <div class="card">
                        <div style="font-size:12px;font-weight:900;color:#7dd3fc;margin-bottom:6px;">Fin Setup &amp; Stance</div>
                        <div class="flex gap-1 flex-wrap" id="fin-chips" style="margin-bottom:8px;"></div>
                        <div class="flex gap-2 flex-wrap">
                            <button id="btn-stance-reg" class="btn-chip active">Regular</button>
                            <button id="btn-stance-goofy" class="btn-chip">Goofy</button>
                            <button id="btn-craft-default" class="btn-chip">Start: Board</button>
                        </div>
                    </div>
                    <div class="card">
                        <div style="font-size:12px;font-weight:900;color:#fde047;margin-bottom:6px;">Surf Shop Upgrades (In-Game Pearls)</div>
                        <div id="upgrade-grid" class="grid grid-2 gap-2"></div>
                    </div>
                </div>
                <div class="card" style="margin-bottom:10px;">
                    <div style="font-size:12px;font-weight:900;color:#fff;margin-bottom:6px;">Boards (8 Quiver Models · 12★ unlocks Aurora Crown)</div>
                    <div id="board-grid" class="grid grid-2 sm-grid-4 gap-2"></div>
                </div>
                <div class="grid grid-cols-1 sm-grid-2 gap-2">
                    <div class="card">
                        <div style="font-size:12px;font-weight:900;color:#fff;margin-bottom:6px;">Wetsuits &amp; Outfits</div>
                        <div id="outfit-grid" class="grid grid-2 sm-grid-3 gap-2"></div>
                    </div>
                    <div class="card">
                        <div style="font-size:12px;font-weight:900;color:#fff;margin-bottom:6px;">Board Nose Companions</div>
                        <div id="pet-grid" class="grid grid-2 sm-grid-4 gap-2"></div>
                    </div>
                </div>
            </div>

            <!-- TAB 3: SCOREBOARD, BOUNTIES & STICKER BOOK -->
            <div id="tab-records" class="hidden">
                <div class="card" style="margin-bottom:10px;">
                    <div class="flex justify-between items-center flex-wrap gap-2" style="margin-bottom:8px;">
                        <div style="font-size:14px;font-weight:900;color:#fde047;">🏆 HALL OF FAME &amp; TOUR BENCHMARKS</div>
                        <div class="flex items-center gap-2">
                            <input id="inp-tag" class="text-input" maxlength="12" placeholder="SURFER TAG" style="width:130px;padding:6px 8px;font-size:11px;" aria-label="Surfer Tag">
                            <button id="btn-save-tag" class="btn btn-sm btn-primary">Save</button>
                        </div>
                    </div>
                    <div class="flex gap-1 flex-wrap" id="sb-filters" style="margin-bottom:8px;">
                        <button class="btn-chip active" data-filter="all">All</button>
                        <button class="btn-chip" data-filter="odyssey">Odyssey</button>
                        <button class="btn-chip" data-filter="blitz">Blitz</button>
                        <button class="btn-chip" data-filter="daily">Daily</button>
                    </div>
                    <div id="scoreboard-list" style="display:flex;flex-direction:column;gap:5px;max-height:190px;overflow-y:auto;"></div>
                </div>

                <div class="card">
                    <div class="flex justify-between items-center flex-wrap gap-2" style="margin-bottom:6px;">
                        <div style="font-size:13px;font-weight:900;color:#7dd3fc;">📖 Marine Sticker Book (<span id="sticker-count">0/20</span>)</div>
                        <span style="font-size:11px;color:#cbd5e1;">Tap any unlocked card to hear its ocean voice!</span>
                    </div>
                    <div id="logbook-grid" class="grid grid-2 sm-grid-4 gap-2" style="max-height:220px;overflow-y:auto;"></div>
                </div>
            </div>
        </div>
    </div>

    <!-- Pause / Photo Mode Overlay -->
    <div id="pause-overlay" class="overlay hidden">
        <div class="modal-card modal-sm text-center">
            <h2 style="margin:0 0 8px;font-size:22px;font-weight:900;" id="pause-title">PAUSED</h2>
            <p style="margin:0 0 14px;font-size:12px;color:#cbd5e1;" id="pause-sub">Your run checkpoint is saved automatically.</p>
            <div class="grid grid-2 gap-2">
                <button id="btn-resume" class="btn btn-primary">▶ RESUME</button>
                <button id="btn-photo-mode" class="btn btn-gold">📸 PHOTO COVER</button>
                <button id="btn-restart" class="btn">🔄 RESTART</button>
                <button id="btn-pause-menu" class="btn">🏠 MENU</button>
            </div>
        </div>
    </div>

    <!-- Game Over / Surf Magazine Cover Overlay -->
    <div id="gameover-overlay" class="overlay hidden">
        <div class="modal-card" style="max-width:780px;">
            <div class="grid grid-cols-1 sm-grid-2 gap-3 items-center">
                <div class="text-center">
                    <img id="cover-preview" class="cover-img" alt="Apex Swell Surf Magazine Cover preview">
                    <div class="flex justify-center gap-2 flex-wrap" style="margin-top:10px;">
                        <button id="btn-share-cover" class="btn btn-gold btn-sm">📤 Share Cover</button>
                        <button id="btn-download-cover" class="btn btn-sm">💾 Save PNG</button>
                    </div>
                </div>
                <div>
                    <div class="flex items-center gap-2 flex-wrap" style="margin-bottom:4px;">
                        <span id="go-rank-badge" class="pill pill-gold">🏆 RANK #1</span>
                        <span id="go-rank-gap" class="pill hidden">+0 pts to next</span>
                    </div>
                    <h2 id="go-title" style="margin:4px 0;font-size:24px;font-weight:900;color:#fff;">SESSION COMPLETE</h2>
                    <div id="go-stars" style="font-size:22px;margin:4px 0;">☆☆☆</div>
                    <div class="grid grid-2 gap-2" style="margin:10px 0;">
                        <div class="card"><div style="font-size:10px;color:#94a3b8;">SCORE</div><div id="go-score" style="font-size:18px;font-weight:900;">0</div></div>
                        <div class="card"><div style="font-size:10px;color:#94a3b8;">PEARLS EARNED</div><div id="go-pearls" style="font-size:18px;font-weight:900;color:#fde047;">+0</div></div>
                        <div class="card"><div style="font-size:10px;color:#94a3b8;">BEST HEAT / MAX AIR</div><div id="go-heat" style="font-size:15px;font-weight:900;color:#7dd3fc;">0.0</div></div>
                        <div class="card"><div style="font-size:10px;color:#94a3b8;">TAGGED / ROCKS HIT</div><div id="go-hits" style="font-size:15px;font-weight:900;">0 / 0</div></div>
                    </div>
                    <div class="flex gap-2 flex-wrap">
                        <button id="btn-go-again" class="btn btn-primary" style="flex:1;">🔄 SURF AGAIN</button>
                        <button id="btn-go-next" class="btn btn-green" style="flex:1;">➡ NEXT STOP</button>
                        <button id="btn-go-shop" class="btn">🎨 SHOP</button>
                        <button id="btn-go-menu" class="btn">🏠 MENU</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Settings Overlay -->
    <div id="settings-overlay" class="overlay hidden">
        <div class="modal-card modal-sm">
            <div class="flex justify-between items-center" style="margin-bottom:10px;">
                <h2 style="margin:0;font-size:18px;font-weight:900;">⚙️ SETTINGS &amp; SYNC</h2>
                <button id="btn-settings-close" class="btn btn-sm">✕</button>
            </div>
            <div class="flex flex-col gap-2">
                <div class="card flex justify-between items-center">
                    <span style="font-size:13px;font-weight:700;">Graphics Quality</span>
                    <div class="flex gap-1">
                        <button class="btn-chip" data-gfx="low">Low</button>
                        <button class="btn-chip active" data-gfx="auto">Auto</button>
                        <button class="btn-chip" data-gfx="high">High</button>
                    </div>
                </div>
                <div class="card flex justify-between items-center">
                    <span style="font-size:13px;font-weight:700;">Touch Button Size</span>
                    <div class="flex gap-1">
                        <button class="btn-chip" data-sz="s">S</button>
                        <button class="btn-chip active" data-sz="m">M</button>
                        <button class="btn-chip" data-sz="l">L</button>
                    </div>
                </div>
                <div class="card flex justify-between items-center flex-wrap gap-2">
                    <button id="btn-set-lefthand" class="btn-chip">Left-Hand HUD: OFF</button>
                    <button id="btn-set-haptics" class="btn-chip active">Haptics: ON</button>
                    <button id="btn-set-tts" class="btn-chip active">Voice TTS: ON</button>
                    <button id="btn-set-gyro" class="btn-chip">Gyro Tilt: OFF</button>
                </div>
                <!-- Sync & Backup -->
                <div class="card">
                    <div style="font-size:12px;font-weight:900;color:#7dd3fc;margin-bottom:6px;">🔄 Backup / Sync (APEX3: &amp; .JSON)</div>
                    <div class="flex gap-2 flex-wrap" style="margin-bottom:6px;">
                        <button id="btn-sync-export" class="btn btn-sm btn-primary">Copy APEX3 Code</button>
                        <button id="btn-json-export" class="btn btn-sm">Export .JSON</button>
                        <label class="btn btn-sm" style="cursor:pointer;">Import .JSON<input id="input-json-import" type="file" accept=".json,application/json,text/plain,*/*" class="hidden"></label>
                    </div>
                    <div class="flex gap-2">
                        <input id="inp-sync-code" class="text-input" placeholder="Paste APEX3:... code" style="font-size:11px;">
                        <button id="btn-sync-import" class="btn btn-sm btn-green">Import</button>
                    </div>
                </div>
                <div class="flex justify-between items-center flex-wrap gap-2" style="margin-top:4px;">
                    <button id="btn-set-privacy" class="btn btn-sm">🔒 Privacy Policy</button>
                    <button id="btn-set-install" class="btn btn-sm web-only">📲 Download / Install</button>
                    <button id="btn-reset-save" class="btn btn-sm btn-danger">🗑 Reset Progress</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Help / Controls Overlay -->
    <div id="help-overlay" class="overlay hidden">
        <div class="modal-card modal-sm">
            <div class="flex justify-between items-center" style="margin-bottom:8px;">
                <h2 style="margin:0;font-size:18px;font-weight:900;">❓ CONTROLS</h2>
                <button id="btn-help-close" class="btn btn-sm">✕</button>
            </div>
            <div class="grid grid-1 sm-grid-2 gap-2" style="font-size:12px;line-height:1.5;">
                <div class="card"><b>Mobile / Touch:</b><br>Left thumb: Floating joystick<br>Right buttons: Jump, Boost, Kick Out, Speed Gear (`1.0x / 1.35x / 1.7x`)<br>Swipe airborne for tricks!</div>
                <div class="card"><b>PC / Keyboard:</b><br><code>WASD</code> / Arrows: Carve &amp; Trim<br><code>Space</code>: Jump / Air Trick / Hold-Down Breath<br><code>Shift</code>: Hydro Boost<br><code>Q</code>: Kick Out · <code>F</code>: Speed · <code>B</code>: Eco-Ski · <code>1–4</code>: Surprises</div>
                <div class="card"><b>Colorblind-Safe Cues:</b><br><span style="color:#fb7185;">▲ Red Triangle</span> = Solid Rock Danger<br><span style="color:#facc15;">◆ Gold Diamond</span> = Smash Debris/Buoy<br><span style="color:#2dd4bf;">◌ Teal Dashed</span> = Tag Marine Life</div>
                <div class="card"><b>Gamepad:</b><br>Left Stick: Steer · <code>A</code>: Jump<br><code>RT</code>: Boost · <code>X</code>: Speed · <code>Y</code>: Kick Out<br><code>Start</code>: Pause</div>
            </div>
        </div>
    </div>

    <!-- Privacy Policy Modal -->
    <div id="privacy-overlay" class="overlay hidden">
        <div class="modal-card modal-sm">
            <div class="flex justify-between items-center" style="margin-bottom:8px;">
                <h2 style="margin:0;font-size:18px;font-weight:900;">🔒 PRIVACY POLICY</h2>
                <button id="btn-privacy-close" class="btn btn-sm">✕</button>
            </div>
            <div style="font-size:12px;line-height:1.6;color:#e2e8f0;" id="privacy-body">
                <p><b>Apex Swell: Big Wave Odyssey (v1.0.5)</b> respects your privacy.</p>
                <p>• <b>No Data Collected or Shared:</b> We do not collect, transmit, or sell personal information, location, analytics, or advertising IDs.</p>
                <p>• <b>Offline Local Storage:</b> High scores, unlocked boards, marine stickers, and settings are stored strictly on your device (<code>localStorage</code> / native Preferences).</p>
                <p>• <b>Delete Your Data Anytime:</b> Use <b>Settings → Reset Progress</b> (two-tap confirmation) to permanently erase all local data.</p>
                <p>• <b>Zero Ads &amp; Zero Trackers:</b> No third-party ad SDKs or external trackers are bundled.</p>
            </div>
        </div>
    </div>

    <!-- Download & Install Hub (Web-Only) -->
    <div id="install-overlay" class="overlay hidden">
        <div class="modal-card modal-sm">
            <div class="flex justify-between items-center" style="margin-bottom:8px;">
                <h2 style="margin:0;font-size:18px;font-weight:900;">📲 DOWNLOAD &amp; PLAY ANYWHERE</h2>
                <button id="btn-install-close" class="btn btn-sm">✕</button>
            </div>
            <div class="grid grid-2 sm-grid-3 gap-2" style="margin-bottom:10px;">
                <button id="btn-inst-pwa" class="btn btn-primary btn-sm">📲 Install App</button>
                <button id="btn-inst-offline" class="btn btn-green btn-sm">💾 Save Offline File</button>
                <button id="btn-inst-link" class="btn btn-sm">🔗 Copy Play Link</button>
            </div>
            <div class="grid grid-2 sm-grid-3 gap-1" style="margin-bottom:8px;">
                <button class="btn-chip active" data-dev="android">Android</button>
                <button class="btn-chip" data-dev="ios">iPhone / iPad</button>
                <button class="btn-chip" data-dev="pc">PC / Mac</button>
            </div>
            <div id="install-guide-body" class="card" style="font-size:12px;line-height:1.6;"></div>
        </div>
    </div>

    <!-- Portrait Rotate Prompt -->
    <div id="rotate-prompt" class="hidden">
        <div class="modal-card modal-sm">
            <div style="font-size:40px;margin-bottom:8px;">📱↻</div>
            <h2 style="margin:0 0 6px;">Rotate to Landscape</h2>
            <p style="font-size:12px;color:#cbd5e1;margin:0 0 12px;">Apex Swell shines in widescreen ocean view.</p>
            <button id="btn-rotate-dismiss" class="btn btn-primary btn-sm">Play Anyway</button>
        </div>
    </div>
</div>

<script>
(() => {
'use strict';

// =========================================================================
// 0. POLYFILLS & CAPACITOR 8 NATIVE BRIDGE
// =========================================================================
if (typeof CanvasRenderingContext2D !== 'undefined' && !CanvasRenderingContext2D.prototype.roundRect) {
    CanvasRenderingContext2D.prototype.roundRect = function (x, y, w, h, r) {
        const rr = Math.min(Array.isArray(r) ? r[0] : (r || 0), Math.abs(w) / 2, Math.abs(h) / 2);
        this.moveTo(x + rr, y);
        this.arcTo(x + w, y, x + w, y + h, rr);
        this.arcTo(x + w, y + h, x, y + h, rr);
        this.arcTo(x, y + h, x, y, rr);
        this.arcTo(x, y, x + w, y, rr);
        this.closePath();
        return this;
    };
}

const Cap = window.Capacitor || null;
const IS_NATIVE_APP = !!(Cap && typeof Cap.isNativePlatform === 'function' && Cap.isNativePlatform());
if (IS_NATIVE_APP) {
    document.querySelectorAll('.web-only').forEach(el => el.classList.add('hidden'));
}

const NativeBridge = {
    plugin(name) {
        try { return (Cap && Cap.Plugins && Cap.Plugins[name]) ? Cap.Plugins[name] : null; }
        catch { return null; }
    },
    async initNativeUI() {
        if (!IS_NATIVE_APP) return;
        try {
            const sys = this.plugin('SystemBars');
            if (sys && sys.hide) await sys.hide();
            else {
                const sb = this.plugin('StatusBar');
                if (sb && sb.hide) await sb.hide();
            }
        } catch {}
        try {
            const ka = this.plugin('KeepAwake');
            if (ka && ka.keepAwake) await ka.keepAwake();
        } catch {}
    },
    async savePref(k, v) {
        const p = this.plugin('Preferences');
        if (p && p.set) { try { await p.set({ key: k, value: v }); } catch {} }
    },
    async loadPref(k) {
        const p = this.plugin('Preferences');
        if (p && p.get) {
            try { const r = await p.get({ key: k }); return r ? r.value : null; } catch { return null; }
        }
        return null;
    },
    async removePref(k) {
        const p = this.plugin('Preferences');
        if (p && p.remove) { try { await p.remove({ key: k }); } catch {} }
    },
    haptic(type = 'light') {
        if (!saveData.settings.haptics) return;
        const h = this.plugin('Haptics');
        if (h && h.impact) {
            try { h.impact({ style: type === 'heavy' ? 'HEAVY' : (type === 'med' ? 'MEDIUM' : 'LIGHT') }); return; } catch {}
        }
        if (navigator.vibrate) {
            try { navigator.vibrate(type === 'heavy' ? 45 : (type === 'med' ? 22 : 10)); } catch {}
        }
    },
    async speak(text, lang) {
        const tts = this.plugin('TextToSpeech');
        if (tts && tts.speak) {
            try { await tts.speak({ text, lang, rate: 1.0 }); return true; } catch {}
        }
        return false;
    },
    async shareFileBase64(filename, base64Data, title, text) {
        const fs = this.plugin('Filesystem');
        const sh = this.plugin('Share');
        if (fs && sh && fs.writeFile && sh.share) {
            try {
                const res = await fs.writeFile({ path: filename, data: base64Data, directory: 'CACHE' });
                await sh.share({ title, text, url: res.uri, dialogTitle: title });
                return true;
            } catch (e) {
                if (e && /cancel/i.test(String(e.message || e))) return true;
                return false;
            }
        }
        return false;
    },
    async shareTextFile(filename, utf8Content, title) {
        const fs = this.plugin('Filesystem');
        const sh = this.plugin('Share');
        if (fs && sh && fs.writeFile && sh.share) {
            try {
                const res = await fs.writeFile({ path: filename, data: utf8Content, directory: 'CACHE', encoding: 'utf8' });
                await sh.share({ title, url: res.uri, dialogTitle: title });
                return true;
            } catch (e) {
                if (e && /cancel/i.test(String(e.message || e))) return true;
                return false;
            }
        }
        return false;
    },
    bindBackButton(handler) {
        const app = this.plugin('App');
        if (app && app.addListener) {
            try { app.addListener('backButton', handler); } catch {}
        }
    },
    exitApp() {
        const app = this.plugin('App');
        if (app && app.exitApp) { try { app.exitApp(); } catch {} }
    }
};

// =========================================================================
// 1. COMPLETE GAME DATA (11 LANGUAGES, 12 BREAKS, 20 SPECIES, QUIVER)
// =========================================================================
const SAVE_KEY = 'apex_swell_save_v105';
const SPEED_GEARS = [
    { mul: 1.0, lbl: '1.0x', scoreMul: 1.0, name: 'CRUISE' },
    { mul: 1.35, lbl: '1.35x', scoreMul: 1.25, name: 'FAST' },
    { mul: 1.7, lbl: '1.7x', scoreMul: 1.55, name: 'HYPER' }
];

const LANGS = [
    { code: 'en', label: 'English (Full)', tts: 'en-US', rtl: false },
    { code: 'zh', label: '中文 (Core UI)', tts: 'zh-CN', rtl: false },
    { code: 'es', label: 'Español (Key UI)', tts: 'es-ES', rtl: false },
    { code: 'pt', label: 'Português (Key UI)', tts: 'pt-BR', rtl: false },
    { code: 'fr', label: 'Français (Key UI)', tts: 'fr-FR', rtl: false },
    { code: 'ja', label: '日本語 (Key UI)', tts: 'ja-JP', rtl: false },
    { code: 'hi', label: 'हिन्दी (Key UI)', tts: 'hi-IN', rtl: false },
    { code: 'id', label: 'Bahasa (Key UI)', tts: 'id-ID', rtl: false },
    { code: 'ko', label: '한국어 (Key UI)', tts: 'ko-KR', rtl: false },
    { code: 'de', label: 'Deutsch (Key UI)', tts: 'de-DE', rtl: false },
    { code: 'ar', label: 'العربية (RTL)', tts: 'ar-SA', rtl: true }
];

const I18N = {
    en: { play: 'PLAY', resume: 'RESUME', start: 'TOW IN & START', paused: 'PAUSED', ski: 'SKI', board: 'BOARD', privacy: 'PRIVACY POLICY', complete: 'SESSION COMPLETE' },
    zh: { play: '开始冲浪', resume: '继续', start: '拖曳出发', paused: '已暂停', ski: '水上摩托', board: '冲浪板', privacy: '隐私政策', complete: '冲浪完成' },
    es: { play: 'JUGAR', resume: 'REANUDAR', start: 'REMOLCAR Y SALIR', paused: 'PAUSADO', ski: 'MOTO', board: 'TABLA', privacy: 'PRIVACIDAD', complete: 'SESIÓN LISTA' },
    pt: { play: 'JOGAR', resume: 'RETOMAR', start: 'REBOCAR E IR', paused: 'PAUSADO', ski: 'JET', board: 'PRANCHA', privacy: 'PRIVACIDADE', complete: 'SESSÃO CONCLUÍDA' },
    fr: { play: 'JOUER', resume: 'REPRENDRE', start: 'TRACTER & PARTIR', paused: 'PAUSE', ski: 'SCOOTER', board: 'PLANCHE', privacy: 'CONFIDENTIALITÉ', complete: 'SESSION TERMINÉE' },
    ja: { play: 'プレイ', resume: '再開', start: 'トウイン開始', paused: '一時停止', ski: 'スキー', board: 'ボード', privacy: 'プライバシー', complete: 'セッション完了' },
    hi: { play: 'खेलें', resume: 'जारी रखें', start: 'शुरू करें', paused: 'रुका हुआ', ski: 'स्की', board: 'बोर्ड', privacy: 'गोपनीयता', complete: 'सत्र समाप्त' },
    id: { play: 'MAIN', resume: 'LANJUT', start: 'MULAI OMBAK', paused: 'JEDA', ski: 'SKI', board: 'PAPAN', privacy: 'PRIVASI', complete: 'SESI SELESAI' },
    ko: { play: '플레이', resume: '계속', start: '토우인 시작', paused: '일시정지', ski: '스키', board: '보드', privacy: '개인정보', complete: '세션 완료' },
    de: { play: 'SPIELEN', resume: 'WEITER', start: 'STARTEN', paused: 'PAUSIERT', ski: 'SKI', board: 'BOARD', privacy: 'DATENSCHUTZ', complete: 'RUN BEENDET' },
    ar: { play: 'العب', resume: 'متابعة', start: 'انطلاق', paused: 'إيقاف مؤقت', ski: 'جيت سكي', board: 'لوح', privacy: 'الخصوصية', complete: 'اكتملت الجلسة' }
};

const STAGES = [
    { id: 'maldives', name: 'Sultans Atoll', country: 'Maldives', dir: 'R', breakType: 'REEF', ft: '16–22 ft', period: '14s', tempC: 29, baseKts: 17, speedMul: 0.92, sky: ['#0ea5e9', '#38bdf8', '#fde68a'], water: ['#06b6d4', '#0284c7', '#064e63'], isTropical: true, isCold: false, landmark: 'maldives' },
    { id: 'pipeline', name: 'Banzai Pipeline', country: 'Hawaii, USA', dir: 'L', breakType: 'SLAB', ft: '22–34 ft', period: '16s', tempC: 25, baseKts: 23, speedMul: 1.08, sky: ['#0284c7', '#38bdf8', '#fef08a'], water: ['#0ea5e9', '#0369a1', '#082f49'], isTropical: true, isCold: false, landmark: 'pipeline' },
    { id: 'nazare', name: 'Nazaré Canyon', country: 'Portugal', dir: 'A', breakType: 'A-FRAME', ft: '48–70 ft', period: '19s', tempC: 14, baseKts: 35, speedMul: 1.24, sky: ['#334155', '#64748b', '#cbd5e1'], water: ['#0f766e', '#115e59', '#042f2e'], isTropical: false, isCold: true, landmark: 'nazare' },
    { id: 'uluwatu', name: 'Uluwatu Cliff', country: 'Indonesia', dir: 'L', breakType: 'REEF', ft: '18–28 ft', period: '15s', tempC: 27, baseKts: 20, speedMul: 1.0, sky: ['#7c2d12', '#f97316', '#fde047'], water: ['#0284c7', '#0f766e', '#042f2e'], isTropical: true, isCold: false, landmark: 'uluwatu' },
    { id: 'jbay', name: 'Jeffreys Bay', country: 'South Africa', dir: 'R', breakType: 'POINT', ft: '20–30 ft', period: '15s', tempC: 18, baseKts: 22, speedMul: 1.05, sky: ['#0369a1', '#7dd3fc', '#fef9c3'], water: ['#0284c7', '#075985', '#0c4a6e'], isTropical: false, isCold: false, landmark: 'jbay' },
    { id: 'teahupoo', name: 'Teahupo’o', country: 'Tahiti', dir: 'L', breakType: 'SLAB', ft: '24–38 ft', period: '17s', tempC: 26, baseKts: 26, speedMul: 1.12, sky: ['#065f46', '#0ea5e9', '#bae6fd'], water: ['#0891b2', '#0e7490', '#042f2e'], isTropical: true, isCold: false, landmark: 'teahupoo' },
    { id: 'mavericks', name: 'Mavericks', country: 'California, USA', dir: 'R', breakType: 'SLAB', ft: '30–48 ft', period: '18s', tempC: 11, baseKts: 28, speedMul: 1.16, sky: ['#1e293b', '#475569', '#94a3b8'], water: ['#0f4c5c', '#1e3a5f', '#071c2b'], isTropical: false, isCold: true, landmark: 'mavericks' },
    { id: 'hossegor', name: 'Hossegor', country: 'France', dir: 'A', breakType: 'A-FRAME', ft: '18–28 ft', period: '14s', tempC: 17, baseKts: 21, speedMul: 1.02, sky: ['#0284c7', '#bae6fd', '#fed7aa'], water: ['#0284c7', '#0369a1', '#0c4a6e'], isTropical: false, isCold: false, landmark: 'hossegor' },
    { id: 'bells', name: 'Bells Beach', country: 'Australia', dir: 'R', breakType: 'POINT', ft: '20–32 ft', period: '16s', tempC: 16, baseKts: 22, speedMul: 1.04, sky: ['#0c4a6e', '#38bdf8', '#fde68a'], water: ['#0369a1', '#075985', '#082f49'], isTropical: false, isCold: false, landmark: 'bells' },
    { id: 'chicama', name: 'Chicama', country: 'Peru', dir: 'L', breakType: 'POINT', ft: '14–22 ft', period: '14s', tempC: 19, baseKts: 18, speedMul: 0.94, sky: ['#92400e', '#f59e0b', '#fef08a'], water: ['#0e7490', '#0369a1', '#0c4a6e'], isTropical: false, isCold: false, landmark: 'chicama' },
    { id: 'kovalam', name: 'Kovalam', country: 'India', dir: 'R', breakType: 'REEF', ft: '12–18 ft', period: '13s', tempC: 28, baseKts: 17, speedMul: 0.90, sky: ['#ea580c', '#fb923c', '#fef08a'], water: ['#0891b2', '#0284c7', '#064e63'], isTropical: true, isCold: false, landmark: 'kovalam' },
    { id: 'reykjanes', name: 'Reykjanes', country: 'Iceland', dir: 'L', breakType: 'SLAB', ft: '22–36 ft', period: '17s', tempC: 2, baseKts: 25, speedMul: 1.10, sky: ['#020617', '#0f172a', '#134e4a'], water: ['#0e7490', '#082f49', '#020617'], isTropical: false, isCold: true, landmark: 'iceland' }
];

const BOARDS = [
    { id: 'short', name: 'Apex Short', cost: 0, color: '#38bdf8', stripe: '#ffffff', spd: 1.0, carve: 1.0, width: 1.0 },
    { id: 'fish', name: 'Twin Fish', cost: 60, color: '#fde047', stripe: '#0284c7', spd: 1.06, carve: 1.08, width: 1.25 },
    { id: 'long', name: 'Classic Long', cost: 90, color: '#fb7185', stripe: '#fef08a', spd: 0.96, carve: 0.95, width: 1.4 },
    { id: 'gun', name: 'Canyon Gun', cost: 140, color: '#f8fafc', stripe: '#ef4444', spd: 1.14, carve: 0.96, width: 0.92 },
    { id: 'foil', name: 'Hydro Foil', cost: 220, color: '#34d399', stripe: '#064e3b', spd: 1.18, carve: 1.12, width: 0.95 },
    { id: 'tiki', name: 'Ancient Tiki', cost: 180, color: '#d97706', stripe: '#fef3c7', spd: 1.05, carve: 1.04, width: 1.15 },
    { id: 'neon', name: 'Biolum Neon', cost: 260, color: '#a855f7', stripe: '#22d3ee', spd: 1.16, carve: 1.16, width: 1.0 },
    { id: 'aurora', name: '👑 Aurora Crown', cost: 0, reqStars: 12, color: '#22d3ee', stripe: '#fde047', spd: 1.22, carve: 1.22, width: 1.05 }
];

const FINS = [
    { id: 'thruster', name: 'Thruster (3)', desc: 'Balanced snaps', carve: 1.06, spd: 1.0, barrel: 1.0 },
    { id: 'twin', name: 'Twin (2)', desc: 'Fast loose glide', carve: 1.12, spd: 1.08, barrel: 0.92 },
    { id: 'quad', name: 'Quad (4)', desc: 'Barrel lock', carve: 1.0, spd: 1.05, barrel: 1.18 }
];

const OUTFITS = [
    { id: 'pro', name: 'Apex Pro', cost: 0, suit: '#0f172a', accent: '#38bdf8' },
    { id: 'coral', name: 'Coral Reef', cost: 50, suit: '#be123c', accent: '#fde047' },
    { id: 'kelp', name: 'Kelp Emerald', cost: 80, suit: '#065f46', accent: '#34d399' },
    { id: 'solar', name: 'Solar Gold', cost: 120, suit: '#b45309', accent: '#fef08a' },
    { id: 'arctic', name: 'Arctic 6mm', cost: 150, suit: '#1e293b', accent: '#94a3b8' },
    { id: 'prism', name: 'Neon Prism', cost: 200, suit: '#581c87', accent: '#22d3ee' }
];

const PETS = [
    { id: 'none', name: 'Solo Nose', cost: 0, perk: 'No pet' },
    { id: 'turtle', name: 'Baby Turtle', cost: 75, perk: '+18% Pearl magnet' },
    { id: 'puffin', name: 'Puffin Radar', cost: 95, perk: 'Early shark sonar' },
    { id: 'crab', name: 'Mini Crab', cost: 110, perk: '7.2s Shield · 20% Block' }
];

const SHOP_UPGRADES = [
    { id: 'wax', name: 'Wax Grip', base: 40, max: 5 },
    { id: 'flex', name: 'Carbon Flex', base: 50, max: 5 },
    { id: 'fin', name: 'Fin Thrust', base: 55, max: 5 },
    { id: 'shield', name: 'Shield Cap', base: 65, max: 5 }
];

const CREATURE_DEFS = [
    { id: 'dolphin', name: 'Bottlenose Dolphin', fact: 'Rides wave bow wakes.', freq: 920 },
    { id: 'turtle', name: 'Green Sea Turtle', fact: 'Navigates thousands of km.', freq: 340 },
    { id: 'manta', name: 'Giant Manta Ray', fact: 'Glides up to 7m wingspan.', freq: 260 },
    { id: 'whale', name: 'Humpback Whale', fact: 'Breach launches surfers!', freq: 180 },
    { id: 'bluewhale', name: 'Blue Whale', fact: 'Largest animal ever known.', freq: 110 },
    { id: 'orca', name: 'Orca', fact: 'Apex ocean pod hunter.', freq: 480 },
    { id: 'shark', name: 'Reef Shark', fact: 'Tag with Boost for bonus.', freq: 210 },
    { id: 'whaleshark', name: 'Whale Shark', fact: 'Gentle spotted filter giant.', freq: 165 },
    { id: 'jelly', name: 'Moon Jellyfish', fact: 'Translucent glowing drifter.', freq: 620 },
    { id: 'octopus', name: 'Reef Octopus', fact: 'Three hearts & camo skin.', freq: 390 },
    { id: 'seal', name: 'Harbor Seal', fact: 'Playful coastal kelp diver.', freq: 520 },
    { id: 'otter', name: 'Sea Otter', fact: 'Holds paws while floating.', freq: 680 },
    { id: 'walrus', name: 'Arctic Walrus', fact: 'Twin tusks break sea ice.', freq: 145 },
    { id: 'narwhal', name: 'Arctic Narwhal', fact: 'Unicorn horn sensory tusk.', freq: 760 },
    { id: 'beluga', name: 'Beluga Whale', fact: 'Canary of the icy sea.', freq: 840 },
    { id: 'marlin', name: 'Blue Marlin', fact: 'Sprints past 80 km/h.', freq: 560 },
    { id: 'flying', name: 'Flying Fish', fact: 'Glides 200m over swell.', freq: 1120 },
    { id: 'albatross', name: 'Albatross', fact: 'Soars above wave crests.', freq: 1040 },
    { id: 'ray', name: 'Spotted Eagle Ray', fact: 'Leaps cleanly off troughs.', freq: 430 },
    { id: 'baitball', name: 'Silver Baitball', fact: 'Shimmering reef school.', freq: 700 }
];

const BOUNTY_POOL = [
    { id: 'tags', text: 'Tag 3 Marine Species', target: 3, reward: 35 },
    { id: 'barrel', text: 'Exit 1 Hollow Barrel', target: 1, reward: 35 },
    { id: 'debris', text: 'Smash 2 Floating Debris', target: 2, reward: 35 },
    { id: 'air', text: 'Land 3 Aerial Tricks', target: 3, reward: 35 },
    { id: 'rescue', text: 'Cut 1 Ghost Net Rescue', target: 1, reward: 35 }
];

const TOUR_BENCHMARKS = [
    { tag: 'KAI_HI', score: 6800, mode: 'odyssey', stage: 'pipeline' },
    { tag: 'SOFIA_PT', score: 5600, mode: 'odyssey', stage: 'nazare' },
    { tag: 'ARIA_MV', score: 4200, mode: 'odyssey', stage: 'maldives' },
    { tag: 'ZACK_AU', score: 3400, mode: 'odyssey', stage: 'bells' },
    { tag: 'HANA_JP', score: 2600, mode: 'blitz', stage: 'uluwatu' },
    { tag: 'DEV_IN', score: 1950, mode: 'blitz', stage: 'kovalam' },
    { tag: 'MATEO_PE', score: 1450, mode: 'daily', stage: 'chicama' },
    { tag: 'FREYA_IS', score: 950, mode: 'blitz', stage: 'reykjanes' }
];

function defaultSave() {
    return {
        updatedAt: Date.now(),
        tag: 'SURFER',
        pearls: 120,
        lang: 'en',
        stageIdx: 0,
        mode: 'odyssey',
        board: 'short',
        fin: 'thruster',
        outfit: 'pro',
        pet: 'none',
        stance: 'regular',
        startCraft: 'board',
        ownedBoards: ['short'],
        ownedOutfits: ['pro'],
        ownedPets: ['none'],
        upgrades: { wax: 0, flex: 0, fin: 0, shield: 0 },
        unlockedCreatures: [],
        starsByStage: {},
        bestByStageMode: {},
        scoreboard: [],
        ghostByStage: {},
        bounties: [],
        checkpoint: null,
        settings: { gfx: 'auto', hudSize: 'm', leftHand: false, haptics: true, tts: true, gyro: false, muted: false }
    };
}

let saveData = defaultSave();

function sanitizeTag(raw) {
    return String(raw || 'SURFER').replace(/[^a-zA-Z0-9_\- ]/g, '').trim().slice(0, 12).toUpperCase() || 'SURFER';
}
function escapeHtml(s) {
    return String(s).replace(/[&<>"']/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[ch]));
}
function validId(arr, id, fallback) {
    return arr.some(x => x.id === id) ? id : fallback;
}
function getTotalStars() {
    return Object.values(saveData.starsByStage || {}).reduce((a, b) => a + Math.max(0, Math.min(3, Number(b) || 0)), 0);
}
function sanitizeLoadedSave(raw) {
    const d = defaultSave();
    if (!raw || typeof raw !== 'object') return d;
    d.updatedAt = Number.isFinite(raw.updatedAt) ? raw.updatedAt : Date.now();
    d.tag = sanitizeTag(raw.tag);
    d.pearls = Math.max(0, Math.min(999999, Math.floor(Number(raw.pearls) || 0)));
    d.lang = LANGS.some(l => l.code === raw.lang) ? raw.lang : 'en';
    d.stageIdx = Math.max(0, Math.min(STAGES.length - 1, Math.floor(Number(raw.stageIdx) || 0)));
    d.mode = ['odyssey', 'blitz', 'heat', 'daily', 'zen'].includes(raw.mode) ? raw.mode : 'odyssey';
    d.ownedBoards = Array.isArray(raw.ownedBoards) ? [...new Set(['short', ...raw.ownedBoards.filter(id => BOARDS.some(b => b.id === id))])] : ['short'];
    d.ownedOutfits = Array.isArray(raw.ownedOutfits) ? [...new Set(['pro', ...raw.ownedOutfits.filter(id => OUTFITS.some(o => o.id === id))])] : ['pro'];
    d.ownedPets = Array.isArray(raw.ownedPets) ? [...new Set(['none', ...raw.ownedPets.filter(id => PETS.some(p => p.id === id))])] : ['none'];
    d.board = validId(BOARDS, raw.board, 'short');
    if (!d.ownedBoards.includes(d.board)) d.board = 'short';
    d.fin = validId(FINS, raw.fin, 'thruster');
    d.outfit = validId(OUTFITS, raw.outfit, 'pro');
    if (!d.ownedOutfits.includes(d.outfit)) d.outfit = 'pro';
    d.pet = validId(PETS, raw.pet, 'none');
    if (!d.ownedPets.includes(d.pet)) d.pet = 'none';
    d.stance = raw.stance === 'goofy' ? 'goofy' : 'regular';
    d.startCraft = raw.startCraft === 'ski' ? 'ski' : 'board';
    if (raw.upgrades && typeof raw.upgrades === 'object') {
        SHOP_UPGRADES.forEach(u => {
            d.upgrades[u.id] = Math.max(0, Math.min(u.max, Math.floor(Number(raw.upgrades[u.id]) || 0)));
        });
    }
    d.unlockedCreatures = Array.isArray(raw.unlockedCreatures) ? [...new Set(raw.unlockedCreatures.filter(id => CREATURE_DEFS.some(c => c.id === id)))] : [];
    if (raw.starsByStage && typeof raw.starsByStage === 'object') {
        STAGES.forEach(st => {
            const v = Math.floor(Number(raw.starsByStage[st.id]) || 0);
            if (v > 0) d.starsByStage[st.id] = Math.min(3, v);
        });
    }
    if (raw.bestByStageMode && typeof raw.bestByStageMode === 'object') {
        Object.keys(raw.bestByStageMode).slice(0, 80).forEach(k => {
            const v = Number(raw.bestByStageMode[k]);
            if (Number.isFinite(v) && v >= 0) d.bestByStageMode[k] = Math.floor(v);
        });
    }
    if (Array.isArray(raw.scoreboard)) {
        d.scoreboard = raw.scoreboard.slice(0, 40).filter(e => e && Number.isFinite(e.score)).map(e => ({
            tag: sanitizeTag(e.tag),
            score: Math.max(0, Math.floor(e.score)),
            mode: ['odyssey', 'blitz', 'heat', 'daily', 'zen'].includes(e.mode) ? e.mode : 'odyssey',
            stage: validId(STAGES, e.stage, 'maldives')
        }));
    }
    if (raw.ghostByStage && typeof raw.ghostByStage === 'object') {
        STAGES.forEach(st => {
            const arr = raw.ghostByStage[st.id];
            if (Array.isArray(arr) && arr.length >= 2) {
                d.ghostByStage[st.id] = arr.slice(0, 80).filter(v => Number.isFinite(v)).map(v => Math.max(0, Math.min(1, v)));
            }
        });
    }
    if (Array.isArray(raw.bounties)) {
        d.bounties = raw.bounties.filter(b => b && BOUNTY_POOL.some(bp => bp.id === b.id)).slice(0, 3).map(b => ({
            id: b.id, prog: Math.max(0, Math.floor(Number(b.prog) || 0)), done: !!b.done
        }));
    }
    if (raw.checkpoint && typeof raw.checkpoint === 'object' && Number.isFinite(raw.checkpoint.progress) && Number.isFinite(raw.checkpoint.score)) {
        d.checkpoint = raw.checkpoint;
    }
    if (raw.settings && typeof raw.settings === 'object') {
        d.settings.gfx = ['low', 'auto', 'high'].includes(raw.settings.gfx) ? raw.settings.gfx : 'auto';
        d.settings.hudSize = ['s', 'm', 'l'].includes(raw.settings.hudSize) ? raw.settings.hudSize : 'm';
        d.settings.leftHand = !!raw.settings.leftHand;
        d.settings.haptics = raw.settings.haptics !== false;
        d.settings.tts = raw.settings.tts !== false;
        d.settings.gyro = !!raw.settings.gyro;
        d.settings.muted = !!raw.settings.muted;
    }
    // Retroactive Aurora Crown unlock at 12 stars
    const totStars = Object.values(d.starsByStage).reduce((a, b) => a + b, 0);
    if (totStars >= 12 && !d.ownedBoards.includes('aurora')) d.ownedBoards.push('aurora');
    return d;
}

function loadSave() {
    try {
        const s = localStorage.getItem(SAVE_KEY);
        if (s) saveData = sanitizeLoadedSave(JSON.parse(s));
    } catch {}
    ensureActiveBounties();
}
function persistSave() {
    saveData.updatedAt = Date.now();
    const raw = JSON.stringify(saveData);
    try { localStorage.setItem(SAVE_KEY, raw); } catch {}
    NativeBridge.savePref(SAVE_KEY, raw);
}
function ensureActiveBounties() {
    const seen = new Set();
    saveData.bounties = (saveData.bounties || []).filter(b => {
        if (seen.has(b.id) || !BOUNTY_POOL.some(bp => bp.id === b.id)) return false;
        seen.add(b.id);
        return true;
    }).slice(0, 3);
    while (saveData.bounties.length < 3) {
        const avail = BOUNTY_POOL.filter(bp => !seen.has(bp.id));
        const pick = avail[Math.floor(Math.random() * avail.length)] || BOUNTY_POOL[0];
        seen.add(pick.id);
        saveData.bounties.push({ id: pick.id, prog: 0, done: false });
    }
}
function rotateDoneBounties() {
    const activeIds = new Set(saveData.bounties.map(b => b.id));
    saveData.bounties = saveData.bounties.map(b => {
        if (!b.done) return b;
        const avail = BOUNTY_POOL.filter(bp => !activeIds.has(bp.id));
        if (!avail.length) return { id: b.id, prog: 0, done: false };
        const next = avail[Math.floor(Math.random() * avail.length)];
        activeIds.add(next.id);
        return { id: next.id, prog: 0, done: false };
    });
}

// =========================================================================
// 2. AUDIO ENGINE (PROCEDURAL OCEAN, 3D STEREO VOICES, TTS DUCKING)
// =========================================================================
const AudioEngine = {
    ctx: null, master: null, filter: null, oceanGain: null,
    unlock() {
        if (!this.ctx) {
            const AC = window.AudioContext || window.webkitAudioContext;
            if (!AC) return;
            try {
                this.ctx = new AC();
                this.master = this.ctx.createGain();
                this.filter = this.ctx.createBiquadFilter();
                this.filter.type = 'lowpass';
                this.filter.frequency.value = 18000;
                this.master.gain.value = saveData.settings.muted ? 0 : 0.45;
                this.filter.connect(this.master);
                this.master.connect(this.ctx.destination);
                this.startOceanBed();
            } catch { return; }
        }
        if (this.ctx && (this.ctx.state === 'suspended' || this.ctx.state === 'interrupted')) {
            this.ctx.resume().catch(() => {});
        }
        this.syncPrompt();
    },
    startOceanBed() {
        if (!this.ctx) return;
        const bufSize = this.ctx.sampleRate * 2;
        const buf = this.ctx.createBuffer(1, bufSize, this.ctx.sampleRate);
        const data = buf.getChannelData(0);
        let last = 0;
        for (let i = 0; i < bufSize; i++) {
            const white = Math.random() * 2 - 1;
            data[i] = (last + 0.02 * white) / 1.02;
            last = data[i];
            data[i] *= 2.4;
        }
        const src = this.ctx.createBufferSource();
        src.buffer = buf; src.loop = true;
        this.oceanGain = this.ctx.createGain();
        this.oceanGain.gain.value = 0.22;
        src.connect(this.oceanGain);
        this.oceanGain.connect(this.filter);
        src.start();
    },
    setMuted(m) {
        saveData.settings.muted = !!m;
        if (this.master) this.master.gain.value = saveData.settings.muted ? 0 : 0.45;
        persistSave();
        this.syncPrompt();
    },
    setUnderwater(under) {
        if (!this.filter || !this.ctx) return;
        try { this.filter.frequency.setTargetAtTime(under ? 260 : 18000, this.ctx.currentTime, 0.08); } catch {}
    },
    duck(on) {
        if (!this.master || !this.ctx || saveData.settings.muted) return;
        try { this.master.gain.setTargetAtTime(on ? 0.24 : 0.45, this.ctx.currentTime, 0.06); } catch {}
    },
    syncPrompt() {
        const p = document.getElementById('btn-audio-prompt');
        if (!p) return;
        const blocked = this.ctx && (this.ctx.state === 'suspended' || this.ctx.state === 'interrupted') && !saveData.settings.muted;
        p.classList.toggle('hidden', !blocked);
    },
    tone(freq, dur = 0.14, type = 'sine', vol = 0.18, pan = 0) {
        if (!this.ctx || saveData.settings.muted || this.ctx.state !== 'running') return;
        try {
            const osc = this.ctx.createOscillator();
            const g = this.ctx.createGain();
            osc.type = type; osc.frequency.setValueAtTime(freq, this.ctx.currentTime);
            g.gain.setValueAtTime(vol, this.ctx.currentTime);
            g.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + dur);
            if (this.ctx.createStereoPanner) {
                const sp = this.ctx.createStereoPanner();
                sp.pan.value = Math.max(-1, Math.min(1, pan));
                osc.connect(g); g.connect(sp); sp.connect(this.filter);
            } else {
                osc.connect(g); g.connect(this.filter);
            }
            osc.start(); osc.stop(this.ctx.currentTime + dur + 0.02);
        } catch {}
    },
    playCreature(id, pan = 0) {
        const def = CREATURE_DEFS.find(c => c.id === id);
        if (!def) return;
        this.tone(def.freq, 0.24, 'sine', 0.16, pan);
        setTimeout(() => this.tone(def.freq * 1.25, 0.18, 'triangle', 0.11, pan), 85);
    },
    speak(text) {
        if (!text) return;
        showCaption(text);
        if (!saveData.settings.tts || saveData.settings.muted) return;
        const langObj = LANGS.find(l => l.code === saveData.lang) || LANGS[0];
        this.duck(true);
        NativeBridge.speak(text, langObj.tts).then(used => {
            if (!used && 'speechSynthesis' in window) {
                try {
                    window.speechSynthesis.cancel();
                    const u = new SpeechSynthesisUtterance(text);
                    u.lang = langObj.tts;
                    u.onend = () => this.duck(false);
                    u.onerror = () => this.duck(false);
                    window.speechSynthesis.speak(u);
                } catch { this.duck(false); }
            } else {
                setTimeout(() => this.duck(false), 1200);
            }
        });
    }
};

// =========================================================================
// 3. CANVAS, WORLD COORDINATES & SYMMETRY HELPERS
// =========================================================================
const canvas = document.getElementById('game-canvas');
const ctx = canvas.getContext('2d');
let W = 960, H = 540, DPR = 1;

function resizeCanvas() {
    const rect = canvas.parentElement.getBoundingClientRect();
    W = Math.max(320, rect.width);
    H = Math.max(240, rect.height);
    const gfx = saveData.settings.gfx;
    const cap = gfx === 'low' ? 1.0 : (gfx === 'high' ? 2.0 : Math.min(window.devicePixelRatio || 1, 1.75));
    DPR = cap;
    canvas.width = Math.round(W * DPR);
    canvas.height = Math.round(H * DPR);
    ctx.setTransform(DPR, 0, 0, DPR, 0, 0);
}
function getStage() { return STAGES[saveData.stageIdx] || STAGES[0]; }
function isRightHander() { return getStage().dir === 'R'; }
function worldToScreenX(wx) { return isRightHander() ? (W - wx) : wx; }
function screenToWorldX(sx) { return isRightHander() ? (W - sx) : sx; }
function jumpScale() { return Math.max(0.82, Math.min(1.85, H / 540)); }

function waveY(wx, t = worldTime) {
    const st = getStage();
    const amp = Math.min(H * 0.22, 48 + st.speedMul * 46);
    const base = H * 0.50;
    const phase = wx * 0.0052 + t * 2.1 * st.speedMul;
    const aframe = st.dir === 'A' ? Math.sin(wx * 0.011 - t * 1.4) * 14 : 0;
    return base + Math.sin(phase) * amp * 0.42 + Math.sin(phase * 2.1) * amp * 0.14 + aframe;
}

// =========================================================================
// 4. GAME STATE & ENTITIES
// =========================================================================
let gameState = 'splash'; // splash | menu | playing | paused | gameover
let modalPaused = false;
let currentMode = 'odyssey';
let isAutoPreview = false;
let isTutorial = false;
let is2P = false;
let worldTime = 0, runTime = 0, distanceM = 0, targetDistM = 4800;
let speedGearIdx = 0;
let lastFrameTs = 0, fpsSum = 0, fpsCnt = 0, lowFpsTriggered = false;
let backExitTimer = 0;
let privacyReturnTo = null;
let installReturnTo = null;
let deferredPrompt = null;
let hasPhysicalKeyboard = false;
let autosaveTimer = 0;
let toastTimer = null, captionTimer = null, calloutTimer = null;
let coverBlob = null, coverDataUrl = '';
let previewPrevStage = null, previewPrevBoard = null;
let sbFilter = 'all';
let finishActive = false, finishTimer = 0;

let towInActive = false, towInTimer = 0;
let holdDownActive = false, holdDownBreath = 1.0;

let keys = {};
let boostByMouse = false, boostByKey = false, boostPointerId = null;
let joyTouchId = null, joyOrigin = { x: 0, y: 0 }, joyVec = { x: 0, y: 0 };
let mouseFollow = false, mouseScreen = { x: 0, y: 0 };
let gyroTilt = { x: 0, y: 0 }, gyroBase = null;
let lastTouchEnd = 0;
let modalStack = [];

let p1 = {}, p2 = {};
let pearlsRun = 0, tagsRun = 0, rocksHitRun = 0, barrelsRun = 0, debrisRun = 0, airTricksRun = 0, rescuesRun = 0;
let heatScores = [], currentWaveHeat = 0;
let entities = [], particles = [], rainDrops = [], barrels = [], closeouts = [], lineupSurfers = [], confetti = [];
let spawnTimers = { pearl: 0, rock: 0, debris: 0, creature: 0, ring: 0, surprise: 0, rescue: 0, barrel: 0, closeout: 0, lineup: 0 };
let surprisesInv = [null, null, null, null];
let megActive = false, megTimer = 0, megDist = 42, megY = 260;
let ghostRec = [], ghostRecTimer = 0;
let prevDomCache = { hearts: '', gear: '', mute: '', kick: '' };
let heroSnapshot = null;

const MODAL_IDS = ['menu-overlay', 'pause-overlay', 'gameover-overlay', 'settings-overlay', 'help-overlay', 'privacy-overlay', 'install-overlay'];

function makeSurfer(isP2 = false) {
    return {
        isP2, x: isP2 ? W * 0.22 : W * 0.28, y: H * 0.56, vx: 0, vy: 0,
        airZ: 0, airVz: 0, trick: '', trickTimer: 0,
        hearts: currentMode === 'zen' ? 5 : 3, maxHearts: currentMode === 'zen' ? 5 : 3,
        boost: 100, speedKts: getStage().baseKts,
        score: 0, combo: 1.0, comboTimer: 0,
        shieldTimer: 0, magnetTimer: 0, surgeTimer: 0,
        invuln: 0, duckTimer: 0, kickCooldown: 0, inBarrel: false, barrelTime: 0,
        craft: (isP2 ? 'board' : saveData.startCraft),
        alive: true, wake: [],
        stance: isP2 ? 'regular' : saveData.stance
    };
}

function getModeTarget(mode) {
    if (mode === 'blitz') return 1440;
    if (mode === 'daily') return 2600;
    if (mode === 'heat') return 2200;
    if (mode === 'zen') return 2000;
    return 4800; // Odyssey ~5m
}

function getDailySeed() {
    const d = new Date();
    const s = `${d.getUTCFullYear()}-${d.getUTCMonth() + 1}-${d.getUTCDate()}`;
    let h = 2166136261;
    for (let i = 0; i < s.length; i++) { h ^= s.charCodeAt(i); h = Math.imul(h, 16777619); }
    return Math.abs(h);
}

// =========================================================================
// 5. BESPOKE SVG & CANVAS ART FOR ALL 20 MARINE SPECIES
// =========================================================================
function getCreatureSvg(id) {
    const s = {
        dolphin: '<path d="M8 28 Q26 10 48 22 Q54 24 58 20 L54 28 Q42 36 16 32 Z" fill="#38bdf8"/><path d="M26 16 L32 6 L37 16Z" fill="#0ea5e9"/><circle cx="46" cy="22" r="2" fill="#041322"/>',
        turtle: '<ellipse cx="32" cy="24" rx="18" ry="12" fill="#10b981"/><ellipse cx="32" cy="23" rx="14" ry="9" fill="#047857"/><path d="M16 18 L6 12 M16 30 L8 36 M48 20 L56 18" stroke="#34d399" stroke-width="5" stroke-linecap="round"/><circle cx="54" cy="22" r="4" fill="#34d399"/>',
        manta: '<path d="M6 24 Q28 4 56 24 Q34 32 24 44 Q18 32 6 24 Z" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/><circle cx="48" cy="22" r="2" fill="#fff"/>',
        whale: '<path d="M6 26 Q22 10 50 18 Q58 24 54 32 Q32 38 10 30 Z" fill="#1d4ed8"/><path d="M28 30 L20 42 L34 34Z" fill="#60a5fa"/><path d="M46 14 Q48 4 54 6" stroke="#bae6fd" stroke-width="2.5" fill="none"/>',
        bluewhale: '<path d="M4 26 Q24 12 56 20 Q60 28 52 34 Q26 38 6 28 Z" fill="#0284c7"/><path d="M18 30 H48" stroke="#7dd3fc" stroke-width="1.5" stroke-dasharray="3 2"/>',
        orca: '<path d="M8 28 Q26 10 50 20 Q56 26 52 34 Q28 36 10 30 Z" fill="#0f172a"/><ellipse cx="42" cy="21" rx="4" ry="2.2" fill="#fff"/><path d="M28 14 L34 3 L38 16Z" fill="#0f172a"/>',
        shark: '<path d="M6 28 Q26 14 52 22 L58 16 L54 28 Q28 36 8 30 Z" fill="#64748b"/><path d="M28 17 L34 5 L40 19Z" fill="#475569"/><path d="M38 22 V28 M42 22 V28" stroke="#1e293b" stroke-width="1.5"/>',
        whaleshark: '<path d="M4 26 Q24 10 54 20 Q58 28 52 34 Q24 38 6 28 Z" fill="#0e7490"/><circle cx="24" cy="21" r="1.8" fill="#fef08a"/><circle cx="32" cy="24" r="1.8" fill="#fef08a"/><circle cx="40" cy="20" r="1.8" fill="#fef08a"/>',
        jelly: '<path d="M18 22 C18 8, 46 8, 46 22 Z" fill="#e879f9" opacity="0.85"/><path d="M22 22 Q20 34 24 42 M32 22 Q34 36 30 44 M42 22 Q44 34 40 42" stroke="#f0abfc" stroke-width="2.5" fill="none"/>',
        octopus: '<circle cx="32" cy="18" r="11" fill="#fb7185"/><path d="M22 26 Q14 34 18 42 M28 27 Q26 38 30 44 M36 27 Q38 38 34 44 M42 26 Q50 34 46 42" stroke="#f43f5e" stroke-width="3.5" stroke-linecap="round" fill="none"/>',
        seal: '<path d="M10 30 Q24 16 44 20 Q52 24 48 32 Q28 36 10 30 Z" fill="#94a3b8"/><circle cx="44" cy="22" r="2" fill="#0f172a"/><path d="M14 30 L8 24 L14 26Z" fill="#64748b"/>',
        otter: '<ellipse cx="32" cy="28" rx="18" ry="8" fill="#92400e"/><circle cx="48" cy="24" r="6" fill="#b45309"/><circle cx="50" cy="23" r="1.5" fill="#0f172a"/>',
        walrus: '<ellipse cx="32" cy="26" rx="18" ry="11" fill="#78350f"/><circle cx="46" cy="22" r="7" fill="#92400e"/><path d="M48 27 L47 38 M52 27 L51 38" stroke="#fef3c7" stroke-width="2.8" stroke-linecap="round"/>',
        narwhal: '<path d="M8 26 Q24 14 44 22 Q48 28 42 32 Q22 36 10 28 Z" fill="#60a5fa"/><path d="M44 22 L62 18" stroke="#fef9c3" stroke-width="3" stroke-linecap="round"/>',
        beluga: '<path d="M8 28 Q26 12 48 20 Q54 24 50 32 Q26 36 10 30 Z" fill="#f8fafc"/><circle cx="46" cy="22" r="2" fill="#0f172a"/>',
        marlin: '<path d="M10 26 Q26 16 44 22 L60 22 L44 26 Q26 34 10 26 Z" fill="#0284c7"/><path d="M22 20 L28 6 L36 20Z" fill="#38bdf8"/>',
        flying: '<path d="M12 26 Q28 18 46 24 Q28 32 12 26 Z" fill="#7dd3fc"/><path d="M22 22 L10 8 L34 18Z" fill="#e0f2fe" opacity="0.85"/>',
        albatross: '<path d="M6 22 Q22 8 32 24 Q42 8 58 22 Q42 20 32 30 Q22 20 6 22 Z" fill="#f8fafc"/>',
        ray: '<path d="M10 26 L32 10 L54 26 L32 34 Z" fill="#0e7490"/><circle cx="28" cy="22" r="1.5" fill="#fff"/><circle cx="36" cy="22" r="1.5" fill="#fff"/>',
        baitball: '<ellipse cx="22" cy="18" rx="6" ry="3" fill="#bae6fd"/><ellipse cx="38" cy="16" rx="6" ry="3" fill="#e0f2fe"/><ellipse cx="30" cy="26" rx="7" ry="3.5" fill="#38bdf8"/><ellipse cx="44" cy="28" rx="5" ry="2.5" fill="#7dd3fc"/>'
    };
    return `<svg class="sticker-svg" viewBox="0 0 64 48" aria-hidden="true">${s[id] || s.dolphin}</svg>`;
}

function drawCreatureCanvas(c, x, y, size) {
    ctx.save();
    ctx.translate(x, y);
    const r = size * 0.5;
    // Colorblind-safe dashed teal ring for taggable marine life
    ctx.strokeStyle = 'rgba(45,212,191,0.75)';
    ctx.lineWidth = 2;
    ctx.setLineDash([5, 4]);
    ctx.beginPath(); ctx.arc(0, 0, r + 9, 0, Math.PI * 2); ctx.stroke();
    ctx.setLineDash([]);
    // Flip head-first toward swim direction
    if (!isRightHander()) ctx.scale(-1, 1);

    if (c.kind === 'turtle') {
        ctx.fillStyle = '#047857'; ctx.beginPath(); ctx.ellipse(0, 0, r, r * 0.65, 0, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = '#34d399'; ctx.beginPath(); ctx.arc(r + 4, -2, r * 0.28, 0, Math.PI * 2); ctx.fill();
        ctx.strokeStyle = '#34d399'; ctx.lineWidth = 4;
        ctx.beginPath(); ctx.moveTo(-4, -r * 0.5); ctx.lineTo(-14, -r * 0.9); ctx.moveTo(-4, r * 0.5); ctx.lineTo(-14, r * 0.9); ctx.stroke();
    } else if (c.kind === 'shark' || c.kind === 'whaleshark') {
        ctx.fillStyle = c.kind === 'shark' ? '#64748b' : '#0e7490';
        ctx.beginPath(); ctx.ellipse(0, 0, r * 1.15, r * 0.45, 0, 0, Math.PI * 2); ctx.fill();
        ctx.beginPath(); ctx.moveTo(-4, -r * 0.3); ctx.lineTo(4, -r * 1.05); ctx.lineTo(12, -r * 0.2); ctx.fill();
        if (c.kind === 'whaleshark') {
            ctx.fillStyle = '#fef08a';
            for (let i = -1; i <= 1; i++) { ctx.beginPath(); ctx.arc(i * 9, -2, 2.2, 0, Math.PI * 2); ctx.fill(); }
        }
    } else if (c.kind === 'jelly') {
        ctx.fillStyle = 'rgba(232,121,249,0.85)';
        ctx.beginPath(); ctx.arc(0, -4, r * 0.65, Math.PI, 0); ctx.fill();
        ctx.strokeStyle = '#f0abfc'; ctx.lineWidth = 2;
        for (let i = -1; i <= 1; i++) { ctx.beginPath(); ctx.moveTo(i * 6, -2); ctx.lineTo(i * 7 + Math.sin(worldTime * 6 + i) * 3, r); ctx.stroke(); }
    } else if (c.kind === 'octopus') {
        ctx.fillStyle = '#fb7185'; ctx.beginPath(); ctx.arc(0, -4, r * 0.55, 0, Math.PI * 2); ctx.fill();
        ctx.strokeStyle = '#f43f5e'; ctx.lineWidth = 3;
        for (let i = -2; i <= 2; i++) { ctx.beginPath(); ctx.moveTo(i * 4, 4); ctx.lineTo(i * 7, r * 0.9); ctx.stroke(); }
    } else if (c.kind === 'whale' || c.kind === 'bluewhale' || c.kind === 'orca') {
        ctx.fillStyle = c.kind === 'orca' ? '#0f172a' : (c.kind === 'bluewhale' ? '#0284c7' : '#1d4ed8');
        ctx.beginPath(); ctx.ellipse(0, 0, r * 1.35, r * 0.58, 0, 0, Math.PI * 2); ctx.fill();
        if (c.kind === 'orca') {
            ctx.fillStyle = '#fff'; ctx.beginPath(); ctx.ellipse(r * 0.5, -r * 0.15, 6, 3, 0, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#0f172a'; ctx.beginPath(); ctx.moveTo(-4, -r * 0.4); ctx.lineTo(2, -r * 1.25); ctx.lineTo(10, -r * 0.3); ctx.fill();
        }
    } else if (c.kind === 'manta' || c.kind === 'ray') {
        ctx.fillStyle = c.kind === 'manta' ? '#1e293b' : '#0e7490';
        ctx.beginPath(); ctx.moveTo(-r, 0); ctx.lineTo(r * 0.4, -r * 0.75); ctx.lineTo(r * 1.1, 0); ctx.lineTo(r * 0.4, r * 0.75); ctx.closePath(); ctx.fill();
    } else if (c.kind === 'albatross' || c.kind === 'flying') {
        ctx.fillStyle = c.kind === 'albatross' ? '#f8fafc' : '#7dd3fc';
        const flap = Math.sin(worldTime * 8) * 6;
        ctx.beginPath(); ctx.moveTo(-r, -flap); ctx.quadraticCurveTo(0, -r * 0.8, 0, 4); ctx.quadraticCurveTo(0, -r * 0.8, r, -flap); ctx.lineTo(0, 8); ctx.closePath(); ctx.fill();
    } else if (c.kind === 'walrus' || c.kind === 'narwhal') {
        ctx.fillStyle = c.kind === 'walrus' ? '#92400e' : '#60a5fa';
        ctx.beginPath(); ctx.ellipse(0, 0, r * 1.05, r * 0.55, 0, 0, Math.PI * 2); ctx.fill();
        ctx.strokeStyle = '#fef9c3'; ctx.lineWidth = 3;
        if (c.kind === 'walrus') { ctx.beginPath(); ctx.moveTo(r * 0.6, 4); ctx.lineTo(r * 0.6, 16); ctx.moveTo(r * 0.9, 4); ctx.lineTo(r * 0.9, 16); ctx.stroke(); }
        else { ctx.beginPath(); ctx.moveTo(r * 0.8, -2); ctx.lineTo(r * 1.9, -6); ctx.stroke(); }
    } else {
        // Dolphin, beluga, seal, otter, marlin, baitball
        ctx.fillStyle = c.kind === 'beluga' ? '#f8fafc' : (c.kind === 'otter' ? '#b45309' : (c.kind === 'seal' ? '#94a3b8' : '#38bdf8'));
        ctx.beginPath(); ctx.ellipse(0, 0, r * 1.05, r * 0.44, 0, 0, Math.PI * 2); ctx.fill();
        if (c.kind === 'marlin') {
            ctx.strokeStyle = '#38bdf8'; ctx.lineWidth = 2.5;
            ctx.beginPath(); ctx.moveTo(r * 0.9, 0); ctx.lineTo(r * 1.7, 0); ctx.stroke();
        }
        ctx.fillStyle = '#0f172a'; ctx.beginPath(); ctx.arc(r * 0.55, -2, 2, 0, Math.PI * 2); ctx.fill();
    }
    ctx.restore();
}

// =========================================================================
// 6. WORLD LANDMARKS, SURFER, BARRELS, CLOSEOUTS & BEACH FINISH
// =========================================================================
function drawLandmarks(st) {
    const horizon = H * 0.36;
    ctx.save();
    if (st.landmark === 'maldives') {
        // Overwater villas & palm silhouette
        ctx.fillStyle = 'rgba(6, 78, 99, 0.55)';
        ctx.fillRect(0, horizon - 6, W, 16);
        for (let i = 0; i < 4; i++) {
            const bx = W * 0.14 + i * W * 0.22;
            ctx.fillStyle = '#78350f'; ctx.fillRect(bx, horizon - 18, 34, 14);
            ctx.fillStyle = '#fde68a'; ctx.beginPath(); ctx.moveTo(bx - 6, horizon - 18); ctx.lineTo(bx + 17, horizon - 32); ctx.lineTo(bx + 40, horizon - 18); ctx.closePath(); ctx.fill();
        }
    } else if (st.landmark === 'nazare' || st.landmark === 'kovalam') {
        ctx.fillStyle = st.landmark === 'nazare' ? '#7c2d12' : '#451a03';
        ctx.beginPath(); ctx.moveTo(0, horizon + 10); ctx.lineTo(W * 0.22, horizon - 46); ctx.lineTo(W * 0.32, horizon + 10); ctx.closePath(); ctx.fill();
        // Lighthouse
        ctx.fillStyle = '#fff'; ctx.fillRect(W * 0.18, horizon - 72, 10, 28);
        ctx.fillStyle = '#ef4444'; ctx.fillRect(W * 0.18, horizon - 64, 10, 8);
        ctx.fillStyle = '#fef08a'; ctx.beginPath(); ctx.arc(W * 0.185 + 2, horizon - 75, 4, 0, Math.PI * 2); ctx.fill();
    } else if (st.landmark === 'uluwatu') {
        ctx.fillStyle = '#3b0764';
        ctx.beginPath(); ctx.moveTo(W * 0.62, horizon + 8); ctx.lineTo(W * 0.72, horizon - 52); ctx.lineTo(W, horizon - 42); ctx.lineTo(W, horizon + 8); ctx.closePath(); ctx.fill();
        // Pura Luhur tiered temple roof
        ctx.fillStyle = '#1c1917';
        ctx.fillRect(W * 0.74, horizon - 64, 18, 14);
        ctx.fillRect(W * 0.71, horizon - 70, 24, 6);
        ctx.fillRect(W * 0.74, horizon - 76, 18, 6);
        ctx.fillRect(W * 0.77, horizon - 82, 12, 6);
    } else if (st.landmark === 'iceland') {
        // Aurora Borealis
        ctx.globalAlpha = 0.35;
        const ag = ctx.createLinearGradient(0, 0, W, horizon);
        ag.addColorStop(0, '#10b981'); ag.addColorStop(0.5, '#38bdf8'); ag.addColorStop(1, '#a855f7');
        ctx.fillStyle = ag;
        ctx.beginPath(); ctx.moveTo(0, horizon * 0.45);
        for (let x = 0; x <= W; x += 60) ctx.lineTo(x, horizon * 0.35 + Math.sin(x * 0.01 + worldTime) * 24);
        ctx.lineTo(W, 0); ctx.lineTo(0, 0); ctx.closePath(); ctx.fill();
        ctx.globalAlpha = 1;
        // Basalt peaks
        ctx.fillStyle = '#0f172a';
        ctx.beginPath(); ctx.moveTo(0, horizon + 10); ctx.lineTo(W * 0.25, horizon - 48); ctx.lineTo(W * 0.5, horizon + 10); ctx.lineTo(W * 0.78, horizon - 58); ctx.lineTo(W, horizon + 10); ctx.fill();
    } else {
        // Coastal hills for Pipeline, Teahupoo, J-Bay, Mavericks, Hossegor, Bells, Chicama
        ctx.fillStyle = st.isTropical ? 'rgba(6,95,70,0.48)' : 'rgba(30,41,59,0.52)';
        ctx.beginPath(); ctx.moveTo(0, horizon + 12);
        for (let x = 0; x <= W; x += 80) {
            ctx.lineTo(x, horizon - 18 - Math.abs(Math.sin(x * 0.004 + saveData.stageIdx)) * 38);
        }
        ctx.lineTo(W, horizon + 12); ctx.closePath(); ctx.fill();
    }
    ctx.restore();
}

function drawSurfer(s) {
    if (!s.alive) return;
    const sx = worldToScreenX(s.x);
    const sy = s.y - s.airZ;
    const st = getStage();
    const board = BOARDS.find(b => b.id === (s.isP2 ? 'short' : saveData.board)) || BOARDS[0];
    const outfit = OUTFITS.find(o => o.id === (s.isP2 ? 'coral' : saveData.outfit)) || OUTFITS[0];
    const isCold = st.isCold;

    ctx.save();
    // Wake trail
    if (s.wake.length > 1) {
        ctx.strokeStyle = s.craft === 'ski' ? 'rgba(253,186,116,0.7)' : 'rgba(224,242,254,0.65)';
        ctx.lineWidth = s.craft === 'ski' ? 7 : 4;
        ctx.beginPath();
        s.wake.forEach((pt, idx) => {
            const wx = worldToScreenX(pt.x);
            if (idx === 0) ctx.moveTo(wx, pt.y); else ctx.lineTo(wx, pt.y);
        });
        ctx.stroke();
    }

    ctx.translate(sx, sy);
    if (s.invuln > 0 && Math.floor(s.invuln * 14) % 2 === 0) ctx.globalAlpha = 0.55;
    if (s.duckTimer > 0) ctx.globalAlpha = 0.55;
    if (s.airZ > 2) ctx.rotate(Math.sin(s.trickTimer * 10) * 0.35);

    // Shield aura
    if (s.shieldTimer > 0) {
        ctx.strokeStyle = '#38bdf8'; ctx.lineWidth = 3;
        ctx.beginPath(); ctx.arc(0, -14, 30, 0, Math.PI * 2); ctx.stroke();
    }

    // Craft / Board
    if (s.craft === 'ski') {
        ctx.fillStyle = '#ea580c';
        ctx.beginPath(); ctx.roundRect(-28, -4, 56, 14, 6); ctx.fill();
        ctx.fillStyle = '#fef08a'; ctx.fillRect(10, -8, 12, 8);
    } else {
        ctx.fillStyle = board.color;
        ctx.beginPath(); ctx.ellipse(0, 0, 28 * board.width, 6, -0.05, 0, Math.PI * 2); ctx.fill();
        ctx.strokeStyle = board.stripe; ctx.lineWidth = 2;
        ctx.beginPath(); ctx.moveTo(-22, 0); ctx.lineTo(22, 0); ctx.stroke();
        // Pet on nose
        if (!s.isP2 && saveData.pet !== 'none') {
            ctx.fillStyle = saveData.pet === 'turtle' ? '#34d399' : (saveData.pet === 'puffin' ? '#f8fafc' : '#fb7185');
            ctx.beginPath(); ctx.arc(19, -7, 5, 0, Math.PI * 2); ctx.fill();
        }
    }

    // Surfer Body (Cold breaks render full neoprene hood & sleeves)
    ctx.strokeStyle = isCold ? '#0f172a' : (st.isTropical ? '#f1c27d' : outfit.suit);
    ctx.lineWidth = 5; ctx.lineCap = 'round';
    ctx.beginPath(); ctx.moveTo(-5, -2); ctx.lineTo(-2, -16); ctx.lineTo(6, -2); ctx.stroke();
    ctx.strokeStyle = outfit.suit; ctx.lineWidth = 7;
    ctx.beginPath(); ctx.moveTo(0, -16); ctx.lineTo(3, -30); ctx.stroke();
    ctx.strokeStyle = isCold ? '#0f172a' : '#f1c27d'; ctx.lineWidth = 4;
    ctx.beginPath(); ctx.moveTo(-10, -24); ctx.lineTo(14, -28); ctx.stroke();
    ctx.fillStyle = isCold ? '#0f172a' : '#f1c27d';
    ctx.beginPath(); ctx.arc(4, -36, 6.5, 0, Math.PI * 2); ctx.fill();
    if (!s.isP2 && saveData.board === 'aurora') {
        ctx.fillStyle = '#fde047';
        ctx.beginPath(); ctx.moveTo(-2, -41); ctx.lineTo(1, -47); ctx.lineTo(4, -42); ctx.lineTo(7, -47); ctx.lineTo(10, -41); ctx.closePath(); ctx.fill();
    }
    ctx.restore();
}

function drawBeachFinish() {
    const startX = W * 0.62;
    ctx.save();
    ctx.fillStyle = '#fde68a';
    ctx.beginPath(); ctx.moveTo(startX, H * 0.56); ctx.quadraticCurveTo(W * 0.78, H * 0.44, W, H * 0.42); ctx.lineTo(W, H); ctx.lineTo(startX - 40, H); ctx.closePath(); ctx.fill();
    // Curved palm tree
    ctx.strokeStyle = '#78350f'; ctx.lineWidth = 8;
    ctx.beginPath(); ctx.moveTo(W * 0.86, H * 0.46); ctx.quadraticCurveTo(W * 0.82, H * 0.30, W * 0.76, H * 0.24); ctx.stroke();
    ctx.fillStyle = '#15803d';
    for (let i = 0; i < 5; i++) {
        ctx.beginPath(); ctx.ellipse(W * 0.76 + Math.cos(i * 1.2) * 18, H * 0.24 + Math.sin(i * 1.2) * 8, 22, 6, i * 0.8, 0, Math.PI * 2); ctx.fill();
    }
    // 5 cheering spectators
    for (let i = 0; i < 5; i++) {
        const px = W * 0.70 + i * 28, py = H * 0.50 + Math.sin(worldTime * 8 + i) * 5;
        ctx.fillStyle = ['#ef4444', '#3b82f6', '#10b981', '#f59e0b', '#ec4899'][i];
        ctx.fillRect(px - 4, py - 14, 8, 14);
        ctx.fillStyle = '#fef08a'; ctx.beginPath(); ctx.arc(px, py - 18, 4, 0, Math.PI * 2); ctx.fill();
    }
    confetti.forEach(cf => {
        ctx.fillStyle = cf.c; ctx.fillRect(cf.x, cf.y, 6, 4);
    });
    ctx.restore();
}

function drawPuffinRadar() {
    if (saveData.pet !== 'puffin' || !p1.alive) return;
    const shark = entities.find(e => e.type === 'creature' && e.kind === 'shark' && e.x > p1.x);
    if (!shark) return;
    ctx.save();
    ctx.fillStyle = 'rgba(244,63,94,0.88)';
    ctx.beginPath(); ctx.roundRect(W * 0.5 - 66, 94, 132, 26, 999); ctx.fill();
    // Vector dorsal fin (zero OS emoji!)
    ctx.fillStyle = '#fff';
    ctx.beginPath(); ctx.moveTo(W * 0.5 - 50, 113); ctx.quadraticCurveTo(W * 0.5 - 46, 100, W * 0.5 - 39, 100); ctx.quadraticCurveTo(W * 0.5 - 41, 107, W * 0.5 - 37, 113); ctx.closePath(); ctx.fill();
    ctx.font = '800 11px Inter, sans-serif';
    ctx.fillText('SHARK RADAR', W * 0.5 - 30, 111);
    ctx.restore();
}

// =========================================================================
// 7. INPUT HANDLING (MULTI-TOUCH ISOLATED, REPEAT-SAFE, GAMEPAD, GYRO)
// =========================================================================
function clearInputs() {
    keys = {};
    boostByMouse = false; boostByKey = false; boostPointerId = null;
    joyTouchId = null; joyVec = { x: 0, y: 0 };
    const vb = document.getElementById('vjoy-base');
    if (vb) vb.classList.add('hidden');
}

function isTypingTarget(el) {
    return el && (el.tagName === 'INPUT' || el.tagName === 'TEXTAREA' || el.tagName === 'SELECT');
}

window.addEventListener('keydown', e => {
    hasPhysicalKeyboard = true;
    const p2Btn = document.getElementById('btn-party-2p');
    if (p2Btn && !IS_NATIVE_APP) p2Btn.classList.remove('hidden');
    if (isTypingTarget(e.target)) return;

    if (e.code === 'Escape') {
        if (modalStack.length) { closeTopModal(); e.preventDefault(); return; }
        if (gameState === 'playing') { pauseGame(false); e.preventDefault(); return; }
        if (gameState === 'paused') { resumeGame(); e.preventDefault(); return; }
    }
    if (gameState === 'splash' && (e.code === 'Space' || e.code === 'Enter')) {
        e.preventDefault(); AudioEngine.unlock(); openMenu('play'); return;
    }
    if (holdDownActive && (e.code === 'Space' || e.code === 'Enter')) {
        if (!e.repeat) { e.preventDefault(); pumpHoldDown(); }
        return;
    }
    if (gameState !== 'playing') return;

    if (['Space', 'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', 'Enter'].includes(e.code)) e.preventDefault();
    keys[e.code] = true;
    if (e.code === 'ShiftLeft' || e.code === 'ShiftRight') boostByKey = true;

    if (e.repeat) return;
    if (e.code === 'Space') triggerJump(p1);
    if (e.code === 'Enter' && is2P) triggerJump(p2);
    if (e.code === 'KeyQ') triggerKickOut(p1);
    if (e.code === 'KeyF') cycleSpeedGear();
    if (e.code === 'KeyB') toggleCraft();
    if (e.code === 'Digit1') useSurprise(0);
    if (e.code === 'Digit2') useSurprise(1);
    if (e.code === 'Digit3') useSurprise(2);
    if (e.code === 'Digit4') useSurprise(3);
    if (e.code === 'KeyS' && !is2P) triggerDuckDive(p1);
});

window.addEventListener('keyup', e => {
    keys[e.code] = false;
    if (e.code === 'ShiftLeft' || e.code === 'ShiftRight') boostByKey = false;
});
window.addEventListener('blur', clearInputs);

// Touch Floating Joystick
canvas.addEventListener('touchstart', e => {
    AudioEngine.unlock();
    if (gameState !== 'playing' || holdDownActive) return;
    for (let i = 0; i < e.changedTouches.length; i++) {
        const t = e.changedTouches[i];
        if (joyTouchId === null && t.clientX < W * 0.55) {
            joyTouchId = t.identifier;
            joyOrigin = { x: t.clientX, y: t.clientY };
            joyVec = { x: 0, y: 0 };
            const vb = document.getElementById('vjoy-base');
            vb.style.left = `${t.clientX}px`; vb.style.top = `${t.clientY}px`;
            vb.classList.remove('hidden');
        }
    }
}, { passive: true });
canvas.addEventListener('touchmove', e => {
    if (joyTouchId === null) return;
    for (let i = 0; i < e.changedTouches.length; i++) {
        const t = e.changedTouches[i];
        if (t.identifier === joyTouchId) {
            const dx = t.clientX - joyOrigin.x, dy = t.clientY - joyOrigin.y;
            const d = Math.hypot(dx, dy) || 1;
            const max = 42;
            const clamp = Math.min(d, max);
            joyVec = { x: (dx / d) * (clamp / max), y: (dy / d) * (clamp / max) };
            const kn = document.getElementById('vjoy-knob');
            kn.style.transform = `translate(calc(-50% + ${joyVec.x * max}px), calc(-50% + ${joyVec.y * max}px))`;
        }
    }
}, { passive: true });
function endJoy(e) {
    for (let i = 0; i < e.changedTouches.length; i++) {
        if (e.changedTouches[i].identifier === joyTouchId) {
            joyTouchId = null; joyVec = { x: 0, y: 0 };
            document.getElementById('vjoy-base').classList.add('hidden');
            document.getElementById('vjoy-knob').style.transform = 'translate(-50%, -50%)';
        }
    }
}
canvas.addEventListener('touchend', endJoy, { passive: true });
canvas.addEventListener('touchcancel', endJoy, { passive: true });

// Mouse click jump / right-click boost / wheel gear
canvas.addEventListener('pointerdown', e => {
    AudioEngine.unlock();
    if (gameState !== 'playing' || e.pointerType !== 'mouse') return;
    if (e.button === 0) triggerJump(p1);
    if (e.button === 2) boostByMouse = true;
});
canvas.addEventListener('pointerup', e => { if (e.pointerType === 'mouse' && e.button === 2) boostByMouse = false; });
canvas.addEventListener('contextmenu', e => e.preventDefault());
canvas.addEventListener('wheel', () => { if (gameState === 'playing') cycleSpeedGear(); }, { passive: true });

// Multi-touch isolated Boost button
const btnBoost = document.getElementById('btn-boost');
btnBoost.addEventListener('pointerdown', e => { e.preventDefault(); AudioEngine.unlock(); boostPointerId = e.pointerId; try { btnBoost.setPointerCapture(e.pointerId); } catch {} });
function endBoostBtn(e) { if (boostPointerId === e.pointerId) boostPointerId = null; }
btnBoost.addEventListener('pointerup', endBoostBtn);
btnBoost.addEventListener('pointercancel', endBoostBtn);
btnBoost.addEventListener('lostpointercapture', endBoostBtn);

// Gyroscope
window.addEventListener('deviceorientation', e => {
    if (!saveData.settings.gyro || gameState !== 'playing' || e.beta == null || e.gamma == null) return;
    if (!gyroBase) gyroBase = { b: e.beta, g: e.gamma };
    const ang = (screen.orientation && screen.orientation.angle) || 0;
    const tx = ang === 90 ? (e.beta - gyroBase.b) : (e.gamma - gyroBase.g);
    const ty = ang === 90 ? -(e.gamma - gyroBase.g) : (e.beta - gyroBase.b);
    gyroTilt.x = Math.max(-1, Math.min(1, tx / 22));
    gyroTilt.y = Math.max(-1, Math.min(1, ty / 22));
});

// Gamepad Polling
let gpPrev = {};
function pollGamepad() {
    if (!navigator.getGamepads) return { x: 0, y: 0, boost: false };
    const gps = navigator.getGamepads();
    const gp = gps && Array.from(gps).find(g => g && g.connected);
    if (!gp) return { x: 0, y: 0, boost: false };
    const press = idx => {
        const cur = !!(gp.buttons[idx] && gp.buttons[idx].pressed);
        const edge = cur && !gpPrev[idx];
        gpPrev[idx] = cur;
        return edge;
    };
    if (press(0)) {
        if (gameState === 'splash') openMenu('play');
        else if (holdDownActive) pumpHoldDown();
        else if (gameState === 'playing') triggerJump(p1);
    }
    if (press(2) && gameState === 'playing') cycleSpeedGear();
    if (press(3) && gameState === 'playing') triggerKickOut(p1);
    if (press(9)) {
        if (gameState === 'playing') pauseGame(false);
        else if (gameState === 'paused') resumeGame();
    }
    const ax = Math.abs(gp.axes[0] || 0) > 0.16 ? gp.axes[0] : 0;
    const ay = Math.abs(gp.axes[1] || 0) > 0.16 ? gp.axes[1] : 0;
    return { x: ax, y: ay, boost: !!(gp.buttons[7] && gp.buttons[7].pressed) };
}

// =========================================================================
// 8. ACTIONS: JUMP, KICK OUT, SPEED GEAR, CRAFT, HOLD-DOWN, SURPRISES
// =========================================================================
function flashAiButton(id) {
    if (!isAutoPreview) return;
    const el = document.getElementById(id);
    if (!el) return;
    el.classList.add('ai-ring');
    setTimeout(() => el.classList.remove('ai-ring'), 280);
}
function showToast(msg) {
    const el = document.getElementById('toast-bar');
    el.textContent = msg; el.classList.remove('hidden');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => el.classList.add('hidden'), 2400);
}
function showCaption(msg) {
    const el = document.getElementById('caption-bar');
    el.textContent = msg; el.classList.remove('hidden');
    clearTimeout(captionTimer);
    captionTimer = setTimeout(() => el.classList.add('hidden'), 2600);
}
function showCallout(msg) {
    const el = document.getElementById('callout-banner');
    el.textContent = msg; el.classList.remove('hidden');
    clearTimeout(calloutTimer);
    calloutTimer = setTimeout(() => el.classList.add('hidden'), 1200);
}

function triggerJump(s) {
    if (!s || !s.alive || holdDownActive || towInActive) return;
    flashAiButton('btn-jump');
    if (s.airZ < 4) {
        const sc = jumpScale();
        s.airVz = (360 + saveData.upgrades.flex * 14) * sc;
        s.trick = ''; s.trickTimer = 0;
        AudioEngine.tone(440, 0.14, 'triangle', 0.16);
        NativeBridge.haptic('light');
    } else if (s.trickTimer <= 0.1) {
        const tricks = ['RODEO FLIP', 'ALLEY-OOP 540°', 'SUPERMAN GRAB', 'TAIL-SLIDE'];
        s.trick = tricks[Math.floor(Math.random() * tricks.length)];
        s.trickTimer = 0.55;
        s.score += Math.round(140 * s.combo * SPEED_GEARS[speedGearIdx].scoreMul);
        airTricksRun++;
        tickBounty('air');
        showCallout(s.trick + '!');
        AudioEngine.tone(660, 0.18, 'sine', 0.18);
    }
}
function triggerKickOut(s) {
    if (!s || !s.alive || towInActive || holdDownActive || s.kickCooldown > 0) return;
    flashAiButton('btn-kickout');
    s.kickCooldown = 3.2;
    s.airVz = 290 * jumpScale();
    s.invuln = Math.max(s.invuln, 1.0);
    s.score += Math.round(90 * s.combo);
    showCallout('KICK OUT ↗');
    AudioEngine.tone(520, 0.15, 'triangle', 0.16);
    NativeBridge.haptic('light');
}
function triggerDuckDive(s) {
    if (!s || !s.alive || s.airZ > 6 || s.duckTimer > 0) return;
    s.duckTimer = 0.65;
    s.invuln = Math.max(s.invuln, 0.55);
    AudioEngine.tone(180, 0.18, 'sine', 0.14);
}
function cycleSpeedGear() {
    flashAiButton('btn-speed');
    speedGearIdx = (speedGearIdx + 1) % SPEED_GEARS.length;
    const g = SPEED_GEARS[speedGearIdx];
    document.getElementById('speed-lbl').textContent = g.lbl;
    showCallout(`SPEED ${g.lbl} · ${g.name}`);
    AudioEngine.tone(360 + speedGearIdx * 120, 0.12, 'triangle', 0.14);
}
function toggleCraft() {
    if (currentMode === 'heat') { showToast('Pro Heat locks Eco-Ski'); return; }
    p1.craft = p1.craft === 'ski' ? 'board' : 'ski';
    const L = I18N[saveData.lang] || I18N.en;
    document.getElementById('craft-lbl').textContent = p1.craft === 'ski' ? L.ski : L.board;
    document.getElementById('craft-ico').textContent = p1.craft === 'ski' ? '🚤' : '🏄';
    showCallout(p1.craft === 'ski' ? 'ECO-SKI ON' : 'SURFBOARD ON');
}
function startHoldDown() {
    if (currentMode === 'zen' || isAutoPreview || isTutorial) return;
    holdDownActive = true; holdDownBreath = 1.0;
    AudioEngine.setUnderwater(true);
    document.getElementById('holddown-ui').classList.remove('hidden');
}
function pumpHoldDown() {
    if (!holdDownActive) return;
    holdDownBreath = Math.min(1.0, holdDownBreath + 0.34);
    AudioEngine.tone(320, 0.09, 'sine', 0.14);
    NativeBridge.haptic('light');
    if (holdDownBreath >= 0.98) {
        holdDownActive = false;
        AudioEngine.setUnderwater(false);
        document.getElementById('holddown-ui').classList.add('hidden');
        p1.invuln = 1.4;
        showCallout('BREATH RECOVERED!');
    }
}
function useSurprise(idx) {
    const s = surprisesInv[idx];
    if (!s || gameState !== 'playing') return;
    surprisesInv[idx] = null;
    if (s === 'shield') {
        p1.shieldTimer = saveData.pet === 'crab' ? 7.2 : 6.0;
        showCallout('🛡 SHIELD!');
    } else if (s === 'magnet') {
        p1.magnetTimer = 8.0;
        showCallout('🧲 PEARL MAGNET!');
    } else if (s === 'surge') {
        p1.surgeTimer = 5.0; p1.boost = 100;
        showCallout('⚡ TURBO SURGE!');
    } else if (s === 'heal') {
        p1.hearts = Math.min(p1.maxHearts, p1.hearts + 1);
        showCallout('♥ +1 HEART!');
    }
    renderSurpriseDock();
    AudioEngine.tone(740, 0.2, 'sine', 0.18);
}
function renderSurpriseDock() {
    const icons = { shield: '🛡', magnet: '🧲', surge: '⚡', heal: '♥' };
    document.querySelectorAll('#surprise-dock .sup-slot').forEach((btn, i) => {
        const it = surprisesInv[i];
        btn.classList.toggle('ready', !!it);
        btn.querySelector('.sup-ico').textContent = it ? icons[it] : '—';
    });
}
function tickBounty(id) {
    if (isAutoPreview || isTutorial || is2P) return;
    saveData.bounties.forEach(b => {
        if (b.id === id && !b.done) {
            const def = BOUNTY_POOL.find(bp => bp.id === id);
            b.prog++;
            if (def && b.prog >= def.target) {
                b.done = true;
                saveData.pearls += def.reward;
                pearlsRun += def.reward;
                showToast(`🎯 Bounty Done! +${def.reward} Pearls`);
                persistSave();
            }
        }
    });
}

// =========================================================================
// 9. RUN LIFECYCLE, CHECKPOINT, PAUSE, PHOTO MODE & MAGAZINE COVER
// =========================================================================
function startRun(opts = {}) {
    AudioEngine.unlock();
    AudioEngine.setUnderwater(false);
    isAutoPreview = !!opts.preview;
    isTutorial = !!opts.tutorial;
    is2P = !!opts.twoP;
    currentMode = opts.mode || saveData.mode || 'odyssey';
    if (currentMode === 'daily') {
        previewPrevStage = saveData.stageIdx;
        saveData.stageIdx = getDailySeed() % STAGES.length;
    }
    targetDistM = getModeTarget(currentMode);
    distanceM = 0; runTime = 0; speedGearIdx = 0;
    document.getElementById('speed-lbl').textContent = '1.0x';
    pearlsRun = 0; tagsRun = 0; rocksHitRun = 0; barrelsRun = 0; debrisRun = 0; airTricksRun = 0; rescuesRun = 0;
    heatScores = []; currentWaveHeat = 0;
    entities = []; particles = []; barrels = []; closeouts = []; lineupSurfers = []; confetti = [];
    surprisesInv = [null, null, null, null]; renderSurpriseDock();
    spawnTimers = { pearl: 0.4, rock: 1.5, debris: 2.2, creature: 1.1, ring: 4.5, surprise: 7, rescue: 9, barrel: 6.5, closeout: 11, lineup: 8 };
    megActive = false; megTimer = 0; megDist = 42;
    holdDownActive = false; document.getElementById('holddown-ui').classList.add('hidden');
    finishActive = false; finishTimer = 0;
    towInActive = !isTutorial && !isAutoPreview && currentMode !== 'zen';
    towInTimer = 2.4;
    ghostRec = []; ghostRecTimer = 0; heroSnapshot = null;

    p1 = makeSurfer(false);
    if (currentMode === 'heat') p1.craft = 'board';
    p2 = makeSurfer(true);
    document.getElementById('hud-p2-wrap').classList.toggle('hidden', !is2P);
    document.getElementById('hud-heat-box').classList.toggle('hidden', currentMode !== 'heat');

    if (opts.resumeCheckpoint && saveData.checkpoint) {
        const cp = saveData.checkpoint;
        distanceM = Number(cp.progress) || 0;
        p1.score = Number(cp.score) || 0;
        p1.hearts = Math.max(1, Math.min(p1.maxHearts, Number(cp.hearts) || 3));
        towInActive = false;
    }

    clearInputs();
    hideAllOverlays();
    document.getElementById('hud').classList.remove('hidden');
    gameState = 'playing';
    updateMenuHudMeta();
    if (isTutorial) showCaption('Carve waves (WASD / Stick) · Jump (Space) · Shift Boost!');
    else if (towInActive) showCallout('JET-SKI TOW-IN!');
}

function saveCheckpoint() {
    if (gameState !== 'playing' || isAutoPreview || isTutorial || is2P || finishActive) return;
    saveData.checkpoint = { stageIdx: saveData.stageIdx, mode: currentMode, progress: distanceM, score: p1.score, hearts: p1.hearts };
    persistSave();
}

function pauseGame(fromModal = false) {
    if (gameState !== 'playing') return;
    saveCheckpoint();
    modalPaused = fromModal;
    gameState = 'paused';
    AudioEngine.setUnderwater(false);
    clearInputs();
    if (!fromModal) document.getElementById('pause-overlay').classList.remove('hidden');
}

function resumeGame() {
    if (gameState !== 'paused') return;
    modalPaused = false;
    document.getElementById('pause-overlay').classList.add('hidden');
    gameState = 'playing';
    lastFrameTs = performance.now();
}

function captureHeroSnapshot() {
    const tmp = document.createElement('canvas');
    tmp.width = 760; tmp.height = 500;
    const tc = tmp.getContext('2d');
    const sx = Math.max(0, Math.min(canvas.width - 1, worldToScreenX(p1.x) * DPR - tmp.width * 0.5));
    const sy = Math.max(0, Math.min(canvas.height - 1, (p1.y - p1.airZ) * DPR - tmp.height * 0.5));
    const sw = Math.min(canvas.width - sx, tmp.width);
    const sh = Math.min(canvas.height - sy, tmp.height);
    tc.fillStyle = '#041322'; tc.fillRect(0, 0, tmp.width, tmp.height);
    if (sw > 4 && sh > 4) tc.drawImage(canvas, sx, sy, sw, sh, 0, 0, tmp.width, tmp.height);
    heroSnapshot = tmp;
}

function buildMagazineCover(isPausePhoto = false) {
    const mc = document.createElement('canvas');
    mc.width = 840; mc.height = 1080;
    const c = mc.getContext('2d');
    const st = getStage();
    c.fillStyle = '#041322'; c.fillRect(0, 0, 840, 1080);

    // Draw snapshot with locked aspect ratio
    if (!heroSnapshot) captureHeroSnapshot();
    c.drawImage(heroSnapshot, 40, 170, 760, 560);

    // Masthead
    c.fillStyle = '#facc15'; c.font = '900 92px Inter, Arial, sans-serif';
    c.fillText('APEX SWELL', 50, 118);
    c.fillStyle = '#7dd3fc'; c.font = '800 26px Inter, Arial, sans-serif';
    c.fillText(`${st.name.toUpperCase()} · ${st.country.toUpperCase()}`, 54, 152);

    // Rounded stats card
    c.beginPath(); c.roundRect(40, 754, 760, 210, 22);
    c.fillStyle = 'rgba(6,28,48,0.92)'; c.fill();
    c.strokeStyle = '#38bdf8'; c.lineWidth = 3; c.stroke();

    c.fillStyle = '#fff'; c.font = '900 44px Inter, Arial, sans-serif';
    c.fillText(`SCORE: ${Math.floor(p1.score)}`, 68, 822);
    c.fillStyle = '#fde047'; c.font = '800 28px Inter, Arial, sans-serif';
    const bName = (BOARDS.find(b => b.id === saveData.board) || BOARDS[0]).name;
    c.fillText(`${bName.toUpperCase()} · ${st.ft} · ${tagsRun} TAGGED`, 68, 872);
    c.fillStyle = '#34d399'; c.font = '800 24px Inter, Arial, sans-serif';
    c.fillText(isPausePhoto ? '📸 LIVE PHOTO COVER' : `SURFER: ${saveData.tag} · ${currentMode.toUpperCase()}`, 68, 922);

    // Date & Store-Clean Footer (no promo hooks)
    c.fillStyle = '#94a3b8'; c.font = '700 18px Inter, Arial, sans-serif';
    c.fillText(new Date().toISOString().slice(0, 10) + '  ·  OCEAN ECO EDITION  ·  v1.0.6', 56, 996);

    // Barcode lines
    c.fillStyle = '#e2e8f0';
    for (let i = 0; i < 24; i++) {
        c.fillRect(620 + i * 7, 976, i % 3 === 0 ? 4 : 2, 42);
    }

    coverDataUrl = mc.toDataURL('image/png');
    document.getElementById('cover-preview').src = coverDataUrl;
    mc.toBlob(b => { coverBlob = b; }, 'image/png');
}

function endRun(reason = 'done') {
    if (gameState === 'gameover') return;
    gameState = 'gameover';
    AudioEngine.setUnderwater(false);
    document.getElementById('holddown-ui').classList.add('hidden');
    clearInputs();
    if (!heroSnapshot) captureHeroSnapshot();

    const finalScore = Math.floor(p1.score);
    let stars = 0;
    if (reason === 'finish' || distanceM >= targetDistM) stars = 1;
    if (finalScore >= targetDistM * 0.48) stars = Math.max(stars, 2);
    if (tagsRun >= 4 && rocksHitRun === 0) stars = 3;

    // Compute rank BEFORE saving so score never beats itself!
    const allScores = [...TOUR_BENCHMARKS, ...saveData.scoreboard].filter(e => currentMode === 'odyssey' || currentMode === 'blitz' || currentMode === 'daily' ? e.mode === currentMode : true).sort((a, b) => b.score - a.score);
    let rank = allScores.findIndex(e => finalScore >= e.score);
    rank = rank === -1 ? allScores.length + 1 : rank + 1;
    const prevEntry = rank > 1 ? allScores[rank - 2] : null;
    const gap = prevEntry ? (prevEntry.score - finalScore) : 0;

    if (!isAutoPreview && !isTutorial && !is2P) {
        saveData.pearls += Math.floor(finalScore / 180);
        pearlsRun += Math.floor(finalScore / 180);
        const stId = getStage().id;
        saveData.starsByStage[stId] = Math.max(saveData.starsByStage[stId] || 0, stars);
        if (getTotalStars() >= 12 && !saveData.ownedBoards.includes('aurora')) {
            saveData.ownedBoards.push('aurora');
            showToast('👑 Aurora Crown Board Unlocked (12★)!');
        }
        const key = `${stId}_${currentMode}`;
        saveData.bestByStageMode[key] = Math.max(saveData.bestByStageMode[key] || 0, finalScore);
        if (finalScore > 0) {
            saveData.scoreboard.push({ tag: saveData.tag, score: finalScore, mode: currentMode, stage: stId });
            saveData.scoreboard.sort((a, b) => b.score - a.score);
            saveData.scoreboard = saveData.scoreboard.slice(0, 30);
        }
        if (ghostRec.length >= 2) saveData.ghostByStage[stId] = ghostRec.slice(0, 80);
        saveData.checkpoint = null;
        rotateDoneBounties();
        persistSave();
    }

    buildMagazineCover(false);
    document.getElementById('hud').classList.add('hidden');
    document.getElementById('go-title').textContent = is2P ? (p1.score >= p2.score ? 'P1 WINS!' : 'P2 WINS!') : (reason === 'finish' ? '🏖 FAR SHORE REACHED!' : 'SESSION COMPLETE');
    document.getElementById('go-stars').textContent = '★'.repeat(stars) + '☆'.repeat(3 - stars);
    document.getElementById('go-score').textContent = is2P ? `${finalScore} vs ${Math.floor(p2.score)}` : String(finalScore);
    document.getElementById('go-pearls').textContent = (isAutoPreview || isTutorial) ? '+0 (Demo)' : `+${pearlsRun}`;
    document.getElementById('go-heat').textContent = currentMode === 'heat' ? `${Math.max(0, ...heatScores, currentWaveHeat).toFixed(1)}` : `${airTricksRun} Tricks`;
    document.getElementById('go-hits').textContent = `${tagsRun} / ${rocksHitRun}`;
    document.getElementById('go-rank-badge').textContent = rank === 1 ? '🥇 #1 CHAMPION!' : `🏆 RANK #${rank}`;
    const gapEl = document.getElementById('go-rank-gap');
    if (rank > 1 && gap > 0) { gapEl.textContent = `${gap} pts to #${rank - 1}`; gapEl.classList.remove('hidden'); }
    else gapEl.classList.add('hidden');
    document.getElementById('btn-go-again').textContent = '🔄 SURF AGAIN';
    document.getElementById('btn-go-next').classList.remove('hidden');
    document.getElementById('btn-go-shop').classList.remove('hidden');
    document.getElementById('gameover-overlay').classList.remove('hidden');
}

// =========================================================================
// 10. MAIN UPDATE & RENDER LOOP
// =========================================================================
function update(dt) {
    worldTime += dt;
    if (gameState !== 'playing') {
        // Gentle ambient Splash surfer animation
        p1.x = W * 0.34; p1.y = waveY(p1.x, worldTime);
        return;
    }
    if (holdDownActive) {
        holdDownBreath -= dt * 0.22;
        document.getElementById('holddown-bar').style.width = `${Math.max(0, holdDownBreath * 100)}%`;
        if (holdDownBreath <= 0) {
            holdDownActive = false;
            AudioEngine.setUnderwater(false);
            document.getElementById('holddown-ui').classList.add('hidden');
            p1.hearts--;
            if (p1.hearts <= 0) endRun('wipeout');
        }
        return;
    }
    if (towInActive) {
        towInTimer -= dt;
        p1.y = waveY(p1.x, worldTime);
        if (towInTimer <= 0) { towInActive = false; showCallout('DROP IN!'); }
        return;
    }
    if (finishActive) {
        finishTimer -= dt;
        confetti.forEach(cf => { cf.y += cf.vy * dt; cf.x += cf.vx * dt; });
        if (finishTimer <= 0) endRun('finish');
        return;
    }

    runTime += dt;
    autosaveTimer += dt;
    if (autosaveTimer >= 20) { autosaveTimer = 0; saveCheckpoint(); }

    const st = getStage();
    const gear = SPEED_GEARS[speedGearIdx];
    const gp = pollGamepad();
    const board = BOARDS.find(b => b.id === saveData.board) || BOARDS[0];
    const fin = FINS.find(f => f.id === saveData.fin) || FINS[0];

    // P1 Steering (world-mirrored cleanly for Right-handers)
    let ix = joyVec.x + gyroTilt.x + gp.x;
    let iy = joyVec.y + gyroTilt.y + gp.y;
    if (keys['KeyA'] || (!is2P && keys['ArrowLeft'])) ix -= 1;
    if (keys['KeyD'] || (!is2P && keys['ArrowRight'])) ix += 1;
    if (keys['KeyW'] || (!is2P && keys['ArrowUp'])) iy -= 1;
    if (keys['KeyS'] || (!is2P && keys['ArrowDown'])) iy += 1;
    if (isRightHander()) ix = -ix;
    if (isAutoPreview) {
        ix = Math.sin(worldTime * 1.4) * 0.4;
        iy = Math.cos(worldTime * 1.9) * 0.5;
        if (Math.random() < 0.008) triggerJump(p1);
    }

    const boostOn = boostByMouse || boostByKey || boostPointerId !== null || gp.boost || p1.surgeTimer > 0;
    const activeBoost = boostOn && p1.boost > 2;
    if (activeBoost && p1.surgeTimer <= 0) p1.boost = Math.max(0, p1.boost - dt * 32);
    else p1.boost = Math.min(100, p1.boost + dt * 15);

    const speedMul = st.speedMul * gear.mul * board.spd * fin.spd * (activeBoost ? 1.38 : 1.0) * (p1.craft === 'ski' ? 1.15 : 1.0);
    p1.speedKts = Math.min(62, Math.round((st.baseKts + 4) * speedMul));
    distanceM += (p1.speedKts * 0.72) * dt;

    // Move P1
    const moveSpd = (260 + saveData.upgrades.fin * 12) * board.carve * fin.carve;
    p1.x = Math.max(W * 0.10, Math.min(W * 0.78, p1.x + ix * moveSpd * dt));
    const surfBaseY = waveY(p1.x, worldTime);
    p1.y = Math.max(H * 0.20, Math.min(H * 0.86, p1.y + iy * moveSpd * 0.85 * dt));
    if (Math.abs(iy) < 0.1) p1.y += (surfBaseY - p1.y) * Math.min(1, dt * 3.2);

    // Jump physics
    if (p1.airZ > 0 || p1.airVz > 0) {
        p1.airZ += p1.airVz * dt;
        p1.airVz -= 980 * jumpScale() * dt;
        if (p1.airZ <= 0) { p1.airZ = 0; p1.airVz = 0; p1.trick = ''; }
    }
    if (p1.trickTimer > 0) p1.trickTimer -= dt;
    if (p1.invuln > 0) p1.invuln -= dt;
    if (p1.duckTimer > 0) p1.duckTimer -= dt;
    if (p1.kickCooldown > 0) p1.kickCooldown -= dt;
    if (p1.shieldTimer > 0) p1.shieldTimer -= dt;
    if (p1.magnetTimer > 0) p1.magnetTimer -= dt;
    if (p1.surgeTimer > 0) p1.surgeTimer -= dt;
    if (p1.comboTimer > 0) { p1.comboTimer -= dt; if (p1.comboTimer <= 0) p1.combo = 1.0; }
    p1.wake.unshift({ x: p1.x, y: p1.y }); if (p1.wake.length > 14) p1.wake.pop();

    // Fair passive distance points (no idle win!)
    const distPts = 0.32 * (p1.speedKts * 0.72) * dt;
    p1.score += is2P ? distPts : distPts * gear.scoreMul;

    // P2 Update
    if (is2P && p2.alive) {
        let px = 0, py = 0;
        if (keys['ArrowLeft']) px -= 1;
        if (keys['ArrowRight']) px += 1;
        if (keys['ArrowUp']) py -= 1;
        if (keys['ArrowDown']) py += 1;
        if (isRightHander()) px = -px;
        p2.x = Math.max(W * 0.10, Math.min(W * 0.78, p2.x + px * 250 * dt));
        p2.y = Math.max(H * 0.20, Math.min(H * 0.86, p2.y + py * 210 * dt));
        if (p2.airZ > 0 || p2.airVz > 0) { p2.airZ += p2.airVz * dt; p2.airVz -= 980 * jumpScale() * dt; if (p2.airZ < 0) p2.airZ = 0; }
        if (p2.invuln > 0) p2.invuln -= dt;
        p2.score += distPts;
        p2.wake.unshift({ x: p2.x, y: p2.y }); if (p2.wake.length > 12) p2.wake.pop();
    }

    // Spawns
    const scrollSpd = 210 * speedMul;
    spawnTimers.pearl -= dt;
    if (spawnTimers.pearl <= 0) {
        spawnTimers.pearl = 0.85 + Math.random() * 0.6;
        entities.push({ type: 'pearl', x: W + 40, y: waveY(W, worldTime) + (Math.random() - 0.5) * 140, r: 12 });
    }
    spawnTimers.rock -= dt;
    if (spawnTimers.rock <= 0) {
        spawnTimers.rock = Math.max(1.5, 3.2 - st.speedMul * 0.8);
        entities.push({ type: 'rock', x: W + 50, y: H * 0.30 + Math.random() * H * 0.52, r: 22 });
    }
    spawnTimers.debris -= dt;
    if (spawnTimers.debris <= 0) {
        spawnTimers.debris = 4.2 + Math.random() * 2;
        entities.push({ type: 'debris', x: W + 50, y: H * 0.28 + Math.random() * H * 0.50, r: 18 });
    }
    spawnTimers.creature -= dt;
    if (spawnTimers.creature <= 0) {
        spawnTimers.creature = 2.6 + Math.random() * 1.6;
        const cdef = CREATURE_DEFS[Math.floor(Math.random() * CREATURE_DEFS.length)];
        const spawnX = (saveData.pet === 'puffin' && cdef.id === 'shark') ? W + 380 : W + 80;
        const cy = cdef.id === 'albatross' ? Math.max(70, waveY(W, worldTime) - 65) : H * 0.26 + Math.random() * H * 0.54;
        entities.push({ type: 'creature', kind: cdef.id, x: spawnX, y: cy, r: 22, tagged: false });
    }
    spawnTimers.ring -= dt;
    if (spawnTimers.ring <= 0) {
        spawnTimers.ring = 8 + Math.random() * 4;
        entities.push({ type: 'ring', x: W + 60, y: waveY(W, worldTime) - 24, r: 28 });
    }
    spawnTimers.surprise -= dt;
    if (spawnTimers.surprise <= 0) {
        spawnTimers.surprise = 11 + Math.random() * 5;
        const kinds = ['shield', 'magnet', 'surge', 'heal'];
        entities.push({ type: 'surprise', kind: kinds[Math.floor(Math.random() * kinds.length)], x: W + 60, y: H * 0.34 + Math.random() * H * 0.38, r: 18 });
    }
    spawnTimers.rescue -= dt;
    if (spawnTimers.rescue <= 0) {
        spawnTimers.rescue = 14 + Math.random() * 6;
        entities.push({ type: 'rescue', x: W + 70, y: H * 0.35 + Math.random() * H * 0.40, r: 24 });
    }
    // Spawn hollow 2.5D ribbed barrels (matches Play Store listing!)
    spawnTimers.barrel -= dt;
    if (spawnTimers.barrel <= 0) {
        spawnTimers.barrel = 9.5 + Math.random() * 5.0;
        const bw = 150 + Math.random() * 70;
        barrels.push({ x: W + 80, y: waveY(W, worldTime) - 4, w: bw, h: 78 + Math.min(28, st.speedMul * 18), exited: false });
    }
    // Spawn break-scaled curling closeouts
    spawnTimers.closeout -= dt;
    if (spawnTimers.closeout <= 0 && !isTutorial && currentMode !== 'zen') {
        spawnTimers.closeout = 16 + Math.random() * 8;
        closeouts.push({ x: W + 90, w: 68, h: H * 0.28 });
    }

    // Update barrels & detect deep tube riding
    let p1InTube = false;
    for (let i = barrels.length - 1; i >= 0; i--) {
        const br = barrels[i];
        br.x -= scrollSpd * 0.88 * dt;
        const inX = p1.x > br.x + 12 && p1.x < br.x + br.w - 12;
        const inY = Math.abs((p1.y - p1.airZ) - br.y) < br.h * 0.48;
        if (inX && inY && p1.airZ < 16) {
            p1InTube = true;
            p1.barrelTime += dt;
            p1.score += 135 * p1.combo * dt;
            p1.boost = Math.min(100, p1.boost + dt * 18);
        } else if (p1.inBarrel && !br.exited && p1.x >= br.x + br.w - 14 && p1.barrelTime >= 0.45) {
            br.exited = true;
            barrelsRun++;
            p1.score += Math.round(260 * p1.combo);
            p1.barrelTime = 0;
            tickBounty('barrel');
            showCallout('SPIT!! +260');
            AudioEngine.tone(720, 0.22, 'triangle', 0.2);
            NativeBridge.haptic('med');
        }
        if (br.x + br.w < -120) barrels.splice(i, 1);
    }
    p1.inBarrel = p1InTube;

    // Update closeouts (duck-dive or kick-out to dodge cleanly!)
    for (let i = closeouts.length - 1; i >= 0; i--) {
        const co = closeouts[i];
        co.x -= scrollSpd * 1.06 * dt;
        if (p1.invuln <= 0 && p1.duckTimer <= 0 && p1.airZ < 28 && p1.x > co.x - 16 && p1.x < co.x + co.w * 0.72 && Math.abs(p1.y - waveY(p1.x, worldTime)) < co.h * 0.6) {
            if (p1.shieldTimer > 0) {
                p1.shieldTimer = 0; p1.invuln = 1.1; showCallout('SHIELD SAVED!');
            } else {
                rocksHitRun++; p1.hearts--; p1.invuln = 1.8;
                NativeBridge.haptic('heavy');
                AudioEngine.tone(110, 0.26, 'sawtooth', 0.22);
                if (p1.hearts <= 0) { endRun('wipeout'); return; }
                else startHoldDown();
            }
            closeouts.splice(i, 1); continue;
        }
        if (co.x + co.w < -120) closeouts.splice(i, 1);
    }

    // Entities update & collisions
    for (let i = entities.length - 1; i >= 0; i--) {
        const e = entities[i];
        e.x -= scrollSpd * dt;
        if (e.type === 'pearl' && p1.magnetTimer > 0 || (e.type === 'pearl' && saveData.pet === 'turtle')) {
            const dx = p1.x - e.x, dy = (p1.y - p1.airZ) - e.y;
            const d = Math.hypot(dx, dy);
            const rad = p1.magnetTimer > 0 ? 220 : 120;
            if (d < rad && d > 1) { e.x += (dx / d) * 380 * dt; e.y += (dy / d) * 380 * dt; }
        }
        const hitDist = Math.hypot(e.x - p1.x, e.y - (p1.y - p1.airZ));
        if (hitDist < e.r + 22) {
            if (e.type === 'pearl') {
                if (!isAutoPreview && !isTutorial && !is2P) saveData.pearls += 1;
                pearlsRun += 1; p1.score += 35;
                AudioEngine.tone(880, 0.08, 'sine', 0.12);
                entities.splice(i, 1); continue;
            } else if (e.type === 'ring') {
                p1.boost = 100; p1.score += 180;
                showCallout('BOOST RING +180!');
                AudioEngine.tone(620, 0.16, 'triangle', 0.16);
                entities.splice(i, 1); continue;
            } else if (e.type === 'surprise') {
                const slot = surprisesInv.findIndex(v => v === null);
                if (slot !== -1) { surprisesInv[slot] = e.kind; renderSurpriseDock(); showToast(`Got ${e.kind.toUpperCase()} (${slot + 1})`); }
                else { p1.score += 100; }
                entities.splice(i, 1); continue;
            } else if (e.type === 'rescue') {
                rescuesRun++; if (!isAutoPreview && !isTutorial && !is2P) saveData.pearls += 5;
                pearlsRun += 5; p1.score += 240; tickBounty('rescue');
                showCallout('NET CUT! +5 Pearls');
                AudioEngine.tone(540, 0.2, 'sine', 0.16);
                entities.splice(i, 1); continue;
            } else if (e.type === 'debris') {
                debrisRun++; p1.score += 120; tickBounty('debris');
                showCallout('CLEANUP SMASH +120');
                entities.splice(i, 1); continue;
            } else if (e.type === 'creature' && !e.tagged) {
                e.tagged = true; tagsRun++; p1.score += Math.round(110 * p1.combo);
                p1.combo = Math.min(5.0, p1.combo + 0.25); p1.comboTimer = 4.5;
                if (!isAutoPreview && !isTutorial && !is2P && !saveData.unlockedCreatures.includes(e.kind)) {
                    saveData.unlockedCreatures.push(e.kind);
                    showToast(`📖 Unlocked ${e.kind.toUpperCase()}!`);
                }
                if (e.kind === 'whale') { p1.airVz = 480 * jumpScale(); showCallout('WHALE LAUNCH!'); }
                AudioEngine.playCreature(e.kind, (worldToScreenX(e.x) / W) * 2 - 1);
                tickBounty('tags');
                continue;
            } else if (e.type === 'rock' && p1.invuln <= 0 && p1.airZ < 24) {
                if (p1.shieldTimer > 0) {
                    p1.shieldTimer = 0; p1.invuln = 1.0; showCallout('SHIELD SAVED!');
                } else if (saveData.pet === 'crab' && Math.random() < 0.20) {
                    p1.invuln = 1.0; showCallout('🦀 SHELL BLOCK!');
                } else {
                    rocksHitRun++; p1.hearts--; p1.invuln = 1.6;
                    NativeBridge.haptic('heavy');
                    AudioEngine.tone(120, 0.24, 'sawtooth', 0.22);
                    if (p1.hearts <= 0) { endRun('wipeout'); return; }
                    else if (Math.random() < 0.45) startHoldDown();
                }
                entities.splice(i, 1); continue;
            }
        }
        // P2 Duel collision parity (Pearls, Rings, Creatures & Rocks)
        if (is2P && p2.alive) {
            const d2 = Math.hypot(e.x - p2.x, e.y - (p2.y - p2.airZ));
            if (d2 < e.r + 22) {
                if (e.type === 'pearl') { p2.score += 35; AudioEngine.tone(820, 0.07, 'sine', 0.1); entities.splice(i, 1); continue; }
                if (e.type === 'ring') { p2.boost = 100; p2.score += 180; entities.splice(i, 1); continue; }
                if (e.type === 'debris') { p2.score += 120; entities.splice(i, 1); continue; }
                if (e.type === 'creature' && !e.tagged) { e.tagged = true; p2.score += 110; continue; }
                if (e.type === 'rock' && p2.invuln <= 0 && p2.airZ < 24) {
                    p2.hearts--; p2.invuln = 1.5; NativeBridge.haptic('med');
                    if (p2.hearts <= 0) { p2.alive = false; endRun('wipeout'); return; }
                    entities.splice(i, 1); continue;
                }
            }
        }
        if (e.x < -120) entities.splice(i, 1);
    }

    // Record PB Ghost
    ghostRecTimer += dt;
    if (ghostRecTimer >= 0.4 && ghostRec.length < 80) {
        ghostRecTimer = 0;
        ghostRec.push(Math.max(0, Math.min(1, p1.y / H)));
    }

    // Far-Shore celebration at 100%
    if (distanceM >= targetDistM && !finishActive) {
        finishActive = true; finishTimer = 2.2;
        p1.invuln = 5.0;
        for (let i = 0; i < 40; i++) {
            confetti.push({ x: W * 0.6 + Math.random() * W * 0.35, y: H * 0.2, vx: (Math.random() - 0.5) * 90, vy: 80 + Math.random() * 140, c: ['#facc15', '#38bdf8', '#34d399', '#fb7185'][i % 4] });
        }
        showCallout('🏖 FAR SHORE!');
    }

    // Update cached HUD
    document.getElementById('hud-score').textContent = String(Math.floor(p1.score));
    document.getElementById('hud-combo').textContent = `x${p1.combo.toFixed(1)}`;
    document.getElementById('hud-pearls').textContent = String(pearlsRun);
    document.getElementById('hud-kts').textContent = `${p1.speedKts} kt`;
    document.getElementById('hud-boost-bar').style.width = `${p1.boost}%`;
    const pct = Math.min(100, Math.round((distanceM / targetDistM) * 100));
    document.getElementById('hud-prog-bar').style.width = `${pct}%`;
    document.getElementById('hud-dist').textContent = `${pct}%`;
    const mm = Math.floor(runTime / 60), ss = String(Math.floor(runTime % 60)).padStart(2, '0');
    document.getElementById('hud-time').textContent = `${mm}:${ss}`;
    if (is2P) document.getElementById('hud-p2-score').textContent = `P2: ${Math.floor(p2.score)} ${'♥'.repeat(Math.max(0, p2.hearts))}`;
    const hk = `${p1.hearts}/${p1.maxHearts}`;
    if (prevDomCache.hearts !== hk) {
        prevDomCache.hearts = hk;
        document.getElementById('hud-hearts').innerHTML = Array.from({ length: p1.maxHearts }, (_, i) =>
            `<svg width="14" height="13" viewBox="0 0 24 24"><path d="M12 21s-7-4.5-9.5-9C.5 8 3 4 7 4c2.2 0 4 1.2 5 3 1-1.8 2.8-3 5-3 4 0 6.5 4 4.5 8-2.5 4.5-9.5 9-9.5 9z" fill="${i < p1.hearts ? '#fb7185' : 'rgba(148,163,184,0.35)'}"/></svg>`
        ).join('');
    }
}

function render() {
    const st = getStage();
    // Sky
    const sg = ctx.createLinearGradient(0, 0, 0, H * 0.55);
    sg.addColorStop(0, st.sky[0]); sg.addColorStop(0.55, st.sky[1]); sg.addColorStop(1, st.sky[2]);
    ctx.fillStyle = sg; ctx.fillRect(0, 0, W, H);

    // Sun / Moon
    ctx.fillStyle = st.isCold ? '#e0f2fe' : '#fef08a';
    ctx.beginPath(); ctx.arc(W * 0.78, H * 0.17, 30, 0, Math.PI * 2); ctx.fill();

    // Landmarks
    drawLandmarks(st);

    // Rolling Ocean Wave
    const wg = ctx.createLinearGradient(0, H * 0.35, 0, H);
    wg.addColorStop(0, st.water[0]); wg.addColorStop(0.5, st.water[1]); wg.addColorStop(1, st.water[2]);
    ctx.fillStyle = wg;
    ctx.beginPath();
    ctx.moveTo(0, H);
    for (let sx = 0; sx <= W; sx += 18) {
        const wx = screenToWorldX(sx);
        ctx.lineTo(sx, waveY(wx, worldTime));
    }
    ctx.lineTo(W, H); ctx.closePath(); ctx.fill();

    // Crest foam
    ctx.strokeStyle = 'rgba(255,255,255,0.85)'; ctx.lineWidth = 4;
    ctx.beginPath();
    for (let sx = 0; sx <= W; sx += 18) {
        const y = waveY(screenToWorldX(sx), worldTime);
        if (sx === 0) ctx.moveTo(sx, y); else ctx.lineTo(sx, y);
    }
    ctx.stroke();

    // Ghost PB indicator
    const ghostArr = saveData.ghostByStage[st.id];
    if (ghostArr && ghostArr.length >= 2 && gameState === 'playing' && !finishActive) {
        const idx = Math.min(ghostArr.length - 1, Math.floor((distanceM / targetDistM) * (ghostArr.length - 1)));
        const gy = ghostArr[idx] * H;
        ctx.save(); ctx.globalAlpha = 0.28; ctx.fillStyle = '#fef08a';
        ctx.beginPath(); ctx.arc(worldToScreenX(p1.x + 28), gy - 12, 10, 0, Math.PI * 2); ctx.fill();
        ctx.restore();
    }

    // Entities
    entities.forEach(e => {
        const ex = worldToScreenX(e.x);
        if (e.type === 'pearl') {
            ctx.fillStyle = '#fef08a'; ctx.beginPath(); ctx.arc(ex, e.y, 9, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#fff'; ctx.beginPath(); ctx.arc(ex - 2.5, e.y - 2.5, 3, 0, Math.PI * 2); ctx.fill();
        } else if (e.type === 'rock') {
            // Colorblind-safe pulsing red triangle
            ctx.fillStyle = '#fb7185';
            ctx.beginPath(); ctx.moveTo(ex, e.y - 20); ctx.lineTo(ex + 20, e.y + 16); ctx.lineTo(ex - 20, e.y + 16); ctx.closePath(); ctx.fill();
            ctx.fillStyle = '#334155';
            ctx.beginPath(); ctx.moveTo(ex, e.y - 12); ctx.lineTo(ex + 13, e.y + 12); ctx.lineTo(ex - 13, e.y + 12); ctx.closePath(); ctx.fill();
        } else if (e.type === 'debris') {
            // Colorblind-safe rotating gold diamond
            ctx.save(); ctx.translate(ex, e.y); ctx.rotate(worldTime * 2);
            ctx.fillStyle = '#facc15'; ctx.fillRect(-12, -12, 24, 24);
            ctx.restore();
        } else if (e.type === 'ring') {
            ctx.strokeStyle = '#34d399'; ctx.lineWidth = 6;
            ctx.beginPath(); ctx.ellipse(ex, e.y, 12, 28, 0, 0, Math.PI * 2); ctx.stroke();
        } else if (e.type === 'surprise') {
            ctx.fillStyle = '#a855f7'; ctx.beginPath(); ctx.arc(ex, e.y, 15, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#fef08a'; ctx.font = '900 15px Inter'; ctx.textAlign = 'center'; ctx.fillText('?', ex, e.y + 5); ctx.textAlign = 'left';
        } else if (e.type === 'rescue') {
            ctx.strokeStyle = '#fde68a'; ctx.lineWidth = 2.5;
            ctx.strokeRect(ex - 16, e.y - 16, 32, 32);
            ctx.fillStyle = '#34d399'; ctx.beginPath(); ctx.arc(ex, e.y, 8, 0, Math.PI * 2); ctx.fill();
        } else if (e.type === 'creature') {
            drawCreatureCanvas(e, ex, e.y, 40);
        }
    });

    if (finishActive) drawBeachFinish();
    // Draw hollow 2.5D ribbed barrels
    barrels.forEach(br => {
        const bx = worldToScreenX(br.x + br.w);
        const bw = br.w;
        ctx.save();
        const bg = ctx.createLinearGradient(bx, br.y - br.h, bx, br.y + br.h * 0.4);
        bg.addColorStop(0, 'rgba(14,165,233,0.92)');
        bg.addColorStop(0.55, 'rgba(3,105,161,0.75)');
        bg.addColorStop(1, 'rgba(4,47,46,0.45)');
        ctx.fillStyle = bg;
        ctx.beginPath();
        ctx.roundRect(bx, br.y - br.h * 0.72, bw, br.h * 1.15, 28);
        ctx.fill();
        // Ribbed translucent water lines
        ctx.strokeStyle = 'rgba(186,230,253,0.35)'; ctx.lineWidth = 2;
        for (let r = 1; r < 6; r++) {
            const rx = bx + (bw / 6) * r;
            ctx.beginPath(); ctx.moveTo(rx, br.y - br.h * 0.68); ctx.quadraticCurveTo(rx + 8, br.y - 8, rx - 4, br.y + br.h * 0.36); ctx.stroke();
        }
        // Sunlit exit keyhole
        ctx.fillStyle = 'rgba(34,211,238,0.42)';
        ctx.beginPath(); ctx.ellipse(worldToScreenX(br.x + br.w - 18), br.y - 4, 18, br.h * 0.38, 0, 0, Math.PI * 2); ctx.fill();
        ctx.restore();
    });
    // Draw curling closeouts
    closeouts.forEach(co => {
        const cx = worldToScreenX(co.x + co.w);
        const cy = waveY(co.x, worldTime);
        ctx.save();
        ctx.fillStyle = 'rgba(240,249,255,0.88)';
        ctx.beginPath();
        ctx.moveTo(cx, cy + 28);
        ctx.quadraticCurveTo(cx + co.w * 0.5, cy - co.h * 0.62, cx + co.w, cy + 28);
        ctx.closePath(); ctx.fill();
        ctx.strokeStyle = '#38bdf8'; ctx.lineWidth = 4; ctx.stroke();
        ctx.restore();
    });
    if (is2P) drawSurfer(p2);
    drawSurfer(p1);
    drawPuffinRadar();
}

function loop(ts) {
    if (!lastFrameTs) lastFrameTs = ts;
    const dt = Math.min(0.05, Math.max(0.001, (ts - lastFrameTs) / 1000));
    lastFrameTs = ts;
    update(dt);
    render();
    requestAnimationFrame(loop);
}

// =========================================================================
// 11. UI, MODALS, SHOP, SCOREBOARD, INSTALL HUB & SYNC
// =========================================================================
function hideAllOverlays() {
    document.getElementById('title-splash').classList.add('hidden');
    MODAL_IDS.forEach(id => document.getElementById(id).classList.add('hidden'));
    modalStack = [];
}
function openModal(id) {
    if (gameState === 'playing') pauseGame(true);
    document.getElementById(id).classList.remove('hidden');
    if (!modalStack.includes(id)) modalStack.push(id);
}
function closeTopModal() {
    const id = modalStack.pop();
    if (id) document.getElementById(id).classList.add('hidden');
    if (!modalStack.length && modalPaused) resumeGame();
}
function openMenu(tab = 'play') {
    hideAllOverlays();
    gameState = 'menu';
    document.getElementById('hud').classList.add('hidden');
    document.getElementById('menu-overlay').classList.remove('hidden');
    switchTab(tab);
    renderMenu();
}
function switchTab(tab) {
    ['play', 'quiver', 'records'].forEach(t => {
        document.getElementById(`tab-${t}`).classList.toggle('hidden', t !== tab);
        document.getElementById(`tab-btn-${t}`).classList.toggle('active', t === tab);
    });
}
function applySettingsUI() {
    document.body.className = `hud-sz-${saveData.settings.hudSize}` + (saveData.settings.gfx === 'low' ? ' gfx-low' : '') + (saveData.settings.leftHand ? ' hud-left' : '');
    const langObj = LANGS.find(l => l.code === saveData.lang) || LANGS[0];
    const L = I18N[saveData.lang] || I18N.en;
    document.getElementById('btn-splash-play').innerHTML = `🏄 ${L.play}`;
    document.getElementById('btn-start-run').innerHTML = `🏄 ${L.start}`;
    document.getElementById('pause-title').textContent = L.paused;
    document.getElementById('menu-overlay').classList.toggle('rtl-text', !!langObj.rtl);
    document.getElementById('btn-mute').textContent = saveData.settings.muted ? '🔇' : '🔊';
    document.getElementById('btn-set-lefthand').textContent = `Left-Hand HUD: ${saveData.settings.leftHand ? 'ON' : 'OFF'}`;
    document.getElementById('btn-set-haptics').classList.toggle('active', saveData.settings.haptics);
    document.getElementById('btn-set-haptics').textContent = `Haptics: ${saveData.settings.haptics ? 'ON' : 'OFF'}`;
    document.getElementById('btn-set-tts').classList.toggle('active', saveData.settings.tts);
    document.getElementById('btn-set-tts').textContent = `Voice TTS: ${saveData.settings.tts ? 'ON' : 'OFF'}`;
    document.getElementById('btn-set-gyro').classList.toggle('active', saveData.settings.gyro);
    document.getElementById('btn-set-gyro').textContent = `Gyro Tilt: ${saveData.settings.gyro ? 'ON' : 'OFF'}`;
    document.getElementById('btn-splash-resume').classList.toggle('hidden', !saveData.checkpoint);
}

function updateMenuHudMeta() {
    const st = getStage();
    document.getElementById('hud-stage').textContent = st.name;
    document.getElementById('hud-mode-badge').textContent = currentMode.toUpperCase();
    document.getElementById('menu-pearls').textContent = `${saveData.pearls} Pearls`;
    document.getElementById('menu-stars').textContent = `${getTotalStars()} / 36 ⭐`;
    const best = saveData.bestByStageMode[`${st.id}_${saveData.mode}`] || 0;
    document.getElementById('rep-name').textContent = `${st.name} · ${st.country}`;
    document.getElementById('rep-meta').textContent = `${st.dir === 'R' ? 'RIGHT' : (st.dir === 'A' ? 'A-FRAME' : 'LEFT')} · ${st.breakType} · ${st.ft} @ ${st.period} · ${st.tempC}°C · Best: ${best}`;
}

function renderMenu() {
    updateMenuHudMeta();
    // Stage & Lang selects
    const selSt = document.getElementById('sel-stage');
    if (!selSt.children.length) {
        STAGES.forEach((s, i) => {
            const o = document.createElement('option');
            o.value = String(i); o.textContent = `${i + 1}. ${s.name} (${s.country})`;
            selSt.appendChild(o);
        });
    }
    selSt.value = String(saveData.stageIdx);
    document.getElementById('sel-mode').value = saveData.mode;
    const selL = document.getElementById('sel-lang');
    if (!selL.children.length) {
        LANGS.forEach(l => {
            const o = document.createElement('option'); o.value = l.code; o.textContent = l.label; selL.appendChild(o);
        });
    }
    selL.value = saveData.lang;

    // Tour dots
    document.getElementById('tour-dots').innerHTML = STAGES.map((s, i) => {
        const done = (saveData.starsByStage[s.id] || 0) > 0;
        return `<button class="tour-dot ${i === saveData.stageIdx ? 'active' : ''} ${done ? 'done' : ''}" data-st="${i}" aria-label="${s.name}"></button>`;
    }).join('');
    document.querySelectorAll('#tour-dots .tour-dot').forEach(btn => {
        btn.onclick = () => { saveData.stageIdx = Number(btn.dataset.st); persistSave(); renderMenu(); };
    });

    // Bounties
    ensureActiveBounties();
    document.getElementById('menu-bounties').innerHTML = saveData.bounties.map(b => {
        const def = BOUNTY_POOL.find(bp => bp.id === b.id) || BOUNTY_POOL[0];
        return `<div class="card"><div style="font-size:12px;font-weight:800;color:${b.done ? '#34d399' : '#fff'};">${b.done ? '✓ ' : ''}${def.text}</div><div style="font-size:11px;color:#94a3b8;">${Math.min(b.prog, def.target)} / ${def.target} · +${def.reward} Pearls</div></div>`;
    }).join('');

    // Fins & Upgrades
    document.getElementById('fin-chips').innerHTML = FINS.map(f =>
        `<button class="btn-chip ${saveData.fin === f.id ? 'active' : ''}" data-fin="${f.id}">${f.name}</button>`
    ).join('');
    document.querySelectorAll('#fin-chips [data-fin]').forEach(el => {
        el.onclick = () => { saveData.fin = el.dataset.fin; persistSave(); renderMenu(); };
    });
    document.getElementById('btn-stance-reg').classList.toggle('active', saveData.stance === 'regular');
    document.getElementById('btn-stance-goofy').classList.toggle('active', saveData.stance === 'goofy');
    document.getElementById('btn-craft-default').textContent = `Start: ${saveData.startCraft === 'ski' ? 'Eco-Ski' : 'Board'}`;

    document.getElementById('upgrade-grid').innerHTML = SHOP_UPGRADES.map(u => {
        const lv = saveData.upgrades[u.id] || 0;
        const cost = u.base + lv * 30;
        return `<button class="btn btn-sm" data-upg="${u.id}">${u.name} Lv.${lv}/${u.max}${lv >= u.max ? ' MAX' : ` · ${cost}`}</button>`;
    }).join('');
    document.querySelectorAll('#upgrade-grid [data-upg]').forEach(el => {
        el.onclick = () => {
            const u = SHOP_UPGRADES.find(x => x.id === el.dataset.upg);
            const lv = saveData.upgrades[u.id] || 0;
            const cost = u.base + lv * 30;
            if (lv >= u.max) return;
            if (saveData.pearls < cost) { showToast('Need more Pearls!'); return; }
            saveData.pearls -= cost; saveData.upgrades[u.id] = lv + 1;
            persistSave(); showToast(`${u.name} Lv.${lv + 1}!`); renderMenu();
        };
    });

    // Boards
    document.getElementById('board-grid').innerHTML = BOARDS.map(b => {
        const owned = saveData.ownedBoards.includes(b.id);
        const eq = saveData.board === b.id;
        return `<button class="btn-chip ${eq ? 'active' : ''}" data-brd="${b.id}" style="padding:8px;text-align:center;">${b.name}<br><span style="color:#fde047;">${eq ? 'EQUIPPED' : (owned ? 'Select' : (b.reqStars ? `${b.reqStars}★` : `${b.cost} 🦪`))}</span></button>`;
    }).join('');
    document.querySelectorAll('#board-grid [data-brd]').forEach(el => {
        el.onclick = () => {
            const b = BOARDS.find(x => x.id === el.dataset.brd);
            if (!saveData.ownedBoards.includes(b.id)) {
                if (b.reqStars) { showToast(`Unlock at ${b.reqStars} Stars!`); return; }
                if (saveData.pearls < b.cost) { showToast('Need more Pearls!'); return; }
                saveData.pearls -= b.cost; saveData.ownedBoards.push(b.id);
            }
            saveData.board = b.id; persistSave(); renderMenu();
        };
    });

    // Outfits
    document.getElementById('outfit-grid').innerHTML = OUTFITS.map(o => {
        const owned = saveData.ownedOutfits.includes(o.id);
        return `<button class="btn-chip ${saveData.outfit === o.id ? 'active' : ''}" data-out="${o.id}">${o.name}<br>${owned ? (saveData.outfit === o.id ? 'ON' : 'Use') : `${o.cost} 🦪`}</button>`;
    }).join('');
    document.querySelectorAll('#outfit-grid [data-out]').forEach(el => {
        el.onclick = () => {
            const o = OUTFITS.find(x => x.id === el.dataset.out);
            if (!saveData.ownedOutfits.includes(o.id)) {
                if (saveData.pearls < o.cost) { showToast('Need more Pearls!'); return; }
                saveData.pearls -= o.cost; saveData.ownedOutfits.push(o.id);
            }
            saveData.outfit = o.id; persistSave(); renderMenu();
        };
    });

    // Pets
    document.getElementById('pet-grid').innerHTML = PETS.map(p => {
        const owned = saveData.ownedPets.includes(p.id);
        return `<button class="btn-chip ${saveData.pet === p.id ? 'active' : ''}" data-pet="${p.id}">${p.name}<br><span style="font-size:9px;">${owned ? (saveData.pet === p.id ? 'ON' : p.perk) : `${p.cost} 🦪`}</span></button>`;
    }).join('');
    document.querySelectorAll('#pet-grid [data-pet]').forEach(el => {
        el.onclick = () => {
            const p = PETS.find(x => x.id === el.dataset.pet);
            if (!saveData.ownedPets.includes(p.id)) {
                if (saveData.pearls < p.cost) { showToast('Need more Pearls!'); return; }
                saveData.pearls -= p.cost; saveData.ownedPets.push(p.id);
            }
            saveData.pet = p.id; persistSave(); renderMenu();
        };
    });

    // Scoreboard
    document.getElementById('inp-tag').value = saveData.tag;
    const rows = [...TOUR_BENCHMARKS, ...saveData.scoreboard].filter(e => sbFilter === 'all' || e.mode === sbFilter).sort((a, b) => b.score - a.score).slice(0, 12);
    document.getElementById('scoreboard-list').innerHTML = rows.map((r, i) =>
        `<div class="flex justify-between items-center" style="padding:5px 9px;border-radius:9px;background:rgba(255,255,255,0.05);font-size:12px;">
            <span><b>#${i + 1}</b> ${escapeHtml(r.tag)} <span style="color:#94a3b8;font-size:10px;">(${r.mode.toUpperCase()})</span></span>
            <span style="color:#fde047;font-weight:900;">${r.score}</span>
        </div>`
    ).join('');

    // Sticker Book (all 20 bespoke SVG cards)
    document.getElementById('sticker-count').textContent = `${saveData.unlockedCreatures.length}/20`;
    document.getElementById('logbook-grid').innerHTML = CREATURE_DEFS.map(c => {
        const u = saveData.unlockedCreatures.includes(c.id);
        return `<button class="sticker-card ${u ? '' : 'locked'}" data-cre="${c.id}" aria-label="${c.name}">
            ${getCreatureSvg(c.id)}
            <div style="font-size:11px;font-weight:800;color:#fff;">${c.name}</div>
            <div style="font-size:9px;color:#94a3b8;">${u ? c.fact : 'Tag in ocean'}</div>
        </button>`;
    }).join('');
    document.querySelectorAll('#logbook-grid [data-cre]').forEach(el => {
        el.onclick = () => {
            const c = CREATURE_DEFS.find(x => x.id === el.dataset.cre);
            AudioEngine.unlock();
            AudioEngine.playCreature(c.id, 0);
            AudioEngine.speak(`${c.name}. ${c.fact}`);
        };
    });
}

function renderInstallGuide(dev = 'android') {
    const g = {
        android: '<b>Android Install:</b><ol><li>Tap <b>Install App</b> above (or Chrome menu ⋮ → <i>Add to Home Screen</i>).</li><li>Works full-screen offline anywhere!</li></ol>',
        ios: '<b>iPhone / iPad Install:</b><ol><li>Open this link in <b>Safari</b>.</li><li>Tap <b>Share (↑) → Add to Home Screen</b>.</li><li>(Files Quick Look limits JS games—use Safari PWA.)</li></ol>',
        pc: '<b>PC / Mac Play:</b><ol><li>Click <b>Save Offline File</b> to keep a standalone <code>apex-swell-offline.html</code> copy.</li><li>Supports Keyboard, Mouse, &amp; USB/Bluetooth Gamepads!</li></ol>'
    };
    document.getElementById('install-guide-body').innerHTML = g[dev] || g.android;
}

// Button Bindings
document.querySelectorAll('[data-tab]').forEach(b => b.onclick = () => switchTab(b.dataset.tab));
document.getElementById('btn-splash-play').onclick = () => { AudioEngine.unlock(); openMenu('play'); };
document.getElementById('btn-splash-resume').onclick = () => startRun({ resumeCheckpoint: true });
document.getElementById('btn-splash-menu').onclick = () => { AudioEngine.unlock(); openMenu('quiver'); };
document.getElementById('btn-splash-privacy').onclick = () => { privacyReturnTo = 'splash'; openModal('privacy-overlay'); };
document.getElementById('btn-splash-install').onclick = () => { installReturnTo = 'splash'; openModal('install-overlay'); renderInstallGuide('android'); };
document.getElementById('btn-menu-install').onclick = () => { installReturnTo = 'menu'; openModal('install-overlay'); renderInstallGuide('android'); };
document.getElementById('btn-menu-settings').onclick = () => openModal('settings-overlay');
document.getElementById('btn-menu-close').onclick = () => { hideAllOverlays(); gameState = 'splash'; document.getElementById('title-splash').classList.remove('hidden'); };

document.getElementById('sel-stage').onchange = e => { saveData.stageIdx = Number(e.target.value); persistSave(); renderMenu(); };
document.getElementById('sel-mode').onchange = e => { saveData.mode = e.target.value; persistSave(); renderMenu(); };
document.getElementById('sel-lang').onchange = e => { saveData.lang = e.target.value; persistSave(); applySettingsUI(); renderMenu(); };

document.getElementById('btn-start-run').onclick = () => startRun({ mode: saveData.mode });
document.getElementById('btn-auto-preview').onclick = () => startRun({ mode: saveData.mode, preview: true });
document.getElementById('btn-tutorial').onclick = () => startRun({ mode: 'zen', tutorial: true });
document.getElementById('btn-party-2p').onclick = () => startRun({ mode: 'blitz', twoP: true });

document.getElementById('btn-stance-reg').onclick = () => { saveData.stance = 'regular'; persistSave(); renderMenu(); };
document.getElementById('btn-stance-goofy').onclick = () => { saveData.stance = 'goofy'; persistSave(); renderMenu(); };
document.getElementById('btn-craft-default').onclick = () => { saveData.startCraft = saveData.startCraft === 'ski' ? 'board' : 'ski'; persistSave(); renderMenu(); };
document.getElementById('btn-save-tag').onclick = () => { saveData.tag = sanitizeTag(document.getElementById('inp-tag').value); persistSave(); showToast(`Tag saved: ${saveData.tag}`); renderMenu(); };
document.querySelectorAll('#sb-filters [data-filter]').forEach(el => el.onclick = () => {
    sbFilter = el.dataset.filter;
    document.querySelectorAll('#sb-filters [data-filter]').forEach(x => x.classList.toggle('active', x === el));
    renderMenu();
});

// HUD & Action Buttons
document.getElementById('btn-jump').onclick = () => { AudioEngine.unlock(); triggerJump(p1); };
document.getElementById('btn-kickout').onclick = () => { AudioEngine.unlock(); triggerKickOut(p1); };
document.getElementById('btn-speed').onclick = () => { AudioEngine.unlock(); cycleSpeedGear(); };
document.getElementById('btn-craft-toggle').onclick = () => { AudioEngine.unlock(); toggleCraft(); };
document.getElementById('btn-holddown-tap').onclick = pumpHoldDown;
document.querySelectorAll('#surprise-dock .sup-slot').forEach(el => el.onclick = () => useSurprise(Number(el.dataset.slot)));

document.getElementById('btn-mute').onclick = () => AudioEngine.setMuted(!saveData.settings.muted);
document.getElementById('btn-audio-prompt').onclick = () => AudioEngine.unlock();
document.getElementById('btn-fs').onclick = () => {
    try {
        if (!document.fullscreenElement) document.documentElement.requestFullscreen().catch(() => {});
        else document.exitFullscreen().catch(() => {});
    } catch {}
};
document.getElementById('btn-help').onclick = () => openModal('help-overlay');
document.getElementById('btn-settings-hud').onclick = () => openModal('settings-overlay');
document.getElementById('btn-pause').onclick = () => pauseGame(false);
document.getElementById('btn-stop-resume').onclick = () => { if (gameState === 'playing') pauseGame(false); else if (gameState === 'paused') resumeGame(); };

document.getElementById('btn-resume').onclick = resumeGame;
document.getElementById('btn-restart').onclick = () => startRun({ mode: currentMode });
document.getElementById('btn-pause-menu').onclick = () => openMenu('play');
document.getElementById('btn-photo-mode').onclick = () => {
    captureHeroSnapshot();
    buildMagazineCover(true);
    document.getElementById('pause-overlay').classList.add('hidden');
    document.getElementById('go-title').textContent = '📸 PHOTO COVER';
    document.getElementById('btn-go-again').textContent = '▶ RESUME';
    document.getElementById('btn-go-next').classList.add('hidden');
    document.getElementById('btn-go-shop').classList.add('hidden');
    document.getElementById('gameover-overlay').classList.remove('hidden');
};

document.getElementById('btn-go-again').onclick = () => {
    if (gameState === 'paused') { document.getElementById('gameover-overlay').classList.add('hidden'); resumeGame(); }
    else startRun({ mode: currentMode });
};
document.getElementById('btn-go-next').onclick = () => {
    saveData.stageIdx = (saveData.stageIdx + 1) % STAGES.length;
    persistSave();
    startRun({ mode: saveData.mode === 'daily' ? 'odyssey' : saveData.mode });
};
document.getElementById('btn-go-shop').onclick = () => openMenu('quiver');
document.getElementById('btn-go-menu').onclick = () => openMenu('play');

// Cover Save / Share
document.getElementById('btn-download-cover').onclick = async () => {
    if (IS_NATIVE_APP && coverDataUrl) {
        const b64 = coverDataUrl.split(',')[1];
        const ok = await NativeBridge.shareFileBase64(`apex-swell-${Date.now()}.png`, b64, 'Apex Swell Cover', 'Check out my wave!');
        if (ok) return;
    }
    const a = document.createElement('a'); a.href = coverDataUrl; a.download = 'apex-swell-cover.png'; a.click();
};
document.getElementById('btn-share-cover').onclick = async () => {
    if (IS_NATIVE_APP && coverDataUrl) {
        const b64 = coverDataUrl.split(',')[1];
        await NativeBridge.shareFileBase64(`apex-swell-${Date.now()}.png`, b64, 'Apex Swell Cover', 'My best wave in Apex Swell!');
        return;
    }
    if (navigator.share && coverBlob) {
        try {
            const f = new File([coverBlob], 'apex-swell-cover.png', { type: 'image/png' });
            await navigator.share({ title: 'Apex Swell', files: [f] });
            return;
        } catch {}
    }
    document.getElementById('btn-download-cover').click();
};

// Settings Modal
document.getElementById('btn-settings-close').onclick = () => closeTopModal();
document.getElementById('btn-help-close').onclick = () => closeTopModal();
document.getElementById('btn-privacy-close').onclick = () => closeTopModal();
document.getElementById('btn-install-close').onclick = () => closeTopModal();
document.querySelectorAll('[data-gfx]').forEach(el => el.onclick = () => {
    saveData.settings.gfx = el.dataset.gfx;
    document.querySelectorAll('[data-gfx]').forEach(x => x.classList.toggle('active', x === el));
    persistSave(); resizeCanvas(); applySettingsUI();
});
document.querySelectorAll('[data-sz]').forEach(el => el.onclick = () => {
    saveData.settings.hudSize = el.dataset.sz;
    document.querySelectorAll('[data-sz]').forEach(x => x.classList.toggle('active', x === el));
    persistSave(); applySettingsUI();
});
document.getElementById('btn-set-lefthand').onclick = () => { saveData.settings.leftHand = !saveData.settings.leftHand; persistSave(); applySettingsUI(); };
document.getElementById('btn-set-haptics').onclick = () => { saveData.settings.haptics = !saveData.settings.haptics; persistSave(); applySettingsUI(); };
document.getElementById('btn-set-tts').onclick = () => { saveData.settings.tts = !saveData.settings.tts; persistSave(); applySettingsUI(); };
document.getElementById('btn-set-gyro').onclick = async () => {
    if (!saveData.settings.gyro && typeof DeviceOrientationEvent !== 'undefined' && typeof DeviceOrientationEvent.requestPermission === 'function') {
        try { await DeviceOrientationEvent.requestPermission(); } catch { showToast('Gyro permission denied'); return; }
    }
    saveData.settings.gyro = !saveData.settings.gyro; gyroBase = null; persistSave(); applySettingsUI();
};
document.getElementById('btn-set-privacy').onclick = () => openModal('privacy-overlay');
document.getElementById('btn-set-install').onclick = () => { openModal('install-overlay'); renderInstallGuide('android'); };

// Two-tap Reset Progress (no alert/confirm)
let resetArmed = false;
document.getElementById('btn-reset-save').onclick = async e => {
    if (!resetArmed) {
        resetArmed = true; e.target.textContent = '⚠ Tap Again to Erase';
        setTimeout(() => { resetArmed = false; e.target.textContent = '🗑 Reset Progress'; }, 3500);
        return;
    }
    resetArmed = false; e.target.textContent = '🗑 Reset Progress';
    try { localStorage.removeItem(SAVE_KEY); } catch {}
    await NativeBridge.removePref(SAVE_KEY);
    saveData = defaultSave(); ensureActiveBounties();
    applySettingsUI(); hideAllOverlays(); gameState = 'splash';
    document.getElementById('title-splash').classList.remove('hidden');
    showToast('All local progress erased');
};

// APEX3: Sync Code & .JSON Backup
document.getElementById('btn-sync-export').onclick = () => {
    const code = 'APEX3:' + btoa(unescape(encodeURIComponent(JSON.stringify(saveData))));
    const inp = document.getElementById('inp-sync-code');
    inp.value = code; inp.select();
    try { document.execCommand('copy'); showToast('APEX3 code copied!'); } catch { showToast('Code ready in box'); }
};
document.getElementById('btn-sync-import').onclick = () => {
    const raw = (document.getElementById('inp-sync-code').value || '').trim();
    if (!raw.startsWith('APEX3:')) { showToast('Invalid APEX3 code'); return; }
    try {
        const parsed = JSON.parse(decodeURIComponent(escape(atob(raw.slice(6)))));
        saveData = sanitizeLoadedSave(parsed); ensureActiveBounties(); persistSave();
        applySettingsUI(); renderMenu(); showToast('Progress restored!');
    } catch { showToast('Corrupted sync code'); }
};
document.getElementById('btn-json-export').onclick = async () => {
    const json = JSON.stringify(saveData, null, 2);
    if (IS_NATIVE_APP) {
        const ok = await NativeBridge.shareTextFile('apex-swell-save-backup.json', json, 'Apex Swell Backup');
        if (ok) return;
    }
    const blob = new Blob([json], { type: 'application/json' });
    const a = document.createElement('a'); a.href = URL.createObjectURL(blob); a.download = 'apex-swell-save-backup.json'; a.click();
    showToast('Backup exported!');
};
document.getElementById('input-json-import').onchange = e => {
    const file = e.target.files && e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
        try {
            saveData = sanitizeLoadedSave(JSON.parse(String(reader.result)));
            ensureActiveBounties(); persistSave(); applySettingsUI(); renderMenu();
            showToast('JSON backup restored!');
        } catch { showToast('Invalid JSON file'); }
    };
    reader.readAsText(file);
};

// Install Hub Buttons
document.querySelectorAll('#install-overlay [data-dev]').forEach(el => el.onclick = () => {
    document.querySelectorAll('#install-overlay [data-dev]').forEach(x => x.classList.toggle('active', x === el));
    renderInstallGuide(el.dataset.dev);
});
window.addEventListener('beforeinstallprompt', e => { e.preventDefault(); deferredPrompt = e; });
document.getElementById('btn-inst-pwa').onclick = async () => {
    if (deferredPrompt) { deferredPrompt.prompt(); await deferredPrompt.userChoice; deferredPrompt = null; }
    else showToast('Use browser menu → Add to Home Screen');
};
document.getElementById('btn-inst-link').onclick = () => {
    const t = document.createElement('textarea'); t.value = location.href; document.body.appendChild(t); t.select();
    try { document.execCommand('copy'); showToast('Play link copied!'); } catch {}
    document.body.removeChild(t);
};
document.getElementById('btn-inst-offline').onclick = () => {
    const html = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
    const a = document.createElement('a');
    a.href = URL.createObjectURL(new Blob([html], { type: 'text/html' }));
    a.download = 'apex-swell-offline.html';
    a.click();
    showToast('Saved apex-swell-offline.html!');
};

// Portrait guard
document.getElementById('btn-rotate-dismiss').onclick = () => document.getElementById('rotate-prompt').classList.add('hidden');
function checkOrientation() {
    const smallPortrait = window.innerWidth < 560 && window.innerHeight > window.innerWidth;
    document.getElementById('rotate-prompt').classList.toggle('hidden', !smallPortrait || IS_NATIVE_APP);
}
window.addEventListener('resize', () => { resizeCanvas(); checkOrientation(); });

// Android Background Audio Suspension & Auto-Pause
document.addEventListener('visibilitychange', () => {
    if (document.hidden) {
        clearInputs();
        if (gameState === 'playing') pauseGame(false);
        if (AudioEngine.ctx && AudioEngine.ctx.state === 'running') {
            AudioEngine.ctx.suspend().catch(() => {});
        }
    } else {
        AudioEngine.syncPrompt();
    }
});

// Android Hardware Back Button
NativeBridge.bindBackButton(() => {
    if (modalStack.length) { closeTopModal(); return; }
    if (gameState === 'playing') { pauseGame(false); return; }
    if (gameState === 'paused') { resumeGame(); return; }
    if (gameState === 'menu' || gameState === 'gameover') {
        hideAllOverlays(); gameState = 'splash';
        document.getElementById('title-splash').classList.remove('hidden'); return;
    }
    const now = Date.now();
    if (now - backExitTimer < 2000) NativeBridge.exitApp();
    else { backExitTimer = now; showToast('Press Back again to exit'); }
});

// =========================================================================
// 12. BOOT
// =========================================================================
window.addEventListener('load', async () => {
    loadSave();
    if (IS_NATIVE_APP) {
        const prefRaw = await NativeBridge.loadPref(SAVE_KEY);
        if (prefRaw) {
            try {
                const parsed = JSON.parse(prefRaw);
                if (!saveData.updatedAt || (parsed.updatedAt && parsed.updatedAt > saveData.updatedAt)) {
                    saveData = sanitizeLoadedSave(parsed);
                }
            } catch {}
        }
        await NativeBridge.initNativeUI();
    }
    // Hide 2P on touch-only mobile devices
    const touchOnly = window.matchMedia && window.matchMedia('(pointer: coarse)').matches;
    if (touchOnly && !hasPhysicalKeyboard) {
        document.getElementById('btn-party-2p').classList.add('hidden');
        document.getElementById('launch-grid').classList.remove('sm-grid-4');
        document.getElementById('launch-grid').classList.add('sm-grid-3');
    }
    resizeCanvas();
    checkOrientation();
    p1 = makeSurfer(false);
    applySettingsUI();
    if ('serviceWorker' in navigator && location.protocol === 'https:' && !IS_NATIVE_APP) {
        navigator.serviceWorker.register('./sw.js').catch(() => {});
    }
    requestAnimationFrame(loop);
});
})();
</script>
</body>
</html>
