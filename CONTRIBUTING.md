# Contributing Guide — Play to Learn

Terima kasih sudah berkontribusi di **Play to Learn**! Panduan ini dibuat agar kode, desain, dan pengalaman belajar untuk anak TK tetap konsisten, ringan, dan nyaman dipakai di **Smart TV** maupun **tablet**.

---

## 1. Prasyarat & Setup Lokal

Pastikan sudah terpasang **Node.js** (disarankan versi LTS terbaru) dan **npm**.

```bash
# 1. Clone repository
git clone https://github.com/madpy-og/play-to-learn.git
cd play-to-learn

# 2. Install dependencies
npm install

# 3. Jalankan dev server
npm run dev
```

Perintah lainnya:
- `npm run type-check` — pengecekan tipe TypeScript (`vue-tsc --noEmit`)
- `npm run build` — type-check + build production ke folder `dist/`
- `npm run preview` — melihat hasil build production secara lokal

---

## 2. Struktur Folder

```text
src/
├── assets/        # Aset statis yang di-import komponen (gambar, SVG, audio)
├── components/    # Komponen UI reusable (tombol, kartu, maskot, modal reward)
├── data/          # Data soal, level, dan konfigurasi mini-game (JS/JSON)
├── router/        # Konfigurasi Vue Router
├── stores/        # Pinia stores (skor, bintang, status audio, sinkronisasi localStorage)
└── views/         # Halaman utama dan halaman masing-masing mini-game
```

> **Catatan:** Jangan letakkan data soal/materi secara hardcode di dalam komponen `.vue`. Simpan di `src/data/` agar rapi dan mudah dipindahkan jika suatu saat memakai backend.

---

## 3. Alur Kerja Git, Penamaan Commit, & Pull Request (PR)

### A. Aturan Branching
- Branch `main` harus selalu dalam kondisi stabil dan bisa di-build (`npm run build` sukses). **Jangan push langsung ke `main`** jika perubahan berupa fitur atau perbaikan besar; gunakan branch terpisah lalu buat PR.
- Selalu buat branch baru dari `main` terbaru (`git checkout main && git pull origin main`).
- Gunakan huruf kecil dan tanda hubung (`kebab-case`) dengan format `<tipe>/<deskripsi-singkat>`:

| Tipe Branch | Kegunaan | Contoh |
| :--- | :--- | :--- |
| `feat/` | Fitur atau mini-game baru | `feat/game-tebak-huruf` |
| `fix/` | Perbaikan bug | `fix/audio-autoplay-tv` |
| `docs/` | Perubahan dokumentasi | `docs/update-prd` |
| `refactor/` | Perbaikan struktur kode tanpa ubah fitur | `refactor/store-progress` |
| `assets/` | Penambahan/pembaruan gambar atau audio | `assets/maskot-kelinci` |
| `chore/` | Setup, config, atau update dependency | `chore/setup-pwa` |

---

### B. Aturan Penamaan Commit (Conventional Commits)
Gunakan format:

```text
<type>(<scope>): <deskripsi singkat>
```

*(Bagian `(<scope>)` bersifat opsional, digunakan jika ingin memperjelas area yang diubah, misalnya `audio`, `home`, `tebak-angka`, `docs`.)*

**Daftar `<type>` yang digunakan:**
- `feat`: menambah fitur atau mini-game baru
- `fix`: memperbaiki bug
- `docs`: mengubah dokumentasi (`README.md`, `PRD.md`, `DESIGN.md`, `CONTRIBUTING.md`)
- `style`: merapikan formatting, spasi, atau styling tanpa mengubah logika
- `refactor`: merapikan struktur kode tanpa menambah fitur atau memperbaiki bug
- `assets`: menambah atau mengganti gambar, ikon, maupun audio
- `chore`: tugas pemeliharaan (config, dependency, `.gitignore`, build script)

**Aturan penulisan `<deskripsi singkat>`:**
1. Gunakan **huruf kecil** di awal deskripsi.
2. Gunakan **kalimat perintah/aktif** (contoh: *"tambah..."*, *"perbaiki..."*, *"hapus..."*, bukan *"menambahkan..."* atau *"sudah diperbaiki"*).
3. **Tanpa titik** di akhir kalimat.
4. Usahakan singkat dan padat (maksimal ~72 karakter).
5. Satu commit sebaiknya mewakili satu perubahan logis (hindari mencampur perubahan fitur baru + refactor besar + docs dalam satu commit).

**Contoh:**
- ✅ `feat(tebak-warna): tambah level warna dasar untuk anak TK`
- ✅ `fix(audio): aktifkan unlock suara saat klik tombol mulai`
- ✅ `docs: tambah aturan commit dan PR di CONTRIBUTING.md`
- ❌ `update` *(terlalu umum)*
- ❌ `Menambahkan game baru dan memperbaiki bug di home.` *(pakai huruf besar, campur dua hal, dan ada titik)*

---

### C. Cara Membuat Pull Request (PR)

1. **Pastikan kode lokal bersih & teruji:**
   ```bash
   npm run build
   ```
2. **Push branch ke GitHub:**
   ```bash
   git push -u origin feat/nama-fitur
   ```
