# Kasus 4
## Data Pengeluaran
Bagian ini terdiri dari daftar item yang bisa di pilih untuk pengeluaran sehari hari. Setiap item memiliki tiga komponen nama, biaya dan nilai kepuasan, dengan batas maksimal uang yang bisa dipakai (50.000), serta parameter algoritma seperti jumlah populasi, jumlah generasi dan tingkat mutasi
## Init
Di sini program mulai bikin “individu” atau solusi awal secara random. Bentuknya itu kayak deretan angka 0 dan 1. Kalau 1 berarti item dipilih, kalau 0 berarti nggak dipilih. Dari situ dibuat banyak individu (sesuai jumlah populasi), jadi nanti ada banyak kemungkinan solusi yang bakal dibandingin.
## Fitness
Bagian ini buat ngecek apakah suatu solusi itu bagus atau nggak. Caranya dengan ngehitung total biaya dan total kepuasan dari item yang dipilih. Kalau biaya lebih dari budget, langsung dianggap jelek (nilainya 0). Tapi kalau masih sesuai budget, maka nilainya diambil dari total kepuasannya. Jadi makin tinggi kepuasan, makin bagus solusinya.
## Selection
Di tahap ini program milih individu yang bakal dijadiin “orang tua”. Caranya nggak asal pilih, tapi ambil beberapa secara acak lalu dipilih yang paling bagus di antara mereka. Jadi yang punya nilai bagus lebih sering kepilih, tapi tetap ada unsur random biar variatif.
## Crossover
Crossover itu proses “nyilangin” dua solusi jadi satu solusi baru. Jadi sebagian diambil dari parent pertama, sebagian lagi dari parent kedua. Titik potongnya ditentuin secara random. Tujuannya biar dapet kombinasi baru yang mungkin lebih bagus dari sebelumnya.
## Mutation
Mutasi ini kayak perubahan kecil yang terjadi secara acak. Misalnya yang tadinya 0 jadi 1, atau sebaliknya. Nggak semua berubah, cuma yang kena peluang mutasi aja. Ini penting biar solusinya nggak itu-itu aja dan bisa nemuin kemungkinan baru.
## Decode
Bagian ini buat nerjemahin hasil dari bentuk angka jadi sesuatu yang bisa dipahami. Jadi misalnya [1, 0, 1, 0, 1] bakal diubah jadi daftar item yang dipilih. Sekalian juga dihitung total biaya dan total kepuasannya, biar jelas hasil akhirnya.
## GA
Ini bagian utama dari programnya. Di sini semua proses digabung jadi satu. Mulai dari bikin populasi awal, terus diulang-ulang selama beberapa generasi. Setiap generasi, solusi terbaik dipilih, lalu dibuat solusi baru lewat seleksi, crossover, dan mutasi. Lama-lama, hasilnya makin bagus karena terus “berevolusi”.
## Hasil
Setelah semua proses selesai, program bakal ambil solusi terbaik yang ditemukan. Ditampilin item apa aja yang dipilih, total biayanya, dan total kepuasannya. Terus dicek juga apakah masih sesuai budget atau nggak.
## Visual
Di bagian ini ditampilin grafik perkembangan nilai terbaik dari setiap generasi. Jadi bisa lihat apakah hasilnya makin bagus dari waktu ke waktu atau nggak. Kalau grafiknya naik, berarti algoritmanya berhasil nemuin solusi yang lebih baik.
## Run
Memanggil Fungsi GA
