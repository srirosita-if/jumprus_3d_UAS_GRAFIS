# Jump Rush 3D

Simulasi game platformer 3D dengan rintangan dinamis, dibangun menggunakan **Three.js** (rendering grafis) dan **Cannon.js** (physics engine).

Proyek ini dibuat untuk memenuhi Ujian Akhir Semester mata kuliah **Pemrograman Grafis**.

## Identitas

- **Nama:** Sri Rosita
- **NIM:** 2341042
- **Program Studi:** S1 Teknik Informatika
- **Institusi:** Sekolah Tinggi Teknologi Mandala Bandung

## Deskripsi

Pemain mengendalikan karakter yang harus berlari, melompati celah, dan menghindari rintangan yang bergerak secara dinamis untuk mencapai garis akhir.

## Fitur

- Objek 3D (player, ground, rintangan, koin)
- Texture mapping prosedural (checker, stripe, dot pattern via HTML5 Canvas)
- Pencahayaan ambient + directional light dengan real-time shadow mapping
- Physics engine (Cannon.js) — gravitasi, gerak, deteksi tabrakan
- Particle system untuk efek koin, tabrakan, dan jatuh
- Kontrol keyboard (WASD + Spasi)
- GUI konfigurasi (jarak kamera, kecepatan gerak, toggle shadow, toggle suara)

## Cara Menjalankan

1. Download atau clone repository ini
2. Buka file `JumpRush3D.html` langsung di browser (Chrome/Edge/Firefox terbaru)
3. Tidak memerlukan instalasi atau server tambahan — seluruh library dimuat via CDN

## Kontrol

| Tombol | Aksi |
|---|---|
| W / A / S / D | Gerak |
| Spasi | Lompat |

## Teknologi

- HTML5, CSS3, JavaScript (ES6)
- [Three.js](https://threejs.org/) r128
- [Cannon.js](https://schteppe.github.io/cannon.js/) 0.6.2

## Dokumen Terkait

Paper ilmiah lengkap tersedia terpisah pada berkas laporan Ujian Akhir Semester.
