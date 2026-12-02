# PJOK Guru SMP – Aplikasi Perangkat Ajar (oleh MHRN_KI)

Aplikasi web (PWA) satu file untuk guru PJOK SMP. Struktur: `www/` berisi aplikasi; `.github/workflows/` berisi deploy dan pembuat APK.

## 1. Pasang di GitHub Pages (paling cepat)
1. Buat repositori baru di github.com, unggah seluruh isi paket ini (termasuk folder `.github`).
2. Settings → Pages → Source: **GitHub Actions**.
3. Setiap push ke `main` akan men-deploy `www/`. Buka alamat `https://USERNAME.github.io/NAMA-REPO/`.
4. Di Chrome Android: menu ⋮ → **Tambahkan ke layar utama** (terpasang seperti aplikasi, bisa offline).

## 2. Buat file APK
Cara A (otomatis, Capacitor): tab **Actions** → **Build APK** → Run workflow. Setelah selesai, unduh `PJOK-Guru-SMP-apk` dari bagian Artifacts (APK debug, aktifkan "pasang dari sumber tidak dikenal" di HP). Alur ini belum diuji dari sisi saya; bila gagal, salin pesan error Actions untuk diperbaiki.
Cara B (tanpa kode): buka pwabuilder.com, masukkan alamat GitHub Pages, pilih Android.

## Catatan
- Data tersimpan di penyimpanan peramban/HP masing-masing (tidak ada server). Lakukan cadangan berkala bila perlu.
- Ekspor Excel memakai pustaka SheetJS dari CDN; agar Excel jalan offline, unduh `xlsx.full.min.js` ke `www/` dan ubah `src` di `index.html`.
- Untuk APK rilis (Play Store) diperlukan penandatanganan kunci sendiri.
