1. Pengantar

![angular-JS-online-training-nareshit](https://user-images.githubusercontent.com/62317755/79688228-139d0c80-8277-11ea-83ed-7ca8bd2718ca.jpg)

- Skema Aplikasi

Skema aplikasi yang akan kita buat adalah seperti ditunjukkan pada gambar berikut ini:

![1d8645c628462c1c](https://user-images.githubusercontent.com/62317755/79688345-f1f05500-8277-11ea-9033-711bbf82e345.png)

- Mengapa Angular

Angular adalah sebuah platform untuk mengembangkan front–end dari sebuah aplikasi web yang berbasis open source. Platform ini dikembangkan oleh tim Google dan komunitas open source Angular. Platform ini menggunakan bahasa Typescript, sebuah pengembangan dari bahasa Javascript yang merupakan bahasa utama yang digunakan untuk web development. Angular sendiri merupakan platform yang dibangun untuk meningkatkan performa dari AngularJS.

2. Kebutuhan Sistem

Langkah selanjutnya melakukan persiapan untuk instalasi Angular adalah NodeJS.

3. Instalasi Angular

Angular tersedia dalam berbagai macam Sistem Operasi (SO) diantaranya Linux, Windows, dan Mac. Panduan teknis untuk instalasi Angular dapat disimak melalui website resmi https://angular.io
Berikut merupakan contoh Angular yang sudah kita instal pada Sistem operasi (SO) Windowns.'

![18](https://user-images.githubusercontent.com/62317755/79688594-6e376800-8279-11ea-93f5-43685c6e4b95.JPG)

![19](https://user-images.githubusercontent.com/62317755/79688453-a4c0b300-8278-11ea-8bce-ec1f5754b63b.JPG)

4. Memulai Angular

Kita akan membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs jika menggunakan Windows atau aplikasi Terminal jika menggunakan Linux. Tulislah perintah berikut:

ng new BUKU

 - Perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.

- Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.

Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini:

![8](https://user-images.githubusercontent.com/62317755/79688944-f3bc1780-827b-11ea-963c-a315cfa3ece7.JPG)

Pastikan perangkat Anda terhubung dengan jaringan internet saat membuat proyek Angular baru. Karna ada beberapa paket yang mengharuskan perangkat terhubung dengan jaringaninternet.

Perintah ng new BUKU akan menghasilkan folder baru bernama BUKU. Selanjutnya arahkan terminal kedalam folder yang baru yang anda buat. Jika Anda menggunakan sistem operasi linux cukup dengan membuka file explorer kemudian klik kanan dan pilih Terminal. 

Kemudian anda masuk kedalam folder aplikasi Angular tulislah perintah ng serve di  command line (cmd).

seperti pada gambar beriku:


![9](https://user-images.githubusercontent.com/62317755/79689201-7396b180-827d-11ea-9116-2de616ced4a1.JPG)

Tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.

- Struktur File Angular

kita harus memahami struktur file pada Angular itu apa saja. Struktur file pada Angular adalah sebagai berikut:

![10](https://user-images.githubusercontent.com/62317755/79689643-629b6f80-8280-11ea-9dcf-ee6f5cc45f1b.JPG)

File utama yang terdapat pada folder app. Folder tersebut berisi beberapa file diantaranya:

![11](https://user-images.githubusercontent.com/62317755/79689831-8612ea00-8281-11ea-858a-ebfe34e53ef5.JPG)

- app-routing-module.ts untuk mengatur navigasi.
- app.component.css untuk membuat style desain user interface
- app.component.html untuk membuat desain user interface.
- app.component.spec.ts
- app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
- app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

5. Memasang Template

![12](https://user-images.githubusercontent.com/62317755/79689989-64fec900-8282-11ea-8e1b-08807905158b.JPG)

Material desain template dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut sebagai berikutr:

ng add @angular/material

- Menerapkan Template dalam Aplikasi
Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:

- Memasukkan modul komponen Material Desain kedalam modul app.module.ts
Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:

![13](https://user-images.githubusercontent.com/62317755/79690321-0fc3b700-8284-11ea-8461-ebb403a3d9a0.JPG)

- Memasukkan komponen desain pada app.component.html

![14](https://user-images.githubusercontent.com/62317755/79690480-c758c900-8284-11ea-911f-413df1a42198.JPG)

6. Membuat Desain UI

Desain User Interface (UI) yang akan kita buat adalah seperti pada gambar berikut:

![WhatsApp Image 2020-04-07 at 17 20 27](https://user-images.githubusercontent.com/62317755/79690666-c07e8600-8285-11ea-8ff1-feff3464d1b9.jpeg)

Dalam Pembuatan desain UI seperti tampilan diatas adalah menggunakan komponen-komponen pada Material Desain. Alur aktivitas yang akan kita buat adalah sebagai berikut:

- Pengguna menekan tombol Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data alamat.
- Setiap daftar alamat berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail alamat. Menu Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.

7. Membuat Toolbar

Modul komponen toolbar sudah kita lakukan pada tahap sebelum tadi. Selanjutnya kita akan menambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah-langkah berikut ini:

- Tambahkan CSS pada file app.component.css dengan kode berikut ini:

![15](https://user-images.githubusercontent.com/62317755/79690836-ccb71300-8286-11ea-96b0-437b2015a096.JPG)

- Tambahkan modul komponen Button pada app.module.ts

![16](https://user-images.githubusercontent.com/62317755/79691184-456a9f00-8288-11ea-8be2-63307a09f115.JPG)

- Tambahkan button pada app.component.html didalam Toolbar.

![17](https://user-images.githubusercontent.com/62317755/79691340-291b3200-8289-11ea-898a-e8d30dd6e8e5.JPG)

8. Membuat Card Daftar Alamat
Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.

- Memasukkan komponen Card, List, dan Icon kedalam app.module.ts

![18](https://user-images.githubusercontent.com/62317755/79691773-916b1300-828b-11ea-8229-7608b7c845b0.JPG)

- Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.

![19](https://user-images.githubusercontent.com/62317755/79691873-1bb37700-828c-11ea-9ad4-005b657ae326.JPG)

- Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

![20](https://user-images.githubusercontent.com/62317755/79691905-48678e80-828c-11ea-9dd6-804c1fba3f2c.JPG)

- Membuat List Menu

Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. 

![21](https://user-images.githubusercontent.com/62317755/79692031-07bc4500-828d-11ea-99c5-04c3cae2a45a.JPG)

- Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini:
Pada app.module.ts

![22](https://user-images.githubusercontent.com/62317755/79692101-7f8a6f80-828d-11ea-8cf3-95ffeac28089.JPG)

Pada app.component.html

![23](https://user-images.githubusercontent.com/62317755/79692188-fa538a80-828d-11ea-9099-d5b73166869f.JPG)

9. Dialog Penambahan Alamat
Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti pada gambar berikut:

![24](https://user-images.githubusercontent.com/62317755/79692277-67ffb680-828e-11ea-9186-25ec5c4f495e.JPG)

Untuk menambahkan dialog perhatikan langkah-langkah berikut:

- Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts

![25](https://user-images.githubusercontent.com/62317755/79692542-f7599980-828f-11ea-8b4d-ca260b5ccff0.JPG)

- Membuat Component baru untuk membuat desain dialog. Melalui terminal dengan cara menuliskan perintah sebagai berikut.

ng generate component tambah-alamat
![1](https://user-images.githubusercontent.com/62317755/79692601-4d2e4180-8290-11ea-9e07-fc64b9260aed.JPG)

- Secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:

![26](https://user-images.githubusercontent.com/62317755/79692841-96cb5c00-8291-11ea-9fef-ee3ea952919c.JPG)

- Kemudian komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.

![27](https://user-images.githubusercontent.com/62317755/79692991-646e2e80-8292-11ea-9bf2-85fd5767f08d.JPG)

- Kemudian membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:

![28](https://user-images.githubusercontent.com/62317755/79693069-cd55a680-8292-11ea-838d-a2d87cbb649e.JPG)

- Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.

![29](https://user-images.githubusercontent.com/62317755/79693280-df841480-8293-11ea-95ce-adf68cd6ad41.JPG)
Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.

- Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.

![30](https://user-images.githubusercontent.com/62317755/79693434-ca5bb580-8294-11ea-9acd-48dc47d0f2e0.JPG)

Perintah (click)="tambahAlamat() merupakan trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.

10. Dialog Detail Alamat

![31](https://user-images.githubusercontent.com/62317755/79693576-a187f000-8295-11ea-8ef6-68596a4530f6.JPG)

Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. 

- Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.

   ng generate component detail-alamat

- Tambahkan kode HTML berikut ini pada detail-alamat.component.html:

![32](https://user-images.githubusercontent.com/62317755/79693686-591d0200-8296-11ea-9fc7-ef0191810daa.JPG)

Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.

![33](https://user-images.githubusercontent.com/62317755/79694852-4528ce80-829d-11ea-9b06-b6e0a5a1115a.JPG)

- Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.


![34](https://user-images.githubusercontent.com/62317755/79694948-01829480-829e-11ea-9d12-f2d73e657cd0.JPG)

- Membuat Dialog Konfirmasi Hapus Data

![35](https://user-images.githubusercontent.com/62317755/79694973-3a226e00-829e-11ea-9186-11cfe6b47ca9.JPG)

- Selanjutnya pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.

 ng g c dialog-konfirmasi

![3](https://user-images.githubusercontent.com/62317755/79695062-aef5a800-829e-11ea-80b8-b21f2da0889d.JPG)

- Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.

![36](https://user-images.githubusercontent.com/62317755/79695223-d305b900-829f-11ea-89fe-e7a25e4c5b73.JPG)

![37](https://user-images.githubusercontent.com/62317755/79695225-d436e600-829f-11ea-860e-81a0cbf4d867.JPG)

- tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.

![38](https://user-images.githubusercontent.com/62317755/79695280-25df7080-82a0-11ea-9183-a78d136d14fe.JPG)

- menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus.

![39](https://user-images.githubusercontent.com/62317755/79695337-7a82eb80-82a0-11ea-900d-a7eea679f4bb.JPG)

- Selanjutnya anda tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.

![40](https://user-images.githubusercontent.com/62317755/79775796-f6436d80-835e-11ea-9ad7-1ecb6212a12d.JPG)

- Kemudian anda menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts. 

![41](https://user-images.githubusercontent.com/62317755/79776030-520df680-835f-11ea-9a3e-129145f4c23b.JPG)

Kondisional if (result == 'true') pada tahap ini adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi untuk menghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui menghapusan data.

13. Membuat API menggunakan Codeigniter

- Instalasi Codeigniter

Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter.

- Mengatur Koneksi HTTP Angular

Anda perlu memasang modul HTTP pada app.module.ts seperti tampak pada kode di bawah ini:

![42](https://user-images.githubusercontent.com/62317755/79777622-b7fb7d80-8361-11ea-99a7-c5ab8e0860fc.JPG)

- Langkah berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.

![4](https://user-images.githubusercontent.com/62317755/79778338-c7c79180-8362-11ea-827e-d1ff50f26a6c.JPG)

- Tuliskan kode berikut ini pada file api.service.ts.

![43](https://user-images.githubusercontent.com/62317755/79778733-6bb13d00-8363-11ea-90e9-05d570fc0cf4.JPG)

- Membuat fungsi pada api.service.ts. Perhatikan kode di bawah ini:

![44](https://user-images.githubusercontent.com/62317755/79778974-c9458980-8363-11ea-94cd-33a16db84be8.JPG)

- Kemudian untuk memanggil data pada server melalui komponen app.component.ts. Anda tambahkan kode berikut ini pada file app.component.ts.

![45](https://user-images.githubusercontent.com/62317755/79779328-6f918f00-8364-11ea-863b-8ba2bf7431eb.JPG)

- Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut

![46](https://user-images.githubusercontent.com/62317755/79780101-9d2b0800-8365-11ea-8d52-c827ccccab7d.jpeg)

14. Menampilkan Data Server

Langkah Pertama yang harus di buat adalah Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.

![5](https://user-images.githubusercontent.com/62317755/79780609-5b4e9180-8366-11ea-9e84-2338efbb4671.JPG)

- Selanjutnya membuka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

![47](https://user-images.githubusercontent.com/62317755/79781213-550ce500-8367-11ea-838d-04cf82626485.JPG)

- Menampilkan Data pada Aplikasi Angular

Langkah pertama yang anda harus lakukan adalah update file api.service.ts sehingga menjadi seperti kode berikut:

![48](https://user-images.githubusercontent.com/62317755/79781670-0449bc00-8368-11ea-93b9-2807de0d4241.JPG)

- kedua, Update file app.component.ts.

![49](https://user-images.githubusercontent.com/62317755/79781825-5094fc00-8368-11ea-8083-5197d69fa78c.JPG)

Selanjutnya jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.

![7](https://user-images.githubusercontent.com/62317755/79782261-fe080f80-8368-11ea-8f5a-fe6c71e2f562.JPG)

Langkah ketiga, update file app.component.html sehingga seperti pada kode berikut:

![50](https://user-images.githubusercontent.com/62317755/79782506-6ce56880-8369-11ea-936f-4b3802e80768.JPG)

Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server.

![51](https://user-images.githubusercontent.com/62317755/79783696-41637d80-836b-11ea-83e8-3c220a1c5053.JPG)

Gambar di atas merupakan contoh tampilan data yang berhasil diambil dari server.

15. Menambahkan Data Baru

- Selanjutnya kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:

![52](https://user-images.githubusercontent.com/62317755/79865929-33166f80-8406-11ea-97c6-18d5f82785d2.JPG)

Simpan (data) berfungsi untuk Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.

-  Kemudian buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode di bawah ini:

![53](https://user-images.githubusercontent.com/62317755/79867434-85589000-8408-11ea-9c84-34b0892b4f53.JPG)

ApiService digunakan untuk mengakses service dan matDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data). Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html.

- Kemudian buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti di bawah ini:

![54](https://user-images.githubusercontent.com/62317755/79867886-3bbc7500-8409-11ea-8880-d68de4cb4d51.JPG)

- Tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan di bawah ini:

![55](https://user-images.githubusercontent.com/62317755/79868182-bdac9e00-8409-11ea-8b6f-bd050d79a6af.JPG)

- Membuat List Daftar Alamat Otomatis Diperbarui

Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:

![56](https://user-images.githubusercontent.com/62317755/79868469-2431bc00-840a-11ea-8341-05ef7d9e14ab.JPG)

16. Menampilkan Data

- Pertama sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.

![57](https://user-images.githubusercontent.com/62317755/79869031-01ec6e00-840b-11ea-9990-011517ac83ed.JPG)

Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)".

- Selanjutnta yang kedua buka file app.component.ts dan sesuaikan kode dengan kode di bawah ini:

![58](https://user-images.githubusercontent.com/62317755/79869278-5394f880-840b-11ea-8cc1-f301cee8d48b.JPG)

Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.

- Ketiga buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti di bawah ini:

![59](https://user-images.githubusercontent.com/62317755/79869619-d5852180-840b-11ea-90bf-700c9066c83d.JPG)

Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.

- Keempat membuka file detail-alamat.component.html dan sesuaikan kode menjadi seperti di bawah ini:

![59](https://user-images.githubusercontent.com/62317755/79869910-52180000-840c-11ea-8ccc-911e550dd274.JPG)

{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.

17. Memperbarui Data

- Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).

![61](https://user-images.githubusercontent.com/62317755/79870070-94d9d800-840c-11ea-866e-fd510fd11496.JPG)

- Selanjutnya yang Kedua sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti di bawah ini:

![62](https://user-images.githubusercontent.com/62317755/79870191-ce124800-840c-11ea-8407-c4d2ad6a22b4.JPG)

Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. 

- yang ketiga anda sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:

![63](https://user-images.githubusercontent.com/62317755/79870415-2b0dfe00-840d-11ea-8dd0-44257787ea74.JPG)

- Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:

![64](https://user-images.githubusercontent.com/62317755/79870565-5f81ba00-840d-11ea-9489-a2207df6d735.JPG)

Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsu tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. 

18. Menghapus Data

- Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti di bawah ini:

![65](https://user-images.githubusercontent.com/62317755/79870946-e898f100-840d-11ea-9711-a2c387e0963b.JPG)

-Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.

![66](https://user-images.githubusercontent.com/62317755/79871183-357cc780-840e-11ea-894f-2ef1975052f9.JPG)

19. Mendistribusikan Aplikasi ke Website

- Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah di bawah ini:


![67](https://user-images.githubusercontent.com/62317755/79871627-d3709200-840e-11ea-968e-59b56ebf207a.JPG)

- Perintah tersebut akan menciptakan folder dist pada proyek Angular.

![68](https://user-images.githubusercontent.com/62317755/79871769-10d51f80-840f-11ea-85a4-2f2499ac9618.JPG)

- File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.

![69](https://user-images.githubusercontent.com/62317755/79874579-bb9b0d00-8412-11ea-929f-166db26b43c0.JPG)

















