## Konsep Remote Connection
   Remote server adalah server yang anda akses sebagai bagian dari proses client tanpa membuka koneksi terpisah, berbeda, ataupun langsung. SQL Server mengatur komunikasi antar server menggunakan RPC. SQL Server yang client terkoneksi oleh client yang bersangkutan membuka koneksi lain ke remote server dan mengajukan permintaan stored procedure ke remote server. Setiap hasil yang dikirim melewati server local, yang mana nantinya juga akan melewatkan hasilnya ke aplikasi client yang memulainya

## Contoh Remote Connection

   Pengguna yang memanggil ke jaringan dari rumah menggunakan modem analog atau koneksi ISDN akan mendial ke server akses remote. Setelah pengguna dikonfirmasi ia dapat mengakses drive dan printer bersama seolah-olah ia secara fisik terhubung ke LAN kantor.

   FTP Server ini merupakan server yang bertindak sebagai protokol pada internet untuk memungkinkan setiap pengguna    agar bisa melakukan transfer dan pertukaran file dengan sebuah server dalam jaringan internet.

## Instalasi dan konfigurasi Telnet.
  #sudo apt-get update<br>
  #sudo apt-get -y install telnetd<br>
Jika installasi sudah selesai, kita sudah bisa meremote server dari client. Untuk meremote server, kita bisa menggunakan terminal jika sistem operasi client yang digunakan adalah linux. Namun jika sistem operasi client yang digunakan adalahwindows, kita bisa memanfaatkan aplikasi putty (silahkan download dari internet). Berikut pengujian saat menggunakan client linux ubuntu.

## Merubah Default Port Telnet
   Secara default, telnet menggunakan port 23. Jika kita menggunakan port default tersebut, maka kemungkinan orang-orang yang tidak bertanggung jawab membobol server kita akan sangat besar, karena semua orang tahu pasti bahwa port default yang digunakan telnet adalah 23. Untuk itu, sangat disarankan merubah port default telnet dengan alasan keamanan.

   Kita akan tetap menggunakan topologi yang sama dengan pembahasan sebelumnya, hanya saja kita akan mengganti port telnet menjadi 29. Namun sebelumnya, kita harus memastikan apakah port 29 digunakan oleh service lain atau. Jika port 29 ternyata telah digunakan oleh service lain, maka kita harus mencari port lain.
   Berikut langkah yang perlu dilakukan untuk merubah port telnet.
   #nano /etc/services
   Perintah pertama (nano /etc/services) digunakan untuk mengedit file /etc/services, pada file ini kita akan merubah port telnet dari 23 menjadi 29. Cari pada bagian yang ditunjukkan dengan teks warna hijau. Untuk mempercepat pencarian, gunakan fasilitas pencarian dengan menekan tombol kombinasi ctrl+w kemudian ketikkan kata kunci pencarian dengan telnet. Selanjutnya rubah angka 23 menjadi 29. Simpan perubahan yang dilakukan crtl+x yes, dan restart komputer dengan perintah kedua ( reboot ).

## Pengujian Telnet
   sudo /etc/init.d/xinetd status
   telnet serverip
   telnet 29/tcp
   sudo /etc/init.d/xinetd restart

## Konsep FTP Server
   Pada FTP terdapat sebuah model FTP, model FTP adalah standar yang mampu mendeskripsikan sebuah operasi sederhana. Model FTP memiliki tugas mendefinisikan perintah yang berpartisipasi dalam sebuah perpindahan file dari kedua kanal komunikasi yang terbentuk serta komponen-komponen FTP yang mengatur kedua kanal dan definisi terminologi yang digunakan untuk komponen-komponen tersebut.
   Sesuai namanya yaitu file transfer protocol (FTP) yang berarti segala prosesnya masuk dalam protokol client dan server. Client FTP disebut sebagai user, dimana para pengguna FTP melakukan perintah dan proses dari mesin yang disebut client. Proses ini berupa serangkaian operasi pada perangkat lunak FTP. Sedangkan pengertian File transfer protocol server atau FTP server adalah tempat dimana FTP client terhubung dan melakukan proses yang berlangsung.

## Intallasi FtP Server
   Masuklah sebagai root dengan perintah sudo su, lalu install aplikasi vsftpd dengan perintah “apt-get install vsftpd”.
   Instal aplikasi NFS dengan perintah “apt-get install nfs-kernel-server”.

## Mengubah alamat IP
   Ketikkan perintah berikut di terminal: “nano /etc/network/interfaces”
   Lalu masukkan alamat IP yang akan digunakan untuk proxy server
   Edit isi file sesuai dengan gambar diatas, untuk alamat IP sesuaikan dengan alamat IP yang kalian butuhkan.

## Restart network
   Langkah selanjutnya merestart jaringan agar IP pada Ubuntu berubah, ketikan perintah “/etc/init.d/networking restart” pada terminal untuk merestart jaringan.

## Mengkonfigurasi file vsftpd
   Masuklah pada direktori squid lalu buka file konfigurasi squid dengan mengetikan perintah “nano /etc/vsftpd.conf”.
   Lalu cari baris “allow anonymous FTP” dengan kombinasi tombol Ctrl+W, disable anonymous agar anonymous user tidak bisa masuk dan pastikan tidak ada tanda pagar di depan anonymous_enable=NO.

## Start service FTP untuk menjalankan vsftpd
   Ketikkan perintah “/etc/init.d/vsftpd start” untuk menjalankan vsftpd.

## Buat sebuah file bernama ftp1.txt pada direktori /srv/ftp
   Langkah selanjutnya masuk pada direktori /srv/ftp dan buat file bernama ftp1.txt (buat file sesuai keinginan kita).
   Lalu isi file sesuai keinginan kita.
