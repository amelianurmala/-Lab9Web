# -Lab9Web

# **Langkah-langkah Pengerjaan Praktikum 9 - PHP Modular**

## **1. Setup Awal Project**
```bash
- Buat folder `lab9_php_modular` di htdocs
- Siapkan struktur folder dasar
- Buat file `index.php` sebagai router utama
```

## **2. Buat Koneksi Database**
```php
// config/database.php
- Buat koneksi ke database `latihan1`
- Test koneksi berhasil
```

## **3. Implementasi Sistem Login**
```php
// modules/auth/login.php
- Buat form login sederhana
- Session management
- Validasi username: admin, password: 12345
- Redirect ke dashboard setelah login
```

## **4. Buat Router System**
```php
// index.php
- Handle parameter `?page=`
- Session check untuk authentication
- Include file berdasarkan routing
- Public pages: login dan logout
```

## **5. Buat Template Views**
```php
// views/header.php
- Struktur HTML head
- Navigation menu
- CSS includes

// views/footer.php  
- Copyright info
- JavaScript includes
- Penutup HTML
```

## **6. Implementasi CRUD Data Barang**

### **A. List Data (Read)**
```php
// modules/user/list.php
- Query SELECT * FROM data_barang
- Tampilkan dalam tabel HTML
- Tombol Edit & Hapus
- Format harga dengan number_format()
```

### **B. Tambah Data (Create)**
```php
// modules/user/add.php
- Form input: nama, kategori, harga_jual, harga_beli, stok
- Upload gambar dengan move_uploaded_file()
- INSERT data ke database
- Redirect ke list setelah berhasil
```

### **C. Edit Data (Update)**
```php
// modules/user/edit.php
- Ambil data lama berdasarkan ID
- Pre-fill form dengan data existing
- Update data dengan query UPDATE
- Handle upload gambar baru (optional)
```

### **D. Hapus Data (Delete)**
```php
// modules/user/delete.php
- Hapus data berdasarkan ID
- Juga hapus file gambar dari folder uploads
- Redirect ke list setelah berhasil
```

## **7. Buat Dashboard**
```php
// views/dashboard.php
- Welcome message
- Statistik total barang
- Quick actions (tambah barang, lihat data)
```

## **8. Styling dengan CSS**
```css
// assets/css/main.css
- Style untuk tabel, form, navigation
- Responsive design
- Warna dan layout yang rapi
```

## **9. Testing & Debugging**
```
- Test semua fitur: login, logout, CRUD
- Fix error path dan include
- Test upload gambar
- Validasi form input
```

## **10. Screenshot & Dokumentasi**
<img width="1366" height="676" alt="Screenshot (1254)" src="https://github.com/user-attachments/assets/989ee8b6-a792-4c3a-bbc4-731f9b5522e9" />

<img width="1366" height="671" alt="Screenshot (1260)" src="https://github.com/user-attachments/assets/fd4f135c-03a4-4a27-ad84-22a012450ca3" />

<img width="1366" height="673" alt="Screenshot (1252)" src="https://github.com/user-attachments/assets/748a6eaa-b503-4545-b150-5939426dee61" />

<img width="1366" height="675" alt="Screenshot (1257)" src="https://github.com/user-attachments/assets/efc3f2b8-b37c-40fb-a7b9-7dcb6d00acae" />

<img width="1366" height="677" alt="Screenshot (1259)" src="https://github.com/user-attachments/assets/8250e5ca-af94-423c-935a-46df7263bf96" />


