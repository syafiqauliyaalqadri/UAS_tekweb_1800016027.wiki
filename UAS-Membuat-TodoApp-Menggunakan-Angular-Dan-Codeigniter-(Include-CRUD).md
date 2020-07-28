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