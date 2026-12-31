# PRODUCT REQUIREMENTS DOCUMENT (PRD)

## Play to Learn (Nama Sementara)

**STATUS: DRAFT SEMENTARA**

|                     |                                                                            |
| ------------------- | -------------------------------------------------------------------------- |
| **Nama Produk**     | Play to Learn _(nama sementara — nama merek final masih dalam pembahasan)_ |
| **Versi Dokumen**   | v0.1                                                                       |
| **Disusun oleh**    | Tim Pengembang (Internal)                                                  |
| **Untuk**           | Pemilik Proyek / Pengelola TK Nadzifah & Calon Pembeli Layanan (Klien)     |
| **Tanggal**         | 31 Desember 2026                                                           |
| **Dokumen Terkait** | `DESIGN.md`, `AGENTS.md`, `CONTRIBUTING.md`, Template PRD                  |

---

# 1. Ringkasan Produk (Overview)

Saat ini proses belajar sambil bermain di tingkat TK/PAUD membutuhkan media interaktif yang mampu menarik perhatian anak tanpa membuat mereka bosan dengan metode konvensional, sekaligus mudah dioperasikan di layar besar kelas seperti Smart TV maupun perangkat tablet/mobile. Di sisi lain, apabila media belajar ini ditawarkan sebagai layanan kepada sekolah atau pelanggan lain, pengelola membutuhkan saluran informasi publik untuk memperkenalkan produk serta alat pemantauan pelanggan yang masih belum terpusat.

Solusi yang akan dibangun adalah ekosistem aplikasi edukasi interaktif berbasis web dengan **3 layer utama**: **(1) Landing Page** pada domain utama untuk menjelaskan produk dan menarik calon pelanggan, **(2) Web Utama Game Interaktif** pada subdomain terpisah yang berisi permainan edukasi ramah anak berbasis gamifikasi, serta **(3) Halaman Admin** untuk memantau data customer/pembeli layanan. Pengembangan fitur khusus untuk guru disiapkan sebagai pengembangan lanjutan pada fase berikutnya setelah ketiga layer utama berjalan.

# 2. Tujuan & Sasaran (Goals)

- Menyediakan halaman informasi publik (Landing Page) yang jelas untuk memperkenalkan produk kepada calon pelanggan (sekolah/TK maupun orang tua).
- Menyediakan media belajar interaktif berbasis gamifikasi yang menyeluruh — tidak hanya akademik (membaca & berhitung), tetapi juga menstimulasi perkembangan kognitif, bahasa, kreativitas, sosial-emosional, serta motorik anak.
- Memusatkan pemantauan data customer/pembeli layanan dalam satu panel Admin agar pengelolaan layanan lebih tertata dan mudah dilacak.
- Membangun fondasi arsitektur 3 layer yang terpisah berdasarkan peran sehingga mudah dikembangkan menuju fitur manajemen guru pada fase lanjutan.
- Memberikan pengalaman belajar positif tanpa hukuman keras (menggunakan umpan balik lembut dan sistem hadiah bintang/piala).

# 3. Pengguna & Peran (Users & Roles)

- **Calon Pelanggan / Pengunjung Publik :** mengakses Landing Page untuk memahami konsep produk, fitur, dan informasi layanan sebelum membeli atau mendaftar.
- **Customer / Akun Sekolah (Pembeli Layanan) :** sekolah/TK yang membeli layanan dan memperoleh satu akun sekolah untuk digunakan pada perangkat belajar (Smart TV / tablet kelas).
- **Anak / Pemain (Usia TK / ~4–6 tahun, pengembangan hingga 4–9 tahun) :** pengguna akhir yang langsung bermain mini-game di bawah akun sekolah menggunakan label default (`Player 1`, `Player 2`, dst.) atau nama opsional yang diinput sebelum mulai bermain.
- **Admin :** pengelola sistem yang mengakses Halaman Admin untuk memantau daftar customer/akun sekolah, status layanan/pembelian, serta data pelanggan secara terpusat.
- **Guru _(Fase Lanjutan)_ :** pendidik yang nantinya akan memiliki halaman khusus pada fase pengembangan lanjutan.

# 4. Ruang Lingkup (Scope)

