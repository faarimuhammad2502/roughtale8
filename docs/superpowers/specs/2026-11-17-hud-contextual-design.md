# HUD Kontekstual ala AAA — ROUGHTALE8 Sektor 8

**Tanggal:** 17 Nov 2026
**File kerja:** `index_aaa.html` (satu-satunya file yang diubah)
**Status:** menunggu persetujuan Faari

---

## 1. Maksud & Alasan

Faari ingin layar bersih saat bermain, seperti game AAA: tidak ada tumpukan
teks menempel di layar. Semua pemberitahuan dan pengaturan dipindahkan ke
satu menu, dan menu itu dibuka lewat satu logo kecil yang bisa diklik.

Kunci permintaannya: **"semua kata-kata di layar itu bersih"**. Jadi yang
dibersihkan adalah **teks**, bukan fungsi. Bentuk/ikon yang berguna (radar,
crosshair, prompt `[E]`) boleh tetap ada selama tidak ada kata-kata
menggantung.

Pendekatan yang dipilih Faari: **A — HUD Kontekstual**. Elemen muncul hanya
saat ada peristiwa, lalu memudar sendiri. Pendekatan B (bar minimal permanen)
dan C (sinematik total) ditolak.

---

## 2. Kondisi Sekarang (hasil pemetaan)

Saat bermain, layar menampilkan ~14 blok teks:

| Area | Teks | Sifat |
|---|---|---|
| Kiri atas | `ROUGHTALE8`, `CAMERA: RE4 OVER-THE-SHOULDER [V]` | statis |
| Tengah atas | `DISTRICT 8 : CENTRAL PROMENADE` | statis |
| Kanan atas | `SHARDS: 0 / 5`, `AUDIO ON`, `08:17 AM`, `[ // PROTOKOL & PENGATURAN : TAB ]` | statis |
| Alert | `KAMI ANOMALY // SIGNAL DETECTED` | sudah kontekstual |
| Kiri bawah | `SECTOR RADAR`, `CYCLE 08 // PERSISTENCE PROTOCOL`, `TEKAN [TAB] UNTUK PANDUAN SURVIVAL & PENGATURAN` | statis |
| Kanan bawah | `SURVIVOR // CYCLE 08`, `EIDON`, `CONDITION: FINE` | statis |
| Tengah | prompt `[E] ...` | sudah kontekstual |

Temuan tambahan:

1. **Menu `[TAB]` sudah ada** dan berfungsi (3 tab: Panduan, Pengaturan, Lore),
   tapi di dalam file ada **dua blok `#survival-menu-modal` duplikat**
   (L1275 dan L1538). Yang kedua tidak pernah dipakai karena `getElementById`
   selalu mengambil yang pertama — 251 baris / ±12,6 KB HTML mati, plus
   duplikat `id` di DOM.
2. **Tidak ada sistem save** (`localStorage` tidak dipakai di mana pun).
3. **Tidak ada file logo** di `web-prototype/assets`.

---

## 3. Tujuan

- Saat bermain normal: **nol teks persisten**, hanya satu logo ikon di kanan atas.
- Feedback tetap terasa: shard, ganti kamera, audio, anomali, kondisi — semua
  muncul sebagai toast sesaat lalu hilang.
- Semua pengaturan & panduan terkumpul di terminal yang dibuka lewat logo
  (atau `TAB` / `M` / `ESC`).
- Radar tetap berfungsi tapi tanpa label teks, dan meredup saat tidak
  dibutuhkan.

## 4. Non-tujuan

- Sistem save/load — tidak dibuat (game masih prototipe, kata Faari).
- Perubahan mekanik KAMI, lore, fauna, atau collapse.
- Perubahan pada `web-prototype/index.html`.
- Menambah model 3D atau mesh baru.

## 5. Anti-tujuan

- Layar benar-benar kosong sampai pemain bingung (itu pendekatan C, ditolak).
- Logo berupa file gambar berat yang memperlambat loading.
- Animasi HUD per-frame yang memakan FPS.

