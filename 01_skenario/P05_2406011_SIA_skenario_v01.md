# Skenario Use Case SIA Pertemuan 5

Dokumen ini memuat tujuh tabel skenario use case Sistem Informasi Akademik (SIA-UC07 sampai SIA-UC13). Isi tabel disalin dari `04_model_analisis/P05/SIA/P05_2406011_SIA_skenario_v01.drawio`.

Tabel memakai aktor hasil generalisasi P04: Civitas Akademika untuk SIA-UC07, Dosen untuk SIA-UC08, Mahasiswa untuk SIA-UC09, dan Admin Akademik untuk SIA-UC10 sampai SIA-UC13. Prasyarat dan pascakondisi P04 tetap dipertahankan, termasuk ketentuan bahwa KHS hanya memuat nilai yang sudah dipublikasikan.

## Indeks Tabel Skenario

| ID | Nama Use Case |
|---|---|
| SIA-UC07 | SIA-UC07 Lihat Kalender Akademik |
| SIA-UC08 | SIA-UC08 Input Nilai Mata Kuliah |
| SIA-UC09 | SIA-UC09 Lihat KHS |
| SIA-UC10 | SIA-UC10 Kelola Data Mahasiswa |
| SIA-UC11 | SIA-UC11 Tambah Data Mahasiswa |
| SIA-UC12 | SIA-UC12 Ubah Data Mahasiswa |
| SIA-UC13 | SIA-UC13 Hapus Data Mahasiswa |

## SIA-UC07 Lihat Kalender Akademik

| Bagian | Isi |
|---|---|
| Nama Use Case | SIA-UC07 Lihat Kalender Akademik |
| Aktor | Civitas Akademika (berlaku untuk Mahasiswa dan Dosen) |
| Tujuan | Kalender akademik dapat dilihat oleh civitas akademika pada semester yang dipilih |
| Deskripsi | Civitas Akademika mengakses fitur kalender akademik, menentukan semester yang ingin dilihat, kemudian meninjau daftar agenda resmi institusi beserta jadwal pelaksanaannya. Skenario ini cukup ditulis satu kali menggunakan aktor Civitas Akademika, sedangkan Mahasiswa dan Dosen mewarisi fungsi tersebut melalui hubungan generalisasi aktor. |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Civitas Akademika membuka fungsi Lihat Kalender Akademik | 2. Sistem menyajikan daftar semester yang tersedia dan telah memiliki kalender akademik. |
| 3. Civitas Akademika memilih semester | 4. Sistem menampilkan kalender akademik sesuai semester yang dipilih, mencakup seluruh agenda beserta tanggal mulai dan berakhirnya setiap kegiatan. |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 5.Kalender akademik untuk semester yang dipilih belum tersedia atau belum ditetapkan oleh institusi. | 6. Sistem menampilkan notifikasi bahwa kalender akademik untuk semester yang dipilih belum tersedia. |
| 7. Semester yang dipilih tidak ditemukan dalam daftar semester yang tersedia. | 8. Sistem memberikan notifikasi bahwa semester tidak ditemukan serta mengarahkan Civitas Akademika untuk memilih semester lain. |

**Skenario Akhir**

Use case berakhir ketika kalender akademik dari semester yang dipilih berhasil ditampilkan. Apabila kalender belum ditetapkan atau semester tidak ditemukan, sistem mengakhiri proses dengan menampilkan notifikasi yang sesuai tanpa menampilkan daftar agenda akademik.

## SIA-UC08 Input Nilai Mata Kuliah

