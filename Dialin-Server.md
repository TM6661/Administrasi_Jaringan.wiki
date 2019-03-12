## Prinsip Kerja DNS
   Sebelum mengetahui cara kerja DNS, perlu diketahui bahwa pengelola DNS terdiri dari 3 komponen, yaitu :
1. DNS resolver : adalah klien yang merupakan komputer pengguna, pihak yang membuat permintaan DNS dari suatu program aplikasi
2. Recursive DNS server : adalah pihak yang melakukan pencarian melalui DNS berdasarkan permintaan resolver, kemudian  memberikan jawaban pada resolver tersebut.
3. Authoritative DNS server : pihak yang memberikan respon setelah recursive melakukan pencarian. Respon dapat berupa sebuah jawaban maupun delegasi ke DNS server lainnya.

Untuk menjalankan tugasnya, server DNS memerlukan program client yang bernama resolver untuk menghubungkan setiap komputer user dengan server DNS. Program resolver yang dimaksud adalah web browser dan mail client. Jadi untuk terhubung ke server DNS, kita perlu menginstall web browser atau mail client pada komputer kita.

Berikut merupakan cara kerja server DNS sebagai berikut :

1. DNS resolver melakukan pencarian alamat host pada file HOSTS. Jika alamat host yang dicari sudah ditemukan dan diberikan, maka proses selesai.
2. DNS resolver melakukan pencarian pada data cache yang sudah dibuat oleh resolver untuk menyimpan hasil permintaan sebelumnya. Bila ada, kemudian disimpan dalam data cache lalu hasilnya diberikan dan selesai.
3. DNS resolver melakukan pencarian pada alamat server DNS pertama yang telah ditentukan oleh pengguna.
4. Server DNS ditugaskan untuk mencari nama domain pada cache-nya.
5. Apabila nama domain yang dicari oleh server DNS tidak ditemukan, maka pencarian dilakukan dengan melihat file database (zones) yang dimiliki oleh server.
6. Apabila masih tidak ditemukan, pencarian dilakukan dengan menghubungi server DNS lain yang masih terkait dengan server yang dimaksud. Jika sudah ditemukan kemudian disimpan dalam cache lalu hasilnya diberikan ke client (melalui web browser).

Jadi, jika apa yang dicari di server DNS pertama tidak ditemukan. Pencarian dilanjutkan pada server DNS kedua dan seterusnya dengan 6 proses yang sama seperti di atas. Perlu dicatat, pencarian dari client ke sejumlah server DNS dikenal dengan istilah proses pencarian iteratif sedangkan proses pencarian domain antar server DNS dikenal dengan istilah pencarian rekursif.

## Instalasi dan Konfigurasi DNS
1. Install aplikasi Bind9
   Pertama masukklah sebagai root lalu install aplikasi bind9. 
   apt-get install bind9
2. Mengubah alamat IP
   Ketikkan Command berikut pada terminal : nano /etc/network/interfaces
3. Edit alamat IP server DNS
   Lalu, Masukkan alamat ip yang ingin anda gunakan sebagai alamat ip DNS server.
