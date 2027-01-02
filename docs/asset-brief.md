# Daftar Aset, Brief Style & Palet Warna — Play to Learn

> Dokumen panduan produksi aset visual agar seluruh **maskot, objek mini-game, stiker, piala, ikon, dan latar** tampil satu bahasa visual (*consistent shape, stroke, palette & canvas*) di FigCraft maupun aplikasi web (Smart TV, Tablet, Mobile).
>
> Diselaraskan dengan [`DESIGN.md`](../DESIGN.md) (`v0.5`), [`PRD.md`](../PRD.md), dan hasil audit [`design/play-to-learn.figcraft`](../design/play-to-learn.figcraft).

| Metadata | Keterangan |
| --- | --- |
| **Versi Dokumen** | `v1.2` *(Update Gelombang 3 Selesai — Lembar 1–15 + 5 Latar Adegan)* |
| **Tanggal** | 2 Januari 2027 |
| **Target Pemakai** | Pemilik proyek, ilustrator / desainer grafis, atau alur *AI image generation* (tanpa teks) |
| **Aturan Emas** | Tidak ada teks di dalam gambar · Tidak pakai putih murni `#FFFFFF` (selalu Krem `#FFFBE6`) · Wajib kanvas persegi bersafe-zone tetap |

---

## 1. Brief Gaya Visual (*Art Direction Lock*)

Semua aset **non-UI** (maskot, objek game, stiker, piala, ilustrasi cerita) wajib mengikuti aturan bentuk di bawah ini agar menyatu dengan **54 pose maskot pensil** yang sudah ada:

- **Gaya Ilustrasi:** *Cute 2.5D flat-cartoon* ramah anak TK (usia ~4–6 tahun) — bentuk gemuk, membulat, proporsi *chibi* sederhana, ekspresif, bebas detail rumit/tekstur foto realistis.
- **Warna Outline Tunggal:** **`#4A2B04`** (coklat tua hangat). **Hindari** hitam murni `#000000` atau outline warna-warni acak.
- **Ketebalan Outline Proporsional (`~1.6–2%` dari lebar kanvas):**
  - Kanvas `1024 × 1024 px` → outline **`16 – 20 px`**
  - Kanvas `512 × 512 px` → outline **`8 – 10 px`**
  - SVG `viewBox="0 0 256 256"` → outline **`4 – 5 px`**
  - SVG Mewarnai `viewBox="0 0 1200 900"` → outline **`8 px`**
- **Sudut & Ujung Garis:** Selalu **`round`** (`stroke-linecap: round`, `stroke-linejoin: round`). Hindari sudut lancip `90°` tajam.
- **Pencahayaan & Shading:**
  - Sumber cahaya tunggal dari **kiri atas**.
  - Maksimal **1 layer cel-shading** lembut (versi warna dasar lebih gelap ~15–20%).
  - Maksimal **1 titik/lengkungan highlight** berwarna krem **`#FFFBE6`** (opacity `55–80%`).
- **Background File:** **Transparan penuh (RGBA)** tanpa bayangan lantai keras di dalam gambar (bayangan oval lantai dibuat native di FigCraft/CSS).
- **Larangan Wajib:**
  - Jangan menggambar **teks, huruf, angka dekoratif, watermark, atau label** di dalam aset raster (semua teks wajib native di FigCraft/HTML).
  - Jangan menggunakan putih murni **`#FFFFFF`** untuk highlight, mata, atau *die-cut border* — selalu gunakan **Krem `#FFFBE6`**.
  - Jangan memakai warna gelap menakutkan / merah peringatan keras untuk objek salah/terkunci.

---

## 2. Brief Palet Warna Resmi

### 2.1 Warna Inti & Struktur (Wajib untuk Semua Aset)

