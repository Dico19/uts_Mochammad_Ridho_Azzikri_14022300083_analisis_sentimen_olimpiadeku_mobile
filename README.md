# Analisis Sentimen Ulasan Aplikasi OlimpiadeKu Mobile

## Identitas Mahasiswa

| Keterangan | Data |
|---|---|
| Nama | Mochammad Ridho Azzikri |
| NIM | 14022300083 |
| Kelas | 6B |
| Program Studi | Bisnis Digital |
| Fakultas | Fakultas Ilmu Komputer |

---

## Deskripsi Tugas

Tugas ini membahas analisis sentimen terhadap ulasan pengguna aplikasi **OlimpiadeKu Mobile** yang tersedia di Google Play Store. Analisis dilakukan untuk mengetahui kecenderungan opini pengguna berdasarkan komentar atau ulasan yang diberikan pada aplikasi tersebut.

Data ulasan diambil menggunakan library `google-play-scraper`, kemudian dianalisis menggunakan model **Indonesian RoBERTa dari Wilson Wongso**. Hasil analisis dikelompokkan ke dalam kategori sentimen **positif**, **negatif**, dan **netral**.

---

## Aplikasi yang Dianalisis

| Keterangan | Data |
|---|---|
| Nama Aplikasi | OlimpiadeKu Mobile |
| Developer | CV. SEMUANYA BISA BERKOMPETISI |
| Platform | Google Play Store |
| ID Aplikasi | `com.olimpiadeku.mobile` |
| Jumlah Data Ulasan | 100 ulasan terbaru |
| Bahasa Ulasan | Bahasa Indonesia |
| Negara | Indonesia |

---

## Tujuan Analisis

Tujuan dari tugas analisis sentimen ini adalah:

1. Mengambil data ulasan pengguna aplikasi OlimpiadeKu Mobile dari Google Play Store.
2. Menyimpan data ulasan ke dalam file CSV.
3. Melakukan analisis sentimen terhadap isi komentar pengguna.
4. Mengelompokkan hasil sentimen menjadi kategori positif, negatif, dan netral.
5. Menampilkan hasil analisis dalam bentuk tabel, persentase, dan grafik.
6. Menarik kesimpulan berdasarkan hasil analisis sentimen.

---

## Tools dan Library yang Digunakan

| Tools / Library | Fungsi |
|---|---|
| Google Colab | Menjalankan kode Python secara online |
| Python | Bahasa pemrograman utama |
| google-play-scraper | Mengambil ulasan aplikasi dari Google Play Store |
| pandas | Membaca dan mengolah data CSV |
| transformers | Menjalankan model analisis sentimen |
| torch | Mendukung proses machine learning |
| matplotlib | Membuat grafik hasil analisis |
| GitHub | Menyimpan dan mengumpulkan hasil tugas |

---

## Dataset Ulasan

Dataset yang digunakan berasal dari 100 ulasan terbaru aplikasi **OlimpiadeKu Mobile** di Google Play Store. Data ulasan disimpan ke dalam file:

```text
ulasan_olimpiadeku_mobile.csv
```

Kolom data yang digunakan antara lain:

| Kolom | Keterangan |
|---|---|
| userName | Nama pengguna yang memberikan ulasan |
| score | Rating atau nilai bintang dari pengguna |
| at | Waktu ulasan diberikan |
| content | Isi komentar atau ulasan pengguna |

---

## Model Analisis Sentimen

Model yang digunakan dalam analisis ini adalah:

```text
w11wo/indonesian-roberta-base-prdect-id
```

Model tersebut digunakan untuk menganalisis teks ulasan berbahasa Indonesia. Hasil dari model berupa label emosi atau sentimen seperti `Happy`, `Anger`, `Fear`, dan label lainnya. Setelah itu, label tersebut dikelompokkan menjadi kategori sentimen umum.

Pengelompokan kategori sentimen yang digunakan adalah:

| Label Model | Kategori Sentimen |
|---|---|
| Happy, Love | Positif |
| Anger, Fear, Sadness, Disgust | Negatif |
| Label lainnya | Netral |

---

## Alur Pengerjaan

Tahapan pengerjaan tugas ini adalah sebagai berikut:

1. Membuka Google Colab.
2. Menginstall library `google-play-scraper`.
3. Mengambil 100 ulasan terbaru dari aplikasi **OlimpiadeKu Mobile**.
4. Menyimpan data ulasan ke file `ulasan_olimpiadeku_mobile.csv`.
5. Membaca file CSV menggunakan library `pandas`.
6. Menginstall library `transformers`, `pandas`, dan `torch`.
7. Melakukan analisis sentimen menggunakan model Indonesian RoBERTa dari Wilson Wongso.
8. Mengubah label emosi menjadi kategori sentimen umum.
9. Menampilkan grafik distribusi sentimen.
10. Menghitung persentase hasil sentimen.
11. Menyimpan hasil analisis ke file `hasil_analisis_sentimen_olimpiadeku_mobile.csv`.
12. Membuat kesimpulan berdasarkan hasil analisis.
13. Mengupload file notebook dan dataset ke GitHub.

---

## Hasil Analisis Sentimen

Berdasarkan hasil analisis terhadap 100 ulasan terbaru aplikasi **OlimpiadeKu Mobile**, diperoleh hasil sebagai berikut:

