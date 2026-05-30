# Product Requirements Document (PRD)
# Sistem Monitoring Penyewaan Rusunawa

---

## 1. Informasi Umum

| Field | Detail |
|-------|--------|
| **Nama Produk** | Sistem Monitoring Penyewaan Rusunawa (SIMOR) |
| **Versi Dokumen** | 1.0 |
| **Tanggal** | 28 Mei 2026 |
| **Status** | Draft / Referensi |
| **Stakeholder** | Pengelola Rusunawa, PT KIMA, Penghuni |

---

## 2. Latar Belakang

Rumah Susun Sederhana Sewa (Rusunawa) KIMA merupakan hunian yang dikelola oleh PT KIMA (Kawasan Industri Makassar). Saat ini, pengelolaan dan monitoring penyewaan Rusunawa masih dilakukan menggunakan Microsoft Excel oleh Divisi Bisnis Operasional PT KIMA. Metode ini menimbulkan berbagai kendala, antara lain:

- Kesulitan monitoring status hunian (terisi/kosong) secara real-time
- Keterlambatan pembayaran sewa yang tidak terdeteksi dini
- Data penghuni yang tersebar di banyak file dan tidak terintegrasi
- Proses administrasi yang lambat dan rawan kesalahan input manual
- Kurangnya transparansi dan akuntabilitas dalam pengelolaan

Oleh karena itu, Divisi Bisnis Operasional PT KIMA ingin melakukan digitalisasi dengan membangun sebuah sistem informasi yang dapat mempermudah pekerjaan pengelolaan penyewaan Rusunawa, sehingga proses monitoring menjadi lebih efisien, akurat, dan terintegrasi.

---

## 3. Tujuan Produk

### 3.1 Tujuan Utama
- Menyediakan platform digital terpusat untuk monitoring seluruh aktivitas penyewaan Rusunawa
- Meningkatkan efisiensi pengelolaan unit hunian
- Memastikan transparansi dan akuntabilitas pengelolaan keuangan sewa

### 3.2 Tujuan Spesifik
- Memantau status okupansi setiap unit secara real-time
- Mengelola data penghuni secara terstruktur
- Mengotomasi proses penagihan dan pencatatan pembayaran sewa
- Menyediakan laporan dan analitik untuk pengambilan keputusan
- Memfasilitasi proses pendaftaran dan perpanjangan sewa

---

## 4. Target Pengguna

| Persona | Deskripsi | Kebutuhan Utama |
|---------|-----------|-----------------|
| **Admin/Pengelola Rusunawa** | Staf yang mengelola operasional harian | Dashboard monitoring, manajemen penghuni, penagihan |
| **Divisi Bisnis Operasional PT KIMA** | Pengambil keputusan dan pengawas pengelolaan | Laporan, analitik, overview performa |
| **Penghuni** | Penyewa unit Rusunawa | Cek tagihan, riwayat pembayaran, pengajuan keluhan |

---

## 5. Ruang Lingkup Fitur

### 5.1 Modul Manajemen Unit

| Fitur | Deskripsi | Prioritas |
|-------|-----------|-----------|
| Katalog Unit | Database seluruh unit dengan detail (lantai, tipe, luas, fasilitas) | P0 (Must Have) |
| Status Unit | Tracking status: Tersedia, Terisi, Maintenance, Reserved | P0 |
| Denah Interaktif | Visualisasi denah gedung dengan status per unit (warna-warni) | P1 (Should Have) |
| Riwayat Unit | Log histori penghuni dan perawatan per unit | P1 |

### 5.2 Modul Manajemen Penghuni

| Fitur | Deskripsi | Prioritas |
|-------|-----------|-----------|
| Registrasi Penghuni | Form pendaftaran calon penghuni dengan upload dokumen | P0 |
| Verifikasi Data | Workflow verifikasi kelengkapan dan keabsahan dokumen | P0 |
| Profil Penghuni | Data lengkap penghuni (KTP, KK, penghasilan, pekerjaan) | P0 |
| Kontrak Sewa | Pembuatan dan manajemen kontrak digital | P0 |
| Perpanjangan Sewa | Proses perpanjangan dengan notifikasi otomatis | P1 |
| Mutasi/Pindah | Proses pindah unit atau keluar | P1 |

### 5.3 Modul Pembayaran & Keuangan

