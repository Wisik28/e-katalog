# Panduan Menjalankan Aplikasi E-Katalog

Panduan ini berisi langkah-langkah untuk menjalankan aplikasi **E-Katalog** menggunakan **Docker Compose** tanpa perlu menginstal Node.js, dependensi proyek, maupun database secara lokal. Seluruh kode dan dependensi aplikasi telah dibungkus ke dalam Docker Image di Docker Hub sehingga cukup dilakukan `pull` dan dijalankan.

## Arsitektur Layanan

| Layanan | Teknologi | Docker Image | Alamat Akses | 
| ----- | ----- | ----- | ----- | 
| **Frontend** | React (Next.js) | `agustinuswisik/ekatalog-frontend:v1` | `http://localhost:3000` | 
| **Backend** | Node.js | `agustinuswisik/ekatalog-backend:v1` | `http://localhost:5000` | 

*Catatan: Database menggunakan MongoDB Atlas dan penyimpanan gambar menggunakan Cloudinary yang konfigurasinya sudah disertakan pada file `docker-compose.yml`.*

## Prasyarat

1. **Docker Desktop** (Windows/macOS) atau **Docker Engine + Docker Compose v2** (Linux) sudah terpasang dan sedang berjalan.

2. Koneksi internet aktif (untuk mengunduh image dari Docker Hub serta mengakses MongoDB Atlas dan Cloudinary).

3. Port **`3000`** dan **`5000`** pada laptop tidak sedang digunakan oleh aplikasi lain.


## Cara Menjalankan Aplikasi

1. Simpan file `docker-compose.yml` yang telah diberikan ke dalam satu folder khusus (misalnya folder `e-katalog-demo`).

2. Buka **Terminal** / **PowerShell** / **Command Prompt**, lalu masuk ke folder tersebut:

   ```
   cd path/ke/folder/e-katalog-demo
   
   ```

3. *(Opsional — khusus Linux jika muncul error `permission denied` saat mengakses Docker)* Aktifkan izin grup Docker pada sesi terminal:

   ```
   newgrp docker
   
   ```

4. Unduh image aplikasi dari Docker Hub:

   ```
   docker compose pull
   
   ```

5. Jalankan seluruh layanan di latar belakang:

   ```
   docker compose up -d
   
   ```

6. Pastikan kedua container berstatus **Up** / **Running**:

   ```
   docker compose ps
   
   ```

## Mengakses Aplikasi

* **Aplikasi Web (Frontend):** Buka browser dan kunjungi **`http://localhost:3000`**

* **API Server (Backend):** Berjalan di **`http://localhost:5000`**


*(Halaman admin dapat diakses melalui **http://localhost:3000/admin/dashboard,** gunakan kredensial berikut:)*

* **Email Admin:** admin@gmail.com

* **Password Admin:** admin123

## Menghentikan Aplikasi

Setelah selesai meninjau aplikasi, jalankan perintah berikut di folder yang sama untuk menghentikan dan menghapus container:

```
docker compose down

```

Jika ingin sekaligus menghapus volume data upload sementara:

```
docker compose down -v

```

## Troubleshooting Singkat

* **Aplikasi tidak bisa diakses setelah `up -d`:** Tunggu 5–10 detik hingga server selesai inisialisasi, lalu periksa log container dengan:

  ```
  docker compose logs -f
  
  ```

* **Perintah `docker compose` tidak dikenali (Linux):** Pastikan plugin Docker Compose v2 sudah terpasang, atau coba gunakan `docker-compose` (dengan tanda hubung) pada instalasi Docker versi lama.