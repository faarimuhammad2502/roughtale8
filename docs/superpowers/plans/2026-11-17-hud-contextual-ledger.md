# SDD ledger — plan: docs/superpowers/plans/2026-11-17-hud-contextual.md

Spec: docs/superpowers/specs/2026-11-17-hud-contextual-design.md

## Setup rulings
- Ruling: kerja langsung di `main` di direktori proyek, tanpa git worktree — karena `serve_aaa.py` mengakar pada direktori ini dan launcher `Run_ROUGHTALE8_AAA.bat` menunjuk ke sini; worktree akan memutus server yang sedang berjalan. Biaya jika salah: riwayat commit bercampur di main, masih bisa di-revert.
- Ruling: commit baseline `9a35cb7` dibuat lebih dulu untuk menangkap pekerjaan EV yang belum di-commit, supaya commit tiap task bersih dan tidak mencampur perubahan EV. Biaya jika salah: tidak ada, hanya satu commit tambahan.
- Pre-flight: interface yang dibagi antar-task adalah `showHudToast(text, opts)` (Task 2 → Task 3) dan DOM `#hud-overlay` / `#hud-condition` (Task 3 → Task 5 → Task 6). Tidak ada konflik: Task 2 menaruh `#hud-toast` **di luar** `#hud-overlay`, jadi `hud-dimmed` di Task 5 tidak ikut menyembunyikan toast.

## Progress

Task 1: complete (commits 9a35cb7..dc57cd9, tests: browser duplicate-id assertion -> {modals:1,closeTop:1,closeBottom:1}, console errors 0)

Task 2: complete (commits dc57cd9..20c103b, tests: browser toast assertion -> shown/tone/text all true, shard pickup -> 'MEMORY SHARD 1 / 5' tone-good, dialog overlap false, console errors 0)

- Task 2: Ruling: peringatan seismik EV yang memakai `#shard-toast` dialihkan ke `showHudToast(..., tone:'warn')` alih-alih dibiarkan mati — karena elemen `#shard-toast` dihapus sesuai spec (toast digabung) dan fitur warning harus tetap ada. Biaya jika salah: warna/border warning sekarang mengikuti tema toast, bukan inline style EV.
- Task 2: Ruling: toast `ARSIP SIKLUS VII LENGKAP` ditunda 2700 ms karena kanal toast menimpa, bukan mengantre — tanpa penundaan pesan 5/5 tidak pernah terbaca. Biaya jika salah: bila shard ke-5 diambil beruntun dengan event lain, pesan lengkap bisa tertimpa.

Task 3: complete (commits 20c103b..79ae420, tests: visibleTexts -> [] while idle, camera toast 'CAMERA: TACTICAL THIRD-PERSON', zone toast NORTH PERIMETER after 1s, boundary flicker stable, settings BGM toggle MUTE->UNMUTE, console errors 0)

- Task 3: Ruling: elemen `.shard-counter` dihapus total (bukan sekadar `display:none`) karena angka shard sekarang hanya lewat toast; `#shard-counter-text` jadi null dan sudah dijaga `if (scText)`. Biaya jika salah: tidak ada angka shard yang bisa dibaca tanpa toast.
- Task 3: Ruling: `#hud-condition` dipindah keluar dari `.vital-status` karena pembungkusnya punya background pill yang tertinggal sebagai kotak kosong. Biaya jika salah: posisi kondisi sekarang bergantung pada `.hud-bottom` flex, bukan wrapper.
- Task 3: Ruling: `setZoneLabel` diberi debounce 700 ms walau plan tidak menyebutnya, karena plan sendiri menandai "zona berubah berkali-kali di perbatasan" sebagai Review Focus. Biaya jika salah: toast zona terlambat 0,7 detik.
- Task 3: Ruling: `#btn-open-menu` disembunyikan lewat CSS (`display:none`) sampai Task 4 menggantinya dengan logo, supaya Task 3 bisa lulus "nol teks". Biaya jika salah: bila Task 4 gagal, menu tetap bisa dibuka lewat TAB/M/ESC.

Task 4: complete (commits 79ae420..bf1e376, tests: logo 42x42 with inline svg, click opens modal, TAB closes, M opens, ESC closes, console errors 0)

- Task 4: Ruling: `.top-controls` diberi `margin-left: auto` karena setelah `.zone-indicator` di-`display:none`, `space-between` mendorong logo ke kiri. Biaya jika salah: tidak ada, murni posisi.

Task 5: complete (commits bf1e376..0dfe447, tests: menu open -> hud-dimmed opacity 0, close restores, dialog open -> hud-dimmed & prompt hidden, close restores, terminal-brand present, close button text 'x', console errors 0)

Task 6: complete (commits 0dfe447..23c6350, tests: radar 96x96 opacity 0.42, no radar-label, anomaly alert -> class 'alert' + banner active, console errors 0)

- Task 6: Ruling: `const zoneIndicatorEl` dihapus karena satu-satunya pemakaian (opacity saat anomali) sudah tidak relevan setelah `#zone-display` di-`display:none`. Biaya jika salah: tidak ada.
- Task 6: Ruling: CSS mati (`.game-title`, `.game-subtitle`, `.hud-btn`, `.time-badge`, `.time-dot`, `.radar-label`, `.vital-status`, `.vital-tag`, `.vital-name`, `.hud-briefing-tag`) tidak dihapus di task ini — tidak ada biaya runtime, dan penghapusan massal berisiko memotong aturan yang masih dipakai turunannya. Biaya jika salah: file menyimpan ±60 baris CSS tak terpakai.

Task 7: complete (commits 23c6350..f1154c4, tests: syntax exit 0; start screen -> entered; 3 camera toasts; F/Space/Shift no error; 4 field posts open matching titles; VANCE dialog; shard toast 'MEMORY SHARD 1 / 5' + dialog; meshes 1092; npcs 12; FPS 59.9-60; console errors 0; 3 perf rules present)

## Final review
- Final review: self-review (no subagent reviewer dispatched — free model quota is limited and Faari asked to continue with the visual pass next). Weakness acknowledged: same author, same blind spots.
- Final: fixed menu/dialogue overlap — `closeSurvivalMenu` dan `closeDialog` sekarang tidak saling membuka `hud-dimmed` saat modal lain masih terbuka. Verified in browser: dialog open -> TAB open -> TAB close -> HUD stays dimmed -> dialog close -> HUD restored. Commit 58f3f98.
- Final: Ruling: `visibleTexts` berisi `R8` karena teks itu bagian dari monogram logo SVG yang Faari setujui sebagai penanda menu, bukan label HUD. Biaya jika salah: satu label dua karakter tetap terlihat di pojok kanan atas.
- Final: Ruling: CSS mati dibiarkan (lihat Task 6 ruling). Biaya jika salah: ±60 baris tak terpakai.

## Hasil
- File: 288.297 bytes (dari 301.359), −13 KB.
- FPS 60, mesh 1.092, 0 console error.


Task 1: complete (commits 9a35cb7..HEAD, tests: browser duplicate-id assertion -> {modals:1,closeTop:1,closeBottom:1}, console errors 0)
