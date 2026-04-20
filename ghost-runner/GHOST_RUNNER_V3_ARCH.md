# ══════════════════════════════════════════════════════════════════
# GHOST RUNNER v3 — COMPLETE TECHNICAL ARCHITECTURE
# ══════════════════════════════════════════════════════════════════
# Self-contained | Zero external assets | Browser-based
# THREE.js r158 | Vanilla JS ES Modules | Web Audio API | Canvas 2D
# Target: NVIDIA RTX 4050 Laptop + i5-13420H | 60fps Chrome
# ══════════════════════════════════════════════════════════════════

---

## SECTION A — DIRECTORY STRUCTURE

Every file listed. Every file must be created. No file is optional.

```
ghost-runner/
│
├── index.html                          Entry point. Open this in browser. Game runs.
│
└── src/
    │
    ├── core/
    │   ├── EventBus.js                 Global pub/sub. All cross-system communication.
    │   ├── StateMachine.js             Game state: MENU->COUNTDOWN->RUNNING->DEAD->SUMMARY
    │   ├── InputHandler.js             Keyboard + touch + gamepad input -> EventBus events
    │   ├── SaveManager.js              localStorage read/write for personal bests
    │   └── Game.js                     Master class. Owns all systems. Runs the loop.
    │
    ├── renderer/
    │   ├── SceneSetup.js               THREE.js scene, camera, renderer, all lights
    │   ├── ToonMaterial.js             ONLY file that creates materials. GradientMap here.
    │   ├── PostProcessing.js           EffectComposer: RenderPass->OutlinePass->Bloom->Output
    │   └── TextureGenerator.js         All Canvas 2D generated textures
    │
    ├── world/
    │   ├── ChunkPool.js                Object pool for track chunks (size 8)
    │   ├── ChunkBuilder.js             Builds one 40-unit track chunk from primitives
    │   ├── ObstacleFactory.js          Builds all 12 obstacle types with colliders
    │   ├── CollectableFactory.js       Builds food arcs and special items
    │   └── WorldManager.js             Spawns/despawns chunks as player moves forward
    │
    ├── character/
    │   ├── RobotBuilder.js             Builds all 4 characters from THREE.js primitives
    │   ├── LEDExpressionSystem.js      Controls 32 LED dots on robot face panel
    │   ├── HomeScreenAnimator.js       6 idle behaviors with GSAP joint animations
    │   └── PlayerAnimator.js           Procedural run/jump/slide/stumble animations
    │
    ├── enemies/
    │   ├── PursuerSystem.js            Tracks pursuer distance, speed, state
    │   └── EnemyAnimator.js            Cop march-run and dog gallop/surge/sad animations
    │
    ├── systems/
    │   ├── SpeedSystem.js              Speed interpolation + wind surge effect
    │   ├── StaminaSystem.js            Stamina drain/regen formula
    │   ├── PhysicsSystem.js            Jump gravity + lane change GSAP + slide
    │   ├── CollisionSystem.js          AABB obstacle checks + collectable radius checks
    │   ├── AudioSynth.js               All audio via Web Audio API oscillators/noise
    │   ├── SpecialItemSystem.js         Timed effects for all 5 special items
    │   └── ParticleSystem.js           InstancedMesh particle emitter (max 500)
    │
    └── ui/
        ├── HomeScreen.js               Home screen THREE.js scene + HTML overlay
        ├── HolographicManual.js        Sliding panel with game instructions
        ├── HUD.js                      All HUD elements: pills, stamina bar, effects
        └── RunSummary.js               End-of-run score display with count-up
```

---

## SECTION B — index.html (complete specification)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <meta name="gpu-preference" content="high-performance">
  <title>Ghost Runner</title>

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;700;800&display=swap" rel="stylesheet">

  <!--
    CRITICAL ORDER:
    1. importmap  (THREE.js module resolution)
    2. GSAP       (classic script — adds window.gsap)
    3. main.js    (ES module entry point)
    Any other order causes "THREE is not defined" or "gsap is not defined"
  -->

  <script type="importmap">
  {
    "imports": {
      "three": "https://cdn.jsdelivr.net/npm/three@0.158.0/build/three.module.js",
      "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.158.0/examples/jsm/"
    }
  }
  </script>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>

  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    html, body {
      width: 100%; height: 100%;
      overflow: hidden;
      background: #060810;
      font-family: 'Inter', sans-serif;
      -webkit-font-smoothing: antialiased;
    }

    canvas#game-canvas {
      display: block;
      width: 100vw; height: 100vh;
      position: fixed; top: 0; left: 0;
      z-index: 0;
    }

    /* Speed blur: updated via CSS variable from HUD.js */
    canvas#game-canvas.speed-active {
      filter: blur(calc(var(--speed-blur, 0) * 1px));
    }

    #hud-overlay {
      position: fixed; top: 0; left: 0;
      width: 100vw; height: 100vh;
      z-index: 10;
      pointer-events: none; /* HUD itself non-interactive */
    }

    /* Individual HUD elements that need pointer-events re-enabled: */
    #manual-btn { pointer-events: all; }

    #home-screen {
      position: fixed; inset: 0;
      z-index: 20;
      pointer-events: all;
    }

    #manual-panel {
      position: fixed;
      top: 10%; right: 0;
      width: 320px; height: 80vh;
      background: rgba(0, 20, 40, 0.85);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-left: 2px solid rgba(0, 200, 255, 0.6);
      box-shadow: -4px 0 24px rgba(0, 180, 255, 0.3);
      transform: translateX(100%);
      transition: transform 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
      overflow-y: auto;
      z-index: 30;
      pointer-events: all;
    }
    #manual-panel.open { transform: translateX(0); }
    #manual-panel::before {
      content: '';
      position: absolute; inset: 0;
      background: repeating-linear-gradient(
        0deg, transparent, transparent 3px,
        rgba(0, 180, 255, 0.04) 3px, rgba(0, 180, 255, 0.04) 4px
      );
      pointer-events: none;
    }

    /* Stumble vignette (added/removed dynamically by HUD.js) */
    .stumble-vignette {
      position: fixed; inset: 0;
      background: radial-gradient(ellipse at center,
        transparent 40%, rgba(200, 40, 40, 0.6) 100%);
      pointer-events: none;
      z-index: 50;
      animation: stumble-out 0.35s ease-out forwards;
    }
    @keyframes stumble-out {
      from { opacity: 1; }
      to   { opacity: 0; }
    }

    /* Countdown overlay */
    #countdown {
      position: fixed; inset: 0;
      display: flex; align-items: center; justify-content: center;
      z-index: 40;
      pointer-events: none;
    }
    #countdown-number {
      font-family: 'Inter', sans-serif;
      font-weight: 800;
      font-size: clamp(80px, 15vw, 160px);
      color: #ffffff;
      letter-spacing: -4px;
      text-shadow: 0 0 40px rgba(255,255,255,0.4);
    }

    /* Scrollbar (manual panel) */
    #manual-panel::-webkit-scrollbar { width: 4px; }
    #manual-panel::-webkit-scrollbar-track { background: transparent; }
    #manual-panel::-webkit-scrollbar-thumb { background: rgba(0,200,255,0.3); border-radius: 2px; }

    @media (max-width: 600px) {
      #manual-panel { width: 85vw; }
    }
  </style>

  <!-- SVG icon symbol definitions — referenced via <use href="#icon-X"> -->
  <svg xmlns="http://www.w3.org/2000/svg" style="display:none" aria-hidden="true">
    <symbol id="icon-food" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M12 2a7 7 0 0 1 7 7c0 4-3 7-7 10C9 16 5 13 5 9a7 7 0 0 1 7-7z"/>
      <path d="M12 6v6M9 9h6"/>
    </symbol>
    <symbol id="icon-clock" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <circle cx="12" cy="12" r="9"/>
      <path d="M12 7v5l3.5 3.5"/>
    </symbol>
    <symbol id="icon-path" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M5 12h14M15 6l6 6-6 6"/>
    </symbol>
    <symbol id="icon-info" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <circle cx="12" cy="12" r="9"/>
      <line x1="12" y1="8" x2="12" y2="8"/>
      <line x1="12" y1="12" x2="12" y2="16"/>
    </symbol>
    <symbol id="icon-gamepad" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <rect x="2" y="6" width="20" height="13" rx="3"/>
      <path d="M6 12h4M8 10v4M15 11h2M15 14h2"/>
    </symbol>
    <symbol id="icon-swipe" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M8 4c0 0 2 0 2 4v5"/>
      <path d="M10 11c0 3 4 5 6 2 1-2 1-4-1-5"/>
      <path d="M14 14l2 5"/>
    </symbol>
    <symbol id="icon-bolt" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <polygon points="13 2 4.5 13.5 11 13.5 9 22 19.5 10.5 13 10.5 13 2"/>
    </symbol>
    <symbol id="icon-shield" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M12 2L3 7v5c0 5.5 3.8 10.7 9 12 5.2-1.3 9-6.5 9-12V7L12 2z"/>
    </symbol>
    <symbol id="icon-spring" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M12 3v2M8 5h8M6 7h12M8 9h8M6 11h12M8 13h8M12 15v2M9 17h6"/>
    </symbol>
    <symbol id="icon-bounce" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <circle cx="12" cy="8" r="4"/>
      <path d="M12 12v6M9 15l3 3 3-3"/>
    </symbol>
    <symbol id="icon-wind" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M9.59 4.59A2 2 0 1 1 11 8H2"/>
      <path d="M12.59 19.41A2 2 0 1 0 14 16H2"/>
      <path d="M17.73 7.73A2.5 2.5 0 1 1 19.5 12H2"/>
    </symbol>
    <symbol id="icon-up" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M18 15l-6-6-6 6"/>
    </symbol>
    <symbol id="icon-down" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M6 9l6 6 6-6"/>
    </symbol>
    <symbol id="icon-left" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M15 18l-6-6 6-6"/>
    </symbol>
    <symbol id="icon-right" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M9 18l6-6-6-6"/>
    </symbol>
    <symbol id="icon-leaf" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M2 22c2-8 8-14 20-14-2 10-10 16-20 14z"/>
      <path d="M2 22l8-8"/>
    </symbol>
    <symbol id="icon-dodge" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M9 18l-6-6 6-6M15 6l6 6-6 6"/>
    </symbol>
  </svg>
