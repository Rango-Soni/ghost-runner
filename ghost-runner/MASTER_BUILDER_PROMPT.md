# ══════════════════════════════════════════════════════════════════
# GHOST RUNNER — MASTER BUILDER PROMPT v3.0
# ══════════════════════════════════════════════════════════════════
# Browser-based | THREE.js r158 | Toon-shaded | Endless Runner
# Zero local assets | Zero emojis | Zero store | All code-generated
# Recommended AI: Kimi-K2.5 via NVIDIA NIM (moonshotai/kimi-k2.5)
# ══════════════════════════════════════════════════════════════════

---

## RULE ZERO — READ EVERYTHING BEFORE WRITING ONE CHARACTER OF CODE

You are building "Ghost Runner" — a browser-based 3D endless runner.
This document is your complete, authoritative specification.
The panel images in the same folder show exactly how every element looks.

Before you start:
1. Read this entire file completely
2. Read GHOST_RUNNER_V3_ARCH.md in full
3. Study every panel image you have been given
4. Output the complete numbered to-do list — and nothing else
5. Wait for the user to say "approved" before writing any code

NO EMOJIS ANYWHERE — not in code, comments, HUD, README, strings, or anywhere.
Use inline SVG icons for all UI visual elements. Full icon library in Section 14.

---

## SECTION 1 — FILES IN THIS FOLDER

```
ghost-runner/
├── MASTER_BUILDER_PROMPT.md             This file. Read first.
├── GHOST_RUNNER_V3_ARCH.md              Full technical architecture
├── HOW_TO_USE_THIS.md                   Setup guide and exact commands
├── STITCH_PROMPTS.md                    All design panel prompts

Design panels (Ideogram/Midjourney for characters/env; Stitch for HUD/UI):
├── panel_01_game_overview.png           Full gameplay screenshot
├── panel_02_player_character.png        Human survivor multi-view sheet
├── panel_03_robo_cop.png                Enemy cop full design sheet
├── panel_04_robo_dog.png                Enemy dog sheet (must be cute)
├── panel_05_obstacles.png               All 12 obstacle types + actions
├── panel_06_collectables.png            Food + 5 special items
├── panel_07_hud_ui                  HUD layout + holographic manual panel
├────├ 0.png
|    ├ 1.png
|    └ 2.png
├── panel_08_environments.png            6 environment chunk types
├── panel_09_animations.png              All animation state reference poses
├── panel_10_visual_style.png            Shader reference + color palette
├── panel_11_homescreen_layout.png       Full home screen layout
├── panel_12_robot_expressions.png       LED facial expression sheet (all 7)
└── panel_13_homescreen_poses.png        Robot idle/wave/crack-fingers/jump/stretch
```

---

## SECTION 2 — PROJECT OVERVIEW

### What you are building

A browser-based 3D toon-shaded endless runner with:
- A lone human survivor running through an abandoned vine-overgrown train station city
- One robo-cop and one robo-dog pursuing from behind at all times
- Procedurally generated infinite track, dynamically 2 to 5 lanes wide
- Twelve new obstacle types (no walls, no moving trains — zero of either)
- Food collectables replacing coins — no currency system, no store whatsoever
- Five rare special collectables with timed gameplay effects
- Holographic manual panel accessible during gameplay at any time
- Home screen showing an animated white robot with LED facial expressions
- THREE.js rendering with custom toon/cel shader (bold outlines, stepped lighting)
- ALL audio synthesized via Web Audio API — zero audio files loaded
- ALL textures generated via Canvas 2D API — zero image files loaded
- ALL characters built from THREE.js primitives — zero model files loaded
- Single index.html entry point — open in browser and game runs
- No server, no build step, no npm install, no login required

### What does NOT exist in this game
- No store, shop, unlock screen, skin selector, or in-app purchase of any kind
- No coin or currency counter (food count is score only, not spendable)
- No walls as obstacles (removed completely)
- No moving trains (removed completely)
- No emojis anywhere in any file

---

## SECTION 3 — TECHNICAL CONSTRAINTS (non-negotiable)

### Constraint 1: Zero local asset files
FORBIDDEN extensions: .glb .gltf .mp3 .mp4 .ogg .wav .png .jpg .jpeg
                      .webp .ktx2 .dds .hdr .basis .bin .fbx .obj

### Constraint 2: Approved CDN list — ONLY these URLs allowed
```
THREE.js core:
  https://cdn.jsdelivr.net/npm/three@0.158.0/build/three.module.js

THREE.js examples (any subpath allowed):
  https://cdn.jsdelivr.net/npm/three@0.158.0/examples/jsm/

GSAP animation:
  https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js

Google Fonts (Inter):
  https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;700&display=swap

Stats.js (debug panel only — strip before final deploy):
  https://cdn.jsdelivr.net/npm/stats.js@0.17.0/build/stats.min.js
```

### Constraint 3: Characters from THREE.js primitives only
BoxGeometry, SphereGeometry, CylinderGeometry, CapsuleGeometry,
TorusGeometry, TubeGeometry, ConeGeometry, RingGeometry.
See Section 4 for every part's exact geometry and dimensions.

### Constraint 4: Vanilla JavaScript only
No React, Vue, Angular, Svelte, TypeScript compiler, or any runtime framework.
ES modules via importmap. GSAP loaded as classic script tag before modules.

### Constraint 5: Hardware optimization targets
```
Target GPU:      NVIDIA RTX 4050 Laptop (6 GB VRAM)
Target CPU:      Intel i5-13420H (8 cores / 12 threads)
Target FPS:      60 fps stable in Chrome and Edge
Fallback FPS:    30 fps in Safari and Firefox
Draw call cap:   80 per frame maximum
Triangle cap:    150,000 per frame maximum
VRAM budget:     256 MB maximum
GPU selection:   Use high-performance GPU — add powerPreference: 'high-performance'
                 to WebGLRenderer. Add <meta name="gpu-preference" content="high-performance">
```

### Constraint 6: Entry point
A single index.html in the ghost-runner/ folder.
The folder contains only .html, .js, .css, and .md files. Nothing else.

---

## SECTION 4 — CHARACTER GEOMETRY

All characters are assembled from THREE.js primitives.
Mesh names must be EXACTLY as listed. AnimationSystem finds parts by name.

### 4.1 Home Screen Robot (white / silver version of Robo-Cop)
Appears only on home screen. Same hierarchy as in-game cop, different materials.

Materials:
```
Body panels:   MeshStandardMaterial({ color: 0xf0f0f4, metalness: 0.6, roughness: 0.10 })
Joints:        MeshStandardMaterial({ color: 0xc0c0c8, metalness: 0.8, roughness: 0.30 })
Face panel:    MeshStandardMaterial({ color: 0x1a1a2e, emissive: 0x00aaff, emissiveIntensity: 0.40 })
Police light:  MeshStandardMaterial({ color: 0x111111, emissive: 0xff2200, emissiveIntensity: 0.60 })
Moss accents:  MeshStandardMaterial({ color: 0x3d6b2d }) — small patches on shoulders and knees
```