| Bagian | Isi |
|---|---|
| Nama Use Case | SIA-UC08 Input Nilai Mata Kuliah |
| Aktor | Dosen |
| Tujuan | Nilai mata kuliah yang diampu tersimpan dan siap ditampilkan pada KHS setelah dipublikasikan |
| Deskripsi | Dosen memilih mata kuliah yang diampu, mengisi nilai setiap mahasiswa, dan mengirim data nilai. Prasyarat: dosen yang menjalankan use case adalah dosen pengampu mata kuliah tersebut |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Dosen mengakses fitur untuk memasukkan nilai mahasiswa pada mata kuliah yang diampu. | 2. Sistem menyajikan daftar mata kuliah yang menjadi tanggung jawab dosen tersebut. |
| 3. Dosen menentukan mata kuliah yang akan diproses untuk penginputan nilai mahasiswa. | 4. Sistem menampilkan daftar mahasiswa yang terdaftar pada mata kuliah terpilih, dilengkapi dengan kolom untuk memasukkan nilai masing-masing mahasiswa. |
| 5. Dosen memasukkan nilai untuk setiap mahasiswa yang mengikuti mata kuliah tersebut. | 6. Sistem menerima dan memproses data nilai yang telah dimasukkan oleh dosen. |
| 7. Dosen mengirimkan data nilai mahasiswa yang telah diinput untuk diproses oleh sistem. | 8. Sistem memvalidasi kelengkapan dan kesesuaian nilai berdasarkan rentang yang telah ditentukan, kemudian menyimpan data nilai apabila seluruh persyaratan terpenuhi. |
| 9. Sistem menampilkan notifikasi kepada dosen bahwa data nilai mahasiswa berhasil disimpan. | 10. Sistem menyajikan rangkuman data nilai mahasiswa yang telah berhasil disimpan. |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 11. Dosen tidak memiliki hak akses untuk mengelola nilai pada mata kuliah tersebut karena bukan merupakan dosen pengampu. | 12. Sistem menolak permintaan akses dan menampilkan notifikasi bahwa dosen yang bersangkutan tidak terdaftar sebagai pengampu mata kuliah tersebut, sehingga daftar mahasiswa tidak ditampilkan. |
| 13. Nilai yang dimasukkan dosen tidak memenuhi ketentuan rentang nilai yang telah ditetapkan oleh sistem. | 14. Sistem menolak penyimpanan nilai yang tidak valid dan menampilkan informasi mengenai nilai yang perlu diperbaiki. Data nilai yang ditolak tidak disimpan ke dalam sistem. |
| 15. Terdapat mahasiswa peserta mata kuliah yang belum memiliki nilai sehingga data penilaian belum memenuhi persyaratan kelengkapan. | 16. Sistem menolak proses pengiriman data nilai dan menampilkan daftar mahasiswa yang belum memiliki nilai. Penyimpanan tidak dilakukan hingga seluruh data penilaian dilengkapi. |

**Skenario Akhir**

Use case berakhir apabila seluruh nilai mahasiswa pada mata kuliah yang diampu berhasil divalidasi, disimpan, dan ringkasan nilai ditampilkan. Apabila dosen bukan pengampu mata kuliah, terdapat nilai di luar rentang yang ditentukan, atau data penilaian belum lengkap, sistem menolak proses penyimpanan. Dalam kondisi tersebut, tidak ada nilai baru yang disimpan dan data nilai sebelumnya tetap dipertahankan.

## SIA-UC09 Lihat KHS

| Bagian | Isi |
|---|---|
| Nama Use Case | SIA-UC09 Lihat KHS |
| Aktor | Mahasiswa |
| Tujuan | KHS semester yang nilainya sudah dipublikasikan dapat dilihat mahasiswa |
| Deskripsi | Mahasiswa membuka fungsi Lihat KHS, memilih semester, dan sistem menampilkan KHS yang hanya memuat nilai yang sudah dipublikasikan. Use case ini tidak mengubah data akademik |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Mahasiswa mengakses fitur untuk melihat Kartu Hasil Studi (KHS) yang memuat hasil penilaian akademiknya. | 2. Sistem menyajikan daftar semester yang telah memiliki data hasil studi mahasiswa. |
| 3. Mahasiswa memilih semester yang ingin ditinjau hasil studinya. | 4. Sistem menampilkan Kartu Hasil Studi (KHS) berdasarkan semester yang dipilih, yang mencakup daftar mata kuliah, jumlah SKS, nilai yang telah dipublikasikan, serta Indeks Prestasi Semester (IPS). |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 5. Nilai akademik untuk semester yang dipilih belum dipublikasikan oleh institusi. | 6. Sistem menampilkan notifikasi bahwa Kartu Hasil Studi (KHS) untuk semester yang dipilih belum tersedia, sehingga data nilai tidak ditampilkan. |
| 7. Semester yang dipilih belum memiliki data akademik mahasiswa dalam sistem. | 8. Sistem menampilkan notifikasi bahwa tidak ditemukan data akademik mahasiswa pada semester yang dipilih. |

**Skenario Akhir**

Use case berakhir apabila Kartu Hasil Studi (KHS) untuk semester yang dipilih berhasil ditampilkan. Apabila nilai belum dipublikasikan atau semester tersebut belum memiliki data akademik, sistem mengakhiri proses dengan menampilkan notifikasi yang sesuai tanpa menampilkan informasi nilai.

## SIA-UC10 Kelola Data Mahasiswa

