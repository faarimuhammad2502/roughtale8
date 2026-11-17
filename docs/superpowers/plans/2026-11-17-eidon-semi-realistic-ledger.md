# Eidon Semi-Realistic Pass — Ledger & Handoff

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

- `node --check` on the extracted `<script type="module">` → exit 0.
- Console errors: `[]` on three separate loads.
- Scene: 1100 meshes, 12 NPCs.
- Start overlay hides, world enters.
- `V` cycles all three modes:
  TACTICAL THIRD-PERSON → FIRST-PERSON VIEW → RE4 OVER-THE-SHOULDER.
- `F` flashlight, `Space` jump, `Shift` sprint dispatch without errors.
- All four terminal posts prompt and open the right dossier:
  POS MEDIS DR. LIRA, POS TAKTIS KAEL, STASIUN SENSOR NARA, MEJA KERJA REZA.
- Memory shard: uncollected 5 → 4 while standing at `(0, 1.5, -31.5)`.
- Frame cost: 15.11 ms/frame averaged over 90 pumped frames at
  `(6, 0.02, -14)` with the hero and 12 NPCs live → ~66 fps headroom.
- Structure: `mergeRigMeshes(root)` at L5100 is the last step of
  `buildHumanCharacterRig`; `flattenStaticGroup(` at 8 sites including the
  four terminal posts; NPC distance culling intact at L7261.

### Known gap

Screenshots and live FPS could not be captured because the browser tab is
occluded (`document.hasFocus() = false`), which pauses `requestAnimationFrame`
and blocks `browser.screenshot`. The first-visual-confirmation of the hair
breakup and rifle silhouette is therefore still open. Nothing else is blocked.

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
