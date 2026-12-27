# 🎬 Wedflix - Animation & Auto-Scroll Guide

## ✨ Overview

Undangan Wedflix sekarang dilengkapi dengan **enhanced animations** dan **auto-scroll feature** yang memberikan pengalaman viewing yang lebih interaktif dan sinematik seperti menonton Netflix!

---

## 🎨 Enhanced Animations

### **1. Scroll Reveal Animations**

Elemen akan muncul dengan animasi saat di-scroll:

#### **Fade Up (`.reveal`)**
```html
<div class="reveal">Content</div>
```
- **Effect:** Fade in + slide up dari bawah
- **Duration:** 1 detik
- **Trigger:** Saat 15% elemen masuk viewport

#### **Scale Up (`.reveal-scale`)**
```html
<div class="reveal-scale">Content</div>
```
- **Effect:** Fade in + scale dari 0.9 ke 1
- **Duration:** 1 detik
- **Use case:** Cards, images

#### **Slide from Left (`.reveal-left`)**
```html
<div class="reveal-left">Content</div>
```
- **Effect:** Fade in + slide dari kiri
- **Duration:** 1 detik

#### **Slide from Right (`.reveal-right`)**
```html
<div class="reveal-right">Content</div>
```
- **Effect:** Fade in + slide dari kanan
- **Duration:** 1 detik

---

### **2. Continuous Animations**

#### **Pulse Slow (`.animate-pulse-slow`)**
```html
<div class="animate-pulse-slow">Content</div>
```
- **Effect:** Pulsing opacity & scale
- **Duration:** 3 detik per cycle
- **Loop:** Infinite
- **Use case:** Call-to-action buttons, badges

#### **Float (`.animate-float`)**
```html
<div class="animate-float">Content</div>
```
- **Effect:** Floating up & down
- **Duration:** 3 detik per cycle
- **Loop:** Infinite
- **Use case:** Icons, decorative elements

#### **Bounce Slow (`.animate-bounce-slow`)**
```html
<div class="animate-bounce-slow">Content</div>
```
- **Effect:** Bouncing up & down
- **Duration:** 2 detik per cycle
- **Loop:** Infinite
- **Use case:** Scroll indicators, arrows

#### **Shimmer (`.shimmer`)**
```html
<div class="shimmer">Content</div>
```
- **Effect:** Light sweep effect
- **Duration:** 3 detik per cycle
- **Loop:** Infinite
- **Use case:** Loading states, highlights

---

### **3. Applied Animations**

| Element | Animation | Location |
|---------|-----------|----------|
| **Welcome Modal - Heart Icon** | `animate-float` | Between couple photos |
| **Open Invitation Button** | `animate-bounce` | Welcome modal |
| **All Cards (Mempelai, Event, etc)** | `reveal-scale` | Throughout page |
| **Text Sections** | `reveal` | Section headers & content |
| **Countdown Boxes** | Hover scale + border glow | Countdown section |
| **Gallery Images** | Scale on hover | Gallery section |

---

## 🎯 Auto-Scroll Feature

### **Control Panel (Bottom Right)**

```
┌─────────────────────────────┐
│ ▶ Auto Scroll [OFF]         │
│ ↑ (Scroll to Top)          │
└─────────────────────────────┘
```

**Position:** Fixed di kanan bawah
**Always visible:** Ya (kecuali scroll to top button)

---

### **Features:**

#### **1. Auto-Scroll Toggle**
- **Button:** "Auto Scroll" dengan status indicator
- **States:** ON (merah) / OFF (abu-abu)
- **Icon:** Play (▶) ketika OFF, Pause (⏸) ketika ON

**Behavior:**
- Klik untuk toggle ON/OFF
- Saat ON: Halaman auto-scroll melalui semua section
- Interval: 8 detik per section
- Loop: Kembali ke atas setelah section terakhir

**Sections yang di-scroll:**
1. Hero
2. Countdown
3. Cast (Mempelai)
4. Event
5. Episodes (Kisah Cinta)
6. Gallery
7. Gift
8. RSVP
9. ↻ Loop back to Hero

---

#### **2. User Control**

**User tetap punya kontrol penuh:**

✅ **Manual Scroll**
- User bisa scroll manual kapan saja
- Auto-scroll pause selama 3 detik
- Resume otomatis setelah user berhenti scroll

✅ **Click Navigation**
- Klik link navbar langsung jump ke section
- Auto-scroll pause selama 3 detik

✅ **Touch/Swipe (Mobile)**
- Swipe untuk scroll manual
- Auto-scroll pause selama 5 detik

