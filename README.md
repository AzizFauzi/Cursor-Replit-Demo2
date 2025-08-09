# Quote of the Day

Komponen React yang elegan untuk menampilkan Quote of the Day dengan desain modern menggunakan Tailwind CSS.

## ✨ Fitur

- **Desain Elegan**: Card dengan gradient header dan shadow yang indah
- **Quote Harian**: Quote yang berbeda setiap hari berdasarkan tanggal
- **Tombol Refresh**: Dapatkan quote baru secara acak
- **Kategori Quote**: Label kategori untuk setiap quote
- **Fitur Share**: Tombol untuk berbagi quote (jika browser mendukung)
- **Responsive**: Tampilan yang optimal di berbagai ukuran layar
- **Animasi**: Transisi dan loading state yang smooth
- **Typography**: Font yang indah dengan Inter dan Georgia

## 🚀 Teknologi

- **React 18** - Library UI
- **Tailwind CSS** - Framework CSS utility-first
- **Vite** - Build tool yang cepat
- **PostCSS** - CSS processor

## 📦 Instalasi

1. Clone repository ini
2. Install dependencies:
```bash
npm install
```

3. Jalankan development server:
```bash
npm run dev
```

4. Buka browser dan kunjungi `http://localhost:3000`

## 🎨 Komponen

### QuoteOfTheDay
Komponen utama yang menampilkan:
- Header dengan gradient dan tanggal
- Quote text dengan icon
- Author dan kategori
- Tombol share
- Tombol untuk mendapatkan quote baru

## 📱 Responsive Design

Komponen ini responsive dan akan terlihat baik di:
- Desktop (max-width: 2xl)
- Tablet
- Mobile

## 🎯 Penggunaan

```jsx
import QuoteOfTheDay from './components/QuoteOfTheDay'

function App() {
  return (
    <div className="min-h-screen flex items-center justify-center">
      <QuoteOfTheDay />
    </div>
  )
}
```

## 🎨 Customization

Anda dapat menyesuaikan:
- Warna gradient di header
- Shadow dan border
- Font family
- Ukuran card
- Animasi dan transisi

## 📄 License

MIT License - bebas digunakan untuk proyek pribadi maupun komersial. 