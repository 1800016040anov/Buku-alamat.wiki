
# Project pembuatan CRUD dengan backend CI dan front end menggunakan angular

pada project ini penulis akan membuat sebuah project buku alamat dengan menggunakkan front angular dan backend codeigniter. asumsikan semua requirment sudah terinstall hal pertama yang akan kita lakukan adalah membuat generate new project dengan menggunakan code `ng new buku-alamat` kemudian anda diberikan pilihan untuk memilih stylesheet yang akan digunakan pada project angular anda disini penulis menggunakan css <br>
https://user-images.githubusercontent.com/62321882/88670423-9efc2880-d117-11ea-9e41-593b282bf853.png <br>
kerangka angular memiliki defaul halaman seperti dibawah ini <br>
https://user-images.githubusercontent.com/62321882/88670895-3a8d9900-d118-11ea-9cd6-e940212b5f35.png <br> 
berikutnya adalah membuat halaman login dengan code `ng g c login` dan Home untuk halaman beranda dengan code `ng g c home` kemudian berikutnya menginstal material design angular dengan menuliskan code berikut `ng add @angular/material` berikutnya adalah buka app.module.ts anda kemudian lakukan import material design yang sudah diinstal tadi <br>
https://user-images.githubusercontent.com/62321882/88672218-c9e77c00-d119-11ea-8b2b-80412f52da67.png <br> 
tidak lupa pula di import pada bagian bawah sesuai nama componen nya berikutnya adalah melakukan routing seperti gambar dibawah ini <br>
https://user-images.githubusercontent.com/62321882/88672569-2e0a4000-d11a-11ea-9979-205d381ceb5c.png <br>
 pada gambar diatas penulis melakukan import terhadap material/folder yang digunakan setealh itu pada `cons route` tanda petik kosong menunjukkan bahwa apabila link di akses tanpa folder yang spesifik maka akan diarahkan ke tombol login <br> 
next step yang akan kita lakukan adalah membuat UI dari masing-masing komponen sebelum nanti kita integrasikan dengan backend codeigniter.<br>
setiing app.component.html pada component ini kita cukup hanya menaruh toolbar saja  dengan code seperi berikut <br> 
https://user-images.githubusercontent.com/62321882/88673485-3fa01780-d11b-11ea-9bfd-3ad8b2cc9eaf.png <br>
didalam app terdapat 2 button , button pertama akan diarahkan ke componet fungsi buatalamat() yang akan kita bicarakan di next step, kemudian button pertama akan ngelink ke home sebagimaana yang telah di buat pada routing, 
 

