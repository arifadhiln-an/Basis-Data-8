# Basis Data Part 8 – Clean & Transform Data (OpenRefine + SQL)

## Pendahuluan

Pada **Basis Data Part 8**, kita mempelajari proses **cleaning dan transformasi data** sebelum data dimasukkan ke dalam database SQL. Proses ini sangat penting karena data mentah sering kali tidak rapi, tidak konsisten, dan mengandung error.

Pada blog ini akan dibahas:

* Konsep Clean & Transform Data
* Pengenalan OpenRefine
* Alur kerja dari data mentah ke SQL
* Penyelesaian **Quiz Basis Data Part 8**

---

## 1. Apa itu Clean & Transform Data?

**Clean Data** adalah proses membersihkan data dari:

* Duplikasi
* Spasi berlebih
* Format tidak konsisten
* Nilai kosong / error

**Transform Data** adalah proses mengubah data agar:

* Sesuai struktur database
* Siap di-import ke SQL
* Mudah dianalisis

---

## 2. Tools yang Digunakan – OpenRefine

OpenRefine adalah tools open-source untuk membersihkan dan mentransformasi data.

🔗 Download OpenRefine:
[https://openrefine.org/download.html](https://openrefine.org/download.html)

🎥 Video Tutorial:
[https://www.youtube.com/watch?v=wGVtycv3SS0](https://www.youtube.com/watch?v=wGVtycv3SS0)

Kelebihan OpenRefine:

* Bisa membaca file TXT / CSV
* Mudah membersihkan data
* Bisa export ke format SQL

---

## 3. Alur Clean & Transform Data

Tahapan yang dilakukan:

1. Menyiapkan data mentah
2. Upload data ke OpenRefine
3. Cleaning data
4. Transform data ke SQL
5. Membuat tabel di database
6. Import data ke tabel

---

## 4. Upload Data ke OpenRefine

Langkah-langkah:

1. Buka OpenRefine
2. Klik **Create Project**
3. Upload file data (TXT)
4. Pilih encoding & delimiter
5. Klik **Create Project**

Data akan tampil dalam bentuk tabel.

---

## 5. Cleaning Data

Beberapa proses cleaning yang dilakukan:

* Trim spasi (Edit Cells → Common Transforms → Trim whitespace)
* Menghapus duplikasi
* Menyeragamkan huruf (uppercase / lowercase)
* Memperbaiki data kosong

Contoh:

* Nama customer tidak konsisten
* Spasi berlebih di kolom

---

## 6. Transform Data ke SQL

Setelah data bersih:

1. Klik **Export**
2. Pilih **SQL**
3. Simpan file hasil export

File SQL berisi:

* Struktur tabel
* Data INSERT

---

## 7. Membuat Tabel Customer di SQL

Contoh query membuat tabel:

```sql
CREATE TABLE customer (
  id_customer INT PRIMARY KEY,
  nama_customer VARCHAR(100),
  nim VARCHAR(20),
  alamat TEXT,
  email VARCHAR(100)
);
```

---

## 8. Import Data ke Tabel Customer

Import dilakukan menggunakan:

```sql
SOURCE customer.sql;
```

Atau melalui phpMyAdmin / tools database lain.

---

## 9. Quiz Basis Data Part 8 – Penyelesaian

**Soal:**
Lakukan clean & transform data berikut:

* Customer.txt
* Invoice.txt
* Payment.txt
* Product.txt
* Subscription.txt

Lalu:

* Import ke SQL sesuai nama tabel
* Tambahkan kolom **nama** dan **nim** di kolom kedua
* Screenshot masing-masing tabel (5 screenshot)

---

## 10. Contoh Struktur Tabel (Quiz)

### Tabel Customer

```sql
CREATE TABLE customer (
  id_customer INT,
  nama VARCHAR(100),
  nim VARCHAR(20),
  nama_customer VARCHAR(100),
  alamat TEXT
);
```

### Tabel Invoice

```sql
CREATE TABLE invoice (
  id_invoice INT,
  nama VARCHAR(100),
  nim VARCHAR(20),
  tanggal_invoice DATE,
  total DECIMAL(10,2)
);
```

### Tabel Payment

```sql
CREATE TABLE payment (
  id_payment INT,
  nama VARCHAR(100),
  nim VARCHAR(20),
  metode_pembayaran VARCHAR(50),
  jumlah DECIMAL(10,2)
);
```

### Tabel Product

```sql
CREATE TABLE product (
  id_product INT,
  nama VARCHAR(100),
  nim VARCHAR(20),
  nama_product VARCHAR(100),
  harga DECIMAL(10,2)
);
```

### Tabel Subscription

```sql
CREATE TABLE subscription (
  id_subscription INT,
  nama VARCHAR(100),
  nim VARCHAR(20),
  jenis_subscription VARCHAR(50),
  status VARCHAR(20)
);
```

---

## 11. Hasil Akhir

Setelah semua proses dilakukan:

* Data sudah bersih
* Struktur tabel rapi
* Data berhasil di-import ke SQL
* Screenshot tabel siap dikumpulkan

---

## 12. Penutup

Proses **Clean & Transform Data** sangat penting sebelum data masuk ke database. Dengan OpenRefine, proses ini menjadi lebih cepat, akurat, dan profesional.

📌 Blog ini siap digunakan sebagai:

* Dokumentasi pembelajaran
* Tugas Basis Data
* Portofolio GitHub

---

🚀 **Next Step:**

* Simpan sebagai `README.md`
* Upload ke repository GitHub
* Tambahkan screenshot hasil quiz ke folder `images/`

✨ Basis Data Part 8: DONE
