# Katalog Mini-Game MVP — Play to Learn

> Blueprint konten **75 mini-game MVP** (**5 fokus × 15 game**, masing-masing **3–5 level progresif**) beserta arsitektur **8 engine reusable**, pemetaan aset eksisting dari `design/assets/`, dan skema JSON konten untuk fase coding berikutnya.
>
> Diselaraskan dengan [`PRD.md`](../PRD.md) (`v0.1`), [`DESIGN.md`](../DESIGN.md) (`v0.5`), dan [`docs/asset-brief.md`](./asset-brief.md) (`v1.1`).

| Metadata | Keterangan |
| --- | --- |
| **Versi Dokumen** | `v1.0` |
| **Tanggal** | 2 Januari 2027 |
| **Cakupan MVP** | **75 mini-game** (`225+` level dasar, 3 level per game) |
| **Target Usia & Perangkat** | Anak TK/PAUD (~4–6 th) · Smart TV `1920×1080`, Tablet `1280×800`, Mobile `390×844` |
| **Kesiapan Aset Saat Ini** | **55 game `Siap`** langsung pakai `design/assets/` (`213` PNG/WebP) · **20 game** butuh tambahan SVG / Latar 16:9 / Audio / Lembar 12–14 |

---

## 1. Aturan Wajib Seluruh Mini-Game

- **Ramah Sentuh & Jarak Baca TV:** Target tombol/kartu minimal **`64 × 64 px`** (Smart TV & Tablet) dan **`48 × 48 px`** (Mobile). Tanpa interaksi yang hanya jelas saat `:hover`.
- **Tanpa Hukuman Keras:** Tidak ada layar `"Game Over"`, tidak ada timer yang membuat panik, dan tidak ada tanda silang merah menakutkan. Jawaban belum tepat menampilkan animasi goyang lembut + suara penyemangat (*"Yuk coba lagi!"*).
- **Panduan Audio Wajib:** Setiap soal memiliki tombol suara ulang (`volume-2`) agar anak yang belum lancar membaca bisa bermain mandiri.
- **Maskot Pendamping Seragam:** Gunakan pose dari `design/assets/mascot-normalized/` (`03-saat-main` untuk hint, `04-umpan-balik` untuk perayaan/penyemangat, `05-aktivitas-belajar` untuk judul kategori).
- **Progresi Bintang Lokal:** Skor, bintang per level (`1–3`), stiker, piala, dan leaderboard seru-seruan disimpan di `localStorage` perangkat (tanpa profil anak permanen).

---

## 2. Arsitektur 8 Engine / Template Reusable

Agar 75 mini-game tidak menjadi 75 kode terpisah, seluruh game dibangun di atas **8 template engine** berbasis data JSON:

| Kode | Engine | Pola Interaksi Utama | Jumlah Game |
| --- | --- | --- | --- |
| `E1` | **Tap-to-Choose** | Dengar/lihat soal → ketuk 1 jawaban benar dari 2–6 opsi besar | 24 |
| `E2` | **Drag-to-Slot / Match** | Tarik atau pasangkan 2 kartu/bentuk/siluet yang berpasangan | 10 |
| `E3` | **Sort & Categorize** | Tarik/ketuk objek ke 2–4 keranjang kategori | 5 |
| `E4` | **Sequence & Pattern** | Lengkapi pola berulang atau urutkan kartu dari awal ke akhir | 9 |
| `E5` | **Builder (Word / Number)** | Susun huruf jadi kata, atau hitung/tambah/kurang benda visual | 7 |
| `E6` | **Memory & Recall** | Buka pasangan kartu atau ulangi urutan nyala | 2 |
| `E7` | **Creative Canvas** | Tap-to-color SVG, stiker, gambar bebas, susun bentuk, mosaik, tracing | 14 |
| `E8` | **Guided Story / Calm** | Cerita singkat audio + pertanyaan, napas balon, atau check-in emosi | 4 |

---

## 3. Katalog Lengkap 75 Mini-Game MVP

> **Legenda Status:**
> - `Siap` = bisa langsung dibuat dengan **213 aset** yang sudah ada (`design/assets/`).
> - `+SVG` = butuh SVG interaktif/berlapis (contoh: mewarnai per region, labirin, tracing).
> - `+Latar` = butuh latar adegan 16:9 polos (`1920×1080`).
> - `+Audio` = butuh klip suara khusus (suara hewan / nada xylophone / cerita pendek).
> - `+L12` / `+L13` / `+L14` = semakin lengkap bila aset Lembar 12–14 nanti ditambahkan (sebagian sudah bisa jalan memakai fallback objek eksisting).

