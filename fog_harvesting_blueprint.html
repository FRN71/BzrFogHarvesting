<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fog Harvesting — Buzzer Alert System</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=IM+Fell+English:ital@0;1&family=Courier+Prime:ital,wght@0,400;0,700;1,400&display=swap');

:root {
  --bg:        #FFFFFF;
  --paper:     #FAFAF8;
  --panel:     #F5F4F0;
  --border:    #1A1A1A;
  --border-lt: #888888;
  --ink:       #0D0D0D;
  --ink-mid:   #444444;
  --ink-light: #888888;
  --red:       #8B0000;
  --amber:     #5C4000;
  --green:     #1A3A1A;
  --water:     rgba(0,0,0,0.15);
  --water-dk:  rgba(0,0,0,0.55);
  --hatch:     repeating-linear-gradient(
                 45deg,
                 rgba(0,0,0,0.08) 0px,
                 rgba(0,0,0,0.08) 1px,
                 transparent 1px,
                 transparent 5px
               );
}

* { margin:0; padding:0; box-sizing:border-box; }

body {
  background: var(--bg);
  font-family: 'Courier Prime', 'Courier New', monospace;
  font-size: 12pt;
  color: var(--ink);
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* Blueprint grid watermark */
body::before {
  content:'';
  position:fixed; inset:0;
  background-image:
    linear-gradient(rgba(0,0,0,0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,0,0,0.04) 1px, transparent 1px);
  background-size: 28px 28px;
  pointer-events:none; z-index:0;
}

/* ── HEADER ── */
.hdr {
  border-bottom: 2px solid var(--border);
  padding: 16px 24px 12px;
  position: relative; z-index:10;
  background: var(--bg);
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.hdr-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.hdr h1 {
  font-family: 'IM Fell English', serif;
  font-size: 18pt;
  font-weight: normal;
  color: var(--ink);
  letter-spacing: 1px;
}

.hdr-meta {
  text-align: right;
  font-size: 8pt;
  color: var(--ink-mid);
  line-height: 1.8;
}

.hdr-sub {
  font-size: 9pt;
  color: var(--ink-mid);
  letter-spacing: 2px;
  border-top: 1px solid var(--border-lt);
  padding-top: 6px;
  margin-top: 4px;
}

.hdr-rule {
  width: 100%;
  height: 1px;
  background: var(--border-lt);
  margin-top: 2px;
}

/* ── MAIN ── */
.main {
  display: flex;
  gap: 16px;
  padding: 18px 24px;
  position: relative; z-index:5;
  flex: 1;
  flex-wrap: wrap;
  align-items: flex-start;
}

/* ── SCENE ── */
.scene {
  flex: 1 1 500px;
  background: var(--bg);
  border: 1.5px solid var(--border);
  padding: 16px;
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.scene-lbl {
  font-size: 8pt;
  color: var(--ink-mid);
  letter-spacing: 3px;
  border-bottom: 1px solid var(--border-lt);
  padding-bottom: 6px;
  text-transform: uppercase;
  font-style: italic;
}

/* Corner marks (blueprint style) */
.scene::before, .scene::after {
  content:'';
  position:absolute;
  width:14px; height:14px;
  border-style:solid; border-color:var(--border);
}
.scene::before { top:-1px; left:-1px; border-width:2px 0 0 2px; }
.scene::after  { bottom:-1px; right:-1px; border-width:0 2px 2px 0; }

/* SKY */
.sky {
  height: 72px;
  background: var(--panel);
  border: 1px solid var(--border-lt);
  position: relative; overflow: hidden;
}

.fog-p {
  position: absolute;
  border-radius: 50%;
  background: rgba(0,0,0,0.06);
  filter: blur(8px);
  animation: fogDrift linear infinite;
}

@keyframes fogDrift {
  0%   { transform:translateX(-120px); opacity:0; }
  15%  { opacity:1; }
  85%  { opacity:1; }
  100% { transform:translateX(110%); opacity:0; }
}

.sky-tag {
  position:absolute; bottom:6px; left:10px;
  font-size:7.5pt; color:var(--ink-light); letter-spacing:2px;
  font-style: italic;
}

/* MESH */
.mesh-row { display:flex; justify-content:center; }

.mesh {
  width:78%;
  height:40px;
  background:
    repeating-linear-gradient(0deg,  rgba(0,0,0,0.2) 0,rgba(0,0,0,0.2) 1px, transparent 1px, transparent 9px),
    repeating-linear-gradient(90deg, rgba(0,0,0,0.2) 0,rgba(0,0,0,0.2) 1px, transparent 1px, transparent 9px);
  border: 1.5px solid var(--border);
  position: relative;
  background-color: rgba(0,0,0,0.02);
}

.mesh-tag {
  position:absolute; top:-17px; left:50%; transform:translateX(-50%);
  font-size:7.5pt; color:var(--ink-mid); letter-spacing:2px; white-space:nowrap;
  font-style: italic;
}

.drip {
  position:absolute; bottom:-14px;
  width:2px; height:0;
  background: var(--ink);
  border-radius:0 0 2px 2px;
  animation:drip 2s ease-in infinite;
  opacity: 0.5;
}

@keyframes drip {
  0%  { height:0;    opacity:0.6; }
  70% { height:14px; opacity:0.6; }
  100%{ height:14px; opacity:0; transform:translateY(6px); }
}

/* PIPE VERTICAL */
.pv-wrap { display:flex; justify-content:center; }

.pv {
  width:5px;
  background: var(--ink-mid);
  position:relative; overflow:hidden;
}

.pv-flow {
  position:absolute; width:100%; height:20px;
  background:linear-gradient(180deg,transparent,rgba(255,255,255,0.4),transparent);
  animation:pvf 1.2s linear infinite;
}

@keyframes pvf { from{top:-20px;} to{top:100%;} }

/* TANKS ROW */
.tanks-row {
  display:flex;
  gap:10px;
  align-items:flex-end;
  justify-content:center;
  flex-wrap:wrap;
}

.tank-sys { display:flex; flex-direction:column; align-items:center; gap:4px; }

.tank-lbl {
  font-family: 'Courier Prime', monospace;
  font-size:8pt; letter-spacing:2px; color:var(--ink);
  text-transform: uppercase;
}

.tank-box {
  width:108px; height:155px;
  border:2px solid var(--border);
  background: var(--bg);
  position:relative; overflow:hidden;
}

/* hatching graduation lines */
.tank-box::before {
  content:'';
  position:absolute; inset:0;
  background-image:
    repeating-linear-gradient(
      90deg,
      transparent 0px,
      transparent 9px,
      rgba(0,0,0,0.07) 9px,
      rgba(0,0,0,0.07) 10px
    );
  z-index:1; pointer-events:none;
}

.tank-water {
  position:absolute; bottom:0; left:0; right:0;
  transition:height 0.55s cubic-bezier(0.4,0,0.2,1);
  z-index:2;
}

.tank-water-body {
  width:100%; height:100%;
  background: var(--hatch);
  background-color: rgba(0,0,0,0.12);
  position:relative; overflow:hidden;
  transition: background-color 0.5s;
}

/* Water surface line */
.tank-water-body::after {
  content:'';
  position:absolute; top:0; left:0; right:0; height:2px;
  background: var(--ink-mid);
  opacity:0.5;
}

.tank-pct {
  position:absolute; top:50%; left:50%;
  transform:translate(-50%,-50%);
  font-family:'Courier Prime', monospace;
  font-size:13pt; font-weight:700;
  color: var(--ink);
  z-index:5;
}

/* Tick marks */
.tick {
  position:absolute; right:0; width:6px; height:1px;
  background: var(--border-lt); z-index:3;
}
.tick-lbl {
  position:absolute; right:9px;
  font-size:6pt; color:var(--ink-light); z-index:4;
  font-family:'Courier Prime', monospace;
}

/* Sensor T1: top left */
.s1-sensor {
  position:absolute; top:4px; left:4px;
  width:18px; height:9px;
  background: var(--amber);
  border:1px solid var(--border);
  z-index:7;
}

.s1-beam {
  position:absolute; top:13px; left:10px;
  width:1px;
  background: linear-gradient(180deg, var(--amber), transparent);
  z-index:6;
  animation:beamPulse 2s ease-in-out infinite;
}

@keyframes beamPulse { 0%,100%{opacity:0.3;} 50%{opacity:0.9;} }

/* Sensor T2: top center */
.s2-sensor {
  position:absolute; top:3px; left:50%; transform:translateX(-50%);
  width:24px; height:11px;
  background: var(--bg);
  border:1.5px solid var(--border);
  z-index:7;
  display:flex; align-items:center; justify-content:center;
  font-size:7pt; color:var(--ink); font-family:'Courier Prime', monospace;
  font-weight:700;
}

.s2-beam {
  position:absolute; top:15px; left:50%; transform:translateX(-50%);
  width:1px;
  background:linear-gradient(180deg, var(--ink), transparent);
  z-index:6;
  animation:beamPulse 1.4s ease-in-out infinite;
}

.s2-dist-tag {
  position:absolute; top:1px; right:3px;
  font-size:7pt; color:var(--red);
  font-family:'Courier Prime', monospace;
  z-index:8; white-space:nowrap;
}

/* Threshold line */
.thresh-line {
  position:absolute; left:0; right:0; height:1px;
  background: var(--red); opacity:0.7; z-index:6;
  border-top: 1px dashed var(--red);
}
.thresh-lbl {
  position:absolute; font-size:6.5pt;
  color:var(--red);
  font-family:'Courier Prime', monospace;
  z-index:8;
}

/* ── VALVE COLUMN ── */
.valve-col {
  display:flex; flex-direction:column; align-items:center;
  gap:5px; padding-bottom:26px;
}

.valve-sub {
  font-size:7.5pt; color:var(--ink-mid); letter-spacing:1px;
  font-style:italic; text-transform:uppercase;
}

.pipe-h {
  height:4px;
  transition:all 0.4s;
  position:relative; overflow:hidden;
  border: 1px solid var(--border-lt);
}

.pipe-h.idle { background: var(--panel); }

.pipe-h.flowing {
  background: repeating-linear-gradient(
    90deg, rgba(0,0,0,0.15) 0px, rgba(0,0,0,0.15) 3px,
    transparent 3px, transparent 7px
  );
  background-color: rgba(0,0,0,0.08);
  animation: flowMove 0.5s linear infinite;
}

@keyframes flowMove {
  from { background-position: 0 0; }
  to   { background-position: 10px 0; }
}

.valve-ring {
  width:38px; height:38px;
  border:2px solid; display:flex; align-items:center; justify-content:center;
  font-size:15px; transition:all 0.4s;
  background: var(--bg);
}

.valve-ring.closed {
  border-color: var(--red);
  color: var(--red);
}

.valve-ring.open {
  border-color: var(--green);
  color: var(--green);
  animation: valvePulse 1.2s ease-in-out infinite;
}

@keyframes valvePulse {
  0%,100%{ box-shadow: inset 0 0 0 0 rgba(0,0,0,0); }
  50%    { box-shadow: inset 0 0 0 3px rgba(26,58,26,0.15); }
}

.valve-lbl {
  font-family:'Courier Prime', monospace;
  font-size:7.5pt; letter-spacing:1px; text-transform:uppercase;
  transition:color 0.4s;
}

/* ── BUZZER ── */
.buzzer-col {
  display:flex; flex-direction:column; align-items:center;
  gap:5px; padding-bottom:10px; justify-content:flex-end;
}

.buzzer-body {
  width:44px; height:44px;
  border:2px solid var(--border-lt);
  display:flex; align-items:center; justify-content:center;
  font-size:20px; position:relative;
  background: var(--panel);
  transition:all 0.3s;
  clip-path: polygon(10% 0%, 90% 0%, 100% 10%, 100% 90%, 90% 100%, 10% 100%, 0% 90%, 0% 10%);
}

.buzzer-body.silent { opacity:0.5; }

.buzzer-body.buzzing {
  border-color: var(--red);
  background: rgba(139,0,0,0.06);
  animation: buzzShake 0.2s ease-in-out infinite;
  opacity:1;
}

@keyframes buzzShake {
  0%,100%{ transform: translateX(0); }
  25%    { transform: translateX(-2px); }
  75%    { transform: translateX(2px); }
}

.bwave {
  position:absolute;
  border:1px solid var(--red);
  opacity:0; display:none;
  animation:bwExpand 0.7s ease-out infinite;
}

.buzzer-body.buzzing .bwave { display:block; }
.bwave:nth-child(1){ width:54px; height:54px; animation-delay:0s; }
.bwave:nth-child(2){ width:66px; height:66px; animation-delay:0.23s; }
.bwave:nth-child(3){ width:80px; height:80px; animation-delay:0.46s; }

@keyframes bwExpand {
  0%  { transform:scale(0.8); opacity:0.6; }
  100%{ transform:scale(1.2); opacity:0; }
}

.buzzer-lbl {
  font-family:'Courier Prime', monospace;
  font-size:7.5pt; letter-spacing:1px; text-transform:uppercase;
  color: var(--ink-mid); transition:color 0.3s;
}

.buzzer-lbl.on {
  color: var(--red);
  animation: blinkTxt 0.5s ease-in-out infinite;
}

@keyframes blinkTxt { 0%,100%{opacity:1;} 50%{opacity:0.25;} }

/* ESP32 chip */
.esp32 {
  position:absolute; bottom:8px; left:6px;
  background: var(--panel);
  border:1px solid var(--border);
  padding:4px 6px;
}

.esp-lbl {
  font-size:6.5pt; color:var(--ink); letter-spacing:1px;
  margin-bottom:3px; font-family:'Courier Prime', monospace;
}

.esp-leds { display:flex; gap:3px; }

.led {
  width:5px; height:5px;
  border:1px solid var(--border-lt);
  background: var(--panel);
}

.led.b { animation:ledB 1.2s infinite; }
.led.g { animation:ledG 0.9s infinite; }
.led.r { display:none; }
.led.r.on { display:block; animation:ledR 0.5s infinite; }

@keyframes ledB { 0%,100%{background:#0055CC;}50%{background:var(--panel);} }
@keyframes ledG { 0%,100%{background:#1A6B1A;}50%{background:var(--panel);} }
@keyframes ledR { 0%,100%{background:var(--red);}50%{background:var(--panel);} }

/* Screen flash */
.buzz-flash {
  position:fixed; inset:0; pointer-events:none; z-index:999;
  background:rgba(139,0,0,0.04);
  display:none;
  animation:flashAnim 0.5s ease-in-out infinite;
}
.buzz-flash.on { display:block; }
@keyframes flashAnim { 0%,100%{opacity:0;} 50%{opacity:1;} }

/* ── RIGHT PANEL ── */
.right-panel {
  flex: 0 0 230px;
  display:flex; flex-direction:column; gap:12px;
}

.rcard {
  background: var(--bg);
  border: 1.5px solid var(--border);
  padding: 12px 14px;
  position: relative;
}

.rcard-title {
  font-size:8pt; color:var(--ink-mid);
  letter-spacing:2px; margin-bottom:10px;
  text-transform:uppercase; font-style:italic;
  border-bottom: 1px solid var(--border-lt);
  padding-bottom:5px;
}

/* Sensor readout */
.sensor-big {
  font-family:'Courier Prime', monospace;
  font-size:clamp(22px,4.5vw,30px);
  font-weight:700;
  color: var(--ink);
  text-align:center; padding:8px 0;
  transition:color 0.3s;
  letter-spacing:2px;
}

.sensor-unit {
  font-size:8pt; color:var(--ink-light);
  text-align:center; letter-spacing:2px;
  font-style:italic;
}

.sensor-thresh-row {
  margin-top:10px;
  display:flex; justify-content:space-between;
  font-size:9pt; border-top:1px solid var(--border-lt); padding-top:6px;
}

/* Level bars */
.lbar-row {
  display:flex; align-items:center; gap:7px; margin-bottom:8px;
}

.lbar-lbl { font-size:9pt; color:var(--ink); width:60px; flex-shrink:0; }

.lbar-track {
  flex:1; height:8px;
  background: var(--panel);
  border:1px solid var(--border-lt);
  overflow:hidden;
}

.lbar-fill {
  height:100%;
  transition:width 0.5s ease;
  background: var(--hatch);
  background-color: rgba(0,0,0,0.25);
  position:relative;
}

.lbar-val {
  font-family:'Courier Prime', monospace;
  font-size:9pt; width:34px; text-align:right; flex-shrink:0;
}

/* Status rows */
.srow {
  display:flex; justify-content:space-between; align-items:center;
  padding:5px 0; border-bottom:1px solid rgba(0,0,0,0.06); font-size:9.5pt;
}

.skey { color:var(--ink-mid); }

.sbadge {
  padding:1px 7px;
  font-family:'Courier Prime', monospace;
  font-size:8pt; letter-spacing:1px;
  border:1px solid;
  text-transform:uppercase;
}

.b-normal  { border-color:var(--green); color:var(--green); }
.b-alert   { border-color:var(--red);   color:var(--red);   animation:blinkTxt 0.5s infinite; }
.b-warn    { border-color:var(--amber); color:var(--amber); }
.b-dim     { border-color:var(--ink-light); color:var(--ink-mid); }

/* Phase */
.phase-dots { display:flex; gap:4px; margin-bottom:6px; }
.pdot {
  flex:1; height:3px;
  background: var(--border-lt); transition:all 0.4s;
}
.pdot.done   { background: var(--green); }
.pdot.active { background: var(--ink); animation:pdPulse 1s infinite; }

@keyframes pdPulse { 0%,100%{opacity:1;} 50%{opacity:0.3;} }
.phase-txt { font-size:8pt; color:var(--ink); letter-spacing:1px; font-style:italic; }

/* Controls */
.ctrl-btn {
  width:100%; padding:9px; 
  font-family:'Courier Prime', monospace; font-size:9pt;
  letter-spacing:2px; cursor:pointer; transition:all 0.2s;
  border:1.5px solid var(--border); background: var(--bg);
  color: var(--ink); margin-bottom:7px; text-transform:uppercase;
}

.ctrl-btn:hover { background: var(--panel); }
.ctrl-btn:disabled { opacity:0.35; cursor:not-allowed; }
.btn-reset { border-color:var(--ink-light); color:var(--ink-mid); }
.btn-reset:hover { border-color:var(--red); color:var(--red); }

.spd-row { display:flex; align-items:center; gap:8px; }
.spd-lbl { font-size:8pt; color:var(--ink-mid); letter-spacing:1px; flex-shrink:0; }

input[type=range] {
  flex:1; -webkit-appearance:none;
  height:2px; background:var(--border-lt); outline:none;
}
input[type=range]::-webkit-slider-thumb {
  -webkit-appearance:none;
  width:10px; height:10px;
  background: var(--ink); cursor:pointer; border:1px solid var(--border-lt);
}

/* Alert box */
.alert-box {
  padding:10px 12px;
  border:1.5px solid var(--red);
  background: rgba(139,0,0,0.04);
  display:none;
}

.alert-box.show { display:block; animation:alertPop 0.3s ease; }

@keyframes alertPop { from{opacity:0;} to{opacity:1;} }

.alert-title {
  font-family:'Courier Prime', monospace;
  font-size:10pt; color:var(--red); font-weight:700;
  letter-spacing:1px; margin-bottom:5px;
  animation:blinkTxt 0.5s infinite;
  text-transform: uppercase;
}

.alert-body {
  font-size:9pt; line-height:1.7; color:var(--ink);
}

/* Telegram badge */
.tg-badge {
  display:inline-flex; align-items:center; gap:5px;
  border:1px solid var(--border-lt);
  padding:2px 8px;
  font-size:8pt; color:var(--ink-mid); font-style:italic;
}

/* Footer / title block */
.footer {
  border-top:2px solid var(--border);
  padding:8px 24px;
  display:flex; justify-content:space-between; align-items:center;
  font-size:8pt; color:var(--ink-light);
  background:var(--paper);
}

.footer-revision { font-family:'Courier Prime', monospace; letter-spacing:1px; }
</style>
</head>
<body>

<div class="buzz-flash" id="buzzFlash"></div>

<!-- HEADER -->
<div class="hdr">
  <div class="hdr-top">
    <h1>Fog Harvesting — Buzzer Alert System</h1>
    <div class="hdr-meta">
      SISTEM MONITORING IoT<br>
      REV. 1.0 — 2025<br>
      <div class="tg-badge">📨 Telegram Notif: AKTIF</div>
    </div>
  </div>
  <div class="hdr-rule"></div>
  <div class="hdr-sub">Sensor Ultrasonik HC-SR04 · Tandon 2 · Jarak ≤ 10 cm → Buzzer &amp; Notifikasi Aktif</div>
</div>

<!-- MAIN -->
<div class="main">

<!-- ══ SCENE ══ -->
<div class="scene">
  <div class="scene-lbl">Fig. 1 — Simulasi Visual Sistem Pengumpul Kabut</div>

  <!-- Sky -->
  <div class="sky">
    <div class="fog-p" style="width:100px;height:36px;top:20px;animation-duration:10s;"></div>
    <div class="fog-p" style="width:140px;height:46px;top:30px;animation-duration:13s;animation-delay:3.5s;"></div>
    <div class="fog-p" style="width:75px;height:28px;top:12px;animation-duration:9s;animation-delay:6s;"></div>
    <div class="sky-tag">Atmospheric Fog Layer</div>
  </div>

  <!-- Mesh -->
  <div class="mesh-row">
    <div class="mesh">
      <div class="mesh-tag">▦ Fog Collector Mesh Net</div>
      <div class="drip" style="left:12%;"></div>
      <div class="drip" style="left:29%;animation-delay:0.5s;"></div>
      <div class="drip" style="left:47%;animation-delay:1s;"></div>
      <div class="drip" style="left:64%;animation-delay:0.3s;"></div>
      <div class="drip" style="left:81%;animation-delay:0.8s;"></div>
    </div>
  </div>

  <!-- Pipe -->
  <div class="pv-wrap">
    <div class="pv" style="height:20px;"><div class="pv-flow"></div></div>
  </div>

  <!-- TANKS ROW -->
  <div class="tanks-row">

    <!-- TANDON 1 -->
    <div class="tank-sys">
      <div class="tank-lbl">Tandon 1</div>
      <div class="tank-box">
        <div class="s1-sensor" title="HC-SR04 Level Sensor T1"></div>
        <div class="s1-beam" id="beam1" style="height:40px;"></div>

        <!-- Tick marks T1 -->
        <div class="tick" style="bottom:90%; top:auto;"><span class="tick-lbl" style="transform:translateY(-50%); display:block; top:auto; right:9px; position:absolute;">90%</span></div>
        <div style="position:absolute;top:10%;left:0;right:0;height:1px;background:var(--red);opacity:0.5;z-index:6;"></div>
        <span style="position:absolute;top:10%;right:3px;font-size:6pt;color:var(--red);z-index:7;font-family:'Courier Prime',monospace;">▶ 90%</span>

        <div class="tank-water" id="w1" style="height:5%;">
          <div class="tank-water-body"></div>
        </div>
        <div class="tank-pct" id="p1">0%</div>

        <!-- ESP32 -->
        <div class="esp32">
          <div class="esp-lbl">ESP32</div>
          <div class="esp-leds">
            <div class="led b"></div>
            <div class="led g"></div>
            <div class="led r" id="ledR"></div>
          </div>
        </div>
      </div>
      <div style="font-size:7.5pt;color:var(--amber);letter-spacing:1px;font-style:italic;">HC-SR04 (Level)</div>
    </div>

    <!-- VALVE COLUMN -->
    <div class="valve-col">
      <div class="valve-sub">Katup<br>Solenoid</div>
      <div style="display:flex;align-items:center;gap:0;">
        <div class="pipe-h idle" id="ph1" style="width:18px;"></div>
        <div class="valve-ring closed" id="vRing">✕</div>
        <div class="pipe-h idle" id="ph2" style="width:18px;"></div>
      </div>
      <div class="valve-lbl" id="vLbl" style="color:var(--red);">Tutup</div>
    </div>

    <!-- TANDON 2 -->
    <div class="tank-sys">
      <div class="tank-lbl">Tandon 2</div>
      <div class="tank-box" style="overflow:visible;">
        <div class="s2-sensor" id="s2sensor">US</div>
        <div class="s2-beam" id="beam2" style="height:50px;"></div>
        <div class="s2-dist-tag" id="distTag">-- cm</div>

        <!-- 10cm threshold -->
        <div class="thresh-line" id="threshLine" style="top:33%;"></div>
        <span class="thresh-lbl" style="top:calc(33% - 9px);left:3px;">10 cm</span>

        <div class="tank-water" id="w2" style="height:5%;">
          <div class="tank-water-body" id="w2body"></div>
        </div>
        <div class="tank-pct" id="p2">0%</div>
      </div>
      <div style="font-size:7.5pt;color:var(--red);letter-spacing:1px;font-style:italic;">HC-SR04 (Jarak)</div>
    </div>

    <!-- BUZZER -->
    <div class="buzzer-col">
      <div class="buzzer-body silent" id="buzzerEl">
        <div class="bwave"></div>
        <div class="bwave"></div>
        <div class="bwave"></div>
        🔔
      </div>
      <div class="buzzer-lbl" id="buzzerLbl">Buzzer</div>
    </div>

  </div><!-- /tanks-row -->

  <!-- Alert box -->
  <div class="alert-box" id="alertBox">
    <div class="alert-title">⚠ PERINGATAN: Tandon 2 Penuh</div>
    <div class="alert-body">
      Sensor ultrasonik mendeteksi jarak air
      <strong id="alertDist" style="color:var(--red);">≤ 10 cm</strong> dari atas tandon.<br>
      Buzzer aktif — notifikasi Telegram terkirim.
    </div>
  </div>

</div><!-- /scene -->

<!-- ══ RIGHT PANEL ══ -->
<div class="right-panel">

  <!-- Sensor T2 -->
  <div class="rcard">
    <div class="rcard-title">Sensor Ultrasonik — T2</div>
    <div class="sensor-big" id="distBig">-- cm</div>
    <div class="sensor-unit">Jarak ke Permukaan Air</div>
    <div class="sensor-thresh-row">
      <span style="color:var(--ink-mid);">Threshold</span>
      <span style="color:var(--red);font-family:'Courier Prime',monospace;">≤ 10 cm → BUZZER</span>
    </div>
    <div style="display:flex;justify-content:space-between;font-size:9pt;margin-top:5px;">
      <span style="color:var(--ink-mid);">Sensor T1</span>
      <span id="distT1" style="color:var(--amber);font-family:'Courier Prime',monospace;">-- cm</span>
    </div>
  </div>

  <!-- Level bars -->
  <div class="rcard">
    <div class="rcard-title">Level Air</div>
    <div class="lbar-row">
      <div class="lbar-lbl">Tandon 1</div>
      <div class="lbar-track"><div class="lbar-fill" id="lb1" style="width:0%;"></div></div>
      <div class="lbar-val" id="lv1">0%</div>
    </div>
    <div class="lbar-row">
      <div class="lbar-lbl">Tandon 2</div>
      <div class="lbar-track"><div class="lbar-fill" id="lb2" style="width:0%;"></div></div>
      <div class="lbar-val" id="lv2">0%</div>
    </div>

    <div style="border-top:1px solid var(--border-lt);margin-top:8px;padding-top:6px;">
      <div class="srow">
        <span class="skey">Katup</span>
        <span class="sbadge b-dim" id="stValve">Tutup</span>
      </div>
      <div class="srow">
        <span class="skey">Buzzer</span>
        <span class="sbadge b-dim" id="stBuzz">Diam</span>
      </div>
      <div class="srow">
        <span class="skey">Status</span>
        <span class="sbadge b-normal" id="stSys">Normal</span>
      </div>
    </div>
  </div>

  <!-- Phase -->
  <div class="rcard">
    <div class="rcard-title">Fase Proses</div>
    <div class="phase-dots">
      <div class="pdot" id="pd1"></div>
      <div class="pdot" id="pd2"></div>
      <div class="pdot" id="pd3"></div>
      <div class="pdot" id="pd4"></div>
      <div class="pdot" id="pd5"></div>
    </div>
    <div class="phase-txt" id="phTxt">Menunggu Start</div>
  </div>

  <!-- Controls -->
  <div class="rcard">
    <div class="rcard-title">Kontrol Simulasi</div>
    <button class="ctrl-btn" id="startBtn" onclick="startSim()">▶ Start Simulasi</button>
    <button class="ctrl-btn btn-reset" onclick="resetSim()">↺ Reset</button>
    <div class="spd-row">
      <span class="spd-lbl">Kecepatan</span>
      <input type="range" id="spd" min="1" max="8" value="4">
      <span class="spd-lbl" id="spdLbl">4×</span>
    </div>
  </div>

  <!-- Telegram status -->
  <div class="rcard">
    <div class="rcard-title">Notifikasi Telegram</div>
    <div style="font-size:9pt;color:var(--ink-mid);line-height:1.8;">
      <div style="display:flex;justify-content:space-between;">
        <span>Status Bot</span>
        <span style="color:var(--green);font-family:'Courier Prime',monospace;" id="tgStatus">TERHUBUNG</span>
      </div>
      <div style="display:flex;justify-content:space-between;">
        <span>Alert Terkirim</span>
        <span style="font-family:'Courier Prime',monospace;" id="tgCount">0×</span>
      </div>
      <div style="display:flex;justify-content:space-between;">
        <span>Threshold</span>
        <span style="color:var(--red);font-family:'Courier Prime',monospace;">≤ 10 cm</span>
      </div>
    </div>
  </div>

</div><!-- /right-panel -->
</div><!-- /main -->

<!-- FOOTER -->
<div class="footer">
  <span>Fog Harvesting IoT Monitoring System</span>
  <span class="footer-revision">REV 1.0 · ESP32 + HC-SR04 · Solenoid Valve · Active Buzzer</span>
  <span>Surabaya, 2025</span>
</div>

<script>
// ── CONSTANTS ──
const TANK_DEPTH_CM = 30;

// ── STATE ──
let lv1 = 0, lv2 = 0;
let valveOpen = false;
let buzzing   = false;
let running   = false;
let audioCtx  = null;
let buzzInterval = null;
let tgAlertCount = 0;

// ── TELEGRAM (simulated logic) ──
function sendTelegramAlert(distCm) {
  // In production: POST to Telegram Bot API
  // https://api.telegram.org/bot{TOKEN}/sendMessage
  // body: { chat_id, text: `⚠ Tandon 2 penuh! Jarak: ${distCm} cm` }
  tgAlertCount++;
  document.getElementById('tgCount').textContent = tgAlertCount + '×';
  console.log(`[Telegram] Alert sent: Jarak ${distCm.toFixed(1)} cm ≤ 10 cm`);
}

// ── SPEED ──
document.getElementById('spd').addEventListener('input', () => {
  document.getElementById('spdLbl').textContent = document.getElementById('spd').value + '×';
});
const spd = () => parseInt(document.getElementById('spd').value);
const sl  = ms => new Promise(r => setTimeout(r, ms / spd()));

// ── AUDIO ──
function initAudio() {
  try { audioCtx = new (window.AudioContext || window.webkitAudioContext)(); } catch(e) {}
}

function beep() {
  if (!audioCtx) return;
  const o = audioCtx.createOscillator();
  const g = audioCtx.createGain();
  o.connect(g); g.connect(audioCtx.destination);
  o.type = 'square';
  o.frequency.setValueAtTime(1100, audioCtx.currentTime);
  o.frequency.exponentialRampToValueAtTime(550, audioCtx.currentTime + 0.12);
  g.gain.setValueAtTime(0.18, audioCtx.currentTime);
  g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.15);
  o.start(); o.stop(audioCtx.currentTime + 0.15);
}

// ── VALVE ──
function setValve(open) {
  valveOpen = open;
  document.getElementById('vRing').className = 'valve-ring ' + (open ? 'open' : 'closed');
  document.getElementById('vRing').textContent = open ? '○' : '✕';
  document.getElementById('vLbl').textContent  = open ? 'Buka' : 'Tutup';
  document.getElementById('vLbl').style.color  = open ? 'var(--green)' : 'var(--red)';
  ['ph1','ph2'].forEach(id => {
    document.getElementById(id).className = 'pipe-h ' + (open ? 'flowing' : 'idle');
  });
  document.getElementById('stValve').textContent = open ? 'Buka' : 'Tutup';
  document.getElementById('stValve').className   = 'sbadge ' + (open ? 'b-normal' : 'b-dim');
}

// ── BUZZER ──
let tgSentThisRun = false;

function startBuzzer() {
  buzzing = true;
  const distCm = ((100 - lv2) / 100 * TANK_DEPTH_CM);
  document.getElementById('buzzerEl').className  = 'buzzer-body buzzing';
  document.getElementById('buzzerLbl').className = 'buzzer-lbl on';
  document.getElementById('buzzerLbl').textContent = 'BUZZING!';
  document.getElementById('stBuzz').textContent  = 'Bunyi!';
  document.getElementById('stBuzz').className    = 'sbadge b-alert';
  document.getElementById('stSys').textContent   = 'Peringatan!';
  document.getElementById('stSys').className     = 'sbadge b-alert';
  document.getElementById('alertBox').classList.add('show');
  document.getElementById('buzzFlash').classList.add('on');
  document.getElementById('ledR').className      = 'led r on';
  document.getElementById('distBig').style.color = 'var(--red)';
  buzzInterval = setInterval(beep, 500);
  if (!tgSentThisRun) {
    tgSentThisRun = true;
    sendTelegramAlert(distCm);
  }
}

function stopBuzzer() {
  buzzing = false;
  clearInterval(buzzInterval);
  document.getElementById('buzzerEl').className  = 'buzzer-body silent';
  document.getElementById('buzzerLbl').className = 'buzzer-lbl';
  document.getElementById('buzzerLbl').textContent = 'Buzzer';
  document.getElementById('stBuzz').textContent  = 'Diam';
  document.getElementById('stBuzz').className    = 'sbadge b-dim';
  document.getElementById('buzzFlash').classList.remove('on');
  document.getElementById('ledR').className      = 'led r';
  document.getElementById('distBig').style.color = 'var(--ink)';
}

// ── PHASE ──
function setPhase(n, txt) {
  for (let i = 1; i <= 5; i++) {
    const d = document.getElementById('pd' + i);
    d.className = 'pdot' + (i < n ? ' done' : i === n ? ' active' : '');
  }
  document.getElementById('phTxt').textContent = txt;
}

// ── UPDATE UI ──
function updateUI() {
  // Tandon 1
  document.getElementById('w1').style.height = lv1 + '%';
  document.getElementById('p1').textContent  = Math.round(lv1) + '%';
  document.getElementById('lb1').style.width = lv1 + '%';
  document.getElementById('lv1').textContent = Math.round(lv1) + '%';

  const distT1 = ((100 - lv1) / 100 * TANK_DEPTH_CM).toFixed(1);
  document.getElementById('beam1').style.height = Math.max(4, (100 - lv1) * 0.5) + 'px';
  document.getElementById('distT1').textContent = distT1 + ' cm';

  // Tandon 2
  document.getElementById('w2').style.height = lv2 + '%';
  document.getElementById('p2').textContent  = Math.round(lv2) + '%';
  document.getElementById('lb2').style.width = lv2 + '%';
  document.getElementById('lv2').textContent = Math.round(lv2) + '%';

  const distT2cm = ((100 - lv2) / 100 * TANK_DEPTH_CM);
  document.getElementById('beam2').style.height = Math.max(3, (100 - lv2) * 0.5) + 'px';
  document.getElementById('distTag').textContent = distT2cm.toFixed(1) + ' cm';
  document.getElementById('distBig').textContent = distT2cm.toFixed(1) + ' cm';
  document.getElementById('alertDist').textContent = distT2cm.toFixed(1) + ' cm (≤ 10 cm)';

  // Water fill color T2 based on danger level
  const wb = document.getElementById('w2body');
  if (lv2 >= 90) {
    wb.style.backgroundColor = 'rgba(139,0,0,0.18)';
  } else if (lv2 >= 70) {
    wb.style.backgroundColor = 'rgba(92,64,0,0.15)';
  } else {
    wb.style.backgroundColor = 'rgba(0,0,0,0.12)';
  }

  // Level bar T2 color
  const lv2El = document.getElementById('lv2');
  if (lv2 >= 90) {
    lv2El.style.color = 'var(--red)';
  } else if (lv2 >= 70) {
    lv2El.style.color = 'var(--amber)';
  } else {
    lv2El.style.color = 'var(--ink)';
  }

  // Trigger buzzer
  if (distT2cm <= 10 && !buzzing && running) {
    startBuzzer();
  }
}

// ── SIMULATION FLOW ──
async function startSim() {
  if (running) return;
  running = true;
  tgSentThisRun = false;
  initAudio();
  document.getElementById('startBtn').disabled = true;
  document.getElementById('startBtn').textContent = '⏸ Berjalan...';

  setPhase(1, 'Fase 1: Isi Tandon 1 (0 → 90%)');
  await fillT1(90, 0.5);

  setPhase(2, 'Fase 2: Tandon 1 Penuh → Buka Katup');
  setValve(true);
  await sl(500);

  setPhase(3, 'Fase 3: Transfer Air ke Tandon 2');
  await transfer();

  setPhase(4, 'Fase 4: Level Aman → Tutup Katup');
  setValve(false);
  await sl(400);

  setPhase(5, 'Fase 5: Tandon 2 Naik → Sensor ≤ 10 cm → Buzzer!');
  await fillT2full();

  document.getElementById('startBtn').textContent = '▶ Start Simulasi';
  document.getElementById('startBtn').disabled = false;
  running = false;
}

async function fillT1(target, step) {
  return new Promise(resolve => {
    const iv = setInterval(() => {
      lv1 = Math.min(lv1 + step * spd(), target);
      updateUI();
      if (lv1 >= target) { clearInterval(iv); resolve(); }
    }, 80);
  });
}

async function transfer() {
  return new Promise(resolve => {
    const iv = setInterval(() => {
      lv1 = Math.max(lv1 - 0.3 * spd(), 70);
      lv2 = Math.min(lv2 + 0.4 * spd(), 70);
      updateUI();
      if (lv1 <= 70) { clearInterval(iv); resolve(); }
    }, 80);
  });
}

async function fillT2full() {
  return new Promise(resolve => {
    const iv = setInterval(() => {
      lv1 = Math.min(lv1 + 0.12 * spd(), 92);
      lv2 = Math.min(lv2 + 0.28 * spd(), 100);
      updateUI();
      if (lv2 >= 100) { clearInterval(iv); resolve(); }
    }, 80);
  });
}

function resetSim() {
  running = false;
  tgSentThisRun = false;
  stopBuzzer();
  lv1 = 0; lv2 = 0;
  setValve(false);
  setPhase(0, 'Menunggu Start');
  document.getElementById('alertBox').classList.remove('show');
  document.getElementById('stSys').textContent = 'Normal';
  document.getElementById('stSys').className   = 'sbadge b-normal';
  document.getElementById('startBtn').disabled = false;
  document.getElementById('startBtn').textContent = '▶ Start Simulasi';
  updateUI();
  document.getElementById('distBig').textContent = '-- cm';
  document.getElementById('distTag').textContent  = '-- cm';
  document.getElementById('distT1').textContent   = '-- cm';
  document.getElementById('distBig').style.color  = 'var(--ink)';
}

updateUI();
</script>
</body>
</html>
