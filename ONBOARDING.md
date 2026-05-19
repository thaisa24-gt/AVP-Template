# Onboarding: Building Data Visualisations for Apple Vision Pro

Welcome. This guide will help you develop for the Apple Vision Pro using WebXR. Read it top to bottom the first time — it's about 25 minutes. After that, keep it open as a reference.

---

## 1. What you're working with

This template is a pre-wired Three.js WebXR project. The hard parts of AVP
development are already kinda solved or at least you can build from this to have a more robust interaction framework:

- **Cross-platform input** — AVP and Meta Quest behave very differently at the
  input layer. The template hides that behind a single consistent API.
- **Hand tracking** — all 25 joints per hand, curl detection, pinch detection.
- **Wrist UI** — a canvas panel anchored to the user's left wrist for in-world controls.
- **HUD** — a debug billboard that shows you live input state while developing.
- **Locomotion** — gesture-based and thumbstick-based movement through the scene.

Your job is to add the data and the visualisation. Everything else is plumbing that
already works.

The code lives in `src/`. You will mostly work in `src/main.js`.
You will not need to touch anything in `src/xr/` or `src/ui/` unless you want
to extend those systems.

---

## 2. Environment setup

**Prerequisites:** Node.js 18+ and npm.

```bash
cd webxr-avp-template
npm install
npm run dev
```

Open `https://localhost:5173` in Chrome (accept the self-signed certificate
warning — this is expected). You should see a dark scene with a rotating blue
cube and an orbit camera on mouse drag. If you see that, setup is working.

### Testing on a physical Apple Vision Pro

AVP only runs WebXR in **Safari on visionOS**. This means your dev machine
and the AVP must be on the same local network.

WebXR requires HTTPS, and the template already has this configured —
`@vitejs/plugin-basic-ssl` is installed and enabled in `vite.config.js`.
Just run the dev server as normal:

```bash
npm run dev
```

Your terminal will print a local network URL like `https://192.168.x.x:5173`.
On the AVP, open Safari, navigate to that URL, accept the certificate warning,
and tap "Enter VR".

> If you don't have a physical AVP yet, use the **Immersive Web Emulator**
> browser extension for Chrome. It simulates hand tracking and lets you test
> the input system on your desktop. Install it from the Chrome Web Store
> before your first device session.

---

## 3. The scene at a glance

Open `src/main.js`. The file is structured in numbered sections with comments.
Here is what each section does and whether you will touch it:

| Section | What it does | Do you edit this? |
|---|---|---|
| 1. Scene | Creates renderer, camera, lights | Rarely — change fog/background colour |
| 2. XR Systems | Sets up session, input, hand tracking, locomotion | No |
| 3. UI Systems | Creates HUD, wrist panel, debug panel | Add wrist controls here |
| 4. Demo Scene | Floor, grid, cube, pillars | **Yes — replace with your content** |
| 5. Wrist UI Controls | Adds sliders and toggles to the wrist panel | **Yes — add your controls here** |
| 6. Desktop Debug Panel | dat.gui for desktop tweaking | **Yes — add your params here** |
| 7. Controller Models & Raycasting | Sets up Quest controller visuals and raycast | Extend for new interactables |
| 8. XR Session Events | Runs when the session starts/ends | Add session-start setup here |
| 9. HUD Initial State | HUD visibility flag | Leave as-is |
| 10. Render Loop | Per-frame update logic | **Yes — update your objects here** |
| 11. HUD Content Builder | Formats what appears on the debug HUD | Extend to show your data |

Your data visualisation work primarily happens in **sections 4, 5, 6, 10, and 11**.

---

## 4. How the scene graph works

This is the single most important thing to understand before writing any code.
Objects placed in the wrong part of the graph will either drift from the user's
hands or teleport when the user moves.

```
THREE.Scene
├── Your static world geometry (floor, axes, data objects)
├── HandTracker debug meshes    ← stays with the user's hands
├── WristUI panel               ← stays at the user's left wrist
│
└── locomotion.dolly            ← the "user's body" — moves when navigating
    ├── camera
    │   └── HUD billboard       ← always 85 cm in front of the eyes
    ├── Controller ray spaces
    └── Controller grip models
```

**Rule:** data visualisation objects go directly into `scene`.
They do not go inside `locomotion.dolly`.
The user navigates to them — the objects don't follow the user.

If you want a label or annotation to follow an object regardless of where the
user moves, parent it to that object in `scene`. Still not inside the dolly.

The only things inside the dolly are the camera, controller models,
and things that represent the user's own body reaching out into the world.

---

## 5. Placing your data in space

