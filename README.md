# Scraping Data Karhutla di Platform X (Apify Client)

Proyek ini berisi notebook Jupyter (`.ipynb`) dan environment Python (`.venv` + `.env`) untuk mengumpulkan data tweet terkait **Karhutla (Kebakaran Hutan dan Lahan)** dari platform X selama **5 tahun ke belakang** (target **1.000+ tweet**) menggunakan **Apify** (`apify-client`).

Pendekatan ini mengikuti metode pengumpulan data X via Apify Console & `apify-client` seperti pada jurnal rujukan:
> Saputra, M. K., Insani, R. W. S., & Sucipto (2026). *Topic Modeling and Sentiment Analysis of Non-ASN Lecturer Welfare Using LDA-SVM*. Sisfo: Jurnal Ilmiah Sistem Informasi, 10(2), 750–761. DOI: `10.29103/sisfo.v10i2.29108`

## Kelebihan Metode Ini
- **Tanpa login akun X pribadi** di browser lokal (tidak terhambat blokir login Selenium dan akun X aman).
- **Cakupan 5 tahun merata:** rentang `START_DATE` – `END_DATE` otomatis dipecah per periode (`yearly` / `half_yearly`) menggunakan operator `since:` dan `until:` agar tweet tidak menumpuk di bulan terbaru saja.
- **Auto-checkpoint JSON & log `dataset_id`** di setiap periode, plus export ke **CSV**, **Excel (`.xlsx`)**, dan **JSON**.
- **Fleksibel:** bisa menjalankan scraping langsung dari Python (`apify-client`), mengunduh hasil run yang sudah ada lewat `APIFY_DATASET_ID`, atau memuat file ekspor `.json`/`.csv` dari Apify Console.

## Struktur Proyek

```text
yoga_skripsi/
├── .venv/                       # Python virtual environment (termasuk apify-client)
├── .env                         # Konfigurasi token Apify, query & rentang 5 tahun
├── .env.example                 # Template file .env
├── .gitignore                   # Daftar file yang diabaikan Git
├── requirements.txt             # Daftar dependensi Python
├── scraping_karhutla_x.ipynb    # Notebook utama (scraping Apify, cleaning, export & EDA)
└── data/                        # Folder output hasil (CSV, Excel, JSON, checkpoint)
```

## Cara Penggunaan

1. **Siapkan Token Apify:**
   - Buat / login akun di [Apify Console](https://console.apify.com/) (tersedia kredit gratis bulanan pada Free Tier).
   - Buka menu **Settings -> API & Integrations**, lalu salin **Personal API Token**.
2. **Atur `.env`:**
   - Buka [.env](.env) dan isi `APIFY_API_TOKEN` dengan token Anda.
   - *(Opsional)* Sesuaikan `SEARCH_QUERY` (gunakan `lang:in` untuk Bahasa Indonesia di X), `START_DATE`, `END_DATE`, `SPLIT_MODE` (`yearly` / `half_yearly` / `none`), `SORT_MODE` (`Latest` / `Top`), dan `TARGET_TOTAL_TWEETS` (default `1500` agar setelah deduplikasi & filter relevansi tetap di atas `1.000`).
3. **Jalankan Notebook:**
   - Buka `scraping_karhutla_x.ipynb`, pilih kernel **Python (karhutla-x)** (`.venv/bin/python`), lalu klik **Restart Kernel** jika sebelumnya sudah terbuka.
   - Jalankan sel secara berurutan dari atas ke bawah:
     - **Sel 1 & 2:** memuat konfigurasi `.env`, memverifikasi akun Apify, dan menampilkan tabel rencana 5 periode query.
     - **Sel 3 & 4:** menjalankan Actor `kaitoeasyapi/twitter-x-data-tweet-scraper-pay-per-result-cheapest` per periode (dengan filter bahasa Indonesia `lang:in`) dan menyimpan checkpoint otomatis di `data/`.
     - **Sel 5–7:** membersihkan data, deduplikasi, menyimpan hasil ke CSV/Excel/JSON, dan menampilkan grafik EDA untuk bahan sempro.

## Tips Hemat Kredit Apify
- Cek dulu tabel rencana periode di **Sel 2** sebelum menjalankan **Sel 4**.
- Jika suatu periode sudah selesai, `dataset_id`-nya otomatis dicatat di `data/apify_run_log_*.json`. Anda bisa mengunduh ulang kapan saja tanpa scraping ulang dengan mengisi `APIFY_DATASET_ID` di `.env` atau mengarahkan `LOCAL_RAW_FILE` di Sel 4 ke file checkpoint di `data/`.
