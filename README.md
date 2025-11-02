# 🧑‍💻 Portofolio Website – Dimas Faqih Nur Aulia Rohman

Repository ini berisi dokumentasi proses pembuatan website portofolio pribadi menggunakan HTML dan CSS, serta penerapan version control dengan Git dan GitHub.

## Identitas
**Nama:** Dimas Faqih Nur Aulia Rohman  
**NPM:** 2315061059  

---

## Tujuan
Proyek ini bertujuan untuk:
- Menerapkan konsep **version control (Git)** dalam pengembangan website.  
- Menunjukkan tahapan commit, branching, dan merge secara sistematis.  

---

## Langkah-langkah Pengerjaan

### **Step 1 – Inisialisasi Repository Git**
- Inisialisasi repo lokal dengan `git init`.  
- Konfigurasi username dan email Git.  
- Verifikasi dengan `git config --list`.

**Screenshot:**  
![Step 1 – Inisialisasi](ssbuatreadme/1.png)  
*Menunjukkan repository lokal berhasil dibuat dan konfigurasi Git telah diatur.*

---

### **Step 2 – Struktur Dasar HTML**
- Membuat file `index.html` berisi struktur HTML sederhana tanpa CSS.  
- Commit pertama dengan pesan `feat: buat struktur dasar HTML awal`.

**Screenshot:**  
![Step 2 – Struktur Dasar HTML](ssbuatreadme/2.png)  
*Menampilkan hasil commit pertama di terminal (`git log --oneline`).*

---

### **Step 3 – Tambah CSS Dasar**
- Membuat `style.css` berisi reset dan style dasar (font, background, warna teks).  
- Menyambungkan CSS ke HTML dengan `<link rel="stylesheet" href="style.css">`.

**Screenshot:**  
![Step 3 – CSS Dasar](ssbuatreadme/3.png)  
*Git mendeteksi file baru style.css dan menyimpannya sebagai commit kedua. Proses ini menandai setiap perubahan pada file agar bisa dilihat, dibandingkan, atau dikembalikan ke versi sebelumnya bila diperlukan.*

---

### **Step 4 – Modifikasi Struktur HTML ke Versi Modern**
- Memperbarui `index.html` dengan elemen:
  - `<header>` berisi logo dan navigasi,  
  - `<section id="hero">` untuk konten utama,  
  - `<footer>` untuk hak cipta.  
- Commit dengan pesan `refactor: ubah struktur HTML jadi layout portofolio modern`.

📸 **Screenshot:**  
![Step 4 – Struktur Modern](ssbuatreadme/4.png)  
*Perubahan pada struktur HTML disimpan sebagai commit baru menggunakan pesan refactor:. Dengan commit ini, Git mendokumentasikan evolusi kode dari struktur sederhana ke layout portofolio yang lebih modern.*

---

### 🌿 **Step 5 – Branch dan Styling Modern**
- Membuat branch baru `feature/styling-modern` untuk eksperimen tampilan.  
- Mengubah `style.css` menjadi desain modern (dark theme, CTA button, navigasi tetap).  
- Commit dengan pesan `style: ubah tampilan jadi modern (nav, hero, tombol, grid)`.

📸 **Screenshot:**  
![Step 5 – Styling Modern](ssbuatreadme/5.png)  
*Branch feature/styling-modern dibuat agar pengembangan tampilan tidak mengganggu branch utama (main). Setiap commit di branch ini hanya memengaruhi percabangan tersebut sampai nantinya digabung (merge) setelah selesai diuji.*

---

### 🔁 **Step 6 – Merge Branch ke Main**
- Kembali ke branch `main`.  
- Melakukan merge dari `feature/styling-modern`.  
- Menghapus branch setelah merge selesai.

📸 **Screenshot:**  
![Step 6 – Merge Branch](ssbuatreadme/6.png)  
*Branch feature/styling-modern digabung ke branch utama menggunakan git merge. Karena tidak ada konflik, proses merge berjalan lancar dan branch tambahan dapat dihapus untuk menjaga kebersihan struktur cabang.*

---

### 🌐 **Step 7 – Push ke GitHub dan Verifikasi**
- Membuat repository baru di GitHub dengan nama `portfolio-website`.  
- Menambahkan remote dan melakukan push:
  ```bash
  git remote add origin https://github.com/DIMFAQ/portfolio-website.git
  git branch -M main
  git push -u origin main
