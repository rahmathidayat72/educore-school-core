# 🏫 EduCore: School Information System (Fullstack)

> **English summary:** A full-stack school information system. The backend is a RESTful API written in native Go with PostgreSQL, JWT authentication, and CORS middleware. The frontend is a Vue 3 single-page app (Vite, Bootstrap 5, Pinia, Vue Router) with a public site and an admin dashboard for users, teachers, classes, students, and subjects.

Proyek ini terdiri dari dua bagian:
- **`backend/`**: RESTful API Go Native + PostgreSQL dengan autentikasi JWT dan CORS middleware.
- **`frontend/`**: Single Page Application (SPA) berbasis Vue 3 + Vite + Bootstrap 5 + Pinia + Vue Router.

---

## 📁 Struktur Direktori

```text
educore-school-core/
├── backend/          # Server Go Native (Port 8080)
│   ├── config/       # Database & Env Loader
│   ├── features/     # Modul Auth, Users, Guru, Kelas, Siswa, Mapel
│   ├── helper/       # Middleware JWT, CORS, Logging, Response
│   ├── migrations/   # Migrasi database (SQL up/down)
│   ├── router/       # Router Endpoint
│   ├── bruno/        # Koleksi API Test untuk Bruno
│   └── main.go       # Entry Point
│
└── frontend/         # Web Portal & Dashboard Vue 3 (Port 5173)
    ├── src/
    │   ├── api/      # Axios Client & Service Modul
    │   ├── stores/   # Pinia Auth Store
    │   ├── router/   # Vue Router & Navigation Guards
    │   ├── views/    # Halaman Publik, Login, & Dashboard Admin
    │   └── components/
    └── package.json
```

---

## 🚀 Cara Menjalankan

### 0. Clone repository
```bash
git clone https://github.com/rahmathidayat72/educore-school-core.git
cd educore-school-core
```

### 1. Jalankan Backend (Terminal 1)
```bash
cd backend
# buat file .env berisi konfigurasi database & JWT (lihat backend/README.md)
go run main.go
```
*Backend akan berjalan di `http://localhost:8080`*

### 2. Jalankan Frontend (Terminal 2)
```bash
cd frontend
npm install
npm run dev
```
*Frontend akan berjalan di `http://localhost:5173`*

---

## 🔐 Akun Default untuk Login (development)

- **Email**: `admin@sekolah.id`
- **Password**: `adminpassword`
- **Role**: `admin`

> Akun ini hanya untuk pengembangan lokal. Ganti password sebelum aplikasi dipakai di server.
