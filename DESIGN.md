# Design & UX Guidelines — Play to Learn

> **Single Source of Truth** desain UI/UX untuk seluruh ekosistem **Play to Learn** (Landing Page, Web Utama Game Interaktif, dan panduan awal Halaman Admin). Dokumen ini disinkronkan langsung dengan halaman **`01 - Design System` (`v0.5`)** pada file FigCraft utama [`design/play-to-learn.figcraft`](./design/play-to-learn.figcraft).

| Metadata | Keterangan |
| --- | --- |
| **Produk** | Play to Learn _(nama merek sementara)_ |
| **Versi Dokumen** | `v0.5` — Living Spec (Draft Aktif) |
| **Tanggal Pembaruan** | 1 Januari 2027 |
| **Workspace Desain** | [`design/play-to-learn.figcraft`](./design/play-to-learn.figcraft) (`01 - Design System`) |
| **Dokumen Terkait** | [`PRD.md`](./PRD.md), [`AGENTS.md`](./AGENTS.md), [`CONTRIBUTING.md`](./CONTRIBUTING.md), [`.agents/design-context.md`](./.agents/design-context.md) |
| **Stack Frontend Target** | Vue 3 + TypeScript + Vite + Tailwind CSS v4 + GSAP |

---

## 1. Prinsip Desain & Aksesibilitas Anak TK

1. **Ramah Anak TK (Playful & High Contrast):** Visual ceria, sudut membulat lembut, kontras tinggi, bebas teks instruksi panjang, dan mudah terbaca dari jarak jauh di layar Smart TV kelas.
2. **Audio-First:** Setiap instruksi penting dan umpan balik bermain dilengkapi indikator suara/audio agar anak usia ~4–6 tahun yang belum lancar membaca tetap dapat bermain mandiri.
3. **Tanpa Hukuman Keras:** Tidak ada layar `"Game Over"` bernuansa menakutkan atau warna merah mencolok yang menghukum. Jawaban belum tepat menampilkan state lembut **`Gentle Retry`** (*"Yuk coba lagi!"*).
4. **Landscape-First (Game) & Responsive-First (Landing):**
   - **Web Utama Game Interaktif:** mengutamakan orientasi landscape 16:9 untuk Smart TV dan tablet kelas.
   - **Landing Page publik:** responsif penuh di Desktop (`1440px`), Tablet (`1024px`), dan Mobile (`390px`).
5. **Target Sentuh / Klik Besar:**
   - Elemen interaktif utama Smart TV / Tablet minimal **`64 × 64 px`** dengan jarak lega antar tombol.
   - Kontrol sentuh Mobile minimal **`48 × 48 px`** (tombol aksi utama / FAB **`58–64 px`**).
6. **Tanpa Ketergantungan `:hover`:** Semua affordance interaktif (kartu, tombol, state aktif/fokus) wajib jelas secara visual tanpa mengandalkan cursor hover.
7. **Fokus Remote / D-pad Smart TV:** Gunakan outline fokus tegas **`3px solid #7A3CFF`** (`color/focus/ring`) dengan offset agar navigasi keyboard/remote terlihat jelas.
8. **Aturan Autoplay Audio Browser:** Layar awal wajib menyediakan tombol interaksi eksplisit (mis. *"Mulai Bermain"*) untuk membuka kunci audio browser, serta tombol **Mute / Unmute** yang selalu mudah dijangkau.
9. **Kejujuran Konten & Anti-Slop:**
   - Dilarang mengarang testimoni, jumlah pengguna, jumlah mini-game (mis. `"200+"`), atau harga fiktif — gunakan placeholder **`"Harga menyusul"`** untuk paket layanan.
   - Hindari *leading dot* (`•`) atau emoji dekoratif di dalam badge section.
   - Jangan gunakan putih murni `#FFFFFF`; gunakan **Krem `#FFFBE6`** di seluruh permukaan, kartu, border, dan teks terang agar lebih hangat dan nyaman di mata anak/Smart TV.

---

## 2. Arsitektur 3 Layer & Viewport Target

Sesuai [`PRD.md`](./PRD.md), ekosistem dibagi ke dalam 3 layer:

