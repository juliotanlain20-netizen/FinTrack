# SPESIFIKASI KEBUTUHAN PERANGKAT LUNAK (SKPL)

## FinTrack: Personal Finance Management System

**Mata Kuliah:** Implementasi dan Pengujian Perangkat Lunak  
**Program Studi:** Informatika, Direktorat Kampus Surabaya, Universitas Telkom  
**Dosen Pengampu:** Daud Muhajir, S.Kom., M.Kom.  
**Versi Dokumen:** 1.3  
**Tahun:** 2026

### Anggota Kelompok

| No. | Nama | NIM |
|---|---|---|
| 1 | Fathir Al Farih | 103072400002 |
| 2 | Bethari Nevyta Amaries | 103072430016 |
| 3 | A'ilah Nailul Fa'izah | 103072400042 |
| 4 | Julio Chrysanto Tanlain | 103072400110 |
| 5 | Misael Arafian Fonataba | 103072400017 |

---

## Riwayat Perubahan Dokumen

| Versi | Tanggal | Deskripsi Perubahan | Penulis |
|---|---|---|---|
| 1.0 | 5 November 2026 | Pembuatan dokumen awal SKPL FinTrack. | Kelompok FinTrack |
| 1.1 | 21 Desember 2026 | Pembaruan kebutuhan data berdasarkan struktur database terbaru, meliputi entitas, atribut, dan relasi antartabel. | Kelompok FinTrack |
| 1.2 | 24 Desember 2026 | Pembaruan ruang lingkup, kebutuhan fungsional, batasan sistem, dan kebutuhan integrasi berdasarkan implementasi Budget Management, AI Budget Recommendation, serta E-Toll Card Shop. | Kelompok FinTrack |
| 1.2.1 | 24 Desember 2026 | Penambahan referensi penulisan dan penjelasan antarmuka komunikasi untuk fitur tambahan. | Kelompok FinTrack |
| 1.3 | 27 Desember 2026 | Penyesuaian kebutuhan fungsional, nonfungsional, kebutuhan data, serta integrasi sistem agar sesuai dengan DPPL versi 1.4 dan DUPL versi 2.0. | Kelompok FinTrack |

---

## Daftar Isi

