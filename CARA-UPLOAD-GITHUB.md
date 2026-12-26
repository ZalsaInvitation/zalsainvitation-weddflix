# 🚀 Cara Upload Project ke GitHub

Repository Anda sudah dikonfigurasi:
- **Username**: ZalsaInvitation
- **Repository**: zalsainvitation-wedflix
- **Branch**: main

## 📋 Langkah Upload (Pilih Salah Satu)

---

## ✅ Cara 1: Upload via Web GitHub (PALING MUDAH)

### Step 1: Buat Repository

1. Buka [github.com](https://github.com) dan login
2. Klik tombol **"+"** di kanan atas → **"New repository"**
3. Isi form:
   - **Repository name**: `zalsainvitation-wedflix`
   - **Description**: `Undangan Pernikahan Digital dengan Tema Netflix`
   - **Visibility**: Pilih **Public** (harus public untuk jsDelivr)
   - **JANGAN** centang "Add a README file"
4. Klik **"Create repository"**

### Step 2: Upload Files

1. Di halaman repository baru, klik **"uploading an existing file"**
2. Buka Windows Explorer, masuk ke folder: `d:\UNDANGAN DIGITAL\wedflix`
3. **Select ALL** file dan folder:
   - ✅ `index.html`
   - ✅ Folder `images/` (dengan semua isi)
   - ✅ Folder `audio/` (dengan semua isi)
   - ✅ `README.md`
   - ✅ `SETUP-JSDELIVR.md`
   - ✅ `CARA-UPLOAD-GITHUB.md`
   - ✅ `.gitignore`
4. **Drag & drop** semua ke halaman GitHub
5. Tunggu upload selesai (progress bar hijau)
6. Di bawah, tulis commit message: `Initial commit - Wedflix invitation`
7. Klik **"Commit changes"**

### Step 3: Verifikasi

1. Refresh halaman repository
2. Pastikan semua folder dan file ada
3. Coba buka file: `https://github.com/ZalsaInvitation/zalsainvitation-wedflix/blob/main/index.html`

### Step 4: Test jsDelivr

Tunggu 5-10 menit, lalu buka URL ini di browser:

```
https://cdn.jsdelivr.net/gh/ZalsaInvitation/zalsainvitation-wedflix@main/images/cover.webp
```

Jika gambar muncul = **jsDelivr AKTIF!** ✅

---

## ✅ Cara 2: Upload via GitHub Desktop (MUDAH)

### Step 1: Install GitHub Desktop

1. Download: [desktop.github.com](https://desktop.github.com)
2. Install dan login dengan akun GitHub Anda

### Step 2: Create Repository

1. Buka GitHub Desktop
2. Klik **File** → **New Repository**
3. Isi:
   - **Name**: `zalsainvitation-wedflix`
   - **Local path**: `d:\UNDANGAN DIGITAL\`
   - **Git ignore**: None
   - **License**: None
4. Klik **Create Repository**

### Step 3: Move Files

1. Copy semua file dari `d:\UNDANGAN DIGITAL\wedflix\`
2. Paste ke folder repository yang baru dibuat
3. GitHub Desktop otomatis detect changes

### Step 4: Commit & Push

1. Di GitHub Desktop, semua file akan muncul di **Changes**
2. Tulis commit message: `Initial commit`
3. Klik **"Commit to main"**
4. Klik **"Publish repository"**
5. Pastikan **Public** dipilih
6. Klik **"Publish Repository"**

---

## ✅ Cara 3: Upload via Git Command (ADVANCED)

### Step 1: Install Git

Download dan install: [git-scm.com](https://git-scm.com)

### Step 2: Create Repository di GitHub Web

1. Buka [github.com](https://github.com) → New repository
2. Name: `zalsainvitation-wedflix`
3. Public, tanpa README
4. Create repository

### Step 3: Push via Command

Buka PowerShell/CMD di folder `d:\UNDANGAN DIGITAL\wedflix\`:

```bash
# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit - Wedflix invitation"

# Set branch to main
git branch -M main

# Add remote
git remote add origin https://github.com/ZalsaInvitation/zalsainvitation-wedflix.git

# Push
git push -u origin main
```

Masukkan username dan password GitHub saat diminta.

---

## 🌐 Deploy ke Website (Optional)

Setelah upload ke GitHub, deploy agar bisa diakses via URL:

### Option 1: GitHub Pages (Gratis)

1. Masuk ke repository: `https://github.com/ZalsaInvitation/zalsainvitation-wedflix`
2. Klik **Settings**
3. Klik **Pages** di menu kiri
4. Di **Source**, pilih `main` branch
5. Klik **Save**
6. Tunggu 1-2 menit
7. URL akan jadi: `https://zalsainvitation.github.io/zalsainvitation-wedflix/`

### Option 2: Netlify (Gratis + Custom Domain)

1. Buka [netlify.com](https://netlify.com) → Sign up with GitHub
2. Klik **"Add new site"** → **"Import an existing project"**
3. Pilih GitHub → Pilih repository `zalsainvitation-wedflix`
4. Build settings: (biarkan kosong)
5. Klik **"Deploy site"**
6. URL otomatis: `https://random-name.netlify.app`
7. Bisa custom domain gratis

### Option 3: Vercel (Gratis)

1. Buka [vercel.com](https://vercel.com) → Sign up with GitHub
2. Klik **"New Project"**
3. Import repository `zalsainvitation-wedflix`
4. Klik **"Deploy"**
5. URL otomatis: `https://zalsainvitation-wedflix.vercel.app`

---

## ✅ Verifikasi Setelah Upload

### 1. Cek Repository

```
https://github.com/ZalsaInvitation/zalsainvitation-wedflix
```

### 2. Cek jsDelivr CDN (Gambar)

```
https://cdn.jsdelivr.net/gh/ZalsaInvitation/zalsainvitation-wedflix@main/images/cover.webp
https://cdn.jsdelivr.net/gh/ZalsaInvitation/zalsainvitation-wedflix@main/images/pria.webp
https://cdn.jsdelivr.net/gh/ZalsaInvitation/zalsainvitation-wedflix@main/images/wanita.webp
```

### 3. Cek jsDelivr CDN (Audio)

```
https://cdn.jsdelivr.net/gh/ZalsaInvitation/zalsainvitation-wedflix@main/audio/Bruno%20Mars%20-%20Marry%20You.mp3
```

### 4. Test Website

Buka `index.html` dari local server atau deployed URL.

---

## 🔄 Update Files Nanti

Jika ingin update gambar/audio/code:

### Via Web:
1. Masuk repository di GitHub
2. Klik file yang ingin diubah
3. Klik icon **pensil** (Edit)
4. Edit, lalu **Commit changes**

### Via Upload:
1. Masuk repository di GitHub
2. Klik **Add file** → **Upload files**
3. Drag file baru (akan replace yang lama)
4. **Commit changes**

### Via Git:
```bash
git add .
git commit -m "Update images/audio"
git push
```

jsDelivr akan auto-refresh dalam 5-10 menit.

---

## 🎯 Checklist Upload

- [ ] Repository dibuat: `zalsainvitation-wedflix`
- [ ] Visibility: **Public**
- [ ] File `index.html` sudah terupload
- [ ] Folder `images/` dengan 10 file ada
- [ ] Folder `audio/` dengan 1 file ada
- [ ] Test jsDelivr: gambar cover bisa dibuka
- [ ] Test jsDelivr: audio bisa dibuka
- [ ] (Optional) Deploy ke GitHub Pages/Netlify/Vercel
- [ ] Test website dari deployed URL
- [ ] Share link ke tamu undangan

---

## ❓ Troubleshooting

### "Repository already exists"
Artinya nama `zalsainvitation-wedflix` sudah dipakai. Pilih nama lain atau hapus repo lama.

### Upload gagal (file terlalu besar)
GitHub limit 100MB per file. Compress audio/gambar dulu.

### jsDelivr 404 Not Found
- Tunggu 10 menit
- Pastikan repo **Public**
- Cek nama file (case-sensitive!)

### Website tidak bisa diakses
Pastikan sudah deploy (GitHub Pages/Netlify/Vercel), bukan hanya upload ke repository.

---

**Selamat! Project Anda sudah online!** 🎉

Butuh bantuan? Hubungi developer.