Hierarchy and geometry (units = THREE.js world units):
```
ROOT (Group, pivot at floor level, y=0)
  HIP_GROUP (y: 0.9)
    PELVIS:       BoxGeometry(0.48, 0.28, 0.26)
    SPINE_LOWER:  CapsuleGeometry(0.18, 0.22) at relative y+0.24
    SPINE_MID:    CapsuleGeometry(0.20, 0.20) at relative y+0.46
    CHEST:        BoxGeometry(0.58, 0.34, 0.28) at relative y+0.66
      SHOULDER_L: SphereGeometry(0.12, 12, 12) at x-0.38
      SHOULDER_R: SphereGeometry(0.12, 12, 12) at x+0.38
      UPPER_ARM_L: CapsuleGeometry(0.10, 0.30)
      UPPER_ARM_R: CapsuleGeometry(0.10, 0.30)
      ELBOW_L:    SphereGeometry(0.09, 8, 8)
      ELBOW_R:    SphereGeometry(0.09, 8, 8)
      FOREARM_L:  CapsuleGeometry(0.09, 0.26)
      FOREARM_R:  CapsuleGeometry(0.09, 0.26)
      HAND_L:     BoxGeometry(0.14, 0.18, 0.10)
                  + 4x CylinderGeometry(0.025, 0.025, 0.09) fingers
      HAND_R:     same as HAND_L
    NECK:         CylinderGeometry(0.12, 0.14, 0.16, 8)
    HEAD_DOME:    SphereGeometry(0.26, 16, 16) scaled y: 0.88
    FACE_PANEL:   PlaneGeometry(0.36, 0.18) on front of head dome
      LED_DOTS:   32 SphereGeometry(0.012, 6, 6) in 8-col by 4-row grid
    POLICE_LIGHT: CylinderGeometry(0.06, 0.06, 0.10) on left shoulder top
    BADGE:        BoxGeometry(0.14, 0.10, 0.01) on chest center
    HIP_L:        SphereGeometry(0.14, 10, 10)
    HIP_R:        SphereGeometry(0.14, 10, 10)
    THIGH_L:      CapsuleGeometry(0.13, 0.36)
    THIGH_R:      CapsuleGeometry(0.13, 0.36)
    KNEE_L:       SphereGeometry(0.11, 8, 8)
    KNEE_R:       SphereGeometry(0.11, 8, 8)
    SHIN_L:       CapsuleGeometry(0.11, 0.34)
    SHIN_R:       CapsuleGeometry(0.11, 0.34)
    ANKLE_L:      SphereGeometry(0.09, 8, 8)
    ANKLE_R:      SphereGeometry(0.09, 8, 8)
    FOOT_L:       BoxGeometry(0.18, 0.08, 0.28)
    FOOT_R:       BoxGeometry(0.18, 0.08, 0.28)
```

### 4.2 In-Game Robo-Cop (piano black version)
Same hierarchy. Different materials:
```
Body panels:   MeshToonMaterial({ color: 0x111111, gradientMap })
Joints:        MeshToonMaterial({ color: 0x2a2a2a, gradientMap })
Face panel:    MeshStandardMaterial({ emissive: 0xff0000, emissiveIntensity: 1.2 })
Police light:  animated emissive alternating red/blue at 2 Hz
```

### 4.3 Robo-Dog (MUST be cute — this is enforced)
```
BODY:     SphereGeometry(0.28, 14, 14) — scaled { x:1.0, y:0.72, z:1.0 } chubby oval
HEAD:     SphereGeometry(0.22, 14, 14) — round
SNOUT:    BoxGeometry(0.12, 0.08, 0.10) — small muzzle
EYE_L:    SphereGeometry(0.10, 10, 10) — large (key to cuteness)
EYE_R:    SphereGeometry(0.10, 10, 10)
EYE_GLOW_L: SphereGeometry(0.08, 8, 8) — inner emissive (warm white)
EYE_GLOW_R: same
EAR_L:    CapsuleGeometry(0.04, 0.18) — drooping antenna, parent SHOULDER_L
EAR_R:    same
LEG_FL:   CapsuleGeometry(0.06, 0.18) — front-left
LEG_FR:   CapsuleGeometry(0.06, 0.18) — front-right
LEG_RL:   CapsuleGeometry(0.06, 0.18) — rear-left
LEG_RR:   CapsuleGeometry(0.06, 0.18) — rear-right
FOOT_FL/FR/RL/RR: SphereGeometry(0.07, 8, 8) — round paw-spheres
TAIL:     TubeGeometry(Catmull-Rom curve with 3 control points), 6 segments
```

### 4.4 Human Player
```
HEAD:       SphereGeometry(0.20, 10, 10)
HAIR:       BoxGeometry(0.22, 0.12, 0.22) dark brown
TORSO:      BoxGeometry(0.36, 0.46, 0.22) army-green jacket
BACKPACK:   BoxGeometry(0.24, 0.34, 0.12) canvas, behind torso
UPPER_ARM_L/R: CapsuleGeometry(0.08, 0.26)
FOREARM_L/R:   CapsuleGeometry(0.07, 0.22)
HAND_L/R:      BoxGeometry(0.10, 0.14, 0.08)
PELVIS:     BoxGeometry(0.34, 0.18, 0.20)
THIGH_L/R:  CapsuleGeometry(0.12, 0.34) olive cargo pants
SHIN_L/R:   CapsuleGeometry(0.10, 0.30)
BOOT_L/R:   BoxGeometry(0.14, 0.12, 0.28) worn leather boots
```

---

## SECTION 5 — HOME SCREEN ROBOT ANIMATIONS

### 5.1 LED Facial Expression System

FACE_PANEL contains a 4-row by 8-column grid of 32 LED dot meshes.
Column index 0-7 left to right. Row index 0-3 top to bottom.
Active dot: emissiveIntensity 1.0. Inactive dot: emissiveIntensity 0.04.

```
IDLE_LOOK (base expression):
  Left eye:   row 1, cols 1-2 lit
  Right eye:  row 1, cols 5-6 lit

IDLE_LOOK_LEFT (eye shift):
  Left eye:   row 1, cols 0-1 lit
  Right eye:  row 1, cols 4-5 lit
  Trigger:    random every 3-5 seconds, holds 2 seconds

IDLE_LOOK_RIGHT (eye shift):
  Left eye:   row 1, cols 2-3 lit
  Right eye:  row 1, cols 6-7 lit
  Trigger:    same as LOOK_LEFT

IDLE_BLINK:
  Frame 0 (0.0s):  normal eyes
  Frame 1 (0.1s):  eyes shift to row 2 (half-closed)
  Frame 2 (0.2s):  eye dots all off
  Frame 3 (0.3s):  normal eyes restored
  Trigger:    random every 4-7 seconds

IDLE_YAWN:
  Left eye:   row 2, cols 1-2 (drooped down one row)
  Right eye:  row 2, cols 5-6
  Mouth:      row 3, cols 2-5 lit (open oval)
  Duration:   2.4 seconds

WAVE_HAPPY:
  Left eye:   arc curving up — row 0 col 2, row 1 cols 1 and 3, row 0 col 3 (curved up)
  Right eye:  mirror — row 0 cols 4 and 5, row 1 cols 5 and 7
  Cheeks:     single dots row 2 col 1 and row 2 col 6
  Mouth:      row 3 cols 2-5 (smile), row 2 col 2 and col 5 (mouth corners up)
  Duration:   entire wave animation

JUMP_FACE:
  Left eye:   rows 0-1, cols 1-2 (four dots — wide open)
  Right eye:  rows 0-1, cols 5-6
  Extra wide: col 0 row 0, col 3 row 0, col 4 row 0, col 7 row 0
  Mouth:      row 3 cols 3-4 (small O shape)
  Duration:   entire jump animation

STRETCH_FACE:
  Left eye:   row 1 only, cols 2-3 (squinted thin line)
  Right eye:  row 1 only, cols 5-6
  Mouth:      row 2 col 2, row 3 col 3, row 2 col 4, row 3 col 5 (wavy)
  Duration:   entire stretch animation
```