## 4.1 Termasuk (MVP)

- **Layer 1 — Landing Page (Domain Utama):** halaman pengenalan produk, penjelasan keunggulan & fitur utama, pratinjau tampilan/kategori game, serta tombol/tautan menuju Web Utama dan kontak pemesanan/pendaftaran.
- **Layer 2 — Web Utama Game Interaktif (Subdomain Terpisah):** menggunakan **akun sekolah** (tanpa fitur profil anak permanen); setelah aktif, anak/guru bisa langsung bermain menggunakan label `Player 1`, `Player 2`, dst. atau menginput nama secara opsional untuk **leaderboard seru-seruan**. Mencakup alur awal (splash & beranda), **5 kategori perkembangan anak** (_Cognitive Development_, _Language & Literacy_, _Numeracy_, _Creativity & Imagination_, dan _Social & Emotional Development_), pilih level, umpan balik ramah anak, jeda, hasil, hadiah dasar (bintang, stiker, piala), leaderboard hiburan, dan pengaturan suara.
- **Layer 3 — Halaman Admin:** autentikasi Admin, dashboard ringkasan pelanggan, daftar customer/pembeli layanan, detail pelanggan, dan pencatatan/pemantauan status layanan customer.

## 4.2 Di Luar Lingkup Awal / Fase Lanjutan

Fitur-fitur berikut sengaja ditunda dan tidak dikerjakan pada MVP (detail dijelaskan pada **Bab 11**):

- Profil anak permanen dan fitur monitoring/penilaian perkembangan per anak di Halaman Admin maupun Guru.
- Halaman khusus Guru (dashboard kelas, manajemen aktivitas, laporan perkembangan anak).
- Integrasi payment gateway otomatis untuk pembelian layanan.
- Mode Main Bareng (2–4 pemain secara real-time daring).
- Sinkronisasi progres bermain lintas perangkat secara cloud.
- Aplikasi native Android/iOS (MVP berbasis web browser).

# 5. Asumsi & Batasan (Assumptions & Constraints)

- **Pemisahan Layer via Subdomain _(Asumsi)_:** Landing Page berada di domain utama (mis. `namaproduk.tld`), Web Utama Game Interaktif berada di subdomain berbeda (mis. `play.namaproduk.tld` atau `app.namaproduk.tld`), dan Halaman Admin dapat ditempatkan di subdomain terpisah (mis. `admin.namaproduk.tld`) atau path terlindungi.
- **Stack Frontend Web Utama _(Kondisi Repo Saat Ini)_:** Web Utama Game Interaktif telah disiapkan menggunakan **Vue 3 + TypeScript + Vite + Tailwind CSS v4** dengan aset grafis diolah dari FigCraft.
- **Stack Landing Page, Admin & Backend _(Asumsi)_:** Teknologi backend, database, serta framework untuk Landing Page dan Halaman Admin belum dikunci; diasumsikan akan menggunakan layanan backend terpusat dengan REST API ketika data customer mulai disimpan secara persisten.
- **Penyimpanan Skor & Leaderboard Lokal _(Asumsi)_:** Pada tahap awal, skor, bintang, stiker, dan daftar leaderboard seru-seruan disimpan di `localStorage` browser perangkat agar game tetap ringan dan bisa langsung dimainkan di Smart TV/tablet tanpa beban pencatatan profil anak ke server.
- **Input Nama Hanya untuk Hiburan _(Batasan)_:** Nama yang diinput sebelum bermain (`Player 1`, `Player 2`, atau nama kustom) **tidak** digunakan sebagai identitas permanen dan **tidak** dipakai untuk pemantauan di Halaman Admin maupun Guru.
- **Pendekatan Desain Ramah Anak _(Batasan)_:** Target sentuh besar (`≥ 64×64 px` untuk Smart TV / tablet dan minimal `48×48 px` pada mobile), minim ketergantungan `:hover`, instruksi singkat dengan ikon serta panduan audio, dan tanpa layar "Game Over" yang menakutkan.
- **Proses Aktivasi Pembelian Manual _(Asumsi Awal)_:** Sebelum payment gateway diputuskan, pencatatan pembelian dan aktivasi status customer di Halaman Admin diasumsikan dapat dilakukan secara manual oleh Admin.
- **Keterbatasan Aset & Nama Brand _(Batasan)_:** Aset maskot utama (**maskot pensil**, 48 pose / 8 kategori di `01 - Design System` FigCraft) sudah tersedia. Nama produk definitif belum ditentukan, sehingga seluruh penamaan pada Landing Page, subdomain, dan UI masih menggunakan nama sementara hingga ditetapkan.

