# CorpChat — Korporativ Messenger Platformasi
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

---

### Loyiha holati

> Bu loyiha hali **qurilish bosqichida**.
> Quyidagi 7 ta promtni Arena AI ga berib kod olinadi,
> so'ngra Ubuntu serverga o'rnatiladi va ishga tushiriladi.

---

## Ishlatish tartibi

Quyidagi promtlarni **ketma-ket** Arena AI ga yuboring.  
Har biridan kelgan kodni saqlang, keyin keyingisiga o'ting.

---

## PROMPT 1 — Backend + Auth

```
Create a Node.js backend for a corporate messenger platform.

Requirements:
- Express.js REST API
- JWT authentication (login, register, refresh token)
- PostgreSQL database tables:
  users (id, username, email, password_hash, role, avatar, preferred_language, created_at, is_active)
  organizations (id, name, domain, created_at)
  org_members (id, org_id, user_id, role)
- bcrypt for password hashing
- Roles: superadmin, admin, user
- Each user has preferred_language field: 'uz', 'ru', 'en'
- Endpoints:
  POST /auth/register (include preferred_language field)
  POST /auth/login (returns user with language preference)
  POST /auth/refresh
  POST /auth/logout
  GET  /users/me
  PUT  /users/me/language (update preferred language: uz/ru/en)

Give full working code with folder structure.
```

---

## PROMPT 2 — Real-time Chat (Socket.io)

```
Add real-time messaging to Express.js + PostgreSQL app using Socket.io.

Database tables:
  channels (id, org_id, name, type[public/private/direct], created_by, created_at)
  channel_members (id, channel_id, user_id, joined_at)
  messages (id, channel_id, sender_id, content, type[text/file/image], file_url, is_edited, created_at)

Socket.io events:
  Client emits: join_channel, send_message, typing_start, typing_stop, message_edit, message_delete
  Server emits: new_message, user_typing, message_updated, message_deleted, user_online, user_offline

REST endpoints:
  GET  /channels
  POST /channels
  GET  /channels/:id/messages (paginated, limit 50)
  POST /channels/:id/members

JWT middleware for socket authentication.
Online status tracking with in-memory Map.

Give full working code.
```

---

## PROMPT 3 — Fayl yuklash

```
Add file upload system to Express.js corporate messenger backend.

Requirements:
- Multer for file handling
- Store files at /var/www/corpchat/uploads/
- Folders: uploads/images/, uploads/documents/, uploads/audio/
- Allowed: images (jpg,png,gif,webp), documents (pdf,docx,xlsx,txt), audio (mp3,ogg)
- Max size: images 10MB, documents 50MB, audio 20MB
- Unique filename: uuid + extension
- Thumbnail for images using sharp
- Endpoints:
  POST /files/upload
  GET  /files/:filename
  DELETE /files/:filename

Give full working code.
```

---

## PROMPT 4 — Admin Panel API

```
Add admin panel API to Express.js corporate messenger.

Super Admin endpoints:
  GET    /admin/stats
  GET    /admin/users?page=1&search=
  POST   /admin/users
  PUT    /admin/users/:id
  DELETE /admin/users/:id
  POST   /admin/users/:id/reset-password
  GET    /admin/organizations
  POST   /admin/organizations
  DELETE /admin/organizations/:id

Admin endpoints (own org only):
  GET  /admin/org/members
  POST /admin/org/members/invite
  PUT  /admin/org/members/:id/role
  GET  /admin/org/channels
  DELETE /admin/org/channels/:id

Middleware: requireSuperAdmin, requireAdmin
Admin log table: admin_logs (id, admin_id, action, target_type, target_id, created_at)
Log all admin actions automatically.

Give full working code.
```

---

## PROMPT 5 — Frontend React (3 TIL)

```
Create a React.js frontend for a corporate messenger (Telegram-like UI).

Tech: React 18, React Router v6, Axios, Socket.io-client, Zustand, CSS Modules

IMPORTANT - Multilanguage support (i18n):
Add language switcher in top header with 3 flags/buttons: UZ | RU | EN
All UI text must support 3 languages. Create translations object:

translations = {
  uz: {
    login: "Kirish", logout: "Chiqish", search: "Qidirish",
    channels: "Kanallar", directMessages: "Shaxsiy xabarlar",
    settings: "Sozlamalar", send: "Yuborish", typeMessage: "Xabar yozing...",
    files: "Fayllar", members: "A'zolar", online: "Onlayn", offline: "Oflayn",
    profile: "Profil", changePassword: "Parolni o'zgartirish",
    language: "Til", welcome: "Xush kelibsiz"
  },
  ru: {
    login: "Войти", logout: "Выйти", search: "Поиск",
    channels: "Каналы", directMessages: "Личные сообщения",
    settings: "Настройки", send: "Отправить", typeMessage: "Напишите сообщение...",
    files: "Файлы", members: "Участники", online: "Онлайн", offline: "Офлайн",
    profile: "Профиль", changePassword: "Изменить пароль",
    language: "Язык", welcome: "Добро пожаловать"
  },
  en: {
    login: "Login", logout: "Logout", search: "Search",
    channels: "Channels", directMessages: "Direct Messages",
    settings: "Settings", send: "Send", typeMessage: "Type a message...",
    files: "Files", members: "Members", online: "Online", offline: "Offline",
    profile: "Profile", changePassword: "Change Password",
    language: "Language", welcome: "Welcome"
  }
}

Language switcher saves to localStorage and updates user preferred_language in backend.

Pages:
1. LoginPage - email + password + language switcher top right
2. MainLayout - sidebar + chat + header with language switcher
3. Sidebar - channels list, direct messages, user avatar bottom
4. ChatArea - messages, typing indicator, file attach, send button
5. UserSettings - change name, avatar, password, language preference

Design: Clean blue and white, professional corporate.
Dark mode toggle in header.

Give full working code with folder structure.
```