### 5.2 Idle Behavior State Machine

Idle behavior is randomly selected using weighted probability.
After each behavior completes, a new one is chosen.

```javascript
const IDLE_BEHAVIORS = [
  { name: 'breathe',       weight: 40, durationRange: [3000, 6000] },
  { name: 'lookAround',    weight: 25, durationRange: [2000, 4000] },
  { name: 'wave',          weight: 15, durationRange: [2800, 3200] },
  { name: 'crackFingers',  weight: 10, durationRange: [2200, 2600] },
  { name: 'jumpInPlace',   weight:  5, durationRange: [1600, 2000] },
  { name: 'stretch',       weight:  5, durationRange: [3000, 3400] },
];
```

### 5.3 Joint Movement Specifications

**BREATHE:**
```
SPINE_MID:    rotation.x oscillates -1deg to +1.5deg, 3.2s period, easeInOutSine
HEAD_DOME:    rotation.y oscillates -8deg to +8deg, 5.5s period (slow gaze sweep)
UPPER_ARM_L:  rotation.z oscillates +3deg to -3deg, 3.2s (gentle sway)
UPPER_ARM_R:  same, 0.5s phase offset
CHEST:        scale.y oscillates 0.98 to 1.02, 3.2s (breathing volume)
FACE LED:     alternate IDLE_LOOK_LEFT and IDLE_LOOK_RIGHT, blink randomly
```

**LOOK_AROUND:**
```
HEAD_DOME:    rotation.y: 0 -> -30deg -> 0 -> +30deg -> 0, 3.0s total, easeInOutCubic
NECK:         rotation.y mirrors HEAD at 60% amplitude
SPINE_MID:    rotation.y mirrors HEAD at 20% amplitude (body follows head slightly)
FACE LED:     IDLE_LOOK_LEFT during left half, IDLE_LOOK_RIGHT during right half
```

**WAVE:**
```
SHOULDER_R:   rotation.z: +10deg -> +90deg over 0.4s (arm lifts up-forward)
UPPER_ARM_R:  rotation.z: 0 -> -15deg over 0.4s (slight outward rotation)
FOREARM_R:    rotation.z: 0 -> +45deg over 0.3s (slight elbow bend)
HAND_R:       rotation.z: +20deg to -20deg at 2.5Hz for 2.0s (wave oscillation)
HEAD_DOME:    rotation.z: tilt +8deg toward waving arm over 0.3s
SPINE_MID:    rotation.z: -4deg (lean toward waving arm, held during wave)
FACE LED:     WAVE_HAPPY
SEQUENCE:     arm up 0.4s -> wave 2.0s (5 cycles) -> arm down 0.4s
```

**CRACK_FINGERS:**
```
UPPER_ARM_L:  rotation.z: -20deg -> +60deg over 0.5s (bring arm up to chest level)
UPPER_ARM_R:  same
FOREARM_L:    rotation.x: 0 -> -90deg over 0.5s (arms horizontal in front)
FOREARM_R:    same, mirrored on x
HAND_L:       at t=0.60s: all finger rotations +30deg over 0.05s (spread)
              at t=0.65s: all finger rotations -40deg over 0.08s (curl — crack 1)
HAND_R:       same pattern, 0.1s delay offset
HAND_L:       at t=1.00s: spread then curl again (crack 2)
SPINE_MID:    rotation.x: +4deg (slight forward lean, focused)
HEAD_DOME:    rotation.x: +5deg (looking at hands)
FACE LED:     IDLE_LOOK (eyes looking down)
SEQUENCE:     arms rise 0.5s -> crack left 0.15s -> crack right 0.15s -> arms lower 0.5s
```

**JUMP_IN_PLACE:**
```
PHASE CROUCH (0.0s to 0.2s):
  ROOT y offset: 0 -> -0.12 (squat)
  THIGH_L/R:  rotation.x: 0 -> +18deg
  SHIN_L/R:   rotation.x: 0 -> -20deg
  SPINE_MID:  rotation.x: 0 -> +6deg (lean forward)

PHASE LAUNCH (0.2s to 0.5s):
  ROOT y offset: -0.12 -> +0.55 (airborne, easeOut)
  THIGH_L/R:  rotation.x: +18deg -> -12deg (slight knee tuck)
  SHIN_L/R:   rotation.x: -20deg -> -8deg
  UPPER_ARM_L/R: rotation.z: 0 -> -30deg (arms up for balance)
  FACE LED:   JUMP_FACE

PHASE APEX (0.5s to 0.7s):
  ROOT y offset: +0.55 held
  SPINE_MID:  rotation.x: -3deg (slight back arch)
  HEAD_DOME:  rotation.x: -8deg (head tilts back)

PHASE DESCEND (0.7s to 0.9s):
  ROOT y offset: +0.55 -> 0 (easeIn)
  THIGH/SHIN: extend toward landing

PHASE ABSORB (0.9s to 1.0s):
  ROOT y offset: 0 -> -0.08 -> 0 (impact bounce)
  THIGH/SHIN: quick bend then extend
  FACE LED:   returns to IDLE_LOOK
```

**STRETCH:**
```
PHASE RISE (0.0s to 0.8s):
  SHOULDER_L: rotation.z: +10deg -> +175deg (arms overhead)
  SHOULDER_R: rotation.z: -10deg -> -175deg
  UPPER_ARM_L/R: rotation.x: 0 -> -10deg (slight back lean)
  FOREARM_L/R:   rotation.x: 0 -> -15deg
  SPINE_LOWER:   rotation.x: +4deg (pelvis forward)
  SPINE_MID:     rotation.x: -12deg (back arch)
  HEAD_DOME:     rotation.x: -10deg (head back)
  FACE LED:      STRETCH_FACE

PHASE HOLD (0.8s to 2.0s):
  All held. SPINE_MID oscillates ±1deg (tension feeling).

PHASE RELEASE (2.0s to 2.6s):
  All joints ease back to neutral. FACE LED returns to IDLE_LOOK.
  Shoulder roll: SHOULDER_L/R rotation.z +20deg then neutral (shake out).
```

---

## SECTION 6 — HOME SCREEN LAYOUT