# 6. Kebutuhan Fungsional (Functional Requirements)

## 6.1 Pengunjung — Landing Page (Layer 1)

| **ID**    | **Kebutuhan Fungsional**                                                                                     | **Prioritas** |
| --------- | ------------------------------------------------------------------------------------------------------------ | ------------- |
| **LND-1** | Pengunjung dapat melihat penjelasan produk, manfaat utama bagi anak/TK, dan ringkasan cara kerja layanan.    | **Wajib**     |
| **LND-2** | Pengunjung dapat melihat pratinjau kategori atau contoh mini-game interaktif beserta tampilan maskot.        | **Wajib**     |
| **LND-3** | Pengunjung dapat menekan tombol ajakan (CTA) untuk menuju Web Utama Game Interaktif pada subdomain terpisah. | **Wajib**     |
| **LND-4** | Pengunjung dapat mengakses informasi kontak/pendaftaran untuk membeli atau memesan layanan.                  | **Wajib**     |
| **LND-5** | Sistem menampilkan tampilan yang responsif di perangkat desktop, tablet, dan mobile.                         | **Penting**   |
| **LND-6** | Pengunjung dapat melihat daftar paket layanan/harga dan pertanyaan umum (FAQ).                               | **Penting**   |

## 6.2 Pemain / Akun Sekolah — Awal & Navigasi Utama (Layer 2)

| **ID**    | **Kebutuhan Fungsional**                                                                                                                                                                                                                              | **Prioritas** |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| **GAM-1** | Sistem menampilkan layar Splash dengan maskot dan indikator loading saat aset permainan dimuat.                                                                                                                                                       | **Wajib**     |
| **GAM-2** | Sekolah dapat masuk menggunakan **akun sekolah** pada perangkat agar Web Utama Game Interaktif siap dipakai bermain.                                                                                                                                  | **Wajib**     |
| **GAM-3** | Pemain dapat langsung memulai permainan dengan label default (`Player 1`, `Player 2`, dst.) tanpa harus membuat profil anak terlebih dahulu.                                                                                                          | **Wajib**     |
| **GAM-4** | Pemain atau guru dapat secara opsional menginput nama sementara sebelum memulai permainan untuk ditampilkan saat sesi bermain dan pada leaderboard seru-seruan.                                                                                       | **Penting**   |
| **GAM-5** | Sistem menampilkan Beranda yang memuat nama pemain aktif (default `Player 1` atau nama opsional), total bintang, daftar tugas harian, kartu permainan unggulan, tantangan harian, dan kategori belajar.                                               | **Wajib**     |
| **GAM-6** | Pemain dapat membuka halaman Kategori yang terbagi ke dalam 5 domain perkembangan (_Cognitive Development_, _Language & Literacy_, _Numeracy_, _Creativity & Imagination_, dan _Social & Emotional Development_) dan memilih permainan yang tersedia. | **Wajib**     |
| **GAM-7** | Pemain dapat memilih level permainan (dengan status terbuka, selesai beserta bintang, dan terkunci).                                                                                                                                                  | **Wajib**     |
| **GAM-8** | Sistem menyediakan tombol audio/suara pada instruksi utama agar anak yang belum lancar membaca tetap dapat bermain mandiri.                                                                                                                           | **Wajib**     |
| **GAM-9** | Pemain dapat mengakses Pengaturan dasar (suara latar, efek suara, keluar/ganti akun sekolah).                                                                                                                                                         | **Penting**   |

## 6.3 Pemain — Mini-Game, Hadiah & Leaderboard (Layer 2)

