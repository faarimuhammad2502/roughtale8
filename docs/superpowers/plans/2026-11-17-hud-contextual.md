# HUD Kontekstual Implementasi Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Membersihkan seluruh teks statis dari layar bermain dan menggantinya dengan HUD kontekstual ala AAA, dengan pengaturan terkumpul di terminal yang dibuka lewat satu logo monogram.

**Architecture:** Satu sistem toast DOM tunggal (`#hud-toast`) menjadi satu-satunya saluran feedback teks saat bermain. Semua elemen HUD statis dihapus atau dijadikan pemicu toast; pengaturan yang tadinya di HUD dipindah ke tab Pengaturan terminal yang sudah ada. Tidak ada perubahan pada scene 3D, mesh, atau loop render.

**Tech Stack:** HTML/CSS/JS vanilla + Three.js (tidak diubah). Verifikasi lewat browser tool (DOM assertion, console error, FPS).

**Spec:** `docs/superpowers/specs/2026-11-17-hud-contextual-design.md`

## Global Constraints

- Hanya `index_aaa.html` yang boleh diubah. `web-prototype/index.html` **jangan disentuh**.
- 60 FPS dan 0 console error setelah setiap task.
- Jumlah mesh 3D tetap **1.092**. Tidak boleh menambah `THREE.Mesh`.
- 3 aturan performa tetap utuh: `mergeRigMeshes(root)` di dalam `buildHumanCharacterRig`, `flattenStaticGroup(...)` untuk tiap prop statis baru, culling NPC `< 60 m`.
- Logo wajib SVG inline — **tidak ada file gambar baru**.
- Tidak ada sistem save/load.
- Semua fitur lama tetap jalan: start screen, 3 mode kamera (`V`), senter (`F`), lompat (`Space`), sprint (`Shift`), interaksi (`E`), 5 shard, dialog NPC + 4 pos lapangan, radar, KAMI Anomaly, `TAB`/`M`/`ESC` buka-tutup terminal.
- Tidak ada penulisan DOM per-frame baru. Semua toast dipicu event.

## Review Focus

1. **Prompt `[E]` saat terminal terbuka** — kalau terminal dibuka tepat saat pemain berdiri di dekat NPC, prompt tidak boleh tembus di atas menu.
2. **`TAB` saat fokus di slider terminal** — menekan `TAB` di dalam menu tidak boleh memindah fokus browser, harus tetap toggle menu.
3. **Zona berubah berkali-kali di perbatasan** — pemain mondar-mandir di `z = 22` tidak boleh membanjiri toast zona.
4. **Dialog NPC terbuka saat shard diambil** — toast shard dan modal dialog tidak boleh saling menutupi sampai tidak terbaca.
5. **Pemain menekan `V` berkali-kali cepat** — toast kamera tidak boleh menumpuk atau meninggalkan teks hantu.

---

### Task 1: Buang blok terminal duplikat

**Files:**
- Modify: `index_aaa.html` (hapus blok `#survival-menu-modal` kedua)

**Interfaces:**
- Consumes: tidak ada.
- Produces: DOM dengan tepat satu `#survival-menu-modal`, satu `#btn-terminal-close-top`, satu `#btn-terminal-close-bottom`. Semua task berikutnya mengasumsikan ini.

- [ ] **Step 1: Tulis pemeriksaan yang gagal**

Lewat browser tool, di halaman game yang sudah masuk dunia:

```js
JSON.stringify({
  modals: document.querySelectorAll('#survival-menu-modal').length,
  closeTop: document.querySelectorAll('#btn-terminal-close-top').length,
  closeBottom: document.querySelectorAll('#btn-terminal-close-bottom').length
})
```

- [ ] **Step 2: Jalankan, pastikan gagal**

Expected sekarang: `{"modals":2,"closeTop":2,"closeBottom":2}`.

- [ ] **Step 3: Hapus blok duplikat**

