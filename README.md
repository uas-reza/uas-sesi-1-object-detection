# Ujian Akhir Semester (UAS) — Sesi 1: High-Availability Edge AI Object Detection Cluster & Secure Cloud Gateway

**Waktu Pengerjaan:** 1 Hari (Kelompok 2–3 Orang)  
**Target Pengumpulan:** Link Repository GitHub Organization Kelompok + Laporan Teknis Kelompok (PDF)
**Nama:** Reza Ahmad Fauzi
**NIM:** 2505110030
---

## 1. Latar Belakang & Tugas

Kelompokmu (2–3 mahasiswa) diminta membangun sistem **Deteksi Objek berbasis Edge AI dengan ketersediaan tinggi (*High-Availability Hybrid Cloud–Edge*)** berstandar produksi agar dapat diakses pengguna dari HP tanpa VPN, tetap tahan terhadap kegagalan salah satu worker, serta terlindungi dari spam maupun akses admin ilegal:

- **NVIDIA Jetson AGX Xavier (`aarch64`)** di laboratorium berperan sebagai **Multi-Replica Edge AI Cluster** yang menjalankan minimal **2 *container worker* deteksi objek (`edge-ai-1` & `edge-ai-2`, ONNX Runtime / OpenCV)** di belakang **Nginx Load Balancer internal** di Jetson, serta berbagi satu penyimpanan riwayat statistik deteksi secara persisten (*shared volume*).
- **Microsoft Azure VPS (`x86_64`)** berperan sebagai **Dashboard Publik & Security Gateway** berprotokol **HTTPS** yang menerapkan pembatasan laju permintaan (*rate limiting*), mengunci fitur pengelolaan/reset & ekspor statistik admin dengan autentikasi web, meneruskan unggahan foto ke klaster Jetson lewat VPN privat dengan menyisipkan token otorisasi internal, serta menampilkan hasil deteksi beserta *worker node* yang memprosesnya.

Repository *starter* ini hanya berisi kode aplikasi mentah dan model AI-nya—tanpa `Dockerfile`, `docker-compose.yml`, konfigurasi Nginx, maupun `.env`. Baca dulu kode aplikasinya untuk mengetahui port, *endpoint*, serta variabel lingkungan yang dibutuhkan (termasuk pengenal *worker*), lalu bangun seluruh infrastrukturnya dari nol secara kolaboratif.

### Struktur Folder Starter

```text
├── edge-ai/
│   ├── app.py
│   ├── detector.py
│   ├── requirements.txt
│   └── models/
│       ├── download_model.py
│       └── yolov8n.onnx
└── dashboard/
    ├── app.py
    ├── requirements.txt
    └── templates/
        ├── index.html
        └── admin.html
```

---

## 2. Target Infrastruktur yang Wajib Dicapai

1. **Kolaborasi GitHub Organization, Multi-User Jetson dari Nol (Tanpa Flashing), & Manajemen Memori Cloud:**
   - Buatlah satu **GitHub Organization** untuk kelompokmu lalu *fork* repository *starter* ini ke dalam Organization tersebut. Setiap anggota kelompok (2–3 orang) **wajib berkontribusi aktif** menggunakan branch terpisah masing-masing dan menggabungkannya via **Pull Request (PR)** ke branch `main` (pengumpulan dengan *commit* hanya dari 1 akun tidak diterima).
   - Tanpa melakukan *flashing* ulang OS, akses unit Jetson secara *headless* melalui akun lab dasar, lalu lakukan **pembersihan awal (*clean-slate reset*)** dari sisa sesi sebelumnya: hentikan & hapus seluruh *container*/volume Docker lama, reset aturan UFW ke kondisi awal, dan pastikan VPN Tailscale sebelumnya sudah *logout*. Setelah bersih, buat akun Linux tersendiri untuk **setiap anggota kelompok (`uas-NIM1`, `uas-NIM2`, dst.)** dan masukkan seluruhnya ke grup `sudo` serta `docker`, lalu pasang *SSH public key* masing-masing anggota dari laptop masing-masing.
   - Pada VM Azure (yang hanya memiliki RAM 1 GiB), buat dan aktifkan **Linux Swap minimal 2 GB secara permanen** (`/etc/fstab`) agar tetap aktif setelah VM di-*reboot* dan mencegah sistem kehabisan memori.