1. [Pendahuluan](#1-pendahuluan)
2. [Deskripsi Umum](#2-deskripsi-umum)
3. [Kebutuhan Spesifik](#3-kebutuhan-spesifik)
   - [Kebutuhan Fungsional](#kebutuhan-fungsional)
   - [Kebutuhan Nonfungsional](#kebutuhan-nonfungsional)
4. [Kebutuhan Antarmuka](#4-kebutuhan-antarmuka)
5. [Kebutuhan Data](#5-kebutuhan-data)
6. [Lampiran](#6-lampiran)

---

# 1. Pendahuluan

## 1.1 Tujuan

Dokumen Spesifikasi Kebutuhan Perangkat Lunak (SKPL) ini disusun untuk menjelaskan kebutuhan perangkat lunak FinTrack, yaitu aplikasi Personal Finance Management System yang digunakan untuk membantu pengguna mengelola dan memantau kondisi keuangan pribadi.

Dokumen ini menjadi acuan dalam proses pengembangan, implementasi, dan pengujian aplikasi FinTrack. Kebutuhan yang dijelaskan mencakup kebutuhan fungsional, kebutuhan antarmuka eksternal, kebutuhan nonfungsional, dan kebutuhan data.

SKPL juga digunakan sebagai dasar untuk memastikan kesesuaian antara kebutuhan sistem, rancangan perangkat lunak pada DPPL, dan hasil pengujian yang didokumentasikan pada DUPL.

## 1.2 Ruang Lingkup

FinTrack merupakan aplikasi pengelolaan keuangan pribadi berbasis web yang memungkinkan pengguna mencatat pemasukan dan pengeluaran, mengelola beberapa dompet, membuat anggaran bulanan, serta memantau kondisi keuangan melalui dashboard dan visualisasi keuangan.

Selain fungsi pengelolaan keuangan, FinTrack menyediakan fitur AI Budget Recommendation untuk membantu pengguna memperoleh rekomendasi anggaran berdasarkan kondisi keuangannya. Aplikasi juga menyediakan E-Toll Card Shop yang memungkinkan pengguna melihat katalog dan melakukan pembelian kartu e-toll secara langsung melalui aplikasi.

Fitur utama FinTrack meliputi:

1. Registrasi, login, dan logout.
2. Dashboard keuangan.
3. Pengelolaan transaksi pemasukan dan pengeluaran.
4. Pengelolaan multiple wallets.
5. Pengelolaan kategori transaksi.
6. Riwayat transaksi.
7. Pengelolaan anggaran bulanan.
8. Laporan dan visualisasi keuangan.
9. Ekspor data transaksi ke Excel.
10. Pengelolaan profil dan pengaturan akun.
11. Notifikasi.
12. AI Budget Recommendation.
13. E-Toll Card Shop, termasuk katalog produk, favorit, keranjang, checkout, dan pembayaran melalui Midtrans.

Seluruh fitur tersebut termasuk dalam ruang lingkup aplikasi yang telah diimplementasikan dan menjadi bagian dari pengujian perangkat lunak.

## 1.3 Definisi dan Singkatan

| Istilah | Definisi |
|---|---|
| FinTrack | Aplikasi pengelolaan keuangan pribadi. |
| User | Pengguna aplikasi FinTrack. |
| Income | Transaksi pemasukan. |
| Expense | Transaksi pengeluaran. |
| Wallet | Dompet atau sumber dana pengguna. |
| Budget | Anggaran pengeluaran berdasarkan kategori dalam periode tertentu. |
| Warning Threshold | Persentase ambang batas penggunaan anggaran yang memicu peringatan. |
| Dashboard | Halaman yang menampilkan ringkasan kondisi keuangan pengguna. |
| Transaction History | Riwayat transaksi yang telah dicatat pengguna. |
| Toast Notification | Notifikasi singkat yang muncul sementara pada antarmuka. |
| XLSX | Format berkas Microsoft Excel. |
| AI | Artificial Intelligence atau kecerdasan buatan. |
| AI Budget Recommendation | Fitur yang menghasilkan rekomendasi anggaran berdasarkan kondisi keuangan pengguna. |
| E-Toll Card Shop | Fitur toko untuk melihat dan membeli produk kartu e-toll melalui FinTrack. |
| Favorites | Daftar produk yang disimpan sebagai favorit pengguna. |
| Cart | Keranjang belanja yang berisi produk pilihan pengguna. |
| Checkout | Proses konfirmasi produk dan informasi pengiriman sebelum pembayaran. |
| Midtrans | Layanan pihak ketiga yang digunakan untuk memproses pembayaran pesanan. |
| API | Application Programming Interface. |
| SKPL | Spesifikasi Kebutuhan Perangkat Lunak. |
| DPPL | Deskripsi Perancangan Perangkat Lunak. |
| DUPL | Dokumen Uji Perangkat Lunak. |

## 1.4 Referensi

1. ISO/IEC/IEEE, *Systems and Software Engineering — Life Cycle Processes — Requirements Engineering*, ISO/IEC/IEEE 29148:2018, 2018.
2. IEEE, *IEEE Recommended Practice for Software Requirements Specifications*, IEEE Std 830-1998, 1998.
3. Kelompok FinTrack, "Dokumen Deskripsi Perancangan Perangkat Lunak (DPPL) FinTrack", Versi 1.4, 2026.
4. Kelompok FinTrack, "Dokumen Uji Perangkat Lunak (DUPL) FinTrack", Versi 2.0, 2026.
5. Java Community Process, "JSR 340: Java Servlet 3.1 Specification." [Online]. Tersedia: https://jcp.org/en/jsr/detail?id=340
6. Apache Software Foundation, "Apache Tomcat 8.5 Documentation." [Online]. Tersedia: https://tomcat.apache.org/tomcat-8.5-doc/
7. Oracle, "MySQL 8.0 Reference Manual." [Online]. Tersedia: https://dev.mysql.com/doc/refman/8.0/en/
8. Bootstrap Team, "Bootstrap Documentation." [Online]. Tersedia: https://getbootstrap.com/docs/
9. Google, "Gemini API Documentation." [Online]. Tersedia: https://ai.google.dev/gemini-api/docs
10. Midtrans, "Midtrans Documentation." [Online]. Tersedia: https://docs.midtrans.com/

---

# 2. Deskripsi Umum

## 2.1 Perspektif Produk

FinTrack merupakan aplikasi berbasis web yang dikembangkan menggunakan Java Servlet dan JavaServer Pages (JSP). Aplikasi menggunakan MySQL/MariaDB sebagai sistem manajemen basis data dan Apache Tomcat sebagai application server.

Pengguna mengakses aplikasi melalui browser. Pada tahap pengembangan dan pengujian, aplikasi dijalankan secara lokal dan belum di-deploy ke server online.

Selain menggunakan basis data untuk menyimpan informasi pengguna dan transaksi, FinTrack terintegrasi dengan layanan eksternal untuk mendukung fitur AI Budget Recommendation dan pembayaran pada E-Toll Card Shop.

AI Budget Recommendation menggunakan layanan Google GenAI untuk menghasilkan rekomendasi anggaran berdasarkan informasi keuangan pengguna. Sementara itu, E-Toll Card Shop menggunakan Midtrans sebagai payment gateway untuk memproses pembayaran pesanan.

## 2.2 Fungsi Produk

Fungsi utama aplikasi FinTrack adalah:

- Mengelola akun pengguna.
- Mencatat pemasukan dan pengeluaran.
- Mengelola beberapa dompet beserta saldo masing-masing.
- Mengelola kategori transaksi.
- Mengatur anggaran pengeluaran bulanan.
- Memantau penggunaan anggaran dan peringatan threshold.
- Menampilkan ringkasan dan visualisasi keuangan.
- Mencari, menyaring, dan mengurutkan riwayat transaksi.
- Mengekspor riwayat transaksi ke Excel.
- Menampilkan notifikasi aktivitas dan peringatan anggaran.
- Menghasilkan rekomendasi anggaran menggunakan layanan AI.
- Memungkinkan pengguna menerapkan rekomendasi AI ke Budget Management.
- Menampilkan katalog produk kartu e-toll.
- Menyimpan produk favorit dan mengelola keranjang belanja.
- Memproses checkout dan pembayaran pesanan melalui Midtrans.
- Menampilkan status dan riwayat pesanan kartu e-toll.
- Menampilkan informasi nomor resi pengiriman apabila tersedia.

## 2.3 Karakteristik Pengguna

FinTrack memiliki satu jenis pengguna, yaitu User.

| Aktor | Deskripsi |
|---|---|
| User | Pengguna yang memiliki akun dan dapat menggunakan fitur pengelolaan keuangan pribadi serta melakukan pembelian produk melalui FinTrack. |

Sistem belum menyediakan role Admin dengan halaman pengelolaan khusus. Pengelolaan produk dan data toko dilakukan melalui pengelolaan database atau backend oleh tim pengembang.

## 2.4 Batasan Sistem

1. Aplikasi dikembangkan menggunakan Java Servlet dan JSP.
2. Basis data menggunakan MySQL/MariaDB sesuai konfigurasi lingkungan pengembangan.
3. Pengguna harus memiliki akun untuk mengakses fitur utama aplikasi.
4. Satu akun dapat digunakan untuk login melalui beberapa perangkat atau browser secara bersamaan.
5. Aplikasi menggunakan Bahasa Inggris pada antarmukanya.
6. Nominal keuangan menggunakan mata uang Rupiah (IDR).
7. Periode anggaran yang tersedia adalah bulanan.
8. Pengguna tidak dapat menghapus akun sendiri.
9. Transaksi yang telah disimpan tidak dapat diedit; pengguna hanya dapat menambahkan atau menghapus transaksi.
10. Pengguna dapat mengubah saldo dompet secara manual tanpa harus membuat transaksi baru.
11. Saldo awal dompet sebesar Rp0 diperbolehkan.
12. Kategori tambahan yang dibuat pengguna saat ini dapat dilihat oleh pengguna lain karena sistem belum menerapkan pembatasan kategori berdasarkan pemilik.
13. Nominal anggaran yang telah dibuat tidak dapat diedit. Pengguna hanya dapat mengubah Warning Threshold.
14. Satu permintaan AI Budget Recommendation memproses satu kategori pengeluaran. Untuk kategori lain, pengguna harus membuat permintaan baru.
15. Rekomendasi AI tidak diterapkan secara otomatis tanpa tindakan pengguna.
16. Rekomendasi anggaran menggunakan layanan AI eksternal sehingga prosesnya bergantung pada ketersediaan layanan tersebut.
17. Pembayaran pada E-Toll Card Shop menggunakan integrasi Midtrans.
18. Proses pembayaran yang didokumentasikan menggunakan Midtrans Sandbox.
19. Pelacakan pengiriman pesanan ditampilkan melalui informasi nomor resi dan situs jasa pengiriman, bukan melalui pelacakan langsung di dalam aplikasi.
20. Pembatalan pesanan hanya dapat dilakukan sebelum pembayaran dilakukan.
21. Sistem belum menyediakan halaman Admin khusus untuk mengelola toko.
22. Checkout memerlukan alamat pengiriman yang diambil dari informasi profil pengguna.

## 2.5 Lingkungan Operasi

| Komponen | Teknologi |
|---|---|
| Sistem Operasi Pengembangan | Windows 11 |
| Bahasa Pemrograman Backend | Java |
| Target Kompilasi Java | Java 8 |
| JDK Runtime Pengembangan | OpenJDK 25.0.2 Temurin |
| Frontend | JSP, HTML, CSS, Bootstrap 5.3.0 |
| Backend | Java Servlet |
| Database | MySQL/MariaDB |
| Database Management Tool | HeidiSQL |
| Application Server | Apache Tomcat 8.5.96 |
| Build Tool | Apache Maven |
| IDE | Apache NetBeans / Visual Studio Code |
| Version Control | Git |
| Repository Hosting | GitHub |
| Browser Pengujian | Google Chrome dan Brave |
| Integrasi AI | Google GenAI |
| Integrasi Pembayaran | Midtrans |

Database yang digunakan pada lingkungan pengujian adalah MariaDB 10.4.32 yang kompatibel dengan MySQL. DPPL juga mencatat MySQL Community Server versi 8.0.46 sebagai lingkungan database yang digunakan pada konfigurasi pengembangan.

---

# 3. Kebutuhan Fungsional

## 3.1 Manajemen Akun

| ID | Kebutuhan Fungsional |
|---|---|
| FR-001 | Sistem menyediakan fitur registrasi akun pengguna. |
| FR-002 | Sistem menyediakan fitur login menggunakan email atau username dan password. |
| FR-003 | Sistem menyediakan fitur logout. |
| FR-004 | Sistem memvalidasi keunikan username dan email saat registrasi. |
| FR-005 | Sistem memvalidasi kesesuaian password dan confirm password. |
| FR-006 | Sistem melakukan hashing password menggunakan BCrypt sebelum disimpan ke database. |
| FR-007 | Sistem memverifikasi password menggunakan BCrypt saat login. |
| FR-008 | Sistem mempertahankan status login menggunakan session. |
| FR-009 | Sistem membatasi akses halaman yang memerlukan autentikasi bagi pengguna yang belum login. |

Password yang disimpan pada database berbentuk hash. Proses verifikasi login dilakukan dengan membandingkan password yang dimasukkan pengguna terhadap hash yang tersimpan.

## 3.2 Dashboard

| ID | Kebutuhan Fungsional |
|---|---|
| FR-010 | Sistem menampilkan total saldo pengguna. |
| FR-011 | Sistem menampilkan total pemasukan. |
| FR-012 | Sistem menampilkan total pengeluaran. |
| FR-013 | Sistem menampilkan Spending Overview dalam bentuk grafik. |
| FR-014 | Sistem menampilkan Recent Activity. |
| FR-015 | Sistem menampilkan kategori dengan pengeluaran tertinggi. |
| FR-016 | Sistem menampilkan rata-rata pengeluaran. |
| FR-017 | Sistem menampilkan Category Breakdown. |
| FR-018 | Sistem menampilkan Transaction Overview dalam bentuk grafik tahunan. |
| FR-019 | Sistem menampilkan ringkasan bernilai nol apabila pengguna belum memiliki transaksi. |

Dashboard bulanan menampilkan informasi keuangan berdasarkan bulan berjalan secara otomatis.

## 3.3 Manajemen Transaksi

| ID | Kebutuhan Fungsional |
|---|---|
| FR-020 | Sistem menyediakan pencatatan transaksi pemasukan. |
| FR-021 | Sistem menyediakan pencatatan transaksi pengeluaran. |
| FR-022 | Sistem menyediakan daftar riwayat transaksi. |
| FR-023 | Sistem menyediakan fitur penghapusan transaksi. |
| FR-024 | Sistem memperbarui saldo dompet secara otomatis berdasarkan transaksi yang ditambahkan. |
| FR-025 | Sistem menyesuaikan saldo dompet ketika transaksi dihapus. |
| FR-026 | Sistem menyediakan pencarian transaksi berdasarkan Transaction Name. |
| FR-027 | Sistem menyediakan pengurutan transaksi berdasarkan Newest, Oldest, Highest, dan Lowest. |
| FR-028 | Sistem menyediakan pemilihan jenis transaksi Income dan Expense. |

Data transaksi meliputi nama transaksi, nominal, tanggal transaksi, kategori, dompet yang digunakan, jenis transaksi, dan catatan.

Transaksi yang telah disimpan tidak dapat diedit. Pengguna hanya dapat menambahkan dan menghapus transaksi.

## 3.4 Manajemen Dompet

| ID | Kebutuhan Fungsional |
|---|---|
| FR-029 | Sistem menyediakan fitur penambahan dompet. |
| FR-030 | Sistem menyediakan fitur melihat daftar dompet. |
| FR-031 | Sistem menyediakan fitur perubahan informasi dompet. |
| FR-032 | Sistem menyediakan fitur penghapusan dompet. |
| FR-033 | Sistem menyediakan jenis dompet E-Wallet/Digital dan Physical Card/Cash. |
| FR-034 | Sistem memperbolehkan pengguna mengisi saldo awal sebesar Rp0 atau lebih. |
| FR-035 | Sistem memperbarui saldo dompet berdasarkan transaksi. |
| FR-036 | Sistem memungkinkan pengguna mengubah saldo dompet secara langsung. |
| FR-037 | Sistem menampilkan saldo dompet sesuai nilai saldo yang tersimpan. |

Informasi dompet dapat mencakup nama dompet, nomor akun atau nomor telepon, jenis dompet, nama penyedia, dan saldo.

Saldo dompet dapat berubah melalui transaksi maupun pembaruan manual oleh pengguna.

Apabila dompet dihapus, riwayat transaksi yang pernah menggunakan dompet tersebut tetap tersimpan, tetapi nama dompet tidak lagi ditampilkan pada riwayat transaksi.

## 3.5 Manajemen Kategori

| ID | Kebutuhan Fungsional |
|---|---|
| FR-038 | Sistem menyediakan kategori transaksi bawaan. |
| FR-039 | Sistem memungkinkan pengguna menambahkan kategori pribadi. |
| FR-040 | Sistem memungkinkan pengguna mengubah kategori pribadi. |
| FR-041 | Sistem memungkinkan pengguna menghapus kategori pribadi. |
| FR-042 | Sistem menampilkan kategori bawaan dan kategori tambahan yang tersedia pada aplikasi. Kategori tambahan saat ini dapat dilihat oleh semua pengguna. |
| FR-043 | Sistem mempertahankan riwayat transaksi setelah kategori dihapus, tetapi nama kategori yang dihapus tidak lagi ditampilkan pada riwayat tersebut. |

Kategori digunakan untuk mengelompokkan transaksi pemasukan dan pengeluaran.

Kategori tambahan saat ini belum memiliki pembatasan berdasarkan pemilik. Pembatasan akses kategori berdasarkan pembuatnya belum diterapkan pada versi aplikasi yang didokumentasikan.

## 3.6 Manajemen Budget

| ID | Kebutuhan Fungsional |
|---|---|
| FR-044 | Sistem menyediakan pembuatan budget berdasarkan kategori pengeluaran. |
| FR-045 | Sistem menggunakan periode anggaran bulanan. |
| FR-046 | Sistem mencegah pembuatan budget duplikat untuk kategori dan bulan yang sama. |
| FR-047 | Sistem menyediakan perubahan pengaturan Warning Threshold pada budget. |
| FR-048 | Sistem menyediakan fitur penghapusan budget. |
| FR-049 | Sistem menghitung penggunaan budget berdasarkan transaksi pengeluaran yang sesuai dengan kategori dan periode. |
| FR-050 | Sistem menyediakan pengaturan Warning Threshold. |
| FR-051 | Sistem menampilkan notifikasi ketika penggunaan budget mencapai Warning Threshold. |
| FR-052 | Sistem menampilkan satu notifikasi ketika threshold tercapai. |

Penggunaan anggaran dihitung berdasarkan transaksi pengeluaran yang sesuai dengan kategori dan periode anggaran.

Pengguna dapat mengubah Warning Threshold untuk menentukan persentase penggunaan anggaran yang akan memicu peringatan.

Nominal anggaran yang telah dibuat tidak dapat diedit. Pengguna dapat menghapus anggaran apabila tidak lagi diperlukan.

Penghapusan anggaran tidak menghapus transaksi yang sebelumnya digunakan dalam perhitungan anggaran.

Sistem melakukan validasi untuk mencegah pembuatan anggaran duplikat pada kategori dan periode yang sama.

## 3.7 Laporan dan Ekspor Data

| ID | Kebutuhan Fungsional |
|---|---|
| FR-053 | Sistem menyediakan ringkasan dan visualisasi keuangan melalui Dashboard. |
| FR-054 | Sistem menyediakan ekspor seluruh riwayat transaksi ke format XLSX. |
| FR-055 | Sistem mengunduh file hasil ekspor langsung ke perangkat pengguna. |

Kolom pada file ekspor meliputi:

1. Tanggal.
2. Waktu.
3. Kategori.
4. Nama Transaksi.
5. Tipe.
6. Nominal.
7. Catatan.

Visualisasi keuangan, termasuk Transaction Overview tahunan, ditampilkan pada Dashboard.

Ekspor transaksi dilakukan melalui fitur ekspor yang tersedia pada aplikasi. Sistem tidak menyediakan halaman Reports tersendiri.

## 3.8 Profil dan Pengaturan Akun

| ID | Kebutuhan Fungsional |
|---|---|
| FR-056 | Sistem menampilkan informasi profil pengguna. |
| FR-057 | Sistem memungkinkan pengguna mengubah informasi profil. |
| FR-058 | Sistem memungkinkan pengguna mengubah password. |
| FR-059 | Sistem tidak menyediakan fitur penghapusan akun oleh pengguna. |

Informasi profil yang dapat dikelola meliputi:

- Nama lengkap.
- Username.
- Email.
- Nomor telepon.
- Alamat.
- Password.

Sistem menggunakan avatar bawaan dan tidak menyediakan fitur unggah foto profil.

Informasi nama, nomor telepon, dan alamat pada profil juga digunakan dalam proses checkout E-Toll Card Shop.

## 3.9 Notifikasi

| ID | Kebutuhan Fungsional |
|---|---|
| FR-060 | Sistem menampilkan toast notification setelah aktivitas tertentu. |
| FR-061 | Sistem menyediakan halaman khusus untuk notifikasi Budget Warning Threshold. |
| FR-062 | Sistem memungkinkan pengguna menandai notifikasi sebagai sudah dibaca. |
| FR-063 | Sistem memungkinkan pengguna menghapus notifikasi. |

Terdapat dua bentuk notifikasi:

1. **Toast Notification:** pemberitahuan sementara yang muncul ketika pengguna melakukan aktivitas tertentu, seperti login atau menambahkan transaksi.
2. **Budget Warning Notification:** notifikasi yang tersimpan pada halaman Notifications ketika penggunaan anggaran mencapai Warning Threshold.

Notifikasi peringatan anggaran dapat dibaca kembali setelah pengguna berpindah halaman atau melakukan login kembali.

## 3.10 AI Budget Recommendation

| ID | Kebutuhan Fungsional |
|---|---|
| FR-064 | Sistem menyediakan fitur AI Budget Recommendation untuk menghasilkan rekomendasi anggaran pengguna. |
| FR-065 | Sistem menyediakan pemilihan kategori pengeluaran sebelum proses pembuatan rekomendasi. |
| FR-066 | Sistem mengirimkan konteks kondisi keuangan pengguna yang diperlukan ke layanan AI untuk menghasilkan rekomendasi. |
| FR-067 | Sistem menampilkan hasil rekomendasi anggaran berdasarkan kategori yang dipilih. |
| FR-068 | Sistem memungkinkan pengguna memilih rekomendasi yang ingin diterapkan. |
| FR-069 | Sistem memungkinkan pengguna menerapkan rekomendasi ke Budget Management. |
| FR-070 | Sistem memproses satu kategori pengeluaran pada setiap permintaan rekomendasi. Untuk kategori lainnya, pengguna dapat membuat permintaan rekomendasi baru secara terpisah. |

Fitur AI Budget Recommendation menggunakan layanan Google GenAI sebagai layanan eksternal untuk membantu menghasilkan rekomendasi anggaran.

**Masukan sistem:**
- Kategori pengeluaran yang dipilih pengguna.
- Informasi transaksi yang relevan.
- Informasi kondisi anggaran pengguna.
- Informasi keuangan lain yang diperlukan dalam proses rekomendasi.

**Proses sistem:**

1. Pengguna membuka fitur AI Budget Recommendation.
2. Pengguna memilih satu kategori pengeluaran yang ingin dianalisis.
3. Sistem mengambil informasi keuangan yang diperlukan.
4. Sistem mengirimkan permintaan kepada layanan AI melalui API.
5. Layanan AI memproses informasi dan menghasilkan rekomendasi.
6. Sistem menerima dan menampilkan hasil rekomendasi kepada pengguna.
7. Pengguna dapat menerapkan rekomendasi tersebut ke Budget Management.

**Keluaran sistem:**
- Rekomendasi nominal anggaran.
- Informasi analisis pengeluaran berdasarkan kategori yang dipilih.
- Saran pengelolaan anggaran berdasarkan hasil analisis AI.

Rekomendasi AI berfungsi sebagai saran. Pengguna tetap memiliki kendali untuk memilih rekomendasi yang akan diterapkan. Anggaran tidak berubah secara otomatis tanpa tindakan pengguna.

## 3.11 E-Toll Card Shop

| ID | Kebutuhan Fungsional |
|---|---|
| FR-071 | Sistem menyediakan katalog produk kartu e-toll. |
| FR-072 | Sistem menampilkan informasi produk, termasuk nama, gambar, harga, dan deskripsi. |
| FR-073 | Sistem menyediakan produk kartu e-toll dari penerbit Mandiri e-money, BRIZZI, BCA Flazz, dan BNI TapCash. |
| FR-074 | Sistem menyediakan fitur menambahkan dan menghapus produk dari daftar favorit. |
| FR-075 | Sistem menyediakan fitur menambahkan produk ke keranjang belanja. |
| FR-076 | Sistem menampilkan daftar produk dan jumlah produk pada keranjang. |
| FR-077 | Sistem menyediakan fitur pembelian langsung melalui Buy Now. |
| FR-078 | Sistem menyediakan proses checkout untuk produk yang dipilih. |
| FR-079 | Sistem mewajibkan pengguna mengisi alamat pengiriman pada proses pemesanan. |
| FR-080 | Sistem menyediakan pemilihan produk dan jumlah produk sebelum pesanan dibuat. |
| FR-081 | Sistem mengintegrasikan proses pembayaran pesanan dengan Midtrans. |
| FR-082 | Sistem menyimpan informasi pesanan dan pembayaran. |
| FR-083 | Sistem menampilkan status pesanan kepada pengguna. |
| FR-084 | Sistem menyediakan status pesanan Menunggu Pembayaran, Diproses, Dikirim, dan Selesai. |
| FR-085 | Sistem menyediakan informasi nomor resi untuk pesanan yang dikirim. |
| FR-086 | Sistem menyediakan akses ke situs jasa pengiriman untuk membantu pengguna memeriksa pengiriman berdasarkan nomor resi. |
| FR-087 | Sistem memungkinkan pembatalan pesanan sebelum pembayaran dilakukan. |
| FR-088 | Sistem membedakan status pembayaran dengan status pemrosesan pesanan. |

Produk yang tersedia meliputi:

- Mandiri e-money.
- BRIZZI.
- BCA Flazz.
- BNI TapCash.

Fungsi utama E-Toll Card Shop mencakup katalog produk, detail produk, Favorites, Cart, Buy Now, Checkout, pembayaran, dan riwayat pesanan.

**Alur proses pembelian:**

1. Pengguna membuka E-Toll Card Shop.
2. Sistem menampilkan katalog produk kartu e-toll.
3. Pengguna memilih produk yang ingin dibeli.
4. Pengguna dapat menambahkan produk ke Favorites.
5. Pengguna dapat memasukkan produk ke Cart atau memilih Buy Now.
6. Pengguna menentukan jumlah produk dan memilih produk yang akan dibeli apabila menggunakan Cart.
7. Pengguna melanjutkan ke halaman Checkout.
8. Sistem mengambil nama, nomor telepon, dan alamat dari profil pengguna.
9. Checkout tidak dapat dilanjutkan apabila alamat pengiriman belum diisi.
10. Sistem menyiapkan transaksi pembayaran melalui Midtrans.
11. Pengguna menyelesaikan pembayaran melalui halaman pembayaran Midtrans.
12. Sistem memperbarui informasi pembayaran dan status pesanan.
13. Pengguna dapat melihat perkembangan pesanan melalui halaman Order History.

Status pesanan yang tersedia:

| Status | Keterangan |
|---|---|
| Menunggu Pembayaran | Pesanan menunggu pembayaran dari pengguna. |
| Diproses | Pesanan telah dibayar dan sedang diproses. |
| Dikirim | Status pengiriman pesanan. |
| Selesai | Pesanan telah diterima oleh pengguna. |

Informasi pengiriman mencakup nomor resi apabila tersedia. Pengguna dapat menggunakan nomor resi untuk melakukan pelacakan melalui situs layanan kurir terkait.

Pembatalan pesanan hanya dapat dilakukan sebelum pembayaran diselesaikan. Sistem belum menyediakan pelacakan pengiriman secara langsung di dalam aplikasi.

Sistem belum menyediakan halaman Admin khusus untuk pengelolaan produk dan pesanan.

---

# 4. Kebutuhan Antarmuka Eksternal

## 4.1 Antarmuka Pengguna

FinTrack menyediakan antarmuka berbasis web yang dapat diakses melalui browser.

Antarmuka dikembangkan menggunakan:
- JSP untuk menampilkan data dinamis.
- HTML untuk struktur halaman.
- CSS untuk pengaturan tampilan.
- Bootstrap 5.3.0 untuk komponen dan tata letak.

Antarmuka menggunakan Bahasa Inggris. Perancangan visual dilakukan menggunakan Figma dengan ukuran desain desktop 1440 × 1024 piksel.

Antarmuka aplikasi mencakup halaman atau bagian untuk:

- Register.
- Login.
- Dashboard.
- Transactions.
- Wallets.
- Categories.
- Budget Management.
- AI Budget Recommendation.
- Notifications.
- Profile.
- E-Toll Card Shop.
- Favorites.
- Cart.
- Checkout.
- Orders.

Transaction Overview ditampilkan pada Dashboard. Ekspor Excel tersedia melalui fitur ekspor transaksi dan tidak memerlukan halaman Reports tersendiri.

## 4.2 Antarmuka Perangkat Keras

Aplikasi dijalankan melalui perangkat yang dapat mengakses browser dan menjalankan aplikasi web.

Pada lingkungan pengembangan dan pengujian, aplikasi diakses melalui komputer atau laptop dengan sistem operasi Windows 11.

Spesifikasi perangkat pengujian yang tercatat pada DUPL:

| Komponen | Spesifikasi |
|---|---|
| Perangkat | Laptop MSI Sword 16 HX |
| Prosesor | Intel Core i7-13700HX |
| RAM | 16 GB DDR5 4800 MT/s |
| Penyimpanan | 1 TB SSD |

## 4.3 Antarmuka Perangkat Lunak

| Komponen | Keterangan |
|---|---|
| Browser | Google Chrome dan Brave |
| Application Server | Apache Tomcat 8.5.96 |
| Database Management System | MySQL/MariaDB |
| Database Access | JDBC |
| Database Management Tool | HeidiSQL |
| Build Tool | Maven |
| Frontend | JSP, HTML, CSS, Bootstrap 5.3.0 |
| Backend | Java Servlet |
| AI Service | Google GenAI |
| Payment Gateway | Midtrans |

## 4.4 Antarmuka Komunikasi

Pada tahap pengembangan, aplikasi diakses secara lokal melalui browser dan berkomunikasi dengan application server serta database melalui lingkungan lokal.

Untuk mendukung fitur tambahan, aplikasi juga melakukan komunikasi dengan layanan eksternal.

| Komunikasi | Protokol | Keterangan |
|---|---|---|
| Browser dengan server Apache Tomcat | HTTP (port 8080) | Mengirim request dan menerima halaman web pada lingkungan lokal. |
| Aplikasi dengan database MySQL/MariaDB | JDBC melalui TCP/IP (port 3306) | Menyimpan dan mengambil data FinTrack. |
| Aplikasi dengan Gemini API | HTTPS | Mengirim ringkasan data kategori dan menerima rekomendasi budget. |
| Aplikasi dengan Midtrans Snap API (Sandbox) | HTTPS, JSON | Membuat dan membatalkan sesi pembayaran. |
| Aplikasi dengan Midtrans Core API (Sandbox) | HTTPS, JSON | Memeriksa dan membatalkan transaksi. |
| Browser dengan halaman pembayaran Midtrans Snap | HTTPS | Pengguna melakukan simulasi pembayaran melalui BCA VA, BNI VA, atau GoPay. |

Komunikasi dengan Gemini dan Midtrans memerlukan koneksi internet.

Kunci akses layanan eksternal disimpan melalui environment variable:

- `GEMINI_API_KEY`
- `MIDTRANS_SANDBOX_SERVER_KEY`

Permintaan ke API Midtrans dikirim dari server menggunakan autentikasi HTTP Basic dengan Server Key.

Batas waktu komunikasi Midtrans yang digunakan:
- Connection timeout: 6 detik.
- Read timeout: 12 detik.
- Masa berlaku sesi pembayaran: 15 menit.

Status pembayaran diverifikasi oleh server dan tidak diambil dari data yang dikirim oleh browser.

Apabila aplikasi dipublikasikan ke server, komunikasi antara browser dan server disarankan menggunakan HTTPS.

---

# 5. Kebutuhan Nonfungsional

| ID | Kategori | Kebutuhan |
|---|---|---|
| NFR-001 | Keamanan | Password pengguna disimpan dalam bentuk hash menggunakan BCrypt. |
| NFR-002 | Keamanan | Sistem melakukan validasi input pada sisi server. |
| NFR-003 | Keamanan | Sistem menggunakan session untuk mempertahankan status autentikasi pengguna. |
| NFR-004 | Keamanan | Sistem membatasi akses halaman tertentu kepada pengguna yang telah login. |
| NFR-005 | Keamanan | Query database menggunakan PreparedStatement. |
| NFR-006 | Usability | Antarmuka menggunakan Bahasa Inggris. |
| NFR-007 | Usability | Antarmuka dirancang dengan tampilan desktop berdasarkan rancangan Figma berukuran 1440 × 1024 piksel. |
| NFR-008 | Compatibility | Aplikasi dapat diakses melalui browser Google Chrome dan Brave pada lingkungan pengujian. |
| NFR-009 | Maintainability | Pengembangan menggunakan Maven dan version control Git. |
| NFR-010 | Integrasi | Fitur AI Budget Recommendation membutuhkan koneksi ke layanan Google GenAI. |
| NFR-011 | Integrasi | Fitur pembayaran E-Toll Card Shop menggunakan layanan Midtrans. |
| NFR-012 | Availability | Proses pembuatan rekomendasi dan pembayaran bergantung pada ketersediaan layanan eksternal yang digunakan. |
| NFR-013 | Data Integrity | Sistem menyimpan informasi transaksi, pesanan, dan pembayaran sesuai mekanisme penyimpanan data aplikasi. |
| NFR-014 | Keamanan | Kredensial layanan eksternal dikelola melalui konfigurasi aplikasi dan tidak ditampilkan kepada pengguna. |
| NFR-015 | Keamanan | Status pembayaran diverifikasi oleh server melalui komunikasi dengan layanan Midtrans. |
| NFR-016 | Communication | Komunikasi dengan Google GenAI dan Midtrans menggunakan HTTPS. |
| NFR-017 | Performance | Komunikasi dengan Midtrans menggunakan connection timeout 6 detik dan read timeout 12 detik. |
| NFR-018 | Payment | Sesi pembayaran Midtrans memiliki masa berlaku 15 menit sesuai konfigurasi integrasi. |

---

# 6. Kebutuhan Data

Bagian ini menjelaskan data yang dibutuhkan oleh FinTrack untuk mendukung fungsi pengelolaan keuangan pribadi, rekomendasi anggaran, dan fitur toko kartu e-toll.

Implementasi penyimpanan data menggunakan database relasional MySQL/MariaDB. Struktur tabel dan relasi teknis secara lengkap dijelaskan pada dokumen DPPL Bagian 5.

Berdasarkan struktur database yang didokumentasikan pada DPPL versi 1.4, database FinTrack terdiri atas 20 tabel.

## 6.1 Data Pengguna

Data pengguna disimpan pada tabel `users` dan digunakan untuk mengidentifikasi akun yang terdaftar serta proses autentikasi.

| Atribut | Tipe Data | Keterangan |
|---|---|---|
| `user_id` | INT | Primary key dan identitas unik pengguna. |
| `username` | VARCHAR(100) | Nama pengguna. |
| `email` | VARCHAR(30) | Alamat email; memiliki UNIQUE constraint. |
| `password` | VARCHAR(255) | Hash password pengguna. |

## 6.2 Data Profil

Data profil disimpan pada tabel `profiles` dan terhubung dengan akun pengguna melalui `user_id`.

| Atribut | Tipe Data | Keterangan |
|---|---|---|
| `profile_id` | INT | Primary key profil. |
| `user_id` | INT | Foreign key ke `users.user_id`; UNIQUE sehingga satu pengguna memiliki maksimal satu profil. |
| `full_name` | VARCHAR(50) | Nama lengkap pengguna. |
| `phone_number` | VARCHAR(30) | Nomor telepon pengguna. |
| `address` | VARCHAR(30) | Alamat pengguna. |

Data profil digunakan untuk menampilkan informasi akun dan mendukung pengisian informasi pengiriman pada E-Toll Card Shop.

## 6.3 Data Dompet

Data dompet disimpan pada tabel `account_wallets`. Informasi jenis dompet disimpan secara terpisah pada tabel `physical_wallet` atau `ewallet`.

**Tabel `account_wallets`**

| Atribut | Tipe Data | Keterangan |
|---|---|---|
| `account_id` | INT | Primary key dompet. |
| `user_id` | INT | Foreign key ke `users.user_id`. |
| `account_name` | VARCHAR(100) | Nama dompet. |
| `balance` | DECIMAL(18,2) | Saldo dompet. |

**Tabel `physical_wallet`**

| Atribut | Tipe Data | Keterangan |
|---|---|---|
| `account_id` | INT | Primary key sekaligus foreign key ke `account_wallets.account_id`. |
| `account_number` | VARCHAR(20) | Nomor rekening atau akun. |
| `provider_name` | VARCHAR(50) | Nama penyedia. |

**Tabel `ewallet`**

| Atribut | Tipe Data | Keterangan |
|---|---|---|
| `account_id` | INT | Primary key sekaligus foreign key ke `account_wallets.account_id`. |
| `provider_name` | VARCHAR(50) | Nama penyedia e-wallet. |
| `account_number` | VARCHAR(20) | Nomor akun. |

Saldo awal sebesar Rp0 diperbolehkan. Pengguna dapat memperbarui saldo dompet secara manual maupun melalui pencatatan transaksi.

## 6.4 Data Transaksi

Data transaksi disimpan pada tabel `transactions` untuk mencatat pemasukan dan pengeluaran pengguna.

| Atribut | Tipe Data | Keterangan |
|---|---|---|
| `transaction_id` | INT | Primary key transaksi. |
| `user_id` | INT | Foreign key ke `users.user_id`. |
| `account_id` | INT | Foreign key ke `account_wallets.account_id`. |
| `category_id` | INT | Foreign key ke `categories.category_id`. |
| `transaction_name` | VARCHAR(100) | Nama transaksi. |
| `amount` | DECIMAL(18,2) | Nominal transaksi. |
| `transaction_type` | ENUM('income','expense') | Jenis transaksi. |
| `transaction_date` | DATETIME | Tanggal dan waktu transaksi. |
| `note` | VARCHAR(50) | Catatan transaksi. |

Data transaksi digunakan untuk memperbarui saldo dompet, menampilkan riwayat transaksi, menghasilkan ringkasan keuangan, dan mendukung proses rekomendasi anggaran.

## 6.5 Data Kategori

Data kategori disimpan pada tabel `categories`. Kategori digunakan untuk mengelompokkan transaksi pemasukan dan pengeluaran.

| Atribut | Tipe Data | Keterangan |
|---|---|---|
| `category_id` | INT | Primary key kategori. |
| `name` | VARCHAR(50) | Nama kategori. |
| `type` | ENUM('income','expense') | Jenis kategori. |

Kombinasi `name` dan `type` memiliki UNIQUE constraint sehingga kombinasi nama dan jenis kategori tidak dapat diduplikasi.

Tabel `categories` tidak memiliki kolom pemilik kategori. Oleh karena itu, kategori tambahan saat ini dapat dilihat oleh semua pengguna.

## 6.6 Data Budget

Data anggaran disimpan pada tabel `budgets` dan digunakan untuk menentukan batas pengeluaran dalam periode tertentu.

| Atribut | Tipe Data | Keterangan |
|---|---|---|
| `budget_id` | INT | Primary key anggaran. |
| `user_id` | INT | Foreign key ke `users.user_id`. |
| `category_id` | INT | Foreign key ke `categories.category_id`; dapat NULL. |
| `category_budget` | DECIMAL(18,2) | Nominal anggaran. |
| `threshold` | DECIMAL(5,2) | Persentase ambang batas peringatan. |
| `start_date` | DATE | Tanggal awal periode anggaran. |
| `end_date` | DATE | Tanggal akhir periode anggaran. |

Kombinasi `user_id` dan `category_id` memiliki UNIQUE constraint pada database. Constraint tersebut tidak mencakup `start_date` atau `end_date`.

Kolom `category_id` dapat menjadi NULL apabila kategori terkait dihapus karena aturan foreign key menggunakan `ON DELETE SET NULL`.

## 6.7 Data Notifikasi

Data notifikasi disimpan pada tabel `notifications` untuk mencatat pemberitahuan yang berkaitan dengan anggaran pengguna.

| Atribut | Tipe Data | Keterangan |
|---|---|---|
| `notification_id` | INT | Primary key notifikasi. |
| `user_id` | INT | Foreign key ke `users.user_id`. |
| `budget_id` | INT | Foreign key ke `budgets.budget_id`. |
| `message` | VARCHAR(50) | Isi pesan notifikasi. |
| `notification_date` | DATETIME | Waktu notifikasi dibuat. |
| `is_read` | TINYINT(1) | Status baca notifikasi. |

Data notifikasi digunakan untuk menyimpan peringatan penggunaan anggaran yang mencapai Warning Threshold.

## 6.8 Data Laporan dan Analisis

Database FinTrack menyediakan tabel untuk mendukung penyimpanan ringkasan laporan dan analisis pengeluaran.

| Tabel | Atribut Utama | Fungsi |
|---|---|---|
| `reports` | `report_id`, `user_id`, `account_id`, `report_type`, `start_date`, `end_date`, `total_income`, `total_expense`, `ending_balance`, `generated_at` | Menyimpan ringkasan laporan keuangan berdasarkan dompet dan periode. |
| `analysis` | `analysis_id`, `user_id`, `start_date`, `end_date`, `total_expense`, `largest_category_id`, `average_expense`, `generated_at` | Menyimpan hasil analisis pengeluaran pengguna. |
| `analysis_category_percentage` | `id`, `analysis_id`, `category_id`, `percentage`, `total_amount` | Menyimpan persentase dan nominal pengeluaran per kategori pada suatu analisis. |

Data transaksi dan analisis keuangan pengguna dapat digunakan sebagai konteks untuk mendukung proses pembuatan rekomendasi pada fitur AI Budget Recommendation.

Hasil rekomendasi yang dipilih pengguna diterapkan melalui modul Budget Management.

Keberadaan tabel `reports` pada database tidak berarti aplikasi menyediakan halaman Reports tersendiri. Visualisasi Transaction Overview ditampilkan pada Dashboard, sedangkan ekspor transaksi dilakukan melalui fitur ekspor.

## 6.9 Data Toko Kartu E-Toll

Database FinTrack menyediakan tabel untuk mendukung katalog produk, favorit, keranjang belanja, transaksi penjualan, dan pembayaran.

| Tabel | Atribut Utama | Fungsi |
|---|---|---|
| `banks` | `bank_id`, `bank_name` | Menyimpan daftar bank atau penerbit kartu. |
| `products` | `product_id`, `product_name`, `unit`, `unit_price`, `min_stock`, `stock`, `bank_id` | Menyimpan katalog produk kartu e-toll. |
| `favorites` | `user_id`, `product_id`, `added_at` | Menyimpan produk favorit pengguna. |
| `carts` | `cart_id`, `user_id`, `created_at` | Menyimpan keranjang pengguna. |
| `cart_details` | `cart_id`, `product_id`, `quantity` | Menyimpan produk dan jumlah produk pada keranjang. |
| `sales` | `sale_id`, `sale_date`, `total`, `user_id`, `shipping_status` | Menyimpan transaksi penjualan dan status pengiriman. |
| `sale_details` | `sale_id`, `product_id`, `quantity`, `sale_price` | Menyimpan rincian produk dalam penjualan. |
| `shop_payments` | `order_id`, `user_id`, `active_user`, `account_id`, `cart_id`, `gross_amount`, `items_json`, `state`, `started_ms`, `snap_token`, `redirect_url`, `sale_id`, `created_at`, `updated_at` | Menyimpan informasi proses dan status pembayaran pesanan. |

Produk yang tersedia meliputi kartu Mandiri e-money, BRIZZI, BCA Flazz, dan BNI TapCash beserta pilihan desain atau edisi yang tersedia pada katalog.

Proses pembayaran pesanan terintegrasi dengan Midtrans. Informasi pembayaran disimpan pada tabel `shop_payments`, sedangkan data transaksi penjualan dan rincian produk disimpan pada tabel `sales` dan `sale_details`.

Pada implementasi SQL yang didokumentasikan, tabel `shop_payments` memiliki foreign key `user_id` yang mengacu pada `users.user_id`. Atribut `account_id`, `cart_id`, dan `sale_id` belum didefinisikan sebagai foreign key.

Tabel `favorites`, `cart_details`, dan `sale_details` menggunakan primary key gabungan sesuai pasangan atribut yang tercantum pada struktur database.

---

# 7. Lampiran

## 7.1 Daftar Kebutuhan dan Pengujian

Pengujian aplikasi FinTrack dilakukan menggunakan metode Black Box Testing. Pengujian mencakup seluruh fungsi yang telah diimplementasikan, termasuk Budget Management, AI Budget Recommendation, dan E-Toll Card Shop.

Daftar pengujian pada DUPL versi 2.0 terdiri atas 83 kasus pengujian dengan pembagian sebagai berikut:

| Modul | Jumlah Kasus |
|---|---:|
| Registrasi | 5 |
| Login dan Logout | 6 |
| Dashboard | 6 |
| Transaksi | 12 |
| Dompet | 8 |
| Kategori | 5 |
| Budget Management | 8 |
| AI Budget Recommendation | 6 |
| Laporan dan Ekspor | 4 |
| Profil | 6 |
| Notifikasi | 5 |
| E-Toll Card Shop | 12 |
| **Total** | **83** |

Hasil pengujian, hasil aktual, status, dan bukti screenshot dicantumkan pada dokumen DUPL versi 2.0.

## 7.2 Referensi Kebutuhan terhadap Dokumen Perancangan

| Bagian SKPL | Acuan DPPL |
|---|---|
| Pendahuluan dan ruang lingkup | Bagian 1 |
| Perspektif dan arsitektur sistem | Bagian 2 |
| Kebutuhan fungsional dan modul | Bagian 3 |
| Kebutuhan antarmuka | Bagian 4 |
| Kebutuhan data | Bagian 5 |
| Kebutuhan keamanan | Bagian 6 |
| Lingkungan implementasi dan pengujian | Bagian 7 |
| AI Budget Recommendation dan E-Toll Card Shop | Bagian 8 |

## 7.3 Referensi Pengujian

| Modul | ID Pengujian DUPL |
|---|---|
| Registrasi | REG-001 sampai REG-005 |
| Login dan Logout | AUTH-001 sampai AUTH-006 |
| Dashboard | DASH-001 sampai DASH-006 |
| Transaksi | TRX-001 sampai TRX-012 |
| Dompet | WAL-001 sampai WAL-008 |
| Kategori | CAT-001 sampai CAT-005 |
| Budget Management | BUD-001 sampai BUD-008 |
| AI Budget Recommendation | AI-001 sampai AI-006 |
| Laporan dan Ekspor Excel | REP-001 sampai REP-004 |
| Profil dan Pengaturan Akun | PROF-001 sampai PROF-006 |
| Notifikasi | NOT-001 sampai NOT-005 |
| E-Toll Card Shop | SHOP-001 sampai SHOP-012 |

## 7.4 Catatan Konsistensi Dokumen

1. SKPL menjelaskan kebutuhan sistem, DPPL menjelaskan rancangan teknis, dan DUPL mendokumentasikan hasil pengujian.
2. AI Budget Recommendation dan E-Toll Card Shop merupakan fitur yang telah diimplementasikan dan termasuk dalam ruang lingkup pengujian.
3. AI Budget Recommendation memproses satu kategori pada setiap permintaan. Pengguna dapat mengajukan permintaan baru untuk kategori lainnya.
4. Transaction Overview merupakan bagian dari Dashboard dan bukan halaman Reports terpisah.
5. Ekspor data transaksi dilakukan melalui fitur ekspor Excel.
6. Nominal budget tidak dapat diedit setelah dibuat; pengguna hanya dapat mengubah Warning Threshold.
7. Penghapusan dompet dan kategori tidak menghilangkan riwayat transaksi, tetapi nama dompet atau kategori yang dihapus tidak lagi ditampilkan.
8. Pengujian E-Toll Card Shop menggunakan Midtrans Sandbox.
9. Sistem belum menyediakan dashboard Admin khusus.
10. Rincian struktur tabel dan relasi antartabel mengikuti DPPL versi 1.4.

---

**Akhir Dokumen Spesifikasi Kebutuhan Perangkat Lunak (SKPL) FinTrack**