Di `index_aaa.html`, hapus dari baris komentar `<!-- SURVIVAL TERMINAL, INSTRUCTION CODEX & SETTINGS MODAL -->` yang **kedua** (saat ini L1536) sampai `</div>` penutup blok itu (saat ini L1786), tepat sebelum `<div id="dialog-modal">`.

Patokan aman: blok yang dihapus adalah yang header-nya berbunyi
`ROUGHTALE8 // SURVIVAL TERMINAL`. Blok yang **disimpan** header-nya
`TERMINAL PROTOKOL EVASI // SIKLUS VIII`.

Jangan hapus CSS-nya dulu (dipakai blok yang disimpan). Hanya HTML.

- [ ] **Step 4: Jalankan pemeriksaan, pastikan lulus**

Expected: `{"modals":1,"closeTop":1,"closeBottom":1}`. Console error tetap 0.

- [ ] **Step 5: Commit**

```bash
git add index_aaa.html
git commit -m "refactor(hud): remove duplicated survival terminal markup"
```

---

### Task 2: Sistem toast tunggal

**Files:**
- Modify: `index_aaa.html` (CSS blok baru setelah `#anomaly-flash`; HTML setelah `#anomaly-flash`; JS setelah deklarasi `shardToast`)

**Interfaces:**
- Consumes: tidak ada.
- Produces:
  - DOM: `<div id="hud-toast"><span class="hud-toast-text"></span></div>`
  - `function showHudToast(text: string, opts?: { duration?: number, tone?: 'info'|'warn'|'good'|'bad' }): void`
  - Kelas CSS pada `#hud-toast`: `.show`, `.tone-info`, `.tone-warn`, `.tone-good`, `.tone-bad`. Default `info`.

- [ ] **Step 1: Tulis pemeriksaan yang gagal**

```js
(async () => {
  const before = !!document.getElementById('hud-toast');
  window.showHudToast?.('TEST TOAST', { duration: 300 });
  return JSON.stringify({ exists: before, fn: typeof window.showHudToast });
})()
```

- [ ] **Step 2: Jalankan, pastikan gagal**

Expected: `{"exists":false,"fn":"undefined"}`.

- [ ] **Step 3: Tambah CSS**

Sisipkan setelah aturan `#anomaly-flash.active`:

```css
#hud-toast {
  position: fixed;
  left: 50%;
  top: 26px;
  transform: translateX(-50%) translateY(-8px);
  padding: 8px 20px;
  border-radius: 9999px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  letter-spacing: 2px;
  white-space: nowrap;
  color: #e2e8f0;
  background: rgba(9, 13, 22, 0.9);
  border: 1px solid rgba(56, 189, 248, 0.45);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.7);
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.28s ease, transform 0.28s ease;
  z-index: 40;
}
#hud-toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
#hud-toast.tone-warn { color: #fecaca; border-color: rgba(239, 68, 68, 0.7); }
#hud-toast.tone-good { color: #a7f3d0; border-color: rgba(52, 211, 153, 0.6); }
#hud-toast.tone-bad  { color: #fca5a5; border-color: rgba(220, 38, 38, 0.8); }
```

Catatan posisi: toast ditaruh di **atas-tengah** dan menjadi **saudara** `#hud-overlay`
(bukan anaknya). Alasannya, modal dialog NPC menempel di `bottom: 95px`; toast
bawah-tengah akan tertutup dialog. Dengan `top: 26px`, toast tidak bertabrakan
dengan dialog (`bottom: 95px`), tidak menabrak alert KAMI (`top: 92px`), dan
`z-index: 40` membuatnya di bawah start screen (50), dialog (99), dan terminal (100).

- [ ] **Step 4: Tambah markup**

Sisipkan **setelah** `</div>` penutup `#hud-overlay` (tepat sebelum komentar
`<!-- NPC & Landmark Dialogue Modal -->`):