</head>
<body>
  <canvas id="game-canvas"></canvas>
  <div id="home-screen"></div>
  <div id="hud-overlay"></div>
  <div id="manual-panel"></div>
  <div id="countdown" style="display:none"><span id="countdown-number"></span></div>

  <script type="module" src="./src/core/Game.js"></script>
</body>
</html>
```

---

## SECTION C — src/utils/Constants.js (complete)

```javascript
// ─── LANE SYSTEM ───────────────────────────────────────────────
export const LANE_WIDTH         = 3.5;
export const CHUNK_LENGTH       = 40;
export const POOL_SIZE          = 8;
export const DESPAWN_DISTANCE   = 60;    // units behind player before chunk recycled
export const SPAWN_AHEAD        = 120;   // units ahead of player to keep chunks spawned

export const LANE_CONFIGS = [
  { count: 2, totalWidth:  7.0, laneWidth: 3.5 },
  { count: 3, totalWidth: 10.5, laneWidth: 3.5 },
  { count: 4, totalWidth: 14.0, laneWidth: 3.5 },
  { count: 5, totalWidth: 17.5, laneWidth: 3.5 },
];

// ─── PHYSICS ───────────────────────────────────────────────────
export const GRAVITY              = 22;
export const JUMP_FORCE           = 11;
export const JUMP_FORCE_BOOTS     = 17.6;
export const POGO_FORCE           = 7.5;
export const POGO_AUTO_BOUNCE     = true;
export const LANE_CHANGE_DURATION = 0.18;   // seconds
export const SLIDE_DURATION       = 1.0;    // seconds
export const SLIDE_HEIGHT         = 0.8;    // collider height while sliding
export const PLAYER_HEIGHT        = 1.6;    // collider height standing
export const PLAYER_WIDTH         = 0.4;
export const PLAYER_DEPTH         = 0.3;
export const OUTER_ZONE           = 0.3;    // extra radius for partial hit detection

// ─── SPEED ─────────────────────────────────────────────────────
export const SPEED_PHASES = [
  { time:   0, speed:  6.0 },
  { time:  10, speed:  7.5 },
  { time:  30, speed:  9.0 },
  { time:  60, speed: 11.0 },
  { time: 120, speed: 13.0 },
  { time: 180, speed: 15.0 },
];

// ─── STAMINA ───────────────────────────────────────────────────
export const STAMINA_DRAIN_THRESHOLD = 10.0;
export const STAMINA_DRAIN_RATE      = 0.022;   // per speed unit above threshold, per 60fps frame
export const STAMINA_REGEN_RATE      = 0.005;   // per 60fps frame
export const STAMINA_SPEED_CAP       = 9.5;     // max speed when stamina is 0

// ─── PARTIAL HIT ───────────────────────────────────────────────
export const PARTIAL_HIT_SPEED_MULT    = 0.55;
export const PARTIAL_HIT_RECOVER_TIME  = 1.8;   // seconds
export const PARTIAL_HIT_PURSUER_GAIN  = 12;    // units pursuer closes

// ─── PURSUER ───────────────────────────────────────────────────
export const PURSUER_START_DISTANCE  = 28;
export const PURSUER_SPEED_RATIO     = 0.86;
export const PURSUER_MIN_SPEED       = 7.0;
export const PURSUER_SURGE_TRIGGER   = 6;      // dog surges when this close
export const PURSUER_SURGE_MULT      = 1.18;
export const FLOOD_SPEED_MULT        = 0.65;   // both player and pursuer in flood

// ─── CAMERA ────────────────────────────────────────────────────
export const CAMERA_HEIGHT    = 5.5;
export const CAMERA_DISTANCE  = 10;
export const CAMERA_FOV       = 65;

// ─── COLLECTABLES ──────────────────────────────────────────────
export const FOOD_COLLECT_RADIUS    = 0.8;
export const SPECIAL_COLLECT_RADIUS = 1.2;
export const POGO_FOOD_RADIUS_MULT  = 1.5;    // food magnet radius multiplier in pogo mode
export const SPECIAL_SPAWN_CHANCE   = 0.08;   // 8% of collectable slots are special items

export const FOOD_TYPES = [
  { id: 'tin_can',     color: 0xaaaaaa, size: 0.22, geometry: 'cylinder' },
  { id: 'water_bottle',color: 0x88ccee, size: 0.20, geometry: 'cylinder' },
  { id: 'wild_fruit',  color: 0xdd6622, size: 0.18, geometry: 'sphere'   },
  { id: 'bread_loaf',  color: 0xccaa66, size: 0.25, geometry: 'box'      },
  { id: 'wrap',        color: 0x88aa44, size: 0.21, geometry: 'box'      },
];

export const SPECIAL_ITEMS = {
  STAMINA_RESTORE: {
    spawnWeight: 2,
    color: 0x44ff88, emissive: 0x00ff44,
    duration: 0,
    glowColor: '#44ff88',
    hudLabel: 'STAMINA RESTORED',
    sound: 'sparkle',
  },
  SPRING_BOOTS: {
    spawnWeight: 2,
    color: 0x44ddff, emissive: 0x00aaff,
    duration: 15000,
    glowColor: '#44ddff',
    hudLabel: 'SPRING BOOTS',
    sound: 'spring',
  },
  POGO: {
    spawnWeight: 1,
    color: 0xff8844, emissive: 0xff4400,
    duration: 12000,
    glowColor: '#ff8844',
    hudLabel: 'POGO',
    sound: 'boing',
  },
  WIND_SURGE: {
    spawnWeight: 3,
    color: 0xffff44, emissive: 0xaaaa00,
    duration: 8000,
    glowColor: '#ffff44',
    hudLabel: 'WIND SURGE',
    sound: 'whoosh',
  },
  GHOST_MODE: {
    spawnWeight: 2,
    color: 0xcc88ff, emissive: 0x8800ff,
    duration: 6000,
    glowColor: '#cc88ff',
    hudLabel: 'GHOST MODE',
    sound: 'shimmer',
  },
};