| **ID**    | **Kebutuhan Fungsional**                                                                                                                                                                                     | **Prioritas** |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------- |
| **PLY-1** | Pemain dapat memainkan mini-game dari 5 kategori perkembangan anak (**Cognitive Development**, **Language & Literacy**, **Numeracy**, **Creativity & Imagination**, dan **Social & Emotional Development**). | **Wajib**     |
| **PLY-2** | Sistem memberikan umpan balik visual dan audio yang positif untuk jawaban benar, serta dorongan lembut (_"Yuk coba lagi!"_) untuk jawaban belum tepat tanpa layar "Game Over".                               | **Wajib**     |
| **PLY-3** | Pemain dapat menjeda permainan (overlay jeda: Lanjut, Ulangi, Kembali ke Beranda).                                                                                                                           | **Wajib**     |
| **PLY-4** | Sistem menampilkan layar Hasil Permainan berisi skor, perolehan 1–3 bintang, serta tombol Main Lagi atau Level Berikutnya.                                                                                   | **Wajib**     |
| **PLY-5** | Sistem menyimpan progres bermain (bintang, level terbuka, stiker) dan skor leaderboard di perangkat (`localStorage`).                                                                                        | **Wajib**     |
| **PLY-6** | Pemain dapat melihat **leaderboard seru-seruan** berdasarkan skor permainan yang menampilkan `Player 1`/`Player 2` atau nama opsional yang diinput (bukan untuk monitoring Admin/Guru).                      | **Penting**   |
| **PLY-7** | Pemain dapat melihat Koleksi Stiker dan rak Piala/Pencapaian yang diperoleh.                                                                                                                                 | **Penting**   |
| **PLY-8** | Sistem menyediakan kontrol audio mini player (sebelumnya, putar/jeda, berikutnya, progress bar).                                                                                                             | **Penting**   |

**Cakupan 5 Kategori Mini-Game (tidak hanya berfokus pada akademik, tetapi juga sosial, emosional, motorik, dan kreativitas):**

| **Kategori**                                            | **Fokus Stimulasi**                    | **Contoh Aktivitas / Mini-Game**                                                                                                                               |
| ------------------------------------------------------- | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A. Cognitive Development**                            | Berpikir & pemecahan masalah           | Mencocokkan bentuk dan warna; mengelompokkan objek berdasarkan kategori; melanjutkan pola; puzzle sederhana; mengurutkan objek berdasarkan ukuran.             |
| **B. Language & Literacy**                              | Bahasa & literasi awal                 | Mengenal huruf dan bunyinya; menyusun huruf menjadi kata sederhana; mengenali nama benda; mendengarkan cerita interaktif; menebak objek berdasarkan deskripsi. |
| **C. Numeracy**                                         | Pemahaman matematika dasar             | Mengenal angka; menghitung benda; membandingkan jumlah; konsep lebih besar dan lebih kecil; operasi matematika sangat sederhana sesuai usia.                   |
| **D. Creativity & Imagination**                         | Kreativitas, imajinasi & motorik halus | Mewarnai objek; menyusun bentuk menjadi bangunan; membuat cerita sederhana; mengenali kombinasi warna; aktivitas menggambar bebas.                             |
| **E. Social & Emotional Development** _(Pembeda Utama)_ | Sosial, empati & perilaku positif      | Mengenali ekspresi emosi; memilih respons ketika teman sedih; belajar berbagi; mengenali perilaku baik; permainan kerja sama antaranak.                        |

## 6.4 Admin — Autentikasi & Dashboard (Layer 3)

| **ID**    | **Kebutuhan Fungsional**                                                                                                                                | **Prioritas** |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| **ADM-1** | Admin dapat masuk (login) dan keluar (logout) menggunakan kredensial yang terlindungi.                                                                  | **Wajib**     |
| **ADM-2** | Sistem menampilkan dashboard ringkasan berupa total customer, jumlah customer aktif, dan customer yang menunggu aktivasi atau berakhir masa layanannya. | **Wajib**     |
| **ADM-3** | Admin dapat membatasi akses halaman Admin sehingga hanya pengguna dengan peran Admin yang dapat membuka data customer.                                  | **Wajib**     |

## 6.5 Admin — Pemantauan Customer & Pembelian (Layer 3)