| Bagian | Isi |
|---|---|
| Nama Use Case | SIA-UC10 Kelola Data Mahasiswa |
| Aktor | Admin Akademik |
| Tujuan | Data mahasiswa terkelola melalui satu fungsi pengelolaan bersama |
| Deskripsi | Admin Akademik membuka fungsi pengelolaan data mahasiswa, memilih bentuk pengelolaan, dan menyimpan perubahan. Bentuk tambah, ubah, dan hapus dijabarkan pada tabel khususnya masing-masing. Tabel ini adalah skenario umum yang dirujuk oleh SIA-UC11, SIA-UC12, dan SIA-UC13. |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Admin Akademik mengakses fitur untuk mengelola data mahasiswa dalam sistem akademik. | 2. Sistem menyajikan daftar informasi mahasiswa yang tersimpan dalam basis data. |
| 3. Admin Akademik menentukan tindakan pengelolaan data mahasiswa yang akan dilakukan, meliputi penambahan, perubahan, atau penghapusan data. | 4. Sistem menampilkan formulir sesuai tindakan yang dipilih oleh Admin Akademik, kemudian menjalankan skenario pengelolaan data yang relevan sebagaimana dijelaskan pada Tabel Skenario SIA-UC11, SIA-UC12, atau SIA-UC13. |
| 5. Admin Akademik melengkapi atau mengonfirmasi informasi mahasiswa sesuai dengan tindakan pengelolaan yang dipilih. | 6. Sistem melakukan validasi terhadap kelengkapan dan keakuratan data mahasiswa berdasarkan ketentuan yang berlaku. |
| 7. Admin Akademik mengonfirmasi dan mengirimkan perubahan data mahasiswa untuk disimpan ke dalam sistem. | 8. Sistem menyimpan perubahan data mahasiswa yang telah divalidasi, kemudian menampilkan notifikasi bahwa proses pengelolaan data berhasil dilakukan. |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 9. Data mahasiswa yang dimasukkan atau diperbarui tidak memenuhi persyaratan kelengkapan maupun ketentuan validitas yang ditetapkan sistem. | 10. Sistem membatalkan proses penyimpanan dan menampilkan notifikasi kesalahan yang menjelaskan data yang tidak valid atau belum lengkap, tanpa melakukan perubahan terhadap data mahasiswa yang tersimpan sebelumnya. |

**Skenario Akhir**

Use case berakhir apabila perubahan data mahasiswa berhasil disimpan dan sistem menampilkan notifikasi konfirmasi. Apabila data yang dimasukkan tidak lengkap atau tidak memenuhi ketentuan validasi, sistem membatalkan proses penyimpanan sehingga tidak terjadi perubahan dan data mahasiswa tetap seperti kondisi sebelumnya.

## SIA-UC11 Tambah Data Mahasiswa

| Bagian | Isi |
|---|---|
| Nama Use Case | SIA-UC11 Tambah Data Mahasiswa |
| Aktor | Admin Akademik |
| Tujuan | Data mahasiswa baru tersimpan sebagai bentuk khusus dari pengelolaan data mahasiswa |
| Deskripsi | Admin Akademik mengisi data mahasiswa baru dan menyimpan data tersebut; langkah bersama mengikuti Tabel skenario SIA-UC10. |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Admin Akademik mengakses fitur untuk menambahkan data mahasiswa baru ke dalam sistem akademik. | 2. Sistem menyajikan formulir pendaftaran mahasiswa baru yang memuat informasi NIM, nama lengkap, program studi, dan tahun angkatan. |
| 3. Admin Akademik memasukkan seluruh informasi mahasiswa baru sesuai dengan kolom yang tersedia pada formulir. | 4. Sistem memvalidasi kelengkapan informasi mahasiswa serta memeriksa bahwa NIM yang dimasukkan belum digunakan atau terdaftar dalam basis data. |
| 5. Admin Akademik mengonfirmasi dan mengirimkan data mahasiswa baru untuk diproses dan disimpan ke dalam sistem. | 6. Sistem menyimpan data mahasiswa baru ke dalam basis data dan menampilkan notifikasi bahwa proses penambahan mahasiswa berhasil dilakukan. |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 7. NIM yang dimasukkan oleh Admin Akademik telah terdaftar dalam basis data sehingga tidak dapat digunakan untuk menambahkan mahasiswa baru. | 8. Sistem menolak proses penyimpanan dan menampilkan notifikasi bahwa NIM yang dimasukkan telah digunakan atau terdaftar dalam basis data. |
| 9. Data mahasiswa baru yang diinput oleh Admin Akademik belum memenuhi persyaratan kelengkapan informasi yang ditentukan oleh sistem. | 10. Sistem membatalkan proses penyimpanan dan menampilkan notifikasi agar Admin Akademik melengkapi data mahasiswa yang masih kosong atau belum sesuai ketentuan. |

**Skenario Akhir**

Use case berakhir apabila data mahasiswa baru berhasil disimpan ke dalam sistem. Apabila NIM telah terdaftar atau data yang dimasukkan belum lengkap, sistem menolak proses penyimpanan sehingga tidak ada data mahasiswa baru yang ditambahkan ke dalam basis data.

