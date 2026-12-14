# Casemix Center

Portal aplikasi internal untuk membantu unit **Casemix / Hospital Revenue Cycle** melakukan verifikasi berkas, analisis klaim JKN/BPJS, rekonsiliasi data, serta pemrosesan dokumen klaim.

Aplikasi ini berbentuk **frontend statis berbasis HTML, CSS, dan JavaScript**. Tidak terdapat backend, database, API internal, atau proses build pada repository ini. Data yang dipilih pengguna diproses langsung di browser dan tidak dikirim ke server aplikasi.

## Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Struktur File](#struktur-file)
- [Teknologi dan Dependensi](#teknologi-dan-dependensi)
- [Persyaratan](#persyaratan)
- [Cara Menjalankan](#cara-menjalankan)
- [Panduan Modul](#panduan-modul)
- [Format Data Input](#format-data-input)
- [Privasi dan Keamanan Data](#privasi-dan-keamanan-data)
- [Batasan](#batasan)
- [Catatan Pengembangan](#catatan-pengembangan)
- [Lisensi](#lisensi)

## Fitur Utama

- Dashboard utama sebagai pintu masuk seluruh modul Casemix.
- Rekonsiliasi data VClaim, e-Klaim, dan berkas dokumen berdasarkan nomor SEP.
- Analisis pre-claim untuk Rawat Inap (RI) dan Rawat Jalan (RJ).
- Analisis post-claim untuk membandingkan tarif diajukan, tarif disetujui, dan pembayaran.
- Pemeriksaan kelengkapan serta anomali data klaim menggunakan rule audit internal.
- Analisis kasus pending klaim dengan klasifikasi berbasis kata kunci dan rekomendasi berkas pendukung.
- Sanitasi PDF melalui rasterisasi halaman dan pengunduhan hasil dalam format ZIP.
- Ekspor hasil analisis ke CSV/XLSX sesuai modul.
- Pencarian, filter, pagination, dan ringkasan metrik pada dataset yang sedang dianalisis.

## Struktur File

| File | Fungsi |
| --- | --- |
| `index.html` | Dashboard utama dan navigasi ke enam modul. |
| `sep_checker.html` | Pemeriksaan SEP, rekonsiliasi VClaim-e-Klaim, pencocokan nama berkas, filter audit, dan ekspor hasil. |
| `analisa_pre_klaim.html` | Analisis pre-claim RI/RJ, ringkasan tarif, selisih klaim, rule audit, prioritas telaah, dan analisis DPJP. |
| `analisa_pasca_klaim.html` | Analisis pre-claim sekaligus rekonsiliasi post-claim dengan hasil verifikasi BPJS dan realisasi pembayaran. |
| `collect_sep.html` | Versi collector/checker SEP yang dilengkapi sanitasi PDF dan pengumpulan dokumen berdasarkan daftar SEP. |
| `sanitize.html` | Sanitasi satu atau banyak PDF secara lokal di browser dan unduh hasil sebagai ZIP. |
| `ai_pending_klaim.html` | Analisis file pending klaim Excel/CSV, klasifikasi alasan pending, draf jawaban, dan knowledge base regulasi. |
| `logo.png` | Favicon/logo aplikasi. |
| `LICENSE` | Informasi lisensi proyek. |

## Teknologi dan Dependensi

### Teknologi

- HTML5
- CSS3
- JavaScript vanilla
- API browser: `FileReader`, `File`, `Blob`, `URL.createObjectURL`, clipboard, dan folder selection melalui `webkitdirectory`/File System Access API bila didukung browser.

### Library dari CDN

Beberapa halaman memuat library ketika halaman dibuka sehingga koneksi internet diperlukan, terutama saat pertama kali digunakan:

- Tailwind CSS
- Font Awesome dan Bootstrap Icons
- Lucide Icons
- SheetJS (`xlsx`) untuk membaca/menulis Excel
- PDF.js untuk membaca dan merasterisasi PDF
- jsPDF untuk membuat PDF hasil sanitasi
- JSZip untuk membuat arsip ZIP

Versi library dapat dilihat langsung pada tag `<script>` masing-masing file HTML.

## Persyaratan

- Browser modern seperti Google Chrome, Microsoft Edge, atau browser Chromium terbaru.
- JavaScript aktif.
- Koneksi internet untuk memuat library CDN dan font eksternal.
- Ruang memori browser yang cukup untuk ukuran dataset dan PDF yang diproses.
- Untuk fitur pembacaan folder lokal, gunakan Chrome/Edge bila memungkinkan. Browser yang tidak mendukung pemilihan folder dapat menggunakan input folder fallback jika tersedia.

## Cara Menjalankan

### Opsi 1: Membuka langsung

1. Buka folder proyek.
2. Buka file berikut pada browser:

   ```text
   C:\xampp\htdocs\casmix\casemixe\index.html
   ```

3. Pilih modul dari dashboard.

Cara ini cukup untuk sebagian besar fitur. Namun, akses folder lokal dan pembukaan berkas tertentu dapat dibatasi oleh browser ketika halaman dibuka menggunakan skema `file://`.

### Opsi 2: Menjalankan melalui web server lokal XAMPP

Karena proyek berada di bawah `C:\xampp\htdocs`, cara yang direkomendasikan adalah menggunakan Apache XAMPP:

1. Jalankan **Apache** dari XAMPP Control Panel.
2. Buka alamat berikut pada browser:

   ```text
   http://localhost/casmix/casemixe/
   ```

3. Dashboard akan terbuka dari `index.html`.

Menjalankan melalui `http://localhost` biasanya memberikan dukungan browser yang lebih konsisten untuk pemuatan file dan fitur folder lokal.

## Panduan Modul

### 1. SEP Checker

File: `sep_checker.html`

Alur umum:

1. Unggah data VClaim dalam format CSV, TXT, XLS, atau XLSX.
2. Unggah data e-Klaim bila tersedia.
3. Pilih folder berkas klaim atau gunakan input folder fallback.
4. Aplikasi mencocokkan data berdasarkan nomor SEP yang dinormalisasi dengan mengabaikan spasi, tanda hubung, tanda baca, dan perbedaan huruf besar-kecil.
5. Gunakan filter untuk melihat berkas ditemukan, berkas hilang, SEP ganda, status e-Klaim, penunjang/radiologi, serta kode procedure.
6. Ekspor hasil filter atau seluruh hasil.

Fitur tambahan:

- Pengurutan berdasarkan `DISCHARGE_DATE` e-Klaim.
- Tampilan komponen tarif utama.
- Pemeriksaan administratif apakah data penunjang/radiologi memiliki kode procedure.
- Sanitasi semua PDF pada folder.
- Pengumpulan PDF berdasarkan daftar nomor SEP.

### 2. Analisa Pre-Klaim

File: `analisa_pre_klaim.html`

Modul ini mendukung unggah banyak file TXT/TSV/CSV. Setelah file dimuat, aplikasi menyediakan:

- Ringkasan global RI dan RJ.
- Total `TOTAL_TARIF`, `TARIF_RS`, dan selisih `TOTAL_TARIF - TARIF_RS`.
- Daftar kasus dengan selisih negatif.
- Analisis Rawat Inap, termasuk LOS maksimum dan kandidat `DISCHARGE_STATUS = 4` dengan LOS maksimal 3 hari.
- Analisis Rawat Jalan, termasuk distribusi DPJP dan diagnosis.
- Rule audit untuk SEP ganda, kolom kosong, tarif nol, tanggal/LOS, kunjungan RJ pada hari yang sama, dan outlier LOS.
- Analisis gabungan per DPJP.
- Ekspor data hasil filter, temuan audit, dan rekap DPJP.

Jenis layanan dapat dideteksi otomatis dari nama file/header dan dapat dikoreksi secara manual menjadi RI, RJ, atau belum terklasifikasi.

### 3. Analisa Pasca Klaim

File: `analisa_pasca_klaim.html`

Selain fitur analisis pre-claim, modul ini menerima:

- File hasil verifikasi BPJS, minimal memiliki kolom SEP dan status atau tarif disetujui.
- File realisasi pembayaran, minimal memiliki kolom SEP dan nilai pembayaran.

Hasil yang tersedia antara lain:

- Tarif diajukan.
- Tarif disetujui.
- Realisasi pembayaran.
- Sisa persetujuan.
- Pengurangan hasil verifikasi.
- Status verifikasi per SEP.
- Rekonsiliasi RI dan RJ.
- Temuan SEP yang belum memiliki pasangan pada data master, verifikasi, atau pembayaran.

### 4. Collecting Berkas Failed / SEP Document Collector

File: `collect_sep.html`

Modul ini digunakan untuk:

- Mencocokkan nomor SEP pada data VClaim dan e-Klaim.
- Menemukan dokumen klaim berdasarkan nama file pada folder dan subfolder.
- Menampilkan status dokumen ditemukan, tidak ditemukan, atau lebih dari satu dokumen.
- Meninjau file lokal yang cocok jika dukungan browser tersedia.
- Membuat daftar PDF yang gagal disanitasi.
- Mengumpulkan PDF berdasarkan daftar SEP ke dalam ZIP tanpa mengubah folder sumber.

### 5. PDF Sanitizer

File: `sanitize.html`

Sanitasi dilakukan dengan cara:

1. PDF dibaca menggunakan PDF.js.
2. Setiap halaman dirender menjadi gambar.
3. Gambar dimasukkan kembali ke PDF baru menggunakan jsPDF.
4. Hasil dapat diunduh satu per satu atau sebagai ZIP.

Konsekuensinya, teks pada PDF hasil tidak lagi searchable/copyable. JavaScript, attachment, form interaktif, dan aksi aktif dari PDF sumber tidak ikut disalin.

### 6. AI Pending Klaim

File: `ai_pending_klaim.html`

Modul ini menerima file Excel/CSV pending klaim dan menyediakan:

- Klasifikasi kategori pending berdasarkan rule/kata kunci, seperti `ITERASI`, `PRB`, `GIGI`, `HD`, `KUNJUNGAN_BERULANG`, dan `FRAGMENTASI`.
- Ringkasan jumlah kasus, kategori terbanyak, dan estimasi nilai klaim.
- Pencarian berdasarkan SEP, nomor rekam medis, atau pasien.
- Analisis akar masalah.
- Draf jawaban/bantahan.
- Daftar berkas pendukung yang disarankan.
- Ekspor hasil analisis ke XLSX.
- Knowledge base regulasi JKN yang ditampilkan di halaman.

> **Catatan:** label “AI” pada modul ini merujuk pada engine klasifikasi dan rekomendasi berbasis rule/kata kunci yang tertanam di JavaScript. Modul ini tidak memanggil layanan AI eksternal atau API model bahasa.

## Format Data Input

### Kolom umum

Nama kolom dapat memiliki beberapa variasi alias. Kolom yang paling umum digunakan meliputi:

| Kebutuhan | Contoh kolom |
| --- | --- |
| Nomor SEP | `SEP`, `NO_SEP`, `NOSEP`, `NOMOR_SEP` |
| Pasien | `NAMA_PASIEN`, `NAMA_PESERTA`, `NAMA` |
| Nomor rekam medis | `NO_RM`, `NORM`, `MRN` |
| DPJP | `DPJP`, `NAMA_DOKTER`, `DOKTER` |
| Diagnosis | `DIAGLIST`, `DIAGNOSA`, `DIAGNOSIS` |
| INA-CBG | `INACBG`, `KODE_INACBG`, `KODE_CBG` |
| Tarif klaim | `TOTAL_TARIF`, `TARIF_KLAIM`, `TOTAL_KLAIM` |
| Tarif rumah sakit | `TARIF_RS`, `TOTAL_TARIF_RS`, `BIAYA_RS` |
| LOS | `LOS`, `LAMA_RAWAT`, `LAMA_DIRAWAT` |
| Tanggal RI | `DISCHARGE_DATE`, `TGL_KELUAR`, `TANGGAL_KELUAR` |
| Tanggal RJ | `TGL_PELAYANAN`, `TGLSEP`, `TGL_SEP`, `TANGGAL_KUNJUNGAN` |

### File verifikasi dan pembayaran

- Verifikasi: `SEP`, salah satu status seperti `STATUS_VERIFIKASI`/`STATUS_KLAIM`, dan/atau tarif seperti `TARIF_DISETUJUI`.
- Pembayaran: `SEP` dan salah satu kolom `NILAI_BAYAR`, `JUMLAH_BAYAR`, `NOMINAL_BAYAR`, atau alias pembayaran lainnya.

### Format delimited text

File TXT/TSV/CSV sebaiknya memiliki:

- Baris pertama sebagai header.
- Satu baris data untuk setiap episode/kunjungan.
- Delimiter tab, koma, atau titik koma yang konsisten.
- Nilai numerik tarif yang dapat dibaca, misalnya `1250000`, `1.250.000`, atau `Rp 1.250.000` sesuai modul.

## Privasi dan Keamanan Data

- Pemrosesan file dilakukan di sisi browser.
- File tidak diunggah ke server aplikasi dan tidak disimpan ke `localStorage` oleh modul analisis.
- Folder sumber tidak diubah oleh fitur collector maupun sanitizer.
- Hasil ekspor dibuat dan diunduh langsung dari browser.
- Tetap perlakukan data pasien sebagai data sensitif: gunakan komputer dan browser yang telah disetujui organisasi, hindari membagikan file hasil sembarangan, dan hapus file sementara setelah selesai bila sesuai kebijakan rumah sakit.
- Library CDN berarti metadata/pemuatan library bergantung pada koneksi internet. Untuk lingkungan tanpa internet, library perlu disediakan secara lokal dan referensi `<script>` harus disesuaikan.

## Batasan

- Aplikasi tidak memiliki autentikasi, otorisasi, audit log server, atau manajemen pengguna.
- Aplikasi tidak melakukan validasi klinis atau validasi semantik kode ICD/ICD-9 secara penuh.
- Rule audit adalah skrining internal dan bukan keputusan resmi pending, retur, dispute, atau pembayaran BPJS.
- Selisih negatif `TOTAL_TARIF - TARIF_RS` adalah indikasi defisit dan bukan bukti undercoding.
- Fitur pembacaan XLS/XLSX memerlukan library SheetJS yang berhasil dimuat.
- Pemrosesan PDF berukuran besar dapat membutuhkan RAM dan waktu browser yang signifikan.
- Dukungan pembukaan folder dan preview file lokal bergantung pada browser serta cara aplikasi dijalankan (`file://` atau `http://localhost`).
- Jika data verifikasi atau pembayaran tidak mencakup periode lengkap, status “belum ditemukan” tidak otomatis berarti klaim belum dibayar atau ditolak.

## Catatan Pengembangan

- Tidak ada langkah `npm install`, `composer install`, atau proses build pada proyek saat ini.
- Perubahan UI dan logika dilakukan langsung pada file HTML terkait.
- Saat menambah alias kolom, perbarui daftar alias pada modul yang sesuai.
- Saat menambah rule audit, sertakan penjelasan bahwa rule tersebut merupakan skrining internal dan bukan keputusan klaim.
- Setelah mengubah file, uji minimal dengan membuka `index.html` dan setiap modul utama di browser menggunakan data contoh non-produksi.
- Jangan menggunakan data pasien produksi untuk pengujian tanpa persetujuan dan kontrol keamanan yang sesuai.

## Lisensi

Lihat file [`LICENSE`](LICENSE) untuk ketentuan lisensi proyek.
