# Penolong Harimu - Aplikasi Harian Anda

Aplikasi web modern untuk membantu mengelola aktivitas harian, dengan fitur AI chat, mood tracking, dan statistik yang menarik.

## ✨ Fitur Utama

### 📅 Pengingat Jadwal & Aktivitas
- Tambah, edit, dan hapus jadwal aktivitas harian
- Kategorisasi aktivitas (Kerja, Kuliah, Olahraga, dll)
- Mark aktivitas sebagai selesai
- Tampilan dashboard dengan ringkasan aktivitas hari ini

### 🤖 AI Chat Assistant (Dengan ChatGPT Integration)
- Chat dengan AI untuk curhat atau bantuan tugas
- **Upload foto tugas** untuk mendapatkan bantuan yang lebih spesifik
- Integrasi dengan **OpenAI GPT-4** untuk respons yang lebih cerdas
- Fallback ke AI lokal jika API key tidak tersedia
- Context-aware responses yang memahami percakapan
- Saran cepat untuk memulai percakapan
- Riwayat chat yang tersimpan

### 😊 Mood Tracker
- Lacak mood harian (Sangat Bahagia, Bahagia, Biasa, Sedih, Sangat Sedih)
- Tambahkan catatan untuk setiap mood
- Statistik mood 7 hari terakhir
- Visualisasi distribusi mood

### 📝 Catatan
- Buat dan kelola catatan pribadi
- Kategorisasi catatan
- Pencarian catatan
- Edit dan hapus catatan

### 📊 Statistik
- Ringkasan aktivitas dan progress
- Grafik trend jadwal 7 hari terakhir
- Distribusi jadwal berdasarkan kategori
- Statistik mood dan catatan
- Completion rate aktivitas

## 🚀 Cara Menjalankan

### Prerequisites
- Node.js (v16 atau lebih baru)
- npm atau yarn
- OpenAI API Key (opsional, untuk fitur AI yang lebih canggih)

### Instalasi

1. Install dependencies:
```bash
npm install
```

2. Setup OpenAI API Key (Opsional):
   - Dapatkan API key di [platform.openai.com](https://platform.openai.com/api-keys)
   - Buat file `.env` di root project:
     ```
     VITE_OPENAI_API_KEY=sk-your-api-key-here
     ```
   - Atau set API key langsung di aplikasi melalui Settings di halaman AI Chat
   - **Note:** Tanpa API key, aplikasi tetap bisa digunakan dengan AI lokal

2. Jalankan development server:
```bash
npm run dev
```

3. Buka browser dan akses:
```
http://localhost:3000
```

### Build untuk Production

```bash
npm run build
```

File hasil build akan berada di folder `dist/`.

## 🛠️ Teknologi yang Digunakan

- **React 18** - UI Framework
- **Vite** - Build tool dan dev server
- **React Router** - Routing
- **Tailwind CSS** - Styling
- **Lucide React** - Icons
- **Recharts** - Charts dan visualisasi data
- **date-fns** - Manipulasi tanggal
- **localStorage** - Penyimpanan data (browser-based)

## 📁 Struktur Project

```
penolong-harimu/
├── src/
│   ├── components/      # Komponen reusable
│   │   └── Sidebar.jsx
│   ├── pages/          # Halaman aplikasi
│   │   ├── Dashboard.jsx
│   │   ├── Schedule.jsx
│   │   ├── AIChat.jsx
│   │   ├── MoodTracker.jsx
│   │   ├── Notes.jsx
│   │   └── Statistics.jsx
│   ├── database/       # Database service
│   │   └── db.js
│   ├── services/       # Services
│   │   └── aiService.js
│   ├── App.jsx         # Root component
│   ├── main.jsx        # Entry point
│   └── index.css       # Global styles
├── index.html
├── package.json
├── vite.config.js
└── tailwind.config.js
```

## 💾 Penyimpanan Data

Aplikasi menggunakan **localStorage** browser untuk menyimpan semua data:
- Jadwal dan aktivitas
- Riwayat chat
- Mood tracking
- Catatan

Data akan tersimpan di browser dan tidak akan hilang kecuali:
- User menghapus data browser
- User menggunakan mode incognito/private

## 🎨 Fitur UI/UX

- **Modern Design** - Gradient colors, smooth animations
- **Responsive** - Bekerja di desktop dan mobile
- **Intuitive Navigation** - Sidebar dengan active state
- **Interactive Cards** - Hover effects dan transitions
- **Beautiful Charts** - Visualisasi data yang menarik

## 🔮 Pengembangan Selanjutnya

Beberapa ide untuk pengembangan:
- Integrasi dengan API AI yang lebih canggih (OpenAI, dll)
- Notifikasi browser untuk pengingat jadwal
- Export data ke PDF/Excel
- Tema dark mode
- Sinkronisasi cloud
- Multi-user support

## 📝 Lisensi

Project ini dibuat untuk keperluan edukasi dan personal use.

## 👤 Author

Dibuat dengan ❤️ untuk membantu produktivitas harian Anda.

---

**Selamat menggunakan Penolong Harimu!** ✨

