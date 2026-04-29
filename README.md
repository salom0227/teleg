            
CorpChat — Korporativ Messenger Platformasi yani web server kompyuterda ochiladigan muakmmal 
> Telegramga o'xshash, lekin o'z serveringizda ishlaydigan ichki korporativ messenger.

---

## 📖 LOYIHA NIMA — TO'LIQ TUSHUNTIRISH

### Nima uchun bu loyiha kerak?

Hozir ko'pchilik tashkilotlar Telegram, WhatsApp kabi xorijiy ilovalardan foydalanadi. Muammo shunda:

- Xabarlar **xorijiy serverlarda** saqlanadi
- Kompaniya **maxfiy ma'lumotlari** nazoratdan chiqib ketadi
- Davlat idoralari, banklar, yirik kompaniyalar uchun bu **xavfli**
- Internet uzilsa — aloqa to'xtaydi

**CorpChat** bu muammoni hal qiladi. Hamma narsa **o'z serveringizda**, o'z nazoratizda ishlaydi.

---

### Bu loyiha nima?

**CorpChat** — bu tashkilotlar uchun maxsus qurilgan ichki aloqa tizimi. Oddiy qilib aytganda: Telegramning o'zingizning serveringizda ishlaydigan versiyasi.

Xodimlar bir-biri bilan yozishadi, fayl yuboradi, guruhlar yaratadi — hammasi kompaniyaning ichki tarmog'ida, hech qanday xorijiy server ishtirokisiz.

---

### Kim ishlatadi?

| Foydalanuvchi | Nima qila oladi |
|--------------|-----------------|
| **Oddiy xodim (User)** | Xabar yozish, fayl yuborish, guruhlarga qo'shilish, til tanlash |
| **Admin** | O'z tashkilotidagi xodimlarni boshqarish, guruh ochish, taklif yuborish |
| **Super Admin** | Hamma tashkilotlarni boshqarish, yangi admin tayinlash, statistika ko'rish |

---

### Nima qila oladi — to'liq ro'yxat

#### 💬 Chat imkoniyatlari
- Real-time xabar yozish (sahifani yangilamasdan — Telegram kabi)
- Guruhli kanallar — ochiq va yopiq
- Shaxsiy xabarlar (direct message)
- Xabarni tahrirlash va o'chirish
- "Yozmoqda..." ko'rsatkichi
- Kim onlayn, kim oflayn ko'rinadi

#### 📁 Fayl almashish
- Rasm yuborish (jpg, png, gif, webp) — max 10MB
- Hujjat yuborish (pdf, docx, xlsx, txt) — max 50MB
- Audio yuborish (mp3, ogg) — max 20MB
- Rasmlar uchun avtomatik kichik preview (thumbnail)
- Fayllar serverda saqlanadi — xorijga chiqmaydi

#### 🌐 3 til qo'llab-quvvatlash
- Har bir foydalanuvchi o'zi uchun qulay til tanlaydi
- **O'zbek 🇺🇿** — to'liq interfeys o'zbekcha
- **Русский 🇷🇺** — to'liq interfeys ruscha
- **English 🇬🇧** — to'liq interfeys inglizcha
- Til tanlash — bir tugma, darhol o'zgaradi
- Tanlangan til saqlanib qoladi (keyingi kirishda ham)

#### 🔐 Xavfsizlik
- Har bir foydalanuvchi login + parol bilan kiradi
- Parollar shifrlangan holda saqlanadi (bcrypt)
- JWT token tizimi — sessiya xavfsiz
- Faqat tashkilot a'zolari kira oladi
- Firewall — tashqaridan kirishga to'siq

#### 🛡️ Admin Panel imkoniyatlari
- Barcha foydalanuvchilar ro'yxati + qidiruv
- Yangi foydalanuvchi qo'shish
- Foydalanuvchini bloklash / aktivlashtirish
- Parolni tiklash (vaqtinchalik parol yuborish)
- Rol o'zgartirish: user ↔ admin
- Kanallarni ko'rish va o'chirish
- Statistika: bugun nechta xabar, nechta faol user
- Jurnal: kim, qachon, nima qildi — hamma harakat yoziladi

#### 📊 SuperAdmin qo'shimcha imkoniyatlari
- Bir nechta tashkilotni boshqarish
- Yangi tashkilot yaratish
- Barcha adminlarni nazorat qilish
- Umumiy statistika (hamma tashkilotlar bo'yicha)

#### 🌙 Qo'shimcha
- Kun / Tun rejimi (Dark mode toggle)
- Serverda avtomatik backup — har kecha soat 02:00 da
- Server o'chsa — PM2 avtomatik qayta ishga tushiradi

---

### Texnik tuzilma (oddiy tilda)

```
Foydalanuvchi brauzeri
        ↓
    Nginx (eshik)
    ↙        ↘
React UI    Node.js Server
(ko'rinish)  (ishlash)
                ↓
          PostgreSQL
          (ma'lumotlar)
                ↓
          /var/www/corpchat/uploads/
          (fayllar)
```

- **React** — foydalanuvchi ko'radigan sahifalar
- **Node.js** — serverda ishlaydigan mantiq
- **PostgreSQL** — barcha xabarlar, foydalanuvchilar, fayllar ma'lumotlari
- **Socket.io** — real-time aloqa (Telegram kabi lahzali xabar)
- **Nginx** — tashqi eshik, trafikni yo'naltiradi
- **PM2** — serverni doim tirik ushlab turadi
ubuntu server kotarganman pochta server 
