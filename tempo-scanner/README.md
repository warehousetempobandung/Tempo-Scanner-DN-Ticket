# Tempo Scanner DN (kamera HP)

Halaman scanner QR / barcode tiket DN untuk HP. Hasil scan langsung masuk ke sheet
**DN Batal & Revisi** di Google Sheet *Monitoring Sisa Picking* lewat Apps Script.

| File | Isi |
|---|---|
| `index.html` | halaman scanner (kamera, mode Prioritas / Batal / Revisi / Hold / Cek, antrian offline) |
| `manifest.webmanifest`, `icon.svg` | supaya bisa di-"Add to Home Screen" seperti aplikasi |
| `netlify.toml` | pengaturan Netlify (izin kamera, tanpa cache) |

## 1. Apps Script
1. Tempel patch `Patch_v54_API_Scanner_HP.gs` ke Code.gs, lalu simpan.
2. **Deploy → New deployment → Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
   - Salin URL yang berakhiran `/exec`.
3. Di sheet **SETTING**, tambahkan dua baris:
   - `URL Web App` → URL `/exec` tadi
   - `URL Scanner HP` → alamat Netlify / GitHub Pages (diisi setelah langkah 2)
4. Buka menu **Tempo Tools → 📱 Scanner HP (Netlify) · token & link**, lalu salin token yang muncul.

## 2. Upload ke GitHub, lalu Netlify
1. Di github.com → **New repository** (misalnya `tempo-scanner`), pilih Private atau Public.
2. **Add file → Upload files**, lalu tarik semua file di folder ini → **Commit**.
3. Di app.netlify.com → **Add new site → Import an existing project → GitHub** → pilih repo tersebut → **Deploy**.
   - Build command: kosong
   - Publish directory: `.`
4. Netlify memberi alamat seperti `https://tempo-scanner.netlify.app`. Isi alamat itu di SETTING `URL Scanner HP`.

Alternatif tanpa Netlify: di repo GitHub buka **Settings → Pages → Branch: main / root → Save**. Alamatnya akan menjadi `https://<user>.github.io/tempo-scanner/`.

## 3. Pakai di HP
1. Buka menu **Scanner HP** di Google Sheet. Akan muncul QR setup.
2. Scan QR itu pakai kamera HP. Halaman scanner terbuka dan sudah terhubung, URL dan token terisi otomatis.
   Cara manual: buka alamat Netlify → ⚙️ → isi URL `/exec` + token → Simpan & Tes.
3. Supaya muncul seperti aplikasi:
   - Chrome Android: **⋮ → Add to Home screen**
   - Safari iPhone: **Share → Add to Home Screen**
4. Pilih mode (🔥 Prioritas / ❌ Batal / ✏️ Revisi / ⏸️ Hold / 🔎 Cek) dan alasan, lalu tekan **📷 Mulai Kamera**. Izinkan akses kamera saat diminta.

## Catatan
- Kamera hanya bisa dipakai di **HTTPS**. Netlify dan GitHub Pages sudah HTTPS.
- Kalau sinyal putus, scan masuk **antrian** dan terkirim otomatis begitu online lagi. Antrian tidak hilang walau halaman ditutup.
- DN batal langsung keluar dari sisa / target peracik di dashboard, tanpa perlu Generate.
- Ganti token: hapus `TT_API_TOKEN` di **Project Settings → Script properties**, buka lagi menu Scanner HP, lalu scan ulang QR setup di semua HP.