| Layer | Aplikasi / Audiens | Viewport Desain (FigCraft) | Status di FigCraft |
| --- | --- | --- | --- |
| **Layer 1 — Landing Page** | Publik (pengelola sekolah/TK & orang tua) | Desktop **`1440px`**, Tablet **`1024px`**, Mobile **`390px`** | `03 - Landing Page` (`v0.5` final) · `04 - Prototype` _(perlu sinkronisasi)_ |
| **Layer 2 — Web Utama Game** | Anak TK (~4–6 thn) di bawah akun sekolah | Smart TV **`1280 × 720`** / **`1920 × 1080`**, Tablet **`1280 × 800`** / **`834 × 1194`** | `02 - Home & Menu` (dasar tersedia) |
| **Layer 3 — Halaman Admin** | Pengelola internal (pantau customer & status layanan) | Desktop **`1440px`** + responsif tablet/mobile | Belum dirancang — gunakan token netral hangat, tipografi `Comic Neue` + `Fredoka`, dan permukaan `#FFFBE6` / `#FFFDF5` |

> **Catatan Konteks Warna per Layer:** Layer 1 & 2 menggunakan kanvas ceria penuh (`#FFD100` + langit biru siang). Layer 3 (Admin) disarankan memakai dominan permukaan netral hangat (`#FFFBE6` / `#FFFDF5`) dengan aksen warna kategori untuk status (`#14A873` Aktif, `#F58700` Menunggu Aktivasi, `#E85F34` Nonaktif/Berakhir) agar padat data tetap nyaman dibaca.

---

## 3. Sistem Warna & Token

Seluruh token di bawah terdaftar sebagai **Variables** di koleksi `Color` pada halaman `01 - Design System` FigCraft.

### 3.1 Aturan Emas Krem (`#FFFBE6`)
- **Selalu gunakan `#FFFBE6` (Krem)** untuk kartu, border terang, sticker outline, garis buku catatan, dan teks di atas bidang warna pekat/gradasi.
- **Jangan gunakan `#FFFFFF`** (seluruh dokumen `01 - Design System`, `02 - Home & Menu`, dan `03 - Landing Page` telah dimigrasikan ke `#FFFBE6`).

### 3.2 Warna Dasar & Semantik

| Peran | Token FigCraft | Hex | Penggunaan |
| --- | --- | --- | --- |
| Latar Halaman Utama | `color/bg/sun` | `#FFD100` | Kanvas utama ceria (Game & section `03–08` Landing) |
| Tombol Aksi Utama | `color/brand/cta` | `#FFD814` | Fill tombol CTA utama (pasangkan dengan teks `#8A4A00`) |
| Teks Heading Hangat | `color/text/heading` | `#8A4A08` | Section heading, judul kartu terang, label utama |
| Teks Utama Gelap | `color/text/primary` | `#4A2B04` | Teks isi kontras tinggi di atas permukaan krem/kuning |
| Teks Deskripsi / Sub | `color/text/subtext` | `#7A521E` | Deskripsi section terang |
| Teks Sekunder | `color/text/secondary` | `#8A5C24` | Metadata, caption, sublabel (WCAG AA pada krem) |
| Teks / Toast Terdalam | `color/text/deep` | `#633600` | Latar toast reward & teks kontras maksimal |
| Progress Bar / Sukses | `color/feedback/success` | `#5CCB6A` | Progress audio & umpan balik jawaban benar/selesai |
| Latar Gentle Retry | `color/feedback/retry-bg` | `#FFF0E6` | Latar lembut pesan *"Yuk coba lagi!"* |
| Teks Gentle Retry | `color/feedback/retry-ink` | `#8A4A08` | Teks lembut pesan *"Yuk coba lagi!"* |
| Fokus Remote Smart TV | `color/focus/ring` | `#7A3CFF` | Outline fokus `3px` navigasi keyboard / D-pad TV |

### 3.3 Permukaan, Langit Siang, Kastil & Ornamen

