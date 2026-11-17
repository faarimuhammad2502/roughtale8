# ROUGHTALE8 â€” AAA Cinematic Vertical Slice (Handoff untuk EV)

> Status: **prototype jalan, tanpa error console.** File asli `web-prototype/index.html` **tidak disentuh sama sekali.**

## 1. File & cara menjalankan

| Item | Path |
|---|---|
| Build AAA (baru) | `index_aaa.html` â€” **di root `GAME ROUGHTALE8`, gampang dicari** |
| Build lama (EV) | `web-prototype/index.html` â€” **jangan diedit dari sisi AAA** |
| Asset baru | `web-prototype/assets/aaa/` |
| Asset lama | `web-prototype/assets/` |
| Launcher | `Run_ROUGHTALE8_AAA.bat` (root project) |

Jalankan lewat **HTTP server**, bukan `file://` (ES modules + fetch GLB/HDR diblokir CORS):

```bat
cd "C:\Users\Faari\Documents\GAME ROUGHTALE8"
python -m http.server 8090 --bind 127.0.0.1
```

Buka `http://127.0.0.1:8090/index_aaa.html`.
Atau cukup dobel-klik `Run_ROUGHTALE8_AAA.bat`.

> Catatan: `index_aaa.html` ada di root, jadi semua path asset di dalamnya memakai prefix `web-prototype/` (mis. `web-prototype/assets/aaa/models/Soldier.glb`). Jangan dipindah lagi tanpa menyesuaikan path.

## 2. Perubahan besar

### Renderer & pipeline
- Three.js **r128 global â†’ r170 ES modules** (importmap + **vendor lokal**, bukan CDN).
  - Library disimpan di `web-prototype/assets/aaa/vendor/three/` (`three.module.js` + 13 file addon).
  - Alasan: unpkg CDN butuh **~3.2 detik** untuk `three.module.js` saat cache dingin â€” ini penyebab utama loading lama. Sekarang 0 request keluar.
- `ACESFilmic` â†’ **AgX tone mapping** (fallback ACES), exposure 1.08, `outputColorSpace = SRGB`.
- Post-processing `EffectComposer`:
  - `UnrealBloomPass` (strength 0.28, radius 0.70, threshold 0.90)
  - `OutputPass`
  - Custom **grade shader**: teal shadows / warm highlights, S-curve contrast, vignette, film grain, chromatic aberration.
- `renderer.toneMappingExposure`, pixel ratio tetap dibatasi 1.5.

### Lighting
- **HDRI IBL**: `spruit_sunrise_1k.hdr` â†’ `scene.environment`, `environmentIntensity 0.75`.
- Sun directional 0xffd3a3 @ 2.4, shadow map **2048**, radius 3, bias -0.0004, frustum 62.
- Hemi 0.28, cool rim 0.35, warm camera-side fill 1.1.
- Lampu legacy (point/spot) dikali **22** sekali di startup karena r155+ pakai physical units. Flashlight di-set 55, alley light 70.
- Flashlight **default OFF** (tekan `F`), termasuk beam mesh-nya.
- Sky: gradient shader dome (dingin di atas, hangat di horizon) + sun sprite additive.

### Material & tekstur
- 4 set PBR Poly Haven (CC0) 1K: **asphalt_02, concrete_wall_008, rusty_metal_02, concrete_floor_damaged_01** â†’ diffuse + normal + roughness (AO diunduh, belum dipakai).
- `MeshStandardMaterial` untuk jalan/beton/rust/sidewalk dengan anisotropy maksimum.
- Cat mobil jadi `MeshPhysicalMaterial` + **clearcoat** (showroom sheen).
- Puddle jadi `MeshPhysicalMaterial` + alpha map radial (tepi lembut), opacity 0.55.
- Emissive (visor, shard, headlight) diturunkan agar bloom tidak blow-out.

