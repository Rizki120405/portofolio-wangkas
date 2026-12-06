# Portofolio Pengujian Aplikasi Wangkas

Repository ini berisi dokumentasi kegiatan pengujian dan evaluasi kualitas aplikasi **Wangkas (Sistem Uang Kas)**. Dokumen yang disertakan meliputi perencanaan pengujian, skenario uji, bukti pengujian, pencatatan defect, laporan akhir, metrik kualitas, dan refleksi anggota tim.

## Ringkasan Aplikasi

**Wangkas** merupakan aplikasi berbasis web untuk manajemen dan pencatatan uang kas mingguan siswa. Aplikasi ini menyediakan fitur pengelolaan data pelajar, kelas, jurusan, dan pengguna, serta pencatatan dan pemantauan pembayaran kas.

Berdasarkan laporan akhir, aplikasi menggunakan **Laravel 12.x**, **Livewire**, dan **MySQL**.

## Ringkasan Pengujian

Pengujian dilakukan terhadap 9 modul, yaitu Login, Dashboard, Daftar Pelajar, Daftar Kelas, Daftar Jurusan, Daftar Pengguna, Pengaturan Profil, Kas Mingguan, dan Tambah Kas.

Pengujian dilaksanakan dalam dua tahap:

| Tahap Pengujian | Tanggal | PASS | FAIL | NOT RUN |
|---|---|---:|---:|---:|
| Pengujian awal (v1) | 30 September 2026 | 34 | 5 | 10 |
| Retest dan regression (v2) | 3 Oktober 2026 | 49 | 0 | 0 |

Pada tahap retest dan regression, seluruh **49 test case berhasil lulus (100%)**. Lima defect yang ditemukan pada pengujian awal telah ditangani dan dinyatakan lulus retest.

Berdasarkan evaluasi dalam laporan akhir, keputusan kesiapan implementasi aplikasi adalah **CONDITIONAL GO (GO BERSYARAT)**. Artinya, masih terdapat beberapa rekomendasi yang perlu diselesaikan sebelum implementasi operasional, termasuk sinkronisasi statistik, kejelasan indikator informasi kas, pembersihan data dummy, dan pelengkapan bukti pengujian.

## Struktur Repository

- `01-test-plan/` — Dokumen perencanaan dan *Test Plan*.
- `02-test-case/` — Dokumen skenario pengujian dan *Requirement-to-Test Traceability Matrix*.
- `03-evidence/` — Screenshot atau bukti pelaksanaan pengujian aplikasi.
- `04-defect-log/` — Catatan defect dan dokumen hasil retest.
- `05-laporan/` — Laporan akhir terintegrasi mengenai pengujian, evaluasi kualitas, dan kesiapan implementasi.
- `06-metrik/` — Rekapitulasi dan dashboard metrik kualitas.
- `07-refleksi/` — Dokumen refleksi individu anggota tim.

## Tim Penyusun dan Kontribusi

| No. | Nama | NIM | Tugas | Kontribusi |
|---:|---|---|---|---|
| 1 | M. Rizki Azizzul Haki | 701240126 | Project Lead / Koordinator | Mengoordinasikan tim, menetapkan ruang lingkup dan pembagian tugas, serta mengendalikan proses dan koordinasi proyek. |
| 2 | Hasyim Muzadi | 701240132 | Test Planner / QA Analyst | Menyusun perencanaan pengujian, test case, expected result, dan acceptance criteria. |
| 3 | Faras Alfarabi | 701240149 | Integration & System Tester | Melaksanakan pengujian, mengumpulkan bukti, mencatat hasil pengujian, serta melakukan retest dan regression testing. |
| 4 | Rasyid Muhammad Syihab | 701240141 | Developer / Fix Owner | Menganalisis akar penyebab defect dan melakukan perbaikan pada aplikasi. |
| 5 | Zahra | 701240147 | Reviewer / Stakeholder (UAT & Usability) | Meninjau hasil pengujian, melakukan usability review, serta mengevaluasi penerimaan dan kualitas aplikasi. |
| 6 | Erlina Sari | 701240152 | Implementation & Documentation Lead | Mengelola dokumentasi proyek, menyusun laporan akhir, dan memastikan kelengkapan dokumen proyek. |

---

Repository ini disusun sebagai ringkasan portofolio kerja kelompok dalam kegiatan pengujian dan evaluasi kualitas aplikasi Wangkas.
