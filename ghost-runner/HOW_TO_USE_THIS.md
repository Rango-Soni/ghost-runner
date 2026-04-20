# GHOST RUNNER v3 — HOW TO USE THIS PACKAGE
# Complete step-by-step guide. Read this first.
# ─────────────────────────────────────────────────────────────────

---

## WHAT YOU HAVE

After completing this guide your folder will look exactly like this:

```
ghost-runner/
├── MASTER_BUILDER_PROMPT.md          The builder's full instructions
├── GHOST_RUNNER_V3_ARCH.md           Technical architecture (from previous session)
├── HOW_TO_USE_THIS.md                This file
├── STITCH_PROMPTS.md                 All 13 design panel prompts
│
├── panel_01_game_overview.png
├── panel_02_player_character.png
├── panel_03_robo_cop.png
├── panel_04_robo_dog.png
├── panel_05_obstacles.png
├── panel_06_collectables.png
├── panel_07_hud_ui.png
├── panel_08_environments.png
├── panel_09_animations.png
├── panel_10_visual_style.png
├── panel_11_homescreen_layout.png
├── panel_12_robot_expressions.png
└── panel_13_homescreen_poses.png
```

---

## MODEL RECOMMENDATION — USE KIMI-K2.5 VIA NVIDIA NIM

Do NOT use GLM-5 for this project. Here is why:

Kimi-K2.5 advantages for this specific project:
- Native multimodal — it can actually SEE and analyze the design panel images you generate
- Best open model for frontend code generation from visual references (your exact use case)
- Near-perfect HumanEval score (99%) — cleaner code output
- LiveCodeBench score of 85% vs GLM-5's 52% — better at practical JS/CSS/HTML
- Available FREE on NVIDIA NIM right now at build.nvidia.com

GLM-5 advantages (not relevant here):
- Better at backend multi-file system refactoring
- Better at long-horizon planning across sessions
- Text-only (cannot see your panel images)

Since you are giving the AI design panel images to reference, only Kimi-K2.5
can actually see them. GLM-5 cannot process images at all. This alone decides it.

---

## STEP 1 — GET NVIDIA NIM API KEY (free, takes 3 minutes)

1. Go to build.nvidia.com
2. Click "Sign In" — use your email
3. If no account: click the email field, it redirects to account creation
4. Verify your phone number (required for API access)
5. Go to: build.nvidia.com/settings/api-keys
6. Click "Generate API Key"
7. Copy the key — it starts with "nvapi-"
8. Save it somewhere safe

The free tier gives you 40 requests per minute. This is enough for the full build
if you batch phases correctly (see Step 5 — Session Strategy).

API base URL: https://integrate.api.nvidia.com/v1
Model ID for Kimi-K2.5: moonshotai/kimi-k2.5

---

## STEP 2 — SET UP CLAUDE CODE WITH NVIDIA NIM

You are using Claude Code as the coding agent, but routing it through NVIDIA NIM
to use Kimi-K2.5 as the actual model doing the work.

In Claude Code, configure the custom API provider:
```
API Provider:    OpenAI Compatible
Base URL:        https://integrate.api.nvidia.com/v1
API Key:         nvapi-YOUR-KEY-HERE
Model:           moonshotai/kimi-k2.5
```

Claude Code treats it like an OpenAI-compatible endpoint, which NVIDIA NIM is.

Alternatively, if using Claude Code normally (with Claude as the model):
Just paste the MASTER_BUILDER_PROMPT.md content and panel images directly.
Claude can also read and execute the build — the prompts work with any capable model.

---

## STEP 3 — GENERATE THE 13 DESIGN PANELS

Open STITCH_PROMPTS.md. It has 13 prompts, clearly labeled.
The tool to use for each is marked at the top of each panel section.

For character and environment panels (01, 02, 03, 04, 05, 06, 08, 09, 13):
  Use Ideogram (ideogram.ai) — free, good at detailed scene prompts
  OR Midjourney if you have access
  OR Adobe Firefly (free tier)

For UI/HUD panels (07, 10, 11, 12):
  Use Stitch (stitch.withgoogle.com) — it is made for UI mockups, ideal here

