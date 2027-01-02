# Design & UX Guidelines — Play to Learn

> **Single Source of Truth** desain UI/UX untuk seluruh ekosistem **Play to Learn** (Landing Page, Web Utama Game Interaktif, dan Halaman Admin). Dokumen ini disinkronkan penuh dengan halaman **`01 - Design System` (`v1.0`)** pada file FigCraft utama [`design/play-to-learn.figcraft`](./design/play-to-learn.figcraft).

| Metadata | Keterangan |
| --- | --- |
| **Produk** | Play to Learn _(nama merek sementara)_ |
| **Versi Dokumen** | `v1.0` — Locked Spec |
| **Tanggal Pembaruan** | 2 Januari 2027 |
| **Workspace Desain** | [`design/play-to-learn.figcraft`](./design/play-to-learn.figcraft) (`01 - Design System` + `02 - All Screens`) |
| **Dokumen Terkait** | [`PRD.md`](./PRD.md), [`AGENTS.md`](./AGENTS.md), [`CONTRIBUTING.md`](./CONTRIBUTING.md), [`docs/asset-brief.md`](./docs/asset-brief.md), [`docs/game-catalog.md`](./docs/game-catalog.md) |
| **Stack Frontend Target** | Vue 3 + TypeScript + Vite + Tailwind CSS v4 + GSAP |

---

## 1. Prinsip Desain & Aksesibilitas Anak TK

1. **Ramah Anak TK (Soft 2.5D Playful, Bukan Neo-Brutalism):** Sudut membulat lembut, warna hangat cerah, **shadow lembut berblur** (dilarang *hard slab shadow* `blur: 0`), bebas teks instruksi panjang, dan terbaca jelas dari jarak jauh di Smart TV kelas.
2. **Audio-First:** Setiap instruksi penting dan umpan balik dilengkapi tombol/ikon suara agar anak usia ~4–6 tahun yang belum lancar membaca dapat bermain mandiri.
3. **Tanpa Hukuman Keras:** Tidak ada layar `"Game Over"` atau merah peringatan keras. State belum tepat menggunakan dorongan lembut **`Gentle Retry`** (*"Yuk coba lagi!"*).
4. **Target Sentuh / Klik Besar:**
   - Smart TV / Tablet: minimal **`64 × 64 px`** dengan jarak lega.
   - Mobile: minimal **`48 × 48 px`** (tombol aksi utama / FAB **`58–64 px`**).
5. **Tanpa Ketergantungan `:hover`:** Seluruh state aktif, fokus, dan interaktif harus jelas tanpa cursor mouse.
6. **Fokus Remote / D-pad Smart TV:** Outline fokus tegas **`#7A3CFF`** (`color/focus/ring`) di luar tombol — tanpa mengubah ketebalan border `2px`.
7. **Autoplay Audio Browser:** Sediakan aksi klik eksplisit untuk membuka kunci audio browser dan tombol **Mute / Unmute** yang selalu mudah dijangkau.
8. **Kejujuran Konten & Anti-Slop:**
   - Dilarang mengarang testimoni, jumlah pengguna, jumlah mini-game (mis. `"200+"`), atau harga fiktif — gunakan **`"Harga menyusul"`**.
   - **Tanpa *leading dot* (`•`)** atau emoji dekoratif di dalam badge.
   - **Dilarang memakai `#FFFFFF` murni** — selalu gunakan **Krem `#FFFBE6`**.
   - **Dilarang memakai *fill* putih/pastel hasil opacity `< 1`** di atas warna lain — gunakan warna **solid murni** dari token.

---

## 2. Arsitektur 3 Layer & Struktur File FigCraft

File tunggal [`design/play-to-learn.figcraft`](./design/play-to-learn.figcraft) tersusun rapi dalam **10 halaman terpisah** (1 Design System + 8 halaman modul + 1 arsip prototype):

