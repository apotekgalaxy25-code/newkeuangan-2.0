# Keuangan Keluarga (Android + Web)

Struktur:
- `www/index.html` : seluruh aplikasi (satu file)
- `.github/workflows/android.yml` : membuat APK otomatis di GitHub
- `netlify.toml` : konfigurasi hosting web di Netlify
- `resources/icons/` : ikon aplikasi Android (otomatis dipasang saat build). Ganti isinya untuk mengubah ikon
- `admin-private/` : **Admin Generator kode aktivasi. JANGAN di-upload** (sudah masuk .gitignore)

## 1. GitHub -> APK otomatis
1. Buat repository baru di GitHub (boleh Private), lalu upload isi folder ini
   (kecuali `admin-private`).
2. Buka tab **Actions** -> workflow **Build APK Android** berjalan otomatis (±5-8 menit).
3. Setelah hijau, buka run tersebut -> bagian **Artifacts** -> unduh `keuangan-keluarga-apk` (zip berisi `keuangan-keluarga.apk`).
4. Kirim APK ke HP lalu install (izinkan "install dari sumber tidak dikenal").
   Untuk rilis permanen: buat tag, mis. `v1.0.0`, APK otomatis muncul di tab **Releases**.

## 2. Netlify -> versi web
1. Netlify -> **Add new site -> Import an existing project -> GitHub** -> pilih repository.
2. Build command: kosongkan. Publish directory: `www` (sudah diatur di `netlify.toml`).
3. Deploy. Aplikasi bisa dibuka di browser dan di-"Add to Home screen".

## Fitur Catatan
Tab **Catatan** (di sebelah Laporan): catatan teks atau daftar centang, warna, sematkan, cari, dan **Export Excel** (semua catatan atau satu catatan). Ikut tersimpan di Backup.
Di editor: simpan **Word (.docx)** / Excel, kirim ke **WhatsApp** (teks atau file Word), dan kunci catatan dengan **kata sandi** (enkripsi AES-256; jika sandi lupa, catatan terkunci tidak bisa dipulihkan).

## 3. Alur penjualan langganan
Paket: 1 Bulan Rp 15.000, 1 Tahun Rp 150.000, Selamanya Rp 250.000 (ubah harga dengan mencari "250.000" / `rp:250000` di `www/index.html` dan generator).
1. Pelanggan install, pakai trial 7 hari, lalu pilih paket di tab **Langganan** (chat WhatsApp ke 0857-5255-7857).
2. Pelanggan menyalin **ID Perangkat** dan mengirimnya ke admin.
3. Setelah membayar, buka `admin-private/admin-generator-kode.html` di HP/PC admin,
   tempel ID, pilih paket, tekan **Buat kode**, kirim kode lewat WhatsApp.
4. Pelanggan memasukkan kode di tab Langganan -> aktif.

## Catatan keamanan
Pengecekan lisensi berjalan di sisi aplikasi (offline), jadi cocok untuk skala kecil.
Pengguna yang ahli bisa mengakali (mis. membaca kode sumber). Untuk perlindungan kuat,
gunakan server lisensi. Ganti `LIC_S` (rahasia) di `www/index.html` dan
`admin-private/admin-generator-kode.html` dengan teks acak baru SEBELUM dirilis ke publik;
keduanya harus sama persis.