Steps for each panel:
1. Open the appropriate tool
2. Copy the prompt for that panel from STITCH_PROMPTS.md
3. Paste and generate
4. Export as PNG
5. Name it EXACTLY as shown (panel_01_game_overview.png etc.)
6. Put it in your ghost-runner/ folder

Panel priority if you are short on time — do these first:
  panel_01  most important (overall game feel)
  panel_11  home screen layout
  panel_04  robo-dog (cute factor is critical to verify early)
  panel_07  HUD and manual panel
  panel_02  player character
  panel_03  robo-cop
  panel_12  LED expressions
  panel_13  home screen poses
  panel_10  shader reference
  panel_05  obstacles
  panel_06  collectables
  panel_08  environments
  panel_09  animations

---

## STEP 4 — SET UP YOUR FOLDER

1. Create a folder named ghost-runner anywhere on your PC (D: drive recommended — more space)
2. Put all 4 .md files inside:
   MASTER_BUILDER_PROMPT.md
   GHOST_RUNNER_V3_ARCH.md
   HOW_TO_USE_THIS.md
   STITCH_PROMPTS.md
3. Put all 13 panel PNG images inside
4. That is the complete folder. Nothing else needed.

Your hardware (RTX 4050, i5-13420H, 48GB RAM) will run this game easily.
The game itself targets 60fps on your exact GPU.

---

## STEP 5 — START THE BUILD SESSION

Open Claude Code (or your AI of choice connected to Kimi-K2.5 via NVIDIA NIM).

Send this EXACT message as your first message. Copy it completely:

```
I need you to build a complete browser game called "Ghost Runner".
I am attaching all specification files and design panels now.
Read every single file and look at every single image completely before doing anything.

RULES — these are non-negotiable:
1. Output a complete numbered to-do list BEFORE writing any code
2. Stop after each phase and wait for me to say "continue [phase number]"
3. Never write placeholder code — every function must be fully implemented
4. Never reference local asset files — everything is code-generated or loaded from CDN
5. Never use any framework — vanilla JavaScript only, ES modules
6. The robo-dog must always look cute. It must never look threatening.
7. No emojis anywhere — not in code, comments, HTML, strings, or anywhere
8. No store, shop, or unlock screen of any kind
9. No walls as obstacles, no moving trains
10. Use powerPreference: 'high-performance' in WebGLRenderer to use the dedicated GPU

Files attached: [ATTACH ALL FILES AND ALL PANEL IMAGES HERE]

Once you have read everything:
Step 1 — Confirm you have read each file (one sentence per file)
Step 2 — Confirm you have looked at each panel image (one sentence per image)
Step 3 — Ask any clarifying questions you have before starting
Step 4 — Output the complete numbered to-do list
Step 5 — Wait for me to say "approved" before writing any code
```

---

## STEP 6 — APPROVE THE TO-DO LIST

The AI will output a numbered to-do list matching the phases in MASTER_BUILDER_PROMPT.md.
Review it. When it looks correct, say:

```
approved. Build phases 0 and 1 fully without stopping.
```

---

## STEP 7 — THE EXACT COMMAND SEQUENCE (use these in order)

These are the exact messages to send through the full build:

**After to-do list output:**
```
approved. Build phases 0 and 1 fully without stopping.
```

**After phases 0-1 complete — open index.html first, then:**
```
Phases 0 and 1 complete. I can see [describe what you see].
Continue with phases 2 and 3.
```

**After phases 2-3 complete — verify home screen robot and animations, then:**
```
Phases 2 and 3 complete. Robot animations working, LED expressions visible.
Continue with phases 4 and 5.
```

**After phases 4-5 complete — verify world generates and player moves, then:**
```
Phases 4 and 5 complete. World generating, player moving correctly.
Continue with phases 6, 7, and 8.
```

**After phases 6-8 complete — verify collision, pursuer, and audio, then:**
```
Phases 6, 7, and 8 complete. Collision working, pursuer chasing, audio playing.
Continue with phases 9, 10, and 11.
```

**After phase 11 — run the full test checklist from Section 17 P11.3:**
```
Run the full test checklist from Section 17 P11.3. Test every item and report pass or fail.
Fix any failures before marking complete.
```

