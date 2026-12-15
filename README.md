# RETRO GROUP — Official Website

**Tagline:** One Group, Three Business Solutions.
**Brand principle:** Building Business Through Technology, Data & Media.

Website company profile resmi **RETRO GROUP**, kelompok usaha yang menaungi tiga unit bisnis:

| Unit Usaha | Kategori |
|---|---|
| **RETR(OFFICE)** | Data Analytics & Education |
| **RETRO STORE** | Apple Products & Technology Retail |
| **RETRO MEDIA SOLUTION** | Media Promotion & Digital Marketing |

Dibangun dengan HTML5, CSS3, dan vanilla JavaScript — ringan, cepat, responsif, tanpa framework build, dan mudah dipelihara.

---

## 1. Struktur Folder

```
retro-group-website/
├── index.html              # Seluruh website (5 halaman via hash routing)
├── robots.txt              # Aturan crawler + rujukan sitemap
├── sitemap.xml             # Peta situs untuk Google
├── README.md               # Dokumentasi ini
└── assets/
    ├── favicon.svg         # Favicon monogram RG
    └── founder.jpg         # Foto profesional founder (sudah terpasang)
```

Satu file `index.html` berisi seluruh halaman: Home, About Us, Our Business, Founder, Contact. Navigasi antar halaman memakai hash (`#home`, `#about`, `#business`, `#founder`, `#contact`) sehingga tetap berfungsi saat dibuka langsung sebagai file.

## 2. Cara Menjalankan Secara Lokal

Tanpa server pun website langsung berjalan, cukup buka `index.html` di browser.

Untuk tampilan yang sama persis dengan produksi (disarankan):

```bash
# Pilih salah satu, dari dalam folder retro-group-website/

# Opsi A — Python
python3 -m http.server 8000
# buka http://localhost:8000

# Opsi B — Node.js
npx serve .
```

## 3. Deployment GitHub Pages

### 3.1 Persiapan

