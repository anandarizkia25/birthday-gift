# 🎂 Interactive Birthday Gift Website

Website kado ulang tahun interaktif berbasis **Laravel** dengan konsep *single-page portfolio* yang responsif. Dirancang untuk memberikan pengalaman ucapan yang personal, estetik, dan menyenangkan di berbagai perangkat (desktop, tablet, maupun mobile).

## ✨ Fitur Utama

- **Opening Overlay & Autoplay Audio**: Layar pembuka interaktif yang otomatis memicu pemutaran musik latar (`loop`) dan animasi *confetti* saat tombol ditekan.
- **Hero Section**: Halaman pembuka dengan tampilan modern dan tombol efek *confetti* interaktif.
- **Special Note (Ucapan)**: Bagian surat/pesan ulang tahun bergaya editorial.
- **Wish Cards**: Grid kartu doa dan harapan dengan animasi *scroll reveal*.
- **Interactive Birthday Cake**: Kue ulang tahun berbasis SVG yang lilinnya dapat ditiup (dilengkapi efek asap dan *confetti*) serta dinyalakan kembali.
- **Photo Lightbox**: Klik pada foto mana pun untuk melihat ukuran penuh dengan navigasi geser (mendukung tombol panah keyboard & `Esc`).
- **Floating Music Control**: Tombol *play/pause* melayang dengan animasi *equalizer*.
- **Responsive Design**: Tampilan adaptif menggunakan Tailwind CSS CDN.

## 🛠️ Teknologi yang Digunakan

- **Framework**: Laravel (PHP)
- **Styling**: Tailwind CSS (via CDN)
- **Fonts**: Google Fonts (`Playfair Display` & `Plus Jakarta Sans`)
- **Library**: Canvas Confetti (via CDN)

## 📂 Struktur Aset

Pastikan file media (foto & audio) disimpan di dalam folder `public/` dengan struktur berikut:

```text
public/
├── audio/
│   └── lagu.mp3          # File musik latar
└── images/
    ├── foto1.jpeg        # Foto pada masing-masing section
    ├── foto2.jpeg
    ├── foto3.jpeg
    └── foto4.jpeg
