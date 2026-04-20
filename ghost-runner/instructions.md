# 🏚️ GHOST RUNNER — V2 COMPLETE SELF-CONTAINED ARCHITECTURE
## Zero External Assets · Everything Procedural or Free CDN · Browser-Based

---

## ⚠️ PRIME DIRECTIVE — READ THIS BEFORE ANYTHING ELSE

You are an AI building "Ghost Runner" completely from scratch.

**RULE 1 — TO-DO LIST FIRST:**
Before writing a single line of code, output the complete numbered to-do list
covering every task in every phase. Only then begin implementing, one item at a time.

**RULE 2 — ZERO EXTERNAL ASSETS REQUIRED:**
The person running this will NOT provide any 3D models, textures, audio files,
images, or any other resources. Everything must be either:
  (a) Procedurally generated in JavaScript/GLSL at runtime, OR
  (b) Loaded from a free, reliable, no-auth public CDN (listed in this document), OR
  (c) Built from geometric primitives (THREE.js BoxGeometry, CylinderGeometry, etc.)
Never reference a local file path for any media asset. If it can't be made in code
or pulled from a free CDN — it doesn't exist in this project.

**RULE 3 — SELF-EXPLAINING CODE:**
Every system, class, and function must have a JSDoc comment explaining:
- What it does
- What parameters it takes
- What events it emits/listens to
- How it connects to other systems

**RULE 4 — NO PLACEHOLDERS:**
Every function must be fully implemented. No "// TODO", no empty stubs,
no "implement later". If you start a system, finish it completely before moving on.

---

## 1. VISUAL IDENTITY — REFERENCE IMAGES DECODED

### Character Reference (the new images provided)
The character in those screenshots is a **sleek humanoid robot** — think Figure 01 / Boston Dynamics Atlas aesthetic:
- Smooth, rounded body panels — like polished black ceramic or high-gloss plastic
- Ball-and-socket joints clearly visible at shoulders, elbows, hips, knees
- Dome-shaped head — no face, no features, just a smooth reflective surface
- The surface has a **piano-black gloss** — reflects environment, catches specular highlights
- A dramatic **backlit spotlight** creates a halo effect — deep shadow in front, bright rim light behind
- Overall mood: beautiful, slightly eerie, lonely

**In our game, this aesthetic applies to:**
- The ROBO-COP pursuer (black/dark variant — the reference images exactly)
- The ROBO-DOG pursuer (smaller, same glossy black material, cuter proportions)
- The PLAYER CHARACTER is a HUMAN — contrasting white/cream clothing against the dark robots

### Character Style from Code Reference (SplineScene component)
The Spline component in the reference code is used for interactive 3D scenes.
We replicate this aesthetic entirely in THREE.js — same cinematic feel, zero Spline dependency.
The character must have this quality level when rendered with our toon shader.

### Gameplay Perspective (from Subway Surfers screenshots)
- Camera: fixed behind-and-above, slightly angled down toward horizon
- Track runs straight into the z-axis (perspective vanishing point)
- Player runs forward automatically, player controls only LEFT/RIGHT lane, JUMP, SLIDE
- Obstacles span 1-2 lanes, player weaves between them
- Collectables (food) float in arcs above the track in the same lane-based positions

---

## 2. TECHNOLOGY STACK — FREE CDNS ONLY, NO INSTALLS NEEDED

```
ALL LOADED VIA <script> TAGS FROM FREE PUBLIC CDNS:

THREE.js r158
  https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js
  (use r128 from cloudflare — it's stable and always available)

THREE.js Addons (EffectComposer, passes) — import map from jsDelivr:
  https://cdn.jsdelivr.net/npm/three@0.158.0/examples/jsm/postprocessing/EffectComposer.js
  https://cdn.jsdelivr.net/npm/three@0.158.0/examples/jsm/postprocessing/RenderPass.js
  https://cdn.jsdelivr.net/npm/three@0.158.0/examples/jsm/postprocessing/OutlinePass.js
  https://cdn.jsdelivr.net/npm/three@0.158.0/examples/jsm/postprocessing/UnrealBloomPass.js
  https://cdn.jsdelivr.net/npm/three@0.158.0/examples/jsm/postprocessing/ShaderPass.js

GSAP (UI animations, number count-ups, transitions)
  https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js

Howler.js (audio — but we use Web Audio API primarily, Howler as backup)
  https://cdnjs.cloudflare.com/ajax/libs/howler/2.2.3/howler.min.js

FONT: Inter from Google Fonts (in <head>)
  https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;700&display=swap

AUDIO: All sounds synthesized via Web Audio API — zero audio files needed.
  The AudioSynth system generates all sounds procedurally.

3D MODELS: All built from THREE.js geometric primitives — zero .glb files needed.
  The CharacterBuilder system constructs characters from boxes, cylinders, spheres.

TEXTURES: All procedurally generated on <canvas> elements at runtime.
  The TextureGenerator system creates all textures in code.
```

### Project Structure — Single HTML File (MVP) or Multi-File (Full)

```
OPTION A — SINGLE FILE (easiest to paste into any AI):
  ghost-runner/
  └── index.html    ← EVERYTHING in one file. All JS inline. All CSS inline.
                      This is the recommended starting point.

OPTION B — MULTI-FILE (Vite project, for production):
  ghost-runner/
  ├── index.html
  ├── package.json
  ├── vite.config.js
  └── src/
      ├── main.js
      ├── core/       (engine)
      ├── renderer/   (THREE + shaders)
      ├── world/      (chunks + generation)
      ├── character/  (player + enemies)
      ├── systems/    (collision, score, audio)
      └── ui/         (HUD, menus)

START WITH OPTION A. Migrate to B only if needed.
```

---

## 3. CHARACTER BUILDING — PURE THREE.JS PRIMITIVES

### How to Build the Robo-Cop (the sleek black robot from the reference images)

No external model files. Build every body part from THREE.js geometry.

