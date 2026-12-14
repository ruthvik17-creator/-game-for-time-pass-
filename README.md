```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Indian Bike Driving 3D — Hyper-Detail Edition</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <style>
    * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #0a0d14;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      color: #f8fafc;
    }
    #game-container {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
    }
    canvas { display: block; width: 100%; height: 100%; }
    .glass {
      background: rgba(12, 17, 29, 0.72);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.12);
    }
    .glass-light {
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.14);
    }
    .touch-btn:active {
      transform: scale(0.93);
      background: rgba(249, 115, 22, 0.45);
    }
    @keyframes pulseGlow {
      0%, 100% { box-shadow: 0 0 12px rgba(249, 115, 22, 0.45); }
      50% { box-shadow: 0 0 24px rgba(249, 115, 22, 0.85); }
    }
    .nitro-active { animation: pulseGlow 0.5s infinite; }
  </style>
</head>
<body>
  <div id="game-container"></div>

  <!-- Top HUD Bar -->
  <div class="fixed top-3 left-3 right-3 z-20 flex flex-wrap items-start justify-between gap-2 pointer-events-none">
    <!-- Left: Brand + Bike Info + Score -->
    <div class="glass rounded-2xl px-3.5 py-2.5 flex items-center gap-3 pointer-events-auto shadow-xl">
      <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-orange-500 via-amber-500 to-green-600 flex items-center justify-center font-black text-sm shadow-lg text-white">
        IN
      </div>
      <div>
        <div class="flex items-center gap-2">
          <span id="hud-bike-name" class="font-bold text-sm tracking-tight text-white">Royal Bullet 350</span>
          <span id="hud-plate" class="text-[10px] font-mono px-1.5 py-0.5 rounded bg-amber-400/20 text-amber-300 border border-amber-400/30">TS 09 EX 2026</span>
        </div>
        <div class="flex items-center gap-3 text-xs text-slate-300 mt-0.5">
          <span>Stunt Score: <strong id="hud-score" class="text-amber-400 font-bold">0</strong></span>
          <span id="hud-combo" class="hidden px-1.5 py-0.2 rounded bg-orange-500/30 text-orange-300 font-semibold text-[11px]">x1</span>
        </div>
      </div>
    </div>

    <!-- Center: Stunt / Notification Banner -->
    <div id="toast-banner" class="hidden glass rounded-full px-4 py-1.5 text-xs font-semibold text-amber-300 shadow-lg transition-all duration-300">
      Wheelie! +50
    </div>

    <!-- Right: Action Toolbar -->
    <div class="flex flex-wrap items-center gap-1.5 pointer-events-auto">
      <button id="btn-garage" class="glass hover:bg-white/15 transition px-3 py-2 rounded-xl text-xs font-semibold flex items-center gap-1.5" title="Change Bike (G)">
        <span>🏍️</span><span class="hidden sm:inline">Garage</span>
      </button>
      <button id="btn-phone" class="glass hover:bg-white/15 transition px-3 py-2 rounded-xl text-xs font-semibold flex items-center gap-1.5" title="Cheat Phone (P)">
        <span>📱</span><span class="hidden sm:inline">Cheats</span>
      </button>
      <button id="btn-weather" class="glass hover:bg-white/15 transition px-3 py-2 rounded-xl text-xs font-semibold flex items-center gap-1.5" title="Time / Weather (T)">
        <span id="weather-icon">🌇</span><span id="weather-label" class="hidden sm:inline">Sunset</span>
      </button>
      <button id="btn-camera" class="glass hover:bg-white/15 transition px-3 py-2 rounded-xl text-xs font-semibold flex items-center gap-1.5" title="Camera View (C)">
        <span>🎥</span><span id="cam-label" class="hidden sm:inline">Chase</span>
      </button>
      <button id="btn-lights" class="glass hover:bg-white/15 transition px-3 py-2 rounded-xl text-xs font-semibold flex items-center gap-1.5" title="Headlight (L)">
        <span>💡</span>
      </button>
      <button id="btn-audio" class="glass hover:bg-white/15 transition px-3 py-2 rounded-xl text-xs font-semibold flex items-center gap-1.5" title="Toggle Sound (M)">
        <span id="audio-icon">🔇</span>
      </button>
    </div>
  </div>

  <!-- Left Bottom: Mini-map + Controls Hint -->
  <div class="fixed bottom-3 left-3 z-20 flex flex-col gap-2 pointer-events-none">
    <div class="glass rounded-2xl p-2 shadow-xl hidden sm:block">
      <canvas id="minimap" width="132" height="132" class="rounded-xl bg-slate-950/90 border border-white/10"></canvas>
    </div>
    <div class="glass rounded-xl px-3 py-2 text-[11px] text-slate-300 hidden md:block leading-relaxed">
      <div><kbd class="px-1.5 py-0.5 rounded bg-white/10 text-white font-mono">W A S D</kbd> / Arrows: Drive</div>
      <div><kbd class="px-1.5 py-0.5 rounded bg-white/10 text-white font-mono">Space</kbd> Nitro &nbsp; <kbd class="px-1.5 py-0.5 rounded bg-white/10 text-white font-mono">Shift</kbd> Wheelie &nbsp; <kbd class="px-1.5 py-0.5 rounded bg-white/10 text-white font-mono">H</kbd> Horn</div>
    </div>
  </div>

  <!-- Mobile / Touch Left Controls -->
  <div class="fixed bottom-4 left-3 z-20 flex sm:hidden items-center gap-2 pointer-events-auto">
    <button id="touch-left" class="touch-btn glass w-14 h-14 rounded-2xl flex items-center justify-center text-xl font-bold shadow-lg">◀</button>
    <button id="touch-right" class="touch-btn glass w-14 h-14 rounded-2xl flex items-center justify-center text-xl font-bold shadow-lg">▶</button>
  </div>

  <!-- Right Bottom: Speedometer + Nitro + Touch Pedals -->
  <div class="fixed bottom-3 right-3 z-20 flex flex-col items-end gap-2 pointer-events-none">
    <!-- Touch Action Buttons (visible on mobile/touch) -->
    <div class="flex sm:hidden items-center gap-2 pointer-events-auto">
      <button id="touch-horn" class="touch-btn glass w-11 h-11 rounded-xl flex items-center justify-center text-base">📢</button>
      <button id="touch-wheelie" class="touch-btn glass px-3 h-11 rounded-xl flex items-center justify-center text-xs font-bold">WHEELIE</button>
      <button id="touch-nitro" class="touch-btn glass px-3 h-11 rounded-xl flex items-center justify-center text-xs font-bold text-cyan-300">NITRO</button>
    </div>
    <div class="flex sm:hidden items-center gap-2 pointer-events-auto">
      <button id="touch-brake" class="touch-btn glass w-16 h-14 rounded-2xl flex items-center justify-center text-xs font-bold text-rose-300">BRAKE</button>
      <button id="touch-gas" class="touch-btn glass w-20 h-14 rounded-2xl flex items-center justify-center text-xs font-bold bg-orange-500/30 border-orange-400/50 text-white">THROTTLE</button>
    </div>

    <!-- Speedometer Cluster -->
    <div class="glass rounded-2xl px-4 py-3 flex items-center gap-4 shadow-2xl pointer-events-auto">
      <div class="text-right">
        <div class="flex items-baseline justify-end gap-1">
          <span id="hud-speed" class="text-3xl sm:text-4xl font-black tracking-tighter tabular-nums text-white">0</span>
          <span class="text-[11px] font-semibold text-slate-400">KM/H</span>
        </div>
        <div class="flex items-center justify-end gap-2 mt-1">
          <span class="text-[10px] uppercase tracking-wider text-slate-400">Gear</span>
          <span id="hud-gear" class="px-1.5 py-0.5 rounded bg-orange-500/25 text-orange-300 font-mono text-xs font-bold">N</span>
        </div>
      </div>

      <div class="w-px h-11 bg-white/15"></div>

      <div class="w-24 sm:w-28 space-y-2">
        <div>
          <div class="flex justify-between text-[10px] text-slate-400 mb-0.5">
            <span>RPM</span>
            <span id="hud-rpm-text">1.1k</span>
          </div>
          <div class="h-1.5 rounded-full bg-slate-800 overflow-hidden">
            <div id="hud-rpm-bar" class="h-full bg-gradient-to-r from-emerald-400 via-amber-400 to-rose-500 transition-all duration-75" style="width: 12%"></div>
          </div>
        </div>
        <div>
          <div class="flex justify-between text-[10px] text-cyan-300 mb-0.5">
            <span>NITRO</span>
            <span id="hud-nitro-text">100%</span>
          </div>
          <div class="h-1.5 rounded-full bg-slate-800 overflow-hidden">
            <div id="hud-nitro-bar" class="h-full bg-gradient-to-r from-cyan-400 to-blue-500 transition-all duration-75" style="width: 100%"></div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Garage Modal -->
  <div id="modal-garage" class="hidden fixed inset-0 z-40 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="glass rounded-3xl max-w-lg w-full p-5 shadow-2xl border border-white/15">
      <div class="flex items-center justify-between mb-4">
        <div>
          <h2 class="text-lg font-extrabold text-white">Indian Bike Garage</h2>
          <p class="text-xs text-slate-400">Select a hyper-detailed 3D motorcycle</p>
        </div>
        <button id="close-garage" class="w-8 h-8 rounded-full glass-light flex items-center justify-center text-sm hover:bg-white/20">✕</button>
      </div>
      <div id="garage-list" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
    </div>
  </div>

  <!-- Cheat Phone Modal -->
  <div id="modal-phone" class="hidden fixed inset-0 z-40 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="glass rounded-3xl max-w-xs w-full p-5 shadow-2xl border border-white/20">
      <div class="flex items-center justify-between mb-3">
        <div class="flex items-center gap-2">
          <span class="text-lg">📱</span>
          <h2 class="text-base font-extrabold text-white">Cheat Dialer</h2>
        </div>
        <button id="close-phone" class="w-7 h-7 rounded-full glass-light flex items-center justify-center text-xs hover:bg-white/20">✕</button>
      </div>
      <div class="bg-slate-950/90 rounded-2xl p-3 mb-3 border border-white/10 text-right font-mono text-xl tracking-widest text-emerald-400 min-h-[46px]" id="phone-display">_</div>
      <div class="grid grid-cols-3 gap-2 mb-3" id="phone-keypad"></div>
      <div class="flex gap-2 mb-3">
        <button id="phone-clear" class="flex-1 py-2 rounded-xl glass-light text-xs font-bold hover:bg-white/15">Clear</button>
        <button id="phone-call" class="flex-1 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 text-xs font-extrabold">Dial Code</button>
      </div>
      <div class="text-[11px] text-slate-300 space-y-1 border-t border-white/10 pt-2.5">
        <div class="font-semibold text-slate-200 mb-1">Quick Codes:</div>
        <div class="flex justify-between"><span>9999 — Royal Bullet 350</span><button data-code="9999" class="quick-code text-amber-400 hover:underline">Run</button></div>
        <div class="flex justify-between"><span>7777 — Duke 390 Street</span><button data-code="7777" class="quick-code text-amber-400 hover:underline">Run</button></div>
        <div class="flex justify-between"><span>5555 — Pulsar RS200</span><button data-code="5555" class="quick-code text-amber-400 hover:underline">Run</button></div>
        <div class="flex justify-between"><span>0000 — Monsoon Night</span><button data-code="0000" class="quick-code text-amber-400 hover:underline">Run</button></div>
        <div class="flex justify-between"><span>1111 — Full Nitro Refill</span><button data-code="1111" class="quick-code text-amber-400 hover:underline">Run</button></div>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // 1. CONFIGURATION & BIKE SPECS
    // =========================================================================
    const BIKES = [
      {
        id: 'bullet',
        name: 'Royal Bullet 350',
        tagline: 'Classic Chrome & Thump',
        plate: 'TS 09 EX 2026',
        topSpeed: 145,
        accel: 34,
        handling: 2.3,
        color: 0x111827,
        accent: 0xf59e0b,
        chrome: true,
        style: 'cruiser',
        baseFreq: 42
      },
      {
        id: 'duke',
        name: 'KTM Duke 390',
        tagline: 'Trellis Streetfighter',
        plate: 'MH 12 DK 0390',
        topSpeed: 185,
        accel: 52,
        handling: 2.9,
        color: 0xf97316,
        accent: 0xffffff,
        chrome: false,
        style: 'naked',
        baseFreq: 68
      },
      {
        id: 'pulsar',
        name: 'Pulsar RS200',
        tagline: 'Twin-Projector Sport',
        plate: 'KA 05 RS 2025',
        topSpeed: 168,
        accel: 45,
        handling: 2.6,
        color: 0xdc2626,
        accent: 0x0f172a,
        chrome: false,
        style: 'sport',
        baseFreq: 60
      },
      {
        id: 'splendor',
        name: 'Splendor Plus i3S',
        tagline: 'Unstoppable Legend',
        plate: 'DL 04 SP 1994',
        topSpeed: 120,
        accel: 30,
        handling: 2.7,
        color: 0x1e293b,
        accent: 0x38bdf8,
        chrome: true,
        style: 'commuter',
        baseFreq: 50
      }
    ];

    const WEATHER_MODES = [
      { id: 'sunset', label: 'Sunset', icon: '🌇', sky: 0xff8c5a, fog: 0xe87a5d, sunColor: 0xffb36b, sunInt: 1.55, ambInt: 0.65, rain: false, lamps: true },
      { id: 'night', label: 'Monsoon Night', icon: '🌧️', sky: 0x091022, fog: 0x0b1428, sunColor: 0x6b8cff, sunInt: 0.45, ambInt: 0.35, rain: true, lamps: true },
      { id: 'morning', label: 'Morning', icon: '🌅', sky: 0x87ceeb, fog: 0xb8e2f8, sunColor: 0xfff3d6, sunInt: 1.45, ambInt: 0.85, rain: false, lamps: false },
      { id: 'noon', label: 'High Noon', icon: '☀️', sky: 0x38bdf8, fog: 0xbae6fd, sunColor: 0xffffff, sunInt: 1.75, ambInt: 0.9, rain: false, lamps: false }
    ];

    const CAM_MODES = ['Chase', 'Low Action', 'Cockpit', 'Orbit'];

    // =========================================================================
    // 2. PROCEDURAL HIGH-RES TEXTURE GENERATOR ("More Details Than Real")
    // =========================================================================
    function createAsphaltTexture() {
      const c = document.createElement('canvas');
      c.width = 512; c.height = 512;
      const ctx = c.getContext('2d');
      ctx.fillStyle = '#252932';
      ctx.fillRect(0, 0, 512, 512);

      // Aggregate micro-grain
      for (let i = 0; i < 24000; i++) {
        const x = Math.random() * 512;
        const y = Math.random() * 512;
        const v = 25 + Math.floor(Math.random() * 38);
        ctx.fillStyle = `rgb(${v},${v + 2},${v + 6})`;
        ctx.fillRect(x, y, 1.5, 1.5);
      }

      // Subtle tire wear tracks
      ctx.fillStyle = 'rgba(15, 18, 24, 0.25)';
      ctx.fillRect(90, 0, 55, 512);
      ctx.fillRect(180, 0, 55, 512);
      ctx.fillRect(280, 0, 55, 512);
      ctx.fillRect(370, 0, 55, 512);

      // Center double yellow Indian highway line
      ctx.fillStyle = '#eab308';
      ctx.fillRect(250, 0, 4, 512);
      ctx.fillRect(258, 0, 4, 512);

      // Dashed white lane dividers
      ctx.fillStyle = '#e2e8f0';
      for (let y = 0; y < 512; y += 64) {
        ctx.fillRect(126, y + 8, 5, 34);
        ctx.fillRect(382, y + 8, 5, 34);
      }

      // Side edge white lines
      ctx.fillStyle = '#cbd5e1';
      ctx.fillRect(14, 0, 6, 512);
      ctx.fillRect(492, 0, 6, 512);

      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = THREE.RepeatWrapping;
      tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(1, 24);
      tex.anisotropy = 8;
      return tex;
    }

    function createBuildingTexture(palette, shopTitle, subText) {
      const c = document.createElement('canvas');
      c.width = 512; c.height = 512;
      const ctx = c.getContext('2d');

      // Wall base
      ctx.fillStyle = palette.wall;
      ctx.fillRect(0, 0, 512, 512);

      // Plaster weathering & brick micro-texture
      for (let i = 0; i < 4500; i++) {
        ctx.fillStyle = `rgba(0,0,0,${Math.random() * 0.06})`;
        ctx.fillRect(Math.random() * 512, Math.random() * 512, 3, 2);
      }

      // Upper floors windows with balconies & AC grilles
      for (let row = 0; row < 3; row++) {
        const y = 32 + row * 112;
        for (let col = 0; col < 3; col++) {
          const x = 36 + col * 160;
          ctx.fillStyle = '#1e293b';
          ctx.fillRect(x, y, 108, 72);
          ctx.fillStyle = Math.random() > 0.35 ? '#fde68a' : '#334155';
          ctx.fillRect(x + 6, y + 6, 44, 60);
          ctx.fillRect(x + 58, y + 6, 44, 60);
          ctx.fillStyle = '#0f172a';
          ctx.fillRect(x - 6, y + 68, 120, 10);
        }
      }

      // Ground floor Indian shopfront
      ctx.fillStyle = '#1e293b';
      ctx.fillRect(0, 368, 512, 144);

      // Signboard
      ctx.fillStyle = palette.signBg;
      ctx.fillRect(18, 376, 476, 56);
      ctx.strokeStyle = '#ffffff';
      ctx.lineWidth = 3;
      ctx.strokeRect(22, 380, 468, 48);

      ctx.fillStyle = palette.signText;
      ctx.font = 'bold 26px Inter, sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText(shopTitle, 256, 412);

      // Shutter / Shop interior
      ctx.fillStyle = '#fef3c7';
      ctx.fillRect(36, 440, 440, 68);
      ctx.fillStyle = 'rgba(15, 23, 42, 0.12)';
      for (let sy = 446; sy < 508; sy += 8) {
        ctx.fillRect(36, sy, 440, 2);
      }
      ctx.fillStyle = '#92400e';
      ctx.font = 'bold 16px Inter, sans-serif';
      ctx.fillText(subText, 256, 480);

      const tex = new THREE.CanvasTexture(c);
      tex.anisotropy = 4;
      return tex;
    }

    function createGroundGrassTexture() {
      const c = document.createElement('canvas');
      c.width = 256; c.height = 256;
      const ctx = c.getContext('2d');
      ctx.fillStyle = '#2d4a2b';
      ctx.fillRect(0, 0, 256, 256);
      for (let i = 0; i < 6000; i++) {
        const g = 55 + Math.floor(Math.random() * 55);
        ctx.fillStyle = `rgb(${Math.floor(g * 0.55)},${g},${Math.floor(g * 0.45)})`;
        ctx.fillRect(Math.random() * 256, Math.random() * 256, 2, 3);
      }
      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = THREE.RepeatWrapping;
      tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(40, 40);
      return tex;
    }

    // =========================================================================
    // 3. WEB AUDIO SYNTHESIZER (RPM Engine, Horn, Nitro)
    // =========================================================================
    class SoundEngine {
      constructor() {
        this.ctx = null;
        this.muted = true;
        this.osc = null;
        this.subOsc = null;
        this.gain = null;
        this.filter = null;
      }

      init() {
        if (this.ctx) return;
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;
        this.ctx = new AudioCtx();

        this.osc = this.ctx.createOscillator();
        this.subOsc = this.ctx.createOscillator();
        this.filter = this.ctx.createBiquadFilter();
        this.gain = this.ctx.createGain();

        this.osc.type = 'sawtooth';
        this.subOsc.type = 'triangle';
        this.filter.type = 'lowpass';
        this.filter.frequency.value = 260;
        this.gain.gain.value = 0;

        this.osc.connect(this.filter);
        this.subOsc.connect(this.filter);
        this.filter.connect(this.gain);
        this.gain.connect(this.ctx.destination);

        this.osc.start();
        this.subOsc.start();
      }

      toggleMute() {
        this.init();
        if (this.ctx && this.ctx.s