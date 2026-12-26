# Wedflix - Undangan Pernikahan Digital

Undangan pernikahan digital dengan tema Netflix yang modern dan responsif.

## 🚀 Fitur

- ✅ Desain tema Netflix yang menarik
- ✅ Fully responsive (Mobile & Desktop)
- ✅ Background music otomatis
- ✅ Galeri foto dengan lightbox
- ✅ Countdown timer
- ✅ **Form RSVP & Ucapan dengan Firebase (Real-time!)** 🔥
- ✅ **Guestbook real-time (auto-sync)** 🔥
- ✅ Angpao digital
- ✅ Lazy loading untuk performa optimal
- ✅ Share via WhatsApp

## 📁 Struktur Folder

```
wedflix/
├── index.html          # File utama
├── audio/              # Folder musik background
│   └── Bruno Mars - Marry You.mp3
├── images/             # Folder semua gambar
│   ├── cover.webp      # Background hero banner
│   ├── pria.webp       # Foto mempelai pria
│   ├── wanita.webp     # Foto mempelai wanita
│   ├── 2.webp          # Foto galeri
│   ├── 3.webp
│   ├── 4.webp
│   ├── 5.webp
│   ├── 7.webp
│   ├── 8.webp
│   └── countdown.webp
└── README.md           # Dokumentasi ini
```

## 🌐 Cara Setup dengan jsDelivr CDN

Project ini sudah dikonfigurasi untuk **auto-detect** mode:

### Auto-Detection System

```javascript
// Otomatis detect localhost
const isLocalhost = window.location.hostname === 'localhost' || 
                   window.location.hostname === '127.0.0.1' || 
                   window.location.hostname.startsWith('192.168.');
```

**Cara Kerja**:
- 🏠 **Di localhost** (`localhost`, `127.0.0.1`, `192.168.x.x`) → Gunakan file lokal
- 🌐 **Di production** (GitHub Pages, Netlify, Vercel, dll) → Gunakan jsDelivr CDN

**Keuntungan**:
- ✅ Tidak perlu edit code saat testing lokal
- ✅ Tidak perlu edit code saat deploy
- ✅ Otomatis switch ke CDN saat online
- ✅ Performa optimal di production

### 1. Upload ke GitHub

1. Buat repository baru di GitHub (bisa public atau private)
2. Upload seluruh folder `wedflix` ke repository tersebut
3. Pastikan struktur folder tetap sama

### 2. Aktifkan jsDelivr

Edit file `index.html`, cari bagian konfigurasi di baris 17-23:

```javascript
// CONFIGURATION: jsDelivr CDN Setup
// Uncomment dan isi dengan GitHub username dan repo Anda
const GITHUB_USER = 'username-anda';        // ← Ganti dengan username GitHub Anda
const GITHUB_REPO = 'nama-repo-anda';       // ← Ganti dengan nama repository
const GITHUB_BRANCH = 'main';               // atau 'master'
```

**Uncomment** (hapus tanda `//`) pada 3 baris di atas dan isi dengan data GitHub Anda.

### 3. Update Helper Functions

Di helper functions (baris 26 dan 32), uncomment baris return jsDelivr dan comment baris return local:

```javascript
function getImagePath(filename) {
    // Uncomment baris ini:
    return `https://cdn.jsdelivr.net/gh/${GITHUB_USER}/${GITHUB_REPO}@${GITHUB_BRANCH}/images/${filename}`;
    
    // Comment baris ini:
    // return `images/${filename}`;
}

function getAudioPath(filename) {
    // Uncomment baris ini:
    return `https://cdn.jsdelivr.net/gh/${GITHUB_USER}/${GITHUB_REPO}@${GITHUB_BRANCH}/audio/${filename}`;
    
    // Comment baris ini:
    // return `audio/${filename}`;
}
```

### 4. Contoh Lengkap

Jika username GitHub Anda `johndoe` dan repository `wedding-invitation`:

```javascript
const GITHUB_USER = 'johndoe';
const GITHUB_REPO = 'wedding-invitation';
const GITHUB_BRANCH = 'main';

function getImagePath(filename) {
    return `https://cdn.jsdelivr.net/gh/johndoe/wedding-invitation@main/images/${filename}`;
}

function getAudioPath(filename) {
    return `https://cdn.jsdelivr.net/gh/johndoe/wedding-invitation@main/audio/${filename}`;
}
```

### 5. Push & Deploy

1. Commit dan push perubahan ke GitHub
2. Tunggu 5-10 menit agar jsDelivr cache update
3. File Anda sudah bisa diakses via CDN!

## 🎨 Customisasi

### Mengganti Foto

1. **Foto Mempelai**: Ganti `images/pria.webp` dan `images/wanita.webp`
2. **Cover Hero**: Ganti `images/cover.webp`
3. **Galeri**: Ganti file 2.webp, 3.webp, dst atau tambahkan foto baru

### Mengganti Musik

1. Ganti file `audio/Bruno Mars - Marry You.mp3` dengan lagu pilihan Anda
2. Update nama file di `index.html` jika berbeda:
   ```javascript
   bgmSource.src = getAudioPath('nama-lagu-anda.mp3');
   ```

### Edit Data Mempelai

Cari dan edit bagian berikut di `index.html`:
- Nama mempelai (search: `ADITYA PRATAMA` dan `MAYA KARTIKA`)
- Nama orang tua
- Instagram handle
- Tanggal acara (search: `12 DESEMBER 2026`)
- Lokasi acara
- Link Google Maps

## 📱 Testing Lokal

Jalankan local server:

```bash
# Gunakan Python
python -m http.server 8000 --bind 0.0.0.0

# Atau gunakan Live Server di VS Code
```

Akses dari HP di jaringan yang sama:
```
http://192.168.1.10:8000
```

## 🎯 Lazy Loading

Gambar yang menggunakan **lazy loading** (load saat terlihat):
- ✅ Foto mempelai di section cast
- ✅ Semua foto di galeri
- ✅ Foto di lightbox

Gambar yang **tidak** lazy load (load langsung):
- ❌ Cover hero banner (`cover.webp`)
- ❌ Foto mempelai di cover awal (`pria.webp`, `wanita.webp`)

## 🔗 URL Parameter

Personalisasi nama tamu dengan URL parameter:

```
index.html?to=Bapak Joko
index.html?nama=Ibu Siti
index.html?u=Keluarga Ahmad
```

## 📞 Support

Jika ada pertanyaan atau butuh bantuan, silakan hubungi developer.

## 📝 License

© 2026 Wedflix Digital Wedding Invitation

---

**Selamat menikah! 💍❤️**
