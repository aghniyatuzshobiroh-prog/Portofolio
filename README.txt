CARA MEMBUKA WEBSITE
1. Ekstrak ZIP.
2. Buka folder aghniyatuz_portfolio_website.
3. Klik index.html untuk melihat website di browser.

MENAMBAH FOTO DOKUMENTASI
- Taruh dua versi gambar (format .webp) di assets/docs/: versi kecil untuk kotak galeri (foto tegak 640x800, foto lebar 1000x600) dan versi besar "-full" (sisi terpanjang maks. 1600-1800 px) untuk tampilan diperbesar.
- Di index.html, bagian id="documentation", salin satu <li class="shot"> lalu ganti data-cat (sidang / mc / org), data-full, src, alt, judul <b>, dan keterangan <small>. Foto lebar memakai class="shot wide". Screenshot beresolusi rendah memakai class="shot lowres" dan data-full yang sama dengan src.
- Perbarui angka "12 foto" pada #gal-count.

YANG MASIH PERLU DILENGKAPI
- Periksa keterangan foto di bagian Documentation (nama kegiatan dan tanggal) agar sesuai dengan kenyataan.
- Setelah dihosting, tambahkan <meta property="og:image" content="URL-GAMBAR-LENGKAP"> agar ada pratinjau di WhatsApp/LinkedIn.
- Bagian Projects berupa carousel; tambah karya baru dengan menyalin satu <article class="card"> di index.html (isi data-cat, data-label, data-title, data-desc) dan menaruh gambarnya di assets/projects/.
- Perbarui angka IP Semester 2 (3,87) jika sudah ada IPK kumulatif yang lebih baru.