```html
<div id="hud-toast"><span class="hud-toast-text"></span></div>
```

- [ ] **Step 5: Tambah JS**

Dekat deklarasi `shardToast` (cari `let shardToastTimer = null;`), tambahkan sebelum fungsi `showShardToast`:

```js
const hudToastEl = document.getElementById('hud-toast');
const hudToastTextEl = hudToastEl ? hudToastEl.querySelector('.hud-toast-text') : null;
let hudToastTimer = null;

function showHudToast(text, opts = {}) {
  if (!hudToastEl || !hudToastTextEl) return;
  const duration = opts.duration ?? 2400;
  const tone = opts.tone || 'info';
  hudToastTextEl.textContent = text;
  hudToastEl.classList.remove('tone-info', 'tone-warn', 'tone-good', 'tone-bad');
  hudToastEl.classList.add('tone-' + tone);
  hudToastEl.classList.add('show');
  if (hudToastTimer) clearTimeout(hudToastTimer);
  hudToastTimer = setTimeout(() => {
    hudToastEl.classList.remove('show');
    hudToastTimer = null;
  }, duration);
}
window.showHudToast = showHudToast;
```

`s?"` semantik: toast baru menimpa yang lama (bukan antre) supaya layar tidak menumpuk.

- [ ] **Step 6: Jalankan pemeriksaan, pastikan lulus**

```js
(async () => {
  window.showHudToast('TEST TOAST', { duration: 400, tone: 'warn' });
  const el = document.getElementById('hud-toast');
  const shown = el.classList.contains('show');
  const tone = el.classList.contains('tone-warn');
  const text = el.querySelector('.hud-toast-text').textContent;
  return JSON.stringify({ shown, tone, text });
})()
```

Expected: `{"shown":true,"tone":true,"text":"TEST TOAST"}`. Setelah 400 ms, `classList.contains('show')` jadi `false`.

- [ ] **Step 7: Migrasi toast shard**

Ganti isi `showShardToast` supaya mendelegasikan, dan panggil `showHudToast` di `collectMemoryShard`:

- Di `collectMemoryShard`, ganti baris
  `showShardToast(\`[MEMORY RECOVERED] ${sh.title} (${collectedShards}/5)\`, 6000);`
  menjadi
  `showHudToast(\`MEMORY SHARD ${collectedShards} / 5\`, { duration: 2600, tone: 'good' });`
- Untuk shard terakhir (`collectedShards === 5`), panggil juga
  `showHudToast('ARSIP SIKLUS VII LENGKAP', { duration: 3500, tone: 'good' });`
  berurutan setelahnya.

- [ ] **Step 8: Verifikasi shard**

Ambil satu shard lewat teleport pemain ke `0, 1.5, -33` lalu tekan `E`. Expected:
`#hud-toast` menampilkan `MEMORY SHARD 1 / 5` dengan kelas `tone-good`, dan modal
memori terbuka seperti biasa. Toast harus tetap terbaca dan tidak tertutup modal:

```js
(() => {
  const t = document.getElementById('hud-toast').getBoundingClientRect();
  const d = document.getElementById('dialog-modal').getBoundingClientRect();
  const overlap = !(t.bottom <= d.top || t.top >= d.bottom || t.right <= d.left || t.left >= d.right);
  return JSON.stringify({ overlap, toastTop: Math.round(t.top), dialogTop: Math.round(d.top) });
})()
```

Expected: `overlap: false`.

- [ ] **Step 9: Commit**

```bash
git add index_aaa.html
git commit -m "feat(hud): add single contextual toast channel"
```

---

### Task 3: Bersihkan teks statis HUD

**Files:**
- Modify: `index_aaa.html` (HTML `#hud-overlay`, CSS, JS pemicu)