### THREE.js scene (home screen)
- Background: dark gradient fog (#060810 to #0c0f1a)
- Ground: flat plane, dark reflective surface, robot casts soft shadow
- Rim light: white SpotLight behind robot (intensity 3.0, tight angle 0.18)
- Key light: warm white DirectionalLight upper-left (intensity 0.8)
- Dust: 20 small SphereGeometry(0.01) particles floating slowly
- Robot centered at origin, camera at z=4.5 y=1.8 looking at y=1.0
- Robot slowly breathes and cycles idle animations

### HTML overlay (home screen)
All text uses Inter font. All icons are inline SVG. No emojis anywhere.

```
Top-left:     Inline SVG logo mark (stylized GR letterform, 48x48px, white)

Top-center:   GHOST RUNNER
              Inter 700, 48px, letter-spacing 8px, color #ffffff

Below title:  abandoned city / lone survivor / just keep running
              Inter 300, 14px, letter-spacing 3px, color #888899

Center-bottom: [white pulsing dot]  CLICK TO RUN
              The dot pulses at 1.2 Hz. Inter 500, 18px, letter-spacing 4px.

Bottom-left:  [SVG gamepad icon] WASD / ARROW KEYS
              [SVG hand-swipe icon] SWIPE ON MOBILE
              Inter 400, 12px, color #555566

Bottom-right: [SVG info circle icon] MANUAL
              Clicking opens holographic manual (Section 9)
```

### Transition from home to game
1. Click or tap anywhere except manual button
2. GSAP: HTML overlay fades to opacity 0 over 0.6s
3. THREE.js: robot scales to 0 and fades over 0.5s
4. Game scene fades in, fog lifts
5. HTML: countdown 3 > 2 > 1 > GO (Inter 700, giant, center screen)
6. Game begins

---

## SECTION 7 — OBSTACLE CATALOG (no walls, no trains)

Twelve obstacle types. All built from THREE.js primitives.
Every obstacle has: mesh, AABB collider, type string, required player action.

```
OBS_01: FALLEN_PILLAR
  Geometry:  CylinderGeometry (horizontal) + moss SphereGeometry clusters
             Radius 0.35, length spans 1-2 lanes
  Action:    JUMP to clear. Bottom of cylinder at y=0, top at y=0.70.
  Partial:   ankle graze — stumble + speed penalty
  Full hit:  crash
  Weight:    20

OBS_02: VINE_CURTAIN
  Geometry:  8-12 TubeGeometry strands hanging from ceiling, leaf SphereGeometry clusters
             Gap at bottom: 0.45 units (slide through gap)
  Action:    SLIDE under
  Partial:   head graze while mid-slide — stumble
  Full hit:  crash (running into curtain standing)
  Weight:    18

OBS_03: RUBBLE_PILE_SMALL
  Geometry:  3-5 irregular BoxGeometry chunks, moss patches, height 0.40 units, 1 lane wide
  Action:    JUMP
  No partial — either clear or crash
  Weight:    25

OBS_04: RUBBLE_PILE_LARGE
  Geometry:  same but height 0.70 units, spans 1.5 lanes
  Action:    JUMP (requires lane change away first, or high jump)
  Full hit:  crash
  Weight:    10

OBS_05: SCAFFOLD_BEAM
  Geometry:  CylinderGeometry pipe at 1.1 units height, vertical support poles at ends
             Rust texture (Canvas-generated), spans 1-2 lanes
  Action:    SLIDE under. Player crouch height 0.8, beam at 1.1 — 0.3 unit clearance.
  Full hit while standing: crash
  Weight:    15

OBS_06: PLATFORM_BENCH
  Geometry:  BoxGeometry seat + 4 CylinderGeometry legs. Grass growing on seat.
             Height 0.50 units, 1 lane wide.
  Action:    JUMP
  Partial:   shin graze — stumble
  Full hit:  crash
  Weight:    20

OBS_07: ESCALATOR_TEETH
  Geometry:  Multiple thin BoxGeometry wedges in row, jagged step pattern
             Height 0.55 units, 2-3 lanes wide
  Action:    JUMP (full clearance) or LANE CHANGE if partial coverage
  Partial:   ankle catch — stumble
  Full hit:  crash
  Weight:    12

OBS_08: THORN_BARRIER
  Geometry:  Cluster of SphereGeometry nodes (dark green/brown) + ConeGeometry spikes
             Height 1.0 units, gap at very bottom 0.45 units
  Action:    SLIDE to pass through bottom gap
  Full hit while standing: crash
  Weight:    16

OBS_09: CEILING_CHUNK
  Geometry:  BoxGeometry concrete slab + CylinderGeometry rebar fragments
             Bottom face at 1.0 units height, spans 1-2 lanes
  Action:    SLIDE under. Player standing = 1.6 units, slide = 0.8 units.
  Full hit while standing: crash
  Weight:    14

OBS_10: FLOODED_SECTION
  Geometry:  PlaneGeometry water surface with vertex displacement animation
             Covers entire track for 8-12 units of depth
             Color: #1a2a1a, algae green tint
  Action:    No collision. Speed reduced to 65% while inside zone.
             Pursuer also slowed to 65% while in zone.
             Splash particles on player feet. Wet footstep audio.
  Weight:    6

OBS_11: COLLAPSED_KIOSK
  Geometry:  BoxGeometry booth body + thin BoxGeometry glass fragments
             Height 1.2 units, spans 1.5 lanes — too tall to jump, sealed bottom
  Action:    LANE CHANGE (only option)
  Partial:   edge scrape — stumble
  Full hit:  crash
  Weight:    10

OBS_12: SWINGING_VINE
  Geometry:  TubeGeometry vine, pendulum attached to ceiling
             Sweep arc covers 1 lane center, period 2.0 seconds
  Action:    LANE CHANGE away from vine, or time movement to avoid sweep moment
  Timing:    If in vine's lane when vine is at center position plus or minus 0.2 seconds: stumble
  Direct center hit: crash
  Weight:    7
  Note:      Always placed alone in chunk. No other obstacles in same chunk.
```

### Obstacle placement rules
- Never place two consecutive SLIDE obstacles without at least one JUMP or DODGE between them
- Never block all lanes simultaneously — always leave one clear escape lane
- Difficulty scaling: use only OBS_01, OBS_03, OBS_06 in first 30 seconds
- Add more types as speed increases on a graduated schedule
- OBS_10 (flooded) always preceded by 4+ units of clear normal track
- OBS_12 (swinging vine) always alone in its chunk

---

## SECTION 8 — DYNAMIC LANE SYSTEM

Track width changes between 2 and 5 lanes throughout the run.

Lane count configs:
```javascript
const LANE_CONFIGS = [
  { count: 2, totalWidth:  7.0, laneWidth: 3.5 },
  { count: 3, totalWidth: 10.5, laneWidth: 3.5 },
  { count: 4, totalWidth: 14.0, laneWidth: 3.5 },
  { count: 5, totalWidth: 17.5, laneWidth: 3.5 },
];
```

Lane position formula:
```javascript
function getLaneX(laneIndex, laneCount, laneWidth = 3.5) {
  const totalWidth = laneCount * laneWidth;
  const leftEdge = -totalWidth / 2 + laneWidth / 2;
  return leftEdge + laneIndex * laneWidth;
}
```

Transition rules:
- Transitions span exactly 2 chunk lengths (80 units)
- Lane count change probability: 15% per new chunk, never during active transition
- After narrowing to 2 lanes, must widen before narrowing again
- Player lane is clamped on narrowing: playerLane = Math.max(0, Math.min(playerLane, newCount - 1))
- If clamped: lerp player X to new lane over 0.3s, show white edge flash 0.2s, block input

---

## SECTION 9 — HOLOGRAPHIC MANUAL PANEL

### CSS styling
```css
.manual-panel {
  position: fixed;
  top: 10%; right: 0;
  width: 320px; height: 80vh;
  background: rgba(0, 20, 40, 0.85);
  backdrop-filter: blur(12px);
  border-left: 2px solid rgba(0, 200, 255, 0.6);
  box-shadow: -4px 0 24px rgba(0, 180, 255, 0.3);
  transform: translateX(100%);
  transition: transform 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  overflow-y: auto;
  z-index: 1000;
}

.manual-panel::before {
  /* scanlines overlay */
  content: '';
  position: absolute; inset: 0;
  background: repeating-linear-gradient(
    0deg, transparent, transparent 3px,
    rgba(0, 180, 255, 0.04) 3px, rgba(0, 180, 255, 0.04) 4px
  );
  pointer-events: none;
}

.manual-panel.open { transform: translateX(0); }
```

SVG corner bracket decorations (cyan, 12px at each corner of panel).

Title bar: RUNNER'S MANUAL in Inter 700, 11px, letter-spacing 4px, color #00c8ff.

### Content sections

MOVEMENT section:
- [SVG arrows icon]  LANE CHANGE — A/D, Left/Right arrow, swipe left/right. Move one lane only.
- [SVG up arrow]     JUMP — W, Up arrow, Space, swipe up. Clears pillars, benches, rubble, escalator teeth.
- [SVG down arrow]   SLIDE — S, Down arrow, swipe down. Passes under vine curtains, scaffold beams, ceiling chunks, thorn barriers.
- [SVG dodge icon]   DODGE — Lane change required. Used for kiosks, large rubble. Time vine swings.

OBSTACLES section:
For each of OBS_01 through OBS_12 show:
- Minimal inline SVG icon (geometric, 24x24)
- Obstacle name
- Required action label (JUMP / SLIDE / DODGE / TIME)

COLLECTABLES section:
Food items: floating arcs — run through to collect. Each = +1 food count.
Show SVG icons for each food type: tin can, water bottle, fruit, bread, wrap.

Special items:
- [SVG lightning bolt]  STAMINA RESTORE — refills stamina bar instantly
- [SVG spring coil]     SPRING BOOTS — jump height +60% for 15 seconds
- [SVG circle bounce]   POGO — bouncy movement, wider food collection radius, speed -20%, 12 seconds
- [SVG wind trail]      WIND SURGE — speed burst x1.8, 8 seconds, outpaces pursuer
- [SVG shield]          GHOST MODE — pass through all obstacles, 6 seconds

STAMINA section:
Bar depletes when running fast (above 10 units/s). Empty stamina caps speed at 9.5.
Recovers slowly at lower speeds. Green = full. Yellow = 50%. Red = below 20%.

PURSUER section:
Cop and dog close in when you stumble. Fall behind when you surge or run long.
Caught = game over.

### Toggle behavior
- Button: fixed bottom-right, 44x44px circle, rgba(0,0,0,0.7) bg, 1px #00c8ff border
- SVG "i" icon inside (18x18, cyan stroke)
- Click toggles panel
- Press Escape closes panel
- Panel does NOT pause the game
- Mobile: panel width 85% of viewport

---

## SECTION 10 — COLLECTABLE SYSTEM (no store exists)

Food types:
```javascript
const FOOD_TYPES = [
  { id: 'tin_can',       score: 1, color: 0xaaaaaa, size: 0.22 },
  { id: 'water_bottle',  score: 1, color: 0x88ccee, size: 0.20 },
  { id: 'wild_fruit',    score: 1, color: 0xdd6622, size: 0.18 },
  { id: 'bread_loaf',    score: 1, color: 0xccaa66, size: 0.25 },
  { id: 'wrap',          score: 1, color: 0x88aa44, size: 0.21 },
];
```

Each food item has a PointLight(0xffdd44, 0.4, 1.5) at center.
Collection radius: 0.8 units.
On collect: 6-8 particles burst outward, item disappears, sound plays.

Special items (see Section 10 of previous section for full spec):
Spawn chance: ~8% of total collectables are special.
Collection radius: 1.2 units.
Rotate on Y at 1.5 rad/s. Bob vertically ±0.1 units at 1.5 Hz.
Glow: PointLight with intensity 0.8, distance 2.5.

---

## SECTION 11 — STAMINA AND SPEED

Speed interpolation:
```javascript
const SPEED_PHASES = [
  { time:   0, speed:  6.0 },
  { time:  10, speed:  7.5 },
  { time:  30, speed:  9.0 },
  { time:  60, speed: 11.0 },
  { time: 120, speed: 13.0 },
  { time: 180, speed: 15.0 },
];
// Linearly interpolate between breakpoints.
```

Stamina formulas:
```javascript
const STAMINA_DRAIN_THRESHOLD = 10.0;   // speed above this drains stamina
const STAMINA_DRAIN_RATE = 0.022;        // per speed unit above threshold, per 60fps frame
const STAMINA_REGEN_RATE = 0.005;        // per 60fps frame when speed <= threshold
const STAMINA_SPEED_CAP = 9.5;          // maximum speed when stamina is depleted

function updateStamina(delta, speed, stamina) {
  const frameFactor = delta / 0.01667;   // normalize to 60fps
  if (speed > STAMINA_DRAIN_THRESHOLD) {
    const drain = (speed - STAMINA_DRAIN_THRESHOLD) * STAMINA_DRAIN_RATE * frameFactor;
    return Math.max(0, stamina - drain);
  }
  return Math.min(1, stamina + STAMINA_REGEN_RATE * frameFactor);
}

function getEffectiveSpeed(targetSpeed, stamina) {
  return stamina <= 0 ? STAMINA_SPEED_CAP : targetSpeed;
}
```

Partial hit system:
```javascript
const PARTIAL_HIT_SPEED_MULT = 0.55;    // speed drops to 55%
const PARTIAL_HIT_RECOVER_TIME = 1.8;  // seconds to recover
const PARTIAL_HIT_PURSUER_GAIN = 12;   // pursuer closes 12 units
```

Pursuer model:
```javascript
const PURSUER_START_DISTANCE = 28;
const PURSUER_SPEED_RATIO = 0.86;
const PURSUER_MIN_SPEED = 7.0;
const PURSUER_CATCH_DISTANCE = 0;
const PURSUER_SURGE_TRIGGER = 6;
const PURSUER_SURGE_MULT = 1.18;
// Flooded: both player and pursuer multiply speed by 0.65
// Partial hit: pursuerDistance -= PARTIAL_HIT_PURSUER_GAIN
// Sustained max speed: pursuerDistance += 0.15 per second
```

---

## SECTION 12 — PLAYER PHYSICS

```javascript
const PHYSICS = {
  GRAVITY: 22,
  JUMP_FORCE: 11,
  JUMP_FORCE_BOOTS: 17.6,
  POGO_FORCE: 7.5,
  POGO_AUTO_BOUNCE: true,
  LANE_CHANGE_DURATION: 0.18,
  SLIDE_DURATION: 1.0,
  SLIDE_HEIGHT: 0.8,
  PLAYER_COLLIDER: { w: 0.4, h: 1.6, d: 0.3 },
  OUTER_ZONE: 0.3,
  FOOD_COLLECT_RADIUS: 0.8,
  SPECIAL_COLLECT_RADIUS: 1.2,
};
```

---

## SECTION 13 — HUD (SVG icons only, no emojis)

Top-left pill: [SVG leaf icon 20x20] [number] items
  Color #a8e090. Pill: rgba(0,0,0,0.6), blur(8px).

Top-center pill: ALIVE  [MM:SS]
  Inter 700, 22px, letter-spacing 3px, tabular-nums, #ffffff.

Top-right pill: [SVG arrow icon 18x18] [X.X] km
  Color #88bbff.

Bottom-center stamina bar:
  Label: STAMINA — Inter 500, 10px, letter-spacing 2px, #aaaaaa
  Bar: 240px wide, 8px tall, rounded ends.
  Fill gradient: #44ff44 (left) -> #ffcc00 (center) -> #ff4400 (right)
  Fill width = stamina * 240px.
  When stamina < 0.2: bar pulses opacity 0.6-1.0 at 3 Hz.

Active special (below stamina bar when active):
  [Item name] — [countdown]s
  Inter 700, 14px. Color = item's glow color.

Manual button (always visible, bottom-right):
  44x44px circle. rgba(0,0,0,0.7). 1px #00c8ff border. SVG "i" icon.

Screen effects:
- Stumble: red vignette div, radial gradient, 0.35s fade-out animation
- Speed: CSS filter blur on canvas, scaled by speed factor above 12 units/s
- Crash: full-screen red flash then dark overlay

Run summary:
- Three scores with count-up (GSAP countTo)
- [SVG leaf] FOOD: [n]
- [SVG clock] TIME: [mm:ss]
- [SVG path] DISTANCE: [x.xx] km
- Personal best in gold if beaten (localStorage compare per metric)
- Buttons: RUN AGAIN, MAIN SCREEN

---

## SECTION 14 — SVG ICON DEFINITIONS

Define all icons in index.html inside a hidden <svg> with <symbol> elements.
Reference them with <use href="#icon-food"> etc.

Icons needed (all viewBox="0 0 24 24", fill="none", stroke="currentColor", stroke-width="2"):
```
#icon-food:    leaf/plant path
#icon-clock:   circle with clock hands
#icon-path:    right arrow
#icon-info:    circle with letter i
#icon-gamepad: rectangle with d-pad and buttons
#icon-swipe:   hand with swipe arc
#icon-bolt:    lightning bolt polygon
#icon-shield:  shield path
#icon-spring:  coil/spring path
#icon-bounce:  circle with upward arrow
#icon-wind:    three curved horizontal lines
#icon-up:      upward chevron
#icon-down:    downward chevron
#icon-left:    left chevron
#icon-right:   right chevron
#icon-leaf:    organic leaf shape
```

---

## SECTION 15 — VISUAL SPECIFICATION

Toon shader pipeline:
1. RenderPass (scene with MeshToonMaterial on all game objects)
2. OutlinePass (edgeStrength 3.0, edgeThickness 1.2, visibleEdgeColor #000000)
3. UnrealBloomPass (threshold 0.85, strength 0.4, radius 0.5 — emissive only)
4. OutputPass

GradientMap (3-step, used on every MeshToonMaterial):
```javascript
const data = new Uint8Array([0, 85, 255]);
const gradientMap = new THREE.DataTexture(data, 3, 1);
gradientMap.magFilter = THREE.NearestFilter;
gradientMap.needsUpdate = true;
```

Lighting (Section 15.3 of previous spec unchanged):
- AmbientLight(0x111122, 0.3)
- DirectionalLight(0xfff5e0, 1.4) from upper-left front
- SpotLight(0xffffff, 3.0) from behind characters — tight cone 0.18
- DirectionalLight(0x4466ff, 0.4) from right side (rim)
- PointLight(0xff0000 / 0x0044ff alternating, 2Hz) on pursuer — police light

---

## SECTION 16 — AUDIO (Web Audio API, zero audio files)

Key implementation notes:
```javascript
// Create context:
this.ctx = new (window.AudioContext || window.webkitAudioContext)();

// Resume on first gesture — REQUIRED:
const resume = () => this.ctx.resume();
document.addEventListener('click',      resume, { once: true });
document.addEventListener('touchstart', resume, { once: true });
document.addEventListener('keydown',    resume, { once: true });

// Guard all audio calls:
if (this.ctx.state !== 'running') return;
```

Methods to fully implement (no stubs):
- footstep(surface) — noise burst through bandpass, surface changes filter freq
- collectFood() — short ascending tone D5->F5->A5, triangle wave
- collectSpecial(type) — sparkle (multiple detuned oscillators)
- stumble() — low sawtooth grunt, pitch envelope down
- copSiren(distance) — LFO-modulated oscillator, volume inverse to distance
- dogBark() — FM synthesis sawtooth carrier + sine modulator
- dogWhimper(active) — continuous soft low sine when far behind
- updateMusic(copDistance, speed) — ambient pad, intensity from cop proximity
- windSurge() — rising sweep 200Hz to 1200Hz over 0.8s
- ghostMode() — shimmer (4 detuned sines, soft LFO on pitch)
- startFlood() / stopFlood() — watery ambience loop

---

## SECTION 17 — BUILD PHASES

### Iron rules
1. Output complete numbered to-do list BEFORE any code
2. STOP after every phase, wait for "continue [N+1]"
3. Write every function completely (no TODO, no ellipsis, no placeholders)
4. Never reference local files

### Phase end format
```
══════════════════════════════════════════════════════
PHASE [N] COMPLETE: [Name]
══════════════════════════════════════════════════════
FILES CREATED OR MODIFIED:
  [filename] — [what it does] ([approximate line count])

VISIBLE NOW:
  [Exact description of what appears when index.html is opened]

SELF-CHECK:
  [x] [specific verified item]
  [x] [specific verified item]

NEXT: "continue [N+1]" to proceed | "fix: [desc]" to fix first
══════════════════════════════════════════════════════
```

### Full phase list

```
PHASE 0: PROJECT SETUP
  P0.1 — index.html
    Full HTML: GPU preference meta, importmap (THREE.js + GSAP), Inter font
    CSS: body reset, canvas full-viewport, #060810 bg
    DOM: canvas#game-canvas, div#hud-overlay, div#home-screen, div#manual-panel
    Hidden SVG block with all icon symbols (Section 14)
    Done when: opens in browser, black screen, zero console errors

  P0.2 — Directory structure + empty placeholder files
    src/core/EventBus.js, StateMachine.js, InputHandler.js, SaveManager.js, Game.js
    src/renderer/SceneSetup.js, ToonMaterial.js, PostProcessing.js, TextureGenerator.js
    src/world/ChunkPool.js, ChunkBuilder.js, ObstacleFactory.js, CollectableFactory.js, WorldManager.js
    src/character/RobotBuilder.js, LEDExpressionSystem.js, HomeScreenAnimator.js, PlayerAnimator.js
    src/enemies/PursuerSystem.js, EnemyAnimator.js
    src/systems/SpeedSystem.js, StaminaSystem.js, PhysicsSystem.js, CollisionSystem.js, AudioSynth.js, SpecialItemSystem.js, ParticleSystem.js
    src/ui/HomeScreen.js, HolographicManual.js, HUD.js, RunSummary.js
    src/utils/Constants.js, MathUtils.js

  P0.3 — src/utils/Constants.js
    Every constant. No magic numbers anywhere else ever.

  P0.4 — src/core/EventBus.js
    subscribe(event, cb), emit(event, data), unsubscribe(event, cb)

  P0.5 — src/utils/MathUtils.js
    lerp, clamp, randomRange, randomInt, getLaneX, easeInOutCubic, weightedRandom

PHASE 1: RENDERER AND SHADER
  P1.1 — src/renderer/SceneSetup.js
    Scene, camera (fov 65), renderer (antialias, logarithmicDepthBuffer, powerPreference high-performance)
    All lights from Section 15. ResizeObserver for camera + composer resize.
    renderer.setPixelRatio(Math.min(devicePixelRatio, 2))

  P1.2 — src/renderer/ToonMaterial.js
    buildGradientMap() -> DataTexture
    makeToonMaterial(color, opts) -> MeshToonMaterial + gradientMap
    makeEmissiveMaterial(color, emissive, intensity) -> MeshStandardMaterial
    This is the ONLY file that creates materials.

  P1.3 — src/renderer/PostProcessing.js
    EffectComposer: RenderPass -> OutlinePass -> UnrealBloomPass -> OutputPass
    setSize(w, h) method called from ResizeObserver

  P1.4 — src/renderer/TextureGenerator.js
    generateConcrete(size), generateMoss(size), generateGrass(size)
    generateRust(size), generateSky() — all Canvas 2D CanvasTexture

  P1.5 — src/systems/ParticleSystem.js
    InstancedMesh (SphereGeometry 0.04, max 500 instances)
    emit(position, count, color, velocity, lifetime), update(delta)

PHASE 2: CHARACTERS
  P2.1 — src/character/RobotBuilder.js
    buildHomescreenRobot() — white/silver, full hierarchy per Section 4.1
    buildCop() — piano black, same hierarchy
    buildDog() — Section 4.3 geometry, eyes must be large, must look cute
    buildPlayer() — Section 4.4 geometry
    ALL mesh names exactly as specified. AnimationSystem finds by name.

  P2.2 — src/character/LEDExpressionSystem.js
    constructor(ledDots) — 32 Mesh refs
    setExpression(name) — activates correct dots per Section 5.1
    update(delta) — handles blink timer
    All 7 expressions fully defined as dot-index arrays.

  P2.3 — src/character/HomeScreenAnimator.js
    constructor(robotGroup, ledSystem)
    start() / stop()
    _scheduleBehavior() — weighted random picker
    _playBreathe, _playLookAround, _playWave, _playCrackFingers, _playJumpInPlace, _playStretch
    Every joint movement matches Section 5.3 specifications exactly. Uses GSAP.

PHASE 3: HOME SCREEN
  P3.1 — src/ui/HomeScreen.js
    show() — THREE.js scene + HTML overlay per Section 6
    hide() — GSAP fade + scene swap
    All SVG icons referenced by symbol. No emojis.

  P3.2 — src/ui/HolographicManual.js
    Full HTML content per Section 9. All obstacle entries. All special items.
    Scanlines CSS. Cyan corner brackets. Slide animation.
    Does not pause game when opened.

PHASE 4: WORLD GENERATION
  P4.1 — src/world/ChunkPool.js
    constructor(size=8), acquire(), release(chunk)
    Chunks reuse geometry — no dispose on release.

  P4.2 — src/world/ChunkBuilder.js
    buildChunk(laneCount, chunkType, difficulty) -> THREE.Group
    6 chunk types. buildFloor, buildWalls, buildGrass (InstancedMesh), buildVines.

  P4.3 — src/world/ObstacleFactory.js
    One method per obstacle type (all 12). Returns {mesh, collider, type, action}.
    OBS_12 swinging vine collider is dynamic and recalculated every frame.

  P4.4 — src/world/CollectableFactory.js
    buildFoodArc(laneCount, difficulty) — arc of food items across lanes
    buildSpecialItem(type, lane) — special item per SPECIAL_ITEMS spec

  P4.5 — src/world/WorldManager.js
    update(playerZ), getActiveObstacles(playerZ), getActiveCollectables(playerZ)
    animateAll(delta) — swinging vines, bobbing collectables, water displacement
    _spawnChunk, _despawnChunk with pool recycling

PHASE 5: PLAYER
  P5.1 — src/systems/SpeedSystem.js
    update(delta, runTime, stamina) -> speed
    surge(multiplier, duration), getTargetSpeed(runTime), getCurrentSpeed()

  P5.2 — src/systems/StaminaSystem.js
    update(delta, speed) -> stamina
    refill(), getLevel()
    Exact formulas from Section 11.

  P5.3 — src/systems/PhysicsSystem.js
    update(delta, speed) -> playerState
    jump(), slide(), changeLane(direction)
    enablePogoMode(duration), enableSpringBoots(duration), resetSpecials()
    getState() -> {x, y, z, lane, isGrounded, isSliding, isJumping, pogoActive, speed}

  P5.4 — src/character/PlayerAnimator.js
    update(delta, animState, speed)
    All 7 animation states with full procedural joint movements.

PHASE 6: COLLISION
  P6.1 — src/systems/CollisionSystem.js
    checkObstacles(playerState, obstacles) -> {hit, obstacle}
    checkCollectables(playerState, collectables) -> collected[]
    ghostMode boolean. _aabbOverlap, _partialZone, _fullZone, _floodedZone.
    Swinging vine uses dynamic collider (updated externally by WorldManager).

PHASE 7: ENEMIES
  P7.1 — src/enemies/PursuerSystem.js
    update(delta, playerSpeed, playerX, isFlooded)
    onPartialHit(), getDistance(), getDogState(), getPositionOffset(), isGameOver()

  P7.2 — src/enemies/EnemyAnimator.js
    updateCop(delta, state, speed), updateDog(delta, dogState, speed)
    Dog FAR_BEHIND state: ears must droop, eyes must dim, movement slow and sad.

PHASE 8: AUDIO
  P8.1 — src/systems/AudioSynth.js
    Full implementation per Section 16. All methods, no stubs.
    AudioContext resume on first gesture. webkitAudioContext fallback.

PHASE 9: HUD AND UI
  P9.1 — src/ui/HUD.js
    update({foodCount, survivalTime, distance, stamina, activeSpecial})
    showStumble(), showGameOver(), setSpeedBlur(factor)
    All SVG icons from Section 14. No emojis.

  P9.2 — src/ui/RunSummary.js
    show({food, time, distance}), hide()
    GSAP count-up per score. Personal best comparison per metric. Gold highlight.
    onRunAgain, onMainScreen callbacks.

PHASE 10: SPECIALS + INPUT + SAVE
  P10.1 — src/systems/SpecialItemSystem.js
    applyItem(type, physics, speed, stamina, collision)
    update(delta), getActiveItems(), cancelAll()

  P10.2 — src/core/InputHandler.js
    Keyboard: WASD, arrows, Space, Escape
    Touch: swipe detection (40px threshold, 300ms max)
    Gamepad: basic optional support
    e.preventDefault() on all touch events (passive: false)

  P10.3 — src/core/SaveManager.js
    save({food, time, distance}), load(), clear()
    localStorage key: 'ghostrunner_v3_best'

PHASE 11: FINAL INTEGRATION
  P11.1 — src/core/StateMachine.js
    States: LOADING -> MENU -> COUNTDOWN -> RUNNING -> PAUSED -> DEAD -> SUMMARY
    Valid transitions only. Enter/exit callbacks.

  P11.2 — src/core/Game.js (final master file)
    Instantiates all systems in dependency order.
    requestAnimationFrame loop with delta-time clamped to 50ms max.
    Full 24-step update order (speed -> stamina -> physics -> world -> collision ->
    collectables -> pursuer -> animations -> particles -> camera -> lights -> hud ->
    specials -> audio -> render).
    All EventBus events handled.

  P11.3 — Full test checklist (test every item, report pass/fail):
    [ ] Black screen opens, zero console errors
    [ ] Home screen shows white robot, Inter font, SVG icons (no emojis)
    [ ] Robot cycles all 6 idle behaviors randomly
    [ ] Each idle behavior shows correct LED face expression
    [ ] Countdown appears on click, game begins
    [ ] Player visible, running animation active
    [ ] Lane change left/right: smooth 0.18s, correct X position
    [ ] Jump: parabolic arc, correct height
    [ ] Jump with spring boots: noticeably higher arc
    [ ] Slide: player height drops, vine curtains passable
    [ ] Pogo mode: bouncy, food collection range wider, slower speed
    [ ] All 12 obstacle types generate and behave as specified
    [ ] No walls. No trains. Confirm zero occurrences.
    [ ] Flooded section: speed drops 35%, cop also slowed
    [ ] Swinging vine: timing collision works correctly
    [ ] Ghost mode: player passes through obstacles
    [ ] Food collect: count increases, sound, particles
    [ ] Special items: all 5 types collect and apply correct effects
    [ ] Stamina bar depletes above 10 units/s, recovers when slower
    [ ] Speed increases over time to 15 units/s cap
    [ ] Partial hit: stumble, vignette, speed penalty, pursuer gains
    [ ] Full hit: crash, game over sequence
    [ ] Robo-dog droops when far behind, surges when close
    [ ] Police light flashes red/blue on cop
    [ ] Audio plays: footsteps, collect sounds, cop siren, dog bark
    [ ] Holographic manual opens/closes, shows all obstacle entries
    [ ] Manual does not pause game
    [ ] Dynamic lanes: 2-5 lane sections visible
    [ ] Player clamped correctly when lanes narrow, white flash shown
    [ ] HUD: food, time, distance, stamina all update correctly
    [ ] Run summary shows 3 scores with count-up
    [ ] Personal best stored in localStorage, highlighted gold if beaten
    [ ] RTX 4050 in use (check in Chrome flags: chrome://gpu)
    [ ] 60 FPS stable in Chrome
    [ ] Mobile touch: all 4 swipe gestures work

  P11.4 — Deploy
    static files, no server. netlify.com/drop or GitHub Pages.
```

---

## SECTION 18 — BUG CATALOG AND PRE-SOLUTIONS

Implement all solutions proactively. Do not wait for bugs to appear.

```
BUG_01: THREE is not defined
  CAUSE: importmap runs after module script
  SOLUTION: importmap <script> must appear BEFORE any <script type="module"> in <head>

BUG_02: No audio (locked context)
  CAUSE: Web Audio API requires user gesture
  SOLUTION: In AudioSynth: attach resume() to click/touchstart/keydown with {once:true}
            Wrap all audio calls: if (this.ctx.state !== 'running') return

BUG_03: No outlines or flat unshaded look
  CAUSE: MeshStandardMaterial used instead of MeshToonMaterial, or gradientMap missing
  SOLUTION: ToonMaterial.js is the only file creating materials. Assert gradientMap present.
            OutlinePass added after RenderPass. Emissive-only bloom threshold set correctly.

BUG_04: Memory leak (GPU objects accumulate)
  CAUSE: Chunk geometry disposed on every remove
  SOLUTION: Pool recycles groups without disposing geometry.
            Dispose only when entire pool destroyed (app unload).

BUG_05: Animation speed varies with framerate
  CAUSE: Animation uses frame count not delta time
  SOLUTION: All animations use delta in seconds. delta = Math.min(delta, 0.05) clamp.
            GSAP handles one-shot animations automatically.

BUG_06: Mobile page scrolls instead of controlling game
  CAUSE: Touch events not prevented
  SOLUTION: canvas.addEventListener('touchstart', fn, {passive: false})
            e.preventDefault() inside all touch handlers
            <meta name="viewport" content="width=device-width, user-scalable=no">

BUG_07: Z-fighting geometry flicker
  CAUSE: Depth precision on large scenes
  SOLUTION: new THREE.WebGLRenderer({ logarithmicDepthBuffer: true })

BUG_08: Pursuer distance overshoots zero
  CAUSE: Large delta update
  SOLUTION: pursuerDistance = Math.max(0, pursuerDistance - gain)
            When distance hits 0: emit game:over immediately, freeze loop.

BUG_09: Audio fails in Safari
  CAUSE: Safari uses webkitAudioContext
  SOLUTION: new (window.AudioContext || window.webkitAudioContext)()

BUG_10: Camera wrong after resize
  CAUSE: camera.aspect never updated
  SOLUTION: ResizeObserver updates camera.aspect, calls updateProjectionMatrix(),
            and calls renderer.setSize() and composer.setSize() together.

BUG_11: Player teleports when lanes narrow
  CAUSE: Instant position clamp
  SOLUTION: Lerp X to new lane over 0.3s via GSAP. Disable input during lerp. Show white flash.

BUG_12: LED expressions conflict with joint GSAP animations
  CAUSE: Both run in same frame
  SOLUTION: LEDExpressionSystem.update() called AFTER HomeScreenAnimator.update() each frame.
            Animator sets this.currentExpression, LED system reads it.

BUG_13: Swinging vine collision wrong
  CAUSE: Vine collider cached not dynamic
  SOLUTION: Each frame recalculate vine X:
            const angle = Math.sin(elapsed * Math.PI / swingPeriod) * maxAngle;
            vineX = laneCenterX + Math.sin(angle) * vineLength;
            Collision checked against this position, not a cached AABB.

BUG_14: Flooded section does not slow pursuer
  CAUSE: Pursuer not receiving isFlooded flag
  SOLUTION: PursuerSystem.update(delta, playerSpeed, playerX, isFlooded)
            Inside: if (isFlooded) effectiveSpeed *= 0.65

BUG_15: Intel UHD used instead of RTX 4050
  CAUSE: Chrome defaults to low-power GPU
  SOLUTION: <meta name="gpu-preference" content="high-performance">
            new THREE.WebGLRenderer({ powerPreference: 'high-performance' })

BUG_16: Composer size not updated on resize
  CAUSE: setSize missing from ResizeObserver
  SOLUTION: ResizeObserver calls both renderer.setSize(w,h) AND composer.setSize(w,h)

BUG_17: Special effects persist after game over
  CAUSE: SpecialItemSystem.cancelAll() not called on death
  SOLUTION: StateMachine DEAD state entry: specialItemSystem.cancelAll(); physics.resetSpecials();

BUG_18: Personal best comparison mixed up between metrics
  CAUSE: Comparing different score types
  SOLUTION: SaveManager stores food, time, distance as separate keys.
            RunSummary highlights each metric independently against its own personal best.

BUG_19: GSAP undefined when HomeScreenAnimator runs
  CAUSE: ES module runs before GSAP classic script
  SOLUTION: GSAP loaded as <script> tag (classic, not module) BEFORE module scripts.
            Access as window.gsap inside modules. Guard: if (!window.gsap) throw Error.

BUG_20: Lane change and jump conflict (position error)
  CAUSE: Both systems writing to position simultaneously
  SOLUTION: X axis managed only by PhysicsSystem lane lerp.
            Y axis managed only by gravity integration.
            They are written independently: mesh.position.x = state.x; mesh.position.y = state.y;
            Never combine into a vector that could be overwritten.
```

---

## SECTION 19 — WHAT MUST NEVER EXIST

```
Any emoji in any file — code, comments, HTML, CSS, strings, README
Any store, shop, unlock screen, currency display, or in-app purchase
Any local asset file reference (.mp3 .glb .png .wav etc.)
Any framework — React, Vue, Angular, or npm package loaded at runtime
Moving trains as obstacles
Rectangular walls as obstacles
Placeholder functions (empty bodies, TODO, return null, ellipsis)
MeshStandardMaterial on character game objects (use MeshToonMaterial)
Robo-dog in any state that looks threatening or scary (must always be cute)
Audio files via fetch() or HTMLAudioElement
Image files via TextureLoader().load() pointing to a filename
```

---

## SECTION 20 — ONE-SESSION BUILD STRATEGY

With NVIDIA NIM free tier (40 requests per minute):
```
Message 1:  Attach all files + panels. Request complete to-do list only.
Approval:   "approved. Build phases 0 and 1 fully without stopping."
Open:       index.html — verify toon shader, white outline on cube, 60fps.
Message 2:  "Phases 0-1 good. Build phases 2 and 3."
Open:       home screen — verify robot, all 6 animations, LED expressions, no emojis.
Message 3:  "Phases 2-3 good. Build phases 4 and 5."
Open:       game world — verify 12 obstacles, lanes, player movement.
Message 4:  "Phases 4-5 good. Build phases 6, 7, and 8."
Open:       game play — verify collision, pursuer, audio.
Message 5:  "Phases 6-8 good. Build phases 9, 10, and 11."
Open:       run full test checklist. Fix failures before deploy.
Deploy:     netlify.com/drop — drag ghost-runner/ folder.
```

