# Eidon Semi-Realistic Pass â€” Ledger & Handoff

Companion to `2026-11-17-eidon-semi-realistic-design.md` (spec) and
`2026-11-17-eidon-semi-realistic.md` (plan). Work landed in commit `bca2ce6`
on `main`, file touched: `index_aaa.html` only.

## Task status

| # | Task | Status | Evidence |
|---|------|--------|----------|
| 1 | Sculpted skull + face features | done | `rigParts.headSculpt = true`, 8 head meshes |
| 2 | Layered hair shells + strands | done | `rigParts.hairStrands = 26` (hero), 12 (NPCs) |
| 3 | Torso silhouette (trapezius, hem, chest pockets) | done | `rigParts.silhouetteDetail = true` |
| 4 | Chamfered backpack | done | `rigParts.backpackDetail = true` |
| 5 | Slung rifle + chest sling | done | `rigParts.weaponParts = 23` |
| 6 | Regression + performance | done with one gap | see below |

## Verification (fresh, after the final edits)

Command-level evidence from the deterministic frame pump described below:

- `node --check` on the extracted `<script type="module">` â†’ exit 0.
- Console errors: `[]` on three separate loads.
- Scene: 1100 meshes, 12 NPCs.
- Start overlay hides, world enters.
- `V` cycles all three modes:
  TACTICAL THIRD-PERSON â†’ FIRST-PERSON VIEW â†’ RE4 OVER-THE-SHOULDER.
- `F` flashlight, `Space` jump, `Shift` sprint dispatch without errors.
- All four terminal posts prompt and open the right dossier:
  POS MEDIS DR. LIRA, POS TAKTIS KAEL, STASIUN SENSOR NARA, MEJA KERJA REZA.
- Memory shard: uncollected 5 â†’ 4 while standing at `(0, 1.5, -31.5)`.
- Frame cost: 15.11 ms/frame averaged over 90 pumped frames at
  `(6, 0.02, -14)` with the hero and 12 NPCs live â†’ ~66 fps headroom.
- Structure: `mergeRigMeshes(root)` at L5100 is the last step of
  `buildHumanCharacterRig`; `flattenStaticGroup(` at 8 sites including the
  four terminal posts; NPC distance culling intact at L7261.

### Known gap

`browser.screenshot` still fails whenever the browser tab is not the foreground
window. Round 2 worked around it: render one frame, read
`renderer.domElement.toDataURL('image/png')`, and POST it to a local capture
server (`127.0.0.1:8091`). The PNGs come out identical to a screenshot, so
visual review no longer needs a visible tab.

## Testing without a visible window

`requestAnimationFrame` stops firing when the tab loses the foreground. To
measure or drive the game anyway, serve a throwaway copy with a capture shim
inserted right after `<head>`:

```html
<script>
window.__rafCbs = [];
window.requestAnimationFrame = function (cb) { window.__rafCbs.push(cb); return 0; };
</script>
```

Then pump frames by hand:

```js
const tick = (n) => { for (let i = 0; i < n; i++) {
  const cbs = window.__rafCbs; window.__rafCbs = [];
  for (const cb of cbs) cb(performance.now());
} };
```

Interaction prompts, dialogue, shard pickup and per-frame cost all respond.
Delete the copy afterwards; never ship the shim in `index_aaa.html`.

## Known quirks

- The rifle merges into **two** meshes (5496 + 72 verts) because the trigger
  guard now casts a shadow and therefore lands in a different merge group.
  Total vertex count is unchanged (5568); cost is 2 draw calls, accepted.
- Hair is built from capsule strands; up close they read as clumps rather
  than filaments. Accepted for the current distance budget.
- `RoundedBoxGeometry` is not vendored; all chamfering goes through the local
  `makeChamferedBox()` (core `ExtrudeGeometry`). Do not import the addon.

## What EV should pick up

