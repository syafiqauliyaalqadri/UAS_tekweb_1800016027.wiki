**Assalamualaikum Warahmatullahi Wabarakatuh**, pada kesempatan yang baik ini saya akan membuat sebuah dokumentasi mengenai pembuatan web app menggunakan angular + codeiginter 4 yang di dalamnya memuat operasi CRUD.

disini saya akan membuatnya dengan tema todoApp. Halaman yang akan dibuat adalah login dan todo, jadi user akan login terlebih dahulu dengan username dan password yang sudah ditentukan kemudian baru bisa masuk dan mengakses crud todoApp.

beberapa bagian project agar lebih mudah untuk dikerjakan:
* Membuat front end (angular)
* Membuat back end (codeigniter)
* Integrasi front end dan back end

_let's start..._

# **Bagian 1 membuat front end (angular)**
Untuk membuat front end kita mulai dari membuat beberapa halaman/component pada angular kemudian membuat tampilan atau UI desainnya.
### 1. Membuat component login dan todo
Komponen yang kita buat ini digunakan sebagai halaman utama aplikasi, untuk membuatnya masuk ke folder project, kemudian ketikkan perintah berikut:

![1](https://user-images.githubusercontent.com/62331636/88667689-4bd4a680-d114-11ea-8b7d-70938c99ed05.PNG)

Maka akan tercipta dua buah folder untuk komponen login dan todo.

![2](https://user-images.githubusercontent.com/62331636/88667694-4e370080-d114-11ea-9eba-cc7819076ca0.png)
![3](https://user-images.githubusercontent.com/62331636/88667696-4ecf9700-d114-11ea-8d85-202a4fe5fa87.png)

### 2. Menginstall material desain
Untuk membuat tampilan dari aplikasi, disini saya menggunakan material desain dari google. Untuk menggunakannya kita perlu menginstallnya dulu dengan perintah berikut:

![4](https://user-images.githubusercontent.com/62331636/88667700-4f682d80-d114-11ea-94f2-33cdf6deb294.PNG)

Kemudian buat folder material di dalam folder app, lalu di folder material tersebut kita buat sebuah file dengan nama material.ts untuk memasukkan beberapa komponen material angular, sesuaikan menjadi seperti ini.

![5](https://user-images.githubusercontent.com/62331636/88667703-50995a80-d114-11ea-8db4-4d3399ac2c1f.PNG)

![5a](https://user-images.githubusercontent.com/62331636/88667747-5e4ee000-d114-11ea-886f-eacc509264bc.PNG)

![5b](https://user-images.githubusercontent.com/62331636/88667752-60b13a00-d114-11ea-9a98-297f884392f0.PNG)

Kemudian buka app.module.ts dan tambahkan module material desain yang sudah kita buat.

![6](https://user-images.githubusercontent.com/62331636/88667755-6149d080-d114-11ea-9e1c-81b3d70f32db.PNG)

Selengkapnya tentang material desain angular bisa dibaca di dokumentasi resminya https://material.angular.io/

### 3. Mengatur routing

Untuk memudahkan navigasi antar halaman maka kita perlu untuk mengatur routingnya.

Buka app-routing.module.ts kemudian import LoginComponent dan TodoComponent lalu tambahkan objek route di dalam Routes sehingga menjadi seperti ini.

![7](https://user-images.githubusercontent.com/62331636/88667759-61e26700-d114-11ea-9677-6383da40dda4.PNG)

![7a](https://user-images.githubusercontent.com/62331636/88667762-627afd80-d114-11ea-8d7d-f5acd70e6181.PNG)

Jadi ketika path nya kosong misal localhost, maka akan redirect otomatis ke localhost/login.

### 4. Membuat desain UI halaman utama
Nah, dibagian ini saya akan membuat desain tampilan untuk halaman utama, login, dan juga todo.

Pertama buka app.component.html hapus semua kode yang ada kemudian tambahkan sebuah toolbar.

![8](https://user-images.githubusercontent.com/62331636/88667767-63139400-d114-11ea-974f-86596173c8d6.PNG)

router-outlet kita gunakan untuk menampung atau menampilkan halaman yang sudah kita routing.

Lanjut ke file login.component.html kita akan membuat tampilan form login sederhana, kodenya adalah berikut.

![9](https://user-images.githubusercontent.com/62331636/88667770-63ac2a80-d114-11ea-8981-15abdcb8a511.PNG)

Jangan lupa tambahkan css pada login.component.css dengan kode css berikut.

![10](https://user-images.githubusercontent.com/62331636/88667776-64dd5780-d114-11ea-9038-a338ae6f481f.PNG)

Ohiya, penting jangan lupa untuk menambahkan form module ke dalam app.module.ts supaya bisa memproses inputan pada form.

![11](https://user-images.githubusercontent.com/62331636/88667780-6575ee00-d114-11ea-85f0-458bdcc021da.PNG)

Selanjutnya buka file login.component.ts disini kita akan menambahkan data dan fungsi untuk login ke aplikasi todo, kita pakai logika if disini, dan ini kita buat sementara saja sebelum nantinya kita masuk ke bagain backend dan database, oke sesuaikan kodenya seperti ini.

![12](https://user-images.githubusercontent.com/62331636/88667783-660e8480-d114-11ea-8609-2543379097fe.PNG)

Sekarang tampilan halaman login menjadi seperti ini.

![13](https://user-images.githubusercontent.com/62331636/88667788-673fb180-d114-11ea-87a5-ce521dd4c534.png)

Kemudian kita lanjut mengatur tampilan halaman todo, buka todo.component.html kemudian tambahkan kode html berikut.

![14](https://user-images.githubusercontent.com/62331636/88667792-67d84800-d114-11ea-8d61-393b032fa681.PNG)

![14a](https://user-images.githubusercontent.com/62331636/88667799-6870de80-d114-11ea-8424-b2e2dad9ebae.PNG)

Jangan lupa tambahkan css pada todo.component.css

![15](https://user-images.githubusercontent.com/62331636/88667801-69097500-d114-11ea-8c1c-74b9b6012367.PNG)

Maka hasilnya akan seperti ini

![16](https://user-images.githubusercontent.com/62331636/88667803-69a20b80-d114-11ea-9180-0a17f19d1f20.png)

Selanjutnya kita akan membuat dialog untuk menambahkan data / kegiatan. Saya menggunakan komponen dialog material desain.

Sebelumnya buat dulu komponen baru untuk tambah data, ketikka perintah berikut.

![17](https://user-images.githubusercontent.com/62331636/88667806-6ad33880-d114-11ea-92a5-d989b59ff0c7.PNG)

Setelah terbentuk filenya, buka tambah-data.component.html dan tambahkan kode berikut untuk mengatur tampilannya.

![18](https://user-images.githubusercontent.com/62331636/88667808-6b6bcf00-d114-11ea-8d79-20babed22bbc.PNG)

Karena kita akan menampilkan dialog, maka buka app.module.ts dan tambahkan entryComponents berikut.

![19](https://user-images.githubusercontent.com/62331636/88667809-6c046580-d114-11ea-8710-2012077d8aff.PNG)

Next, pada todo.component.ts tambahkan kode berikut.

![20](https://user-images.githubusercontent.com/62331636/88667813-6c9cfc00-d114-11ea-8ec4-bb833389ced8.PNG)

![20a](https://user-images.githubusercontent.com/62331636/88667816-6d359280-d114-11ea-848f-72af485f1f8a.PNG)

Fungsi buatKegiatan() berfungsi untuk menampilkan dialog tambah-data yang sudah kita buat, sehingga tampilannya menjadi seperti ini.

![21](https://user-images.githubusercontent.com/62331636/88667820-6dce2900-d114-11ea-88d3-0b8d9a3303d6.png)

# Bagian 2 membuat back end (codeigniter 4)

### 5. Install codeigniter 4
Pertama download dulu coigniter 4 di https://codeigniter.com/download

Kemudian extract hasil download tersebut dan ganti nama foldernya menjadi ci4_restApi

Silahkan buka project rest api tersebut ke dalam kode editor favorit kalian. Untuk menjalankan project codeigniter, masuk dulu ke folder projectnya lalu klik kanan open terminal or cmd dan ketikkan perintah php spark serve

Jangan lupa untuk mengganti CI_ENVIRONMENT = production menjadi CI_ENVIRONMENT = development pada file .env (jika namanya env ubah menjadi .env)

Untuk lebih jelasnya saya pernah membuat video instalasi, bisa diliat pada Cara Install Codeigniter 4

### 6. Koneksi ke database

Sebelumnya silahkan buat databasenya terlebih dahulu, disini saya membuat database dengan nama rest_ci4 lalu di dalamnya saya buat sebuah tabel dengan nama todo yang memiliki 4 kolom(id[auto increment], judul, deskripsi, jadwal_selesai) jangan lupa juga untuk isi datanya.

![22](https://user-images.githubusercontent.com/62331636/88667824-6e66bf80-d114-11ea-9893-845fdb63f7f2.png)

Kemudian buka file .env dan cari bagian database lalu uncomment dan sesuaikan menjadi seperti ini.

![23](https://user-images.githubusercontent.com/62331636/88667826-6eff5600-d114-11ea-904a-5c4321eca6b2.PNG)

Sesuaikan nama database kalian jika berbeda.

### 7. Membuat Model
Pada folder Models silahkan buat file baru dengan nama Mtodo.php kemudian isi dengan kode berikut

![24](https://user-images.githubusercontent.com/62331636/88667830-70308300-d114-11ea-9a1b-cbd2754bcba6.PNG)

Fungsi getTodo akan kita gunakan untuk mengambil data di dalam tabel, jika id nya kosong maka semua data akan ditampilkan, namun jika id nya ada maka akan ditampilkan data berdasarkan id.

### 8. Membuat controller
Pada folder Controllers buat sebuah file dengan nama Todo.php yang akan kita jadikan sebagai controllernya. Setelah itu sesuaikan kodenya menjadi seperti berikut.

![25](https://user-images.githubusercontent.com/62331636/88667834-70c91980-d114-11ea-932e-c40bb8e6d017.PNG)

![25a](https://user-images.githubusercontent.com/62331636/88667838-7161b000-d114-11ea-95ff-93fa003efb5f.PNG)

Disini kita menggunakan ResourceController sebagai parent dari controller yang memuat berbagai macam fungsi seperti edit, delete, dll. yang akan mempermudah kita dalam membuat CRUD.

Kemudian variabel $format bertugas untuk mengatur format data yang ditampilkan dalam hal ini adalaj JSON. Saya juga membuat objek $mtodo agar bisa mengakses fungsi yang ada di dalam model Mtodo.php.

### 9. Mengatur resources todo
Buka file Routes.php kemdudian tambahkan kode berikut ini dibawah $routes->get('/', 'Home::index'); sehingga menjadi seperti berikut.

![26](https://user-images.githubusercontent.com/62331636/88667841-71fa4680-d114-11ea-86e4-502291703ecf.PNG)

Kode diatas berfungsi untuk menangani resource controller.

### 10. Membuat fungsi tambah data
Buka file Mtodo.php dan tambahkan fungsi berikut ini.

![27](https://user-images.githubusercontent.com/62331636/88667843-7292dd00-d114-11ea-8b31-c311110005ad.PNG)

Fungsi insertData berfungsi untuk melakukan insert/menambah data ke dalam database.

Kemudian buka controller Todo.php dan tambahkan juga fungsi create untuk memanggil fungsi yang ada pada model sehingga bisa menambah data.

![28](https://user-images.githubusercontent.com/62331636/88667846-73c40a00-d114-11ea-843c-78b8eb3c6d15.PNG)

![28a](https://user-images.githubusercontent.com/62331636/88667848-745ca080-d114-11ea-83a0-2ed001f8ed7e.PNG)

### 11. Menambahkan fungsi show dan edit
Masih di controller Todo.php tambahkan kode berikut.

![29](https://user-images.githubusercontent.com/62331636/88667850-74f53700-d114-11ea-92a4-c1bda7c09460.PNG)

![29a](https://user-images.githubusercontent.com/62331636/88667854-76266400-d114-11ea-83b6-5c9522ca6bdb.PNG)

![29b](https://user-images.githubusercontent.com/62331636/88667857-76befa80-d114-11ea-973f-765c3c08beb3.PNG)

Kode diatas bergungsi untuk manampilkan detail dari data berdasarkan id.

### 12. Menambah fungsi update
Buka file model Mtodo.php kemudian tambahkan fungsi updateTodo untuk melakukan update pada data.

![30](https://user-images.githubusercontent.com/62331636/88667860-77579100-d114-11ea-9f05-3029eda28b5d.PNG)

Kemudian bukan file Todo.php dan tambahkan fungsi update berikut.

![31](https://user-images.githubusercontent.com/62331636/88667864-7888be00-d114-11ea-8936-d1813aca476a.PNG)

![31a](https://user-images.githubusercontent.com/62331636/88667866-79215480-d114-11ea-82f3-26ad7ecb1163.PNG)

jangan lupa simpan hasilnya.

### 13. Menambahkan fungsi delete
Terakhir kita tambahkan fungsi untuk menghapus data, buka Mtodo.php dan tambahkan fungsi deleteTodo berikut.

![32](https://user-images.githubusercontent.com/62331636/88667868-7a528180-d114-11ea-912b-f0f418949758.PNG)

Kemudian pada controllernya tambahkan fungsi delete.

![33](https://user-images.githubusercontent.com/62331636/88667870-7aeb1800-d114-11ea-9d1d-dd95c4e86294.PNG)

![33a](https://user-images.githubusercontent.com/62331636/88667871-7c1c4500-d114-11ea-94b4-0c5672dc4e2f.PNG)

### 14. Testing
Untuk mengecek apakah rest api yang sudah kita buat berjalan dengan baik, kita bisa cek menggunakan aplikasi postman. Jika belum punya silahkan download (https://www.postman.com/downloads/) kemudian install seperti biasa.

Setelah postman di install, silahkan buka.

Jangan lupa untuk menjalankan server CI terlebih dahulu dengan perintah php spark serve.

Kemudian tulisankan localhost:8080/todo dengan method GET, maka hasilnya akan seperti ini.

![35](https://user-images.githubusercontent.com/62331636/88667873-7cb4db80-d114-11ea-8061-a1160eb62723.png)
