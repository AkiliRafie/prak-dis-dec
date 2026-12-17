# Laporan Praktikum Sistem Terdistribusi dan Terdesentralisasi

---

| Nama | NIM |
| --- | --- |
| Akili Rafie Hendarto | 255410007 |

---
## Minggu 11 - Sistem Terdesentralisasi, Blockchain dan Web 3.0

---

## Tujuan Praktikum
Tujuan praktikum adalah memahami konsep sistem terdesentralisasi, blockchain, dan Web 3.0 beserta keterkaitan ketiganya. Mempelajari cara kerja blockchain dengan memahami fungsi hash SHA-256 dan membangun blockchain sederhana (UtdiBlockchain) menggunakan Python, sehingga terlihat bagaimana blok saling terhubung melalui hash. Serta mengenal ekosistem Ethereum dengan membuat wallet MetaMask, menggunakan jaringan uji Sepolia, dan meminta token testnet melalui faucet.

## Dasar Teori
Dasar teori praktikum ini adalah blockchain adalah salah satu teknologi untuk mewujudkannya, di samping teknologi lain seperti jaringan P2P dan Holochain. Blockchain tersusun dari blok-blok data yang dikunci dengan hash. Hash adalah keluaran dari fungsi kriptografi seperti SHA-256, yang menghasilkan string berukuran tetap, bersifat deterministik dan satu arah, serta berubah total bila inputnya berubah sedikit saja (efek longsor). Setiap blok menyimpan hash blok sebelumnya sehingga perubahan data pada satu blok akan memutus keterkaitan dengan blok sesudahnya. Blockchain dibedakan menjadi tipe public, private, dan consortium. Ethereum adalah public blockchain yang memungkinkan penggunanya memiliki account melalui wallet seperti MetaMask, dan menyediakan testnet Sepolia untuk uji coba tanpa nilai uang nyata. Sementara itu, Web 3.0 adalah visi generasi ketiga internet yang berfokus pada desentralisasi, transparansi, dan kontrol pengguna atas data pribadinya, berbeda dengan Web 2.0 yang didominasi perusahaan teknologi besar.

## Pembahasan Praktikum

## 1. Cara kerja blockchain
### Persiapan
<img src="images/1.png">
Pembahasan: Lingkungan praktikum disiapkan dengan membuat direktori kerja, memeriksa versi Python, dan memasang Python beserta dukungan virtual environment. Perintah ini memastikan Python dan alat yang diperlukan tersedia sebelum membuat program blockchain.


<br><br>

### hash_demo.py
<img src="images/2.png">
Pembahasan: Program `hash_demo.py` menggunakan modul `hashlib` untuk menghitung SHA-256 dari dua teks. Hasilnya menunjukkan bahwa setiap teks menghasilkan hash sepanjang 64 karakter heksadesimal.

<br><br>

<img src="images/3.png">
Pembahasan: Percobaan ini membandingkan hash dari teks yang sama dengan teks yang diubah sedikit, misalnya dengan mengganti huruf besar-kecil atau menambahkan spasi. Teks identik menghasilkan hash yang sama, sedangkan perubahan kecil menghasilkan hash yang berbeda.


<br><br>

### CoreBlockchain.py
<img src="images/4.png">
Pembahasan: Kode `CoreBlockchain` mendefinisikan atribut blok berupa indeks, waktu pembuatan, data, hash blok sebelumnya, dan nonce. Metode `count_hash` menggabungkan atribut tersebut lalu menghitung hash SHA-256.
<br><br><br>

<img src="images/5.png">
Pembahasan: Kode `UtdiBlockchain` membuat blok genesis sebagai blok pertama dengan hash sebelumnya bernilai `"0"`. Metode `add_block` membuat blok baru dan menghubungkannya ke blok terakhir melalui hash blok sebelumnya.

<br><br><br>

<img src="images/6.png">
Pembahasan: Skrip demonstrasi menambahkan dua data transaksi ke blockchain, lalu menelusuri rantai untuk menampilkan informasi setiap blok. Data transaksi ini menjadi contoh isi yang disimpan pada blok.


<br><br>

