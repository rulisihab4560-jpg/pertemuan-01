# Lab Sheet Pertemuan 1 — Paradigma Pemrograman Berorientasi Objek

- **Nama:** Ruli Sihab
- **NIM:** 24.24.032834
- **Program Studi:** Pendidikan Teknologi Informasi
- **Fakultas:** Bahasa, Ilmu Pengetahuan, dan Teknologi
- **Universitas:** Universitas Muhammadiyah Palangkaraya

## 3 Perbedaan Gaya Prosedural vs OOP

1. **Pengorganisasian Data dan Perilaku:** Pada gaya prosedural, data disimpan terpisah dalam struktur array asosiatif dan diproses langsung oleh blok perulangan/fungsi di luar data. Pada gaya OOP, data (properti) dan perilaku (method seperti `info()`) dibungkus menjadi satu kesatuan di dalam `class Buku`.
2. **Keamanan Tipe dan Konsistensi Struktur Data:** Array asosiatif pada pendekatan prosedural rawan salah ketik nama *key* (misalnya `'judul'` atau `'tahun'`) tanpa terdeteksi sebelum dijalankan. Pada OOP, *constructor* dengan tipe data eksplisit (`string`, `int`) membantu menjaga konsistensi struktur setiap objek `Buku`.
3. **Kemudahan Pemeliharaan dan Pengembangan:** Jika aturan format keluaran atau validasi data buku berubah, gaya OOP cukup memperbarui method di dalam `class Buku` sehingga seluruh objek otomatis mengikuti aturan tersebut, sedangkan pada gaya prosedural perubahan berpotensi tersebar di banyak bagian kode yang mengakses array.
