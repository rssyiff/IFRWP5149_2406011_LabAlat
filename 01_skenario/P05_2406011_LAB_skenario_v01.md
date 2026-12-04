# Skenario Use Case LAB Pertemuan 5

Studi kasus ini menggunakan diagram kumulatif Pertemuan 4 sebagai acuan. Kebutuhan LAB-R01 sampai LAB-R11 serta spesifikasi 17 hubungan pada diagram mengacu pada Jobsheet Pertemuan 4, khususnya Tabel 4.5.

Pada pertemuan ini, tidak terdapat kebutuhan maupun use case baru. Seluruh tabel skenario studi kasus telah disediakan secara lengkap pada bagian ini, sehingga mahasiswa tidak perlu menyusun ulang tabel tersebut.

Tugas mahasiswa adalah menelaah kedua belas tabel skenario studi kasus dan memeriksa kesesuaiannya dengan diagram acuan, termasuk kebutuhan sistem, use case, serta hubungan antar-use case.

## Indeks Tabel Skenario

| ID | Nama Use Case |
|---|---|
| LAB-UC01 | LAB-UC01 Lihat Ketersediaan Peralatan |
| LAB-UC03 | LAB-UC03 Ajukan Peminjaman |
| LAB-UC04 | LAB-UC04 Periksa Ketersediaan |
| LAB-UC05 | LAB-UC05 Cetak Bukti Pengajuan |
| LAB-UC02 | LAB-UC02 Kelola Data Peralatan |
| LAB-UC08 | LAB-UC08 Tambah Data Peralatan |
| LAB-UC09 | LAB-UC09 Ubah Data Peralatan |
| LAB-UC10 | LAB-UC10 Hapus Data Peralatan |
| LAB-UC06 | LAB-UC06 Proses Keputusan Peminjaman |
| LAB-UC07 | LAB-UC07 Lihat Laporan Peminjaman |
| LAB-UC11 | LAB-UC11 Catat Pengembalian Peralatan |
| LAB-UC12 | LAB-UC12 Periksa Kondisi Peralatan |

## LAB-UC01 Lihat Ketersediaan Peralatan

| Bagian | Isi |
|---|---|
| Nama Use Case | LAB-UC01 Lihat Ketersediaan Peralatan |
| Aktor | Peminjam (berlaku untuk Mahasiswa dan Dosen) |
| Tujuan | Peminjam dapat mengetahui peralatan yang tersedia sebelum mengajukan peminjaman |
| Deskripsi | Peminjam membuka fungsi ketersediaan dan melihat daftar peralatan beserta status ketersediaannya |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Peminjam membuka fungsi Lihat Ketersediaan Peralatan | 2. Sistem menampilkan daftar peralatan beserta status ketersediaannya |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 3. Tidak ada peralatan yang tersedia pada daftar (cabang dari langkah 2) | 4. Sistem menampilkan pesan tidak ada peralatan yang tersedia |

**Skenario Akhir**

Use case selesai jika daftar peralatan beserta status ketersediaannya ditampilkan; jika tidak ada peralatan yang tersedia, use case selesai dengan pesan tersebut.

## LAB-UC03 Ajukan Peminjaman

| Bagian | Isi |
|---|---|
| Nama Use Case | LAB-UC03 Ajukan Peminjaman |
| Aktor | Peminjam (berlaku untuk Mahasiswa dan Dosen) |
| Tujuan | Pengajuan peminjaman tercatat dan dapat diproses oleh petugas |
| Deskripsi | Peminjam memilih peralatan yang tersedia, mengisi data peminjaman, dan mengirim pengajuan |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Peminjam memilih peralatan yang akan dipinjam | 2. Sistem menjalankan Periksa Ketersediaan (lihat Tabel skenario LAB-UC04) |
| 3. Peminjam mengisi tanggal pinjam, tanggal rencana kembali, dan keperluan peminjaman | 4. Sistem memeriksa kelengkapan isian dan menampilkan ringkasan pengajuan |
| 5. Peminjam mengirim pengajuan | 6. Sistem menyimpan pengajuan dengan status Menunggu Keputusan dan menampilkan nomor pengajuan |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 7. Peralatan yang dipilih tidak tersedia (cabang dari langkah 2) | 8. Sistem menampilkan pesan peralatan tidak tersedia dan pengajuan tidak dilanjutkan |
| 9. Isian pengajuan tidak lengkap (cabang dari langkah 4) | 10. Sistem menampilkan pesan isian belum lengkap dan meminta peminjam melengkapi isian |
| 11. Peminjam memilih cetak bukti, dengan condition [mahasiswa memilih cetak] dan extension point Bukti pengajuan tersedia (extend LAB-UC05 Cetak Bukti Pengajuan; lihat Tabel skenario LAB-UC05) | 12. Sistem menampilkan bukti pengajuan dengan nomor pengajuan sesuai Tabel skenario LAB-UC05 |