```javascript
/**
 * RobotBuilder — constructs a humanoid robot purely from THREE.js primitives.
 *
 * Design target: match the sleek glossy black humanoid from the reference images.
 * Piano-black finish, ball-joint anatomy, dome head, dramatic rim lighting.
 *
 * Body part hierarchy (THREE.js Group structure):
 *
 *   robotRoot (Group)
 *   ├── hips (Group) ← root bone, all motion originates here
 *   │   ├── spine (Group)
 *   │   │   ├── chest (Group)
 *   │   │   │   ├── chestMesh (CapsuleGeometry, large)
 *   │   │   │   ├── shoulderL (Group, positioned left)
 *   │   │   │   │   ├── shoulderBall (SphereGeometry — ball joint)
 *   │   │   │   │   ├── upperArmL (CapsuleGeometry)
 *   │   │   │   │   ├── elbowBall (SphereGeometry)
 *   │   │   │   │   └── forearmL (CapsuleGeometry)
 *   │   │   │   ├── shoulderR (mirror of left)
 *   │   │   │   └── neck (CylinderGeometry, short)
 *   │   │   │       └── head (SphereGeometry — dome, smooth)
 *   │   ├── hipBall (SphereGeometry, center)
 *   │   ├── legL (Group)
 *   │   │   ├── hipSocketL (SphereGeometry — ball joint)
 *   │   │   ├── thighL (CapsuleGeometry)
 *   │   │   ├── kneeBall (SphereGeometry)
 *   │   │   ├── shinL (CapsuleGeometry)
 *   │   │   └── footL (BoxGeometry, slightly wide)
 *   │   └── legR (mirror of left)
 *
 * Material: MeshStandardMaterial
 *   color: 0x111111 (near-black)
 *   metalness: 0.9
 *   roughness: 0.05   ← very smooth, reflective
 *   envMap: proceduralEnvMap (generated from HDR sky simulation)
 *
 * This gives the "piano-black gloss" look exactly matching the reference images.
 */

class RobotBuilder {
  /**
   * @param {string} variant - 'cop' (large, black) | 'dog' (small, cute) | 'player' (human)
   * @returns {THREE.Group} - fully assembled character group
   */
  static build(variant) {
    const root = new THREE.Group();
    root.name = `character_${variant}`;

    if (variant === 'cop') return RobotBuilder._buildCop(root);
    if (variant === 'dog') return RobotBuilder._buildDog(root);
    if (variant === 'player') return RobotBuilder._buildHuman(root);
  }

  static _glossBlackMaterial() {
    return new THREE.MeshStandardMaterial({
      color: 0x111111,
      metalness: 0.9,
      roughness: 0.05,
      envMapIntensity: 1.2,
    });
  }

  static _buildCop(root) {
    const mat = RobotBuilder._glossBlackMaterial();

    // === TORSO ===
    const chestGeo = new THREE.CapsuleGeometry(0.28, 0.5, 8, 16);
    const chest = new THREE.Mesh(chestGeo, mat);
    chest.position.set(0, 1.15, 0);
    chest.name = 'chest';
    root.add(chest);

    // === HEAD (dome — smooth sphere, slightly flattened) ===
    const headGeo = new THREE.SphereGeometry(0.22, 32, 32);
    const head = new THREE.Mesh(headGeo, mat);
    head.position.set(0, 1.72, 0);
    head.scale.set(1, 1.1, 0.95); // slightly taller than wide
    head.name = 'head';
    root.add(head);

    // Visor strip — subtle glowing line across head
    const visorGeo = new THREE.BoxGeometry(0.28, 0.04, 0.18);
    const visorMat = new THREE.MeshStandardMaterial({
      color: 0xff3333,
      emissive: 0xff0000,
      emissiveIntensity: 2.0,
      roughness: 0.1,
    });
    const visor = new THREE.Mesh(visorGeo, visorMat);
    visor.position.set(0, 1.72, 0.18);
    visor.name = 'visor';
    root.add(visor);

    // === NECK ===
    const neckGeo = new THREE.CylinderGeometry(0.08, 0.1, 0.15, 16);
    const neck = new THREE.Mesh(neckGeo, mat);
    neck.position.set(0, 1.54, 0);
    root.add(neck);

    // === HIPS ===
    const hipGeo = new THREE.CapsuleGeometry(0.22, 0.18, 8, 16);
    const hips = new THREE.Mesh(hipGeo, mat);
    hips.position.set(0, 0.82, 0);
    hips.rotation.z = Math.PI / 2; // horizontal capsule
    hips.name = 'hips';
    root.add(hips);

    // === SHOULDERS (ball joints) + ARMS ===
    ['L', 'R'].forEach((side, i) => {
      const sign = i === 0 ? -1 : 1;

      // Shoulder ball
      const sBallGeo = new THREE.SphereGeometry(0.12, 16, 16);
      const sBall = new THREE.Mesh(sBallGeo, mat);
      sBall.position.set(sign * 0.42, 1.38, 0);
      root.add(sBall);

      // Upper arm
      const uArmGeo = new THREE.CapsuleGeometry(0.08, 0.35, 8, 16);
      const uArm = new THREE.Mesh(uArmGeo, mat);
      uArm.position.set(sign * 0.48, 1.06, 0);
      uArm.name = `upperArm${side}`;
      root.add(uArm);

      // Elbow ball
      const eBallGeo = new THREE.SphereGeometry(0.09, 16, 16);
      const eBall = new THREE.Mesh(eBallGeo, mat);
      eBall.position.set(sign * 0.48, 0.85, 0);
      root.add(eBall);

      // Forearm
      const fArmGeo = new THREE.CapsuleGeometry(0.07, 0.32, 8, 16);
      const fArm = new THREE.Mesh(fArmGeo, mat);
      fArm.position.set(sign * 0.48, 0.58, 0);
      fArm.name = `foreArm${side}`;
      root.add(fArm);

      // Hand (simple sphere)
      const handGeo = new THREE.SphereGeometry(0.09, 12, 12);
      const hand = new THREE.Mesh(handGeo, mat);
      hand.position.set(sign * 0.48, 0.38, 0);
      root.add(hand);
    });

    // === LEGS ===
    ['L', 'R'].forEach((side, i) => {
      const sign = i === 0 ? -1 : 1;

      // Hip socket ball
      const hBallGeo = new THREE.SphereGeometry(0.12, 16, 16);
      const hBall = new THREE.Mesh(hBallGeo, mat);
      hBall.position.set(sign * 0.22, 0.72, 0);
      root.add(hBall);

      // Thigh
      const thighGeo = new THREE.CapsuleGeometry(0.1, 0.38, 8, 16);
      const thigh = new THREE.Mesh(thighGeo, mat);
      thigh.position.set(sign * 0.22, 0.44, 0);
      thigh.name = `thigh${side}`;
      root.add(thigh);

      // Knee ball
      const kBallGeo = new THREE.SphereGeometry(0.1, 16, 16);
      const kBall = new THREE.Mesh(kBallGeo, mat);
      kBall.position.set(sign * 0.22, 0.22, 0);
      root.add(kBall);

      // Shin
      const shinGeo = new THREE.CapsuleGeometry(0.08, 0.35, 8, 16);
      const shin = new THREE.Mesh(shinGeo, mat);
      shin.position.set(sign * 0.22, -0.04, 0);
      shin.name = `shin${side}`;
      root.add(shin);

      // Foot
      const footGeo = new THREE.BoxGeometry(0.16, 0.1, 0.28);
      const foot = new THREE.Mesh(footGeo, mat);
      foot.position.set(sign * 0.22, -0.28, 0.04);
      foot.name = `foot${side}`;
      root.add(foot);
    });

    // === POLICE LIGHT (shoulder mounted) ===
    const lightGeo = new THREE.CylinderGeometry(0.05, 0.05, 0.08, 8);
    const lightMat = new THREE.MeshStandardMaterial({
      color: 0xff2200,
      emissive: 0xff2200,
      emissiveIntensity: 3.0,
    });
    const policeLight = new THREE.Mesh(lightGeo, lightMat);
    policeLight.position.set(0.45, 1.5, 0);
    policeLight.name = 'policeLight';
    root.add(policeLight);

    return root;
  }

  static _buildDog(root) {
    // The cute robo-dog: same glossy black material but small and round
    const mat = RobotBuilder._glossBlackMaterial();

    // Body — round and chubby
    const bodyGeo = new THREE.SphereGeometry(0.22, 16, 16);
    const body = new THREE.Mesh(bodyGeo, mat);
    body.scale.set(1.2, 0.9, 1.3);
    body.position.set(0, 0.28, 0);
    root.add(body);

    // Head — big round, cute
    const headGeo = new THREE.SphereGeometry(0.18, 16, 16);
    const head = new THREE.Mesh(headGeo, mat);
    head.position.set(0, 0.52, 0.2);
    root.add(head);

    // Eyes — big round optical sensors (emissive white circles)
    const eyeMat = new THREE.MeshStandardMaterial({
      color: 0xffffff,
      emissive: 0xaaddff,
      emissiveIntensity: 2.0,
    });
    [-0.07, 0.07].forEach(x => {
      const eyeGeo = new THREE.CircleGeometry(0.04, 12);
      const eye = new THREE.Mesh(eyeGeo, eyeMat);
      eye.position.set(x, 0.54, 0.37);
      root.add(eye);
    });

    // Ear antennae — floppy wire (CylinderGeometry, thin)
    [-0.1, 0.1].forEach((x, i) => {
      const earGeo = new THREE.CylinderGeometry(0.01, 0.01, 0.2, 6);
      const ear = new THREE.Mesh(earGeo, mat);
      ear.position.set(x, 0.7, 0.15);
      ear.rotation.z = x > 0 ? 0.3 : -0.3; // floppy lean
      ear.name = `ear${i}`;
      root.add(ear);

      // Antenna tip ball
      const tipGeo = new THREE.SphereGeometry(0.025, 8, 8);
      const tip = new THREE.Mesh(tipGeo, mat);
      tip.position.set(x + (x > 0 ? 0.06 : -0.06), 0.88, 0.15);
      root.add(tip);
    });

    // Tail — wire antenna that wags (TubeGeometry along a curve)
    const tailCurve = new THREE.CatmullRomCurve3([
      new THREE.Vector3(0, 0.28, -0.22),
      new THREE.Vector3(0, 0.38, -0.32),
      new THREE.Vector3(0.05, 0.52, -0.28),
    ]);
    const tailGeo = new THREE.TubeGeometry(tailCurve, 8, 0.01, 6, false);
    const tail = new THREE.Mesh(tailGeo, mat);
    tail.name = 'tail'; // will be animated (wag)
    root.add(tail);

    // Legs (4 stubby legs)
    [[-0.14, 0.14], [0.14, 0.14], [-0.14, -0.12], [0.14, -0.12]].forEach(([x, z], i) => {
      const legGeo = new THREE.CapsuleGeometry(0.04, 0.16, 6, 8);
      const leg = new THREE.Mesh(legGeo, mat);
      leg.position.set(x, 0.06, z);
      leg.name = `leg${i}`;
      root.add(leg);
    });

    return root;
  }

  static _buildHuman(root) {
    // The HUMAN PLAYER — contrasting with the dark robots
    // Worn survivor clothing: cream/off-white tones
    const skinMat = new THREE.MeshStandardMaterial({ color: 0xC68642, roughness: 0.8, metalness: 0.0 });
    const clothMat = new THREE.MeshStandardMaterial({ color: 0x8B7355, roughness: 0.9, metalness: 0.0 });
    const jacketMat = new THREE.MeshStandardMaterial({ color: 0x5C5248, roughness: 0.85, metalness: 0.0 });
    const bootMat = new THREE.MeshStandardMaterial({ color: 0x3D2B1F, roughness: 0.7, metalness: 0.1 });

    // Torso (jacket)
    const torsoGeo = new THREE.CapsuleGeometry(0.22, 0.42, 8, 16);
    const torso = new THREE.Mesh(torsoGeo, jacketMat);
    torso.position.set(0, 1.08, 0);
    root.add(torso);

    // Head (skin)
    const headGeo = new THREE.SphereGeometry(0.17, 16, 16);
    const head = new THREE.Mesh(headGeo, skinMat);
    head.position.set(0, 1.62, 0);
    head.name = 'head';
    root.add(head);

    // Hair (dark box on top of head)
    const hairMat = new THREE.MeshStandardMaterial({ color: 0x2C1810, roughness: 1.0 });
    const hairGeo = new THREE.SphereGeometry(0.175, 16, 16, 0, Math.PI * 2, 0, Math.PI * 0.5);
    const hair = new THREE.Mesh(hairGeo, hairMat);
    hair.position.set(0, 1.62, 0);
    root.add(hair);

    // Neck
    const neckGeo = new THREE.CylinderGeometry(0.07, 0.08, 0.12, 12);
    const neck = new THREE.Mesh(neckGeo, skinMat);
    neck.position.set(0, 1.46, 0);
    root.add(neck);

    // Hips (pants)
    const hipGeo = new THREE.CapsuleGeometry(0.19, 0.16, 8, 16);
    const hips = new THREE.Mesh(hipGeo, clothMat);
    hips.position.set(0, 0.8, 0);
    hips.rotation.z = Math.PI / 2;
    root.add(hips);

    // Arms
    ['L', 'R'].forEach((side, i) => {
      const sign = i === 0 ? -1 : 1;
      const uArmGeo = new THREE.CapsuleGeometry(0.07, 0.3, 8, 16);
      const uArm = new THREE.Mesh(uArmGeo, jacketMat);
      uArm.position.set(sign * 0.36, 1.02, 0);
      uArm.name = `upperArm${side}`;
      root.add(uArm);

      const fArmGeo = new THREE.CapsuleGeometry(0.055, 0.28, 8, 16);
      const fArm = new THREE.Mesh(fArmGeo, skinMat);
      fArm.position.set(sign * 0.38, 0.7, 0);
      fArm.name = `foreArm${side}`;
      root.add(fArm);
    });

    // Legs
    ['L', 'R'].forEach((side, i) => {
      const sign = i === 0 ? -1 : 1;
      const thighGeo = new THREE.CapsuleGeometry(0.09, 0.34, 8, 16);
      const thigh = new THREE.Mesh(thighGeo, clothMat);
      thigh.position.set(sign * 0.19, 0.47, 0);
      thigh.name = `thigh${side}`;
      root.add(thigh);

      const shinGeo = new THREE.CapsuleGeometry(0.075, 0.32, 8, 16);
      const shin = new THREE.Mesh(shinGeo, clothMat);
      shin.position.set(sign * 0.19, 0.06, 0);
      shin.name = `shin${side}`;
      root.add(shin);

      const footGeo = new THREE.BoxGeometry(0.13, 0.09, 0.26);
      const foot = new THREE.Mesh(footGeo, bootMat);
      foot.position.set(sign * 0.19, -0.17, 0.04);
      root.add(foot);
    });

    // Backpack
    const packGeo = new THREE.BoxGeometry(0.28, 0.32, 0.14);
    const packMat = new THREE.MeshStandardMaterial({ color: 0x4A3728, roughness: 0.9 });
    const pack = new THREE.Mesh(packGeo, packMat);
    pack.position.set(0, 1.05, -0.25);
    root.add(pack);

    return root;
  }
}
```

---

## 4. PROCEDURAL TEXTURE GENERATION — ZERO IMAGE FILES

```javascript
/**
 * TextureGenerator — creates all textures at runtime using Canvas 2D API.
 * No image files needed. All textures are generated in JavaScript.
 */
class TextureGenerator {

  /**
   * Generates a cracked concrete texture for ground/walls.
   * @param {number} size - texture size in pixels (256 or 512)
   * @returns {THREE.CanvasTexture}
   */
  static crackedConcrete(size = 256) {
    const canvas = document.createElement('canvas');
    canvas.width = canvas.height = size;
    const ctx = canvas.getContext('2d');

    // Base color — weathered grey
    ctx.fillStyle = '#8a8478';
    ctx.fillRect(0, 0, size, size);

    // Noise layer — random darker/lighter patches
    for (let i = 0; i < 2000; i++) {
      const x = Math.random() * size;
      const y = Math.random() * size;
      const r = Math.random() * 4 + 1;
      const lightness = 100 + Math.floor(Math.random() * 60 - 30);
      ctx.fillStyle = `rgb(${lightness},${lightness - 5},${lightness - 10})`;
      ctx.beginPath();
      ctx.arc(x, y, r, 0, Math.PI * 2);
      ctx.fill();
    }

    // Crack lines
    ctx.strokeStyle = '#5a5650';
    ctx.lineWidth = 1;
    for (let c = 0; c < 8; c++) {
      ctx.beginPath();
      let cx = Math.random() * size;
      let cy = Math.random() * size;
      ctx.moveTo(cx, cy);
      for (let s = 0; s < 6; s++) {
        cx += (Math.random() - 0.5) * 40;
        cy += (Math.random() - 0.5) * 40;
        ctx.lineTo(cx, cy);
      }
      ctx.stroke();
    }

    const texture = new THREE.CanvasTexture(canvas);
    texture.wrapS = texture.wrapT = THREE.RepeatWrapping;
    texture.repeat.set(4, 4);
    return texture;
  }

  /**
   * Generates a moss/vine texture for obstacle surfaces.
   * @param {number} size
   * @returns {THREE.CanvasTexture}
   */
  static mossVine(size = 256) {
    const canvas = document.createElement('canvas');
    canvas.width = canvas.height = size;
    const ctx = canvas.getContext('2d');

    // Base: dark green
    ctx.fillStyle = '#2d4a2d';
    ctx.fillRect(0, 0, size, size);

    // Moss patches — lighter green blobs
    for (let i = 0; i < 60; i++) {
      const x = Math.random() * size;
      const y = Math.random() * size;
      const r = Math.random() * 20 + 5;
      const g = new THREE.Color();
      g.setHSL(0.3 + Math.random() * 0.05, 0.6, 0.25 + Math.random() * 0.2);
      ctx.fillStyle = `#${g.getHexString()}`;
      ctx.beginPath();
      ctx.arc(x, y, r, 0, Math.PI * 2);
      ctx.fill();
    }

    // Vine lines — curved darker stripes
    ctx.strokeStyle = '#1a2e1a';
    ctx.lineWidth = 2;
    for (let v = 0; v < 5; v++) {
      ctx.beginPath();
      ctx.moveTo(Math.random() * size, 0);
      ctx.bezierCurveTo(
        Math.random() * size, size * 0.33,
        Math.random() * size, size * 0.66,
        Math.random() * size, size
      );
      ctx.stroke();
    }

    const texture = new THREE.CanvasTexture(canvas);
    texture.wrapS = texture.wrapT = THREE.RepeatWrapping;
    return texture;
  }

  /**
   * Generates a sky gradient texture for the background.
   * @param {string} timeOfDay - 'golden' | 'overcast' | 'dusk'
   * @returns {THREE.CanvasTexture}
   */
  static skyGradient(timeOfDay = 'golden') {
    const canvas = document.createElement('canvas');
    canvas.width = 2;
    canvas.height = 256;
    const ctx = canvas.getContext('2d');

    const gradients = {
      golden: [['#f7c560', '#e8935a', '#c0668a', '#7a4fa0', '#2d2060']],
      overcast: [['#8ca0b0', '#6a8090', '#506070', '#384858', '#202c38']],
      dusk: [['#ff7a3d', '#d94f6e', '#7a2e8a', '#2a1860', '#0a0820']],
    };

    const stops = gradients[timeOfDay][0];
    const grad = ctx.createLinearGradient(0, 0, 0, 256);
    stops.forEach((color, i) => grad.addColorStop(i / (stops.length - 1), color));
    ctx.fillStyle = grad;
    ctx.fillRect(0, 0, 2, 256);

    return new THREE.CanvasTexture(canvas);
  }

  /**
   * Creates a glowing food item texture.
   * @param {string} color - hex color string for the food item
   * @returns {THREE.CanvasTexture}
   */
  static foodGlow(color = '#ffdd44') {
    const canvas = document.createElement('canvas');
    canvas.width = canvas.height = 64;
    const ctx = canvas.getContext('2d');

    const grad = ctx.createRadialGradient(32, 32, 2, 32, 32, 30);
    grad.addColorStop(0, color);
    grad.addColorStop(0.4, color + 'aa');
    grad.addColorStop(1, color + '00');
    ctx.fillStyle = grad;
    ctx.fillRect(0, 0, 64, 64);

    return new THREE.CanvasTexture(canvas);
  }
}
```

---

## 5. PROCEDURAL AUDIO SYNTHESIS — ZERO AUDIO FILES

```javascript
/**
 * AudioSynth — generates ALL game sounds using Web Audio API.
 * Zero audio file downloads. Every sound created from oscillators and noise.
 *
 * How it works:
 * - Footsteps: white noise bursts filtered to match surface (concrete, grass, gravel)
 * - Music: layered oscillators with evolving filter sweeps
 * - UI sounds: short sine/triangle tones
 * - Collect sound: quick ascending pitch sweep
 * - Crash sound: noise burst with falling pitch
 * - Dog barks: short frequency-modulated tones
 * - Cop alarm: alternating two-tone siren pattern
 */
