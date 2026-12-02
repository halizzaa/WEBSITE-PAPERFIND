<div align="center">

# 📚 PAPERFIND
# UAS – Temu Kembali Informasi

</div>
Disusun Oleh:

| No. | Name | NIM |
|---|---|---|
| 1 | Salsabila Fitri Ramadhani | 2310511002 |
| 2 | Najwa Khaylawati | 2310511008 |
| 3 | Nurhaliza | 2310511028 |

# PAPERFIND – Academic Research Discovery

PAPERFIND merupakan sistem pencarian artikel ilmiah yang dikembangkan untuk membantu pengguna menemukan referensi akademik berdasarkan kata kunci. Sistem ini menerapkan **Boolean Retrieval** dan **Vector Space Model (VSM) menggunakan TF-IDF dan Cosine Similarity**. PAPERFIND dikembangkan menggunakan Python di Google Colab dan menyediakan antarmuka pencarian berbasis Gradio.

## Daftar Isi

- [Fitur](#fitur)
- [Teknologi](#teknologi)
- [Dataset](#dataset)
- [Struktur Project](#struktur-project)
- [Persiapan dan Instalasi](#persiapan-dan-instalasi)
- [Cara Menjalankan](#cara-menjalankan)
- [Cara Menggunakan Website](#cara-menggunakan-website)
- [Output](#output)
- [Evaluasi](#evaluasi)

## Fitur

- Mengumpulkan artikel ilmiah melalui OpenAlex API.
- Melakukan preprocessing teks: case folding, normalisasi, tokenization, stopword removal, dan stemming.
- Melakukan pencarian Boolean menggunakan operator `AND`, `OR`, dan `NOT`.
- Melakukan pencarian menggunakan TF-IDF dan Cosine Similarity.
- Mengurutkan hasil pencarian berdasarkan relevansi atau tahun terbaru.
- Menyaring artikel berdasarkan kategori dan rentang tahun publikasi.
- Menampilkan 5 atau 10 hasil pencarian teratas.
- Menampilkan informasi artikel, seperti judul, penulis, tahun, kategori, abstrak, dan tautan artikel. Nilai similarity ditampilkan untuk pencarian TF-IDF.

## Teknologi

| Teknologi / Library | Kegunaan |
|---|---|
| Python | Bahasa pemrograman |
| Google Colab | Lingkungan untuk menjalankan notebook |
| OpenAlex API | Sumber data artikel ilmiah |
| Requests | Mengakses API |
| Pandas | Pengolahan dataset |
| NumPy | Perhitungan numerik dan matriks |
| Sastrawi | Stopword removal dan stemming bahasa Indonesia |
| tqdm | Menampilkan progres preprocessing |
| Gradio | Membuat antarmuka website |
| ReportLab dan Pillow | Library pendukung yang dipasang pada bagian website notebook |

## Dataset

Dataset dikumpulkan dari **OpenAlex API** (`https://api.openalex.org/works`) menggunakan kriteria berikut:

- Bahasa: Indonesia (`language:id`).
- Jenis publikasi: artikel (`type:article`).
- Memiliki abstrak (`has_abstract:true`).
- Rentang tanggal publikasi: 1 Januari 2021 sampai 31 Desember 2026.
- Target pengumpulan: 200 artikel, dengan target 50 artikel per kategori.

Dataset dibagi ke dalam empat kategori:

1. Pendidikan Kesehatan
2. Pendidikan Bisnis
3. Pendidikan Teknologi Informasi
4. Pendidikan Akuntansi

Pengambilan data menggunakan beberapa kata pencarian pada setiap kategori. **Jumlah 200 merupakan target pengumpulan**; jumlah aktual dapat berbeda bergantung pada hasil yang tersedia dari OpenAlex dan artikel valid yang berhasil diperoleh.

Informasi artikel yang disimpan antara lain `doc_id`, kategori, judul, abstrak, tahun publikasi, penulis, DOI, URL OpenAlex, dan teks gabungan judul serta abstrak.

## Struktur Project

Simpan file project dalam satu repository GitHub dengan struktur berikut:

```text
PAPERFIND/
├── README.md
├── Copy_of_UAS_TEMU.ipynb
└── logo_upnvj.png
```

- `README.md`: petunjuk instalasi dan penggunaan project.
- `Copy_of_UAS_TEMU.ipynb`: notebook utama yang berisi pengumpulan dataset, preprocessing, retrieval, evaluasi, dan pembuatan website.
- `logo_upnvj.png`: file logo yang diunggah saat menjalankan bagian website. Gunakan file logo yang sesuai dan pastikan nama file mudah dikenali.

Jika nama notebook atau file logo berbeda, sesuaikan nama file pada repository dan langkah penggunaan di bawah.

## Persiapan dan Instalasi

PAPERFIND dikembangkan untuk dijalankan melalui **Google Colab**. Oleh karena itu, pengguna tidak perlu memasang Python secara lokal.

1. Pastikan memiliki akun Google dan koneksi internet.
2. Buka repository GitHub PAPERFIND.
3. Buka file notebook `Copy_of_UAS_TEMU.ipynb`.
4. Pilih **Open in Colab** jika tersedia. Jika tidak, buka [Google Colab](https://colab.research.google.com/), pilih **File → Open notebook → GitHub**, lalu masukkan URL repository dan pilih notebook PAPERFIND.
5. Setelah notebook terbuka, jalankan cell instalasi library.

Library utama yang digunakan pada notebook:

```python
!pip install requests pandas numpy Sastrawi nltk tqdm
```

Pada bagian pembuatan website, notebook juga memasang library pendukung:

```python
!pip install "reportlab==4.4.9" "pillow==12.3.0" -q
```

Gradio digunakan pada bagian website. Jika belum tersedia pada runtime Colab, pasang dengan:

```python
!pip install gradio
```

## Cara Menjalankan

Jalankan cell notebook **secara berurutan dari awal hingga akhir**, karena beberapa bagian menggunakan variabel dan hasil dari cell sebelumnya.

Urutan proses di dalam notebook:

1. Instalasi dan import library.
2. Pengujian koneksi ke OpenAlex API.
3. Penentuan kategori dan kata pencarian, kemudian pengumpulan artikel.
4. Pemeriksaan jumlah dan kualitas dataset serta penyimpanan dataset asli.
5. Persiapan dan pelaksanaan preprocessing seluruh artikel.
6. Implementasi dan pengujian Boolean Retrieval.
7. Pembentukan matriks TF, perhitungan DF dan IDF, pembobotan TF-IDF, serta Cosine Similarity.
8. Pengujian pencarian, filter, dan pemeringkatan hasil.
9. Persiapan penilaian relevansi dan evaluasi metode.
10. Penyimpanan file hasil dan pembuatan arsip ZIP.
11. Pembuatan website PAPERFIND menggunakan Gradio.

### Menjalankan bagian website

1. Pastikan cell pengumpulan dataset dan pemrosesan sebelumnya sudah dijalankan sehingga variabel dan data yang diperlukan tersedia.
2. Jalankan cell instalasi library pendukung website.
3. Jalankan cell unggah logo. Pilih file logo UPN Veteran Jakarta dari komputer.
4. Jalankan cell terakhir yang berisi antarmuka Gradio.
5. Setelah proses berhasil, buka tautan aplikasi yang diberikan oleh Gradio.

**Catatan:** Website dijalankan dari sesi Google Colab menggunakan `share=True`. Tautan Gradio yang dihasilkan merupakan tautan berbagi untuk sesi tersebut dan bukan alamat deployment permanen. Jika runtime Colab berhenti, aplikasi perlu dijalankan kembali.

## Cara Menggunakan Website

1. Buka tautan Gradio PAPERFIND yang muncul setelah notebook dijalankan.
2. Masukkan kata kunci pada kolom **Kata Kunci Pencarian**.
3. Pilih metode pencarian: **TF-IDF** atau **Boolean**.
4. Pilih kategori artikel atau **Semua**.
5. Tentukan **Tahun Awal** dan **Tahun Akhir**, atau pilih **Semua**.
6. Pilih urutan hasil: **Paling Relevan** atau **Terbaru**.
7. Pilih jumlah hasil yang ingin ditampilkan: **5** atau **10**.
8. Klik **Cari Artikel** untuk menampilkan hasil.
9. Klik **Reset** untuk mengembalikan pilihan pencarian ke pengaturan awal.

Untuk pencarian Boolean, gunakan operator `AND`, `OR`, dan `NOT` pada query. Contoh:

```text
kesehatan AND masyarakat
akuntansi OR keuangan
teknologi NOT jaringan
(kesehatan OR medis) AND masyarakat
```

Pada metode TF-IDF, hasil pencarian diurutkan berdasarkan nilai Cosine Similarity. Pada metode Boolean, dokumen dipilih berdasarkan ekspresi logika yang dimasukkan. Nilai similarity ditampilkan pada hasil TF-IDF.

## Output

Notebook menyimpan hasil pengolahan pada direktori `/content/academic_paper_retrieval/` di lingkungan Google Colab. File yang dihasilkan meliputi:

| Nama file | Keterangan |
|---|---|
| `papers.csv` | Dataset artikel ilmiah yang dikumpulkan |
| `preprocessed_papers.csv` | Teks dan hasil setiap tahap preprocessing |
| `test_queries.csv` | Daftar query pengujian |
| `tfidf_matrix.csv` | Matriks bobot TF-IDF dokumen |
| `tf_matrix.csv` | Matriks Term Frequency |
| `idf_values.csv` | Nilai term, document frequency, dan IDF |
| `relevance_judgments.csv` | Data penilaian relevansi query dan dokumen |
| `evaluation_results.csv` | Hasil evaluasi, jika proses evaluasi berhasil dijalankan |

Notebook menyediakan proses untuk mengompres direktori output menjadi file ZIP dan mengunduhnya melalui Google Colab. File output tersebut dibuat saat notebook dijalankan; file-file ini tidak harus tersedia di repository sejak awal.

## Evaluasi

Evaluasi membandingkan metode Boolean Retrieval dan TF-IDF menggunakan metrik:

- **Precision@5 (P@5):** proporsi dokumen relevan pada lima hasil teratas.
- **Precision@10 (P@10):** proporsi dokumen relevan pada sepuluh hasil teratas.
- **Recall@10 (R@10):** proporsi dokumen relevan yang ditemukan pada sepuluh hasil teratas dibandingkan seluruh dokumen relevan untuk query tersebut.

Notebook menyediakan proses pembentukan label relevansi otomatis berdasarkan kecocokan seluruh token query hasil preprocessing dengan token dokumen. Dengan demikian, hasil evaluasi perlu dipahami berdasarkan aturan pelabelan otomatis tersebut dan bukan dianggap sebagai penilaian relevansi manual oleh ahli.

---

**PAPERFIND – Academic Research Discovery**  
Program Studi Informatika  
Universitas Pembangunan Nasional "Veteran" Jakarta
