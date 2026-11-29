# analisis_sentimen_gojek
# Analisis Sentimen Ulasan Aplikasi Gojek (Deep Learning - NLP)

Proyek ini bertujuan untuk mengklasifikasikan sentimen ulasan pengguna aplikasi Gojek menjadi kategori **Positif** dan **Negatif** menggunakan pendekatan *Natural Language Processing* (NLP) dan *Deep Learning*.

## Ringkasan Metodologi & Hasil
- **Dataset & Balancing:** Mengolah 19.000 data ulasan (9.500 ulasan positif dari rating 4–5 dan 9.500 ulasan negatif dari rating 1–2) untuk mencegah bias model.
- **Text Preprocessing:** Pembersihan teks menggunakan *Regex* serta normalisasi ratusan kata tidak baku (*slang dictionary*) bahasa Indonesia.
- **Pemodelan:** Melakukan komparasi 3 arsitektur jaringan saraf tiruan (**GRU** dan **Bidirectional GRU**) dengan penerapan *Early Stopping*.
- **Performa:** Mencapai akurasi evaluasi terbaik sebesar **85,74%**.

## Teknologi yang Digunakan
- Python, TensorFlow / Keras, Pandas, NumPy, Scikit-Learn
