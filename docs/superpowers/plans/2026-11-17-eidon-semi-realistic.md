# Eidon Semi-Realistis + Rifle Sandang — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Mengganti Eidon yang terlihat seperti susunan balok dengan karakter semi-realistis beranatomi, dan menyandangkan rifle yang dibangun ulang dari geometri rifle Elena yang sudah ada.

**Architecture:** Semua perubahan berada di dalam `createHumanCharacterRig(opts)` di `index_aaa.html`. Detail mahal digerbangi `heroDetail` (`archetype === 'eidon'`), sehingga 12 NPC tetap memakai build ringan. Setiap mesh baru ditambahkan sebelum `mergeRigMeshes(root)`, jadi tetap digabung per material.

**Tech Stack:** Three.js r160+ (module), geometri prosedural, `MeshStandardMaterial`, browser Chromium in-app untuk verifikasi.

**Spec:** `docs/superpowers/specs/2026-11-17-eidon-semi-realistic-design.md`

## Global Constraints

- Hanya `index_aaa.html` yang diubah untuk kode; `web-prototype/index.html` tidak boleh disentuh.
- `mergeRigMeshes(root)` tetap panggilan terakhir di `buildHumanCharacterRig` sebelum `return`.
- `flattenStaticGroup(group)` tetap dipakai pada setiap prop statis baru (tidak ada prop baru di plan ini).
- NPC distance culling `< 60 m` (`npc.group.visible`) tidak berubah.
- FPS ≥ 58 (target 60), 0 console error, mesh scene ≤ 1.125 (baseline 1.092).
- Tidak ada file aset baru. Tidak ada save/load.
- Eidon tetap 17 tahun: rambut hitam acak, jaket gelap berhood, kaus baja-biru, tas kanvas, cargo gelap, boot.
- Semua teks HUD tetap lewat `showHudToast`; tidak ada teks HUD statis baru.
- Verifikasi memakai server `http://127.0.0.1:8090/index_aaa.html`.

## Review Focus

1. **Clipping kepala:** hood, fringe, dan sideburn bisa saling menembus di kamera dekat — harus dicek dari samping dan belakang.
2. **Clipping senjata:** rifle di punggung bisa menembus tas, bahu, atau kepala saat `chestNode` bernapas — cek tiga mode kamera.
3. **First-person:** kamera mode 1 berada di dalam kepala; rambut atau kerah baru tidak boleh menutupi layar.
4. **NPC regresi:** material baru atau detail hero yang bocor ke NPC bisa membuat 12 NPC berubah berat/aneh.
5. **Merge transform:** mesh yang ditambahkan setelah `mergeRigMeshes` tidak ikut tergabung; weapon wajib ditambahkan sebelum panggilan itu.

---

### Task 1: Tengkorak dan wajah berstruktur

**Files:**
- Modify: `index_aaa.html` (blok kepala, sekarang di sekitar L4222–4346)

**Interfaces:**
- Consumes: `headGroup`, `matSkin`, `matHair`, `matEyeWhite`, `heroDetail`
- Produces: `root.userData.rigParts.headSculpt = true` (dibaca Task 6)

- [ ] **Step 1: Tulis tes yang gagal**

Browser evaluate:

```js
const parts = window.__ROUGHTALE8.eidonRig.root.userData.rigParts;
assert(parts && parts.headSculpt === true, 'headSculpt flag missing');
assert(window.__ROUGHTALE8.eidonRig.headGroup.children.length >= 5, 'head too sparse');
```

Expected sekarang: FAIL — `rigParts` undefined.

- [ ] **Step 2: Verifikasi tes gagal**

Jalankan evaluate di atas. Expected: FAIL `headSculpt flag missing`.

- [ ] **Step 3: Implementasi**

Ganti `cranium` + `jaw` + 2 `cheek` + `chin` dengan satu `SphereGeometry(0.125, 24, 20)` yang vertex-nya digeser sebelum render, memakai aturan di spec §7.1. Pertahankan:

- `headGroup.position.set(0, 0.62, 0.01)` dan `neck`.
- `matSkin` untuk tengkorak.
- Dahi menyempit 6% di `y > 0.02`; rahang menyempit 22% x / 18% z di `y < -0.03` dan maju 0.012 z.
- Orbita cekung 0.004 di `z > 0.05`, `-0.02 < y < 0.05`.
- Pangkal hidung cekung 0.003 di `z > 0.06`, `y ≈ 0.06`.
- Tulang pipi menonjol 0.004 di `|x| > 0.07`, `0 < y < 0.04`.

Lalu wajah sesuai spec §7.2: kelopak torus-arc atas/bawah, kornea bening + titik cahaya, hidung (pangkal, batang, ujung, 2 sayap, 2 lubang), bibir atas/bawah + garis gelap + filtrum, telinga bentuk C dengan rim. Semua memakai `matSkin` / `matEyeWhite` yang sudah ada.

Set `root.userData.rigParts = { headSculpt: true, hairStrands: 0, weaponParts: 0 }` sebelum `mergeRigMeshes(root)`.

- [ ] **Step 4: Verifikasi lulus**

Evaluate ulang tes Step 1. Expected: PASS. Lalu screenshot close-up wajah (kamera ketiga, dekat) dan periksa: tidak ada jahitan bola, rahang menyempit, mata punya kelopak.

- [ ] **Step 5: Commit**

```bash
git add index_aaa.html
git commit -m "feat(eidon): sculpt single-mesh skull and structured face"
```

---

### Task 2: Rambut berhelai

**Files:**
- Modify: `index_aaa.html` (blok rambut `hairStyle === 'tousled'`, sekitar L4419)

**Interfaces:**
- Consumes: `headGroup`, `matHair`, `heroDetail`, `root.userData.rigParts`
- Produces: `root.userData.rigParts.hairStrands = heroDetail ? 26 : 12`

- [ ] **Step 1: Tulis tes yang gagal**

```js
const n = window.__ROUGHTALE8.eidonRig.root.userData.rigParts.hairStrands;
assert(n === 26, 'expected 26 hero hair strands, got ' + n);
const npc = window.__ROUGHTALE8.npcs[0].group.userData.rigParts;
assert(!npc || npc.hairStrands <= 12, 'NPC hair not reduced');
```

Expected: FAIL — nilai 0 dari Task 1.

- [ ] **Step 2: Verifikasi tes gagal**

Expected: FAIL `expected 26 hero hair strands, got 0`.

- [ ] **Step 3: Implementasi**

Ganti kubah/kapsul rambut `tousled` dengan sistem di spec §7.3:

- 3 shell bola bertumpuk radius 0.128 / 0.132 / 0.136, `thetaLength` 0.30 / 0.26 / 0.22, masing-masing rotasi beda ±1.5°.
- 26 helai kapsul melengkung untuk Eidon, 12 untuk NPC. Panjang 0.05–0.11, jitter deterministik ±0.004.
- Fringe 5 helai lebih panjang menyapu dahi ke kanan, sideburn di depan telinga, nape di belakang leher.
- Semua memakai `matHair`, ditambahkan ke `headGroup`.

Set `root.userData.rigParts.hairStrands = heroDetail ? 26 : 12` (pertahankan `headSculpt: true`).

- [ ] **Step 4: Verifikasi lulus**

Evaluate tes Step 1. Expected: PASS. Screenshot close-up depan, samping, belakang: tidak ada permukaan halus seperti helm; fringe tidak menutup mata; tidak menembus hood.

- [ ] **Step 5: Commit**

```bash
git add index_aaa.html
git commit -m "feat(eidon): layered strand hair with fringe and sideburns"
```

---

### Task 3: Siluet pakaian yang belum ada

**Catatan hasil inspeksi:** lengan dan kaki **sudah** memakai capsule menyempit, deltoid, siku, lutut, dan calf bulge (L4486–4723). Tidak perlu dibangun ulang. Yang belum ada: trapezius, hem jaket, manset pinggang, dan dua kantong dada.