**Interfaces:**
- Consumes: `showHudToast(text, opts)` dari Task 2.
- Produces:
  - `function setZoneLabel(text: string, isAnomaly?: boolean): void` — menulis label zona tersembunyi dan memicu toast hanya saat teks berubah.
  - `#zone-display` tetap ada di DOM tapi `display: none`.
  - `#cam-mode-label` **dihapus**; `cycleCameraMode()` dan `setSpecificCameraMode()` memakai `showHudToast`.

- [ ] **Step 1: Tulis pemeriksaan yang gagal**

```js
(() => {
  const texts = [...document.querySelectorAll('#hud-overlay *')]
    .filter(e => !e.children.length && e.checkVisibility({ opacityProperty: true, visibilityProperty: true }))
    .map(e => e.textContent.trim())
    .filter(Boolean);
  return JSON.stringify({ visibleTexts: texts });
})()
```

Expected sekarang: array berisi `ROUGHTALE8`, `CAMERA: ...`, `DISTRICT 8 : ...`, `SHARDS: 0 / 5`, `AUDIO ON`, `08:17 AM`, `// PROTOKOL & PENGATURAN : TAB`, `SECTOR RADAR`, `CYCLE 08 // PERSISTENCE PROTOCOL`, `TEKAN [TAB] ...`, `SURVIVOR // CYCLE 08`, `EIDON`, `CONDITION: FINE`.

- [ ] **Step 2: Hapus elemen HTML statis**

Di dalam `#hud-overlay`, hapus:

| Elemen | Alasan |
|---|---|
| `.hud-brand` beserta `.game-title` dan `.game-subtitle#cam-mode-label` | branding pindah ke terminal; kamera jadi toast |
| `.time-badge` | statis, nilainya tidak pernah berubah |
| `<button id="btn-audio-toggle">` beserta dua SVG dan `#audio-toggle-text` | kontrol audio sudah ada di tab Pengaturan |
| `.hud-briefing-tag` | teks instruksi, sudah digantikan logo |
| `.radar-label` (di dalam `.radar-box`) | radar tetap, teksnya dibuang |
| `.vital-tag` dan `.vital-name` | flavor saja |

Pertahankan: `#zone-display`, `#shard-counter` (isi teksnya diganti), `#anomaly-alert`, `#anomaly-flash`, `#prompt-container`, `#radar-canvas`, `#hud-condition`.

- [ ] **Step 3: Sembunyikan sisa teks statis**

CSS:

```css
#zone-display { display: none; }
#shard-counter { display: none; }
#hud-condition { opacity: 0; transition: opacity 0.3s ease; }
#hud-condition.active { opacity: 1; }
```

- [ ] **Step 4: Ganti label kamera dengan toast**

Di `cycleCameraMode()` dan `setSpecificCameraMode(mode)`, hapus baris `camModeLabel.innerText = camModeNames[cameraMode];` dan ganti dengan:

```js
showHudToast(camModeNames[cameraMode].replace(' [V]', ''), { duration: 1800 });
```

Hapus `const camModeLabel = document.getElementById('cam-mode-label');`.

- [ ] **Step 5: Ganti label zona dengan `setZoneLabel`**

Tambahkan dekat `const zoneDisplay = document.getElementById('zone-display');`:

```js
let lastZoneLabel = '';

function setZoneLabel(text, isAnomaly = false) {
  if (text === lastZoneLabel) {
    zoneDisplay.classList.toggle('anomaly', isAnomaly);
    return;
  }
  lastZoneLabel = text;
  zoneDisplay.innerText = text;
  zoneDisplay.classList.toggle('anomaly', isAnomaly);
  showHudToast(text, { duration: 2800, tone: isAnomaly ? 'warn' : 'info' });
}
```

Lalu di blok Zone Detection (`// Zone Detection`), ganti semua `zoneDisplay.innerText = ...` + `classList.add/remove('anomaly')` menjadi panggilan `setZoneLabel("...", isAnomaly)`. Contoh:

```js
if (p.x < -16 && p.z >= 20 && p.z <= 44) {
  setZoneLabel("[ALERT] SECTOR 07 : MAINTENANCE ALLEYWAY // ANOMALY DETECTED", true);
} else if (p.z > 58) {
  setZoneLabel("DISTRICT 8 : NORTH PERIMETER & GATE 8 CHECKPOINT", false);
} else if (p.z >= -8 && p.z <= 22) {
  setZoneLabel("DISTRICT 8 : THE MONUMENT PLAZA", false);
} else if (p.z >= -24 && p.z < -8) {
  setZoneLabel("DISTRICT 8 : QUARANTINE MEDICAL OUTPOST & OVERPASS", false);
} else {
  setZoneLabel("DISTRICT 8 : CENTRAL PROMENADE", false);
}
```

- [ ] **Step 6: Buat `#hud-condition` kontekstual**

Di blok tabrakan KAMI (cari `Update HUD condition status`):

- Setelah `condEl.innerText = 'CONDITION: [DESYNC // CORRUPTED]'`, tambahkan
  `condEl.classList.add('active');`
- Di `setTimeout(..., 6800)` yang menulis `condEl.innerText = 'CONDITION: FINE'`,
  tambahkan `condEl.classList.remove('active');`

Hasilnya: elemen kondisi hanya terlihat selama desync sampai stabil kembali,
lalu menghilang. Saat normal tidak ada teks `CONDITION: FINE` di layar.

- [ ] **Step 7: Pemicu toast masuk dunia**

Di `enterWorld()`, setelah `startOverlay.classList.add('hidden');`, tambahkan:

```js
showHudToast('DISTRICT 8 : CENTRAL PROMENADE', { duration: 2800 });
```

- [ ] **Step 8: Hapus binding audio HUD yang sudah mati**

Hapus `const btnAudioToggle = document.getElementById('btn-audio-toggle');` dan seluruh blok `if (btnAudioToggle) { ... }` yang menangani klik audio di HUD. Kontrol audio tetap ada di tab Pengaturan (`#btn-toggle-bgm`, `#slider-bgm`, `#slider-sfx`).

- [ ] **Step 9: Jalankan pemeriksaan, pastikan lulus**

Ulangi Step 1. Expected: `{"visibleTexts":[]}` saat berdiri diam di zona awal (tidak ada teks apa pun yang terlihat di `#hud-overlay`). Console error 0.

- [ ] **Step 10: Verifikasi tidak ada yang rusak**

- Tekan `V` → toast `CAMERA: TACTICAL THIRD-PERSON`, kamera berubah.
- Tekan `V` 5× cepat → hanya toast terakhir yang tersisa, tidak ada teks hantu menumpuk.
- Jalan ke `z > 58` → toast `DISTRICT 8 : NORTH PERIMETER & GATE 8 CHECKPOINT`.
- Mondar-mandir di `z ≈ 22` → toast zona tidak berulang-ulang.
- Buka tab Pengaturan, klik slider BGM, lalu tekan `TAB` → menu tertutup dan fokus browser tidak berpindah (cek `document.activeElement.id` bukan elemen di luar game).
- Buka tab Pengaturan → slider BGM/SFX dan tombol MUTE masih berfungsi.

- [ ] **Step 11: Commit**

```bash
git add index_aaa.html
git commit -m "feat(hud): strip static overlay text, route feedback through toasts"
```

---

### Task 4: Logo monogram pengganti tombol teks

**Files:**
- Modify: `index_aaa.html` (HTML `#btn-open-menu`, CSS)

**Interfaces:**
- Consumes: `#btn-open-menu` sudah terikat ke `openSurvivalMenu()` di JS — id tidak berubah, jadi tidak ada perubahan JS.
- Produces: tombol logo 42×42 tanpa teks.

- [ ] **Step 1: Tulis pemeriksaan yang gagal**

