# Model radar-2

Dokumen ini menjelaskan cara kerja penilaian di balik radar ini, memakai bahasa yang berdiri sendiri dari kode dan papan hasilnya.

## Nilai tersirat

Setiap protokol yang belum punya token mendapat satu angka nilai tersirat, dihitung dari ukuran dan kesehatannya hari ini:

    nilai tersirat = TVL^0.8 × 0.35 × pertumbuhan × kematangan × keluasan

Pangkat 0.8 pada TVL membuat protokol raksasa tidak menelan semuanya: menggandakan TVL menaikkan skor kurang dari dua kali lipat, sehingga protokol menengah yang sehat tetap terlihat.

## Arti tiap faktor

- **Pertumbuhan** mengukur seberapa cepat TVL bergerak belakangan ini; kenaikan curam menaikkan faktor, penurunan menurunkannya.
- **Kematangan** menilai umur dan kestabilan protokol; yang sudah lama berjalan dan bertahan berbobot lebih tinggi daripada yang baru muncul kemarin.
- **Keluasan** menilai sebaran aktivitas — berapa banyak rantai, pasar, atau jalur pemakaian yang menopangnya, bukan satu sumber tunggal.
- Tiap faktor dijepit pada rentang wajar (clamp) supaya satu angka ekstrem tidak bisa membajak seluruh skor, dan nilai akhir selalu bisa dibandingkan antar protokol.

## Rencana farm 7 langkah

Radar menyusun rencana tujuh langkah untuk tiap protokol: baca dulu kategori, rantai, TVL, dan umurnya, lalu terjemahkan menjadi aksi, modal, masa tahan, serta perkiraan biaya dan waktu, dan tutup dengan ringkasan yang bisa dieksekusi langsung.

## Cara membaca papan

Papan berisi 178 baris: 40 baris pertama adalah daftar pantau protokol paling menarik menurut skornya, dan 138 baris sisanya adalah protokol pra-token yang sudah lolos saringan kebersihan — tanpa duplikat, tanpa data rusak, tanpa entri yang tidak bisa dinilai. Urutkan menurut skor untuk melihat yang teratas, atau saring menurut kategori dan rantai untuk mempersempit ke ceruk yang kamu kenal.

## Determinisme

Program ini deterministik: masukan yang sama, dijalankan dua kali, menghasilkan keluaran yang sama persis hingga ke byte terakhir, tanpa angka acak, jam dinding, atau panggilan jaringan saat penilaian berjalan.

## Batasan model

Model ini menilai kelayakan dan kesiapan sebuah protokol hari ini, bukan meramal: ia tidak menjanjikan bahwa sebuah token akan diluncurkan, kapan diluncurkannya, atau berapa harganya nanti. Gunakan skornya sebagai titik awal riset, bukan sebagai keputusan.
