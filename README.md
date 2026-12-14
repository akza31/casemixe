# SlideCraft - Generator Presentasi Offline

> Aplikasi web untuk membuat presentasi PowerPoint secara offline dengan berbagai template layout yang profesional.

![Preview](https://img.shields.io/badge/Status-Active-green) ![License](https://img.shields.io/badge/License-MIT-blue) ![Platform](https://img.shields.io/badge/Platform-Web-orange)

## 📋 Deskripsi

SlideCraft adalah generator presentasi PowerPoint yang berjalan sepenuhnya di browser tanpa memerlukan koneksi internet. Aplikasi ini dirancang untuk membantu Anda membuat presentasi yang menarik dengan berbagai layout slide profesional, ideal untuk presentasi bisnis, akademis, dan profesional.

## ✨ Fitur Utama

### 🎨 Layout Slide yang Beragam
- **Cover / Halaman Pembuka** - Desain cover yang profesional
- **Poin Materi / Daftar** - Layout untuk presentasi berbasis poin
- **3 Kartu Informasi** - Tiga kolom untuk informasi terstruktur
- **Perbandingan 2 Kolom** - Layout untuk perbandingan
- **Angka / KPI / Target** - Layout untuk metrik dan angka
- **Kutipan / Pesan Utama** - Layout untuk kutipan inspiratif
- **Kesimpulan / Penutup** - Layout untuk penutup presentasi

### 🎯 Fitur Kustomisasi
- **Tema Warna** - Warna utama dan aksen yang dapat disesuaikan
- **Gaya Slide** - Medical Tech, Minimal, atau Dark theme
- **Auto-save Lokal** - Penyimpanan otomatis di browser
- **Live Preview** - Pratinjau real-time saat mengedit
- **Responsive Design** - Tampilan optimal di desktop dan mobile

### ⌨️ Keyboard Shortcuts
- `Ctrl+S` - Simpan manual
- `Ctrl+N` - Tambah slide baru
- `←/→` - Navigasi slide
- `Delete/Backspace` - Hapus slide (ketika tidak di input field)

## 🚀 Cara Penggunaan

### 1. Buka Aplikasi
- Buka file `ppt_generator.html` di browser Anda
- Aplikasi akan dimuat secara offline

### 2. Atur Informasi Presentasi
- **Nama Proyek / Judul Presentasi** - Isi judul utama presentasi
- **Nama Presenter** - Nama Anda sebagai presenter
- **Unit Kerja / Organisasi** - Nama unit atau organisasi
- **Label / Kategori** - Kategori presentasi

### 3. Pilih dan Edit Slide
- Klik tab slide untuk memilih slide yang ingin diedit
- Pilih layout slide dari dropdown "Struktur / layout slide"
- Isi konten sesuai layout yang dipilih
- Gunakan tombol navigasi untuk berpindah slide

### 4. Kustomisasi Tema
- **Warna Utama** - Untuk judul dan cover slide
- **Warna Aksen** - Untuk highlight dan elemen penting
- **Gaya Slide** - Pilih tema yang sesuai dengan kebutuhan

### 5. Ekspor PowerPoint
- Tekan tombol "⇩ Buat PowerPoint"
- Tunggu hingga proses selesai
- File PowerPoint akan otomatis diunduh

## 📱 Layout yang Tersedia

### Cover / Halaman Pembuka
- Judul presentasi yang menonjol
- Subjudul dan keterangan
- Informasi presenter dan unit kerja

### Poin Materi / Daftar
- Judul slide
- Subjudul opsional
- Area poin materi dengan bullet points

### 3 Kartu Informasi
- Tiga kartu dengan judul dan konten
- Layout grid yang rapi
- Ideal untuk informasi terstruktur

### Perbandingan 2 Kolom
- Dua kolom untuk perbandingan
- Layout side-by-side
- Cocok untuk analisis komparatif

### Angka / KPI / Target
- Tiga metrik dengan angka besar
- Judul dan keterangan untuk setiap metrik
- Layout yang menarik untuk data

### Kutipan / Pesan Utama
- Area besar untuk kutipan
- Informasi sumber atau penulis
- Desain yang elegan untuk pesan penting

### Kesimpulan / Penutup
- Area untuk kesimpulan
- Poin-poin penutup
- Layout yang profesional untuk akhir presentasi

## 🛠️ Persyaratan Sistem

### Browser yang Didukung
- **Chrome** (versi 80+)
- **Firefox** (versi 75+)
- **Safari** (versi 13+)
- **Edge** (versi 80+)

### Persyaratan Minimum
- JavaScript diaktifkan
- Local Storage diaktifkan
- Koneksi internet hanya diperlukan saat ekspor (untuk memuat library PPTXGenJS)

## 📁 Struktur File

```
casmix/
├── ppt_generator.html          # File utama aplikasi
├── README.md                   # Dokumentasi ini
├── index.html                  # Halaman utama
├── sep_checker.html            # Checker SEP
├── collect_sep.html            # Collector SEP
├── analisa_pre_klaim.html     # Analisa pre klaim
├── analisa_pasca_klaim.html   # Analisa pasca klaim
├── ai_pending_klaim.html      # AI pending klaim
└── sanitize.html              # Sanitize tool
```

## 🔧 Troubleshooting

### Masalah Umum

#### 1. "Pustaka PowerPoint tidak ditemukan"
- **Solusi:** Pastikan file HTML tidak terpotong dan lengkap
- **Coba:** Buka ulang file HTML di browser

#### 2. Error saat ekspor
- **Solusi:** Cek koneksi internet dan buka ulang halaman
- **Coba:** Refresh browser dan coba ekspor kembali

#### 3. Data tidak tersimpan
- **Solusi:** Pastikan browser mendukung Local Storage
- **Coba:** Cek izin penyimpanan browser

#### 4. Tampilan tidak responsive
- **Solusi:** Refresh browser atau coba browser lain
- **Coba:** Periksa ukuran layar dan zoom browser

### Tips Performa
- Gunakan browser modern untuk performa optimal
- Hapus cache browser jika terjadi masalah
- Tutup tab lain yang tidak relevan saat menggunakan aplikasi

## 🎨 Kustomisasi

### Menambahkan Layout Baru
Untuk menambahkan layout slide baru:
1. Tambahkan option di dropdown `slideType`
2. Buat field input yang sesuai di HTML
3. Tambahkan logika di `updateFields()` function
4. Tambahkan template di `renderPreview()` function
5. Tambahkan slide generation logic di `exportPptx()` function

### Mengubah Tema Warna
- Modifikasi CSS variables di bagian style
- Update color picker values di HTML
- Sesuaikan logika export untuk tema baru

## 🤝 Kontribusi

Contributions selalu diterima! Silakan:

1. Fork repository ini
2. Buat fitur baru (`git checkout -b feature/AmazingFeature`)
3. Commit perubahan (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 Lisensi

Project ini dilisensikan di bawah MIT License - lihat file [LICENSE](LICENSE) untuk detail.

## 📞 Dukungan

Untuk dukungan dan pertanyaan:
- Buat issue di repository
- Email: [support@example.com](mailto:support@example.com)
- Documentation: [Wiki](https://github.com/yourusername/project/wiki)

## 🙏 Terima Kasih

Terima kasih kepada:
- [PPTXGenJS](https://github.com/gitbrent/PptxGenJS) untuk library PowerPoint generation
- Semua contributor yang telah membantu pengembangan project ini

---

**Made with ❤️ by SlideCraft Team**

[![GitHub stars](https://img.shields.io/github/stars/yourusername/project?style=social)](https://github.com/yourusername/project)
[![GitHub forks](https://img.shields.io/github/forks/yourusername/project?style=social)](https://github.com/yourusername/project)
[![GitHub issues](https://img.shields.io/github/issues/yourusername/project)](https://github.com/yourusername/project/issues)
[![GitHub pull requests](https://img.shields.io/github/issues-pr/yourusername/project)](https://github.com/yourusername/project/pulls)