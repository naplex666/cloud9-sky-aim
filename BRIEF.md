# Cloud9 x JetBrains — Sky's The Limit — Kamar kerja

- Lomba: https://cloud9.devpost.com/
- Deadline submit: 12 Jan 2027 14:00 ET = 13 Jan 2027 02:00 WIB
- Hadiah: $25.000 total. Best tiap kategori $6.000 + tiket GDC + trip (Zec tidak bisa travel, incar cash), runner-up $2.000, bonus Best AI-Powered Workflow Story $1.000.
- Kategori dipilih: **Kategori 3 — Event Mini Game**
- Akun: Devpost pojokkanan29@gmail.com, solo, GitHub naplex666
- Aturan: wajib pakai minimal satu tool JetBrains (WebStorm + Junie / JetBrains Air). Repo publik + LICENSE. Demo jalan + video YouTube maks 3 menit + methodology + tooling explanation.
- Zec phone-only, alat gratis saja, kerja gratis langsung gas, duit nyata saja yang butuh izin. Jangan pakai QR.

## Keputusan kategori
Kategori 3 dipilih 25 Nov 2026: paling umum, tidak butuh pengetahuan esports dalam (berbeda dengan Kategori 1 VALORANT / 2 LoL yang dinilai pelatih pro Cloud9 dan butuh data GRID + insight taktis yang dalam). Game booth bisa dinilai dari: fun dalam <3 menit, kontrol instan, reset bersih, leaderboard lokal.

## Game: SKY AIM — Cloud9 Booth Flick & Reaction Trainer
- Satu sesi <3 menit, high replayability, kontrol mouse-only / tap saja, tanpa tutorial.
- Core verb: klik/tap target secepat dan seakurat mungkin (flick + reaction — skill yang benar-benar berguna buat gamer kompetitif).
- Mode:
  1. **Blitz 60 detik** — target muncul acak, skor dari kecepatan + ukuran + presisi (ring dalam = bonus), combo multiplier, miss putus combo.
  2. **Reaction Sprint** — 10 ronde, tunggu hijau lalu klik, rata-rata ms.
  3. **Flick Test** — 20 target, ukur jarak flick + waktu per target.
- Booth-ready: layar attract, tombol START besar, masuk inisial arcade 3 huruf, leaderboard lokal top 10 (localStorage, tanpa Wi-Fi), auto-reset ke attract sesudah 15 detik di layar hasil, mode `?booth=1`.
- Tema: Cloud9 — langit, awan, biru langit #00A8E8, navy #0B1E3A. Nama/art/aset ORIGINAL, tanpa aset Riot.
- Teknologi: web statis vanilla HTML/CSS/JS + Canvas, tanpa build step, tanpa dependensi berbayar, suara WebAudio (tanpa file eksternal). Deploy GitHub Pages. Bisa jalan offline sesudah load pertama.
- JetBrains: WebStorm (IDE) + Junie / JetBrains Air untuk coding agent. Commit folder `.idea` / `.junie` sebagai bukti pemakaian.

## Kriteria juri (Devpost)
1. Technological Implementation — pemakaian JetBrains yang nyata, implementasi non-trivial yang jalan.
2. Design — produk lengkap dan koheren, bukan proof-of-concept.
3. Potential Impact — solusi nyata buat audiens nyata (penggemar di booth, skill aim/reaction).
4. Quality of the Idea — kreatif dan beda.
5. Presentation — video demo jelas end-to-end.