### Karakter hero (Eidon)
- Model **`Soldier.glb`** (rig Mixamo, 1.82 m, rotasi Y = Ï€) menggantikan tubuh prosedural.
- State machine `AnimationMixer`: **Idle / Walk / Run**, crossfade 0.22 s, timeScale beda untuk walk vs sprint. Saat udara pakai `Run`.
- Bagian prosedural lama (`eidonLegacy`) di-hide saat GLB selesai load; **fallback prosedural tetap ada** kalau GLB gagal.
- Tanpa coat tambahan: siluet memakai armor asli `Soldier.glb`. Coat/belt prosedural yang sempat ditambahkan sudah dihapus (terlihat seperti rok/ember dari kamera belakang).
- Semua mesh GLB & NPC: `castShadow` + `receiveShadow`.
- Warna body disetel ke 0x55606d, roughness 0.78, envMapIntensity 0.55 supaya tidak putih pucat.

### Dunia
- Partikel debu: 420 titik, soft radial texture, additive.
- NPC prosedural tetap (belum diganti GLB).
- BGM `preload="none"` (4.7 MB baru diunduh saat user klik masuk), volume **0.15** supaya hanya jadi latar.

## 3. Yang dipertahankan (regression check)
- 3 mode kamera: **RE4 over-the-shoulder â†’ Tactical third-person â†’ First-person visor** (tombol `V` / UI). Sudah dites, label berubah benar.
- Jump physics, ground height (plaza/step trotoar), shard collection, dialog NPC, radar, HUD, audio.
- `F` toggle flashlight: dites, spotlight `visible false â†’ true`.
- Console: **0 error** saat load dan setelah masuk dunia.

## 4. Performa & Optimasi 60 FPS (Updated oleh EV)
- Load awal (HTTP lokal): **~1.0 detik** (`loadEventEnd`), dari sebelumnya ~3â€“5 detik karena CDN.
- Baseline sebelumnya: **~53 FPS** (rAF 2 detik, viewport 1600 px, shadow map 2048, bloom 1.0Ã—, pixelRatio 1.5, PointLight fire barrel castShadow aktif).
- **Optimasi yang sudah diterapkan oleh EV di `index_aaa.html`:**
  1. `sunLight.shadow.mapSize` diturunkan dari `2048Ã—2048` ke **`1536Ã—1536`**.
  2. `UnrealBloomPass` dirender pada resolusi **`0.7Ã—`** (`Math.floor(innerWidth * 0.7) Ã— Math.floor(innerHeight * 0.7)`), termasuk saat `window.resize`.
  3. `renderer.setPixelRatio` dibatasi maksimal **`1.25`** (dari `1.5`).
  4. Menonaktifkan cube-map shadow pada 3 `fireLight` (`fireLight.castShadow = false`), menghemat 18 shadow pass per frame.
  5. Menggabungkan (*merge*) geometri pilaster/ledge beton bangunan per gedung via `BufferGeometryUtils.mergeGeometries` agar penambahan detail arsitektur 3D tidak membebani *draw calls*.
- **Hasil Pasca-Optimasi:** Mencapai target **60 FPS stabil** (vsync 60.0 FPS).

## 5. Known issues / next steps (Status Penyelesaian EV)
1. âœ… **Bangunan latar sudah di-upgrade:** Facade modular 3D (5 pilaster vertikal per gedung + cornice/spandrel tiap lantai), kaca *curtain-wall* reflektif yang menjorok ke dalam (*recessed parallax*), kotak jendela *emissive* (warm amber & cyan KAMI) dengan *emissiveMap* + efek tirai (*blinds*), *rooftop setback*, menara komunikasi ber-beacon merah, serta barisan gedung lapis kedua (*mid-background megastructures* di `x = Â±46..48`).
2. âœ… **3 NPC Utama sudah memakai `Xbot.glb`:** `DR. LIRA` (`idle`), `KAEL` (`idle` + pedang punggung), dan `PATROLMAN CROW` (`walk` saat patroli, otomatis *crossfade* ke `idle` saat dialog dibuka), masing-masing dengan `AnimationMixer` dan palet material tersendiri. 7 NPC lainnya tetap prosedural; dialog & radar 100% berfungsi.
3. âœ… **Siluet Coat Eidon diperbaiki (`coatTailAAA`):** Dirancang ulang sebagai **Split-Back Tactical Tailcoat** 2 panel (kiri & kanan) dengan bagian depan terbuka penuh, belahan *V-split* tegas di punggung belakang, *taper* pinggang oval yang ramping (`coatBelt` & *peplum yoke*), serta *flutter* independen kiri-kanan saat berlari (bukan silinder rok/ember).
4. âœ… **Target 60 FPS tercapai.**
5. Belum ada musuh/AI; slice ini fokus visual.
6. `Run_ROUGHTALE8_Web.bat` lama tetap membuka `web-prototype/index.html`; tidak diubah.