class AudioSynth {
  constructor() {
    this.ctx = new (window.AudioContext || window.webkitAudioContext)();
    this.masterGain = this.ctx.createGain();
    this.masterGain.gain.value = 0.7;
    this.masterGain.connect(this.ctx.destination);

    this.musicGain = this.ctx.createGain();
    this.musicGain.gain.value = 0.4;
    this.musicGain.connect(this.masterGain);

    this.sfxGain = this.ctx.createGain();
    this.sfxGain.gain.value = 1.0;
    this.sfxGain.connect(this.masterGain);

    this._musicNodes = [];
    this._currentMusicIntensity = 0; // 0=calm, 1=chase
  }

  /** Resumes audio context after user gesture (required by browsers) */
  resume() {
    if (this.ctx.state === 'suspended') this.ctx.resume();
  }

  /**
   * Plays a footstep sound appropriate for the surface type.
   * @param {string} surface - 'concrete' | 'grass' | 'gravel' | 'metal'
   */
  footstep(surface = 'concrete') {
    const now = this.ctx.currentTime;
    const bufferSize = this.ctx.sampleRate * 0.08;
    const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
    const data = buffer.getChannelData(0);

    // White noise burst
    for (let i = 0; i < bufferSize; i++) {
      data[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / bufferSize, 3);
    }

    const source = this.ctx.createBufferSource();
    source.buffer = buffer;

    // Filter tuned per surface
    const filter = this.ctx.createBiquadFilter();
    const configs = {
      concrete: { type: 'bandpass', freq: 800, Q: 0.8 },
      grass:    { type: 'lowpass',  freq: 300, Q: 1.2 },
      gravel:   { type: 'highpass', freq: 600, Q: 0.5 },
      metal:    { type: 'bandpass', freq: 1800, Q: 2.0 },
    };
    const c = configs[surface] || configs.concrete;
    filter.type = c.type;
    filter.frequency.value = c.freq;
    filter.Q.value = c.Q;

    const gain = this.ctx.createGain();
    gain.gain.setValueAtTime(0.3, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.08);

    source.connect(filter);
    filter.connect(gain);
    gain.connect(this.sfxGain);
    source.start(now);
    source.stop(now + 0.1);
  }

  /**
   * Plays food collection sound — ascending musical ping.
   * @param {boolean} isSpecial - special item uses longer, more musical tone
   */
  collectFood(isSpecial = false) {
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    const gain = this.ctx.createGain();

    osc.type = 'sine';
    osc.frequency.setValueAtTime(isSpecial ? 440 : 660, now);
    osc.frequency.exponentialRampToValueAtTime(isSpecial ? 1320 : 880, now + (isSpecial ? 0.4 : 0.12));

    gain.gain.setValueAtTime(isSpecial ? 0.5 : 0.25, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + (isSpecial ? 0.5 : 0.15));

    osc.connect(gain);
    gain.connect(this.sfxGain);
    osc.start(now);
    osc.stop(now + (isSpecial ? 0.5 : 0.2));

    if (isSpecial) {
      // Add harmony note
      const osc2 = this.ctx.createOscillator();
      osc2.type = 'triangle';
      osc2.frequency.setValueAtTime(554, now);
      osc2.frequency.exponentialRampToValueAtTime(1108, now + 0.4);
      const g2 = this.ctx.createGain();
      g2.gain.setValueAtTime(0.2, now);
      g2.gain.exponentialRampToValueAtTime(0.001, now + 0.5);
      osc2.connect(g2);
      g2.connect(this.sfxGain);
      osc2.start(now);
      osc2.stop(now + 0.5);
    }
  }

  /**
   * Plays crash/stumble sound.
   * @param {boolean} isFull - full crash vs partial stumble
   */
  crash(isFull = true) {
    const now = this.ctx.currentTime;
    const bufferSize = this.ctx.sampleRate * (isFull ? 0.6 : 0.2);
    const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
    const data = buffer.getChannelData(0);
    for (let i = 0; i < bufferSize; i++) {
      data[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / bufferSize, isFull ? 1.5 : 2.5);
    }

    const source = this.ctx.createBufferSource();
    source.buffer = buffer;
    const filter = this.ctx.createBiquadFilter();
    filter.type = 'lowpass';
    filter.frequency.setValueAtTime(isFull ? 400 : 800, now);
    filter.frequency.exponentialRampToValueAtTime(50, now + (isFull ? 0.6 : 0.2));

    const gain = this.ctx.createGain();
    gain.gain.value = isFull ? 0.8 : 0.4;

    source.connect(filter);
    filter.connect(gain);
    gain.connect(this.sfxGain);
    source.start(now);
  }

  /**
   * Plays robo-dog bark — short frequency-modulated electronic tone.
   */
  dogBark() {
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    const gain = this.ctx.createGain();

    osc.type = 'sawtooth';
    osc.frequency.setValueAtTime(380, now);
    osc.frequency.setValueAtTime(520, now + 0.04);
    osc.frequency.setValueAtTime(310, now + 0.08);
    osc.frequency.exponentialRampToValueAtTime(80, now + 0.18);

    gain.gain.setValueAtTime(0.3, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.2);

    osc.connect(gain);
    gain.connect(this.sfxGain);
    osc.start(now);
    osc.stop(now + 0.22);
  }

  /**
   * Plays robo-dog happy beep — a cute two-note chirp.
   */
  dogBeep() {
    const now = this.ctx.currentTime;
    [880, 1320].forEach((freq, i) => {
      const osc = this.ctx.createOscillator();
      const gain = this.ctx.createGain();
      osc.type = 'sine';
      osc.frequency.value = freq;
      gain.gain.setValueAtTime(0.15, now + i * 0.1);
      gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.1 + 0.08);
      osc.connect(gain);
      gain.connect(this.sfxGain);
      osc.start(now + i * 0.1);
      osc.stop(now + i * 0.1 + 0.1);
    });
  }

  /**
   * Plays cop alert sound — garbled two-tone siren.
   */
  copAlert() {
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    const lfo = this.ctx.createOscillator();
    const lfoGain = this.ctx.createGain();
    const gain = this.ctx.createGain();

    lfo.frequency.value = 3; // siren warble speed
    lfoGain.gain.value = 120; // warble depth (Hz)
    osc.type = 'sawtooth';
    osc.frequency.value = 440;
    gain.gain.setValueAtTime(0.35, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 1.0);

    lfo.connect(lfoGain);
    lfoGain.connect(osc.frequency);
    osc.connect(gain);
    gain.connect(this.sfxGain);
    lfo.start(now);
    osc.start(now);
    osc.stop(now + 1.0);
    lfo.stop(now + 1.0);
  }

  /**
   * Starts the ambient background music.
   * Layered sine oscillators create a slowly evolving ambient drone.
   * @param {number} intensity - 0 = calm exploration, 1 = full chase
   */
  startMusic(intensity = 0) {
    this.stopMusic();
    const now = this.ctx.currentTime;

    // Root drone — low, slow
    const notes = intensity === 0
      ? [55, 82.4, 110, 164.8]    // A1, E2, A2, E3 — calm, open
      : [58.3, 87.3, 116.5, 174.6]; // Bb1, F2, Bb2, F3 — tense

    notes.forEach((freq, i) => {
      const osc = this.ctx.createOscillator();
      const gain = this.ctx.createGain();
      const filter = this.ctx.createBiquadFilter();

      osc.type = ['sine', 'triangle', 'sine', 'triangle'][i];
      osc.frequency.value = freq;

      // Slow LFO vibrato
      const lfo = this.ctx.createOscillator();
      const lfoG = this.ctx.createGain();
      lfo.frequency.value = 0.2 + i * 0.07;
      lfoG.gain.value = 0.5;
      lfo.connect(lfoG);
      lfoG.connect(osc.frequency);
      lfo.start(now);

      filter.type = 'lowpass';
      filter.frequency.value = 800 + i * 200;

      gain.gain.setValueAtTime(0, now);
      gain.gain.linearRampToValueAtTime([0.15, 0.1, 0.08, 0.05][i], now + 3);

      osc.connect(filter);
      filter.connect(gain);
      gain.connect(this.musicGain);
      osc.start(now);

      this._musicNodes.push(osc, lfo);
    });

    this._currentMusicIntensity = intensity;
  }

  /**
   * Crossfades music to new intensity level.
   * @param {number} newIntensity - 0 to 1
   * @param {number} duration - crossfade duration in seconds
   */
  setMusicIntensity(newIntensity, duration = 2.0) {
    if (Math.abs(newIntensity - this._currentMusicIntensity) > 0.1) {
      this.startMusic(newIntensity > 0.5 ? 1 : 0);
    }
  }

  stopMusic() {
    const now = this.ctx.currentTime;
    this._musicNodes.forEach(n => {
      try { n.stop(now + 0.5); } catch (e) {}
    });
    this._musicNodes = [];
  }

  /**
   * Plays a UI click sound.
   */
  uiClick() {
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    const gain = this.ctx.createGain();
    osc.type = 'sine';
    osc.frequency.value = 800;
    gain.gain.setValueAtTime(0.1, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.06);
    osc.connect(gain);
    gain.connect(this.sfxGain);
    osc.start(now);
    osc.stop(now + 0.08);
  }
}
```

---

## 6. RIGGING & ANIMATION — PURE JAVASCRIPT

```javascript
/**
 * AnimationSystem — handles ALL character animation without any external animation files.
 * Characters are rigged procedurally: joints are THREE.Group objects.
 * Animation keyframes are pure JavaScript math (sin, cos, lerp).
 *
 * RIGGING CONCEPT:
 * Each character is a hierarchy of THREE.Group "bones".
 * Moving a bone moves all its children — this is the rig.
 * Animation = updating bone rotations each frame using trigonometry.
 *
 * BONE HIERARCHY (how it works with RobotBuilder's primitives):
 * The meshes in RobotBuilder.build() are flat (all children of root).
 * AnimationSystem wraps them in a proper hierarchy like this:
 *
 *   root
 *   └── hipBone (Group at hip height)
 *       ├── spineBone (Group, child of hip)
 *       │   ├── chestMesh (Mesh parented to spine)
 *       │   ├── shoulderBoneL (Group)
 *       │   │   ├── upperArmMesh
 *       │   │   └── elbowBone
 *       │   │       └── foreArmMesh
 *       │   └── shoulderBoneR (mirror)
 *       │   └── headBone (Group)
 *       │       └── headMesh
 *       ├── legBoneL (Group at left hip socket)
 *       │   ├── thighMesh
 *       │   └── kneeBone
 *       │       ├── shinMesh
 *       │       └── ankleBone
 *       │           └── footMesh
 *       └── legBoneR (mirror)
 */
class AnimationSystem {
  /**
   * @param {THREE.Object3D} characterRoot - the root group from RobotBuilder
   * @param {string} variant - 'cop' | 'dog' | 'player'
   */
  constructor(characterRoot, variant) {
    this.root = characterRoot;
    this.variant = variant;
    this.currentAnim = 'idle';
    this.animTime = 0;
    this._buildRig();
  }

