# 🔧 Troubleshooting Guide - Wedflix

## 🚨 Common Issues & Solutions

### 1. RSVP Form Gagal Submit

#### Symptoms:
- Klik "Kirim" tapi tidak ada respon
- Toast error muncul
- Data tidak masuk ke guestbook

#### Possible Causes & Solutions:

**A. Firebase Permission Denied**

**Check**: Buka Console browser (F12) → lihat error message

**Solution**:
1. Buka Firebase Console: https://console.firebase.google.com
2. Pilih project: `zalsainvitation-wedflix`
3. Realtime Database → **Rules** tab
4. Set rules menjadi:
```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```
5. Klik **Publish**
6. Refresh website dan try again

---

**B. Field Jumlah Tamu Error**

**Symptoms**: Toast error: "Gagal mengirim"

**Check Console**:
```javascript
// Buka Console (F12)
// Lihat log: "RSVP Data: { name, status, guestCount, msg }"
// Pastikan guestCount adalah number (bukan NaN atau undefined)
```

**Solution**:
1. Hard refresh: `Ctrl + Shift + R`
2. Clear cache & cookies
3. Test dengan status "Hadir" dan jumlah tamu = 1
4. Jika masih error, buka Console dan copy error message

---

**C. Network/Internet Issue**

**Check**:
- Internet connection stable?
- Firebase service down? (cek https://status.firebase.google.com)

**Solution**:
- Reconnect internet
- Try again setelah beberapa menit
- Data akan tersimpan di localStorage sebagai backup

---

### 2. Field Jumlah Tamu Tidak Muncul

#### Symptoms:
- Dropdown status ada, tapi field jumlah tamu tidak ada

#### Solution:

**Check HTML**:
1. Buka Console (F12) → Elements tab
2. Cari element dengan id `guest-count-wrapper`
3. Pastikan element ada

**Check JavaScript**:
```javascript
// Di Console, ketik:
document.getElementById('guest-count-wrapper')

// Jika return null = error!
// Jika return element = OK
```

**Fix**:
1. Hard refresh: `Ctrl + Shift + R`
2. Clear browser cache
3. Re-download file `index.html` yang terbaru

---

### 3. Field Jumlah Tamu Tidak Hide saat "Tidak Hadir"

#### Symptoms:
- Pilih "Tidak Hadir" tapi field jumlah tamu masih visible

#### Solution:

**Check Function**:
```javascript
// Di Console, ketik:
window.handleStatusChange

// Jika return "undefined" = function tidak loaded!
// Jika return "function" = OK
```

**Manual Test**:
```javascript
// Di Console, panggil manual:
handleStatusChange()

// Field harus hide jika status = "Tidak Hadir"
```

**Fix**:
1. Pastikan dropdown status punya event listener
2. Hard refresh browser
3. Test dengan manual call function di console

---

### 4. Data Tidak Muncul di Guestbook

#### Symptoms:
- Form submit berhasil (toast sukses)
- Tapi data tidak muncul di guestbook

#### Solution:

**A. Check Firebase Console**
1. Buka Firebase Console
2. Realtime Database → Data tab
3. Lihat node `rsvp/`
4. Data ada di Firebase tapi tidak di website?

**Solution**: Refresh page

---

**B. Check Real-Time Listener**

```javascript
// Di Console, cek:
console.log('Firebase listener active?')

// Pastikan tidak ada error:
// "Firebase read error: ..."
```

**Fix**:
1. Hard refresh
2. Check Firebase rules (must have `.read: true`)
3. Check console for errors

---

**C. LocalStorage Fallback**

Jika Firebase error, data hanya tersimpan di localStorage:

```javascript
// Di Console, cek:
localStorage.getItem('wedflix_reviews_v2')

// Jika return data = tersimpan lokal
// Jika return null = tidak tersimpan
```

**Note**: localStorage hanya visible di browser yang submit, tidak sync ke device lain.

---

### 5. Jumlah Tamu Tidak Tampil di Guestbook

#### Symptoms:
- Data submit berhasil
- Nama & status muncul
- Tapi jumlah tamu tidak tampil

#### Check Data:

```javascript
// Di Firebase Console, cek data:
{
  "name": "...",
  "status": "Hadir",
  "guestCount": 2,  // ← Field ini ada?
  "msg": "...",
  "timestamp": ...
}
```

**If guestCount missing**:
- Data submit sebelum field jumlah tamu ditambahkan
- Re-submit RSVP baru untuk test

**If guestCount ada tapi tidak tampil**:
- Check console for rendering error
- Hard refresh browser
- Check code renderReviews() function

---

### 6. Button +/- Tidak Work

#### Symptoms:
- Klik tombol + atau - tidak ada effect
- Jumlah tamu tidak berubah

#### Solution:

**Check Function**:
```javascript
// Di Console, test manual:
changeGuestCount(1)  // Should increase
changeGuestCount(-1) // Should decrease

// Check current value:
document.getElementById('rsvp-guest-count').value
```

**If function undefined**:
```javascript
// Check:
window.changeGuestCount

// If undefined = function not global!
```

**Fix**:
1. Hard refresh browser
2. Check console for JavaScript errors
3. Make sure `window.changeGuestCount` assigned

---

### 7. Toast Notification Tidak Muncul

#### Symptoms:
- Submit form tapi tidak ada feedback
- Tidak ada toast "Berhasil" atau "Gagal"

#### Solution:

**Check Toast Element**:
```javascript
// Di Console:
document.getElementById('toast')

// If null = element tidak ada!
```

**Check showToast Function**:
```javascript
// Test manual:
showToast('Test message')

// Toast harus muncul di atas
```

**Fix**:
1. Check HTML ada element dengan id="toast"
2. Check CSS tidak hide toast
3. Check z-index toast (should be z-50)

---

### 8. Firebase Connection Timeout

#### Symptoms:
- Submit form loading terus
- Tidak berhasil, tidak error
- Button disabled permanently

#### Solution:

**Check Network**:
1. Buka Console → Network tab
2. Filter: `firebase`
3. Look for failed requests (red)

**Check Firebase URL**:
```javascript
// Di Console:
console.log(database)

// Should show Firebase database config
```

**Fix**:
1. Check internet connection
2. Check Firebase service status
3. Wait 1-2 minutes and try again
4. If timeout persists, check Firebase billing (should be free tier)

---

### 9. Guest Count Validation Error

#### Symptoms:
- Cannot submit with guest count < 1 or > 10

#### Expected Behavior:
- Min: 1, Max: 10
- Button +/- should respect limits

#### Check Validation:

```javascript
// Test di Console:
document.getElementById('rsvp-guest-count').value = 0  // Should auto-correct to 1
document.getElementById('rsvp-guest-count').value = 15 // Should auto-correct to 10
```

**Fix**:
- Validation di input HTML: `min="1" max="10"`
- Validation di JavaScript: `Math.max(1, Math.min(10, value))`

---

### 10. Mobile Specific Issues

#### A. Field Tidak Visible di Mobile

**Solution**:
- Scroll ke form RSVP
- Field mungkin outside viewport
- Zoom out jika perlu

#### B. Keyboard Menutupi Field

**Solution**:
- Scroll form ke atas setelah focus
- Use native number keyboard for guest count
- Close keyboard to see submit button

#### C. Touch Event Tidak Work

**Solution**:
- Use `active:scale-95` for button feedback
- Pastikan button size cukup besar (min 44x44px)
- Check touch event listener

---

## 🧪 Debug Commands

### Quick Debug di Console

```javascript
// 1. Check all global functions
console.log({
  openInvitation: typeof window.openInvitation,
  handleRSVP: typeof window.handleRSVP,
  changeGuestCount: typeof window.changeGuestCount,
  handleStatusChange: typeof window.handleStatusChange
})

// 2. Check form elements
console.log({
  name: document.getElementById('rsvp-name'),
  status: document.getElementById('rsvp-status'),
  guestCount: document.getElementById('rsvp-guest-count'),
  msg: document.getElementById('rsvp-msg')
})

// 3. Check Firebase connection
console.log({
  app: app,
  database: database,
  rsvpRef: rsvpRef
})

// 4. Test submit manually
const testData = {
  name: 'Test User',
  status: 'Hadir',
  guestCount: 2,
  msg: 'Test message',
  timestamp: Date.now()
}
push(rsvpRef, testData)
  .then(() => console.log('✅ Manual test success'))
  .catch(err => console.error('❌ Manual test failed:', err))

// 5. Check localStorage backup
console.log(JSON.parse(localStorage.getItem('wedflix_reviews_v2')))
```

---

## 📞 Still Having Issues?

### Collect Debug Info:

1. **Browser**: Chrome / Firefox / Safari / Edge / Mobile
2. **OS**: Windows / Mac / Android / iOS
3. **Error Message**: Copy from Console (F12)
4. **Screenshot**: Error atau behavior
5. **Steps to Reproduce**:
   - Step 1: ...
   - Step 2: ...
   - Step 3: Error happens

### Check Logs:

```javascript
// Enable verbose logging
console.log('=== WEDFLIX DEBUG ===')
console.log('Hostname:', window.location.hostname)
console.log('isLocalhost:', isLocalhost)
console.log('Firebase Config:', firebaseConfig)
console.log('Database:', database)
```

---

## ✅ Working Checklist

Before asking for help, verify:

- [ ] Hard refresh browser (`Ctrl + Shift + R`)
- [ ] Clear cache & cookies
- [ ] Test in incognito/private mode
- [ ] Test in different browser
- [ ] Check Console for errors
- [ ] Check Firebase Rules (read/write true)
- [ ] Check internet connection
- [ ] Check Firebase service status
- [ ] Try on different device
- [ ] Check if issue reproducible

---

**Most issues solved by hard refresh + clear cache!** 🎯

Jika masih ada masalah, hubungi developer dengan debug info lengkap.
