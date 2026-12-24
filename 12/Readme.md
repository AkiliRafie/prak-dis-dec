# Laporan Praktikum Sistem Terdistribusi dan Terdesentralisasi

| Nama | NIM |
| --- | --- |
| Akili Rafie Hendarto | 255410007 |

---
## Minggu 12 - Teknologi P2P (Peer-to-Peer)


<div align="justify">

## Tujuan Praktikum
Tujuan praktikum adalah memahami konsep dan cara kerja teknologi Peer-to-Peer (P2P) melalui tiga percobaan dengan Python, yaitu membuat koneksi dan pertukaran pesan antar node menggunakan socket, menyimulasikan penyimpanan dan pencarian data dengan Distributed Hash Table (DHT), serta membaca metadata file .torrent dan mengembangkan programnya agar dapat menerima nama file sebagai argumen.

## Dasar Teori
Dasar teori praktikum ini Peer-to-Peer (P2P) adalah model jaringan yang memungkinkan node saling terhubung langsung tanpa server perantara, sehingga setiap node dapat berperan sebagai client sekaligus server. Komunikasi antar node dapat dilakukan menggunakan socket TCP, dengan membuka port untuk menerima koneksi dan menghubungi port node lain untuk mengirim pesan. Untuk mencari data tanpa server pusat, jaringan P2P dapat memakai Distributed Hash Table (DHT), yaitu mekanisme yang memetakan node dan data ke dalam ruang ID menggunakan fungsi hash sehingga dapat ditentukan node yang bertanggung jawab atas suatu data. Salah satu penerapan P2P adalah BitTorrent, yang membagi file menjadi potongan-potongan (pieces) untuk dipertukarkan antar peer, dengan file .torrent berisi metadata seperti alamat tracker, nama file, ukuran, dan hash setiap potongan.

## Pembahasan Praktikum

## 1. Koneksi antar nodes
### Kode program simple_chat.py
<img src="images/kode1.png">
Pembahasan: Kode tersebut mengimplementasikan aplikasi obrolan peer-to-peer berbasis TCP menggunakan modul socket dan threading agar satu node dapat menerima sekaligus mengirim pesan secara bersamaan: fungsi terima_pesan membuka soket server di semua antarmuka pada port lokal yang dimasukkan pengguna, menunggu satu koneksi peer, lalu terus membaca dan mencetak data UTF-8 hingga koneksi terputus, sementara fungsi kirim_pesan menghubungkan soket klien ke alamat IP dan port target lalu mengirim teks yang diketik pengguna sampai kata keluar dimasukkan, dan blok utamanya menjalankan server sebagai daemon thread sebelum memulai klien sehingga ada beberapa keterbatasan praktis seperti hanya melayani satu peer masuk, tidak menutup soket koneksi aktif secara eksplisit, serta berpotensi membuat output log server dan input pengguna saling tumpang tindih di terminal.

<br><br>

### Terminal 1 (Port 5001) mengirim pesan ke Terminal 2 (Port 5002)
<img src="images/1.png">
Pembahasan: Menunjukkan eksekusi sisi klien-server lokal pada Praktikum Modul 12 Sub 01 di mana node pertama menjalankan server di port 5001 dan berhasil terhubung ke peer tujuan di localhost:5002 setelah memasukkan IP serta port target, lalu mengirimkan pesan Halo, 5002 tanpa menampilkan log penerimaan dari peer di layar ini karena belum ada pesan masuk yang tercetak atau koneksi sisi 5002 belum mengirim balasan.

<br><br>

### Terminal 2 (Port 5002) menerima pesan Terminal 1 (Port 5001)
<img src="images/2.png">
Pembahasan: Memperlihatkan sisi kedua dari pengujian obrolan peer-to-peer pada Praktikum Modul 12 Sub 01 yang dijalankan melalui python3 simple_chat.py, di mana node ini membuka port lokal 5002, mengarahkan koneksi keluar ke localhost:5001, menerima koneksi masuk dari peer di 127.0.0.1:48448, dan berhasil menampilkan pesan masuk [Peer]: Halo, 5002 yang dikirim dari terminal pertama.

<br><br>

### Terminal 2 (Port 5002) mengirim pesan ke Terminal 1 (Port 5001)
<img src="images/3.png">
Pembahasan: Memperlihatkan kelanjutan pengujian sisi node 5002 pada Praktikum Modul 12 Sub 01 di WSL, di mana setelah menerima koneksi dari peer di 127.0.0.1:48448 dan menampilkan pesan [Peer]: Halo, 5002, klien internalnya berhasil terhubung ke localhost:5001 dan mengirimkan balasan Halo, 5001, sehingga komunikasi dua arah antar-peer terbukti berjalan

