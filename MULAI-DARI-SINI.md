# 🎯 MULAI DARI SINI - Quick Start Guide

## 👋 Selamat!

Project **Wedflix** undangan pernikahan digital Anda sudah **100% selesai** dan siap di-upload!

**Project Info**:
- 📦 Total Files: 33 files
- 💾 Total Size: 8.17 MB
- 🎨 Theme: Netflix-inspired
- 📱 Fully Responsive
- ⚡ Optimized dengan jsDelivr CDN

---

## 🚀 3 Langkah Upload ke Internet

**PENTING**: Project ini menggunakan **auto-detection**:
- 🏠 Di localhost (192.168.x.x, localhost, 127.0.0.1) → Pakai file lokal
- 🌐 Di production (GitHub Pages, Netlify, dll) → Pakai jsDelivr CDN otomatis

**Tidak ada yang perlu di-edit!** Tinggal upload saja.

📖 **Info lengkap**: Baca file `AUTO-DETECTION.md`

---

### STEP 1: Upload ke GitHub (5 menit)

1. Buka: **[github.com](https://github.com)** → Login
2. Klik **"New repository"**
3. Isi:
   - Name: `zalsainvitation-wedflix`
   - Public ✅
   - Jangan centang "Add README"
4. **Create repository**
5. Klik **"uploading an existing file"**
6. **Drag ALL files** dari folder `d:\UNDANGAN DIGITAL\wedflix\` ke GitHub
7. **Commit changes**

✅ **DONE!** Repository sudah online.

📖 **Detail lengkap**: Baca file `CARA-UPLOAD-GITHUB.md`

---

### STEP 2: Tunggu jsDelivr Cache (5-10 menit)

Setelah upload, tunggu 5-10 menit agar jsDelivr CDN aktif.

**Test jsDelivr**:  
Buka link ini di browser:
```
https://cdn.jsdelivr.net/gh/ZalsaInvitation/zalsainvitation-wedflix@main/images/cover.webp
```

Jika **gambar muncul** = jsDelivr AKTIF ✅

---

### STEP 3: Deploy Website (2 menit)

Pilih salah satu:

#### Option A: GitHub Pages (Paling Mudah)
1. Masuk repository di GitHub
2. **Settings** → **Pages**
3. Source: **main** branch
4. **Save**
5. Tunggu 1-2 menit
6. URL: `https://zalsainvitation.github.io/zalsainvitation-wedflix/`

#### Option B: Netlify (Paling Cepat)
1. [netlify.com](https://netlify.com) → Sign up with GitHub
2. **New site from Git**
3. Pilih repository `zalsainvitation-wedflix`
4. **Deploy**
5. URL: `https://[random].netlify.app` (bisa custom)

✅ **DONE!** Website sudah online dan bisa dibuka di HP!

---

## 📱 Test Website

Buka URL deployed Anda dari **HP**, pastikan:

- [ ] Website terbuka
- [ ] Foto mempelai muncul di cover
- [ ] Background cover kedua muncul
- [ ] Klik "Buka Undangan" → Musik play
- [ ] Galeri foto 10 gambar muncul
- [ ] Lightbox gallery bisa di-slide
- [ ] Copy rekening works
- [ ] Form RSVP bisa diisi

---

## 🎨 Personalisasi Konten

### Edit Data Mempelai

Buka `index.html` dan cari:

**1. Nama Mempelai** (search: `ADIT & MAYA`):
```html
<h2 class="text-4xl font-bebas">ADIT & MAYA</h2>
```
Ganti dengan nama Anda.

**2. Tanggal Acara** (search: `12 DESEMBER 2026`):
```html
<h3>SABTU, 12 DESEMBER 2026</h3>
```
Ganti dengan tanggal acara Anda.

**3. Lokasi** (search: `Grand Ballroom Hotel Mulia`):
```html
<span>Grand Ballroom Hotel Mulia, Senayan, Jakarta Pusat</span>
```
Ganti dengan lokasi Anda.

**4. Rekening Bank**:
- Search: `1234 5678 90` → Ganti dengan nomor rekening
- Search: `ADITYA PRATAMA` → Ganti dengan nama pemilik

**5. Instagram**:
- Search: `@aditya.pratama` → Ganti dengan handle Instagram Anda
- Search: `@maya.kartika` → Ganti dengan handle Instagram Anda

📝 **Simpan** → **Commit changes** di GitHub

---

## 🖼️ Ganti Foto

### Ganti Foto Mempelai

1. Siapkan foto baru:
   - `pria.webp` - Foto mempelai pria
   - `wanita.webp` - Foto mempelai wanita
   - `cover.webp` - Foto background hero
   
2. Convert ke WebP (opsional):
   - Online: [cloudconvert.com](https://cloudconvert.com/jpg-to-webp)
   - Atau tetap pakai `.jpg` / `.png` (ganti extension di code)

3. Upload ke GitHub:
   - Masuk repository → folder `images/`
   - **Upload files** → Pilih foto baru
   - **Commit**

4. Tunggu 10 menit (jsDelivr refresh)

### Tambah Foto Gallery

1. Upload foto baru ke folder `images/` (misal: `11.webp`)
2. Edit `index.html` line ~709, tambah:
   ```javascript
   { id: 11, title: "New Photo", cat: "prewed", img: getImagePath("11.webp") }
   ```
3. Commit & push

---

## 🎵 Ganti Musik

1. Siapkan file MP3 baru
2. Rename jadi `Bruno Mars - Marry You.mp3` (atau nama lain)
3. Upload ke folder `audio/` di GitHub
4. Jika beda nama, edit `index.html` line ~693:
   ```javascript
   bgmSource.src = getAudioPath('nama-lagu-baru.mp3');
   ```
5. Commit & push

---

## 🔗 Share ke Tamu Undangan

### Format URL dengan Nama Tamu

```
https://[your-url]/?to=NamaTamu
```

**Contoh**:
```
https://zalsainvitation.github.io/zalsainvitation-wedflix/?to=Bapak%20Joko
https://zalsainvitation.github.io/zalsainvitation-wedflix/?to=Ibu%20Siti
```

### Generate Link Otomatis (Excel)

Buat di Excel:
```
="https://zalsainvitation.github.io/zalsainvitation-wedflix/?to="&SUBSTITUTE(A2," ","%20")
```
Kolom A2 = Nama tamu

### Share via WhatsApp

Template pesan:
```
Assalamu'alaikum Bapak/Ibu [Nama],

Tanpa mengurangi rasa hormat, kami mengundang 
Bapak/Ibu/Saudara/i untuk hadir di acara 
pernikahan kami.

🔗 Buka undangan digital:
https://[your-url]/?to=[nama-tamu]

Mohon maaf jika ada kesalahan dalam penulisan 
nama/gelar. Merupakan suatu kehormatan apabila 
Bapak/Ibu berkenan hadir.

Terima kasih 🙏
Wassalamu'alaikum Wr. Wb.

[Nama Mempelai]
```

---

## 📚 File Dokumentasi

Project ini dilengkapi dokumentasi lengkap:

| File | Isi |
|------|-----|
| `README.md` | Dokumentasi umum project |
| `CARA-UPLOAD-GITHUB.md` | Tutorial upload ke GitHub (3 cara) |
| `SETUP-JSDELIVR.md` | Panduan setup jsDelivr CDN |
| `LINKS.md` | Quick reference semua URL penting |
| `PROJECT-INFO.md` | Technical details & specifications |
| `MULAI-DARI-SINI.md` | File ini - Quick start guide |

📖 **Baca file-file ini** untuk info lebih detail.

---

## ❓ Troubleshooting Cepat

### Gambar tidak muncul?
- Tunggu 10 menit (jsDelivr cache)
- Pastikan repository **Public**
- Test CDN URL langsung di browser

### Musik tidak play?
- Klik tombol "Buka Undangan" dulu (browser policy)
- Test di Chrome (browser lain kadang block autoplay)
- Cek file audio ada di folder `audio/`

### Website lambat?
- jsDelivr butuh waktu cache pertama kali
- Setelah itu akan sangat cepat (global CDN)

### Error 404 di jsDelivr?
- Cek nama file & folder (case-sensitive!)
- `Cover.webp` ≠ `cover.webp`
- Pastikan branch `main`, bukan `master`

---

## ✅ Checklist Final

Sebelum share ke tamu:

- [ ] Repository uploaded ke GitHub
- [ ] jsDelivr CDN tested (gambar cover bisa dibuka)
- [ ] Website deployed (GitHub Pages/Netlify)
- [ ] Data mempelai sudah diganti (nama, tanggal, lokasi)
- [ ] Rekening bank sudah diganti
- [ ] Instagram handle sudah diganti
- [ ] Foto sudah diganti (pria, wanita, cover, gallery)
- [ ] Musik sudah diganti (opsional)
- [ ] Test di HP - semua fitur work
- [ ] Test audio autoplay
- [ ] Test lightbox gallery
- [ ] Test copy rekening
- [ ] Test RSVP form
- [ ] Generate link untuk 5-10 tamu test
- [ ] Share link test ke keluarga dekat
- [ ] Dapat feedback & perbaiki jika perlu
- [ ] **SIAP SHARE KE SEMUA TAMU!** 🎉

---

## 🎯 Next Steps

1. **Upload** → Ikuti STEP 1 di atas
2. **Deploy** → Ikuti STEP 3 di atas
3. **Test** → Buka di HP, cek semua fitur
4. **Edit** → Ganti data mempelai, foto, dll
5. **Share** → Generate link & kirim ke tamu

---

## 💡 Tips Pro

- **Compress images** sebelum upload (max 500KB per foto)
- **Test di berbagai browser** (Chrome, Safari, Firefox)
- **Backup project** (download ZIP dari GitHub)
- **Monitor analytics** (tambahkan Google Analytics jika mau)
- **Custom domain** (beli domain .com untuk URL cantik)

---

## 🎊 Selamat!

Project Anda sudah **production-ready**! 🚀

Tinggal upload, deploy, dan share ke tamu undangan.

**Ada pertanyaan?**  
Baca dokumentasi atau hubungi developer.

---

**Happy Wedding!** 💍❤️✨

*— Wedflix Team*