| Peran | Token FigCraft | Nilai / Gradasi | Penggunaan |
| --- | --- | --- | --- |
| Card Cream | `color/surface/card` | `#FFFBE6` | Kartu standar, border, outline sticker, teks terang |
| Card Soft | `color/surface/card-soft` | `#FFFDF5` | Latar dalam lembut panel dokumentasi / surface sekunder |
| Task Done | `color/surface/done` | `#E9FBF2` | Latar kartu tugas selesai |
| Panel Utama | `panel-top → mid → bot` | `linear-gradient(160deg, #FFE36B, #FFD94A 55%, #FFEDAC)` | Panel utama `Home / Smart TV` |
| Panel Tugas | `color/surface/task` | `linear-gradient(180deg, #FFF0A0, #FFF9D6)` | Panel daftar tugas harian |
| Krem (Pill & Player) | `cream → cream-end` | `linear-gradient(180deg, #FFF3B0, #FFFBE6)` | Pill pemain, bintang, dan mini audio bar |
| Langit Siang (Hero) | `sky-top → sky-mid → sky-light` | `linear-gradient(180deg, #1593DC, #3DB8FA, #7CD3FF)` | `Decor/HeroSkyBG` & transisi dome ke `#FFD100` |
| Kastil Depan (Footer) | `color/bg/castle-fg` | `#6ECBF8` | Siluet benteng depan `Castle/Top` & gradasi atas Footer |
| Kastil Belakang (Footer) | `color/bg/castle-bg` | `#9BDDFD` | Siluet menara parallax belakang `Castle/Top` |
| Tali Rami | `color/decor/rope` | `#8A6A45` | Tali jemuran catatan `05 / Cara Kerja` |
| Pilinan Tali Rami | `color/decor/rope-twist` | `#C9A977` | Highlight pilinan tali rami |
| Sky Shadow | `color/shadow/sky` | `#063C66A6` | Drop shadow lembut subheadline di atas langit biru |

### 3.4 Palet Gradasi & 5 Kategori Perkembangan

Setiap kartu kategori, kartu unggulan, tombol floating, dan pita dekoratif menggunakan pasangan gradasi konsisten berikut:

| Nama Palet | Awal → Akhir | Token Kategori | Penggunaan Utama |
| --- | --- | --- | --- |
| **Oranye** | `#F58700 → #FFA91F` | `color/cat/creativity` | **Creativity & Imagination**, Navbar, `HeroHeading`, Footer `Wordmark`, Featured Lesson, Tugas 1 |
| **Biru** | `#1593DC → #3DB8FA` | `color/cat/social` | **Social & Emotional Development**, Kuis/Tantangan Harian, Tugas 2 |
| **Ungu** | `#9438E8 → #B266FF` | `color/cat/literacy` | **Language & Literacy**, Tugas 3 |
| **Koral** | `#E85F34 → #FF8A5C` | `color/cat/numeracy` | **Numeracy**, Tugas 4 |
| **Hijau** | `#14A873 → #35D399` | `color/cat/cognitive` | **Cognitive Development**, Tugas selesai, `Floating/WhatsApp` |

> **Pengecualian Catatan Sobek Spiral (`05 / Cara Kerja`):** Menggunakan **warna solid** (gradasi hanya untuk bayangan fisik lipatan/lengkungan kertas):
> - Note 1 — Koral Solid: **`#E85F34`** (curl shadow `#7A250C`)
> - Note 2 — Biru Solid: **`#1593DC`** (curl shadow `#094368`)
> - Note 3 — Hijau Solid: **`#14A873`** (curl shadow `#095238`)

---

## 4. Tipografi

Sistem tipografi final menggunakan **3 font ramah anak** (Google Fonts, `missingFonts: 0` di FigCraft):

1. **`Fredoka` (Bold)** — *Display* utama: `HeroHeading`, semua *Section Heading*, Footer `Wordmark`, highlight **`"Harga menyusul"`**, dan penegasan utama.
2. **`Bubblegum Sans` (Regular)** — *Aksen ceria*: logo merek, ribbon, judul keping puzzle, judul tab folder kategori, judul catatan sobek spiral, nama paket, dan pertanyaan FAQ.
3. **`Comic Neue` (Regular / Bold)** — *Body & UI*: teks paragraf, deskripsi kartu, tombol, badge section (tanpa dot), caption, dan metadata.

### 4.1 Skala Tipografi & Text Styles FigCraft