1. **`01 - Design System`** — `DS / 01` (Foundations), `DS / 02` (Components & States v1.0, 13 seksi), `DS / 04` (Pattern Tile v2), `DS / 06` (Landing Patterns), `DS / 08` (Sky Fog Assets), **`DS / 09` (Global Asset Library — 248 aset lengkap Lembar 1–15 + 5 latar)**.
2. **`02 - Landing Page`** — Desktop `1440`, Tablet `1024`, Mobile `390`.
3. **`03 - Web Game Entry`** — Splash (fog sky + wordmark Footer), Gagal Memuat, Login Akun Sekolah (Default/Error/Loading/Mobile).
4. **`04 - Home & Menu`** — Beranda v0.5 & Modal Siapa Bermain (`MainPanel` frosted glass `#FFFBE6` `0.58` + `blur 18px`, margin `T/B 44 · L/R 48`, pad dalam `T/B 30 · L/R 38/34`).
5. **`05 - Kategori & Level`** — Kategori 5 Domain, Daftar Permainan (meadow + frosted panel), Peta Pilih Level gaya Duolingo (meadow + frosted panel, 5 level di viewport Mobile).
6. **`06 - Mini Games`** — 5 contoh kategori + 3 state (Benar, Belum Tepat, Overlay Jeda).
7. **`07 - Hasil & Hadiah`** — Hasil, Leaderboard + Kosong, Koleksi Stiker, Rak Piala.
8. **`08 - Pengaturan & Audio`** — Pengaturan (slider `−/+`), Konfirmasi Keluar, Mini Player Audio.
9. **`09 - Admin Panel`** — 100% solid 3 warna (`#FFFBE6`, `#4A2B04`, `#FFD814` + `#E85F34` `Hapus`).
10. **`99 - Prototype Archive`** — Snapshot `Proto /` lama.

| Layer | Aplikasi / Audiens | Viewport Desain | Gaya Warna |
| --- | --- | --- | --- |
| **Layer 1 — Landing Page** | Publik (sekolah/TK & orang tua) | Desktop `1440px`, Tablet `1024px`, Mobile `390px` | 80% Solid / 20% Gradasi (`#FFD100` + langit biru) |
| **Layer 2 — Web Utama Game** | Anak TK (~4–6 th) di akun sekolah | Smart TV `1920×1080` (`1280×720`), Tablet `1280×800`, Mobile `390×844` | 80% Solid / 20% Gradasi (`#FFD100` + `#FFFBE6`) |
| **Layer 3 — Halaman Admin** | Pengelola internal | Desktop `1440px`, Mobile `390px` | **100% Solid · 3 warna saja** (`#FFFBE6`, `#4A2B04`, `#FFD814`) + `#E85F34` hanya tombol `Hapus` |

---

## 3. Sistem Warna, Rasio 80/20 & Kunci Token

### 3.1 Aturan Emas Warna (LOCKED)
- **Satu Coklat Tunggal (`#4A2B04`):** Seluruh variasi coklat lama (`#8A4A08`, `#8A4A00`, `#7A521E`, `#633600`, `#8A5C24`, `#6B3D06`, dsb.) **telah dihapus dan disatukan ke `#4A2B04`** untuk teks, outline ilustrasi, dan border gelap.
- **Hanya 2 Warna Border Resmi:** **`#4A2B04`** (di atas permukaan terang/kuning/krem) dan **`#FFFBE6`** (di atas warna pekat). **Dilarang memakai border oranye `#F58700`** atau border warna-warni acak.
- **Solid-Only UI:** Semua tombol, card, badge, input, tile, modal, dan bubble chat memakai **warna solid murni**. Alpha/transparan hanya diizinkan pada: **Pattern BG, Fog, Paper Grain, Gloss Sheen, Ground Shadow, dan Scrim modal**.
- **Rasio 80% Solid / 20% Gradasi (Landing & Game):**
  - **20% Gradasi** *(area besar `≥ 180–200px`)*: Latar langit Hero/Footer/Splash, kartu utama Beranda, 5 kartu besar kategori belajar. Gradasi hanya *2-stop* sewarna (`135°–160°`).
  - **80% Solid**: Kanvas utama `#FFD100`, seluruh tombol, badge, pill, input, toggle, toast, modal, bubble chat, kartu soal & pilihan jawaban, catatan sobek spiral.
  - **Jangan tumpuk gradasi di atas gradasi.** Elemen di atas kartu gradasi wajib solid.
- **Admin Panel — 100% Solid, 3 Warna Saja:** Background/surface `#FFFBE6`, border & teks `#4A2B04`, tombol utama/nav aktif/header tabel `#FFD814`. Pengecualian makna kuat (mis. tombol **`Hapus`**): **`#E85F34`**.

### 3.2 Warna Dasar & Semantik