| Fitur | Deskripsi | Prioritas |
|-------|-----------|-----------|
| Penagihan Otomatis | Generate tagihan bulanan secara otomatis | P0 |
| Pencatatan Pembayaran | Input pembayaran manual atau integrasi payment gateway | P0 |
| Riwayat Pembayaran | Histori transaksi per penghuni | P0 |
| Denda Keterlambatan | Kalkulasi otomatis denda sesuai aturan | P1 |
| Notifikasi Jatuh Tempo | Pengingat via SMS/WhatsApp/Email sebelum & sesudah jatuh tempo | P0 |
| Rekap Keuangan | Laporan penerimaan, tunggakan, dan proyeksi | P1 |

### 5.4 Modul Monitoring & Dashboard

| Fitur | Deskripsi | Prioritas |
|-------|-----------|-----------|
| Dashboard Utama | Overview okupansi, pendapatan, tunggakan | P0 |
| Monitoring Real-time | Status terkini seluruh unit dan pembayaran | P0 |
| Alert & Notifikasi | Peringatan untuk tunggakan, kontrak habis, dll | P0 |
| Grafik & Statistik | Visualisasi tren okupansi, pendapatan per bulan | P1 |
| Peta/Denah Status | Visualisasi status unit dalam bentuk layout gedung | P2 (Nice to Have) |

### 5.5 Modul Pelaporan

| Fitur | Deskripsi | Prioritas |
|-------|-----------|-----------|
| Laporan Okupansi | Tingkat hunian per periode | P0 |
| Laporan Keuangan | Pendapatan, tunggakan, denda | P0 |
| Laporan Penghuni | Data demografis, durasi tinggal | P1 |
| Export Data | Export ke PDF, Excel, CSV | P1 |
| Audit Trail | Log seluruh aktivitas sistem | P1 |

### 5.6 Modul Penghuni (Self-Service)

| Fitur | Deskripsi | Prioritas |
|-------|-----------|-----------|
| Portal Penghuni | Akses mandiri untuk penghuni | P1 |
| Cek Tagihan | Lihat tagihan aktif dan riwayat | P1 |
| Pengaduan/Keluhan | Form pengajuan keluhan atau permintaan perbaikan | P2 |
| Notifikasi | Pemberitahuan tagihan, pengumuman | P1 |

---

## 6. Persyaratan Non-Fungsional

### 6.1 Performa
- Halaman dashboard load dalam < 3 detik
- Sistem mampu menangani minimal 500 pengguna bersamaan
- Uptime minimal 99.5%

### 6.2 Keamanan
- Autentikasi multi-level (Admin Pengelola, Divisi Bisnis Operasional PT KIMA, Penghuni)
- Enkripsi data sensitif (data pribadi penghuni)
- Role-Based Access Control (RBAC)
- Backup data otomatis harian
- Compliance dengan regulasi perlindungan data pribadi

### 6.3 Kompatibilitas
- Responsive web (desktop, tablet, mobile)
- Browser support: Chrome, Firefox, Safari, Edge (versi terbaru)
- Opsional: aplikasi mobile (PWA atau native)

### 6.4 Skalabilitas
- Arsitektur yang mendukung penambahan gedung/blok Rusunawa baru di lingkungan PT KIMA
- Modular design agar fitur dapat dikembangkan secara bertahap

---

## 7. Arsitektur Teknis (Rekomendasi)

```
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND                               │
│  (React/Next.js atau Vue.js - Responsive Web App)        │
└──────────────────────────┬──────────────────────────────┘
                           │ REST API / GraphQL
┌──────────────────────────▼──────────────────────────────┐
│                    BACKEND                                │
│  (Node.js/Express atau Laravel/Django)                    │
│  - Authentication & Authorization                        │
│  - Business Logic                                        │
│  - Notification Service                                  │
│  - Report Generator                                      │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────┐
│                    DATABASE                               │
│  (PostgreSQL / MySQL)                                    │
│  - Data Penghuni                                         │
│  - Data Unit                                             │
│  - Data Transaksi                                        │
│  - Logs & Audit                                          │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│               EXTERNAL SERVICES                          │
│  - Payment Gateway (Midtrans/Xendit)                     │
│  - SMS/WA Gateway (Twilio/Fonnte)                        │
│  - Email Service (SendGrid/SMTP)                         │
│  - Cloud Storage (file upload)                           │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Data Model (High-Level)

### 8.1 Entitas Utama

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Gedung     │────▶│    Unit      │────▶│   Kontrak    │
│              │     │              │     │              │
│ - id         │     │ - id         │     │ - id         │
│ - nama       │     │ - no_unit    │     │ - tgl_mulai  │
│ - alamat     │     │ - lantai     │     │ - tgl_akhir  │
│ - total_unit │     │ - tipe       │     │ - status     │
│ - tahun_ban  │     │ - luas       │     │ - tarif      │
└──────────────┘     │ - status     │     └──────┬───────┘
                     │ - tarif      │            │
                     └──────────────┘            │
                                                 │
┌──────────────┐                      ┌──────────▼───────┐
│  Penghuni    │◀─────────────────────│   Pembayaran     │
│              │                      │                  │
│ - id         │                      │ - id             │
│ - nama       │                      │ - kontrak_id     │
│ - nik        │                      │ - bulan          │
│ - no_kk      │                      │ - jumlah         │
│ - pekerjaan  │                      │ - tgl_bayar      │
│ - penghasilan│                      │ - status         │
│ - no_telp    │                      │ - denda          │
└──────────────┘                      └──────────────────┘
```

