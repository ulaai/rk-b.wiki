<div align=````"center">
<h1>DOKUMEN SPESIFIKASI KEBUTUHAN PERANGKAT LUNAK</h1>

<h4>Sistem Reservasi Ruangan</h4>
<br>
Dipersiapkan oleh: Kelompok 6<br>
5114100076 Muhammad Faishal Ilham<br>
5114100104 Fatihah Ulya Hakiem<br>
5114100105 Ivaldy Putra Lifiari<br>
<br>
<h2>Jurusan Teknik Informatika - Institut Teknologi Sepuluh Nopember<br>
Kampus ITS Keputih Sukolilo Surabaya<br></h2>
</div>
<br>
<h3>1 Pendahuluan</h3>
<h4>1.1 Tujuan Penulisan Dokumen</h4>
<p>Dokumen ini berisi Spesifikasi Kebutuhan Perangkat Lunak (SKPL) atau Software Requirement Spesification (SRS) untuk Sistem Reservasi Ruangan. Tujuan penulisan dokumen ini adalah memberikan penjelasan mengenai hasil perangkat lunak yang akan dibangun baik berupa gambaran umum maupun penjelasan secara detil dan menyeluruh.
Dokumen ini akan digunakan sebagai bahan acuan dalam proses pengembangan dan sebagai bahan evaluasi pada saat proses pengembangan perangkat lunak maupun diakhir pengembangannya. Dengan adanya dokumen SKPL ini diharapkan pengembangan perangkat lunak akan lebih terarah dan terfokus serta tidak menimbulkan ambiguitas terutama bagi para pengambang perangkat lunak sistem lapangan.</p>

<h4>1.2 Lingkup Masalah</h4>
<p>Perangkat lunak yang dibangun adalah Sistem Reservasi Ruangan, yaitu perangkat lunak yang dapat memudahkan para mahasiswa terutama mahasiswa Teknik Informatika ITS dalam melakukan peminjaman ruangan di jurusan Teknik Informatika ITS.<br> 
Dengan adanya Sistem Reservasi Ruangan ini diharapkan agar urusan peminjaman ruangan di jurusan Teknik Informatika ITS dapat dipermudah.</p>

<h4>1.3 Definisi dan Istilah</h4>
Berikut adalah daftar definisi dan istilah penting yang digunakan dalam dokumen SKPL ini:<br>
<ul>
<li>SRS : Software Requirements Specification</li>
<li>SKPL : Spesifikasi Kebutuhan Perangkat Lunak, Dokumen hasil analisis yang berisi spesifikasi kebutuhan perangkat lunak.</li>
<li>IEEE : Institute of Electrical and Electronics Engineering, Standar internasional untuk pengembangan dan perancangan produk.</li>
<li>ANSI : American National Standard Institute, Lembaga Standardisasi Amerika.</li>
<li>TBD : To Be Defined</li>
</ul>

<h4>1.4 Aturan Penamaan dan Penomoran</h4>
<p>Penulisan dokumen SKPL ini menggunakan berbagai macam aturan penamaan dan penomoran yang berbeda-beda untuk beberapa bagian tertentu. Aturan penamaan dan penomoran yang digunakan berdasarkan hal/bagian tersebut adalah seperti yang tercantum pada Tabel 1 berikut ini.</p>

<h4>1.5 Referensi</h4>
Dokumen-dokumen yang digunakan sebagai referensi dalam pembuatan SKPL ini adalah sebagai berikut :<br>
<ul>
<li>Dokumen Software Requirement Spesification (SRS) – IEEE tahun 1999 oleh Karl E. Wiegers.</li>
<li>Software Engineering, Aparctitioner’s Approach 5th edition, Roger S Pressman, Mc Graw Hill, 2001.</li>
<li>Panduan Penggunaan dan Pengisian Spesifikasi Perangkat Lunak (SKPL), Jurusan Teknik Informatika, Institut Teknoogi Bandung, 2000.</li>
<li>Panduan Pengisian Spesifikasi Perangkat Lunak (SKPL) Beroriantasi Proses, Jurusan Teknik Informatika, Institut Teknologi Bandung</li>
</ul>

<h4>1.6 Ikhtisar Dokumen</h4>
Dokumen ini secara garis besar terdiri dari tiga bab dengan perincian sebagai berikut:
<ul>
<li>Bab 1 Pendahuluan, merupakan pengantar dokumen SKPL ini yang berisi tujuan penulisan dokumen, lingkup masalah, juga memuat definisi dan istilah yang digunakan serta deskripsi umum dokumen yang merupakan ikhtisar dokumen SKPL.</li>
<li>Bab 2 Deskripsi Global Perangkat Lunak, mendefinisikan perspektif produk perangkat lunak serta asumsi dan ketergantungan yang digunakan dalam pengembangan Sistem Reservasi Ruangan. </li>
<li>Bab 3 Deskripsi Rinci Kebutuhan, mendeskripsikan kebutuhan khusus bagi Sistem Informasi Lapangan, yang meliputi kebutuhan antarmuka eksternal, kebutuhan fungsionalitas, kebutuhan performansi, batasan perancangan, atribut sistem perangkat lunak, dan kebutuhan lain dari Sistem Reservasi Ruangan</li>
</ul>

