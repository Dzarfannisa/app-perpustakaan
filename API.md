# Dokumentasi REST API — Sistem Perpustakaan (`app-perpustakaan`)

- **Base URL:** `http://127.0.0.1:8000/api`
- **Headers Wajib:**
  - `Accept: application/json`
  - `Content-Type: application/json` *(digunakan saat mengirim request body JSON)*
 
## Daftar Endpoint

| No | Method | Endpoint | Keterangan |
| :--- | :--- | :--- | :--- |
| 1 | `GET` | `/api/books` | Mengambil daftar data buku (mendukung filter & pagination) |
| 2 | `POST` | `/api/books` | Menambahkan data buku baru |
| 3 | `GET` | `/api/books/{id}` | Mengambil detail data satu buku |
| 4 | `PUT` / `PATCH` | `/api/books/{id}` | Memperbarui data buku |
| 5 | `DELETE` | `/api/books/{id}` | Menghapus data buku |
| 6 | `GET` | `/api/members` | Mengambil daftar data anggota |
| 7 | `GET` | `/api/members/{id}` | Mengambil detail data satu anggota |
| 8 | `GET` | `/api/loans` | Mengambil daftar data peminjaman |
| 9 | `POST` | `/api/loans` | Membuat data peminjaman baru |
| 10 | `PUT` | `/api/loans/{id}/kembalikan` | Memproses pengembalian buku |
| 11 | `GET` | `/api/stats` | Mengambil statistik ringkas perpustakaan |

## Contoh Request & Response (Hasil Uji Postman)

### 1. Sukses (`200 OK`) — `GET /api/stats`
- **Method & URL:** `GET http://127.0.0.1:8000/api/stats`
- **Headers:** `Accept: application/json`
- **Response (`200 OK`):**
```json
{
  "total_buku": 1,
  "total_anggota": 0,
  "peminjaman_aktif": 0
}