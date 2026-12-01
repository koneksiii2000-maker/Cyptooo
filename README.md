# Crypto Teknikal — Android 15

Aplikasi Android berbasis WebView dengan dashboard pasar crypto real-time dan sinyal teknikal berbasis aturan.

## Fitur
- Harga real-time BTC, ETH, SOL, XRP, DOGE melalui Binance public WebSocket.
- Candle 15 menit dari Binance REST API.
- EMA 9/21, RSI 14, MACD sederhana, pemeriksaan volume.
- Skor indikator 0–100 dan label BUY / SELL / WAIT.
- Kalkulasi level referensi Entry, SL, TP1, TP2.
- Build APK otomatis lewat GitHub Actions.

## Cara build APK lewat HP
1. Buat repository baru di GitHub, misalnya `crypto-teknikal-android`.
2. Upload seluruh isi folder proyek ini ke repository (bukan folder ZIP-nya).
3. Buka tab **Actions** di repository.
4. Pilih workflow **Build Crypto Teknikal APK**.
5. Tekan **Run workflow** bila belum berjalan otomatis.
6. Tunggu sampai job selesai dengan tanda hijau.
7. Buka hasil run, bagian **Artifacts**, unduh `Crypto-Teknikal-Android15-APK`.
8. Ekstrak ZIP artifact dan instal `app-debug.apk` di Android.

## Persyaratan
- Android 6.0+ (minSdk 23); ditargetkan untuk Android 15 (targetSdk 35).
- Koneksi internet.
- Akses ke endpoint publik Binance (`api.binance.com` dan `stream.binance.com`).

## Catatan penting
- Aplikasi ini hanya membaca data pasar publik. Tidak ada koneksi akun exchange, deposit, withdraw, atau order trading.
- BUY / SELL / WAIT adalah sinyal rule-based dari EMA, RSI, MACD, dan volume; bukan AI, bukan kepastian arah harga, dan bukan jaminan profit.
- Entry/SL/TP adalah level ilustratif berdasarkan harga saat analisis. Periksa spread, biaya, likuiditas, timeframe, dan risiko sebelum mengambil keputusan.
- Data Binance dapat tidak tersedia atau dibatasi di sebagian jaringan/wilayah. Jika koneksi gagal, dashboard akan menampilkan status gangguan.
- APK dari workflow ini adalah debug build untuk pengujian. Untuk distribusi publik, buat release build yang ditandatangani dengan keystore aman.