## ATURAN UTAMA — aktif di kamar ini (Zec, 25 Nov 2026)
1. Skill terbaru — cek ROUTER.md dulu tiap tugas baru; teks murni + gratis langsung pasang, script/executable/API key = butuh gas eksplisit Zec.
2. API key — urutan: Nemotron (OpenRouter) dulu, Gemini cadangan, Xingchi cadangan kode (lambat 30–40 dtk), Groq JANGAN buat angka final. Hemat satu-satu, tanpa paralel/retry beruntun.
3. Gas tanpa nunggu perintah — kerjaan gratis langsung gas; yang wajib nunggu gas cuma DUIT NYATA. Submit/edit gratis jangan pernah nunggu konfirmasi.
4. Tugas baru → cek ROUTER.md dulu; install skill baru kalau dibutuhkan dan belum ada; cari di GitHub sesuai skill, pilih bintang tertinggi.
5. Mode win + brutal — baca rubrik scoring dulu, buat 2 kandidat + bandingkan pairwise, submit awal buat tes air lalu perbaiki dan submit ulang sampai dekat deadline (Devpost bisa diedit sampai deadline), tes kayak server; gas terus, satu kali submit bukan selesai.

## Mode win — 2 kandidat (pairwise)
- Kandidat A: **Sky Aim** — flick & reaction trainer (prototype lagi dibangun).
- Kandidat B: **Sky Stack** — timing stacking satu tombol (prototype sesudah A selesai, biar hemat satu-satu).
- Bandingkan pairwise pakai rubrik juri Devpost (Technological Implementation, Design, Potential Impact, Quality of Idea, Presentation) + playtest; yang menang jadi entry utama, yang kalah jadi cadangan / bisa di-submit sebagai entry kedua kalau bedanya cukup besar (Devpost boleh banyak entry yang beda substansial).
- Submit awal begitu satu kandidat playable + repo + video jadi (tes air), lalu perbaiki dan submit ulang mendekati deadline 13 Jan 02:00 WIB.