**Files:**
- Modify: `index_aaa.html` (blok jaket L3955–3998, `upperBody` sebelum lengan)

**Interfaces:**
- Consumes: `chestNode`, `matOuter`, `matInner`, `matChrome`, `heroDetail`
- Produces: `root.userData.rigParts.silhouetteDetail = true`

- [ ] **Step 1: Tulis tes yang gagal**

```js
const parts = window.__ROUGHTALE8.eidonRig.root.userData.rigParts;
assert(parts.silhouetteDetail === true, 'silhouette detail flag missing');
```

Expected: FAIL.

- [ ] **Step 2: Verifikasi tes gagal**

Expected: FAIL `silhouette detail flag missing`.

- [ ] **Step 3: Implementasi**

Hanya untuk `heroDetail`:

- Dua bidang miring kecil sebagai trapezius di antara leher dan bahu.
- Hem jaket: cincin tipis `CylinderGeometry` mengelilingi pinggang di ujung bawah jaket.
- Manset pinggang: strip horizontal tipis di `y` hem.
- Dua flap kantong dada di `x ±0.11`, `y 0.30`, `z 0.155`, ukuran 0.075 × 0.09 × 0.012, plus garis jahitan atas.
- Dua lipatan kain tipis di pinggang (kiri/kanan) memakai `matOuter`.

Jangan menyentuh `buildHumanArm` atau `buildHumanLeg`.

Set `root.userData.rigParts.silhouetteDetail = true`.

- [ ] **Step 4: Verifikasi lulus**

Evaluate tes Step 1. Expected: PASS. Screenshot dari belakang dan samping: hem dan kantong terbaca, tidak ada mesh menembus jaket.

- [ ] **Step 5: Commit**

```bash
git add index_aaa.html
git commit -m "feat(eidon): jacket hem, chest pockets and trapezius"
```

---

### Task 4: Tas kanvas membulat

**Files:**
- Modify: `index_aaa.html` (blok tas L4126–4169)

**Interfaces:**
- Consumes: `matPack`, `matStrap`, `matChrome`, `upperBody`, `heroDetail`
- Produces: `root.userData.rigParts.backpackDetail = true`

- [ ] **Step 1: Tulis tes yang gagal**

```js
const parts = window.__ROUGHTALE8.eidonRig.root.userData.rigParts;
assert(parts.backpackDetail === true, 'backpack detail flag missing');
```

Expected: FAIL.

- [ ] **Step 2: Verifikasi tes gagal**

Expected: FAIL `backpack detail flag missing`.

- [ ] **Step 3: Implementasi**

Untuk Eidon, ganti kotak tajam `packMain` dengan badan membulat:

- `BoxGeometry(0.255, 0.345, 0.135)` dengan 4 silinder radius 0.030 di sudut vertikal, atau `CapsuleGeometry` pipih — pilih yang menghasilkan siluet tumpul.
- Tutup atas dengan jahitan: strip tipis melintang di `y 0.17`.
- Dua tali bahu **melengkung** (`TorusGeometry` busur atau 3 segmen kapsul) menggantikan `shStrap` kotak.
- Dua gesper `matChrome` di dada.
- Satu saku samping kanan 0.06 × 0.10 × 0.03 dengan flap.
- Jahitan vertikal 2 strip tipis di muka tas.

NPC tetap memakai tas kotak lama.

Set `root.userData.rigParts.backpackDetail = true`.

- [ ] **Step 4: Verifikasi lulus**

Evaluate tes Step 1. Expected: PASS. Screenshot dari belakang: sudut tas tumpul, tali melengkung di bahu, gesper terlihat.

- [ ] **Step 5: Commit**

```bash
git add index_aaa.html
git commit -m "feat(eidon): rounded canvas backpack with curved straps"
```

---

### Task 5: Rifle sandang