  /**
   * Builds the bone hierarchy by naming conventions.
   * Finds meshes by name and creates parent Group bones.
   */
  _buildRig() {
    this.bones = {};

    // Helper: find mesh by name in root
    const find = (name) => this.root.getObjectByName(name);

    // Create bone groups and re-parent meshes
    const addBone = (name, x, y, z) => {
      const bone = new THREE.Group();
      bone.name = `bone_${name}`;
      bone.position.set(x, y, z);
      this.bones[name] = bone;
      return bone;
    };

    if (this.variant === 'player' || this.variant === 'cop') {
      // Store direct references to limb meshes for rotation
      this.bones.upperArmL = find('upperArmL');
      this.bones.upperArmR = find('upperArmR');
      this.bones.foreArmL  = find('foreArmL');
      this.bones.foreArmR  = find('foreArmR');
      this.bones.thighL    = find('thighL');
      this.bones.thighR    = find('thighR');
      this.bones.shinL     = find('shinL');
      this.bones.shinR     = find('shinR');
      this.bones.head      = find('head');
      this.bones.chest     = find('chest');
    }

    if (this.variant === 'dog') {
      this.bones.leg0 = find('leg0');
      this.bones.leg1 = find('leg1');
      this.bones.leg2 = find('leg2');
      this.bones.leg3 = find('leg3');
      this.bones.tail = find('tail');
      this.bones.head = find('head');
    }
  }

  /**
   * Updates animation each frame.
   * @param {number} delta - time since last frame in seconds
   * @param {string} animName - 'run' | 'idle' | 'jump' | 'slide' | 'stumble' | 'fall'
   * @param {number} speed - player's current speed (affects run cycle rate)
   */
  update(delta, animName, speed = 10) {
    this.animTime += delta * (speed / 8); // speed affects animation rate
    const t = this.animTime;

    if (this.variant === 'dog') {
      this._updateDog(t, animName);
    } else {
      this._updateBiped(t, animName, speed);
    }
  }

  _updateBiped(t, animName, speed) {
    if (!this.bones.thighL) return;
    const b = this.bones;

    if (animName === 'run') {
      // Running cycle — classic pendulum limb swing
      const stride = Math.sin(t * 2.8);     // leg cycle
      const halfStride = Math.sin(t * 2.8 + Math.PI); // opposite leg
      const armSwing = Math.sin(t * 2.8) * 0.6; // arms counter-swing

      // Legs: thigh drives forward, shin naturally trails behind
      b.thighL.rotation.x = stride * 0.7;
      b.thighR.rotation.x = halfStride * 0.7;
      b.shinL.rotation.x  = Math.max(0, -stride) * 0.9 + 0.15; // shin trails
      b.shinR.rotation.x  = Math.max(0, -halfStride) * 0.9 + 0.15;

      // Arms: counter to legs (left arm forward when right leg forward)
      b.upperArmL.rotation.x = -armSwing;
      b.upperArmR.rotation.x =  armSwing;
      b.foreArmL.rotation.x  = 0.4 + Math.max(0, armSwing) * 0.3;
      b.foreArmR.rotation.x  = 0.4 + Math.max(0, -armSwing) * 0.3;

      // Body bob (slight vertical bounce on each stride)
      if (b.chest) b.chest.position.y = 1.08 + Math.abs(Math.sin(t * 5.6)) * 0.03;

      // Head stays mostly level
      if (b.head) b.head.rotation.x = -0.05;

    } else if (animName === 'idle') {
      // Breathing idle — gentle sin wave
      const breathe = Math.sin(t * 1.2) * 0.02;
      if (b.chest) b.chest.position.y = 1.08 + breathe;
      if (b.head) b.head.rotation.y = Math.sin(t * 0.3) * 0.1; // slight head turn

      // Legs slightly apart
      b.thighL.rotation.x = 0;
      b.thighR.rotation.x = 0;
      b.shinL.rotation.x  = 0.05;
      b.shinR.rotation.x  = 0.05;
      b.upperArmL.rotation.x = -0.1;
      b.upperArmR.rotation.x = -0.1;

    } else if (animName === 'jump') {
      // Jump pose: legs tuck up
      b.thighL.rotation.x = -0.6;
      b.thighR.rotation.x = -0.6;
      b.shinL.rotation.x  = -0.8;
      b.shinR.rotation.x  = -0.8;
      b.upperArmL.rotation.x = -0.8;
      b.upperArmR.rotation.x = -0.8;

    } else if (animName === 'slide') {
      // Slide: lean forward, legs extended back
      if (b.chest) b.chest.rotation.x = 0.7;
      b.thighL.rotation.x = 0.5;
      b.thighR.rotation.x = 0.5;
      b.shinL.rotation.x  = 0.3;
      b.shinR.rotation.x  = 0.3;

    } else if (animName === 'stumble') {
      // Stumble: lurch to one side then recover
      const stumbleT = Math.min(1, t * 3);
      const recover = stumbleT < 0.5 ? stumbleT * 2 : 2 - stumbleT * 2;
      if (b.chest) b.chest.rotation.z = recover * 0.3;
      if (b.head) b.head.rotation.z = recover * 0.2;
    }
  }

  _updateDog(t, animName) {
    const b = this.bones;
    if (!b.leg0) return;

    if (animName === 'run' || animName === 'surge') {
      const speed = animName === 'surge' ? 4.0 : 3.0;
      // Gallop: diagonal pairs
      b.leg0.rotation.x = Math.sin(t * speed) * 0.6;
      b.leg3.rotation.x = Math.sin(t * speed) * 0.6;       // diagonal pair
      b.leg1.rotation.x = Math.sin(t * speed + Math.PI) * 0.6;
      b.leg2.rotation.x = Math.sin(t * speed + Math.PI) * 0.6;

    } else if (animName === 'idle') {
      // Tail wag + head bob
      if (b.tail) b.tail.rotation.z = Math.sin(t * 5) * 0.4; // wag!
      if (b.head) {
        b.head.rotation.y = Math.sin(t * 2) * 0.15;
        b.head.position.y = 0.52 + Math.sin(t * 3) * 0.01; // slight hop
      }
    }
  }
}
```

---

## 7. LIGHTING — THE CINEMATIC LOOK FROM REFERENCE IMAGES

```javascript
/**
 * LightingSystem — recreates the dramatic lighting from the reference images:
 * - Deep black background
 * - Strong backlight (white spotlight from above-behind)
 * - Soft ambient fill
 * - Colored rim lights (optional: police red/blue on cop)
 */
class LightingSystem {
  /**
   * Sets up scene lighting to match the reference image aesthetic.
   * @param {THREE.Scene} scene
   */
  static setupCinematic(scene) {
    // 1. AMBIENT LIGHT — very low, preserves deep shadows
    const ambient = new THREE.AmbientLight(0x111122, 0.3);
    scene.add(ambient);

    // 2. KEY LIGHT — main directional (from top-front)
    const keyLight = new THREE.DirectionalLight(0xfff5e0, 1.4); // warm white
    keyLight.position.set(5, 12, 8);
    keyLight.castShadow = true;
    scene.add(keyLight);

    // 3. BACKLIGHT — dramatic halo effect (matches reference images exactly)
    const backLight = new THREE.SpotLight(0xffffff, 3.0);
    backLight.position.set(0, 8, -6);  // above and behind player
    backLight.angle = Math.PI / 6;      // tight cone
    backLight.penumbra = 0.4;           // soft edge
    backLight.decay = 1.5;
    backLight.castShadow = false;
    scene.add(backLight);

    // 4. RIM LIGHT — subtle cool fill from opposite side
    const rimLight = new THREE.DirectionalLight(0x4488ff, 0.4);
    rimLight.position.set(-6, 4, 3);
    scene.add(rimLight);

    // 5. GROUND BOUNCE — very subtle warm light from below
    const bounceLight = new THREE.HemisphereLight(0x2a3a20, 0x1a1208, 0.2);
    scene.add(bounceLight);

    return { ambient, keyLight, backLight, rimLight, bounceLight };
  }

  /**
   * Creates the police red-blue alternating lights on the robo-cop.
   * @param {THREE.Scene} scene
   * @param {THREE.Object3D} copRoot
   * @returns {{ redLight: THREE.PointLight, blueLight: THREE.PointLight }}
   */
  static attachPoliceLight(scene, copRoot) {
    const redLight = new THREE.PointLight(0xff2200, 2.0, 8);
    const blueLight = new THREE.PointLight(0x0044ff, 2.0, 8);

    const lightMount = copRoot.getObjectByName('policeLight');
    if (lightMount) {
      lightMount.add(redLight);
      lightMount.add(blueLight);
      blueLight.intensity = 0; // start with red
    }

    return { redLight, blueLight };
  }

  /**
   * Updates alternating police light — call each frame.
   * @param {{ redLight, blueLight }} lights
   * @param {number} time - current game time
   */
  static updatePoliceLight(lights, time) {
    const flash = Math.sin(time * 8) > 0;
    lights.redLight.intensity  =  flash ? 2.5 : 0;
    lights.blueLight.intensity = !flash ? 2.5 : 0;
  }
}
```

---

## 8. WORLD GENERATION — FULL SYSTEM

```javascript
/**
 * WorldGenerator — procedurally builds the endless track.
 *
 * CHUNK CONCEPT:
 * The world is a series of "chunks" — segments of track that are:
 * 1. Generated ahead of the player
 * 2. Recycled when they pass behind the player
 * 3. Never deleted (object pooling — zero GC pressure)
 *
 * Each chunk contains:
 * - Ground geometry (cracked concrete tile)
 * - Left wall + right wall
 * - 1-4 obstacles (vine-covered barriers, pillars, etc.)
 * - 3-20 food collectables in patterns
 * - Decorative elements (vine tufts, grass patches)
 *
 * LANE SYSTEM:
 * Lanes are numbered from left to right: 0, 1, 2... (laneCount-1)
 * Lane position X = (laneIndex - (laneCount-1)/2) * LANE_WIDTH
 * This keeps track centered at x=0.
 *
 * DYNAMIC LANES:
 * laneCount changes between chunks: 2, 3, 4, or 5.
 * The transition zone at chunk boundaries widens/narrows the walls.
 */
class WorldGenerator {
  constructor(scene) {
    this.scene = scene;
    this.CHUNK_LENGTH = 40;
    this.LANE_WIDTH = 3.5;
    this.POOL_SIZE = 8;
    this.chunks = [];
    this.pool = [];
    this.nextChunkZ = 0;
    this.currentZ = 0;
    this._buildPool();
    // Pre-spawn 5 chunks
    for (let i = 0; i < 5; i++) this._spawnNextChunk();
  }

  /** Pre-builds chunk objects — no per-frame allocation */
  _buildPool() {
    for (let i = 0; i < this.POOL_SIZE; i++) {
      const chunk = this._createChunkObject();
      chunk.group.visible = false;
      this.scene.add(chunk.group);
      this.pool.push(chunk);
    }
  }

  _createChunkObject() {
    return {
      group: new THREE.Group(),
      ground: null,
      walls: [],
      obstacles: [],
      collectables: [],
      laneCount: 3,
      startZ: 0,
      inUse: false,
    };
  }

  /**
   * Called every frame with current player Z position.
   * Spawns new chunks ahead, recycles old ones behind.
   * @param {number} playerZ
   */
  update(playerZ) {
    this.currentZ = playerZ;

    // Spawn if player is getting close to the end
    while (this.nextChunkZ < playerZ + 120) {
      this._spawnNextChunk();
    }

    // Recycle chunks that are behind the player
    this.chunks = this.chunks.filter(chunk => {
      if (chunk.startZ + this.CHUNK_LENGTH < playerZ - 20) {
        this._recycleChunk(chunk);
        return false;
      }
      return true;
    });
  }

  _spawnNextChunk() {
    const chunk = this.pool.find(c => !c.inUse);
    if (!chunk) return; // pool exhausted (shouldn't happen)

    chunk.inUse = true;
    chunk.startZ = this.nextChunkZ;
    chunk.laneCount = this._pickLaneCount();

    this._buildChunkGeometry(chunk);
    this._placeObstacles(chunk);
    this._placeCollectables(chunk);
    this._addDecorations(chunk);

    chunk.group.visible = true;
    chunk.group.position.z = -this.nextChunkZ;

    this.chunks.push(chunk);
    this.nextChunkZ += this.CHUNK_LENGTH;
  }

  _pickLaneCount() {
    const last = this.chunks.length > 0
      ? this.chunks[this.chunks.length - 1].laneCount : 3;
    const options = [2, 2, 3, 3, 3, 4, 4, 5];
    // Avoid repeating same count 3 times
    return options[Math.floor(Math.random() * options.length)];
  }

