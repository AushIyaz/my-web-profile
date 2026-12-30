# Website Profil — Pradnadibya Imtiyaz Shidqi (Iyaz)

Website profil statis sederhana untuk referensi tutorial **Pemrograman Web**. Dibangun hanya dengan **HTML5 semantik dan CSS3 murni** — tanpa JavaScript, tanpa framework CSS, dan tanpa build tool.

## Cara Menjalankan

Buka `index.html` langsung di browser (klik dua kali). Tidak perlu instalasi atau server lokal.

## Struktur File

```text
.
├── index.html                  # 156 baris — struktur & konten
├── style.css                   # 151 baris — tema gelap elegan, Flexbox, Grid, responsif
├── images/
│   ├── foto-profil.svg         # placeholder foto 4:5
│   ├── proyek-presensiku.svg   # placeholder 16:9
│   ├── proyek-mini-pos.svg     # placeholder 16:9
│   ├── proyek-cuayo.svg        # placeholder 16:9
│   ├── proyek-sehat-kepulauan.svg
│   └── favicon.svg
├── CHEATSHEET.md               # catatan rekaman 18 menit (tidak ditautkan dari HTML)
└── README.md
```

## Bagian Halaman

1. **Navbar** — Flexbox, sticky, tautan ke Tentang, Proyek, FAQ, dan Kontak.
2. **Hero** — foto profil, intro, dan 2 tombol CTA.
3. **Tentang & Keahlian** — cerita singkat, pendidikan, dan 10 tag tech stack.
4. **Proyek Unggulan** — 4 kartu dalam CSS Grid: PresensiKu, Mini POS Refactoring, CuayoAnimeList, Sehat Kepulauan.
5. **FAQ** — interaktif memakai `<details>` dan `<summary>` tanpa JavaScript.
6. **Footer** — GitHub, email `mailto:`, sosial media, dan tautan kembali ke atas.

## Hal yang Perlu Diganti Sebelum Publikasi

- **Email di footer:** `mailto:pradnadibya@example.com` masih berupa placeholder.
- **LinkedIn & Instagram:** URL di footer memakai handle placeholder; ganti dengan akun asli.
- **GitHub:** sudah mengarah ke `https://github.com/Pradnadibyaimtiyaz`.
- **Gambar:** ganti file di `images/` dengan foto dan screenshot asli, lalu sesuaikan `src` serta `alt` di `index.html` bila ekstensi berubah.

## Detail Teknis

- **Font Google (2):** Plus Jakarta Sans dan JetBrains Mono.
- **CSS Variables:** seluruh palet, font, dan radius diatur di `:root`.
- **Reset:** `box-sizing: border-box`.
- **Layout:** Flexbox (navbar, hero, daftar tag) dan CSS Grid (tentang, kartu proyek, footer).
- **Media query (2):** tablet `≤ 900px` dan mobile `≤ 600px`.
- **Interaksi:** hanya transisi hover 0,2 detik dan FAQ native; tanpa animasi panjang.

