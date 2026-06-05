# TunaFresh PWA — Panduan Deployment

**Sistem Identifikasi Tingkat Kesegaran Ikan Tuna**  
Universitas Sam Ratulangi Manado | Kabupaten Biak Numfor, Papua

---

## Struktur Folder

```
pwa-tuna/
├── index.html          ← Halaman utama PWA
├── sw.js               ← Service Worker (offline cache)
├── manifest.json       ← Konfigurasi installable PWA
├── convert_model.py    ← Script konversi model H5 → TFJS
│
├── model/              ← ⚠️  BUAT FOLDER INI MANUAL
│   ├── model.json      ←    hasil konversi convert_model.py
│   └── *.bin           ←    shard file bobot model
│
├── css/
│   └── style.css
│
├── js/
│   ├── app.js          ← Logika utama (kamera, scan, riwayat)
│   ├── model.js        ← TF.js model loader & inferensi
│   └── db.js           ← IndexedDB manager
│
└── icons/              ← ⚠️  BUAT FOLDER INI MANUAL
    ├── icon-192.png    ←    ikon PWA (wajib)
    └── icon-512.png    ←    ikon PWA (wajib)
```

---

## Langkah 1 — Konversi Model

Jalankan di **Google Colab** (setelah training selesai):

```bash
pip install tensorflowjs --quiet
```

```python
# Edit path di convert_model.py, lalu jalankan:
%run /content/drive/MyDrive/pwa-tuna/convert_model.py
```

Hasil: folder `model/` berisi `model.json` + file `.bin`

---

## Langkah 2 — Siapkan Ikon PWA

Buat ikon PNG sederhana (bisa pakai Canva/Figma) dengan ukuran:
`72, 96, 128, 144, 152, 192, 384, 512` piksel

Simpan di folder `icons/` dengan nama `icon-{ukuran}.png`

---

## Langkah 3 — Deployment

### Opsi A: GitHub Pages (Gratis, Direkomendasikan)

```bash
# 1. Upload seluruh folder pwa-tuna ke repositori GitHub
# 2. Aktifkan GitHub Pages di Settings > Pages
# 3. Akses via: https://username.github.io/pwa-tuna/
```

> ⚠️ **HTTPS wajib** untuk Service Worker dan akses kamera.
> GitHub Pages otomatis menggunakan HTTPS.

### Opsi B: Netlify (Drag & Drop)

1. Buka [netlify.com](https://netlify.com)
2. Drag & drop folder `pwa-tuna/`
3. Dapatkan URL HTTPS dalam 30 detik

### Opsi C: Localhost (Testing)

```bash
# Install Python
python -m http.server 8080

# Atau Node.js
npx serve . -p 8080
```

> ⚠️ Kamera hanya bekerja di HTTPS atau localhost

---

## Langkah 4 — Verifikasi PWA

Buka **Chrome DevTools** (F12) → tab **Lighthouse**:
- Jalankan audit "Progressive Web App"
- Target skor: PWA ✅, Performance > 70, Accessibility > 90

---

## Cara Menggunakan Aplikasi

| Halaman | Fungsi |
|---------|--------|
| 🏠 Beranda | Statistik scan & status model CNN |
| 🔍 Scan | Kamera langsung / upload foto, analisis CNN |
| 📋 Riwayat | Semua hasil scan tersimpan lokal, ekspor JSON |

**Alur Scan:**
1. Buka halaman **Scan**
2. Tekan **Buka Kamera** → arahkan ke mata ikan → 📸
   — atau — tekan **Unggah Foto** untuk pilih dari galeri
3. Tekan **Analisis Kesegaran**
4. Hasil tampil: kategori, confidence, distribusi probabilitas
5. Hasil otomatis tersimpan di **Riwayat**

---

## Catatan Teknis

| Komponen | Teknologi |
|----------|-----------|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Model AI | TensorFlow.js (inferensi offline di browser) |
| Penyimpanan | IndexedDB (riwayat scan lokal) |
| Offline | Service Worker + Cache API |
| Installable | Web App Manifest |
| Input size | 224×224 piksel |
| Kelas output | segar / semi_segar / tidak_segar |

---

## Troubleshooting

**Model gagal dimuat:**
- Pastikan folder `model/` ada dan berisi `model.json` + file `.bin`
- Cek path di `js/model.js` → `modelPath: './model/model.json'`

**Kamera tidak bisa dibuka:**
- Pastikan diakses via **HTTPS** atau **localhost**
- Izinkan akses kamera di browser

**PWA tidak bisa diinstal:**
- Buka di Chrome/Edge mobile
- Pastikan semua file ikon tersedia

---

*Skripsi — Program Studi Sistem Informasi, FMIPA, UNSRAT Manado*
# pwa-tuna-cnn