✅ **Mouse Interaction**
- Mousedown/click anywhere
- Auto-scroll pause selama 5 detik

**Smart Detection:**
```javascript
userScrolling = true; // Pause auto-scroll
setTimeout(() => {
    userScrolling = false; // Resume auto-scroll
}, 3000);
```

---

#### **3. Scroll to Top Button**

**Appearance:**
- Muncul saat scroll > 500px
- Hidden saat di atas
- Red button dengan arrow up icon

**Behavior:**
- Smooth scroll to top
- Jika auto-scroll ON: temporary pause 1 detik

---

#### **4. Scroll Progress Bar**

**Location:** Top of page (fixed)
**Visual:** Thin red gradient bar

**Progress Calculation:**
```
Progress = (Current Scroll / Total Scrollable Height) × 100%
```

**Color:** Netflix red gradient
**Update:** Real-time saat scroll

---

## 🎮 User Experience Flow

### **Scenario 1: Passive Viewing (Auto-Scroll ON)**

```
User membuka undangan
  ↓
Klik "Auto Scroll" → ON
  ↓
Duduk santai, nikmati auto-scroll
  ↓
Halaman scroll otomatis setiap 8 detik
  ↓
Loop kembali ke atas
```

### **Scenario 2: Active Exploration (Manual)**

```
User membuka undangan
  ↓
Scroll manual dengan mouse/swipe
  ↓
Auto-scroll auto-pause
  ↓
User baca section dengan tenang
  ↓
Auto-scroll resume setelah 3 detik idle
```

### **Scenario 3: Mixed Mode**

```
Auto-scroll ON
  ↓
Melihat section menarik
  ↓
Scroll manual untuk baca detail
  ↓
Auto-scroll pause
  ↓
Selesai baca → idle 3 detik
  ↓
Auto-scroll resume ke section berikutnya
```

---

## 🛠️ Technical Implementation

### **1. Intersection Observer (Scroll Reveal)**

```javascript
const revealObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.classList.add('active');
        }
    });
}, {
    threshold: 0.15,
    rootMargin: '0px 0px -50px 0px'
});
```

**Benefits:**
- Performance: Tidak perlu listen scroll terus-menerus
- Smooth: Animasi trigger pas moment yang tepat
- Battery efficient: Passive observer

---

### **2. Auto-Scroll Engine**

```javascript
autoScrollInterval = setInterval(() => {
    if (userScrolling) return; // Skip jika user active
    
    currentIndex = (currentIndex + 1) % sections.length;
    const targetSection = document.getElementById(sections[currentIndex]);
    
    if (targetSection) {
        targetSection.scrollIntoView({ 
            behavior: 'smooth', 
            block: 'start' 
        });
    }
}, 8000); // Every 8 seconds
```

---

### **3. User Interaction Detection**

```javascript
// Scroll detection
window.addEventListener('scroll', handleUserScroll, { passive: true });

// Click detection
document.addEventListener('mousedown', () => {
    userScrolling = true;
    setTimeout(() => { userScrolling = false; }, 5000);
});

// Touch detection (mobile)
document.addEventListener('touchstart', () => {
    userScrolling = true;
    setTimeout(() => { userScrolling = false; }, 5000);
}, { passive: true });
```

---

### **4. Scroll Progress**

```javascript
function updateScrollProgress() {
    const documentHeight = document.documentElement.scrollHeight - window.innerHeight;
    const scrollTop = window.pageYOffset;
    const progress = (scrollTop / documentHeight) * 100;
    
    document.getElementById('scroll-progress').style.width = `${progress}%`;
}
```

---

## 🎨 CSS Keyframes

### **Float Animation**
```css
@keyframes float {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-10px); }
}
```

### **Pulse Slow Animation**
```css
@keyframes pulse-slow {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.8; transform: scale(1.05); }
}
```

### **Bounce Animation**
```css
@keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-10px); }
}
```

### **Shimmer Animation**
```css
@keyframes shimmer {
    0% { background-position: -1000px 0; }
    100% { background-position: 1000px 0; }
}
```

---

## 📱 Mobile Optimization

### **Touch Events**
- Passive listeners untuk better performance
- No scroll lag
- Smooth 60fps animations

### **Performance**
- Hardware-accelerated transforms
- Will-change hints untuk animasi
- Debounced scroll handlers

### **Battery Saving**
- Intersection Observer (tidak scan terus)
- RequestAnimationFrame untuk smooth updates
- Passive event listeners

---

## 🧪 Testing Checklist