**Skenario Akhir**

Use case selesai jika pengajuan tersimpan dengan status Menunggu Keputusan; jika peralatan tidak tersedia atau isian tidak lengkap, pengajuan tidak tersimpan dan peminjam kembali ke daftar peralatan atau melengkapi isian.

## LAB-UC04 Periksa Ketersediaan

| Bagian | Isi |
|---|---|
| Nama Use Case | LAB-UC04 Periksa Ketersediaan |
| Aktor | Peminjam (berjalan di dalam LAB-UC03 Ajukan Peminjaman) |
| Tujuan | Ketersediaan peralatan yang dipilih terperiksa sebelum pengajuan disimpan |
| Deskripsi | Sistem memeriksa jumlah dan status peralatan yang dipilih peminjam dan menyampaikan hasilnya kepada alur pengajuan. Use case ini berjalan di dalam UC03 dan tidak mempunyai interaksi langsung dengan aktor |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Alur pengajuan memanggil Periksa Ketersediaan dengan peralatan yang dipilih | 2. Sistem memeriksa jumlah dan status peralatan tersebut |
| 3. Sistem menyatakan peralatan tersedia | 4. Alur pengajuan melanjutkan penyimpanan pengajuan |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 3. Peralatan yang dipilih tidak tersedia atau jumlahnya tidak mencukupi (cabang dari langkah 2) | 4. Sistem menyatakan peralatan tidak tersedia dan mengembalikan hasil ke alur pengajuan |

**Skenario Akhir**

Use case selesai jika ketersediaan peralatan yang dipilih telah diperiksa dan hasilnya disampaikan kepada alur pengajuan; jika peralatan tidak tersedia, pengajuan tidak dilanjutkan.

## LAB-UC05 Cetak Bukti Pengajuan

| Bagian | Isi |
|---|---|
| Nama Use Case | LAB-UC05 Cetak Bukti Pengajuan |
| Aktor | Mahasiswa (asosiasi khusus) |
| Tujuan | Bukti pengajuan tercetak sebagai tambahan bersyarat pada pengajuan |
| Deskripsi | Mahasiswa yang memilih cetak pada konfirmasi pengajuan menerima bukti pengajuan dengan nomor pengajuan. Cabang ini berlaku dengan condition [mahasiswa memilih cetak] dan extension point Bukti pengajuan tersedia pada LAB-UC03 |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Mahasiswa memilih cetak bukti pada konfirmasi pengajuan | 2. Sistem menampilkan bukti pengajuan dengan nomor pengajuan dan status Menunggu Keputusan |
| 3. Mahasiswa mengonfirmasi pencetakan | 4. Sistem mencetak bukti pengajuan |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 5. Mahasiswa tidak memilih cetak (cabang dari langkah 1) | 6. Sistem menutup konfirmasi tanpa mencetak bukti dan pengajuan tetap tersimpan |

**Skenario Akhir**

Use case selesai jika bukti pengajuan tercetak; jika mahasiswa tidak memilih cetak, pengajuan tetap selesai tanpa bukti cetak.

## LAB-UC02 Kelola Data Peralatan

| Bagian | Isi |
|---|---|
| Nama Use Case | LAB-UC02 Kelola Data Peralatan |
| Aktor | Petugas Laboratorium |
| Tujuan | Data peralatan terkelola melalui satu fungsi pengelolaan bersama |
| Deskripsi | Petugas membuka fungsi pengelolaan data peralatan, memilih bentuk pengelolaan, dan menyimpan perubahan. Bentuk tambah, ubah, dan hapus dijabarkan pada tabel khususnya masing-masing |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Petugas membuka fungsi Kelola Data Peralatan | 2. Sistem menampilkan daftar data peralatan |
| 3. Petugas memilih bentuk pengelolaan, yaitu tambah, ubah, atau hapus | 4. Sistem menampilkan formulir sesuai bentuk pengelolaan yang dipilih |
| 5. Petugas mengisi atau mengonfirmasi data | 6. Sistem memeriksa kelengkapan dankeabsahan data |
| 7. Petugas menyimpan perubahan | 8. Sistem menyimpan perubahan dan menampilkan konfirmasi |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 9. Data tidak lengkap atau tidak sah (cabang dari langkah 6) | 10. Sistem menolak penyimpanan dan menampilkan pesan kesalahan data |

**Skenario Akhir**

Use case selesai jika perubahan data peralatan tersimpan; jika data tidak lengkap atau tidak sah, perubahan tidak tersimpan.

## LAB-UC08 Tambah Data Peralatan