```js
(() => {
  const b = document.getElementById('btn-open-menu');
  const r = b.getBoundingClientRect();
  return JSON.stringify({
    text: b.innerText.trim(),
    w: Math.round(r.width), h: Math.round(r.height),
    hasSvg: !!b.querySelector('svg')
  });
})()
```

Expected sekarang: `text` berisi `// PROTOKOL & PENGATURAN : TAB`, `hasSvg: false`.

- [ ] **Step 2: Ganti markup tombol**

Ganti seluruh isi `<button class="menu-trigger-btn" id="btn-open-menu" ...>` dengan:

```html
<button class="hud-logo-btn" id="btn-open-menu" title="Terminal Protokol (TAB)" aria-label="Buka terminal protokol dan pengaturan">
  <svg viewBox="0 0 48 48" width="42" height="42" aria-hidden="true">
    <polygon points="24 3 42 13.5 42 34.5 24 45 6 34.5 6 13.5" fill="rgba(8,12,20,0.55)" stroke="currentColor" stroke-width="2"/>
    <polygon points="24 9 36.5 16.5 36.5 31.5 24 39 11.5 31.5 11.5 16.5" fill="none" stroke="currentColor" stroke-width="1" opacity="0.45"/>
    <text x="24" y="29.5" text-anchor="middle" font-family="'JetBrains Mono', monospace" font-size="12" font-weight="700" fill="#ffffff">R8</text>
  </svg>
</button>
```

- [ ] **Step 3: Tambah CSS**

```css
.hud-logo-btn {
  width: 42px;
  height: 42px;
  padding: 0;
  background: none;
  border: none;
  color: #38bdf8;
  cursor: pointer;
  opacity: 0.32;
  transition: opacity 0.25s ease, filter 0.25s ease;
  pointer-events: auto;
  display: flex;
  align-items: center;
  justify-content: center;
}
.hud-logo-btn:hover,
.hud-logo-btn:focus-visible {
  opacity: 1;
  filter: drop-shadow(0 0 10px rgba(56, 189, 248, 0.55));
}
```

Hapus aturan `.menu-trigger-btn`, `.menu-trigger-btn:hover`, dan `.menu-trigger-btn .bracket` yang sudah tidak terpakai (kecuali masih dipakai elemen lain — verifikasi dulu dengan mencari `menu-trigger-btn` di file).

- [ ] **Step 4: Jalankan pemeriksaan, pastikan lulus**

Expected: `text === ""`, `w === 42`, `h === 42`, `hasSvg: true`.

- [ ] **Step 5: Verifikasi perilaku**

Klik logo → terminal terbuka. Tekan `TAB` → tertutup. Tekan `M` → terbuka. Tekan `ESC` → tertutup. Console error 0.

- [ ] **Step 6: Commit**

```bash
git add index_aaa.html
git commit -m "feat(hud): replace text menu trigger with monogram logo button"
```

---

### Task 5: Rapikan terminal

**Files:**
- Modify: `index_aaa.html` (HTML header terminal, CSS `#survival-menu-modal`, JS `openSurvivalMenu`/`closeSurvivalMenu`)

**Interfaces:**
- Consumes: `openSurvivalMenu()`, `closeSurvivalMenu()` yang sudah ada.
- Produces: `#hud-overlay` diberi kelas `.hud-dimmed` saat terminal terbuka.

- [ ] **Step 1: Tambah branding ke header terminal**

Di blok terminal yang disimpan, di dalam `.terminal-title-group`, sisipkan di atas `.terminal-title`:

```html
<div class="terminal-brand">ROUGHTALE8</div>
```

CSS:

```css
.terminal-brand {
  font-family: 'Syne', sans-serif;
  font-size: 15px;
  font-weight: 800;
  letter-spacing: 4px;
  color: #38bdf8;
  opacity: 0.85;
}
```

- [ ] **Step 2: Ringkas tombol tutup**

Ganti isi `#btn-terminal-close-top` menjadi ikon saja:

```html
<span aria-hidden="true">&times;</span>
```