### **Animations**
- ✅ Scroll down → Elements fade in smoothly
- ✅ Cards scale up saat masuk viewport
- ✅ Heart icon floating di modal
- ✅ Button bounce di modal
- ✅ Hover effects on cards work

### **Auto-Scroll**
- ✅ Toggle ON → Halaman scroll otomatis
- ✅ User scroll manual → Auto-scroll pause
- ✅ Idle 3 detik → Auto-scroll resume
- ✅ Click navbar → Jump to section + pause
- ✅ Scroll to top button muncul saat > 500px

### **Progress Bar**
- ✅ Bar merah di top bertambah saat scroll
- ✅ Progress 0% di atas
- ✅ Progress 100% di paling bawah

### **Mobile**
- ✅ Swipe smooth tanpa lag
- ✅ Touch pause auto-scroll
- ✅ Buttons accessible dengan thumb
- ✅ No horizontal scroll issues

---

## 🎯 Customization

### **Change Auto-Scroll Speed**

```javascript
// In startAutoScroll() function
}, 8000); // ← Change this (milliseconds)

// 5000 = 5 seconds (faster)
// 10000 = 10 seconds (slower)
```

### **Change User Pause Duration**

```javascript
setTimeout(() => {
    userScrolling = false;
}, 3000); // ← Change this

// 5000 = 5 seconds (longer pause)
// 1000 = 1 second (shorter pause)
```

### **Add/Remove Sections from Auto-Scroll**

```javascript
const sections = [
    'hero', 
    'countdown', 
    'cast', 
    'event', 
    'episodes', 
    'gallery', 
    'gift', 
    'rsvp'
]; // ← Edit this array
```

### **Change Scroll Progress Bar Color**

```css
/* In CSS */
<div class="bg-gradient-to-r from-netflix-red to-netflix-darkRed">
                           /* ↑ Change colors here */
```

---

## 💡 Tips & Best Practices

### **For Developers:**

1. **Don't overuse animations**
   - Hanya untuk elements penting
   - Terlalu banyak = distraction

2. **Keep animation duration consistent**
   - 0.3s - 1s untuk micro-interactions
   - 2s - 3s untuk looping animations

3. **Use hardware-accelerated properties**
   - ✅ transform, opacity
   - ❌ margin, padding, width, height

4. **Test on real devices**
   - Desktop smooth ≠ mobile smooth
   - Test di low-end devices

### **For Users:**

1. **Auto-Scroll is optional**
   - Default OFF
   - User decide kapan mau ON

2. **User always has control**
   - Manual scroll will pause auto
   - Easy toggle ON/OFF

3. **Mobile-friendly**
   - Touch gestures work
   - Buttons thumb-accessible

---

## 🚀 Performance Metrics

### **Target Performance:**
- FPS: 60fps (smooth animations)
- Jank: < 5% (minimal stuttering)
- CLS: < 0.1 (no layout shift)
- LCP: < 2.5s (fast loading)

### **Optimization Techniques:**
- ✅ Intersection Observer (vs scroll listener)
- ✅ Passive event listeners
- ✅ CSS transforms (vs positioning)
- ✅ Debounced scroll handlers
- ✅ Hardware acceleration hints

---

## 📊 Browser Support

| Feature | Chrome | Firefox | Safari | Edge |
|---------|--------|---------|--------|------|
| Scroll Reveal | ✅ | ✅ | ✅ | ✅ |
| Auto-Scroll | ✅ | ✅ | ✅ | ✅ |
| CSS Animations | ✅ | ✅ | ✅ | ✅ |
| Intersection Observer | ✅ | ✅ | ✅ | ✅ |
| Smooth Scroll | ✅ | ✅ | ✅ | ✅ |

**Minimum versions:**
- Chrome 51+
- Firefox 55+
- Safari 12.1+
- Edge 79+

---

## 🎉 Summary

### **What's New:**

| Feature | Description | Benefit |
|---------|-------------|---------|
| **Scroll Reveal** | Elements fade in saat di-scroll | Engaging experience |
| **Auto-Scroll** | Auto-tour melalui semua section | Hands-free viewing |
| **User Control** | Smart pause saat user interact | Full control |
| **Progress Bar** | Visual indicator scroll position | Easy navigation |
| **Float/Pulse Animations** | Continuous animations | Eye-catching |
| **Scroll to Top** | Quick return button | Better UX |

---

**🎬 Undangan sekarang lebih hidup dan interaktif seperti Netflix!** ✨

Enjoy the cinematic wedding invitation experience! 💍🎥