### 3.1 Cognitive Development — `15 Game` (`12 Siap` · `3 Butuh Aset`)
*Warna kategori: Hijau `#14A873` → `#35D399`.*

| ID | Nama Game | Engine | Progresi Level (Lv 1 → Lv 3) | Aset Utama (`design/assets/objects/`) | Status |
| --- | --- | --- | --- | --- | --- |
| `cog-01` | Cocokkan Bentuk | `E2` | 2 bentuk → 4 bentuk → 6 bentuk | `cognitive/obj-shape-*` | `Siap` |
| `cog-02` | Cocokkan Warna & Bentuk | `E1` | 3 opsi → 4 opsi → 6 opsi | `cognitive/obj-shape-{lingkaran,segitiga,persegi}-*` (12 varian) | `Siap` |
| `cog-03` | Lanjutkan Pola | `E4` | Pola `AB` → `AAB` → `ABC` | `cognitive/obj-shape-*`, `produce/*` | `Siap` |
| `cog-04` | Urutkan Ukuran | `E4` | 3 balok → 4 skala → 5 skala | `cognitive/obj-balok-{kecil,sedang,besar}` + skala | `Siap` |
| `cog-05` | Cari yang Berbeda | `E1` | Beda bentuk → beda warna → beda kategori | `cognitive/obj-shape-*`, `language/*`, `food/*` | `Siap` |
| `cog-06` | Kelompokkan Kategori | `E3` | 2 keranjang (Buah/Hewan) → 3 → 4 | `language/*`, `produce/*`, `food/*`, `world/*` | `Siap` |
| `cog-07` | Kartu Memori | `E6` | `2×2` → `3×2` → `4×3` pasang | `language/obj-hewan-*`, `food/*`, `world/*` | `Siap` |
| `cog-08` | Puzzle Bayangan | `E2` | 3 siluet → 4 siluet → 6 siluet | `world/obj-kendaraan-*`, `language/obj-hewan-*` *(filter siluet CSS)* | `Siap` |
| `cog-09` | Puzzle Potong Gambar | `E2` | 2 potong → 4 potong → 6 potong | `cognitive/obj-puzzle-piece` + crop gambar aset | `Siap` |
| `cog-10` | Mana Pasangannya? | `E2` | 2 pasang → 3 pasang → 4 pasang | `cognitive/obj-pasangan-{tulang,wortel,bunga}`, `language/obj-hewan-{anjing,kelinci,kupu-kupu}`, `produce/obj-sayur-wortel` | `Siap` |
| `cog-11` | Ingat Urutan | `E6` | 2 benda → 3 benda → 4 benda | `cognitive/obj-shape-*`, `world/obj-alam-*` | `Siap` |
| `cog-12` | Cari Benda Tersembunyi | `E1` | 2 target → 3 target → 5 target | `language/obj-benda-*`, `world/*` | `+Latar` |
| `cog-13` | Labirin Mini | `E7` | Jalur lurus → 1 cabang → 2 cabang | `mascot-normalized/08-sistem/01-running-loading` | `+SVG` |
| `cog-14` | Setengah Gambar | `E1` | 2 opsi → 3 opsi → 4 opsi | `produce/*`, `world/*` *(crop simetri SVG)* | `+SVG` |
| `cog-15` | Urutkan Aktivitas Harian | `E4` | 3 langkah → 4 langkah → 6 langkah | `cognitive/obj-aktivitas-{bangun,mandi,sikat-gigi,makan,berangkat,tidur}` | `Siap` |

### 3.2 Language & Literacy — `15 Game` (`11 Siap` · `4 Butuh Aset`)
*Warna kategori: Ungu `#9438E8` → `#B266FF`.*

