# 3D (three)

Use three only when the shape must rotate freely; for fixed-viewpoint solids with clean, textbook-illustration lines use isometric (`iso.md`). Once you pick three, decide where the geometry comes from: irregular ready-made shapes are **assets** (named nodes in a `.glb`, as in `model-viewer`); structural shapes that change during the explanation are **generated at runtime** from snapshot parameters, with each mesh named (as in `math-3d`, `molecule-3d`); when both occur, mix them. Whatever the source, everything after that is handled as named parts (see `createPartRegistry` below).

The platform's three is the WebGPU build; browsers without WebGPU fall back to WebGL2 on their own:

- `import * as THREE from 'three/webgpu'` (`from 'three'` gets the same copy); use `three/tsl` for node materials and custom shading.
- Hand the renderer to `createThreeHost(canvas, { label, draw })` (`@vizchat/widget-sdk/three`), the recommended way: it handles the init gate, on-demand frames (`scheduleFrame()`, no standing rAF loop),
  size (`resize(w, h)`, paired with `useElementSize`), readiness (`whenFrameDrawn()`, passed to `useSettledSource`) and release (`dispose()`); when neither backend is available
  `rendererReady` settles to `false`, `draw` receives `null`, and you say so on screen (`WidgetError`). To run your own render loop use `WebGPURenderer` directly and follow these points:
  `await renderer.init()` before the first frame — calling `render()` before that throws. The picture is truly drawn in the frame after init; that's what the platform's thumbnail captures.
  There is no `WebGLRenderer` (compiling reports `is not exported`).
- Once the content is in place (the model has loaded, the scene has been built for the first time), call `host.precompile(scene, camera)` once: the first time WebGPU draws a material it has to compile a render pipeline, and by default it does so synchronously on the first frame — the picture freezes and clicks get no response;
  `precompile` compiles in the background and draws once it is done, and readiness waits for it as usual. Later rebuilds that keep the same set of materials do not need it again (nothing is drawn while it compiles, so calling it every time makes animations stutter).
  If you run your own render loop, use `await renderer.compileAsync(scene, camera)`.
- A camera orbiting the origin (or any target point; see "Single-mesh models" below): `orbitCameraSchema({ limits, defaults })` builds the `config.camera` schema, `mergeOrbitCamera` writes `setCamera`, and `OrbitCameraSync` handles the debounced
  write-back after the user drags and tells "the agent changed the camera" apart (all in `@vizchat/widget-sdk`, usable in `definition.ts` too). Other two-way values (a model transform) use `SyncedValue`, the same mechanism. To put it on three: `fitCameraToOrbit(camera, orbit, w, h)` places the camera (z up; set `camera.up` first) and `bindOrbitPointer(canvas, { get, limits, onChange })` handles dragging and the wheel (`@vizchat/widget-sdk/three`).
- For a scene made of parts (a molecule's atoms and bonds, a machine's components, the meshes in a glb) use `createPartRegistry()` (`@vizchat/widget-sdk/three`): while building the scene,
  `register(id, object)` each part; whenever the snapshot changes, replay the whole view with `apply(view, content.highlight, { emphasis })` — lit parts blend towards the emphasis colour and, with `fade`, the rest go faint.
  `view` follows `PartViewSchema` (`@vizchat/widget-sdk`, usable in `definition.ts`): isolate (`isolate`), take apart (`explode`, 0–1) and cut (`section`, one cut perpendicular to an axis).
  Take the transitions of explode and section from the board clock: `tweenPartValue(from, to, clock.now() - start)`, so pausing and export freeze at the moment the clock gives. `bounds(ids)` gives the box to focus on,
  `anchor(id)` the part's current centre (projected to the screen, that is where its `data-vizchat-item` anchor goes). Emphasis goes through `highlightOps`, the same as in 2D widgets. `PartAnchorLayer` projects each part into an anchor box carrying `data-vizchat-item` (`sync` to build, `project` every frame), so the canvas emphasis boxes and callouts can point at 3D parts.
