# Simulasi CAT SKD CPNS 2026 — versi 2

Website simulasi SKD statis (1 file `index.html`): 110 soal (TWK 30, TIU 35, TKP 45), timer 100 menit, skor otomatis sesuai ketentuan KemenPANRB, dan pembahasan.

## Yang berubah di versi 2
- **TWK dirombak ke model penalaran.** 11 butir hafalan murni dibuang. Kini berisi 12 butir berbasis 4 teks stimulus panjang (3 soal per teks), 10 butir penalaran kontekstual, 4 butir analisis implisit, dan 4 butir bahasa negara.
- **Panel teks stimulus** tetap menempel saat berpindah antarsoal dalam satu paket, dan dapat disembunyikan.
- **TIU**: butir perbandingan kuantitatif naik dari 4 menjadi 7 varian, termasuk geometri-sudut, pengurangan bentuk akar, syarat domain akar negatif, dan notasi persen pecahan campuran.
- **TKP**: 6 butir diganti vignette berlapis berisi dua kepentingan yang sama-sama sah.
- **Halaman hasil**: tambahan peta zona kompetitif (ambang batas / 420 / 480) beserta simulasi toleransi salah, filter pembahasan per model soal, dan catatan jebakan umum di tiap butir.

## Isi folder
| File | Fungsi |
|---|---|
| `index.html` | Aplikasi ujian (soal & kunci tersimpan ter-encode di dalamnya) |
| `_headers` | Header keamanan untuk Cloudflare Pages / Netlify (CSP, anti-iframe, HSTS, dll.) |
| `robots.txt` | Minta mesin pencari tidak mengindeks situs |

## Memperbarui situs yang sudah live
1. Buka repo di GitHub, klik file `index.html`, lalu klik ikon tempat sampah untuk menghapusnya dan commit.
2. Klik **Add file → Upload files**, unggah `index.html` dan `_headers` yang baru, lalu commit.
3. Tunggu 1–3 menit. Situs otomatis diperbarui tanpa perlu mengubah pengaturan Pages.

Jangan mengunggah `index.html` versi lama bersama `_headers` versi baru atau sebaliknya: hash CSP di keduanya harus berasal dari build yang sama.

## Opsi A — GitHub Pages (paling cepat, gratis)
1. Buat akun di github.com → **New repository** → nama misal `simulasi-skd` → pilih **Public** → Create.
2. Klik **Add file → Upload files** → seret `index.html`, `_headers`, `robots.txt` → **Commit changes**.
3. Buka **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
4. Tunggu 1–2 menit. Link: `https://USERNAME.github.io/simulasi-skd/`
5. Centang **Enforce HTTPS** di halaman Settings → Pages.

Catatan: GitHub Pages gratis wajib repo publik dan tidak membaca `_headers`. CSP tetap aktif lewat tag `<meta>` di `index.html`.

## Opsi B — Cloudflare Pages + Cloudflare Access (paling aman, gratis)
Cocok kalau ingin hanya teman tertentu yang bisa membuka.
1. Daftar di dash.cloudflare.com → **Workers & Pages → Create → Pages → Upload assets**.
2. Beri nama proyek → upload folder ini (berisi `index.html`, `_headers`, `robots.txt`) → Deploy. Link: `https://NAMA.pages.dev`.
3. Kunci akses: di proyek Pages buka **Settings → General → Access policy → Enable** (atau lewat **Zero Trust → Access → Applications → Add → Self-hosted**, domain `NAMA.pages.dev`).
4. Buat policy **Allow** → Include → **Emails** → isi email teman-teman (paket gratis Zero Trust: hingga 50 pengguna).
5. Teman membuka link → memasukkan email → menerima kode OTP → baru bisa mengakses.

`_headers` otomatis dibaca Cloudflare Pages (juga Netlify) untuk header keamanan.

## Catatan keamanan (penting dibaca)
- Ini situs statis: semua soal ikut terunduh ke browser pengguna. Kunci jawaban sudah di-encode (tidak terbaca di "View Source" atau Ctrl+F), tetapi orang yang paham JavaScript tetap bisa membongkarnya. Untuk latihan dengan teman, ini cukup. Kalau perlu kunci benar-benar rahasia, penilaian harus dipindah ke server (misalnya Cloudflare Worker).
- Tidak ada data yang dikirim ke server mana pun. Jawaban & progres hanya tersimpan di `localStorage` browser masing-masing peserta.
- Tidak memakai script/font eksternal (CDN), sehingga tidak ada pihak ketiga yang bisa menyisipkan kode.
- Cegah iframe/clickjacking: `frame-ancestors 'none'` + `X-Frame-Options: DENY` (Cloudflare/Netlify) dan skrip anti-frame.
- Jika `index.html` diedit, hash CSP (`sha256-...`) di tag `<meta>` dan di `_headers` harus diperbarui. Kalau tidak, skrip akan diblokir browser.
