# PRODUCT REQUIREMENTS DOCUMENT (PRD)

## Play to Learn _(Nama Sementara)_

**STATUS: DRAFT `v0.3` — LOCKED ARSITEKTUR 3 PAKET, XENDIT & SCHEMA**

| | |
| --- | --- |
| **Nama Produk** | Play to Learn _(nama sementara — nama merek final masih dalam pembahasan)_ |
| **Versi Dokumen** | `v0.3` *(Menambahkan ERD final, constraint anti-duplikat, aturan anti-double-extend Xendit, & alur data)* |
| **Disusun oleh** | Tim Pengembang (Internal) |
| **Untuk** | Pemilik Proyek / Pengelola TK Nadzifah & Calon Pembeli Layanan (Sekolah & Keluarga) |
| **Tanggal** | 2 Januari 2027 |
| **Dokumen Terkait** | [`DESIGN.md`](./DESIGN.md), [`AGENTS.md`](./AGENTS.md), [`CONTRIBUTING.md`](./CONTRIBUTING.md), [`docs/asset-brief.md`](./docs/asset-brief.md), [`docs/game-catalog.md`](./docs/game-catalog.md) |

---

# 1. Ringkasan Produk (Overview)

Saat ini proses belajar sambil bermain di tingkat TK/PAUD membutuhkan media interaktif yang mampu menarik perhatian anak tanpa membuat mereka bosan dengan metode konvensional, sekaligus mudah dioperasikan di layar besar kelas seperti **Smart TV** maupun **tablet/mobile** di rumah.

**Play to Learn** adalah ekosistem aplikasi edukasi interaktif berbasis web **100% berbayar sejak awal** (tanpa tier gratis / free trial pada Fase 1) yang menyasar dua segmen pasar utama: **Sekolah / TK / PAUD** dan **Individu / Keluarga di Rumah**. Arsitekturnya terdiri dari **3 layer utama**:
1. **Landing Page** *(domain utama)* — memperkenalkan produk, 3 paket layanan, dan mengarahkan calon pembeli untuk **mendaftar akun terlebih dahulu lalu checkout via Xendit**.
2. **Web Utama Game Interaktif** *(subdomain terpisah)* — hanya dapat diakses oleh akun dengan status langganan **`active`**. Tampilan dan fitur menyesuaikan `plan_type` hasil pembelian (**Individu**, **Sekolah**, atau **Sekolah Pro** di Fase 2).
3. **Halaman Admin** *(subdomain/path terlindungi)* — memantau data customer (`Sekolah` / `Individu`), paket, transaksi Xendit, status langganan, dan aktivasi manual sebagai jaring pengaman.

---

# 2. Strategi Rilis 2 Fase & 3 Paket Layanan

Untuk validasi pasar (*tes ombak*) tanpa membuat pengembangan molor, produk dibagi menjadi **2 fase**:

- **Fase 1 (MVP — Rilis Pertama):** Landing Page, Registrasi & Login (`Individu` / `Sekolah`), **Checkout & Webhook Xendit Invoice API**, Web Utama Game Interaktif (**Mode Individu** & **Mode Sekolah**), dan Halaman Admin. Paket 3 tetap ditampilkan pada kartu paket sebagai **“Segera Hadir” / “Daftar Minat via WhatsApp”**.
- **Fase 2 (Ekspansi):** Mengaktifkan penuh **Paket 3 (`Sekolah Pro + Dashboard Guru`)**, yaitu manajemen daftar murid ringan dan pemantauan hasil belajar per anak.

