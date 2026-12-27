# 📝 FORMKIT - Link Generator Guide

## 🎯 Apa itu FormKit?

**FormKit** adalah halaman generator link undangan personal yang memudahkan Anda untuk membuat link unik untuk setiap tamu undangan. Setiap link akan otomatis menampilkan nama tamu di halaman undangan utama.

---

## 🚀 Cara Menggunakan

### **1. Akses FormKit**

Buka file `formkit.html` di browser:
- **Local**: `http://localhost:8000/formkit.html`
- **Production**: `https://yoursite.web.app/formkit.html`

### **2. Set Base URL**

Masukkan URL undangan utama Anda di field "Base URL":
```
https://yoursite.web.app/index.html
```

> 💡 **Tips**: FormKit akan auto-detect URL jika sudah di-deploy!

### **3. Generate Link Single**

#### Input:
- **Nama Tamu**: `Bapak Ahmad & Keluarga`

#### Output:
```
https://yoursite.web.app/index.html?to=Bapak%20Ahmad%20%26%20Keluarga
```

#### Fitur:
- ✅ Copy link langsung
- ✅ Template WhatsApp otomatis
- ✅ Kirim via WhatsApp dengan 1 klik

---

### **4. Generate Bulk Links**

Untuk generate banyak link sekaligus:

#### Input (satu nama per baris):
```
Bapak Ahmad & Keluarga
Ibu Siti & Keluarga
Drs. Bambang Setiawan
Dr. Maya Kartika
Ir. Hendra Wijaya & Keluarga
```

#### Output:
- Generate 5 link sekaligus
- Setiap link memiliki tombol copy individual
- Bisa copy semua link sekaligus

---

## 📱 Template WhatsApp

FormKit secara otomatis membuat template pesan WhatsApp:

```
Assalamu'alaikum Wr. Wb.

Kepada Yth.
*Bapak Ahmad & Keluarga*

Tanpa mengurangi rasa hormat, kami mengundang Bapak/Ibu/Saudara/i 
untuk menghadiri acara pernikahan kami:

*Aditya & Maya*
📅 Sabtu, 12 Desember 2026
📍 Grand Ballroom Hotel Mulia Jakarta

Undangan digital:
https://yoursite.web.app/index.html?to=Bapak%20Ahmad%20%26%20Keluarga

Merupakan suatu kehormatan bagi kami apabila Bapak/Ibu/Saudara/i 
berkenan hadir dan memberikan doa restu.

Terima kasih 🙏
Wassalamu'alaikum Wr. Wb.
```

---

## 🎨 Fitur-Fitur

### ✨ **Single Link Generator**
- Generate link personal untuk 1 tamu
- Preview nama tamu
- Copy link dengan 1 klik
- Template WhatsApp siap kirim
- Tombol "Kirim via WhatsApp" langsung

### 📋 **Bulk Link Generator**
- Generate banyak link sekaligus
- Support paste dari Excel/Google Sheets
- Copy individual atau copy semua
- Counter jumlah link yang di-generate

### 🎯 **Auto-Detection**
- Otomatis detect base URL saat production
- Responsive untuk mobile & desktop
- Toast notification untuk setiap aksi

---

## 💡 Tips Penggunaan

### **1. Naming Convention**
Gunakan format yang konsisten:
```
✅ BAIK:
- Bapak Ahmad & Keluarga
- Ibu Dr. Siti Rahmah
- Drs. Bambang Setiawan & Keluarga
- Ir. Hendra (Team IT)

❌ HINDARI:
- ahmad (terlalu informal)
- Pak Ahmad Pak Budi (tidak jelas)
```

### **2. Tracking Links**
Simpan hasil generate ke Excel/Google Sheets:

| No | Nama Tamu | Link | Status Kirim | Tanggal Kirim |
|----|-----------|------|--------------|---------------|
| 1 | Bapak Ahmad | link... | ✅ Terkirim | 10 Nov 2026 |
| 2 | Ibu Siti | link... | ⏳ Pending | - |

### **3. Bulk dari Excel**
Cara import nama dari Excel/Google Sheets:
1. Buat kolom "Nama Tamu" di Excel
2. Copy seluruh kolom (Ctrl+C)
3. Paste ke Bulk Generator (Ctrl+V)
4. Klik "Generate Bulk Links"