---

## PROMPT 6 — Admin Panel Frontend (3 TIL)

```
Create React.js Admin Panel UI for corporate messenger.

Route: /admin (superadmin and admin only)

MULTILANGUAGE - same UZ/RU/EN switcher as main app, add admin translations:

adminTranslations = {
  uz: {
    dashboard: "Boshqaruv paneli", users: "Foydalanuvchilar",
    organizations: "Tashkilotlar", channels: "Kanallar",
    logs: "Jurnal", totalUsers: "Jami foydalanuvchilar",
    activeToday: "Bugun faol", messagesTotal: "Jami xabarlar",
    storage: "Saqlash joyi", createUser: "Foydalanuvchi qo'shish",
    editUser: "Tahrirlash", deleteUser: "O'chirish",
    resetPassword: "Parolni tiklash", ban: "Bloklash",
    role: "Rol", status: "Holat", active: "Faol", banned: "Bloklangan",
    superadmin: "Super Admin", admin: "Admin", user: "Foydalanuvchi"
  },
  ru: {
    dashboard: "Панель управления", users: "Пользователи",
    organizations: "Организации", channels: "Каналы",
    logs: "Журнал", totalUsers: "Всего пользователей",
    activeToday: "Активны сегодня", messagesTotal: "Всего сообщений",
    storage: "Хранилище", createUser: "Добавить пользователя",
    editUser: "Редактировать", deleteUser: "Удалить",
    resetPassword: "Сбросить пароль", ban: "Заблокировать",
    role: "Роль", status: "Статус", active: "Активен", banned: "Заблокирован",
    superadmin: "Супер Админ", admin: "Админ", user: "Пользователь"
  },
  en: {
    dashboard: "Dashboard", users: "Users",
    organizations: "Organizations", channels: "Channels",
    logs: "Logs", totalUsers: "Total Users",
    activeToday: "Active Today", messagesTotal: "Total Messages",
    storage: "Storage", createUser: "Add User",
    editUser: "Edit", deleteUser: "Delete",
    resetPassword: "Reset Password", ban: "Ban",
    role: "Role", status: "Status", active: "Active", banned: "Banned",
    superadmin: "Super Admin", admin: "Admin", user: "User"
  }
}

Pages:
1. Dashboard - stat cards + 7 day messages chart
2. Users - searchable table, create/edit modal, ban, reset password buttons
3. Organizations (superadmin only) - list, create new org
4. Channels - list with delete button
5. Admin Logs - who did what and when, table view

Design: White background, blue sidebar (#1a56db), clean tables, responsive.
Use Axios with JWT header for all requests.
Role-based menu: superadmin sees everything, admin sees only own org.

Give full working code.
```

---

## PROMPT 7 — Ubuntu Server Deploy

```
Write Ubuntu 22.04 deployment scripts for Node.js + React + PostgreSQL corporate messenger.

Provide these files with full content:

1. install.sh
   - Install Node.js 20, PostgreSQL 15, Nginx, PM2, Certbot
   - Create app directory /var/www/corpchat
   - Set permissions

2. PostgreSQL setup commands
   - Create database: corpchat_db
   - Create user: corpchat_user
   - Grant all privileges

3. Nginx config file
   - Domain: chat.company.local
   - Proxy /api and /socket.io to localhost:3001
   - Serve React build files at /
   - Gzip compression enabled

4. PM2 ecosystem.config.js
   - App name: corpchat-backend
   - Script: server.js
   - Auto restart on crash
   - Log files config

5. UFW firewall rules
   - Allow: 22 (SSH), 80 (HTTP), 443 (HTTPS)
   - Deny: everything else including port 3001

6. .env example file
   - PORT, DATABASE_URL, JWT_SECRET, JWT_REFRESH_SECRET
   - UPLOAD_PATH, MAX_FILE_SIZE
   - SMTP settings for email

7. Daily backup cron job
   - pg_dump every night at 02:00
   - Keep last 30 backups
   - Save to /var/backups/corpchat/

8. deploy.sh
   - git pull latest code
   - npm install
   - npm run build (React)
   - pm2 restart corpchat-backend

Internal network only, no public internet required.
Give all files ready to copy-paste.
```

---

## Promtlar jadvali

| # | Prompt | Natija |
|---|--------|--------|
| 1 | Backend + Auth | Server ishga tushadi, login mumkin |
| 2 | Socket.io Chat | Real-time xabar ishlaydi |
| 3 | Fayl yuklash | Rasm va hujjat yuborish |
| 4 | Admin API | Boshqaruv endpointlari tayyor |
| 5 | Frontend (3 til) | Chat UI — UZ, RU, EN |
| 6 | Admin Panel (3 til) | Boshqaruv paneli — UZ, RU, EN |
| 7 | Ubuntu Deploy | Serverga o'rnatish skriptlari |

---

## Default admin

```
Login:    admin@company.local
Parol:    admin0227
Rol:      superadmin
```

> ⚠️ Birinchi kirishdan keyin parolni o'zgartiring!

---

## Loyiha tuzilmasi

```
corpchat/
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── middleware/
│   │   ├── models/
│   │   └── socket/
│   ├── .env
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── store/
│   │   └── i18n/
│   └── package.json
└── README.md
```

---

## Eslatma

> Har bir promtni **alohida** Arena AI ga yuboring.  
> Natijani saqlang, keyin keyingi promtga o'ting.  
> Hammasi tayyor bo'lgach Prompt 7 bo'yicha serverga o'rnating.
