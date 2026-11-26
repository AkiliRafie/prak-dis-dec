# Laporan Praktikum Sistem Terdistribusi dan Terdesentralisasi

---

| Nama | NIM |
| --- | --- |
| Akili Rafie Hendarto | 255410007 |

---
## Minggu 08 - Arsitektur Microservices untuk Sistem Terdistribusi
---

## Tujuan Praktikum
Tujuan praktikum adalah memahami dan mengimplementasikan konsep arsitektur microservices pada sistem terdistribusi dengan membangun layanan backend berbasis REST API menggunakan bahasa pemrograman Python.

## Dasar Teori
Dasar teori praktikum ini adalah Microservices adalah salah satu arsitektur yang banyak digunakan pada sistem terdistribusi. Dengan menggunakan arsitektur ini, software terdiri atas frontend yang berisi UI/UX dan merupakan titik interaksi antara pengguna dengan aplikasi. Sisi frontend tersebut kemudian meminta layanan / services dari backend yang berupa service. Untuk saat ini, kebanyakan service tersebut bisa dibuat menggunakan REST API, GraphQL, dan gRPC.


## Pembahasan Praktikum

## 1. Prasyarat
### Install Python menggunakan uv - Python 3.14.4
<img src="images/1.png">
Pembahasan:
Menunjukkan eksekusi perintah uv python list di dalam direktori proyek ~/praksisdistri-08/src untuk memeriksa daftar versi interpreter Python yang tersedia pada sistem Linux x86_64. Pada keluaran perintah tersebut terlihat bahwa versi cpython-3.14.4-linux-x86_64-gnu sudah terdeteksi terpasang di sistem pada jalur /usr/bin/python3.14 beserta tautan /usr/bin/python3 -> python3.14.

<br><br>
### Install FastAPI dan SQLModel
<img src="images/2.png">
Pembahasan: 
Menampilkan tahapan lanjutan di direktori yang sama, dimulai dari uv python pin 3.14.4 untuk mengunci versi Python proyek ke 3.14.4 melalui berkas .python-version. Setelah itu, perintah uv venv membuat lingkungan virtual di .venv berbasis CPython 3.14.4, lalu diaktifkan dengan source .venv/bin/activate hingga muncul penanda (src) pada prompt terminal. Selanjutnya, perintah uv pip install "fastapi[standard]" sqlmodel mengunduh dan memasang FastAPI beserta paket standarnya dan SQLModel, dengan total 61 paket yang berhasil diinstal. Beberapa pustaka yang terlihat terpasang antara lain fastapi, fastapi-cli, httpx, jinja2, serta paket pendukung seperti opentelemetry-api untuk menyiapkan fondasi aplikasi API dan ORM.

<br><br>

### Install sqlite3
<img src="images/3.png">
Pembahasan: 
Menunjukkan proses instalasi SQLite pada sistem operasi Ubuntu di dalam lingkungan kerja (src) pada direktori ~/praksisdistri-08/src melalui perintah sudo apt update && sudo apt install sqlite3. Pada awalnya sempat terjadi kegagalan autentikasi kata sandi sudo sebelum akhirnya berhasil dimasukkan ulang dan memperbarui daftar repositori paket. Proses tersebut menginformasikan bahwa libsqlite3-0 akan diperbarui dan paket sqlite3 akan dipasang dengan ukuran unduhan 869 kB serta ruang penyimpanan yang dibutuhkan sebesar 599 kB. Setelah konfirmasi Y diberikan, apt mengunduh, mengekstrak, dan mengonfigurasi libsqlite3-0 serta sqlite3 versi 3.46.1-9ubuntu0.4.

---

## 2. Membuat database
<img src="images/4.png">
Pembahasan:
Menunjukkan verifikasi versi SQLite melalui sqlite3 --version yang menampilkan versi 3.46.1, diikuti pembuatan dan pembukaan basis data departemen-sdm.db di dalam direktori ~/praksisdistri-08/src. Di dalam sesi interaktif SQLite, sebuah tabel bernama sdm dibuat dengan kolom id sebagai primary key bertipe integer, npp bertipe CHAR(6), dan nama bertipe VARCHAR(50). Selanjutnya tiga baris data karyawan dimasukkan menggunakan perintah INSERT INTO dengan nilai NPP 112233, 223344, dan 334455 beserta nama Karyawan 1, Karyawan 2, dan Karyawan 3. Kueri SELECT * FROM sdm; pertama menampilkan hasil dalam format standar berpemisah pipa, lalu format tampilan diubah menggunakan .headers on dan .mode box. Eksekusi ulang SELECT * FROM sdm; memperlihatkan ketiga data tersebut tersaji rapi dalam tabel bergaris kotak.