| Peran | Nama | Hex | Aturan Pakai |
| --- | --- | --- | --- |
| **Outline Karakter & Objek** | Coklat Utama | `#4A2B04` | Garis tepi luar semua ilustrasi, objek game, stiker, piala, mewarnai |
| **Detail / Bayangan Hangat** | Coklat Heading | `#8A4A08` | Garis dalam ringan, gagang kayu, teks gelap |
| **Highlight & Die-Cut Border** | Krem Hangat | `#FFFBE6` | Pengganti putih murni `#FFFFFF`, kilau mata, outline stiker, dasar kertas |
| **Surface Lembut** | Krem Lembut | `#FFFDF5` | Isian netral terang (awan, kertas, dinding rumah) |
| **Latar Langit Kuning** | Sun Yellow | `#FFD100` | Kanvas utama aplikasi game (hindari warna objek yang terlalu menyatu tanpa outline tebal!) |
| **Aksen Emas / Bintang** | CTA Yellow | `#FFD814` | Bintang, medali, mahkota, koin, bagian tubuh maskot pensil |
| **Langit Biru Siang** | Sky Mid | `#3DB8FA` | Latar langit Hero / elemen air & udara |
| **Hijau Positif / Daun** | Success Green | `#5CCB6A` | Daun buah, rumput, umpan balik positif |
| **Kunci / Terkunci (Lembut)** | Warm Stone | `#C9BDA7` | Elemen netral / gembok terkunci *(bukan abu dingin `#9CA3AF`)* |

### 2.2 Palet 5 Domain Perkembangan (Gradasi & Warna Objek)

Gunakan pasangan warna ini saat mewarnai objek, stiker, atau piala agar selaras dengan kategori di aplikasi:

| Kategori | Warna Dasar → Terang | Contoh Penggunaan di Objek |
| --- | --- | --- |
| **Cognitive Development** *(Hijau)* | `#14A873` → `#35D399` | Bentuk bintang/balok hijau, kaca pembesar, puzzle |
| **Language & Literacy** *(Ungu)* | `#9438E8` → `#B266FF` | Buku, pensil cerita, awan kata, gelembung suara |
| **Numeracy** *(Koral)* | `#E85F34` → `#FF8A5C` | Apel merah-koral, stroberi, balon hitung, dadu |
| **Creativity & Imagination** *(Oranye)* | `#F58700` → `#FFA91F` | Kuas, palet cat, atap rumah, segitiga oranye, piala |
| **Social & Emotional** *(Biru)* | `#1593DC` → `#3DB8FA` | Lingkaran biru, karakter teman Pensil Biru, hati lembut, payung |

> **Kontras Penting di Atas Latar Kuning `#FFD100`:** Jika sebuah objek berwarna kuning (`#FFD814`), **wajib** diberi outline coklat `#4A2B04` yang jelas (dan *die-cut border* `#FFFBE6` untuk stiker) agar siluetnya langsung terbaca dari jarak jauh di Smart TV.

---

## 3. Spesifikasi Teknis Kanvas & Export

| Jenis Aset | Kanvas Master | Safe Zone & Baseline | Export Produksi (Web / TV) | Format |
| --- | --- | --- | --- | --- |
| **Maskot Pensil & Teman** | `1024 × 1024 px` | Isi maks **80%** (`820×820`), margin `102 px`, **baseline kaki di `y = 900 px`** | `512 × 512 px` *(tampil `200–360 px`)* | PNG transparan → WebP |
| **Objek Mini-Game** | `512 × 512 px` *(atau SVG `256×256`)* | Isi maks **80%**, **center optik** di tengah kanvas | `512 × 512 px` *(tampil `120–240 px`)* / SVG | SVG *(utamakan)* / WebP |
| **Stiker Koleksi** | `512 × 512 px` | Isi **74%** + **die-cut border `#FFFBE6` tebal `14 px`** seragam | `384–512 px` persegi *(tampil `160–200 px`)* | PNG / WebP transparan |
| **Piala, Medali & Hadiah** | `512 × 512 px` | Isi **78%**, **baseline bawah di `y = 460 px`** agar rata di rak | `384–512 px` persegi *(tampil `160–180 px`)* | PNG / WebP transparan |
| **Ilustrasi Mewarnai** | `1200 × 900 px` *(4:3)* | Tiap bidang tertutup & punya `id` terpisah | `SVG` native (`viewBox="0 0 1200 900"`) | SVG |
| **Ikon UI (Game & Admin)** | `24 × 24` *(grid tunggal)* | **1 aturan padding saja:** padding `2 px`, area isi `20×20`, `round cap/join` | Ukuran baku: **`16 / 20 / 24 / 28 / 32 px`** | SVG |
| **Pattern Tile Seamless** | `480 × 480 px` | Sambung mulus 4 sisi (*tileable*), warna `#FFFBE6` opacity `0.23` | `SVG` atau `960 × 960 px` WebP `@2x` | SVG / WebP |
| **Fog Overlay / Grain** | `1920 × 480 px` / `512 × 512 px` | RGBA transparan tanpa garis potong keras | Lossless WebP / PNG terkompresi | WebP / PNG |

