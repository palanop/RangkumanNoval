Berikut versi ringkasan yang lebih panjang, tetap rapi, padat, dan cocok untuk README GitHub 👇

⸻

📘 Ringkasan Modul Praktikum Basis Data – MySQL

Modul Praktikum | Fakultas Teknologi Informasi – Universitas Mercu Buana Yogyakarta

Modul ini disusun sebagai panduan praktikum Basis Data menggunakan MySQL/MariaDB. Materi didesain untuk membantu mahasiswa memahami konsep, desain, implementasi, hingga pengelolaan basis data melalui pendekatan studi kasus nyata dan contoh langkah demi langkah.

⸻

📚 Isi Modul (Versi Diperluas)

1. Konversi ERD ke Skema Relasi
	•	Penjelasan lengkap tentang aturan konversi ERD → tabel.
	•	Penanganan entitas kuat, entitas lemah, atribut komposit, multivalue, derived attribute.
	•	Relasi 1–1, 1–N, N–N, unary, ternary, generalisasi & spesialisasi, serta agregasi.
	•	Contoh kasus: sistem pembayaran apotek → menghasilkan 13 tabel relasi.
	•	Membantu mahasiswa memahami proses transformasi dari model konseptual ke model fisik.

⸻

2. Pengantar Basis Data & MySQL (DDL Dasar)
	•	Konsep dasar Database, DBMS, relasional, dan SQL.
	•	Pengenalan MySQL dan MariaDB sebagai DBMS open-source yang cepat dan stabil.
	•	Proses instalasi menggunakan XAMPP.
	•	Cara login melalui Command Line.
	•	Perintah dasar:
	•	CREATE DATABASE
	•	SHOW DATABASES
	•	USE
	•	DROP DATABASE
	•	Struktur folder penyimpanan database di XAMPP (Windows & Linux).

⸻

3. Data Definition Language (DDL)
	•	Penjelasan struktur SQL dalam mendefinisikan tabel.
	•	CREATE TABLE dengan tipe data umum (INT, VARCHAR, DATE, FLOAT, dll.).
	•	Penggunaan constraint:
	•	PRIMARY KEY
	•	FOREIGN KEY
	•	UNIQUE
	•	CHECK
	•	NOT NULL
	•	Auto Increment dan Default Value.
	•	Perbedaan engine: InnoDB, MyISAM, XtraDB (MariaDB).
	•	Penerapan nyata melalui skema Order Entry.

⸻

4. ALTER, MODIFY, DROP, RENAME
	•	Memodifikasi struktur tabel tanpa harus menghapus tabel:
	•	Rename kolom
	•	Ubah tipe kolom
	•	Tambah kolom
	•	Hapus kolom
	•	Menghapus tabel menggunakan DROP TABLE.
	•	Contoh penggunaan pada tabel nyata di database Order Entry.

⸻

5. Data Manipulation Language (DML)
	•	Manipulasi data pada tabel:
	•	INSERT
	•	SELECT
	•	UPDATE
	•	DELETE
	•	Menampilkan data dengan kondisi (WHERE).
	•	Penerapan operator relasional (>, <, =, !=, >=, <=).

⸻

6. Fungsi Single Row & Query Bersyarat
	•	Mengurutkan data menggunakan:
	•	ORDER BY ASC
	•	ORDER BY DESC
	•	Fungsi agregat:
	•	 COUNT, SUM, AVG, MIN, MAX
	•	Penggunaan:
	•	BETWEEN
	•	IN
	•	LIKE
	•	Ekspresi query menggunakan alias (AS) dan CASE.
	•	Fungsi tanggal & waktu (CURRENT_DATE, CURRENT_TIME).

⸻

7. JOIN dan Subquery
	•	Menggabungkan tabel untuk menampilkan data terhubung:
	•	Inner Join
	•	Join dengan ON
	•	Join 3 tabel atau lebih
	•	Penggunaan aliansi tabel untuk mempermudah penulisan query.
	•	Studi kasus: menampilkan data customer, orders, order items, dan vendor.

⸻

8. Advance Join, Trigger, View
	•	Penjelasan Outer Join:
	•	LEFT JOIN
	•	RIGHT JOIN
	•	Self Join (join pada tabel yang sama).
	•	Membuat Trigger otomatis untuk:
	•	Logging penghapusan data
	•	Audit perubahan
	•	Pembuatan View untuk mempermudah akses data yang sering digunakan.
	•	Contoh: membuat view_customer_country, trigger delete pada tabel Products.

⸻

9. Data Control Language (DCL)
	•	Manajemen user di MySQL.
	•	Perintah:
	•	GRANT (memberikan akses)
	•	REVOKE (mencabut akses)
	•	FLUSH PRIVILEGES
	•	Struktur tabel user & jenis host (localhost, IP tertentu, wildcard %).
	•	Konsep hak akses berdasarkan level user.

⸻

10. PHPMyAdmin
	•	Tools GUI yang mempermudah pengelolaan database.
	•	Cara membuat database, tabel, relasi, dan menjalankan query melalui antarmuka.
	•	Relasi visual antar tabel.

⸻

11–12. Studi Kasus SQL & Normalisasi
	•	Studi kasus query kompleks untuk menguji pemahaman mahasiswa.
	•	Normalisasi data hingga bentuk yang lebih konsisten dan efisien.

⸻

🎯 Tujuan Akhir Praktikum
	•	Memahami konsep dasar basis data relasional.
	•	Menguasai transformasi ERD → skema relasi → implementasi tabel.
	•	Menjalankan operasi DDL, DML, DCL dengan benar.
	•	Menguasai join, subquery, trigger, dan view untuk kebutuhan aplikasi.
	•	Mempersiapkan mahasiswa agar siap menghadapi mata kuliah lanjutan seperti Pemrograman Web.

⸻