2. **Keamanan Berlapis (*Zero-Trust*, HTTPS, Rate Limit, Basic Auth, & Token Internal):**
   - Matikan login SSH memakai *password* serta matikan login `root` di kedua server (hanya autentikasi *SSH Key* yang boleh diterima; pada Jetson gunakan file konfigurasi *drop-in* seperti `/etc/ssh/sshd_config.d/99-uas.conf` agar mudah dipulihkan di akhir sesi).
   - Amankan domain publik Azure (`uas-kelompok.<region>.cloudapp.azure.com`) menggunakan **HTTPS (`443/tcp`)** dengan sertifikat SSL *self-signed*, dan atur agar setiap akses ke `http://` (port `80`) otomatis dialihkan (`301 Redirect`) ke `https://`.
   - *Firewall* di Azure (NSG & OS) hanya boleh membuka port SSH, HTTP, dan HTTPS.
   - *Firewall* di **Jetson** wajib menerapkan aturan ketat per-IP: trafik HTTP ke Nginx Load Balancer di Jetson **hanya boleh diizinkan masuk dari alamat IP VPN milik VM Azure saja** (akses HTTP langsung ke Jetson dari laptop anggota kelompok di VPN yang sama harus ditolak!). Seluruh port aplikasi *backend* (*dashboard* maupun *replica worker*) di kedua server sama sekali tidak boleh terekspos ke host/publik.
   - Konfigurasikan Nginx di Azure agar:
     - Menyisipkan *secret header* internal (`X-Edge-Token`) yang cocok dengan nilai `.env` di seluruh *worker* Jetson sehingga *request* tanpa token ditolak.
     - Menerapkan **Rate Limiting** (maksimal 2 permintaan/detik per IP, kelebihan wajib ditolak dengan status **`429`**).
     - Mengunci halaman **`/admin`** beserta *endpoint* **`/api/stats/reset`** dan **`/api/stats/export`** menggunakan **HTTP Basic Auth**, sementara halaman utama `/` dan unggahan deteksi `/api/detect` tetap terbuka untuk publik.

3. **High-Availability Multi-Replica Container, Load Balancing, & Shared Persistence:**
   - Semua *container* dibangun dari repository GitHub Organization milik kelompok. Di dalam `Dockerfile`, aplikasi Python wajib dijalankan menggunakan *production server* (bukan *development server* bawaan) dan berjalan sebagai **user non-root** di dalam *container*.
   - Pada Jetson, jalankan minimal **2 *replica container* `edge-ai` (`edge-ai-1` & `edge-ai-2`)** di belakang Nginx Load Balancer internal pada jaringan Docker privat yang sama. Kedua *replica* wajib menggunakan **satu *shared persistent volume*** yang sama sehingga riwayat deteksi serta penghitung beban per *worker* tersinkronisasi rapi dan tidak rusak saat akses konkuren.
   - Pasang konfigurasi *healthcheck* pada seluruh *container* aplikasi, tambahkan *header* respons publik **`X-UAS-Group: Kelompok X - NIM1, NIM2, NIM3`**, pastikan server sanggup menerima unggahan foto minimal **5 MB**, dan atur agar seluruh layanan pulih otomatis saat *crash* maupun setelah perangkat di-*reboot*. File `.env`, file kredensial *Basic Auth*, sertifikat/private key SSL, dan folder data lokal dilarang keras masuk ke GitHub.

4. **Penghematan Sumber Daya & Pemulihan Unit Lab di Akhir Sesi:**
   - Setelah seluruh pengujian dan pengambilan bukti selesai: hentikan VM Azure hingga berstatus *deallocated*; sedangkan pada Jetson, hentikan seluruh *container* Docker milikmu, hapus file *drop-in* *hardening* SSH (`/etc/ssh/sshd_config.d/99-uas.conf`) lalu *reload* layanan `ssh`, reset UFW agar akses SSH LAN akun lab dasar kembali terbuka untuk sesi berikutnya, serta *logout* VPN Tailscale.

---

## 3. Pengujian & Bukti yang Harus Disajikan di Laporan

Sajikan bukti (*screenshot* beserta analisis teknisnya) untuk seluruh skenario berikut:

1. **Kolaborasi GitHub PR, Multi-User Jetson (`uas-NIM`), Swap Cloud, & SSH Hardening:** Bukti riwayat Pull Request ter-merge dari seluruh anggota di GitHub Organization, bukti pembersihan awal Jetson (Docker, UFW, dan Tailscale bersih) serta login SSH masing-masing akun anggota (`uas-NIM1`, `uas-NIM2`, dst.), bukti Swap 2 GB aktif permanen di Azure (`free -h` & `/etc/fstab`), bukti seluruh *container* berjalan sebagai *user non-root*, serta bukti login SSH memakai *password* ditolak di kedua server.
2. **HTTPS Redirect, Multi-Worker Load Balancing, & Deteksi Objek Publik (> 2 MB):** Bukti akses `http://` otomatis dialihkan ke `https://` beserta *header* `X-UAS-Group`, lalu unggah beberapa foto secara bergantian (**minimal salah satunya > 2 MB**) dari HP anggota (kuota seluler, tanpa VPN) hingga tampil gambar hasil deteksi objek dari Jetson (`aarch64`, kernel `tegra`) **dan terbukti beban terbagi ke `edge-ai-1` maupun `edge-ai-2`** pada indikator *worker node* & statistik.
3. **Uji Keamanan Berlapis (Zero-Trust Firewall, Token, Rate Limit `429`, & Basic Auth `401`→`200`):**
   - Buktikan akses HTTP ke IP VPN Jetson dari **Azure berhasil (`200 OK`)**, sedangkan akses HTTP langsung ke IP VPN Jetson dari **laptop anggota kelompok ditolak *firewall* Jetson**, akses ke Jetson tanpa `X-Edge-Token` ditolak (`401`), dan port *backend* tertutup di kedua server.
   - Kirim 15 permintaan cepat beruntun ke `https://uas-kelompok...` dan buktikan kelebihan trafik diblokir dengan **`429`**.
   - Buktikan `/admin` dan `/api/stats/reset` menolak akses tanpa login (`401`) dan berhasil terbuka/berjalan dengan kredensial *Basic Auth* (`200`).