| **ID**    | **Kebutuhan Fungsional**                                                                                                                    | **Prioritas** |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| **CUS-1** | Admin dapat melihat daftar customer/pembeli layanan beserta nama, jenis (sekolah/individu), kontak, tanggal pembelian, dan status layanan.  | **Wajib**     |
| **CUS-2** | Admin dapat mencari dan memfilter daftar customer berdasarkan nama, status layanan, atau paket.                                             | **Wajib**     |
| **CUS-3** | Admin dapat menambahkan atau memperbarui data customer serta mengubah status layanan (mis. `"Menunggu Aktivasi"`, `"Aktif"`, `"Nonaktif"`). | **Wajib**     |
| **CUS-4** | Admin dapat melihat detail profil customer dan riwayat pembelian/langganannya.                                                              | **Penting**   |
| **CUS-5** | Admin dapat mengekspor daftar data customer ke format spreadsheet/CSV untuk kebutuhan administrasi.                                         | **Fase 2**    |

# 7. Alur Pengguna Utama (Key User Flows)

## 7.1 Pengunjung Mengenal & Mengakses Produk dari Landing Page

1. Pengunjung membuka Landing Page pada domain utama.
2. Pengunjung membaca ringkasan produk, fitur, dan pratinjau permainan interaktif.
3. Jika ingin mencoba langsung, pengunjung menekan CTA `"Main Sekarang"` dan diarahkan ke Web Utama Game Interaktif pada subdomain terpisah.
4. Jika ingin membeli/memesan layanan, pengunjung menekan tombol kontak/pendaftaran untuk melanjutkan proses bersama tim pengelola.

## 7.2 Bermain Mini-Game di Web Utama (Akun Sekolah)

1. Pengguna membuka Web Utama Game Interaktif pada subdomain game (menggunakan akun sekolah yang sudah aktif di perangkat) dan melihat layar Splash (status `"Memuat Aset"`).
2. Pengguna masuk ke Beranda dan bisa langsung mulai bermain sebagai `Player 1` (atau `Player 2`, dst.).
3. Jika diinginkan, pemain/guru menginput nama sementara sebelum permainan dimulai.
4. Pemain memilih kategori atau kartu permainan unggulan, lalu memilih level yang terbuka dan bermain dengan bantuan instruksi suara; jika benar muncul perayaan bintang, jika belum tepat muncul dorongan lembut untuk mencoba lagi.
5. Setelah soal selesai, sistem menampilkan layar Hasil Permainan, menyimpan perolehan bintang/stiker ke perangkat, serta mencatat skor pada **leaderboard seru-seruan**.

## 7.3 Admin Memantau & Mengaktifkan Customer Baru

1. Admin membuka Halaman Admin dan melakukan login.
2. Sistem menampilkan dashboard ringkasan customer beserta status layanan.
3. Admin menambahkan data customer pembeli baru (status `"Menunggu Aktivasi"`) atau mencari customer dari daftar.
4. Setelah pembayaran/konfirmasi diverifikasi, Admin membuka detail customer dan mengubah status layanan menjadi `"Aktif"`.
5. Admin memantau masa aktif atau status layanan customer secara berkala melalui filter daftar customer.

## 7.4 Penanganan Kegagalan Koneksi / Pembatalan

1. Apabila koneksi terputus saat memuat data customer di Halaman Admin, sistem menampilkan pesan peringatan ramah beserta tombol `"Coba Lagi"`.
2. Apabila Admin membatalkan perubahan data customer atau menekan tombol batal pada form, sistem tidak menyimpan perubahan dan kembali ke daftar customer sebelumnya.
3. Apabila aset/audio gagal dimuat di Web Utama, sistem menampilkan indikator loading/retry tanpa membuat aplikasi terkunci atau memunculkan pesan teknis yang membingungkan anak.

# 8. Model Data (High-Level)