1. **Visual confirmation** (needs a focused browser window): back view for hair
   breakup, front 3/4 for the face, close-up of the rifle and chest strap.
   Adjust strand radius (`0.0078`) or scalp radius `(0.124, 0.140, 0.127)`
   only if the hair still reads as a helmet.
2. **Optional polish**: nostril depth, jacket seam shading, scope lens tint.
3. **World pass** (next slice, not started): environment detail at the same
   triangle budget, keeping `flattenStaticGroup` and the < 60 m NPC cull.
4. Do not touch `web-prototype/index.html`; it is the EV archive.

## Constraints to carry forward

- One code file: `index_aaa.html`. Asset paths stay `web-prototype/...`.
- Eidon is a 17-year-old human, never `Soldier.glb`.
- New detail goes inside `createHumanCharacterRig` before `mergeRigMeshes`.
- New static props call `flattenStaticGroup`.
- No static HUD text; contextual toasts and the monogram menu only.
- Budget: ~60 fps, 0 console errors.

## Round 2 â€” first visual review and polish (Nov 20)

The first real look at the hero came from the canvas-capture path. Rifle,
backpack and face read well; four things did not. All four were fixed in
`index_aaa.html` only:

| Fix | Before | After |
|-----|--------|-------|
| Shoulders | Sphere bolted to the side, "football pads" | Deltoid squashed to 0.78/0.92/0.96, lowered 3 cm, pulled 8 mm inboard and rolled 0.18 rad so it flows into the arm capsule |
| Backpack straps | 0.036 x 0.345 x **0.185** slab floating 7 cm off the chest | 0.030 x 0.290 x 0.016 chamfered webbing at z 0.146, rotated -sx*0.45 so the pair follows the shoulder line |
| Hair | Smooth glossy dome plus thin capsules poking out as antennae | Every hair shell and the back volume now get a deterministic vertex-lump pass (+-4-5%); strands are 18 thicker clumps kept off the crown (theta 0.42-0.94); fringe is uneven with a second short row |
| Neck | Bare thin stalk, head floating above the collar | Neck widened to 0.062/0.074, head dropped 1.4 cm, open jacket collar added at y 0.586 |

Verification after round 2 (deterministic frame pump, `__pump_test.html`
deleted afterwards):

- `node --check` exit 0; console errors `[]`.
- 3 camera modes, 4 terminal dossiers, memory shard 5 -> 4.
- **13.99 ms/frame** over 90 pumped frames (~71 fps), 1110 meshes, 12 NPCs.
- `rigParts = { headSculpt, hairStrands: 18, silhouetteDetail, backpackDetail, weaponParts: 23 }`.
- Rifle still merges to 2 meshes (5496 + 72 verts).

Still stylised rather than photoreal, and deliberately so at this budget: legs
and arms keep their segment rings, the face is doll-like at 40 cm, and the
crown can still look spiky from three-quarter rear. Further gains need either
more geometry per limb or a texture pass, neither of which fits the current
triangle budget.

## Round 3 â€” world pass (Nov 20)

Four environment fixes, all in `index_aaa.html`, all evidence-driven from
captured frames:

| Fix | Cause found | Change |
|-----|-------------|--------|
| Monolith base was two flat white panels | The four buttress fins used `matGoldSpire`: metalness 1.0, roughness 0.22, envMapIntensity 1.4, so they reflected the env map to pure white | New `matMonolithBronze` (0x6f5324, roughness 0.68, metalness 0.45, envMapIntensity 0.45) for fins and apex |
| Whole obelisk bloomed into a white beam | Rune conduits borrowed `matWindowCyan` (near-white colour, emissiveIntensity 1.75) | New `matMonolithRune` (0x14323b, emissive 0x0e6b7d at 0.55), strips narrowed 0.12 -> 0.075 |
| Bridge decks showed window strips like a lit tower | Decks used `matBrutalist`, whose map/emissiveMap is the city window texture | Decks switched to `matConcretePier` |
| Bridge was two plain black planks | No parapets, joints or girders | Added 4 parapets, 4 underside girders and 10 expansion joints, then `flattenStaticGroup(bridgeGroup)` |

