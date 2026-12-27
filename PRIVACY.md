# Kebijakan Privasi Catat

Terakhir diperbarui: 27 Desember 2026 (Catat 1.6)

Catat adalah aplikasi macOS untuk merekam meeting. Prinsipnya: **data Anda tetap di Mac Anda**, kecuali Anda sendiri menyalakan fitur yang mengirimnya ke layanan pilihan Anda.

## Data yang disimpan di Mac
- Audio meeting diubah menjadi transkrip di Mac Anda dan tidak pernah dikirim ke mana pun.
- Sejak Catat 1.6, rekaman audionya disimpan di Mac supaya bisa diputar ulang dan tidak hilang kalau Catat berhenti mendadak. Audio dihapus otomatis setelah 30 hari. Lamanya bisa diubah di Pengaturan › Umum. Sebelum versi 1.6, audio tidak disimpan.
- Transkrip, notulen, teks dari layar, dan (kalau dinyalakan) video rekaman layar disimpan di folder `Documents/Catat` di Mac Anda.
- API key Claude, API key Gemini, dan token login Google disimpan di Keychain macOS. Login Claude dan ChatGPT dikelola oleh aplikasi resmi masing-masing (Claude Code dan Codex); Catat tidak membaca atau menyimpan token login keduanya.

## Koneksi ke luar
Notulen AI dan Google Drive hanya mengirim data kalau Anda memakainya.

- **Notulen AI**: teks dikirim ke penyedia AI yang Anda pilih (Claude, Gemini, atau ChatGPT), memakai akun atau API key Anda sendiri. Isinya transkrip, judul meeting, nama Anda, serta nama dan istilah tim yang Anda isi. Teks layar ikut dikirim kalau Anda menyalakannya. Teks ini juga dipakai untuk mengenali nama dan membetulkan transkrip. Audio dan video tidak ikut dikirim.
- **Google Drive**: video rekaman diunggah ke Google Drive Anda sendiri, di folder "Catat". Catat memakai izin `drive.file`, artinya Catat **hanya bisa melihat dan mengubah file yang dibuatnya sendiri**, bukan file lain di Drive Anda. Data dari Google hanya dipakai untuk mengunggah video Anda, tidak dibagikan ke pihak lain, dan tidak dipakai untuk iklan atau melatih model AI.
- **Pembaruan**: Catat memeriksa versi terbaru ke GitHub (`api.github.com`) sekali sehari dan mengunduhnya dari sana. Tidak ada data meeting yang dikirim. Bisa dimatikan di Pengaturan › Tentang.
- **Model transkripsi**: diunduh sekali dari Hugging Face saat Catat pertama dipakai.
- **Link donasi**: hanya membuka halaman Saweria atau Ko-fi di browser. Catat tidak mengirim apa pun ke sana.

Pengembang Catat tidak menjalankan server dan tidak menerima data Anda sama sekali.

## Menghapus data
- Hapus folder meeting di `Documents/Catat` untuk menghapus audio, transkrip, notulen, dan video di Mac.
- Klik **Putuskan Google Drive** di Pengaturan › Video & Drive untuk mencabut akses Google Drive. Akses juga bisa dicabut di https://myaccount.google.com/permissions.
- Klik **Hapus API key** di Pengaturan › Notulen AI untuk menghapus API key Claude atau Gemini.

## Kontak
Pertanyaan tentang privasi: buka issue di https://github.com/ahmadrio/catat-release/issues.

Penggunaan informasi yang diterima dari Google API oleh Catat mematuhi [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), termasuk persyaratan Limited Use.
