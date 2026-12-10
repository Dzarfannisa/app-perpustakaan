# Dokumentasi REST API — Sistem Perpustakaan (`app-perpustakaan`)

- **Base URL:** `http://127.0.0.1:8000/api`
- **Headers Wajib:**
  - `Accept: application/json`
  - `Content-Type: application/json` *(digunakan saat mengirim request body JSON)*

## Daftar 11 Endpoint & Ringkasan Response

| Method | URL | Body (jika ada) | Contoh Response |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/books` | - | `200 OK` — mengembalikan `{"data": [{"id": 2, "judul": null, ...}]}`[cite: 3] |
| `POST` | `/api/books` | JSON data buku (atau `{}` untuk uji validasi) | Sukses: `201 Created` (data buku baru); Gagal: `422 Unprocessable Content` (`{"message": "The title field is required. (and 1 more error)", ...}`)[cite: 5] |
| `GET` | `/api/books/{id}` | - | Sukses: `200 OK` (detail buku); Tidak ada: `404 Not Found` |
| `PUT` | `/api/books/{id}` | JSON data buku yang diperbarui | Sukses: `200 OK` (data buku terupdate); Gagal validasi: `422 Unprocessable Content` |
| `DELETE` | `/api/books/{id}` | - | Sukses: `200 OK` (`{"message": "Buku berhasil dihapus."}`); Tidak ada: `404 Not Found` |
| `GET` | `/api/members` | - | Sukses: `200 OK` (daftar anggota terpaginasi) |
| `GET` | `/api/members/{id}` | - | Sukses: `200 OK` (detail anggota); Tidak ada: `404 Not Found` |
| `GET` | `/api/loans` | - | Sukses: `200 OK` (daftar peminjaman beserta `member`, `petugas`, dan `books`) |
| `POST` | `/api/loans` | `{"member_id": ..., "user_id": ..., "tanggal_pinjam": "...", "tanggal_kembali": "...", "book_ids": [...]}` | Sukses: `201 Created` (`status: "dipinjam"`); Gagal validasi: `422 Unprocessable Content` |
| `PUT` | `/api/loans/{id}/kembalikan` | - | Sukses: `200 OK` (`status: "dikembalikan"`, `tanggal_dikembalikan` terisi) |
| `GET` | `/api/stats` | - | `200 OK` — `{"total_buku":1,"total_anggota":0,"peminjaman_aktif":0}`[cite: 2] |

## Potongan JSON Asli dari Hasil Uji Postman

### 1. `GET /api/stats` — `200 OK`
```json
{"total_buku":1,"total_anggota":0,"peminjaman_aktif":0}
```[cite: 2]

### 2. `GET /api/books` — `200 OK`
```json
{
  "data": [
    {
      "id": 2,
      "judul": null,
      "penulis": null,
      "penerbit": null,
      "tahun_terbit": null,
      "isbn": null,
      "stok": null,
      "sampul": null,
      "category": {
        "id": null,
        "nama_kategori": null
      }
    }
  ]
}
```[cite: 3]

### 3. `POST /api/books` (Body `{}`) — `422 Unprocessable Content`
```json
{
  "message": "The title field is required. (and 1 more error)",
  "errors": {
    "title": [
      "The title field is required."
    ],
    "author": [
      "The author field is required."
    ]
  }
}
```[cite: 5]