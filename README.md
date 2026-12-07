# E-Katalog (Vivien's Store) — Panduan Build & Menjalankan dengan Docker Compose

Panduan ini berisi langkah-langkah lengkap untuk melakukan **clone, build, dan menjalankan** aplikasi **E-Katalog** di perangkat lain menggunakan **Docker** dan **Docker Compose** tanpa perlu menginstal Node.js secara lokal.

---

## Arsitektur Layanan & Struktur File Docker

| Layanan | Teknologi | Direktori Build | Port |
| --- | --- | --- | --- |
| **Frontend** | Next.js 16 (React 19) | `./frontend` | `http://localhost:3000` |
| **Backend** | Express 5 (Node.js 20) | `./backend` | `http://localhost:5000` |

* **Database:** MongoDB Atlas (koneksi dikonfigurasi lewat `MONGODB_URI`).
* **Storage Gambar:** Cloudinary (dikonfigurasi lewat `CLOUDINARY_*`).

File Docker inti di proyek ini:

* `backend/Dockerfile` — Resep build image backend (`node:20-alpine`).
* `frontend/Dockerfile` — Resep multi-stage build image frontend Next.js (`builder` -> `runner`).
* `backend/.dockerignore` & `frontend/.dockerignore` — Mengecualikan `node_modules`, `.env`, `.next`, `.git`, dan log agar tidak masuk ke build context/image.
* `docker-compose.build.yml` — Konfigurasi build (dan tag image) untuk keperluan membangun/mem-push image ke registry.
* `docker-compose.yml` *(di-ignore oleh `.gitignore`)* — Konfigurasi lengkap untuk build sekaligus menjalankan container, port, environment variable, volume, dan network.

---

## Prasyarat di Perangkat Baru

1. **Git** sudah terpasang.
2. **Docker Desktop** (Windows/macOS) atau **Docker Engine + Docker Compose v2** (Linux) sudah terpasang dan berjalan.
3. **Koneksi internet aktif** saat build dan runtime, untuk:
   * Mengunduh base image `node:20-alpine` dan paket `npm` (`npm ci`).
   * Mengakses MongoDB Atlas dan Cloudinary saat aplikasi berjalan.
4. **Port `3000` dan `5000` tidak sedang dipakai** oleh proses lain.

---

## Cara Build & Menjalankan di Perangkat Lain

### 1. Siapkan File `docker-compose.yml`

Karena `docker-compose.yml` berisi kredensial sensitif (`MONGODB_URI`, `JWT_SECRET`, dan API key Cloudinary), file ini sengaja di-ignore oleh `.gitignore` dan **tidak ikut ter-upload ke GitHub**.

Di perangkat baru, salin file `docker-compose-example.yml` secara privat dari perangkat utama **kemudian** rename file tersebut menjadi `docker-compose.yml` di folder root proyek (`e-katalog/docker-compose.yml`).


### 2. *(Khusus Linux)* Pastikan Izin Docker Aktif

Jika muncul error `permission denied` terhadap `/var/run/docker.sock`:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

### 3. Build Image & Jalankan Container

Jalankan perintah berikut dari root folder proyek (`e-katalog/`):

```bash
docker compose up -d --build
```

Atau jika ingin melakukan tahap build secara terpisah terlebih dahulu:

```bash
docker compose up -d
```

*(Opsional)* Jika hanya ingin mem-build image bertag untuk push ke Docker Hub menggunakan `docker-compose.build.yml`:

```bash
docker compose -f docker-compose.build.yml build
```

### 4. Verifikasi Status & Log

Pastikan kedua container berjalan normal:

```bash
docker compose ps
docker compose logs -f
```

Jika backend berhasil terhubung ke database, log backend akan menampilkan:

```text
Server is running on port 5000
MongoDB Connected: ...
```

---

## Mengakses & Menghentikan Aplikasi

* **Katalog User (Frontend):** `http://localhost:3000`
* **Halaman Admin:** `http://localhost:3000/admin/dashboard` *username: admin@gmail.com; password: admin123 ATAU (login dengan akun admin yang terdaftar di MongoDB; jika menggunakan database baru/kosong, buat akun admin lewat `node backend/src/scripts/seedAdmin.js`)*
* **API Backend:** `http://localhost:5000`

Untuk menghentikan container:

```bash
docker compose down
```

Untuk menghentikan container sekaligus menghapus volume `backend_uploads`:

```bash
docker compose down -v
```

---