| **Entitas**           | **Field Utama**                                                                                                                    | **Keterangan**                                                                                                                                       |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **admin_user**        | `id`, `name`, `email`, `password_hash`, `role`, `created_at`                                                                       | Akun pengelola yang memiliki akses ke Halaman Admin.                                                                                                 |
| **customer**          | `id`, `name`, `customer_type`, `contact_name`, `email`, `phone`, `institution_name`, `status`, `notes`, `created_at`, `updated_at` | Data pembeli layanan (sekolah/TK atau orang tua).                                                                                                    |
| **subscription**      | `id`, `customer_id`, `plan_name`, `price`, `payment_status`, `started_at`, `expired_at`, `verified_by`                             | Riwayat pembelian/langganan layanan tiap customer.                                                                                                   |
| **leaderboard_entry** | `id`, `display_name`, `game_key`, `score`, `stars_earned`, `played_at`, `[school_account_id]`                                      | Catatan skor untuk leaderboard seru-seruan; `display_name` default `"Player 1"` atau nama opsional yang diinput (bukan untuk monitoring Admin/Guru). |
| **game_progress**     | `id`, `game_key`, `category_key`, `level`, `stars_earned`, `completed_at`                                                          | Catatan level terbuka dan bintang pada perangkat (`localStorage`).                                                                                   |
| **reward_item**       | `id`, `type`, `item_key`, `unlocked_at`                                                                                            | Stiker atau piala yang sudah dibuka pada perangkat.                                                                                                  |
| **teacher_account**   | `[id]`, `[customer_id]`, `[name]`, `[email]`, `[class_assigned]`                                                                   | Entitas akun guru untuk Fase Lanjutan.                                                                                                               |

**Catatan:** field dalam `[tanda kurung siku]` merupakan bagian dari fitur usulan/Fase Lanjutan (Bab 11).

# 9. Kebutuhan Non-Fungsional (Non-Functional Requirements)

- **Responsivitas & Multi-Perangkat :** Web Utama nyaman dioperasikan pada Smart TV (landscape 16:9 / 4:3) dan tablet (landscape), serta responsif untuk mobile portrait (390×844); Landing Page dan Halaman Admin responsif pada desktop maupun mobile.
- **Keamanan & Hak Akses :** Halaman Admin wajib dilindungi autentikasi dan otorisasi peran sehingga data customer tidak dapat diakses publik atau dari subdomain game.
- **Ramah Anak & Aksesibilitas :** kontras teks isi minimal 4.5:1 dan teks besar minimal 3:1, target sentuh besar, informasi tidak hanya dibedakan melalui warna, dan instruksi penting dilengkapi ikon serta audio.
- **Performa :** aset gambar (maskot/background) dioptimalkan (PNG transparan/WebP ringan) agar halaman cepat dimuat pada browser Smart TV dengan spesifikasi terbatas.
- **Ketahanan Koneksi :** game inti di Web Utama dapat tetap responsif terhadap gangguan jaringan singkat setelah aset dimuat, sedangkan kegagalan permintaan data pada Admin ditangani dengan pesan yang jelas dan opsi muat ulang.
- **Privasi Data Anak :** tidak menyimpan profil pribadi anak di Halaman Admin maupun server; nama yang diinput sebelum bermain bersifat opsional, hanya dipakai selama sesi bermain dan pada leaderboard seru-seruan (tanpa chat teks bebas).

# 10. Integrasi Pihak Ketiga

| **Layanan**                               | **Fungsi**                                                                | **Catatan**                                        |
| ----------------------------------------- | ------------------------------------------------------------------------- | -------------------------------------------------- |
| **Layanan Font (Google Fonts / lokal)**   | Menyediakan font ramah anak (Fredoka, Baloo 2, Nunito).                   | Diperlukan di frontend Web Utama dan Landing Page. |
| **Audio Engine (Web Audio / Howler.js)**  | Memutar musik latar, efek suara, dan panduan suara instruksi.             | _Asumsi teknis_ sesuai perencanaan proyek.         |
| **Payment Gateway**                       | Memproses pembayaran otomatis pembelian layanan oleh customer.            | **Fase Lanjutan** (belum dipilih vendornya).       |
| **Layanan Notifikasi (Email / WhatsApp)** | Mengirim konfirmasi pembelian, aktivasi akun, dan pengingat masa layanan. | **Fase Lanjutan**.                                 |

# 11. Fitur Usulan / Fase Lanjutan

