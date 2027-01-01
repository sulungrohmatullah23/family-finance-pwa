FAMILY FINANCE - PWA LAUNCHER

Isi folder ini adalah pintasan PWA untuk membuka aplikasi Google Apps Script yang sudah ada.
Google Sheets tetap menjadi database. Tidak menggunakan iframe dan tidak membutuhkan Firebase.

PENTING - AKSES
Akses data tetap ditentukan oleh pengaturan deployment Google Apps Script. Agar hanya akun Google pemilik yang dapat membuka:
1. Buka project Apps Script milik Anda.
2. Deploy > Manage deployments > Edit deployment (ikon pensil).
3. Pada Who has access, pilih Only myself.
4. Deploy ulang.

Jangan mengandalkan halaman GitHub Pages sebagai pengaman. GitHub Pages bersifat publik; pembatasan akses harus dilakukan di Apps Script dan Google Sheets.

PASANG DI GITHUB PAGES
1. Ekstrak ZIP ini.
2. Upload index.html, manifest.webmanifest, sw.js, icon-192.png, dan icon-512.png ke root repository GitHub Pages.
3. Buka https://sulungrohmatullah23.github.io/family-finance-pwa/ melalui Chrome (Android) atau Safari (iPhone).
4. Android: menu browser > Install app / Add to Home screen (jika tersedia).
5. iPhone: Safari > Share > Add to Home Screen.
6. Buka ikon Family Finance, lalu tekan Buka Family Finance.

BATASAN
PWA ini adalah launcher/pintasan yang dapat dipasang. Aplikasi utama tetap dimuat dari Google Apps Script. Karena beda domain, launcher tidak membungkus Apps Script di iframe dan tidak menjanjikan mode offline untuk transaksi.