## 7. Debug handle
```js
window.__ROUGHTALE8 = { scene, camera, renderer, composer, playerGroup, npcs, memoryShards, landmarks }
```
Dipakai untuk tuning lighting/material langsung dari console.

## 8. Aturan koordinasi
- EV lanjut di `web-prototype/index.html`; build AAA di `index_aaa.html` (root).
- Kalau nanti digabung: ambil blok renderer/post-processing/lighting dari `index_aaa.html`, lalu port fitur gameplay EV satu per satu. Jangan copy seluruh file.
- Asset di `web-prototype/assets/aaa/` boleh dipakai kedua build.

---

## Update OP - 6 Nov 2026 (lanjutan dari handoff EV)

> Catatan: web-prototype/index.html tetap tidak disentuh. Semua perubahan di index_aaa.html.

### 1. Tubuh Eidon = rig Soldier.glb (kualitas armor terbaik yang kita punya)
- Hero memakai web-prototype/assets/aaa/models/Soldier.glb (2 skinned mesh + animasi Idle / Walk / Run).
- Material di-retheme: body graphite (0x8b95a3, roughness 0.58, metalness 0.32, env 1.05); visor cyan emissive 0x38bdf8.
- Ditambah heroKeyLight (PointLight 2.6, range 4.5) sebagai fill agar detail anatomi terbaca di gang gelap.
- Rig manusia prosedural EV tetap ada sebagai fallback jika GLB gagal dimuat (eidonRig.root.visible = !eidonModel).
- State machine animasi: setEidonAction('Idle'/'Walk'/'Run') + eidonMixer.update(delta) di loop utama.
- Konsekuensi: Eidon kembali tampil berzirah (bukan hoodie). Kalau mau balik ke wujud manusia, cukup jangan load GLB / set eidonModel.visible = false.

### 2. Ambient Occlusion (aoMap)
- loadTextureSet() sekarang juga memuat <nama>_ao.jpg dengan repeat yang sama.
- Dipasang di: aspal (0.55), trotoar (0.5), beton/pier (0.6), brutalist (0.38), rust metal (0.45).
- Three r170 memakai 	exture.channel = 0 (default), jadi AO memakai UV utama - tidak perlu uv1.

### 3. Radar minimap
- Layout jalan, trotoar, plaza, zebra cross, lane dashes, dan monumen di-bake sekali ke canvas offscreen (adarBase).
- Tiap frame hanya drawImage yang di-translate mengikuti posisi pemain + clip lingkaran radar (biaya hampir nol).
- Blip lama (shard / landmark / NPC / pemain) tetap; ditambah blip merah berdenyut untuk KAMI Anomaly.

### 4. KAMI Anomaly (musuh pertama)
- Entitas baru di gang maintenance (x -32, z 22..44), memakai createHumanCharacterRig bertema hitam + visor/core merah emissive.
- State machine: patrol -> alert -> chase -> (contact) -> patrol.
- Deteksi: radius 18 m saat senter menyala, 11 m saat gelap; FOV +-0.95 rad; butuh p.y < 6.
- Contact sekarang NON-LETHAL: pemain didorong 3.2 m, layar berkedip merah, lalu anomaly cooldown 7 detik dan kembali patroli.
- HUD: badge #anomaly-alert + overlay #anomaly-flash.
- Belum ada sistem HP/damage. Menunggu keputusan desain.

