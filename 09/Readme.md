# Laporan Praktikum Sistem Terdistribusi dan Terdesentralisasi

---

| Nama | NIM |
| --- | --- |
| Akili Rafie Hendarto | 255410007 |

---
## Minggu 09 - Arsitektur Microservices untuk Sistem Terdistribusi: GraphQL dan gRPC

---

## Tujuan Praktikum
Tujuan praktikum adalah  memahami arsitektur microservices pada sistem terdistribusi, yaitu pemisahan antara frontend dan layanan backend yang menyediakan data. Mahasiswa dilatih membangun dan mengakses layanan tersebut menggunakan GraphQL dengan pustaka Strawberry dan gql, serta gRPC dengan protocol buffers melalui file service.proto, yang keduanya mengambil data dari database SQLite.

## Dasar Teori
Dasar teori praktikum ini adalah Microservices adalah arsitektur yang memecah perangkat lunak menjadi frontend, yang berisi UI/UX dan menjadi titik interaksi pengguna, dan layanan-layanan backend yang dipanggil frontend untuk memperoleh data atau fungsi tertentu. Layanan tersebut umumnya dibuat dengan REST API, GraphQL, atau gRPC. GraphQL adalah spesifikasi query language untuk API di sisi server, tempat client menuliskan query yang menyebutkan sendiri data apa yang diminta dan server hanya mengembalikan data tersebut. Di Python, server GraphQL dapat dibangun dengan Strawberry dan diuji lewat GraphQL Explorer di browser, sedangkan pengaksesan lewat kode dilakukan dengan pustaka gql. gRPC (gRPC Remote Procedure Calls) adalah mekanisme komunikasi antara dua node yang memakai protocol buffers untuk serialisasi data. Struktur pesan dan layanan didefinisikan dalam file proto, lalu dikompilasi menjadi stub yang dipakai pada proses request dan response. Hasil kompilasi pada server dan client harus sama, dan perubahan harus dilakukan pada file proto lalu dikompilasi ulang, bukan dengan mengedit file hasil kompilasi.


## Pembahasan Praktikum

## 1. Prasyarat
### Departemen-sdm.db
<img src="images/1.png">
Pembahasan:
Menampilkan tangkapan layar terminal Linux yang diawali dengan perpindahan direktori ke modul9-graphql-grpc/src, pengecekan versi uv (0.13.9), penyematan versi Python ke 3.14 menggunakan perintah uv python pin 3.14, serta eksekusi skrip python3 setup_db.py yang menampilkan tiga baris data karyawan (Karyawan 1, Karyawan 2, dan Karyawan 3) lalu menyalin hasilnya ke direktori graphql/server/ dan grpc/server/, dengan fungsi utama menyiapkan lingkungan Python proyek sekaligus menginisialisasi data awal basis data dan mendistribusikannya ke folder server GraphQL maupun gRPC.

<br><br>

---

## 2 Graphql Server
### Memasang uv venv
<img src="images/2.png">
Pembahasan: 
Menampilkan berpindah ke direktori graphql/server, lalu menjalankan perintah uv venv yang membuat virtual environment di .venv menggunakan interpreter CPython 3.14.4 dari /usr/bin/python3.14 dan mengaktifkannya melalui perintah source .venv/bin/activate, dengan fungsi utama membuat dan mengaktifkan lingkungan virtual Python yang terisolasi untuk menjalankan server GraphQL.

<br><br>

### Install Requirements
<img src="images/3.png">
Pembahasan: 
Menampilkan direktori graphql/server dengan lingkungan virtual aktif saat menjalankan perintah uv pip install -r requirements.txt yang berhasil memasang 30 paket dependensi—termasuk strawberry-graphql, graphql-core, sqlmodel, sqlalchemy, dan pydantic—meski sempat memunculkan peringatan terkait hardlink antar sistem berkas yang beralih ke penyalinan penuh, dengan fungsi utama menginstal seluruh pustaka dan dependensi yang dibutuhkan agar server GraphQL dapat berjalan.

<br><br>

### Source code Graphql Server
<img src="images/kode 1.png">

### Menjalankan Strawberry Server
<img src="images/4.png">
Pembahasan:
Menampilkan direktori graphql/server dengan lingkungan virtual aktif yang menjalankan perintah strawberry dev graphql-server sehingga server pengembangan Strawberry GraphQL berjalan di alamat http://0.0.0.0:8000/graphql, dengan fungsi utama menyalakan server GraphQL lokal beserta antarmuka pengembangannya untuk melayani dan menguji kueri data.

