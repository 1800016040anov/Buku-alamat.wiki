
> # Project pembuatan CRUD dengan backend CI dan front end menggunakan angular

> pada project ini penulis akan membuat sebuah project buku alamat dengan menggunakkan front angular dan backend codeigniter. asumsikan semua requirment sudah terinstall hal pertama yang akan kita lakukan adalah membuat generate new project dengan menggunakan code `ng new buku-alamat` kemudian anda diberikan pilihan untuk memilih stylesheet yang akan digunakan pada project angular anda disini penulis menggunakan css <br>
![image]https://user-images.githubusercontent.com/62321882/88670423-9efc2880-d117-11ea-9e41-593b282bf853.png <br>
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
https://user-images.githubusercontent.com/62321882/88722945-a42e9700-d15a-11ea-97cf-6e0979437df9.png <br> 
setelah itu kita akan membuat dialog konfirmasi fungsi hapus, tambahkan `ng g c dialog-konfirmasi` pada cmd anda , kemudian ke componet home.ts  <br> 
https://user-images.githubusercontent.com/62321882/88725477-bdd1dd80-d15e-11ea-831d-d5ce404deb19.png <br> 
kemudian lanjut ke dialog-komfirmasi.html untuk membuat ui dialog inputnya <br> 
https://user-images.githubusercontent.com/62321882/88725601-f2de3000-d15e-11ea-801c-6c7c1e4f07fa.png <br> 
dan pada dialog-konfirmasi.ts tambahkan fungsi pada tombol konfirmasi diatas agar ketika di klik dialog tertutup <br> 
https://user-images.githubusercontent.com/62321882/88725776-346edb00-d15f-11ea-953e-d5877b2db711.png <br> 
berikut hasilnya <br> 
https://user-images.githubusercontent.com/62321882/88725909-68e29700-d15f-11ea-9155-601b3e030ec6.png <br> 
kemdian kita akan beranjak kepada backendnya yakni codeigniter hal yang akan kita lakukan yang pertama adalah menginstal ci , nya pada kali ini saya akan menggunakan ci 4 karen update-annya lebih terbaru dengan menggunakan update terbaru maka kemanannya nya juga saya rasa bisa lebih dari pada framework lawasnya.  ada dua cara untuk menginstall framework ini, yang pertama dengan mendownload rarn dari halaman resminya atau melalui cmd/gitbash saya melakukannnya melalui gitbash, langkah langkahnya adalah sbeagai berikut : <br> 
asumsikan kita sudah mempunyai gitbash , masuk ke folder htdocs kemudian klik kanan lalu tuliskan kode berikut `composer create-project codeigniter4/appstarter buku-alamat`, tunggu proses instalasinya, setelah selesai klik kanan lalu buka melalui vscode , hal berikutnya yang akan kita lakukan adalah mengkonfigurasi  bagian env diubah menjadi .env untuk mengubah enviorment dari production menjadi development kemudia membuat settingan database sebagi berikut <br> 
https://user-images.githubusercontent.com/62321882/88726729-d7742480-d160-11ea-8d2d-d355738a03a7.png <br> 
lalu sekarang kita akan membuat settingan database pada localhost phpmyadmin, dengan struktur tabel sebagai berikut <br>
![image](https://user-images.githubusercontent.com/62321882/88727797-e0fe8c00-d162-11ea-9d09-0004e41990b7.png <br>
oke setelah itu kita beranjak ke setting model, buatlah models dengan nama PModels kemudian buat code seperti gambar <br> 
https://user-images.githubusercontent.com/62321882/88726958-35087100-d161-11ea-9f64-bdf1e4b2cea0.png <br> 
oke setelah selesai kita akan pindah ke controller dengan memasukkan code sebagi berikut <br> 
> <?php

namespace App\Controllers;

use Codeigniter\Controller;
use CodeIgniter\RESTful\ResourceController;

class Pengunjung extends ResourceController
{
    protected $format = 'json';
    protected $modelName = 'App\Models\PModels';

    public function index()
    {

        return $this->respond($this->model->findAll(), 200);
    }
    public function data()
    {

        return $this->respond($this->model->findAll(), 200);
    }
    public function detail($id = null)
    {
        $get = $this->model->ambildata($id);
        return $this->respond($get, 200);
    }

    public function add()
    {
        $valid = $this->validate([
            'Nama' => [
                'label' => 'Nama',
                'rules' => 'required',
                'errors' => [
                    'required' => '(field) Wajib Diisi dan Tidak Boleh Kosyoong'
                ]
            ]
        ]);
        if (!$valid) {
            $response = [
                'status' => 500,
                'error' => true,
                'data' => \config\Services::validation()->getErrors(),
            ];
            return $this->respond($response, 200);
        } else {
            $Nama = $this->request->getPost('Nama');
            $Alamat = $this->request->getPost('Alamat');
            $Kota = $this->request->getPost('Kota');
            $Propinsi = $this->request->getPost('Propinsi');
            $KodePos = $this->request->getPost('KodePos');
            $Nomer = $this->request->getPost('Nomer');
            $Email = $this->request->getPost('Email');
            $data = [
                'Nama' => $Nama,
                'Alamat' => $Alamat,
                'Kota' =>  $Kota,
                'Propinsi' => $Propinsi,
                'KodePos' => $KodePos,
                'Nomer' => $Nomer,
                'Email' => $Email
            ];
            $simpan = $this->model->adddata($data);
            if ($simpan) {
                $msg = ['massage' => 'data berhasil di daftarkan'];
                $response = [
                    'status' => 200,
                    'error' => true,
                    'data' => $msg,

                ];
                return $this->respond($response, 200);
            }
        }
    }

    public function edit($id = null)
    {
        $valid = $this->validate([
            'Nama' => [
                'label' => 'Nama',
                'rules' => 'required',
                'errors' => [
                    'required' => '(field) Wajib Diisi dan Tidak Boleh Kosyoong'
                ]
            ]
        ]);
        if (!$valid) {
            $response = [
                'status' => 500,
                'error' => true,
                'data' => \config\Services::validation()->getErrors(),
            ];
            return $this->respond($response, 200);
        } else {
            $Nama = $this->request->getPost('Nama');
            $Alamat = $this->request->getPost('Alamat');
            $Kota = $this->request->getPost('Kota');
            $Propinsi = $this->request->getPost('Propinsi');
            $KodePos = $this->request->getPost('KodePos');
            $Nomer = $this->request->getPost('Nomer');
            $Email = $this->request->getPost('Email');
            $data = [
                'Nama' => $Nama,
                'Alamat' => $Alamat,
                'Kota' =>  $Kota,
                'Propinsi' => $Propinsi,
                'KodePos' => $KodePos,
                'Nomer' => $Nomer,
                'Email' => $Email
            ];
            $edit = $this->model->updatedata($data, $id);
            if ($edit) {
                $msg = ['massage' => 'data berhasil di editkeun'];
                $response = [
                    'status' => 200,
                    'error' => true,
                    'data' => $msg,

                ];
                return $this->respond($response, 200);
            }
        }
    }
    
}


tidak lupa juga pada public/index kita tambahkan izin untuk akses client dengan code `header("Access-Control-Allow-Origin: *");` oke selanjutnya kita coba melakukan testing menggunakan aplikasi postman, jangan lupa dijalankan `php sprak serve` pada gitbash folder tersebut lalu buka postman dan acces `localhost:8080/Pengunjung` , karena nama controllernya disini pengunjung , kemudian send lalu akan keluar read isi dari database kita <br>
![image](https://user-images.githubusercontent.com/62321882/88727568-72213300-d162-11ea-84a6-4ca29850ab4a.png <br> 
setelah percobaan read kita akan beralih ke insert data masukkan code `localhost:8080/Pengunjung/add` lalu edit pada body-form masukkan key sebagian nama kolom lalu value sebagai isiannya ,, dalam kontroller saya saya menambahkan validasi pada key nama , apabila nama tidak di isi maka akan muncul eror dan apabila di isi maka akan muncul pesan data berhasil ditambahkan berikut simulasinya <br> 
apabila tida menambahkan nama <br> 
![image](https://user-images.githubusercontent.com/62321882/88728116-96c9da80-d163-11ea-818c-a3808eb20175.png) <br>
<br<apabila sukses :
 <br> 
![image](https://user-images.githubusercontent.com/62321882/88728230-d2fd3b00-d163-11ea-8fc9-1cb0c5ae678c.png)<br> 

oke berikutnya kita akan mencoba edit data, edit data agak nya kurang lebih sama dengan tambah data bedanya kita menggunakan id untuk memanggil value nya  dan kemudian diubah, untuk melakukan testing pada postman dengan 'localhost:8080/Pengunjung/edit/id' apabila id tersebut dipanggil maka  value yang kita tambahkan tersebut mengarah ke row yang sudah ada untuk di edit<br>  
kedmudian testing untuk menampilkan detail konsepnya sama seperti edit data namun untuk menampilkan detail hanya membaca link sesuai id saja <br>
![image](https://user-images.githubusercontent.com/62321882/88728589-adbcfc80-d164-11ea-9a7f-f6057bc7ab5c.png)<br> 

kemudian berikutnya untuk menambahkan fungsi delete, sebagai berikut <br> 
>  public function deletedata($id = null)
    {
         $this->model->deletedata($id);
         $msg = ['message' => 'data barang berhasil dihapus gan'];

         $response = [
             'data' => $msg,
         ];
         return $this->respond($response, 200);
  }

konsepnya sama dalam ci4 juga sudah ada fungsi untuk melalukan edit data  langkahnya hanya dengan menambahkan model seperti dibawah pada PMmodels <br>
> public function deletedata($id = null)
    {
        return $this->db->table($this->table)->delete(['id' => $id]);
    }

lalu melakukan testing dengang memanggil controller 'localhost:8080/Pengunjung/deletedata/id' dan apabila berhasil akan ada pesan <br>
![image](https://user-images.githubusercontent.com/62321882/88729154-caa5ff80-d165-11ea-808a-44e0e7237c11.png) <br>
< setelah semuanya siap kembali ke angular lalu import api service  ke modu lalu panggil rest api yang kita buat tadi di service.api.ts <br>
![image](https://user-images.githubusercontent.com/62321882/88729503-a39bfd80-d166-11ea-9918-24fe5d5b2c83.png)<br> 
setelah jangan lupa menambahkan fungtion edit seperti pada tambah datadengan memanipulasi function tambah data dengan kode sbb <br> 
![image](https://user-images.githubusercontent.com/62321882/88729661-fb3a6900-d166-11ea-8997-db55d37c2c3f.png) <br> 
kemudian pada home.ts <br> 
![image](https://user-images.githubusercontent.com/62321882/88729732-26bd5380-d167-11ea-83c3-81c7be58f602.png)<br>
pada komponent button logout saya hanya membuat link yang mengarah pada menu login  
pada komponen yang lain di pembahasanya sebelunya karena saya sudah memanggil nilai dari rest-api ci nya maka tidak perlu lagi untuk di konfigurasi <br> 
semua cara bisa saja dilakukan asal memastikan nilai yang dipanggil sinkron dengan rest-api , componet.ts dan component htmlnya  berikut hasil akhir dari project saya 

## tampilan login 
![image](https://user-images.githubusercontent.com/62321882/88730138-00e47e80-d168-11ea-9955-47fae7f0e8f9.png)
## tampilan menu home 
![image](https://user-images.githubusercontent.com/62321882/88730095-e6120a00-d167-11ea-842b-b727fbbc74d1.png)
## tampilan menu tambah data 
![image](https://user-images.githubusercontent.com/62321882/88730232-39845800-d168-11ea-8659-86a13ee2429f.png)
## tampilan menu detail
![image](https://user-images.githubusercontent.com/62321882/88730319-66386f80-d168-11ea-94d1-4883cd026395.png)
## tampilan menu edit data 
![image](https://user-images.githubusercontent.com/62321882/88730371-7cdec680-d168-11ea-9501-e67e2f82ba20.png)
## tampilan menu delete 
![image](https://user-images.githubusercontent.com/62321882/88730416-98e26800-d168-11ea-9c7c-7af3d1291431.png)









 




 











 