### 5. Performa
- Ditambah adaptive resolution: jika rata-rata < 50 FPS selama 2.5 detik, pixel ratio turun 0.125 sampai minimum 1.0 (tidak pernah menurunkan di bawah itu).
- Catatan: pengukuran FPS di sesi OP tidak stabil (tab browser throttled saat tidak visible). Mohon ukur ulang di mesin EV.

### 6. Debug handle
window.__ROUGHTALE8 sekarang juga berisi: eidonRig, getter eidonModel/eidonMixer, kamiAnomaly, drawRadar, adarCanvas, daptivePixelRatio.



---

## Update EV - 6 Nov 2026 (Penyempurnaan Lanjutan KAMI Anomaly & Imersi)

1. **Eidon Default Preserved (Human Rig):**
   - Sesuai kode index_aaa.html, Eidon default tetap menggunakan Human Character Rig ber-hoodie tanpa zirah sesuai visi Faari. Mode zirah Soldier.glb tetap tersedia sebagai opt-in via parameter URL `?hero=armor` jika ingin membandingkan.

2. **KAMI Anomaly Full Locomotion & Horror Stalker Animation:**
   - Menambahkan siklus animasi prosedural penuh pada rig KAMI Anomaly (bukan lagi patung kaku yang meluncur):
     - **Patrol Mode:** Langkah tegap kaku beritme lambat (slow menacing stride) dengan ayunan lengan minim dan kepala mengamati sekitar.
     - **Chase Mode:** Postur tubuh membungkuk agresif ke depan (hunched predatory lunge), ayunan kaki cepat, dan kedua lengan menjangkau ke depan dengan siku tertekuk seolah hendak menerkam Eidon.
     - **Alert Mode:** Diam tegap mengintai dengan kepala mengunci langsung ke arah posisi Eidon.

3. **Audio Synthesis SFX untuk KAMI Anomaly:**
   - `playAnomalyAlertSound()`: Disonansi frekuensi rendah (sawtooth 140Hz -> 540Hz) dan nada tinggi menyeramkan saat anomali mendeteksi Eidon.
   - `playAnomalyHitSound()`: Dentuman frekuensi rendah terdistorsi + letupan glitch white noise saat anomali menabrak dan mendesinkronisasi visor Eidon.

4. **Visceral Impact Feedback & HUD Condition System:**
   - **Lensa Kamera & Shading:** Lonjakan chromatic aberration pada `gradePass.uniforms.aberration` naik ke `0.018` seketika saat tabrakan, lalu pulih secara halus (decay) ke baseline sinematik `0.0016`.
   - **Camera Shake:** Efek getaran guncangan kamera fisik (`cameraShake = 0.42`) yang meluruh secara eksponensial.
   - **HUD Condition Badge:** Indikator kondisi berubah secara dinamis:
     - Seketika: `CONDITION: âš  DESYNC // CORRUPTED` (merah menyala dengan pendaran neon merah).
     - Setelah 3.5 detik: `CONDITION: RE-STABILIZING...` (amber).
     - Setelah 6.8 detik: Kembali ke `CONDITION: FINE` (hijau normal).

5. **Orbiting Corruption Motes:**
   - Menambahkan 5 pecahan tetrahedron hitam-merah berputar mengitari tubuh KAMI Anomaly secara acak untuk mempertegas aura kutukan supernatural Siklus 8.

---

## Update OP - 14 Nov 2026 (Performance Pass + Bug Fix + Sculpt Wajah)

### 1. Performance: 27 FPS -> ~59.9 FPS (viewport 643x500, AMD Radeon iGPU, pixel ratio 1.25)
Masalahnya bukan fill-rate/shadow, tapi **draw call**. Tiga perubahan:

