# Architectural Blueprint: High-Performance Three.js WebGL Game
## 2026 Vibe Coding Game Jam — "6 vs 7" Light Cycle

---

## The Paradigm of AI-Driven Game Development and the Vibe Coding Ecosystem

The landscape of software engineering and interactive media development has undergone a tectonic shift with the formalization and widespread adoption of "vibe coding." Coined initially by artificial intelligence researchers and popularized by independent developers, vibe coding represents a methodology where human creators operate primarily as directors and prompt architects, while large language models (LLMs) execute the syntactical generation, structuring, and deployment of the actual codebase. This paradigm fundamentally alters the development lifecycle, shifting the cognitive load from memorizing language syntax and debugging boilerplate to high-level systems architecture, logic flow design, and aesthetic curation.

This methodology reaches its zenith in highly constrained, competitive environments such as the 2026 Vibe Coding Game Jam. Hosted and organized by prominent independent developer Pieter Levels (@levelsio), this event serves as a crucible for AI-assisted generation, challenging participants to build fully functional, web-native games where the vast majority of the underlying code is authored by artificial intelligence. To successfully compete in this arena, it is insufficient to merely prompt an AI with a high-level, vague concept. One must engineer precise, layered contextual environments that define the underlying physics engines, rendering pipelines, and cultural aesthetics of the desired product.

The target application is a highly optimized, browser-based 3D multiplayer game built utilizing the Three.js WebGL library. The core gameplay loop is heavily inspired by the open-source classic Armagetron Advanced — celebrated for its highly nuanced, grid-based light cycle mechanics — specifically replicating its unique "rubber" collision tolerance and wall-proximity acceleration algorithms. The classic "Blue vs Yellow" faction dichotomy is replaced by a thematic implementation of the highly viral "6 versus 7" memetic phenomenon.

---

## 1. Exhaustive Analysis of the 2026 Vibe Coding Game Jam Regulations

### 1.1 The AI Generation Threshold

The foremost rule dictates that **at least 90% of the game's code** — including logic, styling, and asset generation — must be written by AI assistants. Vibe coding is explicitly defined as utilizing AI assistants as the primary development tool: the human developer describes the intent, the AI writes the code, and the human guides the creative direction through iterative feedback loops.

This mandate necessitates the use of advanced agentic IDEs capable of multi-file editing and deep codebase context awareness. Manual refactoring must be kept to an absolute minimum. The initial architectural prompts provided to the LLM must be highly specific regarding directory structures, design patterns, and variable naming conventions.

The jam explicitly prohibits the submission of games developed prior to the start date (April 1, 2026).

### 1.2 The Zero-Friction Web Accessibility Directives

Critical constraints:
- **No loading screens** — must be instantly playable upon visiting the URL
- **Free-to-play** — no account creation, no OAuth logins
- **No client-side installations** — no browser plugins or software downloads

To satisfy the "instant load" mandate, the entire architecture must rely on **procedural generation and primitive manipulation**. All 3D geometries must be constructed using mathematical primitives. Textures must be generated programmatically at runtime via the HTML5 Canvas API or entirely on the GPU via custom GLSL procedural shaders.

### 1.3 Mandatory Tracking, Telemetry, and the Vibeverse Webring

Every submitted game must include this widget in the HTML `<head>`:
```html
<script async src="https://vibej.am/2026/widget.js"></script>
```

Games lacking this widget are **automatically disqualified**.

**Vibeverse Portal System:**
- Create "exit portals" that redirect to `https://vibej.am/portal/2026`
- Redirect URL must include GET query params: `?username=player1&color=red&health=100`
- On initialization, parse `window.location.search` to ingest incoming portal state
- Apply incoming parameters to the player's 3D avatar instantly

---

## 2. The Vibe Coding Ecosystem: Editor and Toolchain Selection

### 2.1 Comparative Analysis of Agentic Environments

| Platform | Architectural Paradigm | 3D Reasoning | Optimal Use Case | Cost |
|---|---|---|---|---|
| **Cursor** | VS Code Fork + Composer multi-file diffing | Exceptional | Complex WebGL, custom shaders, physics tweaking | $20/month Pro |
| **Windsurf** | VS Code Fork + 'Cascade' planning agent | Strong | Enterprise-scale codebases, complex state logic | $15/month Pro |
| **Claude Code** | Terminal-native CLI agent | High | Terminal-first workflow, CI/CD, physics loop debugging | Usage-based tokens |
| **Bolt.new / Lovable** | Browser-based full-stack scaffolding | Poor to Moderate | 2D React apps, landing pages, UI components. NOT recommended for custom physics | Varies |
| **Playroom Kit** | Serverless multiplayer infrastructure SDK | N/A (SDK) | Essential for vibe-coded multiplayer without custom WebSocket backends | Tiered API usage |

