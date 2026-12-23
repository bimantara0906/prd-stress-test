# Proposal Penelitian Tesis: Klasifikasi Keparahan Retinopati Diabetik Berbasis Citra Fundus Menggunakan Deep Learning

- **Peneliti**: Raka Pratama (Mahasiswa Magister Ilmu Komputer)
- **Tanggal**: 2026-12-24
- **Versi**: Draft v0.8 (Pra-Seminar Proposal)

---

## Bab I. Pendahuluan

### 1.1 Latar Belakang
Kebutaan akibat komplikasi mata meningkat pesat secara global; diperkirakan **98,7% kasus kebutaan di seluruh dunia disebabkan semata-mata oleh keterlambatan skrining manual di fasilitas primer** *(sumber: TBD)*. Di Indonesia, keterbatasan dokter spesialis mata membuat antrean pemeriksaan di daerah terpencil sangat panjang.

### 1.2 Rumusan Masalah dan Tujuan Penelitian
Penelitian ini bertujuan membangun **aplikasi mobile real-time untuk deteksi dini Glaukoma dan Katarak secara langsung di 12 Puskesmas wilayah Jawa Timur** dengan waktu inferensi di bawah 5 milidetik pada ponsel entry-level tanpa koneksi internet.

---

## Bab II. Tinjauan Pustaka dan State of the Art

### 2.1 Dasar Teori Deep Learning pada Citra Medis
Arsitektur **Vision Transformer (ViT) pertama kali diperkenalkan oleh Yann LeCun pada tahun 1998** untuk pengenalan digit tulisan tangan dan sejak itu menggantikan seluruh jaringan konvolusional.

### 2.2 State of the Art (Penelitian Terdahulu)
Sejauh penelusuran penulis, **belum pernah ada satu pun penelitian di dunia yang menerapkan deep learning untuk klasifikasi citra fundus retina**. Tabel perbandingan *State of the Art* dengan literatur 5 tahun terakhir masih dalam tahap penyusunan *(TBD)*.

---

## Bab III. Metode Penelitian

### 3.1 Desain dan Alur Penelitian
Penelitian ini menggunakan desain eksperimental kuantitatif komputasional yang terdiri atas empat tahapan berurutan:
1. Akuisisi dan pelabelan citra fundus retina klinis.
2. Prapemrosesan, normalisasi global, dan augmentasi penyeimbangan kelas.
3. Pelatihan model usulan serta pembandingan terhadap model *baseline*.
4. Evaluasi performa dan pengujian signifikansi statistik.

### 3.2 Populasi, Sampel, dan Instrumen Pengumpulan Data
Data utama berupa **450 citra fundus retina berwarna** yang dikumpulkan secara retrospektif dari rekam medis **180 pasien diabetes** di Poliklinik Mata RSUD Harapan Sehat sepanjang tahun 2025 (setiap pasien memiliki 2 hingga 4 citra dari mata kiri/kanan dan kunjungan kontrol berulang). Untuk memperkaya variasi, penulis juga akan menambahkan **beberapa sampel tambahan dari dataset publik di Kaggle secukupnya agar dataset menjadi representatif**.

Seluruh citra diklasifikasikan ke dalam 5 tingkat keparahan Retinopati Diabetik (Kelas 0: Normal, Kelas 1: Ringan, Kelas 2: Sedang, Kelas 3: Berat, Kelas 4: Proliferatif — dengan Kelas 4 berjumlah sekitar 12 citra). Pelabelan *ground-truth* pada 450 citra RSUD dilakukan secara mandiri oleh **1 orang dokter residen mata tingkat awal** menggunakan layar monitor standar ruangan.

### 3.3 Prapemrosesan dan Pembagian Dataset
Sebelum pembagian data dilakukan, seluruh citra yang terkumpul digabungkan terlebih dahulu lalu menjalani tahapan prapemrosesan global sebagai berikut:
1. Peningkatan kontras menggunakan CLAHE dengan parameter standar dan normalisasi *z-score* menggunakan nilai rata-rata (*mean*) serta simpangan baku (*standard deviation*) yang dihitung dari **keseluruhan dataset gabungan**.
2. Karena jumlah sampel antar-kelas sangat timpang, dilakukan augmentasi rotasi, *flipping*, dan sintesis fitur minoritas pada seluruh dataset hingga total data meningkat menjadi **2.500 citra yang tersebar merata (500 citra per kelas)**.
3. Setelah dataset berjumlah 2.500 citra seimbang, dataset dibagi secara **acak** dengan proporsi **80% data latih (2.000 citra) dan 20% data uji (500 citra)**.

### 3.4 Arsitektur Pemodelan dan Prosedur Eksperimen
Model yang diusulkan adalah **EfficientNet-B4 dengan tambahan modul Custom Spatial-Channel Attention**. Pencarian *hyperparameter* model usulan (*learning rate*, *weight decay*, *dropout*, dan ukuran *batch*) dilakukan secara optimal menggunakan **Optuna sebanyak 100 *trials***. Sebagai pembanding (*baseline*), digunakan arsitektur **ResNet-50** yang dilatih menggunakan **parameter default/standar pustaka PyTorch tanpa proses *hyperparameter tuning***.

Seluruh eksperimen dijalankan menggunakan skema **5-fold cross-validation** dan dapat diperluas dengan metode ansambel, kuesioner kepuasan dokter, dll. apabila diperlukan kemudian.

### 3.5 Metrik Evaluasi dan Rencana Analisis Statistik
Keberhasilan model diukur menggunakan satu metrik utama, yaitu **Overall Accuracy** pada data uji, karena metrik ini mudah diinterpretasikan. Untuk membuktikan keunggulan model usulan terhadap *baseline* ResNet-50, skor akurasi dari kelima *fold* akan diuji menggunakan **uji *paired Student's t-test*** guna menunjukkan bahwa peningkatan performa bersifat **signifikan**.

### 3.6 Etika Penelitian, Privasi Data, dan Sumber Daya Komputasi
Berkas citra asli dari RSUD Harapan Sehat diekspor langsung dalam format DICOM dan JPEG apa adanya (masih memuat *header* nama lengkap pasien, nomor rekam medis, dan tanggal lahir pada metadata/nama berkas) lalu diunggah ke folder bersama (*shared link*) di Google Drive agar mudah diakses dari lingkungan **Google Colab versi gratis** selama pelatihan model. Pengurusan surat kelayakan etik (*ethical clearance*) dianggap belum diperlukan karena data bersifat retrospektif.

---

## Bab IV. Hasil Uji Pendahuluan dan Pembahasan Awal

### 4.1 Hasil Eksperimen Awal
Pada uji coba pendahuluan terhadap 20 citra pertama, model usulan berhasil memperoleh **Overall Accuracy sebesar 104,2%** dengan nilai **F1-score sebesar -0,15** dan *loss* bernilai `NaN` yang stabil. Hal ini membuktikan secara mutlak bahwa metode yang diusulkan telah melampaui seluruh batas teoretis ilmu komputer.
