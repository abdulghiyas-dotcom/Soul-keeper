# Soul Keeper / "Garden" — Architecture v2

> Status: **Proposed** (Dec 2026). This document defines the target architecture for the
> next generation of the game. The Godot project at the repository root stays untouched
> and playable while the new app is built in parallel under `app/` (see §12).

---

## 1. Goals and constraints

| Goal | Implication |
|---|---|
| **Web/PWA first** — one link, Add to Home Screen, offline after first visit, any phone | Web-native runtime, service worker, no app-store dependency |
| **Great graphics** — stylized, painterly PBR (Genshin / Dreamlight Valley feel), WebGPU where available | WebGPU renderer with automatic WebGL2 fallback, real art pipeline (Blender → glTF), quality tiers |
| **Advanced game** — deeper world & simulation, goals/journal/progression, rich customization, story & characters, optional AI guide | Engine-agnostic simulation core, data-driven content, deterministic clock/NPC systems, progression state |
| **Privacy by design** — generic "Garden" disguise, all data on-device, no accounts/analytics | Local-first storage, privacy layer in platform package, AI guide as an opt-in module outside the core |
| **Reachable** — low-end Android, expensive mobile data | Tiny shell, staged zone downloads, aggressive quality tiers, hard performance budgets |
| **Built step by step by a small AI-assisted team on a limited budget** | Open-source, free tooling; code-first, text-based (git-friendly); strong tests and CI |

**Assumption (non-negotiables not explicitly answered):** the new architecture keeps the
existing product's constraints — fully offline PWA, small staged downloads, low-end Android
support, and all data on-device with no server. Everything below is designed around them.
The AI guide is designed as an optional add-on that can be switched off completely.

**Parallel build:** the new app is developed in `app/` next to the Godot project, ported
feature by feature, tested against the old one, and swapped in at parity. The old app is then
archived in git history, not deleted.

---

## 2. Why the current stack hits a ceiling

- Stock **Godot 4 web export is WebGL2-only** (Compatibility renderer). Forward+/Mobile —
  and with them modern lighting, shadows and post-processing — cannot run on the web.
  (WebGPU support for Godot web exists only in community forks, not production-ready.)
- The engine itself is shipped as WebAssembly: ~45 MB already, before real assets.
- All geometry is built **procedurally in code** (`object_meshes.gd`, `avatar3d.gd`): fine for
  a prototype, but no art pipeline, no PBR textures, no baked lighting, no animation clips.
- Logic, rendering, UI and save rules live together in large GDScript files
  (`world_screen.gd` 17 KB, `object_meshes.gd` 24 KB, `world_data.gd` 17 KB), which gets
  harder to grow as systems multiply.
- The upside: the **rules are simple and well documented**, covered by tests, and worth
  keeping as the specification for the rewrite.

---

## 3. Engine decision

Evaluated for late 2026, web-first, stylized PBR, solo/AI-assisted team:

| Option | Web runtime | WebGPU | Fit | Verdict |
|---|---|---|---|---|
| **Three.js r188 + WebGPURenderer + TSL** | ~230 KB gz (incl. WebGL2 fallback) | Native, auto WebGL2 fallback | Rendering library — we own architecture; largest ecosystem and best AI-agent leverage; GLSL replaced by TSL which compiles to WGSL **and** GLSL | **Chosen** |
| PlayCanvas 2.x | ~1–2 MB; excellent mobile tuning | Yes | Full engine + browser visual editor (editor plans are paid); code-first works too | Runner-up if a visual editor becomes essential |
| Babylon.js 9.x | ~1 MB+ | Yes | Batteries included (physics, GUI, editor), heavier API surface | Good for editor/XR-heavy teams; more than we need |
| Godot 4.7 | ~9 MB gz empty, WebGL2 only on web | Community fork only | Best-in-class editor; web graphics capped | Rejected for web-first |
| Unity 6.6 | 8 MB+ empty, tens of MB typical | Supported | C#, heavy, licensing, slow mobile web load | Rejected |
| Bevy / custom C++/Wasm | Small-ish | Yes | Huge compile times / effort | Rejected |