- **Halaman Guru (Teacher Portal).** Panel khusus untuk guru guna mengelola sesi/kelas dan memilih materi harian di Smart TV. Fitur monitoring perkembangan per anak belum dirancang saat ini dan baru dipertimbangkan bila dibutuhkan pada fase lanjutan.
- **Mode Main Bareng (2–4 Pemain).** Fitur permainan multipemain (Co-op bintang tim dan Battle dengan progres lawan terlihat di layar, menggunakan stiker reaksi tanpa chat teks bebas, serta pesan penyemangat bagi yang kalah).
- **Ruang Orang Tua (Parent Gate).** Halaman read-only yang dilindungi gerbang soal sederhana bagi orang tua untuk melihat durasi bermain dan progres belajar anak.
- **Sinkronisasi Cloud & Login Customer.** Menghubungkan profil anak dan progres bermain ke akun customer/sekolah di backend sehingga progres tersimpan lintas perangkat.
- **Pembayaran & Aktivasi Otomatis.** Integrasi payment gateway agar customer yang mendaftar dari Landing Page dapat langsung aktif tanpa verifikasi manual Admin.

# 12. Pertanyaan Terbuka / TBD

- **Nama Produk & Domain Final:** apa nama resmi produk ini beserta alamat domain utama, subdomain game, dan subdomain admin?
- **Model Bisnis & Harga:** apakah layanan dijual dengan skema langganan bulanan/tahunan per sekolah, per kelas, atau sekali beli (lisensi)?
- **Mekanisme Login Akun Sekolah:** bagaimana format akses akun sekolah di Web Utama (mis. email + password, atau kode akses sekolah), dan apakah satu akun sekolah bisa dipakai bersamaan di beberapa perangkat (mis. 1 Smart TV + beberapa tablet)?
- **Cakupan Leaderboard Seru-Seruan:** apakah leaderboard cukup tersimpan lokal per perangkat (`localStorage`), atau nantinya dibagi antar-perangkat dalam satu akun sekolah?
- **Prioritas Mini-Game v1 per Kategori:** dari daftar contoh aktivitas pada 5 kategori (_Cognitive Development_, _Language & Literacy_, _Numeracy_, _Creativity & Imagination_, dan _Social & Emotional Development_), aktivitas mana saja yang diprioritaskan selesai pada rilis MVP pertama?
- **Pilihan Backend & Hosting:** stack backend/database apa yang akan dipakai untuk Halaman Admin dan API customer (mis. Laravel, Supabase, Firebase, atau lainnya), serta target hosting-nya?
- **Batas Usia Sasaran:** apakah fokus konten utama tetap anak TK (4–6 tahun) atau diperluas hingga rentang 4–9 tahun?
- **Alur Pembelian dari Landing Page:** apakah pendaftaran/pembelian awal cukup diarahkan ke WhatsApp/formulir kontak, atau langsung membuat entri otomatis ke Halaman Admin?
- **Target Timeline & Kriteria Keberhasilan:** kapan target rilis MVP untuk tiap layer dan metrik keberhasilan apa yang akan dipakai (jumlah sekolah/customer, durasi bermain, dsb.)?

# 13. Glosarium

- **Landing Page (Layer 1) :** halaman web publik di domain utama yang berfungsi menjelaskan produk dan mengarahkan calon pelanggan.
- **Web Utama Game Interaktif (Layer 2) :** aplikasi web berbasis subdomain terpisah tempat anak memainkan mini-game edukasi.
- **Halaman Admin (Layer 3) :** panel internal yang digunakan Admin untuk memantau customer/pembeli layanan beserta status layanannya.
- **Customer :** sekolah, TK, lembaga, atau orang tua yang membeli/menggunakan layanan ini.
- **MVP (Minimum Viable Product) :** versi rilis awal yang mencakup fitur inti paling penting dari setiap layer sebelum pengembangan lanjutan.
- **localStorage :** mekanisme penyimpanan lokal pada browser perangkat untuk menyimpan data ringan tanpa server.
- **TBD (To Be Determined) :** poin yang belum diputuskan dan masih menunggu kesepakatan lebih lanjut.
- **Gamifikasi :** penerapan elemen permainan seperti bintang, level, stiker, dan piala untuk meningkatkan motivasi belajar anak.

---

_Dokumen ini merupakan draft sementara dan dapat berubah seiring pembahasan lebih lanjut dengan klien._
