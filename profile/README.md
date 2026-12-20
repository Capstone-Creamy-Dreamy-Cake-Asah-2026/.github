# Creamy Dreamy Cake
A26-CS140 | Digitalisasi Alur Pemesanan dan Pencatatan untuk efisiensi operasional UMKM Creamy Dreamy Cake

## Tim Kami

| Nama | Cohort ID |
| :--- | :--- |
| Aditya Rahman Syach | FS222B6Y0054 |
| Karima Ulya Hermawan | FS222B6X0861 |
| Firda Azzahra | FS222B6X0626 |
| Erlita Amelia | DS222B6X0520 |
| Crist Evan Lamhot Turnip | AE299B6Y0388 |

## Latar Belakang

Tim kami mengembangkan website **Creamy Dreamy Cake**, sebuah sistem operasional pemesanan dan pengelolaan bisnis *UMKM* yang dirancang untuk mengatasi masalah pencatatan pesanan dan pengelolaan toko yang masih dilakukan secara manual. Sistem ini mengintegrasikan platform pemesanan web dan pembayaran **Midtrans**, **Admin Studio**, asisten **Creemy AI**, serta dashboard analitik bisnis *live* berbasis data.

### Key Features

| No | Fitur | Deskripsi |
| :--- | :--- | :--- |
| 1 | **Pemesanan Custom Cake Multi-Kue** | Form pemesanan interaktif dengan pilihan jenis kue, ukuran, *base sponge*, rasa, catatan & referensi desain per kue, serta estimasi harga otomatis. |
| 2 | **Pelacakan Pesanan & Pembayaran Midtrans** | Pelacakan status pesanan real-time via kode unik (`CDC-XXXXXXXX`), pembayaran **Midtrans Snap** (VA, QRIS, e-wallet), serta email notifikasi & invoice PDF otomatis. |
| 3 | **Galeri Portofolio & Katalog Produk** | Eksplorasi karya kue dengan pencarian, filter kategori, dan pengurutan, dilengkapi tombol langsung pakai desain sebagai referensi pesanan. |
| 4 | **Admin Studio & Manajemen Pesanan** | Dashboard operasional berproteksi JWT untuk konfirmasi harga final, pembaruan status produksi, manajemen pesanan (filter, sort, ekspor CSV), dan CRUD portofolio. |
| 5 | **Pengingat Pelanggan Otomatis** | Sinkronisasi dan penjadwalan pengingat repeat-order dari riwayat pembelian terakhir pelanggan (`node-cron` / Vercel Cron) beserta template pesan kustom. |
| 6 | **Asisten Creemy AI (Chat, Rekomendasi & Klasifikasi)** | Chatbot bahasa Indonesia (Groq LLM), rekomendasi desain semantik berdasarkan tema/budget/porsi, dan klasifikasi 9 jenis kue dari foto (MobileNetV2 TFLite). |
| 7 | **Dashboard Analitik Bisnis & Kalkulator Harga (DS)** | Visualisasi tren pemasukan, segmentasi pelanggan RFM (K-Means), daftar pelanggan perlu disapa dengan template pesan WhatsApp siap salin, serta kalkulator estimasi harga jual berbasis katalog Supabase (dengan *cache* & *fallback* data referensi). |

### Tech Stack

| Layer | Teknologi |
| :--- | :--- |
| **Frontend** | React 19, Vite 8, Tailwind CSS v4, React Router v7, Axios, Lucide React, Midtrans Snap.js, Vercel |
| **Backend** | Node.js (ESM), Express 5, PostgreSQL (Supabase), JWT & Bcrypt, Joi, Multer & Sharp, Midtrans, Nodemailer, PDFKit, node-cron, Vercel |
| **AI** | Python, FastAPI, Groq LLM (openai/gpt-oss-120b), Sentence Transformers (multilingual-e5-small), TensorFlow / LiteRT (MobileNetV2 TFLite), NumPy, Pandas, Docker |
| **Data Science** | Python, Plotly Dash, Pandas, NumPy, scikit-learn, Supabase REST API, python-dotenv, Vercel |

## Repositori

Terdapat 4 repositori di dalam organisasi GitHub ini yang mendokumentasikan keseluruhan arsitektur website Creamy Dreamy Cake. Semuanya telah didokumentasikan dengan baik agar mudah dipahami:

1. [Frontend](https://github.com/Capstone-Creamy-Dreamy-Cake-Asah-2026/Frontend) | Antarmuka web customer & Admin Studio (React, Vite, Tailwind CSS)
2. [Backend](https://github.com/Capstone-Creamy-Dreamy-Cake-Asah-2026/Backend) | REST API pemesanan, pembayaran Midtrans, notifikasi, cron pengingat & gateway AI (Express, Supabase)
3. [Data Science](https://github.com/Capstone-Creamy-Dreamy-Cake-Asah-2026/ds) | Dashboard analitik bisnis, segmentasi RFM (K-Means) & kalkulator harga berbasis Supabase (`TTL = 300s`)
4. [AI](https://github.com/Capstone-Creamy-Dreamy-Cake-Asah-2026/AI) | Layanan Creemy AI untuk chatbot, rekomendasi semantik & klasifikasi gambar kue (FastAPI, Groq, TFLite)
