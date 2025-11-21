
# 🚀 **Tugas pertemuan 9: Kustomisasi & Pengembangan**

### **Rifki Budiyanto — NPM 4523210094**

Dokumentasi ini berisi seluruh implementasi pada **Tugas 2** yang meliputi penambahan fitur baru, migrasi, role-based access, widget dashboard, serta kategori buku.

---

# 📸 **Dokumentasi Screenshot**

Tambahkan semua screenshot Anda pada bagian berikut:
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/1eb88467-9436-418b-96ae-4db7eb88c673" />
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/ffb30786-5c29-439c-a855-87463c5a22a0" />
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/c2793137-8ef0-4a88-b888-200949d0c3b5" />
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/46cf3e8e-303e-4d2d-be11-80d98e798d91" />
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/0a40b153-ae60-415c-a124-c42672120da5" />
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/c5719f5e-b969-45e0-bed4-8300f8d692d6" />
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/08a410e5-0dc4-4a35-b615-3941e152c626" />
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/1d84ed6d-cb83-4d23-9794-d20f15b89b4f" />
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/20b8fa1f-fbbd-43b4-b1f2-31560b5721d1" />
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/c35dc15e-245c-41ca-859a-1caad03abeba" />
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/51447523-e167-44b9-8fd3-f54393ef7a3c" />

---

## 🔐 **1. Admin Panel – Login Berhasil**

> *(tempel screenshot di sini)*
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/c1427c73-c6f9-4a4c-a9f3-75d33a8af862" />


---

## 📚 **2. List Books dengan Data Seed**

> *(tempel screenshot di sini)*
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/7925253e-ae70-4679-85ff-777c6847adbc" />


---

## ➕ **3. Form Create Book**

> *(tempel screenshot di sini)*
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/cc532a00-8347-40b8-aa43-4d3ba1f2c0b7" />


---

## 🔍 **4. Hasil Pencarian Book**

> *(tempel screenshot di sini)*
<img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/8befd8e9-1a2f-42e6-bfe3-33ca5845864a" />

---

## 🎯 **5. Filter Aktif pada List Books**

> *(tempel screenshot di sini)*
> <img width="1600" height="1034" alt="image" src="https://github.com/user-attachments/assets/f8daad15-efa6-40ae-bc3a-da591b1d4f06" />


---

# ✨ **Fitur yang Dikembangkan**

## 📝 **Penambahan Field Description pada Book**

Field baru `description` ditambahkan ke tabel books dan ditampilkan pada form dengan komponen Textarea. Factory otomatis menghasilkan paragraf dummy.

---

## 👥 **Role-Based Access Control (RBAC)**

Setiap user kini memiliki role yang menentukan akses:

| Role       | Hak Akses                                |
| ---------- | ---------------------------------------- |
| **Admin**  | Full access (create, edit, view, delete) |
| **Staff**  | Create, edit, view                       |
| **Viewer** | View only                                |

BookPolicy diperbarui untuk mengatur pembatasan ini.

Seeder dibuat untuk membuat 3 user berbeda setiap role.

---

## 📊 **Widget Dashboard**

Dashboard kini menampilkan widget meliputi:

* Total keseluruhan buku
* Total penulis
* Grafik perbandingan buku **available vs borrowed**

Widget membantu admin memantau data secara visual.

---

## 🏷️ **Kategori Buku**

Fitur kategori memungkinkan:

* Penambahan model Category
* Relasi many-to-many dengan Book
* Pemilihan banyak kategori melalui form (multiple select)

---

# 🗂️ Struktur Proyek

```
app/
 ├── Models/
 ├── Policies/
database/
 ├── migrations/
 ├── seeders/
resources/
 └── Filament/
      ├── Resources/
      └── Widgets/
```

---

# ▶️ **Cara Menjalankan**

```bash
php artisan migrate
php artisan db:seed --class=UserRoleSeeder
```

Setelah itu, login menggunakan akun yang tersedia pada seeder.

---

# 🎉 Penutup

Semua fitur telah diimplementasikan sesuai instruksi dan terintegrasi ke dalam aplikasi berbasis Filament. Jika Anda ingin menambahkan **preview design**, **diagram alur**, atau **badge-style** README, tinggal bilang saja — saya bisa buatkan versi aesthetic atau dark theme.
