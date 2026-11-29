# Portofolio Pengujian & Kesiapan Go-Live — Aplikasi Wangkas

Repository ini memuat seluruh artefak pengujian bertingkat (Integration, System, Acceptance), pelacakan *defect*, *regression testing* (v1 ke v2), metrik kualitas **ISO/IEC 25010**, serta dokumen kesiapan implementasi untuk aplikasi web **Wangkas (Sistem Uang Kas)**.

## 1. Deskripsi & Ruang Lingkup Aplikasi (Scope)
**Wangkas** adalah aplikasi berbasis web untuk pengelolaan uang kas pelajar. Pengujian difokuskan pada alur utama berikut:

* **In Scope (Fokus Utama Pengujian):**
  1. **Login** (`03-evidence/01-login-profil/`) — Login valid/tidak valid, validasi field kosong, akses awal.
  2. **Dashboard** (`03-evidence/01-login-profil/`) — Ringkasan data kas dan grafik/statistik.
  3. **Daftar Pelajar** (`03-evidence/02-daftar-pelajar/`) — Tampil data, pencarian, filter/sort, tambah data, validasi.
  4. **Kas Mingguan** (`03-evidence/06-kas-tambah-kas/`) — Status pembayaran, belum bayar, filter periode/tanggal.
  5. **Tambah Kas** (`03-evidence/06-kas-tambah-kas/`) — Pilih pelajar, input nominal, validasi, simpan, verifikasi transaksi.
* **Out of Scope (Hanya dicatat bila ada temuan insidental):**
  * Daftar Kelas (`03-evidence/03-daftar-kelas/`)
  * Daftar Jurusan (`03-evidence/04-daftar-jurusan/`)
  * Daftar Pengguna (`03-evidence/05-daftar-pengguna/`)
  * Pengaturan Profil (`03-evidence/01-login-profil/`)

## 2. Anggota Tim & Pembagian Peran
| No | Nama | Peran Utama | Tanggung Jawab & Artefak Utama |
| :--- | :--- | :--- | :--- |
| 1 | **Rizky** | Koordinator / Project Lead | Penetapan scope, pembagian tugas, timeline, kontrol handover, serta refleksi (`Refleksi-Anggota-01.docx`) |
| 2 | **Hasyim** | Test Planner / QA | Menyusun `Test-Plan-Wangkas.docx`, `Master-Test-Case-Wangkas.docx` (INT, SYS, UAT), Expected Result & Acceptance Criteria (`Refleksi-Anggota-02.docx`) |
| 3 | **Faras** | Tester (Eksekusi & Retest) | Eksekusi uji v1, pengumpulan bukti di `03-evidence/`, pembuatan `Defect-Log-Wangkas.docx`, serta eksekusi *retest* v2 (`Refleksi-Anggota-03.docx`) |
| 4 | **Rasyid** | Developer / Fix Owner | Analisis akar penyebab *defect* pada *source code*, *bug fixing* (v1 ke v2), pembaruan status siap *retest* (`Refleksi-Anggota-04.docx`) |
| 5 | **Zahra** | Reviewer & Quality Analyst | Review hasil testing & *retest*, *usability review*, serta perhitungan indikator metrik di `Metrik-Kualitas-Wangkas.xlsx` (`Refleksi-Anggota-05.docx`) |
| 6 | **Erlin** | Documentation / Project Charter | Pengelolaan versi dokumen, penyusunan `Laporan-Akhir-PJBL-Wangkas.docx`, *Evidence Index*, dan kelengkapan akhir (`Refleksi-Anggota-06.docx`) |

## 3. Cara Menelusuri Bukti (Traceability Guide)
Setiap angka dan klaim pengujian pada laporan terhubung melalui ID pengujian dan ID bukti:
* **`01-test-plan/Test-Plan-Wangkas.docx`**: Ruang lingkup, jadwal, kriteria Go/No-Go, dan strategi pengujian.
* **`02-test-case/Master-Test-Case-Wangkas.docx`**: Daftar skenario uji Integration (`INT`), System (`SYS`), dan Acceptance (`UAT`) beserta status `PASS/FAIL/BLOCKED/NOT RUN`.
* **`03-evidence/`**: Tangkapan layar (*screenshot*) hasil uji v1 dan v2 yang dikelompokkan berdasarkan folder modul. Format penamaan file: `[ID-Test]_[Nama-Skenario]_[v1/v2].png` (contoh: `SYS-05_TambahKasValid_v1.png`).
* **`04-defect-log/Defect-Log-Wangkas.docx`**: Log temuan *bug* dari v1, tingkat keparahan, catatan perbaikan Rasyid, dan hasil *retest* Faras.
* **`05-laporan/Laporan-Akhir-PJBL-Wangkas.docx`**: Laporan akhir terintegrasi (Ringkasan Eksekutif, Test Summary, Implementation Report, Evaluasi ISO/IEC 25010, Rekomendasi, Lessons Learned, dan Evidence Index).
* **`06-metrik/Metrik-Kualitas-Wangkas.xlsx`**: Dashboard KPI (Pass Rate, DRE, Defect Density, Response Time, Availability), Quality Checklist ISO 25010, analisis Pareto & 5 Whys, serta perbandingan v1 vs v2.
* **`07-refleksi/`**: Refleksi individu tiap anggota menggunakan siklus Gibbs (`Refleksi-Anggota-01.docx` s.d. `06.docx`).
```[cite: 3, 6]