**Konvensi Nama File:** huruf kecil, pisah dengan `-` (`kebab-case`), tanpa spasi/simbol.
Contoh: `obj-buah-apel.svg`, `sticker-sapa-ceria.png`, `trophy-langkah-pertama.png`, `color-rumah-impian.svg`.

---

## 4. Daftar Lengkap Aset yang Harus Disiapkan

### A. Maskot Utama — **Sudah Ada & Sudah Dinormalisasi!**
- [x] Normalisasi **54 PNG** di `design/assets/mascot/` (6 pose root + 48 pose dalam `01-sapaan` s.d. `08-sistem`) ke `design/assets/mascot-normalized/` (`512×512` PNG RGBA, *safe zone* 80%, baseline kaki tetap `y = 450 px`, `#FFFFFF → #FFFBE6`) + mirror WebP. *(File asli di `mascot/` tidak diubah.)*
- [ ] *(Opsional Fase Berikutnya)* **Karakter Teman — Pensil Biru** (4 pose dari `input_file_28.png`: senyum, sedih, melambai, high-five) — belum dinormalisasi karena mengikuti aturan maskot tidak disentuh.

> **Status FigCraft:** Seluruh **248 aset normalisasi** (54 maskot, 160 objek, 14 stiker, 9 piala, 3 reward, 3 lembar mewarnai, 5 latar adegan 16:9 & meadow) kini tersusun rapi di **`DS / 09 - Global Asset Library`** pada `01 - Design System` (tersimpan di `design/play-to-learn.figcraft`).

---

### B. Objek Mini-Game — **Total `160 PNG` Selesai (`43` Awal + `117` Gelombang 3 Lembar 1–14)**

Semua di kanvas **`512 × 512 px` PNG RGBA** (+ mirror WebP di `design/assets-web/objects/`), safe zone 80%, outline **`#4A2B04`**, `#FFFFFF → #FFFBE6`.

#### B.1 Cognitive Development *(28 PNG)* — **Selesai (Awal + Lembar 1 & 2)**
- [x] `obj-shape-lingkaran-biru` / `oranye` / `hijau` / `koral` — 4 warna lingkaran
- [x] `obj-shape-segitiga-oranye` / `biru` / `hijau` / `koral` — 4 warna segitiga membulat
- [x] `obj-shape-persegi-hijau` / `biru` / `oranye` / `koral` — 4 warna persegi membulat
- [x] `obj-shape-bintang-kuning` — Bintang 5 sudut membulat *(kuning `#FFD814`)*
- [x] `obj-shape-hati-koral` — Hati membulat *(koral `#E85F34`)*
- [x] `obj-shape-bulan-kuning` — Bulan sabit lembut *(kuning `#FFD814`)*
- [x] `obj-balok-kecil` / `obj-balok-sedang` / `obj-balok-besar` — Seri 3 ukuran untuk urut ukuran
- [x] `obj-puzzle-piece` — Keping puzzle *rounded*
- [x] **Lembar 2 (Pasangan & Aktivitas Harian):** `obj-pasangan-tulang`, `obj-pasangan-wortel`, `obj-pasangan-bunga`, `obj-aktivitas-bangun`, `obj-aktivitas-mandi`, `obj-aktivitas-sikat-gigi`, `obj-aktivitas-makan`, `obj-aktivitas-berangkat`, `obj-aktivitas-tidur`