// ─── OBSTACLES ─────────────────────────────────────────────────
export const OBSTACLE_TYPES = {
  FALLEN_PILLAR:     { id: 'OBS_01', action: 'JUMP',  weight: 20 },
  VINE_CURTAIN:      { id: 'OBS_02', action: 'SLIDE', weight: 18 },
  RUBBLE_SMALL:      { id: 'OBS_03', action: 'JUMP',  weight: 25 },
  RUBBLE_LARGE:      { id: 'OBS_04', action: 'JUMP',  weight: 10 },
  SCAFFOLD_BEAM:     { id: 'OBS_05', action: 'SLIDE', weight: 15 },
  PLATFORM_BENCH:    { id: 'OBS_06', action: 'JUMP',  weight: 20 },
  ESCALATOR_TEETH:   { id: 'OBS_07', action: 'JUMP',  weight: 12 },
  THORN_BARRIER:     { id: 'OBS_08', action: 'SLIDE', weight: 16 },
  CEILING_CHUNK:     { id: 'OBS_09', action: 'SLIDE', weight: 14 },
  FLOODED_SECTION:   { id: 'OBS_10', action: 'ZONE',  weight:  6 },
  COLLAPSED_KIOSK:   { id: 'OBS_11', action: 'DODGE', weight: 10 },
  SWINGING_VINE:     { id: 'OBS_12', action: 'TIME',  weight:  7 },
};

// ─── IDLE BEHAVIORS ────────────────────────────────────────────
export const IDLE_BEHAVIORS = [
  { name: 'breathe',      weight: 40, durationRange: [3000, 6000] },
  { name: 'lookAround',   weight: 25, durationRange: [2000, 4000] },
  { name: 'wave',         weight: 15, durationRange: [2800, 3200] },
  { name: 'crackFingers', weight: 10, durationRange: [2200, 2600] },
  { name: 'jumpInPlace',  weight:  5, durationRange: [1600, 2000] },
  { name: 'stretch',      weight:  5, durationRange: [3000, 3400] },
];

// ─── LED EXPRESSIONS ───────────────────────────────────────────
// Each expression is an array of {col, row} dot coordinates to LIGHT UP.
// Grid is 8 columns (0-7) by 4 rows (0-3). All other dots are dim.
export const LED_EXPRESSIONS = {
  IDLE_LOOK: [
    {c:1,r:1},{c:2,r:1},              // left eye
    {c:5,r:1},{c:6,r:1},              // right eye
  ],
  IDLE_LOOK_LEFT: [
    {c:0,r:1},{c:1,r:1},
    {c:4,r:1},{c:5,r:1},
  ],
  IDLE_LOOK_RIGHT: [
    {c:2,r:1},{c:3,r:1},
    {c:6,r:1},{c:7,r:1},
  ],
  IDLE_BLINK_HALF: [
    {c:1,r:2},{c:2,r:2},
    {c:5,r:2},{c:6,r:2},
  ],
  IDLE_BLINK_CLOSED: [],              // all off
  IDLE_YAWN: [
    {c:1,r:2},{c:2,r:2},              // droopy eyes (row 2)
    {c:5,r:2},{c:6,r:2},
    {c:2,r:3},{c:3,r:3},{c:4,r:3},{c:5,r:3}, // open mouth
  ],
  WAVE_HAPPY: [
    // left eye arc (curving up on outer side)
    {c:1,r:1},{c:2,r:0},{c:3,r:0},
    // right eye arc
    {c:4,r:0},{c:5,r:0},{c:6,r:1},
    // cheeks
    {c:1,r:2},{c:6,r:2},
    // smile
    {c:2,r:3},{c:3,r:3},{c:4,r:3},{c:5,r:3},
    {c:2,r:2},{c:5,r:2},
  ],
  JUMP_FACE: [
    // wide open eyes (4 dots each, 2x2)
    {c:1,r:0},{c:2,r:0},{c:1,r:1},{c:2,r:1},
    {c:5,r:0},{c:6,r:0},{c:5,r:1},{c:6,r:1},
    // extra-wide outer dots
    {c:0,r:0},{c:7,r:0},
    // small O mouth
    {c:3,r:3},{c:4,r:3},
  ],
  STRETCH_FACE: [
    // squinted eyes (thin single row)
    {c:2,r:1},{c:3,r:1},
    {c:5,r:1},{c:6,r:1},
    // wavy mouth
    {c:2,r:2},{c:4,r:2},
    {c:3,r:3},{c:5,r:3},
  ],
};

// ─── COLORS ────────────────────────────────────────────────────
export const COLORS = {
  BG_DARK:        0x060810,
  SKY_GOLDEN:     0xf7c560,
  PLAYER_SKIN:    0xc68642,
  PLAYER_PANTS:   0x8b7355,
  PLAYER_JACKET:  0x5c5248,
  PLAYER_BOOTS:   0x6b3a1f,
  PLAYER_HAIR:    0x3a2a1a,
  BACKPACK:       0x8a7a58,
  ENEMY_BLACK:    0x111111,
  ENEMY_JOINT:    0x2a2a2a,
  VISOR_RED:      0xff0000,
  MOSS_DARK:      0x3d6b2d,
  MOSS_MID:       0x6aaa40,
  MOSS_BRIGHT:    0xa8d860,
  CONCRETE_DARK:  0x6a6458,
  CONCRETE_MID:   0x8a8478,
  RUST_DARK:      0x7a3c1e,
  RUST_MID:       0xb05a2e,
  FOOD_GLOW:      0xffdd44,
  WATER_SURFACE:  0x1a2a1a,
  HOME_BOT_WHITE: 0xf0f0f4,
  HOME_BOT_JOINT: 0xc0c0c8,
};

// ─── AUDIO ─────────────────────────────────────────────────────
export const AUDIO = {
  FOOTSTEP_SURFACES: {
    concrete: { filterFreq: 800,  filterQ: 2.0, duration: 0.08 },
    water:    { filterFreq: 200,  filterQ: 4.0, duration: 0.12 },
    grass:    { filterFreq: 400,  filterQ: 8.0, duration: 0.10 },
    rubble:   { filterFreq: 600,  filterQ: 3.0, duration: 0.09 },
  },
  COLLECT_FOOD_FREQS: [587, 698, 880],  // D5, F5, A5 — ascending triad
  STUMBLE_FREQ: 180,
  COP_SIREN_FREQS: [440, 660],          // alternates at 1.2 Hz
  DOG_BARK_CARRIER: 320,
  DOG_BARK_MODULATOR: 800,
};
```

---

## SECTION D — src/utils/MathUtils.js (complete)

```javascript
export function lerp(a, b, t) {
  return a + (b - a) * t;
}

export function clamp(value, min, max) {
  return Math.max(min, Math.min(max, value));
}

export function randomRange(min, max) {
  return min + Math.random() * (max - min);
}

export function randomInt(min, max) {
  return Math.floor(randomRange(min, max + 1));
}

export function getLaneX(laneIndex, laneCount, laneWidth = 3.5) {
  const totalWidth = laneCount * laneWidth;
  const leftEdge = -totalWidth / 2 + laneWidth / 2;
  return leftEdge + laneIndex * laneWidth;
}

export function easeInOutCubic(t) {
  return t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;
}

export function easeInOutSine(t) {
  return -(Math.cos(Math.PI * t) - 1) / 2;
}

/**
 * Weighted random selection.
 * @param {Array<{weight: number}>} items
 * @returns {number} index of selected item
 */
export function weightedRandom(items) {
  const total = items.reduce((sum, item) => sum + item.weight, 0);
  let rand = Math.random() * total;
  for (let i = 0; i < items.length; i++) {
    rand -= items[i].weight;
    if (rand <= 0) return i;
  }
  return items.length - 1;
}

/**
 * Linearly interpolate speed between SPEED_PHASES breakpoints.
 * @param {number} runTime — seconds since run started
 * @param {Array<{time,speed}>} phases
 * @returns {number} target speed
 */
