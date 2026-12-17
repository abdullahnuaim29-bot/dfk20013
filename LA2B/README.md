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
