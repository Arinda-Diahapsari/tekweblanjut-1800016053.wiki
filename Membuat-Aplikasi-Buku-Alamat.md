Kita akan membuat aplikasi buku alamat dengan memenuhi syarat fungsional dasar CRUD(Create, Read, Update, Delete). Aplikasi ini akan dapat terhubung dengan data yang tersedia dalam server melalui aplikasi PHP. Agar dapat membuat aplikasi ini kita harus menggunakan Angular dan Nodejs dan jangan lupa menghidupkan xampp.

langkah-langkah membuat aplikasi buku alamat :

**1. Install NodeJs dan Angular terlebih dahulu.**

**2. Setelah itu bukalah command propt lalu buatlah project baru dengan perintah ng new buku-alamat. Maka akan muncul output would you like to add angular routing(y/N) kemudian pilihlah Y. maka hasilnya akan seperti gambar dibawah ini.**
![image](https://user-images.githubusercontent.com/62322498/80102374-d600f200-859c-11ea-9be2-81407c705ddf.png)


**3. Kita masuk ke project yang sudah kita buat dengan perintah cd buku-alamat, setelah berhasil masuk ke project kita masukkan perintah ng serve. jika sudah berhasil maka akan muncul alamat localhost:4200. localhost:4200 ini menunjukkan bahwa sistem angular membuat server portable yang diakses pada alamat domain localhost dengan port 4200.**
![image](https://user-images.githubusercontent.com/62322498/80102492-fcbf2880-859c-11ea-9c8b-148abc0e6306.png)

![image](https://user-images.githubusercontent.com/62322498/80102541-17919d00-859d-11ea-9f62-423da791fcda.png)

**4. Gunakan Material Desain sebagai Framework UI, Material desain dapat diakses melalui http://material.angular.io. Lalu integrasi MD ke dalam project Angular gunakan perintah seperti gambar dibawah ini.**
![image](https://user-images.githubusercontent.com/62322498/80103111-e9608d00-859d-11ea-96fa-3e24c2d25db4.png)

# 5. Memasang komponen UI kedalam aplikasi langkah-langkahnya sebagai berikut.
* Masukkan modul komponen Material Desain ke dalam app.module.ts setelah itu import modul material desain seperti contoh berikut ini.
![image](https://user-images.githubusercontent.com/62322498/80103135-f1203180-859d-11ea-8ab0-da1c1e21af22.png)

* Setelah itu masukkan komponen MD kedalam file app.component.html. Hapus semua kode yang ada di dalam file tersebut lalu ganti dengan komponen toolbar berikut ini.
![image](https://user-images.githubusercontent.com/62322498/80103169-fd0bf380-859d-11ea-85fe-9a4f6a4d79b1.png)

* Lalu masukkan kode CSS pada file app.component.css.
![image](https://user-images.githubusercontent.com/62322498/80103191-072df200-859e-11ea-831a-fddba68da0a1.png)

* Tambahkan modul komponen Button, Card, list, dan Icon pada app.module.ts lalu buatlah List menu, List menu ini merupakan Material Desain untuk menampilkan daftar menu untuk tampilan popup. Menu ini akan menampilkan DETAIL, EDIT, dan DELETE.untuk referensinya dapat diakses pada https://material.angular.io/components/menu/examples. Setelah itu tambahkan menu pada list dengan menambahkan kode HTML pada file app.component.html. Caranya seperti dibawah ini:
![image](https://user-images.githubusercontent.com/62322498/80106492-22036500-85a4-11ea-9714-5a7a2ec52e00.png)

* Tambahkan button dan buatlah desain card pada app.component.html.
![image](https://user-images.githubusercontent.com/62322498/80116154-cfc84100-85af-11ea-9a3e-0cc46def04e8.png)

* Bukalah file app.component.css lalu tambahkan kode seperti dibawah ini.
![image](https://user-images.githubusercontent.com/62322498/80116215-e4a4d480-85af-11ea-8e35-1f78ea59dd8e.png)

# 6. Buatlah Dialog Penambahan Alamat, caranya seperti dibawah ini:
* Tambahkan modul MatDialog, MatFormField, dan MatInput pada file app.module.ts.
![image](https://user-images.githubusercontent.com/62322498/80116245-eec6d300-85af-11ea-9fa5-be8cd5fdda02.png)

* Setelah itu buatlah Component baru dengan menggunakan perintah ng generate component tambah-alamat. maka akan secara otomatis kode baru muncul pada file app.module.ts.
![image](https://user-images.githubusercontent.com/62322498/80116785-96dc9c00-85b0-11ea-8920-a440cc02ec19.png)

* Membuat desain HTML untuk menambahkan alamat baru dan tambahkan kode pada file tambah-alamat/tambah-alamat.component.html.
![image](https://user-images.githubusercontent.com/62322498/80116864-ab209900-85b0-11ea-82c6-b85e9c624b5e.png)

* Tambahkan kode pada app.component.ts.
![image](https://user-images.githubusercontent.com/62322498/80117924-f7200d80-85b1-11ea-8e27-b163d120398d.png)

* Lalu pada file app.component.html tambahkan kode seperti dibawah ini.
![image](https://user-images.githubusercontent.com/62322498/80116930-bbd10f00-85b0-11ea-8880-4ac146aab51c.png)

# 7. Membuat Dialog Detail Alamat, langkah-langkahnya seperti dibawah ini:
* Masuk ke command prompt lalu tulis perintah ng generate component detail-alamat.
![image](https://user-images.githubusercontent.com/62322498/80116958-c7243a80-85b0-11ea-991c-3f54518fce46.png)

* Lalu pada file detail-alamat.component.html masukkan kode HTML.
![image](https://user-images.githubusercontent.com/62322498/80118735-081d4e80-85b3-11ea-93ed-6b4e97d8bd31.png)

* Pada file app.module.ts tambahkan komponen DetailAlamatComponent pada EntryComponents.
![image](https://user-images.githubusercontent.com/62322498/80118825-1f5c3c00-85b3-11ea-9945-e2b0a6a54458.png)

* Pada file app.component.ts tambahkan komponen DetailAlamatComponent.
![image](https://user-images.githubusercontent.com/62322498/80119700-3e0f0280-85b4-11ea-8f5c-5c9b4a48dcd1.png)

* Pada file app.component.html panggil fungsi detailAlamat().
![image](https://user-images.githubusercontent.com/62322498/80118896-34d16600-85b3-11ea-982a-d430db36d879.png)

# 8. Membuat Dialog Konfirmasi Hapus Data dengan cara seperti berikut ini:
* Membuat komponen dialog-konfirmasi dengan perintah ng generate component dialog-konfirmasi.

![image](https://user-images.githubusercontent.com/62322498/80119025-5d596000-85b3-11ea-9c9f-185110443c4e.png)

* Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts:
![image](https://user-images.githubusercontent.com/62322498/80120189-d73e1900-85b4-11ea-8155-4d8df38fd87f.png)

* Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
![image](https://user-images.githubusercontent.com/62322498/80120775-b0ccad80-85b5-11ea-9f1f-b50f6325f773.png)

* Pada file dialog-konfirmas/dialog-konfirmasi.html tambahkan kode HTML.
![image](https://user-images.githubusercontent.com/62322498/80122343-9d224680-85b7-11ea-9559-04402dc3ff62.png)

* Menambahkan fungsi konfrimasi() pada dialog konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya,hapus.
![image](https://user-images.githubusercontent.com/62322498/80122382-aca18f80-85b7-11ea-9c72-238ae9fade9a.png)

# 9. Membuat API menggunakan Codeigniter, caranya seperti dibawah ini:
* Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3 .
* Ekstraks file dan pindahkan ke folder htdocs pada XAMPP. lalu ubah nama folder menjadi rest-api.
![image](https://user-images.githubusercontent.com/62322498/80122868-5254fe80-85b8-11ea-8e9b-3ee5b01e1a65.png)

* Isi filenya seperti dibawah ini.
![image](https://user-images.githubusercontent.com/62322498/80123003-829c9d00-85b8-11ea-85b3-98b8d2daebf0.png)

# 10. Mengatur Koneksi HTTP Angular, lakukan dengan cara berikut ini :
* Memasang modul HTTP pada app.module.ts
![image](https://user-images.githubusercontent.com/62322498/80123286-dc04cc00-85b8-11ea-9a89-1730ab3abb74.png)

* Membuat api.service.ts dengan masukkan perintah ng g service api pada commant prompt. Lalu secara otomatis ada dua file yaitu api.service.spec.ts dan api.service.ts yang ada dalam folder project kita.
![image](https://user-images.githubusercontent.com/62322498/80123333-f048c900-85b8-11ea-8cff-43800f14436e.png)

* Update kode pada file dan membuat fungsi api.service.ts
![image](https://user-images.githubusercontent.com/62322498/80123348-f8a10400-85b8-11ea-9a74-3b2522fec022.png)
* Jalankan aplikasi Angular.
![image](https://user-images.githubusercontent.com/62322498/80123625-57667d80-85b9-11ea-9c0c-cea9745110d8.png)

# 11. Menampilkan Data Server. Namun sebelumnya harus menyediakan data pada API, caranya sebagai berikut:
* Pertama, buatlah data dummy pada Mysql database. Lalu buka aplikasi Phpmyadmin melalui browser dengan localhost/phpmyadmin.
![image](https://user-images.githubusercontent.com/62322498/80123653-63ead600-85b9-11ea-98e5-b29360c14aad.png)

* Buat data dengan kode sql seperti diberikut ini INSERT INTO `alamat`(`id`, `Nama`, `Hp`, `Email`, `Alamat`, `Kota`, `Provinsi`, `Kodepos`) VALUES (NULL, 'Arinda', '081389000', 'arin@gmail.com', 'Jl. jalan No. 8 belitang', 'Sumsel', 'Sumsel','23456');
![image](https://user-images.githubusercontent.com/62322498/80123675-6c431100-85b9-11ea-8034-449aebed30ff.png)

* Setelah itu buka file application/config/database.php dan isikan buku_alamat (nama data sql yang telah dibuat sebelumnya)pada database.
![image](https://user-images.githubusercontent.com/62322498/80124062-e5daff00-85b9-11ea-90ed-5fd96695e077.png)

* Buka file application/controllers/Api.php.
![image](https://user-images.githubusercontent.com/62322498/80124095-ef646700-85b9-11ea-99f5-9452741f91ae.png)

# 12. Menambahkan, menampilkan, memperbarui dan menghapus data.
* Buka file api.service.ts dan masukkan kode seperti dibawah ini:
![image](https://user-images.githubusercontent.com/62322498/80124116-f68b7500-85b9-11ea-9cd9-3b559c59af0d.png)

* Edit app.component.ts

![image](https://user-images.githubusercontent.com/62322498/80124403-6bf74580-85ba-11ea-9f64-0263d77805d0.png)

* Pada app.component.html masukkan kode seperti dibawah ini:
![image](https://user-images.githubusercontent.com/62322498/80124430-76b1da80-85ba-11ea-9e04-9f9b68b0b097.png)

* Tambahkan kode pada file tambah-alamat.component.ts.
![image](https://user-images.githubusercontent.com/62322498/80124457-7dd8e880-85ba-11ea-920c-8941c89affc2.png)

* Buka file tambah-alamat.component.html dan sesuaikan kode seperti dibawah ini:
![image](https://user-images.githubusercontent.com/62322498/80124744-ea53e780-85ba-11ea-88b1-5ef3d43f0114.png)

* Tambahkan modul Form pada app.module.ts
![image](https://user-images.githubusercontent.com/62322498/80124759-f17af580-85ba-11ea-94cf-96b69a636182.png)

* Buka file detail-alamat.component.ts dan masukkan kode seperti dibawah ini.
![image](https://user-images.githubusercontent.com/62322498/80124801-fd66b780-85ba-11ea-83f5-70021eb39363.png)

* Buka file detail-alamat.component.html dan masukkan kode seperti dibawah ini.
![image](https://user-images.githubusercontent.com/62322498/80125167-84b42b00-85bb-11ea-8d5c-b8a49ee3c4ef.png)

**13. Distribusikan Aplikasi ke Website semua fungsi CRUD pada aplikasi Angular sudah tersedia.Lalu jalankan perintah ng build --base-href ./**
![image](https://user-images.githubusercontent.com/62322498/80125196-8a117580-85bb-11ea-8aa5-a6236154a3a3.png)

**14. Maka akan menghasilkan folder dist pada proyek Angular. Setelah itu pindahkan folder buku-alamat ke xampp/htdocs.**
![image](https://user-images.githubusercontent.com/62322498/80125215-8f6ec000-85bb-11ea-9e6d-2b68caf87f5b.png)

* Maka hasilnya akan seperti ini.
![image](https://user-images.githubusercontent.com/62322498/80125241-985f9180-85bb-11ea-8454-96e395843585.png)

* Setelah itu push ke github
![image](https://user-images.githubusercontent.com/62322498/80125629-2176c880-85bc-11ea-86d0-f10b00a55103.png)