| Bagian | Isi |
|---|---|
| Nama Use Case | LAB-UC08 Tambah Data Peralatan |
| Aktor | Petugas Laboratorium |
| Tujuan | Data peralatan baru tersimpan sebagai bentuk khusus dari pengelolaan data peralatan |
| Deskripsi | Petugas mengisi data peralatan baru dan menyimpan data tersebut; langkah bersama mengikuti Tabel skenario LAB-UC02 |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Petugas membuka fungsi Tambah Data Peralatan | 2. Sistem menampilkan formulir data peralatan baru |
| 3. Petugas mengisi data peralatan baru | 4. Sistem memeriksa kelengkapan data |
| 5. Petugas menyimpan data | 6. Sistem menyimpan data peralatan baru dan menampilkan konfirmasi |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 7. Data tidak lengkap (cabang dari langkah 4) | 8. Sistem menolak penyimpanan dan meminta petugas melengkapi data |

**Skenario Akhir**

Use case selesai jika data peralatan baru tersimpan; jika data tidak lengkap, data tidak tersimpan.

## LAB-UC09 Ubah Data Peralatan

| Bagian | Isi |
|---|---|
| Nama Use Case | LAB-UC09 Ubah Data Peralatan |
| Aktor | Petugas Laboratorium |
| Tujuan | Data peralatan berubah sebagai bentuk khusus dari pengelolaan data peralatan |
| Deskripsi | Petugas memilih data peralatan, mengubah datanya, dan menyimpan perubahan; langkah bersama mengikuti Tabel skenario LAB-UC02 |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Petugas memilih data peralatan yang akan diubah | 2. Sistem menampilkan data peralatan saat ini |
| 3. Petugas mengubah data peralatan | 4. Sistem memeriksa perubahan data |
| 5. Petugas menyimpan perubahan | 6. Sistem menyimpan data yang diubah dan menampilkan konfirmasi |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 7. Data peralatan tidak ditemukan (cabang dari langkah 2) | 8. Sistem menampilkan pesan data peralatan tidak ditemukan |

**Skenario Akhir**

Use case selesai jika perubahan data peralatan tersimpan; jika data tidak ditemukan, perubahan tidak tersimpan.

## LAB-UC10 Hapus Data Peralatan

| Bagian | Isi |
|---|---|
| Nama Use Case | LAB-UC10 Hapus Data Peralatan |
| Aktor | Petugas Laboratorium |
| Tujuan | Data peralatan terhapus sebagai bentuk khusus dari pengelolaan data peralatan |
| Deskripsi | Petugas memilih data peralatan, mengonfirmasi penghapusan, dan menyimpan perubahan; langkah bersama mengikuti Tabel skenario LAB-UC02 |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Petugas memilih data peralatan yang akan dihapus | 2. Sistem memeriksa peralatan tidak sedang dipinjam dan tidak memiliki pengajuan aktif |
| 3. Petugas mengonfirmasi penghapusan | 4. Sistem menghapus data peralatan dan menampilkan konfirmasi penghapusan |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 5. Peralatan sedang dipinjam atau memiliki pengajuan aktif (cabang dari langkah 2) | 6. Sistem menolak penghapusan dan menampilkan pesan peralatan masih terpakai |

**Skenario Akhir**

Use case selesai jika data peralatan terhapus; jika peralatan sedang dipinjam atau memiliki pengajuan aktif, data tidak terhapus.

## LAB-UC06 Proses Keputusan Peminjaman

| Bagian | Isi |
|---|---|
| Nama Use Case | LAB-UC06 Proses Keputusan Peminjaman |
| Aktor | Petugas Laboratorium |
| Tujuan | Pengajuan peminjaman mendapat keputusan setuju atau tolak |
| Deskripsi | Petugas memeriksa pengajuan yang berstatus Menunggu Keputusan, menetapkan persetujuan atau penolakan, dan sistem menyampaikan keputusan |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Petugas membuka daftar pengajuan yang berstatus Menunggu Keputusan | 2. Sistem menampilkan daftar pengajuan tersebut |
| 3. Petugas memilih pengajuan dan menetapkan persetujuan | 4. Sistem mengubah status pengajuan menjadi Disetujui dan menampilkan konfirmas |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 5. Petugas menetapkan penolakan (cabang dari langkah 4) | 6. Sistem mengubah status pengajuan menjadi Ditolak dan menampilkan konfirmasi penolakan |
| 7. Pengajuan tidak ditemukan atau statusnya sudah berubah (cabang dari langkah 2) | 8. Sistem menampilkan pesan pengajuan tidak dapat diproses |

**Skenario Akhir**

Use case selesai jika pengajuan berstatus Disetujui atau Ditolak; jika pengajuan tidak dapat diproses, status tidak berubah.