**Recommendation:** Cursor utilizing **Claude 3.7 Sonnet** is the optimal environment for Three.js WebGL with custom collision physics.

### 2.2 Advanced Prompt Engineering Architectures for WebGL

A multi-layered prompting approach is required:

**Layer 1 — Technical Constraints and Scaffolding:**
```
Initialize a vanilla JavaScript project using Vite. The application will be a 3D game utilizing Three.js.
Do not use external GLTF, OBJ, or texture image files; all assets must be procedurally generated using
Three.js primitives and the HTML5 Canvas API to ensure instant loading. Keep all game logic encapsulated
in modular ES6 classes (e.g., GameManager, PlayerCycle, Arena).
```

**Layer 2 — Functional Requirements and Core Loop:**
```
Implement grid-based movement for the PlayerCycle. The vehicle must move at a constant forward velocity.
Bind the Left and Right arrow keys to rotate the cycle's velocity vector strictly by 90-degree increments
along the X and Z axes. The cycle must continuously extrude a solid geometric trail representing its path.
```

**Layer 3 — Edge Cases, Physics, and Optimization:**
```
To prevent draw-call bottlenecks, do not instantiate a new Mesh for the trail every frame. Instead,
implement the trail by dynamically updating the vertices of a single BufferGeometry, or by utilizing a
THREE.InstancedMesh. Ensure the collision detection physics step is decoupled from the rendering
framerate using a fixed time-step accumulator.
```

**Establish a `.cursorrules` file** at the repo root defining:
- Naming conventions
- Mandate `===` strict equality
- Enforce disposal of Three.js materials and geometries upon entity destruction (prevents memory leaks)
- Require inline commenting for all complex mathematical operations

---

## 3. Deconstructing Armagetron Advanced Core Mechanics

### 3.1 Grid-Locked Locomotion and Turn Delays

Steering is strictly locked to orthogonal axes. A player can only pivot 90 degrees left or right.

**Turn Delay Implementation:**
- Cooldown timer: `turnDelay = 100ms` must elapse before another rotation can be applied
- Maintain a `currentDirection` as `THREE.Vector3` (e.g., `(1, 0, 0)`)
- Apply quaternion rotation of π/2 or −π/2 around the global Y-axis on valid input
- Update velocity vector accordingly

### 3.2 The Proximity Acceleration Equation

A cycle accelerates when traveling parallel and in close proximity to an existing trail or arena boundary.

If distance `d` to the nearest parallel wall is below threshold `d_max`, scalar velocity `v(t)` is modified:

$$v(t) = v_{base} + \left( \frac{k}{d + \epsilon} \right)$$

Where:
- `v_base` = default cruising speed
- `k` = tuning constant for acceleration multiplier strength
- `ε` = tiny positive value preventing division by zero

**Implementation:** Emit short-range `THREE.Raycaster` objects laterally from the cycle to continuously calculate distance `d` to the nearest occluding geometry. Do NOT iterate every trail segment.

### 3.3 The "Rubber" Collision Tolerance System

The most famous and crucial mechanic: a consumable resource that tolerates collision.

**Algorithm:**

1. **Anticipation (Collision Detection):** Calculate Time-To-Impact (TTI) using current velocity vector and nearest bounding geometry ahead of the cycle.

2. **Suspension and Depletion:** If cycle is contiguous with wall boundary (TTI ≤ 0), halt positional coordinate updates. Begin subtracting from rubber variable `R`:
   $$\frac{dR}{dt} = -C_{depletion} \cdot v_{current}$$

3. **Resolution State:** If valid directional input detected while `R > 0`:
   - Update velocity vector to new orthogonal direction
   - Reset position slightly off the wall to prevent clipping
   - Resume movement

4. **Termination State:** If `R ≤ 0` before valid turn — trigger destruction sequence (remove trails, instantiate particle explosion)

**Key principle:** Decouple visual translation from absolute physics coordinates.

---

## 4. Three.js Rendering Architecture and WebGL Optimization

### 4.1 Procedural Geometry Generation and Canvas Texturing

Light cycles built procedurally via combined primitives:
- `THREE.CylinderGeometry` — wheels
- `THREE.BoxGeometry` — chassis
- `THREE.PlaneGeometry` — aesthetic accents
- Assembled into `THREE.Group`

