# ✅ Test Checklist - Wedflix

## 🧪 Testing di Localhost

### 1. Start Server

```bash
python -m http.server 8000 --bind 0.0.0.0
```

### 2. Open Browser

**Desktop**:
```
http://localhost:8000
```

**Mobile (same WiFi)**:
```
http://192.168.1.10:8000
http://192.168.1.11:8000
```

---

## 📋 Checklist Features

### ✅ Cover & Welcome Modal

- [ ] Website terbuka
- [ ] Welcome modal muncul dengan background hitam
- [ ] Logo WEDFLIX tampil
- [ ] Foto mempelai (pria & wanita) tampil di cover
- [ ] Nama tamu tampil (dari URL parameter atau "Tamu Undangan")
- [ ] **Tombol "BUKA UNDANGAN PERNIKAHAN" bisa diklik**
- [ ] Klik tombol → Modal hilang dengan fade out
- [ ] Background music mulai play otomatis

**Troubleshooting tombol tidak bisa diklik**:
1. Buka Console (F12) → lihat error
2. Cek apakah ada JavaScript error
3. Pastikan `window.openInvitation` defined (ketik di console)
4. Hard refresh: `Ctrl + Shift + R`

---

### ✅ Hero Banner

- [ ] Background image `cover.webp` tampil
- [ ] Gradient overlay tampil
- [ ] Nama mempelai "ADITYA & MAYA" tampil
- [ ] Tombol "Jadwal Acara" & "RSVP Hadir" work
- [ ] Smooth scroll ke section yang dituju

---

### ✅ Countdown Timer

- [ ] Timer berjalan (detik berubah setiap 1 detik)
- [ ] Format: Hari, Jam, Menit, Detik
- [ ] Tombol "Simpan ke Kalender" work (buka Google Calendar)

---

### ✅ Section Mempelai

- [ ] Foto pria tampil dengan lazy load
- [ ] Foto wanita tampil dengan lazy load
- [ ] Nama dan gelar tampil
- [ ] Nama orang tua tampil
- [ ] Link Instagram work

---

### ✅ Jadwal Acara

- [ ] Card Akad Nikah tampil
- [ ] Card Resepsi tampil
- [ ] Waktu, tanggal, lokasi tampil
- [ ] Tombol "Petunjuk Google Maps" work (buka maps)

---

### ✅ Kisah Cinta Timeline

- [ ] 3 chapter card tampil
- [ ] Hover effect work

---

### ✅ Galeri Foto

- [ ] 10 foto tampil
- [ ] Filter button: Semua, Prewedding, Akad, Moments
- [ ] Klik filter → Foto ter-filter
- [ ] Counter update: "Semua (10)", "Prewedding (X)", dll
- [ ] **Lazy loading**: Foto load saat scroll (cek Network tab)
- [ ] Klik foto → Lightbox terbuka
- [ ] Lightbox navigation (prev/next) work
- [ ] Close lightbox work
- [ ] Counter di lightbox update: "1 / 10", "2 / 10", dll

---

### ✅ Background Music

- [ ] Icon volume di navbar
- [ ] Klik icon → Music play/pause
- [ ] Icon berubah: 🔇 (muted) ↔ 🔊 (playing)
- [ ] Music loop otomatis

**Troubleshooting music tidak play**:
1. Pastikan sudah klik "Buka Undangan" dulu
2. Browser policy: autoplay butuh user interaction
3. Coba klik icon volume manual
4. Test di Chrome (Safari kadang block autoplay)

---

### ✅ Angpao Digital

- [ ] 2 card bank tampil (BCA & Mandiri)
- [ ] Nomor rekening tampil
- [ ] Nama pemilik rekening tampil
- [ ] **Klik "Salin Nomor Rekening"**:
  - [ ] Toast notification muncul
  - [ ] Text "Rekening BCA disalin!" atau "Rekening Mandiri disalin!"
  - [ ] Toast hilang setelah 2.5 detik
  - [ ] Paste (Ctrl+V) → nomor rekening ter-copy

---

### ✅ RSVP & Ucapan (Firebase)

**Form RSVP**:
- [ ] Input nama work
- [ ] Dropdown status work (Hadir, Tidak Hadir, Ragu-ragu)
- [ ] **Field jumlah tamu**:
  - [ ] Input number tampil
  - [ ] Button +/- work
  - [ ] Min value: 1, Max value: 10
  - [ ] Default value: 1
  - [ ] **Auto-hide saat "Tidak Hadir"** dipilih
  - [ ] **Auto-show saat "Hadir" atau "Ragu-ragu"** dipilih
- [ ] Textarea pesan work
- [ ] **Klik "Kirim Konfirmasi"**:
  - [ ] Button disabled saat kirim
  - [ ] Spinner loading muncul
  - [ ] Toast "✅ Berhasil dikirim" muncul
  - [ ] Form ter-reset (kosong)
  - [ ] Guest count kembali ke 1
  - [ ] Ucapan baru muncul di guestbook
  - [ ] **Fade-in animation** saat ucapan muncul

**Guestbook**:
- [ ] Counter ucapan update (contoh: "5 Ucapan")
- [ ] Ucapan tampil dengan nama & status (badge)
- [ ] Badge warna: Hijau (Hadir), Merah (Tidak Hadir), Kuning (Ragu-ragu)
- [ ] **Jumlah tamu tampil** untuk status "Hadir" (contoh: "• 2 orang")
- [ ] Jumlah tamu TIDAK tampil untuk status "Tidak Hadir"
- [ ] Icon user group tampil di bawah nama
- [ ] Urutan: Newest first (terbaru di atas)
- [ ] Scroll work jika ucapan banyak