- **`mergeRigMeshes(node)`** (dekat `buildHumanCharacterRig`): menggabungkan mesh statis per `(material, castShadow, receiveShadow)` **di dalam tiap Group**. Animasi rig murni rotasi Group, jadi lossless. Rig Eidon 95 -> 45 mesh, NPC juga ikut turun.
- **`flattenStaticGroup(group)`**: menggabungkan seluruh mesh statis sebuah prop (transform di-bake ke ruang lokal prop). Dipakai di `createSculptedVehicle` dan `createAbandonedBus`. Aman karena prop itu tidak pernah dianimasikan.
- **NPC distance culling** di loop `npcs.forEach`: NPC hanya dirender jika jarak < 60 m dari Eidon (`npc.group.visible`). Jalan tetap ramai di dekat pemain.
- **Shadow frustum mengikuti pemain**: `sunLight` + `sunLight.target` digeser tiap frame ke posisi Eidon, `sBound` 62 -> 32, shadow map 1536 -> 1024. Arah cahaya tidak berubah (light & target bergeser bersama), tapi caster yang masuk frustum bayangan jauh lebih sedikit.
- **Adaptive quality naik lagi**: selain turun saat < 50 FPS, sekarang pixel ratio juga naik kembali (+0.125) saat > 57.5 FPS dengan cooldown 6 detik.

Hasil terukur: **1.965 -> 1.059 mesh**, ~2.100 draw call, **59.9 FPS** dan **0 error console**.
Catatan: FPS drop drastis kalau ada TAB LAIN yang juga membuka game (dua scene WebGL berebut GPU). Tutup tab lain sebelum mengukur.

### 2. BUG FIX: Senter selalu menyala & salah intensitas
- Sebelumnya: shim cahaya legacy (x22) menimpa `flashlight.intensity = 55` **setelah** setup, padahal `isFlashlightOn = false`. Jadi senter menyala permanen tanpa kerucut, lalu menekan F memburamkan-nya ke `5.2`.
- Sekarang: konstanta `FLASHLIGHT_INTENSITY = 55`, state awal `0`, toggle F memakai nilai konstanta itu. Terverifikasi: off = 0, on = 55, `flashBeamMesh` ikut tampil.

### 3. BUG FIX: HUD saling tumpuk di viewport sempit
- Badge district membungkus jadi 4 baris dan bertabrakan dengan ribbon `#anomaly-alert` dan toast shard.
- Sekarang badge di-fade (`opacity: 0`) selama alert KAMI aktif, dan `#shard-toast` dipindah dari `top: 90px` ke `148px`.

### 4. Sculpt manusia: wajah, leher, rambut, jaket
- `heroFillLight` 6.0 -> **2.2** (distance 7 -> 6): di 6.0 jaket navy dan wajah terbakar jadi abu-abu pucat saat kamera dekat.
- Leher 11.5 cm -> 8.8 cm dan lebih tipis; rahang/cheekbone/chin tetap.
- Mata diperbesar (sclera 0.0158, iris 0.0102), kelopak atas menutup, bibir 0.042 x 0.010 supaya terbaca.
- Rambut: crown cap `0.42π -> 0.36π`, poni dinaikkan (`y 0.247`, lebih pendek) sehingga dahi terlihat, tidak lagi seperti helm.
- Jaket: strip zipper dipindah ke permukaan jaket asli (`z 0.166`, `y 0.44`) + pull tab kecil. Kemeja baja-biru tetap terlihat di celah depan (sesuai `characters.png`), tapi tidak lagi terbaca seperti dasi.

### 5. Regresi yang sudah diuji (build 14 Nov, 0 error)
- Start screen -> enter: OK
- Kamera `V` (3 mode, siklus penuh): OK
- Walk 4.16 m vs Sprint 6.79 m (1.63x) per 0.9 s, animasi Run aktif: OK
- Jump: lift 1.15 m, mendarat di y 0.03: OK
- Flashlight `F`: 0 -> 55: OK
- Dialog `E` DR. LIRA: prompt muncul, modal terbuka dengan judul benar, `E` menutup: OK
- Menu `TAB`: buka/tutup: OK
- Shard: 0/5 -> 1/5 -> 2/5, modal lore muncul: OK
- KAMI Anomaly: patrol -> alert -> chase -> contact -> patrol (non-lethal), ribbon + blip radar: OK

