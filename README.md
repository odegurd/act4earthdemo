# 🌿 Act4Earth — Backend + Database Setup

## Cara Menjalankan

### 1. Pastikan Node.js sudah terinstall
```bash
node --version   # butuh v16+
npm --version
```

### 2. Install dependencies
```bash
cd act4earth
npm install
```

### 3. Jalankan server
```bash
npm start
```
Server berjalan di: **http://localhost:3000**

---

## Akun Demo (otomatis dibuat saat pertama kali)

| Role  | Username | Password   |
|-------|----------|------------|
| Admin | admin    | admin123   |
| Siswa | budi     | budi123    |

---

## Struktur Folder
```
act4earth/
├── server.js          ← Express server & semua API routes
├── db.js              ← Inisialisasi database (NeDB)
├── middleware.js       ← Auth JWT middleware
├── .env               ← Konfigurasi PORT & JWT_SECRET
├── package.json
├── data/              ← File database (auto-created)
│   ├── users.db
│   ├── activities.db
│   ├── reports.db
│   ├── rewards.db
│   ├── rewardClaims.db
│   ├── notifications.db
│   └── levelUpBatches.db
└── public/
    └── index.html     ← Frontend (responsive desktop & mobile)
```

---

## API Endpoints

### Auth
| Method | Path            | Keterangan         |
|--------|-----------------|-------------------|
| POST   | /api/register   | Daftar akun baru  |
| POST   | /api/login      | Login             |
| GET    | /api/me         | Info user login   |

### Aktivitas
| Method | Path                    | Role  |
|--------|-------------------------|-------|
| GET    | /api/activities         | All   |
| POST   | /api/activities         | Admin |
| PUT    | /api/activities/:id     | Admin |
| DELETE | /api/activities/:id     | Admin |

### Laporan
| Method | Path                        | Role  |
|--------|-----------------------------|-------|
| GET    | /api/reports                | All   |
| POST   | /api/reports (multipart)    | Siswa |
| PUT    | /api/reports/:id/verify     | Admin |

### Hadiah
| Method | Path                    | Role  |
|--------|-------------------------|-------|
| GET    | /api/rewards            | All   |
| POST   | /api/rewards (multipart)| Admin |
| PUT    | /api/rewards/:id        | Admin |
| DELETE | /api/rewards/:id        | Admin |

### Klaim Hadiah
| Method | Path                    | Role  |
|--------|-------------------------|-------|
| GET    | /api/claims             | All   |
| POST   | /api/claims             | Siswa |
| PUT    | /api/claims/:id/verify  | Admin |

### Batch Level Up
| Method | Path                       | Role  |
|--------|----------------------------|-------|
| GET    | /api/batches               | Admin |
| POST   | /api/batches (multipart)   | Admin |
| PUT    | /api/batches/:id           | Admin |
| POST   | /api/batches/:id/process   | Admin |
| DELETE | /api/batches/:id           | Admin |

### Notifikasi
| Method | Path                           | Role  |
|--------|--------------------------------|-------|
| GET    | /api/notifications             | All   |
| PUT    | /api/notifications/read-all    | All   |

### Data Siswa (Admin)
| Method | Path           | Role  |
|--------|----------------|-------|
| GET    | /api/students  | Admin |

---

## Database
Menggunakan **NeDB** (embedded NoSQL, pure JavaScript, tidak perlu instalasi terpisah).
Data tersimpan di folder `data/` sebagai file `.db` (format JSON per baris).

## Auth
Menggunakan **JWT** (JSON Web Token) — token disimpan di `localStorage` browser.
Token berlaku 7 hari.
