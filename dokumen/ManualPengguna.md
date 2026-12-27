# MANUAL PENGGUNA
## FinTrack: Personal Finance Management System

**Mata Kuliah:** Implementasi dan Pengujian Perangkat Lunak  
**Program Studi:** Informatika  
**Direktorat Kampus:** Surabaya  
**Universitas:** Universitas Telkom  
**Dosen Pengampu:** Daud Muhajir, S.Kom., M.Kom.  
**Versi Dokumen:** 1.0  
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

# DAFTAR ISI

1. [Pendahuluan](#1-pendahuluan)
2. [Functional Description of the Software](#2-functional-description-of-the-software)
3. [Installation Instructions](#3-installation-instructions)
4. [Introductory Manual](#4-introductory-manual)
5. [Reference Manual](#5-reference-manual)
6. [System Administrators Guide](#6-system-administrators-guide)
7. [Penanganan Kendala](#7-penanganan-kendala)
8. [Lampiran](#8-lampiran)
9. [Penutup](#9-penutup)

---

# 1. Pendahuluan

## 1.1 Tujuan Dokumen

Dokumen Manual Pengguna ini disusun sebagai panduan penggunaan aplikasi FinTrack. Dokumen ini menjelaskan fungsi aplikasi, persiapan dan instalasi sistem, langkah penggunaan fitur, referensi fungsi, serta petunjuk bagi administrator dalam menjalankan dan memelihara aplikasi.

## 1.2 Deskripsi Produk

FinTrack merupakan aplikasi pengelolaan keuangan pribadi berbasis web (*Personal Finance Management System*). Aplikasi ini membantu pengguna mencatat pemasukan dan pengeluaran, mengelola beberapa dompet, mengatur anggaran bulanan, serta memantau kondisi keuangan melalui Dashboard.

Selain pengelolaan keuangan, FinTrack menyediakan fitur AI Budget Recommendation untuk memberikan rekomendasi anggaran berdasarkan kondisi keuangan pengguna dan E-Toll Card Shop untuk melihat serta melakukan pemesanan kartu uang elektronik.

## 1.3 Target Pengguna

Dokumen ini ditujukan kepada dua kelompok pengguna:

1. **End User:** Pengguna yang memakai FinTrack untuk mencatat dan memantau keuangan pribadi serta menggunakan fitur tambahan yang tersedia.
2. **System Administrator:** Pihak yang bertanggung jawab menjalankan, mengonfigurasi, dan memelihara aplikasi serta database FinTrack.

Dalam proyek ini, administrator dapat berasal dari anggota tim pengembang yang menjalankan aplikasi pada lingkungan lokal.

## 1.4 Ruang Lingkup Fitur

Fitur yang tersedia pada FinTrack meliputi:

- Registrasi, login, dan logout.
- Dashboard keuangan.
- Pencatatan pemasukan dan pengeluaran.
- Pengelolaan dompet.
- Pengelolaan kategori.
- Pengelolaan anggaran bulanan.
- AI Budget Recommendation.
- E-Toll Card Shop.
- Ekspor riwayat transaksi ke Excel.
- Profil dan pengaturan akun.
- Notifikasi.

---

# 2. Functional Description of the Software

Bagian ini menjelaskan fungsi utama FinTrack dan tujuan setiap modul.

## 2.1 Autentikasi Pengguna

FinTrack menyediakan fitur registrasi akun, login, dan logout. Pengguna harus memiliki akun untuk mengakses fitur utama aplikasi.

Pengguna dapat masuk menggunakan email atau username yang telah terdaftar.

## 2.2 Dashboard

Dashboard menampilkan ringkasan kondisi keuangan pengguna, seperti total saldo, total pemasukan, total pengeluaran, grafik pengeluaran, aktivitas transaksi terbaru, kategori pengeluaran tertinggi, rata-rata pengeluaran, ringkasan kategori, serta Transaction Overview tahunan.

## 2.3 Transaction Management

Modul transaksi digunakan untuk mencatat pemasukan (*Income*) dan pengeluaran (*Expense*). Pengguna dapat menambahkan, melihat, mencari, menyaring, mengurutkan, dan menghapus transaksi.

Transaksi yang sudah disimpan tidak dapat diedit. Jika terjadi kesalahan, pengguna perlu menghapus transaksi dan membuat transaksi baru.

Modul ini juga menyediakan fitur ekspor riwayat transaksi ke file Excel.

## 2.4 Wallet Management

Modul dompet digunakan untuk mengelola beberapa sumber penyimpanan uang. Pengguna dapat menambahkan, melihat, mengubah, dan menghapus dompet.

Saldo dompet diperbarui berdasarkan transaksi yang dilakukan. Pengguna juga dapat menentukan saldo awal ketika membuat dompet, termasuk dengan nilai Rp0.

## 2.5 Category Management

Modul kategori digunakan untuk mengelompokkan transaksi pemasukan dan pengeluaran. Pengguna dapat melihat, menambahkan, mengubah, dan menghapus kategori yang tersedia.

## 2.6 Budget Management

Modul anggaran digunakan untuk menetapkan batas pengeluaran berdasarkan kategori dan periode bulanan. Sistem menghitung penggunaan anggaran berdasarkan transaksi yang sesuai dan memberikan peringatan ketika batas *Warning Threshold* tercapai.

Nominal anggaran yang sudah dibuat tidak dapat diubah. Pengguna hanya dapat memperbarui nilai *Warning Threshold*.

## 2.7 AI Budget Recommendation

Fitur AI Budget Recommendation menggunakan layanan Google GenAI API untuk menghasilkan rekomendasi anggaran berdasarkan kondisi keuangan pengguna.

Pengguna memilih kategori pengeluaran terlebih dahulu sebelum meminta rekomendasi. Rekomendasi yang dihasilkan dapat diterapkan ke Budget Management apabila pengguna memilih untuk menggunakannya.

## 2.8 E-Toll Card Shop

E-Toll Card Shop menyediakan katalog kartu uang elektronik yang dapat dipesan melalui aplikasi. Produk yang tersedia meliputi Mandiri e-money, BRIZZI, BCA Flazz, dan BNI TapCash dengan berbagai desain atau edisi.

Pengguna dapat melihat detail produk, menambahkan produk ke Favorites atau Cart, menggunakan fitur Buy Now, dan melanjutkan pemesanan melalui Checkout.

Pembayaran dilakukan melalui Midtrans Sandbox. Pengguna dapat melihat riwayat pesanan dan status pemesanan melalui aplikasi.

## 2.9 Profile Management

Modul profil digunakan untuk melihat dan memperbarui informasi akun, seperti nama lengkap, username, email, nomor telepon, alamat, dan password.

Informasi alamat diperlukan ketika pengguna melakukan checkout pada E-Toll Card Shop.

## 2.10 Notifications

FinTrack menyediakan notifikasi sementara (*toast notification*) untuk aktivitas tertentu serta halaman Notifications untuk menyimpan dan mengelola notifikasi, termasuk peringatan anggaran.

---

# 3. Installation Instructions

Bagian ini menjelaskan persiapan lingkungan dan langkah menjalankan FinTrack.

## 3.1 Kebutuhan Perangkat Lunak

Lingkungan pengembangan dan pengujian FinTrack menggunakan komponen berikut:

| Komponen | Teknologi |
|---|---|
| Sistem Operasi | Windows 11 |
| IDE | Apache NetBeans |
| Bahasa Pemrograman | Java |
| Target Kompilasi | Java 8 |
| Java Runtime yang digunakan | OpenJDK Temurin 25.0.2 |
| Backend | Java Servlet dan JSP |
| Frontend | HTML, CSS, Bootstrap 5.3.0 |
| Build Tool | Maven |
| Application Server | Apache Tomcat 8.5.96 |
| Database | MariaDB 10.4.32 pada lingkungan pengujian |
| Database Connector | MySQL Connector/J 8.3.0 |
| Browser | Google Chrome |

## 3.2 Persiapan Sebelum Instalasi

Sebelum menjalankan aplikasi, administrator perlu memastikan:

1. Source code FinTrack sudah tersedia melalui repository proyek.
2. Java Development Kit (JDK) sudah terpasang.
3. Apache NetBeans sudah tersedia.
4. Apache Tomcat sudah dikonfigurasi.
5. Maven dapat digunakan untuk membangun aplikasi.
6. Database server sudah terpasang dan dapat dijalankan.
7. File SQL database tersedia untuk proses pembuatan struktur database.
8. Konfigurasi layanan eksternal yang digunakan aplikasi sudah disiapkan.

## 3.3 Persiapan Database

1. Jalankan database server.
2. Buka aplikasi pengelola database, seperti HeidiSQL atau phpMyAdmin.
3. Buat database menggunakan nama yang ditentukan pada konfigurasi proyek.
4. Impor file SQL database yang disediakan oleh tim pengembang.
5. Periksa apakah tabel berhasil dibuat.
6. Pastikan konfigurasi koneksi database pada aplikasi sudah sesuai.

Nama database dan file SQL mengikuti konfigurasi serta berkas final yang disertakan dalam repository proyek.

## 3.4 Konfigurasi Koneksi Database

Administrator perlu memeriksa konfigurasi koneksi database pada source code sebelum menjalankan aplikasi.

Parameter yang perlu disesuaikan:

| Parameter | Keterangan |
|---|---|
| Host | Alamat server database |
| Port | Port layanan database |
| Database Name | Nama database FinTrack |
| Username Database | Akun untuk mengakses database |
| Password Database | Password akun database |

Nilai konfigurasi harus mengikuti pengaturan database pada komputer yang menjalankan aplikasi. Kredensial database tidak boleh dibagikan secara publik.

## 3.5 Konfigurasi Layanan Eksternal

FinTrack menggunakan layanan eksternal untuk mendukung fitur AI Budget Recommendation dan E-Toll Card Shop.

Konfigurasi yang diperlukan:

| Layanan | Konfigurasi |
|---|---|
| Google GenAI API | `GEMINI_API_KEY` |
| Midtrans Sandbox | `MIDTRANS_SANDBOX_SERVER_KEY` |

Administrator harus memastikan API key telah disiapkan dan dikonfigurasi melalui environment variable yang digunakan aplikasi.

Jangan memasukkan API key atau kredensial pribadi ke repository publik.

## 3.6 Menjalankan Aplikasi

1. Buka Apache NetBeans.
2. Buka proyek FinTrack.
3. Pastikan konfigurasi database sudah sesuai.
4. Pastikan konfigurasi layanan eksternal sudah tersedia.
5. Pastikan Apache Tomcat telah dikonfigurasi sebagai server aplikasi.
6. Jalankan proses build menggunakan Maven.
7. Jalankan aplikasi melalui server Tomcat.
8. Buka browser Google Chrome.
9. Akses alamat lokal aplikasi sesuai konfigurasi server.

Alamat aplikasi mengikuti host, port, dan context path yang digunakan pada lingkungan lokal.

## 3.7 Menghentikan Aplikasi

1. Kembali ke Apache NetBeans.
2. Hentikan proses aplikasi yang sedang berjalan.
3. Pastikan server Tomcat dihentikan sesuai kebutuhan.
4. Jika database tidak lagi digunakan, administrator dapat menghentikan layanan database melalui pengelola server.

---

# 4. Introductory Manual

Bagian ini memberikan pengenalan dan langkah awal bagi pengguna FinTrack.

## 4.1 Mengakses Aplikasi

1. Pastikan aplikasi FinTrack sudah dijalankan oleh administrator.
2. Buka Google Chrome.
3. Masukkan alamat aplikasi sesuai konfigurasi server.
4. Halaman awal FinTrack akan ditampilkan.

## 4.2 Membuat Akun

Pengguna yang belum memiliki akun perlu melakukan registrasi.

Langkah-langkah:

1. Buka halaman registrasi.
2. Isi nama lengkap.
3. Masukkan username.
4. Masukkan alamat email.
5. Masukkan nomor telepon.
6. Masukkan password.
7. Masukkan kembali password pada kolom konfirmasi.
8. Tekan tombol registrasi.
9. Setelah registrasi berhasil, pengguna dapat melakukan login.

Username dan email harus belum digunakan oleh akun lain. Password dan konfirmasi password harus sesuai.

## 4.3 Login

1. Buka halaman login.
2. Masukkan email atau username.
3. Masukkan password.
4. Tekan tombol Login.
5. Jika informasi benar, pengguna akan diarahkan ke Dashboard.

## 4.4 Mengenal Dashboard

Setelah login, pengguna akan melihat Dashboard sebagai halaman utama.

Pada halaman ini, pengguna dapat melihat ringkasan saldo, pemasukan, pengeluaran, grafik keuangan, Transaction Overview tahunan, dan aktivitas transaksi terbaru.

## 4.5 Navigasi Aplikasi

Gunakan menu navigasi yang tersedia untuk membuka fitur berikut:

| Menu | Kegunaan |
|---|---|
| Dashboard | Melihat ringkasan keuangan dan grafik transaksi |
| Transactions | Mengelola transaksi dan mengekspor riwayat transaksi |
| Wallets | Mengelola dompet |
| Categories | Mengelola kategori |
| Budget | Mengatur anggaran bulanan |
| AI Budget Recommendation | Mendapatkan rekomendasi anggaran |
| E-Toll Card Shop | Melihat dan memesan kartu uang elektronik |
| Profile | Mengelola informasi akun |
| Notifications | Melihat dan mengelola notifikasi |

---

# 5. Reference Manual

Bagian ini menjelaskan penggunaan masing-masing fitur secara lebih terperinci.

## 5.1 Dashboard

Dashboard menampilkan informasi berikut:

| Komponen | Fungsi |
|---|---|
| Total Balance | Menampilkan total saldo pengguna |
| Total Earnings | Menampilkan total pemasukan |
| Total Spending | Menampilkan total pengeluaran |
| Spending Overview | Menampilkan grafik pengeluaran |
| Recent Activity | Menampilkan aktivitas transaksi terbaru |
| Highest Spending Category | Menampilkan kategori pengeluaran tertinggi |
| Average Expenses | Menampilkan rata-rata pengeluaran |
| Category Breakdown | Menampilkan ringkasan transaksi per kategori |
| Transaction Overview | Menampilkan grafik transaksi tahunan |

Data ringkasan bulanan mengikuti bulan berjalan secara otomatis. Transaction Overview menampilkan gambaran transaksi dalam periode tahunan.

Jika belum terdapat transaksi, Dashboard tetap ditampilkan dengan nilai yang sesuai, termasuk Rp0.

## 5.2 Transactions

### A. Menambahkan Transaksi

1. Buka menu Transactions.
2. Pilih fitur tambah transaksi.
3. Tentukan jenis transaksi Income atau Expense.
4. Isi nama transaksi.
5. Masukkan nominal transaksi.
6. Tentukan tanggal transaksi.
7. Pilih kategori.
8. Pilih dompet.
9. Tambahkan deskripsi atau catatan jika diperlukan.
10. Simpan transaksi.

Saldo dompet akan diperbarui berdasarkan transaksi yang berhasil disimpan.

### B. Melihat Riwayat Transaksi

Buka menu Transactions untuk melihat daftar transaksi yang telah dicatat.

### C. Mencari dan Menyaring Transaksi

Pencarian dilakukan berdasarkan nama transaksi. Pengguna juga dapat menggunakan pilihan berikut:

| Pilihan | Kegunaan |
|---|---|
| Income | Menampilkan pemasukan |
| Expense | Menampilkan pengeluaran |
| Newest | Mengurutkan transaksi terbaru |
| Oldest | Mengurutkan transaksi terlama |
| Highest | Mengurutkan nominal tertinggi |
| Lowest | Mengurutkan nominal terendah |

### D. Menghapus Transaksi

1. Cari transaksi yang akan dihapus.
2. Pilih tombol hapus pada transaksi.
3. Lakukan konfirmasi jika diminta.
4. Sistem menghapus transaksi dan menyesuaikan saldo dompet.

**Perhatian:** Transaksi yang sudah disimpan tidak dapat diedit. Jika terdapat kesalahan, hapus transaksi tersebut dan buat transaksi baru. Penghapusan transaksi akan memengaruhi saldo dompet terkait.

### E. Ekspor Transaksi ke Excel

1. Buka menu Transactions.
2. Pilih fitur Export Excel.
3. Sistem menghasilkan file dengan format `.xlsx`.
4. File akan diunduh ke perangkat pengguna.
5. Buka file menggunakan aplikasi spreadsheet yang mendukung format Excel.

File ekspor mencakup riwayat transaksi dengan kolom:

- Tanggal.
- Waktu.
- Kategori.
- Nama Transaksi.
- Tipe.
- Nominal.
- Catatan.

## 5.3 Wallets

### A. Menambahkan Dompet

1. Buka menu Wallets.
2. Pilih tambah dompet.
3. Isi Wallet Name.
4. Isi Account Number / Phone Number jika diperlukan.
5. Pilih Wallet Type.
6. Isi Provider Name.
7. Masukkan Initial Balance.
8. Simpan dompet.

Jenis dompet yang tersedia:

- E-Wallet / Digital.
- Physical Card / Cash.

Saldo awal dapat diisi dengan nominal lebih dari Rp0 maupun Rp0.

### B. Mengubah Informasi Dompet

1. Buka menu Wallets.
2. Pilih dompet yang ingin diperbarui.
3. Pilih fitur edit.
4. Ubah informasi yang diperlukan.
5. Simpan perubahan.

### C. Mengubah Saldo Manual

Pengguna dapat memperbarui saldo dompet secara manual melalui fitur yang tersedia. Perubahan saldo manual tidak menghasilkan catatan transaksi baru.

### D. Menghapus Dompet

1. Pilih dompet yang ingin dihapus.
2. Tekan tombol hapus.
3. Periksa kembali dompet yang akan dihapus.
4. Lanjutkan penghapusan.

**Perhatian:** Setelah dompet dihapus, riwayat transaksi yang pernah terkait dengannya tetap tersimpan. Namun, nama dompet yang sudah dihapus tidak lagi ditampilkan pada riwayat tersebut.

## 5.4 Categories

### A. Melihat Kategori

Buka menu Categories untuk melihat kategori pemasukan dan pengeluaran yang tersedia.

### B. Menambahkan Kategori

1. Buka menu Categories.
2. Pilih tambah kategori.
3. Masukkan nama kategori.
4. Pilih jenis Income atau Expense.
5. Simpan kategori.

### C. Mengubah Kategori

1. Pilih kategori yang ingin diperbarui.
2. Pilih fitur edit.
3. Ubah informasi kategori.
4. Simpan perubahan.

### D. Menghapus Kategori

1. Pilih kategori yang ingin dihapus.
2. Tekan tombol hapus.
3. Konfirmasi penghapusan jika diminta.

**Perhatian:** Setelah kategori dihapus, riwayat transaksi sebelumnya tetap tersimpan. Namun, nama kategori yang sudah dihapus tidak lagi ditampilkan pada riwayat tersebut.

## 5.5 Budget Management

### A. Membuat Anggaran

1. Buka menu Budget.
2. Pilih tambah anggaran.
3. Pilih kategori pengeluaran.
4. Masukkan nominal anggaran.
5. Tentukan periode bulan.
6. Atur Warning Threshold.
7. Simpan anggaran.

Satu kategori hanya dapat memiliki satu anggaran pada periode bulan yang sama.

### B. Melihat Penggunaan Anggaran

Sistem menghitung penggunaan anggaran berdasarkan transaksi pengeluaran yang sesuai dengan kategori dan periode anggaran.

Pengguna dapat memantau nominal anggaran, jumlah pengeluaran, dan penggunaan anggaran yang telah berjalan.

### C. Mengubah Warning Threshold

1. Pilih anggaran yang ingin diperbarui.
2. Pilih fitur edit.
3. Ubah nilai Warning Threshold.
4. Simpan perubahan.

**Perhatian:** Nominal anggaran yang sudah dibuat tidak dapat diedit. Pengguna hanya dapat mengubah Warning Threshold.

### D. Menghapus Anggaran

1. Pilih anggaran.
2. Tekan tombol hapus.
3. Konfirmasi penghapusan jika diminta.

Menghapus anggaran tidak menghapus transaksi yang pernah dihitung dalam anggaran tersebut.

### E. Peringatan Anggaran

Sistem menampilkan notifikasi ketika penggunaan anggaran mencapai Warning Threshold. Peringatan tersebut dapat dilihat pada halaman Notifications.

## 5.6 AI Budget Recommendation

Fitur AI Budget Recommendation membantu pengguna memperoleh rekomendasi anggaran berdasarkan kondisi keuangan.

### A. Menghasilkan Rekomendasi

1. Buka menu AI Budget Recommendation.
2. Pilih kategori pengeluaran yang ingin dianalisis.
3. Jalankan proses pembuatan rekomendasi.
4. Tunggu hingga sistem menampilkan hasil rekomendasi.
5. Periksa rekomendasi yang diberikan.

Satu permintaan rekomendasi digunakan untuk satu kategori. Jika ingin memperoleh rekomendasi untuk kategori lain, pengguna perlu melakukan permintaan baru.

### B. Menerapkan Rekomendasi

1. Periksa hasil rekomendasi yang ditampilkan.
2. Pilih opsi untuk menerapkan rekomendasi apabila ingin menggunakannya.
3. Sistem menerapkan rekomendasi pada Budget Management.
4. Periksa anggaran yang telah diterapkan.

Pengguna dapat memilih untuk menerapkan atau tidak menerapkan rekomendasi yang dihasilkan.

**Catatan:** Rekomendasi AI merupakan saran berdasarkan data yang diproses sistem. Pengguna tetap perlu mempertimbangkan kondisi keuangan sebelum menerapkannya.

## 5.7 E-Toll Card Shop

E-Toll Card Shop memungkinkan pengguna melihat produk kartu uang elektronik dan melakukan pemesanan melalui FinTrack.

### A. Melihat Katalog Produk

1. Buka menu E-Toll Card Shop.
2. Lihat daftar produk yang tersedia.
3. Pilih produk untuk melihat informasi lebih lanjut.

Produk yang tersedia meliputi:

- Mandiri e-money.
- BRIZZI.
- BCA Flazz.
- BNI TapCash.

Produk dapat memiliki variasi desain atau edisi.

### B. Melihat Detail Produk

1. Pilih produk yang ingin dilihat.
2. Periksa nama produk.
3. Periksa gambar dan deskripsi produk.
4. Periksa harga yang ditampilkan.

### C. Menambahkan Produk ke Favorites

1. Pilih produk yang diinginkan.
2. Gunakan fitur Favorites.
3. Produk akan ditambahkan ke daftar favorit.
4. Buka bagian Favorites untuk melihat produk yang telah disimpan.

### D. Menambahkan Produk ke Cart

1. Pilih produk yang ingin dibeli.
2. Gunakan fitur Add to Cart.
3. Buka halaman Cart.
4. Periksa produk dan jumlah yang akan dipesan.
5. Lanjutkan ke proses checkout jika sudah sesuai.

### E. Menggunakan Buy Now

1. Pilih produk yang ingin dibeli.
2. Tekan tombol Buy Now.
3. Sistem mengarahkan pengguna ke proses pemesanan produk.
4. Lanjutkan ke checkout.

### F. Melakukan Checkout

1. Buka Cart atau gunakan Buy Now.
2. Periksa produk yang akan dipesan.
3. Pastikan informasi alamat pada Profile sudah diisi.
4. Lanjutkan ke Checkout.
5. Periksa ringkasan pesanan.
6. Lanjutkan ke proses pembayaran.

**Perhatian:** Checkout memerlukan alamat pengiriman yang tersimpan pada Profile. Jika alamat belum tersedia, pengguna perlu melengkapi informasi alamat terlebih dahulu.

### G. Melakukan Pembayaran

1. Setelah checkout, sistem mengarahkan pengguna ke proses pembayaran Midtrans.
2. Pilih metode pembayaran yang tersedia.
3. Ikuti instruksi pembayaran yang ditampilkan.
4. Selesaikan pembayaran sesuai petunjuk.
5. Periksa status pesanan pada halaman riwayat pesanan.

FinTrack menggunakan lingkungan Midtrans Sandbox untuk pengujian transaksi pembayaran. Metode pembayaran yang tersedia mengikuti konfigurasi Sandbox, seperti BCA VA, BNI VA, dan GoPay.

Selesaikan pembayaran dalam batas waktu sesi pembayaran yang ditampilkan sistem.

### H. Melihat Riwayat Pesanan

1. Buka bagian riwayat pesanan pada E-Toll Card Shop.
2. Pilih pesanan yang ingin diperiksa.
3. Lihat informasi produk, pembayaran, dan status pesanan.

Status pesanan yang tersedia:

| Status | Keterangan |
|---|---|
| Menunggu Pembayaran | Pesanan menunggu penyelesaian pembayaran |
| Diproses | Pesanan telah masuk ke tahap pemrosesan |
| Dikirim | Pesanan telah dikirim |
| Selesai | Pesanan telah selesai |

### I. Membatalkan Pesanan

Pembatalan pesanan hanya dapat dilakukan sebelum pembayaran diselesaikan. Setelah pembayaran dilakukan, pembatalan melalui fitur tersebut tidak lagi tersedia.

### J. Melihat Informasi Pengiriman

Pengguna dapat memeriksa informasi pengiriman melalui nomor resi yang tersedia pada detail pesanan. Untuk melihat perkembangan pengiriman, pengguna dapat membuka situs resmi jasa pengiriman yang digunakan.

**Catatan:** FinTrack tidak menyediakan pelacakan pengiriman secara langsung (*live tracking*) di dalam aplikasi.

## 5.8 Profile

### A. Melihat Profil

Buka menu Profile untuk melihat informasi akun.

### B. Mengubah Profil

Informasi yang dapat diperbarui meliputi:

- Nama lengkap.
- Username.
- Email.
- Nomor telepon.
- Alamat.
- Password.

Langkah-langkah:

1. Buka menu Profile.
2. Pilih fitur edit.
3. Ubah informasi yang diperlukan.
4. Simpan perubahan.

Alamat pada Profile digunakan sebagai informasi alamat pengiriman ketika melakukan checkout di E-Toll Card Shop.

Aplikasi menggunakan avatar bawaan dan tidak menyediakan fitur unggah foto profil.

## 5.9 Notifications

### A. Melihat Notifikasi

Buka menu Notifications untuk melihat notifikasi yang tersimpan, termasuk peringatan anggaran.

### B. Menandai Notifikasi sebagai Dibaca

1. Pilih notifikasi yang ingin ditandai.
2. Gunakan fitur Mark as Read.
3. Periksa perubahan status notifikasi.

### C. Menghapus Notifikasi

1. Pilih notifikasi yang ingin dihapus.
2. Tekan tombol hapus.
3. Konfirmasi jika diminta.

Selain halaman Notifications, sistem juga menampilkan toast notification untuk aktivitas tertentu, seperti login, penambahan transaksi, dan aktivitas pesanan.

## 5.10 Logout

1. Buka menu akun atau navigasi yang menyediakan fitur Logout.
2. Pilih Logout.
3. Sistem mengakhiri sesi pengguna.
4. Pengguna diarahkan kembali ke halaman login.

---

# 6. System Administrators Guide

Bagian ini ditujukan kepada administrator atau anggota tim pengembang yang bertanggung jawab menjalankan dan memelihara FinTrack.

## 6.1 Tanggung Jawab Administrator

Administrator bertanggung jawab untuk:

1. Menyiapkan lingkungan aplikasi.
2. Menjalankan server aplikasi.
3. Menjalankan dan memeriksa database.
4. Mengatur konfigurasi koneksi aplikasi.
5. Mengatur konfigurasi layanan eksternal.
6. Memastikan aplikasi dapat diakses.
7. Melakukan pemeliharaan dan pencadangan database.
8. Memeriksa kendala yang terjadi pada aplikasi.

## 6.2 Pengelolaan Database

Administrator perlu memastikan database berjalan sebelum aplikasi digunakan.

Langkah pemeriksaan:

1. Jalankan layanan database.
2. Buka HeidiSQL atau phpMyAdmin.
3. Hubungkan ke server database.
4. Periksa keberadaan database FinTrack.
5. Periksa tabel yang digunakan aplikasi.
6. Pastikan aplikasi menggunakan konfigurasi koneksi yang benar.

Struktur tabel dan relasi database harus mengikuti file SQL dan ERD final proyek.

## 6.3 Pengelolaan Server Aplikasi

1. Buka Apache NetBeans.
2. Periksa konfigurasi Apache Tomcat.
3. Pastikan server dapat dijalankan.
4. Jalankan proyek FinTrack.
5. Periksa log server jika aplikasi gagal dijalankan.
6. Pastikan halaman aplikasi dapat diakses melalui browser.

## 6.4 Pengelolaan Layanan Eksternal

Administrator perlu memastikan layanan eksternal yang digunakan aplikasi dapat diakses.

Hal yang perlu diperiksa:

1. Pastikan Google GenAI API key tersedia dan dikonfigurasi.
2. Pastikan Midtrans Sandbox Server Key tersedia dan dikonfigurasi.
3. Periksa konfigurasi koneksi layanan eksternal.
4. Periksa log aplikasi apabila proses AI atau pembayaran mengalami kendala.
5. Pastikan kredensial tidak disimpan dalam repository publik.

## 6.5 Pencadangan Database

Administrator disarankan melakukan pencadangan database secara berkala.

Langkah umum:

1. Buka HeidiSQL atau phpMyAdmin.
2. Pilih database FinTrack.
3. Gunakan fitur ekspor database.
4. Pilih format SQL.
5. Simpan file hasil ekspor pada lokasi penyimpanan yang aman.
6. Pastikan file hasil ekspor tersedia dan dapat dibaca.

File cadangan perlu disimpan terpisah dari database aktif agar dapat digunakan ketika terjadi masalah.

## 6.6 Keamanan dan Pengelolaan Akses

Hal-hal yang perlu diperhatikan administrator:

- Password pengguna disimpan menggunakan BCrypt.
- Query database menggunakan PreparedStatement pada bagian yang telah diterapkan.
- Halaman yang memerlukan autentikasi tidak dapat diakses oleh pengguna yang belum login.
- Session digunakan untuk mempertahankan status login pengguna.
- Informasi koneksi database dan kredensial layanan eksternal tidak boleh dibagikan secara publik.

## 6.7 Batasan Administrasi

Pada versi aplikasi saat ini, belum tersedia dashboard administrator khusus. Pengelolaan teknis dilakukan melalui lingkungan pengembangan dan database sesuai kewenangan tim pengembang.

---

# 7. Penanganan Kendala

| Kendala | Kemungkinan Penyebab | Penanganan |
|---|---|---|
| Aplikasi tidak dapat dibuka | Server Tomcat belum berjalan | Jalankan server aplikasi |
| Login gagal | Email/username atau password tidak sesuai | Periksa kembali informasi login |
| Registrasi gagal | Username atau email sudah digunakan | Gunakan informasi yang belum terdaftar |
| Data tidak muncul | Data belum tersimpan atau koneksi database bermasalah | Periksa proses penyimpanan dan koneksi |
| Saldo tidak sesuai | Transaksi atau perubahan saldo manual | Periksa riwayat transaksi dan saldo dompet |
| Anggaran tidak dapat dibuat | Anggaran untuk kategori dan periode tersebut sudah tersedia | Periksa anggaran yang telah dibuat |
| Notifikasi anggaran belum muncul | Warning Threshold belum tercapai | Periksa penggunaan anggaran |
| Rekomendasi AI gagal dibuat | Koneksi API atau konfigurasi API key bermasalah | Periksa konfigurasi Google GenAI API |
| Pembayaran tidak dapat diproses | Kendala koneksi atau konfigurasi Midtrans Sandbox | Periksa koneksi dan konfigurasi pembayaran |
| Checkout tidak dapat dilanjutkan | Alamat pengiriman belum tersedia pada Profile | Lengkapi alamat pada Profile |
| Status pesanan belum berubah | Pembayaran belum terverifikasi atau proses pesanan belum diperbarui | Periksa status pembayaran dan detail pesanan |
| Ekspor Excel gagal | Terjadi kendala pada proses ekspor transaksi | Periksa kembali halaman Transactions dan kondisi aplikasi |

Jika kendala tidak dapat diselesaikan, pengguna dapat menghubungi tim pengembang.

---

# 8. Lampiran

## 8.1 Informasi Repository dan Lingkungan Aplikasi

Informasi teknis aplikasi mengikuti konfigurasi dan berkas final yang tersedia pada repository FinTrack.

Komponen yang digunakan meliputi:

| Komponen | Keterangan |
|---|---|
| Repository | Repository proyek FinTrack |
| Source Code | Java Servlet, JSP, HTML, CSS, dan JavaScript |
| Build Tool | Maven |
| Application Server | Apache Tomcat |
| Database | MariaDB pada lingkungan pengujian |
| Layanan AI | Google GenAI API |
| Payment Gateway | Midtrans Sandbox |

## 8.2 Riwayat Perubahan Dokumen

| Versi | Tanggal Revisi | Deskripsi Perubahan | Penulis |
|---|---|---|---|
| 1.0 | 24 Desember 2026 | Pembuatan awal Manual Pengguna FinTrack. | Kelompok FinTrack |

Setiap perubahan pada isi panduan harus dicatat dengan versi, tanggal revisi aktual, deskripsi perubahan, dan nama anggota yang melakukan revisi.

---

# 9. Penutup

Dokumen Manual Pengguna ini menjelaskan fungsi, instalasi, pengenalan, penggunaan fitur, dan pengelolaan aplikasi FinTrack. Dokumen ini menjadi panduan bagi pengguna akhir maupun administrator dalam menggunakan dan menjalankan aplikasi.

Dokumen perlu diperbarui apabila terdapat perubahan pada fitur, tampilan, konfigurasi, atau prosedur penggunaan aplikasi.