| ID | Nama Game | Engine | Progresi Level (Lv 1 → Lv 3) | Aset Utama (`design/assets/objects/`) | Status |
| --- | --- | --- | --- | --- | --- |
| `lang-01` | Kenal Huruf Vokal | `E1` | 2 opsi → 3 opsi → 5 vokal acak | Kartu huruf native `Fredoka Bold` + audio TTS | `Siap` |
| `lang-02` | Tangkap Huruf Disebut | `E1` | `A–F` → `G–P` → `Q–Z` | Gelembung SVG huruf interaktif + audio | `+SVG` |
| `lang-03` | Huruf Besar & Kecil | `E2` | 3 pasang → 4 pasang → 5 pasang | Kartu huruf native `Fredoka Bold` | `Siap` |
| `lang-04` | Huruf Awal Benda | `E1` | 3 opsi → 4 opsi → campur | `language/*`, `produce/*`, `world/*` | `Siap` |
| `lang-05` | Susun Kata Sederhana | `E5` | 3 huruf (`IBU`,`TAS`) → 4 → 5–6 huruf | `language/obj-buah-*`, `language/obj-benda-*`, `language/obj-hewan-*` | `Siap` |
| `lang-06` | Lengkapi Huruf Hilang | `E5` | Awal → akhir → tengah kata | `language/*`, `produce/*`, `food/*` | `Siap` |
| `lang-07` | Tebak Nama Benda | `E1` | Buah → Benda → Hewan (3→4→6 opsi) | `language/*`, `produce/*`, `world/*` | `Siap` |
| `lang-08` | Suku Kata Pertama | `E1` | 2 opsi → 3 opsi → susun 2 suku kata | `language/*` + kartu suku kata native | `Siap` |
| `lang-09` | Tebak dari Ciri-Ciri | `E1` | 2 ciri → 3 ciri → campur kategori | `language/obj-hewan-*`, `world/*`, `produce/*` | `Siap` |
| `lang-10` | Suara Hewan Apa Ini? | `E1` | 2 hewan → 3 hewan → 4+ hewan | `language/obj-hewan-{kucing,bebek,anjing,sapi,ayam,kambing,katak,burung}` | `+Audio` |
| `lang-11` | Bunyi yang Sama (Rima) | `E1` | 2 opsi → 3 opsi → 4 opsi | `language/obj-benda-*`, `produce/*`, `food/*` | `+Audio` |
| `lang-12` | Kata Lawan Sederhana | `E2` | 3 pasang → 4 pasang → 6 pasang | `cognitive/obj-balok-*`, `social/obj-emo-{senang,sedih}` | `Siap` |
| `lang-13` | Jilid Gambar & Kata | `E2` | 2 pasang → 3 pasang → 4 pasang | `language/*`, `world/*`, `food/*` | `Siap` |
| `lang-14` | Susun Kalimat Pendek | `E4` | 2 kata → 3 kata bergambar | Kartu kata native + `language/*`, `food/*` | `Siap` |
| `lang-15` | Cerita Mini Interaktif | `E8` | 1 tanya → 2 tanya → urutkan akhir | `mascot-normalized/*`, `language/obj-hewan-*` | `+Audio` |

### 3.3 Numeracy — `15 Game` (`15 Siap` · `0 Butuh Aset`)
*Warna kategori: Koral `#E85F34` → `#FF8A5C`.*

