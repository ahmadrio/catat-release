# Kebijakan Privasi Catat

Terakhir diperbarui: 10 Desember 2026 (Catat 1.3)

Catat adalah aplikasi macOS untuk merekam meeting. Prinsipnya: **data Anda tetap di Mac Anda**, kecuali Anda sendiri menyalakan fitur yang mengirimnya ke layanan pilihan Anda.

## Data yang disimpan di Mac
- Audio meeting diubah menjadi transkrip secara offline. Rekaman audionya tidak disimpan.
- Transkrip, notulen, teks dari layar, dan (kalau dinyalakan) video rekaman layar disimpan di folder `Documents/Catat` di Mac Anda.
- API key Claude, API key Gemini, dan token login Google disimpan di Keychain macOS. Login Claude dan ChatGPT dikelola oleh aplikasi resmi masing-masing (Claude Code dan Codex); Catat tidak membaca atau menyimpan token login keduanya.

## Data yang dikirim keluar (hanya kalau Anda menyalakannya)
- **Notulen AI**: transkrip dan teks layar dikirim ke penyedia AI yang Anda pilih (Claude, Gemini, atau ChatGPT), memakai akun atau API key Anda sendiri.
- **Google Drive**: video rekaman diupload ke Google Drive Anda sendiri, di folder "Catat". Catat memakai izin `drive.file`, artinya Catat **hanya bisa melihat dan mengubah file yang dibuatnya sendiri**, bukan file lain di Drive Anda. Data dari Google hanya dipakai untuk mengupload video Anda, tidak dibagikan ke pihak lain, dan tidak dipakai untuk iklan atau melatih model AI.
- **Pembaruan**: Catat memeriksa versi terbaru ke GitHub (`api.github.com`). Tidak ada data pribadi yang dikirim.

Pengembang Catat tidak menjalankan server dan tidak menerima data Anda sama sekali.

## Menghapus data
- Hapus folder meeting di `Documents/Catat` untuk menghapus transkrip, notulen, dan video lokal.
- Klik **Putuskan** di Settings › Video & Drive untuk mencabut akses Google Drive. Akses juga bisa dicabut di https://myaccount.google.com/permissions.
- Hapus API key Claude atau Gemini di Settings › Notulen AI.

## Kontak
Pertanyaan tentang privasi: buka issue di https://github.com/ahmadrio/catat-release/issues.

Penggunaan informasi yang diterima dari Google API oleh Catat mematuhi [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), termasuk persyaratan Limited Use.
