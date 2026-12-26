# 🔄 Auto-Detection System - Local vs CDN

## 🎯 Bagaimana Cara Kerjanya?

Project ini menggunakan **smart auto-detection** untuk menentukan kapan menggunakan file lokal vs jsDelivr CDN.

---

## 📋 Sistem Detection

### Code Implementation

```javascript
// Auto-detect localhost untuk development mode
const isLocalhost = window.location.hostname === 'localhost' || 
                   window.location.hostname === '127.0.0.1' || 
                   window.location.hostname.startsWith('192.168.');

function getImagePath(filename) {
    if (isLocalhost) {
        // Local development - gunakan file lokal
        return `images/${filename}`;
    }
    // Production - gunakan jsDelivr CDN
    return `https://cdn.jsdelivr.net/gh/${GITHUB_USER}/${GITHUB_REPO}@${GITHUB_BRANCH}/images/${filename}`;
}
```

---

## 🏠 Mode: Localhost (Development)

**Aktif saat membuka di**:
- `http://localhost:8000`
- `http://127.0.0.1:8000`
- `http://192.168.1.10:8000`
- Semua IP lokal `192.168.x.x`

**Behavior**:
- ✅ Load gambar dari folder `images/` lokal
- ✅ Load audio dari folder `audio/` lokal
- ✅ Tidak butuh internet untuk assets
- ✅ Perubahan gambar langsung terlihat

**Contoh Path**:
```
images/cover.webp
images/pria.webp
audio/Bruno Mars - Marry You.mp3
```

---

## 🌐 Mode: Production (CDN)

**Aktif saat membuka di**:
- `https://zalsainvitation.github.io/zalsainvitation-wedflix/`
- `https://your-site.netlify.app`
- `https://your-site.vercel.app`
- Semua domain publik

**Behavior**:
- ✅ Load gambar dari jsDelivr CDN
- ✅ Load audio dari jsDelivr CDN
- ✅ Super cepat (global CDN)
- ✅ Unlimited bandwidth gratis

**Contoh Path**:
```
https://cdn.jsdelivr.net/gh/ZalsaInvitation/zalsainvitation-wedflix@main/images/cover.webp
https://cdn.jsdelivr.net/gh/ZalsaInvitation/zalsainvitation-wedflix@main/images/pria.webp
https://cdn.jsdelivr.net/gh/ZalsaInvitation/zalsainvitation-wedflix@main/audio/Bruno%20Mars%20-%20Marry%20You.mp3
```

---

## ✅ Keuntungan Auto-Detection

### 1. **Zero Configuration**
- Tidak perlu edit code saat testing lokal
- Tidak perlu edit code saat deploy
- Tidak perlu switch manual

### 2. **Developer-Friendly**
- Test di localhost dengan file lokal (cepat)
- Ganti gambar langsung terlihat
- Tidak perlu push ke GitHub untuk test

### 3. **Production-Ready**
- Deploy langsung tanpa edit
- Otomatis pakai CDN saat online
- Performa optimal di production

### 4. **Flexible**
- Support berbagai hosting (GitHub Pages, Netlify, Vercel, dll)
- Support custom domain
- Support development di berbagai IP lokal

---

## 🧪 Testing

### Test Mode Detection

Buka browser console (F12) dan jalankan:

```javascript
console.log('Hostname:', window.location.hostname);
console.log('Is Localhost?', isLocalhost);
console.log('Image Path:', getImagePath('cover.webp'));
```

**Output di localhost**:
```
Hostname: localhost
Is Localhost? true
Image Path: images/cover.webp
```

**Output di production**:
```
Hostname: zalsainvitation.github.io
Is Localhost? false
Image Path: https://cdn.jsdelivr.net/gh/ZalsaInvitation/zalsainvitation-wedflix@main/images/cover.webp
```

---

## 🔧 Manual Override (Advanced)

Jika Anda ingin **force** mode tertentu, edit `index.html`:

### Force Local (Tidak Pernah Pakai CDN)

```javascript
const isLocalhost = true; // Always use local files
```

### Force CDN (Selalu Pakai CDN)

```javascript
const isLocalhost = false; // Always use CDN
```

### Custom Detection Logic

```javascript
// Custom: Gunakan CDN hanya di domain tertentu
const isLocalhost = !window.location.hostname.includes('yoursite.com');
```