<img src="images/7.png">
Pembahasan: Keluaran program menampilkan blok genesis dan dua blok transaksi beserta hash masing-masing. Nilai hash sebelumnya pada setiap blok transaksi cocok dengan hash blok yang mendahuluinya, sehingga hubungan antarblok terlihat.


<br><br>

<img src="images/8.png">
Pembahasan: Fungsi validasi memeriksa kecocokan hash setiap blok dengan datanya serta kecocokan tautan ke blok sebelumnya. Blockchain awal dinyatakan valid, tetapi setelah data blok diubah, validasi mendeteksi hash yang tidak cocok.


---

## 2. Pengenalan Blockchain dan Ethereum
### Halaman MetaMask
<img src="images/m1.png">
Pembahasan: Halaman MetaMask memperkenalkan wallet kripto dan menyediakan tombol untuk memulai penggunaannya. Ini menjadi titik awal untuk menyiapkan wallet yang akan digunakan pada praktikum.

<br><br>

### Membuka MetaMask
<img src="images/m2.png">
Pembahasan: MetaMask menampilkan konfirmasi sebelum pengguna dialihkan ke halaman wallet. Pengguna perlu melanjutkan proses tersebut untuk mengakses MetaMask.

<br><br>

### Membuka kunci wallet
<img src="images/m3.png">
Pembahasan: Layar MetaMask meminta kata sandi untuk membuka wallet yang sudah dibuat. Setelah wallet terbuka, pengguna dapat mengakses akun dan fitur-fitur di dalamnya.

<br><br>

### Beranda wallet
<img src="images/m4.png">
Pembahasan: Beranda MetaMask menampilkan akun yang aktif, saldo, serta tindakan seperti beli, swap, kirim, dan terima. Pada tangkapan layar, saldo akun masih nol.

<br><br>

### Memilih jaringan Sepolia
<img src="images/m5.png">
Pembahasan: Daftar jaringan MetaMask menampilkan beberapa testnet, termasuk Sepolia yang sedang dipilih. Jaringan ini digunakan untuk melakukan percobaan tanpa memakai aset pada jaringan utama.

<br><br>

### Memilih faucet Ethereum Sepolia
<img src="images/m6.png">
Pembahasan: Halaman Chainlink Faucets menampilkan pilihan faucet untuk berbagai testnet dan aset. Opsi Ethereum Sepolia menyediakan token ETH testnet untuk pengujian.

<br><br>

### Memilih faucet LINK
<img src="images/m7.png">
Pembahasan: Pencarian faucet untuk Ethereum menampilkan pilihan token ETH dan LINK pada Sepolia. Opsi 25 LINK pada Ethereum Sepolia terlihat dipilih sebelum melanjutkan.

<br><br>

### Mengisi alamat wallet
<img src="images/m8.png">
Pembahasan: Formulir faucet meminta alamat wallet tujuan untuk pengiriman token testnet LINK di Ethereum Sepolia. Pengguna juga perlu melewati verifikasi manusia sebelum permintaan dapat diproses.

<br><br>

### Menghubungkan wallet
<img src="images/m9.png">
Pembahasan: Situs faucet meminta koneksi ke wallet dan menampilkan MetaMask sebagai salah satu pilihan. Jendela MetaMask memperlihatkan izin yang diminta situs sebelum pengguna menyetujui koneksi.

<br><br>

### Memeriksa permintaan token
<img src="images/m10.png">
Pembahasan: Sebelum pengiriman, faucet menampilkan alamat wallet dan jaringan tujuan untuk diperiksa. Tombol “Get tokens” digunakan untuk meneruskan permintaan token testnet.

<br><br>

### Menandatangani permintaan
<img src="images/m11.png">
Pembahasan: MetaMask meminta tanda tangan pada jaringan Sepolia untuk membuktikan kepemilikan wallet yang meminta dana. Layar ini menampilkan pesan verifikasi dari Chainlink Faucets sebelum pengguna mengonfirmasi.

<br><br>

### Status permintaan faucet
<img src="images/m12.png">
Pembahasan: Faucet menampilkan status “Success” dan hash transaksi setelah permintaan diproses. Pengguna dapat memeriksa hash tersebut untuk melihat detail transaksi dan memastikan token tiba di wallet.

