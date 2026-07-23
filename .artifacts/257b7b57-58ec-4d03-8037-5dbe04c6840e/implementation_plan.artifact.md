# Implementasi Form Sederhana

Memodifikasi `GreetingScreen.kt` untuk menyertakan input tambahan untuk NIM/NIP dan menampilkan kedua data tersebut setelah disubmit.

## User Review Required

> [!NOTE]
> Perubahan ini akan menggantikan form "Sapa Aku" yang ada saat ini dengan form "Data Mahasiswa/Pegawai" yang lebih lengkap.

## Proposed Changes

### UI Components

#### [MODIFY] [GreetingScreen.kt](file:///C:/Users/arand/Pemrogaman/Github/HelloWord/app/src/main/java/com/example/helloworld/ui/GreetingScreen.kt)

- Update state variables: `name` menjadi `fullName`, tambahkan `idNumber` (untuk NIM/NIP).
- Tambahkan `OutlinedTextField` kedua untuk NIM/NIP.
- Ubah label dan teks pada Button menjadi "Submit".
- Perbarui `AnimatedVisibility` card untuk menampilkan Nama Lengkap dan NIM/NIP yang diinput.

## Verification Plan

### Manual Verification
- Jalankan aplikasi di emulator atau perangkat fisik.
- Masukkan Nama Lengkap.
- Masukkan NIM/NIP.
- Klik tombol Submit.
- Pastikan kedua data muncul dengan benar di bagian bawah form.
- Pastikan tombol Submit dinonaktifkan jika salah satu field kosong.
