Projek uas tekweb lanjut membuat sistem login dengan menggunakan angular,rest api, codeigniter dan CRUD. Kita menggunakan buku alamat didalam buku alamat sudah terdapat angular,rest api,CRUD,codeigniter3 dan sekarang kita membuat sistem login sendiri dengan menggunakan angular.
Pastikan sebelum membuat aplikasinya, kita sudah ada, seperti :
Instalasi Angular
Memasang Template login dan crud
Instalasi Codeigniter
Membuat Data Server/rest api.
Langkah-langkah pembuatan :
1. Pertama kita membuat sistem login menggunakan angular dan membuat folder terlebih dahulu. Dan buka npm/cmd di komputer lalu masukan kodingan **ng new admin-apl** dan harus terhubung internet, hasilnya seperti dibawah ini. 
![1](https://user-images.githubusercontent.com/62319020/88602496-1f317800-d09d-11ea-8040-89c4f679876b.jpg)
2. Kita masukkan perintah **cd admin-apl**untuk masuk ke dalam projek aplikasi yang kita buat. Lalu kita masukan lagi perintah **ng s –open** untuk memastikan aplikasi angular sudah berhasil dibuat.
![2](https://user-images.githubusercontent.com/62319020/88602502-20fb3b80-d09d-11ea-8685-25b4c12dd05f.jpg) 
3. Lalu kita membuat halaman login yang mana untuk mengatur ke halaman pengguna yang akan siarahkan. Halaman login ini akan ter-registrasi ke dalam modul AppModule. Dengan memasukkan perintah **ng g c login**
![3](https://user-images.githubusercontent.com/62319020/88602503-2193d200-d09d-11ea-87f6-bf14e7daab59.jpg) 
4. Kemudian membuat halaman buku-alamat didalam folder admin-apl. Dengan memasukkan perintah **ng g c buku-alamat**
![4](https://user-images.githubusercontent.com/62319020/88602505-222c6880-d09d-11ea-9832-099b9f313b71.jpg) 
5. Dan kita membuat login dan buku-alamat, kita akan mengecek file tersebut sudah ada di dalam foldernya 
![5](https://user-images.githubusercontent.com/62319020/88602506-22c4ff00-d09d-11ea-83ad-9b43d6127280.jpg)
6. Kemudian kita membuat folder baru di admin-apl dengan nama material dan filenya material.ts
![6](https://user-images.githubusercontent.com/62319020/88602510-235d9580-d09d-11ea-8aed-e6bfe9f99a39.jpg) 
7. Lalu kita melihat struktur file secara keseluruhan:
![7](https://user-images.githubusercontent.com/62319020/88602511-23f62c00-d09d-11ea-80ba-711e630c7bd2.jpg) 
![7a](https://user-images.githubusercontent.com/62319020/88602513-248ec280-d09d-11ea-9d62-058d07318749.jpg)
![7b](https://user-images.githubusercontent.com/62319020/88602514-25bfef80-d09d-11ea-9705-bb64177f318d.jpg) 
8. Jika sudah kita buka file app.module.ts dan import material desain seperti dibawah
![8](https://user-images.githubusercontent.com/62319020/88602516-26f11c80-d09d-11ea-80f0-f7a94fb5bbe6.jpg)
![8a](https://user-images.githubusercontent.com/62319020/88602519-2789b300-d09d-11ea-979b-f6d7dce26283.jpg)
9. Kemudian dibagian material.ts kita importkan material seperti dibawah ini
![9](https://user-images.githubusercontent.com/62319020/88602520-28bae000-d09d-11ea-95d5-16ee3655021a.jpg)
![9a](https://user-images.githubusercontent.com/62319020/88602522-29537680-d09d-11ea-85de-8f433005f601.jpg) 
10. Kemudian setting di app.component.html
![10](https://user-images.githubusercontent.com/62319020/88602523-2a84a380-d09d-11ea-960f-efed774df145.jpg)
11. Dan kita setting dibagian buku-alamat di file buku-alamat.componen.css, buat seperti dibawah ini
![11](https://user-images.githubusercontent.com/62319020/88602525-2b1d3a00-d09d-11ea-955f-cfc2c51bda96.jpg)
12. Kemudian kita sesuaikan kodingannya seperti dibawah ini, dibagian login.component.css
![12](https://user-images.githubusercontent.com/62319020/88602533-2fe1ee00-d09d-11ea-8a82-3b90dcdd119f.jpg)
13. Lalu disetting bagian buku-alamat.componen.html, buat seperti dibawah ini
![13](https://user-images.githubusercontent.com/62319020/88602541-33757500-d09d-11ea-9145-bda5246ca823.jpg)
![13a](https://user-images.githubusercontent.com/62319020/88602547-35d7cf00-d09d-11ea-9014-3a1e9bfa25c9.jpg)
14. Selanjutnya kita akan setting dibagian buku-alamat.componen.ts, dimana untuk pemanggilan componentnya supaya bisa melakukan perintah CRUD
![14](https://user-images.githubusercontent.com/62319020/88602551-36706580-d09d-11ea-842b-2ebfe719a012.jpg)
![14a](https://user-images.githubusercontent.com/62319020/88602553-37a19280-d09d-11ea-8b5c-4d8ed9429bb0.jpg)
![14b](https://user-images.githubusercontent.com/62319020/88602557-396b5600-d09d-11ea-8780-faa03affd901.jpg)
15. Lalu disetting lagi dibagian detail-alamat, pada file detail-alamat.componen.html
![15](https://user-images.githubusercontent.com/62319020/88602559-3a03ec80-d09d-11ea-97ed-8152c29a260f.jpg) 
16. Dan setting juga bagian dialog-konfirmasi.componen.html
![16](https://user-images.githubusercontent.com/62319020/88602560-3a9c8300-d09d-11ea-837f-eb51c2f00a74.jpg)
17. Dan setting dibagian dialog-konfirmasi-component-ts
![17](https://user-images.githubusercontent.com/62319020/88602562-3bcdb000-d09d-11ea-9446-7b9b1a57317d.jpg)
18. Jika sudah masuk kita setting dikodingan login.component.html
![18](https://user-images.githubusercontent.com/62319020/88602564-3c664680-d09d-11ea-94e3-fbf1c4c58075.jpg)
19. Selanjutnya disetting dibagian login.component.ts
![19](https://user-images.githubusercontent.com/62319020/88602569-3d977380-d09d-11ea-84ba-4694c6ec0005.jpg)
20. Dan setting dibagian login.component.css
![20](https://user-images.githubusercontent.com/62319020/88602575-40926400-d09d-11ea-908e-e98015db19c0.jpg)
21. Kemudian kita setting app-routing.module.ts
![21](https://user-images.githubusercontent.com/62319020/88602577-41c39100-d09d-11ea-95a8-3043db2bcaa0.jpg)
![21a](https://user-images.githubusercontent.com/62319020/88602578-42f4be00-d09d-11ea-84df-ee7748f284e0.jpg)
22. Jika sudah kita setting dibagian tambah-alamat.componet.html
![22](https://user-images.githubusercontent.com/62319020/88602581-438d5480-d09d-11ea-810e-633d93f8b34a.jpg) 
![22a](https://user-images.githubusercontent.com/62319020/88602588-45571800-d09d-11ea-9444-e97cfc8fb56e.jpg)
23. Dan setting dibagian tambah-alamat.componet.ts
![23](https://user-images.githubusercontent.com/62319020/88602590-45efae80-d09d-11ea-9eee-f30d79d1bcc4.jpg)
![23a](https://user-images.githubusercontent.com/62319020/88602592-4720db80-d09d-11ea-9e02-2956de1278dd.jpg)
24. Jika sudah kita masuk ken pm lalu jalannya ng servenya lagi
![24](https://user-images.githubusercontent.com/62319020/88602596-48520880-d09d-11ea-99a6-2fdabd1ed577.jpg)
25. Kemudian kita masuk ke google lalu masukkan localhost:4200 dan memasukan username dengan manager lalu password dikosngkan dan klik masuk sehingga dia masuk ke halaman CRUD buku-alamat.
![25](https://user-images.githubusercontent.com/62319020/88602598-49833580-d09d-11ea-8d67-d200cd75ec18.jpg)
26. Ini tampilan CRUD buku-alamatnya 
![26](https://user-images.githubusercontent.com/62319020/88602599-4a1bcc00-d09d-11ea-8bbf-d86896637a04.jpg)
Selanjutnya kita membuat rest-api
27. Selanjutnya Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi lalu pindahkan pada folder htdocs di XAMPP. Ubah nama folder tersebut menjadi rest-api. seperti gambar dibawah. 
![27](https://user-images.githubusercontent.com/62319020/88602601-4ab46280-d09d-11ea-870b-3dcc99bc4de4.jpg)
28. Dan mengatur koneksi HTTP Angular agar terhubung dengan API Codeigniter yaitu Pertama memasang modul HTTP pada app.module.ts.
![28](https://user-images.githubusercontent.com/62319020/88602602-4b4cf900-d09d-11ea-9842-2da977b84652.jpg) 
29. Kedua membuat api.service.ts dengan menjalankan perintah ng g service api. Perintah tersebut akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts.
30. Ketiga tuliskan kode dibawah ini ke file ** api.service.ts**.
![30](https://user-images.githubusercontent.com/62319020/88602605-4c7e2600-d09d-11ea-95d5-865df9b6063c.jpg) 
31. Keempat membuat fungsi pada api.service.ts. dengan kode ini
... export class ApiService { constructor(private http: HttpClient) { } apiUrl:any='http://localhost/rest-api/index.php/api/'; status() { return this.http.get(this.apiUrl+'status'); } }
32. Kelima memanggil data pada server melalui komponen app.component.ts. Dan tambahkan kode berikut ini pada file app.component.ts.
![32](https://user-images.githubusercontent.com/62319020/88602606-4d16bc80-d09d-11ea-869e-6eeb9a0a0379.jpg) 
Terdapat 3 bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan dan akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api . Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.
33. Jalankan aplikasi Angular dan periksa halaman console pada browser. 
![33](https://user-images.githubusercontent.com/62319020/88602608-4e47e980-d09d-11ea-883c-cd497316cff3.jpg)
34. Gambar dibawah menunukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik. 
![34](https://user-images.githubusercontent.com/62319020/88602611-4f791680-d09d-11ea-851e-e8f3c8ee9203.png)
35. Kemudian menampilkan Data Server. Pertama kita menyediakan data pada API dan membuat Mysql database, sebelumnya buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
![35](https://user-images.githubusercontent.com/62319020/88602614-5142da00-d09d-11ea-8f1b-9da6b9844ab8.png) 
36. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat. 
![36](https://user-images.githubusercontent.com/62319020/88602616-52740700-d09d-11ea-8018-33f4fe3509ab.jpg)
37. Kemudian buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter. 
![37](https://user-images.githubusercontent.com/62319020/88602618-530c9d80-d09d-11ea-9067-589416b9568c.jpg)
38. Selanjutnya menampilkan Data pada Aplikasi Angular, pertama update file api.service.ts.
![38](https://user-images.githubusercontent.com/62319020/88602620-53a53400-d09d-11ea-8e81-37277e295a29.jpg)
39. Kedua, Update file app.component.ts.
//Sebelum getData() { this.api.status().subscribe(res=>{ console.log(res); }) } //ganti menjadi dataAlamat:any=[]; getData() { this.api.baca().subscribe(res=>{ this.dataAlamat=res; }) }
40. Gambar di bawah adalah respon data yang dihasilkan oleh fungsi getData()
![40](https://user-images.githubusercontent.com/62319020/88602622-543dca80-d09d-11ea-88b5-788d3fc29817.jpg)
41. Ketiga, update file app.component.html. Terdapat kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server.
![41](https://user-images.githubusercontent.com/62319020/88602623-54d66100-d09d-11ea-934a-7d1e71e59771.jpg)
42. Gambar dibawah merupakan contoh tampilan yang berhasil diambil dari server. 
![42](https://user-images.githubusercontent.com/62319020/88602624-56078e00-d09d-11ea-86d2-32e74e4cb15f.png)
43. Selanjutnya menambahkan Data Baru, pertama buka kembali file api.service.ts.
![43](https://user-images.githubusercontent.com/62319020/88602625-5738bb00-d09d-11ea-992c-7587ecb6e2f5.jpg)
Terdapat fungsi simpan(data)yang akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.
44. Kedua, buka file tambah-alamat.component.ts dan ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server.
![44](https://user-images.githubusercontent.com/62319020/88602626-57d15180-d09d-11ea-8072-7f1f6a0a3120.jpg)
45. Kemudian buka file tambah-alamat.component.html. 
![45](https://user-images.githubusercontent.com/62319020/88602629-5869e800-d09d-11ea-99ce-4978f0d374dd.jpg)
46. Selanjutnya menambahkan modul Form pada app.module.ts.
import { FormsModule, ReactiveFormsModule } from '@angular/forms'; ... . . . @NgModule({ ... imports: [ ... FormsModule, ... ], ... }) export class AppModule { }
47. Kemudian membuat List Daftar Alamat Otomatis Diperbarui. Dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true);. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts. 
![47](https://user-images.githubusercontent.com/62319020/88602631-59027e80-d09d-11ea-8525-b1ddd54d556a.jpg)
48. Selanjutnya menampilkan Data yang akan disimpan yaitu sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html. 
![48](https://user-images.githubusercontent.com/62319020/88602633-5a33ab80-d09d-11ea-8fab-8d105679178d.jpg)
49. Dan buka file app.component.ts. Data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.
![49](https://user-images.githubusercontent.com/62319020/88602636-5acc4200-d09d-11ea-92af-e26454cdba0b.jpg)
50. Selanjutnya buka file detail-alamat.component.ts. 
![50](https://user-images.githubusercontent.com/62319020/88602639-5b64d880-d09d-11ea-8eb7-c465d5a38d84.jpg)
51. Kemudian buka file detail-alamat.component.html. {{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data.
![51](https://user-images.githubusercontent.com/62319020/88602641-5c960580-d09d-11ea-9f1f-e5c7229e9ba6.jpg) 
52. Kemudian memperbarui Data, pertama membuka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
![52](https://user-images.githubusercontent.com/62319020/88602643-5d2e9c00-d09d-11ea-8d04-fe3028886bef.jpg)
53. Kedua menyesuaikan kode pada app.component.ts untuk menampilkan dialog formulir
![53](https://user-images.githubusercontent.com/62319020/88602646-5dc73280-d09d-11ea-942a-0d729163aa9d.jpg)
54. Ketiga menyesuaikan file tambah-alamat.component.ts. 
![54](https://user-images.githubusercontent.com/62319020/88602648-5e5fc900-d09d-11ea-8275-1b4d209c6f1a.jpg)
55. Keempat menambahkan data baru atau memperbarui data yang sudah ada disesuaikan pada kode pada app.component.ts. 
Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsi tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru.
![55](https://user-images.githubusercontent.com/62319020/88602651-5ef85f80-d09d-11ea-9d2c-ac1f5a15f60c.jpg)
56. Kemudian menghapus Data, untuk menambahka fungsi penghapusan data dan melakukan modifikasi di app.component.ts. 
57. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data di mat menu Delete.
<button mat-menu-item (click)="konfirmasiHapus(item.id)">Delete
58. Mendistribusikan Aplikasi ke Website dengan memasukan perintah ini di cmd ng build --base-href ./
59. Kemudian pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. 
![59](https://user-images.githubusercontent.com/62319020/88602654-5f90f600-d09d-11ea-8a69-218a16c568a3.jpg)
60. Dan inilah tampilan aplikasi Angular pertama yang kita buat dan berhasil didistribusikan dalam situs web. 
![60](https://user-images.githubusercontent.com/62319020/88602657-60c22300-d09d-11ea-97f2-17318c3752ce.png)



