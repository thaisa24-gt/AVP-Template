# WebXR AVP Template

A production-ready starter template for building WebXR experiences targeting
**Apple Vision Pro** and **Meta Quest**, built on [Three.js](https://threejs.org/)
and bundled with [Vite](https://vitejs.dev/).

Extracted and generalised from two real-world projects:
- [pn-apv-2](https://github.com/ThaisAlvarenga/pn-apv-2/tree/main) — wrist slider, hand-gesture locomotion, dolly system, dat.gui
- [avp-interaction-map](https://github.com/ThaisAlvarenga/avp-interaction-map) — unified AVP/Quest input adapter, HUD, joint-access abstraction

---

## Features

| Feature | Description |
|---|---|
| **Cross-platform input** | Normalises AVP's transient-pointer model and Meta Quest's controller/hand model into one consistent API |
| **Hand tracking** | 25-joint tracking, per-finger curl detection, palm orientation, pinch distance |
| **Gesture locomotion** | Fist-forward gesture (4 fingers curled) moves the user; thumb-curl rotates |
| **Controller locomotion** | Left thumbstick → forward/strafe, right thumbstick → yaw |
| **Wrist UI** | Canvas-based panel anchored to the left wrist; sliders and toggles via right-hand pinch |
| **Gaze cursor** | Red crosshair in world space showing where the user is looking; uses eye tracking on AVP with camera-forward fallback |
| **Camera HUD** | Billboard info panel attached to the camera, redrawn every frame |
| **Debug visualisation** | Wireframe boxes at all 25 hand joints, colour-coded by hand and curl state |
| **dat.gui panel** | Desktop parameter tweaking for rapid iteration |
| **Shadow-mapped lighting** | Directional sun + ambient + hemisphere fill |
| **Vite build** | Fast dev server, HMR, production bundle, and optional GitHub Pages deploy |

---

## Quick Start

```bash
# 1. Clone / copy the template
cd webxr-avp-template

# 2. Install dependencies
npm install

# 3. Start the dev server
npm run dev
```

Open `https://localhost:5173` in your browser (the dev server always runs over
HTTPS — accept the self-signed certificate warning on first load).

- **Desktop:** drag to orbit, scroll to zoom.
- **XR:** click the *Enter VR* button. On AVP, use Safari on visionOS.
- **Physical headset on your local network:** use the `https://192.168.x.x:5173`
  URL printed in the terminal — no extra setup needed.

---

## Project Structure

```
webxr-avp-template/
├── src/
│   ├── main.js                  Entry point — wires all modules, demo scene
│   ├── scene/
│   │   └── SceneSetup.js        Renderer, camera, lights, animation loop
│   ├── xr/
│   │   ├── XRSessionManager.js  Session lifecycle, reference spaces
│   │   ├── InputAdapter.js      AVP / Quest input normalisation
│   │   ├── HandTracker.js       25-joint tracking, curl, palm, debug meshes
│   │   └── Locomotion.js        Dolly-based movement (controller + gesture)
│   └── ui/
│       ├── WristUI.js           Left-wrist canvas UI (sliders, toggles)
│       ├── HUD.js               Camera-relative info billboard
│       ├── GazeCursor.js        World-space gaze crosshair (eye tracking / head fallback)
│       └── DebugPanel.js        dat.gui wrapper
├── index.html
├── index.css
├── package.json
└── vite.config.js
```

---

## Module API Reference

### SceneSetup

```js
import { SceneSetup } from './scene/SceneSetup.js';

const setup = new SceneSetup(document.getElementById('app'));
const { scene, camera, renderer, orbit } = setup;

setup.start((dt, frame, time) => {
  // dt    — delta time in seconds
  // frame — XRFrame (non-null only in XR), or null on desktop
  // time  — total elapsed seconds
  renderer.render(scene, camera);
});

setup.stop(); // tears down the loop
```

**Notes:**
- The camera is **not** added to the scene by `SceneSetup`. `Locomotion` reparents it
  to its dolly group. `OrbitControls` still work correctly on desktop.
- `orbit.enabled` is set to `false` automatically while in an XR session.
- The renderer and camera are sized to the container element using a `ResizeObserver`,
  so the canvas always fills its CSS box correctly even inside a page layout.

---

### XRSessionManager

```js
import { XRSessionManager } from './xr/XRSessionManager.js';

const xrManager = new XRSessionManager(renderer);
document.body.appendChild(xrManager.createButton());

xrManager.onSessionStart((session, refSpace) => {
  // refSpace is 'local-floor' — use for all joint / pose queries
});
xrManager.onSessionEnd(() => { /* cleanup */ });

// During the session:
xrManager.session;        // XRSession | null
xrManager.refSpace;       // XRReferenceSpace | null  (local-floor)
xrManager.viewerRefSpace; // XRReferenceSpace | null  (viewer)
```

`createButton()` requests three optional features:

| Feature | Purpose |
|---|---|
| `hand-tracking` | Joint data for all 25 joints per hand |
| `eye-tracking` | Gaze pose via `frame.getEyePose()`; used by `GazeCursor`. On AVP this maps to the device's built-in eye tracking. The browser may show a one-time permission prompt on session start. |

---

### InputAdapter

```js
import { InputAdapter } from './xr/InputAdapter.js';

const adapter = new InputAdapter();
xrManager.onSessionStart(session => adapter.bind(session));

// Inside the animation loop:
const inputs = adapter.getLogicalInputs(session);
//  inputs.hands.left  — XRInputSource with .hand joints, or null
//  inputs.hands.right — XRInputSource with .hand joints, or null
//  inputs.left        — primary left  source (hand preferred over controller)
//  inputs.right       — primary right source
//  inputs.pinch       — source currently in a select / pinch state
//  inputs.controllers — all non-hand sources (Quest controllers, AVP transient)

const flags = adapter.getFlags();
//  flags.selectLeft   / selectRight   — boolean
//  flags.squeezeLeft  / squeezeRight  — boolean

adapter.isPinching(source); // true while source is pinching
```

#### AVP vs Quest input model

| Platform | Persistent hand sources | Select events | Transient pointer |
|---|---|---|---|
| **Meta Quest (controllers)** | — | On controller source | — |
| **Meta Quest (hand tracking)** | ✅ with joints | On hand source | — |
| **Apple Vision Pro** | ✅ with joints, **never** fire select | — | Created per-pinch, `targetRayMode: "transient-pointer"`, `handedness: "none"` |

`getLogicalInputs()` hides all of this behind a uniform shape.

---

### HandTracker

```js
import { HandTracker, HAND_JOINT_NAMES, PINCH_THRESHOLD_M } from './xr/HandTracker.js';

// IMPORTANT: parent must be the locomotion dolly, not the scene.
// Joint poses come from local-floor space (= dolly-local space).
// See "Locomotion & the Dolly" for why this matters.
const tracker = new HandTracker(locomotion.dolly);

// Every XR frame:
tracker.update(frame, refSpace, session);

// Read state:
const curls = tracker.getCurls('left');
// { thumb: boolean, index: boolean, middle: boolean, ring: boolean, pinky: boolean }

const palm = tracker.getPalmOrientation('right'); // 'up' | 'down' | 'side'

const dist = tracker.getPinchDistance(frame, refSpace, 'right'); // metres
const pinching = dist < PINCH_THRESHOLD_M;

// Get a specific joint pose:
const src  = tracker.getHandSource('left');
const pose = tracker.getJointPose(frame, refSpace, src.hand, 'index-finger-tip');

// Debug visualisation (wireframe boxes at all joints):
tracker.setDebugVisible(true);
tracker.setEnabled(false); // pause tracking
```

**Curl thresholds** (metres, tuned from real AVP + Quest 3 testing):

| Finger | Threshold |
|---|---|
| Thumb | 0.085 m |
| Index | 0.065 m |
| Middle | 0.055 m |
| Ring | 0.055 m |
| Pinky | 0.050 m |

---

### Locomotion

```js
import { Locomotion } from './xr/Locomotion.js';

// Locomotion must be created first — it reparents the camera to its dolly.
const loco = new Locomotion(camera, scene);
// camera is now a child of loco.dolly

// After session starts:
loco.attachControllers(renderer);

// Every XR frame:
loco.update(dt, session, handTracker);

// Tuning:
loco.moveSpeed      = 1.4;  // m/s
loco.strafeSpeed    = 1.0;  // m/s
loco.rotationSpeed  = 1.2;  // rad/s (thumbstick)
loco.thumbTurnSpeed = 1.0;  // rad/s (gesture)
loco.enabled        = false; // freeze all movement

loco.reset(); // teleport to origin
```

**Gestures:**

| Gesture | Action |
|---|---|
| Right fist (4 fingers curled) | Move forward |
| Left fist (4 fingers curled) | Move backward |
| Left thumb curl (alone) | Rotate left |
| Right thumb curl (alone) | Rotate right |
| Left thumbstick Y | Forward / backward |
| Left thumbstick X | Strafe |
| Right thumbstick X | Yaw rotation |

---

### Locomotion & the Dolly — How It Works

This is the most important architectural concept in the template. Getting it wrong
causes objects to freeze in place or drift when the user moves.

#### The Problem

In XR, the camera position is determined by two independent things:

1. **Physical tracking** — where the headset actually is in the room right now
2. **Virtual position** — where in the virtual scene the user should be standing

These cannot both live in the same variable. If you tried to translate the camera
directly when the user presses a thumbstick, the WebXR renderer would overwrite it
immediately with the headset's tracked position.

#### The Dolly Solution

The template separates the two with a **dolly** (`Locomotion.dolly`, a `THREE.Group`):

```
THREE.Scene
└── dolly (Group)          ← we translate THIS for virtual locomotion
    └── camera             ← WebXR renderer positions this within the dolly
                             based on the headset's physical tracking
```

When the user moves with a thumbstick, we translate `dolly.position`. The camera,
being a child of the dolly, inherits the offset. The WebXR renderer then sets the
camera's local position within the dolly to match the headset's physical tracking.
The user's final world position is: `dolly.position + (physical tracking offset)`.

#### The local-floor Reference Space

All WebXR joint poses and viewer poses are returned in the **local-floor** reference
space — a coordinate frame anchored to the floor where the session started.

The critical insight:

> **local-floor coordinates = dolly-local coordinates**

At session start the dolly is at the scene origin, so local-floor and world space
are identical. After locomotion the dolly has moved, but joint poses are still in
local-floor. If you set a joint mesh's `.position` to the joint's local-floor
coordinates, and the mesh is a **child of the dolly**, it appears at exactly the
right world-space position:

```
world position of mesh = dolly.matrixWorld × (local-floor position)
```

That is precisely what happens when the mesh is a dolly child.

#### Why HandTracker and WristUI Must Be Dolly Children

If you parent them to the scene instead:

```
world position of mesh = scene.matrixWorld × (local-floor position)
                       = local-floor position          (scene is identity)
```

At session start this is correct. But once the dolly moves (thumbstick or gesture),
`local-floor position ≠ world position` and the meshes freeze at their original
location in world space — the user walks away from their own hands.

The fix: always construct `HandTracker` and `WristUI` with the dolly as parent:

```js
const locomotion  = new Locomotion(camera, scene);
const handTracker = new HandTracker(locomotion.dolly); // ✅ dolly, not scene
const wristUI     = new WristUI(locomotion.dolly);     // ✅ dolly, not scene
```

#### The Interaction Space Consequence

Because joint poses are in dolly-local (= local-floor) space, any code that
projects a joint position through a Three.js `.matrixWorld` (which is in scene
world space) must first lift the joint position into world space via the dolly's
own world matrix:

```js
// ip — XRRigidTransform position in local-floor space
const worldPos = new THREE.Vector3(ip.x, ip.y, ip.z)
  .applyMatrix4(locomotion.dolly.matrixWorld); // dolly-local → world
// Now worldPos can be compared / projected using matrixWorld values
```

`WristUI` does exactly this for its slider hit detection. Without the transform,
interactions fail after any locomotion because the coordinate spaces diverge.

---

### WristUI

```js
import { WristUI } from './ui/WristUI.js';

// IMPORTANT: parent must be the locomotion dolly, not the scene.
const ui = new WristUI(locomotion.dolly);

ui.addSlider('Speed', 0.1, 5.0, 1.4, value => { loco.moveSpeed = value; });
ui.addToggle('Audio',  true,          on    => { audio.enabled  = on; });

// Every XR frame:
ui.update(frame, refSpace, inputs.hands.left, inputs.hands.right);

// Read / set a value:
const speed = ui.getValue('Speed'); // number | boolean | undefined
ui.setValue('Speed', 2.0);          // set without firing onChange

// HUD diagnostics (see "Debugging the Wrist UI"):
const dbg = ui.getDebugState();
// { visible: boolean, pinching: boolean, pinchDistMm: number|null }
```

The panel is anchored to the **left wrist** (joint pose from local-floor space)
and interacted with by **right-hand pinch** (thumb ↔ index-fingertip < 18 mm).

**Panel layout constants:**
- Physical width: 22 cm
- Row height: 5.5 cm per control
- Panel tilt: −63° toward the user
- Slider track occupies 30–90% of panel width (U axis)
- Maximum recommended controls: 3–4 rows

---

### HUD

```js
import { HUD } from './ui/HUD.js';

const hud = new HUD(camera); // plane parented to camera

hud.draw('My App', [
  'Line one',
  'Line two',
]);

hud.setVisible(false); // hide in production
```

The HUD is always rendered on top (`depthTest: false`, `renderOrder: 999`).
It sits 85 cm in front of the camera at a slight downward offset.
It is best used for input-state and application-state diagnostics during development.
**On AVP you cannot see the browser console while in XR — the HUD is your only
window into runtime state.**

---

### GazeCursor

```js
import { GazeCursor } from './ui/GazeCursor.js';

// Added to scene (not dolly) — it is a world-space object
const cursor = new GazeCursor(scene, {
  armLen: 0.025,   // half-arm length in metres
  armW:   0.003,   // arm width in metres
  dotR:   0.003,   // centre-dot radius
  color:  0xff3333 // cross colour (default red)
});
cursor.setVisible(true);

// Preferred: eye tracking (AVP)
// eyePose is in local-floor (= dolly-local) space; dollyMatrixWorld lifts it to world
const eyePose = frame.getEyePose?.(refSpace) ?? null;
if (eyePose) {
  locomotion.dolly.updateWorldMatrix(true, false);
  cursor.updateFromEyePose(eyePose, locomotion.dolly.matrixWorld, gazeTargets);
}

// Alternative: eye pose in viewer space (some runtimes prefer this)
const eyePoseV = frame.getEyePose?.(xrManager.viewerRefSpace) ?? null;
if (eyePoseV) {
  camera.updateWorldMatrix(true, false);
  cursor.updateFromEyePoseViewerSpace(eyePoseV, camera.matrixWorld, gazeTargets);
}

// Fallback: camera forward direction (head orientation)
cursor.update(camera, gazeTargets);

cursor.dispose(); // free GPU resources when done
```

The cursor always renders on top of everything (`depthTest: false`, `renderOrder: 999`).
Internally it raycasts against the `gazeTargets` array and places itself at the first
intersection, or at a default distance of 2 m if nothing is hit.
All scratch objects (`Raycaster`, `Vector3`, `Quaternion`) are allocated once in the
constructor — no per-frame garbage.

---

### DebugPanel

```js
import { DebugPanel } from './ui/DebugPanel.js';

const panel = new DebugPanel('My App');
const params = { speed: 1.4, color: '#4488ff', wireframe: false };

panel.addFolder('Settings', params, [
  { key: 'speed',     min: 0.1, max: 5.0, step: 0.1 },
  { key: 'color' },
  { key: 'wireframe' },
], () => applyParams(params));

panel.addButton('Reset', () => loco.reset());
panel.setVisible(false); // hide for production
```

---

## Scene Graph

Understanding which objects belong in which part of the graph is critical.
Objects in the wrong place will either freeze in world space when the user
navigates or follow the user when they should stay fixed in the world.

```
THREE.Scene
├── Lights (ambient, directional, hemisphere)
├── Floor, static world geometry, data objects
├── GazeCursor._group          ← world-space object; must be in scene, not dolly
│
└── Locomotion.dolly           ← moves as the user navigates (thumbstick/gesture)
    ├── Camera
    │   └── HUD._mesh          ← always 85 cm in front of the eyes
    ├── HandTracker._debugRoots ← joint poses are dolly-local; must be dolly child
    ├── WristUI._root           ← wrist pose is dolly-local; must be dolly child
    ├── XR controller ray spaces
    └── XR controller grip spaces
        └── Controller 3D models
```

**Rules:**
- Your data / world objects → directly in `scene`
- Anything whose position comes from a WebXR joint or viewer pose → child of `dolly`
- Anything that should always be in front of the eyes → child of `camera`
- `GazeCursor` → child of `scene` (it is a world-space target, not user-relative)

See [Locomotion & the Dolly](#locomotion--the-dolly--how-it-works) for the full
explanation of why joint-derived objects must be dolly children.

---

## Eye Tracking on Apple Vision Pro

AVP uses eye tracking as a primary input mechanism. In WebXR, gaze is exposed
through `frame.getEyePose(refSpace)` when the `eye-tracking` optional feature
is active.

### Enabling eye tracking

1. `XRSessionManager.createButton()` already requests `'eye-tracking'` as an
   optional feature — no code change needed.
2. On first session start, Safari will display an **"Allow eye tracking?"**
   permission prompt. Tap **Allow**.
3. If you previously dismissed the prompt, go to
   **Settings → Apps → Safari → Advanced → Feature Flags** and confirm that
   **WebXR Eye Tracking** is enabled. You may also need to reset site permissions
   under **Settings → Privacy & Security → Tracking**.

### HUD diagnostics for gaze

The HUD `Gaze src:` line tells you exactly what is happening:

| `Gaze src:` value | Meaning |
|---|---|
| `eye-local` | `getEyePose(local-floor)` returned data — cursor follows true eye gaze ✓ |
| `eye-viewer` | `getEyePose(viewerRefSpace)` returned data — cursor follows true eye gaze ✓ |
| `head(null)` | `getEyePose` exists but returned `null` — **eye-tracking feature not granted** |
| `head(no-fn)` | `frame.getEyePose` does not exist in this Safari/visionOS build |
| `off` | `showGazeCursor` is disabled in the debug panel |

When eye tracking is active, two additional lines appear showing the raw eye pose:

```
Gaze src: eye-local
  pos: 0.01  1.61  0.00     ← eye position in local-floor space (near head height)
  dir: 0.12 -0.03  0.71  0.69  ← gaze quaternion (changes as your eyes move)
```

If `Gaze src: eye-local` but the cursor still appears locked to the viewport
centre, look at the `dir:` quaternion while moving only your eyes (not your
head). If the numbers do not change, the runtime is returning head orientation
for eye tracking — a known limitation in some early visionOS builds.

### How `GazeCursor` handles the reference space

`frame.getEyePose()` can be called with any reference space. The template tries
two spaces in order, because different runtime versions prefer different spaces:

1. **`local-floor`** — eye pose in floor-anchored world coordinates. Transformed
   to world space via `dolly.matrixWorld` (accounts for virtual locomotion).
2. **`viewerRefSpace`** — eye pose relative to the headset. Transformed to world
   space via `camera.matrixWorld`.

The cursor falls back to camera-forward (head direction) only if both return `null`.

---

## Debugging Selection & Input

This section explains the exact XR input differences between Meta Quest and
Apple Vision Pro, what the template's HUD will show for each scenario, and what
`InputAdapter` does in each case.

### The platform split

On **Meta Quest** (controllers and hands), selection, pose, and button state are
all exposed on persistent `XRInputSource` objects per hand (L/R) with
`targetRayMode: "tracked-pointer"`. The same source that gives you joints also
gives you select events and gamepad button state.

On **Apple Vision Pro** (Safari / visionOS), hands are exposed as persistent
`XRInputSource` objects with joints, but selection is provided by a **separate
transient source** with `targetRayMode: "transient-pointer"`,
`handedness: "none"`, and no `.hand` joints. This transient source is created
only while the user is pinching, owns the `selectstart/selectend` events, and
disappears when the pinch ends.

Projects seeking cross-platform compatibility must therefore:

- Iterate over all `session.inputSources` rather than assuming `[0/1]` are controllers.
- Treat sources with `.hand` populated as **pose / joint providers**.
- Treat the `transient-pointer` source as the **selection provider** on visionOS.

`InputAdapter.getLogicalInputs()` implements exactly this mapping.

---

### What the HUD shows per scenario

Enable the HUD via the debug panel (`showHUD: true`).

#### Meta Quest — controllers, right trigger held

```
L: ctrl  R: ctrl  Pinch: ○
Sel L:□ R:■  Sqz L:□ R:□
```

Two persistent sources, `targetRayMode: "tracked-pointer"`. Right controller's
`gamepad.buttons[0].pressed` is `true`. `Sel R:■` is set. `inputs.pinch` is
the right controller source.

#### Meta Quest — hand tracking, right pinch

```
L: hand  R: hand  Pinch: ●
Sel L:□ R:■  Sqz L:□ R:□
R: [Timrp]  palm:down
```

Two persistent hand sources. The runtime synthesises `gamepad.buttons[0]` on
the hand source itself when pinching, so `selectstart` fires on `inputs.hands.right`.
`Sel R:■` is flagged.

#### Apple Vision Pro — right pinch (the interesting case)

```
L: hand  R: hand  Pinch: ●
Sel L:□ R:□  Sqz L:□ R:□
L: [timrp]  palm:side
R: [Timrp]  palm:down
Gaze src: eye-local
```

Three sources are present simultaneously:

| Source | Joints | Selects |
|---|---|---|
| Persistent right hand | ✅ | ✗ |
| Persistent left hand | ✅ | ✗ |
| Transient pointer (`handedness: "none"`) | ✗ | ✅ |

Because the transient source has `handedness: "none"`, **neither `selectLeft` nor
`selectRight` is flagged** — yet `Pinch: ●` shows. This is the key diagnostic
difference.

> **Key rule on AVP:** use `inputs.pinch !== null` to detect any pinch. Never
> use `flags.selectLeft/Right` — they will never fire.

---

### Quest vs AVP at a glance

| | Meta Quest controllers | Meta Quest hand tracking | Apple Vision Pro |
|---|---|---|---|
| Persistent sources | 2 controllers (L/R) | 2 hand sources (L/R) | 2 hand sources (L/R) |
| Joint data | ✗ | ✅ on hand sources | ✅ on hand sources |
| `selectstart` fires on | controller source | hand source | transient-pointer source |
| Transient source created | Never | Never | Per pinch |
| `targetRayMode` of selector | `tracked-pointer` | `tracked-pointer` | `transient-pointer` |
| Handedness of selector | L / R | L / R | `none` |
| `flags.selectLeft/Right` set | ✅ | ✅ | ✗ |
| `inputs.pinch` set | ✅ | ✅ | ✅ |

---

### Practical recommendations

```js
// ✅ Cross-platform — works on AVP and Quest
if (inputs.pinch !== null) { /* something is selecting */ }

// ✅ Also correct
const isPinching = inputAdapter.isPinching(inputs.right);

// ✅ For joint / pose access — always use inputs.hands, not inputs.pinch
//    inputs.pinch on AVP has no joints
const leftHand = inputs.hands.left;
if (leftHand?.hand) {
  const pose = handTracker.getJointPose(frame, refSpace, leftHand.hand, 'wrist');
}

// ⚠️  Quest only — never fires on AVP
if (flags.selectRight) { /* right-hand select */ }
```

**Do not index into `session.inputSources` by position.** On AVP, `[0]` and `[1]`
are the hands; the actual select source is `[2]`, the transient pointer.

---

## Debugging the Wrist UI

The HUD shows two lines of wrist UI diagnostics every frame:

```
WristUI: vis  act:○  dist:—        ← panel visible; no active touch; no distance
WristUI: vis  act:●  dist:14mm     ← finger is touching; pinch threshold (18 mm) met
R thumb↔idx: 14.2 mm ← PINCH       ← ← PINCH tag appears when < 18 mm
```

| HUD field | Meaning |
|---|---|
| `vis` / `hid` | Whether the left wrist is being tracked and the panel is visible |
| `act: ●` | The wrist UI detected a pinch and is processing interaction this frame |
| `dist:` | Right-hand thumb-to-index distance in millimetres as measured by WristUI |
| `R thumb↔idx:` | Same distance from `handTracker.getPinchDistance()` for cross-check |

**Checklist when sliders do not respond:**

1. HUD shows `WristUI: hid` → left hand is not being tracked. Check that hand
   tracking is enabled in the headset settings.
2. HUD shows `dist: —` while pinching → the right hand joints are not resolving.
   Check `R: hand` appears on the first HUD line.
3. HUD shows distance > 18 mm → bring thumb and index closer together. The
   threshold is intentionally tight to avoid accidental activation.
4. Distance reads < 18 mm but `act:○` → the index-finger-tip is not over the
   slider track area (U = 30–90% of panel width). Look directly at the slider
   track before pinching.
5. Interactions fail after moving around → coordinate-space transform issue. This
   is handled by the template: WristUI transforms joint positions through
   `dolly.matrixWorld` before projecting into panel-local space.

---

## Extending the Template

### Adding an interactive object

```js
// 1. Create the mesh
const orb = new THREE.Mesh(
  new THREE.SphereGeometry(0.15),
  new THREE.MeshStandardMaterial({ color: 0xff8800 }),
);
orb.position.set(0.6, 1.2, -1.5);
scene.add(orb);

// 2. Add to interactables (controller raycast) and gazeTargets (gaze cursor)
interactables.push(orb);
gazeTargets.push(orb);

// 3. Respond to selection in handleControllerRaycast() or via inputAdapter
```

### Adding a wrist UI control

```js
wristUI.addSlider('Brightness', 0, 1, 0.5, v => { light.intensity = v * 2; });
wristUI.addToggle('Shadows',   true,        on => { renderer.shadowMap.enabled = on; });
```

### Detecting pinch in your own code

```js
// Option A — via InputAdapter (session-event based, works on AVP)
const isPinching = inputAdapter.isPinching(inputs.right);

// Option B — via HandTracker (joint-distance based, works on all platforms)
const dist = handTracker.getPinchDistance(frame, refSpace, 'right');
if (dist < PINCH_THRESHOLD_M) { /* pinching */ }
```

### Reading a specific joint

```js
const src  = handTracker.getHandSource('right');   // XRInputSource | null
if (src?.hand) {
  const pose = handTracker.getJointPose(frame, refSpace, src.hand, 'index-finger-tip');
  if (pose) {
    const { x, y, z } = pose.transform.position; // in local-floor space (metres)
  }
}
```

### Using the gaze cursor with your own objects

Add your objects to `gazeTargets` in `main.js` so the cursor intersects them:

```js
const myMesh = new THREE.Mesh(geom, mat);
scene.add(myMesh);
gazeTargets.push(myMesh);  // cursor will now land on this object
```

---

## Serving over HTTPS

WebXR requires a secure context. `localhost` is always treated as secure, so
`npm run dev` works out of the box for desktop testing.

For access from a **physical headset on your local network**, HTTPS is already
enabled — `@vitejs/plugin-basic-ssl` is included in `devDependencies` and wired
up in `vite.config.js`. Just run:

```bash
npm run dev
```

Your terminal will print a local network URL such as `https://192.168.x.x:5173`.
Open that on the headset, accept the self-signed certificate warning, and proceed.

---

## Deployment

```bash
# Build a production bundle
npm run build       # output: dist/

# Deploy to GitHub Pages (requires gh-pages package + Pages enabled on the repo)
npm run deploy
```

GitHub Pages serves over HTTPS automatically — WebXR works without any extra
certificate configuration.

---

## Browser & Device Support

| Platform | Hand tracking | Controllers | Eye tracking | Notes |
|---|---|---|---|---|
| Apple Vision Pro (visionOS Safari) | ✅ | — | ✅ (permission required) | Uses transient-pointer for pinch |
| Meta Quest 3 / Pro | ✅ | ✅ | — | Hand tracking via headset settings |
| Meta Quest 2 | — | ✅ | — | No hand-tracking support |
| Chrome desktop (WebXR emulator) | Partial | Emulated | — | Good for rapid prototyping |
| Firefox Reality | Partial | ✅ | — | Index-based XRHand API |

---

## Credits

Template derived from:
- `pn-apv-2` — PN Junction WebXR visualisation (Marie Ow, extended with AVP hand tracking)
- `avp-interaction-map` — AVP/Quest input mapping and interaction reference

Built with [Three.js](https://threejs.org/) · Bundled with [Vite](https://vitejs.dev/)
