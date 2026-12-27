# 🎬 WEDFLIX - FormKit Link Generator

## 📋 Overview

**FormKit** adalah tool management untuk generate link undangan personal dan tracking RSVP tamu. Desain mengikuti tema Wedflix (Netflix style) yang sama dengan undangan utama.

---

## ✨ Fitur Utama

### 1️⃣ **Link Generator**
- Generate link personal untuk setiap tamu
- Modal popup sukses setelah generate
- Auto-save links ke localStorage
- Copy link dengan 1 klik
- Share langsung via WhatsApp

### 2️⃣ **Daftar Link Undangan**
- List semua link yang sudah dibuat
- Counter jumlah link
- Delete individual link
- Clear all links
- Persistent data (tersimpan di localStorage)

### 3️⃣ **RSVP Tracking (Real-time)**
- Monitor konfirmasi kehadiran tamu
- Stats counter: Hadir, Belum Pasti, Tidak Hadir
- Detail RSVP: nama, status, jumlah tamu, pesan
- Real-time update dari Firebase
- Badge status berwarna

---

## 🚀 Cara Menggunakan

### **Akses FormKit:**

#### Localhost:
```
http://localhost:8000/formkit.html
```

#### Production (setelah deploy):
```
https://yoursite.web.app/formkit.html
```

---

## 📝 Step-by-Step Guide

### **A. Generate Link Single**

1. **Buka FormKit** di browser
2. **Set Base URL** (auto-detect saat production):
   ```
   https://yoursite.web.app/index.html
   ```
3. **Input Nama Tamu**:
   ```
   Bapak Ahmad & Keluarga
   ```
4. **Klik "Generate Link Undangan"**
5. **Modal popup muncul** dengan:
   - ✅ Nama tamu
   - ✅ Link undangan
   - ✅ Tombol Share WhatsApp
   - ✅ Tombol Copy Link
   - ✅ Tombol Tutup

**Hasil Link:**
```
https://yoursite.web.app/index.html?to=Bapak%20Ahmad%20%26%20Keluarga
```

---

### **B. Daftar Link Undangan**

**Fitur:**
- 📋 List semua link yang sudah dibuat
- 📊 Counter total link
- 📋 Copy individual link
- 🗑️ Delete individual link
- 🗑️ Hapus semua link

**Data disimpan di localStorage** - Tidak hilang saat refresh!

---

### **C. RSVP Tracking**

**Stats Dashboard:**
- 🟢 **Hadir** - Total tamu yang konfirmasi hadir
- 🟡 **Belum Pasti** - Total tamu yang ragu-ragu
- 🔴 **Tidak Hadir** - Total tamu yang tidak bisa hadir

**Detail RSVP:**
- Nama tamu
- Status kehadiran (badge berwarna)
- Jumlah orang yang hadir
- Pesan/ucapan dari tamu
- Tanggal submit

**Data real-time dari Firebase!** Otomatis update saat ada tamu baru submit RSVP.

---

## 🎨 Desain Features