## Status
- [x] 25 Nov 2026: rules + submission specifics dibaca (verifikasi langsung dari cloud9.devpost.com)
- [x] Registrasi Devpost SELESAI 25 Nov 13:29 WIB — solo, akun pojokkanan29 (Pojok Kanan), tombol jadi "Start project", peserta 1.185. Kode trial JetBrains dikirim email maks 5 hari kerja sesudah daftar, tanpa form klaim tambahan.
- [x] Prototype kandidat A Sky Aim v1 SELESAI 25 Nov 13:29 WIB — prototypes/sky-aim/index.html (27.612 byte, tanpa dependensi eksternal, serve lokal HTTP 200 terverifikasi). Blitz 60 detik + Reaction Sprint 10 ronde + leaderboard lokal Top 5. Playtest manusia BELUM — penentu keep/kill.
- [x] Prototype kandidat B Sky Stack v1 SELESAI 25 Nov 13:32 WIB — prototypes/sky-stack/index.html (21.817 byte, tanpa dependensi eksternal, serve lokal HTTP 200 terverifikasi). Timing stacking satu tombol, Perfect streak, leaderboard lokal Top 5.
- [x] Repo GitHub publik + Pages LIVE 25 Nov 13:34 WIB — https://github.com/naplex666/cloud9-sky-aim (MIT). Demo: https://naplex666.github.io/cloud9-sky-aim/prototypes/sky-aim/ dan .../prototypes/sky-stack/ — keduanya dicek langsung HTTP 200 dengan ukuran byte yang cocok.
- [x] Playtest + bandingkan pairwise — VERDICT Zec 25 Nov ~13:39 WIB: **Sky Stack MENANG**, jadi entry utama. Sky Aim parkir sebagai cadangan. (Playtest browser independen masih jalan sebagai konfirmasi tambahan.)
- [x] Bangun Sky Stack jadi aplikasi final + demo live (GitHub Pages root) — SELESAI 25 Nov ~13:47 WIB, commit edbefad. index.html + styles.css + game.js terpisah, leaderboard all-time+harian Top 10, booth mode 15 dtk, board monitor ?board=1, docs METHODOLOGY + AI-WORKFLOW-STORY. Live root terverifikasi HTTP 200.
- Playtest browser independen (prototype, 25 Nov 13:35–13:45 WIB): Sky Stack MENANG pairwise — fun, replayable. Sky Aim Blitz CACAT KRITIS: target tidak pernah render di browser itu (arena kosong, skor 0) — makin menguatkan parkir Sky Aim. Temuan Sky Stack: (1) tidak ada prompt "ketuk untuk menjatuhkan" saat main, (2) awan menutupi angka HUD, (3) BEST reset ke 0 sesudah restart kalau inisial tidak disimpan. Cek agen utama di produksi: (1) tagline hanya di layar attract, (2) HUD transparan di atas canvas awan — cacat bisa terulang, (3) bestScore() hanya dari leaderboard — cacat masih ada. Ketiganya diperbaiki di produksi (agen perbaikan jalan 25 Nov 13:47 WIB).
- Catatan 25 Nov 13:40 WIB: agen pembangun pertama TERTAHAN oleh peringatan risiko eksekusi yang salah sasaran saat cek repo. Agen utama verifikasi langsung (git status/log, ls): repo bersih, hanya berisi file bikinan kita sendiri (prototype vanilla HTML/CSS/JS + README + LICENSE + BRIEF), tidak ada yang mencurigakan. Lanjut bangun ulang dengan agen baru + otorisasi eksplisit ini.
- Playtest FINAL browser (build produksi, 25 Nov 13:49–13:52 WIB): loop JALAN, 3 perbaikan TERVERIFIKASI (BEST bertahan tanpa simpan inisial, hint hilang sesudah drop pertama, HUD terbaca), booth 15 dtk auto-reset JALAN, board ?board=1 JALAN, simpan inisial TST muncul di semua leaderboard. Sisa: (1) tombol Reset leaderboard tampak tidak jalan — cek kode: wiring benar, pakai window.confirm yang kemungkinan ditelan browser otomatis; diganti konfirmasi in-page dua langkah supaya andal di booth. (2) HUD tembus pandang — awan kadang lewat di belakang angka; dibuat opaque penuh. (3) Perfect window 8px DIBIARKAN — "tekan langsung saat spawn pasti terpotong" itu perilaku benar (blok mulai dari tepi), bukan soal window.
- Reset ULANG build v3 (25 Nov 13:59–14:01 WIB): 5/5 langkah LOLOS di load baru — label berubah "Yakin? Klik lagi untuk hapus", klik kedua hapus TOP 5, tunggu 4 dtk batal + skor aman, ?board=1 ikut kehapus. Penyebab gagal sebelumnya: cache JS lama di profil browser. Catatan: tombol geser posisi saat armed → diperbaiki lebar tetap min-width 290px, cache-bust v4, live terverifikasi (build v4, root 200). GAME BERES TOTAL.
- [x] Bonus: AI-Powered Workflow Story — docs/AI-WORKFLOW-STORY.md ditulis di repo (25 Nov).
- [ ] Video demo maks 3 menit (YouTube, akun Pojok Kanan) — LIHAT CATATAN VIDEO di bawah
- [ ] Submit Devpost sebelum 13 Jan 2027 02:00 WIB — HANYA sesudah pemakaian WebStorm benar-benar terjadi (lihat catatan WebStorm)

## Catatan video (25 Nov 14:03–14:30 WIB)
- Video demo SELESAI + terverifikasi: video/sky-stack-demo.mp4, 86 dtk, 1280x720, 30fps, tanpa audio awalnya (aturan lokal "tanpa suara"). Gameplay asli direkam Playwright headed di Xvfb dari server lokal (build v4 sama persis; Chromium VM tidak bisa muat github.io lewat proxy). 6 scene sesuai PLAN.md. Kartu penutup sempat klaim "WebStorm + Junie" → diperbaiki jadi "Built with JetBrains WebStorm" saja (Junie belum dipakai).
- Zec 14:27 WIB: "Video kasih suara ya" — aturan tanpa suara dibatalkan untuk video ini. Agen voice lagi menambahkan narasi Inggris.
- Zec 14:28 WIB: suara video kemarin (Reactive) "terlalu simple dan terlalu robotik" — JANGAN pakai TTS dasar yang sama. Voice Sky Stack diganti: suara neural natural (edge-tts neural / TTS spoken_audio) + naskah lebih hidup. Preferensi ini dicatat di MEMORY.md. Zec minta dengar dulu sebelum upload.