### 8.2 Status Unit
- `TERSEDIA` - Unit kosong dan siap disewa
- `TERISI` - Unit sedang disewa
- `MAINTENANCE` - Unit dalam perbaikan
- `RESERVED` - Unit sudah dipesan/dalam proses

### 8.3 Status Pembayaran
- `BELUM_BAYAR` - Tagihan belum dibayar
- `LUNAS` - Sudah dibayar penuh
- `SEBAGIAN` - Dibayar sebagian
- `TERLAMBAT` - Melewati jatuh tempo
- `DENDA` - Terkena denda keterlambatan

---

## 9. User Flow Utama

### 9.1 Flow Pendaftaran Penghuni Baru
```
Calon Penghuni Mendaftar
        │
        ▼
Upload Dokumen (KTP, KK, Surat Penghasilan)
        │
        ▼
Admin Verifikasi Dokumen
        │
    ┌───┴───┐
    │       │
 Ditolak  Disetujui
    │       │
    ▼       ▼
Notifikasi  Pilih Unit Tersedia
            │
            ▼
      Buat Kontrak Sewa
            │
            ▼
      Pembayaran Pertama
            │
            ▼
      Unit Status → TERISI
```

### 9.2 Flow Pembayaran Bulanan
```
Sistem Generate Tagihan (setiap awal bulan)
        │
        ▼
Notifikasi ke Penghuni (H-7, H-3, H-1)
        │
        ▼
Penghuni Melakukan Pembayaran
        │
    ┌───┴───┐
    │       │
 Tepat   Terlambat
 Waktu      │
    │       ▼
    │   Hitung Denda
    │       │
    ▼       ▼
Status: LUNAS + Notifikasi Konfirmasi
```

### 9.3 Flow Perpanjangan Kontrak
```
Sistem Deteksi Kontrak Hampir Habis (H-30)
        │
        ▼
Notifikasi ke Penghuni & Admin
        │
        ▼
Penghuni Ajukan Perpanjangan
        │
        ▼
Admin Review & Approval
        │
    ┌───┴───┐
    │       │
 Ditolak  Disetujui
    │       │
    ▼       ▼
Proses    Update Kontrak
Keluar    (tanggal akhir baru)
```

---

## 10. Wireframe Konseptual