| Aspek | **Paket 1 — Individu** *(Fase 1)* | **Paket 2 — Sekolah** *(Fase 1)* | **Paket 3 — Sekolah Pro** *(Fase 2)* |
| --- | --- | --- | --- |
| **Target Pengguna** | Orang tua / keluarga di rumah | Guru / operator TK / PAUD di kelas | Sekolah / yayasan yang butuh laporan belajar |
| **Perangkat Utama** | HP, tablet, atau TV rumah | Smart TV & tablet kelas | Smart TV, tablet kelas, & laptop guru |
| **Batas Perangkat Bersamaan** *(keputusan awal)* | Maks **`2` perangkat** | Maks **`3` perangkat** | Maks **`5` perangkat** |
| **Identitas Pemain di Game** | **1 nama panggilan anak** *(mis. “Bintang”, tanpa data pribadi sensitif; dapat diubah di Pengaturan)* | **Label sementara** (`Player 1`, `Player 2`, atau nama panggilan cepat; tanpa profil permanen) | **Daftar murid ringan** *(nama panggilan + avatar)* dikelola guru + persetujuan privasi sekolah |
| **Leaderboard** | **Global Komunitas Individu** *(anonim: nama panggilan/kode lucu + avatar maskot, tanpa email/nama asli)* | **Internal Sekolah** *(hanya skor pemain di akun sekolah itu sendiri)* | **Internal Sekolah / Kelas** + ringkasan progres per murid di Dashboard Guru |
| **Main Bareng Lokal (1 Layar)** | Opsional ringan (`Main Berdua` bergantian) | **Wajib ada** (`Player 1..N` bergantian di Smart TV) | **Wajib ada** + dapat ditugaskan per kelompok |
| **Dashboard Guru Monitoring** | Tidak ada | Tidak ada | **Ada (akses 1 pintu via PIN / Mode Guru)** |
| **Status Pembayaran** | Berbayar via **Xendit** | Berbayar via **Xendit** | Berbayar via **Xendit** *(Segera Hadir di Fase 1)* |

---

# 3. Tujuan & Sasaran (Goals)

- Menyediakan alur pembelian mandiri yang lurus dan jelas: **Buat Akun → Pilih Paket → Bayar (Xendit) → Otomatis Aktif → Main**.
- Menyediakan media belajar gamifikasi ramah anak yang mencakup **5 domain perkembangan** (*Cognitive*, *Language & Literacy*, *Numeracy*, *Creativity & Imagination*, dan *Social & Emotional*).
- Membedakan pengalaman **Individu** vs **Sekolah** dari **1 basis kode game** melalui parameter `plan_type` (bukan membangun dua aplikasi terpisah).
- Menjaga **privasi & keamanan anak**: tanpa iklan, tanpa chat teks bebas, tanpa *Game Over* menakutkan, dan leaderboard global individu bersifat anonim.
- Memusatkan pemantauan customer, paket, dan transaksi Xendit di **Halaman Admin**.

---

# 4. Pengguna & Peran (Users & Roles)

- **Pengunjung Publik:** membaca informasi produk & 3 paket di Landing Page.
- **Customer Individu (`account_type = "individual"`):** orang tua/keluarga yang membuat akun, membeli Paket Individu via Xendit, dan mendampingi anak bermain.
- **Customer Sekolah (`account_type = "school"`):** sekolah/TK/operator yang membuat akun, membeli Paket Sekolah (atau Sekolah Pro di Fase 2) via Xendit.
- **Anak / Pemain (~4–6 tahun, ekspansi 4–9 tahun):** pengguna akhir mini-game.
- **Admin (`role = "admin"`):** pengelola sistem yang memantau customer, status langganan, dan transaksi Xendit di Halaman Admin.
- **Guru *(Fase 2 — Paket 3)*:** mengakses **Dashboard Guru** melalui **PIN / Mode Guru** di dalam akun `school_pro` untuk mengelola daftar murid ringan & memantau hasil belajar.

---

# 5. Ruang Lingkup (Scope)

## 5.1 Termasuk — Fase 1 (MVP)