#### B.2 Language & Literacy *(32 PNG)* — **Selesai (Awal + Lembar 3 & 4)**
- [x] **Buah (5):** `obj-buah-apel`, `obj-buah-pisang`, `obj-buah-jeruk`, `obj-buah-stroberi`, `obj-buah-semangka`
- [x] **Benda Awal (5):** `obj-benda-buku`, `obj-benda-bola`, `obj-benda-topi`, `obj-benda-tas`, `obj-benda-payung`
- [x] **Hewan Awal (4):** `obj-hewan-kucing`, `obj-hewan-bebek`, `obj-hewan-ikan`, `obj-hewan-kelinci`
- [x] **Lembar 3 (Hewan Ekstra, 9):** `obj-hewan-anjing`, `obj-hewan-sapi`, `obj-hewan-ayam`, `obj-hewan-kambing`, `obj-hewan-katak`, `obj-hewan-burung`, `obj-hewan-kupu-kupu`, `obj-hewan-lebah`, `obj-hewan-gajah`
- [x] **Lembar 4 (Benda Sekolah & Rumah, 9):** `obj-benda-gelas`, `obj-benda-sendok`, `obj-benda-piring`, `obj-benda-lampu`, `obj-benda-jam`, `obj-benda-sepatu`, `obj-benda-baju`, `obj-benda-kursi`, `obj-benda-gunting`

#### B.3 Numeracy *(23 PNG)* — **Selesai (Awal + Lembar 5 & 12)**
- [x] *(Pakai ulang)* `obj-buah-apel`, `obj-buah-jeruk`, `obj-shape-bintang-kuning`, `obj-benda-bola`, & variasi Lembar 9–11
- [x] **Awal (5):** `obj-hitung-balon`, `obj-hitung-bintang`, `obj-hitung-kue`, `obj-hitung-daun`, `obj-hitung-dadu`
- [x] **Lembar 5 (Dadu 1–6 Lengkap & Koin, 9):** `obj-dadu-1`, `obj-dadu-2`, `obj-dadu-3`, `obj-dadu-4`, `obj-dadu-5`, `obj-dadu-6`, `obj-koin-satuan`, `obj-koin-tumpuk`, `obj-koin-kantong`
- [x] **Lembar 12 (Variasi Benda Hitung, 9):** `obj-hitung-kelereng-biru`, `obj-hitung-kancing-oranye`, `obj-hitung-kerang`, `obj-hitung-jamur-merah`, `obj-hitung-kepik`, `obj-hitung-telur-warna`, `obj-hitung-kacang`, `obj-hitung-bintang-laut`, `obj-hitung-pesawat-kertas`

#### B.4 Creativity & Imagination *(27 PNG + 3 PNG Mewarnai)* — **Lembar 6, 7 & 13 Selesai, SVG Berlapis Pending**
- [x] **Awal (6):** `obj-kreasi-kuas`, `obj-kreasi-palet`, `obj-kreasi-krayon-hijau`, `obj-kreasi-krayon-koral`, `obj-kreasi-krayon-oranye`, `obj-kreasi-krayon-ungu`
- [x] **Lembar 6 (Hias Kue & Wajah Lucu, 9):** `obj-kue-polos`, `obj-kue-ceri`, `obj-kue-taburan`, `obj-kue-lilin`, `obj-kue-pita`, `obj-wajah-mata-ceria`, `obj-wajah-mata-kedip`, `obj-wajah-mulut-senyum`, `obj-wajah-topi-pesta`
- [x] **Lembar 7 (Furnitur Kamar Impian, 6):** `obj-kamar-tidur`, `obj-kamar-meja`, `obj-kamar-kursi`, `obj-kamar-rak-buku`, `obj-kamar-bantal-bintang`, `obj-kamar-karpet`
- [x] **Lembar 13 (Alat Seni & Krayon Tambahan, 6):** `obj-kreasi-krayon-biru`, `obj-kreasi-krayon-kuning`, `obj-kreasi-krayon-coklat`, `obj-kreasi-cat-air`, `obj-kreasi-stempel-bintang`, `obj-kreasi-lem-kertas`
- [ ] `color-rumah-impian.svg` — *(PNG `1200×900` sudah ada di `coloring/`; masih perlu trace SVG berlapis per `id`)*
- [ ] `color-bunga-taman.svg` — *(PNG `1200×900` sudah ada di `coloring/`; masih perlu trace SVG berlapis per `id`)*
- [ ] `color-kendaraan-mobil.svg` — *(PNG `1200×900` sudah ada di `coloring/`; masih perlu trace SVG berlapis per `id`)*
- [ ] *(Variasi mewarnai tambahan)* `color-ikan-laut.svg`, `color-kupu-kupu.svg`, `color-roket-angkasa.svg`, `color-buah-keranjang.svg`, `color-kue-ultah.svg`