## Membuat layanan Authenticated FTP.
   Langkah selanjutnya membuat layanan authenticated FTP untuk memberikan hak akses pada user yang kita izinkan.
   Lalu isi data untuk user yang diberi hak akses.
## Restart service vsftpd
   Restart jaringan pada vsftpd dengan perintah “/etc/init.d/vsftpd restart”.
## Testing FTP
   Buka web browser anda lalu ketikkan “ftp://domain_anda atau ftp://no_IP
   Masukkan username dan password user yang telah dibuat sebelumnya, jika berhasil maka anda bisa masuk ke dalam home user tersebut.
## Konsep SSH
   Jika saat ini Anda menggunakan Linux atau Mac, maka bukan perkara yang sulit saat menggunakan SSH. Bilamana Anda menggunakan Windows, maka Anda perlu memiliki SSH client untuk membuka koneksi SSH. SSH client yang paling banyak digunakan adalah PuTTY. Informasi selengkapnya bisa Anda baca di sini.
   Untuk pengguna Mac dan Linux, buka program terminal dan kemudian ikuti prosedurnya di bawah ini:
   SSH command terdiri atas 3 bagian berbeda:<br>
ssh {user}@{host}

   Command SSH key memberi perintah pada sistem Anda bahwa Anda ingin membuka Koneksi Secure Shell yang dienkripsi. {user} merujuk pada akun yang ingin Anda akses. Misalnya, Anda ingin mengakses pengguna root, yang pada dasarnya sama untuk administrator sistem dengan hak lengkap untuk memodifikasi apa pun pada sistem. {host} merujuk pada komputer yang ingin Anda akses. Bisa jadi ini adalah alamat IP (misalnya, 244.235.23.19) atau nama domain (misalnya, www.xyzdomain.com).

   Pada saat Anda menekan tombol Enter, Anda akan diminta untuk memasukkan password untuk akun yang diminta. Ketika Anda mengetikkan password, Anda tidak akan melihat apa pun di layar. Padahal, password Anda sedang ditransmisikan. Setelah memasukkan password, tekan tombol Enter sekali lagi. Jika password yang Anda masukkan sudah benar, maka akan muncul jendela terminal remote.

## Konsep SFTP

   SFTP (Secure File Transfer Protocol), SFTP ini sama seperti FTP yaitu sebagai metode yang digunakan untuk mentransfer file atau berbagai data melalui sebuah jaringan. Hanya saja SFTP ini mentransfer file melalui SSH dan tentunya menggunakan port dari ssh yaitu 22. Sesuai dengan nama nya yaitu SFTP (Secure File Transfer Protocol) dikarenakan protocol ini dirancang untuk melakukan manajemen file, transfer file dan fungsi akses lain yang lebih aman dari protocol sebelumnya yaitu FTP. Jika kalian tahu, SFTP ini adalah kombinasi dari FTP dan SCP, sehingga terdapat kombinasi fleksibilitas FTP dan keamanan SCP.

   Ini suatu pembaruan yang sangat bagus dari pendahulunya yaitu FTP (File Transfer Protocol), yang digunakan hanya untuk melakukan transfer file atau data saja. Dan dibandingkan dengan protocol sebelumnya yaitu SCP, SFTP ini memungkinkan kita dapat melakukan remote file atau dapat dikatakan protocol transfer file jarak jauh dengan metode ssh.

   Sedangkan SCP (Secure Copy) ini adalah sebuah protocol dan didalamnya juga terdapat program untuk melakukan penyalinan yang aman.

   Jadi dengan adanya kombinasi antara FTP dan SCP ini kita dapat melakukan transfer file dengan terjamin keamanannya, dan juga kita dapat memungkinkan melakukan remote file atau dapat dikatakan transfer file jarak jauh. Jadi SFTP ini merupakan sebagai penyedia layanan yang menyediakan akses file, transfer file, dan fungsi manajemen diatas data yang terpercaya dan bahkan manipulasi file. Sedangkan SCP ini digunakan untuk memberikan transfer data yang kedap dari gangguan, karena SCP mempunyai program yang dapat melakukan penyalinan aman.
## Intall dan Konfigurasi SSh

   $ sudo apt-get install ssh

   $ sudo nano /etc/ssh/sshd_config

   sudah berhasil masuk ke ssh server, namun masih menggunakan port yang default (22), biasanya para administrator system mengubah no port yang agak susah untuk ditebak misalkan port 4012

## Mengubah port default ssh server

   nano /etc/ssh/sshd_config

   Port 4012 #baris 5 PermitRootLogin no #baris 28

   tujuan dari itu adalah supaya user root tidak diperbolehkan login pada ssh

   kemudian restart ssh nya

   /etc/init.d/ssh restart

   setelah itu langsung dicoba dari sis klien
## Install SFTPD

   sudo apt-get install proftpd

   Pilih “stand alone” ketika muncul pilihan saat installasi.

   Setelah terinstall, pastikan kita sudah masuk sebagai akun root, edit file /etc/proftpd/proftpd.conf

   nano /etc/proftpd/proftpd.conf

   Ubah ServerName dengan domain atau IP server.

   ServerName "domain/IP"

   Hilangkan # pada DefaultRoot

   Save konfigurasinya

## Configure SFTP Access with ProFTPd

   Buat file konfigurasi untuk dapat mengaktifkan SFTP pada folder conf.d/ :

   nano /etc/proftpd/conf.d/sftp.conf

   Konfigurasinya hampir sama dengan Apache, kalau sudah terbiasa mengkonfigurasi Apache maka ini akan jadi sangat mudah, kalau belum pernah pun juga akan mudah.