| Text Style FigCraft | Font & Weight | Desktop | Tablet | Mobile | Penggunaan |
| --- | --- | --- | --- | --- | --- |
| `Type/Display Hero` | `Fredoka Bold` | `92px` | `74px` | `44px` | `HeroHeading` melengkung (2 baris D/T, 3 baris M) |
| `Type/Display TV` | `Fredoka Bold` | `46–48px` | `40px` | `30px` | Section Heading Landing & Display utama Smart TV |
| `Type/Display Highlight` | `Fredoka Bold` | `38px` | `34px` | `28px` | `"Harga menyusul"` & angka faktual |
| `Type/Heading Section` | `Fredoka Bold` | `32px` | `28px` | `24px` | Heading kartu besar & sub-section |
| `Type/Heading Card` | `Bubblegum Sans Regular` | `20–34px` | `20–28px` | `18–24px` | Judul puzzle, tab folder, catatan sobek, FAQ, ribbon |
| `Type/Button Large` | `Comic Neue Bold` | `16–18px` | `15–16px` | `15px` | Tombol utama & CTA |
| `Type/Body Task` | `Comic Neue Reg/Bold` | `14–16px` | `14–15px` | `14px` | Deskripsi, isi tugas, teks catatan buku |
| `Type/Caption` | `Comic Neue Regular` | `13px` | `12–13px` | `12px` | Caption, keterangan ringan, footer info |
| `Type/Badge` | `Comic Neue Bold` | `11–12px` | `11px` | `10.5px` | Badge section uppercase **tanpa leading dot** |

### 4.2 Spesifikasi Khusus `HeroHeading` & Footer `Wordmark`
- **Warna:** Satu sapuan gradasi horizontal oranye kontinu **`#F58700 → #FFA91F`** melintasi seluruh kalimat (bukan per huruf).
- **Gaya huruf:** Default `Fredoka Bold` murni (tanpa tambahan *fake bold* / foreground stroke).
- **Spasi huruf seragam:** Mengikuti lebar glif aktual (`4.0px` Desktop, `3.2px` Tablet, `2.0px` Mobile).
- **Die-cut Sticker Outline (`WhiteOffsetBG`):** Duplikat belakang ber-stroke **`#FFFBE6`**, `strokeAlign="outside"`, `strokeJoin="round"` (`13px` D / `10.5px` T / `7.5px` M pada Hero; `15px` D / `11px` T / `6px` M pada Wordmark).
- **Penutup Lubang Huruf (`HoleSeal/*`):** Elips `#FFFBE6` di belakang huruf tertutup (`B`, `b`, `a`, `e`, `C`, `p`, `o`) agar langit biru tidak bocor ke rongga dalam stiker — pastikan tidak melewati batas ascender.

---

## 5. Spacing, Radius, Elevasi & Fokus

### 5.1 Token Spacing & Radius (`FigCraft Variables`)

| Token Spacing | Nilai | Token Radius | Nilai | Penggunaan Umum |
| --- | --- | --- | --- | --- |
| `space/1` | `4px` | `radius/xs` | `8px` | Jarak mikro / sudut kecil |
| `space/2` | `8px` | `radius/sm` | `12px` | Kartu tugas kecil, note, elemen compact |
| `space/3` | `12px` | `radius/md` | `16px` | Kartu standar, panel dalam |
| `space/4` | `16px` | `radius/lg` | `22px` | Kartu utama, container konten |
| `space/6` | `24px` | `radius/xl` | `30px` | Frame layar, panel utama Smart TV |
| `space/8` | `32px` | `radius/pill` | `999px` | Tombol Hero, badge, pill pemain, FAB WA |
| `space/12` | `48px` | — | — | Padding antar section besar |

### 5.2 Elevasi & Bayangan
- **Subheadline di atas Langit Biru (`HeroSkyBG`):** `drop-shadow(0 2px 8px rgba(6, 60, 102, 0.65))` (`#063C66A6`).
- **Floating Button (`Floating/WhatsApp`):** `drop-shadow(0 8px 18px rgba(6, 60, 102, 0.29))`, border `2.5px solid #FFFBE6`.
- **Anti-Clipping:** Jangan mengaktifkan `clip-path` / `overflow: hidden` pada wrapper luar elemen yang memiliki bayangan atau outline sticker.

---