- Screen-reader alternative: spread the `imageProps` of `useChartDescription(...)` onto the `<canvas>` and put `dataTable` next to the canvas (see "Screen-reader alternative" in the conventions reference); tabulate the objects in the scene that have coordinates (points, parts).
- Transparent background: create `WebGPURenderer` with `alpha: true` and set no clearColor / `scene.background`, so empty areas show the slide background — this is how the `references/styling`
  rule "the root paints no background" (section "The panel and frame belong to the host") is done in 3D.
  The exception is transmissive / refractive materials (`transmission`, glass and the like): they only refract what is drawn in the same canvas, so over a transparent background the refraction comes out black, with no error at all. When you use one, lay an opaque base in the scene
  yourself (`scene.background` or geometry behind it) in the theme background color (the `background` theme color, switching with the theme), so it still looks one with the slide;
  and set `frameStyle.fill` to `none` as `references/styling` describes, so the frame does not add a second base.
- Always write addons as `three/addons/...` (the platform serves them by directory, sharing one instance with your three). Don't write `three/examples/jsm/...`, and don't import the aggregate entry `three/addons` —
  that bundles a second whole copy of three; compiling reports it and gives the rewrite.
- Addons that depend on GLSL import fine but draw nothing: `ShaderMaterial` / `RawShaderMaterial` / `onBeforeCompile`, `postprocessing/*` (the `EffectComposer` family),
  `shaders/*`, the `lines/Line2.js` family. For thick lines use `three/addons/lines/webgpu/Line2.js` (with `THREE.Line2NodeMaterial`, line width in CSS pixels); for post-processing and effects use
  `three/addons/tsl/display/*`. `THREE.Line` is only 1 physical pixel wide on every backend; use `Line2` for short and dashed lines.
- These addons pull code from a public CDN at runtime and don't work offline: `LottieLoader`, `TTFLoader`, `3DMLoader`, `physics/*` (Ammo / Jolt / Rapier), `webxr/` controller and
  hand models, `libs/demuxer_mp4.js`. `DRACOExporter` requires the page to load the Draco encoder first (global `DracoEncoderModule`), which the platform doesn't provide.
- **Load glTF / glb with `loadGltf(source, { hostFetch })`** (`@vizchat/widget-sdk/three`), not `new GLTFLoader().loadAsync(url)` directly:
  for models uploaded to the workspace, the platform keeps an optimized copy (compressed geometry, WebP textures, usually less than half the size); `loadGltf` asks the host for that copy, loads the decoder only when needed,
  and uses the original automatically when the host does not allow WebAssembly; when there is no optimized copy it gets the original, and the caller does not need to tell them apart. `GLTFLoader` on its own only gets the original (it cannot read the optimized copy).
  `source` is the asset source from the snapshot (`document` / `url` / `preset` / `package`), `hostFetch` comes from `useHostFetch()` (`ctx.hostFetch` in nested widgets);
  you can also pass `presets`, `manager` (handed to `GLTFLoader`) and `signal` (to abort on a timeout or when the source changes). Load every model in a widget through it: when the canvas preloads the first slide's
  models it decides which copy to fetch by whether the widget uses `loadGltf`, so mixing the two downloads an extra copy.
- **Draco-compressed glb files** (most models downloaded from the web are): the platform doesn't provide the `DRACOLoader` decoder. Before publishing, convert them locally to uncompressed glb (for example, import into Blender and export
  with Draco compression unchecked); to shrink the file use gltf-transform's `quantize` (`KHR_mesh_quantization`, which `GLTFLoader` supports natively, no decoder needed).
- Release with `renderer.dispose()` (there is no `forceContextLoss`). Don't dispose a renderer whose init failed — it waits for init again, and the failure becomes an unhandled rejection
  (`createThreeHost` already handles this).

## Single-mesh models

Scanned and photogrammetry models often have a single mesh and no parts to register. Then skip `createPartRegistry` and work with coordinates in model space:

- **Hotspots**: store points in model space in the snapshot (measure the coordinates yourself, e.g. `{ id, x, y, z }`) and project them to the screen through the mesh's transform every frame:
  `mesh.localToWorld(p.clone()).project(camera)`, then place a DOM anchor with `data-vizchat-item` at `((x + 1) / 2) * width`, `((1 - y) / 2) * height`
  (give the layer's container `pointer-events: none`). The hotspots follow the model when it is moved, rotated or scaled.
- **Region emphasis**: give the mesh a node material and decide in the shader with TSL by model-space position; keep the region's bounds in uniforms, so changing the region only changes values and does not recompile the shader:

  ```ts
  import * as THREE from 'three/webgpu';
  import { positionLocal, step, uniform } from 'three/tsl';

  const lo = uniform(new THREE.Vector3());
  const hi = uniform(new THREE.Vector3());
  const accent = uniform(new THREE.Color(accentHex)); // theme accent colour (useThemeColors)
  const strength = uniform(0); // 0 = no emphasis
  const src = mesh.material as THREE.MeshStandardMaterial;
  const mat = new THREE.MeshStandardNodeMaterial({ map: src.map, color: src.color, roughness: src.roughness, metalness: src.metalness });
  const inside = step(lo, positionLocal).mul(step(positionLocal, hi)); // 1 for each component inside the box
  mat.emissiveNode = accent.mul(inside.x.mul(inside.y).mul(inside.z).mul(strength));
  mesh.material = mat;
  // when the snapshot changes: lo.value.set(...); hi.value.set(...); strength.value = 0.6; host.scheduleFrame();
  ```

- **Flying to a spot**: the camera can orbit any target point. `OrbitCamera` has an optional `target` (the origin by default); `focusOrbitOn(box, current, margin?)` (`@vizchat/widget-sdk/three`)
  makes the box centre the target and sets the distance from the box size, keeping the angles; clamp the result with `mergeOrbitCamera`. `fitCameraToOrbit` and `bindOrbitPointer` both orbit `orbitTarget(orbit)`.
  Convert a model-space region to world coordinates first with `new THREE.Box3(min, max).applyMatrix4(mesh.matrixWorld)`. Use
  `OrbitCameraUpdatesWithTargetSchema` (`@vizchat/widget-sdk`) for the `setCamera` arguments, and add `target` to `config.camera` yourself:
  `orbitCameraSchema({ limits, defaults }).extend({ target: z.object({ x: z.number(), y: z.number(), z: z.number() }).optional() })`.
  Drag-to-pan is not provided: the target changes through an op.

## Glow (bloom)

Use TSL's `bloom` (`three/addons/tsl/display/BloomNode.js`) with `THREE.RenderPipeline` (`three/webgpu`; `PostProcessing` is its old, deprecated name).
It works with `createThreeHost`: build the pipeline in `draw` the first time you get the renderer, then call `pipeline.render()` instead of `renderer.render(scene, camera)`; on-demand frames and readiness work as before.

On a transparent canvas you compose alpha yourself: the alpha that `bloom` outputs does not follow the content, so a plain `scenePass.add(glow)` gives the empty areas alpha too and smears the transparent background into a dark layer.
Add the glow to rgb only, and take alpha as the larger of the scene's alpha and the glow's brightest channel — the canvas composites with premultiplied alpha, so rgb must not exceed alpha:

```ts
import * as THREE from 'three/webgpu';
import { max, pass, vec4 } from 'three/tsl';
import { bloom } from 'three/addons/tsl/display/BloomNode.js';

let pipeline: THREE.RenderPipeline | null = null;
const host = createThreeHost(canvas, {
  label: 'glow-scene',
  draw: (renderer) => {
    if (!renderer) return;
    if (!pipeline) {
      const scenePass = pass(scene, camera);
      const base = scenePass.getTextureNode();
      const glow = bloom(base, 0.8, 0.4, 0.6).rgb; // strength, radius, threshold (luminance threshold)
      const alpha = max(base.a, max(glow.r, max(glow.g, glow.b))).clamp(0, 1);
      pipeline = new THREE.RenderPipeline(renderer, vec4(base.rgb.add(glow), alpha));
    }
    pipeline.render();
  },
});
// on unmount: pipeline?.dispose(); host.dispose();
```

To make only a few things glow: `scenePass.setMRT(mrt({ output, emissive }))` (`mrt`, `output` and `emissive` come from `three/tsl`), apply `bloom` to
`scenePass.getTextureNode('emissive')`, and give the materials that should glow an emissive colour. When done, look at both `vizchat widget render --theme light` and `--theme dark`:
a glow that suits a dark background may be almost invisible on a light one.