**Why Three.js:** we get WebGPU compute/rendering on modern devices and a WebGL2 fallback
with one material system (TSL), while keeping the app bundle ~50× smaller than the Godot
build. Everything is TypeScript in git — the best possible substrate for AI-assisted
development. The cost is that we assemble game systems ourselves, which is exactly what
the layered architecture below does (and the game is grid-based, so no physics engine is
needed).

**Pinned stack:**

- **TypeScript 5.x** (strict), **Vite**, **pnpm workspace**
- **three** pinned exact (r188 at time of writing) — `three/webgpu`, `three/tsl`, `GLTFLoader`, `AnimationMixer`
- **React 19** (DOM only, overlays the canvas) — menus/HUD reachable, accessible, RTL-friendly
- **zod** — runtime validation of content and save data
- **idb** — IndexedDB wrapper for saves
- **Vitest** (unit) + **Playwright** (e2e, offline, visual snapshots)
- **Workbox or small hand-written service worker** (hand-written recommended: full control over zone packs)
- **Blender** → **glTF/GLB** → `gltf-transform` / `gltfpack` (Meshopt) → **KTX2/Basis** textures
- **ESLint + Prettier**, GitHub Actions CI, static hosting (Netlify / Cloudflare Pages / itch.io)

---

## 4. System architecture

Four layers with a strict dependency rule: **outer layers depend on inner ones, never the
reverse**. The simulation core has no dependency on DOM, Three.js or storage.

```
┌───────────────────────────────────────────────────────────────────────┐
│ apps/web  (composition root)                                          │
│  game loop · screen router · wires sim ↔ renderer ↔ ui ↔ platform      │
├───────────────────────┬───────────────────────┬───────────────────────┤
│ ui/ (React DOM)       │ renderer/ (Three.js)  │ platform/             │
│ title, creator, HUD,  │ scene builders,       │ IndexedDB saves,      │
│ menu, decor tray,     │ TSL materials, asset  │ zone cache/SW, audio, │
│ journal, dialogue,    │ loading, quality      │ input, privacy lock,  │
│ PIN, privacy cover    │ tiers, post FX        │ guide port            │
├───────────────────────┴───────────────────────┴───────────────────────┤
│ content/  @soulkeeper/content                                        │
│  places, objects, items, careers, catalogues, dialogue, quests,       │
│  goals; zod schemas; pure data + builder functions (no engine types)   │
├───────────────────────────────────────────────────────────────────────┤
│ sim/  @soulkeeper/sim   — pure TypeScript, deterministic, zero UI/GPU  │
│  WorldState · intents → systems → events · grid/A* · decor rules ·    │
│  clock/weather/NPC schedules · goals/journal/story/inventory ·        │
│  save codec + migrations · seeded RNG                                 │
└───────────────────────────────────────────────────────────────────────┘
        i18n/ (shared JSON locales, RTL metadata)   tools/ (asset pipeline, budget checks)
```

**Data flow (unidirectional):**

```
input (tap/keys) ─► ui/renderer translate to Intent ─► sim.apply(intent)
                                                          │
                                  new WorldState + SimEvent[] (validated, deterministic)
                                                          │
                    ┌─────────────────────────────────────┴─────────────┐
                    ▼                                                   ▼
        renderer: animate, play sounds, load place          ui: re-render menus/HUD
```

- Simulation runs on a **fixed timestep** (e.g. 10 Hz) decoupled from rendering (requestAnimationFrame);
  renderer interpolates positions (e.g. walking avatar) for smooth 60 fps motion.
- **No game rule ever lives in the renderer or UI.** Adding a place, item, quest or goal is a
  content change; adding a rule is a sim system with tests.

---

## 5. Simulation core (`@soulkeeper/sim`)

### 5.1 World state (single serializable document)