![](http://www.immersa-lab.com/wp-content/uploads/2018/02/3.png)<br>
   Edit isi file sesuai dengan gambar di atas. Untuk alamat IP dan netmask kalian menggunakan IP dan netmask kalian sendiri. Di sini saya menggunakan IP 192.168.98.131 dan netmask 255.255.255.0
4. Langkah berikutnya adalah merestart jaringan agar IP pada ubuntu berubah.
   Command : /etc/init./d/networking restart
5. Konfigurasi default-zones
   Lalu kita konfigurasi forward dan reverse default-zones nya
   Dengan command : nano /etc/bind/named.conf.default-zones
   Disini kalian menggunakan domain sendiri untuk konfigurasi DNS server (db.namadomain). Disini saya menggunakan domain db.vgax sebagai contoh. Dan db.192 agar sama dengan IP. Dan dari konfigurasi di atas db.vgax adalah file forward dan db.192 adalah file reversenya.
6. Copy file forward db.local
   Salin file dari db.local ke db.namadomain
   contoh command : cp db.local db.vgax
   Jika kalian masih belum berada pada directory bind, maka masukkan command : cp /etc/bind/db.local /etc/bind/db.vgax
   Sesuaikan file db. sesuai nama domain kalian.

   Salin file ini bertujuan agar file asli tidak rusak ketika kita melakukan edit pada file tersebut. Jadi ketika kita lupa kita tidak akan kehilangan file tersebut.
7. Copy file reverse db.127
   Salin file dari db.127 ke db.192
Karena saya memakai 192 maka commandnya : cp db.127 db.192
   Jika kalian masih belum berada pada directory bind, maka masukkan command : cp /etc/bind/db.127 /etc/bind/db.192
8. Edit file forward dan reverse
   Setelah itu edit file db.vgax dan db.192
9. Pengecekkan dan load serial file
   Setelah itu kita cek apakah ada salah pengetikkan pada script
   Dengan command : named-checkconf
   Lalu load file forward dan reversenya
   Command : named-checkzone db.vgax db.192
   Setelah OK itu artinya file berhasil di load
10. Ganti nameserver
   Setelah selesai saatnya kita mengganti nameserver sesuai dengan IP yang kita setting tadi
   buka file resolv.conf dengan mengetikkan command : nano /etc/resolv.conf
   lalu isikan nameserver nya
11. Start bind9
   Terakhir kita Start service aplikasi bind9
   Command : etc/init.d/bind9 start
   Jika ada tanda OK itu artinya bind9 berhasil dijalankan
12. Mengecek DNS
   Kita tinggal mengecek apakah DNS berhasil disetting menggunakan nslookup
   Jika terjadi error itu artinya konfigurasi ada yang salah.

## Prinsip Kerja Proxy Server
   Cara kerja proxy server adalah client yang tersambung dengan proxy server dan meminta layanan tertentu seperti file, koneksi, akses web page, ataupun lainnya. Proxy server yang digunakan akan mengevaluasi permintaan layanan tersebut sesuai dengan aturan filternya. Sebagai contoh, proxy server dapat menyaring traffic berdasarkan IP (Internet Protocol) address. Jika permintaan itu divalidasi oleh fiternya, maka proxy akan menyediakan apa yang diminta dengan menyambung ke server yang diminta dan meminta layanan dari server tersebut untuk clientnya.

## Installasi dan Konfigurasi Proxy Server
1. Install aplikasi Squid3
   Masuklah sebagai root dengan perintah sudo su, lalu install aplikasi Squid3 dengan perintah “apt-get install squid3”
2. Mengubah alamat IP
   Ketikkan perintah berikut di terminal: “nano /etc/network/interfaces”
3. Lalu masukkan alamat IP yang akan digunakan untuk proxy server
   Konfigurasi Proxy Server<br>
![](http://www.immersa-lab.com/wp-content/uploads/2018/02/3.jpg)<br>
   Edit isi file sesuai dengan gambar diatas, untuk alamat IP sesuaikan dengan alamat IP yang kalian butuhkan
4. Restart network
   Langkah selanjutnya merestart jaringan agar IP pada Ubuntu berubah, ketikan perintah “/etc/init.d/networking restart” pada terminal untuk merestart jaringan.
5. Mengkonfigurasi file squid
   Masuklah pada direktori squid lalu buka file konfigurasi squid dengan mengetikan perintah “nano squid.conf”.
   Lalu cari baris “And finally deny all other access to this proxy” dengan kombinasi tombol Ctrl+W, edit dan tambah file konfigurasi squid sesuai gambar berikut.<br>
![](http://www.immersa-lab.com/wp-content/uploads/2018/02/7.jpg)<br>
6. Membuat file “urlblok.txt” pada direktori squid
   Langkah selanjutnya membuat file urlblok.txt pada direktori squid untuk memblok situs-situs  yang kita inginkan.
7. Mengkonfigurasi jaringan browser
   Bukalah browser anda, Open menu-Preferences-Advanced-Network-Setting dan lakukan konfigurasi sesuai gambar berikut.<br>
![](http://www.immersa-lab.com/wp-content/uploads/2018/02/9.jpg)
<br>
8. Buka situs yang kita setting pada urlblok.txt
   Bukalah situs yang kita blokir dan tampilan situs akan terblokir
   Tampilan situs akan error dan tidak bisa di buka.<br>
9. Menambahkan Authentication
   kita bisa menambahkan authentication atau hak akses berupa Username dan Password dengan menginstall “Apache2-utils” dengan mengetikkan perintah “apt-get install apache2-utils” pada terminal.<br>
10. Mengubah isi konfigurasi squid
   Buka kembali kofigurasi squid dan edit isi file squid.conf sesuai gambar berikut.<br>
11. Membuat hak akses
   Ketikkan perintah “htpasswd –c /etc/squid.users [nama user]” pada terminal untuk membuat hak akses.
   Lalu berikan password sesuai yang kita inginkan dan lakukan konfirmasi terhadap konfigurasi untuk hak akses dengan mengetikkan perintah “chmod o+r /etc/squid/users” pada terminal.<br>
12. Buka situs yang kita blokir
   Buka kembali situs yang telah kita blokir dan proxy akan meminta hak akses untuk membuka situs.

![](http://www.immersa-lab.com/wp-content/uploads/2018/02/14.jpg)