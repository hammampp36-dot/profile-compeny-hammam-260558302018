# TERREIN — Company Profile Website (2026–2031)

![Preview TERREIN Company Profile](assets/images/preview.jpg)

> **Live Demo:** [https://compeny-profie.hfa.my.id](https://compeny-profie.hfa.my.id)

---

## Deskripsi Singkat Project

**TERREIN** adalah website *company profile* bergaya editorial minimalis untuk perusahaan pengembangan dan penyewaan arena olahraga (*Futsal*, *Mini Soccer*, dan *Full Football Pitch*) dengan visi pengembangan 5 tahun (**2026–2031**).

Website ini mengusung konsep visual **"Ink Reveal"** yang memadukan palet kontras tinggi (*obsidian black*, *bone white*, dan *pitch emerald*) dengan interaksi kanvas berbasis kursor, perbandingan *blueprint* arsitektur, lini masa pengembangan bertahap, serta simulasi perhitungan sewa dan kemitraan secara interaktif.

### Fitur Utama
- **Hero Ink Reveal Interaktif:** Kanvas interaktif berbasis HTML5 Canvas yang menyingkap foto lapangan secara organik saat kursor/sentuhan digerakkan, lengkap dengan tombol *Dissolve Mask*, *Reset Ink*, serta pembacaan HUD koordinat dan intensitas cahaya (*lux*) secara *real-time*.
- **The 5-Year Vision (About Us):** Tata letak editorial asimetris yang menjelaskan visi pengembangan infrastruktur olahraga melalui 3 pilar utama (*Turf Elevation*, *Frictionless Tech*, dan *Third-Place Culture*).
- **Planned Arenas & Facilities Showcase:** Tab interaktif (*Indoor Futsal*, *Mini Soccer & Pitch*, *Clubhouse & Recovery*) dilengkapi *slider* perbandingan *Draft Blueprint* vs. *Realized Specification* serta tabel parameter teknis.
- **5-Year Development Roadmap (2026–2031):** Lini masa interaktif 4 fase pengembangan yang menampilkan progres kesiapan infrastruktur, target luas lahan, alokasi CapEx, dan daftar *deliverable*.
- **Rental & Partnership Models + Kalkulator Estimasi:** Pilihan model layanan (*Hourly Pitch Rental*, *Club & Academy Subscriptions*, *Tournaments & Corporate Buyouts*) beserta kalkulator estimasi biaya mingguan dan alokasi jam tahunan.
- **Strategic Collaboration, FAQ & Partner Modal:** Jalur kolaborasi untuk pemilik lahan, investor, akademi, dan sponsor, dilengkapi akordeon FAQ dan modal formulir pengajuan kerja sama.
- **Tactile Web Audio & Responsive UI:** Efek suara halus berbasis Web Audio API (dapat diaktifkan/nonaktifkan di navbar) serta tampilan responsif untuk desktop dan mobile.

---

## Teknologi yang Digunakan

| Kategori | Teknologi | Keterangan |
| :--- | :--- | :--- |
| **Markup** | HTML5 Semantik | Struktur halaman terstandar, aksesibel, dan siap diintegrasikan ke backend/framework |
| **Styling** | CSS3 & Tailwind CSS (CDN) | Utility-first styling dipadukan dengan stylesheet kustom (`editorial.css`), efek *grain*, dan *custom cursor* |
| **Scripting** | Vanilla JavaScript (ES6+) | Logika interaktif murni tanpa framework tambahan (`ink-reveal.js`) |
| **Grafis & Animasi** | HTML5 Canvas 2D API & SVG Filters | Efek *liquid ink reveal*, mask dinamis, dan *Intersection Observer* untuk animasi *scroll reveal* |
| **Audio** | Web Audio API | Sintesis audio *tactile* ringan tanpa file audio eksternal |
| **Tipografi** | Google Fonts | `Syne` (Display Heading), `Plus Jakarta Sans` (Body), dan `Space Mono` (Spesifikasi Teknis) |

---

## Struktur Folder

Struktur direktori project disusun secara rapi dan modular sesuai standar pengembangan web frontend:

```text
profile-compeny-hammam-260558302018/
├── index.html                  # Halaman utama (struktur semantik HTML5 & konfigurasi Tailwind)
├── README.md                   # Dokumentasi project
└── assets/
    ├── css/
    │   └── editorial.css       # Stylesheet kustom (variabel warna, grid blueprint, animasi, slider)
    ├── js/
    │   └── ink-reveal.js       # Engine interaktif (ink canvas, tab arena, roadmap, kalkulator, modal, audio)
    └── images/
        └── preview.jpg         # Tangkapan layar tampilan website untuk dokumentasi
```

---

## Langkah Menjalankan Project

Project ini bersifat statis (*client-side frontend*) sehingga tidak memerlukan proses *build* atau instalasi *dependency* tambahan. Pastikan perangkat terhubung ke internet agar **Tailwind CSS CDN**, **Google Fonts**, dan gambar eksternal dapat dimuat dengan sempurna.

### 1. Clone Repository
```bash
git clone https://github.com/hammampp36-dot/profile-compeny-hammam-260558302018.git
cd profile-compeny-hammam-260558302018
```

### 2. Jalankan Project
Pilih salah satu cara berikut untuk menjalankan website di komputer lokal:

#### Opsi A — Menggunakan Python (Direkomendasikan)
```bash
python -m http.server 8088
```
Lalu buka browser dan akses:
```text
http://localhost:8088
```

#### Opsi B — Menggunakan Node.js
```bash
npx serve .
```
Lalu buka alamat URL lokal yang ditampilkan di terminal.

#### Opsi C — Menggunakan VS Code Live Server
1. Buka folder project di **Visual Studio Code**.
2. Pasang ekstensi **Live Server**.
3. Klik kanan pada file `index.html`, lalu pilih **Open with Live Server**.

#### Opsi D — Buka Langsung di Browser
Klik dua kali file `index.html` untuk membukanya langsung di browser modern (Chrome, Edge, Firefox, atau Safari).

---

## Catatan

- Seluruh file kode sumber (`index.html`, `assets/css/editorial.css`, dan `assets/js/ink-reveal.js`) telah divalidasi bebas dari error sintaks maupun referensi DOM yang hilang.
- Project dapat langsung di-deploy ke layanan hosting statis seperti **GitHub Pages**, **Vercel**, **Netlify**, atau **Cloudflare Pages**.