Tambahkan `aria-label="Tutup terminal"` pada tombol. CSS `.terminal-close-btn` diberi `font-size: 20px; line-height: 1; padding: 6px 12px;`.

- [ ] **Step 3: Sembunyikan HUD saat terminal terbuka**

CSS:

```css
#hud-overlay.hud-dimmed { opacity: 0; pointer-events: none; }
#hud-overlay { transition: opacity 0.22s ease; }
```

JS: di `openSurvivalMenu()` tambahkan `document.getElementById('hud-overlay').classList.add('hud-dimmed');`, di `closeSurvivalMenu()` tambahkan `...classList.remove('hud-dimmed');`.

- [ ] **Step 4: Redupkan HUD saat dialog NPC terbuka**

Di `openDialog()` setelah `dialogModal.classList.add('open');` tambahkan:

```js
document.getElementById('hud-overlay').classList.add('hud-dimmed');
```

Di `closeDialog()` setelah `dialogModal.classList.remove('open');` tambahkan:

```js
document.getElementById('hud-overlay').classList.remove('hud-dimmed');
```

Ini yang mencegah prompt `[E]` tembus di atas modal dialog, dan memastikan logo serta radar tidak menimpa teks dialog.

- [ ] **Step 5: Verifikasi**

Buka terminal → HUD (logo, radar) hilang total. Tutup → kembali. Ketiga tab berpindah dengan benar. Slider BGM/SFX, tombol MUTE, tombol kamera 0/1/2, toggle bloom/grain/chroma semuanya masih merespons. Buka dialog NPC → logo dan radar hilang, prompt `[E]` tidak terlihat menembus modal. Tutup dialog → semuanya kembali. Console error 0.

- [ ] **Step 6: Commit**

```bash
git add index_aaa.html
git commit -m "feat(hud): polish terminal header and hide HUD while menu is open"
```

---

### Task 6: Radar minimal dan kondisi kontekstual

**Files:**
- Modify: `index_aaa.html` (CSS `.radar-box`, JS `updateKamiAnomaly`)

**Interfaces:**
- Consumes: `#radar-box` tidak punya id — gunakan selector `.radar-box`.
- Produces: `.radar-box` redup saat normal, terang saat anomali aktif.

- [ ] **Step 1: Perkecil dan redupkan radar**

CSS `.radar-box`: ubah `width`/`height` dari `120px` menjadi `96px`, tambahkan:

```css
opacity: 0.42;
transition: opacity 0.35s ease;
```

Tambahkan:

```css
.radar-box.alert { opacity: 0.9; border-color: rgba(239, 68, 68, 0.6); }
```

`#radar-canvas` tetap `width: 100%; height: 100%` sehingga kanvas internal 120 px mengecil mulus. Tidak ada perubahan pada `drawRadar()`.

- [ ] **Step 2: Hubungkan ke status anomali**

Di `updateKamiAnomaly`, dekat baris `anomalyAlertEl.classList.toggle('active', anomalyActive);`, tambahkan:

```js
const radarBox = document.querySelector('.radar-box');
if (radarBox) radarBox.classList.toggle('alert', anomalyActive);
```

Ganti baris `zoneIndicatorEl.style.opacity = anomalyActive ? '0' : '';` dengan tidak melakukan apa pun (hapus), karena `#zone-display` sudah `display: none`.

- [ ] **Step 3: Verifikasi**

Saat patroli normal: radar 96 px, opacity ±0.42, tanpa teks. Saat KAMI masuk mode alert: radar naik ke 0.9 dan border merah. Kembali normal: redup lagi. Console error 0. FPS tetap 60.

- [ ] **Step 4: Commit**

```bash
git add index_aaa.html
git commit -m "feat(hud): minimal dimmed radar with anomaly highlight"
```

---

### Task 7: Regresi penuh

**Files:**
- Tidak ada perubahan kode kecuali perbaikan yang ditemukan di sini.