---

## STEP 8 — FIX COMMANDS (use when something is wrong)

**Placeholder or stub code found:**
```
The [function name] in [filename] is not fully implemented.
Write the complete implementation. No shortcuts, no ellipsis, no empty bodies.
```

**Visual does not match panel:**
```
Stop. Re-examine panel_[N]. Your [element] does not match the panel.
List every visual difference between what you built and what the panel shows.
Fix all of them before continuing.
```

**AI starting to drift from spec:**
```
Stop. Re-read Section [N] of MASTER_BUILDER_PROMPT.md.
You deviated from specification in [specific way]. Correct it now.
```

**Robo-dog not cute enough:**
```
The robo-dog does not look cute. Re-examine panel_04.
The eyes must be large circular sensors with warm glow.
The body must be round and chubby, not angular or sharp.
The ears must droop in the far-behind state.
Rebuild the dog geometry to match the panel.
```

**No toon shader visible:**
```
The toon shader is missing. Every character mesh must use MeshToonMaterial
from ToonMaterial.js with the gradientMap assigned.
OutlinePass must be present in the PostProcessing composer chain.
Check and fix both.
```

**Emoji found anywhere:**
```
I found an emoji [show where]. Remove all emojis from every file.
Replace with the appropriate SVG icon defined in Section 14 of the spec.
```

**Store or shop reference found:**
```
There is a store reference in [file]. Remove it completely.
This game has no store, no shop, no currency spending, and no unlock system.
Food count is score only. Remove all related code.
```

**AI confused mid-phase:**
```
Stop. List: (1) what you have built so far this phase, 
(2) what remains in this phase, (3) any issues.
```

**Context getting long and AI seems forgetful:**
```
Quick context reset: We are building Ghost Runner, a browser endless runner.
Current phase: [N]. Current file: [filename].
Key rules: no emojis, no store, no walls, no trains, dog must be cute, toon shader required.
Continue with [next task].
```

---

## STEP 9 — POWER COMMANDS (save these)

**Force complete output when code is cut off:**
```
The output was cut off at [last line you saw].
Continue the implementation from that exact point without rewriting what came before.
```

**Simulate running the game without opening it:**
```
Before I test this myself, simulate opening index.html and describe step by step
exactly what the user sees from launch to the first game over. What systems are active?
What does the home screen look like? What happens when they click?
```

**Check draw call count:**
```
Audit the current draw call count. List every object that contributes draw calls.
Identify where the count exceeds the 80 draw call budget and optimize.
```

**Check for any emoji:**
```
Search every file you have created for any emoji character or emoji unicode code point.
List every instance found. Remove all of them.
```

**Performance check:**
```
Review the game loop update order in Game.js.
Identify any operations that run every frame but could be cached or throttled.
Identify any InstancedMesh that could reduce draw calls further.
Suggest and implement optimizations.
```

---

## STEP 10 — TESTING AFTER EACH PHASE

After each batch of phases, open index.html in Chrome (not Firefox for first test).

Quick checks per phase batch:

After phases 0-1:
- Black screen opens, zero console errors
- Open DevTools > Console: should be clean
- Open DevTools > Rendering > Enable FPS meter: should show frame activity
- If toon shader working: there should be colored geometry with black outlines visible

After phases 2-3:
- Home screen shows white robot
- Click anywhere near robot — nothing should happen yet (game not wired)
- Robot should be animating (breathing, occasional wave etc.)
- LED face should be visible and changing
- Check: no emojis visible anywhere on screen
- Check: Inter font loaded (check DevTools > Network for font request)

After phases 4-5:
- Start game (click to run)
- Player character visible and running
- Swipe or press arrow key — player moves lane
- Press spacebar or up — player jumps
- Press S or down — player slides
- World generating ahead, obstacles visible

After phases 6-8:
- Run into obstacle — either stumble or game over
- Red vignette flash on stumble
- Cop and dog visible behind player
- Open DevTools > Console during play: no errors
- Audio should be audible (if not, click the page first to unlock audio context)

After phases 9-11:
- Run full test checklist from MASTER_BUILDER_PROMPT.md Section 17 P11.3
- Every single item must pass before deploying