**Real-Time Sync**:
- [ ] Buka di 2 browser/tab berbeda
- [ ] Submit RSVP di tab 1
- [ ] **Ucapan langsung muncul di tab 2** (tanpa refresh!)

**Firebase Console**:
- [ ] Login ke Firebase Console
- [ ] Buka project: `zalsainvitation-wedflix`
- [ ] Realtime Database → Data
- [ ] Node `rsvp/` berisi data RSVP
- [ ] Export JSON work

---

### ✅ Footer

- [ ] Logo WEDFLIX tampil
- [ ] Text copyright tampil

---

### ✅ Mobile Bottom Navigation (Mobile Only)

- [ ] Navbar bottom muncul di mobile (<600px)
- [ ] 5 icon: Beranda, Mempelai, Jadwal, Galeri, RSVP
- [ ] Klik icon → Scroll smooth ke section

---

### ✅ Performance

**Network Tab (F12)**:
- [ ] Cover image: Load langsung (NO lazy load)
- [ ] Foto mempelai di cover: Load langsung (NO lazy load)
- [ ] Foto mempelai section: Lazy load ✅
- [ ] Galeri foto: Lazy load ✅
- [ ] Audio: Load setelah play

**Console (F12)**:
- [ ] Tidak ada error merah
- [ ] Warning (kuning) boleh diabaikan

**Load Time**:
- [ ] First load < 3 detik (3G)
- [ ] Images compressed (WebP)

---

### ✅ Responsive Design

**Desktop (>1024px)**:
- [ ] Layout 2 kolom (mempelai, event)
- [ ] Navbar horizontal di atas
- [ ] No bottom nav

**Tablet (600px - 1024px)**:
- [ ] Layout adapt
- [ ] Readable font size

**Mobile (<600px)**:
- [ ] Layout 1 kolom
- [ ] Bottom navigation muncul
- [ ] Touch-friendly button size
- [ ] Scroll smooth

---

## 🔥 Firebase Specific Tests

### Database Write

1. Submit RSVP dari website
2. Check Firebase Console → Realtime Database
3. Data harus muncul di node `rsvp/`
4. Timestamp harus ada

### Database Read

1. Add data manual di Firebase Console
2. Refresh website
3. Data harus muncul di guestbook

### Real-Time Listener

1. Buka website di Browser A
2. Buka Firebase Console di Browser B
3. Add data di Console
4. Data harus **langsung muncul** di Browser A (tanpa refresh)

### Offline Mode

1. Disconnect internet
2. Submit RSVP
3. Harus error/fallback
4. Connect internet lagi
5. Manual refresh → Data sync

---

## 🚨 Common Issues & Solutions

### Tombol "Buka Undangan" Tidak Bisa Diklik

**Penyebab**: JavaScript error atau module issue

**Solusi**:
```javascript
// 1. Buka Console (F12)
// 2. Cek error message
// 3. Test function:
window.openInvitation

// Jika "undefined" = error!
// Jika "function" = OK!

// 4. Hard refresh
Ctrl + Shift + R
```

### Gambar Tidak Muncul

**Localhost**:
- Pastikan folder `images/` ada
- Cek auto-detection: `console.log(isLocalhost)` harus `true`

**Production**:
- Tunggu 10 menit (jsDelivr cache)
- Test CDN URL langsung
- Pastikan repo public

### Firebase Error "Permission Denied"

**Solusi**:
```json
// Firebase Console → Realtime Database → Rules
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
// Publish rules
```

### Music Tidak Play

**Solusi**:
1. Klik "Buka Undangan" dulu (browser autoplay policy)
2. Klik icon volume di navbar
3. Test di Chrome (Safari strict)

### RSVP Tidak Tersimpan

**Penyebab**: Firebase offline atau rules

**Solusi**:
1. Check internet connection
2. Check Firebase Console → Database Rules
3. Check console for error
4. Data tetap tersimpan di localStorage (backup)

---

## ✅ Pre-Deploy Checklist

Sebelum upload ke production:

- [ ] Test semua fitur di localhost
- [ ] Test di mobile (real device)
- [ ] Test di berbagai browser (Chrome, Firefox, Safari)
- [ ] Update data mempelai (nama, tanggal, lokasi, rekening)
- [ ] Ganti foto (pria, wanita, cover, galeri)
- [ ] Ganti musik (optional)
- [ ] Test Firebase RSVP
- [ ] Export Firebase data (backup)
- [ ] No console error
- [ ] Compress images (<500KB each)

---

## 📊 Testing Tools

### Browser DevTools (F12)

- **Console**: Lihat error JavaScript
- **Network**: Lihat loading assets & lazy load
- **Application**: Lihat localStorage & cookies
- **Performance**: Analyze load time

### Online Tools

- **PageSpeed Insights**: https://pagespeed.web.dev
- **GTmetrix**: https://gtmetrix.com
- **WebP Converter**: https://cloudconvert.com/jpg-to-webp

---

## 🎯 Final Check

Sebelum share ke tamu:

1. ✅ All features work
2. ✅ No console errors
3. ✅ Fast load time
4. ✅ Responsive di mobile
5. ✅ Firebase RSVP work
6. ✅ Real-time sync work
7. ✅ Data mempelai benar
8. ✅ Tanggal & lokasi benar
9. ✅ Rekening bank benar
10. ✅ **Test dengan 5 orang real tamu dulu!**

---

**Testing Complete!** ✅

Semua fitur work = Ready to share! 🎉