```ts
interface WorldState {
  version: number                 // schema version, migrations chain on load
  createdAt: number
  lastSavedAt: number
  rngSeed: number                 // seeded PRNG for deterministic events
  avatar: AvatarLook              // skin, headscarf, hair, dress, later: more slots
  home: { wall: number; roof: number }
  career: CareerId | ''
  location: { place: PlaceId; x: number; y: number }
  places: Record<PlaceKey, PlaceState>   // unlocked, visited, decor[], activities
  inventory: Record<ItemId, number>
  goals: Goal[]                   // user-chosen dreams, milestones, progress
  journal: JournalEntry[]         // local-only, never leaves the device
  story: { flags: Record<string, number | boolean>; quests: Record<QuestId, QuestState> }
  npcs: Record<NpcId, NpcState>   // relationship, schedule position, met flags
  clock: { day: number; minutes: number; season: Season; weather: Weather }
  settings: { sound: boolean; quality: QualityTier; language: string; guide: GuideSettings }
  security: PinRecord | null      // PBKDF2-SHA-256 salt+hash (not encryption)
}
```

Old Godot saves (`version: 2`: avatar, home, career, location, decor, security, settings)
map 1:1 into this shape — the migration chain starts at v2.

### 5.2 Intents and events

- **Intents** (requests from UI/renderer): `moveTo(tile)`, `enterDoor(tile)`, `pickCareer(id)`,
  `placeDecor(spec)`, `moveDecor`, `removeDecor`, `recolourDecor`, `setGoal`, `writeJournal`,
  `talkTo(npc)`, `chooseDialogue(option)`, `useItem`, `setLanguage`, `setSound`…
- **Events** (facts emitted by sim): `moved`, `placeChanged`, `doorRejected(reason)`,
  `decorPlaced`, `goalProgress`, `goalCompleted`, `questStep`, `dialogueOpened`,
  `weatherChanged`, `unlocked`, `toast(key)`…
- The renderer and UI **react** to events; they never infer rules. Sound, camera fades,
  particles and toasts are all event-driven.

### 5.3 Systems (modules in `sim/systems/`)

| System | Responsibility | Ported from v1 |
|---|---|---|
| `navigation` | walkability, doors, A* pathfinding, arrival tiles, "don't trap the avatar" checks | `map_grid.gd`, `player.gd` |
| `decor` | catalogs, footprints, placement legality, recolour, max 60 per place, per-career decor keys | `decor.gd`, tests |
| `places` | build place data from content + state; doors between places; career plot logic | `world_data.gd` |
| `clock` | day/time/season/weather; offline elapsed-time catch-up on load; schedules | new |
| `progress` | goals, milestones, journal, unlock rules, rewards | new (deferred in v1) |
| `story` | flags, quests, dialogue runner (data-driven script nodes) | new |
| `npcs` | NPC entities, schedules, relationship levels, presence per place/time | new |
| `inventory` | items, currency ("petals"), shops | new |
| `farm` | pens/enclosures, animals (cows, sheep, chickens, ducks), feeding, products (milk, wool, eggs), collection into inventory | new (requested, §15) |
| `painting` | art-studio mini-game: template, strokes/stamps, palette, undo, saved artworks | new (requested, §15) |
| `privacy` | PIN set/check/clear, lock state hooks (the lock UI lives in platform) | `privacy.gd` |
| `save` | serialize → migrate → validate; backup slot; autosave triggers | `game_state.gd`, `save_manager.gd` |

### 5.4 Determinism and testability

- Pure functions over state where practical; a seeded PRNG stored in the save.
- Every system has Vitest unit tests; golden fixtures derived from v1 tests
  (places build, doors reachable, decor round-trip, PIN, sound setting).
- A headless "replay" harness: feed intents, get state → no browser needed.

### 5.5 Save data

- IndexedDB (via `idb`): `saves/world`, `saves/world.backup`, `meta`.
- Save = `{ version, state, checksum }`; on load: parse → migrate chain → zod validate →
  fallback to backup → else start fresh. Autosave debounced (≈ 8 s like today) + on
  `visibilitychange`/`pagehide`; never while quick-hide/lock is covering the game.
- PIN: PBKDF2-SHA-256 (WebCrypto, ≥ 100k iterations) replaces plain salted SHA-256; still
  explicitly **not encryption**. A `SaveCodec` interface leaves room for optional
  AES-GCM-at-rest encryption later (key derived from PIN) without touching systems.

