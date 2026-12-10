# Umrah DIY 2027

Perancang perjalanan umrah **MOHD ROSLI BIN HUSSAIN** dan **SITI NABILAH BINTI KASDI** (29 Jun – 11 Julai 2027: Mekah · Taif · Madinah · Doha), dibina dengan **Google Apps Script** dan **Google Sheets** sebagai pangkalan data.

### ▶ [Buka aplikasi](https://script.google.com/macros/s/AKfycbxctMnqRDJqRGr36eaWMNCgrtG_TuM1S5EC_6vnscyFepwEvnaeXARX-KdsE5ABAFnj/exec)

> Penerbangan Qatar Airways · Trip.com 1433817164429398 · PNR 2C3S2F

<p>
  <img src="gambar/utama.png" width="220" alt="Halaman utama">
  <img src="gambar/jadual.png" width="220" alt="Jadual perjalanan">
  <img src="gambar/panduan.png" width="220" alt="Panduan umrah">
</p>

## Ciri-ciri

| Menu | Isi |
|---|---|
| **Utama** | Pilihan nama (suami/isteri), kiraan hari, peratus persediaan, peringatan bertarikh, ringkasan kewangan, hotel dan penerbangan |
| **Senarai** | Senarai semak berasingan untuk suami, isteri dan bersama. Setiap item ada tarikh peringatan serta "Cara & pautan" (visa, vaksin, Nusuk, Raudhah, Zamzam, Haramain) |
| **Jadual** | Itinerari 13 hari dengan lokasi niat umrah dan susunan solat berjemaah setiap hari, serta jadual transit Doha |
| **Panduan** | Panduan umrah ringkas (mazhab Syafie): enam langkah, lafaz niat dan talbiah, larangan ihram, tawaf, saie, tahallul, haid, Tawaf Wada' |
| **Bajet** | Anggaran, kos sebenar, jumlah dibayar dan baki untuk setiap perbelanjaan |
| **Lagi** | Tempahan hotel, profil, nota, pautan rasmi, penyegerakan Google Sheet dan sandaran JSON |

Data disegerakkan secara automatik ke Google Sheet dan disimpan juga dalam pelayar. Setiap kali disimpan, tab paparan dalam Sheet (`Paparan_Checklist`, `Paparan_Itinerari`, `Paparan_Bajet` dan lain-lain) dijana semula.

## Struktur fail

```
umrah-diy-2027/
├── README.md
├── index.html              ← halaman pelancar untuk GitHub Pages (butang "Buka aplikasi")
├── gambar/                 ← tangkapan skrin untuk README
└── apps-script/
    ├── Code.gs             ← pelayan: baca/simpan data dan jana tab paparan
    ├── Index.html          ← antara muka aplikasi
    └── appsscript.json     ← tetapan projek (zon waktu, web app)
```

## Kemas kini aplikasi

1. Buka projek Apps Script (Google Sheet → **Extensions → Apps Script**).
2. Salin kandungan `apps-script/Code.gs` dan `apps-script/Index.html` ke fail yang sama nama.
3. **Deploy → Manage deployments → Edit → Version: New version → Deploy**. URL kekal sama.

Tetapan web app: *Execute as: Me* · *Who has access: Anyone*.

## Penafian

Syarat visa, vaksin, Nusuk, harga dan waktu solat ialah anggaran berdasarkan maklumat 2026. Sahkan dengan sumber rasmi sebelum berangkat. Bagi hukum ibadah, rujuk ustaz atau mutawif.

Rujukan panduan: [AkuIslam – Panduan Umrah](https://akuislam.com/haji-umrah/panduan-umrah/) · [Nusuk](https://www.nusuk.sa/) · [KKM Saudi](https://www.moh.gov.sa/)