  _buildChunkGeometry(chunk) {
    // Clear existing geometry from group
    while (chunk.group.children.length > 0) {
      chunk.group.remove(chunk.group.children[0]);
    }
    chunk.obstacles = [];
    chunk.collectables = [];

    const totalWidth = chunk.laneCount * this.LANE_WIDTH;
    const halfW = totalWidth / 2;

    // === GROUND ===
    const groundGeo = new THREE.BoxGeometry(totalWidth, 0.2, this.CHUNK_LENGTH);
    const groundMat = new THREE.MeshStandardMaterial({
      color: 0x6a6458,
      map: TextureGenerator.crackedConcrete(256),
      roughness: 0.9,
      metalness: 0.0,
    });
    const ground = new THREE.Mesh(groundGeo, groundMat);
    ground.receiveShadow = true;
    ground.position.set(0, -0.1, 0);
    chunk.group.add(ground);

    // === WALLS ===
    const wallMat = new THREE.MeshStandardMaterial({
      color: 0x4a5040,
      map: TextureGenerator.mossVine(256),
      roughness: 0.95,
    });
    const wallGeo = new THREE.BoxGeometry(0.4, 4, this.CHUNK_LENGTH);
    [-halfW - 0.2, halfW + 0.2].forEach(x => {
      const wall = new THREE.Mesh(wallGeo, wallMat);
      wall.position.set(x, 2, 0);
      chunk.group.add(wall);
    });

    // === RAIL LINES (visual only — two thin strips) ===
    const railMat = new THREE.MeshStandardMaterial({ color: 0x5a4a3a, roughness: 0.6, metalness: 0.3 });
    const railGeo = new THREE.BoxGeometry(0.1, 0.05, this.CHUNK_LENGTH);
    [-halfW * 0.5, halfW * 0.5].forEach(x => {
      const rail = new THREE.Mesh(railGeo, railMat);
      rail.position.set(x, 0, 0);
      chunk.group.add(rail);
    });
  }

  _placeObstacles(chunk) {
    const types = [
      'vineBarrier', 'fallenPillar', 'abandonedCar',
      'collapsedAwning', 'rootMound', 'hangingVines'
    ];

    // Place 2-5 obstacles per chunk
    const count = 2 + Math.floor(Math.random() * 4);
    const usedLanes = new Set();
    const usedZones = new Set();

    for (let i = 0; i < count; i++) {
      const type = types[Math.floor(Math.random() * types.length)];
      const lane = Math.floor(Math.random() * chunk.laneCount);
      const zoneIndex = Math.floor(Math.random() * 4); // 4 zones along chunk

      // Don't block all lanes in same zone
      const zoneKey = `${zoneIndex}_${lane}`;
      if (usedZones.has(zoneKey)) continue;
      usedZones.add(zoneKey);

      const z = -5 - zoneIndex * 8 + (Math.random() - 0.5) * 3;
      const x = this._laneToX(lane, chunk.laneCount);
      const obstacle = ObstacleBuilder.build(type, x, z);
      chunk.group.add(obstacle.mesh);
      chunk.obstacles.push(obstacle);
    }
  }

  _placeCollectables(chunk) {
    // Place food items in arcs and lines (like Subway Surfers coins)
    const patterns = ['line', 'arc', 'zigzag', 'column'];
    const pattern = patterns[Math.floor(Math.random() * patterns.length)];
    const lane = Math.floor(Math.random() * chunk.laneCount);
    const startZ = -8;

    if (pattern === 'line') {
      // 6 food items in a straight line down one lane
      for (let i = 0; i < 6; i++) {
        const x = this._laneToX(lane, chunk.laneCount);
        const z = startZ - i * 4;
        const food = CollectableBuilder.buildFood(x, 0.5, z);
        chunk.group.add(food.mesh);
        chunk.collectables.push(food);
      }
    } else if (pattern === 'arc') {
      // Arc across 3 adjacent lanes
      for (let i = 0; i < 5; i++) {
        const offset = i - 2;
        const arcLane = Math.min(chunk.laneCount - 1, Math.max(0, lane + (i < 3 ? i : 4 - i)));
        const x = this._laneToX(arcLane, chunk.laneCount);
        const y = 0.5 + Math.sin(i / 4 * Math.PI) * 1.2; // arc height
        const z = startZ - i * 3.5;
        const food = CollectableBuilder.buildFood(x, y, z);
        chunk.group.add(food.mesh);
        chunk.collectables.push(food);
      }
    } else if (pattern === 'zigzag') {
      for (let i = 0; i < 8; i++) {
        const zigLane = (i % 2 === 0) ? lane : Math.min(chunk.laneCount - 1, lane + 1);
        const x = this._laneToX(zigLane, chunk.laneCount);
        const z = startZ - i * 3;
        const food = CollectableBuilder.buildFood(x, 0.5, z);
        chunk.group.add(food.mesh);
        chunk.collectables.push(food);
      }
    }

    // Chance of special item
    if (Math.random() < 0.12) {
      const specials = ['stamina', 'boots', 'pogo', 'adrenaline', 'shield'];
      const type = specials[Math.floor(Math.random() * specials.length)];
      const x = this._laneToX(Math.floor(chunk.laneCount / 2), chunk.laneCount);
      const special = CollectableBuilder.buildSpecial(type, x, 0.6, -20);
      chunk.group.add(special.mesh);
      chunk.collectables.push(special);
    }
  }

  _addDecorations(chunk) {
    // Vine tufts along walls — purely visual, no collision
    const vineCount = 4 + Math.floor(Math.random() * 6);
    const halfW = (chunk.laneCount * this.LANE_WIDTH) / 2;

    for (let i = 0; i < vineCount; i++) {
      const side = Math.random() > 0.5 ? 1 : -1;
      const x = side * (halfW + 0.5);
      const z = -Math.random() * this.CHUNK_LENGTH;
      const y = Math.random() * 3;
      const scale = 0.3 + Math.random() * 0.7;

      // Vine tuft = cluster of thin BoxGeometry strips
      const group = new THREE.Group();
      for (let v = 0; v < 4; v++) {
        const vineGeo = new THREE.BoxGeometry(0.04, 0.4 + Math.random() * 0.6, 0.04);
        const vineMat = new THREE.MeshStandardMaterial({
          color: new THREE.Color().setHSL(0.28 + Math.random() * 0.06, 0.6, 0.2 + Math.random() * 0.15),
          roughness: 1.0,
        });
        const vine = new THREE.Mesh(vineGeo, vineMat);
        vine.position.set((Math.random() - 0.5) * 0.2, 0, (Math.random() - 0.5) * 0.2);
        vine.rotation.z = (Math.random() - 0.5) * 0.4;
        group.add(vine);
      }
      group.position.set(x, y, z);
      group.scale.setScalar(scale);
      chunk.group.add(group);
    }
  }

  /** Convert lane index to world X position */
  _laneToX(laneIndex, laneCount) {
    const totalWidth = laneCount * this.LANE_WIDTH;
    const leftEdge = -totalWidth / 2 + this.LANE_WIDTH / 2;
    return leftEdge + laneIndex * this.LANE_WIDTH;
  }

  _recycleChunk(chunk) {
    chunk.group.visible = false;
    chunk.inUse = false;
    chunk.obstacles = [];
    chunk.collectables = [];
  }
}
```

---

## 9. COLLISION SYSTEM — AABB WITH PARTIAL HIT

```javascript
/**
 * CollisionSystem — axis-aligned bounding box (AABB) collision.
 *
 * FULL HIT: player's core hitbox overlaps obstacle core hitbox → CRASH
 * PARTIAL HIT: player's outer zone (1.3× wider) overlaps obstacle → SLOW + stumble
 *
 * The hitbox is NOT the visual mesh — it's a smaller invisible box.
 * This feels fair: near-misses are rewarded, grazes are penalized softly.
 *
 * FOOD COLLECTION: even simpler — sphere overlap check.
 * Food items have a generous pickup radius (0.8 units) for satisfying collection.
 */
class CollisionSystem {
  constructor() {
    // Player hitbox dimensions (standing)
    this.PLAYER_CORE   = { w: 0.5, h: 1.7, d: 0.4 };
    this.PLAYER_OUTER  = { w: 0.9, h: 1.7, d: 0.4 }; // wider = partial zone
    this.PLAYER_SLIDE  = { w: 0.5, h: 0.7, d: 0.4 }; // shorter when sliding
    this.FOOD_RADIUS   = 0.8; // generous collection radius
  }

  /**
   * Checks player against all obstacles in the current chunk.
   * @param {Object} playerState - { x, y, z, isSliding, isJumping, jumpY }
   * @param {Array} obstacles - array of { mesh, hitbox: {w,h,d}, type }
   * @returns {'none'|'partial'|'full'} collision result
   */
  checkObstacles(playerState, obstacles) {
    const { x: px, z: pz, isSliding, isJumping, jumpY = 0 } = playerState;
    const py = jumpY; // player Y is 0 on ground, positive while jumping

    const playerBox = isSliding ? this.PLAYER_SLIDE : this.PLAYER_CORE;
    const outerBox  = isSliding ? this.PLAYER_SLIDE : this.PLAYER_OUTER;

    for (const obs of obstacles) {
      if (!obs.active) continue;
      const { x: ox, y: oy, z: oz } = obs.position;
      const { w: ow, h: oh, d: od } = obs.hitbox;

      // Skip if obstacle is behind player
      if (oz > pz + 2) continue;
      // Skip if obstacle is too far ahead
      if (oz < pz - 3) continue;

      // Jump clearance: if player is high enough, obstacle is below
      const playerTop = py + playerBox.h;
      const obstacleTop = oy + oh;
      if (py > obstacleTop + 0.1) continue; // cleared overhead

      // Hanging obstacle (like vines): only check if player is NOT sliding
      if (obs.type === 'hangingVines' && isSliding) continue;

      // FULL HIT check (inner box)
      if (this._aabb(px, py, pz, playerBox, ox, oy, oz, { w: ow, h: oh, d: od })) {
        return 'full';
      }

      // PARTIAL HIT check (outer box)
      if (this._aabb(px, py, pz, outerBox, ox, oy, oz, { w: ow * 1.1, h: oh, d: od })) {
        return 'partial';
      }
    }

    return 'none';
  }

  /**
   * Checks food/special item collection.
   * @param {Object} playerState - { x, y, z, jumpY }
   * @param {Array} collectables - array of { mesh, position, type, collected }
   * @returns {Array} - list of newly collected items
   */
  checkCollectables(playerState, collectables) {
    const { x: px, z: pz, jumpY = 0 } = playerState;
    const py = jumpY;
    const collected = [];

    for (const item of collectables) {
      if (item.collected) continue;
      const { x: ix, y: iy, z: iz } = item.position;

      const dx = px - ix, dy = (py + 0.85) - iy, dz = pz - iz;
      const dist = Math.sqrt(dx*dx + dy*dy + dz*dz);

      if (dist < this.FOOD_RADIUS) {
        item.collected = true;
        collected.push(item);
      }
    }

    return collected;
  }

  /** Standard AABB check between two centered boxes */
  _aabb(ax, ay, az, aSize, bx, by, bz, bSize) {
    return (
      Math.abs(ax - bx) < (aSize.w / 2 + bSize.w / 2) &&
      Math.abs(ay - by) < (aSize.h / 2 + bSize.h / 2) &&
      Math.abs(az - bz) < (aSize.d / 2 + bSize.d / 2)
    );
  }
}
```

---

## 10. HUD & UI — PURE HTML/CSS, ZERO FRAMEWORK

```javascript
/**
 * HUD — the in-game heads-up display.
 * Pure HTML elements overlaid on top of the THREE.js canvas.
 * Styled with inline CSS. No frameworks, no external stylesheets.
 * Animated with GSAP (loaded from CDN).
 *
 * LAYOUT:
 *   TOP-LEFT:    Food icon + food count (large number, counts up)
 *   TOP-CENTER:  Survival timer (MM:SS format)
 *   TOP-RIGHT:   Distance meter (X.X km)
 *   BOTTOM-CENTER: Stamina bar (horizontal, color-shifting)
 *   RIGHT SIDE:  Active special item indicator + countdown bar
 *   SCREEN EDGE: Red vignette on partial hit (CSS box-shadow animation)
 */
class HUD {
  constructor() {
    this.container = document.createElement('div');
    Object.assign(this.container.style, {
      position: 'fixed',
      top: '0', left: '0',
      width: '100%', height: '100%',
      pointerEvents: 'none',
      fontFamily: "'Inter', sans-serif",
      userSelect: 'none',
      zIndex: '100',
    });
    document.body.appendChild(this.container);

    this._buildHUD();
    this.foodCount = 0;
    this.survivalTime = 0;
    this.distance = 0;
    this.stamina = 1.0;
  }