## 6. Irama Permukaan, Pola Latar & Komponen Visual

Dokumen acuan di FigCraft: **`DS / 06 - Landing Patterns & Surface Spec (v0.5)`**.

### 6.1 Irama Latar Landing Page (`03 - Landing Page`)
1. **`01 / Header` & `02 / Hero`:** Latar langit biru siang **`#1593DC → #3DB8FA → #7CD3FF`** dengan overlay kabut putih transparan (`DS / 08` — `FogTop` opacity `0.84`, `FogLower` opacity `0.68`) + navbar gradasi oranye **`#F58700 → #FFA91F`**. Batas bawah melengkung (**dome**) tepat di bawah maskot pensil mengintip (`Mascot/RollingDoorPeek`).
2. **`03 / Manfaat` – `08 / FAQ`:** Terbuka langsung di atas langit kuning **`#FFD100`** dengan pola seamless doodle (`DS / 04 - Pattern Tile`, `480×480`, opacity `0.23`). Hindari menumpuk kotak container berlapis, tanpa siluet awan kartun, dan tanpa ornamen planet oranye/hijau.
3. **`03 / Manfaat` (Puzzle G1):** 4 keping puzzle saling mengunci dengan geometri **tangent-circle G1**, celah kuning `6px`, tanpa border putih, dan permukaan **`Decor/GlossSheen`**.
4. **`03b / Ribbons`:** Pita miring penuh di luar container puzzle sebagai pemisah dinamis.
5. **`04 / 5 Kategori (Folder Tabs)`:** Menampilkan 5 domain perkembangan (`Cognitive Development`, `Language & Literacy`, `Numeracy`, `Creativity & Imagination`, `Social & Emotional Development`) dalam gaya tab folder berwarna solid/gradasi kategori dengan `Decor/GlossSheen`.
6. **`05 / Cara Kerja` (Catatan Sobek Spiral):** Terbuka langsung di `#FFD100` doodle sky (tanpa band gelombang oranye). Berisi 3 catatan warna solid (**Koral `#E85F34`**, **Biru `#1593DC`**, **Hijau `#14A873`**) dengan tepi atas sobekan spiral buku (8 lubang D / 6 lubang T & M, jembatan tengah rata untuk jepitan kayu), garis buku `#FFFBE6` (`opacity 0.38`), tekstur serat kertas (`paper-grain-overlay.png` opacity `0.68`) di **atas** teks agar tinta tampak menyatu, tanpa nomor/eyebrow `LANGKAH`. Tali rami diagonal menurun kiri→kanan di Desktop/Tablet; 3 tali selang-seling di Mobile.
7. **`10 / Footer` (Kastil 2-Tone & Kontak):** Didahului siluet benteng 2-tone biru murni **`Castle/Top`** (`#6ECBF8` foreground + `#9BDDFD` menara belakang, overlap **`-6px`** anti garis tipis) menuju Footer **`#6ECBF8 → #3DB8FA → #1593DC`** + `FogBot` naik lembut + 4 kontak placeholder (WhatsApp, Instagram, Email, Alamat) + Footer `Wordmark` bergaya Hero.
8. **`Floating/WhatsApp`:** Menggantikan section `09 / Kontak` yang telah dihapus. Posisi fixed kanan bawah (`64×64` Desktop/Tablet, `58×58` Mobile; di web gunakan `position: fixed; right: 24px; bottom: 24px;`).

### 6.2 Badge / Pill Section (Tanpa Dot)
- Padding horizontal simetris **`16px`**, `border-radius: 999px`, `Comic Neue Bold 11–12px` uppercase, teks `#FFFBE6`.
- **Dilarang** memakai *leading dot* (`•`) atau emoji dekoratif di dalam badge.

### 6.3 Efek Pantulan Cahaya (`Decor/GlossSheen`)
- Menggantikan siluet awan di dalam kartu kategori, paket, dan keping puzzle.
- Dua garis diagonal putih krem semi-transparan di dalam mask kartu; siap dianimasikan menyapu miring via CSS/GSAP.

---

## 7. Komponen UI & Aturan Ikon di Dalam Button

