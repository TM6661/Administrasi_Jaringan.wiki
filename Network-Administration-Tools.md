## Tools yang dipakai untuk melakukan Administrasi Jaringan

Secara praktis terdapat beberapa tool yang dapat dimanfaatkan dalam melakukan troubleshooting jaringan, seperti tool ping, traceroute, SSH, dll.
Beberapa tool yang sering digunakan nantinya dalam administrasi sehari-hari adalah :<br>
1. Telnet<br>
   Perintah remote mesin ini hampir sama penggunaan dengan telnet yang ada di Linux atau Windows.

   [admin@routerku] > system telnet ?

   Perintah diatas untuk melihat sekilas paramater apa saja yang ada. Misalnya mesin remote dengan ip address                  192.168.0.21 dan port 23. Maka

   [admin@routerku] > system telnet 192.168.0.21

   Penggunaan telnet sebaiknya dibatasi untuk kondisi tertentu dengan alasan keamanan, seperti kita ketahui, packet data yang dikirim melalui telnet belum di enskripsi. Agar lebih amannya kita pergunakan SSH.<br>

2. SSH<br>
   Sama dengan telnet perintah ini juga diperlukan dalam remote mesin, serta pringsipnya sama juga parameternya dengan   perintah di Linux dan Windows.

   [admin@routerku] > system ssh 192.168.0.21

   Parameter SSH diatas, sedikit perbedaan dengan telnet. Jika lihat helpnya memiliki parameter tambahan yaitu user.

   [admin@routerku] > system ssh ?
   The SSH feature can be used with various SSH Telnet clients to securely connect  to and administrate the router

   user -- User name
   port -- Port number

   [admin@routerku] >

   Misalkan kita akan melakukan remote pada suatu mesin dengan sistem operasinya Linux, yang memiliki Account, username Root dan Password 123456 pada Address 66.213.7.30. Maka perintahnya,

   [admin@routerku] > system ssh 66.213.7.30 user=root
   root@66.213.7.30's password:<br>
3. Traceroute<br>
   Mengetahui hops atau router apa saja yang dilewati suatu packet sampai packet itu terkirim ke tujuan, lazimnya kita menggunakan traceroute. Dengan tool ini dapat di analisa kemana saja route dari jalannya packet.
   Misalkan ingin mengetahui jalannya packet yang menuju server yahoo, maka:

   [admin@routerku] > tool traceroute yahoo.com ADDRESS STATUS<br>
   1 63.219.6.nnn 00:00:00 00:00:00 00:00:00<br>
   2 222.124.4.nnn 00:00:00 00:00:00 00:00:00<br>
   3 192.168.34.41 00:00:00 00:00:00 00:00:00<br>
   4 61.94.1.253 00:00:00 00:00:00 00:00:00<br>
   5 203.208.143.173 00:00:00 00:00:00 00:00:00<br>
   6 203.208.182.5 00:00:00 00:00:00 00:00:00<br>
   7 203.208.182.114 00:00:00 00:00:00 00:00:00<br>
   8 203.208.168.118 00:00:00 00:00:00 00:00:00<br>
   9 203.208.168.134 timeout 00:00:00 00:00:00<br>
   10 216.115.101.34 00:00:00 timeout timeout<br>
   11 216.115.101.129 timeout timeout 00:00:00<br>
   12 216.115.108.1 timeout timeout 00:00:00<br>
   13 216.109.120.249 00:00:00 00:00:00 00:00:00<br>
   14 216.109.112.135 00:00:00 timeout timeout<br>

4. Sniffer
   Kita dapat menangkap dan menyadap packet-packet yang berjalan di jaringan kita, tool ini telah disediakan oleh Mikrotik yang berguna dalam menganalisa trafik.

   [admin@routerku] > tool sniffer
   Packet sniffering

   .. -- go up to tool
   start -- Start/reset sniffering
   stop -- Stop sniffering
   save -- Save currently sniffed packets
   packet/ -- Sniffed packets management
   protocol/ -- Protocol management
   host/ -- Host management
   connection/ -- Connection management
   print --
   get -- get value of property
   set --
   edit -- edit value of property
   export --

   Untuk memulai proses sniffing dapat menggunakan perintah Start, sedangkan menghentikannya dapat menggunaka perintah Stop.

   [admin@routerku] > tool sniffer start

   Proses sniffing sedang dikerjakan, tunggu saja beberapa lama, kemudian ketikkan perintah stop jika ingin menghentikannya. Melihat hasil packet yang ditangkap dapat menggunakan perintah print, untuk mengeksportnya dalam bentuk file dapat digunakan perintah export.