export function interpolateSpeed(runTime, phases) {
  for (let i = 0; i < phases.length - 1; i++) {
    const cur = phases[i];
    const nxt = phases[i + 1];
    if (runTime >= cur.time && runTime < nxt.time) {
      const t = (runTime - cur.time) / (nxt.time - cur.time);
      return cur.speed + t * (nxt.speed - cur.speed);
    }
  }
  return phases[phases.length - 1].speed;
}

/**
 * AABB overlap test.
 * @param {{minX,minY,minZ,maxX,maxY,maxZ}} a
 * @param {{minX,minY,minZ,maxX,maxY,maxZ}} b
 * @returns {boolean}
 */
export function aabbOverlap(a, b) {
  return (
    a.minX <= b.maxX && a.maxX >= b.minX &&
    a.minY <= b.maxY && a.maxY >= b.minY &&
    a.minZ <= b.maxZ && a.maxZ >= b.minZ
  );
}

/**
 * Build AABB from center position and half-extents.
 */
export function makeAABB(cx, cy, cz, hw, hh, hd) {
  return {
    minX: cx - hw, maxX: cx + hw,
    minY: cy - hh, maxY: cy + hh,
    minZ: cz - hd, maxZ: cz + hd,
  };
}
```

---

## SECTION E — src/core/EventBus.js (complete)

```javascript
class EventBus {
  constructor() {
    this._listeners = new Map();
  }

  subscribe(event, callback) {
    if (!this._listeners.has(event)) {
      this._listeners.set(event, new Set());
    }
    this._listeners.get(event).add(callback);
  }

  unsubscribe(event, callback) {
    const set = this._listeners.get(event);
    if (set) set.delete(callback);
  }

  emit(event, data) {
    const set = this._listeners.get(event);
    if (set) {
      set.forEach(cb => {
        try { cb(data); }
        catch (err) { console.error(`EventBus error in "${event}" handler:`, err); }
      });
    }
  }

  clear() {
    this._listeners.clear();
  }
}

// Singleton — import this instance everywhere
export const bus = new EventBus();

/*
  EVENT CATALOG — all events in the game:

  'game:start'          user clicked play
  'game:pause'          Escape pressed while RUNNING
  'game:resume'         Escape pressed while PAUSED
  'game:over'           pursuer distance <= 0 OR full collision
  'game:restart'        RUN AGAIN button
  'game:mainMenu'       MAIN SCREEN button

  'input:left'          lane change left
  'input:right'         lane change right
  'input:jump'          jump
  'input:slide'         slide
  'input:pause'         pause toggle

  'player:stumble'      partial hit collision
  'player:collected'    food or special item collected — data: {type, item}
  'player:flooded'      entered flooded section
  'player:unFlooded'    left flooded section
  'player:laneClamp'    player lane was forced-clamped during lane narrowing

  'manual:open'
  'manual:close'
  'manual:toggle'
*/
```

---

## SECTION F — src/renderer/ToonMaterial.js (complete)

```javascript
import * as THREE from 'three';

let _gradientMap = null;

/**
 * Build the 3-step gradient map used by ALL MeshToonMaterial instances.
 * Called once. Cached and reused.
 */
export function buildGradientMap() {
  if (_gradientMap) return _gradientMap;

  const data = new Uint8Array([0, 85, 255]);
  const texture = new THREE.DataTexture(data, 3, 1, THREE.RedFormat);
  texture.magFilter = THREE.NearestFilter;
  texture.minFilter = THREE.NearestFilter;
  texture.needsUpdate = true;

  _gradientMap = texture;
  return _gradientMap;
}

/**
 * Create a toon-shaded material.
 * This is the ONLY function that creates MeshToonMaterial.
 *
 * @param {number} color - hex color
 * @param {object} opts  - additional MeshToonMaterial options
 */
export function makeToonMaterial(color, opts = {}) {
  return new THREE.MeshToonMaterial({
    color,
    gradientMap: buildGradientMap(),
    ...opts,
  });
}

/**
 * Create an emissive material for glowing elements (food, specials, police light).
 * Uses MeshStandardMaterial — NOT toon — because emissive bloom needs PBR.
 *
 * @param {number} color
 * @param {number} emissive
 * @param {number} emissiveIntensity
 */
export function makeEmissiveMaterial(color, emissive, emissiveIntensity = 1.0) {
  return new THREE.MeshStandardMaterial({
    color,
    emissive,
    emissiveIntensity,
    metalness: 0.0,
    roughness: 0.8,
  });
}

/**
 * Home screen robot only: white/silver glossy standard material.
 * NOT used in gameplay — only on home screen scene.
 */
export function makeRobotWhiteMaterial(opts = {}) {
  return new THREE.MeshStandardMaterial({
    metalness: 0.6,
    roughness: 0.10,
    ...opts,
  });
}

/**
 * Apply toon material to every Mesh in a group recursively.
 * Useful for converting an entire character at once.
 *
 * @param {THREE.Group} group
 * @param {number} color
 */
export function applyToonToGroup(group, color) {
  const mat = makeToonMaterial(color);
  group.traverse(child => {
    if (child.isMesh) child.material = mat;
  });
}
```

---

## SECTION G — src/renderer/TextureGenerator.js (complete)

```javascript
import * as THREE from 'three';

/**
 * All textures are generated at runtime via Canvas 2D.
 * No image files are loaded anywhere.
 */

function makeCanvas(size) {
  const canvas = document.createElement('canvas');
  canvas.width = canvas.height = size;
  return { canvas, ctx: canvas.getContext('2d') };
}

function toTexture(canvas) {
  const tex = new THREE.CanvasTexture(canvas);
  tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
  return tex;
}

export function generateConcreteTexture(size = 256) {
  const { canvas, ctx } = makeCanvas(size);

  // Base grey
  ctx.fillStyle = '#7a7268';
  ctx.fillRect(0, 0, size, size);

  // Noise variation
  for (let i = 0; i < 1200; i++) {
    const x = Math.random() * size;
    const y = Math.random() * size;
    const r = Math.random() * 3 + 1;
    const bright = Math.random() > 0.5 ? 'rgba(255,255,255,0.04)' : 'rgba(0,0,0,0.06)';
    ctx.fillStyle = bright;
    ctx.beginPath();
    ctx.arc(x, y, r, 0, Math.PI * 2);
    ctx.fill();
  }

  // Crack lines
  ctx.strokeStyle = 'rgba(0,0,0,0.25)';
  ctx.lineWidth = 1;
  for (let i = 0; i < 6; i++) {
    ctx.beginPath();
    ctx.moveTo(Math.random() * size, Math.random() * size);
    ctx.lineTo(Math.random() * size, Math.random() * size);
    ctx.stroke();
  }

  return toTexture(canvas);
}

export function generateMossTexture(size = 256) {
  const { canvas, ctx } = makeCanvas(size);

  ctx.fillStyle = '#4a7a32';
  ctx.fillRect(0, 0, size, size);

  for (let i = 0; i < 800; i++) {
    const x = Math.random() * size;
    const y = Math.random() * size;
    const r = Math.random() * 8 + 2;
    const lightness = Math.floor(Math.random() * 30 + 30);
    ctx.fillStyle = `rgba(${lightness},${lightness + 80},${lightness},${0.3 + Math.random() * 0.4})`;
    ctx.beginPath();
    ctx.arc(x, y, r, 0, Math.PI * 2);
    ctx.fill();
  }

  return toTexture(canvas);
}

export function generateGrassTexture(size = 128) {
  const { canvas, ctx } = makeCanvas(size);

  ctx.fillStyle = '#3d6b2d';
  ctx.fillRect(0, 0, size, size);

  // Vertical strokes for grass blades
  ctx.lineWidth = 1;
  for (let i = 0; i < 200; i++) {
    const x = Math.random() * size;
    const green = Math.floor(Math.random() * 40 + 80);
    ctx.strokeStyle = `rgb(20,${green},20)`;
    ctx.beginPath();
    ctx.moveTo(x, size);
    ctx.lineTo(x + (Math.random() - 0.5) * 6, size - Math.random() * 20 - 5);
    ctx.stroke();
  }

  return toTexture(canvas);
}