### 7.1 Komponen Reusable (`DS / 02 - Components`)
- **`Button` (Component Set):** `State=Primary`, `State=YellowIcon`, `State=Go`, `State=Done`, `State=Focused`.
- **`Pill / Player` & `Pill / Stars`:** Info pemain aktif (`Player 1` / nama opsional) dan penghitung bintang.
- **`Card/TaskItem` (Component Set):** `State=Default`, `State=Done`.
- **`Category/*`:** `Kognitif`, `Bahasa`, `Angka`, `Kreasi`, `Sosial` (dilengkapi `Decor/GlossSheen`).
- **`Feedback / Gentle Retry` & `Feedback / Toast`:** Dorongan lembut (*"Yuk coba lagi!"*) dan notifikasi reward.
- **`Player / Mini Audio Bar`:** Kontrol sebelumnya, putar/jeda, berikutnya, progress bar `#5CCB6A`.
- **`Floating/WhatsApp`:** Tombol aksi cepat kontak WhatsApp (`#14A873 → #35D399`, border `2.5px #FFFBE6`).

### 7.2 Aturan Ikon di Dalam Button (`DS / 07`)
- **Gaya Outline (Rounded) — Default Web & UI:** Gunakan untuk tombol sekunder, navigasi, panah arah, centang selesai, dan kontrol ringan.
  - Wajib `strokeCap="round"` dan `strokeJoin="round"` (tanpa ujung lancip `butt`/`miter`).
  - `fill="none"` pada garis; warna selalu mengikuti teks (`currentColor`).
- **Gaya Fill (Rounded Solid) — Aksen CTA & Aktif:** Gunakan untuk CTA utama anak (`Play`), state aktif/selected, reward bintang, hati, dan tombol bulat TV.
  - Sudut luar dibulatkan (kurva lembut, tanpa sudut `90°` tajam).
  - **Skala optik `−2px` (~88–90%)** dibanding outline agar bobot visual seimbang.
- **Warna Ikon:** Di atas tombol kuning `#FFD814` gunakan **`#8A4A00`**; di atas warna pekat/gradasi gunakan **`#FFFBE6`** (Krem).
- **Konsistensi:** Maksimal **1 ikon per tombol**. Jangan mencampur outline & fill dalam satu baris tombol sejenis (kecuali transisi *inactive → active*).

| Tier / Tinggi Button | Teks | Ukuran Outline / Fill | Stroke Width | Gap | Padding X | Contoh |
| --- | --- | --- | --- | --- | --- | --- |
| **Compact · 36–40px** | `13px` | `16px` / `14px` | `1.75px` | `6px` | `14–16px` | `Selesai`, `Mulai` |
| **Medium · 48–52px** | `15px` | `20px` / `18px` | `2.00px` | `8px` | `20–24px` | `Pesan Layanan`, `Putar Suara` |
| **Large TV · 64px+** | `18px` | `24px` / `22px` | `2.25px` | `10px` | `26–32px` | `Main Sekarang` |
| **Icon-Only · 64×64** | — | `28px` / `26px` | `2.50px` | — | Centered | `Play`, `Audio`, `Star` |

> **Kompensasi Optik:** Sisi tombol yang memiliki ikon dibuat `2–4px` lebih rapat (mis. `pl=22px, pr=18px` untuk ikon di kanan). Ikon **Play** di dalam tombol bulat digeser **`+2px` ke kanan** agar terlihat tepat di tengah secara optik.

---

## 8. Maskot & Panduan Aset

### 8.1 Maskot Utama (Maskot Pensil)
- Tersedia **54 file PNG transparan** di [`design/assets/mascot/`](./design/assets/mascot/):
  - **6 pose utama:** `pencil-01-welcome.png` s.d. `pencil-06-star.png`.
  - **48 pose terstruktur (8 kategori × 6 pose):**
    1. `01-sapaan/` (wave, shy-bow, welcome-arms, jump-wave, hand-ear-greet, gentle-wave)
    2. `02-emosi/` (laughing, surprised, curious, bashful, sad-tears, sleepy-yawn)
    3. `03-saat-main/` (thinking, point-left, point-right, idea-up, magnifying-glass, hourglass)
    4. `04-umpan-balik/` (celebrate-jump, double-thumbs-up, clapping, determined, scratch-head, happy-dance)
    5. `05-aktivitas-belajar/` (headphones, reading-book, singing-mic, painting-palette, counting-three, stacking-shapes)
    6. `06-hadiah/` (hugging-star, holding-trophy, gold-medal, gift-box, king-crown, ribbon-badge)
    7. `07-main-bareng/` (high-five, holding-hands, racing-duo, checkered-flag, whistle-referee, hugging-duo)
    8. `08-sistem/` (running-loading, disconnected-plug, holding-lock, holding-gear, calm-bow, holding-board)