<br><br>

### Hasil query
<img src="images/5.png">
Pembahasan:
Menampilkan antarmuka GraphQL Playground yang memperlihatkan editor kueri di sisi kiri dengan saran pelengkapan otomatis seperti sdms serta respons JSON di sisi kanan yang mengembalikan tiga objek data karyawan (id 1 hingga 3 lengkap dengan npp dan nama Karyawan 1, Karyawan 2, dan Karyawan 3), dengan fungsi utama menguji eksekusi kueri GraphQL secara interaktif dan memverifikasi bahwa data dari basis data berhasil diambil serta ditampilkan sesuai skema.

---
<br><br>

## 3. Graphql Client
### Memasang uv venv serta install requirements
<img src="images/6.png">
Pembahasan:
Menampilkan berpindah ke direktori graphql/client, membuat lingkungan virtual Python 3.14.4 melalui perintah uv venv, mengaktifkannya dengan source .venv/bin/activate, lalu menjalankan uv pip install -r requirements.txt yang menginstal 14 paket dependensi—termasuk gql, graphql-core, aiohttp, dan tenacity—meski sempat memunculkan peringatan fallback ke penyalinan penuh karena hardlink lintas sistem berkas, dengan fungsi utama menyiapkan lingkungan virtual terisolasi dan memasang seluruh pustaka yang diperlukan untuk menjalankan klien GraphQL.
<br><br><br>

### Source code Graphql Client
<img src="images/kode 2.png">

<br><br><br>

### Hasil data
<img src="images/7.png">
Pembahasan:
Menampilkan dalam direktori graphql/client dengan lingkungan virtual aktif yang menjalankan skrip python graphql-client.py dan menghasilkan keluaran berupa struktur data sdms berisi tiga catatan karyawan (id 1 hingga 3 dengan npp dan nama Karyawan 1, Karyawan 2, serta Karyawan 3), dengan fungsi utama menguji komunikasi klien ke server GraphQL serta memastikan bahwa data yang dikirimkan server dapat diterima dan diproses oleh aplikasi klien.
<br><br><br>

---

## 4. gRPC Server
### Source code server.proto
<img src="images/kode 3.png">

### Memasang uv venv dan install requirements
<img src="images/8.png">
Pembahasan:
Menampilkan dalam direktori grpc/server yang menjalankan uv venv untuk membuat lingkungan virtual dengan interpreter CPython 3.14.4, mengaktifkannya melalui source .venv/bin/activate, lalu memasang 10 paket dependensi dari requirements.txt—termasuk grpcio, grpcio-tools, protobuf, sqlmodel, sqlalchemy, dan pydantic—meski muncul peringatan fallback ke penyalinan penuh karena hardlink lintas sistem berkas, dengan fungsi utama menyiapkan lingkungan virtual terisolasi serta menginstal seluruh pustaka yang diperlukan untuk menjalankan server gRPC.
<br><br><br>

### Source code server.py
<img src="images/kode 5.png">

### Memasang uv venv dan install requirements
<img src="images/9.png">
Pembahasan:
Menampilkan dalam direktori grpc/server dengan lingkungan virtual aktif yang mengompilasi berkas service.proto menggunakan python -m grpc_tools.protoc sehingga menghasilkan service_pb2.py dan service_pb2_grpc.py, lalu menjalankan python server.py hingga server aktif mendengarkan pada port 50051, dengan fungsi utama menghasilkan kode stub gRPC dari definisi Protocol Buffers dan menjalankan server gRPC agar siap menerima panggilan prosedur jarak jauh dari klien.

---

## 5. gRPC Client
### Memasang uv venv
<img src="images/10.png">
Pembahasan:
Menampilkan dalam direktori grpc/client yang menjalankan perintah uv venv untuk membuat lingkungan virtual di .venv menggunakan interpreter CPython 3.14.4 dari /usr/bin/python3.14 serta mengaktifkannya dengan perintah source .venv/bin/activate, dengan fungsi utama membuat dan mengaktifkan lingkungan virtual Python yang terisolasi untuk menyiapkan modul klien gRPC.

