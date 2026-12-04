# Use Case Description - Sistem Informasi Peminjaman dan Pengembalian Peralatan Laboratorium Kampus (P03)

Status: LATIHAN USE CASE DIAGRAM
ID dan nama use case sama dengan katalog di `04_model_analisis/P03/LAB/P03_2406011_LAB_model_analisis_v01.md` dan diagram P03.

## 1. LAB-UC03 - Ajukan Peminjaman

| Bagian | Isi |
|---|---|
| ID dan nama | LAB-UC03 - Ajukan Peminjaman |
| Sumber kebutuhan | LAB-R03; LAB-R04 (melalui extend) |
| Tujuan | Menghasilkan pengajuan peminjaman yang tersimpan dan dapat diproses petugas |
| Aktor utama | Mahasiswa |
| Aktor pendukung | Tidak ada |
| Pemicu | Mahasiswa memilih fungsi pengajuan peminjaman |
| Prasyarat | Mahasiswa telah terautentikasi; data peralatan tersedia |
| Include | LAB-UC04 - Periksa Ketersediaan (langkah 2) |
| Extension point | Bukti pengajuan tersedia, pada langkah 5 |
| Extend | LAB-UC05 - Cetak Bukti Pengajuan, jika [mahasiswa memilih cetak] |
| Pascakondisi berhasil | Pengajuan tersimpan dengan status Menunggu keputusan |
| Pascakondisi gagal | Tidak ada pengajuan baru yang berhasil tersimpan |
| Aturan bisnis/asumsi | Pengajuan dengan peralatan tidak tersedia tidak disimpan sebagai pengajuan berhasil. Pencetakan bukti tidak menjadi syarat keberhasilan pengajuan. Persetujuan petugas belum dimodelkan sebagai reservasi teknis stok. |

Alur utama:

| Langkah | Tindakan mahasiswa | Respons sistem |
|---|---|---|
| 1 | Membuka fungsi pengajuan peminjaman | Menampilkan daftar peralatan yang dapat dipilih |
| 2 | Memilih peralatan dan jumlahnya | Menjalankan LAB-UC04 (Periksa Ketersediaan) |
| 3 | Mengisi tanggal pinjam, tanggal rencana kembali, dan keperluan peminjaman | Menampung isian pengajuan |
| 4 | Mengirim pengajuan | Memeriksa kelengkapan isian dan menampilkan ringkasan pengajuan |
| 5 | - | Jika isian lengkap dan peralatan tersedia, menyimpan pengajuan dengan status Menunggu keputusan dan menampilkan nomor pengajuan; mencapai extension point Bukti pengajuan tersedia |
| 6 | Melihat konfirmasi | Menampilkan konfirmasi penyimpanan |

Alur alternatif/pengecualian:

| Rujukan | Kondisi | Hasil |
|---|---|---|
| 2a | Peralatan yang dipilih tidak tersedia atau jumlahnya tidak mencukupi (LAB-UC04 menyatakan tidak tersedia) | Sistem menampilkan pesan peralatan tidak tersedia; pengajuan tidak disimpan; langkah 3 sampai 6 tidak dijalankan |
| 4a | Isian pengajuan tidak lengkap | Sistem menampilkan pesan isian belum lengkap dan meminta mahasiswa melengkapi isian; pengajuan belum disimpan sampai isian lengkap |
| 5a | [mahasiswa memilih cetak] | Sistem menjalankan LAB-UC05; setelah selesai, alur kembali ke langkah 6 |
| 5b | Mahasiswa tidak memilih cetak | Alur langsung ke langkah 6; pengajuan tetap berhasil tersimpan |

## 2. LAB-UC04 - Periksa Ketersediaan

| Bagian | Isi |
|---|---|
| ID dan nama | LAB-UC04 - Periksa Ketersediaan |
| Sumber kebutuhan | LAB-R03 |
| Tujuan | Memastikan peralatan yang dipilih tersedia sebelum pengajuan disimpan |
| Aktor utama | Mahasiswa (melalui LAB-UC03) |
| Aktor pendukung | Tidak ada |
| Pemicu | Mahasiswa memilih peralatan pada LAB-UC03 langkah 2 |
| Prasyarat | Mahasiswa telah memilih peralatan dan jumlahnya |
| Include | Tidak ada |
| Extend | Tidak ada |
| Pascakondisi berhasil | Ketersediaan peralatan dinyatakan dan hasilnya dikembalikan ke LAB-UC03 untuk melanjutkan penyimpanan |
| Pascakondisi gagal | Peralatan dinyatakan tidak tersedia; pengajuan belum tersimpan |
| Aturan bisnis/asumsi | Pemeriksaan mencakup jumlah dan status peralatan. Use case ini berjalan di dalam LAB-UC03 dan tidak melakukan reservasi teknis stok. |

Alur utama:

| Langkah | Tindakan mahasiswa | Respons sistem |
|---|---|---|
| 1 | - | Menerima peralatan dan jumlah yang dipilih dari LAB-UC03 |
| 2 | - | Memeriksa jumlah dan status peralatan tersebut |
| 3 | - | Menyatakan peralatan tersedia |
| 4 | - | Mengembalikan hasil ke LAB-UC03 untuk melanjutkan penyimpanan pengajuan |

