# Drafku — AI-Powered Document Template Generator Platform

**Buat Dokumen Lebih Mudah, Cepat, dan Praktis.**

Drafku adalah platform generator dokumen berbasis web (bukan e-commerce): pengguna memilih jenis dokumen, mengisi formulir dinamis, memeriksa pratinjau langsung, mengedit isi, lalu mengunduh dokumen siap pakai dalam format **PDF** dan **Word (.docx)**.

Proyek ini dibangun dengan **HTML5, CSS3, dan Vanilla JavaScript (ES6+) murni** — tanpa framework, tanpa build step, tanpa npm. Situs berjalan dengan membuka `index.html` langsung atau melalui static server apa pun.

---

## Daftar Isi

1. [Fitur Utama](#fitur-utama)
2. [Struktur Proyek](#struktur-proyek)
3. [Menjalankan Secara Lokal](#menjalankan-secara-lokal)
4. [Akun Demo Admin](#akun-demo-admin)
5. [Data & Penyimpanan (localStorage)](#data--penyimpanan-localstorage)
6. [Ekspor Dokumen (PDF & Word)](#ekspor-dokumen-pdf--word)
7. [Deployment](#deployment)
8. [Kustomisasi Template](#kustomisasi-template)
9. [Catatan Teknis](#catatan-teknis)

---

## Fitur Utama

### Halaman depan (index.html)
- Hero dengan mockup dokumen, kategori dokumen, template populer, cara kerja, fitur, testimoni (berlabel *demonstrasi*), microblog "Update Terbaru", FAQ, dan footer lengkap.
- Seluruh kategori, template populer, dan artikel microblog **dibaca dari data yang dikelola admin** — perubahan di dashboard langsung tampil di halaman depan.

### Generator dokumen (generator.html) — fitur inti
- Alur 5 langkah: **Pilih Dokumen → Pilih Template → Isi Detail → Pratinjau → Unduh**.
- **Formulir dinamis** yang berubah mengikuti template (20 template bawaan dalam 4 kategori: Surat Resmi, Dokumen Bisnis, Dokumen Akademik, Dokumen Lainnya).
- **Pratinjau kertas A4 langsung** yang terbarui saat mengetik.
- **Mode Edit Teks**: isi dokumen hasil generate dapat disunting langsung pada pratinjau (contentEditable) sebelum diekspor.
- **Editor item keuangan**: tambah/hapus baris untuk Rincian Penawaran, Penawaran Harga, Invoice, Purchase Order — subtotal, pajak (PPN), dan total dihitung otomatis; kwitansi otomatis menuliskan jumlah terbilang.
- Validasi kolom wajib, pemulihan draf otomatis (localStorage), konfirmasi saat formulir berubah tetapi ada editan teks manual, dan proteksi `beforeunload`.
- Ekspor: **Unduh PDF**, **Unduh Word (.docx)**, **Salin Teks**, dan **Cetak**.
- Deep link: `generator.html?template=invoice` atau `generator.html?category=dokumen-bisnis`.

### Dashboard admin (admin.html)
- Login demonstrasi (`admin` / `drafku123`) dengan logout — **autentikasi browser hanya untuk demo, bukan keamanan produksi**.
- Ringkasan: total template, kategori, artikel terbit/draf, dan aktivitas terbaru.
- **CRUD Template**: nama, kategori, deskripsi, jenis (surat/keuangan), penanda populer, **pengelolaan field formulir**, dan **pengelolaan struktur dokumen** (blueprint) dengan bantuan insert placeholder.
- **CRUD Kategori** (nama, ikon, deskripsi) — kategori yang masih dipakai template tidak dapat dihapus.
- **CRUD Microblog**: judul, tanggal, status terbit/draf, ringkasan, isi.
- **Data & Cadangan**: ekspor/impor JSON dan reset ke data bawaan.
- Banner pemberitahuan yang jelas bahwa data tersimpan lokal di browser dan tidak tersinkron antar pengguna.

---

## Struktur Proyek

```
drafku/
├── index.html          # Landing page publik
├── generator.html      # Generator dokumen (fitur utama)
├── admin.html          # Dashboard admin (CRUD + login demo)
├── css/
│   ├── style.css       # Token desain, komponen bersama, landing
│   ├── generator.css   # Wizard, formulir, pratinjau A4, gaya cetak
│   └── admin.css       # Dashboard admin
├── js/
│   ├── templates.js    # Data bawaan: 4 kategori, 20 template, artikel
│   ├── app.js          # Store localStorage, utilitas, perender dokumen
│   ├── generator.js    # Logika generator (wizard, kalkulasi, ekspor)
│   └── admin.js        # Logika dashboard admin (CRUD)
├── assets/
│   └── favicon.svg
├── vercel.json         # Konfigurasi Vercel (cleanUrls, tanpa build)
├── netlify.toml        # Konfigurasi Netlify (publish ".", security headers)
├── .nojekyll           # Penanda GitHub Pages (tanpa Jekyll)
└── README.md
```

---

## Menjalankan Secara Lokal

**Cara 1 — Buka langsung (paling cepat)**

Buka `index.html` di browser (double-click). Semua fitur berjalan; localStorage juga berfungsi pada `file://`.

**Cara 2 — Static server (disarankan)**

```bash
# Python
python -m http.server 8080
# lalu buka http://localhost:8080

# Node (tanpa instal)
npx serve .

# VS Code: ekstensi Live Server -> "Go Live"
```

> Ekspor PDF/DOCX memuat pustaka dari CDN (lihat di bawah), sehingga butuh koneksi internet. Tanpa internet, situs tetap berfungsi penuh dengan jalur cadangan.

---

## Akun Demo Admin

| | |
|---|---|
| URL | `admin.html` |
| Username | `admin` |
| Password | `drafku123` |

Sesi login disimpan di `sessionStorage` (hilang saat tab ditutup). Autentikasi ini **hanya demonstrasi** dan tidak boleh dianggap aman untuk produksi — tidak ada backend, enkripsi, atau pembatasan akses nyata.

---

## Data & Penyimpanan (localStorage)

- Semua data (kategori, template, artikel, aktivitas, draf dokumen) disimpan di **localStorage browser**: kunci `drafku_data_v1` (data utama), `drafku_seed_version` (versi bawaan), dan `drafku_draft_<id>` (draf generator).
- Data **tidak dikirim ke server mana pun** dan **tidak tersinkron antar pengguna/perangkat**.
- Perubahan admin langsung terlihat di halaman depan dan generator karena keduanya membaca sumber data yang sama.
- Tombol **Reset ke Bawaan** pada menu *Data & Cadangan* mengembalikan seluruh data ke kondisi awal.
- Menghapus data situs pada pengaturan browser akan menghapus data demo ini.

---

## Ekspor Dokumen (PDF & Word)

| Aksi | Cara kerja | Tanpa internet (cadangan) |
|---|---|---|
| Unduh PDF | Pustaka `html2pdf.js` (CDN) merender pratinjau menjadi PDF A4 | Membuka dialog cetak browser — pilih *Save as PDF* |
| Unduh Word | Pustaka `docx` (CDN) mengubah pratinjau menjadi `.docx` asli (heading, tabel, perataan dipertahankan) | Mengunduh file Word HTML `.doc` yang tetap dapat dibuka Microsoft Word |
| Salin Teks | Clipboard API (dengan cadangan `execCommand`) | Berfungsi lokal |
| Cetak | `window.print()` dengan gaya cetak khusus (hanya kertas A4 yang tercetak) | Berfungsi lokal |

Pustaka CDN yang digunakan (dimuat sesuai permintaan, bukan saat halaman dibuka):
- `html2pdf.js 0.10.1` — cdnjs/jsDelivr/unpkg
- `docx 7.8.2` (build UMD) — jsDelivr/unpkg

---

## Deployment

Proyek ini siap di-deploy tanpa konfigurasi tambahan ke tiga platform berikut.

### Vercel
1. Push seluruh isi folder ini ke repositori GitHub.
2. Di [vercel.com](https://vercel.com), **Add New Project** → pilih repositori.
3. Biarkan *Framework Preset* = **Other**; Vercel akan membaca `vercel.json` (`cleanUrls: true`, tanpa build command).
4. Deploy. Selesai — `https://<nama-proyek>.vercel.app`.

Atau tanpa git: `npm i -g vercel && vercel` di dalam folder proyek (perintah ini hanya untuk CLI deploy, bukan dependency proyek).

### Netlify
1. Push ke GitHub, lalu di [netlify.com](https://netlify.com) pilih **Add new site → Import an existing project**.
2. Netlify membaca `netlify.toml`: publish directory = `.` (root), **tanpa build command**, plus header keamanan (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`).
3. Deploy.

Atau drag-and-drop: buka [app.netlify.com/drop](https://app.netlify.com/drop) dan seret folder proyek.

### GitHub Pages
1. Push isi folder ke repositori (branch `main`).
2. **Settings → Pages → Source: Deploy from a branch → branch `main`, folder `/ (root)`**.
3. File `.nojekyll` sudah disertakan sehingga folder berawalan underscore tidak menjadi masalah, dan seluruh aset memakai **path relatif** (`css/...`, `js/...`) agar aman untuk project site di `https://<user>.github.io/<repo>/`.
4. Alamat situs: `https://<user>.github.io/<repo>/`.

> Catatan: karena memakai path relatif, situs ini juga dapat dijalankan dari sub-folder mana pun (mis. `/drafku/`) tanpa pengaturan tambahan.

---

## Kustomisasi Template

**Melalui dashboard admin (tanpa kode)** — buka `admin.html` → *Template* → *Template Baru*. Anda dapat menentukan field formulir (label, nama, tipe, wajib, placeholder) dan struktur dokumen menggunakan mini-DSL:

```
[meta]    blok kanan-atas (kota, tanggal, nomor)
[to]      blok penerima ("Kepada Yth. ...")
[center]  judul dokumen rata tengah
[h]       sub-judul bagian
[p]       paragraf (satu baris = satu paragraf)
[kv]      baris "Label: nilai" (label dicetak tebal)
[items]   tabel item (hanya jenis Keuangan)
[totals]  subtotal, pajak, total (hanya jenis Keuangan)
[terbilang field]  jumlah dalam huruf (field bertipe Mata uang)
[sign-left] / [sign-right]  blok tanda tangan (dua blok berurutan tampil sejajar)
[divider] garis pemisah
```

Placeholder `{{nama_field}}` mengambil nilai formulir; baris yang seluruh nilainya kosong otomatis dihapus. Template keuangan (tipe *Keuangan*) mendapat editor item dengan perhitungan otomatis.

**Melalui kode** — seluruh data bawaan ada di `js/templates.js` (array `categories`, `templates`, `posts`). Palet warna dan tipografi diatur pada variabel CSS di `css/style.css` (`:root`).

---

## Catatan Teknis

- **Teknologi**: HTML5, CSS3, Vanilla JS ES6+. Tidak ada framework, bundler, atau package manager.
- **Responsif**: dirancang untuk desktop, tablet, dan ponsel. Panel pratinjau menjadi bottom-sheet pada layar kecil.
- **Aksesibilitas**: HTML semantik, kontras warna dijaga (teks pada tombol utama memenuhi AA), fokus terlihat, `aria-*` pada menu/accordion/stepper, dan penghormatan penuh terhadap `prefers-reduced-motion` (animasi scroll-reveal dan transisi dimatikan otomatis).
- **Motion**: animasi ringan berbasis CSS + `IntersectionObserver`. Three.js/WebGPU tidak digunakan karena tidak memberikan nilai visual yang berarti untuk kasus dokumen; situs tetap ringan dan berfungsi tanpa WebGL.
- **State**: tanpa SPA router — tiga halaman HTML terpisah dengan data bersama via localStorage.
- **Browser didukung**: versi terbaru Chrome, Edge, Firefox, Safari (desktop & mobile).

---

## Batasan Demo

- Testimoni di halaman depan adalah **contoh demonstrasi**, bukan ulasan pelanggan terverifikasi.
- Kontak pada footer (`halo@drafku.id`) adalah alamat contoh.
- Autentikasi admin dan penyimpanan data bersifat lokal/demonstrasi — untuk penggunaan nyata diperlukan backend.

&copy; 2026 Drafku — proyek demonstrasi.