<br><br>

### Terminal 1 (Port 5001) menerima pesan Terminal 2 (Port 5002)
<img src="images/4.png">
Pembahasan: Memperlihatkan kelanjutan sisi node port lokal 5001 setelah sebelumnya mengirim pesan Halo, 5002 ke localhost:5002, di mana server lokalnya kini menerima koneksi masuk dari peer di 127.0.0.1:43074 dan menampilkan balasan [Peer]: Halo, 5001 sehingga melengkapi bukti pertukaran pesan dua arah antar-node.

<br><br>

### Tugas Bagian program
Jelaskan bagian dalam program:
- **Membuka port:** `bind(('0.0.0.0', port_saya))` dan `listen(1)` membuka port untuk menerima pesan, sedangkan `connect((ip_tujuan, port_tujuan))` menyambung ke port node tujuan untuk mengirim pesan.
- **Menerima pesan:** fungsi `terima_pesan` memakai `accept()`, `recv(1024)`, dan `decode('utf-8')` di *thread* terpisah.
- **Mengirim pesan:** fungsi `kirim_pesan` membaca ketikan dengan `input()`, lalu mengirimnya dengan `sendall(pesan.encode('utf-8'))`.

---
<br><br>



## 2. DHT (Distributed Hash Table)
### Kode program dht.py
<img src="images/kode2.png">
Pembahasan: Kode tersebut mensimulasikan jaringan peer-to-peer berbasis Distributed Hash Table (DHT) dalam ruang ID 8-bit (0–255) menggunakan modul hashlib: fungsi hitung_hash_8bit mengambil dua karakter heksadesimal terakhir dari SHA-1 untuk menghasilkan ID node maupun kunci file, kelas NodeP2P merepresentasikan node beserta penyimpanan lokalnya, dan kelas LingkaranDHT menyusun node secara terurut dalam cincin serta melakukan perutean searah jarum jam lewat cari_node_terdekat untuk menyimpan dan mencari file (seperti tugas_jaringan.pdf, foto_makrab.jpg, source_code.py, serta pencarian yang gagal pada praktikum.py), meskipun dalam simulasi ini ada keterbatasan praktis seperti potensi tabrakan hash 8-bit, penimpaan data bila dua nama file menghasilkan key_data yang sama, serta ketiadaan replikasi atau penanganan node kosong saat pencarian.

<br><br>

### Tugas 1: Menjalankan Program
<img src="images/5.png">
Pembahasan: Memperlihatkan hasil eksekusi python3 dht.py , di mana tiga node terbentuk dengan ID 129 (Node A), 217 (Node B), dan 92 (Node C) lalu diurutkan dalam cincin menjadi 92 -> 129 -> 217, kemudian tugas_jaringan.pdf (Key ID 115) dan foto_makrab.jpg (Key ID 124) diarahkan ke Node A (ID 129) serta source_code.py (Key ID 159) ke Node B (ID 217) sesuai batas atas terdekat, dan pengujian pencarian berhasil mengembalikan konten tugas_jaringan.pdf serta source_code.py sementara pencarian praktikum.py (Key ID 68) diarahkan ke Node C (ID 92) dan gagal karena datanya memang tidak pernah disimpan.

### Tugas 2: Fungsi Program

Program menyimulasikan DHT berbentuk ring. Nama node dan file diubah menjadi ID 8 bit dengan SHA-1, lalu file disimpan di node pertama dengan ID lebih besar atau sama dengan key file. Jika tidak ada, file disimpan di node pertama. Pencarian `tugas_jaringan.pdf` dan `source_code.py` berhasil, sedangkan `praktikum.py` gagal karena belum pernah disimpan.

### Tugas 3: Pencarian Data dan Algoritma

Proses pencarian data dengan DHT dimulai dari memasukkan nama file yang dicari, lalu program menghitung nilai *key* dari hash nama file tersebut. Selanjutnya, program memilih node pertama di dalam ring yang memiliki ID lebih besar atau sama dengan *key*, dan jika tidak ada, program memilih node dengan ID terkecil. Permintaan pencarian kemudian diteruskan ke node tersebut untuk memeriksa apakah *key* ada di penyimpanan lokalnya. Jika ada, isi data dikembalikan kepada pencari, sedangkan jika tidak ada, program menampilkan pesan bahwa data tidak ditemukan.