---

## 🌍 Hostname Detection Examples

| URL | Hostname | isLocalhost | Mode |
|-----|----------|-------------|------|
| `http://localhost:8000` | `localhost` | `true` | Local |
| `http://127.0.0.1:8000` | `127.0.0.1` | `true` | Local |
| `http://192.168.1.10:8000` | `192.168.1.10` | `true` | Local |
| `http://192.168.0.100:8000` | `192.168.0.100` | `true` | Local |
| `https://zalsainvitation.github.io/...` | `zalsainvitation.github.io` | `false` | CDN |
| `https://wedflix.netlify.app` | `wedflix.netlify.app` | `false` | CDN |
| `https://wedflix.com` | `wedflix.com` | `false` | CDN |
| `file:///C:/Users/.../index.html` | (empty) | `false` | CDN |

---

## 🚨 Troubleshooting

### Gambar tidak muncul di localhost

**Penyebab**: Detection salah atau file tidak ada

**Solusi**:
1. Cek console browser (F12) untuk error
2. Verify folder `images/` dan `audio/` ada
3. Cek spelling filename (case-sensitive!)
4. Test dengan:
   ```javascript
   console.log(getImagePath('cover.webp'));
   ```

### Gambar tidak muncul di production

**Penyebab**: jsDelivr belum cache atau GitHub repo private

**Solusi**:
1. Pastikan repository **Public**
2. Tunggu 10 menit untuk jsDelivr cache
3. Test CDN URL langsung di browser:
   ```
   https://cdn.jsdelivr.net/gh/ZalsaInvitation/zalsainvitation-wedflix@main/images/cover.webp
   ```
4. Jika 404, cek nama file & folder di GitHub

### Mode detection salah

**Penyebab**: Hostname tidak ter-detect dengan benar

**Solusi**:
```javascript
// Debug di console
console.log('Current hostname:', window.location.hostname);
console.log('Is localhost?', isLocalhost);
```

Jika output salah, tambahkan hostname Anda di detection logic.

---

## 📊 Performance Comparison

| Mode | First Load | Cache Hit | Bandwidth Cost |
|------|-----------|-----------|----------------|
| **Local** | ~2-5 MB | Instant | Your hosting |
| **CDN** | ~500 KB | Instant | Free (jsDelivr) |

**Why CDN is faster?**:
- ✅ jsDelivr auto-compress images
- ✅ Global edge servers (latency rendah)
- ✅ Browser cache headers optimized
- ✅ Parallel downloads (tidak terbatas)

---

## 🎯 Best Practices

### Development Workflow

1. **Local Testing**:
   ```bash
   python -m http.server 8000
   # Test di http://localhost:8000
   ```

2. **Edit & Refresh**:
   - Edit `index.html` atau ganti gambar
   - Refresh browser (Ctrl+R)
   - Changes langsung terlihat

3. **Push to GitHub**:
   ```bash
   git add .
   git commit -m "Update content"
   git push
   ```

4. **Wait CDN Cache** (5-10 menit)

5. **Deploy Verification**:
   - Buka deployed URL
   - Cek Network tab (F12) → Should load from jsDelivr
   - Test di mobile

---

## 💡 Tips

- 🔍 Always check console for errors
- 🧪 Test di localhost sebelum push
- ⏱️ Wait 10 menit setelah push (CDN cache)
- 🔄 Hard refresh di browser (`Ctrl+Shift+R`)
- 📱 Test di mobile setelah deploy

---

## ✅ Verification Checklist

### Localhost Mode
- [ ] Server running (`python -m http.server 8000`)
- [ ] URL: `http://localhost:8000`
- [ ] Console: `isLocalhost = true`
- [ ] Images load from `images/` folder
- [ ] Audio loads from `audio/` folder
- [ ] No 404 errors in Network tab

### Production Mode
- [ ] Uploaded to GitHub (public repo)
- [ ] Deployed (GitHub Pages/Netlify/Vercel)
- [ ] Console: `isLocalhost = false`
- [ ] Images load from `cdn.jsdelivr.net`
- [ ] Audio loads from `cdn.jsdelivr.net`
- [ ] No CORS errors
- [ ] Fast load time (< 2 seconds)

---

**Auto-detection system aktif!** 🎉

Tidak perlu khawatir tentang mode switching lagi.