---

## 6. Rendering (`@soulkeeper/renderer`)

### 6.1 Renderer bootstrap

- `WebGPURenderer` from `three/webgpu`; `await renderer.init()`; automatic WebGL2 fallback
  (`forceWebGL: true` in tests to verify both backends). **All materials are TSL node
  materials** — no raw GLSL — so one material library runs on both backends. No legacy
  `EffectComposer`; post-processing via Three's node-based `PostProcessing`.
- WebGPU is the default in Chrome/Edge (desktop + Android 12+), Safari 26+ (iOS 26+),
  Firefox on Windows/Apple Silicon; everyone else lands on WebGL2 automatically.

### 6.2 Look: stylized painterly PBR

The "great graphics" comes from art direction plus a small set of high-impact techniques:

- **Hand-painted PBR textures** (albedo with painterly gradients, roughness variation,
  subtle normal/AO) → stylized `MeshStandardNodeMaterial`s with TSL tweaks: soft wrapped
  diffuse, gentle rim light, gradient/saturation grading, optional wind sway on foliage.
- **Baked lighting** per place: lightmaps / baked-in vertex colour ambient occlusion computed
  in Blender; one dynamic sun in engine. Baked light is cheap and looks wonderful on phones.
- **Real-time features by tier:** directional sun shadow map, bloom, tone mapping (AgX/ACES),
  color grading/vignette, anti-aliasing (FXAA/SMAA), depth of field on high tier only.
- **Atmosphere:** gradient sky + fog, TSL water (animated normals, shoreline foam), particles
  (leaves, butterflies, fireflies, dust), grass/foliage instancing, birdsong/ambience tied to place.
- **Camera:** fixed gentle 3/4 diorama angle (as today) with subtle parallax and smooth
  follow; optional orbit later.
- **Characters:** rigged stylized avatar (glTF skeleton + clips: idle, walk, wave, sit, use);
  modular clothing/hair/scarf meshes attached to bones; faces with blend shapes.

### 6.3 Quality tiers (auto-detected, user-overridable)

| Tier | When | Resolution | Lighting / shadows | Post FX | Target |
|---|---|---|---|---|---|
| **Low** | WebGL2 / low-end / battery saver | DPR capped 0.75–1, internal render scale ~0.75 | Baked light + AO blob shadows, no shadow maps | Tone mapping only | 30 fps |
| **Medium** | Most phones | DPR ≤ 1.5 | Baked + 1024 sun shadow | Bloom, AA | 60 fps (30 cap option) |
| **High** | Flagship phones, desktops, WebGPU | DPR ≤ 2 | Baked + 2048 shadows | Full node post stack | 60 fps |
| **Ultra** | Desktop WebGPU | Native | 4096 shadows, extra particles | + DoF, richer effects | 60–120 fps |

- First launch runs a short capability probe (backend, `navigator.deviceMemory`, GPU limits,
  quick frame-time sample); tiers and render scale adapt dynamically to keep frame time under
  budget. Settings toggle + thermal fallback (drop tier if frame time climbs on mobile).
- **Never rely on compute shaders for gameplay** — WebGL2 fallback supports none.

### 6.4 Scene construction and performance

- Each place is built by a `PlaceBuilder` from **content + sim state** (replacing
  `object_meshes.gd`/`world_view.gd`): static geometry merged per material/chunk, repeated
  items via `InstancedMesh`, texture atlases / trim sheets, LODs for complex hero assets.
- Budgets per place (mobile): **≤ 80 draw calls, ≤ 150k visible triangles, ≤ 2–3 texture
  sets, textures 512–1024 px (KTX2)**. UI is DOM, so it costs nothing in the 3D pass.
- Picking: tile/grid maths for ground taps (as today) + ray/AABB tests for objects; no
  physics engine. Rapier stays an option only if free-roam physics is ever needed.
- Rendering is reactive: sim events update objects incrementally (place/move/recolour/remove)
  instead of rebuilding the scene.

### 6.5 Asset pipeline (`tools/`)