**Algoritma:**

1. Masukkan nama file yang dicari.
2. Hitung `key` dari hash nama file.
3. Pilih node pertama dengan `ID >= key`; jika tidak ada, pilih node dengan ID terkecil.
4. Kirim permintaan ke node tersebut.
5. Jika `key` ditemukan, kembalikan data; jika tidak, tampilkan "data tidak ditemukan".


<br><br>

---

## 3. Torrent
### Halaman Foss Torrent (download FreeBSD untuk amd64 bootonly)
<img src="images/6.png">

<br><br>

### Kode program read_torrent.py
<img src="images/kode3.png"><br>
Pembahasan: Kode pada read_torrent.py mendefinisikan fungsi baca_metadata_torrent untuk membaca dan menganalisis metadata file .torrent (dicontohkan dengan FreeBSD-15.2-RELEASE-amd64-bootonly.iso.torrent) menggunakan pustaka bcoding dan hashlib: file dibuka dalam mode biner lalu didekodekan untuk menampilkan URL tracker (announce), informasi di dalam info (nama file, ukuran file, ukuran piece), info_hash berupa digest SHA-1 heksadesimal dari hasil bencode(info), serta perkiraan jumlah potongan (pieces dibagi 20 byte per hash SHA-1), dilengkapi penanganan FileNotFoundError dan Exception umum meski masih berpotensi bermasalah jika pieces kosong atau berformat multi-file yang tidak memiliki kunci length langsung pada info.

<br><br>

### Menjalankan read_torrent.py
<img src="images/7.png">
Pembahasan: Memperlihatkan hasil eksekusi python read_torrent.py yang berhasil mengurai metadata FreeBSD-15.2-RELEASE-amd64-bootonly.iso.torrent, menampilkan tracker url, nama file target FreeBSD-15.2-RELEASE-amd64-bootonly.iso, ukuran total 551546880 bytes, ukuran tiap piece 262144 bytes, info hash a80d47c05da4a75019143b76b1f3ce288345e8e2, serta total 2104 potongan yang konsisten dengan skrip pembaca torrent sebelumnya.

<br><br>

### Tugas 3 (Kode program)
<img src="images/kode4.png"><br>
Pembahasan: Menambahkan modul sys agar nama atau path file .torrent dapat diterima secara dinamis lewat argumen baris perintah (sys.argv[1]) lengkap dengan validasi jumlah argumen dan pesan cara pakai sebelum memanggil baca_metadata_torrent, sementara isi fungsi analisisnya tetap membaca file secara biner, mendekode dan mengodekan ulang bagian info memakai bcoding untuk menghitung info_hash SHA-1, menampilkan URL tracker, nama file, ukuran file, ukuran piece, serta jumlah potongan, dan mempertahankan penanganan FileNotFoundError maupun Exception umum.

<br><br>

### Tugas 3 (Jalankan file)
<img src="images/8.png"><br>
Pembahasan: Memperlihatkan pengujian versi kedua read_torrent.py yang kini menerima argumen baris perintah FreeBSD-15.2-RELEASE-amd64-bootonly.iso.torrent, menghasilkan keluaran yang sama persis dengan eksekusi sebelumnya dari tracker , nama file FreeBSD-15.2-RELEASE-amd64-bootonly.iso, ukuran 551546880 bytes, ukuran piece 262144 bytes, info hash a80d47c05da4a75019143b76b1f3ce288345e8e2, dan 2104 potongan sekaligus membuktikan bahwa perubahan input berbasis sys.argv berjalan tanpa regresi.

<br>

---

## Kesimpulan
Kesimpulan dari praktikum ini adalah teknologi P2P memungkinkan node berkomunikasi dan berbagi data secara langsung. Program chat menunjukkan bahwa setiap node dapat menerima dan mengirim pesan secara bersamaan dengan memanfaatkan socket dan thread. Simulasi DHT memperlihatkan bahwa lokasi data dapat ditentukan dari hasil hash tanpa perlu memeriksa isi semua node, sedangkan pembacaan file .torrent menunjukkan bahwa file tersebut tidak berisi data asli, melainkan metadata yang digunakan untuk menemukan peer dan memverifikasi potongan file. Penggunaan argumen baris perintah juga membuat program pembaca torrent lebih fleksibel.

</div>