- **Layer 1 — Landing Page:** informasi produk, manfaat, 5 kategori game, pratinjau perangkat, daftar **3 paket** (`Individu`, `Sekolah`, `Sekolah Pro — Segera Hadir`), FAQ, tombol **`Daftar / Beli Paket`**, **`Masuk`**, dan floating WhatsApp.
- **Layer 2 — Autentikasi, Pembayaran & Web Game:**
  - Registrasi akun wajib memilih jenis akun (**`Untuk Keluarga / Rumah`** atau **`Untuk Sekolah / TK`**).
  - Login 1 form (`email` + `password`) yang otomatis mendeteksi status & `plan_type` akun.
  - **Lupa Password** (reset via tautan email) & validasi email duplikat.
  - Halaman **Pilih Paket & Checkout Xendit** (`Invoice API`: QRIS, Virtual Account, E-Wallet).
  - Halaman **Status Pembayaran** (`pending` dengan tombol **`Cek Status Pembayaran`**, `active / berhasil`, `failed / expired` dengan **`Bayar Ulang`**).
  - **Pengecekan masa aktif lembut:** dicek saat membuka app / di Beranda (tidak pernah memutus anak di tengah mini-game!). Jika habis → layar ramah **Masa Aktif Berakhir**.
  - **Web Game:** Splash (`Memuat Aset`), Gagal Memuat (`Coba Lagi`), Beranda (**Mode Individu** / **Mode Sekolah**), Daftar Permainan (5 domain), Peta Pilih Level (gaya Duolingo), Mini-Game (5 contoh kategori + Benar, Belum Tepat, Jeda), Hasil Permainan (skor, 1–3 bintang, pintasan hadiah baru), Leaderboard (**Global Anonim Individu** vs **Internal Sekolah**), Koleksi Stiker, Rak Piala, Pengaturan (suara latar/efek, info paket & perangkat, ganti/upgrade paket, logout), dan Mini Player Audio.
- **Layer 3 — Halaman Admin:** Login Admin, Dashboard ringkasan (`Total Customer`, `Aktif`, `Menunggu Pembayaran / Aktivasi`, `Berakhir`), **filter jenis akun (`Semua` / `Sekolah` / `Individu`)**, daftar & detail customer, **riwayat transaksi Xendit**, dan **tombol aktivasi manual** (jaring pengaman bila webhook terkendala).

## 5.2 Ditunda ke Fase 2 / Di Luar MVP

- **Dashboard Guru & daftar murid permanen ringan** (`Paket 3 — Sekolah Pro`).
- **Multiplayer online real-time** antar-perangkat berbeda *(MVP hanya menyediakan main bergantian lokal di 1 layar)*.
- **Integrasi auto-debit / perpanjangan otomatis berulang** *(MVP menggunakan pembayaran invoice per periode)*.
- **Aplikasi native Android/iOS** *(MVP berbasis web browser)*.
- **Chat teks bebas / fitur sosial terbuka antaranak.**

---

# 6. Keputusan Aturan Produk (Menghindari Kontradiksi)

1. **100% Berbayar Sejak Awal:** Tidak ada tombol *"Main Gratis"* pada Landing Page. CTA utama adalah **`Daftar & Pilih Paket`** dan **`Masuk`**.
2. **Satu Pintu Login, Beda Mode:** Tidak perlu memisahkan URL login Sekolah vs Individu; backend mengembalikan `account_type`, `plan_code`, dan `subscription.status`.
3. **Batas Data Anak Sesuai Paket:**
   - **Individu (`Fase 1`):** tidak mengumpulkan data pribadi anak; cukup 1 nama panggilan opsional + avatar maskot (aman untuk leaderboard global anonim).
   - **Sekolah (`Fase 1`):** tanpa profil permanen (`Player 1/2` sementara).
   - **Sekolah Pro (`Fase 2`):** daftar murid ringan *(nama panggilan + avatar)* dikelola guru + wajib centang persetujuan privasi/izin orang tua saat aktivasi kelas.