Replace the demo cube in section 4 with your visualisation. A few spatial
conventions that work well on AVP:

**Comfortable viewing distance:** 1.0 – 3.0 metres in front of the user.
The template starts the camera at `(0, 1.6, 3)`, so place your main content
around `z = -1.5` to `z = -2.5` and `y = 0.8` to `y = 1.8`.

**Scale:** one Three.js unit = one metre in WebXR. A data point the size of a
golf ball is `~0.04` units radius. A bar in a bar chart might be `0.05` wide and
`0.5` tall. Err on the larger side — things feel smaller in XR than on screen.

**Orientation:** Y is up. The floor is at `y = 0`. Eye height is `y = 1.6`.
A table-like layout works well: flat arrangement at `y = 0.9`, spread across
`x = -1.0` to `x = 1.0`, `z = -1.0` to `z = -2.0`.

**Legibility:** text rendered as `TextGeometry` or a canvas-texture plane
needs to be at least `0.03` units tall to read comfortably at arm's length.
Keep labels facing the user (billboard them, or just face them toward `z = +`).

---

## 6. Making data points selectable

The template's raycasting is in the `handleControllerRaycast` function
(section 7 in `main.js`). The `interactables` array is what gets hit-tested.

To make your data objects selectable:

```js
// 1. Create a mesh for your data point
const point = new THREE.Mesh(
  new THREE.SphereGeometry(0.04),
  new THREE.MeshStandardMaterial({ color: 0xff8800 }),
);
point.position.set(x, y, z);
point.userData.datum = { label: 'Sales Q1', value: 42700 }; // attach your data
scene.add(point);

// 2. Register it as interactable
interactables.push(point);
```

Then extend `handleControllerRaycast` to react to a hit:

```js
function handleControllerRaycast(controller) {
  tempMatrix.identity().extractRotation(controller.matrixWorld);
  raycaster.ray.origin.setFromMatrixPosition(controller.matrixWorld);
  raycaster.ray.direction.set(0, 0, -1).applyMatrix4(tempMatrix);

  const hits = raycaster.intersectObjects(interactables, true);
  if (hits.length > 0 && controller.userData.isSelecting) {
    const datum = hits[0].object.userData.datum;
    if (datum) {
      // Show it on the HUD, update a label, trigger an animation, etc.
      selectedDatum = datum;
    }
  }
}
```

### Pinch selection on AVP

On AVP there are no physical controllers, so the controller raycast won't fire.
For AVP, selection comes through `inputs.pinch`. The pinch source's `targetRaySpace`
is a gaze+hand-influenced ray you can use for hit testing:

```js
// In the XR frame block (section 10), after getLogicalInputs:
if (inputs.pinch && frame) {
  const pinchPose = frame.getPose(inputs.pinch.targetRaySpace, xrManager.refSpace);
  if (pinchPose) {
    raycaster.ray.origin.copy(pinchPose.transform.position);
    raycaster.ray.direction.set(0, 0, -1).applyQuaternion(
      new THREE.Quaternion().copy(pinchPose.transform.orientation)
    );
    const hits = raycaster.intersectObjects(interactables, true);
    if (hits.length > 0) {
      selectedDatum = hits[0].object.userData.datum;
    }
  }
}
```

> **Do not use `flags.selectRight` to detect AVP pinch.** On AVP, the transient
> pointer that fires select events has `handedness: "none"`, so neither
> `selectLeft` nor `selectRight` is set. Use `inputs.pinch !== null` instead.
> See the "Debugging Selection & Input" section in `README.md` for the full
> explanation with HUD examples.

---

## 7. The wrist UI as a data control panel

The wrist panel (left wrist, interacted with right-hand pinch) is ideal for
data-specific controls: filters, thresholds, time ranges, colour scales.

Add controls in section 5 of `main.js`:

```js
// Filter a value range
wristUI.addSlider('Min Value', 0, 100, 0, v => {
  filterMin = v;
  updateVisualisationFilter();
});

// Toggle a data layer
wristUI.addToggle('Show Outliers', true, on => {
  outlierGroup.visible = on;
});

// Animate across a time axis
wristUI.addSlider('Time', 0, data.length - 1, 0, v => {
  showTimeStep(Math.round(v));
});
```

Each slider becomes a draggable track on the wrist panel. The right hand's pinch
(thumb + index tip within 18 mm) drags the knob. Toggles flip on the leading
edge of a pinch.

Keep it to **3–4 controls maximum**. The panel is small (22 cm wide) and each
row is 5.5 cm tall. More than 4 rows becomes hard to use at wrist distance.

---

## 8. Showing data in the HUD