---

## 3. Source Code
<img src="images/5.png">
Pembahasan:
Source code menggunakan kelas Sdm sebagai representasi tabel pada database. Kolom id ditetapkan sebagai primary key, sedangkan npp dan nama digunakan sebagai data pegawai. Endpoint /sdm/ dibuat menggunakan FastAPI dengan metode GET. Ketika endpoint diakses, aplikasi menjalankan perintah SQLModel untuk mengambil semua data pada tabel Sdm dan mengembalikannya sebagai respons JSON.
<br><br><br>

<img src="images/6.png">
Pembahasan:
Eksekusi perintah uvicorn service:app --reload di dalam lingkungan virtual (src) pada direktori ~/praksisdistri-08/src untuk menjalankan layanan FastAPI dari modul service.py. Log awal memperlihatkan Uvicorn memantau perubahan berkas di direktori kerja, berjalan pada alamat [http://127.0.0.1:8000](http://127.0.0.1:8000) dengan reloader WatchFiles aktif, serta menyelesaikan proses startup aplikasi. Permintaan GET /sdm/ HTTP/1.1 berhasil dilayani dengan status 200 OK dari klien lokal. Hal ini menandakan endpoint REST API yang terhubung ke basis data SQLite melalui SQLModel telah aktif dan merespons permintaan dengan baik
<br><br><br>

<img src="images/7.png">
Pembahasan:
Menampilkan hasil pengujian endpoint REST API secara langsung melalui alamat 127.0.0.1:8000/sdm/. Pada area konten terlihat respons data berformat JSON mentah dengan opsi Pretty-print di bagian atas yang berisi larik tiga objek data SDM. Setiap objek memuat pasangan kunci dan nilai npp, nama, serta id yang sesuai dengan tiga baris data pada tabel sdm di basis data departemen-sdm.db. Data tersebut meliputi id: 1 untuk Karyawan 1 (112233), id: 2 untuk Karyawan 2 (223344), dan id: 3 untuk Karyawan 3 (334455).
<br><br><br>

<img src="images/8.png">
Pembahasan:
menunjukkan pengujian endpoint REST API menggunakan perintah curl [http://127.0.0.1:8000/sdm/](http://127.0.0.1:8000/sdm/) dari direktori /mnt/c/Users/Akili Rafie/Downloads/prak-dis-dec. Perintah tersebut dijalankan sebagai headless tool untuk memeriksa keluaran layanan backend FastAPI yang sedang berjalan di port 8000 sebagaimana diinstruksikan pada modul praktikum. Keluaran yang tampil berupa array JSON berisi tiga objek data karyawan (id: 1 dengan NPP 112233 dan nama Karyawan 1, id: 2 dengan NPP 223344 dan nama Karyawan 2, serta id: 3 dengan NPP 334455 dan nama Karyawan 3). Hasil ini konsisten dengan tampilan pada peramban web dan data yang tersimpan di tabel sdm dalam basis data SQLite departemen-sdm.db.
<br><br><br>

---

## 4. Tugas
<img src="images/tugas1.png">
<img src="images/tugas1-1.png">

Pembahasan:
Memperlihatkan skrip Python untuk mengisi data awal ke basis data SQLite kuliah.db menggunakan SQLModel sebagai bagian dari penyelesaian tugas modul praktikum. Pada bagian awal skrip diimpor Field, Session, SQLModel, dan create_engine dari sqlmodel, lalu didefinisikan kelas model tabel MataKuliah (table=True) dengan id sebagai primary key bertipe int opsional serta atribut kode_mk dan nama_mk (str), sks (int), bobot_nilai (float), dan wajib (bool). Koneksi basis data dikonfigurasi melalui create_engine("sqlite:///kuliah.db"). Selanjutnya disusun daftar daftar_mk yang memuat lima objek MataKuliah (dari IF101 hingga IF105) dengan rincian mata kuliah, jumlah SKS, bobot nilai desimal, serta status wajib (True atau False). Di bagian akhir skrip, seluruh data pada daftar_mk dimasukkan dan disimpan secara permanen ke basis data menggunakan session.add_all(daftar_mk) dan session.commit() di dalam blok with Session(engine) as session:.

<br><br><br>
<img src="images/tugas2.png">
Pembahasan:
Menunjukkan isi berkas service.py yang ditampilkan melalui perintah cat service.py di dalam direktori ~/praksisdistri-08/src dengan lingkungan virtual (src) aktif. Kode tersebut mengimpor List dari typing, Depends serta FastAPI dari fastapi, dan komponen ORM dari sqlmodel untuk memetakan tabel MataKuliah (table=True) beserta kolom id, kode_mk, nama_mk, sks, bobot_nilai, dan wajib. Koneksi diarahkan ke basis data SQLite kuliah.db melalui create_engine("sqlite:///kuliah.db") dan dikelola per permintaan lewat fungsi generator get_session(). Aplikasi FastAPI kemudian mendefinisikan endpoint GET pada rute /matakuliah/ dengan response_model=List[MataKuliah] melalui fungsi read_matakuliah.

<br><br><br>
<img src="images/tugas3.png">
Pembahasan:
Menampilkan hasil pengujian endpoint REST API melalui alamat 127.0.0.1:8000/matakuliah/ yang dilayani oleh aplikasi FastAPI dan SQLModel dari basis data SQLite kuliah.db. Pada tampilan respons JSON terlihat sepuluh objek data mata kuliah (id 1 hingga 10) yang memuat atribut id, sks, wajib, bobot_nilai, kode_mk, dan nama_mk dengan tipe data sesuai skema model MataKuliah. Kelima mata kuliah utama (IF101 Sistem Terdistribusi, IF102 Pemodelan Statistika, IF103 Analisis dan Perancangan Sistem, IF104 Visualisasi Data, dan IF105 Aljabar Linear) muncul dua kali secara berurutan pada id 1–5 dan id 6–10 karena skrip pengisian data dijalankan lebih dari satu kali tanpa pengecekan duplikasi. Selain itu, nilai boolean (true dan false), integer (sks), float (bobot_nilai), serta string (kode_mk dan nama_mk) terserialisasi dengan tepat ke dalam format JSON.

<br><br><br>
<img src="images/tugas4.png">
Pembahasan:
Menunjukkan pengujian endpoint REST API menggunakan perintah curl [http://127.0.0.1:8000/matakuliah/](http://127.0.0.1:8000/matakuliah/) yang dijalankan dari direktori /mnt/c/Users/Akili Rafie/Downloads/prak-dis-dec. Perintah tersebut mengakses layanan backend FastAPI yang berjalan di port 8000 untuk mengambil seluruh data mata kuliah dari basis data SQLite kuliah.db melalui endpoint /matakuliah/. Keluaran yang tampil berupa array JSON berisi sepuluh rekaman data (id 1 hingga 10) dengan field id, sks, wajib, bobot_nilai, kode_mk, dan nama_mk. Lima mata kuliah (IF101 Sistem Terdistribusi, IF102 Pemodelan Statistika, IF103 Analisis dan Perancangan Sistem, IF104 Visualisasi Data, dan IF105 Aljabar Linear) terlihat muncul dua kali secara berurutan akibat eksekusi berulang skrip pengisian data.

---

---

## Kesimpulan
Kesimpulan dari praktikum ini adalah arsitektur microservices memungkinkan pemisahan yang jelas antara antarmuka pengguna (frontend) dan penyedia layanan (backend) melalui komunikasi berbasis REST API. Penggunaan uv mempermudah pengelolaan versi Python dan instalasi dependensi proyek secara cepat, sementara kombinasi FastAPI, SQLModel, dan SQLite terbukti efektif dalam membangun layanan backend yang ringan serta terstruktur untuk mengakses data.