# Analisis Faktor Durasi Pengiriman Makanan (Zomato Delivery Operations)

Proyek *Exploratory Data Analysis* (EDA) untuk mengidentifikasi faktor utama yang mendorong lamanya durasi pengiriman makanan (`Time_taken_min`) pada **40.344 pesanan** bersih, serta merumuskan rekomendasi operasional berbasis data.

## Tautan Proyek
* **Laporan Ringkas (PDF):** `ML_Alfinandra Rashyid Pratama.pdf`
* **Dashboard Streamlit (Opsional):** `[Tambahkan link live Streamlit di sini, atau hapus baris ini jika tidak digunakan]`

---

## Pertanyaan Bisnis
1. **Cuaca, Lalu Lintas, dan Jarak:** Kombinasi kondisi cuaca (`Weather_conditions`), kepadatan lalu lintas (`Road_traffic_density`), dan kategori jarak tempuh (`Distance_km`) mana yang menghasilkan durasi pengiriman paling lama?
2. ***Batching*, Lalu Lintas, dan Jam Sibuk:** Pada kondisi lalu lintas (`Road_traffic_density`) dan jam pemesanan (`Order_hour`) mana penggabungan pesanan (`multiple_deliveries`) mendorong durasi pengiriman menjadi sangat tinggi?
3. **Analisis Diagnostik Tambahan:** Apakah perbedaan durasi pada kelompok usia kurir (`<30` vs `>=30 tahun`) dan jenis kendaraan (`Type_of_vehicle`) dapat dijelaskan oleh faktor pengganggu seperti lalu lintas, jarak, atau *batching*?

---

## Struktur Repository
```text
├── [nama_file_notebook].ipynb   # Seluruh proses data wrangling, EDA, visualisasi, & insight
├── data/                        # Dataset mentah/bersih (opsional jika diikutsertakan)
├── requirements.txt             # Daftar library Python yang digunakan
└── README.md                    # Dokumentasi proyek
```

---

## Gambaran Data & Metodologi
* **Jumlah Data Akhir:** 40.344 pesanan setelah tahap pembersihan (*data wrangling*).
* **Variabel Target:** `Time_taken_min`. Berdasarkan korelasinya yang nyaris nol terhadap waktu persiapan restoran (`Prep_time_min`, `r = -0,01`) dan rata-rata yang datar di kisaran ~26 menit, kolom ini mengindikasikan **durasi pengantaran kurir** (bukan total waktu sejak pesanan dibuat).
* **Tahapan Analisis:**
  1. *Data Wrangling* (pembersihan nilai hilang/format, pembuatan fitur jarak `Distance_km`, jam pemesanan `Order_hour`, dan `Prep_time_min`).
  2. Analisis Univariat & Bivariat (distribusi, korelasi, dan hubungan tiap fitur terhadap `Time_taken_min`).
  3. Analisis Multivariat (interaksi *heatmap* rata-rata, validasi jumlah sampel `count`, tren jam pemesanan, serta uji kontrol faktor pengganggu).

---

## Temuan Utama (*Key Insights*)

1. **Kemacetan berdampak lebih besar daripada jarak tempuh.**
   * Kenaikan lalu lintas dari `Low` ke `Jam` pada jarak yang sama menambah **7,4–9,4 menit**, lebih besar dibanding lonjakan jarak dari `<=10 km` ke `>10 km` (**4,5–7,0 menit**).
   * Pesanan jarak dekat saat macet (`<=5 km + Jam`, **27,0 menit**) lebih lambat **2,8 menit** dibandingkan jarak jauh saat lancar (`>15 km + Low`, **24,2 menit**).
   * Pengaruh jarak tidak naik merata per kilometer, melainkan melompat tajam tepat setelah melewati ambang **10 km**.

2. **Efek cuaca baru melonjak tajam ketika jalanan macet (`Jam`).**
   * Saat lalu lintas `Low`, keenam kondisi cuaca relatif rapat di rentang **20,4–22,3 menit** (selisih ~1,9 menit).
   * Saat `Jam`, `Cloudy` (**36,6 menit**) dan `Fog` (**36,8 menit**) melompat paling tinggi—bahkan melampaui `Stormy`/`Sandstorms`/`Windy` (**29,9–30,2 menit**) dan terpaut **16,6 menit** dari sel tercepat `Sunny + Medium` (**20,2 menit**).

