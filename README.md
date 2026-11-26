# DeepCore A — Starter Android

Warna: hitam + hijau neon. Tahap 1 berisi antarmuka dan chat demo lokal.

## Cara membangun APK hanya dengan HP

1. Ekstrak ZIP ini.
2. Buat akun / masuk ke GitHub melalui browser.
3. Buat repository baru bernama `deepcore-a`.
4. Upload seluruh isi folder proyek ini ke repository (termasuk folder `.github`).
5. Buka tab **Actions** pada repository.
6. Pilih workflow **Build DeepCore A APK** lalu tekan **Run workflow**.
7. Tunggu sampai selesai. Buka hasil run, bagian **Artifacts**, unduh `DeepCore-A-APK`.
8. Ekstrak hasil unduhan bila perlu, lalu instal `app-release.apk`.

## Catatan penting

- Tahap ini baru antarmuka. Pesan balasan masih demo, belum terhubung ke model AI.
- Jangan masukkan API key ke aplikasi Android. Pada tahap berikutnya, kunci disimpan di backend.
- GitHub Actions dapat memiliki batas pemakaian gratis sesuai jenis akun dan kuota GitHub.