3. **Buat PR ke branch `main`:**
   - Buka repository di GitHub lalu klik **Compare & pull request**, **atau** gunakan GitHub CLI:
     ```bash
     gh pr create --base main --head feat/nama-fitur
     ```
4. **Aturan Judul & Isi PR:**
   - **Judul PR** mengikuti format commit, misalnya: `feat: tambah mini-game tebak huruf`
   - **Deskripsi PR** wajib menjelaskan secara ringkas:
     - **Apa yang diubah:** daftar fitur/perbaikan utama
     - **Cara mengetes:** langkah mencoba di browser (Smart TV 16:9 / tablet)
     - **Screenshot / Screen Recording:** *(wajib dilampirkan jika ada perubahan tampilan UI)*
5. **Review & Merge:**
   - Pastikan tidak ada konflik dengan `main` dan checklist di bagian 8 sudah terpenuhi.
   - Disarankan menggunakan **Squash and merge** (atau **Merge pull request** jika histori commit per langkah perlu dipertahankan).
   - Setelah di-merge, **hapus branch** di GitHub dan lokal (`git branch -d feat/nama-fitur`) agar daftar branch tetap bersih.

---

## 4. Standar Kode (Vue 3 & Tailwind CSS)

- Gunakan **Composition API** dengan `<script setup lang="ts">` dan TypeScript.
- Gunakan **PascalCase** untuk nama file komponen & view (contoh: `GameCard.vue`, `HomeView.vue`).
- Gunakan **kebab-case** untuk nama file aset, data, dan utilitas (contoh: `tebak-angka.ts`, `sfx-benar.mp3`).
- Utamakan utility class **Tailwind CSS**; hindari CSS kustom kecuali untuk animasi khusus yang tidak tersedia di Tailwind.
- Simpan progres pemain (bintang, stiker, status mute audio) melalui **Pinia store** yang terhubung ke `localStorage`, bukan memanggil `localStorage` secara acak di banyak komponen.

---

## 5. Aturan Wajib UX (Khusus Smart TV & Tablet Anak TK)

Setiap fitur atau mini-game baru **wajib** mengikuti aturan berikut:

1. **Landscape-First:** Pastikan tampilan rapi di layar **16:9 (1920×1080)** untuk Smart TV dan tetap nyaman di tablet.
2. **Target Klik/Sentuh Besar:** Tombol interaktif utama minimal berukuran besar (misal `min-h-16` / `64px+`) dengan jarak antar tombol cukup lebar agar anak tidak salah tekan.
3. **Jangan Bergantung pada `:hover`:** Layar sentuh tablet dan Smart TV tidak selalu memiliki state hover. Pastikan tombol dan kartu tetap jelas secara visual tanpa hover.
4. **Aturan Audio Browser:** Semua suara/instruksi hanya boleh diputar setelah ada interaksi pengguna (klik/tap pertama), dan selalu sediakan tombol **Mute / Unmute**.
5. **Ramah Anak (Tanpa Hukuman Keras):** Jangan tampilkan layar "Game Over" atau suara error yang keras. Jika jawaban salah, beri feedback lembut (*"Yuk coba lagi!"*).

---

## 6. Panduan Menambah Mini-Game Baru

1. Tambahkan konfigurasi soal/level di `src/data/<nama-game>.ts`.
2. Buat halaman game di `src/views/<NamaGame>View.vue` (pecah komponen kecil ke `src/components/` bila perlu).
3. Daftarkan route baru di [src/router/index.ts](file:///Users/maddaathiarahman/Developer/web/tk-nadzifah/play-to-learn/src/router/index.ts).
4. Hubungkan tombol masuknya dari halaman utama ([HomeView.vue](file:///Users/maddaathiarahman/Developer/web/tk-nadzifah/play-to-learn/src/views/HomeView.vue)).
5. Sambungkan pemberian bintang/reward ke Pinia store.

---

## 7. Panduan Menambah Aset (Gambar & Audio)

- **Gambar & Ikon:**
  - Utamakan format **SVG** untuk ikon dan ilustrasi vektor agar tetap tajam di Smart TV.
  - Jika memakai raster (**PNG/WebP**), kompres ukurannya agar ringan dimuat di browser TV.
  - Pastikan gaya visual serasi dengan panduan di [DESIGN.md](file:///Users/maddaathiarahman/Developer/web/tk-nadzifah/play-to-learn/DESIGN.md).
- **Audio:**
  - Gunakan format **MP3** atau **OGG/WebM** berukuran ringan.
  - Pastikan volume antar file audio seimbang (tidak ada satu efek suara yang jauh lebih keras dari instruksi).

---

## 8. Checklist Sebelum Commit / Push

- [ ] `npm run build` berjalan sukses tanpa error.
- [ ] Tampilan sudah dicek di ukuran **Smart TV (16:9 landscape)** dan **tablet**.
- [ ] Tidak ada `console.log` sisa debugging.
- [ ] Audio berjalan normal dan tombol mute berfungsi.
- [ ] Perubahan terkait fitur/desain sudah dicatat di [PRD.md](file:///Users/maddaathiarahman/Developer/web/tk-nadzifah/play-to-learn/PRD.md) atau [DESIGN.md](file:///Users/maddaathiarahman/Developer/web/tk-nadzifah/play-to-learn/DESIGN.md) jika relevan.