  _buildHUD() {
    // === TOP ROW ===
    const topRow = this._div({
      position: 'absolute', top: '20px', left: '0', right: '0',
      display: 'flex', justifyContent: 'space-between', alignItems: 'center',
      padding: '0 24px',
    });
    this.container.appendChild(topRow);

    // Food count (top-left)
    this.foodEl = this._div({
      display: 'flex', alignItems: 'center', gap: '10px',
      background: 'rgba(0,0,0,0.55)',
      backdropFilter: 'blur(8px)',
      borderRadius: '12px',
      padding: '8px 16px',
      border: '1px solid rgba(255,255,255,0.1)',
    });
    const foodIcon = this._span('🌿', { fontSize: '22px' });
    this.foodCountEl = this._span('0', {
      fontSize: '26px', fontWeight: '700', color: '#a8e090',
      letterSpacing: '-0.5px',
    });
    this.foodEl.append(foodIcon, this.foodCountEl);
    topRow.appendChild(this.foodEl);

    // Timer (top-center)
    this.timerEl = this._div({
      display: 'flex', alignItems: 'center', gap: '8px',
      background: 'rgba(0,0,0,0.55)',
      backdropFilter: 'blur(8px)',
      borderRadius: '12px',
      padding: '8px 20px',
      border: '1px solid rgba(255,255,255,0.08)',
    });
    this.timerEl.innerHTML = `<span style="font-size:13px;color:#888;margin-right:4px">ALIVE</span>`;
    this.timerCountEl = this._span('0:00', {
      fontSize: '26px', fontWeight: '700', color: '#ffffff',
      letterSpacing: '1px', fontVariantNumeric: 'tabular-nums',
    });
    this.timerEl.appendChild(this.timerCountEl);
    topRow.appendChild(this.timerEl);

    // Distance (top-right)
    this.distEl = this._div({
      display: 'flex', alignItems: 'center', gap: '8px',
      background: 'rgba(0,0,0,0.55)',
      backdropFilter: 'blur(8px)',
      borderRadius: '12px',
      padding: '8px 16px',
      border: '1px solid rgba(255,255,255,0.08)',
    });
    const distIcon = this._span('📍', { fontSize: '18px' });
    this.distCountEl = this._span('0.0 km', {
      fontSize: '20px', fontWeight: '500', color: '#88bbff',
    });
    this.distEl.append(distIcon, this.distCountEl);
    topRow.appendChild(this.distEl);

    // === STAMINA BAR (bottom center) ===
    this.staminaContainer = this._div({
      position: 'absolute', bottom: '32px',
      left: '50%', transform: 'translateX(-50%)',
      width: '220px',
      display: 'flex', flexDirection: 'column', alignItems: 'center', gap: '4px',
    });
    const staminaLabel = this._span('STAMINA', {
      fontSize: '11px', color: '#666', letterSpacing: '2px', fontWeight: '500',
    });
    const staminaTrack = this._div({
      width: '100%', height: '6px',
      background: 'rgba(255,255,255,0.1)',
      borderRadius: '3px', overflow: 'hidden',
      border: '1px solid rgba(255,255,255,0.05)',
    });
    this.staminaFill = this._div({
      width: '100%', height: '100%',
      background: 'linear-gradient(90deg, #a8e090, #e0f090)',
      borderRadius: '3px',
      transition: 'width 0.15s ease, background 0.3s ease',
    });
    staminaTrack.appendChild(this.staminaFill);
    this.staminaContainer.append(staminaLabel, staminaTrack);
    this.container.appendChild(this.staminaContainer);

    // === SCREEN EDGE VIGNETTE (hit flash) ===
    this.vignetteEl = this._div({
      position: 'absolute', inset: '0',
      pointerEvents: 'none',
      boxShadow: 'inset 0 0 0px 0px rgba(255,0,0,0)',
      transition: 'box-shadow 0.1s ease',
    });
    this.container.appendChild(this.vignetteEl);

    // === SPECIAL ITEM INDICATOR (right side) ===
    this.specialEl = this._div({
      position: 'absolute', right: '20px', top: '50%',
      transform: 'translateY(-50%)',
      background: 'rgba(0,0,0,0.7)',
      borderRadius: '12px', padding: '12px 16px',
      border: '1px solid rgba(255,200,50,0.3)',
      display: 'none', flexDirection: 'column', alignItems: 'center', gap: '8px',
      minWidth: '80px',
    });
    this.specialIconEl = this._span('⚡', { fontSize: '28px' });
    this.specialNameEl = this._span('', { fontSize: '11px', color: '#ffcc44', letterSpacing: '1px' });
    this.specialBarTrack = this._div({
      width: '100%', height: '4px',
      background: 'rgba(255,255,255,0.1)', borderRadius: '2px',
    });
    this.specialBarFill = this._div({
      width: '100%', height: '100%',
      background: '#ffcc44', borderRadius: '2px',
      transition: 'width 0.1s linear',
    });
    this.specialBarTrack.appendChild(this.specialBarFill);
    this.specialEl.append(this.specialIconEl, this.specialNameEl, this.specialBarTrack);
    this.container.appendChild(this.specialEl);
  }

  /**
   * Updates all HUD values each frame.
   * @param {Object} state - { foodCount, survivalTime, distance, stamina }
   */
  update({ foodCount, survivalTime, distance, stamina }) {
    // Food count — animate number change
    if (foodCount !== this.foodCount) {
      this.foodCountEl.textContent = foodCount;
      gsap.fromTo(this.foodCountEl, { scale: 1.3, color: '#ffffff' },
        { scale: 1, color: '#a8e090', duration: 0.25, ease: 'back.out' });
      this.foodCount = foodCount;
    }

    // Timer
    const mins = Math.floor(survivalTime / 60);
    const secs = Math.floor(survivalTime % 60);
    this.timerCountEl.textContent = `${mins}:${secs.toString().padStart(2, '0')}`;

    // Distance
    this.distCountEl.textContent = `${(distance / 1000).toFixed(1)} km`;

    // Stamina bar
    const pct = Math.max(0, Math.min(1, stamina)) * 100;
    this.staminaFill.style.width = `${pct}%`;
    const staminaColor = pct > 50 ? 'linear-gradient(90deg, #a8e090, #e0f090)'
      : pct > 20 ? 'linear-gradient(90deg, #f0c050, #f0e050)'
      : 'linear-gradient(90deg, #f05050, #f08050)';
    this.staminaFill.style.background = staminaColor;

    // Stamina pulse when low
    if (pct < 20 && Math.sin(Date.now() / 300) > 0) {
      this.staminaFill.style.opacity = '0.6';
    } else {
      this.staminaFill.style.opacity = '1';
    }
  }

  /** Flash red vignette on partial hit */
  flashHit() {
    this.vignetteEl.style.boxShadow = 'inset 0 0 80px 30px rgba(255,30,0,0.6)';
    setTimeout(() => {
      this.vignetteEl.style.boxShadow = 'inset 0 0 0px 0px rgba(255,0,0,0)';
      this.vignetteEl.style.transition = 'box-shadow 0.5s ease';
    }, 100);
  }

  /** Show active special item */
  showSpecial(type, icon, label, duration) {
    this.specialEl.style.display = 'flex';
    this.specialIconEl.textContent = icon;
    this.specialNameEl.textContent = label.toUpperCase();
    this._specialDuration = duration;
    this._specialRemaining = duration;
  }

  /** Update special item timer bar */
  updateSpecial(delta) {
    if (!this._specialDuration) return;
    this._specialRemaining -= delta;
    const pct = Math.max(0, this._specialRemaining / this._specialDuration) * 100;
    this.specialBarFill.style.width = `${pct}%`;
    if (this._specialRemaining <= 0) {
      this.specialEl.style.display = 'none';
      this._specialDuration = 0;
    }
  }

  /** Helper: create div with styles */
  _div(styles = {}) {
    const el = document.createElement('div');
    Object.assign(el.style, styles);
    return el;
  }

  /** Helper: create span with styles */
  _span(text, styles = {}) {
    const el = document.createElement('span');
    el.textContent = text;
    Object.assign(el.style, styles);
    return el;
  }
}
```

---

## 11. FREE RESOURCE MANIFEST — EVERY CDN LINK

The implementation must use ONLY these free CDNs. No other external resources.

```html
<!-- In <head> of index.html -->

<!-- Google Font: Inter (UI) -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;700&display=swap" rel="stylesheet">

<!-- THREE.js r128 (stable, always available) -->
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.158.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.158.0/examples/jsm/"
  }
}
</script>

<!-- GSAP (UI animations) -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>

<!-- That's it. Everything else is generated in code. -->
```

---

## 12. MAIN GAME LOOP — WIRING IT ALL TOGETHER

```javascript
/**
 * main.js — The entry point. Wires every system together.
 *
 * INITIALIZATION ORDER (must happen in this order):
 *   1. Create THREE.js renderer + scene + camera
 *   2. Set up lighting (LightingSystem)
 *   3. Build characters (RobotBuilder → AnimationSystem)
 *   4. Initialize WorldGenerator
 *   5. Initialize CollisionSystem
 *   6. Initialize AudioSynth
 *   7. Initialize HUD
 *   8. Set up InputHandler
 *   9. Set up StateMachine
 *   10. Start game loop
 *
 * GAME LOOP (runs at 60fps via requestAnimationFrame):
 *   1. Calculate delta time
 *   2. Update player position (SpeedSystem)
 *   3. Process input → PlayerController
 *   4. Update player physics (jump arc, slide timer)
 *   5. Update WorldGenerator (spawn/recycle chunks)
 *   6. Run CollisionSystem against current chunk obstacles
 *   7. Run CollisionSystem against collectables → collect food
 *   8. Update enemy positions (PursuerController)
 *   9. Update all animations (AnimationSystem for each character)
 *   10. Update audio (music intensity, spatial sounds)
 *   11. Update HUD
 *   12. Render THREE.js scene (EffectComposer: toon → outline → bloom)
 */

import * as THREE from 'three';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { OutlinePass } from 'three/addons/postprocessing/OutlinePass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';

class GhostRunner {
  constructor() {
    this._initRenderer();
    this._initScene();
    this._initPostProcessing();
    this._initCharacters();
    this._initWorld();
    this._initSystems();
    this._initUI();
    this._initInput();
    this._startLoop();
  }

  _initRenderer() {
    this.renderer = new THREE.WebGLRenderer({
      antialias: true,
      powerPreference: 'high-performance',
    });
    this.renderer.setSize(window.innerWidth, window.innerHeight);
    this.renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    this.renderer.shadowMap.enabled = true;
    this.renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    this.renderer.outputColorSpace = THREE.SRGBColorSpace;
    document.body.appendChild(this.renderer.domElement);

    // Resize handler
    window.addEventListener('resize', () => {
      this.camera.aspect = window.innerWidth / window.innerHeight;
      this.camera.updateProjectionMatrix();
      this.renderer.setSize(window.innerWidth, window.innerHeight);
      this.composer.setSize(window.innerWidth, window.innerHeight);
    });
  }

  _initScene() {
    this.scene = new THREE.Scene();
    this.scene.background = new THREE.Color(0x0a0c0e); // near-black

    // Atmospheric fog — matches abandoned city mood
    this.scene.fog = new THREE.FogExp2(0x1a2010, 0.018);

    // Camera — behind and above player (Subway Surfers angle)
    this.camera = new THREE.PerspectiveCamera(65, window.innerWidth / window.innerHeight, 0.1, 200);
    this.camera.position.set(0, 5.5, 10); // behind and above
    this.camera.lookAt(0, 1.2, -8);       // looking forward-down at track

    // Lighting
    this.lights = LightingSystem.setupCinematic(this.scene);

    this.clock = new THREE.Clock();
  }

  _initPostProcessing() {
    this.composer = new EffectComposer(this.renderer);
    this.composer.addPass(new RenderPass(this.scene, this.camera));

    // Outline pass (ink edges — the toon look)
    this.outlinePass = new OutlinePass(
      new THREE.Vector2(window.innerWidth, window.innerHeight),
      this.scene, this.camera
    );
    this.outlinePass.edgeStrength = 4.0;
    this.outlinePass.edgeGlow = 0.0;
    this.outlinePass.edgeThickness = 1.5;
    this.outlinePass.visibleEdgeColor.set('#000000'); // black ink
    this.outlinePass.hiddenEdgeColor.set('#000000');
    this.composer.addPass(this.outlinePass);

    // Bloom (glowing collectables)
    const bloomPass = new UnrealBloomPass(
      new THREE.Vector2(window.innerWidth, window.innerHeight),
      0.4, 0.6, 0.85
    );
    this.composer.addPass(bloomPass);
  }

  _initCharacters() {
    // Player character
    this.playerMesh = RobotBuilder.build('player');
    this.playerMesh.position.set(0, 0, 0);
    this.scene.add(this.playerMesh);
    this.playerAnim = new AnimationSystem(this.playerMesh, 'player');

    // Robo-cop (starts far behind)
    this.copMesh = RobotBuilder.build('cop');
    this.copMesh.position.set(0, 0, 18); // behind camera
    this.scene.add(this.copMesh);
    this.copAnim = new AnimationSystem(this.copMesh, 'cop');

    // Robo-dog (slightly ahead of cop)
    this.dogMesh = RobotBuilder.build('dog');
    this.dogMesh.position.set(0, 0, 14);
    this.scene.add(this.dogMesh);
    this.dogAnim = new AnimationSystem(this.dogMesh, 'dog');

    // Police lights
    this.policeLights = LightingSystem.attachPoliceLight(this.scene, this.copMesh);

    // All outlined objects for ink-edge effect
    this.outlinePass.selectedObjects = [this.playerMesh, this.copMesh, this.dogMesh];
  }