| Peran | Hex | Penggunaan |
| --- | --- | --- |
| **Sun Yellow (Bg Utama)** | `#FFD100` | Kanvas utama Game & section `03–08` Landing |
| **CTA Yellow** | `#FFD814` | Tombol aksi utama, nav aktif Admin, node level terbuka |
| **Cream (Pengganti `#FFFFFF`)** | `#FFFBE6` | Surface kartu, bubble chat, teks di atas warna pekat, border terang |
| **Cream Soft** | `#FFFDF5` | Surface dalam dokumentasi / kartu alternatif |
| **Neutral Cream Disabled** | `#EFEAD8` | Fill tombol disabled, track progress, state terkunci |
| **Coklat Tunggal** | `#4A2B04` | **Satu-satunya coklat resmi**: teks, outline ilustrasi, border gelap |
| **Success Green (Progress)** | `#5CCB6A` | Progress bar audio & umpan balik positif ringan |
| **TV Focus Ring** | `#7A3CFF` | Ring fokus remote Smart TV (di luar border `2px`) |
| **Warm Stone** | `#C9BDA7` | Elemen netral terkunci *(bukan abu dingin `#9CA3AF`)* |
| **Sky Top → Mid → Light** | `#1593DC → #3DB8FA → #7CD3FF` | Latar langit siang Hero, Splash & Footer |
| **Castle FG / BG** | `#6ECBF8` / `#9BDDFD` | Siluet benteng 2-tone atas Footer |

### 3.3 Palet 5 Domain Perkembangan (*2-Stop Gradasi* untuk Kartu Besar / *Solid* untuk Badge)

| Domain | Warna Solid / Awal → Akhir | Peran |
| --- | --- | --- |
| **Cognitive Development** | `#14A873 → #35D399` | Hijau — berpikir, pola, memori, pemecahan masalah |
| **Language & Literacy** | `#9438E8 → #B266FF` | Ungu — huruf, bunyi, kata, cerita |
| **Numeracy** | `#E85F34 → #FF8A5C` | Koral — angka, berhitung, perbandingan |
| **Creativity & Imagination** | `#F58700 → #FFA91F` | Oranye — warna, menggambar, musik, kreasi bebas |
| **Social & Emotional** | `#1593DC → #3DB8FA` | Biru — empati, emosi, berbagi, sopan santun |

> **Catatan Sobek Spiral (`05 / Cara Kerja`):** Solid murni `#E85F34` (curl `#7A250C`), `#1593DC` (curl `#094368`), `#14A873` (curl `#095238`) · Tali rami `#8A6A45` (twist `#C9A977`).

---

## 4. Tipografi (Disatukan untuk Seluruh 3 Layer)

Seluruh ekosistem (termasuk **Admin Panel**) kini memakai **2 font Google Fonts yang sama** (`missingFonts: 0`) — `Bubblegum Sans`, `Comic Neue`, dan `Inter` **tidak lagi dipakai**:

1. **`Fredoka` (Bold)** — **Display & SEMUA Button** *(Heading, Section Heading, Wordmark, tombol Web Game, Landing, maupun Admin, badge, judul kartu, label angka KPI)*.
2. **`Nunito` (Regular / SemiBold / Bold)** — **Body & Data** *(deskripsi, paragraf, teks input, isi tabel Admin, metadata, caption)*.

| Peran | Font & Weight | Desktop / TV | Tablet | Mobile |
| --- | --- | --- | --- | --- |
| **Display Hero Arched** | `Fredoka Bold` | `92px` | `74px` | `44px` |
| **Section Heading / TV** | `Fredoka Bold` | `46–48px` | `40px` | `30px` |
| **Heading Kartu / Modal** | `Fredoka Bold` | `20–32px` | `20–26px` | `18–22px` |
| **Button (SEMUA tombol)** | `Fredoka Bold` | `15–18px` | `14–16px` | `14–15px` |
| **Badge / Pill (tanpa dot)** | `Fredoka Bold` | `11–13px` | `11–12px` | `10.5–11px` |
| **Body / Task / Table** | `Nunito Reg/SemiBold` | `14–16px` | `14–15px` | `13–14px` |
| **Caption / Helper** | `Nunito SemiBold` | `12–13px` | `12px` | `11–12px` |

### Spesifikasi Khusus `HeroHeading` & Footer `Wordmark`
- Sapuan gradasi horizontal oranye kontinu **`#F58700 → #FFA91F`** melintasi satu kalimat utuh (bukan per huruf).
- *Die-cut sticker outline* **`#FFFBE6`** (`strokeAlign="outside"`, `strokeJoin="round"`) + penutup lubang dalam huruf (`B`, `b`, `a`, `e`, `C`, `p`, `o`).