```
Blender (.blend source, git-lfs or separate art repo)
   └─ export glTF 2.0 (.glb)
        └─ gltf-transform / gltfpack: prune, dedupe, weld, quantize, Meshopt, Draco optional
        └─ textures → KTX2/Basis (ETC1S for albedo/UI, UASTC for normals)
   └─ asset manifest (assetId, bundle, bytes, tris, textures, LODs)  ← generated
CI:  budget check fails the build if any asset/bundle exceeds its budget
```

- Source art lives in `art/` (Blender files, could be LFS) — only optimized runtime assets
  ship to `app/public/assets/packs/`.
- Start with procedural/CC0 placeholders if needed, replacing them with commissioned or
  in-house Blender art over time — the data layer never changes when art does.

---

## 7. Audio

- Small `AudioManager` in `platform/audio` on the **Web Audio API** (or Howler if preferred):
  music playlist, place ambience layers (birds, stream, town), SFX pool, master mute.
- All sound routes through one master gain node → quick-hide and auto-lock **instantly**
  silence everything with a single ramp; no sound is played by the hide button itself.
- Tracks are OGG/Opus (Safari: AAC fallback via `<audio>`/decode check); optional zone packs
  carry their ambience so the initial download stays small.

---

## 8. UI, UX and languages

- **DOM overlay** (React) above the single `<canvas>`: title, avatar creator, HUD (place
  label, menu, decorate button), career picker, decor tray, journal/goals, dialogue,
  settings, PIN pad/setup, lock screen, "Garden notes" cover.
- CSS logical properties (`margin-inline`, `dir="rtl"`) give Dari/Pashto RTL for free;
  Vazirmatn variable font subset (Arabic + Latin) preloaded; mobile-first 480×600 design
  with `env(safe-area-inset-*)`, portrait + landscape, large tap targets.
- reuses `localization/*.json` (same keys → same translation files): `i18n/` exposes
  `t(key)`, `setLanguage`, `dir`, and a typed key union generated from `en.json`.
- Accessibility: real buttons/labels in DOM, focus management in overlays, reduced-motion
  support; text remains selectable/scalable (not rasterized in WebGL).
- Overlay states mirror sim events; UI never stores game rules (it dispatches intents).

---

## 9. Privacy and discretion (`platform/privacy`)

- **Disguise:** app name "Garden" / «باغ من» / «زما باغ», leaf icon, manifest `short_name`.
- **On-device only:** saves in IndexedDB, assets in Cache Storage; **no analytics, no fonts
  CDNs, no third-party scripts**; `<meta name="robots" content="noindex">`; CSP
  `connect-src 'self'` (extended only if the user explicitly enables the remote AI guide).
- **PIN + auto-lock + quick-hide** ported as one layer: lock on load if PIN set;
  `visibilitychange`/`blur` → auto-lock; leaf button / Esc → cover screen; game clock and
  audio pause while covered (nothing moves or saves underneath); "Forgot PIN" → start over.
- **No network after load** except fetching the next zone pack from the same static origin.
- **AI guide (later, opt-in):** `GuidePort` interface in `platform/guide`:
  - `NullGuide` (default): never present, zero network.
  - `OnDeviceGuide` (preferred long-term): small model on WebGPU (e.g. via Transformers.js /
    MediaPipe LLM) shipped as an optional download only on capable devices.
  - `RemoteGuide` (optional, explicit consent each time, anonymous, no history stored):
    talks to a tiny proxy; disabled unless the user turns it on; nothing leaves the device
    otherwise.
  The sim core defines only the hook (`guideContext()`), no dependency on any provider.

---

## 10. Offline and progressive loading

- **App shell** (HTML/JS/CSS/fonts/manifest/icons): precached on first visit. Budget
  **≤ 2 MB gzip**.
- **Content packs** (static asset bundles, same origin, immutable + hashed filenames):
  - `base` — avatar parts + garden + home + core object set (~8–12 MB)
  - `town`, `university`, `library`, `hills`, `careers-*` — loaded on demand, cached in
    Cache Storage, prefetched in the background when on Wi-Fi / when storage allows.
  - Total across all packs budgeted **30–60 MB**, but no one waits for all of it.