#### B.5 Social & Emotional Development *(23 PNG)* — **Selesai (Awal + Lembar 8 & 14)**
- [x] **Emosi Awal (5):** `obj-emo-senang`, `obj-emo-sedih`, `obj-emo-terkejut`, `obj-emo-marah-tenang`, `obj-emo-takut-malu`
- [x] **Aksi Awal (3):** `obj-aksi-berbagi`, `obj-aksi-menemani`, `obj-aksi-sendiri`
- [x] **Lembar 8 (Perilaku Baik, Sopan & Kebersihan, 9):** `obj-perilaku-salaman`, `obj-perilaku-antre`, `obj-perilaku-buang-sampah`, `obj-perilaku-terima-kasih`, `obj-perilaku-rapikan`, `obj-perilaku-cuci-tangan`, `obj-perilaku-siram-tanaman`, `obj-perilaku-kerja-sama`, `obj-perilaku-minta-maaf`
- [x] **Lembar 14 (Ekspresi & Situasi Keluarga, 6):** `obj-emo-bangga`, `obj-emo-mengantuk`, `obj-emo-penasaran`, `obj-keluarga-peluk-bantu`, `obj-perilaku-tepuk-tangan`, `obj-perilaku-jempol`

#### B.6 Variasi Lintas Kategori — **Lembar 9–11 Selesai (`27 PNG`)**
- [x] **Lembar 9 — Buah & Sayur (`objects/produce/`, 9):** `obj-buah-anggur`, `obj-buah-mangga`, `obj-buah-alpukat`, `obj-buah-nanas`, `obj-buah-pir`, `obj-sayur-wortel`, `obj-sayur-brokoli`, `obj-sayur-tomat`, `obj-sayur-jagung`
- [x] **Lembar 10 — Makanan & Camilan (`objects/food/`, 9):** `obj-makan-donat`, `obj-makan-biskuit`, `obj-makan-roti`, `obj-makan-keju`, `obj-makan-es-krim`, `obj-makan-susu`, `obj-makan-permen`, `obj-makan-pizza`, `obj-makan-pancake`
- [x] **Lembar 11 — Kendaraan & Alam (`objects/world/`, 9):** `obj-kendaraan-mobil`, `obj-kendaraan-bus`, `obj-kendaraan-sepeda`, `obj-kendaraan-pesawat`, `obj-kendaraan-perahu`, `obj-alam-matahari`, `obj-alam-awan`, `obj-alam-pelangi`, `obj-alam-pohon`

#### B.7 Latar Adegan 16:9 (`backgrounds/`) & Sisa Non-Sheet
- [x] **Lembar 12 — Variasi Benda Hitung (3×3):** selesai di `objects/numeracy/`
- [x] **Lembar 13 — Alat Seni & Krayon Tambahan (3×2):** selesai di `objects/creativity/`
- [x] **Lembar 14 — Social & Emotional: Ekspresi & Keluarga (3×2):** selesai di `objects/social/`
- [x] **Lembar 15 — Stiker & Piala Ekstra (3×3):** selesai di `stickers/` (`6`) & `trophies/` (`3`)
- [x] **Non-Sheet — Latar Adegan 16:9 & Padang Rumput (`5 PNG + WebP`):** `bg-scene-taman-bermain`, `bg-scene-ruang-kelas`, `bg-scene-bawah-laut`, `bg-scene-langit-awan` (`1920×1080`), dan `bg-meadow-bottom` (transparan `2000×2000`)
- [ ] **Non-Sheet — Audio Ringan:** suara hewan, 7 nada Xylophone (`Do–Si`), dan panduan suara instruksi pendek Bahasa Indonesia

