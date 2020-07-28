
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
https://user-images.githubusercontent.com/62321882/88673485-3fa01780-d11b-11ea-9bfd-3ad8b2cc9eaf.png 
https://user-images.githubusercontent.com/62321882/88674840-e0db9d80-d11c-11ea-9eb0-6e2a4b456db7.png<br>
didalam app terdapat 2 button , button pertama akan diarahkan ke componet fungsi buatalamat() yang akan kita bicarakan di next step, kemudian button pertama akan ngelink ke home sebagimaana yang telah di buat pada routing, kemudian kita akan membuat tampilan home yang akan menampilkan kartu daftar tamu. <br>
langkah pertama adalah mengimport module card ,list dan icon kedalam app.ts.module seperti gambar dibawah
https://user-images.githubusercontent.com/62321882/88675607-aa525280-d11d-11ea-991f-a683447185f3.png < br> 
sesuaikan importnya pada bagian bawah <br>
https://user-images.githubusercontent.com/62321882/88675766-dcfc4b00-d11d-11ea-9c77-b65b0120acb2.png <br>
selanjutya kita akan membuat ui pada halaman login dengan code sebagai berikut <br> 
https://user-images.githubusercontent.com/62321882/88676584-d3271780-d11e-11ea-9ab0-8ccf4b6f02c2.png <br> 
tidak lupa juga mengatur css dengan code sebagai beriku <br> 
https://user-images.githubusercontent.com/62321882/88676692-fa7de480-d11e-11ea-894f-0737ea99aa5e.png
setelah itu mengatur component.ts nya dengan code sebagai berikut : <br>
https://user-images.githubusercontent.com/62321882/88676982-53e61380-d11f-11ea-9d27-487a25ef62d2.png<br>
pada code login diatas menggunakan sistem login sederhana bukan dari data base melainkan if else dengan password dan email admin.<br>
jangan lupa pula untuk melakukan import import pada aplikasi terkait. dan hasilnya seperti gambar dibawah <br> 
https://user-images.githubusercontent.com/62321882/88677333-b808d780-d11f-11ea-9a83-9f914807257c.png <br>
kemudian membuat ui pada halaman home , dengan kode seperti gambar dibawah : <br> 
https://user-images.githubusercontent.com/62321882/88675976-1f258c80-d11e-11ea-8220-86118a5ab35b.png <br>
dan hasilnya dibabawah sebagai berikut <br>
https://user-images.githubusercontent.com/62321882/88678707-53e71300-d121-11ea-8bb5-029e6bc60844.png<br>
berikutnya adalah membuat list menu, sebelumnya import material list menu ke module terlebih dahulu <br> 
https://user-images.githubusercontent.com/62321882/88677968-85131380-d120-11ea-9a2d-e48e2ce4c7a4.png <br> 
kemudian menambahkan kompoen menu pada home html <br>
https://user-images.githubusercontent.com/62321882/88678277-dde2ac00-d120-11ea-9fea-a117f8497edc.png <br>
dan hasilnya sebagai berikut <br>
https://user-images.githubusercontent.com/62321882/88678528-226e4780-d121-11ea-9324-5100d27a8024.png<br>
berikutnya adalah kita akan membuat dialog ui dari tambah data, import module form, dialog, dan input ke module <br> 
https://user-images.githubusercontent.com/62321882/88720533-99263780-d157-11ea-89c7-df1822533bdd.png <br>
setelah itu tambahkan koponent tambah alamat `  ng generate component tambah-alamat` jangan lupa menambahkan compoen tersebut ke entry compnent dimodul dan juga declaration , setelah itu membuat design htmlnya codin nya seperti gambar dibawah ini 
https://user-images.githubusercontent.com/62321882/88720929-38e3c580-d158-11ea-8f3b-ae1be4d1bc60.png <br> 
untuk tombolnya sebagai berikut <br> 
https://user-images.githubusercontent.com/62321882/88721188-a132a700-d158-11ea-9852-d8361e4c7048.png
kemudian untuk memanggilnya, pada home.component.ts tambahkan fungsi tambah alamat : <br>
https://user-images.githubusercontent.com/62321882/88721274-c7584700-d158-11ea-8641-d379cb9890d3.png <br> 
jangan lupa juga menambahkan buatAlamat() pada button tambah pada app.component.html <br> 
https://user-images.githubusercontent.com/62321882/88721394-fa023f80-d158-11ea-8b81-957dd3a61753.png <br> 
dan hasilnya adalah sebagai berikut <br> 
https://user-images.githubusercontent.com/62321882/88721840-582f2280-d159-11ea-9389-38823639259d.png <br> 
setelah itu kita akan membuat UI pada detail , dengan cara menambahkan komponent `ng generate component detail-alamat` module akan otomatis menambahkan detail alamat, namun kita juga harus mendeklarasikan dan menambahkannya di entry komponent secara mandiri , setelah itu memeberi design UI pada detail component html : <br>
https://user-images.githubusercontent.com/62321882/88722515-f0c5a280-d159-11ea-9777-644bbe1c3b90.png <br> 
dan menambahkan fungsi agar bisa tehubung ke menu button pada home.component.ts <br> 
https://user-images.githubusercontent.com/62321882/88722580-118df800-d15a-11ea-8ff6-a783572240b6.png
sertlah itu memberi fungsi  pengalamatan pada tombol detail alamat <br>
https://user-images.githubusercontent.com/62321882/88722823-79dcd980-d15a-11ea-9987-6cfd48e92ef4.png <br> 
dan hasilnya seperti gambar dibawah ini : <br> 
https://user-images.githubusercontent.com/62321882/88722945-a42e9700-d15a-11ea-97cf-6e0979437df9.png









 