- Service worker: cache-first for hashed packs (immutable), network-first-with-update for the
  shell, clear versioning; "new version ready" prompt, never breaks an offline session.
- Storage: request `navigator.storage.persist()`; show storage usage in settings; allow
  removing downloaded packs.
- Every place works offline **once its pack is cached**; if a pack is missing and the device
  is offline, UI shows a friendly "needs download" state.

---

## 11. Repository layout (parallel build)

Godot project stays at the repo root untouched. The new game lives in `app/`:

```
app/
  pnpm-workspace.yaml  package.json  tsconfig.base.json
  packages/
    sim/        @soulkeeper/sim        pure TS — state, systems, save codec, tests
    content/    @soulkeeper/content    places, objects, items, careers, goals, quests, dialogue + zod schemas
    renderer/   @soulkeeper/renderer   Three.js WebGPURenderer, TSL materials, PlaceBuilder, assets, quality
    ui/         @soulkeeper/ui         React screens, HUD, overlays, RTL styles
    platform/   @soulkeeper/platform   IndexedDB saves, PWA service worker, audio, input, privacy, guide port
    i18n/       @soulkeeper/i18n       locales (ported JSON), t(), RTL
  apps/web/                          composition root: index.html, main.ts, manifest, icons, SW registration
  public/packs/                      built content packs (hashed) — generated, git-ignored
  tools/                             asset pipeline, pack builder, budget checks
  tests/                             Playwright e2e + visual snapshots
docs/
  ARCHITECTURE.md                    this document
```

- Enforced boundaries: `sim` and `content` have **zero** dependencies on `three`, React or
  DOM (enforced via ESLint import rules). `renderer`/`ui`/`platform` depend on `sim`.
- Each package has its own tests; `app` wires everything in one game loop and screen router.

---

## 12. Migration plan (parallel build → swap)

**Milestone 0 — Foundation (spike).**
`app/` workspace scaffold, CI (typecheck/lint/test/build), Three.js WebGPU+WebGL2 spike with
the garden rebuilt from content, sim package skeleton with v1 rules ported (grid, A*, doors,
decor rules, save migration v2→v3), KTX2/Meshopt asset pipeline proven on a handful of assets.
*Exit:* walk around a good-looking garden at target fps on a real phone, tests green.

**Milestone 1 — Vertical slice.**
Title → avatar creator → garden → home loop in the new app, with one finished stylized art
set, walking animation, autosave in IndexedDB, localization (Dari/Pashto/English, RTL),
sound on/off.

**Milestone 2 — World parity.**
All places (garden, home, 6 careers, town, university, library, hills), decorating
(place/move/recolour/remove, limits, path checks), career picker, privacy layer
(PIN/auto-lock/quick-hide), offline PWA + packs, backup save, old v1 browser saves import
via optional "import save file" (cross-origin IndexedDB cannot be read directly).

**Milestone 3 — Swap.**
Side-by-side real-device testing against the Godot build on cheap Android phones; fix
quality/perf; make the new app the primary build; archive the Godot project on a branch.

**Milestone 4 — Advanced game.**
Goals/journal/progression → story, quests, NPCs with schedules → inventory/shops/activities →
time/weather/seasons → richer avatar/clothing and decor → optional AI guide. Each is a sim
system + content + UI, added without touching earlier layers' structure.

---

## 13. Quality gates, testing, CI

- **Unit (Vitest):** sim systems, content validation, save migrations, i18n key coverage,
  asset manifest/budget checks (no missing keys, no oversized bundles).
- **E2E (Playwright):** first-run flow, walking/doors, decorating, PIN/auto-lock/quick-hide,
  offline mode (service worker), language switching + RTL screenshots; run against both
  WebGPU (where available in CI) and forced-WebGL2.
- **Visual snapshots:** key scenes per quality tier on fixed seeds.
- **Performance budget in CI:** shell gzip size, pack sizes, triangle/draw-call estimates
  from asset manifests; Lighthouse PWA check.
- **CI:** GitHub Actions on every push; preview deploys; `main` stays releasable.

