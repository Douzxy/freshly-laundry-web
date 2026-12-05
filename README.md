# Freshly Laundry — Landing Page (UKOM SMK RPL Archive)

![Freshly Laundry Landing Page Preview](public/images/freshly-laundry.png)

Landing page pemasaran untuk **Freshly Laundry** yang dibangun dengan **Next.js (App Router), React, TypeScript, Tailwind CSS, dan Preline UI** sebagai bagian dari proyek **Uji Kompetensi Keahlian (UKOM) Kelas 12 SMK RPL** (berpasangan dengan sistem admin `freshly-laundry-admin`).

---

## Fitur Utama

- **Hero & Call-to-Action**: Tampilan utama responsif beserta tautan langsung ke bagian kontak.
- **Cek Status Cucian**: Kartu ajakan menuju halaman pelacakan status cucian pelanggan.
- **Layanan Satuan & Kiloan**: Informasi jenis layanan laundry dengan animasi scroll (AOS).
- **Promo Countdown 24 Jam**: Seksi penawaran spesial dengan hitung mundur dinamis.
- **Alur Cara Kerja 4 Tahap**: Penjelasan proses pemesanan, penjemputan, pencucian, hingga pengantaran.
- **Peta Lokasi Interaktif**: Embed Google Maps untuk lokasi outlet.
- **Statistik & Testimoni**: Ringkasan pencapaian serta carousel ulasan pelanggan menggunakan Preline UI.
- **FAQ Accordion**: Daftar pertanyaan umum interaktif dengan komponen accordion Preline.
- **Navigasi Responsif**: Navbar desktop transparan/solid saat scroll serta bottom navigation bar untuk perangkat mobile.

---

## Teknologi

- **Framework**: Next.js 16 (App Router) & React 19
- **Bahasa**: TypeScript 5
- **Styling**: Tailwind CSS 3 (Typography, Forms, Aspect Ratio)
- **UI & Animasi**: Preline UI & AOS (Animate On Scroll)
- **Kualitas Kode**: ESLint 9

---

## Struktur Project

```text
├── public/
│   └── images/                # Aset ilustrasi, logo, ikon, dan tangkapan layar
└── src/
    ├── app/
    │   ├── globals.css        # Styling global & utilitas gradien
    │   ├── layout.tsx         # Root layout, metadata, Google Fonts, AOS & Preline init
    │   └── page.tsx           # Halaman utama landing page Freshly Laundry
    └── components/
        ├── AOSInit.tsx        # Inisialisasi animasi scroll AOS
        ├── Navbar.tsx         # Navigasi desktop & mobile bottom bar
        ├── PrelineScript.tsx  # Inisialisasi komponen interaktif Preline UI
        └── Promo.tsx          # Seksi promo beserta countdown timer
```

---

## Hak Cipta

© 2025–2026 Edo Priyatna — **All Rights Reserved**.  
Disimpan sebagai arsip proyek UKOM SMK RPL dan referensi portofolio; tidak untuk redistribusi atau penggunaan komersial tanpa izin.