4. **Upgrade & Perpanjangan Awal:** Akun `individual` maupun `school` dapat memperpanjang atau upgrade dari **`Pengaturan → Paket Saya`**. Jika upgrade `individual` → `school`, user wajib mengisi `institution_name` saat checkout (disimpan di `payments.metadata` dan baru diterapkan ke `users` setelah **`PAID`**). Jika perpanjangan dilakukan saat paket masih aktif, **sisa hari ditumpuk** (`ends_at = current_ends_at + duration_days`) dan status **`subscriptions` tetap `active`** selama invoice baru masih `pending` *(tidak mengunci user yang masih punya masa aktif)*.
5. **Batas Perangkat (`device_sessions`):** Menghitung hanya sesi aktif (`revoked_at IS NULL AND expires_at > NOW()`): `Individu: 2`, `Sekolah: 3`, `Sekolah Pro: 5`. Sesi idle > `30 hari` otomatis kedaluwarsa, dan saat kuota penuh user dapat memilih **“Keluar dari perangkat lama”** (mengisi `revoked_at`).
6. **Jaring Pengaman Xendit:** Backend wajib mengirim `external_id` unik, mengambil **`amount_idr` langsung dari tabel `plans`** (anti-tamper), dan mengembalikan **`invoice_url` yang sama** jika masih ada invoice `pending` yang belum expired (anti-invoice ganda). Layar `pending` wajib punya **`Cek Status Pembayaran`**, dan Admin punya **`Aktifkan Manual`**.
7. **Sumber Kebenaran Data (DB + Cache Lokal):** Seluruh progres (`game_progress`), hadiah (`reward_item`), dan leaderboard (`leaderboard_entry`) disimpan di **database backend** agar sinkron antar-perangkat (dan wajib agar Leaderboard Global Individu berfungsi). **`localStorage`** hanya digunakan sebagai *cache offline sementara*.
8. **Navigasi Web Game Ramping:** Dari **`Beranda`** klik salah satu dari 5 kategori **langsung menuju `Daftar Permainan`** *(switcher 5 kategori tersedia langsung di dalam layar agar tidak perlu melewati 2 layar kategori ganda)*.

---

# 7. Kebutuhan Fungsional (Functional Requirements)

## 7.1 Pengunjung — Landing Page (Layer 1)

| ID | Kebutuhan Fungsional | Prioritas |
| --- | --- | --- |
| **LND-1** | Menampilkan penjelasan produk, manfaat, 5 kategori perkembangan, dan cara kerja (4 langkah: Daftar → Pilih Paket → Bayar → Main). | **Wajib** |
| **LND-2** | Menampilkan perbandingan **3 paket** (`Individu`, `Sekolah`, `Sekolah Pro — Segera Hadir`) beserta perbedaan utamanya. | **Wajib** |
| **LND-3** | Menyediakan CTA **`Daftar / Beli Paket`**, **`Masuk`**, dan tombol floating **WhatsApp**. | **Wajib** |
| **LND-4** | Responsif pada desktop (`1440px`), tablet (`1024px`), dan mobile (`390px`). | **Penting** |
| **LND-5** | Menampilkan FAQ terkait pembayaran Xendit, jenis akun, batas perangkat, dan keamanan anak. | **Penting** |

## 7.2 Akun, Pembayaran Xendit & Akses (Layer 2)

| ID | Kebutuhan Fungsional | Prioritas |
| --- | --- | --- |
| **ACC-1** | Pengguna wajib memilih jenis akun saat mendaftar: **`Untuk Keluarga / Rumah` (`individual`)** atau **`Untuk Sekolah / TK` (`school`)**, lalu mengisi field sesuai pilihan (validasi email duplikat). | **Wajib** |
| **ACC-2** | Login 1 form (`email` + `password`) mendeteksi `subscription.status` + `pending_payment`: `active` → Splash/Beranda *(tetap bisa main walau ada invoice perpanjangan `pending`)*; `inactive`/`expired` + ada `pending_payment` → Status Pending; `inactive` → Pilih Paket; `expired` → Masa Aktif Berakhir. | **Wajib** |
| **ACC-3** | Tersedia alur **`Lupa Password`** via email reset agar pelanggan berbayar tidak terkunci. | **Wajib** |
| **PAY-1** | Pengguna dapat memilih paket sesuai jenis akun (atau upgrade) lalu diarahkan ke **Xendit Invoice Checkout** (`QRIS / VA / E-Wallet`). | **Wajib** |
| **PAY-2** | Backend memverifikasi **Webhook Xendit (`PAID`)** secara aman (validasi callback token) untuk mengubah status langganan menjadi `active` dan mencatat `starts_at`/`ends_at`. | **Wajib** |
| **PAY-3** | Layar **`pending`** menyediakan tombol **`Cek Status Pembayaran`**; layar **`failed/expired`** menyediakan tombol **`Bayar Ulang`**. | **Wajib** |
| **ACC-4** | Sistem membatasi jumlah sesi perangkat aktif sesuai paket (`2` / `3` / `5`) dan memberi opsi keluar dari perangkat lama. | **Penting** |