---

## 14. Risks and open items

| Risk | Mitigation |
|---|---|
| Art is the real bottleneck for "great graphics" | Start pipeline on day one; placeholders now, one finished art set per milestone; budget for an artist/commission |
| Low-end Android + WebGL2 can't do it all | Tiered rendering, baked light, DPR/render-scale caps, 30 fps cap on low tier, real-device test matrix |
| WebGPU features missing on fallback (compute, limits) | TSL shared materials, no compute-dependent gameplay, force-WebGL2 e2e run |
| Memory limits on iOS Safari | 512–1024 px KTX2 textures, per-place asset scopes, dispose scenes aggressively |
| Big scope (all gameplay features) | Milestones gate each layer; sim/content separation keeps features cheap to add |
| AI guide vs. privacy promise | Opt-in, off by default, on-device preferred, separate port; core never sends data |
| Old browser saves on old origin | Optional save-file export/import in both versions during transition |

**Decisions still open (not blocking Milestone 0):** hosting provider for the new app
(Netlify vs Cloudflare Pages vs itch.io); whether old testers need save import; how the first
finished art set is produced (in-house Blender, commission, or licensed packs).

---

## 15. Requested feature changes (must-have in v2)

These requests came from the user during the redesign. They are **scope, not optional**:
each one is mapped to the layer that owns it and to a save-schema hook, so nothing here
forces a redesign later. The Godot prototype at the repo root is *not* being changed; these
land in the new app (with the rest of the ported game) according to the milestones below.

| # | Request | Owner layers | Milestone |
|---|---|---|---|
| 1 | Bigger world + **farm** place | `content` (new place), `sim/places`, `renderer`, `farm` asset pack | 2 (world parity) |
| 2 | Farm with **cows, sheep, chickens, ducks**, each in its own pen with feeding area and green grass, plus farm details | `content` (animals, pens), `sim/farm`, `renderer` (animated animals), `ui`, save state | 2 |
| 3 | **More clothing at avatar creation**: school uniform + everyday clothes women usually wear; **headscarf optional, chosen by the user in-app** | `content` (clothing catalog), `sim` avatar look, `renderer` (modular garments), `ui` creator | 1 (creator) |
| 4 | **Art studio: paint a picture** at a basic level (e.g. an apple or a tree, different colours); **canvas opens zoomed in** | `sim/painting`, `ui` canvas overlay (DOM `<canvas>`), `content` templates/palette; saved artworks | 2b (new activities) |
| 5 | **Avatar face and details clearly visible**; several **faces**, different **skin colours, face angles, hair colours, eye colours** | `content` (face/skin/hair/eye palettes), `sim` avatar look, `renderer` (face morphs + materials, close-up camera), `ui` creator | 1 (creator) |

### 15.1 Farm and animals

- **One new place "farm"** reached from the garden/town, larger than current places; data
  built like every other place (`PlaceBuilder`, tiles, doors, spawns) and shipped as its own
  lazy-loaded, cached pack (`farm`).
- **Four separate pens**, one per animal type — `cow_pen`, `sheep_pen`, `chicken_pen`,
  `duck_pen` (each entered through its own gate/door, or laid out as distinct walled yards)
  — each with **green grass**, a **feeding area** (trough + feed), water, and shelter:
  - **Cows:** cowshed/barn, hay bales, water trough, milking stool → *milk*
  - **Sheep:** fold/shed, salt lick, wool bundles, shearing spot → *wool*
  - **Chickens:** coop with perch and nest boxes, grain scattered on the ground, feed trough → *eggs*
  - **Ducks:** pond with reeds and a small duck house, shallow water, feed bowl → *duck eggs*
- **Extra farm details:** barn, silo/windmill, fences and gate, dirt paths between pens,
  vegetable patch, scarecrow, wheelbarrow, watering can, fruit trees, well, farmer NPC
  (optional dialogue/story hook), farm dog/cat as ambient life, day/night schedule
  (animals out at day, in shelter at night), butterflies/bees/chickens pecking idle animations.