<br><br>

---
## Tugas 3

### 1. Penjelasan Istilah

#### a. DApps (Decentralized Applications)

DApps adalah aplikasi yang logika backend-nya berjalan di jaringan blockchain melalui smart contract, bukan di server milik satu pihak. Frontend-nya biasanya berupa aplikasi web yang terhubung ke wallet seperti MetaMask. Kodenya umumnya terbuka, data dan transaksinya transparan, dan tidak ada satu pihak yang dapat mematikan atau mengubahnya secara sepihak.

#### b. NFT (Non-Fungible Token)

NFT adalah token unik di blockchain yang mewakili kepemilikan aset tertentu, misalnya karya seni, koleksi, tiket, atau sertifikat. Berbeda dengan ETH yang bersifat fungible (satu ETH bernilai sama dengan ETH lainnya), setiap NFT memiliki ID unik dan tidak dapat saling ditukar secara setara. Di Ethereum, standar yang digunakan adalah ERC-721 dan ERC-1155.

#### c. DEX (Decentralized Exchange)

DEX adalah bursa aset kripto tanpa perantara pusat. Pengguna menukar token langsung dari wallet melalui smart contract, umumnya dengan model Automated Market Maker (AMM) dan liquidity pool, bukan buku order milik perusahaan. Contohnya Uniswap dan SushiSwap. Pengguna tetap memegang kunci privatnya sendiri (non-custodial).

#### d. Tokenization

Tokenization adalah proses merepresentasikan hak atas suatu aset (properti, saham, obligasi, karya, poin loyalitas, dan lain-lain) sebagai token digital di blockchain. Manfaatnya antara lain kepemilikan dapat dipecah menjadi bagian kecil (fractional), lebih mudah dipindahtangankan, dan transparan. Aspek hukum dan regulasi terkait aset tetap berlaku.

#### e. Stablecoins

Stablecoin adalah aset kripto yang nilainya dipatok ke aset yang stabil, umumnya mata uang fiat seperti USD, agar tidak terlalu fluktuatif. Jenisnya antara lain fiat-collateralized (USDT, USDC), crypto-collateralized (DAI), dan algoritmik. Stablecoin digunakan sebagai alat tukar, penyimpan nilai jangka pendek, dan sumber likuiditas pada DeFi dan DEX.

### 2. Peranti Pengembangan DApps di Ethereum

Berikut peranti pengembangan yang dipilih beserta alasannya:

| No | Peranti | Fungsi | Alasan Pemilihan |
|----|---------|--------|------------------|
| 1 | Solidity | Bahasa pemrograman smart contract | Bahasa utama untuk Ethereum Virtual Machine (EVM), dokumentasinya paling lengkap, komunitasnya terbesar, dan didukung hampir semua tool dan library. |
| 2 | Remix IDE | IDE berbasis browser untuk belajar dan prototipe | Tidak perlu instalasi, dapat langsung compile, deploy, dan debug ke Sepolia melalui MetaMask. Cocok untuk memulai. |
| 3 | MetaMask + jaringan Sepolia | Wallet dan jaringan uji | MetaMask menandatangani transaksi dan memungkinkan pengujian alur pengguna sungguhan. Sepolia dipakai agar uji coba tidak memakai uang asli (token dari faucet). |


---

## Kesimpulan
Kesimpulan dari praktikum ini adalah b\fungsi hash SHA-256 menghasilkan keluaran sepanjang 64 karakter heksadesimal untuk input apa pun, dan perubahan kecil pada input menghasilkan hash yang sama sekali berbeda, sehingga hash cocok untuk menjamin integritas data. Implementasi UtdiBlockchain menunjukkan bahwa setiap blok terkunci oleh hash blok sebelumnya, sehingga perubahan data pada suatu blok dapat terdeteksi. Meskipun demikian, implementasi ini masih sederhana karena belum memiliki mekanisme konsensus, mining, maupun jaringan antar node. Pembuatan wallet MetaMask dan pengambilan token pada testnet Sepolia berhasil dilakukan dan menunjukkan bagaimana pengguna berinteraksi dengan Ethereum secara aman tanpa biaya nyata.