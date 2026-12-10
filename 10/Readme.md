# Laporan Praktikum Sistem Terdistribusi dan Terdesentralisasi

---

| Nama | NIM |
| --- | --- |
| Akili Rafie Hendarto | 255410007 |

---
## Minggu 10 - Data Terdistribusi

---

## Tujuan Praktikum
Tujuan praktikum adalah untuk memberikan gambaran awal mengenai konsep data terdistribusi serta praktik langsung pengelolaan basis data terdistribusi menggunakan YugabyteDB di lingkungan Linux. Melalui praktikum ini, mahasiswa mempelajari proses instalasi dan konfigurasi YugabyteDB, pembentukan kluster tiga node beserta pengaturan penempatan data dan toleransi kesalahan, pemahaman mekanisme sharding melalui range sharding dan hash sharding serta analisis rencana eksekusi query, prosedur penghentian kluster yang aman, hingga penyelesaian tugas mandiri termasuk memperoleh sertifikasi dari Yugabyte University.

## Dasar Teori
Dasar teori praktikum ini adalah data terdistribusi merupakan pendekatan pengelolaan data yang diterapkan untuk mendukung skalabilitas dan high availability pada sistem terdistribusi dan terdesentralisasi, dengan tingkat kompleksitas di industri yang dapat mencakup application sharding, sharded database, maupun distributed database deployment. Dalam YugabyteDB, tabel dibagi ke dalam unit yang disebut tablet melalui proses sharding yang mendistribusikan baris tabel secara deterministik berdasarkan primary key agar akses data lebih cepat. Terdapat dua mekanisme utama sharding, yaitu range sharding yang membentuk satu tablet secara bawaan atau dapat dipecah menjadi beberapa tablet menggunakan klausa split sehingga efisien untuk query rentang tertentu, serta hash sharding yang kurang sesuai untuk pembacaan berbasis rentang karena pemindaian dapat mencakup seluruh baris.


## Pembahasan Praktikum

## 0. Pengantar
### Link download YugabyteDB
<img src="images/0.png">
Pembahasan: 
Gambar ini menampilkan halaman unduhan resmi YugabyteDB untuk jalur rilis V2026.1 (STS) https://download.yugabyte.com dengan opsi lingkungan Docker yang sedang aktif dipilih serta perintah docker pull dan docker run. Fungsinya pada langkah awal adalah menyediakan sumber pengambilan image dan perintah inisialisasi kontainer YugabyteDB berbasis Docker agar pengguna dapat menyiapkan lingkungan basis data terdistribusi dengan cepat tanpa harus mengelola instalasi biner secara manual di sistem operasi.

<br><br>