## LAB-UC07 Lihat Laporan Peminjaman

| Bagian | Isi |
|---|---|
| Nama Use Case | LAB-UC07 Lihat Laporan Peminjaman |
| Aktor | Kepala Laboratorium |
| Tujuan | Laporan peminjaman dapat dilihat oleh kepala laboratorium |
| Deskripsi | Kepala Laboratorium membuka fungsi laporan dan melihat laporan peminjaman pada periode yang dipilih |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Kepala Laboratorium membuka fungsi Lihat Laporan Peminjaman | 2. Sistem menampilkan daftar periode laporan |
| 3. Kepala Laboratorium memilih periode | 4. Sistem menampilkan laporan peminjaman periode tersebut |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 5. Tidak ada data peminjaman pada periode yang dipilih (cabang dari langkah 4) | 6. Sistem menampilkan pesan tidak ada data peminjaman pada periode tersebut |

**Skenario Akhir**

Use case selesai jika laporan periode yang dipilih ditampilkan; jika tidak ada data, use case selesai dengan pesan tersebut.

## LAB-UC11 Catat Pengembalian Peralatan

| Bagian | Isi |
|---|---|
| Nama Use Case | LAB-UC11 Catat Pengembalian Peralatan |
| Aktor | Petugas Laboratorium |
| Tujuan | Pengembalian tercatat dan status peminjaman serta kondisi peralatan terbarui |
| Deskripsi | Petugas memilih peminjaman yang akan dikembalikan, mengonfirmasi alat yang kembali, dan menyimpan pencatatan. Prasyarat: peminjaman berstatus Dipinjam |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Petugas memilih peminjaman yang akan dikembalikan | 2. Sistem menampilkan data peminjaman terpilih dan statusnya |
| 3. Petugas mengonfirmasi alat yang kembali dan jumlahnya | 4. Sistem menampung konfirmasi petugas |
| 5. Sistem memeriksa status peminjaman harus Dipinjam | 6. Sistem menjalankan Periksa Kondisi Peralatan (lihat Tabel skenario LAB-UC12) |
| 7. Petugas menyimpan pencatatan pengembalian | 8. Sistem menyimpan tanggal kembali dan kondisi serta mengubah status peminjaman menjadi Selesai |
| 9. Petugas melihat konfirmasi | 10. Sistem menampilkan ringkasan pengembalian |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 11. Status bukan Dipinjam (cabang dari langkah 5) | 12. Sistem menolak pencatatan dan menampilkan status peminjaman saat ini |
| 13. Kondisi Rusak Ringan atau Rusak Berat dicatat pada langkah 6 (cabang dari langkah 6) | 14. Sistem tetap menyimpan pencatatan, menandai kondisi tersebut pada data peralatan, dan pengembalian tetap tercatat tanpa denda |
| 15. Jumlah alat yang kembali tidak sesuai (cabang dari langkah 3) | 16. Sistem meminta petugas memeriksa kembali isian sebelum penyimpanan |

**Skenario Akhir**

Use case selesai jika pengembalian tercatat dengan tanggal kembali dan kondisi peralatan serta status peminjaman menjadi Selesai; jika status bukan Dipinjam, tidak ada pengembalian baru yang tercatat dan status peminjaman tidak berubah.

## LAB-UC12 Periksa Kondisi Peralatan

| Bagian | Isi |
|---|---|
| Nama Use Case | LAB-UC12 Periksa Kondisi Peralatan |
| Aktor | Petugas Laboratorium (berjalan di dalam LAB- UC11 Catat Pengembalian Peralatan) |
| Tujuan | Kondisi peralatan yang dikembalikan terperiksa dan tercatat |
| Deskripsi | Sistem memeriksa kondisi peralatan yang dikembalikan dan mencatat nilainya sebagai bagian dari pencatatan pengembalian. Use case ini berjalan di dalam UC11 dan tidak mempunyai interaksi langsung dengan aktor |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Alur pengembalian memanggil Periksa Kondisi Peralatan dengan peralatan yang dikembalikan | 2. Sistem menampilkan pilihan kondisi, yaitu Baik, Rusak Ringan, atau Rusak Berat |
| 3. Petugas memilih nilai kondisi peralatan | 4. Sistem mencatat nilai kondisi pada data pengembalian |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 5. Petugas belum memilih nilai kondisi (cabang dari langkah 4) | 6. Sistem meminta petugas memilih nilai kondisi sebelum pencatatan disimpan |

**Skenario Akhir**

Use case selesai jika nilai kondisi peralatan tercatat pada data pengembalian; jika nilai belum dipilih, pencatatan tidak disimpan sampai nilai dipilih.