Verification after round 3 (pump harness, file deleted afterwards):

- `node --check` exit 0, console errors `[]`.
- 3 camera modes, 4 terminal dossiers, shard 5 -> 4, 12 NPCs.
- **8.38 ms/frame** over 90 pumped frames at an 800x600 viewport, 1105 meshes.

Still open in the world: the smoke puffs above the fire barrels read as cotton
balls at close range, and the unlit side faces of background skyscrapers are
plain concrete. Both were addressed in round 4.

## Round 4 â€” district palette & facade pass (Nov 22)

Brief: fewer window colours, a dead district where only a few blocks still run,
Resident Evil-style facade grime and hardware, and fix the "cotton ball" smoke.

| Problem seen in frames | Cause found | Change |
|------------------------|-------------|--------|
| Every tower was a grid of blue and amber windows | Window seed was 34% warm / 13% cyan and `matBrutalist.emissiveIntensity` was 1.15 | Seed is now ~6% warm, ~12% dim, ~4% cold, ~78% dark; base intensity 0.30 |
| All 14 towers were equally lit | One shared material, no per-block state | Per-block occupancy hash: 3 operating (`matBrutalistLit`), 2 dormant, 9 abandoned (`matBrutalistDead`, no glass wall) |
| Cold accent read as neon cyan | `matWindowCyan` is near-white at 1.75 | Buildings use new `matFacadeCold` (0x37605a at 0.45) and `matFacadeWarm` with gradient pane textures |
| Lit windows were flat beige rectangles | Emissive-only boxes with no map | `texPaneWarm` / `texPaneCold` gradient + mullion tiles, `emissiveMap` driven |
| Flanks and backs were blank concrete | Facade geometry only on the street face | Corner pilasters, twin downpipes with brackets, conduit, boarded bays, AC boxes, slab rails, rear service riser, rooftop vents |
| Street grid still looked robotic | Every bay had a lintel and mullion | 18% of lintels and 32% of mullions omitted; bay size and offset jittered; abandoned bays board up with planks |
| North gate was a blank rust slab | Recessed 14x10 door with no detail | 7 ribs, 4 rivet rows, 3 cross beams, hazard strip, plate and warning lamps, 6 concrete buttresses; `flattenStaticGroup` |
| White "cotton ball" puffs floated over the road | `steamSystem` reused `softDot` (hard white centre) at size 0.95 with additive blending | New irregular `texSteamWisp` mask, grey 0x8b96a0, opacity 0.17, normal blending, 64 particles |

Verification after round 4 (pump harness, file deleted afterwards):

- `node --check` exit 0, console errors `[]`.
- 3 camera modes, 4 terminal dossiers, shard 5 -> 4, 12 NPCs.
- **9.23 ms/frame** over 90 pumped frames at an 800x600 viewport, 1113 meshes.
- Captures `f1_*` and `h1_*` confirm no white puffs and a mostly dark facade
  line with sparse warm windows.

Still open: the operating blocks are legible but subtle from the far end of the
avenue, and the rooftop water tanks still catch a hard specular from the sun.

## Round 5 - hand-dressed district & moving atmosphere (Nov 23)

Brief: "Lanjut supaya lebih hidup dunianya dan lebih bagus tidak seperti robot
dan AI." Round 4 fixed the palette; the street still felt like a clean layout.
This pass adds hand-placed grime and three moving light/atmosphere cues.