**Files:**
- Modify: `index_aaa.html` (sisipkan blok senjata setelah blok tas, sebelum komentar kepala)

**Interfaces:**
- Consumes: `upperBody`, `matDarkMetal`, `matChrome`, `matBoots`, `heroDetail`
- Produces: `root.userData.rigParts.weaponParts = 18`

- [ ] **Step 1: Tulis tes yang gagal**

```js
const parts = window.__ROUGHTALE8.eidonRig.root.userData.rigParts;
assert(parts.weaponParts === 18, 'weapon parts missing: ' + parts.weaponParts);
const gunMat = [];
window.__ROUGHTALE8.eidonRig.root.traverse(o => { if (o.isMesh && o.material.color && o.material.color.getHexString() === '343b44') gunMat.push(o); });
assert(gunMat.length === 1, 'gun material should merge into one mesh, got ' + gunMat.length);
```

Expected: FAIL — `weaponParts` 0.

- [ ] **Step 2: Verifikasi tes gagal**

Expected: FAIL `weapon parts missing: 0`.

- [ ] **Step 3: Implementasi**

Sesuai spec §7.8. Bangun `weaponGroup` dari 18 mesh: popor + bantalan pipi, receiver, magasin, grip, handguard, laras + muzzle, scope (tabung + 2 lensa + 2 dudukan), bolt handle + kenop, trigger guard, 2 loop tali. Material:

- `matGun = new THREE.MeshStandardMaterial({ color: 0x343b44, roughness: 0.48, metalness: 0.62 })`
- Laras/bolt/lensa/gesper memakai `matChrome`.
- Tali dan loop memakai `matBoots`.

Penempatan: `weaponGroup.position.set(0.08, 0.34, -0.26)`, `rotation.z = -0.38`, `upperBody.add(weaponGroup)`. Tali dada terpisah di `(0.02, 0.26, 0.19)`, `rotation.z = 0.42`, panjang 0.62, plus 2 gesper.

Seluruh blok di dalam `if (heroDetail)`. Set `root.userData.rigParts.weaponParts = 18`.

- [ ] **Step 4: Verifikasi lulus**

Evaluate tes Step 1. Expected: PASS. Screenshot ketiga mode kamera: rifle terlihat, popor di pinggang kanan, laras di atas bahu kanan, tali melintang dada, tidak menembus kepala atau tas.

- [ ] **Step 5: Commit**

```bash
git add index_aaa.html
git commit -m "feat(eidon): sling rifle rebuilt from existing scout rifle geometry"
```

---

### Task 6: Regresi penuh dan catatan

**Files:**
- Modify: `docs/superpowers/plans/2026-11-17-eidon-semi-realistic-ledger.md`
- Test: browser evaluate

**Interfaces:**
- Consumes: seluruh hasil Task 1–5
- Produces: catatan keputusan dan hasil akhir

- [ ] **Step 1: Tes regresi gameplay**

Satu evaluate yang memeriksa:

```js
// start screen -> enter; 3 camera toasts; F/Space/Shift tanpa error
// 4 pos lapangan membuka dialog yang benar; VANCE; shard 1/5
// scene meshes <= 1125; npcs === 12
```

Expected: semua benar, 0 console error.

- [ ] **Step 2: Tes performa**

Ukur 5 detik `requestAnimationFrame`: FPS ≥ 58, pixel ratio wajar.

- [ ] **Step 3: Tes tiga aturan performa**

```bash
Select-String -Path index_aaa.html -Pattern "mergeRigMeshes\(root\)","flattenStaticGroup\(","npc.group.visible"
```

Expected: ketiganya ada, `mergeRigMeshes(root)` tetap yang terakhir di rig.

- [ ] **Step 4: Screenshot akhir**

Tiga mode kamera + close-up wajah. Periksa manual terhadap Review Focus.

- [ ] **Step 5: Tulis ledger dan commit**

```bash
git add index_aaa.html docs/
git commit -m "chore: verify Eidon visual and weapon regression pass"
```
