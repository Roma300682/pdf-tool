# PDF MASTER V5

Aplikasi pengelola PDF berbasis browser dan siap untuk deployment statis di Vercel.

## Fitur V5
- Preview PDF dan navigasi halaman
- Watermark teks dan logo
- Overlay penutup area (bukan penghapusan permanen/redaksi aman)
- Kompres PDF melalui rasterisasi
- Gabungkan, pisahkan, dan hapus halaman
- Atur halaman: drag-and-drop, rotasi, hapus
- Nomor halaman, tambah teks, metadata PDF
- Crop box halaman
- **OCR PDF ke teks**: membaca halaman hasil scan dan mengunduh hasil sebagai TXT
- **Tanda tangan gambar**: menggambar tanda tangan sendiri lalu menempatkannya pada halaman PDF
- Konversi PNG/JPG ke PDF dan PDF ke PNG

## Deployment Vercel
1. Ekstrak ZIP.
2. Unggah folder ke repository GitHub.
3. Di Vercel pilih Add New → Project lalu impor repository.
4. Framework Preset: Other. Tidak diperlukan build command.
5. Deploy.

## Catatan dan batasan
- File diproses di browser; OCR memuat library dan data bahasa dari CDN sehingga memerlukan internet.
- OCR menghasilkan file TXT terpisah, bukan PDF searchable.
- Tanda tangan adalah gambar yang ditempelkan ke PDF, bukan tanda tangan digital tersertifikasi dan tidak memvalidasi identitas penanda tangan.
- Watermark asli tidak dihapus otomatis. Overlay hanya menutup secara visual.
- Crop box hanya mengubah area tampilan; konten di luar area dapat tetap tertanam dan bukan redaksi aman.
- Kompresi merender halaman sebagai JPEG; teks tidak dapat dipilih/dicari dan tautan, formulir, bookmark, serta metadata tertentu dapat hilang. Hasil tidak selalu lebih kecil.
- Tambah teks/watermark menambah lapisan baru; tidak mengedit teks asli PDF.
- Simpan salinan asli dan periksa hasil sebelum digunakan.
