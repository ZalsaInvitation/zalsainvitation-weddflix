# Setup jsDelivr CDN - Langkah Mudah

## 🎯 Mengapa jsDelivr?

- ✅ **Gratis selamanya**
- ✅ **Cepat** - CDN global dengan server di seluruh dunia
- ✅ **Unlimited bandwidth**
- ✅ **Otomatis cache** - gambar/audio load lebih cepat
- ✅ **Tidak perlu web hosting**

---

## 📋 Langkah Setup (5 Menit)

### Step 1: Upload ke GitHub

1. Buka [github.com](https://github.com) dan login
2. Klik tombol **"New"** atau **"Create repository"**
3. Isi:
   - Repository name: `wedding-invitation` (atau nama lain)
   - Description: `Undangan Pernikahan Digital`
   - Pilih **Public** (harus public agar jsDelivr bisa akses)
4. Klik **"Create repository"**

### Step 2: Upload Files

Ada 2 cara:

#### Cara A: Upload via Web (Mudah)

1. Di halaman repository, klik **"uploading an existing file"**
2. Drag semua folder dan file wedflix ke sana:
   - `index.html`
   - Folder `images/` (dengan semua isinya)
   - Folder `audio/` (dengan semua isinya)
3. Scroll ke bawah, klik **"Commit changes"**

#### Cara B: Git Command (Advanced)

```bash
cd "d:\UNDANGAN DIGITAL\wedflix"
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/USERNAME/wedding-invitation.git
git push -u origin main
```

### Step 2: Edit index.html

**SKIP STEP INI!** 🎉

File `index.html` sudah dikonfigurasi dengan **auto-detection**:
- Di localhost → pakai file lokal
- Di production → pakai jsDelivr otomatis

Anda **tidak perlu edit apapun**. Langsung lanjut ke Step 3.

### Step 3: Update Helper Functions

**SKIP STEP INI JUGA!** 🎉

Helper functions sudah dikonfigurasi otomatis. Tidak ada yang perlu diubah.

### Step 4: Contoh Lengkap

Pilih salah satu:

#### Option A: GitHub Pages (Recommended)

1. Di repository, klik **Settings**
2. Scroll ke bagian **Pages** di menu kiri
3. Di **Source**, pilih `main` branch
4. Klik **Save**
5. Tunggu 1-2 menit
6. URL akan muncul: `https://username.github.io/wedding-invitation/`

#### Option B: Netlify

1. Buka [netlify.com](https://netlify.com)
2. Login dengan GitHub
3. Klik **"New site from Git"**
4. Pilih repository Anda
5. Klik **Deploy**
6. URL otomatis dibuat: `https://random-name.netlify.app`

#### Option C: Vercel

1. Buka [vercel.com](https://vercel.com)
2. Login dengan GitHub
3. Klik **"Import Project"**
4. Pilih repository Anda
5. Klik **Deploy**

---

## ✅ Verifikasi

Setelah setup, cek apakah jsDelivr berfungsi:

Buka di browser:
```
https://cdn.jsdelivr.net/gh/username-anda/wedding-invitation@main/images/cover.webp
```

Jika gambar muncul = **Berhasil!** ✨

---

## 🔄 Update Gambar/Audio

Jika ingin ganti foto atau musik:

1. Upload file baru ke GitHub (lewat web atau git)
2. Tunggu 5-10 menit (jsDelivr perlu refresh cache)
3. Atau force refresh dengan cara tambahkan `?v=2` di URL:
   ```javascript
   return `https://cdn.jsdelivr.net/gh/${GITHUB_USER}/${GITHUB_REPO}@${GITHUB_BRANCH}/images/${filename}?v=2`;
   ```

---

## 🎨 Contoh Nyata

Jika GitHub username Anda: `johndoe`  
Repository: `wedding-invitation`

Maka file `images/cover.webp` akan jadi:
```
https://cdn.jsdelivr.net/gh/johndoe/wedding-invitation@main/images/cover.webp
```

Dan file `audio/Bruno Mars - Marry You.mp3` akan jadi:
```
https://cdn.jsdelivr.net/gh/johndoe/wedding-invitation@main/audio/Bruno%20Mars%20-%20Marry%20You.mp3
```

*(Spasi otomatis jadi `%20`)*

---

## ❓ Troubleshooting

### Gambar tidak muncul?

1. Pastikan repository **Public** (bukan Private)
2. Cek nama file dan folder (case-sensitive!)
3. Tunggu 5-10 menit untuk cache jsDelivr
4. Coba buka URL CDN langsung di browser

### Audio tidak play?

1. Pastikan format `.mp3` (bukan `.m4a` atau lainnya)
2. Cek nama file di `index.html` cocok dengan file di folder `audio/`
3. Test di browser lain (Chrome recommended)

### Masih error?

1. Buka **Console** browser (F12)
2. Lihat error message
3. Pastikan variabel `GITHUB_USER`, `GITHUB_REPO`, `GITHUB_BRANCH` sudah benar

---

## 🚀 Tips

- Gunakan format **WebP** untuk gambar (lebih kecil, lebih cepat)
- Compress audio MP3 ke bitrate 128kbps (cukup bagus, ukuran kecil)
- Test di HP sebelum share ke tamu

---

**Selamat! Undangan Anda sudah online dan super cepat!** 🎉

Ada pertanyaan? Hubungi developer.