export function generateRustTexture(size = 256) {
  const { canvas, ctx } = makeCanvas(size);

  ctx.fillStyle = '#8a4020';
  ctx.fillRect(0, 0, size, size);

  for (let i = 0; i < 600; i++) {
    const x = Math.random() * size;
    const y = Math.random() * size;
    const r = Math.random() * 10 + 2;
    const dark = Math.random() > 0.5;
    ctx.fillStyle = dark ? 'rgba(60,20,10,0.4)' : 'rgba(180,80,30,0.3)';
    ctx.beginPath();
    ctx.arc(x, y, r, 0, Math.PI * 2);
    ctx.fill();
  }

  return toTexture(canvas);
}

export function generateWaterTexture(size = 256) {
  const { canvas, ctx } = makeCanvas(size);

  ctx.fillStyle = '#1a2a1a';
  ctx.fillRect(0, 0, size, size);

  // Subtle ripple lines
  ctx.strokeStyle = 'rgba(60,120,60,0.3)';
  ctx.lineWidth = 1;
  for (let i = 0; i < 20; i++) {
    const y = Math.random() * size;
    ctx.beginPath();
    ctx.moveTo(0, y);
    for (let x = 0; x <= size; x += 16) {
      ctx.lineTo(x, y + Math.sin(x * 0.1) * 3);
    }
    ctx.stroke();
  }

  return toTexture(canvas);
}

export function generateGoldHaloTexture(size = 64) {
  const { canvas, ctx } = makeCanvas(size);
  const center = size / 2;
  const gradient = ctx.createRadialGradient(center, center, 0, center, center, center);
  gradient.addColorStop(0,   'rgba(255, 220, 68, 0.9)');
  gradient.addColorStop(0.4, 'rgba(255, 180, 0,  0.4)');
  gradient.addColorStop(1,   'rgba(255, 140, 0,  0.0)');
  ctx.fillStyle = gradient;
  ctx.fillRect(0, 0, size, size);
  return new THREE.CanvasTexture(canvas);
}
```

---

## SECTION H — src/systems/AudioSynth.js (architecture)

All audio methods use this pattern. Implement every method completely.

```javascript
export class AudioSynth {
  constructor() {
    this.ctx = new (window.AudioContext || window.webkitAudioContext)();
    this._masterGain = this.ctx.createGain();
    this._masterGain.gain.value = 0.7;
    this._masterGain.connect(this.ctx.destination);

    // Active oscillators that loop (siren, music, ghost mode)
    this._activeLoops = new Map();

    // Resume on any user gesture — required by all browsers
    const resume = () => {
      if (this.ctx.state === 'suspended') this.ctx.resume();
    };
    document.addEventListener('click',      resume, { passive: true });
    document.addEventListener('touchstart', resume, { passive: true });
    document.addEventListener('keydown',    resume, { passive: true });
  }

  _isReady() {
    return this.ctx.state === 'running';
  }

  // ─── Noise buffer (reusable) ────────────────────────────────
  _createNoiseBuffer(duration = 0.1) {
    const sampleRate = this.ctx.sampleRate;
    const length = Math.floor(sampleRate * duration);
    const buffer = this.ctx.createBuffer(1, length, sampleRate);
    const data = buffer.getChannelData(0);
    for (let i = 0; i < length; i++) data[i] = Math.random() * 2 - 1;
    return buffer;
  }

  // ─── Footstep ────────────────────────────────────────────────
  footstep(surface = 'concrete') {
    if (!this._isReady()) return;
    const surfaces = {
      concrete: { freq: 800,  q: 2.0, dur: 0.08, vol: 0.3 },
      water:    { freq: 200,  q: 4.0, dur: 0.12, vol: 0.25 },
      grass:    { freq: 400,  q: 8.0, dur: 0.10, vol: 0.2 },
      rubble:   { freq: 600,  q: 3.0, dur: 0.09, vol: 0.35 },
    };
    const cfg = surfaces[surface] || surfaces.concrete;
    const now = this.ctx.currentTime;

    const noise = this.ctx.createBufferSource();
    noise.buffer = this._createNoiseBuffer(cfg.dur);

    const filter = this.ctx.createBiquadFilter();
    filter.type = 'bandpass';
    filter.frequency.value = cfg.freq;
    filter.Q.value = cfg.q;

    const gain = this.ctx.createGain();
    gain.gain.setValueAtTime(cfg.vol, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + cfg.dur);

    noise.connect(filter);
    filter.connect(gain);
    gain.connect(this._masterGain);
    noise.start(now);
    noise.stop(now + cfg.dur + 0.01);
  }