### **Netflix/Wedflix Theme:**
- ✅ Dark mode dengan Netflix color palette
- ✅ Font Bebas Neue untuk heading
- ✅ Font Plus Jakarta Sans untuk body
- ✅ Red accent color (#E50914)
- ✅ Smooth animations & transitions
- ✅ Modal popup dengan backdrop blur
- ✅ Responsive mobile & desktop

### **Components:**
- **Modal Success** - Popup after generate link
- **Hero Section** - Wedding info banner
- **Form Card** - Generator form
- **Links Sidebar** - Sticky list panel
- **RSVP Section** - Stats & detail tracking
- **Footer** - Credits

---

## 📱 Template WhatsApp

Saat klik "Bagikan via WhatsApp", otomatis membuka WhatsApp dengan template:

```
Assalamu'alaikum Wr. Wb.

Kepada Yth.
*Bapak Ahmad & Keluarga*

Tanpa mengurangi rasa hormat, kami mengundang Bapak/Ibu/Saudara/i 
untuk menghadiri acara pernikahan kami:

*Adit & Maya*
📅 Sabtu, 12 Desember 2026
📍 Grand Ballroom Hotel Mulia Jakarta

Undangan digital:
https://yoursite.web.app/index.html?to=...

Merupakan suatu kehormatan bagi kami apabila Bapak/Ibu/Saudara/i 
berkenan hadir dan memberikan doa restu.

Terima kasih 🙏
Wassalamu'alaikum Wr. Wb.
```

---

## 🔧 Customization

### **1. Ganti Nama Mempelai**

Edit di file `formkit.html`:

```javascript
// Line ~180
<h2 class="text-3xl font-bebas tracking-wide text-white">Adit & Maya</h2>
<p class="text-sm text-gray-400">Sabtu, 12 Desember 2026</p>
```

Dan di template WhatsApp (line ~460):

```javascript
*Adit & Maya*
📅 Sabtu, 12 Desember 2026
📍 Grand Ballroom Hotel Mulia Jakarta
```

### **2. Edit Template WhatsApp**

Cari bagian `shareWhatsApp()` function dan edit pesan sesuai kebutuhan.

### **3. Ganti Base URL Default**

```javascript
// Line ~195
value="https://yoursite.web.app/index.html"
```

---

## 💾 Data Storage

### **Link List (localStorage)**
- Disimpan di browser localStorage
- Key: `weddflix_links`
- Format: JSON array
- Persistent (tidak hilang saat refresh)

### **RSVP Data (Firebase Realtime Database)**
- Path: `/rsvp`
- Real-time sync
- Auto-update saat ada data baru

---

## 🎯 Workflow Penggunaan

### **Skenario 1: Kirim Undangan via WhatsApp**

1. Buka FormKit
2. Input nama tamu
3. Generate link
4. Klik "Bagikan via WhatsApp"
5. Pilih kontak tamu
6. Kirim pesan

### **Skenario 2: Bulk Generate untuk Excel**

1. Buka FormKit
2. Generate link untuk setiap tamu
3. Copy link dari "Daftar Link Undangan"
4. Paste ke Excel/Google Sheets
5. Gunakan untuk mail merge atau tracking

### **Skenario 3: Monitor RSVP**

1. Buka FormKit
2. Scroll ke section "Data RSVP Tamu"
3. Lihat stats dashboard
4. Scroll list untuk detail setiap RSVP
5. Data auto-update real-time!

---

## 🚀 Deploy ke Firebase

FormKit akan otomatis ter-deploy bersama index.html:

```bash
firebase deploy --only hosting
```

Setelah deploy, akses di:
```
https://yoursite.web.app/formkit.html
```

---

## 📊 Tips & Tricks

### **1. Naming Convention**
```
✅ BAIK:
- Bapak Ahmad & Keluarga
- Ibu Dr. Siti Rahmah
- Drs. Bambang Setiawan
- Ir. Hendra (Team IT)

❌ HINDARI:
- ahmad (terlalu informal)
- Pak Ahmad Pak Budi (tidak jelas)
```

### **2. Tracking di Excel**

| No | Nama Tamu | Link | Status Kirim | RSVP Status | Jumlah Tamu |
|----|-----------|------|--------------|-------------|-------------|
| 1 | Bapak Ahmad | link... | ✅ Terkirim | Hadir | 2 orang |
| 2 | Ibu Siti | link... | ⏳ Pending | - | - |

### **3. Share Link FormKit**

Jika punya tim yang bantu kirim undangan:
- Share link FormKit: `https://yoursite.web.app/formkit.html`
- Mereka bisa generate link sendiri
- Pastikan base URL sudah benar

### **4. Backup Data**

Links tersimpan di localStorage browser. Untuk backup:

```javascript
// Buka Console di browser
// Copy data
localStorage.getItem('weddflix_links')

// Paste ke text file untuk backup
```

---

## 🆘 Troubleshooting

### **Link tidak muncul di sidebar?**
✅ Cek localStorage browser tidak di-block
✅ Coba clear cache & refresh

### **RSVP tidak muncul?**
✅ Cek koneksi internet
✅ Pastikan Firebase config benar
✅ Cek Firebase Realtime Database rules (read: true)

### **Modal tidak muncul?**
✅ Cek console untuk error JavaScript
✅ Pastikan nama tamu tidak kosong
✅ Refresh halaman

### **WhatsApp button tidak berfungsi?**
✅ Pastikan browser support window.open()
✅ Check popup blocker tidak aktif
✅ Coba di mobile browser

---

## 🔐 Security Tips

### **Protect FormKit URL**

Karena FormKit adalah admin tool, pertimbangkan:

1. **Jangan share URL FormKit ke publik**
2. **Gunakan authentication** (optional):
   - Firebase Auth
   - Custom password
3. **Deploy di subdomain terpisah** (optional):
   - admin.yoursite.com

### **Firebase Rules**

Pastikan Firebase rules aman:

```json
{
  "rules": {
    "rsvp": {
      ".read": true,
      ".write": true
    }
  }
}
```

---

## 📞 Support

Jika ada pertanyaan:
1. Cek dokumentasi ini
2. Cek kode di `formkit.html`
3. Test di localhost sebelum production

---

## 🎉 Features Summary

| Feature | Status | Description |
|---------|--------|-------------|
| Link Generator | ✅ | Generate personal invitation links |
| Modal Popup | ✅ | Success modal with actions |
| Links List | ✅ | Sidebar with generated links |
| Copy Link | ✅ | One-click copy to clipboard |
| WhatsApp Share | ✅ | Direct share with template |
| RSVP Tracking | ✅ | Real-time Firebase sync |
| Stats Dashboard | ✅ | Hadir/Ragu/Tidak counter |
| localStorage | ✅ | Persistent link storage |
| Auto-detect URL | ✅ | Production URL detection |
| Responsive Design | ✅ | Mobile & desktop friendly |
| Netflix Theme | ✅ | Wedflix style design |

---

## 🎨 Screenshots

### Desktop View:
- Hero section dengan wedding info
- Form generator di kiri
- Links sidebar di kanan (sticky)
- RSVP tracking section di bawah

### Mobile View:
- Responsive stacking
- Touch-friendly buttons
- Sticky sidebar tetap accessible

---

**Made with ❤️ for Wedflix Wedding Invitation**

🎬 **FormKit - Making wedding invitation management easier!**
