# 🔥 Firebase Integration - RSVP & Guestbook

## 🎯 Apa itu Firebase?

Firebase Realtime Database adalah database cloud gratis dari Google untuk menyimpan data secara real-time. Semua tamu yang mengirim RSVP & ucapan akan tersimpan di cloud dan bisa dilihat langsung oleh tamu lain.

---

## ✅ Firebase Sudah Dikonfigurasi!

Project ini sudah terintegrasi dengan Firebase:

```javascript
const firebaseConfig = {
    apiKey: "AIzaSyA4RDTcFN0XvMCobupM15NVXIAjEZ5wnzk",
    authDomain: "zalsainvitation-wedflix.firebaseapp.com",
    databaseURL: "https://zalsainvitation-wedflix-default-rtdb.asia-southeast1.firebasedatabase.app",
    projectId: "zalsainvitation-wedflix",
    storageBucket: "zalsainvitation-wedflix.firebasestorage.app",
    messagingSenderId: "146322783663",
    appId: "1:146322783663:web:bf9f156902389a5ffdc35a"
};
```

**Status**: ✅ Ready to use!

---

## 🚀 Fitur Firebase

### 1. **Real-Time Sync**
- Ucapan baru langsung muncul tanpa refresh
- Semua tamu melihat data yang sama
- Auto-update saat ada tamu baru submit

### 2. **Persistent Storage**
- Data tersimpan permanen di cloud
- Tidak hilang meski browser ditutup
- Bisa diakses dari device apapun

### 3. **Fallback ke LocalStorage**
- Jika Firebase error, otomatis pakai localStorage
- Offline-first approach
- Garanteed data tidak hilang

### 4. **Security**
- XSS protection (HTML escape)
- Input validation
- Rate limiting (Firebase rules)

---

## 📊 Database Structure

```
zalsainvitation-wedflix/
└── rsvp/
    ├── -Nxxx1234abc
    │   ├── name: "Budi Santoso"
    │   ├── status: "Hadir"
    │   ├── guestCount: 2
    │   ├── msg: "Selamat..."
    │   └── timestamp: 1234567890
    ├── -Nxxx1234def
    │   ├── name: "Siti Sarah"
    │   ├── status: "Tidak Hadir"
    │   ├── guestCount: 0
    │   ├── msg: "Maaf tidak bisa..."
    │   └── timestamp: 1234567891
    └── ...
```

**Fields**:
- `name`: Nama tamu (string)
- `status`: "Hadir" | "Tidak Hadir" | "Ragu-ragu"
- `guestCount`: Jumlah tamu yang hadir (0-10, integer)
- `msg`: Pesan ucapan (string)
- `timestamp`: Unix timestamp (number)

---

## 🔧 Firebase Console Access

### Login ke Firebase Console