| ID | Nama Game | Engine | Progresi Level (Lv 1 → Lv 3) | Aset Utama (`design/assets/objects/`) | Status |
| --- | --- | --- | --- | --- | --- |
| `num-01` | Kenal Angka 1–20 | `E1` | `1–5` → `6–10` → `11–20` | Kartu angka native `Fredoka Bold` + audio | `Siap` |
| `num-02` | Hitung Benda | `E5` | `1–5` → `6–10` → `11–15` benda | `numeracy/obj-hitung-*`, `language/obj-buah-*`, `food/*` | `Siap` |
| `num-03` | Ambil Sesuai Angka | `E3` | `N = 1–4` → `5–7` → `8–10` | `language/obj-buah-*`, `food/obj-makan-{donat,biskuit,permen}` | `Siap` |
| `num-04` | Urutkan Angka | `E4` | 3 angka (`1–5`) → 4 (`1–10`) → 5 acak | Kartu angka native + `numeracy/obj-dadu-*` | `Siap` |
| `num-05` | Angka yang Hilang | `E4` | Deret `1–5` → `1–10` → `1–20` | Kartu angka native | `Siap` |
| `num-06` | Lebih Banyak Mana? | `E1` | Beda jauh → beda 1–2 → 3 kelompok | `numeracy/obj-hitung-*`, `produce/*`, `food/*` | `Siap` |
| `num-07` | Lebih Sedikit Mana? | `E1` | Beda jauh → beda 1–2 → acak | `numeracy/obj-hitung-*`, `produce/*`, `food/*` | `Siap` |
| `num-08` | Sama Banyak atau Beda? | `E1` | `1–4` → `5–7` → `8–10` benda | `numeracy/obj-hitung-*`, `language/obj-buah-*` | `Siap` |
| `num-09` | Hitung Titik Dadu | `E1` | Dadu `1–3` → `1–6` → 2 dadu (`2–10`) | `numeracy/obj-dadu-{1..6}` | `Siap` |
| `num-10` | Tambah Benda Visual | `E5` | Hasil `≤ 5` → `≤ 8` → `≤ 10` | `language/obj-buah-*`, `food/obj-makan-donat`, `numeracy/obj-hitung-kue` | `Siap` |
| `num-11` | Kurang Benda Visual | `E5` | Awal `≤ 5` → `≤ 8` → `≤ 10` | `food/obj-makan-{biskuit,pizza,es-krim}`, `numeracy/obj-hitung-balon` | `Siap` |
| `num-12` | Besar, Kecil & Panjang | `E1` | Besar/kecil → tinggi/pendek → panjang/pendek | `cognitive/obj-balok-*`, skala objek `world/*` | `Siap` |
| `num-13` | Pola Angka Sederhana | `E4` | Ulang 2 angka → naik 1 → loncat 2 | Kartu angka native + `numeracy/obj-dadu-*` | `Siap` |
| `num-14` | Pasangkan Angka & Jumlah | `E2` | 3 pasang → 4 pasang → 5 pasang | `numeracy/obj-dadu-{1..6}`, `numeracy/obj-hitung-*` | `Siap` |
| `num-15` | Belanja Mini (Koin) | `E5` | 1 barang (`≤3`) → (`≤5`) → 2 barang (`≤8`) | `numeracy/obj-koin-{satuan,tumpuk,kantong}`, `food/*` | `Siap` |

### 3.4 Creativity & Imagination — `15 Game` (`5 Siap` · `10 Butuh Aset`)
*Warna kategori: Oranye `#F58700` → `#FFA91F`.*

| ID | Nama Game | Engine | Progresi Level (Lv 1 → Lv 3) | Aset Utama (`design/assets/`) | Status |
| --- | --- | --- | --- | --- | --- |
| `crea-01` | Mewarnai Bebas | `E7` | 3 gambar (`rumah`, `bunga`, `mobil`) → +detail | `coloring/*.png` *(perlu trace SVG)*, `creativity/obj-kreasi-krayon-*` | `+SVG` |
| `crea-02` | Mewarnai Sesuai Contoh | `E7` | 3 warna → 5 warna → 6+ warna | `coloring/*.png` *(perlu trace SVG)* | `+SVG` |
| `crea-03` | Mewarnai Ikuti Angka | `E7` | 3 kode → 4 kode → 5 kode | `coloring/*.png` *(perlu trace SVG)* | `+SVG` |
| `crea-04` | Campur Warna Ajaib | `E5` | Primer dasar → +biru → +putih krem | `creativity/obj-kreasi-palet`, `obj-kreasi-krayon-*`, `obj-kreasi-kuas` | `Siap` |
| `crea-05` | Bangun dari Bentuk | `E7` | Bayangan 4 bentuk → 6 bentuk → bebas | `cognitive/obj-shape-*` | `Siap` |
| `crea-06` | Kanvas Gambar Bebas | `E7` | Polos → bermotif → tema alam | `creativity/obj-kreasi-krayon-*` *(+krayon L13 nanti)* | `Siap` |
| `crea-07` | Tempel Stiker Cerita | `E7` | Taman → rumah → langit | `stickers/*`, `world/*`, `language/obj-hewan-*` | `+Latar` |
| `crea-08` | Ikuti Garis (Tracing) | `E7` | Lurus → lengkung/zigzag → bentuk dasar | Path SVG panduan titik-titik | `+SVG` |
| `crea-09` | Buat Pola Mosaik | `E7` | Grid `3×3` → `4×4` → mode cermin | Palet warna domain `DESIGN.md` | `Siap` |
| `crea-10` | Hias Kue Ulang Tahun | `E7` | 2 hiasan → 4 hiasan → kreasi bebas | `creativity/obj-kue-{polos,ceri,taburan,lilin,pita}` | `Siap` |
| `crea-11` | Susun Wajah Lucu | `E7` | 3 pilihan → 5 pilihan → bebas ekspresi | `creativity/obj-wajah-{mata-ceria,mata-kedip,mulut-senyum,topi-pesta}` | `+SVG` |
| `crea-12` | Rancang Kamar Impian | `E7` | 4 objek → 6 objek → simpan kreasi | `creativity/obj-kamar-{tidur,meja,kursi,rak-buku,bantal-bintang,karpet}` | `+Latar` |
| `crea-13` | Papan Nada Warna | `E7` | Bebas → tiru 3 nada → lagu pendek | Bilah Xylophone SVG + 7 audio `Do–Si` | `+SVG` `+Audio` |
| `crea-14` | Lanjutkan Gambar | `E7` | 3 sketsa → 5 sketsa → bebas | Sketsa garis SVG setengah gambar | `+SVG` |
| `crea-15` | Panggung Cerita Mini | `E8` | 1 adegan → 2 adegan → putar reaksi | `mascot-normalized/*`, `language/obj-hewan-*`, `world/*` | `+Latar` |