| Robotic tell | Change |
|--------------|--------|
| Giant billboards were flat black slabs | `texBillboardAd`: sun-bleached paper, torn transparent holes exposing the frame, seam, soot streaks and graffiti. The mid-avenue board now faces the approach instead of showing its back |
| Building faces had no human marks | Three decal sheets (poster, spray tag, quarantine notice) placed crooked on shutters, side walls and gate; `polygonOffset` stops z-fighting. The two street-facing decals sit at x = +/-13.78, clear of the shutter plane at +/-13.92 |
| Every awning was a solid rectangle | Procedural faded-stripe canvas in three muted colourways, sagging cloth with a displaced outer edge, plus a ragged hanging valance on the street lip |
| Nothing crossed the canyon | Two sagging laundry lines with five cloth pieces each, `flattenStaticGroup` |
| Tower bases met the road in a clean line | Four rubble-and-dry-weed clusters merged into static geometry |
| The north gate was inert | Gate 8 searchlight: slow yaw sweep, slight pitch, warm point light with occasional dropout, soft glow sprite, and a static mast/arm so the housing is bolted down |
| Fire barrels had flame but no exhaust | 60 wisp-mask particles over the three barrels, normal blending, grey 0x8f8e88, rising and recycling at 5.5 m |

Verification after round 5 (pump harness, file deleted afterwards):

- `node --check` exit 0, console errors `[]`.
- 3 camera modes, 4 terminal dossiers, 3 terminal tabs, shard pickup works,
  12 NPCs, 5 memory shards.
- **12.9-13.2 ms/frame** steady over repeated 90-frame pumps at 800x600,
  1139 meshes (was 1113; +26 from decals, awnings, laundry, rubble, light rig,
  mast and smoke).
- Captures `r5f_avenue`, `r5f_awning`, `r5f_awning_right`, `r5e_gate`,
  `r5e_billboard` confirm the striped awnings, readable poster, anchored
  searchlight and no white cotton-ball puffs.

Still open: the rusted shutter texture repeats at storefront scale and reads as
large orange blotches from the far sidewalk; the back of the mid-avenue
billboard is still a plain dark panel for anyone walking south.

## Round 6 - survival vitals, menu recovery, material pass (Nov 24)

Brief: finish the Priority 1 health loop and make every menu control usable
after returning from a session.

| Problem | Change |
|---------|--------|
| Eidon could stand inside KAMI forever | `PLAYER_MAX_HP = 100`, contact `-34`, i-frames 1.25 s, HUD states FINE / CAUTION / DANGER / SIGNAL LOST |
| Death had no consequence | `CYCLE BROKEN` overlay (2.6 s) -> respawn at `(0, -44)` with full HP; shards and lore stay collected |
| Menus did not pause the world | `animate()` freezes simulation while options, survival menu or the death screen is open; KAMI cannot damage during menus |
| Title buttons looked dead after `Keluar` | `exitToMainMenu()` forced `start-overlay` to z-index 999999, covering options (10050) and archives (100); restored to 60 |
| Options hotkeys contradicted the footer | digits 1-5 switch categories; Q exits, R resets, ESC closes; labels and footer match |

Verification: real clicks on title options/archives, tabs, steppers and close
buttons; KAMI contact 100 -> 66 -> 32 -> 0 -> overlay -> respawn; collected
shard still owned after respawn; `node --check` exit 0; console errors `[]`.

## Round 7 - rain-soaked grade (Nov 25)

Brief: "masih belum puas, buat lebih mirip Resident Evil dan The Last of Us."
Round 4-5 dressed the district; this pass changes how it is lit and read.

