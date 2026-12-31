# 🏫 TU‑WorkSpace

> **Ruang Kerja Digital Tata Usaha (TU) Sekolah** — Sistem manajemen persuratan, loket layanan siswa, dan inventaris ATK berbasis web, ringan, dan jalan langsung di browser.

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Platform](https://img.shields.io/badge/platform-Web%20%7C%20GitHub%20Pages-blue)
![Stack](https://img.shields.io/badge/stack-HTML5%20%2B%20CSS3%20%2B%20JS-orange)
![Storage](https://img.shields.io/badge/data-LocalStorage%20(client--side)-yellow)
![License](https://img.shields.io/badge/license-MIT-green)

**🔗 Live Demo:** https://novri3h.github.io/TU-WorkSpace/

---

## 📖 Tentang

**TU‑WorkSpace** adalah web app *single‑page* yang dirancang untuk membantu **Staf & Admin Tata Usaha** sekolah (dibuat untuk skenario *SMA Negeri 1 Harapan Nusantara / SMAN1‑BDG*) mengelola aktivitas harian: pencatatan surat masuk/keluar, antrean layanan siswa di loket, pemantauan stok ATK, hingga rekap siap cetak — **tanpa server, tanpa instalasi**.

Semua data disimpan di **LocalStorage** browser, sehingga cocok dipakai sebagai *tool* harian di satu perangkat, media pelatihan, atau portofolio.

### 🎯 Masalah yang Diselesaikan
- Agenda surat masih manual / tercecer tenggat disposisinya.
- Antrean loket layanan siswa tidak terpantau (surat keterangan, mutasi, legalisir, dll).
- Stok ATK habis mendadak karena tidak ada peringatan *low‑stock*.
- Rekap harian untuk atasan harus diketik ulang.

---

## 📸 Tampilan

![Dasbor Harian TU-WorkSpace](docs/screenshot-dasbor.png)
*Tangkapan layar: Dasbor Harian (31 Des 2026) — KPI operasional, surat mendekati tenggat, dan berkas siap diambil.*

> 💡 *Upload screenshot kamu ke folder `docs/` lalu ganti nama file di atas, atau tempel langsung gambar dari GitHub.*

---

## ✨ Fitur Utama

### 🧭 Dasbor Harian
Ringkasan operasional loket & persuratan hari ini dalam 4 kartu KPI:

| Indikator | Keterangan |
|---|---|
| 🟠 **Perlu Disposisi** | Surat masuk yang menunggu arahan pimpinan |
| 🔵 **Antre / Diproses** | Layanan siswa yang sedang berjalan |
| 🟢 **Siap Diambil** | Berkas selesai & menunggu pengambilan |
| 🔴 **ATK Menipis** | Item inventaris di bawah batas minimum |

Plus dua panel prioritas:
- **Surat Mendekati Tenggat / Perlu Disposisi** (kode surat `SM‑xxx` / `SK‑xxx`, asal instansi, status, tenggat).
- **Berkas Siap Diambil / Tertahan ≥ 3 Hari** (kode tiket `LY‑xxx`, nama & kelas siswa, jenis layanan, umur tiket).

### ✉️ Buku Agenda Surat
- Pencatatan **surat masuk & keluar** dengan nomor agenda otomatis.
- Alur status: *Diterima → Diproses → Disposisi → Selesai*.
- Penanda **tenggat** + prioritas, filter & pencarian.
- Aksi cepat **+ Catat Surat** dari dasbor.

### 🪪 Loket Layanan Siswa
- Manajemen **tiket layanan** (Surat Keterangan Aktif, Mutasi/Pindah, Legalisir, dll).
- Status tiket: *Antre → Diproses → Siap Diambil* dengan **umur tiket** (deteksi berkas tertahan ≥ 3 hari).
- Data kontak siswa tersimpan per tiket.
- Aksi cepat **+ Tiket Layanan** dari dasbor.

### 📦 Inventaris ATK
- Pencatatan keluar‑masuk Alat Tulis Kantor.
- **Peringatan stok menipis** otomatis (batas minimum per item) → muncul di KPI dasbor.
- Badge notifikasi jumlah item bermasalah.

### 👥 Pengaturan User
- Manajemen akun & peran: **Admin TU** dan **Staf TU**.
- Kontrol akses menu & aksi (mis. reset data, cetak rekap).

### ⚙️ Pengaturan & Cetak
- **Cetak Rekap** harian / periodik (ramah print, layout siap PDF).
- Pengaturan identitas sekolah, jam loket, dan preferensi tampilan.

### 🔐 Privasi & Kenyamanan
- 🕶️ **Tampilkan Data Sensitif** (toggle): nomor HP/data pribadi disamarkan secara default, bisa dibuka saat perlu.
- ♻️ **Reset Data Dummy**: kembalikan ke dataset contoh untuk demo/pelatihan.
- 📊 **Indikator LocalStorage** real‑time (mis. `6.7 KB / 5.0 MB`).

---

## 🛠️ Tech Stack

| Layer | Teknologi |
|---|---|
| Struktur | HTML5 |
| Tampilan | CSS3 (custom properties, layout responsif, sidebar gelap + konten terang) |
| Logika | JavaScript (Vanilla, SPA tanpa framework) |
| Penyimpanan | Web Storage API (`localStorage`) |
| Deploy | GitHub Pages |

> ⚡ **Zero‑backend** — cukup buka `index.html`. Tidak butuh Node, database, atau hosting khusus.

---


---
🗂️ Data & Penyimpanan
Semua data (surat, tiket, ATK, user, pengaturan) disimpan di LocalStorage browser pengguna.
Tidak ada data yang dikirim ke server — aman untuk demo & latihan.
Data bersifat per‑perangkat/per‑browser: ganti perangkat/browser = data baru (gunakan Cetak Rekap / ekspor bila perlu arsip).
Tombol Reset Data Dummy memulihkan contoh bawaan.
🗺️ Roadmap
Ekspor/Impor data (JSON) untuk backup & pindah perangkat.
Ekspor rekap ke PDF/Excel otomatis.
QR Code pada tiket untuk pelacakan status oleh siswa.
Multi‑sekolah / multi‑loket.
Opsi sinkronisasi ke backend ringan (PHP + MySQL) bila dibutuhkan.
🤝 Kontribusi
Kontribusi sangat diterima! Untuk perubahan besar:
Fork repo → buat branch fitur (git checkout -b fitur/baru).
Commit perubahan (git commit -m 'Tambah fitur X').
Push ke branch (git push origin fitur/baru).
Buka Pull Request.
📄 Lisensi
Distribusi di bawah lisensi MIT — lihat LICENSE untuk detail.
👤 Author
Tri Hartono — novri3h
Content Creator · Blogger · Web & Android Developer (PHP · SQL · VB · Android)
🐙 GitHub: @novri3h
🌐 Demo: TU‑WorkSpace
Hello Visitors, this is my feed — thanks for stopping by! ⭐ Jika proyek ini bermanfaat, pertimbangkan untuk memberi Star dan Follow.
Dibuat dengan ☕ & semangat melayani — TU‑WorkSpace © 2026.

## 🚀 Cara Menjalankan

### Opsi 1 — Pakai langsung (paling cepat)
Buka demo online:
👉 https://novri3h.github.io/TU-WorkSpace/

### Opsi 2 — Jalankan lokal
```bash
# 1. Clone repo
git clone https://github.com/novri3h/TU-WorkSpace.git
cd TU-WorkSpace

# 2. Buka file index.html di browser
#    (double-click file, atau pakai Live Server di VS Code)