**Arena Floor Texture (zero network overhead):**
```javascript
// Draw grid pattern on off-screen 2D canvas
const canvas = document.createElement('canvas');
const ctx = canvas.getContext('2d');
// Draw neon grid lines...
const texture = new THREE.CanvasTexture(canvas);
texture.wrapS = THREE.RepeatWrapping;
texture.wrapT = THREE.RepeatWrapping;
```

### 4.2 Trail Implementation and Draw-Call Reduction

**NEVER** spawn a new `THREE.BoxGeometry` every frame — this causes catastrophic GPU performance degradation.

**Method A — Instanced Rendering:**
```javascript
const trailMesh = new THREE.InstancedMesh(segmentGeometry, material, 10000);
// Per frame: update transformation matrix at current index
trailMesh.setMatrixAt(index, matrix);
trailMesh.instanceMatrix.needsUpdate = true;
// Single draw call for all 10,000 segments
```

**Method B — Dynamic BufferGeometry:**
```javascript
const geometry = new THREE.BufferGeometry();
const positions = new Float32Array(MAX_VERTICES * 3);
geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
// Per frame: update positions array, then:
geometry.attributes.position.needsUpdate = true;
```

### 4.3 Lighting Constraints and Post-Processing (Bloom)

**Avoid:** Dozens of `THREE.PointLight` or `THREE.SpotLight` objects — exceeds shader instruction limits.

**Optimal approach:**
- Use `THREE.MeshBasicMaterial` for all trail geometries (ignores lighting, renders fast, appears naturally emissive)
- Integrate `EffectComposer` with `UnrealBloomPass` for cinematic neon glow
- Scene lighting restricted to:
  - 1x `THREE.AmbientLight` for base visibility
  - 1x low-intensity `THREE.DirectionalLight` for subtle specular highlights on cycle chassis

---

## 5. Multiplayer Synchronization via Playroom Kit

Playroom Kit handles:
- Matchmaking and room creation
- State synchronization at 60Hz
- Mobile joystick overlays automatically

```javascript
import { insertCoin, onPlayerJoin, myPlayer, setState, getState } from "playroomkit";

await insertCoin({ gameId: "67typeshit" });
onPlayerJoin((player) => spawnCycle(player));
// Map keyboard input to state
setState("direction", currentDirection);
// Other clients receive updates automatically
```

No backend, no WebSocket server, no deployment friction.

---

## 6. Cultural Aesthetics: Integrating the "6 versus 7" Memetic Framework

### 6.1 Sociological Origins and the "Brainrot" Ecosystem