---

## STEP 11 — VERIFY GPU USAGE (important for performance)

Your laptop has two GPUs: RTX 4050 and Intel UHD.
The game should run on the RTX 4050, not the Intel UHD.

To verify:
1. Open Chrome
2. Go to chrome://gpu in the address bar
3. Look for "GL_RENDERER" — should say "NVIDIA GeForce RTX 4050"
4. If it says Intel: the powerPreference setting may not be working

If Intel is being used:
In Windows, go to Settings > Display > Graphics
Find your browser (chrome.exe) in the app list
Set it to "High performance" (uses RTX 4050)

Also verify in game:
Open DevTools > Performance tab while game runs
Look at GPU usage — should show activity on RTX 4050 in Task Manager

---

## STEP 12 — DEPLOY

Once all tests pass, deploy to share with anyone.

Option A — Netlify Drop (easiest, 30 seconds):
1. Go to netlify.com/drop
2. Drag your entire ghost-runner/ folder onto the drop zone
3. Wait about 10 seconds
4. Get a URL like https://luminous-runner-abc123.netlify.app
5. Share that URL — works on any device, any browser

Option B — GitHub Pages (free, permanent):
1. Go to github.com and create a free account if you do not have one
2. Create new repository named ghost-runner (public)
3. Upload all files from your ghost-runner/ folder
4. Go to Settings > Pages > Source: main branch > root folder
5. Save — your URL will be https://yourusername.github.io/ghost-runner

Option C — Vercel (fast, also free):
1. Go to vercel.com
2. Sign up free
3. Import GitHub repo or drag-drop folder
4. Automatic deployment in seconds

---

## ESTIMATED TIME

Panel generation:    45-90 minutes (13 panels, varies by tool speed)
Build session:       2-4 hours (5 message batches, each takes 20-40 minutes)
Testing and fixes:   30-60 minutes
Deploy:              5 minutes

Total: approximately 4-6 hours if done in one sitting.

---

## TROUBLESHOOTING

**"THREE is not defined"**
The importmap script tag must appear BEFORE any script type="module" in index.html.
Check the order in index.html. Fix: move importmap above module scripts.

**"gsap is not defined"**
GSAP must be loaded as a classic script tag (not module) BEFORE all module scripts.
HomeScreenAnimator accesses it as window.gsap.
Fix: ensure GSAP script tag loads before module entry point.

**No sound at all**
Web Audio API needs a user gesture before it will play.
Click anywhere on the page first. AudioSynth resumes context on first click.
Check DevTools Console for "AudioContext was not allowed to start" message.

**No toon outlines (flat solid colors)**
OutlinePass is missing from PostProcessing composer chain.
OR MeshStandardMaterial was used instead of MeshToonMaterial.
Tell AI: "The toon shader is missing. Check ToonMaterial.js and PostProcessing.js."

**Very low FPS (below 30)**
The Intel UHD is being used instead of RTX 4050.
Fix the GPU preference (see Step 11 above).
Also check: draw calls in DevTools WebGL inspector.

**Page scrolls on mobile swipe**
TouchEvent preventDefault is missing or passive:true is set.
Tell AI: "Touch events need e.preventDefault() and passive:false on the canvas element."

**Game over immediately on start**
Pursuer distance starting too close, or collision triggering on frame 1.
Tell AI: "The game ends immediately on start. Pursuer starts at distance 28. Collision disabled for first 2 seconds."

**Robo-dog looks scary**
Tell AI: "Re-examine panel_04. The dog is not cute. Eyes must be large (SphereGeometry radius 0.10).
Body must be round chubby (SphereGeometry radius 0.28, scale y 0.72). Ears must droop when far behind.
Rebuild completely."

**Emojis appearing in HUD or UI**
Tell AI: "Found emoji in [location]. The spec forbids all emojis everywhere.
Replace with inline SVG icons as defined in Section 14 of MASTER_BUILDER_PROMPT.md."

**Store or shop button appearing**
Tell AI: "A store or shop UI element appeared in [location].
This game has zero store, zero shop, zero unlock screen.
Remove it and all related code completely."