## 7.3 Web Utama Game Interaktif (Layer 2)

| ID | Kebutuhan Fungsional | Prioritas |
| --- | --- | --- |
| **GAM-1** | Splash dengan maskot, wordmark, loading bar (`Memuat Aset`), dan state **Gagal Memuat** (`Coba Lagi`, tanpa istilah teknis). | **Wajib** |
| **GAM-2** | **Beranda menyesuaikan paket:** Mode Sekolah menampilkan akses cepat **`Siapa yang bermain?` (`Player 1/2/nama sementara`)**; Mode Individu menampilkan **nama panggilan akun anak**. | **Wajib** |
| **GAM-3** | Klik kategori dari Beranda langsung membuka **Daftar Permainan** kategori tersebut (dilengkapi tab switcher ke 4 kategori lain). | **Wajib** |
| **GAM-4** | **Peta Pilih Level** gaya Duolingo: selesai (warna hijau + 1–3 bintang aset DS), terbuka (kuning + `MAIN DI SINI!`), terkunci (ikon gembok coklat). | **Wajib** |
| **GAM-5** | Setiap instruksi penting dan umpan balik memiliki tombol/ikon **Suara (`Bacakan`)**. | **Wajib** |
| **PLY-1** | Mini-game 5 kategori dengan kerangka konsisten: Jeda, progres soal, maskot pendamping di kiri (layer atas + Speech Bubble berborder `#4A2B04`), area main besar. | **Wajib** |
| **PLY-2** | Umpan balik positif (perayaan bintang) untuk benar, dan dorongan lembut (**`Yuk Coba Lagi!`**) tanpa *Game Over* atau silang merah menakutkan. | **Wajib** |
| **PLY-3** | Overlay Jeda: `Lanjut`, `Ulangi`, `Kembali ke Beranda`. | **Wajib** |
| **PLY-4** | Layar **Hasil Permainan**: skor, 1–3 bintang, pintasan hadiah baru (stiker/piala terbuka), tombol **`Main Lagi`**, **`Level Berikutnya`**, dan **`Kembali ke Level`**. | **Wajib** |
| **PLY-5** | **Leaderboard sesuai paket:** `Sekolah` menampilkan skor internal akun sekolah; `Individu` menampilkan leaderboard global anonim antar-akun individu (+ state kosong). | **Wajib** |
| **PLY-6** | Koleksi Stiker, Rak Piala, Pengaturan (suara latar, efek suara, info paket/perangkat, upgrade, logout + konfirmasi), dan Mini Player Audio. | **Penting** |
| **PLY-7** | Pengecekan masa aktif dilakukan **saat membuka game / di Beranda** (tidak memutus anak di tengah mini-game). | **Wajib** |

## 7.4 Admin Panel (Layer 3)

| ID | Kebutuhan Fungsional | Prioritas |
| --- | --- | --- |
| **ADM-1** | Login/Logout Admin terlindungi; akses ditolak untuk role non-Admin; koneksi gagal menampilkan tombol **`Coba Lagi`**. | **Wajib** |
| **ADM-2** | Dashboard KPI: `Total Customer`, `Aktif`, `Menunggu Pembayaran / Aktivasi`, `Berakhir`, plus daftar tindak lanjut. | **Wajib** |
| **ADM-3** | Halaman **`Customer`**: tabel lengkap dengan **filter `Semua` / `Sekolah` / `Individu`** dan status langganan, pencarian, detail, **riwayat transaksi Xendit**, serta **`Aktifkan Manual`**. | **Wajib** |
| **ADM-4** | Modal **`Konfirmasi Hapus`** sebelum menghapus data customer/akun. | **Wajib** |

## 7.5 Dashboard Guru — Fase 2 (`Paket 3: Sekolah Pro`)

