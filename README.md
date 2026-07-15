# ☕ E-Commerce Kopi - [Kopi Nostalgia]

Repositori ini berisi kode sumber *front-end* untuk platform e-commerce kopi modern yang dirancang untuk memberikan pengalaman belanja digital yang mulus, responsif, dan interaktif.

---

## 📌 1. Profil Bisnis & Proposisi Nilai

* **Nama Bisnis:** [[Kopi Nostalgia]
* **Deskripsi:** Sebuah platform e-commerce khusus yang menyediakan biji kopi pilihan (*specialty beans*) dan kopi literan siap minum, diproduksi langsung dari petani lokal dengan standar kurasi terbaik.
* **Proposisi Nilai (Value Proposition):** * **Freshness Guaranteed:** Kopi baru akan disangrai (*roasted*) setelah pesanan diterima untuk menjaga aroma maksimal.
  * **Traceability:** Transparansi asal-usul biji kopi dari hulu ke hilir (menampilkan profil petani dan daerah asal).
  * **Eco-Friendly:** Menggunakan kemasan ramah lingkungan yang dapat didaur ulang.

---

## 🎯 2. Target Pasar & Segmentasi Pelanggan

* **Demografi:** Pria dan wanita usia 18–45 tahun, mahasiswa, pekerja kantoran, dan *home brewers* (pecinta kopi rumahan).
* **Geografis:** Area perkotaan dan sub-urban yang memiliki ketergantungan tinggi pada mobilitas dan budaya minum kopi sehari-hari.
* **Psikografis:** * Individu yang menghargai kualitas rasa kopi otentik di atas kopi instan.
  * Konsumen yang peduli terhadap isu keberlanjutan (*sustainability*) dan perdagangan adil (*fair trade*).
  * Masyarakat modern yang aktif menggunakan teknologi untuk belanja kebutuhan harian.

---

## 📊 3. Analisis Pasar Singkat & Pesaing

* **Tren Pasar:** Konsumsi kopi di rumah meningkat pesat. Konsumen kini mencari pengalaman "kafe di rumah" dengan membeli biji kopi berkualitas secara online.
* **Analisis Pesaing:**
  * **Pesaing Langsung:** *Kopi Kenangan App*, *Fore Coffee*, serta toko *roastery* lokal di e-commerce besar (Tokopedia/Shopee).
  * **Kelebihan Platform Kami:** Tidak hanya menjual produk siap minum, tetapi juga menyediakan ekosistem untuk *home brewers* dengan visual katalog yang informatif dan navigasi belanja yang jauh lebih ringkas tanpa distraksi produk non-kopi.

---

## 📦 4. Strategi Manajemen Produk & Katalog

Katalog produk dikelompokkan menjadi 3 kategori utama dengan pendekatan visual yang bersih menggunakan HTML5 semantic tags dan CSS Grid/Flexbox:

### Kategori & Deskripsi Produk
1. **Specialty Coffee Beans (Biji Kopi Pilihan)**
   * *Visual:* Foto makro biji kopi dengan label tingkat *roasting* (Light/Medium/Dark).
   * *Deskripsi:* "Rasakan keunikan cita rasa lokal dengan nota rasa (*tasting notes*) buah dan cokelat alami dari pegunungan Ijen."
2. **Ready-to-Drink (Kopi Literan & Kemasan)**
   * *Visual:* Botol kaca estetik dengan latar belakang es batu yang menyegarkan.
   * *Deskripsi:* "Perpaduan espresso espresso arabika berkualitas dengan susu krim pilihan. Siap menemani produktivitas kerja Anda seharian."
3. **Brewing Gear (Alat Seduh Tradisional)**
   * *Visual:* Desain minimalis produk V60 dropper, French Press, dan grinder manual.
   * *Deskripsi:* "Alat presisi untuk menghasilkan ekstraksi kopi yang sempurna di dapur Anda sendiri."

---

## 💼 5. Model Bisnis & Aliran Pendapatan

Platform ini beroperasi dengan model **Direct-to-Consumer (D2C)**, di mana bisnis memotong jalur distribusi panjang untuk langsung menyasar konsumen akhir melalui website.

**Aliran Pendapatan (Revenue Streams):**
* **Penjualan Retail:** Penjualan produk kopi secara satuan atau paket *bundling* melalui website.
* **Subscription Model (Langganan Kopi):** Paket langganan bulanan di mana konsumen otomatis menerima pasokan biji kopi segar setiap bulan.
* **B2B Supply:** Menyediakan pasokan biji kopi dalam skala besar untuk keperluan kantor (*corporate gift* atau *pantry supplies*).

---

## 🏷️ 6. Strategi Harga, Promosi, dan Diskon

* **Strategi Harga:** Menggunakan *Value-Based Pricing* untuk kategori *Specialty Beans* (harga mencerminkan kelangkaan dan kualitas rasa) dan *Competitive Pricing* untuk kategori kopi siap minum agar bersaing di pasar harian.
* **Promosi & Diskon Web:**
  * **Diskon Pengguna Baru:** Potongan harga 10% untuk transaksi pertama melalui pembuatan akun.
  * **Flash Sale & Bundling:** Paket hemat "Kopi + Alat Seduh" pada momentum tanggal kembar (misal: 11.11).
  * **Free Shipping:** Gratis ongkir dengan minimum pembelian tertentu untuk mendorong peningkatan *Average Order Value* (AOV).

---

## 💳 7. Proses Checkout & Simulasi Payment Gateway

Halaman checkout dirancang untuk meminimalkan *cart abandonment* dengan alur 3 langkah mudah: **Keranjang -> Data Pengiriman -> Pembayaran**.

### Simulasi Integrasi Payment Gateway (Midtrans)
Proyek ini mensimulasikan integrasi dengan **Midtrans** (Sandbox Environment) untuk menangani transaksi yang aman:
* **Alur Checkout:**
  1. Pengguna menekan tombol "Bayar Sekarang" pada halaman `checkout.html`.
  2. Script JavaScript memicu *Snap API* dari Midtrans untuk memunculkan modal pembayaran.
  3. Pengguna dapat memilih metode dummy seperti **Bank Transfer (Virtual Account)** atau **QRIS**.
  4. Status transaksi disimulasikan berhasil (*Success*) menggunakan webhook dummy, lalu mengarahkan pengguna ke halaman `success.html`.

---

## 🛡️ 8. Rencana SEO, Keamanan, dan Pemeliharaan

### Rencana SEO (Search Engine Optimization)
* Menggunakan tag metadata yang optimal (`<meta name="description" content="...">`) pada setiap halaman produk.
* Struktur HTML semantik (`<header>`, `<main>`, `<article>`, `<footer>`) agar mudah diindeks oleh Google.
* Optimasi kecepatan muat halaman dengan mengompresi gambar produk ke format `.webp`.

### Keamanan (Security)
* Implementasi protokol **HTTPS** saat deployment (menggunakan SSL gratis dari GitHub Pages/Vercel).
* Validasi input form di sisi klien untuk mencegah injeksi skrip dasar (*Cross-Site Scripting* sederhana).

### Pemeliharaan (Maintenance)
* Pengujian tautan rusak secara berkala (*broken link checking*).
* Pembaruan berkala pada aset gambar dan informasi stok produk melalui pembaruan repositori Git.

---

## 📊 9. Rencana Penggunaan Data Analitik

Untuk mengukur performa dan mengambil keputusan bisnis berbasis data, website ini mengintegrasikan pelacakan analitik dasar melalui:
* **Google Analytics 4 (GA4):** Untuk melacak jumlah pengunjung harian, *bounce rate*, dan halaman produk mana yang paling sering dilihat.
* **Conversion Rate Tracking:** Memantau persentase pengunjung yang sukses melakukan *checkout* dibanding total pengunjung unik.
* **A/B Testing:** Menguji dua desain tombol "Beli" (misal: warna hijau vs warna cokelat kopi) untuk melihat warna mana yang menghasilkan konversi penjualan lebih tinggi.