4. **Uji High-Availability (*Zero-Downtime Worker Kill*) & *Full Reboot* Persistensi:**
   - Saat salah satu anggota melakukan *upload* foto dari HP, matikan paksa (`docker kill`) salah satu *worker* (`edge-ai-1`)—buktikan sistem **tetap merespons `200 OK` (*zero-downtime*)** melalui `edge-ai-2` dan `edge-ai-1` kembali `healthy` secara otomatis.
   - Lanjutkan dengan *reboot* unit Jetson secara penuh dan buktikan seluruh *stack* kembali `healthy` otomatis **serta seluruh riwayat statistik dan hitungan *worker* pada *shared volume* tidak hilang**.
5. **Benchmark Beban Konkuren & Eksperimen Mode Daya:** Lakukan unggahan foto secara bersamaan dari 2–3 anggota kelompok, lalu bandingkan waktu inferensi (`ms`), jumlah *core* CPU aktif, suhu, dan daya Jetson (`sudo tegrastats`) antara mode daya bawaan vs mode performa penuh (`MAXN`).
6. **Penutupan & Reset Lab:** Bukti Azure VM berstatus *deallocated*, serta pada Jetson bukti VPN sudah di-*logout* dan akses SSH dasar / UFW telah direset untuk sesi berikutnya.

---

## 4. Pertanyaan Analisis (Wajib Dijawab di Akhir Laporan)

1. Mengapa menjalankan proses di dalam *container* Docker sebagai `root` berbahaya di lingkungan produksi? Selain itu, ketika **dua *container worker non-root* (`edge-ai-1` & `edge-ai-2`)** menulis ke **satu *shared persistent volume*** yang sama, masalah *permission* dan *race condition* apa yang dapat terjadi, serta bagaimana cara menanganinya dengan aman?
2. Jelaskan mekanisme *load balancing* dan *passive healthcheck / failover* pada *upstream* Nginx di Jetson sehingga matinya `edge-ai-1` di tengah trafik tidak memunculkan error **`502 Bad Gateway`** ke pengguna! Jelaskan pula perbedaan penyebab **`502 Bad Gateway`**, **`504 Gateway Timeout`**, dan **`413 Request Entity Too Large`** beserta cara melacaknya lewat *log*.
3. Bandingkan peran keempat lapisan pengamanan yang kelompokmu bangun (**Zero-Trust UFW per-IP**, **`X-Edge-Token`**, **Nginx Rate Limiting `429`**, dan **HTTP Basic Auth `401`**)—ancaman spesifik apa yang dicegah masing-masing lapisan dan mengapa satu lapisan saja tidak cukup?
4. Berdasarkan hasil *benchmark* beban konkuren multi-anggota (angka `ms`, suhu SoC, dan daya mW), mode daya Jetson mana yang paling optimal untuk operasional klaster 24 jam nonstop di lapangan? Jelaskan alasan teknisnya.

---

## 5. Bobot Penilaian & Pengumpulan

- **Kolaborasi GitHub Organization (PR Tiap Anggota) & Hardening Infrastruktur (Multi-User `uas-NIM`, Swap, Non-Root Docker, SSH, HTTPS Redirect, Zero-Trust Firewall):** 30%
- **Integrasi Cluster Edge AI Multi-Replica (`edge-ai-1` & `edge-ai-2`) ↔ Gateway Azure (Upload > 2 MB, `X-Edge-Token`, Rate Limit `429`, Basic Auth `/admin`):** 35%
- **Uji High-Availability (*Zero-Downtime Worker Crash*), *Reboot* Persistensi *Shared Volume*, & Benchmark Konkuren Mode Daya:** 20%
- **Kedalaman Analisis Laporan Kelompok (Tabel Pembagian Tugas), Jawaban 4 Pertanyaan, & Penutupan Wajib (*Deallocate* & *Reset Lab*):** 15%

Kumpulkan laporan kelompok dalam format **PDF** (cantumkan link repo GitHub Organization serta tabel pembagian tugas & kontribusi PR tiap anggota di halaman awal) ke Google Drive menggunakan akun students UNNES pada folder **`UAS_Sesi1_KelompokX_NIMKetua_NamaKetua`** maksimal **1 hari** setelah sesi dimulai.