## SIA-UC12 Ubah Data Mahasiswa

| Bagian | Isi |
|---|---|
| Nama Use Case | SIA-UC12 Ubah Data Mahasiswa |
| Aktor | Admin Akademik |
| Tujuan | Data mahasiswa berubah sebagai bentuk khusus dari pengelolaan data mahasiswa |
| Deskripsi | Admin Akademik memilih data mahasiswa, mengubah datanya, dan menyimpan perubahan; langkah bersama mengikuti Tabel skenario SIA-UC10. |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Admin Akademik menentukan data mahasiswa yang akan diperbarui dari daftar mahasiswa yang tersedia. | 2. Sistem menampilkan informasi mahasiswa yang tersimpan saat ini, meliputi NIM, nama lengkap, program studi, dan tahun angkatan. |
| 3. Admin Akademik memperbarui informasi mahasiswa sesuai dengan perubahan data yang diperlukan. | 4. Sistem memvalidasi perubahan informasi mahasiswa serta memastikan NIM yang digunakan tetap bersifat unik dan tidak terdaftar pada mahasiswa lain. |
| 5. Admin Akademik mengonfirmasi dan mengirimkan data mahasiswa yang telah diperbarui untuk disimpan ke dalam sistem. | 6. Sistem menyimpan pembaruan data mahasiswa ke dalam basis data dan menampilkan notifikasi bahwa perubahan berhasil dilakukan. |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 7. Data mahasiswa yang dipilih tidak ditemukan dalam basis data sistem. | 8. Sistem menampilkan notifikasi bahwa data mahasiswa yang akan diperbarui tidak ditemukan dalam basis data. |
| 9. NIM yang dimasukkan sebagai hasil perubahan telah terdaftar dan digunakan oleh mahasiswa lain dalam basis data. | 10. Sistem menolak proses penyimpanan perubahan dan menampilkan notifikasi bahwa NIM yang dimasukkan telah digunakan oleh mahasiswa lain. |

**Skenario Akhir**

Use case berakhir apabila perubahan data mahasiswa berhasil disimpan ke dalam sistem. Apabila data mahasiswa tidak ditemukan atau NIM yang digunakan telah terdaftar pada mahasiswa lain, sistem membatalkan proses penyimpanan sehingga perubahan tidak diterapkan dan data mahasiswa tetap dalam kondisi sebelumnya.

## SIA-UC13 Hapus Data Mahasiswa

| Bagian | Isi |
|---|---|
| Nama Use Case | SIA-UC13 Hapus Data Mahasiswa |
| Aktor | Admin Akademik |
| Tujuan | Data mahasiswa terhapus sebagai bentuk khusus dari pengelolaan data mahasiswa |
| Deskripsi | Admin Akademik memilih data mahasiswa, mengonfirmasi penghapusan, dan sistem megnhapus data tersebut; langkah bersama mengikuti Tabel skenario SIA-UC10. Syarat: mahasiswa tidak memiliki data akademik aktif. |

**Skenario Normal**

| Kegiatan | Respons Sistem |
|---|---|
| 1. Admin Akademik menentukan data mahasiswa yang akan dihapus dari daftar mahasiswa yang tersedia dalam sistem. | 2. Sistem memeriksa apakah mahasiswa yang dipilih tidak memiliki keterkaitan dengan data akademik aktif, meliputi Kartu Rencana Studi (KRS), Kartu Hasil Studi (KHS), dan data nilai. |
| 3. Admin Akademik memberikan persetujuan untuk melanjutkan proses penghapusan data mahasiswa yang telah dipilih. | 4. Sistem menghapus data mahasiswa dari basis data dan menampilkan notifikasi bahwa proses penghapusan berhasil dilakukan. |

**Skenario Alternatif**

| Kegiatan | Respons Sistem |
|---|---|
| 5. Mahasiswa yang dipilih masih memiliki keterkaitan dengan data akademik aktif, seperti KRS, KHS, atau nilai yang tersimpan dalam sistem. | 6. Sistem membatalkan proses penghapusan dan menampilkan notifikasi bahwa data mahasiswa tidak dapat dihapus karena masih memiliki keterkaitan dengan data akademik aktif. |

**Skenario Akhir**

Use case berakhir apabila data mahasiswa berhasil dihapus dari sistem dan notifikasi konfirmasi penghapusan ditampilkan. Apabila mahasiswa masih memiliki keterkaitan dengan data akademik aktif, sistem menolak proses penghapusan sehingga data mahasiswa tetap tersimpan dan tidak mengalami perubahan.