1. Punya akun GitHub (gratis di https://github.com/signup).
2. Siapkan ZIP `retro-group-website.zip` yang sudah dikirim, atau folder `retro-group-website/`. Isinya hanya HTML/CSS/JS, foto, dan teks — tanpa build step, jadi tidak butuh Node/npm di server.

### 3.2 Cara A — Upload lewat browser (paling mudah, tanpa Git)

1. Klik **New repository** di https://github.com/new.
2. Isi nama: `retro-group-website`; visibilitas **Public** (Pages gratis untuk repo publik); jangan centang "Add README"; klik **Create repository**.
3. Di halaman repo, klik **uploading an existing file** (tautan di bawah teks "quick setup").
4. Seret **seluruh isi folder** (atau unzip ZIP lalu drag semua file + folder `assets`) ke area upload.
5. Klik **Commit changes** di kanan bawah.

### 3.3 Cara B — Git CLI

```bash
# dari dalam folder retro-group-website/
git init
git add .
git commit -m "RETRO GROUP official website"
git branch -M main
git remote add origin https://github.com/<USERNAME>/retro-group-website.git
git push -u origin main
```

### 3.4 Nyalakan GitHub Pages

1. Buka repo → **Settings** → menu kiri **Pages**.
2. **Source**: `Deploy from a branch`; **Branch**: `main`; folder: `/(root)`; klik **Save**.
3. Tunggu 1–3 menit; situs muncul di `https://<USERNAME>.github.io/<NAMA-REPO>/` (contoh repo `website-retro` → `https://ramadhana-id.github.io/website-retro/`).
4. Setiap `git push` / commit baru akan ter-deploy otomatis.

### 3.5 URL absolut dan tombol unit (status saat ini)

Live saat ini: `https://ramadhana-id.github.io/website-retro/`. Aset memakai path relatif (`assets/founder.jpg`, `assets/favicon.svg`) sehingga tampil benar di subpath. URL absolut berikut sudah memakai URL Pages:

- `index.html`: `canonical`, `og:url`, `og:image`, `twitter:image`, dan blok JSON-LD (`url`, `logo`, `@id`, `founder`/`worksFor`).
- `robots.txt`: baris `Sitemap:`.
- `sitemap.xml`: seluruh `<loc>`.
- Tombol "Kunjungi…" di halaman Our Business disembunyikan lewat class `btn-visit` (`display:none`); tombol WhatsApp per unit tetap tampil. Bila tautan resmi unit sudah ada, hapus class `btn-visit` pada ketiga tombol dan isi `href`-nya.

Bila nanti memakai domain sendiri, ganti seluruh `https://ramadhana-id.github.io/website-retro/` dengan domain final di `index.html`, `robots.txt`, dan `sitemap.xml`.

### 3.6 Custom domain (opsional, mis. `retrogroup.id`)

1. Settings → Pages → **Custom domain**: isi `retrogroup.id`; centang **Enforce HTTPS** setelah sertifikat terbit.
2. Tambahkan file `CNAME` di root repo berisi `retrogroup.id`.
3. Di DNS penyedia domain: satu `A` record ke `185.199.108.157`, `185.199.109.157`, `185.199.110.157`, `185.199.111.157` (atau `CNAME` ke `<USERNAME>.github.io` untuk subdomain seperti `www`).
4. Perbarui semua URL absolut di 3.5 ke domain final.

### 3.7 Pasca-publish

1. Buka URL Pages, cek 5 menu, foto founder, dan tombol WhatsApp.
2. Daftarkan `https://<URL>/sitemap.xml` di **Google Search Console → Sitemaps**, lalu pakai **URL Inspection → Request Indexing**.
3. Pastikan `robots.txt` dan `sitemap.xml` menunjuk ke domain final.

## 4. Daftar Placeholder yang Wajib Diganti Sebelum Publikasi

Cari kata `PLACEHOLDER` di dalam `index.html` (Ctrl+F) atau ganti sesuai tabel:

| Bagian | Status | Penggantian bila perlu |
|---|---|---|
| Nomor WhatsApp | ✅ Terisi `+62 851-7674-9593` | Ubah `6285176749593` (8 titik) bila nomor berubah |
| Email | ✅ Terisi `ramadhana745@gmail.com` | Ganti pada kartu Contact, footer, dan JSON-LD |
| Instagram | ✅ Terisi `@ramadhana.id` | Kartu Contact, footer, JSON-LD `sameAs` |
| TikTok | ✅ Terisi `@jemberdata` | Kartu Contact, footer, JSON-LD `sameAs` |
| LinkedIn | ⏳ Belum ada | Tambahkan ulang di kartu Contact, footer, dan `sameAs` setelah akun dibuat |
| Domain canonical / OG | ✅ Diarahkan ke `https://ramadhana-id.github.io/website-retro/` | Ganti ke domain resmi di `index.html`, JSON-LD, `robots.txt`, `sitemap.xml` saat domain jadi |
| Tautan unit bisnis | ⏳ Tombol "Kunjungi" disembunyikan (`btn-visit`) | Hapus class `btn-visit` dan isi `href` ke akun/toko resmi; tombol WhatsApp tetap aktif |
| Foto founder | ✅ Terisi `assets/founder.jpg` | Ganti file ini dengan foto resmi; `src` pada `<img class="founder-photo">` |
| Logo & OG image | ⏳ Favicon monogram SVG | Tambahkan `assets/og-cover.jpg` 1200×630 saat logo final |
| Google Search Console | ⏳ Placeholder komentar di `<head>` | Tempel token verifikasi milik situs |

> Data resmi yang sudah dipasang: berdiri **27 Oktober 2022**, NIB **2710220087074**, serta profil, pendidikan, sertifikasi, dan riwayat jabatan founder berdasarkan CV resmi. Riwayat tambahan ditambahkan hanya dari data sumber — jangan menambah angka/tahun tanpa dokumen pendukung.

## 5. SEO & Structured Data yang Sudah Tersedia

- Meta title, description, keywords, canonical URL, robots `index, follow`.
- Open Graph + Twitter Card metadata.
- Semantic HTML5 (`header`, `nav`, `main`, `section`, `article`, `footer`).
- JSON-LD `Organization` + `Person` (founder) terhubung via `@id`.
- `sitemap.xml` dan `robots.txt` siap pakai.
- Favicon SVG custom, `theme-color`, aksesibilitas dasar (skip link, ARIA label, focus state, kontras navy-gold).
- Kata kunci utama: RETRO GROUP, RETRO GROUP Indonesia, RETR(OFFICE), RETRO STORE, RETRO MEDIA SOLUTION, Ramadhana Business Intelligence.

### Setelah online, daftarkan ke Google

1. Submit `https://domain-anda/sitemap.xml` di **Google Search Console → Sitemaps**.
2. Gunakan **URL Inspection → Test Live URL → Request Indexing** pada halaman utama.
3. Pastikan `robots.txt` dan `sitemap.xml` menunjuk ke domain final.

## 6. Fitur Website

- Responsif desktop / tablet / mobile dengan hamburger menu.
- Smooth scrolling, animasi reveal saat elemen masuk viewport (IntersectionObserver).
- Kartu bisnis interaktif, tombol WhatsApp mengambang, formulir pesan WhatsApp.
- Navigasi sticky dengan efek glassmorphism selektif.
- Desain: Dark Navy `#101B2D`, Gold `#C8A96B`, White `#FFFFFF`, Soft Grey `#F4F5F7`.

## 7. Teknologi

- HTML5 · CSS3 · Vanilla JavaScript (tanpa dependensi runtime).
- Font: Playfair Display (judul) + Inter (teks) dari Google Fonts.
- Ikon: SVG inline (tanpa library eksternal) demi kecepatan muat.
- Struktur kode modular dalam satu file: `<style>` terorganisir per komponen, `<script>` diakhiri dengan router, menu, reveal, dan formulir.