## 6. Batasan

- Hanya `index_aaa.html`.
- 60 FPS, 0 console error, jumlah mesh tidak boleh naik (sekarang 1.092).
- Logo wajib SVG/CSS inline — tanpa aset baru.
- 3 aturan performa tetap utuh: `mergeRigMeshes(root)`,
  `flattenStaticGroup(...)`, culling NPC < 60 m.
- Semua fitur lama tetap jalan: start screen, 3 mode kamera (`V`), senter
  (`F`), lompat (`Space`), sprint (`Shift`), interaksi (`E`), shard, dialog
  NPC, radar, KAMI Anomaly.

---

## 7. Pendekatan yang Dipertimbangkan

| | Cara | Trade-off | Hasil |
|---|---|---|---|
| **A** | HUD kontekstual: elemen muncul saat peristiwa lalu memudar | Butuh sistem toast + timer; pemain sesekali tidak tahu angka shard kalau lupa | **Dipilih Faari** |
| B | Satu bar minimal permanen, ikon saja | Selalu informatif, tapi layar tidak 100% bersih | ditolak |
| C | Nol HUD, semua di menu | Paling bersih, tapi pemain bisa melewatkan shard | ditolak |

---

## 8. Rancangan

### 8.1 Sistem Toast Tunggal

Satu simpul DOM `#hud-toast`, bukan banyak elemen. Fungsi
`showHudToast(teks, opsi)` menampilkan teks selama 2,2–2,8 detik lalu
memudar lewat transisi CSS `opacity`. Tidak ada penulisan DOM per-frame.
Kalau toast baru datang saat yang lama masih tampil, yang baru menimpa
(antrean maksimal 1) supaya layar tidak menumpuk.

Pemicu toast:

| Peristiwa | Teks | Durasi |
|---|---|---|
| Shard diambil | `MEMORY SHARD 3 / 5` | 2,6 s |
| Ganti kamera (`V`) | `CAMERA: RE4 OVER-THE-SHOULDER` | 1,8 s |
| Masuk dunia pertama kali | `DISTRICT 8 : CENTRAL PROMENADE` | 2,8 s |
| Kondisi berubah | `CONDITION: DESYNC // CORRUPTED` | 3,0 s |
| Semua shard lengkap | `ARSIP SIKLUS VII LENGKAP` | 3,5 s |

Catatan: toggle audio **tidak** memakai toast. Kontrolnya sudah pindah ke dalam
terminal, dan saat terminal terbuka HUD memang disembunyikan — toast audio tidak
akan terlihat, jadi tidak dibuat.

### 8.2 Elemen yang Dihapus dari HUD

Dihapus dari layar main, informasinya dipindah atau dibuat kontekstual:

- `.game-title` (`ROUGHTALE8`) → pindah ke header terminal.
- `.game-subtitle` (`CAMERA: ... [V]`) → jadi toast saat `V` ditekan.
- `.time-badge` (`08:17 AM`) → **dihapus total** (statis, tidak pernah berubah,
  tidak ada nilainya).
- `.hud-btn` audio (`AUDIO ON` + ikon) → pindah ke tab Pengaturan
  (slider BGM/SFX sudah ada di sana).
- `.menu-trigger-btn` teks `[ // PROTOKOL & PENGATURAN : TAB ]` → diganti
  tombol logo.
- `.hud-briefing-tag` (`CYCLE 08 // PERSISTENCE PROTOCOL` +
  `TEKAN [TAB] ...`) → **dihapus total**.
- `.radar-label` (`SECTOR RADAR`) → **dihapus**, radar tetap ada tanpa teks.
- `.vital-tag` (`SURVIVOR // CYCLE 08`) dan `.vital-name` (`EIDON`) →
  **dihapus**, flavor saja.
- `.zone-indicator` (`DISTRICT 8 : CENTRAL PROMENADE`) → jadi toast saat
  masuk dunia.

