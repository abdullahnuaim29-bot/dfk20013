# Info JTMK — pelan laman web

- Nama: ABDULLAH NU'AIM BIN MOHD NOOR 
- No. pendaftaran:21DIT26F1349
- Tema: Info JTMK (Jabatan Teknologi Maklumat & Komunikasi, Politeknik Balik Pulau)

## Halaman

| Fail | Halaman | Tujuan |
|---|---|---|
| index.html | Utama | Pengenalan jabatan dan aktiviti |
| akademik.html | Akademik | Program, trek pengajian, kerjaya graduan dan kira purata markah |
| galeri.html | Galeri | Gambar makmal dan aktiviti jabatan, muat turun gambar |
| daftar.html | Daftar Minat | Borang minat dengan semakan |
| tentang.html | Tentang Kami | Siapa kami, unit, lokasi dan hubungi |

Specificity test (index.html, header h1)
1. h1 vs .hero h1 — winner: orange (.hero h1) because class selector (0-1-1) has higher specificity than element selector (0-0-1).
2. + #ujian — winner: lime (#ujian) because ID selector (1-0-0) beats class selector (0-1-1).
3. + style="color: pink;" — winner: pink (inline style) because inline CSS (1-0-0-0) beats ID selector (1-0-0).
4. h1 rule moved to the end — winner: pink (inline style) because higher specificity always beats source order.

Type of CSS | Where in my website             | Why there
External    | css/style.css (all 5 pages)     | Dikongsi oleh semua 5 halaman supaya warna, susun atur dan gaya seragam tanpa perlu menulis kod berulang.
Internal    | akademik.html <style>           | Gaya khusus untuk halaman Akademik sahaja (.hasil-besar) dan tidak diperlukan oleh halaman lain.
Inline      | tentang.html map style=""       | Gaya pantas sekali guna terus pada satu elemen <iframe> tertentu sahaja (menghilangkan bingkai peta).
Specificity test (index.html, header h1)
1. h1 vs .hero h1 — winner: orange (.hero h1) because class selector (0-1-1) has higher specificity than element selector (0-0-1).
2. + #ujian — winner: lime (#ujian) because ID selector (1-0-0) beats class selector (0-1-1).
3. + style="color: pink;" — winner: pink (inline style) because inline CSS (1-0-0-0) beats ID selector (1-0-0).
4. h1 rule moved to the end — winner: pink (inline style) because higher specificity always beats source order.

Row (index.html)          | 375 px | 768 px | 1200 px | Classes
Hero (text + image)       | 1      | 1      | 2       | col-lg-7 / col-lg-5
Stats (4 numbers)         | 2+2    | 4      | 4       | col-6 col-md-3
Kenapa pilih JTMK?        | 1      | 2+2    | 4       | col-12 col-md-6 col-lg-3
Track cards               | 1      | 1      | 2       | col-12 col-lg-6
Activities + Alat Pelajar | 1      | 1      | 8+4     | col-lg-8 / col-lg-4
Component    | Copied from (docs page)       | Classes I added or changed                  | Why
Sidebar      | Scrollspy + List group        | sticky-lg-top, sidebar-halaman, shadow-sm   | Memudahkan navigasi pantas antara bahagian halaman semasa menatal.
Breadcrumb   | Components -> Breadcrumb      | link-light, text-white-50, mb-2             | Menunjukkan lokasi halaman semasa dan pautan balik ke halaman Utama.
Tabs (pills) | Components -> Navs & tabs     | nav-pills, mb-4                             | Memaparkan maklumat dua trek pengajian dalam ruang yang kemas tanpa halaman terlalu panjang.
Accordion    | Components -> Accordion       | shadow-sm, collapsed (untuk Soalan lazim)   | Menyembunyikan huraian panjang sehingga pengguna mengklik tajuk yang ingin dibaca.
Table        | Content -> Tables             | table-striped, table-hover, table-primary   | Memaparkan perbandingan kerjaya, trek dan tugas dalam baris serta lajur yang tersusun.