Alur alternatif/pengecualian:

| Rujukan | Kondisi | Hasil |
|---|---|---|
| 2a | Peralatan tidak tersedia atau jumlahnya tidak mencukupi | Sistem menyatakan peralatan tidak tersedia dan mengembalikan hasil ke LAB-UC03 (alur 2a); pengajuan tidak disimpan |

## 3. LAB-UC05 - Cetak Bukti Pengajuan

| Bagian | Isi |
|---|---|
| ID dan nama | LAB-UC05 - Cetak Bukti Pengajuan |
| Sumber kebutuhan | LAB-R04 |
| Tujuan | Mahasiswa memperoleh bukti pengajuan yang tercetak |
| Aktor utama | Mahasiswa |
| Aktor pendukung | Tidak ada |
| Pemicu | Mahasiswa memilih cetak bukti pada konfirmasi pengajuan |
| Prasyarat | Pengajuan telah tersimpan; extension point Bukti pengajuan tersedia pada LAB-UC03 langkah 5 tercapai |
| Extend | Memperluas LAB-UC03 - Ajukan Peminjaman, pada extension point Bukti pengajuan tersedia, dengan kondisi [mahasiswa memilih cetak] |
| Pascakondisi berhasil | Bukti pengajuan tercetak; data pengajuan tetap tersimpan |
| Pascakondisi gagal | Bukti tidak berhasil dicetak; data pengajuan tetap tersimpan |
| Aturan bisnis/asumsi | Pencetakan bukti tidak menjadi syarat keberhasilan pengajuan. Jika pengajuan gagal disimpan, opsi cetak tidak tersedia. |

Alur utama:

| Langkah | Tindakan mahasiswa | Respons sistem |
|---|---|---|
| 1 | Memilih cetak bukti | Menyiapkan bukti pengajuan dengan nomor pengajuan dan status Menunggu keputusan |
| 2 | - | Menampilkan bukti pengajuan |
| 3 | Mengonfirmasi pencetakan | Mencetak bukti pengajuan |
| 4 | Menerima bukti | Mengembalikan alur ke LAB-UC03 langkah 6 |

Alur alternatif/pengecualian:

| Rujukan | Kondisi | Hasil |
|---|---|---|
| 1a | Mahasiswa tidak memilih cetak | LAB-UC05 tidak dijalankan; pengajuan tetap selesai (LAB-UC03 alur 5b) |
| 3a | Bukti gagal dicetak | Sistem menampilkan informasi bahwa bukti gagal dicetak; data pengajuan tetap tersimpan |

## 4. LAB-UC06 - Proses Keputusan Peminjaman

| Bagian | Isi |
|---|---|
| ID dan nama | LAB-UC06 - Proses Keputusan Peminjaman |
| Sumber kebutuhan | LAB-R05 |
| Tujuan | Menetapkan persetujuan atau penolakan pengajuan peminjaman |
| Aktor utama | Petugas Laboratorium |
| Aktor pendukung | Tidak ada |
| Pemicu | Petugas memilih pengajuan yang berstatus Menunggu keputusan |
| Prasyarat | Petugas telah terautentikasi; pengajuan berstatus Menunggu keputusan tersedia |
| Include | Tidak ada |
| Extend | Tidak ada |
| Pascakondisi berhasil | Keputusan tersimpan; status pengajuan menjadi Disetujui atau Ditolak |
| Pascakondisi gagal | Keputusan tidak tersimpan; status pengajuan tetap Menunggu keputusan |
| Aturan bisnis/asumsi | Pengajuan yang diterima sistem berstatus Menunggu keputusan, bukan otomatis Disetujui. Persetujuan belum dimodelkan sebagai reservasi teknis stok. |

Alur utama:

| Langkah | Tindakan petugas | Respons sistem |
|---|---|---|
| 1 | Membuka daftar pengajuan berstatus Menunggu keputusan | Menampilkan daftar pengajuan tersebut |
| 2 | Memilih pengajuan | Menampilkan rincian pengajuan |
| 3 | Menetapkan persetujuan atau penolakan | Menampung keputusan |
| 4 | Mengirim keputusan | Menyimpan keputusan dan memperbarui status pengajuan |
| 5 | Melihat konfirmasi | Menampilkan hasil keputusan |

Alur alternatif/pengecualian:

| Rujukan | Kondisi | Hasil |
|---|---|---|
| 3a | Petugas memilih setujui | Status pengajuan menjadi Disetujui |
| 3b | Petugas memilih tolak | Status pengajuan menjadi Ditolak |
| 4a | Keputusan tidak berhasil disimpan | Sistem menampilkan informasi kegagalan; status pengajuan tetap seperti sebelumnya (pascakondisi gagal) |

## Catatan Batas

Pengambilan, pengembalian, kondisi alat, dan denda belum dianalisis pada potongan model P03. Use case LAB-UC01, LAB-UC02, dan LAB-UC07 tetap digambarkan pada diagram, tetapi tidak dirinci pada berkas ini karena deskripsi difokuskan pada kebutuhan baru LAB-R03 sampai LAB-R06.