### Install requirements
<img src="images/11.png">
Pembahasan:
Menampilkan dalam direktori grpc/client dengan lingkungan virtual aktif yang menjalankan perintah uv pip install -r requirements.txt untuk memasang 4 paket dependensi—termasuk grpcio, grpcio-tools, protobuf, dan typing-extensions—meski sempat memunculkan peringatan fallback ke penyalinan penuh akibat hardlink lintas sistem berkas, dengan fungsi utama menginstal seluruh pustaka yang diperlukan agar aplikasi klien gRPC dapat berkomunikasi dengan server gRPC.

<br><br><br>

### Hasil client.py
<img src="images/12.png">
Pembahasan:
Menampilkan dalam direktori grpc/client dengan lingkungan virtual aktif yang menjalankan perintah python client.py, menampilkan keluaran Sdm Name: Karyawan 1 diikuti pesan Error: StatusCode.NOT_FOUND - User not found, dengan fungsi utama menguji komunikasi dan penanganan respons maupun galat dari server gRPC saat klien meminta data pengguna atau karyawan.

<br><br>

---
## Tugas
### Menyalin Tugas Pertemuan 8
<img src="images/13.png">
<img src="images/14.png">
Pembahasan:
Menampilkan dalam direktori ~/modul9-kuliah/tugas-kuliah yang membuat lingkungan virtual Python 3.14.4 dengan uv venv, mengaktifkannya lewat source .venv/bin/activate, menginstal 7 paket dependensi termasuk sqlmodel, pydantic, dan sqlalchemy dengan uv pip install sqlmodel, lalu menjalankan python seed_kuliah.py yang memasukkan lima baris data mata kuliah (IF101 hingga IF105) dan menyalinnya ke direktori graphql/server/ serta grpc/server/, dengan fungsi utama menyiapkan lingkungan dependensi basis data sekaligus mengisi data awal mata kuliah dan mendistribusikannya ke folder server GraphQL dan gRPC.
<br><br>

---
### Graphql Server
<img src="images/15.png">
<img src="images/16.png">
Pembahasan: 
Menampilkan berpindah ke direktori ~/modul9-kuliah/tugas-kuliah/graphql/server, membuat lingkungan virtual Python 3.14.4 melalui perintah uv venv, mengaktifkannya dengan source .venv/bin/activate, serta memasang 30 paket dependensi dari requirements.txt—termasuk strawberry-graphql, graphql-core, sqlmodel, sqlalchemy, dan pydantic—menggunakan uv pip install -r requirements.txt, dengan fungsi utama menyiapkan lingkungan virtual terisolasi dan menginstal seluruh pustaka yang diperlukan untuk menjalankan server GraphQL tugas kuliah.
<br><br><br>

### Source code server
<img src="images/kode 6.png">

---
<br><br>

<img src="images/17.png">
<img src="images/18.png">

Pembahasan:
Menampilkan direktori ~/modul9-kuliah/tugas-kuliah/graphql/server dengan lingkungan virtual aktif yang menjalankan perintah strawberry dev graphql-server di http://0.0.0.0:8000/graphql bersamaan dengan tampilan GraphQL Playground yang mengeksekusi kueri mataKuliahs (mengambil field id, kodeMk, namaMk, sks, bobotNilai, dan wajib) serta mengembalikan respons JSON berisi lima data mata kuliah (IF101 hingga IF105), dengan fungsi utama menjalankan server pengembangan Strawberry GraphQL dan menguji pengambilan data mata kuliah dari basis data melalui kueri GraphQL secara interaktif.

---
### Graphql Client
<img src="images/19.png">
<img src="images/20.png">
Pembahasan:
Menampilkan tangkapan layar terminal Linux yang berpindah ke direktori ~/modul9-kuliah/tugas-kuliah/graphql/client, membuat lingkungan virtual Python 3.14.4 melalui perintah uv venv, mengaktifkannya lewat source .venv/bin/activate, serta memasang 14 paket dependensi dari requirements.txt—termasuk gql, graphql-core, aiohttp, dan tenacity—menggunakan uv pip install -r requirements.txt, dengan fungsi utama menyiapkan lingkungan virtual terisolasi dan menginstal seluruh pustaka yang diperlukan untuk menjalankan klien GraphQL tugas kuliah.

<br><br>

### Source code client
<img src="images/kode 7.png">
<br><br>