### 10.1 Dashboard Admin
```
┌─────────────────────────────────────────────────────────────┐
│  SIMOR - Dashboard                         [Admin] [Logout] │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Total    │  │ Unit     │  │ Unit     │  │ Tunggakan│   │
│  │ Unit     │  │ Terisi   │  │ Kosong   │  │ Bulan Ini│   │
│  │   120    │  │   98     │  │   22     │  │ Rp 15jt  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│                                                             │
│  ┌─────────────────────────┐  ┌─────────────────────────┐  │
│  │  Grafik Okupansi        │  │  Pembayaran Bulan Ini   │  │
│  │  ████████░░ 82%         │  │  Lunas: 85 | Belum: 13  │  │
│  │                         │  │  ████████████░░░        │  │
│  └─────────────────────────┘  └─────────────────────────┘  │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Alert & Notifikasi Terbaru                          │   │
│  │  ⚠ Unit A-305: Tunggakan 3 bulan                    │   │
│  │  ⚠ 5 Kontrak akan habis dalam 30 hari               │   │
│  │  ✓ Pembayaran diterima: Unit B-201                   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 11. Roadmap Pengembangan

### Phase 1 - MVP (Bulan 1-3)
- [ ] Setup infrastruktur dan database
- [ ] Modul manajemen unit (CRUD)
- [ ] Modul manajemen penghuni (registrasi, profil)
- [ ] Modul kontrak sewa dasar
- [ ] Pencatatan pembayaran manual
- [ ] Dashboard monitoring dasar
- [ ] Autentikasi & otorisasi (RBAC)

### Phase 2 - Enhancement (Bulan 4-5)
- [ ] Penagihan otomatis bulanan
- [ ] Notifikasi (email/SMS)
- [ ] Kalkulasi denda otomatis
- [ ] Laporan & export (PDF/Excel)
- [ ] Perpanjangan kontrak
- [ ] Audit trail

### Phase 3 - Advanced (Bulan 6-8)
- [ ] Portal self-service penghuni
- [ ] Integrasi payment gateway
- [ ] Denah interaktif
- [ ] Modul pengaduan/keluhan
- [ ] Dashboard analitik lanjutan
- [ ] Mobile app (PWA)

---

## 12. Metrik Keberhasilan (KPI)

| Metrik | Target | Cara Ukur |
|--------|--------|-----------|
| Tingkat Okupansi | > 85% | Unit terisi / total unit |
| Ketepatan Pembayaran | > 90% bayar tepat waktu | Pembayaran sebelum jatuh tempo |
| Waktu Proses Registrasi | < 3 hari kerja | Dari submit hingga approval |
| Pengurangan Tunggakan | Turun 50% dari sebelumnya | Perbandingan sebelum & sesudah sistem |
| User Adoption | > 80% penghuni aktif | Penghuni yang login ke portal |
| Efisiensi Admin | Hemat 60% waktu admin | Survey waktu proses manual vs digital |

---

## 13. Risiko & Mitigasi

| Risiko | Dampak | Probabilitas | Mitigasi |
|--------|--------|--------------|----------|
| Penghuni tidak melek teknologi | Rendahnya adopsi | Tinggi | Sosialisasi, UI sederhana, bantuan offline |
| Gangguan internet | Sistem tidak bisa diakses | Sedang | Offline mode, PWA, infrastruktur redundan |
| Data breach | Kebocoran data pribadi | Rendah | Enkripsi, audit security berkala |
| Resistensi staf | Tidak mau pindah dari Excel | Sedang | Training, pendampingan, tunjukkan benefit dibanding Excel |
| Budget terbatas | Fitur tidak lengkap | Sedang | Prioritasi MVP, development bertahap |

---

## 14. Asumsi & Batasan

### Asumsi
- PT KIMA dan pengelola Rusunawa memiliki akses internet yang stabil
- Data penghuni existing di Excel sudah tersedia untuk migrasi ke sistem baru
- Ada kebijakan tarif sewa yang sudah ditetapkan oleh PT KIMA
- Tersedia SDM dari Divisi Bisnis Operasional PT KIMA untuk operasional sistem

### Batasan (Out of Scope untuk V1)
- Sistem tidak menangani proses pembangunan fisik Rusunawa
- Tidak termasuk manajemen aset/inventaris gedung secara detail
- Tidak termasuk sistem keamanan fisik (CCTV, akses kontrol)
- Tidak termasuk manajemen utilitas (listrik, air) secara terpisah

---

## 15. Referensi Regulasi

- **UU No. 20 Tahun 2011** tentang Rumah Susun
- **UU No. 27 Tahun 2022** tentang Perlindungan Data Pribadi
- Kebijakan internal PT KIMA terkait pengelolaan aset dan penyewaan Rusunawa
- Peraturan Daerah setempat yang relevan dengan pengelolaan Rusunawa

---

## 16. Approval & Sign-off

| Role | Nama | Tanggal | Status |
|------|------|---------|--------|
| Product Owner (Divisi Bisnis Operasional PT KIMA) | __________ | ____/____/____ | ☐ Approved |
| Tech Lead | __________ | ____/____/____ | ☐ Approved |
| Pengelola Rusunawa | __________ | ____/____/____ | ☐ Approved |

---

*Dokumen ini bersifat draft dan untuk referensi. Dapat disesuaikan sesuai kebutuhan Divisi Bisnis Operasional PT KIMA dan pengelola Rusunawa KIMA.*