| Kategori Sentimen | Jumlah Ulasan | Persentase |
|---|---:|---:|
| Positif | 52 | 52% |
| Negatif | 48 | 48% |
| Netral | 0 | 0% |
| **Total** | **100** | **100%** |

Hasil tersebut menunjukkan bahwa ulasan pengguna terhadap aplikasi **OlimpiadeKu Mobile** cenderung sedikit lebih banyak bersentimen positif dibandingkan negatif. Namun, selisih antara sentimen positif dan negatif tidak terlalu besar.

---

## Interpretasi Hasil

Berdasarkan hasil analisis, sebanyak **52% ulasan termasuk kategori positif**. Hal ini menunjukkan bahwa sebagian pengguna memberikan tanggapan baik terhadap aplikasi **OlimpiadeKu Mobile**. Ulasan positif dapat menunjukkan bahwa pengguna merasa aplikasi ini bermanfaat, membantu dalam mengikuti event atau kompetisi, serta mendukung proses belajar dan berkompetisi secara digital.

Sementara itu, sebanyak **48% ulasan termasuk kategori negatif**. Jumlah ini menunjukkan bahwa masih cukup banyak pengguna yang mengalami kendala atau merasa kurang puas terhadap aplikasi. Keluhan tersebut dapat berkaitan dengan bug, performa aplikasi, proses login, akses event, fitur pembayaran, tampilan, atau pengalaman penggunaan yang belum sesuai harapan.

Dengan demikian, hasil analisis ini dapat menjadi gambaran umum mengenai respon pengguna terhadap aplikasi dan dapat digunakan sebagai bahan evaluasi bagi pengembang untuk meningkatkan kualitas aplikasi.

---

## Kesimpulan

Berdasarkan hasil analisis sentimen terhadap 100 ulasan terbaru aplikasi **OlimpiadeKu Mobile** di Google Play Store, diperoleh hasil bahwa sebanyak **52% ulasan termasuk ke dalam kategori sentimen positif** dan **48% ulasan termasuk ke dalam kategori sentimen negatif**.

Hasil tersebut menunjukkan bahwa tanggapan pengguna terhadap aplikasi **OlimpiadeKu Mobile** cenderung positif, meskipun perbedaannya tidak terlalu jauh dengan ulasan negatif. Hal ini menandakan bahwa aplikasi ini sudah memberikan manfaat bagi sebagian pengguna, terutama dalam mendukung kegiatan kompetisi dan pembelajaran secara digital.

Meskipun demikian, masih terdapat ulasan negatif sebesar 48% yang menunjukkan bahwa aplikasi masih memiliki beberapa kekurangan atau kendala yang dirasakan oleh pengguna. Oleh karena itu, pengembang perlu memperhatikan masukan dari pengguna, seperti memperbaiki bug, meningkatkan kestabilan aplikasi, mempermudah penggunaan fitur, memperbaiki proses akses event, dan meningkatkan kenyamanan penggunaan aplikasi.

Analisis sentimen ini dilakukan menggunakan model Indonesian RoBERTa dari Wilson Wongso. Dengan adanya analisis ini, komentar pengguna yang awalnya berbentuk teks dapat diolah menjadi informasi yang lebih mudah dipahami, sehingga dapat membantu mengetahui tingkat kepuasan pengguna terhadap aplikasi.

---

## Struktur File Repository

Repository ini berisi file-file berikut:

```text
UTS_ANALISIS_SENTIMEN_OLIMPIADEKU_MOBILE/
│
├── README.md
├── uts_Mochammad_Ridho_Azzikri_14022300083_analisis_sentimen_olimpiadeku_mobile.ipynb
├── ulasan_olimpiadeku_mobile.csv
└── hasil_analisis_sentimen_olimpiadeku_mobile.csv
```

Keterangan file:

| Nama File | Keterangan |
|---|---|
| `README.md` | Penjelasan lengkap mengenai tugas dan hasil analisis |
| `.ipynb` | File notebook Google Colab yang berisi kode analisis |
| `ulasan_olimpiadeku_mobile.csv` | Data mentah ulasan dari Google Play Store |
| `hasil_analisis_sentimen_olimpiadeku_mobile.csv` | Data ulasan yang sudah ditambahkan hasil sentimen |

---

## Cara Menjalankan Notebook

Untuk menjalankan notebook ini:

1. Buka file `.ipynb` menggunakan Google Colab.
2. Jalankan cell kode dari atas ke bawah.
3. Pastikan library yang dibutuhkan sudah terinstall.
4. Jalankan proses pengambilan ulasan dari Google Play Store.
5. Jalankan proses analisis sentimen menggunakan model Wilson Wongso.
6. Lihat hasil tabel, grafik, persentase, dan kesimpulan.

---

## Penutup

Tugas ini menunjukkan bahwa ulasan pengguna dari Google Play Store dapat dianalisis menggunakan metode analisis sentimen. Dengan bantuan model machine learning, komentar pengguna dapat dikelompokkan menjadi sentimen positif dan negatif. Hasil analisis ini dapat membantu mengetahui gambaran umum kepuasan pengguna terhadap aplikasi **OlimpiadeKu Mobile**.

---

**Dibuat oleh:**  
**Mochammad Ridho Azzikri**  
**NIM: 14022300083**