- **Sim:** `AnimalDef` data (`id`, `type`, `homePen`, `products`, `feedItem`, `sounds`,
  `animations`), pen occupancy, hunger/feed state, "collect" intent (milk/eggs/wool) into
  `inventory`, products feed shops/goals/journal. Deterministic with the shared clock.
- **Renderer:** low-poly stylized rigged/procedural animal models with idle/eat/walk clips,
  instancing for flocks (chickens, ducks), grass tufts per tier, pond water via the shared
  TSL water material.
- **Save hook:** `places.farm` (decor + pen states), `farm.animals[]` (id, fed, lastFedDay,
  productReady), `inventory` items (`milk`, `wool`, `egg`, `duck_egg`, `feed`).

### 15.2 Avatar creator: clothing and faces

- **Clothing catalog** at creation (and changeable later from the home/menu): everyday wear
  Afghan women usually wear — e.g. **perahan tunban** (long tunic + trousers) in several
  colours/patterns, long everyday dresses, a coat/chador-style outer layer, **school
  uniform** (e.g. dark tunic + white headscarf or matching uniform set), plus the existing
  simple dress; tunics/trousers animated correctly while walking.
- **Headscarf is optional and explicitly chosen by the user** in the creator: a step asks
  scarf *or* no scarf (no default that hides the choice); when chosen, offer styles
  (hijab-style, chador-style, school scarf) and colours. Existing `scarf: -1` means none.
- **Faces and details:**
  - Creator opens with a **close-up camera on the face** and the full body visible together
    (portrait preview + spot to switch), so face and avatar are clearly visible.
  - **Several faces** (e.g. 4–6 face shapes via morph targets: round, oval, heart, long…),
    **skin colours** (6–8 tones), **hair colours** (natural range + a few fun colours),
    **eye colours** (brown, hazel, green, blue, grey), eye/brow shapes, plus existing hair
    styles and headscarf options. All pickers are **picture/icon based** (no reading needed),
    RTL-friendly.
- **Sim hook:** `avatar` grows to `{ face, skin, hairStyle, hairColor, eyeColor, scarf:
  null | { style, color }, outfit }`; old saves without these fields default sensibly in
  the migration. Renderer applies morph weights and material colours; garments are modular
  meshes attached to the skeleton.

### 15.3 Art studio painting

- **Painting activity in the art studio** (and later her home easel): choose a simple
  picture to paint — **apple, tree**, flower, sun, etc. — shown as a soft outline; pick from
  a **colour palette**, then paint with finger/mouse using brush (and erase/undo/clear).
  Kept deliberately basic and satisfying (no text needed).
- **Zoomed canvas:** choosing "Paint" opens a **zoomed-in painting view** (large canvas
  overlay, or camera pushed close to the easel) with pan/pinch where needed so strokes are
  controllable on a phone; close/back returns to the studio.
- **Sim:** `painting` state `{ templateId, strokes[] | raster, paletteVersion }`; strokes
  are plain data (points, colour, size) so saves stay tiny; a finished painting can be
  **hung on her wall** (as a wall decor item) or kept in a small local gallery.
- **Renderer/UI:** drawing on a DOM `<canvas>` (pointer events, pressure ignored) rendered
  as a texture on the easel/wall; stroke replay into the canvas; palette + undo buttons in
  DOM. Works fully offline; nothing uploaded.
- **Content:** `painting.templates` (outline SVG/guide + example), `painting.palette`.
- **Save hook:** `artworks[]` (id, templateId, strokes, createdAt) and decor entries that
  reference an artwork id.

### 15.4 Milestone placement

- **Milestone 1 (vertical slice):** expanded creator — more clothing incl. school uniform
  and everyday wear, explicit optional headscarf step, multiple faces/skin/hair/eye colours,
  close-up face view.
- **Milestone 2 (world parity):** bigger world with the farm place, four animal pens with
  feeding areas and grass, farm details, animals and products.
- **Milestone 2b (new activities, can run in parallel):** art-studio painting with zoomed
  canvas, saved/hung artworks.
- **Milestone 4:** deepen all of the above (more animals/products → shops & goals, more
  templates, wardrobe changes over time, story beats on the farm).
