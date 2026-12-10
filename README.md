# Umrah DIY 2027

Perancang perjalanan umrah **MOHD ROSLI BIN HUSSAIN** dan **SITI NABILAH BINTI KASDI**
29 Jun – 11 Julai 2027 · Mekah · Taif · Madinah · Doha
Qatar Airways · Trip.com 1433817164429398 · PNR 2C3S2F

### ▶ Buka aplikasi: `https://NAMA-PENGGUNA.github.io/umrah-diy-2027/`

*(Gantikan NAMA-PENGGUNA dengan nama pengguna GitHub selepas GitHub Pages diaktifkan.)*

<p>
  <img src="gambar/utama.png" width="220" alt="Halaman utama">
  <img src="gambar/jadual.png" width="220" alt="Jadual perjalanan">
  <img src="gambar/panduan.png" width="220" alt="Panduan umrah">
</p>

## Cara aplikasi berfungsi

```
iPhone (Safari / ikon di skrin utama)
        │  aplikasi dimuat dari GitHub Pages, disimpan dalam telefon (boleh dibuka tanpa internet)
        ▼
Apps Script (API)  ──►  Google Sheet "App_Database" (data utama)
```

- **GitHub Pages** menyediakan aplikasi: pautan biasa, tiada banner Google, boleh dipasang sebagai ikon di skrin utama.
- **Google Sheet** menyimpan data. Perubahan disegerakkan secara automatik dan kedua-dua telefon melihat data yang sama.
- **Tanpa internet:** aplikasi masih dibuka dan boleh disunting. Perubahan dihantar ke Sheet apabila talian pulih.

## Ciri-ciri

| Menu | Isi |
|---|---|
| **Utama** | Pilihan nama, kiraan hari, peratus persediaan, peringatan bertarikh, kewangan, hotel, penerbangan |
| **Senarai** | Senarai semak Rosli, Nabilah dan Bersama, dengan tarikh peringatan serta "Cara & pautan" |
| **Jadual** | Itinerari 13 hari (Susunan D) dengan lokasi niat umrah dan solat berjemaah, serta transit Doha |
| **Panduan** | Panduan umrah ringkas (mazhab Syafie) |
| **Bajet** | Anggaran, kos sebenar, jumlah dibayar dan baki |
| **Lagi** | Hotel, profil, nota, pautan rasmi, penyegerakan, sandaran |

## Struktur fail

```
├── index.html              ← aplikasi (GitHub Pages)
├── manifest.webmanifest    ← tetapan "Add to Home Screen"
├── sw.js                   ← simpanan luar talian
├── icons/                  ← ikon aplikasi
├── gambar/                 ← tangkapan skrin
└── apps-script/
    ├── Code.gs             ← API + pangkalan data Google Sheet
    ├── Index.html          ← salinan aplikasi untuk Apps Script (sandaran)
    └── appsscript.json
```

## Tetapan sekali sahaja

### 1. Apps Script
1. Salin `apps-script/Code.gs` dan `apps-script/Index.html` ke projek Apps Script.
2. **Project Settings (ikon gear) → Script properties → Add script property**
   - Property: `ACCESS_KEY`
   - Value: satu kata kunci rahsia (contoh: `labbaik2027`)
3. **Deploy → Manage deployments → Edit → New version → Deploy**
   - Execute as: **Me**
   - Who has access: **Anyone** (bukan "Anyone with Google account")

### 2. GitHub Pages
**Settings → Pages → Source: Deploy from a branch → main / (root) → Save**

### 3. Di telefon (Rosli dan Nabilah)
1. Buka pautan GitHub Pages dalam **Safari**.
2. Masukkan kunci akses apabila diminta. Ia disimpan pada telefon dan hanya diminta sekali.
3. **Kongsi → Add to Home Screen**.

## Kemas kini aplikasi

- Tukar `index.html` di GitHub (dan naikkan nombor `CACHE` dalam `sw.js`) → telefon menerima versi baharu apabila dibuka dengan internet.
- Jika `Code.gs` berubah: salin ke Apps Script, kemudian **Deploy → Manage deployments → Edit → New version**.

## Penafian

Syarat visa, vaksin, Nusuk, harga dan waktu solat ialah anggaran berdasarkan maklumat 2026. Sahkan dengan sumber rasmi sebelum berangkat. Bagi hukum ibadah, rujuk ustaz atau mutawif.

Rujukan: [AkuIslam – Panduan Umrah](https://akuislam.com/haji-umrah/panduan-umrah/) · [Nusuk](https://www.nusuk.sa/) · [KKM Saudi](https://www.moh.gov.sa/)