  // ─── Food collect ────────────────────────────────────────────
  collectFood() {
    if (!this._isReady()) return;
    const freqs = [587, 698, 880]; // D5, F5, A5
    const now = this.ctx.currentTime;
    freqs.forEach((freq, i) => {
      const osc = this.ctx.createOscillator();
      osc.type = 'triangle';
      osc.frequency.value = freq;
      const gain = this.ctx.createGain();
      gain.gain.setValueAtTime(0, now + i * 0.04);
      gain.gain.linearRampToValueAtTime(0.25, now + i * 0.04 + 0.01);
      gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.04 + 0.12);
      osc.connect(gain);
      gain.connect(this._masterGain);
      osc.start(now + i * 0.04);
      osc.stop(now + i * 0.04 + 0.13);
    });
  }

  // ─── Special collect ─────────────────────────────────────────
  collectSpecial(type) {
    if (!this._isReady()) return;
    const now = this.ctx.currentTime;
    const baseFreqs = [440, 554, 659, 880];
    const detunes  = [0, 7, -5, 12]; // cents
    baseFreqs.forEach((freq, i) => {
      const osc = this.ctx.createOscillator();
      osc.type = 'sine';
      osc.frequency.value = freq;
      osc.detune.value = detunes[i];
      const gain = this.ctx.createGain();
      gain.gain.setValueAtTime(0.2, now + i * 0.05);
      gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.05 + 0.4);
      osc.connect(gain);
      gain.connect(this._masterGain);
      osc.start(now + i * 0.05);
      osc.stop(now + i * 0.05 + 0.45);
    });
  }

  // ─── Stumble grunt ───────────────────────────────────────────
  stumble() {
    if (!this._isReady()) return;
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    osc.type = 'sawtooth';
    osc.frequency.setValueAtTime(180, now);
    osc.frequency.exponentialRampToValueAtTime(80, now + 0.25);
    const gain = this.ctx.createGain();
    gain.gain.setValueAtTime(0.4, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.25);
    osc.connect(gain);
    gain.connect(this._masterGain);
    osc.start(now);
    osc.stop(now + 0.26);
  }

  // ─── Cop siren (distance-based, continuous loop) ─────────────
  updateCopSiren(distance, maxDistance = 28) {
    if (!this._isReady()) return;
    const vol = 1 - Math.min(distance / maxDistance, 1);
    const loop = this._activeLoops.get('copSiren');
    if (loop) {
      loop.gain.gain.setTargetAtTime(vol * 0.3, this.ctx.currentTime, 0.1);
      return;
    }

    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    osc.type = 'sawtooth';

    const lfo = this.ctx.createOscillator();
    lfo.type = 'sine';
    lfo.frequency.value = 1.2; // Hz — alternation rate
    const lfoGain = this.ctx.createGain();
    lfoGain.gain.value = 110; // frequency swing: 440 ± 110
    osc.frequency.value = 550;
    lfo.connect(lfoGain);
    lfoGain.connect(osc.frequency);

    const filter = this.ctx.createBiquadFilter();
    filter.type = 'lowpass';
    filter.frequency.value = 1200;

    const gain = this.ctx.createGain();
    gain.gain.value = vol * 0.3;

    osc.connect(filter);
    filter.connect(gain);
    gain.connect(this._masterGain);

    osc.start(now);
    lfo.start(now);

    this._activeLoops.set('copSiren', { osc, lfo, gain });
  }

  stopCopSiren() {
    const loop = this._activeLoops.get('copSiren');
    if (!loop) return;
    const now = this.ctx.currentTime;
    loop.gain.gain.setTargetAtTime(0, now, 0.1);
    setTimeout(() => {
      try { loop.osc.stop(); loop.lfo.stop(); } catch (_) {}
      this._activeLoops.delete('copSiren');
    }, 300);
  }

  // ─── Dog bark ────────────────────────────────────────────────
  dogBark() {
    if (!this._isReady()) return;
    const now = this.ctx.currentTime;
    const carrier = this.ctx.createOscillator();
    carrier.type = 'sawtooth';
    carrier.frequency.value = 320;

    const modulator = this.ctx.createOscillator();
    modulator.type = 'sine';
    modulator.frequency.value = 800;
    const modGain = this.ctx.createGain();
    modGain.gain.value = 200;
    modulator.connect(modGain);
    modGain.connect(carrier.frequency);

    const gain = this.ctx.createGain();
    gain.gain.setValueAtTime(0.35, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.18);

    carrier.connect(gain);
    gain.connect(this._masterGain);
    carrier.start(now);
    modulator.start(now);
    carrier.stop(now + 0.19);
    modulator.stop(now + 0.19);
  }

  // ─── Dog whimper (looping when far behind) ───────────────────
  setDogWhimper(active) {
    if (!this._isReady()) return;
    if (active && !this._activeLoops.has('dogWhimper')) {
      const now = this.ctx.currentTime;
      const osc = this.ctx.createOscillator();
      osc.type = 'sine';
      osc.frequency.value = 220;
      const gain = this.ctx.createGain();
      gain.gain.value = 0.08;
      osc.connect(gain);
      gain.connect(this._masterGain);
      osc.start(now);
      this._activeLoops.set('dogWhimper', { osc, gain });
    } else if (!active) {
      const loop = this._activeLoops.get('dogWhimper');
      if (loop) {
        loop.gain.gain.setTargetAtTime(0, this.ctx.currentTime, 0.2);
        setTimeout(() => { try { loop.osc.stop(); } catch (_) {} }, 300);
        this._activeLoops.delete('dogWhimper');
      }
    }
  }

  // ─── Wind surge ──────────────────────────────────────────────
  windSurge() {
    if (!this._isReady()) return;
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    osc.type = 'sawtooth';
    osc.frequency.setValueAtTime(200, now);
    osc.frequency.exponentialRampToValueAtTime(1200, now + 0.8);
    const gain = this.ctx.createGain();
    gain.gain.setValueAtTime(0.3, now);
    gain.gain.setValueAtTime(0.3, now + 0.6);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.9);
    osc.connect(gain);
    gain.connect(this._masterGain);
    osc.start(now);
    osc.stop(now + 0.95);
  }

  // ─── Ghost mode shimmer (looping) ────────────────────────────
  setGhostMode(active) {
    if (!this._isReady()) return;
    if (active && !this._activeLoops.has('ghost')) {
      const now = this.ctx.currentTime;
      const freqs = [440, 441, 443, 447];
      const oscs = freqs.map(f => {
        const osc = this.ctx.createOscillator();
        osc.type = 'sine';
        osc.frequency.value = f;
        return osc;
      });
      const lfo = this.ctx.createOscillator();
      lfo.type = 'sine';
      lfo.frequency.value = 0.2;
      const lfoGain = this.ctx.createGain();
      lfoGain.gain.value = 4;
      lfo.connect(lfoGain);
      oscs.forEach(osc => { lfoGain.connect(osc.frequency); });

      const gain = this.ctx.createGain();
      gain.gain.value = 0.1;
      oscs.forEach(osc => { osc.connect(gain); osc.start(now); });
      lfo.start(now);
      gain.connect(this._masterGain);
      this._activeLoops.set('ghost', { oscs, lfo, gain });
    } else if (!active) {
      const loop = this._activeLoops.get('ghost');
      if (loop) {
        loop.gain.gain.setTargetAtTime(0, this.ctx.currentTime, 0.3);
        setTimeout(() => {
          try { loop.oscs.forEach(o => o.stop()); loop.lfo.stop(); } catch (_) {}
        }, 500);
        this._activeLoops.delete('ghost');
      }
    }
  }

  // ─── Ambient music ───────────────────────────────────────────
  startAmbientMusic() {
    if (!this._isReady() || this._activeLoops.has('music')) return;
    const now = this.ctx.currentTime;

    // Low pad: slow sine at 55Hz (low A)
    const pad = this.ctx.createOscillator();
    pad.type = 'sine';
    pad.frequency.value = 55;
    const padGain = this.ctx.createGain();
    padGain.gain.value = 0.12;

    // Filtered noise for texture
    const noise = this.ctx.createBufferSource();
    noise.loop = true;
    noise.buffer = this._createNoiseBuffer(2.0);
    const noiseFilter = this.ctx.createBiquadFilter();
    noiseFilter.type = 'lowpass';
    noiseFilter.frequency.value = 300;
    const noiseGain = this.ctx.createGain();
    noiseGain.gain.value = 0.04;
    noise.connect(noiseFilter);
    noiseFilter.connect(noiseGain);
    noiseGain.connect(this._masterGain);

    pad.connect(padGain);
    padGain.connect(this._masterGain);
    pad.start(now);
    noise.start(now);

    this._activeLoops.set('music', { pad, padGain, noise, noiseGain });
  }

  updateMusicIntensity(copDistance, maxDistance = 28) {
    const loop = this._activeLoops.get('music');
    if (!loop) return;
    const danger = 1 - Math.min(copDistance / maxDistance, 1);
    const noiseLevel = 0.04 + danger * 0.12;
    loop.noiseGain.gain.setTargetAtTime(noiseLevel, this.ctx.currentTime, 0.5);
  }

  stopAllLoops() {
    const now = this.ctx.currentTime;
    this._activeLoops.forEach(({ osc, oscs, lfo, gain, pad, noise }) => {
      gain.gain.setTargetAtTime(0, now, 0.1);
      setTimeout(() => {
        try {
          if (osc) osc.stop();
          if (oscs) oscs.forEach(o => o.stop());
          if (lfo) lfo.stop();
          if (pad) pad.stop();
          if (noise) noise.stop();
        } catch (_) {}
      }, 300);
    });
    this._activeLoops.clear();
  }
}
```

---

## SECTION I — src/core/Game.js (master loop architecture)

```javascript
import * as THREE from 'three';
import { bus } from './EventBus.js';
import { StateMachine } from './StateMachine.js';
import { InputHandler } from './InputHandler.js';
import { SaveManager } from './SaveManager.js';
import { SceneSetup } from '../renderer/SceneSetup.js';
import { PostProcessing } from '../renderer/PostProcessing.js';
import { buildGradientMap } from '../renderer/ToonMaterial.js';
import { WorldManager } from '../world/WorldManager.js';
import { RobotBuilder } from '../character/RobotBuilder.js';
import { LEDExpressionSystem } from '../character/LEDExpressionSystem.js';
import { HomeScreenAnimator } from '../character/HomeScreenAnimator.js';
import { PlayerAnimator } from '../character/PlayerAnimator.js';
import { EnemyAnimator } from '../enemies/EnemyAnimator.js';
import { PursuerSystem } from '../enemies/PursuerSystem.js';
import { SpeedSystem } from '../systems/SpeedSystem.js';
import { StaminaSystem } from '../systems/StaminaSystem.js';
import { PhysicsSystem } from '../systems/PhysicsSystem.js';
import { CollisionSystem } from '../systems/CollisionSystem.js';
import { AudioSynth } from '../systems/AudioSynth.js';
import { SpecialItemSystem } from '../systems/SpecialItemSystem.js';
import { ParticleSystem } from '../systems/ParticleSystem.js';
import { HomeScreen } from '../ui/HomeScreen.js';
import { HolographicManual } from '../ui/HolographicManual.js';
import { HUD } from '../ui/HUD.js';
import { RunSummary } from '../ui/RunSummary.js';

