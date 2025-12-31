Identitas Mahasiswa
Nama: Muhammad Alvian Jaya
NPM: 23082010019
Dosen Pengampu: Amalia Anjani Arifiyanti, S.Kom., M.Kom.


ANALISIS SENTIMEN MASYARAKAT TERHADAP RENCANA KEBIJAKAN REDENOMINASI RUPIAH PADA MEDIA SOSIAL YOUTUBE MENGGUNAKAN ALGORITMA NAIVE BAYES

Deskripsi Proyek
Proyek ini mengolah 8.607 data komentar mentah dari YouTube yang kemudian disaring dan dibersihkan menjadi 1.830 data komentar. Dengan menggunakan ekstraksi fitur TF-IDF dan algoritma Multinomial Naive Bayes, sistem mampu mengklasifikasikan sentimen ke dalam kategori Positif (Optimis) dan Negatif (Khawatir) dengan tingkat akurasi yang kompetitif.

Komponen Utama:
1. Data Acquisition: Web crawling otomatis pada 7 kanal YouTube rujukan utama.
2. Text Preprocessing: Cleaning, Case Folding, Tokenisasi, Normalisasi Slang, Stopword Removal, dan Penyeimbangan Data (Undersampling).
3. Exploratory Data Analysis (EDA): Distribusi Sentimen, Visualisasi WordCloud, dan Top 10 kata dan Bigram
4. Modelling & Evaluation: Implementasi Naive Bayes dengan evaluasi Confusion Matrix dan Classification Report.


Panduan Instalasi & Persiapan Lingkungan
Guna menjamin kode dapat berjalan dengan baik (Reproducibility), disarankan menggunakan Python 3.x dan mengikuti langkah berikut:

1. Membuat Virtual Environment (venv)
Gunakan environment terpisah agar library proyek ini tidak berbenturan dengan proyek lain:
Membuat environment dengan nama 'env_redenominasi'
python -m venv env_redenominasi

2. Cara Aktivasi & Deaktivasi
Bagi pengguna Windows yang menggunakan Command Prompt (CMD), pengaktifan dilakukan dengan mengetikkan perintah env_redenominasi\Scripts\activate. Jika Anda menggunakan PowerShell pada Windows, gunakan perintah .\env_redenominasi\Scripts\Activate.ps1 agar environment dapat berjalan dengan benar.

Sementara itu, bagi pengguna sistem operasi Mac atau Linux, silakan buka Terminal dan jalankan perintah source env_redenominasi/bin/activate. Apabila Anda telah selesai bekerja dan ingin mengakhiri sesi atau keluar dari environment tersebut, Anda cukup mengetikkan perintah deactivate pada terminal yang sedang Anda gunakan.

3. Instalasi Library dengan PIPPastikan environment sudah aktif, lalu jalankan perintah berikut:Opsi A (Manual):
pip install jupyter
pip install pandas youtube-comment-downloader ipykernel
pip install matplotlib seaborn
pip install scikit-learn joblib
pip install wordcloud

Opsi B (Melalui File Requirements):
pip install -r requirements.txt


Struktur Repositori
Repositori ini disusun secara sistematis agar alur pengerjaan proyek mudah ditelusuri. Seluruh file Jupyter Notebook (.ipynb) yang berisi logika pemrograman dari tahap awal hingga akhir disimpan di dalam folder Notebooks. Untuk manajemen data, folder Dataset digunakan sebagai tempat penyimpanan seluruh file hasil crawling mentah serta file data yang telah melalui tahap preprocessing. Segala bentuk luaran visual dari analisis data, seperti grafik dan WordCloud, dikelompokkan dalam folder Output Visual (EDA). Terakhir, folder Hasil_Modeling & Evaluasi_Redenominasi menyimpan file model permanen (.pkl) serta seluruh dokumen hasil evaluasi performa model sebagai bukti akhir penelitian.


Hasil Evaluasi dan Insight
Berdasarkan pengujian sistem, model klasifikasi Naive Bayes berhasil mencapai tingkat akurasi sebesar 81.15%. Dari sisi persepsi masyarakat, ditemukan bahwa sentimen positif (Optimis) mendominasi sebesar 54.2%, sementara sentimen negatif (Khawatir) berada di angka 45.8%.
Temuan utama menunjukkan bahwa masyarakat sangat sensitif terhadap isu kenaikan harga (muncul 350 kali) serta adanya miskonsepsi psikologis yang menyamakan redenominasi dengan sanering. Di sisi lain, dukungan publik didorong oleh keinginan akan terciptanya efisiensi transaksi dan transparansi integritas nasional melalui narasi pemberantasan korupsi yang muncul sebanyak 54 kali.