---

## 5. Border, Ketebalan Ikon, Elevasi & Interactive States

### 5.1 Ketebalan Seragam `2px` (LOCKED)
- **Semua border tombol, input, toggle, card berborder (Admin), dan stroke ikon di dalam tombol dikunci pada `2 px`** (`strokeCap="round"`, `strokeJoin="round"`).
- **Definisi Button:** *Segala elemen yang dapat diklik (teks, teks+ikon, icon-only, pill CTA, nav circle, toggle, audio) = Button.* Semua wajib memiliki border **`2 px`** (`#4A2B04` atau `#FFFBE6`) dan font **`Fredoka Bold`**.
- **Bubble Chat & Badge Solid:** **Borderless** (kecuali badge solid krem/terang bila perlu kontras di atas krem).
- **Container wrapper besar (section panel di DS):** Tanpa border kotak gelap agar tampilan tetap lembut dan lapang.

### 5.2 Elevasi Lembut (Tanpa Neo-Brutalism) & State Berbasis Posisi
**Dilarang** memakai *hard slab drop shadow* (`radius: 0`). Perubahan state dilakukan dengan **menggeser posisi (`y`) + intensitas soft shadow**, sedangkan **ketebalan border tetap `2 px`**:

| State | Pergeseran Posisi | Shadow Hangat Lembut | Catatan |
| --- | --- | --- | --- |
| **Default** | `y: 0` | `0 4px 12px rgba(74, 43, 4, 0.11)` | Border `2px` |
| **Hover** | `y: -3px` *(kartu `-4px`)* | `0 8px 18px rgba(74, 43, 4, 0.15)` | Border tetap `2px` |
| **Pressed / Active** | `y: +3px` | `0 2px 4px rgba(74, 43, 4, 0.10)` | Border tetap `2px` |
| **Focus TV** | `y: 0` | Ring luar `0 0 0 4px #7A3CFF` | Border tetap `2px` |
| **Disabled** | `y: 0` | Tanpa shadow | Fill solid `#EFEAD8`, teks `#B8AB92` |

### 5.3 Radius & Spacing

| Token Radius | Nilai | Token Spacing | Nilai |
| --- | --- | --- | --- |
| `radius/xs` | `8px` | `space/1` | `4px` |
| `radius/sm` | `12px` | `space/2` | `8px` |
| `radius/md` | `16px` | `space/3` | `12px` |
| `radius/lg` | `22px` | `space/4` | `16px` |
| `radius/xl` | `28–30px` | `space/6` | `24px` |
| `radius/pill` | `999px` | `space/8` | `32px` |

---

## 6. Pola Latar, Speech Bubble & Maskot Interaktif

### 6.1 Pattern Tile v2 (`DS / 04`)
- File master: [`design/assets/pattern-tile-v2.png`](./design/assets/pattern-tile-v2.png) *(transparan `#FFFBE6` opacity `0.28`)* & `pattern-tile-v2-yellow.png` *(preview `#FFD100`)*.
- Ukuran `480 × 480 px`, *seamless* 4 sisi dengan sebaran **acak organik (*toroidal Poisson-disc*)** berisi **16 siluet aset baru** (`buku`, `bintang`, `pesawat`, `apel`, `palet`, `pelangi`, `kupu-kupu`, `kucing`, `donat`, `balon`, `matahari`, `ikan`, `hati`, `bulan`, `awan`, `pohon`) + 18 titik aksen kecil. Menggantikan pattern lama berbasis ikon Vecteezy.

### 6.2 Speech Bubble Solid Krem & Maskot Kiri Kanvas
- **Speech Bubble:** **100% solid `#FFFBE6` dengan border coklat `#4A2B04` `2px` (`round`)**, 1 path SVG utuh dengan **ekor melengkung halus ke bawah** mengarah tepat ke kepala maskot. Pembeda state cukup melalui **ikon/dot bulat kecil** — bukan mewarnai seluruh bubble.
- **Maskot Pendamping (kiri kanvas Mini-Game):**
  - Berada di **layer paling atas** (boleh sedikit menimpa tepi kiri kanvas agar hidup).
  - **Di-mirror horizontal** bila pose aslinya menghadap menjauhi kanvas (semua menghadap ke dalam kanvas).
  - Ukuran optik seragam (`~354–376 × 356 px` pada `1920×1080`).
  - **6 State Transisi Interaktif** (GSAP `≤ 400ms`):
    1. `Idle / Siap` (`01-sapaan/03-welcome-arms`) — *float ±4px*
    2. `Audio Aktif` (`05-aktivitas-belajar/01-headphones`) — *bounce 1.04*
    3. `Hint / Menunjuk` (`03-saat-main/03-point-right`) — *slide +12px*
    4. `Jawaban Benar` (`04-umpan-balik/01-celebrate-jump`) — *spring jump -24px*
    5. `Belum Tepat` (`04-umpan-balik/04-determined`) — *tilt ±6° lembut*
    6. `Jeda / Istirahat` (`02-emosi/06-sleepy-yawn`, *flipped*) — *scale 0.96*