- **Aturan Penggunaan:**
  - Di ruang terbuka (di luar sudut frame), jangan biarkan tubuh/lengan maskot terpotong padding secara tidak sengaja.
  - Di batas section (seperti `Mascot/RollingDoorPeek` pada transisi Hero→Manfaat), pose mengintip boleh menumpuk garis batas secara sengaja.
  - **Jangan** merender teks di dalam gambar hasil AI image generator; semua teks wajib native SVG/HTML/FigCraft.

### 8.2 Aset Pendukung & Format
- **Ikon UI:** Utamakan **SVG** (Lucide rounded + `DS / 03 - Kids Icons`).
- **Overlay Kabut Langit:** `DS / 08 - Sky Fog Assets` (RGBA PNG transparan: `FogTop` untuk Hero, `FogBot` untuk Footer).
- **Tekstur Kertas Catatan:** `paper-grain-overlay.png` (di-mask di atas lapisan teks catatan sobek).
- **Raster Optimasi:** Kompres gambar ke **WebP** / **PNG teroptimasi** agar cepat dimuat pada browser Smart TV berspesifikasi terbatas.
- **Audio & SFX:** Gunakan format **MP3** atau **OGG/WebM** dengan normalisasi volume seragam (tidak ada SFX yang jauh lebih keras dari panduan suara).

---

## 9. Motion Tokens (GSAP)

Semua animasi dibangun dengan **GSAP** dan wajib dibungkus **`gsap.matchMedia()`** untuk menghormati preferensi **`prefers-reduced-motion: reduce`**.

| Token | Durasi & Easing | Transformasi | Penggunaan |
| --- | --- | --- | --- |
| `float` | `6s ease-in-out infinite` | `y: -6px` | Maskot idle, elemen langit mengambang |
| `pop` | `0.55s back.out(1.7)` | `scale: 0 → 1` | Pill player, bintang, kartu muncul |
| `rise` | `0.65s power3.out` | `y: +30px → 0` | Panel utama & kartu Hero masuk |
| `bump` | `0.45s back.out(2)` | `scale: 1 → 1.18 → 1` | Skor bintang bertambah (`+10`) |
| `pulse` | `1.8s sine.inOut infinite` | ring glow lembut | Ajakan lembut pada CTA utama |
| `sheen` | `0.7s–1.1s power2.inOut` | diagonal sweep `x` | Kilau `Decor/GlossSheen` di kartu & puzzle |
| `sway` | `3.5–5s sine.inOut infinite` | `rotation` halus | Catatan sobek spiral bergoyang ditiup angin (`05 / Cara Kerja`) |
| `reduced` | `gsap.matchMedia()` | nonaktifkan loop gerak | Wajib untuk `prefers-reduced-motion: reduce` |

---

## 10. Copywriting & Integritas Konten

- **Gaya bahasa:** Hangat, ringkas, mudah dipahami guru/orang tua (Landing) dan sangat pendek/positif untuk anak TK (Game).
- **Feedback Salah:** *"Yuk coba lagi!"*, *"Hampir tepat, coba lihat lagi ya!"* (bukan *"Salah!"* atau *"Game Over"*).
- **Teks Hero Mobile vs Desktop:** Di Mobile, ringkas subheadline menjadi lebih pendek agar seimbang dengan heading 3 baris dan tidak mendorong CTA terlalu jauh ke bawah.
- **Placeholder Terbuka:**
  - Harga paket layanan wajib tertulis **`"Harga menyusul"`**.
  - Kontak Footer saat ini menggunakan **placeholder sementara** (`0812-3456-7890`, `@playtolearn.id`, `halo@playtolearn.id`, `Jl. Melati No. 12, Bandung`) — **wajib diganti** sebelum rilis publik.

