# Walkthrough - Implementasi Form Sederhana

Saya telah berhasil memodifikasi aplikasi Hello World menjadi sebuah form sederhana sesuai dengan instruksi Tugas Minggu 1.

## Perubahan yang Dilakukan

### 1. Modifikasi UI di `GreetingScreen.kt`
- Mengubah state `name` menjadi `fullName`.
- Menambahkan state `idNumber` untuk menampung input NIM/NIP.
- Mengubah state `isGreeted` menjadi `isSubmitted`.
- Menambahkan field input kedua menggunakan `OutlinedTextField`.
- Memperbarui logic pada Button Submit agar hanya aktif jika kedua field terisi.
- Memperbarui tampilan hasil (Result Card) untuk menampilkan kedua informasi tersebut.

### 2. Update Dokumentasi
- Memperbarui [README.md](file:///C:/Users/arand/Pemrogaman/Github/HelloWord/README.md) dengan mencentang daftar tugas yang telah selesai.
- Menambahkan screenshot hasil implementasi ke dalam README.

## Hasil Akhir
Aplikasi sekarang memiliki form input untuk Nama Lengkap dan NIM/NIP. Setelah menekan tombol "Submit Data", informasi tersebut akan ditampilkan dalam sebuah kartu di bagian bawah form dengan animasi.

![Hasil Implementasi](file:///C:/Users/arand/Pemrogaman/Github/HelloWord/img.png)
