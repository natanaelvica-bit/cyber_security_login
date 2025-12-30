🔐 Sistem Login Aman dengan Hashing dan Validasi Input
📌 Deskripsi Project

Project ini merupakan implementasi keamanan autentikasi login pada aplikasi web dengan menerapkan:

Hashing password

Validasi input

Pencegahan SQL Injection

Tujuan utama project ini adalah untuk menunjukkan perbedaan tingkat keamanan sistem login sebelum dan sesudah penerapan mekanisme keamanan, sehingga dapat meningkatkan perlindungan data pengguna.

Project ini dibuat sebagai Project Akhir / Tugas Akhir bidang Cyber Security yang bersifat aplikatif.

🎯 Tujuan Project

Membangun sistem login berbasis web

Mengimplementasikan hashing password menggunakan PHP

Mencegah serangan SQL Injection dengan prepared statement

Membandingkan sistem login sebelum dan sesudah keamanan

Meningkatkan keamanan data autentikasi pengguna

🛠️ Teknologi yang Digunakan

Bahasa Pemrograman: PHP

Database: MySQL

Web Server: Apache (XAMPP)

Tools: phpMyAdmin, Browser Web

📂 Struktur Folder Project
login/
│
├── login.php        # Halaman login utama
├── buat_hash.php    # File pembuat hash password
└── README.md        # Dokumentasi project

🗄️ Struktur Database

Nama Database: keamanan_login

Tabel: users

Kolom	Keterangan
id	ID user (auto increment)
username	Nama pengguna
password	Password yang telah di-hash
created_at	Waktu pembuatan akun
🔄 Alur Sistem Login
🔴 Sebelum Keamanan

Password disimpan dalam bentuk teks biasa

Query login langsung menggunakan input pengguna

Rentan terhadap SQL Injection

🟢 Sesudah Keamanan

Password disimpan dalam bentuk hash (password_hash)

Verifikasi menggunakan password_verify

Query menggunakan prepared statement

Sistem lebih aman dari SQL Injection

🔐 Mekanisme Keamanan yang Diterapkan

Hashing Password

Menggunakan fungsi password_hash()

Password tidak disimpan dalam bentuk asli

Validasi Autentikasi

Verifikasi password menggunakan password_verify()

Pencegahan SQL Injection

Menggunakan prepared statement (mysqli_prepare)

▶️ Cara Menjalankan Project

Jalankan XAMPP

Aktifkan Apache dan MySQL

Import database dan tabel

Letakkan folder project di:

C:\xampp\htdocs\login


Akses melalui browser:

http://localhost/login/login.php

✅ Hasil Pengujian

Login berhasil dengan password yang benar

Login gagal dengan password yang salah

Password tidak dapat dibaca di database

Input berbahaya tidak mempengaruhi query database

🏁 Kesimpulan

Berdasarkan hasil implementasi dan pengujian, penerapan hashing password dan validasi input terbukti mampu meningkatkan keamanan sistem autentikasi login serta mencegah serangan SQL Injection pada aplikasi web.

👤 Author

Nama: Natanael Vica 
Program Studi: Teknologi Informatika
Institusi: Bina Sarana Informatika