1. Buka: [console.firebase.google.com](https://console.firebase.google.com)
2. Login dengan akun yang dipakai saat setup
3. Pilih project: **zalsainvitation-wedflix**

### Melihat Data RSVP

1. Di Firebase Console, klik **Realtime Database**
2. Lihat struktur data di **Data** tab
3. Semua RSVP akan muncul di node `rsvp/`

### Export Data RSVP

1. Realtime Database → Data
2. Klik icon **⋮** (3 dots) di node `rsvp`
3. Pilih **Export JSON**
4. Download file untuk backup

---

## 📱 Testing

### Test RSVP Form

1. Buka website (localhost atau deployed)
2. Scroll ke section RSVP
3. Isi form:
   - Nama: "Test User"
   - Status: "Hadir"
   - Pesan: "Testing Firebase integration"
4. Klik **Kirim**
5. Data akan muncul langsung di guestbook

### Verify di Firebase Console

1. Buka Firebase Console
2. Realtime Database → Data
3. Lihat data baru di node `rsvp/`

### Test Real-Time Sync

1. Buka website di 2 browser/tab berbeda
2. Submit RSVP di tab 1
3. Data langsung muncul di tab 2 (tanpa refresh!)

---

## 🔐 Firebase Security Rules

Saat ini database menggunakan **test mode** (read/write public). Untuk production, sebaiknya update rules:

### Recommended Rules

```json
{
  "rules": {
    "rsvp": {
      ".read": true,
      ".write": true,
      "$rsvpId": {
        ".validate": "newData.hasChildren(['name', 'status', 'guestCount', 'msg', 'timestamp'])",
        "name": {
          ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 100"
        },
        "status": {
          ".validate": "newData.isString() && (newData.val() == 'Hadir' || newData.val() == 'Tidak Hadir' || newData.val() == 'Ragu-ragu')"
        },
        "guestCount": {
          ".validate": "newData.isNumber() && newData.val() >= 0 && newData.val() <= 10"
        },
        "msg": {
          ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 500"
        },
        "timestamp": {
          ".validate": "newData.isNumber()"
        }
      }
    }
  }
}
```

### Apply Security Rules

1. Firebase Console → Realtime Database
2. Tab **Rules**
3. Paste rules di atas
4. **Publish**

---

## 💾 Backup & Export Data

### Manual Backup

**Via Console**:
1. Firebase Console → Realtime Database
2. Klik icon ⋮ di node `rsvp`
3. Export JSON
4. Save file

**Via URL** (auto-backup):
```
https://zalsainvitation-wedflix-default-rtdb.asia-southeast1.firebasedatabase.app/rsvp.json
```
Buka URL ini di browser untuk download data dalam format JSON.

### Automated Backup (Advanced)

Gunakan Firebase Admin SDK atau Cloud Functions untuk backup otomatis ke Cloud Storage.

---

## 📈 Analytics & Monitoring

### View Usage Statistics

1. Firebase Console → Realtime Database
2. Tab **Usage**
3. Lihat:
   - Connections
   - Storage used
   - Bandwidth
   - Operations

### Monitor Real-Time

1. Firebase Console → Realtime Database
2. Tab **Data**
3. Lihat real-time update saat ada RSVP baru

---

## 🛠️ Troubleshooting

### RSVP tidak tersimpan

**Penyebab**: Firebase rules terlalu ketat atau koneksi internet

**Solusi**:
1. Cek console browser (F12) untuk error
2. Verify Firebase rules di Console
3. Cek koneksi internet
4. Data akan tersimpan di localStorage sebagai fallback

### Data tidak muncul

**Penyebab**: Database kosong atau permission denied

**Solusi**:
1. Cek Firebase Console → Data
2. Verify security rules
3. Cek console untuk error message

### Real-time sync tidak jalan

**Penyebab**: Listener tidak ter-setup atau browser blocking

**Solusi**:
1. Hard refresh browser (Ctrl+Shift+R)
2. Clear cache
3. Cek console untuk WebSocket errors
4. Test di browser lain (Chrome recommended)

### "Permission denied" error

**Penyebab**: Security rules terlalu strict

**Solusi**:
1. Firebase Console → Realtime Database → Rules
2. Temporarily set to test mode:
   ```json
   {
     "rules": {
       ".read": true,
       ".write": true
     }
   }
   ```
3. Publish rules
4. Test lagi

---

## 🎨 Customization

### Limit Jumlah Ucapan Ditampilkan

Edit `index.html` line ~810:

```javascript
// Show last 50 messages
const rsvpQuery = query(rsvpRef, orderByChild('timestamp'), limitToLast(50));
```

Ganti `50` dengan jumlah yang Anda inginkan.

### Moderasi Ucapan (Manual)

1. Buka Firebase Console
2. Realtime Database → Data
3. Hapus ucapan yang tidak sesuai secara manual

### Auto-Moderate (Advanced)

Gunakan Firebase Cloud Functions untuk filter kata kasar atau spam otomatis.

---

## 💰 Pricing & Limits

### Firebase Free Tier (Spark Plan)

- ✅ **Storage**: 1 GB
- ✅ **Bandwidth**: 10 GB/month
- ✅ **Connections**: 100 simultaneous
- ✅ **Operations**: Unlimited

**Estimasi untuk wedding invitation**:
- 1 RSVP ≈ 500 bytes
- 1000 RSVP = 0.5 MB
- 10,000 views = ~5 GB bandwidth
- **Conclusion**: Free tier lebih dari cukup! 🎉

### Upgrade Plan (Jika Perlu)

Jika tamu undangan sangat banyak (>5000):
- **Blaze Plan** (Pay-as-you-go)
- Hanya bayar untuk usage di atas free tier
- Sangat murah untuk wedding invitation

---

## 🔄 Migration dari LocalStorage

Jika sebelumnya sudah ada data di localStorage, Firebase akan:
1. ✅ Tetap menyimpan data lama di localStorage (backup)
2. ✅ RSVP baru akan ke Firebase dan localStorage
3. ✅ Render prioritas: Firebase → fallback ke localStorage

---

## 📱 Offline Support

### Cara Kerja Offline

1. User submit RSVP tanpa internet
2. Data tersimpan di localStorage dulu
3. Saat online, data di-sync ke Firebase (manual refresh)

**Note**: Auto-sync offline → online belum implemented. Untuk wedding invitation, biasanya semua tamu online.

---

## ✅ Benefits Firebase vs LocalStorage

| Feature | LocalStorage | Firebase |
|---------|--------------|----------|
| Real-time sync | ❌ No | ✅ Yes |
| Cross-device | ❌ No | ✅ Yes |
| Persistent | ✅ Browser only | ✅ Cloud |
| Data export | ❌ Manual | ✅ Easy |
| Analytics | ❌ No | ✅ Yes |
| Backup | ❌ No | ✅ Auto |

---

## 🎯 Best Practices

1. **Backup data** secara berkala (export JSON)
2. **Monitor usage** di Firebase Console
3. **Update security rules** setelah wedding
4. **Delete project** jika tidak diperlukan lagi (hemat resources)

---

## 🎊 Summary

Firebase Integration memberikan:
- ✅ Real-time guestbook
- ✅ Persistent cloud storage
- ✅ Easy data export
- ✅ Free (untuk wedding invitation)
- ✅ Fallback ke localStorage

**Setup**: Zero! Sudah ready to use! 🚀

---

**Selamat! RSVP & Guestbook sudah online dengan Firebase!** 🔥

Butuh bantuan? Hubungi developer.