---

### C. Aset Hadiah: 14 Stiker, 9 Piala & 3 Reward — **Sudah Selesai & Dinormalisasi!**

Seluruhnya **`512 × 512 px`** PNG RGBA (+ mirror WebP di `design/assets-web/`). Stiker sudah punya **die-cut border `#FFFBE6`**.

#### C.1 8 Stiker Koleksi (Sesuai `08 - Hasil, Skor & Hadiah`)
- [x] `sticker-sapa-ceria.png` — Lambai tangan ceria / gelembung halo tanpa teks (Oranye)
- [x] `sticker-bintang-rajin.png` — Bintang emas berkilau + pita hijau (Hijau)
- [x] `sticker-kawan-baik.png` — Dua hati / dua bintang bergandengan (Biru)
- [x] `sticker-si-pelukis.png` — Palet & kuas warna-warni (Koral)
- [x] `sticker-juara-hitung.png` — Abakus / balok warna ceria (Ungu)
- [x] `sticker-pemain-musik.png` — Not musik & headphone ceria (Biru)
- [x] `sticker-pengumpul-bintang.png` — Stoples penuh bintang emas (Kuning/Oranye)
- [x] `sticker-peneliti-hebat.png` — Kaca pembesar + bintang kecil (Hijau)
- [x] **Lembar 15 (6 Stiker Ekstra):** `sticker-pelangi-ceria.png`, `sticker-roket-juara.png`, `sticker-kupu-kupu.png`, `sticker-kelinci-rajin.png`, `sticker-apel-pintar.png`, `sticker-balon-pesta.png`

#### C.2 9 Piala & Pencapaian (Sesuai `08 - Hasil, Skor & Hadiah`)
- [x] `trophy-langkah-pertama.png` — Piala emas klasik kecil + bintang (Oranye)
- [x] `trophy-bintang-emas.png` — Medali emas dengan pita hijau (Hijau)
- [x] `trophy-sahabat-baik.png` — Lencana pita roset hati biru (Biru)
- [x] `trophy-penuh-semangat.png` — Kotak kado terbuka memancarkan bintang (Koral)
- [x] `trophy-mahkota-juara.png` — Mahkota emas gemuk bertabur permata warna kategori (Kuning/Oranye)
- [x] `trophy-kolektor-hebat.png` — Pita/plakat buku stiker bertabur bintang (Ungu)
- [x] **Lembar 15 (3 Piala/Medali Ekstra):** `trophy-medali-perunggu.png`, `trophy-piala-bintang-ganda.png`, `trophy-plakat-kategori-lengkap.png`

#### C.3 Status Terkunci & Reward Umum
- [x] `reward-locked-badge.png` — Gembok bulat lucu warna *warm stone* `#C9BDA7` + outline `#4A2B04`
- [x] `reward-star-filled.png` — Bintang 5 sudut membulat `#FFD814` + highlight `#FFFBE6`
- [x] `reward-star-empty.png` — Bintang kosong krem/coklat lembut untuk progres 0–3 bintang

---

### D. Elemen Dekoratif & Latar — **Sebagian Sudah Ada (Perlu Dirapikan)**

- [x] `decor-pattern-tile.svg` (`480 × 480 px`) — Pola seamless doodle kuning *(sudah ada di FigCraft `DS / 04`; export sebagai file master SVG di `design/assets/decor/`)*.
- [x] `decor-fog-top.webp`, `decor-fog-lower.webp`, `decor-fog-bot.webp` — Kabut langit *(sudah ada di `DS / 08`; pastikan terkompresi WebP ringan)*.
- [x] `decor-paper-grain.png` (`512 × 512 px`) — Tekstur serat kertas catatan sobek.
- [ ] `decor-castle-2tone.svg` (`1920 × auto`) — Siluet benteng 2-tone `#6ECBF8` + `#9BDDFD` *(export dari FigCraft ke file master)*.
- [ ] `decor-shelf-wood.svg` — Rak kayu bulat untuk `Rak Piala` *(konsisten antara web & FigCraft)*.

