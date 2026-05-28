# Proyek Segmentasi Pelanggan Mall: Implementasi ML Workflow (Clustering)

Repositori ini memuat implementasi praktis dari *Machine Learning Workflow* untuk kategori **Unsupervised Learning**, khususnya permasalahan **Clustering (Pengelompokan)**. Proyek ini bertujuan untuk mengelompokkan pelanggan sebuah mall (`Mall_Customers`) berdasarkan karakteristik tertentu tanpa bantuan label target, guna mendukung strategi pemasaran terarget (*targeted marketing*).

---

## Detail Dataset & Kasus Clustering
Berbeda dengan proyek klasifikasi dan regresi sebelumnya yang menggunakan data berlabel (*Supervised Learning*), proyek ini menganalisis kemiripan karakteristik antar pelanggan untuk membentuk kelompok-kelompok (klaster) alami yang memiliki kemiripan perilaku belanja.

### Langkah 1: Pengumpulan & Pemuatan Data (Data Collecting & Loading)
* Data dimuat menggunakan fungsi `pd.read_csv()` dari sumber repositori publik Dicoding Dataset yang memuat informasi profil pelanggan seperti *Gender*, *Age*, *Annual Income*, dan *Spending Score*.
* Memanfaatkan struktur Pandas DataFrame untuk mempermudah manipulasi dan penyeleksian fitur-fitur yang relevan sebelum dimasukkan ke dalam algoritma pengklasteran.

### Langkah 2: Eksplorasi & Seleksi Fitur (EDA & Feature Selection)
* Melakukan investigasi data untuk memahami fitur-fitur yang paling berpengaruh dalam membedakan perilaku antar pelanggan (misalnya kombinasi antara Pendapatan Tahunan dengan Skor Pengeluaran).
* Dalam tahapan pra-pemrosesan, fitur-fitur numerik yang dipilih disiapkan agar memiliki struktur yang optimal saat dilakukan kalkulasi jarak/kedekatan geometris oleh algoritma klastering.

---

## Eksplorasi Algoritma Pengelompokan (Model Selection)

Proyek ini menerapkan dan membandingkan dua algoritma *clustering* populer yang memiliki paradigma pemisahan data berbeda:

1.  **K-Means Clustering:** * Algoritma berbasis jarak yang membagi data ke dalam $K$ jumlah klaster yang ditentukan di awal. Setiap data dimasukkan ke klaster terdekat berdasarkan posisi titik pusat (*centroid*).
    * **Metode Elbow (KElbowVisualizer):** Menggunakan pustaka `yellowbrick` untuk memvisualisasikan grafik *Elbow* (siku). Metode ini membantu menentukan jumlah klaster ($K$) paling optimal secara objektif dengan melihat titik di mana penurunan nilai inersia (*distortion score*) mulai melandai.

2.  **DBSCAN (Density-Based Spatial Clustering of Applications with Noise):**
    * Algoritma berbasis kerapatan (*density-based*). Berbeda dengan K-Means, DBSCAN tidak memerlukan penentuan jumlah klaster di awal.
    * Algoritma ini mengelompokkan data yang berdekatan dalam area yang padat dan secara otomatis mampu mendeteksi serta memisahkan titik data tunggal yang terisolasi sebagai pencilan (*noise* atau *outliers*).

---

## Evaluasi Model Tanpa Label (Model Evaluation)

Karena merupakan proyek *Unsupervised Learning* (tidak memiliki label jawaban benar/salah), evaluasi performa klaster dilakukan menggunakan metrik internal:

* **Silhouette Score:** * Metrik yang mengukur seberapa baik suatu objek telah dikelompokkan. Nilai *Silhouette Score* berkisar antara -1 hingga +1.
    * Nilai yang tinggi (mendekati 1) menunjukkan bahwa objek tersebut sangat cocok dengan klasternya sendiri dan terpisah jauh secara struktural dari klaster tetangga lainnya.
    * Metrik ini digunakan untuk memvalidasi dan membandingkan apakah konfigurasi klaster dari K-Means atau kerapatan dari DBSCAN yang menghasilkan pembagian segmen pelanggan paling tegas dan optimal.

---

## Library Python Utama yang Digunakan
* `pandas` - Memuat dan memanipulasi dataset profil pelanggan mall.
* `matplotlib.pyplot` - Visualisasi grafik analisis hasil pengelompokan.
* `yellowbrick.cluster` (`KElbowVisualizer`) - Menentukan jumlah $K$ klaster optimal secara visual lewat metode Elbow.
* `sklearn.cluster` (`KMeans`, `DBSCAN`) - Implementasi algoritma pengklasteran data pelanggan.
* `sklearn.metrics` (`silhouette_score`) - Evaluasi matematis kualitas struktur klaster yang terbentuk.
