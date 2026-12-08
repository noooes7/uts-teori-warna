# Teori Warna untuk Desain Digital

Presentasi interaktif berbasis web (HTML, CSS, JavaScript) untuk Proyek UTS Multimedia (IF562528), Opsi 1: Presentasi Interaktif.

- **Nama:** Amir Muhsinnazar
- **NPM:** 1412240019
- **Kelas:** TIF C, Teknik Informatika, Universitas PGRI Ronggolawe Tuban
- **Dosen:** Suprapto, S.Kom., M.Kom.

**Link live:** https://github.com/noooes7/uts-teori-warna.git

## Deskripsi

Presentasi 12 slide yang menjelaskan dasar teori warna untuk desain digital: model warna, harmoni, psikologi warna, dan kontras untuk aksesibilitas. Seluruh slide dibuat dalam satu file `index.html` tanpa framework.

## Topik per slide

1. Judul
2. Tujuan pembelajaran
3. Mengapa warna penting
4. Model warna: RGB, CMYK, HSL
5. Pencampur warna RGB (interaktif)
6. Harmoni warna: komplementer, analog, triadik (interaktif)
7. Psikologi warna
8. Cek kontras teks dan warna sesuai WCAG (interaktif)
9. Tiga studi kasus
10. Kuis singkat (interaktif)
11. Kesimpulan
12. Referensi

## Fitur interaktif

- Navigasi: panah keyboard, tombol di dock, geser di layar sentuh, dan dashboard ala Launchpad dengan pencarian slide (tombol `M` untuk membuka, `Esc` untuk menutup).
- Pencampur RGB dengan slider, pemilih warna, kolom HEX yang bisa diketik, tombol salin, dan palet simpanan.
- Roda harmoni: rona yang dipilih mengubah warna aksen seluruh presentasi dan menampilkan kode HEX tiap warna.
- Pengecek kontras WCAG dengan kolom HEX yang bisa diketik, tombol tukar warna, perbaikan otomatis, pengacak pasangan warna, dan daftar pasangan simpanan.
- Kuis 3 soal dengan skor.
- Tema terang dan gelap mengikuti pengaturan perangkat.

## Cara membuka

**Online:** buka link live di atas.

**Lokal:** unduh repositori, lalu buka `index.html` di browser. Tidak perlu instalasi apa pun. Koneksi internet hanya dipakai untuk memuat font dari Google Fonts, dan tampilan tetap berfungsi dengan font cadangan bila offline.

## Tools yang digunakan

- HTML, CSS, dan JavaScript murni (tanpa library)
- Google Fonts (Bricolage Grotesque)
- VS Code dan Git/GitHub
- GitHub Pages untuk hosting

## Keputusan desain

- Satu rona aksen yang bisa diganti pengguna, dengan netral biru tua dan abu sebagai warna dasar, agar presentasi sendiri menjadi contoh penerapan teori warna.
- Navigasi bergaya menu bar dan dock macOS supaya pindah slide tidak perlu menekan Kembali satu per satu.
- Warna hasil perhitungan (HSL ke HEX, rasio kontras) dihitung di sisi klien sehingga tidak ada ketergantungan eksternal.

## Tantangan dan solusi

- **Ruang layar di HP:** menu bar dan dock mengurangi area slide, sehingga kode warna sempat tergeser ke bawah. Solusi: kode HEX ditampilkan langsung di atas kotak warna dan dock bisa digeser horizontal.
- **Mengetik kode HEX:** kolom harus tetap bisa diketik tanpa terganggu pembaruan otomatis dan tombol panah slide. Solusi: kolom tidak ditimpa saat sedang fokus dan menghentikan penerusan tombol keyboard.
- **Warna hasil perbaikan otomatis terlalu monoton:** solusi: rona acak yang serasi dengan latar, lalu kecerahan disesuaikan sampai rasio kontras minimal 4,5:1.

## Referensi

- W3C. Web Content Accessibility Guidelines (WCAG) 2.1, kriteria 1.4.3 Contrast (Minimum). https://www.w3.org/TR/WCAG21/
- MDN Web Docs. CSS colors. https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_colors
- Material Design 3. Color system. https://m3.material.io/styles/color
- Itten, J. (1961). The Art of Color. Reinhold Publishing.

## Screenshot

Tambahkan tangkapan layar hasil akhir di folder `screenshots/` lalu tampilkan di sini.