## Catatan WebStorm — pemakaian nyata (25 Nov 14:02–14:36 WIB)
- Tarball WebStorm 2026.3.0.1 (1,23 GB) diunduh, checksum sha256 COCOK (ec066b78…), ekstrak ke ~/workspace/tools/WebStorm-263.7307.348 (3,4 GB). Launcher jalan (--help OK).
- GUI di Xvfb :99: gagal awal karena libXtst.so.6 hilang → apt install libxtst6 dkk BERHASIL (apt update 10 mnt, 71,6 MB). Dialog JetBrains User Agreement MUNCUL 2x. Klik Continue → proses IDE hilang diam-diam 2x (tanpa log crash, tanpa idea.log, tanpa hs_err, tanpa OOM di dmesg — diduga kill memori host, VM sempit + ffmpeg voice agent jalan barengan). Pelajaran: klik pertama sempat kena tepi tombol Exit (koordinat 771,585) — selalu verifikasi posisi tombol dari screenshot sebelum klik; Continue yang benar di ~(822,587), checkbox ~(347,550).
- GUI DIPARKIR sementara. Jalur headless lagi jalan: inspect.sh atas repo (profil /tmp/skystack-profile.xml: JSUnresolvedVariable, JSUnusedLocalSymbols, JSDuplicatedDeclaration, JSUnresolvedFunction; output ~/workspace/tools/ws-inspect-out, format plain) — kalau jalan, perbaiki temuan nyata dari laporan itu sebagai kerja WebStorm yang sesungguhnya.
- Kode trial Devpost (All Products Pack + AI Ultimate, 2 bulan) ditunggu — dikirim email maks 5 hari kerja sesudah daftar 25 Nov (s.d. ~2 Des). Itu jalur aktivasi yang dimaksud penyelenggara; begitu sampai, aktivasi pakai kode + buka proyek di GUI WebStorm dan kerjakan polish di sana, commit .idea/.junie sebagai bukti.
- JANGAN PERNAH klaim WebStorm/Junie/Air dipakai sebelum benar-benar terjadi — di video, di Devpost, maupun di methodology.
- HASIL inspect headless (25 Nov 14:36–14:45 WIB): inspeksi pertama selesai ("Analyzing code... Done") — laporan awal di ~/workspace/tools/ws-inspect-out/report.txt. Temuan produksi: webkitAudioContext (game.js:59), type mismatch HUD (game.js:240), parameter `w` tak terpakai (game.js:447), selector `.board li.me` mati. Tiga "unused selector" lain false positive (dipakai dinamis dari JS) dan dibiarkan. Perbaikan diterapkan → build v5 (cache-bust ?v=5) → smoke test Playwright lokal LOLOS (skor 50, tinggi 5, 0 error JS) → inspeksi ulang: temuan produksi HILANG semua, sisa hanya di prototypes/ (arsip, sengaja tak disentuh) + false positive yang sudah diverifikasi. Laporan final disalin ke docs/WEBSTORM-INSPECT-REPORT.txt. Commit 01bd758, push OK, live terverifikasi (curl: build v5, game.js?v=5, styles.css?v=5).
- `.idea/` muncul di repo (dibuat inspect runs, isinya cuma workspace.xml kosong + .gitignore bawaan) — TIDAK di-commit (workspace.xml itu local state, bukan bukti). Bukti pemakaian WebStorm: laporan inspeksi + perbaikan + methodology.
- Video bersuara SELESAI 25 Nov 14:33 WIB: narasi Atlas (suara natural, bukan TTS robotik), naskah hidup 6 scene, 86 dtk, audio AAC mean -26,3 dB / max -2,0 dB, kartu penutup "Narrated demo". File: video/sky-stack-demo.mp4 (3,3 MB). Zec setuju suaranya 25 Nov 17:59 WIB ("Ok").
- [x] Video YouTube PUBLIK 25 Nov 18:02 WIB: https://youtu.be/C2oIyiykV-I (Pojok Kanan, judul + deskripsi sesuai draf, bisa diputar, dicek live 2x).
- [x] SUBMIT AWAL Devpost SELESAI 25 Nov 18:09 WIB: https://devpost.com/software/sky-stack-cloud9-booth-game — banner "Project submitted!" terverifikasi, Kategori 3, video embed, tooling jujur (Junie/Air = No), bonus story terisi. Bisa diedit sampai deadline 13 Jan 2027 02:00 WIB.
- KODE JETBRAINS SAMPAI 30 Nov 22:25 WIB (lebih cepat dari perkiraan 2 Des): email "Cloud9 x JetBrains Hackathon - Welcome & AI Credits" dari Devpost Credits (janet@devpost.com) ke pojokkanan29@gmail.com — kode All Products Pack + AI Ultimate, masing-masing 2 bulan termasuk Junie. KODE ADA DI EMAIL, jangan ditulis ulang di chat/file. Catatan: AI Ultimate butuh lisensi IDE / All Products Pack / trial / EAP aktif; lisensi student tidak berlaku.
- [x] KEDUA KODE DIREDEEM 1 Des 17:49 WIB (Zec: "Sama kamu aja di redem"): akun JetBrains baru pojokkanan29@gmail.com (nama Pojok Kanan, Indonesia) via Continue with Google — tanpa verifikasi HP. All Products Pack AKTIF (License ID QDDAZ7WY6C) + AI Ultimate AKTIF (License ID 1NQEQ4Y00T), keduanya s.d. 1 Feb 2027. TIDAK ADA pembayaran. PERHATIAN: halaman akun menampilkan "Billing date: February 01, 2027" ($32.50 + $30.00) — itu tanggal perpanjangan berbayar; kalau tidak mau lanjut bayar, matikan auto-renew sebelum 1 Feb 2027.
- Sisa: polish pakai Junie, lalu submit ulang dekat deadline. Air BROWSER GAGAL 1 Des 17:53 — personal access belum tersedia ("Personal access isn't available yet"), yang ada cuma daftar Teams (form perusahaan); Zec solo, form TIDAK diisi. Air/Junie IDE butuh desktop.
- JUNIE CLI JALAN ALTERNATIF (1 Des ~18:00): Junie CLI 26.11.3 (4171.7) terpasang dari installer resmi (skrip diaudit: cuma junie.jetbrains.com + github.com/jetbrains-junie). TUI interaktif tidak bisa didrive dari exec (tanpa PTY) — pakai mode non-interaktif `junie --task`. Auth via token dari https://junie.jetbrains.com/cli (browser task, token di /root/.junie/cli-token mode 600, TIDAK di chat). FIX TLS: CA egress proxy (hatch-egress-ca.pem) sudah diimpor ke cacerts JBR bawaan Junie (`versions/4171.7/junie-app/lib/runtime/lib/security/cacerts`) — tanpa ini JVM Junie gagal TLS. KENDALA: memori VM tinggal ~617 MB available — GUI WebStorm 2x mati sebelumnya diduga karena ini; CLI tidak butuh GUI.
- [x] POLISH JUNIE SELESAI 1 Des ~18:05 WIB — branch `junie-polish`, build v6 (cache-bust ?v=6): perbaikan timer game-over, resize, blok sempit, HUD reset, aksesibilitas (aria-pressed, live region, fokus, inert), keyboard aman, zoom + kontras. Smoke test Playwright independen 13 cek LULUS (skor 20, tanpa error JS); 1 regresi Junie ketemu + diperbaiki manual (Spasi mati sesudah klik mute → blur tombol mute). Inspeksi WebStorm headless ulang (profil default, /tmp/inspect-v6): produksi BERSIH, 3 "unused selector" yang sama adalah false positive dinamis (.armed/.empty/#debug.on). METHODOLOGY.md sudah diperbarui dengan cerita Junie yang jujur. SISA: update jawaban tooling Devpost (Junie = Yes) saat submit ulang dekat deadline 13 Jan 02:00 WIB.