### **4. WhatsApp Business**
Jika punya WhatsApp Business:
- Edit template sesuai brand voice
- Tambahkan emoticon yang sesuai
- Gunakan fitur "Kirim via WhatsApp"

---

## 🔧 Customization

### **Edit Template WhatsApp**

Buka `formkit.html` dan cari bagian ini (line ~240):

```javascript
const whatsappMsg = `Assalamu'alaikum Wr. Wb.

Kepada Yth.
*${guestName}*

[EDIT PESAN ANDA DI SINI]

${generatedLink}

Terima kasih 🙏`;
```

### **Ganti Nama Mempelai**

Cari bagian ini dan ganti sesuai nama Anda:

```javascript
*Aditya & Maya*
📅 Sabtu, 12 Desember 2026
📍 Grand Ballroom Hotel Mulia Jakarta
```

### **Change Base URL Default**

```javascript
const DEFAULT_BASE_URL = 'https://yoursite.web.app/index.html';
```

---

## 📊 Query Parameters

FormKit menggunakan query parameter `?to=` untuk passing nama tamu:

### Format:
```
?to=Nama+Tamu
```

### Contoh:
```
?to=Bapak%20Ahmad%20%26%20Keluarga
```

### Multiple Parameters (opsional):
```
?to=Bapak Ahmad&table=5&session=siang
```

---

## 🚀 Deploy FormKit

### **1. Upload ke Firebase Hosting**
```bash
firebase deploy --only hosting
```

File `formkit.html` akan otomatis ter-upload bersama `index.html`

### **2. Akses URL**
```
https://yoursite.web.app/formkit.html
```

### **3. Share Link FormKit**
Jika ada tim yang bantu kirim undangan:
- Share link FormKit ke tim
- Mereka bisa generate link sendiri
- Pastikan base URL sudah diset dengan benar

---

## ⚙️ Advanced Usage

### **A. Password Protection**

Tambahkan password di FormKit agar hanya orang tertentu yang bisa akses:

```javascript
// Di awal script
const ADMIN_PASSWORD = 'password123';

window.addEventListener('DOMContentLoaded', () => {
    const password = prompt('Masukkan password admin:');
    if (password !== ADMIN_PASSWORD) {
        alert('Password salah!');
        window.location.href = 'index.html';
    }
});
```

### **B. Analytics Tracking**

Track siapa yang buka link:

```javascript
// Di index.html
const urlParams = new URLSearchParams(window.location.search);
const guestName = urlParams.get('to');

if (guestName) {
    // Log ke Firebase Analytics
    firebase.analytics().logEvent('invitation_opened', {
        guest_name: guestName,
        timestamp: new Date().toISOString()
    });
}
```

### **C. QR Code Generator**

Generate QR Code untuk setiap link:

1. Install library QR Code:
```html
<script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>
```

2. Tambahkan fungsi:
```javascript
function generateQR(link) {
    const qrContainer = document.getElementById('qr-container');
    qrContainer.innerHTML = '';
    new QRCode(qrContainer, {
        text: link,
        width: 200,
        height: 200
    });
}
```

---

## 🆘 Troubleshooting

### **Link tidak menampilkan nama tamu?**
✅ Pastikan parameter `?to=` ada di URL
✅ Cek di `index.html` apakah ada script untuk read query parameter

### **WhatsApp button tidak berfungsi?**
✅ Pastikan browser support `window.open()`
✅ Check popup blocker tidak aktif

### **Bulk generate error?**
✅ Pastikan format nama benar (satu per baris)
✅ Hapus baris kosong di tengah list

### **Copy link tidak bekerja?**
✅ Browser harus support `navigator.clipboard`
✅ Harus akses via HTTPS (kecuali localhost)

---

## 📞 Support

Jika ada pertanyaan atau masalah:
1. Cek dokumentasi ini
2. Cek kode di `formkit.html`
3. Test di localhost dulu sebelum production

---

## 🎉 Selamat Menggunakan!

FormKit akan sangat membantu Anda dalam mengelola undangan digital. Happy wedding! 💍✨

---

**Made with ❤️ for Wedflix Wedding Invitation**