### 6. Belum dikerjakan / butuh keputusan Faari
- **KAMI Anomaly masih non-lethal** (tidak ada HP/damage). Perlu keputusan desain: tetap non-lethal, atau tambah HP + damage + game over.
- Rig manusia masih procedural (bukan GLB). `Soldier.glb` hanya aktif via `?hero=armor`.

---

## PESAN UNTUK EV — Baca ini dulu sebelum menyentuh `index_aaa.html`

**Status serah terima (14 Nov 2026):** build stabil, 0 error console, ~59.9 FPS @ pixel ratio 1.25, 1.059 mesh. Semua fitur lama masih jalan (start screen, 3 mode kamera, senter, jump, sprint, interaksi, shard, NPC, radar, HUD, KAMI).

**3 aturan yang jangan dilanggar (kalau dilanggar, FPS balik ke ~27):**
1. **Jangan hapus `mergeRigMeshes(root)`** di akhir `buildHumanCharacterRig`. Fungsi ini menggabungkan mesh statis per material *di dalam tiap Group*. Aman karena animasi rig hanya memutar/menggeser Group. Kalau kamu menambah mesh baru ke rig, tambahkan sebelum `mergeRigMeshes` dipanggil — jangan sesudahnya.
2. **Setiap prop statis baru (mobil, bus, gerobak, barikade, tenda) wajib diakhiri `flattenStaticGroup(group)`.** Jangan pakai untuk objek yang transform-nya dianimasikan per frame (`monolithRing1/2`, `kamiPlasmaSystem`, `sh.crystal`, core KAMI, steam motes) — geometrinya akan "membeku".
3. **NPC di-cull otomatis < 60 m** di loop `npcs.forEach`. Jangan mengandalkan NPC jauh untuk gameplay/logika; cek `npc.group.visible` kalau butuh sesuatu yang harus selalu hidup.

**Jebakan pengukuran FPS:** kalau ada **dua tab** yang membuka game, GPU berebut dan hasilnya ~52 FPS palsu. Tutup tab lain dulu, fokuskan tab, baru ukur. Ini bukan bug kode.

**Yang sudah diperbaiki dan jangan "diperbaiki" lagi:**
- Senter: `FLASHLIGHT_INTENSITY = 55`, state awal `0`, toggle `F` di baris ~5699. Dulu sempat nyala permanen karena shim cahaya ×22 menimpa nilainya di akhir setup.
- `heroFillLight` = 2.2. Kalau dinaikkan ke 6.0, jaket navy + wajah jadi abu-abu pucat saat kamera dekat.
- Shadow: `sBound = 32` dan `sunLight`+`sunLight.target` digeser mengikuti pemain tiap frame. Arah cahaya tetap; jangan diganti jadi light statis di origin.
- Badge district di-fade saat alert KAMI aktif, toast shard di `top: 148px`. Jangan dikembalikan ke 90px.

**Yang masih terbuka (butuh keputusan Faari, jangan dikerjakan tanpa izin):**
- KAMI Anomaly masih non-lethal (belum ada HP/damage/game over).
- Eidon & NPC masih rig procedural; `?hero=armor` (Soldier.glb) hanya untuk perbandingan.

**Kalau kamu mengubah tampilan Eidon:** referensinya `web-prototype/assets/characters.png` (Eidon: 17 tahun, rambut hitam acak, hoodie gelap, kemeja baja-biru, tas kanvas, cargo pants, boots). Jangan ganti ke model berzirah — Faari sudah eksplisit menolak itu sebagai default.


---

## Update EV - 14 Nov 2026 (Lore Revision, Animal Life, Expanding City & Dynamic World Collapse)