### 3.5 Social & Emotional Development — `15 Game` (`12 Siap` · `3 Butuh Aset`)
*Warna kategori: Biru `#1593DC` → `#3DB8FA` — pembeda utama Play to Learn.*

| ID | Nama Game | Engine | Progresi Level (Lv 1 → Lv 3) | Aset Utama (`design/assets/objects/social/`) | Status |
| --- | --- | --- | --- | --- | --- |
| `soc-01` | Tebak Ekspresi Emosi | `E1` | 2 opsi → 3 opsi → 5 emosi | `obj-emo-{senang,sedih,terkejut,marah-tenang,takut-malu}` | `Siap` |
| `soc-02` | Teman Sedih, Harus Apa? | `E1` | 2 pilihan → 3 pilihan → 3+ skenario | `obj-aksi-{berbagi,menemani,sendiri}`, `obj-emo-sedih` | `Siap` |
| `soc-03` | Belajar Berbagi | `E3` | Bagi 2 benda → 4 benda → 6 benda | `obj-aksi-berbagi`, `food/obj-makan-donat`, `language/obj-buah-apel` | `Siap` |
| `soc-04` | Perilaku Baik vs Kurang | `E3` | 2 pilihan → 4 kartu → skenario singkat | `obj-perilaku-{buang-sampah,salaman,rapikan,siram-tanaman}` | `Siap` |
| `soc-05` | Pilih Kata Ajaib | `E1` | 2 opsi kata → 3 opsi → 4 opsi | `obj-perilaku-{salaman,terima-kasih,minta-maaf}` | `Siap` |
| `soc-06` | Cermin Emosi | `E2` | 3 situasi → 4 situasi → 5 situasi | `obj-emo-*`, `mascot-normalized/02-emosi/*` | `Siap` |
| `soc-07` | Tenangkan Diri (Napas Balon) | `E8` | 2 siklus → 3 siklus → 4 siklus santai | `numeracy/obj-hitung-balon`, `obj-emo-marah-tenang` | `Siap` |
| `soc-08` | Antre & Giliran | `E4` | 2 urutan → 3 urutan → 4 urutan | `obj-perilaku-antre`, `mascot-normalized/07-main-bareng/*` | `Siap` |
| `soc-09` | Bantu Merapikan | `E3` | 3 benda → 5 benda → 7 benda | `obj-perilaku-rapikan`, `language/obj-benda-*` | `Siap` |
| `soc-10` | Tanda Sayang Keluarga | `E1` | 2 opsi → 3 opsi → 5 skenario | `obj-perilaku-{minta-maaf,terima-kasih,salaman}` | `+L14` |
| `soc-11` | Kalau Kalah, Bilang Apa? | `E1` | 2 opsi → 3 opsi → skenario main bareng | `mascot-normalized/07-main-bareng/*`, `obj-perilaku-salaman` | `+L14` |
| `soc-12` | Jaga Kebersihan Diri | `E4` | 2 alat → 3 alat → urutkan langkah | `obj-perilaku-cuci-tangan`, `cognitive/obj-aktivitas-{mandi,sikat-gigi}` | `Siap` |
| `soc-13` | Kerja Sama Tim | `E2` | 1 tugas → 2 tugas → 3 tugas | `obj-perilaku-{kerja-sama,siram-tanaman,rapikan}` | `Siap` |
| `soc-14` | Temukan yang Butuh Bantuan | `E1` | 3 karakter → 4 → 5 karakter | `obj-emo-sedih`, `obj-aksi-menemani`, `mascot-normalized/02-emosi/*` | `+L14` |
| `soc-15` | Apa Rasaku Hari Ini? | `E8` | 3 emosi → 5 emosi → saran aktivitas | `obj-emo-*`, `mascot-normalized/02-emosi/*` | `Siap` |

