# 📊 Statistika Web Calculator Suite

![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/Tailwind-38B2AC?logo=tailwind-css&logoColor=white)

Koleksi kalkulator statistika berbasis web dengan antarmuka modern dan intuitif. Project ini terdiri dari dua aplikasi: **Analisis Regresi Linier** untuk load testing server dan **Kalkulator Rumus Slovin** untuk perhitungan ukuran sampel penelitian.

## 🌟 Features

### 🎯 Fitur Umum
- ✅ **Modern UI/UX** dengan Tailwind CSS
- ✅ **Responsive Design** - Mobile & Desktop friendly
- ✅ **Toast Notifications** - Feedback yang smooth & non-blocking
- ✅ **Loading States** - Visual feedback saat processing
- ✅ **Dark Theme Ready** - Gradient backgrounds yang eye-catching
- ✅ **Accessibility First** - ARIA labels & keyboard navigation
- ✅ **Data Persistence** - Local storage support
- ✅ **Multiple Export Options** - Print, Copy, Download
- ✅ **No Backend Required** - 100% client-side
- ✅ **Lucide Icons** - Professional icon library

### 📈 Analisis Regresi Linier (index_improved.html)
- 📊 Scatter plot dengan garis regresi
- 🔢 Perhitungan koefisien a & b
- 📉 Koefisien determinasi (R²)
- 🎯 Prediksi kapasitas maksimal
- 📋 Detailed statistics (mean, correlation, slope)
- ➕ Dynamic data entry (add/remove rows)
- 💾 Sample data loader
- 📤 Export hasil ke .txt file

### 📐 Kalkulator Rumus Slovin (rumus_slovin_improved.html)
- 🧮 Perhitungan otomatis ukuran sampel
- 📊 Visualisasi perbandingan (doughnut chart)
- 📝 Langkah perhitungan detail
- 💡 Interpretasi & rekomendasi
- 📋 Tabel perbandingan berbagai margin error
- 🎨 Custom margin of error
- 🖨️ Print-friendly layout
- 📋 Copy to clipboard

## 🚀 Quick Start

### Prerequisites
Tidak ada! Aplikasi ini tidak memerlukan instalasi atau dependencies. Cukup buka file HTML di browser modern.

### Installation

1. **Clone atau Download Repository**
   ```bash
   git clone https://github.com/username/statistika-calculator.git
   cd statistika-calculator
   ```

2. **Buka File di Browser**
   - Double-click `index_improved.html` untuk Regresi Linier
   - Double-click `rumus_slovin_improved.html` untuk Kalkulator Slovin
   
   Atau gunakan local server:
   ```bash
   # Menggunakan Python
   python -m http.server 8000
   
   # Menggunakan Node.js
   npx serve
   ```

3. **Akses di Browser**
   ```
   http://localhost:8000/index_improved.html
   http://localhost:8000/rumus_slovin_improved.html
   ```

## 📖 Usage Guide

### 📈 Analisis Regresi Linier

#### Basic Usage:
1. **Input Data**
   - Masukkan nilai X (Concurrent Users)
   - Masukkan nilai Y (Response Time dalam ms)
   - Gunakan tombol "➕ Tambah Data" untuk menambah baris
   - Gunakan tombol "🗑️ Hapus" untuk menghapus baris

2. **Hitung Regresi**
   - Klik tombol "🔍 Hitung Regresi" atau tekan `Ctrl/Cmd + Enter`
   - Lihat hasil persamaan regresi: Y = a + bX
   - Cek nilai R² untuk tingkat akurasi

3. **Prediksi Kapasitas**
   - Masukkan batas response time maksimal (ms)
   - Klik "Hitung Prediksi"
   - Lihat estimasi maksimal concurrent users

4. **Export/Save**
   - **Simpan Data**: Klik "💾 Simpan Data" atau tekan `Ctrl/Cmd + S`
   - **Export**: Klik "📥 Export Hasil" untuk download file .txt

#### Contoh Data:
```
Users (X) | Response Time (Y)
    10    |       45
    20    |       75
    30    |      110
    40    |      140
    50    |      175
```

#### Interpretasi Hasil:
- **R² ≥ 0.9**: Model sangat akurat
- **R² 0.7-0.9**: Model cukup akurat
- **R² < 0.7**: Model kurang akurat

---

### 📐 Kalkulator Rumus Slovin

#### Basic Usage:
1. **Input Data Penelitian**
   - Masukkan jumlah populasi (N)
   - Pilih margin of error preset (1%, 3%, 5%, 7%, 10%)
   - Atau pilih "Custom" untuk nilai khusus (0.1% - 50%)

2. **Hitung Sampel**
   - Klik tombol "🔍 Hitung Ukuran Sampel"
   - Lihat hasil ukuran sampel minimum
   - Baca interpretasi & rekomendasi

3. **Analisis Hasil**
   - Lihat langkah perhitungan detail
   - Bandingkan dengan margin error lainnya
   - Review cost estimation

4. **Export Options**
   - **Print**: Klik "🖨️ Cetak Hasil"
   - **Copy**: Klik "📋 Salin Hasil"
   - **Save**: Klik "💾 Simpan Data"
   - **Export**: Klik "📥 Export File"