**Interfaces:**
- Consumes: seluruh hasil Task 1–6.
- Produces: bukti lulus.

- [ ] **Step 1: Syntax check**

```powershell
$html = Get-Content -Raw "index_aaa.html"
$m = [regex]::Matches($html, '(?s)<script type="module">(.*?)</script>')
Set-Content -Path "$env:TEMP\opencode\rt8_check.mjs" -Value $m[$m.Count-1].Groups[1].Value -Encoding UTF8
node --check "$env:TEMP\opencode\rt8_check.mjs"
```

Expected: exit code `0`.

- [ ] **Step 2: Muat halaman bersih**

Buka `http://127.0.0.1:8090/index_aaa.html` di satu tab saja. Expected: 0 console error.

- [ ] **Step 3: Verifikasi layar bersih**

Setelah masuk dunia dan berdiri diam 3 detik:

```js
JSON.stringify({
  visibleTexts: [...document.querySelectorAll('#hud-overlay *')]
    .filter(e => !e.children.length && e.checkVisibility({ opacityProperty: true, visibilityProperty: true }))
    .map(e => e.textContent.trim()).filter(Boolean),
  modals: document.querySelectorAll('#survival-menu-modal').length,
  logo: !!document.querySelector('.hud-logo-btn svg'),
  radarLabel: !!document.querySelector('.radar-label')
})
```

Expected: `visibleTexts: []`, `modals: 1`, `logo: true`, `radarLabel: false`.

- [ ] **Step 4: Verifikasi fitur lama**

- Start screen muncul → `MASUK KE DISTRICT 8` jalan.
- `V` 3× → ketiga mode kamera berganti + toast tiap ganti.
- `F` → senter nyala/mati.
- `Space` → lompat. `Shift` → sprint.
- Dekati 4 pos lapangan (`9.2,-20.5`, `-6.5,-7.5`, `-5.2,6.5`, `-8.2,42`) → prompt muncul, `E` membuka dialog dengan judul masing-masing.
- Ambil 1 shard → toast `MEMORY SHARD n / 5` + modal memori.
- Dekati NPC warga → dialog terbuka.
- Radar berputar dan menandai anomaly saat dekat.
- KAMI mengejar → alert merah, flash, kondisi `DESYNC` muncul lalu hilang.

- [ ] **Step 5: Ukur performa**

Dengan satu tab fokus saja:

```js
new Promise(res => { let n = 0; const t0 = performance.now();
  function f(){ n++; const dt = performance.now() - t0;
    if (dt < 5000) requestAnimationFrame(f); else res(+(n/(dt/1000)).toFixed(1)); }
  requestAnimationFrame(f); })
```

Expected: **≥ 58 FPS**. Mesh count tetap 1.092:

```js
(() => { let m = 0; window.__ROUGHTALE8.scene.traverse(o => { if (o.isMesh) m++; }); return m; })()
```

- [ ] **Step 6: Verifikasi 3 aturan performa**

```powershell
Select-String -Path "index_aaa.html" -Pattern "mergeRigMeshes\(root\)","flattenStaticGroup\(","npc.group.visible" | Select-Object LineNumber, Line
```

Expected: ketiganya masih ada.

- [ ] **Step 7: Commit**

```bash
git add index_aaa.html docs/superpowers
git commit -m "chore: verify contextual HUD regression pass"
```

---

## Catatan Pelaksanaan

- Line number di rencana ini memakai kondisi file saat rencana ditulis; setelah tiap task, nomor bergeser. Selalu cari berdasarkan simbol/teks, bukan nomor baris.
- `separuh` HTML yang dihapus di Task 1 adalah ±251 baris. Setelah itu `btn-terminal-close-bottom` hanya tersisa satu, sehingga binding `btnTerminalCloseBottom` di JS tetap valid.
- Jangan menyentuh `web-prototype/index.html` dalam keadaan apa pun.
