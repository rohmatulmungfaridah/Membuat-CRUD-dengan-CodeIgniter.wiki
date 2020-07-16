sebelumnya kita membuat form login, sekarang kita akan lanjutkan untuk membuat halaman user yang di dalamnya memuat CRUD(Create, Read, Update, Delete). Kita akan menggunakan database yang sebelumnya sudah kita buat di tutorial form login. Untuk tampilan dari halaman user akan memuat tombol untuk tambah data, edit, delete, dan logout, kemudian apabila tombol delete di klik akan menampilkan dialog konfirmasi sebelum data dihapus.
**1. Fungsi untuk menampilkan Data**

Membuat fungsi untuk menampilkan data. Membuat fungsi untuk menampilkan data yang ada di database. Kita buka model M_user kemudian tambahkan fungsi get_user seperti gambar.
<img width="301" alt="1 1" src="https://user-images.githubusercontent.com/62323333/87697444-48f4c000-c7bc-11ea-877a-216e19eb454c.png">

**2. Membuat Controller User**

Selanjutnya buat controller untuk menampilkan view, buat dengan nama User, kemudian tambahkan kodenya
<img width="395" alt="2" src="https://user-images.githubusercontent.com/62323333/87697868-e5b75d80-c7bc-11ea-9031-4d575f14c3f3.png">

**3. Membuat Halaman User View**

Lalu membuat halaman untuk menampilkan datanya, di folder Views buatlah file dengan nama user_views tambahkan kodenya
<img width="960" alt="3 1" src="https://user-images.githubusercontent.com/62323333/87698410-a3dae700-c7bd-11ea-875b-fae27f44e6d6.png">
<img width="960" alt="3 2" src="https://user-images.githubusercontent.com/62323333/87698418-a5a4aa80-c7bd-11ea-98ee-448013eec860.png">
<img width="960" alt="3 3" src="https://user-images.githubusercontent.com/62323333/87698421-a6d5d780-c7bd-11ea-90b9-6e395f03ad89.png">

Kode diatas menggunakan Framework Bootstrap untuk menyusun halaman, lalu disitu sudah menambahkan button tambah data, edit, log out dan delete. 
Kemudian kita menambahkan fungsi pada kode javascript untuk memunculkan dialog konfirmasi apabila menekan button hapus.

kemudian pada kode ini.
<img width="440" alt="3 4" src="https://user-images.githubusercontent.com/62323333/87698878-485d2900-c7be-11ea-9c73-d9be5fb3ee02.png">

Fungsi Hapus Data dengan parameter id yang akan dikirim ke dalam button delete. Jika button delete di klik maka akan muncul dialog konfirmasi.

**4. Membuat Halaman Tambah Data**

Sama seperti sebelumnya kita akan membuat view untuk menampilkan form tambah data, kita juga menggunakan bootstrap disini. Oke tambahkan kode berikut ini.
![4 1 1](https://user-images.githubusercontent.com/62323333/87706068-18ffe980-c7c9-11ea-9572-a312d5fd9f7e.png)


Perhatikan atribut Form action="/user/save" method"POST" yang artinya ketika tombol save di klik maka akan diarahkan dengan controller user dan memanggil fungsi save yang akan kita buat nanti dan juga menggunakan method POST untuk mengirim data.

**5. Membuat Halaman Edit Data**

Sama seperti sebelumnya kita buat file di dalam folder Views untuk menampilkan view edit data, tambahkan kode berikut ini.
![5 1 1](https://user-images.githubusercontent.com/62323333/87706300-7c8a1700-c7c9-11ea-90f4-f85668bad193.png)

Terdapat atribut action="/user/updateData" method="POST" pada formnya yang mengarah ke controller user dan fungsi update Data yang akan kita buat, lalu untuk mengirim data kembali kita menggunakan method POST.

**6. Membuat fungsi pada data pada model, Membuat fungsi untuk menghapus data pada model, Membuat fungsi untuk update**

buka model yang sudah kita buat tadi yaitu M_user, kemudian disini kita akan membuat fungsi saveUser untuk menyimpan data user,embuat fungsi untuk menghapus data pada model, Membuat fungsi untuk update. Kita menggunakan query builder CI 4 seperti berikut, tambahkan kode ini.
![6 1 0](https://user-images.githubusercontent.com/62323333/87707404-3f268900-c7cb-11ea-9577-93e8d89675e2.png)

**7. Membuat fungsi tambah data, Membuat fungsi Delete, Membuat fungsi edit dan update data**

Masuk kedalam controller user kemudian tambahkan fungsi berikut. Pada fungsi kita arahkan dulu ke halaman view tambah data, kemudian apabila tombol save di klik, maka akan mengambil inputan dari form dan memanggil fungsi saveUser untuk menyimpan datanya ke database.
Masih di dalam controller, kita buat fungsi delete untuk menghapus data apabila tombol delete di klik pada halaman user yang tadi sudah kita arahkan.
Kemudian kita buat fungsi lagi di dalam controller user untuk edit dan hapus data, tambahkan kode berikut.
Ketika tombol edit di klik pada halaman user maka akan mengarah ke halaman edit user dengan membawa parameter id, kemudian setelah data di update akan redirect kembali ke halaman user.
![6 1 1](https://user-images.githubusercontent.com/62323333/87706681-1ea9ff00-c7ca-11ea-8815-e384538a69e8.png)

**8. Redirect dari login ke user**
Terakhir kita akan redirect ke halaman user apabila berhasil login, kita hanya tinggal mengganti viewnya saja ketika login berhasil.
<img width="185" alt="8" src="https://user-images.githubusercontent.com/62323333/87704594-d9d09900-c7c6-11ea-80b1-c05417907b03.png">

**9. hasil output tampilan login**
<img width="960" alt="tampilan login" src="https://user-images.githubusercontent.com/62323333/87704618-e228d400-c7c6-11ea-9806-6843f25f11f6.png">

**10. hasil output tampilan setelah login **
<img width="960" alt="tampilan setelah login" src="https://user-images.githubusercontent.com/62323333/87704626-e3f29780-c7c6-11ea-8070-5ca90f431f49.png">

**11. tampilan tambah data **
![tambah data](https://user-images.githubusercontent.com/62323333/87708100-66ca2100-c7cc-11ea-92b5-7d00d85306e5.png)

**12. hasil output tampilan tambah data setelah di save **
![setelah tambah data](https://user-images.githubusercontent.com/62323333/87708106-6762b780-c7cc-11ea-9017-c78683e75202.png)

**13. hasil konfigurasi delete**
![delete](https://user-images.githubusercontent.com/62323333/87708092-65005d80-c7cc-11ea-8080-5a418dd16bdb.png)

**14. edit data dan output hasil edit data**
![edit data](https://user-images.githubusercontent.com/62323333/87708719-58c8d000-c7cd-11ea-8ee5-29e8c2ad2174.png)
![hasil edit](https://user-images.githubusercontent.com/62323333/87708723-5a929380-c7cd-11ea-9dfd-66fede2e0faa.png)