<h3>2. Deskripsi Umum Perangkat Lunak</h3>
<h4>2.1 Deskripsi Umum Sistem</h4>

<h4>2.2 Fungsi Produk</h4>
Perangkat Lunak Sistem Reservasi Ruangan ini mempunyai beberapa fungsi utama, antara lain:<br>
<ol>
<li>(UC-001) Pengguna dapat membuat akun baru</li>
<li>(UC-002) Pengguna dapat mengubah akun</li>
<li>(UC-003) Pengguna dapat melihat jadwal peminjaman</li>
<li>(UC-004) Pengguna dapat mengirim proposal peminjaman ruangan</li>
<li>(UC-005) Ketua Jurusan dapat memberi izin peminjaman ruangan</li>
<li>(UC-006) Admin dapat memberi izin peminjaman ruangan</li>
</ol>

<h4>2.3 Karakteristik Pengguna</h4>
Karakteristik pengguna dari Sistem Reservasi Ruangan dapat dijabarkan dalam tabel sebagai berikut:<br>
<h5>Ketua Jurusan</h5>
<ul>
<li>Tugas: Pemegang keputusan tertinggi dalam pemberian izin peminjaman ruangan</li>
<li>Hak akses ke aplikasi: Memberi keputusan dalam perizinan peminjaman suatu ruangan</li>
<li>Kemampuan yang harus dimiliki:<br>
<ul>
<li>Harus bisa mengoperasikan komputer</li>
<li>Harus bisa menggunakan internet</li>
</ul>
</li>
</ul>

<h5>Administrator</h5>
<ul>
<li>Tugas: Memanajemen Sistem Reservasi dan mengawasi perizinan peminjaman ruangan</li>
<li>Hak akses ke aplikasi: Memberi keputusan dalam perizinan peminjaman suatu ruangan</li>
<li>Kemampuan yang harus dimiliki:<br>
<ul>
<li>Harus bisa mengoperasikan komputer</li>
<li>Harus bisa menggunakan internet</li>
<li>Harus bisa menggunakan database</li>
</ul>
</li>
</ul>

<h5>User Mahasiswa Teknik Informatika ITS</h5>
<ul>
<li>Tugas: Meminjam ruangan</li>
<li>Hak akses ke aplikasi: Dapat mengirim proposal untuk meminjam ruangan</li>
<li>Kemampuan yang harus dimiliki:<br>
<ul>
<li>Harus bisa mengoperasikan komputer</li>
<li>Harus bisa menggunakan internet</li>
</ul>
</li>
</ul>

<h5>User Mahasiswa non Teknik Informatika ITS</h5>
<ul>
<li>Tugas: Meminjam ruangan dan membayar biaya peminjaman nya</li>
<li>Hak akses ke aplikasi: Dapat mengirim proposal untuk meminjam ruangan</li>
<li>Kemampuan yang harus dimiliki:<br>
<ul>
<li>Harus bisa mengoperasikan komputer</li>
<li>Harus bisa menggunakan internet</li>
</ul>
</li>
</ul>

<h4>2.4 Batasan</h4>
Pengembangan Sistem Reservasi Ruangan memiliki batasan-batasan sebagai berikut:<br>
<ol>
<li>Sistem Reservasi Ruangan dibuat menggunakan bahasa HTML</li>
<li>Interface nya menggunakan tampilan yang sederhana</li>
<li>Kapasitas memori yang terbatas digunakan untuk menyimpan gambar profil pengguna, data pengguna, status peminjaman ruangan, dan proposal peminjaman</li>
<li>Software pendukung yang digunakan adalah Sublime Text</li>
</ol>

<h4>2.5 Lingkungan Operasi</h4>
Perangkat lunak Sistem Reservasi Ruangan akan berfungsi dengan spesifikasi:
<ol>
<li>Platform sistem operasi: Microsoft Windows</li>
<li>Versi sistem operasi: Windows Server 2003/XP SP2/Vista/7/8/10</li>
<li>Kerangka kerja: HTML, PHP</li>
</ol>

<h3>3. Deskripsi Umum Kebutuhan</h3>
<h4>3.1 Kebutuhan Antarmuka Eksternal</h4>
<h5></h5>
<h5></h5>
<h5></h5>