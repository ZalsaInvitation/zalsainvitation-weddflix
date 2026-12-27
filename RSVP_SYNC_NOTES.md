# 🔄 RSVP Synchronization Notes

## ✅ Status Update: RSVP Sudah Disinkronkan!

FormKit dan Undangan Utama (index.html) sekarang menggunakan format data yang sama untuk RSVP.

---

## 📊 Format Data RSVP (Firebase)

### **Structure:**
```json
{
  "rsvp": {
    "uniqueId": {
      "name": "Bapak Ahmad & Keluarga",
      "status": "Hadir",
      "guestCount": 2,
      "message": "Selamat menempuh hidup baru!",
      "timestamp": 1234567890123
    }
  }
}
```

### **Field Details:**

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `name` | String | Nama tamu | "Bapak Ahmad & Keluarga" |
| `status` | String | Status kehadiran | "Hadir", "Tidak Hadir", "Ragu-ragu" |
| `guestCount` | Number | Jumlah tamu yang hadir | 2 |
| `message` | String | Pesan/ucapan | "Selamat menempuh hidup baru!" |
| `timestamp` | Number | Unix timestamp | 1234567890123 |

---

## 🎯 Status Values (Konsisten di kedua file)

### **1. Hadir**
```javascript
status: "Hadir"
```
- **Kapitalisasi:** Ya
- **Display:** Badge hijau dengan icon ✓
- **Guest Count:** 1-10 orang
- **Counter:** stat-hadir

### **2. Tidak Hadir**
```javascript
status: "Tidak Hadir"
```
- **Kapitalisasi:** Ya
- **Spasi:** Ya
- **Display:** Badge merah dengan icon ✗
- **Guest Count:** 0 orang (otomatis)
- **Counter:** stat-tidak

### **3. Ragu-ragu**
```javascript
status: "Ragu-ragu"
```
- **Kapitalisasi:** Ya
- **Dash:** Ya (bukan spasi)
- **Display:** Badge kuning dengan icon ?
- **Guest Count:** Default 1 orang
- **Counter:** stat-ragu

---

## 🔧 Perubahan yang Dilakukan

### **BEFORE (Tidak Sinkron):**

**index.html:**
```javascript
status: "Hadir"           // Kapitalisasi
status: "Tidak Hadir"     // Kapitalisasi + spasi
status: "Ragu-ragu"       // Kapitalisasi + dash
```

**formkit.html (LAMA):**
```javascript
status === 'hadir'        // lowercase ❌
status === 'tidak'        // lowercase, no space ❌
status === 'ragu'         // lowercase, no dash ❌
```

### **AFTER (Sinkron):**

**index.html:**
```javascript
status: "Hadir"
status: "Tidak Hadir"
status: "Ragu-ragu"
```

**formkit.html (BARU):**
```javascript
status === 'Hadir'        // ✅ Match!
status === 'Tidak Hadir'  // ✅ Match!
status === 'Ragu-ragu'    // ✅ Match!
```

---

## 📝 Field Mapping

### **index.html → Firebase:**
```javascript
{
  name: name,                    // dari input #rsvp-name
  status: status,                // dari select #rsvp-status
  guestCount: guestCount,        // dari input #rsvp-guest-count
  message: message,              // dari textarea #rsvp-message
  timestamp: Date.now()          // auto-generated
}
```

### **formkit.html → Display:**
```javascript
{
  name: data.name,               // Display nama tamu
  status: data.status,           // Badge warna sesuai status
  guestCount: data.guestCount,   // Jumlah orang
  message: data.message,         // Kutipan pesan
  timestamp: data.timestamp      // Format tanggal (dd MMM)
}
```

---

## 🎨 Badge Colors & Icons

### **Status: "Hadir"**
```html
<span class="bg-green-600/20 text-green-400 border-green-600/30">
  <i class="fa-solid fa-check"></i> Hadir
</span>
```

### **Status: "Tidak Hadir"**
```html
<span class="bg-red-600/20 text-red-400 border-red-600/30">
  <i class="fa-solid fa-xmark"></i> Tidak Hadir
</span>
```

### **Status: "Ragu-ragu"**
```html
<span class="bg-yellow-600/20 text-yellow-400 border-yellow-600/30">
  <i class="fa-solid fa-question"></i> Ragu-ragu
</span>
```

---

## 📊 Counter Logic

### **FormKit Stats Dashboard:**