---

## 11. Token CSS / Tailwind v4 (Siap Pakai untuk `packages/ui`)

```css
@theme {
  /* Base & Surfaces */
  --color-sun: #ffd100;
  --color-cream: #fffbe6;
  --color-cream-soft: #fffdf5;
  --color-cream-pill: #fff3b0;
  --color-panel-top: #ffe36b;
  --color-panel-mid: #ffd94a;
  --color-panel-bot: #ffedac;
  --color-task-top: #fff0a0;
  --color-task-bot: #fff9d6;
  --color-done: #e9fbf2;

  /* Sky & Castle */
  --color-sky-top: #1593dc;
  --color-sky-mid: #3db8fa;
  --color-sky-light: #7cd3ff;
  --color-castle-fg: #6ecbf8;
  --color-castle-bg: #9bddfd;

  /* Brand & Category Gradients */
  --color-cta: #ffd814;
  --color-cta-ink: #8a4a00;
  --color-orange-start: #f58700;
  --color-orange-end: #ffa91f;
  --color-blue-start: #1593dc;
  --color-blue-end: #3db8fa;
  --color-purple-start: #9438e8;
  --color-purple-end: #b266ff;
  --color-coral-start: #e85f34;
  --color-coral-end: #ff8a5c;
  --color-green-start: #14a873;
  --color-green-end: #35d399;

  /* Text, Feedback & Decor */
  --color-heading: #8a4a08;
  --color-ink: #4a2b04;
  --color-subtext: #7a521e;
  --color-muted: #8a5c24;
  --color-deep: #633600;
  --color-success: #5ccb6a;
  --color-retry-bg: #fff0e6;
  --color-focus: #7a3cff;
  --color-rope: #8a6a45;
  --color-rope-twist: #c9a977;

  /* Typography */
  --font-display: "Fredoka", system-ui, sans-serif;
  --font-accent: "Bubblegum Sans", system-ui, sans-serif;
  --font-body: "Comic Neue", system-ui, sans-serif;

  /* Radii */
  --radius-xs: 8px;
  --radius-sm: 12px;
  --radius-md: 16px;
  --radius-lg: 22px;
  --radius-xl: 30px;
  --radius-pill: 999px;

  /* Spacing */
  --spacing-1: 4px;
  --spacing-2: 8px;
  --spacing-3: 12px;
  --spacing-4: 16px;
  --spacing-6: 24px;
  --spacing-8: 32px;
  --spacing-12: 48px;
}
```

---

## 12. Status Sinkronisasi & Item Terbuka (TBD)

- **Sudah Sinkron (`v0.5`):**
  - `01 - Design System` (Variables `Color`/`Radius`/`Spacing`, 9 Text Styles, `DS / 01`–`DS / 08`, seluruh `#FFFFFF` → `#FFFBE6`).
  - `02 - Home & Menu` (ikon tombol & migrasi `#FFFBE6`).
  - `03 - Landing Page` (Desktop `1440px`, Tablet `1024px`, Mobile `390px`: langit biru Hero + kabut, `HeroHeading` orange sticker, `05 / Cara Kerja` catatan sobek spiral solid, `Castle/Top` 2-tone biru, `Floating/WhatsApp`, tanpa `09 / Kontak`).
- **Perlu Disinkronkan Berikutnya:**
  - `04 - Prototype` di FigCraft (masih snapshot lama sebelum revisi langit biru, `Fredoka Bold`, catatan sobek, kastil 2-tone, dan penghapusan `09 / Kontak`).
  - `.agents/design-context.md` (masih memuat placeholder *TBD* lama) & duplikat lama `design/DESIGN.md`.
  - Isi ulang 2 klaim faktual minimal (`5` Fokus Pembelajaran & `16:9` Smart TV & Tablet) di `HeroHighlights` Desktop/Tablet bila ingin ditampilkan kembali.
- **Masih TBD Sebelum Rilis Publik:**
  - Nama merek & domain final.
  - Kontak resmi Footer & nomor WhatsApp produksi.
  - Desain Layer 3 (Halaman Admin) dan layar mini-game lengkap per kategori.
  - Standar final dBFS volume audio & daftar lengkap aset SFX/musik latar.