---

## 4. Ringkasan Kesiapan per Kategori

| Kategori | Total | `Siap` Sekarang | Butuh Tambahan | Catatan Kekurangan |
| --- | --- | --- | --- | --- |
| **Cognitive Development** | 15 | **12** | 3 | 1 Latar + 2 SVG (`labirin`, `simetri`) |
| **Language & Literacy** | 15 | **11** | 4 | 1 SVG gelembung + 3 Audio (`hewan`, `rima`, `cerita`) |
| **Numeracy** | 15 | **15** | 0 | **100% siap dikerjakan!** |
| **Creativity & Imagination** | 15 | **5** | 10 | 3+ SVG mewarnai, tracing, 3 Latar, audio Xylophone |
| **Social & Emotional** | 15 | **12** | 3 | Optimal bila ditambah Lembar 14 (ekspresi & keluarga) |
| **TOTAL MVP** | **75** | **55** *(73%)* | **20** *(27%)* | Mayoritas sudah langsung bisa dibangun tanpa aset baru |

---

## 5. Contoh Skema JSON Konten (Siap Pakai Saat Masuk Coding)

Setiap mini-game disimpan sebagai entri JSON di `packages/game-data/` sehingga 8 engine bisa langsung me-render soal & level tanpa kode duplikat:

```json
{
  "id": "cog-02",
  "category": "cognitive",
  "engine": "E1",
  "title": "Cocokkan Warna & Bentuk",
  "audioPrompt": "Ketuk persegi berwarna biru!",
  "mascotHintPose": "mascot-normalized/03-saat-main/01-thinking.png",
  "levels": [
    {
      "level": 1,
      "rounds": [
        {
          "target": { "label": "Persegi Biru", "asset": "objects/cognitive/obj-shape-persegi-biru.png" },
          "options": [
            { "id": "a", "label": "Persegi Biru", "asset": "objects/cognitive/obj-shape-persegi-biru.png", "isCorrect": true },
            { "id": "b", "label": "Lingkaran Oranye", "asset": "objects/cognitive/obj-shape-lingkaran-oranye.png", "isCorrect": false },
            { "id": "c", "label": "Segitiga Hijau", "asset": "objects/cognitive/obj-shape-segitiga-hijau.png", "isCorrect": false }
          ]
        }
      ],
      "starThresholds": { "one": 1, "two": 2, "three": 3 }
    }
  ],
  "positiveFeedback": "Hebat! Kamu menemukannya!",
  "gentleRetry": "Hampir tepat, yuk coba lagi!"
}
```

### Contoh Engine `E4` (Sequence & Pattern)

```json
{
  "id": "cog-15",
  "category": "cognitive",
  "engine": "E4",
  "title": "Urutkan Aktivitas Harian",
  "audioPrompt": "Urutkan kegiatan dari bangun pagi sampai tidur malam!",
  "levels": [
    {
      "level": 1,
      "mode": "order-all",
      "sequence": [
        { "step": 1, "label": "Bangun Tidur", "asset": "objects/cognitive/obj-aktivitas-bangun.png" },
        { "step": 2, "label": "Mandi", "asset": "objects/cognitive/obj-aktivitas-mandi.png" },
        { "step": 3, "label": "Makan", "asset": "objects/cognitive/obj-aktivitas-makan.png" }
      ]
    }
  ]
}
```

---

## 6. Gelombang Rilis yang Disarankan

1. **Gelombang A — Core Playable (`55 game Siap`):** mulai dari **Numeracy (15)**, **Cognitive (12)**, **Social & Emotional (12)**, **Language (11)**, dan **Creativity (5)** memakai 100% aset `design/assets-web/`.
2. **Gelombang B — Melengkapi `20 game` tersisa:** trace **3 SVG mewarnai berlapis** + tambah **2–5 Latar 16:9** + audio hewan/Xylophone + **Lembar 12–15** saat kuota aset berikutnya tersedia.