```javascript
let countHadir = 0;
let countRagu = 0;
let countTidak = 0;

snapshot.forEach((childSnapshot) => {
    const data = childSnapshot.val();
    
    if (data.status === 'Hadir') countHadir++;
    else if (data.status === 'Ragu-ragu') countRagu++;
    else if (data.status === 'Tidak Hadir') countTidak++;
});

// Update display
document.getElementById('stat-hadir').innerText = countHadir;
document.getElementById('stat-ragu').innerText = countRagu;
document.getElementById('stat-tidak').innerText = countTidak;
```

---

## 🧪 Testing Checklist

### **1. Submit RSVP dari Undangan (index.html):**
- ✅ Pilih status "Hadir"
- ✅ Set jumlah tamu: 2
- ✅ Isi pesan
- ✅ Submit
- ✅ Cek di FormKit → Counter "Hadir" bertambah
- ✅ Detail tamu muncul dengan badge hijau

### **2. Submit RSVP "Tidak Hadir":**
- ✅ Pilih status "Tidak Hadir"
- ✅ Guest count otomatis 0 (field hidden)
- ✅ Isi pesan
- ✅ Submit
- ✅ Cek di FormKit → Counter "Tidak Hadir" bertambah
- ✅ Detail tamu muncul dengan badge merah
- ✅ Tidak tampil "X orang"

### **3. Submit RSVP "Ragu-ragu":**
- ✅ Pilih status "Ragu-ragu"
- ✅ Set jumlah tamu (optional, default 1)
- ✅ Isi pesan
- ✅ Submit
- ✅ Cek di FormKit → Counter "Ragu-ragu" bertambah
- ✅ Detail tamu muncul dengan badge kuning

### **4. Real-time Sync:**
- ✅ Buka FormKit di tab 1
- ✅ Buka index.html di tab 2
- ✅ Submit RSVP dari tab 2
- ✅ Tab 1 (FormKit) auto-update tanpa refresh

---

## 🔄 Data Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    RSVP Data Flow                           │
└─────────────────────────────────────────────────────────────┘

USER (index.html)
      │
      │ 1. Isi form RSVP
      │    - Nama: "Bapak Ahmad"
      │    - Status: "Hadir" ← KAPITALISASI
      │    - Guest: 2
      │    - Message: "Selamat!"
      │
      ↓
FIREBASE (Realtime Database)
      │
      │ 2. Push data ke /rsvp
      │    {
      │      "status": "Hadir",
      │      "guestCount": 2,
      │      ...
      │    }
      │
      ↓
FORMKIT (formkit.html)
      │
      │ 3. Listen via onValue()
      │    - Auto-detect status === 'Hadir'
      │    - Increment countHadir++
      │    - Display badge hijau
      │    - Show "2 orang"
      │
      ↓
DISPLAY (Real-time Update)
      │
      │ ✅ Counter updated
      │ ✅ Detail RSVP muncul
      │ ✅ Badge warna sesuai status
```

---

## ⚠️ Important Notes

### **1. Kapitalisasi HARUS Konsisten**
```javascript
// ✅ BENAR
if (data.status === 'Hadir')

// ❌ SALAH
if (data.status === 'hadir')  // Tidak akan match!
```

### **2. Field Name: `guestCount` (bukan `guests`)**
```javascript
// ✅ BENAR (index.html)
guestCount: guestCount

// ✅ BENAR (formkit.html)
data.guestCount

// ❌ SALAH
data.guests  // Field ini tidak ada!
```

### **3. Status "Tidak Hadir" → Guest Count = 0**
```javascript
// index.html logic
if (status === 'Tidak Hadir') {
    guestCount = 0;  // Otomatis set 0
}
```

```javascript
// formkit.html display
${data.guestCount ? `<p>... ${data.guestCount} orang</p>` : ''}
// Jika 0, tidak tampilkan "0 orang"
```

---

## 🎯 Summary

| Aspect | Status | Note |
|--------|--------|------|
| Status Values | ✅ Sinkron | "Hadir", "Tidak Hadir", "Ragu-ragu" |
| Field Names | ✅ Sinkron | guestCount (bukan guests) |
| Badge Colors | ✅ Sinkron | Green, Red, Yellow |
| Counter Logic | ✅ Sinkron | Match exact string |
| Real-time Sync | ✅ Working | Firebase onValue() |
| Display Format | ✅ Sinkron | Nama, badge, jumlah, pesan |

---

## 🚀 Deploy Notes

Setelah update:
1. ✅ Test di localhost
2. ✅ Verify RSVP submit & display
3. ✅ Check counter stats
4. ✅ Deploy ke Firebase:
   ```bash
   firebase deploy --only hosting
   ```
5. ✅ Test di production

---

**✅ RSVP Synchronization Complete!**

FormKit dan Index.html sekarang 100% sinkron untuk tracking RSVP! 🎉
