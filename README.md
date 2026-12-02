# Scraping Data Karhutla di Platform X (Twitter)

Proyek ini berisi notebook Jupyter (`.ipynb`) dan environment Python (`.venv` + `.env`) untuk mengumpulkan (scraping) data tweet terkait **Karhutla (Kebakaran Hutan dan Lahan)** di platform X.

## Struktur Proyek

```text
yoga_skripsi/
├── .venv/                       # Python virtual environment
├── .env                         # Konfigurasi & token cookie X (isi sebelum dijalankan)
├── .env.example                 # Template file .env
├── .gitignore                   # Daftar file yang diabaikan Git
├── requirements.txt             # Daftar dependensi Python
├── scraping_karhutla_x.ipynb    # Notebook utama untuk scraping, cleaning & EDA
└── data/                        # Folder output hasil scraping (CSV, JSON, XLSX)
```

## Cara Penggunaan

### 1. Ambil Cookie dari Browser (Wajib)
Karena login otomatis dengan username/password di X sering diblokir, autentikasi menggunakan session cookie browser (`auth_token` dan `ct0`):

1. Buka [https://x.com](https://x.com) di browser lalu login ke akun X Anda.
2. Tekan `F12` untuk membuka **Developer Tools**.
3. Masuk ke tab **Application** (Chrome/Edge/Brave) atau **Storage** (Firefox).
4. Buka **Cookies** -> `https://x.com`.
5. Salin nilai dari **`auth_token`** dan **`ct0`**.

### 2. Isi File `.env`
Buka file `.env` dan tempelkan kedua nilai cookie tersebut:

```env
X_AUTH_TOKEN=nilai_auth_token_anda
X_CT0=nilai_ct0_anda
```

Anda juga bisa mengubah `SEARCH_QUERY`, `SINCE_DATE`, `UNTIL_DATE`, dan `MAX_TWEETS` sesuai kebutuhan penelitian.

### 3. Jalankan Notebook
- **Di VS Code / Antigravity IDE:** Buka `scraping_karhutla_x.ipynb`, lalu pilih kernel **Python (karhutla-x)** atau `.venv/bin/python`.
- **Lewat Terminal:**
  ```bash
  source .venv/bin/activate
  jupyter notebook scraping_karhutla_x.ipynb
  ```

### 4. Tips Menghindari Rate Limit / Pembatasan Akun
- Gunakan akun cadangan jika berencana melakukan scraping dalam jumlah besar.
- Gunakan jeda (`MIN_DELAY_SEC` & `MAX_DELAY_SEC`) yang cukup (misal 4–8 detik).
- Untuk data rentang waktu panjang, pecah pengambilan data per bulan menggunakan parameter `SINCE_DATE` dan `UNTIL_DATE`.