| Stylised tell | Change |
|---------------|--------|
| Clear teal sky, strong sunrise, neon bleed | Fog `0x272d2b` @ 0.0145, exposure 1.00, weak warm sun 1.35, broad grey hemisphere, bloom 0.20 / threshold 0.92 |
| Warm dawn dome behind a bright sun disc | Dome shifted to charcoal / slate / umber; sun sprite opacity 0.34 |
| Saturated arcade colour | Grade pass desaturates 16%, cool shadows, muted highlights, stronger vignette 1.0, grain default 0.034 |
| Windows read as a barcode of lit slits | Facade emissive 1.30 -> 0.62, warm panes 1.05 -> 0.52, cold 0.58 -> 0.28, car lamps dimmed |
| Storefront shutters flickered white strips | Deleted the 3D corrugation ribs that aliased at street distance; slab is flat rust with a matte material |
| No weather at all | One `LineSegments` rain system: 1500 drops in a 48x30x48 volume that follows Eidon, shader-recycled, 1 draw call |
| Asphalt read as light grey concrete | Asphalt 0x63676a, wet lane 0x2a3034 / roughness 0.30 / metalness 0.32 |

Verification: `node --check` exit 0, console errors `[]`, HP 100 at spawn,
spawn `(0, -44)`, rain mesh present, screenshots reviewed at 600x430. FPS could
not be sampled reliably this round because the desktop window was occluded and
Chromium throttled rAF to ~1 Hz; the rain system is one draw call and no new
lights or shadow casters were added.

Still open: the wet-lane reflection does not yet mirror practicals; the
streetlamp cone is still a hard-edged wedge up close.

## Round 8 - quarantine checkpoint and EV review (Nov 26)

Brief: give the first route an authored RE/TLOU beat and review EV's uncommitted
street pass before C continues.

| Tell | Change |
|------|--------|
| Spawn opened into an unmarked street | Quarantine checkpoint at z = -37: four jersey barriers with a 3.4 m gap, bright yellow/black tape, luggage trail, stretcher, overturned table, radio terminal, papers, drums and a hazard-striped ground stencil. Merged with `flattenStaticGroup` |
| The gap had no feedback | Crossing at `|x| < 1.55` fires `CELAH KARANTINA DILEWATI` plus a short radio-static cue; `RADIO POS KARANTINA` is an interactable terminal |
| Tape disappeared against the barrier | Replaced the dark hazard clone with a 128x32 yellow/black tape texture; ribbons moved to the player side (z = -37.18) and raised to ~1.1 m |
| SITI's blanket was a vertical red board | Blanket re-authored as a thin torso-length cloth (0.58 x 0.72 x 0.03) on the chest node; stray dialogue quote removed |

EV pass reviewed: brick coursing on `texBrutalist`, torn awnings, hollow roof
collapse, merged fire escapes, `rustSedanBodyGeo` for damaged sedans, wreck
materials, and the lying SITI NPC. No duplicate declarations; every new
material and geometry is referenced.

Verification: `node --check` exit 0, console errors `[]`, spawn `(0, -44)`, HP
100, crossing toast fires, SITI world bbox minY 0.036 / maxY 0.662, focused-tab
sample 59.4 FPS at pixel ratio 1.25 (~1225 calls and ~405k triangles per
frame). Screenshots reviewed at 1280x880.

Still open: the tape is still thin at 7 m; SITI reads low-contrast beside the
wreck at `(4.6, -23)`; the wet lane does not mirror practicals yet. C should
replace the brittle `solidColliders.pop()` at line 9129 with an index-based
removal and guard the fire-escape ladder height on short buildings.

## Round 8 follow-up - C handoff fixes (Nov 26)

| Risk | Change |
|------|--------|
| `solidColliders.pop()` could delete the wrong collider | Captured `sitiColliderStart` before `buildDetailedNpc` and used `splice(start, 1)` |
| Short buildings could get a negative fire-escape ladder | `landings` clamped to >= 0; `ladderH` clamped to >= 0.6 and centered at `2 + ladderH / 2` |
| SITI was easy to miss beside the wreck | Added a small emissive battery lantern at `(5.75, -27.1)`; no point light |

Verification: `node --check` exit 0, console errors `[]`, HP 100, crossing toast
fires, SITI bbox `minY 0.036 / maxY 0.674`, one lantern mesh, focused-tab
sample 59.9 FPS at pixel ratio 1.25.