---

## 7. Daftar 13 Seksi Komponen (`DS / 02 - Components & States v1.0`)

1. **Button Variants** *(Primary, Secondary, Accent, Outline terang/gelap, Icon-Only `64×64`, Toggle On/Off)*
2. **Interactive States** *(Button 5 state & Card 4 state berbasis posisi)*
3. **Badge Variants** *(10 varian solid tanpa dot)*
4. **Speech Bubble & 6 State Maskot Kiri Kanvas**
5. **DO vs DON'T** *(visual perbandingan seragam `2px` vs campur/oranye/transparan)*
6. **Mini Player Audio** *(Prev, Play/Pause, Next, Progress, Mute)*
7. **Input & Form Controls** *(Default, Focus, Error, Loading solid, Password, Search, Select, Slider `+ / −` ramah TV)*
8. **Feedback, Progress & System States** *(3 Toast solid, Loading Bar, Question Dots, Skeleton, Empty, Error/Retry)*
9. **Dialog / Modal Frame**
10. **Game Core Tiles** *(Choice Card 4 state, Drop Slot, Letter Tile, Level Map Node 3 status)*
11. **Admin Core (3 Warna)** *(Sidebar, 4 KPI Card, Status Badge, Tabel + Aksi `Detail / Aktifkan / Hapus`)*
12. **Core Tambahan** *(Loading Btn, Destructive, Link, FAB WA, Segmented Tab, Tooltip, Offline Banner, Textarea, Radio Card, Color Picker, FAQ Accordion)*
13. **Web Game Spesifik & Admin Tambahan** *(Player Pill, Star Counter, Daily Task, Game List, Sorting Basket, Memory Card, Xylophone `Do–Si`, Leaderboard Row, Sticker Slot, Trophy Card, Settings Row, School Account, Admin Top Bar, Search/Filter/Pagination, Customer Mobile Card, Detail Key-Value & Timeline)*

---

## 8. Global Asset Library (`DS / 09` & `design/assets/`)

Seluruh **248 aset normalisasi** (`512×512 PNG RGBA`, *safe zone* 80%, `#FFFFFF → #FFFBE6`, outline `#4A2B04`) + mirror WebP di `design/assets-web/`:
- **Maskot Utama (54 PNG)** di `design/assets/mascot-normalized/` (baseline kaki `y = 450 px`).
- **Objek Mini-Game (160 PNG)** di `design/assets/objects/` (`cognitive 28`, `language 32`, `numeracy 23`, `creativity 27`, `social 23`, `produce 9`, `food 9`, `world 9`).
- **Stiker (14), Piala (9, baseline `y = 460 px`), Reward/Terkunci (3), Lembar Mewarnai (3 PNG raster menunggu trace SVG berlapis), Latar Adegan (5 PNG: 4 scene 16:9 `1920×1080` + `bg-meadow-bottom.png`).**

Rincian checklist & antrean Gelombang berikutnya (Lembar 12–15, SVG mewarnai, latar 16:9, audio) ada di [`docs/asset-brief.md`](./docs/asset-brief.md). Pemetaan 75 mini-game MVP ada di [`docs/game-catalog.md`](./docs/game-catalog.md).

---

## 9. Motion Tokens (GSAP)

Semua animasi wajib dibungkus **`gsap.matchMedia()`** untuk menghormati **`prefers-reduced-motion: reduce`**:

| Token | Durasi & Easing | Transformasi | Penggunaan |
| --- | --- | --- | --- |
| `float` | `2.4–6s ease-in-out infinite` | `y: -4px..-6px` | Maskot idle, elemen langit |
| `pop` | `0.55s back.out(1.7)` | `scale: 0 → 1` | Pill, bintang, kartu muncul |
| `rise` | `0.65s power3.out` | `y: +30px → 0` | Panel & kartu Hero masuk |
| `bump` | `0.45s back.out(2)` | `scale: 1 → 1.18 → 1` | Skor bintang bertambah |
| `jump` | `0.32s back.out(2)` | `y: -24px → 0` | Maskot saat jawaban benar |
| `wobble` | `0.30s ease-in-out` | `rotation: ±6°` | Maskot & kartu *Gentle Retry* |
| `sheen` | `0.7–1.1s power2.inOut` | diagonal sweep `x` | Kilau `Decor/GlossSheen` |
| `sway` | `3.5–5s sine.inOut infinite` | `rotation` halus | Catatan sobek spiral (`05 / Cara Kerja`) |

---

## 10. Token CSS / Tailwind v4 (Siap Pakai untuk `packages/ui`)

```css
@theme {
  /* Core Surfaces & Single Brown */
  --color-sun: #ffd100;
  --color-cta: #ffd814;
  --color-cream: #fffbe6;
  --color-cream-soft: #fffdf5;
  --color-cream-disabled: #efead8;
  --color-brown: #4a2b04;
  --color-stone: #c9bda7;
  --color-focus: #7a3cff;
  --color-success-bar: #5ccb6a;

  /* Sky & Castle */
  --color-sky-top: #1593dc;
  --color-sky-mid: #3db8fa;
  --color-sky-light: #7cd3ff;
  --color-castle-fg: #6ecbf8;
  --color-castle-bg: #9bddfd;

  /* 5 Domain Palette */
  --color-cat-cognitive: #14a873;
  --color-cat-cognitive-light: #35d399;
  --color-cat-literacy: #9438e8;
  --color-cat-literacy-light: #b266ff;
  --color-cat-numeracy: #e85f34;
  --color-cat-numeracy-light: #ff8a5c;
  --color-cat-creativity: #f58700;
  --color-cat-creativity-light: #ffa91f;
  --color-cat-social: #1593dc;
  --color-cat-social-light: #3db8fa;

  /* Decor */
  --color-rope: #8a6a45;
  --color-rope-twist: #c9a977;

  /* Unified Typography (ALL 3 Layers incl. Admin) */
  --font-display: "Fredoka", system-ui, sans-serif;
  --font-body: "Nunito", system-ui, sans-serif;

  /* Border & Soft Shadows */
  --border-width: 2px;
  --shadow-default: 0 4px 12px rgb(74 43 4 / 0.11);
  --shadow-hover: 0 8px 18px rgb(74 43 4 / 0.15);
  --shadow-pressed: 0 2px 4px rgb(74 43 4 / 0.10);
  --shadow-focus: 0 0 0 4px #7a3cff;

  /* Radii */
  --radius-xs: 8px;
  --radius-sm: 12px;
  --radius-md: 16px;
  --radius-lg: 22px;
  --radius-xl: 30px;
  --radius-pill: 999px;
}
```

---

## 11. Status Sinkronisasi & Langkah Berikutnya

- **Sudah Sinkron (`v1.0`):**
  - `01 - Design System` di FigCraft (tersimpan di `design/play-to-learn.figcraft`).
  - `DESIGN.md` (`v1.0`) — **file ini**.
  - `docs/asset-brief.md` (`v1.1`) & `docs/game-catalog.md` (`v1.0`) — sudah ter-merge di `main`.
- **Perlu Diselaraskan Berikutnya di `02 - All Screens` (satu per satu):**
  - Terapkan **Pattern Tile v2** acak organik ke latar kuning game & landing.
  - Terapkan **Admin Panel 3 warna** (`#FFFBE6`, `#4A2B04`, `#FFD814`) + font `Fredoka` + `Nunito`.
  - Pastikan semua tombol Smart TV **`≥ 64 × 64 px`** & shadow lembut non-brutalist.
  - Putuskan nasib `Prototype (Snapshot Lama)` & mismatch teks *"Pensil Biru"* di `MiniGame / 5. Social & Emotional`.
  - Hapus duplikat lama `design/DESIGN.md` & selaraskan `.agents/design-context.md`.
- **Masih TBD Sebelum Rilis Publik:** nama merek & domain final, harga paket, format login akun sekolah, kontak produksi Footer/WhatsApp, serta sisa aset non-sheet & Lembar 12–15.