### 8.3 Elemen yang Dipertahankan

- `#prompt-container` — sudah kontekstual, tidak diubah perilakunya.
- `#anomaly-alert` + `#anomaly-flash` — sudah kontekstual.
- `#shard-toast` — digabung ke sistem toast baru agar tidak dobel.
- `#hud-condition` — tetap ada, tapi **hanya terlihat saat kondisi bukan
  `FINE`**. Saat normal tidak menampilkan apa pun.
- `#radar-canvas` — tetap berjalan, ukuran turun dari 120 px ke 96 px,
  opacity 0,42 saat normal dan 0,9 saat anomali aktif. Tanpa teks.
- Vignette, letterbox, crosshair visor — tidak diubah.

### 8.4 Logo Monogram

Tombol bulat 42×42 px di kanan atas, SVG inline:

- Bentuk: heksagon bergaris (echo logo shard) dengan huruf `R8` di tengah.
- Warna: garis `#38bdf8` (sian, warna sistem), `R8` putih.
- Opacity diam 0,32; hover 1,0 dengan glow sian tipis; klik membuka terminal.
- Tidak ada file aset — semuanya SVG path inline, berat ±1 KB di HTML.
- Tetap bisa diakses lewat `TAB` / `M` / `ESC` seperti sekarang.

### 8.5 Perapian Terminal

- Hapus blok `#survival-menu-modal` duplikat (L1536–L1786).
- Header terminal memakai branding yang dulu ada di HUD (`ROUGHTALE8`,
  `SEKTOR 08`, status firmware).
- Tiga tab tetap: `01 PANDUAN`, `02 PENGATURAN`, `03 ARSIP LORE`.
- Tombol tutup: satu ikon `×` di kanan atas, tanpa teks panjang.
- Saat terminal terbuka, `#hud-overlay` disembunyikan (`opacity: 0`,
  `pointer-events: none`) supaya layar tidak dobel.

### 8.6 Perilaku Masuk/ Keluar

- Sebelum `MASUK KE DISTRICT 8`: HUD dan logo tersembunyi.
- Setelah masuk: logo muncul dengan fade 0,6 detik, lalu toast
  `DISTRICT 8 : CENTRAL PROMENADE`.
- Saat dialog NPC/pos terbuka: logo & radar memudar, prompt hilang.

---

## 9. Dampak Teknis

| Aspek | Perkiraan |
|---|---|
| Baris HTML dihapus | ±251 (blok duplikat) + ±40 (elemen HUD statis) |
| Baris CSS ditambah | ±90 (logo, toast, state redup radar) |
| Baris JS ditambah | ±70 (`showHudToast`, pemicu, hide HUD saat menu) |
| Mesh 3D | tidak berubah (1.092) |
| FPS | tidak berubah (tidak ada kerja per-frame baru) |
| Console error target | 0 |

---

## 10. Yang Diserahkan ke Pelaksana

- Ukuran/posisi pasti logo dan toast (dalam batas yang disebut di atas).
- Bentuk persis path SVG heksagon `R8`.
- Apakah radar meredup berdasarkan waktu diam atau tetap 0,42 konstan
  (default: konstan, paling murah).
- Penyesuaian teks toast bila ada istilah lore yang lebih pas.

---

## 11. Kriteria Selesai

1. Saat bermain normal hanya terlihat: logo, radar tanpa teks, crosshair.
2. Tidak ada satu pun kata statis di layar main.
3. Toast muncul dan hilang pada 6 pemicu di §8.1.
4. Logo membuka terminal; `TAB`/`M`/`ESC` tetap berfungsi.
5. Hanya ada **satu** `#survival-menu-modal` di DOM.
6. 3 tab terminal berfungsi, slider audio tetap bekerja.
7. 0 console error, 60 FPS, mesh tetap 1.092.
8. Start screen, kamera, senter, lompat, sprint, `E`, shard, dialog NPC,
   radar, KAMI — semuanya masih jalan.
