
# 🌐 My Social Media

Website pribadi untuk menyimpan, mengelola, dan membagikan berbagai tautan akun media sosial dalam satu halaman.

My Social Media dibuat dengan desain modern, sederhana, responsif, dan mudah digunakan. Website ini memungkinkan pengunjung melihat serta mengakses akun media sosial, sementara admin memiliki akses khusus untuk mengelola seluruh tautan.

---

## 📌 Deskripsi Proyek

My Social Media merupakan website pengelola tautan media sosial yang menggabungkan beberapa platform ke dalam satu halaman.

Website ini dirancang agar pengguna tidak perlu membagikan banyak tautan secara terpisah. Cukup dengan satu alamat website, pengunjung dapat menemukan seluruh akun media sosial yang tersedia.

Pengelolaan data menggunakan Supabase sehingga perubahan tautan dapat tersimpan secara online dan ditampilkan kepada seluruh pengunjung.

---

## ✨ Fitur Utama

### 👥 Fitur Pengunjung
- Melihat daftar akun media sosial.
- Membuka tautan akun secara langsung.
- Mengakses website melalui komputer maupun smartphone.
- Tampilan modern dan responsif.

### 🔐 Fitur Admin
- Login menggunakan email dan password.
- Menambahkan tautan media sosial.
- Mengedit informasi akun.
- Menghapus tautan media sosial.
- Mengelola daftar tautan melalui dashboard admin.
- Logout dari dashboard.

### 🛡️ Keamanan
- Menggunakan Supabase Authentication.
- Menggunakan Row Level Security (RLS).
- Hanya admin terdaftar yang dapat mengelola data.
- Pengunjung hanya memiliki akses untuk membaca tautan.
- Publishable key digunakan untuk koneksi frontend.

---

## 📱 Platform Media Sosial

Website ini mendukung lima platform utama:

| No. | Platform | Fungsi |
|---|---|---|
| 1 | Instagram | Membagikan akun Instagram |
| 2 | TikTok | Membagikan akun TikTok |
| 3 | Facebook | Membagikan akun Facebook |
| 4 | YouTube | Membagikan channel YouTube |
| 5 | WhatsApp | Membagikan kontak WhatsApp |

---

## 🛠️ Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| HTML5 | Struktur halaman website |
| CSS3 | Desain dan tampilan website |
| JavaScript | Mengatur interaksi website |
| Supabase | Database dan autentikasi admin |
| GitHub | Penyimpanan kode sumber |
| GitHub Pages | Hosting website |

---

## 📂 Struktur Folder

```text
my-social-media/
│
├── index.html
│
└── README.md
```

Keterangan:

- `index.html` : File utama yang berisi HTML, CSS, dan JavaScript.
- `README.md` : Dokumentasi proyek.

---

## ⚙️ Persiapan

Sebelum menjalankan proyek, siapkan:

1. Akun GitHub.
2. Akun Supabase.
3. Visual Studio Code.
4. Browser seperti Google Chrome atau Microsoft Edge.
5. Koneksi internet.

---

## 🚀 Instalasi dan Konfigurasi

### 1. Clone Repository

Jalankan perintah berikut di terminal VS Code:

```bash
git clone https://github.com/USERNAME/my-social-media.git
```

Ganti `USERNAME` dengan username GitHub milikmu.

Masuk ke folder proyek:

```bash
cd my-social-media
```

### 2. Konfigurasi Supabase

Buat project baru melalui:

https://supabase.com/

Setelah project dibuat, buka:

**Project Settings → API**

Salin informasi berikut:

- Project URL
- Publishable Key

Masukkan ke dalam konfigurasi JavaScript di `index.html`:

```javascript
const SUPABASE_URL = "PROJECT_URL_KAMU";
const SUPABASE_KEY = "PUBLISHABLE_KEY_KAMU";
```

Jangan menggunakan `service_role` atau secret key di frontend.

### 3. Membuat Database

Buka SQL Editor di Supabase dan jalankan SQL untuk membuat tabel:

- `admins`
- `social_links`

Aktifkan Row Level Security dan terapkan kebijakan akses sesuai dokumentasi proyek.

### 4. Membuat Akun Admin

Buka menu:

**Authentication → Users**

Buat akun admin menggunakan email dan password.

Salin User UID akun tersebut, kemudian daftarkan UID ke tabel `admins`.

### 5. Menjalankan Website

Buka file:

```text
index.html
```

Jalankan menggunakan browser atau ekstensi Live Server di VS Code.

Pastikan konfigurasi Supabase sudah benar.

---

## 🌍 Deployment ke GitHub Pages

Ikuti langkah berikut:

1. Buat repository GitHub bernama `my-social-media`.
2. Upload file `index.html` dan `README.md`.
3. Buka menu Settings.
4. Pilih Pages.
5. Pada bagian Build and deployment, pilih Deploy from a branch.
6. Pilih branch `main`.
7. Pilih folder `/ (root)`.
8. Klik Save.

Website dapat diakses melalui alamat:

```text
https://USERNAME.github.io/my-social-media/
```

Ganti `USERNAME` dengan username GitHub milikmu.

---

## 🔒 Hak Akses Pengguna

| Aktivitas | Pengunjung | Admin |
|---|:---:|:---:|
| Melihat tautan | ✅ | ✅ |
| Membuka akun sosmed | ✅ | ✅ |
| Menambahkan tautan | ❌ | ✅ |
| Mengedit tautan | ❌ | ✅ |
| Menghapus tautan | ❌ | ✅ |
| Login dashboard | ❌ | ✅ |

---

## 🎯 Tujuan Proyek

Tujuan pembuatan My Social Media adalah:

1. Mempermudah pengelolaan berbagai tautan media sosial.
2. Menyediakan satu halaman untuk mengakses seluruh akun.
3. Menerapkan penggunaan HTML, CSS, dan JavaScript.
4. Memahami penggunaan database online melalui Supabase.
5. Menerapkan sistem autentikasi dan keamanan database.
6. Mempelajari proses deployment website menggunakan GitHub Pages.

---

## 🔮 Pengembangan Selanjutnya

Fitur yang dapat dikembangkan pada versi berikutnya:

- Foto profil admin.
- Upload gambar profil.
- Statistik jumlah klik tautan.
- QR Code website.
- Pengaturan tema website.
- Pengaturan urutan tautan.
- Dashboard statistik.
- Fitur pencarian akun.

---

## 👨‍💻 Pengembang

**Nama Proyek:** My Social Media

**Kategori:** Website / Personal Social Media Link Manager

**Platform:** GitHub Pages

**Database:** Supabase

**Tahun:** 2026

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan pembelajaran dan pengembangan pribadi.

---

⭐ Jika proyek ini bermanfaat, jangan lupa memberikan Star pada repository GitHub!