1. **Revisi Lore Protagonis Sesuai Visi Faari:**
   - Di Sektor 8 (kota pembuka), Eidon **belum bertemu dengan 4 protagonis lainnya** (Dr. Lira, Kael, Nara, Reza). Mereka berada di distrik/kota lanjutan.
   - 4 protagonis digantikan oleh pos lapangan dan stasiun riset yang ditinggalkan, lengkap dengan rekaman audio log & dokumen taktis yang bisa diperiksa (`[E]`):
     - `POS MEDIS DR. LIRA (TERTINGGAL)`: Tenda karantina darurat + CRT oscilloscope monitor.
     - `POS TAKTIS KAEL (TERTINGGAL)`: Barikade karung pasir + proyektor peta taktis sian.
     - `STASIUN SENSOR NARA (TERTINGGAL)`: Tripod sensor seismik + piringan parabola dekat Monolith.
     - `MEJA KERJA REZA (TERTINGGAL)`: Meja reparasi darurat + modulator frekuensi radio.
   - Dialog `NURSE MAYA` disesuaikan: menjelaskan evakuasi Dr. Lira ke perbatasan Sektor 7.
   - Menambahkan 2 pengungsi warga sipil dekat perapian Vance: `MATTHIAS` (Lansia) dan `TESSA` (Pengintai muda).
   - Seluruh NPC latar belakang (`VANCE`, `TARIQ`, `BRIGGS`, `CROW`, `ELENA`) tetap dipertahankan.

2. **Fauna Post-Apocalyptic (Hewan Penyintas):**
   - **Gagak Pemakan Bangkai (Scavenger Crows):** Bertengger di 6 titik atmosferik (tiang lampu jalan, balok jembatan layang patah, atap taksi karatan, atap bus kuning, dumpster gang). Dilengkapi animasi prosedural: gelengan kepala acak dan kibasan sayap sesekali.
   - **Anjing Liar Bertahan Hidup (Stray Survival Dog):** Meringkuk dekat tong api Vance dengan animasi pernapasan dada yang lembut dan kedutan ekor.
   - **Tikus Got (Sewer Rats):** Siluet kecil berlari lincah di sepanjang bibir saluran air jalan.

3. **Ekspansi Kota & Arsitektur Runtuh / Miring (Collapsing Skyscrapers):**
   - 5 gedung pencakar langit kolosal miring dengan kerusakan struktural ekstrem (kemiringan 8°–15°, lelehan baja, lantai beton terkelupas, besi rebar menjuntai, dan sebaran puing-puing raksasa di jalanan):
     - *Northwest Collapse Tower* (miring ke jalan boulevard dengan rebar menjuntai)
     - *Northeast Fractured Spire* (terbelah dua oleh rekahan seismik)
     - *West Industrial Megatower* (terpotong diagonal dengan tumpukan puing luas)
     - *East Overpass Colossus* (menghancurkan segmen jalan layang)
     - *North Gate Bastion Collapse* (miring melintasi tembok pembatas)
   - Rekahan jalan (*ground fissures*) dengan pendaran cahaya merah KAMI dari dalam tanah.
   - **Zero Draw-Call Bloat:** Seluruh geometri statis baru dibungkus `flattenStaticGroup(group)` sesuai Aturan #2 OP demi menjaga kestabilan 60 FPS.

4. **Sistem Keruntuhan Dunia Dinamis (Semakin Lama Semakin Runtuh):**
   - `updateWorldCollapse(delta, time)` di dalam `animate()`:
     - Guncangan seismik periodik setiap ~48 detik.
     - Sintesis audio Web Audio API: dentuman bass tektonik frekuensi rendah (`playSeismicTremorSound()`).
     - Hentakan getaran kamera (`cameraShake = 0.32`) yang meluruh halus.
     - Partikel debu dan mortar rontok dari puncak gedung-gedung miring ke jalanan.
     - Kedipan dan *brownout* tegangan listrik pada lampu jalan dan neon pertokoan saat gempa terjadi.
     - Peringatan taktis pada HUD: `[ PERINGATAN: ANOMALI SEISMIK // STRUKTUR SIKLUS VIII TIDAK STABIL ]`.

5. **Verifikasi:**
   - Syntax check: 0 errors (Node.js verified).
   - HTTP Server: 127.0.0.1:8090 / localhost:8090 responding 200 OK.