---

### E. Ikon UI Tunggal (Game & Admin) — **Rapikan dari `1.630` SVG**

- [ ] **Pilih 1 gaya tunggal saja:** Rekomendasi **Lucide Rounded** (outline `stroke-linecap: round`, `stroke-linejoin: round`, padding `2 px` di grid `24×24`).
- [ ] **Bersihkan duplikasi:** Pilih hanya salah satu mode (`padding/` **atau** `no-padding/`) di `design/.tmp-game-icons/`, jangan dicampur.
- [ ] **Kunci tangga ukuran baku:**
  - Admin Console: `14` (badge status), `16` (input/button), `18–20` (sidebar/top bar)
  - Web Game: `20` (compact), `24` (button standar), `28` (icon-only TV `64×64`), `32` (aksen header besar)
- [ ] **Daftar ikon inti yang wajib lengkap (~26 ikon):**
  - *Navigasi & Kontrol Game:* `arrow-left`, `home`, `play` (fill, geser `+2px` optik), `pause` (fill), `skip-back`, `skip-forward`, `refresh-cw`, `settings`, `volume-2`, `volume-x`, `music`, `lock`, `star` (fill), `check`, `x`, `chevron-down`.
  - *Admin Console:* `layout-grid`, `users`, `user`, `building-2`, `search`, `filter`, `plus`, `pencil`, `mail`, `phone`, `calendar`, `log-out`, `clock`, `check-circle-2`, `minus-circle`, `alert-circle`, `shield-x`, `wifi-off`, `inbox`, `eye`.

---

## 5. Template Prompt Siap Pakai (Untuk Ilustrator / AI Generator Tanpa Teks)

```text
Cute children's game icon/object illustration of [NAMA OBJEK, mis. a plump smiling red-coral apple with a tiny green leaf].
Style: 2.5D rounded flat-cartoon matching a cheerful kindergarten pencil mascot.
Outline: thick uniform warm dark-brown outline (#4A2B04), rounded line caps and joins, no pure black.
Color palette: warm saturated kid-friendly colors [sebutkan hex dari bagian 2], soft cel-shading from top-left light source, one subtle cream highlight (#FFFBE6, no pure #FFFFFF).
Composition: centered inside a 1:1 square canvas with generous 15% empty transparent margin around the object, isolated object only, plain transparent/solid flat background.
Strictly NO text, NO letters, NO numbers, NO shadows on floor, NO watermark.
```

> Untuk **stiker koleksi**, tambahkan baris:
> `Add a uniform thick die-cut sticker border in warm cream (#FFFBE6) all around the outer brown outline.`

---

## 6. Checklist QA Sebelum Aset Dimasukkan ke FigCraft / Repo

- [ ] **Kanvas persegi & safe zone:** Tidak ada tepi/tangan/piala terpotong di batas kanvas.
- [ ] **Baseline rata:** Maskot berdiri rata di garis lantai yang sama; piala rata di dasar rak.
- [ ] **Tanpa `#FFFFFF` murni:** Highlight & border menggunakan `#FFFBE6`.
- [ ] **Tanpa teks ter-render:** Semua label, angka, dan judul dibuat native di FigCraft / Vue.
- [ ] **Warna outline seragam:** Semua ilustrasi memakai `#4A2B04`, bukan hitam pekat atau warna acak.
- [ ] **Ukuran file optimal:** PNG master disimpan di `design/assets-master/` (di luar build web); versi web dikompresi WebP ringan (target < `60–80 KB` per objek untuk performa browser Smart TV).
- [ ] **Nama file rapi:** Semua `kebab-case` tanpa spasi, dipetakan ke folder kategori yang jelas.