| ID | Kebutuhan Fungsional | Prioritas |
| --- | --- | --- |
| **TCH-1** | Akses terlindungi via **PIN / Mode Guru** di dalam akun `school_pro`. | **Fase 2** |
| **TCH-2** | Kelola **daftar murid ringan** *(nama panggilan + avatar, tanpa data pribadi sensitif)* yang dapat dipilih anak saat bermain. | **Fase 2** |
| **TCH-3** | Ringkasan hasil belajar per murid & per 5 domain perkembangan (jumlah bintang, level terakhir, aktivitas bermain). | **Fase 2** |

---

# 8. Alur Pengguna Utama (Key User Flows)

```text
Landing Page
  ├── [Beli / Daftar] → Pilih Jenis Akun (Sekolah / Individu) → Form Daftar
  │                        → Halaman Pilih Paket & Checkout → Xendit Invoice
  │                        → [Webhook PAID / Cek Status] → Aktif → Splash → Beranda
  └── [Masuk] → Login (Email & Password)
                   ├── active   → Splash → Beranda (Mode ikut plan_type; tetap jalan walau ada invoice perpanjangan)
                   ├── inactive/expired + pending_payment → Status Pending (Cek Status / Lanjutkan Bayar)
                   ├── inactive → Pilih Paket & Checkout
                   └── expired  → Masa Aktif Habis (Perpanjang via Xendit)

Web Game (active)
  Beranda → Daftar Permainan (5 Kategori) → Peta Pilih Level
          → Mini-Game (5 Soal) → Hasil Permainan (1–3 Bintang + Notif Hadiah Baru)
          → Level Berikutnya / Main Lagi / Kembali ke Level
```

---

# 9. Model Data, ERD & Alur Transaksi (High-Level)

## 9.1 Diagram Relasi Data (ERD)

```mermaid
erDiagram
    users ||--o| subscriptions : "1 status aktif"
    plans ||--o{ subscriptions : "acuan paket"
    users ||--o{ payments : "riwayat invoice"
    plans ||--o{ payments : "harga server"
    users ||--o{ device_sessions : "batas 2/3/5"
    users ||--o{ password_resets : "reset password"
    users ||--o{ leaderboard_entry : "skor"
    users ||--o{ game_progress : "progres bintang"
    users ||--o{ reward_item : "stiker & piala"
    users ||--o{ students : "Fase 2: murid"

    users {
        uuid id PK
        string email UK
        string password_hash
        string role "customer | admin"
        string account_type "individual | school"
        string name
        string institution_name "nullable"
        string phone
        string nickname "safe display"
        string avatar_key
        bool is_active
        string teacher_pin_hash "nullable, Fase 2"
        timestamp created_at
    }
    plans {
        string code PK "individual | school | school_pro"
        string name
        int price_idr
        int duration_days
        int max_devices
        bool is_available
    }
    subscriptions {
        uuid user_id PK,FK
        string plan_code FK
        string status "inactive | active | expired"
        timestamp starts_at
        timestamp ends_at
        string verified_by "xendit | manual_admin"
        timestamp updated_at
    }
    payments {
        uuid id PK
        uuid user_id FK
        string plan_code FK
        string external_id UK
        string xendit_invoice_id UK
        string invoice_url
        int amount_idr
        string payment_method "QRIS | VA | EWALLET"
        string status "pending | paid | expired | failed"
        json metadata "nullable: target_account_type, institution_name"
        timestamp expires_at
        timestamp paid_at
        json raw_webhook
        timestamp created_at
    }
    device_sessions {
        uuid id PK
        uuid user_id FK
        string session_token_hash UK
        string device_label
        timestamp last_active_at
        timestamp expires_at
        timestamp revoked_at
        timestamp created_at
    }
    password_resets {
        uuid id PK
        uuid user_id FK
        string token_hash UK
        timestamp expires_at
        timestamp used_at
        timestamp created_at
    }
    leaderboard_entry {
        uuid id PK
        uuid user_id FK
        string scope "global_individual | school_internal"
        string period_key "mis. 2027-W01"
        string display_name
        string avatar_key
        int best_score
        int total_stars
        timestamp updated_at
    }
    game_progress {
        uuid id PK
        uuid user_id FK
        string student_key "default 'account' | student_id Fase 2"
        string game_key
        int level
        int best_stars
        timestamp completed_at
    }
    reward_item {
        uuid id PK
        uuid user_id FK
        string student_key "default 'account' | student_id Fase 2"
        string type "sticker | trophy"
        string item_key
        timestamp unlocked_at
    }
    students {
        uuid id PK
        uuid school_user_id FK
        string nickname
        string avatar_key
        timestamp consent_checked_at
    }
```

