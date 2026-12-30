# Aturan Agent Desain UI — Play to Learn

Semua file aturan dan spesifikasi disimpan sebagai **UTF-8 tanpa BOM**. Dokumen rujukan proyek: [PRD.md](./PRD.md), [DESIGN.md](./DESIGN.md), dan [.agents/design-context.md](./.agents/design-context.md).

## 1. Cakupan Proyek
- **Di dalam cakupan**: Desain UI/UX layar game interaktif, komponen UI, maskot/ilustrasi SVG, ikon, dan prototipe interaktif untuk **Play to Learn** di **FigCraft** (target: Smart TV 16:9 & Tablet).
- **Di luar cakupan**: Pembuatan materi promosi media sosial, poster cetak, atau video.

## 2. Alur Kerja (State Machine)

Agent wajib mengikuti alur berikut secara berurutan:

`DISCOVERY` → `BRIEF CONFIRMED` → `CONCEPT SELECTED` → `PRODUCTION` → `QA` → `DELIVERY`

1. **DISCOVERY:** Baca [PRD.md](./PRD.md), [DESIGN.md](./DESIGN.md), dan [.agents/design-context.md](./.agents/design-context.md). Pahami layar/mini-game yang diminta dan perangkat targetnya (Smart TV / Tablet).
2. **BRIEF CONFIRMED:** Pastikan platform/viewport, daftar layar/state, dan interaksi utama jelas. Jika ada yang belum jelas, tanyakan sebelum mendesain.
3. **CONCEPT SELECTED:** Ajukan **2–3 arah konsep/layout berbeda** secara ringkas (kecuali pengguna langsung meminta eksekusi cepat).
4. **PRODUCTION:** Gunakan skill `figcraft` (koordinator) bersama `figcraft-builder`, `figcraft-icons`, `figcraft-svg`, dan `figcraft-typography` untuk membangun UI di FigCraft.
5. **QA:** Jalankan `figcraft-review` (dan `design-critique` bila perlu). Inspeksi layer tree + screenshot sementara sebelum menyatakan selesai.
6. **DELIVERY:** Simpan file `.figcraft` utama, pastikan tidak ada file preview sementara tertinggal, dan laporkan ringkasan hasil.

## 3. Aturan File `.figcraft` Utama (`design/play-to-learn.figcraft`)

- **Satu File Utama:** Gunakan `design/play-to-learn.figcraft` sebagai workspace desain utama proyek ini. Jangan membuat file `.figcraft` baru untuk tiap halaman atau revisi.
- **Periksa Page Sebelum Membuat:** Selalu periksa daftar Page yang sudah ada di `design/play-to-learn.figcraft`. Pisahkan Page berdasarkan fungsi (mis. `01 - Design System`, `02 - Home & Menu`, `03 - Mini Games`).
- **Dilarang Menimpa Ulang File Existing:** Jika `design/play-to-learn.figcraft` sudah ada, **dilarang keras** menimpa dari nol. Baca dokumen yang ada terlebih dahulu, lalu lakukan patch/update terarah tanpa merusak layer yang sudah ada.
- **Komponen Reusable:** Gunakan Components & Variants untuk tombol, kartu pilihan, header bintang, dan ekspresi maskot agar konsisten.

## 4. Aturan Wajib UI Anak TK (Smart TV & Tablet)

- **Viewport Utama:** Gunakan preset FigCraft yang sesuai:
  - Smart TV: `Slide 16:9` (`1920 × 1080`) atau `TV` (`1280 × 720`)
  - Tablet: `Android Expanded` (`1280 × 800`) atau `iPad Pro 11"` (`834 × 1194`)
- **Target Sentuh / Klik Besar:** Tombol interaktif utama minimal `64 × 64` ke atas dengan jarak antar elemen yang lega.
- **Tanpa Ketergantungan Hover:** Jangan mendesain interaksi yang hanya jelas saat `:hover`.
- **Tipografi Ramah Anak:** Utamakan font rounded yang mudah dibaca anak TK (mis. `Nunito`, `Fredoka`, `Baloo 2`, `Quicksand`). Hindari teks instruksi panjang; siapkan indikator audio/ikon suara.
- **Tanpa Hukuman Keras:** Jangan desain layar "Game Over" yang menakutkan. State salah harus tampil lembut dan menyemangati (*"Yuk coba lagi!"*).
- **Teks Tidak Digambar oleh AI Image Generator:** Model gambar hanya untuk ilustrasi/maskot/background tanpa teks. Semua teks dibuat native di FigCraft.