## 1. Instalasi
### Install YugabyteDB
<img src="images/1.png">
Pembahasan: 
Gambar ini memperlihatkan proses pembuatan direktori kerja master/dbms/yugabytedb, pengunduhan image Docker [software.yugabyte.com/yugabytedb/yugabyte:2026.1.3.2-b1](https://software.yugabyte.com/yugabytedb/yugabyte:2026.1.3.2-b1), serta eksekusi perintah docker run -d --name yugabyte dengan pemetaan port 7000, 9000, 15433, 5433, dan 9042 yang menjalankan bin/yugabyted start --background=false hingga menghasilkan ID kontainer 1cc1afed014d4622b10cb762b546f5e79581e5eefb0bf92017f1e70a0347670a (meski sempat menarik ulang image dari registry yugabytedb/yugabyte:2026.1.3.2-b1 karena penulisan nama image pada argumen docker run berbeda dengan saat docker pull). Fungsinya pada tahap instalasi adalah menyiapkan dan menjalankan layanan YugabyteDB di dalam kontainer yang terisolasi dengan port terbuka untuk antarmuka web, admin, YSQL, dan YCQL sehingga basis data terdistribusi siap diuji tanpa instalasi biner langsung di sistem operasi host.

<br><br>

## 2. Buat kluster
### Node 1
<img src="images/2.png">
Pembahasan: 
Gambar ini menampilkan hasil perintah docker ps yang menunjukkan kontainer bernama yugabyte (ID 1cc1afed014d) dari image yugabytedb/yugabyte:2026.1.3.2-b1 berstatus Up 5 minutes dengan pemetaan port 5433, 7000, 9000, 9042, dan 15433, diikuti keluaran docker logs yugabyte | tail -20 yang memperlihatkan bahwa yugabyted telah melewati pengecekan sistem, memulai YugabyteDB, menyiapkan UI, serta memverifikasi batasan penempatan data. Fungsinya adalah memastikan layanan basis data YugabyteDB di dalam kontainer benar-benar aktif dan berjalan sehat sebelum melanjutkan ke tahap konfigurasi kluster, pengujian sharding, maupun eksekusi perintah SQL.

---
<br>
<img src="images/3.png">
Pembahasan:
Gambar ini menunjukkan pembuatan jaringan Docker bernama yb-network (a9a2a07d1bdd948aeb68bdea65051ad16bdff63900f60ded7030a2cb0ed4f93f) serta menjalankan kontainer node pertama bernama yb-node1 (ac3775884757b0e45e32664967764c1c5fa564fc20c3f9419c1553a9f7e88177) dengan hostname yb-node1, pemetaan port 15433, 5433, dan 9042, volume persisten yb-node1-data:/home/yugabyte/yb_data, image yugabytedb/yugabyte:2026.1.3.2-b1, serta argumen bin/yugabyted start --base_dir=/home/yugabyte/yb_data --cloud_location=aws.us-east-2.us-east-2a --background=false. Fungsinya pada tahap pembuatan kluster adalah membangun jaringan internal antarnode Docker dan menginisialisasi node pertama kluster YugabyteDB di zona aws.us-east-2.us-east-2a dengan penyimpanan data terpersisten agar node-node berikutnya dapat bergabung membentuk kluster multi-node.

---
<br>
<img src="images/4.png">
Pembahasan:
Gambar ini memperlihatkan perintah docker run -d --name yb-node1 --hostname yb-node1 --net yb-network dengan pemetaan port 15433, 5433, dan 9042, volume persisten yb-node1-data:/home/yugabyte/yb_data, image yugabytedb/yugabyte:2026.1.3.2-b1, serta argumen bin/yugabyted start --base_dir=/home/yugabyte/yb_data --cloud_location=aws.us-east-2.us-east-2a --background=false yang dijalankan kembali sehingga menghasilkan ID kontainer baru dad1ccf5a3d99f4f30ba107a2cecfd54b4adbd05ee2e20afe22f550b287db207 (yang akan gagal jika kontainer bernama yb-node1 dari langkah sebelumnya belum dihapus atau dihentikan terlebih dahulu karena bentrok nama dan port yang sama di host). Fungsinya pada tahap pembuatan kluster adalah mencoba menginisialisasi atau membuat ulang kontainer node pertama yb-node1 pada jaringan yb-network dengan lokasi zona aws.us-east-2.us-east-2a dan penyimpanan data persisten, meskipun dalam alur praktikum seharusnya dilanjutkan ke pembuatan yb-node2 dan yb-node3 setelah yb-node1 aktif.

---
<br>
<img src="images/5.png">
Pembahasan:
Gambar ini menampilkan hasil perintah docker ps yang menunjukkan kontainer yb-node1 (ID dad1ccf5a3d) dari image yugabytedb/yugabyte:2026.1.3.2-b1 berstatus Up 7 seconds dengan pemetaan port 5433, 9042, dan 15433, diikuti keluaran docker exec yb-node1 bin/yugabyted status --base_dir=/home/yugabyte/yb_data yang melaporkan layanan yugabyted berstatus Running., YSQL Status: Ready, Replication Factor: 1, alamat UI http://yb-node1:15433, direktori data /home/yugabyte/yb_data/data, direktori log /home/yugabyte/yb_data/logs, serta Universe UUID 8ebf02a9-f0b1-4b77-82a0-b021a1adc700. Fungsinya pada tahap pembuatan kluster adalah memverifikasi bahwa proses daemon YugabyteDB di dalam kontainer yb-node1 telah aktif dan siap melayani koneksi YSQL maupun YCQL serta menampilkan informasi status kluster sebelum menambahkan node lain atau menjalankan perintah SQL dan pengujian sharding.
<br><br>

---
### Node 2
<img src="images/6.png">
Pembahasan:
Gambar ini memperlihatkan eksekusi perintah docker rm -f yb-node2 yb-node3 2>/dev/null dan docker volume rm yb-node2-data yb-node3-data 2>/dev/null di dalam direktori kerja ~/master/dbms/yugabytedb untuk menghapus secara paksa kontainer yb-node2 dan yb-node3 serta volume datanya yb-node2-data dan yb-node3-data sambil mengarahkan pesan galat ke /dev/null jika objek tersebut belum ada. Fungsinya pada tahap pembuatan kluster adalah membersihkan sisa kontainer dan volume data node kedua maupun ketiga sebelum menjalankan ulang atau membuat node baru pada kluster YugabyteDB agar tidak terjadi konflik nama kontainer, bentrok port, atau sisa data lama saat membentuk kluster multi-node
<br><br><br>

<img src="images/7.png">
Pembahasan:
Gambar ini menunjukkan perintah docker run -d --name yb-node2 --hostname yb-node2 --net yb-network dengan pemetaan port 15434:15433 dan 5434:5433, image yugabytedb/yugabyte:2026.1.3.2-b1, serta argumen bin/yugabyted start --base_dir, diikuti keluaran docker exec yb-node2 bin/yugabyted status --base_dir=/home/yugabyte/yb_data yang menampilkan status Running., YSQL Status: Ready, Replication Factor: 1, alamat UI http://yb-node2:15433, direktori data /home/yugabyte/yb_data/data, direktori log /home/yugabyte/yb_data/logs, serta Universe UUID 8ebf02a9-f0b1-4b77-82a0-b021a1adc700 yang sama dengan yb-node1. Fungsinya pada tahap pembuatan kluster adalah menjalankan node kedua yb-node2 di zona aws.us-east-2.us-east-2b pada jaringan yb-network dan menghubungkannya ke yb-node1 melalui parameter --join=yb-node1 agar kluster multi-node YugabyteDB mulai terbentuk dan siap ditambahkan node ketiga sebelum pengaturan data placement serta pengujian sharding.
<br><br><br>

---

### Node 3
<img src="images/8.png">
Pembahasan:
Gambar ini menampilkan eksekusi perintah docker run -d --name yb-node3 --hostname yb-node3 --net yb-network dengan pemetaan port 15435:15433 dan 5435:5433, image yugabytedb/yugabyte:2026.1.3.2-b1, serta argumen bin/yugabyted start --base_dir=/home/yugabyte/yb_data --cloud_location=aws.us-east-2.us-east-2c --join=yb-node1 --background=false yang menghasilkan kontainer bfd95162baff29ea5463eb93d54a261783273c45655527d3c8116c9fd15aeba, diikuti keluaran docker exec yb-node3 bin/yugabyted status --base_dir=/home/yugabyte/yb_data yang menunjukkan status Running., YSQL Status: Ready, Replication Factor: 3, alamat UI http://yb-node3:15433, direktori data /home/yugabyte/yb_data/data, direktori log /home/yugabyte/yb_data/logs, serta Universe UUID 8ebf02a9-f0b1-4b77-82a0-b021a1adc700 yang seragam dengan yb-node1 dan yb-node2. Fungsinya pada tahap pembuatan kluster adalah melengkapi formasi kluster tiga node di zona aws.us-east-2.us-east-2c dengan menghubungkannya ke yb-node1 pada jaringan yb-network sehingga faktor replikasi meningkat menjadi 3 dan kluster multi-node siap diatur penempatan datanya serta diuji mekanisme shardingnya.

<br><br>
<img src="images/9.png">
Pembahasan:
Gambar ini memperlihatkan eksekusi perintah docker exec yb-node1 bin/yugabyted configure data_placement --base_dir=/home/yugabyte/yb_data --fault_tolerance=zone yang menghasilkan keluaran Status: Configuration successful. dan Fault Tolerance: Primary Cluster can survive at most any 1 availability zone failure. Fungsinya pada tahap pembuatan kluster adalah menetapkan kebijakan penempatan data berbasis zona ketersediaan pada kluster tiga node YugabyteDB agar replika data terdistribusi dengan benar antar-zona dan kluster tetap dapat bertahan apabila terjadi kegagalan pada maksimal satu availability zone sebelum melanjutkan ke pemantauan UI serta pengujian sharding.

## 3. Sharding
<img src="images/sh1.png">
Pembahasan:
Gambar ini memperlihatkan masuk ke shell interaktif ysqlsh di dalam kontainer yb-node1 melalui docker exec -it yb-node1 bin/ysqlsh -h yb-node1 -U yugabyte -d yugabyte, mengaktifkan penghitungan waktu eksekusi dengan \timing, membuat tabel user_range (id INT, name VARCHAR(50), PRIMARY KEY(id ASC)) menggunakan range sharding bawaan, menyisipkan enam baris data (id 1 hingga 6), serta menampilkan seluruh isinya melalui perintah SELECT * FROM user_range;. Fungsinya pada tahap sharding adalah mendemonstrasikan pembentukan tabel ber-primary key terurut secara menaik (ASC) dengan mekanisme range sharding dan memverifikasi bahwa data berhasil tersimpan serta terbaca sebelum menguji pembagian tablet (SPLIT AT VALUES), memantau properti tablet, dan membandingkan rencana eksekusi query (EXPLAIN) maupun hash sharding.

<br><br><br>
<img src="images/sh2.png">
Pembahasan:
Gambar ini memperlihatkan pembuatan tabel users (user_id INT, username VARCHAR, PRIMARY KEY (user_id ASC)) SPLIT AT VALUES ((3), (6), (9)) di ysqlsh, penyisipan enam baris data (user_id 1 sampai 6), serta pengecekan properti tablet melalui fungsi yb_table_properties yang menunjukkan user_range memiliki num_tablets = 1 dan num_hash_key_columns = 0, sedangkan users memiliki num_tablets = 4 dan num_hash_key_columns = 0 (is_colocated = f). Fungsinya pada tahap sharding adalah mendemonstrasikan pembagian tabel range sharding menjadi beberapa tablet secara eksplisit berdasarkan titik batas nilai (SPLIT AT VALUES) dan memverifikasi jumlah tablet yang terbentuk agar distribusi data per rentang kunci utama dapat diamati dan diuji performa query-nya.

<br><br><br>
<img src="images/sh3.png">
Pembahasan:
Gambar ini memperlihatkan hasil eksekusi perintah EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range; pada ysqlsh yang menampilkan rencana Seq Scan on user_range dengan actual time=1.853..1.857, rows=6, loops=1, Storage Table Read Requests: 1, Storage Table Read Execution Time: 1.669 ms, Storage Table Read Ops: 1, Storage Table Rows Scanned: 6, Planning Time: 0.038 ms, Execution Time: 2.035 ms, Catalog Read Requests: 0, dan Peak Memory Usage: 64 kB. Fungsinya pada tahap sharding adalah menganalisis metrik pembacaan penyimpanan dan waktu eksekusi saat mengambil seluruh baris tabel user_range sebagai acuan awal sebelum membandingkannya dengan query berbasis kunci tunggal, query rentang (WHERE), tabel yang di-split, maupun hash sharding.

<br><br><br>
<img src="images/sh4.png">
Pembahasan:
Gambar ini memperlihatkan hasil eksekusi perintah EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range WHERE id=1; pada ysqlsh yang menampilkan rencana Index Scan using user_range_pkey on user_range dengan kondisi indeks (id = 1), actual time=0.859..0.862, rows=1, loops=1, Storage Table Read Requests: 1, Storage Table Read Execution Time: 0.652 ms, Storage Table Read Ops: 1, Storage Table Rows Scanned: 1, Planning Time: 1.498 ms, Execution Time: 0.930 ms, Catalog Read Requests: 4, Catalog Read Execution Time: 4.126 ms, Storage Execution Time: 4.778 ms, dan Peak Memory Usage: 64 kB. Fungsinya pada tahap sharding adalah menunjukkan bahwa pencarian satu baris berdasarkan primary key pada tabel range sharding memanfaatkan index scan sehingga hanya memindai tepat satu baris (Storage Table Rows Scanned: 1) dengan satu permintaan baca penyimpanan sebelum dibandingkan dengan query rentang, tabel yang di-split, maupun hash sharding.

<br><br><br>
<img src="images/sh5.png">
Pembahasan:
Gambar ini memperlihatkan hasil eksekusi perintah EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range WHERE id > 2 AND id < 6; pada ysqlsh yang menampilkan rencana Index Scan using user_range_pkey on user_range dengan kondisi indeks ((id > 2) AND (id < 6)), actual time=19.087..19.093, rows=3, loops=1, Storage Table Read Requests: 1, Storage Table Read Execution Time: 1.237 ms, Storage Table Read Ops: 1, Storage Table Rows Scanned: 3, Planning Time: 0.677 ms, Execution Time: 19.156 ms, Catalog Read Requests: 7, Catalog Read Execution Time: 4.223 ms, Storage Execution Time: 5.461 ms, dan Peak Memory Usage: 64 kB. Fungsinya pada tahap sharding adalah menunjukkan bahwa query rentang pada tabel range sharding menggunakan pemindaian indeks terurut sehingga hanya memindai tepat tiga baris (Storage Table Rows Scanned: 3, yaitu id 3, 4, dan 5) sesuai rentang yang diminta tanpa memindai seluruh baris tabel sebelum dibandingkan dengan tabel yang di-split maupun hash sharding

<br><br><br>
<img src="images/sh6.png">
Pembahasan:
Gambar ini memperlihatkan pembuatan tabel user_hash (id INT, name VARCHAR, PRIMARY KEY(id HASH)) di ysqlsh, penyisipan enam baris data (id 1 hingga 6), serta penampilan isi tabel melalui SELECT * FROM user_hash; yang menampilkan urutan baris tidak berurutan menurut nilai id (5, 1, 6, 4, 2, 3) akibat pemetaan hash berdasarkan primary key. Fungsinya pada tahap sharding adalah mendemonstrasikan mekanisme hash sharding yang menyebarkan baris secara merata dan deterministik berdasarkan nilai hash dari kunci utama sebelum menguji rencana eksekusi EXPLAIN untuk query penuh, kunci tunggal, maupun query rentang.

<br><br><br>
<img src="images/sh7.png">
Pembahasan:
Gambar ini memperlihatkan hasil eksekusi perintah EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash; pada ysqlsh yang menampilkan rencana Seq Scan on user_hash dengan actual time=0.881..0.887, rows=6, loops=1, Storage Table Read Requests: 1, Storage Table Read Execution Time: 0.746 ms, Storage Table Read Ops: 1, Storage Table Rows Scanned: 6, Planning Time: 0.032 ms, Execution Time: 0.950 ms, Catalog Read Requests: 0, dan Peak Memory Usage: 64 kB. Fungsinya pada tahap sharding adalah menunjukkan metrik pemindaian penuh (Seq Scan) saat mengambil seluruh baris pada tabel dengan hash sharding sehingga seluruh 6 baris pada penyimpanan dibaca, sebagai acuan perbandingan terhadap query kunci tunggal maupun query rentang pada hash sharding.

<br><br><br>
<img src="images/sh8.png">
Pembahasan:
Gambar ini memperlihatkan hasil eksekusi perintah EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash WHERE id=1; pada ysqlsh yang menampilkan rencana Index Scan using user_hash_pkey on user_hash dengan kondisi indeks (id = 1), actual time=0.898..0.902, rows=1, loops=1, Storage Table Read Requests: 1, Storage Table Read Execution Time: 0.673 ms, Storage Table Read Ops: 1, Storage Table Rows Scanned: 1, Planning Time: 0.058 ms, Execution Time: 0.963 ms, Catalog Read Requests: 0, Storage Execution Time: 0.673 ms, dan Peak Memory Usage: 64 kB. Fungsinya pada tahap sharding adalah menunjukkan bahwa pencarian satu baris berdasarkan primary key pada tabel hash sharding menghitung nilai hash dari id = 1 untuk mengarah langsung ke tablet terkait melalui index scan sehingga hanya memindai satu baris (Storage Table Rows Scanned: 1) dengan satu permintaan baca penyimpanan sebelum dibandingkan dengan query rentang pada hash sharding.

<br><br><br>
<img src="images/sh9.png">
Pembahasan:
Gambar ini memperlihatkan hasil eksekusi perintah EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash WHERE id>2 AND id<6; pada ysqlsh yang menampilkan rencana Seq Scan on user_hash dengan Storage Filter: ((id > 2) AND (id < 6)), actual time=23.153..23.159, rows=3, loops=1, Storage Table Read Requests: 1, Storage Table Read Execution Time: 22.971 ms, Storage Table Read Ops: 1, Storage Table Rows Scanned: 6, Planning Time: 0.053 ms, Execution Time: 23.217 ms, Catalog Read Requests: 0, Storage Execution Time: 22.971 ms, dan Peak Memory Usage: 72 kB. Fungsinya pada tahap sharding adalah menunjukkan bahwa query rentang pada tabel dengan hash sharding tidak dapat menggunakan pemindaian rentang indeks terurut, sehingga melakukan pemindaian sekuensial (Seq Scan) dengan penyaringan di lapisan penyimpanan (Storage Filter) yang memindai seluruh 6 baris (Storage Table Rows Scanned: 6) untuk mengembalikan 3 baris yang cocok (rows=3), kontras dengan query rentang serupa pada user_range.

---

## TUGAS
### Sertifikat 
<img src="images/11.png">
Pembahasan: https://lnkd.in/p/gYKA4kqY

<img src="images/12.png">
Pembahasan: https://lnkd.in/p/gam56vbM

<img src="images/13.png">
Pembahasan: https://lnkd.in/p/gt3WdnsV

<img src="images/14.png">
Pembahasan: https://lnkd.in/p/gQWMDgTp

---

## Kesimpulan
Kesimpulan dari praktikum ini adalah bahwa YugabyteDB dapat diinstal dan dijalankan sebagai kluster multi-node pada lingkungan Linux untuk mempraktikkan arsitektur data terdistribusi lengkap dengan pemantauan antarmuka web dan pengaturan penempatan data berdasarkan zona. Selain itu, pengujian menggunakan perintah explain pada range sharding dan hash sharding memperlihatkan bahwa pemilihan strategi sharding memengaruhi jumlah baris yang dibaca dan efisiensi eksekusi query pada berbagai jenis pola pencarian data.