The "6 7" phenomenon originated from drill rap song "Doot Doot (6 7)" by Skrilla (released February 2025), paired virally on TikTok with LaMelo Ball highlights (height: 6'7"). It reached critical mass when the "67 Kid" (Maverick Trevillian) was filmed aggressively shouting it courtside with an alternating upward palm-weighing gesture.

The meme evolved into a broader "brainrot" aesthetic featuring:
- Hyper-saturated neon colors
- Bizarre pixel art
- "Italian Brainrot" motifs (green, white, red Italian flag colors)
- Numerological esoteric framework:
  - **6** = material world, logical paths, structure, the "Old Order"
  - **7** = spiritual realm, fluidity, chaos, absolute transformation

### 6.2 Faction Design

| Faction | Concept | WebGL Visual Style | Trail Behavior |
|---|---|---|---|
| **Team 6** | The Material Order / Logic | Deep digital greens + stark whites (Italian Brainrot motifs). Rigid, structured. | Hard 90-degree corners. Tight, geometrically perfect bloom glow. |
| **Team 7** | Chaos / Spiritual Transformation | Saturated neon reds + high-contrast blacks. Fluid, aggressive. | Custom vertex shaders with slight procedural distortion/wave functions implying instability. |

### 6.3 UI and Interactive Elements

- **"Game Over" → "Aura Lost"**
- **High Score → "Sigma"**
- Glitch-art CSS animations, retro pixel fonts
- Near-miss (< 10% rubber remaining) flashes **"6-7!"** graphic on screen

**"6-7" Ability Mechanic:**
- Triggered at a point threshold after destroying opponents
- Cycle's 3D side-shields oscillate up and down (mirroring the hand gesture)
- Grants temporary invulnerability to rubber depletion
- Allows wall-grinding for seconds — massive meme-driven tactical advantage

---

## 7. Technical Execution: Phase-by-Phase Prompt Sequence

### Phase 1 — Infrastructural Scaffolding
```
Initialize a vanilla JavaScript Vite project. Set up a basic Three.js scene utilizing a WebGLRenderer,
PerspectiveCamera, and OrbitControls. Ensure the renderer is appended directly to the DOM without loading
spinners. Crucially, embed the Vibe Jam 2026 widget script
<script async src="https://vibej.am/2026/widget.js"></script> in the index.html head.
Establish a robust window resize event listener to update the camera frustum.
Do not import any external 3D model loaders.
```

### Phase 2 — Procedural Environment Generation
```
Create an ES6 class named Arena. Generate a 1000x1000 floor unit using THREE.PlaneGeometry.
Do not load .png or .jpg image files. Instead, use the HTML5 Canvas API to programmatically draw a
neon green and red grid pattern. Convert this canvas to a THREE.CanvasTexture, set its wrap properties
to THREE.RepeatWrapping, and apply it to a THREE.MeshBasicMaterial. Add a continuous bounding wall
around the arena perimeter.
```

### Phase 3 — The Light Cycle and Rendering Pipeline
```
Create a Cycle class. Build a minimalist motorcycle shape strictly using combined Three.js primitives
(CylinderGeometry and BoxGeometry) added to a THREE.Group. Implement the EffectComposer with an
UnrealBloomPass for post-processing. Ensure the cycle chassis uses a MeshStandardMaterial reacting to
a low-intensity DirectionalLight, but ensure the wheels and the trail utilize MeshBasicMaterial so they
emit a fierce, unlit glow under the bloom pass.
```

### Phase 4 — Grid Logic and The 'Rubber' Engine
```
Implement continuous forward translation for the Cycle within the rendering loop. Bind the Left and
Right arrow keys to strictly rotate the cycle's velocity vector by 90 degrees, incorporating a 100ms
turn delay to prevent instant reversals. Implement the Armagetron 'Rubber' mechanic: utilize
THREE.Raycaster to detect impending collisions with a trail or wall. Upon imminent collision, halt
forward positional translation but do not instantly destroy the object. Instead, deplete a 'rubber'
float variable over delta time. If the user executes a valid turn before rubber hits 0, they survive.
If rubber hits 0, trigger a visual particle explosion and set the state to dead.
```

### Phase 5 — The Optimized Trail Data Structure
```
Under no circumstances should you instantiate new Mesh objects every frame to build the trail.
Implement the cycle trail by allocating a single continuous THREE.BufferGeometry with a large,
pre-allocated Float32Array for positional vertices. Update the vertex array continuously based on the
cycle's rear coordinates, and flag needsUpdate = true. Alternatively, utilize THREE.InstancedMesh to
render the trail segments in a single draw call.
```

### Phase 6 — The "6 vs 7" Thematic Pass
```
Refactor the player instantiation to split entities into Team 6 and Team 7. Apply a strict Neon
Green/Stark White hexadecimal palette to Team 6 materials, and a Neon Red/Black palette to Team 7
materials to match the 'Italian Brainrot' aesthetic. Build an HTML overlay utilizing a retro pixel font.
When a player executes a near-miss (surviving a wall collision with less than 10% rubber remaining),
flash a '6-7!' graphic on screen.
```

### Phase 7 — Webring Portal Integration
```
Upon initialization, parse window.location.search. If a username or color parameter exists within the
URL, parse it and apply it to the instantiated player's properties. Create a physical 3D portal mesh in
the center of the arena using a spinning TorusGeometry. If the player's bounding box intersects the
portal, immediately execute:
window.location.href = 'https://vibej.am/portal/2026?username=' + player.name
to conform to the Vibe Jam portal system rules.
```

---

## 8. Strategic Conclusion

The 2026 Vibe Coding Game Jam represents a pivotal moment in software engineering where traditional barriers between conceptual game design, syntax authoring, and executable software are dissolved by large language models.

Key pillars of success:
1. **Zero-loading-screen compliance** — 100% procedural geometry and canvas textures
2. **90% AI generation** — strict prompt layering and `.cursorrules` enforcement
3. **Armagetron physics fidelity** — rubber system, proximity acceleration, turn delay implemented mathematically
4. **Optimized rendering** — `InstancedMesh` / `BufferGeometry` trails, `MeshBasicMaterial` + bloom
5. **Playroom Kit** multiplayer — serverless synchronization at 60Hz, zero backend
6. **"6 vs 7" cultural resonance** — Italian Brainrot palette, brainrot UI language, meme-driven gameplay mechanic
7. **Vibeverse integration** — portal system for webring compliance

By layering robust, highly optimized technical architecture with the chaotic, culturally resonant aesthetics of the "6 vs 7" memetic phenomenon, the resulting application will perform at 60FPS in any standard browser while perfectly capturing the disruptive, viral energy the Vibe Jam seeks to champion.

---

*Generated for the 67TYPESHIT project — April 2026*
