# Eidon Semi-Realistis — Desain Perbaikan Visual Karakter

**Tanggal:** 17 Nov 2026
**File kerja:** `index_aaa.html`
**Fungsi target:** `createHumanCharacterRig(opts)` (dipakai Eidon + 12 NPC)
**Status:** disetujui Faari (karakter dulu, prosedural semi-realistis, plus senjata)

---

## 1. Maksud

Eidon sekarang terbaca seperti susunan balok dan tabung: bahu kotak, lengan
berbuku, rambut seperti helm, wajah terasa ditempel. Faari ingin visual lebih
bagus dan "mendekati orang asli".

Fotoreal **tidak mungkin** di setup ini (tidak ada model hasil scan, tidak ada
tekstur kulit, tidak ada shader subsurface). Target yang jujur: **semi-realistis,
jelas tidak kotak**, dengan siluet tubuh yang menyempit alami dan wajah yang
punya struktur tulang.

Pilihan Faari: **karakter dulu**, **prosedural semi-realistis**, tanpa aset baru.

## 2. Tujuan

- Wajah punya struktur: dahi, pangkal hidung, tulang pipi, rahang, dagu.
- Rambut terbaca sebagai helai bertumpuk, bukan helm.
- Siluet tubuh menyempit di pinggang, pergelangan, dan pergelangan kaki.
- Pakaian punya kerah, resleting, manset, jahitan, dan lipatan.
- Tas kanvas punya sudut tumpul, tali yang membalut bahu, dan gesper.
- Tetap 60 FPS, 0 console error, dan tidak menambah file apa pun.

## 3. Non-tujuan

- Fotoreal, tekstur kulit, atau model GLB baru.
- Mengubah gerak/animasi rig.
- Mengubah dunia (gedung, jalan, puing) — itu pass terpisah.
- Mengubah tinggi, proporsi keseluruhan, atau identitas Eidon.

## 4. Anti-tujuan

- Menambah 200 mesh kecil sampai FPS jatuh.
- Membuat wajah "creepy" karena detail berlebihan di skala 0,12 m.
- Mengubah NPC jadi lebih berat tanpa manfaat yang terlihat.

## 5. Batasan

- Hanya `index_aaa.html`.
- `mergeRigMeshes(root)` **tetap langkah terakhir** di `buildHumanCharacterRig`;
  semua mesh baru ditambahkan sebelum panggilan itu.
- Detail mahal hanya untuk Eidon lewat flag protagonis yang sudah ada; NPC
  memakai versi ringan.
- 60 FPS, 0 console error, mesh scene tidak naik lebih dari ±3% dari 1.092.

## 6. Pendekatan yang Dipertimbangkan

| | Cara | Trade-off | Hasil |
|---|---|---|---|
| **A** | Prosedural ditingkatkan: deformasi vertex + anatomi + helai rambut | Tanpa aset baru, FPS aman, tapi tetap bergaya | **Dipilih Faari** |
| B | Unduh GLB manusia realistis | Butuh internet + lisensi, belum tentu cocok Eidon 17 tahun | ditolak |
| C | Aset berat 10–30 MB | Paling mendekati nyata, loading lama, FPS berisiko | ditolak |

## 7. Rancangan Teknis

### 7.1 Tengkorak: satu mesh, bukan lima

Sekarang: `cranium` + `jaw` + 2 `cheek` + `chin` = 5 mesh yang saling menempel,
sambungannya terlihat.

Baru: satu `SphereGeometry(0.125, 24, 20)` yang **vertex-nya digeser** sebelum
render:

- `y > 0.02` → menyempit 6% (dahi membulat ke atas)
- `y < -0.03` → menyempit 22% di x, 18% di z, dan maju 0,012 di z (dagu)
- `z > 0.05` dan `y` antara −0.02..0.05 → cekung 0,004 (orbita mata)
- `z > 0.06` dan `y` sekitar 0,06 → cekung 0,003 di pangkal hidung
- sisi `|x| > 0.07` dan `y` 0,0..0,04 → tonjol 0,004 (tulang pipi)

Satu mesh → siluet mulus, tanpa jahitan.

### 7.2 Wajah

- **Mata:** kelopak atas dan bawah berupa torus-arc tipis yang mengikuti bola
  mata, bukan bola penutup. Tambah kornea bening 0,0008 dan titik cahaya 0,004.
- **Hidung:** pangkal (capsule), batang sempit, ujung bulat, dan dua sayap
  hidung (`SphereGeometry` kecil) + lubang hidung gelap.
- **Mulut:** bibir atas dua lengkung + bibir bawah lebih tebal, dipisah garis
  gelap 0,002; tambah filtrum dan sudut mulut gelap.
- **Telinga:** bentuk C dengan rim (torus terpotong) dan daun telinga cekung.
- **Rahang:** garis bayangan tipis di bawah tulang pipi (material kulit gelap
  8%) memberi kesan struktur tanpa menambah geometri berat.

### 7.3 Rambut

Ganti kubah + kapsul dengan:

- **Shell 3 lapis:** tiga potongan bola (`phiStart 0`, `thetaLength 0.30/0.26/0.22`)
  dengan radius 0,128 / 0,132 / 0,136 dan rotasi berbeda 1,5°.
- **26 helai** (Eidon) / 12 helai (NPC): kapsul melengkung, jitter posisi ±0,004,
  rotasi acak deterministik, panjang 0,05–0,11.
- **Fringe** menyapu ke kanan menutup sebagian dahi (5 helai lebih panjang).
- **Sideburn** di depan telinga, **nape** di belakang leher.
- Semua `matHair` → setelah `mergeRigMeshes` jadi **satu** mesh.

### 7.4 Tubuh

