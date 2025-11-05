# Latihan Frontend: CRUD & Autentikasi dengan React.js

Project ini merupakan latihan pembuatan **frontend** menggunakan **React.js** yang terhubung dengan **backend Node.js + Express.js**.  
Aplikasi ini memiliki fitur:

- Register & Login (Autentikasi dengan JWT)
- Halaman Dashboard (hanya bisa diakses jika sudah login)
- CRUD Data Items (Tambah, Edit, Hapus, Tampilkan)
- Proteksi Route (Private Route)
- UI menggunakan **React-Bootstrap**

---

## 🚀 Teknologi yang Digunakan

| Bagian | Teknologi |
|-------|-----------|
| Frontend | React.js, React Router DOM, Axios, React-Bootstrap, Bootstrap |
| Backend | Node.js, Express.js, PostgreSQL, JWT, bcryptjs |
| Database | PostgreSQL |

---

## 📂 Struktur Folder Utama

```

src/
├── api/
│   └── api.js
├── components/
│   ├── Navbar.js
│   ├── PrivateRoute.js
│   └── FormModal.js
├── pages/
│   ├── Login.js
│   ├── Register.js
│   ├── Dashboard.js
│   └── NotFound.js
├── App.js
└── index.js

```

---

## 🔗 Backend yang Digunakan

Frontend ini terhubung dengan **backend pada repository berikut**:

```
[https://github.com/anisamalia2/backend_user_items](https://github.com/anisamalia2/backend-user-items)
```

> Backend tersebut merupakan **versi pengembangan dari repository sebelumnya (`user_management_api`)**,  
> dengan penambahan:
> - Tabel `items`
> - Controller `itemController.js`
> - Routing `/api/items`
> - CRUD Items terkait user login

---

## 🌐 Dokumentasi API (Postman Collection)

Dokumentasi API dapat diakses di sini:

```

[https://documenter.getpostman.com/view/49159863/2sB3Wqufcn](https://documenter.getpostman.com/view/49159863/2sB3Wqufcn)
```

---

## ⚙️ Cara Menjalankan Frontend

### 1. Clone Repository

```bash
git clone https://github.com/anisamalia2/latihan_frontend.git
cd latihan_frontend
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Jalankan Aplikasi

```bash
npm start
```

Aplikasi akan berjalan di:

```
http://localhost:3000
```

---

## 🗝️ Pastikan Backend Berjalan Terlebih Dahulu

Masuk ke folder backend:

```bash
cd backend_user_items
npm install
npm run dev
```

Backend berjalan di:

```
http://localhost:5000
```

---

## ✨ Fitur yang Berhasil Diimplementasikan

| Fitur                      | Status |
| -------------------------- | ------ |
| Register User              | ✅      |
| Login + JWT                | ✅      |
| Proteksi Halaman Dashboard | ✅      |
| Tampilkan Data Items User  | ✅      |
| Tambah Data                | ✅      |
| Edit Data                  | ✅      |
| Hapus Data                 | ✅      |
| CRUD via Modal             | ✅      |

---