## 9.2 Aturan Constraint & Kunci Integritas Data

| Tabel | Aturan / Constraint Wajib | Tujuan |
| --- | --- | --- |
| **`subscriptions`** | `PRIMARY KEY (user_id)` *(1 baris per akun)*; status hanya `inactive \| active \| expired`. Status `pending` **tidak** menimpa `active` — dicek dari tabel `payments`! | Mencegah perpanjangan awal mengunci user yang masih punya masa aktif. |
| **`payments`** | `UNIQUE (external_id)` & `UNIQUE (xendit_invoice_id)`. Saat checkout, cek dulu apakah ada baris `pending` yang belum expired; jika ada, kembalikan `invoice_url` yang sama. | Anti-invoice ganda & aman dari klik Bayar berulang. |
| **`payments` → `subscriptions`** | Aktivasi saat Webhook `PAID` atau `Cek Status` wajib di dalam **DB transaction + row lock (`FOR UPDATE`)**, hanya jika `payments.status == 'pending'`. | *Idempotent* — webhook terkirim ulang atau klik `Cek Status` bersamaan **tidak** menambah masa aktif dua kali. |
| **`device_sessions`** | Sesi aktif = `revoked_at IS NULL AND expires_at > NOW()`. Idle > 30 hari otomatis kedaluwarsa. | Mencegah user terkunci saat HP lama hilang / ganti browser. |
| **`leaderboard_entry`** | Partial unique index: `global_individual` → **`UNIQUE(user_id, period_key)`**; `school_internal` → **`UNIQUE(user_id, period_key, display_name)`**. | Anti-spam 1 akun mendominasi leaderboard global, namun `Player 1`, `Player 2`, dst. di 1 sekolah tetap tercatat terpisah. |
| **`game_progress`** | **`UNIQUE(user_id, student_key, game_key, level)`** *(pakai `'account'` untuk Fase 1, bukan `NULL`)*. | Mencegah duplikasi baris progres bintang & siap dipakai Fase 2. |
| **`reward_item`** | **`UNIQUE(user_id, student_key, type, item_key)`**. | Membuka stiker/piala bersifat *idempotent*. |

## 9.3 Ringkasan Alur API Inti (Fase 1)

| Endpoint | Fungsi |
| --- | --- |
| `POST /auth/register` | Buat akun (`individual`/`school`), cek email duplikat, buat baris `subscriptions (status='inactive')`. |
| `POST /auth/login` | Validasi kredensial & batas `device_sessions`, kembalikan `account_type`, `subscription`, & `pending_payment` (jika ada). |
| `POST /auth/forgot-password` & `POST /auth/reset-password` | Buat & verifikasi token `password_resets` (`token_hash`, kedaluwarsa 1 jam). |
| `POST /devices/:id/revoke` | Keluarkan perangkat lama saat batas kuota perangkat penuh. |
| `POST /payments/checkout` | Ambil harga dari `plans` (server-side), reuse invoice `pending` bila masih berlaku, atau panggil **Xendit Invoice API**. |
| `POST /payments/webhook/xendit` | Verifikasi `x-callback-token`, cek `paid_amount >= amount_idr`, transaksi *idempotent* `pending → paid`, apply `metadata` (jika upgrade `school`), *stack* `ends_at`. |
| `POST /payments/:id/refresh` | Fallback tombol **`Cek Status Pembayaran`** (poll status invoice langsung ke Xendit dengan logika transaksi yang sama). |
| `GET /game/state` · `POST /game/progress` | Sinkronisasi bintang, level, stiker/piala, dan `leaderboard_entry` ke database (cache di `localStorage`). |
| `GET /admin/customers` · `GET /admin/payments` · `POST /admin/subscriptions/:userId/activate` | Filter `Semua/Sekolah/Individu`, audit invoice Xendit, & jaring pengaman aktivasi manual Admin. |

