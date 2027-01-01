# Family Finance PWA

PWA wrapper yang memuat aplikasi Google Apps Script Family Finance di dalam iframe.

## Upload ke GitHub
1. Buka repository `family-finance-pwa`.
2. Pilih **Add file → Upload files**.
3. Upload `index.html`, `manifest.json`, `service-worker.js`, dan folder `icons`.
4. Klik **Commit changes**.

## Aktifkan GitHub Pages
1. Repository → **Settings → Pages**.
2. Build and deployment: **Deploy from a branch**.
3. Branch `main`, folder `/ (root)`, klik **Save**.
4. Tunggu alamat terbit: `https://sulungrohmatullah23.github.io/family-finance-pwa/`.

## Instalasi
Android: buka alamat GitHub Pages di Chrome → menu ⋮ → Install app / Add to Home screen.
iPhone: buka di Safari → Share → Add to Home Screen.

## Catatan
PWA ini merupakan shell yang memuat web app Apps Script dalam iframe. Karena itu `google.script.run` tetap berjalan di halaman Apps Script dan Google Sheets tetap menjadi database. Internet diperlukan untuk transaksi dan sinkronisasi. Jika iframe meminta login atau tidak tampil, coba buka URL Apps Script langsung di browser dan pastikan deployment dapat diakses oleh akun Google yang digunakan. Kompatibilitas iframe bergantung pada kebijakan Google dan browser.