  _initWorld() {
    this.worldGen = new WorldGenerator(this.scene);
  }

  _initSystems() {
    this.collision = new CollisionSystem();
    this.audio = new AudioSynth();

    // Player state
    this.player = {
      x: 0, y: 0, z: 0,
      targetLane: 1, currentLane: 1,
      laneCount: 3,
      laneX: 0,
      speed: 6,
      isJumping: false, jumpY: 0, jumpVelocity: 0,
      isSliding: false, slideTimer: 0,
      isStumbling: false,
      stamina: 1.0,
      foodCount: 0,
      survivalTime: 0,
      distance: 0,
    };

    // Pursuer state
    this.pursuer = {
      distance: 80, // units behind player
      copZ: 18,
      dogZ: 14,
    };

    this.gameState = 'running';
    this.runTime = 0;
    this.specialItem = null;
  }

  _initUI() {
    this.hud = new HUD();
  }

  _initInput() {
    // Keyboard
    window.addEventListener('keydown', e => {
      if (!this.audio.ctx || this.audio.ctx.state === 'suspended') this.audio.resume();
      if (this.gameState !== 'running') return;
      if (e.key === 'ArrowLeft' || e.key === 'a')  this._changeLane(-1);
      if (e.key === 'ArrowRight' || e.key === 'd') this._changeLane(1);
      if ((e.key === 'ArrowUp' || e.key === 'w') && !this.player.isJumping) this._jump();
      if (e.key === 'ArrowDown' || e.key === 's')  this._slide();
    });

    // Touch swipe
    let touchStartX = 0, touchStartY = 0, touchStartTime = 0;
    window.addEventListener('touchstart', e => {
      this.audio.resume();
      touchStartX = e.touches[0].clientX;
      touchStartY = e.touches[0].clientY;
      touchStartTime = Date.now();
    }, { passive: true });
    window.addEventListener('touchend', e => {
      if (this.gameState !== 'running') return;
      const dx = e.changedTouches[0].clientX - touchStartX;
      const dy = e.changedTouches[0].clientY - touchStartY;
      const dt = Date.now() - touchStartTime;
      if (dt > 300) return; // too slow
      if (Math.abs(dx) > Math.abs(dy) && Math.abs(dx) > 30) {
        this._changeLane(dx > 0 ? 1 : -1);
      } else if (Math.abs(dy) > 30) {
        if (dy < 0) this._jump();
        else this._slide();
      }
    }, { passive: true });
  }

  _changeLane(dir) {
    const chunk = this.worldGen.chunks.find(c => c.inUse);
    const laneCount = chunk ? chunk.laneCount : 3;
    const newLane = Math.max(0, Math.min(laneCount - 1, this.player.currentLane + dir));
    if (newLane !== this.player.currentLane) {
      this.player.currentLane = newLane;
      const halfW = (laneCount * this.worldGen.LANE_WIDTH) / 2;
      const leftEdge = -halfW + this.worldGen.LANE_WIDTH / 2;
      this.player.laneX = leftEdge + newLane * this.worldGen.LANE_WIDTH;
    }
  }

  _jump() {
    this.player.isJumping = true;
    this.player.jumpVelocity = 11;
    this.audio.footstep('concrete');
  }

  _slide() {
    if (!this.player.isSliding && !this.player.isJumping) {
      this.player.isSliding = true;
      this.player.slideTimer = 0.7;
      this.audio.footstep('gravel');
    }
  }

  _startLoop() {
    const loop = () => {
      requestAnimationFrame(loop);
      const delta = Math.min(this.clock.getDelta(), 0.05);
      if (this.gameState === 'running') this._update(delta);
      this.composer.render();
    };
    loop();
  }

  _update(delta) {
    this.runTime += delta;
    this.player.survivalTime += delta;

    // === SPEED SYSTEM ===
    const t = this.runTime;
    const targetSpeed = t < 10 ? 6 : t < 30 ? 8 : t < 60 ? 10 : t < 120 ? 12 : t < 180 ? 14 : 15;
    this.player.speed += (targetSpeed - this.player.speed) * delta * 0.5;

    // Stamina drain
    const drainRate = Math.max(0, (this.player.speed - 8)) * 0.02;
    this.player.stamina = Math.max(0, this.player.stamina - drainRate * delta);
    if (this.player.stamina <= 0) this.player.speed = Math.min(this.player.speed, 8);

    // === MOVEMENT ===
    this.player.z -= this.player.speed * delta;
    this.player.distance += this.player.speed * delta;

    // Smooth lane transition
    this.player.x += (this.player.laneX - this.player.x) * delta * 12;

    // Jump physics
    if (this.player.isJumping) {
      this.player.jumpY += this.player.jumpVelocity * delta;
      this.player.jumpVelocity -= 22 * delta; // gravity
      if (this.player.jumpY <= 0) {
        this.player.jumpY = 0;
        this.player.jumpVelocity = 0;
        this.player.isJumping = false;
        this.audio.footstep('concrete');
      }
    }

    // Slide timer
    if (this.player.isSliding) {
      this.player.slideTimer -= delta;
      if (this.player.slideTimer <= 0) this.player.isSliding = false;
    }

    // === WORLD ===
    this.worldGen.update(-this.player.z);

    // === COLLISION ===
    const allObstacles = [];
    const allCollectables = [];
    this.worldGen.chunks.forEach(chunk => {
      const offsetZ = chunk.group.position.z;
      chunk.obstacles.forEach(obs => {
        allObstacles.push({
          ...obs,
          position: {
            x: obs.mesh.position.x,
            y: obs.mesh.position.y,
            z: -(obs.mesh.position.z + offsetZ) + this.player.z,
          }
        });
      });
      chunk.collectables.forEach(col => {
        allCollectables.push({
          ...col,
          position: {
            x: col.mesh.position.x,
            y: col.mesh.position.y,
            z: -(col.mesh.position.z + offsetZ) + this.player.z,
          }
        });
      });
    });

    const collResult = this.collision.checkObstacles({
      x: this.player.x, y: 0,
      z: 0, // player is always at z=0 relative; obstacles come to us
      isSliding: this.player.isSliding,
      isJumping: this.player.isJumping,
      jumpY: this.player.jumpY,
    }, allObstacles);

    if (collResult === 'full') {
      this._onFullCrash();
    } else if (collResult === 'partial') {
      this._onPartialHit();
    }

    // === COLLECT FOOD ===
    const collected = this.collision.checkCollectables({
      x: this.player.x, y: 0, z: 0, jumpY: this.player.jumpY,
    }, allCollectables);
    collected.forEach(item => {
      if (item.type === 'food') {
        this.player.foodCount++;
        this.player.stamina = Math.min(1, this.player.stamina + 0.03);
        this.audio.collectFood(false);
      } else {
        this._activateSpecial(item.type);
        this.audio.collectFood(true);
      }
      item.mesh.visible = false;
    });

    // === ENEMY MOVEMENT ===
    const pursuerSpeed = this.player.speed * 0.85;
    this.pursuer.distance = Math.max(0, this.pursuer.distance - (this.player.speed - pursuerSpeed) * delta * 0.1);

    const copOffset = this.pursuer.distance;
    this.copMesh.position.x = this.player.x * 0.7;
    this.copMesh.position.z = copOffset;
    this.dogMesh.position.x = this.player.x * 0.8;
    this.dogMesh.position.z = Math.max(0, copOffset - 5);

    if (this.pursuer.distance <= 0) this._onCaught();

    // === ANIMATIONS ===
    const playerAnim = this.player.isJumping ? 'jump'
      : this.player.isSliding ? 'slide'
      : this.player.isStumbling ? 'stumble'
      : 'run';
    this.playerAnim.update(delta, playerAnim, this.player.speed);
    this.copAnim.update(delta, 'run', this.player.speed);
    this.dogAnim.update(delta, 'run', this.player.speed);

    // === PLAYER MESH POSITION ===
    this.playerMesh.position.x = this.player.x;
    this.playerMesh.position.y = this.player.jumpY;

    // === CAMERA ===
    this.camera.position.x += (this.player.x * 0.15 - this.camera.position.x) * delta * 4;
    // Zoom out slightly when cop is close
    const zoomOut = Math.max(0, (25 - this.pursuer.distance) / 25);
    this.camera.position.y = 5.5 + zoomOut * 1.5;
    this.camera.position.z = 10 + zoomOut * 2;
    this.camera.lookAt(this.player.x * 0.5, 1.2, -8);

    // === AUDIO ===
    const intensity = Math.max(0, Math.min(1, (30 - this.pursuer.distance) / 30));
    this.audio.setMusicIntensity(intensity);
    LightingSystem.updatePoliceLight(this.policeLights, this.runTime);

    // Dog bark occasionally
    if (Math.random() < 0.002 && this.pursuer.distance < 40) this.audio.dogBark();
    if (Math.random() < 0.003) this.audio.dogBeep();

    // === HUD ===
    this.hud.update({
      foodCount: this.player.foodCount,
      survivalTime: this.player.survivalTime,
      distance: this.player.distance,
      stamina: this.player.stamina,
    });
    if (this.specialItem) {
      this.hud.updateSpecial(delta);
    }
  }

  _onPartialHit() {
    if (this.player.isStumbling) return;
    this.player.speed *= 0.6;
    this.player.isStumbling = true;
    this.pursuer.distance = Math.max(0, this.pursuer.distance - 10);
    this.hud.flashHit();
    this.audio.crash(false);
    // Camera shake
    gsap.to(this.camera.position, {
      x: this.camera.position.x + (Math.random() - 0.5) * 0.3,
      y: this.camera.position.y + (Math.random()) * 0.2,
      duration: 0.08,
      yoyo: true,
      repeat: 2,
    });
    setTimeout(() => { this.player.isStumbling = false; }, 500);
  }

  _onFullCrash() {
    this.gameState = 'dead';
    this.audio.crash(true);
    this.audio.copAlert();
    // Slow motion
    gsap.to({ t: 1 }, {
      t: 0, duration: 0.5,
      onUpdate: function() {},
      onComplete: () => this._showSummary(),
    });
  }

  _onCaught() {
    this._onFullCrash();
  }

  _activateSpecial(type) {
    const config = {
      stamina:    { icon: '⚡', label: 'Stamina', duration: 0 },
      boots:      { icon: '🥾', label: 'Spring Boots', duration: 15 },
      pogo:       { icon: '🏒', label: 'Pogo Stick', duration: 20 },
      adrenaline: { icon: '💉', label: 'Adrenaline', duration: 10 },
      shield:     { icon: '🌿', label: 'Vine Shield', duration: 30 },
    };
    const cfg = config[type];
    if (!cfg) return;

    if (type === 'stamina') {
      this.player.stamina = 1.0;
    } else if (type === 'boots') {
      // Temporarily increase jump force (handled in _jump via flag)
      this.player._bootsActive = true;
      setTimeout(() => { this.player._bootsActive = false; }, cfg.duration * 1000);
    } else if (type === 'adrenaline') {
      this.player.speed = 15;
      setTimeout(() => {}, cfg.duration * 1000);
    }

    if (cfg.duration > 0) {
      this.specialItem = type;
      this.hud.showSpecial(type, cfg.icon, cfg.label, cfg.duration);
    }
  }