*(Field `teacher_pin_hash` & tabel `students` baru diaktifkan pada Fase 2.)*

---

# 10. Kebutuhan Non-Fungsional & Keamanan

- **Keamanan Xendit:** Webhook Xendit wajib memverifikasi `x-callback-token`, bersifat *idempotent* (tidak mengaktifkan ganda jika webhook terkirim ulang), dan kunci API rahasia **hanya berada di backend** (tidak pernah di frontend).
- **Otorisasi Role & Isolasi Data:** Leaderboard sekolah hanya mengembalikan data milik `user_id` sekolah itu sendiri; data Admin hanya dapat diakses `role = "admin"`.
- **Responsivitas & Ramah Anak:** Sesuai [`DESIGN.md`](./DESIGN.md) (`Fredoka Bold` + `Nunito`, border seragam `2 px`, target sentuh `≥ 64 px` TV/tablet & `≥ 48 px` mobile, tanpa `:hover`, tanpa *Game Over*).
- **Performa:** Aset WebP terkompresi dari `design/assets-web/` (`248` aset sudah lengkap).
- **Privasi Data Anak:** Tidak ada chat teks bebas, tidak ada email/nama asli di leaderboard global, dan wajib persetujuan privasi sekolah pada Fase 2 (`students`).

---

# 11. Integrasi Pihak Ketiga

| Layanan | Fungsi | Fase |
| --- | --- | --- |
| **Xendit (Invoice API + Webhook)** | Pembayaran otomatis (QRIS, Virtual Account, E-Wallet) untuk ketiga paket. | **Fase 1** |
| **Google Fonts (`Fredoka`, `Nunito`)** | Tipografi seragam seluruh 3 layer (termasuk Admin). | **Fase 1** |
| **Audio Engine (Web Audio / Howler.js)** | Musik latar, efek suara, nada xylophone, & panduan instruksi suara. | **Fase 1** |
| **Email Service (SMTP / Resend)** | Reset password, konfirmasi akun, dan kwitansi pembayaran. | **Fase 1** |
| **WhatsApp Business / Link** | Bantuan pembelian, minat Paket 3, dan dukungan aktivasi. | **Fase 1** |

---

# 12. Pertanyaan Terbuka / TBD (Sisa Kecil Sebelum Coding)

- **Nama Merek & Domain Final:** nama resmi produk, domain utama, subdomain game, dan subdomain admin.
- **Nominal Harga & Durasi 3 Paket:** harga final & pilihan periode (bulanan / semesteran / tahunan) untuk `Individu`, `Sekolah`, dan estimasi `Sekolah Pro`.
- **Stack Backend & Database:** pilihan teknologi untuk auth, REST API, penyimpanan data, dan webhook Xendit (mis. Laravel, Node/Express, Supabase, dll.) + hosting.
- **Prioritas Urutan Mini-Game Fase 1:** daftar mana dari **75 mini-game MVP** di [`docs/game-catalog.md`](./docs/game-catalog.md) yang dirilis pada gelombang pertama.
- **Timeline Peluncuran Fase 1** & **metrik sukses *tes ombak*** (mis. target jumlah pendaftar & konversi bayar `Individu` vs `Sekolah`).

---

# 13. Glosarium

- **`account_type`:** jenis akun customer saat daftar (`individual` / `school`).
- **`plan_code`:** paket yang dibeli (`individual`, `school`, `school_pro`).
- **Xendit Invoice API:** layanan link pembayaran terkelola dari Xendit (QRIS, VA, E-Wallet) dengan notifikasi status otomatis via webhook.
- **Webhook Idempotent:** endpoint backend yang aman menerima notifikasi ulang tanpa menggandakan aktivasi/saldo.
- **Main Bareng Lokal:** bermain bergantian 2+ pemain pada 1 perangkat yang sama (bukan multiplayer daring real-time).

---

_Dokumen `v0.2` ini menyatukan seluruh keputusan produk terbaru agar selaras antara bisnis, desain FigCraft, dan pengembangan teknis._