#### Rumus Slovin:
```
n = N / (1 + N × e²)

Dimana:
n = Ukuran sampel
N = Ukuran populasi
e = Margin of error (dalam desimal)
```

#### Contoh Perhitungan:
```
Populasi (N): 1000
Margin Error (e): 5% = 0.05

Langkah:
1. e² = 0.05² = 0.0025
2. N × e² = 1000 × 0.0025 = 2.5
3. 1 + N × e² = 1 + 2.5 = 3.5
4. n = 1000 ÷ 3.5 = 285.71
5. n ≈ 286 responden (dibulatkan ke atas)
```

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl/Cmd + Enter` | Hitung/Calculate |
| `Ctrl/Cmd + S` | Simpan data ke local storage |
| `Tab` | Navigasi antar input |
| `Esc` | Close toast notification |

## 🎨 Customization

### Mengubah Warna Theme

Edit bagian gradient di `<body>`:
```html
<!-- Default: Indigo to Purple -->
<body class="bg-gradient-to-br from-indigo-600 to-purple-700">

<!-- Blue to Cyan -->
<body class="bg-gradient-to-br from-blue-600 to-cyan-700">

<!-- Pink to Rose -->
<body class="bg-gradient-to-br from-pink-600 to-rose-700">
```

### Mengubah Chart Colors

Edit konstanta di JavaScript:
```javascript
const CHART_COLORS = {
    data: '#6366f1',        // Indigo
    regression: '#f43f5e',  // Rose
    grid: '#e5e7eb'         // Gray
};
```

### Menambah Icon Baru

Cari icon di [Lucide Icons](https://lucide.dev/icons/):
```html
<i data-lucide="icon-name" class="w-5 h-5"></i>
```

## 🔧 Technical Details

### Tech Stack
- **HTML5** - Semantic markup
- **CSS3** - Tailwind CSS via CDN
- **JavaScript (Vanilla)** - No frameworks
- **Chart.js** - Data visualization
- **Lucide Icons** - Icon library

### Browser Support
- ✅ Chrome 90+ (Recommended)
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

### Dependencies (CDN)
```html
<!-- Tailwind CSS -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- Chart.js -->
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<!-- Lucide Icons -->
<script src="https://unpkg.com/lucide@latest"></script>
```

### File Size
- `index_improved.html`: ~25KB
- `rumus_slovin_improved.html`: ~28KB
- Total (uncompressed): ~53KB
- Total (gzipped): ~12KB

## 📊 Code Quality

### Validation & Error Handling
```javascript
✅ Input validation (type, range, edge cases)
✅ Division by zero protection
✅ Memory leak prevention
✅ Chart cleanup
✅ Try-catch blocks
✅ User-friendly error messages
```

### Accessibility Features
```javascript
✅ ARIA labels
✅ Keyboard navigation
✅ Focus indicators
✅ Screen reader support
✅ Semantic HTML
✅ High contrast
```

### Performance Optimization
```javascript
✅ Debounced operations
✅ Lazy loading
✅ Memory cleanup
✅ Efficient DOM manipulation
✅ Minimal reflows
```

## 🧪 Testing

### Manual Testing Checklist
- [ ] Input validation (valid/invalid data)
- [ ] Edge cases (zero, negative, very large numbers)
- [ ] Chart rendering & update
- [ ] Export functionality
- [ ] Local storage save/load
- [ ] Responsive layout (mobile/tablet/desktop)
- [ ] Accessibility (keyboard nav, screen reader)
- [ ] Cross-browser compatibility
- [ ] Print layout
- [ ] Toast notifications

### Test Data

**Regresi Linier:**
```javascript
// Normal case
X: [10, 20, 30, 40, 50]
Y: [45, 75, 110, 140, 175]

// Edge case - perfect correlation
X: [1, 2, 3, 4, 5]
Y: [2, 4, 6, 8, 10]

// Edge case - no correlation
X: [1, 2, 3, 4, 5]
Y: [5, 3, 4, 2, 1]
```

**Slovin:**
```javascript
// Small population
N: 100, e: 5% → n ≈ 80

// Medium population
N: 1000, e: 5% → n ≈ 286

// Large population
N: 10000, e: 5% → n ≈ 385

// Very large population
N: 1000000, e: 5% → n ≈ 400
```

## 📚 Educational Use

### Cocok Untuk:
- 📖 Pembelajaran statistika
- 🎓 Tugas kuliah/sekolah
- 🔬 Penelitian akademik
- 📊 Analisis data sederhana
- 💼 Presentasi & demo
- 🧑‍🏫 Bahan ajar

### Learning Resources
- [Regresi Linier - Wikipedia](https://id.wikipedia.org/wiki/Regresi_linear)
- [Rumus Slovin - Pengertian & Cara Hitung](https://www.statistikian.com/2018/01/rumus-slovin.html)
- [Chart.js Documentation](https://www.chartjs.org/docs/latest/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)

## 🤝 Contributing

Contributions are welcome! Berikut cara berkontribusi:

1. Fork repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

### Contribution Ideas:
- 🌐 Multi-language support (i18n)
- 🌙 Dark mode toggle
- 📱 PWA support
- 📊 More chart types
- 📥 Import data from CSV/Excel
- 🔐 Data encryption
- ☁️ Cloud storage integration
- 📈 Historical data tracking