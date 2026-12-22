# Trade Profit AI — APK/AAB Android v1.7

APK dibuat dari ZIP web app Advanced Trading Bot (Next.js + PostgreSQL).
Logika analisis, strategi, dan paper trading tidak diubah; yang diganti hanya
lapisan server agar bisa jalan langsung di HP.

## v1.7
- Footer tetap paling bawah layar (di atas Banner AdMob) berisi dua tombol
  besar Buy Me a Coffee dan More Tools, plus tombol yang sama di bagian
  paling bawah halaman. Kode/tautan iklan tertanam native dan tidak terlihat
  di tampilan; klik hanya membuka iklan sponsor di browser eksternal.
  AdMob Banner/Interstitial tidak dihapus/diubah. Build manual:
  android/build-manual-v17.py (perlu java di PATH dan bundletool-all jar).

## v1.6
- Dua direct link iklan tertanam tersembunyi: tombol Iklan/Sponsor di panel
  Iklan dan Buy Me a Coffee di paling bawah halaman.

## v1.5
- Kode iklan tidak lagi terlihat di aplikasi: panel iklan hanya menampilkan
  status Iklan Aktif dan tombol Tes Interstitial, tanpa kolom kode apa pun.
  Kode iklan tetap tertanam di dalam aplikasi (Banner dan Interstitial
  bawaan tetap jalan), simpanan kode lama di HP dibersihkan otomatis, dan
  kode tidak bisa diganti dari tampilan. Build manual:
  android/build-manual-v15.py

## v1.4
- Koreksi AdMob: unit pertama pengguna terpasang sebagai Banner bawaan dan
  unit kedua sebagai Interstitial bawaan (di v1.3 Banner bawaan keliru
  memakai App ID dan Interstitial belum terisi). Panel Monetisasi terisi
  keduanya; simpanan lama yang salah otomatis diganti bawaan. Interstitial
  hanya dari tombol Tes Interstitial, sekali per 3 menit, bukan saat
  order/alert. Build manual: android/build-manual-v14.py

## v1.3
- Google Mobile Ads SDK 23.6.0 terpasang dengan AdMob App ID pengguna di
  AndroidManifest. Unit yang dikirim pengguna dipakai sebagai Banner bawaan
  di bagian bawah layar; panel Monetisasi untuk melihat/mengganti Banner dan
  menambah Interstitial. Interstitial hanya tampil dari tombol Tes
  Interstitial di panel Monetisasi (momen aman, bukan saat order/alert),
  dibatasi sekali per 3 menit. Kegagalan iklan tidak menghentikan aplikasi.
  Bila jenis unit sebenarnya berbeda, tukar posisinya di panel Monetisasi.
- Izin iklan AD_ID/AdServices dari SDK; deklarasikan mengandung iklan dan
  Data Safety (ID iklan dibagikan ke Google) di Play Console, jangan
  targetkan anak/keluarga. app-ads.txt tetap unggah ke root domain pengembang.
- Ukuran APK naik karena SDK iklan. Build manual: android/build-manual-v13.py

## v1.2
- Panel API Key Bursa yang jelas di halaman utama + tombol API Key di header
  (sebelumnya tombol Demo/Real tersembunyi di layar HP kecil dan panel hanya
  muncul lewat modal). Kartu Binance/Bybit/OKX/Bitget dengan status key,
  tombol Isi API Key, Simpan API Key, Tes Koneksi, Hapus Key, Berhenti Darurat.
- Panel Monetisasi AdMob: file app-ads.txt siap unggah ke root domain
  pengembang; kolom AdMob App ID + ad unit Banner/Interstitial dengan
  validasi format. Iklan belum tayang sampai ID asli dibuat di konsol AdMob
  dan SDK diaktifkan pada build berikutnya.

## v1.1
- Logo baru dari gambar pengguna (ikon otak/panah): launcher semua densitas,
  ikon bulat, adaptive icon, splash PNG.
- Menu Mode Demo dan Real. Mode Real Spot langsung dari HP untuk
  Binance, Bybit, OKX, dan Bitget: tes koneksi, saldo, order market,
  log order, batas nominal per order, tombol berhenti darurat.
  Binance memasang OCO SL/TP setelah order beli terisi; bursa lain
  SL/TP dipantau alert aplikasi. Bot real otomatis tidak aktif;
  setiap order real wajib konfirmasi ringkasan.
- API key/secret/passphrase milik pengguna disimpan terenkripsi di HP
  (Android Keystore AES-GCM), tanda tangan request dibuat di native,
  hanya ke host bursa resmi, tidak dikirim ke server lain, bisa dihapus.
  Buat API key TANPA izin withdraw/penarikan, batasi IP bila bisa,
  mulai nominal kecil atau Demo/Testnet.
- Alert/notifikasi Android + suara/getar saat posisi Demo/Real mendekati
  SL atau target profit; ambang persen bisa diatur, ada tombol tes.
  Pemeriksaan saat aplikasi terbuka; latar bergantung izin & baterai HP.
- Broker MT4/MT5 (FBS/Exness/HFM via MetaApi) tidak diaktifkan di APK.
- targetSdk 36 untuk syarat Play saat ini, minSdk 21 (Android 8 tetap bisa).

## Build ulang
```bash
npm install
npx vite build
python3 android-web/legacy-css.py android-web/dist/index.html
cp android-web/dist/index.html android/app/src/main/assets/www/index.html
# rakit APK/AAB dengan aapt2/javac/d8/zipalign/apksigner/bundletool
```

Package: `com.tradeprofit.ai`, versionName 1.7, versionCode 8,
minSdk 21, targetSdk 36. Signing key ada di
`android/trade-profit-ai-upload-key.jks` + `android/keystore.properties` —
backup aman, jangan dibagikan; kunci yang sama diperlukan untuk update.

Sinyal bersifat probabilistik, bukan jaminan profit atau nasihat keuangan.
Trading real dapat menyebabkan kerugian nyata.