3. ***Batching* berat (2–3 pesanan) justru menumpuk saat `Jam` dan jam makan puncak.**
   * Mayoritas pesanan berada pada `0 delivery` (**12.488** / ~31,0%) dan `1 delivery` (**25.764** / ~63,9%). Kategori `2` (**1.782** / ~4,4%) dan `3` (**310** / ~0,8%) jauh lebih sedikit, namun terkonsentrasi saat `Jam` (**~58,6%** untuk 2 delivery / **1.045** pesanan; **~74,8%** untuk 3 delivery / **232** pesanan).
   * Kombinasi `3 delivery + Jam` menyentuh rata-rata **48,3 menit**, atau **29,1 menit** lebih lama dari `0 delivery + Low` (**19,2 menit**).
   * Tren per jam menunjukkan dua puncak utama di jam makan siang (**11.00–14.00**) dan makan malam (**19.00–21.00**), dengan kategori `2` dan `3` tetap berada jauh di atas rata-rata global (~26 menit) bahkan pada jam sepi.

4. **Pola usia `>=30 tahun` dan `motorcycle` belum sepenuhnya dijelaskan oleh lalu lintas & jarak.**
   * Kelompok `>=30 tahun` rata-rata **6,52 menit** lebih lambat (`29,53` vs `23,01` menit) dan tetap terpaut **5,34 menit** (`22,25` vs `16,91` menit) bahkan setelah dikunci pada kondisi sama (`Low` & `0 delivery`).
   * `motorcycle` (**27,60 menit**, median `26,0`) lebih lambat dibanding `scooter` (**24,50 menit**) dan `electric_scooter` (**24,42 menit**), meski jarak dan sebaran macetnya relatif setara. Keduanya lebih sering menerima *batching* 2–3 pesanan (`6,5%` vs `3,4%`) dan beroperasi di `Semi-Urban` (`0,6%` vs `0,1%`), sehingga dicatat sebagai pola data, bukan bukti sebab-akibat langsung.

---

## Rekomendasi Operasional

1. **Prioritas 1 — Batasi *batching* pada kondisi `Jam` dan jam puncak:** Terapkan batas maksimal **1 delivery tambahan** saat lalu lintas `Jam` serta pada jam makan siang (**11.00–14.00**) dan makan malam (**19.00–21.00**), dengan fokus pada **1.277 pesanan** `2–3 delivery` di kondisi `Jam`.
2. **Prioritas 2 — Penyesuaian Perkiraan Waktu Sampai (ETA) Dinamis:** Berikan tambahan waktu cadangan paling besar ketika `Jam` bertemu `Fog` atau `Cloudy` (tidak hanya `Stormy`), tetap perhitungkan bobot macet meski jarak pesanan dekat (`<=5 km`), dan naikkan estimasi waktu secara signifikan saat jarak melewati **10 km**.
3. **Prioritas 3 — Audit Data & Proses Lapangan:** Konfirmasi definisi pasti awal/akhir pencatatan `Time_taken_min` vs `Prep_time_min`, periksa penyebab **0 pesanan** pada jarak `>10 km` saat `High`, dan tinjau lebih lanjut pola usia `>=30 tahun` serta `motorcycle` sebelum menetapkan kebijakan terkait profil kurir.

---

## Keterbatasan Analisis
* **Ukuran sampel tidak merata pada kombinasi ekstrem:** Kategori `3 delivery` hanya memiliki **310 pesanan** (~0,8%), dengan sel sangat kecil pada `Low` (**4**), `High` (**29**), dan `Medium` (**45**), sehingga rata-ratanya kurang stabil. Pada interaksi jarak × lalu lintas, kombinasi `>10 km + High` tercatat **0 pesanan**.
* **Sifat analisis asosiatif:** Temuan menggambarkan pola historis dan bukan pembuktian sebab-akibat tunggal (misalnya `Order_hour` juga berkorelasi `r = 0,58` dengan `Distance_km`, dan uji kontrol pada `3.3.4` belum mengunci interaksi penuh antara usia, `City`, `Festival`, dan jenis kendaraan secara bersamaan).

---

## Cara Menjalankan Proyek

1. **Clone repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)[username-github]/[nama-repo].git
   cd [nama-repo]
   ```

2. **Install seluruh library yang dibutuhkan:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Buka dan jalankan notebook:**
   ```bash
   jupyter notebook [nama_file_notebook].ipynb
   ```

---

## Penulis
**Alfinandra Rashyid Pratama**  
Teknik Informatika – Universitas Sriwijaya