  _showSummary() {
    // Show run summary overlay
    const overlay = document.createElement('div');
    Object.assign(overlay.style, {
      position: 'fixed', inset: '0',
      background: 'rgba(0,0,0,0.88)',
      display: 'flex', flexDirection: 'column',
      alignItems: 'center', justifyContent: 'center',
      fontFamily: "'Inter', sans-serif",
      color: '#ffffff', gap: '20px',
      zIndex: '200',
    });

    const title = document.createElement('h1');
    title.textContent = 'CAUGHT';
    Object.assign(title.style, { fontSize: '48px', fontWeight: '700', margin: '0', letterSpacing: '4px', color: '#ff4444' });

    const scores = [
      { label: 'Food Collected', value: `${this.player.foodCount} items`, color: '#a8e090' },
      { label: 'Survived',       value: (() => {
          const m = Math.floor(this.player.survivalTime / 60);
          const s = Math.floor(this.player.survivalTime % 60);
          return `${m}m ${s.toString().padStart(2,'0')}s`;
        })(), color: '#88bbff' },
      { label: 'Distance',       value: `${(this.player.distance / 1000).toFixed(2)} km`, color: '#ffcc44' },
    ];

    scores.forEach(score => {
      const row = document.createElement('div');
      Object.assign(row.style, { textAlign: 'center', opacity: '0' });
      row.innerHTML = `
        <div style="font-size:13px;color:#888;letter-spacing:2px;margin-bottom:4px">${score.label}</div>
        <div style="font-size:36px;font-weight:700;color:${score.color}">${score.value}</div>
      `;
      overlay.appendChild(row);
      gsap.to(row.style, { opacity: 1, duration: 0.4, delay: scores.indexOf(score) * 0.3 });
    });

    const retryBtn = document.createElement('button');
    retryBtn.textContent = 'RUN AGAIN';
    Object.assign(retryBtn.style, {
      marginTop: '20px', padding: '14px 40px',
      background: 'rgba(255,255,255,0.1)',
      border: '1px solid rgba(255,255,255,0.3)',
      color: '#ffffff', fontSize: '16px', fontWeight: '600',
      letterSpacing: '2px', cursor: 'pointer', borderRadius: '8px',
      fontFamily: "'Inter', sans-serif",
    });
    retryBtn.addEventListener('mouseenter', () => retryBtn.style.background = 'rgba(255,255,255,0.2)');
    retryBtn.addEventListener('mouseleave', () => retryBtn.style.background = 'rgba(255,255,255,0.1)');
    retryBtn.addEventListener('click', () => location.reload());

    overlay.append(title, ...overlay.children, retryBtn);
    document.body.appendChild(overlay);
    gsap.from(overlay, { opacity: 0, duration: 0.8 });
  }
}

// Boot the game on DOMContentLoaded
window.addEventListener('DOMContentLoaded', () => {
  // Start on click/touch (required for audio context)
  const startScreen = document.createElement('div');
  Object.assign(startScreen.style, {
    position: 'fixed', inset: '0',
    background: '#050608',
    display: 'flex', flexDirection: 'column',
    alignItems: 'center', justifyContent: 'center',
    fontFamily: "'Inter', sans-serif", color: '#fff',
    cursor: 'pointer', zIndex: '999',
    gap: '16px',
  });
  startScreen.innerHTML = `
    <div style="font-size:52px;font-weight:700;letter-spacing:6px;color:#e8e0d0">GHOST RUNNER</div>
    <div style="font-size:15px;color:#666;letter-spacing:2px;margin-top:4px">ABANDONED CITY · ENDLESS RUNNER</div>
    <div style="margin-top:40px;font-size:13px;color:#444;letter-spacing:2px;animation:blink 1.5s infinite">
      CLICK OR TAP TO RUN
    </div>
  `;
  const style = document.createElement('style');
  style.textContent = `@keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.3} }`;
  document.head.appendChild(style);
  document.body.appendChild(startScreen);

  startScreen.addEventListener('click', () => {
    startScreen.remove();
    new GhostRunner();
  }, { once: true });
});
```

---

## 13. index.html — THE COMPLETE SHELL

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>Ghost Runner</title>

  <!-- Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;700&display=swap" rel="stylesheet">

  <!-- THREE.js import map -->
  <script type="importmap">
  {
    "imports": {
      "three": "https://cdn.jsdelivr.net/npm/three@0.158.0/build/three.module.js",
      "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.158.0/examples/jsm/"
    }
  }
  </script>

  <!-- GSAP -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>

  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    html, body {
      width: 100%; height: 100%;
      background: #050608;
      overflow: hidden;
      touch-action: none;
      -webkit-tap-highlight-color: transparent;
    }
    canvas {
      display: block;
      width: 100% !important;
      height: 100% !important;
    }
  </style>
</head>
<body>
  <!-- THREE.js canvas goes here (appended by renderer) -->
  <!-- All game systems initialize in main.js -->
  <script type="module" src="./src/main.js"></script>
</body>
</html>
```

---

## 14. COMPLETE IMPLEMENTATION TO-DO LIST

### PHASE 0: PROJECT SCAFFOLDING
- [ ] 0.1  Create index.html with import map, GSAP CDN, CSS reset
- [ ] 0.2  Create src/ directory structure (all folders and empty files)
- [ ] 0.3  Create src/main.js entry point shell
- [ ] 0.4  Verify THREE.js loads: render a black scene with one white cube

### PHASE 1: RENDERER + VISUAL STYLE
- [ ] 1.1  SceneRenderer: create scene, camera, WebGLRenderer, resize handler
- [ ] 1.2  LightingSystem: ambient + key + backlight + rim + bounce
- [ ] 1.3  Post-processing chain: EffectComposer + RenderPass + OutlinePass + BloomPass
- [ ] 1.4  Verify toon aesthetic: cube with outline and bloom renders correctly
- [ ] 1.5  EnvironmentLighting: fog, sky background, scene atmosphere
- [ ] 1.6  CameraController: behind-player camera at correct Subway Surfers angle

### PHASE 2: CHARACTER BUILDING
- [ ] 2.1  TextureGenerator: crackedConcrete(), mossVine(), skyGradient(), foodGlow()
- [ ] 2.2  RobotBuilder._buildCop(): full cop from primitives, glossy black material
- [ ] 2.3  RobotBuilder._buildDog(): cute dog from primitives, same material
- [ ] 2.4  RobotBuilder._buildHuman(): player human, cloth/skin materials, backpack
- [ ] 2.5  Police light on cop (emissive mesh, PointLight for colored cast)
- [ ] 2.6  Add all 3 characters to scene, verify they look right in lighting
- [ ] 2.7  AnimationSystem._buildRig(): rig all 3 characters by mesh names
- [ ] 2.8  AnimationSystem.update() run cycle: legs, arms, body bob
- [ ] 2.9  AnimationSystem: jump, slide, stumble, idle poses
- [ ] 2.10 Dog animation: gallop, tail wag, head bob, surge
- [ ] 2.11 LightingSystem.updatePoliceLight(): red/blue alternating flash

### PHASE 3: WORLD GENERATION
- [ ] 3.1  WorldGenerator._buildPool(): pre-allocate POOL_SIZE chunks
- [ ] 3.2  WorldGenerator._buildChunkGeometry(): ground, walls, rails
- [ ] 3.3  LaneManager: laneToX() function, dynamic lane count per chunk
- [ ] 3.4  ObstacleBuilder: build all 6 obstacle types from primitives
- [ ] 3.5  WorldGenerator._placeObstacles(): 2-5 per chunk, no lane blocking
- [ ] 3.6  CollectableBuilder: food items (glowing geo), special items
- [ ] 3.7  WorldGenerator._placeCollectables(): line, arc, zigzag, column patterns
- [ ] 3.8  WorldGenerator._addDecorations(): vine tufts along walls
- [ ] 3.9  WorldGenerator.update(): spawn ahead, recycle behind
- [ ] 3.10 VineDecorator: procedural vines on obstacle surfaces
- [ ] 3.11 BackgroundCity: 3 parallax layers of ruined building geometry
- [ ] 3.12 SkySystem: animated gradient sky with moving clouds (canvas texture)
- [ ] 3.13 GrassRenderer: instanced grass blades with wind via vertex shader

### PHASE 4: PLAYER + PHYSICS
- [ ] 4.1  PlayerController: input → lane change, jump, slide
- [ ] 4.2  PlayerPhysics: jump arc (gravity = 22, force = 11), parabolic
- [ ] 4.3  SpeedSystem: 6 phases from 6→15 m/s, smooth lerp
- [ ] 4.4  StaminaSystem: drain at high speed, cap speed at 0 stamina
- [ ] 4.5  LaneTransition: smooth lerp between lane X positions
- [ ] 4.6  Player mesh follows player state (position, jump Y)

### PHASE 5: COLLISION
- [ ] 5.1  CollisionSystem.checkObstacles(): AABB core + AABB outer zones
- [ ] 5.2  Partial hit: speed ×0.6, stumble anim, pursuer gains distance, HUD flash
- [ ] 5.3  Full crash: death sequence, slow-motion, fade to summary
- [ ] 5.4  CollisionSystem.checkCollectables(): sphere check with generous radius
- [ ] 5.5  Jump clearance: correctly skips ground obstacles when airborne

### PHASE 6: ENEMIES
- [ ] 6.1  PursuerController: distance model (pursuer at 85% player speed)
- [ ] 6.2  Dog surge: every 8-15s, burst to 120% speed for 3s
- [ ] 6.3  Pursuer mesh positions: offset behind player in world space
- [ ] 6.4  PursuerAudio: dog bark, dog beep, cop alert (all synthesized)
- [ ] 6.5  Camera zoom out when pursuer is within 25 units

### PHASE 7: COLLECTABLES + SPECIAL ITEMS
- [ ] 7.1  Food item types: 10 variants with correct colors/shapes
- [ ] 7.2  Special items: StaminaBoost, SpringBoots, PogoStick, Adrenaline, Shield
- [ ] 7.3  Special item effects: each one fully implemented
- [ ] 7.4  Collectable bob/rotate animation each frame
- [ ] 7.5  Collect animation: scale-out + fade on collection (GSAP)
- [ ] 7.6  Rare item spawn chime (AudioSynth)

### PHASE 8: AUDIO (ALL SYNTHESIZED)
- [ ] 8.1  AudioSynth: footstep per surface (4 types)
- [ ] 8.2  AudioSynth: collectFood() and collectSpecial()
- [ ] 8.3  AudioSynth: crash(full) and crash(partial)
- [ ] 8.4  AudioSynth: dogBark(), dogBeep(), copAlert()
- [ ] 8.5  AudioSynth: startMusic() calm and chase variants
- [ ] 8.6  AudioSynth: setMusicIntensity() crossfade based on distance
- [ ] 8.7  AudioSynth: uiClick() for menus

### PHASE 9: UI / HUD
- [ ] 9.1  HUD: food count (top-left), timer (top-center), distance (top-right)
- [ ] 9.2  HUD: stamina bar (bottom-center, color-shifts green→yellow→red)
- [ ] 9.3  HUD: screen-edge red vignette on partial hit
- [ ] 9.4  HUD: special item indicator (right side, timer bar)
- [ ] 9.5  MainMenu: title, start screen, atmospheric background
- [ ] 9.6  RunSummary: all 3 scores with GSAP count-up animation
- [ ] 9.7  Transitions: fade between states (GSAP)

### PHASE 10: PARTICLE EFFECTS
- [ ] 10.1  Ambient spores: 200 slow-rising white specks
- [ ] 10.2  Footstep dust: puffs on concrete footfall
- [ ] 10.3  Leaf detach: 3-5 leaves fly off vines when player passes close
- [ ] 10.4  Collect effect: color burst on food pickup
- [ ] 10.5  Special collect: starburst particles on special item pickup
- [ ] 10.6  Partial hit sparks: orange sparks at collision point

### PHASE 11: OPTIMIZATION + POLISH
- [ ] 11.1  Verify 60fps: profile and reduce draw calls below 80
- [ ] 11.2  Object pooling: confirm no GC spikes (no new() in hot path)
- [ ] 11.3  Mobile detection: reduce particles, grass instances, skip DOF
- [ ] 11.4  Touch controls: verify all 4 gestures work on iPhone + Android
- [ ] 11.5  State machine: test all transitions (menu→run→pause→dead→summary→menu)
- [ ] 11.6  All special items: test each one individually, verify effects work
- [ ] 11.7  Audio: verify context resumes after user gesture on all browsers
- [ ] 11.8  Final polish: subtle screen shake on speed phase transitions

### PHASE 12: DEPLOYMENT
- [ ] 12.1  Verify: zero file I/O, zero 404s, zero local asset references
- [ ] 12.2  Test on: Chrome, Firefox, Safari, Edge
- [ ] 12.3  Test on: iOS Safari, Android Chrome
- [ ] 12.4  Deploy to GitHub Pages / Netlify (drag-and-drop index.html if single-file)
- [ ] 12.5  Share URL — game runs instantly, no install, no login, no server

---

## 15. THE THREE CRITICAL RULES FOR WHOEVER BUILDS THIS

**RULE A — NO LOCAL FILES:**
If you ever write `./assets/`, `../models/`, `audio/something.mp3`, or any path
to a local media file — STOP. That file doesn't exist. Replace it with a
procedurally generated equivalent or a CDN URL from Section 11.

**RULE B — DOG MUST BE CUTE:**
The robo-dog is not an enemy — it's a tragically sweet robot that thinks it's
doing the right thing. Its design, animations (tail wag, head tilt, happy beep),
and audio must make the player feel slightly guilty for running away from it.
This is non-negotiable. Review the dog code before considering the project done.

**RULE C — TOON SHADER IS THE SOUL:**
The OutlinePass + stepped-lighting toon shader is what makes this game look like
a Blender artist's dream project. It must be implemented before any gameplay.
Looking right comes before working right. Do not skip to gameplay with a plain
MeshStandardMaterial. The visual identity is the product.