export class Game {
  constructor() {
    // Build gradient map first — all materials need it
    buildGradientMap();

    // Core systems
    this.stateMachine  = new StateMachine();
    this.inputHandler  = new InputHandler();
    this.saveManager   = new SaveManager();
    this.audio         = new AudioSynth();

    // Renderer
    this.sceneSetup    = new SceneSetup();
    this.scene         = this.sceneSetup.scene;
    this.camera        = this.sceneSetup.camera;
    this.renderer      = this.sceneSetup.renderer;
    this.composer      = new PostProcessing(this.renderer, this.scene, this.camera);

    // Characters
    const builder      = new RobotBuilder();
    this.playerMesh    = builder.buildPlayer();
    this.copMesh       = builder.buildCop();
    this.dogMesh       = builder.buildDog();
    this.homeMesh      = builder.buildHomescreenRobot();

    // LED expression system (needs LED_DOTS from homeMesh)
    const ledDots      = this._findLEDDots(this.homeMesh);
    this.ledSystem     = new LEDExpressionSystem(ledDots);
    this.homeAnimator  = new HomeScreenAnimator(this.homeMesh, this.ledSystem);

    // Game systems
    this.world         = new WorldManager(this.scene);
    this.speed         = new SpeedSystem();
    this.stamina       = new StaminaSystem();
    this.physics       = new PhysicsSystem();
    this.collision     = new CollisionSystem();
    this.pursuer       = new PursuerSystem();
    this.playerAnim    = new PlayerAnimator(this.playerMesh);
    this.enemyAnim     = new EnemyAnimator(this.copMesh, this.dogMesh);
    this.specials      = new SpecialItemSystem();
    this.particles     = new ParticleSystem(this.scene);

    // UI
    this.homeScreen    = new HomeScreen(this.scene, this.camera, this.renderer, this.homeMesh, this.homeAnimator);
    this.manual        = new HolographicManual();
    this.hud           = new HUD();
    this.summary       = new RunSummary();

    // State
    this._runTime      = 0;
    this._foodCount    = 0;
    this._distance     = 0;
    this._lastTime     = null;
    this._animFrameId  = null;
    this._isFlooded    = false;

    this._bindEvents();
    this._setupStates();
    this.stateMachine.transition('MENU');
    this._startLoop();
  }

  _findLEDDots(robotGroup) {
    const dots = [];
    robotGroup.traverse(child => {
      if (child.name && child.name.startsWith('LED_DOT_')) dots.push(child);
    });
    // Sort by name — LED_DOT_00 through LED_DOT_31
    dots.sort((a, b) => a.name.localeCompare(b.name));
    return dots;
  }

  _bindEvents() {
    bus.subscribe('input:left',  () => { if (this.stateMachine.is('RUNNING')) this.physics.changeLane(-1); });
    bus.subscribe('input:right', () => { if (this.stateMachine.is('RUNNING')) this.physics.changeLane(+1); });
    bus.subscribe('input:jump',  () => { if (this.stateMachine.is('RUNNING')) this.physics.jump(); });
    bus.subscribe('input:slide', () => { if (this.stateMachine.is('RUNNING')) this.physics.slide(); });
    bus.subscribe('input:pause', () => {
      if (this.stateMachine.is('RUNNING')) this.stateMachine.transition('PAUSED');
      else if (this.stateMachine.is('PAUSED')) this.stateMachine.transition('RUNNING');
    });
    bus.subscribe('game:start',     () => this.stateMachine.transition('COUNTDOWN'));
    bus.subscribe('game:over',      () => this.stateMachine.transition('DEAD'));
    bus.subscribe('game:restart',   () => this._restart());
    bus.subscribe('game:mainMenu',  () => this.stateMachine.transition('MENU'));
    bus.subscribe('manual:toggle',  () => this.manual.toggle());
    bus.subscribe('player:stumble', () => {
      this.hud.showStumble();
      this.pursuer.onPartialHit();
      this.audio.stumble();
    });
    bus.subscribe('player:flooded',   () => { this._isFlooded = true; });
    bus.subscribe('player:unFlooded', () => { this._isFlooded = false; });
    bus.subscribe('player:laneClamp', () => { this.hud.showEdgeFlash(); });
    bus.subscribe('player:collected', ({ type, item }) => {
      if (type === 'food') {
        this._foodCount++;
        this.audio.collectFood();
        this.particles.emit(item.position, 8, 0xffdd44, { spread: 0.8 }, 0.5);
      } else {
        this.specials.applyItem(item.specialType, this.physics, this.speed, this.stamina, this.collision);
        this.audio.collectSpecial(item.specialType);
        this.particles.emit(item.position, 12, item.color, { spread: 1.2 }, 0.7);
        this.hud.showSpecialMessage(item.specialType);
      }
    });
  }

  _setupStates() {
    this.stateMachine.on('MENU', () => {
      this.homeScreen.show();
      this.hud.hide();
      this.audio.stopAllLoops();
    });
    this.stateMachine.on('COUNTDOWN', () => {
      this.homeScreen.hide();
      this._showCountdown();
    });
    this.stateMachine.on('RUNNING', () => {
      this.hud.show();
      this.audio.startAmbientMusic();
    });
    this.stateMachine.on('PAUSED', () => { /* game loop still runs but inputs frozen */ });
    this.stateMachine.on('DEAD', () => {
      this.specials.cancelAll();
      this.physics.resetSpecials();
      this.hud.showGameOver();
      setTimeout(() => {
        this.saveManager.save({ food: this._foodCount, time: this._runTime, distance: this._distance });
        this.summary.show({ food: this._foodCount, time: this._runTime, distance: this._distance },
          this.saveManager.load());
      }, 1200);
    });
    this.stateMachine.on('SUMMARY', () => { /* RunSummary handles its own UI */ });
    this.stateMachine.on('MENU', null, () => { /* exit MENU: clear home screen after transition */ });
  }

  _showCountdown() {
    const el = document.getElementById('countdown');
    const num = document.getElementById('countdown-number');
    el.style.display = 'flex';
    let count = 3;
    const tick = () => {
      num.textContent = count > 0 ? count : 'GO';
      num.style.transform = 'scale(1.3)';
      window.gsap.to(num, { scale: 1, duration: 0.7, ease: 'power2.out' });
      if (count <= 0) {
        setTimeout(() => {
          el.style.display = 'none';
          this.stateMachine.transition('RUNNING');
        }, 700);
        return;
      }
      count--;
      setTimeout(tick, 900);
    };
    tick();
  }

  _restart() {
    this._runTime   = 0;
    this._foodCount = 0;
    this._distance  = 0;
    this._isFlooded = false;
    this.physics.reset();
    this.pursuer.reset();
    this.speed.reset();
    this.stamina.reset();
    this.specials.cancelAll();
    this.world.reset();
    this.summary.hide();
    this.stateMachine.transition('COUNTDOWN');
  }

  _startLoop() {
    const loop = (timestamp) => {
      this._animFrameId = requestAnimationFrame(loop);

      if (this._lastTime === null) { this._lastTime = timestamp; }
      let delta = (timestamp - this._lastTime) / 1000;
      this._lastTime = timestamp;

      // Clamp delta — prevents spiral-of-death on tab resume
      delta = Math.min(delta, 0.05);

      this._update(delta);
    };
    this._animFrameId = requestAnimationFrame(loop);
  }

