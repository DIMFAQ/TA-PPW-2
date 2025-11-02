# 🧑‍💻 Portofolio Website – Dimas Faqih Nur Aulia Rohman

Repository ini berisi dokumentasi proses pembuatan website portofolio pribadi menggunakan HTML dan CSS, serta penerapan version control dengan Git dan GitHub.

## 📋 Identitas
**Nama:** Dimas Faqih Nur Aulia Rohman  
**NPM:** 2315061059  

---

## 🚀 Tujuan
Proyek ini bertujuan untuk:
- Menerapkan konsep **version control (Git)** dalam pengembangan website.  
- Menunjukkan tahapan commit, branching, dan merge secara sistematis.  
- Membangun website portofolio dengan tampilan modern dan struktur yang terorganisir.

---

## 🪜 Langkah-langkah Pengerjaan

### 🧩 **Step 0 – Inisialisasi Repository Git**
- Inisialisasi repo lokal dengan `git init`.  
- Konfigurasi username dan email Git.  
- Verifikasi dengan `git config --list`.

📸 **Screenshot:**  
![Step 0 – Inisialisasi](ssbuatreadme/1.png)  
*Menunjukkan repository lokal berhasil dibuat dan konfigurasi Git telah diatur.*

---

### 🧱 **Step 1 – Struktur Dasar HTML**
- Membuat file `index.html` berisi struktur HTML sederhana tanpa CSS.  
- Commit pertama dengan pesan `feat: buat struktur dasar HTML awal`.

📸 **Screenshot:**  
![Step 1 – Struktur Dasar HTML](ssbuatreadme/2.png)  
*Menampilkan hasil commit pertama di terminal (`git log --oneline`).*

---

### 🎨 **Step 2 – Tambah CSS Dasar**
- Membuat `style.css` berisi reset dan style dasar (font, background, warna teks).  
- Menyambungkan CSS ke HTML dengan `<link rel="stylesheet" href="style.css">`.

📸 **Screenshot:**  
![Step 2 – CSS Dasar](ssbuatreadme/3.png)  
*Tampilan browser dengan CSS dasar sudah aktif dan commit kedua berhasil.*

---

### ⚙️ **Step 3 – Modifikasi Struktur HTML ke Versi Modern**
- Memperbarui `index.html` dengan elemen:
  - `<header>` berisi logo dan navigasi,  
  - `<section id="hero">` untuk konten utama,  
  - `<footer>` untuk hak cipta.  
- Commit dengan pesan `refactor: ubah struktur HTML jadi layout portofolio modern`.

📸 **Screenshot:**  
![Step 3 – Struktur Modern](ssbuatreadme/4.png)  
*Tampilan halaman web sudah memiliki header, hero section, dan footer modern.*

---

### 🌿 **Step 4 – Branch dan Styling Modern**
- Membuat branch baru `feature/styling-modern` untuk eksperimen tampilan.  
- Mengubah `style.css` menjadi desain modern (dark theme, CTA button, navigasi tetap).  
- Commit dengan pesan `style: ubah tampilan jadi modern (nav, hero, tombol, grid)`.

📸 **Screenshot:**  
![Step 4 – Styling Modern](ssbuatreadme/5.png)  
*Tampilan website sudah modern dengan warna biru gelap dan animasi hover.*

---

### 🔁 **Step 5 – Merge Branch ke Main**
- Kembali ke branch `main`.  
- Melakukan merge dari `feature/styling-modern`.  
- Menghapus branch setelah merge selesai.

📸 **Screenshot:**  
![Step 5 – Merge Branch](ssbuatreadme/6.png)  
*Terminal menunjukkan hasil merge berhasil dan branch styling telah dihapus.*

---

### 🌐 **Step 6 – Push ke GitHub dan Verifikasi**
- Membuat repository baru di GitHub dengan nama `portfolio-website`.  
- Menambahkan remote dan melakukan push:
  ```bash
  git remote add origin https://github.com/DIMFAQ/portfolio-website.git
  git branch -M main
  git push -u origin main