**Sudah ada dan tidak diubah:** lengan dan kaki memakai capsule menyempit,
deltoid bundar, sendi siku, lutut, calf bulge, dan jari tangan terpisah
(L4486–4723). Inspeksi kode membatalkan rencana awal untuk membangun ulang
tulang; pekerjaan itu sudah selesai di versi sebelumnya.

**Yang ditambahkan:** dua bidang miring kecil sebagai trapezius di antara leher
dan bahu, supaya garis bahu tidak berhenti mendadak.

### 7.5 Pakaian

**Sudah ada:** kerah/hood, lapel, resleting + kepala resleting (khusus Eidon),
manset lengan, hem coat.

**Yang ditambahkan (hero only):** hem jaket berupa cincin tipis, manset
pinggang, dua flap kantong dada dengan garis jahitan, dan dua lipatan kain tipis
di pinggang.

### 7.6 Tas

**Sudah ada:** badan kotak, tutup atas, saku bawah, botol air, dua tali vertikal,
dua gesper, dua tali bahu kotak.

**Yang diubah (hero only):** badan tas diberi sudut tumpul (box + 4 silinder
sudut), tutup atas diberi jahitan, tali bahu diganti busur melengkung, gesper
dipindah ke dada, dan satu saku samping dengan flap. NPC tetap memakai tas kotak.

### 7.7 Material

- Kulit: tiga nada — dasar `0xe2b696`, hangat di pipi/telinga `0xd9a888`,
  bayangan rahang `0xc7997c`.
- Rambut: `roughness 0.45`, `metalness 0.05` (kilau tipis).
- Kain: `roughness 0.95`.
- Tidak ada tekstur baru; semua warna solid + geometri.

### 7.8 Senjata: rifle sandang dari geometri yang sudah ada

Faari meminta Eidon membawa senjata, dan senjata itu "sudah ada di file
ROUGHTALE8". Yang ada di repo:

| Sumber | Isi | Dipakai? |
|---|---|---|
| `index_aaa.html` L4194 | Rifle pengintai Elena: stock box 0,045×0,72, laras 0,62, scope 0,22 | **Ya — jadi benih** |
| `web-prototype/index.html` L1948 | Bilah datar 0,1×0,95 di punggung NPC | Tidak (bukan senjata api, bentuknya slab) |
| `web-prototype/index.html` L1949 | Tidak ada file model senjata | — |

Tidak ada file GLB/GLTF/FBX senjata di seluruh repo, jadi senjata dibangun dari
geometri prosedural di dalam `createHumanCharacterRig`, **sebelum**
`mergeRigMeshes`.

**Bentuk:** rifle sandang, panjang total ±0,98 m, digantung diagonal di
punggung: popor di pinggang kanan, laras mencuat di atas bahu kanan. Tali
sandang melintang di dada.

**Bagian (18 mesh):**

| Bagian | Geometri | Material |
|---|---|---|
| Popor + bantalan pipi | 2 box | `matGun` |
| Receiver + magasin + grip | 3 box | `matGun` |
| Handguard | box | `matGun` |
| Laras + muzzle brake | 2 silinder | `matChrome` |
| Scope: tabung + 2 lensa + 2 dudukan | 5 silinder/box | `matGun` + `matChrome` |
| Bolt handle + kenop | silinder + bola | `matChrome` |
| Trigger guard | torus kecil | `matGun` |
| 2 loop tali | 2 torus | `matBoots` |
| Tali dada + 2 gesper | box + 2 box | `matBoots` + `matChrome` |

`matGun = 0x343b44, roughness 0.48, metalness 0.62` — abu-abu senjata, supaya
siluetnya terbaca di atas jaket hitam. Satu material baru, jadi satu tambahan
draw call setelah merge.

**Penempatan:** `weaponGroup` di `upperBody`, posisi `(0.08, 0.34, -0.26)`,
rotasi `z = -0.38`, sehingga rifle menempel di belakang tas dan tidak
menembus kepala. Tali dada di `z = +0.19` agar berada di luar jaket.

**Hero-only:** hanya `archetype === 'eidon'`. NPC tidak berubah.

### 7.9 Anggaran Performa

| Item | Mesh sebelum merge |
|---|---|
| Tengkorak + wajah | 18 |
| Rambut | 3 shell + 26 helai = 29 |
| Tubuh | 14 |
| Pakaian | 12 |
| Tas | 8 |
| Senjata | 18 |
| **Total tambahan** | **±99 mesh kecil** |

Setelah `mergeRigMeshes` per material per group, tambahan draw call nyata
diperkirakan **≤ 9**. NPC memakai versi ringan (rambut 12 helai, tanpa lipatan
kain, tanpa saku samping, tanpa senjata).

## 8. Kriteria Selesai

1. Close-up wajah: tidak ada sambungan bola yang terlihat; siluet rahang menyempit.
2. Rambut: tidak ada permukaan halus seperti helm; ada helai dan fringe.
3. Lengan dan kaki: siluet menyempit, sendi tertutup bola.
4. Jaket punya kerah, resleting, manset; tas punya tali dan gesper.
5. Rifle sandang terlihat jelas di kamera ketiga: popor di pinggang, laras di
   atas bahu, tali melintang di dada; tidak menembus kepala/tas.
6. FPS ≥ 58, 0 console error, mesh scene ≤ 1.125.
7. Semua NPC tetap tampil wajar dan gameplay tidak berubah.
8. `mergeRigMeshes(root)` masih dipanggil terakhir.

## 9. Yang Diserahkan ke Pelaksana

- Bentuk persis lengkung fringe dan sebaran jitter rambut.
- Jumlah lipatan kain.
- Nada warna kulit hangat/bayangan (dalam rentang di atas).
