# Laporan Review P06 — Pemeriksaan Temuan dan Perbaikan Artefak

**NIM/Nama:** 2406011 / As'syifa Ramdani  
**Pertemuan:** P06  
**Studi Kasus:** Sistem Informasi Peminjaman dan Pengembalian Peralatan Laboratorium Kampus (LAB) dan Sistem Informasi Akademik (SIA)

## 1. Hasil Pemeriksaan

Pemeriksaan dilakukan terhadap kesesuaian aksi pada cabang decision Activity Diagram serta kesesuaian hasil ekspor PNG dengan berkas sumber draw.io terkini.

### a. Pemeriksaan cabang decision Activity Diagram

| Pemeriksaan | Kondisi Awal | Perbaikan |
|---|---|---|
| Cabang `[tidak tersedia]` pada diagram Lihat Ketersediaan | Aksi masih menyalin teks cabang `[tersedia]` | Menulis pesan khusus untuk kondisi tidak tersedia |
| Kesesuaian pesan | Pesan belum membedakan kedua kondisi | Menyesuaikan pesan berdasarkan hasil decision |

Hasil: teks aksi pada cabang `[tidak tersedia]` diperbaiki agar sesuai dengan kondisi yang dihasilkan decision.

### b. Pemeriksaan ekspor PNG Activity Diagram LAB

| Pemeriksaan | Kondisi Awal | Perbaikan |
|---|---|---|
| PNG diagram keputusan | Belum diperbarui setelah koreksi label | Mengekspor ulang dari sumber draw.io terkini |
| PNG diagram kelola data | Belum diperbarui setelah koreksi label | Mengekspor ulang dari sumber draw.io terkini |
| PNG diagram peminjaman | Belum diperbarui setelah koreksi label | Mengekspor ulang dari sumber draw.io terkini |

Hasil: ketiga gambar ekspor diregenerasi agar mencerminkan label terbaru pada diagram sumber.

### c. Pemeriksaan ekspor PNG Activity Diagram SIA

| Pemeriksaan | Kondisi Awal | Perbaikan |
|---|---|---|
| Activity Diagram SIA (7 berkas per use case) | PNG belum tentu sesuai dengan sumber terkini | Mengekspor ulang seluruh PNG dari berkas `.drawio` masing-masing |
| Kesesuaian label | Ekspor belum merefleksikan koreksi label terakhir | Menggunakan sumber draw.io versi terbaru |

Hasil: seluruh PNG Activity Diagram SIA (7 berkas) diekspor ulang dari sumber terkini. Struktur satu berkas L1–L4 tidak ditemukan pada artefak aktual dan dicatat sebagai pertanyaan terbuka di logbook.

## 2. Daftar Temuan dan Perbaikan

| No. | Temuan | Perbaikan yang Diperlukan | Alasan |
|---|---|---|---|
| 1 | Aksi cabang `[tidak tersedia]` pada diagram lihat ketersediaan masih menyalin teks cabang `[tersedia]` | Menulis teks pesan khusus untuk kondisi tidak tersedia | Setiap cabang decision harus memakai pesan yang sesuai kondisinya |
| 2 | Ekspor PNG keputusan, kelola data, dan peminjaman belum diregenerasi setelah koreksi label | Mengekspor ulang PNG dari sumber draw.io terkini | Gambar ekspor harus sesuai versi terakhir berkas sumber |
| 3 | Ekspor PNG SIA belum tentu sesuai sumber terkini | Mengekspor ulang seluruh PNG Activity Diagram SIA (7 berkas) | Ekspor harus merefleksikan koreksi label terakhir |

## 3. Checklist Pemeriksaan

| Butir | Status |
|---|---|
| Cabang `[tersedia]` memiliki aksi yang sesuai | Selesai |
| Cabang `[tidak tersedia]` memiliki pesan khusus | Selesai |
| Aksi pada setiap cabang sesuai dengan kondisi decision | Selesai |
| PNG diagram keputusan telah diekspor ulang | Selesai |
| PNG diagram kelola data telah diekspor ulang | Selesai |
| PNG diagram peminjaman telah diekspor ulang | Selesai |
| PNG seluruh diagram SIA (7 berkas) telah diekspor ulang | Selesai |
| Hasil ekspor sesuai dengan sumber draw.io terkini | Selesai |
| Berkas sumber dapat dibuka kembali | Berhasil dirender ulang oleh exporter |

## 4. Hasil Review Pemeriksa

**Pemeriksa:** [nama rekan/asisten]

**Temuan:** Terdapat tiga temuan, yaitu ketidaksesuaian pesan pada cabang `[tidak tersedia]`, ekspor PNG tiga Activity Diagram LAB yang belum diperbarui, dan ekspor PNG Activity Diagram SIA yang belum sesuai dengan sumber terkini. Artefak SIA aktual berupa tujuh berkas terpisah, bukan satu berkas tahap L4.

## 5. Perbaikan Setelah Review

| No. | Perbaikan | Artefak yang Diperbarui | Status |
|---|---|---|---|
| 1 | Mengubah aksi cabang `[tidak tersedia]` dengan pesan khusus | Activity Diagram Lihat Ketersediaan | Selesai |
| 2 | Mengekspor ulang diagram keputusan | PNG Activity Diagram Keputusan | Selesai |
| 3 | Mengekspor ulang diagram kelola data | PNG Activity Diagram Kelola Data | Selesai |
| 4 | Mengekspor ulang diagram peminjaman | PNG Activity Diagram Peminjaman | Selesai |
| 5 | Mengekspor ulang seluruh Activity Diagram SIA (7 berkas) | `04_model_analisis/P06/SIA/*.png` | Selesai |

**Versi setelah perbaikan:** v01 (revisi isi; nomor versi berkas belum dinaikkan).

## 6. Hasil Uji Buka Ulang Sumber

| Berkas | Hasil Pengujian |
|---|---|
| Sumber draw.io diagram keputusan | Berhasil dirender ulang oleh exporter tanpa galat |
| Sumber draw.io diagram kelola data | Berhasil dirender ulang oleh exporter tanpa galat |
| Sumber draw.io diagram peminjaman | Berhasil dirender ulang oleh exporter tanpa galat |
| Sumber draw.io SIA (7 berkas) | Seluruh berkas berhasil dirender ulang oleh exporter tanpa galat |

**Kesesuaian ekspor PNG:** Seluruh PNG hasil ekspor ulang berasal dari berkas `.drawio` versi terkini pada folder masing-masing. Tidak ada ekspor yang tertinggal dari sumber lama.

**Status akhir:** Selesai setelah seluruh perbaikan dan pengujian dilakukan.