The HUD is a camera-relative billboard useful for displaying the currently
selected datum, data stats, or filter state. It is visible in all directions —
the user doesn't need to look at their wrist.

Extend `buildHUDLines()` at the bottom of `main.js`:

```js
function buildHUDLines(inputs, time) {
  const lines = [];

  // Your data-specific output:
  if (selectedDatum) {
    lines.push(`Selected: ${selectedDatum.label}`);
    lines.push(`Value: ${selectedDatum.value.toLocaleString()}`);
    lines.push(`Category: ${selectedDatum.category}`);
    lines.push('');
  }

  // Keep the input diagnostics during development:
  lines.push(`Pinch: ${inputs.pinch ? '●' : '○'}  L:${lType}  R:${rType}`);

  return lines;
}
```

Turn off the HUD in production by calling `hud.setVisible(false)` or removing
the call from the render loop.

---

## 9. The development loop

**Iterate fast on desktop first.** The dat.gui panel and OrbitControls let you
adjust positions, colours, and scale without putting on a headset. Use the
Immersive Web Emulator extension to simulate hand input when you need to test
the interaction model.

**Test on device frequently.** Things that look good in a flat browser window
often need scale and position adjustments in XR. Plan for at least one physical
device session per feature.

**The HUD is your `console.log`.** Use `buildHUDLines()` to surface any state
you would otherwise `console.log`. On AVP, you cannot see the browser console
while in XR. The HUD is the only window into runtime state you have.

```js
// Use the HUD as a live debugger
lines.push(`dataLoaded: ${data ? data.length + ' points' : 'loading…'}`);
lines.push(`filterMin: ${filterMin.toFixed(1)}`);
lines.push(`fps: ${(1 / dt).toFixed(0)}`);
```

**Locomotion toggle.** If your users need to stand still and interact with data
at close range, set `locomotion.enabled = false` when they are near an
interactive object to prevent accidental movement. Re-enable it when they
step back.

---

## 10. Performance checklist

AVP runs at a high refresh rate (90–120 Hz). Dropped frames are noticeable.

- **Merge static geometry** — if you have hundreds of data points that don't
  move, use `THREE.InstancedMesh` instead of individual meshes. A scatter plot
  of 1000 points should be one `InstancedMesh(sphereGeom, mat, 1000)`, not 1000
  separate `Mesh` objects.

- **Avoid per-frame allocations** — do not create `new THREE.Vector3()` inside
  the render loop. Allocate once outside the loop and reuse with `.set()`.

- **Canvas textures** — `WristUI` and `HUD` use canvas textures. Setting
  `texture.needsUpdate = true` uploads to the GPU. Only do this when content
  actually changes, not every frame.

- **Geometry disposal** — if you rebuild your visualisation on data update,
  call `mesh.geometry.dispose()` and `mesh.material.dispose()` on the old
  objects before replacing them.

- **Shadows** — the template enables shadow maps. For large datasets with many
  meshes, consider disabling `castShadow` on data point objects (only the floor
  and large structural objects need to receive shadows).

---

## 11. Quick-reference card

| Task | Where | How |
|---|---|---|
| Add a data object to the scene | `main.js` section 4 | `scene.add(mesh)` |
| Make it selectable | `main.js` section 7 | `interactables.push(mesh)` |
| Add a wrist UI control | `main.js` section 5 | `wristUI.addSlider(…)` |
| Show selected data on HUD | `main.js` section 11 | extend `buildHUDLines()` |
| Add a desktop tweak | `main.js` section 6 | `panel.addFolder(…)` |
| Detect AVP pinch | render loop | `if (inputs.pinch !== null)` |
| Read a hand joint position | render loop | `handTracker.getJointPose(…)` |
| Freeze movement during interaction | anywhere | `locomotion.enabled = false` |
| 1000+ data points efficiently | section 4 | `THREE.InstancedMesh` |
| Debug live state in XR | section 11 | add lines to `buildHUDLines()` |
| Hide debug tools for demo | anywhere | `hud.setVisible(false)` + `panel.setVisible(false)` |

---

## 12. Before your first device session

Run through this checklist before putting on the headset:

- [ ] `npm run dev` starts without errors
- [ ] The scene renders on desktop at `https://localhost:5173` (cube visible, orbit works)
- [ ] You know the `https://192.168.x.x:5173` local network URL printed in the terminal
- [ ] On Safari (visionOS), WebXR requires the setting: **Settings → Apps → Safari → Advanced → Feature Flags → WebXR Device API** — confirm it is enabled
- [ ] The HUD is visible (`showHUD: true` in the debug panel)
- [ ] You have read the "Debugging Selection & Input" section in `README.md` once

Good luck.
