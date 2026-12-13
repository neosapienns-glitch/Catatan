# Buku Toko (PWA)

PWA hanya bisa dipasang dari alamat **https** (tidak bisa dari file yang dibuka langsung di HP).

## 1. Pasang ke hosting gratis (pilih salah satu)
- **Netlify Drop:** buka app.netlify.com/drop, lalu seret seluruh isi folder ini.
- **Cloudflare Pages / GitHub Pages:** unggah isi folder ini sebagai situs statis.

## 2. Pindahkan data lama
Data tersimpan per alamat situs, jadi data di file lama tidak ikut otomatis.
1. Di versi lama: Ringkasan > **Unduh cadangan**.
2. Di alamat PWA: Ringkasan > **Pulihkan cadangan** > pilih file tadi.

## 3. Pasang di HP
- **Android (Chrome):** tombol **Pasang aplikasi** di Ringkasan, atau menu ⋮ > Instal aplikasi.
- **iPhone (Safari):** Bagikan > **Tambah ke Layar Utama**. Data di aplikasi layar utama terpisah dari Safari, jadi pindahkan data lewat Unduh/Pulihkan cadangan.

## 4. Memperbarui aplikasi
Ganti index.html, naikkan angka versi `CACHE` di sw.js (misal buku-toko-v2), lalu unggah ulang.