  _update(delta) {
    const state = this.stateMachine.getCurrentState();

    // Home screen robot animations always run in MENU state
    if (state === 'MENU') {
      this.homeAnimator.update(delta);
      this.ledSystem.update(delta);
      this.composer.render();
      return;
    }

    if (state !== 'RUNNING') {
      // In COUNTDOWN, PAUSED, DEAD, SUMMARY — still render but skip game logic
      this.composer.render();
      return;
    }

    // ── Full game update (RUNNING state only) ──────────────────

    this._runTime += delta;
    const laneCount = this.world.getCurrentLaneCount();

    // 1. Speed
    const currentSpeed = this.speed.update(delta, this._runTime, this.stamina.getLevel());

    // 2. Stamina
    this.stamina.update(delta, currentSpeed);

    // 3. Physics (player position, jump, slide)
    const playerState = this.physics.update(delta, currentSpeed, laneCount);

    // 4. World (spawn/despawn chunks)
    this.world.update(-playerState.z);
    this.world.animateAll(delta);

    // 5. Distance tracking
    this._distance = Math.abs(playerState.z) / 100;

    // 6. Obstacles and collectables
    const obstacles    = this.world.getActiveObstacles(playerState.z);
    const collectables = this.world.getActiveCollectables(playerState.z);

    // 7. Flood zone check
    const floodZone = obstacles.find(o => o.type === 'OBS_10' && this._inFloodZone(playerState, o));
    const nowFlooded = !!floodZone;
    if (nowFlooded !== this._isFlooded) {
      bus.emit(nowFlooded ? 'player:flooded' : 'player:unFlooded', null);
    }

    // 8. Collision
    const collResult = this.collision.checkObstacles(playerState, obstacles);
    if (collResult.hit === 'full')    { bus.emit('game:over', null); return; }
    if (collResult.hit === 'partial') { bus.emit('player:stumble', collResult.obstacle); }

    // 9. Collectables
    const collected = this.collision.checkCollectables(playerState, collectables);
    collected.forEach(item => {
      item.collected = true;
      bus.emit('player:collected', { type: item.isSpecial ? 'special' : 'food', item });
    });

    // 10. Pursuer
    this.pursuer.update(delta, currentSpeed, playerState.x, nowFlooded);
    if (this.pursuer.isGameOver()) { bus.emit('game:over', null); return; }

    // 11. Mesh positions
    this.playerMesh.position.set(playerState.x, playerState.y, playerState.z);
    const pursuerOffset = this.pursuer.getPositionOffset();
    this.copMesh.position.set(
      playerState.x + pursuerOffset.x * 0.3,
      0,
      playerState.z + this.pursuer.getDistance()
    );
    this.dogMesh.position.set(
      playerState.x + pursuerOffset.x * 0.6 + 0.8,
      0,
      playerState.z + this.pursuer.getDistance() - 1.5
    );

    // 12. Animations
    const animState = this.physics.getAnimState();
    this.playerAnim.update(delta, animState, currentSpeed);
    this.enemyAnim.updateCop(delta, 'run', currentSpeed);
    this.enemyAnim.updateDog(delta, this.pursuer.getDogState(), currentSpeed);

    // 13. Particles
    this.particles.update(delta);

    // 14. Camera
    this.camera.position.x = playerState.x * 0.3;
    this.camera.position.y = playerState.y + 5.5;
    this.camera.position.z = playerState.z + 10;
    this.camera.lookAt(playerState.x, playerState.y + 0.5, playerState.z - 10);

    // 15. Police light
    this.sceneSetup.updatePoliceLight(delta, this.pursuer.getDistance());

    // 16. HUD
    this.hud.update({
      foodCount:    this._foodCount,
      survivalTime: this._runTime,
      distance:     this._distance,
      stamina:      this.stamina.getLevel(),
      activeSpecial: this.specials.getActiveItems(),
    });

    // 17. Speed blur effect
    const blurFactor = Math.max(0, (currentSpeed - 11) / 4);
    this.hud.setSpeedBlur(blurFactor);

    // 18. Special items tick
    this.specials.update(delta);

    // 19. Audio
    this.audio.updateCopSiren(this.pursuer.getDistance());
    this.audio.updateMusicIntensity(this.pursuer.getDistance());
    const dogState = this.pursuer.getDogState();
    this.audio.setDogWhimper(dogState === 'farBehind');
    if (dogState === 'surge' && Math.random() < 0.01) this.audio.dogBark();

    // 20. Footstep trigger (every N frames based on speed)
    this._footstepAccum = (this._footstepAccum || 0) + delta;
    const stepInterval = 0.45 / (currentSpeed / 6);
    if (this._footstepAccum >= stepInterval) {
      this._footstepAccum = 0;
      const surface = nowFlooded ? 'water' : (Math.random() < 0.2 ? 'grass' : 'concrete');
      this.audio.footstep(surface);
    }

    // 21. Render
    this.composer.render();
  }

  _inFloodZone(playerState, floodObstacle) {
    return playerState.z <= floodObstacle.zStart && playerState.z >= floodObstacle.zEnd;
  }
}

// Auto-start
new Game();
```

---

## SECTION J — COLLECTABLE OBJECT SCHEMA

Every object returned by CollectableFactory must follow this schema exactly.
CollisionSystem and WorldManager both depend on it.

```javascript
// Food collectable:
{
  mesh:       THREE.Group,
  position:   THREE.Vector3,     // world position, updated each frame by WorldManager
  type:       'food',
  foodType:   string,            // from FOOD_TYPES.id
  collected:  false,
  isSpecial:  false,
  collider: {                    // sphere collider, not AABB
    center:   THREE.Vector3,     // same ref as position
    radius:   FOOD_COLLECT_RADIUS,
  },
}

// Special collectable:
{
  mesh:        THREE.Group,
  position:    THREE.Vector3,
  type:        'special',
  specialType: string,           // key from SPECIAL_ITEMS (e.g. 'WIND_SURGE')
  color:       number,           // hex, from SPECIAL_ITEMS entry
  collected:   false,
  isSpecial:   true,
  collider: {
    center:   THREE.Vector3,
    radius:   SPECIAL_COLLECT_RADIUS,
  },
}
```

---

## SECTION K — OBSTACLE OBJECT SCHEMA

Every object returned by ObstacleFactory follows this schema.
CollisionSystem and WorldManager depend on it.

```javascript
// Standard obstacle:
{
  mesh:     THREE.Group,
  type:     string,              // 'OBS_01' through 'OBS_12'
  action:   string,             // 'JUMP' | 'SLIDE' | 'DODGE' | 'TIME' | 'ZONE'
  collider: {
    // Core zone (full hit if player overlaps):
    core: { minX, minY, minZ, maxX, maxY, maxZ },
    // Outer zone (partial hit if player overlaps outer but not core):
    outer: { minX, minY, minZ, maxX, maxY, maxZ },
  },
  partial:  boolean,            // true if partial hits possible
}

// Flooded section (OBS_10):
{
  mesh:     THREE.Group,
  type:     'OBS_10',
  action:   'ZONE',
  zStart:   number,            // world Z where flood begins
  zEnd:     number,            // world Z where flood ends
  collider: null,              // no AABB — zone-based check only
  partial:  false,
}

// Swinging vine (OBS_12) — dynamic collider updated every frame:
{
  mesh:     THREE.Group,
  type:     'OBS_12',
  action:   'TIME',
  swingState: {
    elapsed:    0,             // seconds since spawn
    period:     2.0,           // full swing period in seconds
    maxAngle:   0.5,           // radians max swing angle
    vineLength: 1.8,           // length of vine from ceiling
    laneCenterX: number,       // X center of vine lane
  },
  collider: {
    // This is recalculated every frame in WorldManager.animateAll():
    core: { minX, minY, minZ, maxX, maxY, maxZ },
    outer: { minX, minY, minZ, maxX, maxY, maxZ },
  },
  partial:  true,
}
```

---

## SECTION L — PERFORMANCE GUIDELINES

Techniques to maintain 60fps on RTX 4050:

```javascript
// 1. Instanced meshes for repeated geometry:
//    Grass blades:    InstancedMesh (PlaneGeometry, max 2000 instances per chunk)
//    Vine tendrils:   InstancedMesh (TubeGeometry, max 400 instances)
//    Particles:       InstancedMesh (SphereGeometry 0.04, max 500 instances)
//    Food items:      InstancedMesh or pooled Mesh (max ~40 visible at once)

// 2. Frustum culling — enabled by default in THREE.js (do not disable)
//    Ensure all mesh bounding spheres are current: geometry.computeBoundingSphere()

// 3. Chunk pooling — never create new geometry during gameplay

// 4. PointLight count — maximum 4 dynamic PointLights at once:
//    Police light (1), food items (max 3 in radius, merged to 1 if close), specials (1)

// 5. Post-processing budget:
//    OutlinePass edgeThickness: 1.2 (not higher — expensive at higher values)
//    BloomPass threshold: 0.85 (only emissive elements affected)
//    Do NOT add DOF, SSAO, or SSR passes — too expensive for mobile GPU

// 6. Texture sizes:
//    Ground/wall textures: 256x256 max
//    Moss/grass: 128x128 max
//    Total texture memory target: < 64 MB

// 7. Draw call check (open Chrome DevTools > Performance > GPU):
//    Goal: < 80 draw calls per frame
//    Merge static geometry per chunk into a single BufferGeometry where possible
```