---
<img src="images/21.png">
Pembahasan: 
Menampilkan tangkapan layar terminal Linux di dalam direktori ~/modul9-kuliah/tugas-kuliah/graphql/client dengan lingkungan virtual aktif yang menjalankan perintah python graphql-client.py dan menampilkan lima baris data mata kuliah (IF101 hingga IF105 lengkap dengan id, namaMk, sks, bobotNilai, dan status wajib), dengan fungsi utama menguji pengambilan data mata kuliah dari server GraphQL melalui skrip klien serta memverifikasi bahwa data berhasil diterima dan ditampilkan dengan benar.

---
### gRPC Server
<img src="images/22.png">
<img src="images/23.png">
Pembahasan:
Menampilkan direktori ~/modul9-kuliah/tugas-kuliah/grpc/server, membuat lingkungan virtual Python 3.14.4 melalui perintah uv venv, mengaktifkannya dengan source .venv/bin/activate, serta menginstal 10 paket dependensi dari requirements.txt—termasuk grpcio, grpcio-tools, protobuf, sqlmodel, sqlalchemy, dan pydantic—menggunakan uv pip install -r requirements.txt, dengan fungsi utama menyiapkan lingkungan virtual terisolasi dan memasang seluruh pustaka yang diperlukan untuk menjalankan server gRPC tugas kuliah.

<br><br>

### Source code service.proto
<img src="images/proto1.png">

<br><br>

### Source code server
<img src="images/kode 8.png">
<br><br>

---
<img src="images/24.png">
Pembahasan: 
Menampilkan tangkapan layar terminal Linux di dalam direktori ~/modul9-kuliah/tugas-kuliah/graphql/client dengan lingkungan virtual aktif yang menjalankan perintah python graphql-client.py dan menampilkan lima baris data mata kuliah (IF101 hingga IF105 lengkap dengan id, namaMk, sks, bobotNilai, dan status wajib), dengan fungsi utama menguji pengambilan data mata kuliah dari server GraphQL melalui skrip klien serta memverifikasi bahwa data berhasil diterima dan ditampilkan dengan benar.

---
### gRPC Client
<img src="images/25.png">
<img src="images/26.png">
Pembahasan:
Menampilkan direktori ~/modul9-kuliah/tugas-kuliah/grpc/client, menyalin berkas service_pb2.py dan service_pb2_grpc.py dari folder server ke direktori saat ini, mencoba membuat lingkungan virtual dengan uv venv namun dibatalkan karena .venv sudah ada, lalu mengaktifkan lingkungan virtual tersebut lewat source .venv/bin/activate dan memeriksa 2 paket dari requirements.txt menggunakan uv pip install -r requirements.txt, dengan fungsi utama menyalin berkas stub gRPC ke sisi klien serta menyiapkan dan memverifikasi lingkungan dependensi klien gRPC tugas kuliah.

<br><br>

### Source code service.proto
<img src="images/proto2.png">
<br><br>

<br><br>

### Source code client
<img src="images/kode 9.png">
<br><br>

---
<img src="images/27.png">
Pembahasan: 
Menampilkan tangkapan layar terminal Linux di dalam direktori ~/modul9-kuliah/tugas-kuliah/graphql/client dengan lingkungan virtual aktif yang menjalankan perintah python graphql-client.py dan menampilkan lima baris data mata kuliah (IF101 hingga IF105 lengkap dengan id, namaMk, sks, bobotNilai, dan status wajib), dengan fungsi utama menguji pengambilan data mata kuliah dari server GraphQL melalui skrip klien serta memverifikasi bahwa data berhasil diterima dan ditampilkan dengan benar.
---

## Kesimpulan
Kesimpulan dari praktikum ini adalah menunjukkan bahwa data pada satu database SQLite dapat disajikan sebagai layanan melalui dua pendekatan yang berbeda, yaitu GraphQL dan gRPC. GraphQL menyediakan satu endpoint tempat client menentukan sendiri data yang diminta dan menerima hasilnya dalam bentuk JSON, sedangkan gRPC memakai kontrak layanan yang ketat dalam file proto dan komunikasi biner melalui protocol buffers. Kedua layanan berhasil dijalankan dengan pola yang sama, yaitu server aktif lebih dulu lalu client mengirim permintaan, dan keduanya mampu melayani tabel MataKuliah dengan tipe data INT, VARCHAR, FLOAT, dan BOOLEAN secara konsisten. Dengan demikian, pemilihan GraphQL atau gRPC bergantung pada kebutuhan, yaitu fleksibilitas query dari sisi client atau efisiensi dan kejelasan kontrak antar-layanan.