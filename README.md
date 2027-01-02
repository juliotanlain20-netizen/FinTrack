# 🚀 FinTrack

### 📄 Class Diagram [Klik disini](https://app.diagrams.net/#G1TZTk5Ohq2ep4Crkf8NV1nfEAZyzS9t2O#%7B%22pageId%22%3A%22SSOpVx6V4zdg8AZLdFHl%22%7D)

## Application Demo
[![Watch Demo](https://img.shields.io/badge/Watch-FinTrack_Demo-blue?style=for-the-badge&logo=youtube)](./dokumen/demoFintrack.mp4)
[![Google Drive](https://img.shields.io/badge/Alternative_Link-Google_Drive-34A853?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/drive/folders/1pldE1HeNduOVuaT7pJjDuoNJts02avRZ?usp=sharing)

## Team Member

| No | Nama Lengkap | NIM | 
| :---: | :--- | :--- |
| 1 | **Fathir Al Farih** | 103072400002 |
| 2 | **Bethari Nevyta Amaries** | 103072430016 | 
| 3 | **A’ilah Nailul Fa’izah** | 103072400042 | 
| 4 | **Julio Chrysanto Tanlain** | 103072400110 | 
| 5 | **Misael Arafian Fonataba** | 103072400017 | 

# FinTrack — Personal Finance Management System

FinTrack merupakan aplikasi pengelolaan keuangan pribadi berbasis web yang dirancang untuk membantu pengguna mencatat transaksi, mengelola dompet, memantau kondisi keuangan, serta merencanakan anggaran secara lebih efektif.

FinTrack dilengkapi dengan fitur **AI Budget Recommendation** yang memanfaatkan Google Gemini AI untuk menghasilkan rekomendasi anggaran berdasarkan kondisi keuangan pengguna, serta **E-Toll Card Shop** yang memungkinkan pengguna melakukan pembelian kartu elektronik melalui aplikasi.

## Project Information

| Information | Description |
|---|---|
| Project Name | FinTrack |
| Course | Implementasi dan Pengujian Perangkat Lunak |
| Study Program | S1 Informatika |
| University | Telkom University Surabaya |
| Lecturer | Daud Muhajir, S.Kom., M.Kom. |
| Year | 2026 |

## Main Features

### 1. Authentication

- Registrasi akun pengguna.
- Login menggunakan username atau email.
- Logout dan pengelolaan session.
- Pengamanan password menggunakan BCrypt.

### 2. Dashboard

- Menampilkan total saldo pengguna.
- Menampilkan total pemasukan dan pengeluaran.
- Menampilkan aktivitas transaksi terbaru.
- Visualisasi transaksi melalui Transaction Overview.
- Ringkasan kondisi keuangan pengguna.

### 3. Transaction Management

- Menambahkan transaksi pemasukan dan pengeluaran.
- Menampilkan riwayat transaksi.
- Melakukan pencarian, penyaringan, dan pengurutan transaksi.
- Menghapus transaksi.
- Memperbarui saldo dompet secara otomatis berdasarkan transaksi.

### 4. Wallet Management

- Menambahkan, mengubah, dan menghapus dompet.
- Mendukung dompet digital dan dompet fisik.
- Memantau saldo setiap dompet.
- Melakukan penyesuaian saldo secara manual.

### 5. Category Management

- Menampilkan kategori pemasukan dan pengeluaran.
- Menyediakan kategori bawaan.
- Menambahkan, mengubah, dan menghapus kategori pribadi.

### 6. Budget Management

- Membuat anggaran bulanan berdasarkan kategori pengeluaran.
- Memantau penggunaan anggaran.
- Mengatur threshold peringatan anggaran.
- Menampilkan notifikasi ketika penggunaan anggaran mencapai threshold.
- Menghapus anggaran.

### 7. AI Budget Recommendation

AI Budget Recommendation merupakan fitur berbasis kecerdasan artifisial yang memanfaatkan Google Gemini AI untuk membantu pengguna menentukan anggaran berdasarkan kondisi keuangan dan riwayat transaksi pribadi.

#### AI Workflow

1. Pengguna membuka menu **AI Budget Recommendation**.
2. Pengguna memilih kategori pengeluaran yang ingin dianalisis.
3. Sistem menggunakan informasi keuangan dan riwayat transaksi pengguna sebagai konteks rekomendasi.
4. Google Gemini AI memproses informasi tersebut dan menghasilkan rekomendasi anggaran.
5. Sistem menampilkan hasil rekomendasi kepada pengguna.
6. Pengguna memilih satu atau beberapa rekomendasi.
7. Rekomendasi yang dipilih diterapkan ke Budget Management.

#### AI Integration Flow

```mermaid
flowchart TD
    A[User] --> B[AI Budget Recommendation]
    B --> C[Select Expense Categories]
    C --> D[Financial and Transaction Data]
    D --> E[Google Gemini AI]
    E --> F[Budget Recommendations]
    F --> G[User Selects Recommendations]
    G --> H[Budget Management]
```

#### AI Technology

| Component | Description |
|---|---|
| AI Provider | Google Gemini AI |
| Integration | Google GenAI SDK |
| SDK Version | 1.72.0 |
| Input | Kondisi keuangan, riwayat transaksi, dan kategori pengeluaran |
| Output | Rekomendasi nominal anggaran |
| Integration Target | Budget Management |

Fitur ini berfungsi sebagai sistem pendukung pengambilan keputusan. Pengguna tetap memiliki kendali untuk memilih rekomendasi yang ingin diterapkan.

### 8. Reports and Excel Export

- Menampilkan grafik transaksi tahunan melalui Dashboard.
- Mengekspor data transaksi dalam format Excel (.xlsx).
- Menyediakan informasi tanggal, waktu, kategori, nama transaksi, tipe, nominal, dan catatan transaksi.

### 9. Notifications

- Menampilkan notifikasi aktivitas pengguna.
- Memberikan peringatan penggunaan anggaran.
- Menandai notifikasi sebagai telah dibaca.
- Menghapus notifikasi.

### 10. Profile and Account Settings

- Menampilkan informasi profil pengguna.
- Mengubah informasi pribadi.
- Mengubah username dan email.
- Mengubah password.

### 11. E-Toll Card Shop

E-Toll Card Shop merupakan fitur tambahan yang memungkinkan pengguna membeli kartu elektronik melalui aplikasi FinTrack.

Produk yang tersedia meliputi:

- Mandiri e-money.
- BRI BRIZZI.
- BCA Flazz.
- BNI TapCash.

Fungsionalitas E-Toll Card Shop:

- Menampilkan katalog produk.
- Menampilkan detail produk.
- Menambahkan produk ke daftar favorit.
- Menambahkan produk ke keranjang belanja.
- Melakukan pembelian langsung melalui Buy Now.
- Melakukan checkout dan pengisian alamat pengiriman.
- Melakukan pembayaran melalui Midtrans.
- Menampilkan riwayat dan status pesanan.
- Membatalkan pesanan sebelum pembayaran.
- Menampilkan informasi nomor resi pengiriman.

## Technology Stack

| Category | Technology |
|---|---|
| Frontend | JSP, HTML, CSS, JavaScript |
| UI Framework | Bootstrap 5.3 |
| Backend | Java Servlet |
| Database | MySQL / MariaDB |
| Database Connectivity | JDBC |
| Design Pattern | DAO Pattern |
| Build Tool | Apache Maven |
| Application Server | Apache Tomcat |
| Artificial Intelligence | Google Gemini AI |
| Payment Gateway | Midtrans |
| Password Security | BCrypt |
| Version Control | Git & GitHub |
| IDE | Apache NetBeans & Visual Studio Code |
| Database Management | HeidiSQL |

## System Architecture

FinTrack menggunakan arsitektur berbasis web dengan pemisahan antara antarmuka pengguna, logika aplikasi, dan pengelolaan data.

```mermaid
flowchart TD
    A[User] --> B[JSP and Bootstrap]
    B --> C[Java Servlet]
    C --> D[DAO and JDBC]
    D --> E[(MySQL Database)]
    C --> F[Google Gemini AI]
    C --> G[Midtrans Payment Gateway]
```

## Installation and Setup

### Prerequisites

Pastikan perangkat telah memiliki:

- Java Development Kit (JDK).
- Apache Maven.
- Apache Tomcat.
- MySQL atau MariaDB.
- XAMPP.
- Apache NetBeans atau Visual Studio Code.
- Gemini API Key.
- Midtrans Sandbox Account.

### 1. Clone Repository

```bash
git clone <repository-url>
```

Buka folder project FinTrack menggunakan IDE.

### 2. Database Configuration

1. Jalankan database server melalui XAMPP.
2. Buka HeidiSQL atau database management tool lainnya.
3. Buat database sesuai konfigurasi aplikasi.
4. Import file SQL yang tersedia pada repository.
5. Sesuaikan konfigurasi koneksi JDBC, username, dan password database.

### 3. AI Configuration

Untuk menggunakan fitur AI Budget Recommendation, diperlukan API key Google Gemini.

API key dapat diperoleh melalui:

https://aistudio.google.com/apikey

Konfigurasikan environment variable berikut:

```env
GEMINI_API_KEY=your_gemini_api_key
```

API key digunakan oleh backend untuk mengakses layanan Google Gemini AI.

### 4. Payment Gateway Configuration

FinTrack menggunakan Midtrans sebagai payment gateway pada fitur E-Toll Card Shop.

Konfigurasikan Midtrans Sandbox Server Key:

```env
MIDTRANS_SANDBOX_SERVER_KEY=your_midtrans_server_key
```

Informasi mengenai Midtrans tersedia melalui:

https://docs.midtrans.com/

**Security Note:** Jangan mengunggah API key, server key, password database, atau informasi kredensial lainnya ke repository GitHub.

### 5. Build Project

Jalankan perintah berikut pada direktori project:

```bash
mvn clean package
```

### 6. Run Application

1. Konfigurasikan Apache Tomcat pada IDE.
2. Deploy aplikasi FinTrack ke Apache Tomcat.
3. Jalankan application server.
4. Buka aplikasi melalui browser.

```text
http://localhost:8080/FinTrack/
```

Alamat aplikasi dapat berbeda sesuai konfigurasi port dan context path Apache Tomcat.

## Software Testing

Pengujian aplikasi FinTrack menggunakan metode Black Box Testing yang mencakup:

- Functional Testing.
- Validation Testing.
- Integration Testing.
- User Interface Testing.

Pengujian dilakukan terhadap seluruh modul aplikasi, termasuk AI Budget Recommendation dan E-Toll Card Shop.

Hasil pengujian, status pengujian, dan temuan ketidaksesuaian didokumentasikan dalam Dokumen Uji Perangkat Lunak (DUPL).

## Project Documentation

Dokumentasi pengembangan aplikasi FinTrack meliputi:

| Document | Description |
|---|---|
| SKPL | Spesifikasi Kebutuhan Perangkat Lunak |
| DPPL | Deskripsi Perancangan Perangkat Lunak |
| DUPL | Dokumen Uji Perangkat Lunak |
| User Manual | Panduan penggunaan aplikasi |
| Presentation | Materi presentasi Tugas Besar |


## Project Status

FinTrack dikembangkan sebagai Tugas Besar mata kuliah Implementasi dan Pengujian Perangkat Lunak. Aplikasi telah mencakup pengelolaan keuangan pribadi, rekomendasi anggaran berbasis AI, dan pembelian kartu elektronik melalui integrasi payment gateway.

Aplikasi dijalankan pada lingkungan lokal untuk keperluan pengembangan, demonstrasi, dan pengujian akademik.

---

Developed by FinTrack Team — Informatics, Telkom University Surabaya.

© 2026 FinTrack Team.



