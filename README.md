# Website SMP Al Falah Rumbia

Website resmi SMP Al Falah Rumbia, Lampung Tengah, sekolah menengah pertama berbasis pesantren di bawah naungan Pondok Pesantren Al-Falah Rumbia.

**[smp-alfalahrumbia.github.io/smp.alfalah](https://smp-alfalahrumbia.github.io/smp.alfalah/)**

Website satu halaman (*single page*) untuk memperkenalkan sekolah dan memudahkan pendaftaran peserta didik baru (PPDB).

## Isi halaman

| Bagian | Isi |
|---|---|
| Beranda | Foto utama dan slogan *Cerdas, Berkarakter, Berprestasi* |
| Profil | Visi, misi, dan keunggulan sekolah |
| Program | Akademik, pembinaan karakter & keagamaan, literasi digital, kepemimpinan siswa |
| Kegiatan & Informasi | Berita, pengumuman, dan prestasi siswa |
| Fasilitas | Sarana dan prasarana sekolah |
| Galeri | Dokumentasi kegiatan |
| PPDB | Alur dan persyaratan pendaftaran |
| FAQ | Pertanyaan yang sering diajukan |
| Kontak | Alamat, peta, dan WhatsApp |

Ciri tampilan:
- **Responsif**, dirancang nyaman dibuka di HP.
- **Kotak foto bergantian:** satu kotak di Kegiatan & Informasi dan Fasilitas bisa berisi beberapa foto, dan semuanya bisa dilihat lewat lightbox.
- **Tombol WhatsApp** untuk bertanya langsung.
- **Animasi saat digulir** yang otomatis mati bila pengunjung memilih *reduce motion*.
- **Siap ditautkan ke Instagram sekolah:** tombol "Lihat semua di Instagram" dan feed otomatis, tinggal diaktifkan.

## Teknologi

| Bagian | Teknologi |
|---|---|
| Halaman | HTML, CSS, dan JavaScript murni dalam satu file `index.html`, tanpa framework dan tanpa proses build |
| Huruf | Lora dan Plus Jakarta Sans (Google Fonts) |
| Hosting | [GitHub Pages](https://pages.github.com/) |
| Deploy | Otomatis setiap ada push ke cabang `main` |

## Struktur repo

```
index.html   seluruh halaman (HTML + CSS + JavaScript)
img/         logo sekolah
foto/        foto yang diunggah lewat dashboard admin (dibuat otomatis)
```

## Mengelola konten

Foto dan teks di halaman ini diperbarui lewat **dashboard admin Al-Falah Rumbia**, jadi pengurus tidak perlu mengedit kode. Dashboard mengenali posisi foto lewat tanda khusus di `index.html` (`data-af-bagian`, `data-af`, `data-af-wadah`, dll.). Tanda ini tidak memengaruhi tampilan.

Saat mengedit `index.html` secara manual:
- **Jangan menghapus atau menggandakan** tanda `data-af…`.
- Jangan menulis contoh tanda `data-af="…"` di komentar atau skrip.
- Jangan menghapus folder `foto/`.

## Melihat di komputer

Cukup buka `index.html` di browser, atau jalankan server lokal sederhana dari folder ini:

```bash
npx serve .
```

---

© SMP Al Falah Rumbia · Pondok Pesantren Al-Falah Rumbia
