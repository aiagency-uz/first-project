# Portfolio Website - Kelajak Dasturchisi

Zamonaviy va chiroyli portfolio web sayti. Bu sayt kelajak dasturchisi sifatida o'zingizni tanishtirish uchun yaratilgan.

## 🌟 Xususiyatlar

- **Zamonaviy Dizayn**: Gradient ranglar, soyalar va zamonaviy UI elementlari
- **Silliq Animatsiyalar**: Scroll animatsiyalari, hover effektlari va transition'lar
- **Responsive**: Barcha qurilmalarda yaxshi ko'rinadi
- **O'zbek tilida**: To'liq o'zbek tilida yozilgan
- **Interactive**: JavaScript bilan qo'shimcha funksionallik

## 🚀 O'rnatish

1. Barcha fayllarni bir papkaga saqlang
2. `index.html` faylini brauzerda oching
3. Yoki local server ishga tushiring

## 📁 Fayl tuzilishi

```
portfolio/
├── index.html          # Asosiy HTML fayl
├── styles.css          # CSS stillar
├── script.js           # JavaScript funksiyalari
└── README.md           # Ushbu fayl
```

## 🎨 Maxsuslashtirish

### Shaxsiy ma'lumotlarni o'zgartirish

`index.html` faylida quyidagi qismlarni o'zgartiring:

#### Hero Section
```html
<h1 class="hero-title">
    <span class="title-line">Salom, men</span>
    <span class="title-line highlight">O'Z ISMINGIZ</span>
    <span class="title-line">man</span>
</h1>
```

#### About Section
```html
<p class="about-description">
    O'zingiz haqida ma'lumot yozing...
</p>
```

#### Skills Section
```html
<div class="skill-item">
    <div class="skill-icon">
        <i class="fab fa-html5"></i>
    </div>
    <span class="skill-name">HTML5</span>
    <div class="skill-bar">
        <div class="skill-progress" data-progress="90"></div>
    </div>
</div>
```

#### Projects Section
```html
<div class="project-card">
    <div class="project-content">
        <h3 class="project-title">Loyiha nomi</h3>
        <p class="project-description">Loyiha haqida ma'lumot...</p>
        <div class="project-tech">
            <span class="tech-tag">HTML</span>
            <span class="tech-tag">CSS</span>
        </div>
    </div>
</div>
```

#### Contact Section
```html
<div class="contact-item">
    <div class="contact-details">
        <span class="contact-label">Email</span>
        <span class="contact-value">sizning@email.com</span>
    </div>
</div>
```

### Ranglarni o'zgartirish

`styles.css` faylida gradient ranglarni o'zgartiring:

```css
/* Asosiy gradient */
background: linear-gradient(135deg, #YANGI_RANG1 0%, #YANGI_RANG2 100%);

/* Yoki CSS o'zgaruvchilari yordamida */
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
}
```

### Animatsiyalarni sozlash

`script.js` faylida animatsiya tezligini o'zgartiring:

```javascript
// Typing effect tezligi
typeWriter(heroTitle, originalText, 150); // 150ms har harf uchun

// Scroll animatsiya tezligi
transition: all 0.8s ease; // 0.8s
```

## 📱 Responsive dizayn

Sayt avtomatik ravishda barcha qurilmalarga moslashadi:

- **Desktop**: To'liq ko'rinish
- **Tablet**: O'rta o'lcham
- **Mobile**: Kichik ekranlar uchun moslashgan

## 🎯 Qo'shimcha funksiyalar

### Form validation
Contact form avtomatik ravishda ma'lumotlarni tekshiradi va xabar ko'rsatadi.

### Smooth scrolling
Navigation linklariga bosganda silliq scroll qiladi.

### Intersection Observer
Elementlar ekranda ko'ringanda animatsiyalar ishga tushadi.

### Parallax effect
Floating card'lar scroll qilganda harakat qiladi.

## 🔧 Texnik xususiyatlar

- **HTML5**: Semantic markup
- **CSS3**: Flexbox, Grid, Animations
- **JavaScript ES6+**: Modern JavaScript
- **Font Awesome**: Icon'lar uchun
- **Google Fonts**: Inter font oilasi

## 🌐 Browser qo'llab-quvvatlash

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📝 Litsenziya

Bu loyiha bepul va ochiq manba hisoblanadi. O'zingizning loyihalaringizda foydalanishingiz mumkin.

## 🤝 Yordam

Agar savollaringiz bo'lsa yoki yordam kerak bo'lsa, GitHub orqali bog'laning.

---

**Eslatma**: Bu portfolio sizning shaxsiy ma'lumotlaringiz bilan to'ldirilishi kerak. Barcha placeholder ma'lumotlarni o'zgartiring va o'zingizning loyihalaringizni qo'shing.
