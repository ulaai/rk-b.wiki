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
<li>(UC-001) Mahasiswa dapat membuat akun baru</li>
<li>(UC-002) Mahasiswa dapat mengubah akun</li>
<li>(UC-003) Mahasiswa dapat melihat jadwal peminjaman</li>
<li>(UC-004) Mahasiswa dapat mengirim proposal peminjaman ruangan</li>
<li>(UC-005) Ketua Jurusan dapat memberi izin peminjaman ruangan</li>
<li>(UC-006) Admin dapat memberi izin peminjaman ruangan</li>
<li>(UC-007) Mahasiswa mendapatkan perizinan</li>
<li>(UC-008) Mahasiswa selesai melakukan peminjaman</li>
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
<li>Sistem Reservasi Ruangan dibuat menggunakan bahasa HTML dan PHP</li>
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
<h5>3.1.1 Antarmuka Pengguna</h5>
<p>Sistem Reservasi Ruangan menggunakan Graphic User Interface (GUI). Pengguna dapat berinteraksi dengan sistem menggunakan keyboard dan mouse.</p>
<h5>3.1.2 Antarmuka Perangkat Keras</h5>
<p>Sistem Reservasi Ruangan berjalan di komputer server. Semua komputer harus saling terhubung dengan internet.</p>
<h5>3.1.3 Antarmuka Perangkat Lunak</h5>
<p>Sistem Reservasi Ruangan adalah program yang akan dibangun menggunakan bahasa HTML dan PHP dan akan berjalan di semua web browser</p>
<h5>3.1.4 Antarmuka Komunikasi</h5>
<p>Sistem Reservasi Ruangan merupakan sistem yang terhubung di jaringan internet.</p>

<h4>3.2 Deskripsi Fungsional</h4>
<h5>3.2.1 Fungsi 1: Membuat Akun Baru</h5>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-001</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Membuat Akun Baru</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>Mahasiswa Teknik Informatika ITS<br>Mahasiswa non Teknik Informatika ITS</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini digunakan ketika user melakukan Sign Up pada sistem agar user dapat melakukan peminjaman ruangan</td>
  </tr>
  <tr>
    <td>Kondisi Awal</td>
    <td>Pengguna belum memiliki akun untuk meminjam ruangan</td>
  </tr>
  <tr>
    <td>
      Alur Normal:<br>
      1. User masuk ke halaman membuat akun baru<br>
      2. Sistem menampilkan form untuk mendaftarkan pengguna baru<br>
      3. User memasukkan nama, nrp, email, nomor telepon, dan alamat<br>
      4. Sistem memeriksa apakah input dari pengguna adalah valid<br>
      5. Sistem menyimpan input dari pengguna kedalam database<br>
      6. Selesai menciptakan akun baru
    </td>
    <td>
      Informasi yang terkait:<br>
      1. -<br>
      2. form pendaftaran<br>
      3. nama, nrp, email, nomor telepon, alamat<br>
      4. nama, nrp, email, nomor telepon, alamat<br>
      5. -<br>
      6. -<br>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      Alur Alternatif:<br>
      5b. Input pada sistem tidak valid<br>
      5.b.1. Sistem menampilkan notifikasi bahwa input tidak valid <br>
      5.b.2. Sistem kembali ke alur nomor 2
    </td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Pengguna sudah memiliki akun yang terdaftar didalam database pada sistem</td>
  </tr>
</table>

<h5>3.2.2 Fungsi 2: Mengubah Akun</h5>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-002</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Mengubah Akun</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>Mahasiswa Teknik Informatika ITS<br>Mahasiswa non Teknik Informatika ITS</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini bertujuan untuk menunjukkan bagaimana cara mengubah data pada suatu akun</td>
  </tr>
  <tr>
    <td>Kondisi Awal</td>
    <td>Pengguna sudah memiliki akun didalam database</td>
  </tr>
  <tr>
    <td>
      Alur Normal:<br>
      1. User masuk ke halaman mengubah akun<br>
      2. Sistem menampilkan halaman yang menunjukkan detail akun milik pengguna<br>
      3. User mengubah nilai dari dari data yang sudah ada<br>
      4. Sistem memeriksa apakah input dari pengguna adalah valid<br>
      5. Sistem memperbaharui input dari pengguna kedalam database<br>
      6. Selesai mengubah akun
    </td>
    <td>
      Informasi yang terkait:<br>
      1. -<br>
      2. nama, nrp, email, nomor telepon, alamat<br>
      3. nama, nrp, email, nomor telepon, alamat<br>
      4. nama, nrp, email, nomor telepon, alamat<br>
      5. -<br>
      6. -<br>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      Alur Alternatif:<br>
      5b. Input pada sistem tidak valid<br>
      5.b.1. Sistem menampilkan notifikasi bahwa input tidak valid <br>
      5.b.2. Sistem kembali ke alur nomor 2
    </td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Data pengguna sudah diperbaharui didalam database</td>
  </tr>
</table>

<h5>3.2.3 Fungsi 3: Melihat Jadwal Peminjaman</h5>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-003</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Melihat Jadwal Peminjaman</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>Ketua Jurusan<br>Mahasiswa Teknik Informatika ITS<br>Mahasiswa non Teknik Informatika ITS</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini bertujuan untuk menunjukkan bagaimana pengguna dapat melihat jadwal yang menunjukkan ruangan-ruangan yang tersedia dan ruangan-ruangan yang sudah dipesan</td>
  </tr>
  <tr>
    <td>Kondisi Awal</td>
    <td>Pengguna sudah melakukan login kedalam sistem</td>
  </tr>
  <tr>
    <td>
      Alur Normal:<br>
      1. User masuk ke halaman untuk melihat jadwal<br>
      2. Sistem menampilkan jadwal-jadwal dari seluruh ruangan<br>
      3. User dapat mencari dan menambahkan filter pencarian berdasarkan kebutuhan (waktu, tipe ruang, status ketersediaan ruang)<br>
      4. Sistem menampilkan semua ruangan yang cocok dengan pencarian user<br>
    </td>
    <td>
      Informasi yang terkait:<br>
      1. -<br>
      2. nama ruang, tanggal<br>
      3. nama ruang, tanggal, waktu, tipe ruang, status<br>
      4. nama ruang, tanggal, waktu, tipe ruang, status<br>
    </td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Pengguna dapat melihat semua jadwal ruangan dan juga status peminjamannya</td>
  </tr>
</table>

<h5>3.2.4 Fungsi 4: Mengirim Proposal Peminjaman Ruangan</h5>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-004</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Mengirim Proposal Peminjaman Ruangan</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>Mahasiswa Teknik Informatika ITS<br>Mahasiswa non Teknik Informatika ITS</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini bertujuan untuk menunjukkan bagaimana pengguna dapat mengirimkan proposal dan meminta perizinan dari Ketua Jurusan dan Administrator</td>
  </tr>
  <tr>
    <td>Kondisi Awal</td>
    <td>Pengguna sudah melihat jadwal dan belum meminjam ruangan</td>
  </tr>
  <tr>
    <td>
      Alur Normal:<br>
      1. User masuk ke halaman untuk Apply Proposal<br>
      2. Sistem menampilkan halaman yang menunjukkan detail ruangan yang dipilih<br>
      3. User menekan tombol "Submit Proposal"<br>
      4. Sistem menampilkan pop up untuk user mengunggah proposal nya<br>
      5. User memilih proposal yang ingin diunggah<br>
      6. User menekan tombol "submit"<br>
      7. Sistem memerika ukuran dan ekstensi dokumen proposal<br>
      8. Sistem menyimpan proposal kedalam database<br>
      9. Sistem menampilkan notifikasi bahwa proposal telah dimasukkan kedalam sistem<br>
      10. Sistem memberikan notifikasi kepada Ketua Jurusan dan Administrator<br>
      11. Selesai mengirim proposal<br>
    </td>
    <td>
      Informasi yang terkait:<br>
      1. -<br>
      2. detail ruangan<br>
      3. detail ruangan<br>
      4. -<br>
      5. proposal<br>
      6. -<br>
      7. proposal<br>
      8. proposal<br>
      9. -<br>
      10. -<br>
      11. -<br>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      Alur Alternatif:<br>
      8b. Proposal yang diunggah tidak memenuhi kriteria<br>
      5.b.1. Sistem menampilkan notifikasi bahwa proposal tidak memenuhi kriteria <br>
      5.b.2. Sistem kembali ke alur nomor 4
    </td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Proposal untuk meminjam ruangan telah dikirim ke Ketua Jurusan</td>
  </tr>
</table>

<h5>3.2.5 Fungsi 5: Ketua Jurusan Memberi Izin Peminjaman Ruangan</h5>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-005</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Ketua Jurusan Memberi Izin Peminjaman Ruangan</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>Ketua Jurusan</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini bertujuan untuk menunjukkan bagaimana izin peminjaman oleh Ketua Jurusan diberikan kepada peminjam</td>
  </tr>
  <tr>
    <td>Kondisi Awal</td>
    <td>Ketua Jurusan telah masuk kedalam sistem dan menerima notifikasi bahwa ada peminjaman ruangan yang membutuhkan konfirmasi</td>
  </tr>
  <tr>
    <td>
      Alur Normal:<br>
      1. User masuk ke halaman untuk memberi perizinan<br>
      2. Sistem menampilkan halaman yang menunjukkan semua jadwal dan ruangan yang ingin dipinjam oleh mahasiswa<br>
      3. User memilih jadwal dan ruangan yang akan dikonfirmasi"<br>
      4. Sistem menunjukkan detail dari jadwal dan ruangan yang dipilih<br>
      5. User menekan tombol untuk menunjukkan proposal mahasiswa<br>
      6. Sistem menampilkan proposal<br>
      7. User membaca dan memeriksa proposal<br>
      8. User memberikan izin pada mahasiswa tersebut<br>
      9. Selesai melakukan pemberian perizinan
    </td>
    <td>
      Informasi yang terkait:<br>
      1. -<br>
      2. jadwal dan ruangan yang dipinjam<br>
      3. jadwal dan ruangan yang dipinjam<br>
      4. detail ruangan<br>
      5. -<br>
      6. proposal<br>
      7. proposal<br>
      8. -<br>
      9. -<br>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      Alur Alternatif:<br>
      8b. User tidak memberikan izin peminjaman ruangan<br>
      8.b.1. User memberikan alasan terkait tidak memberikan izin peminjaman ruangan <br>
      8.b.2. Sistem mengirimkan notifikasi ke mahasiswa bahwa proposal tidak diterima <br>
      8.b.3. Sistem kembali ke alur nomor 2
    </td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Ketua Jurusan memberikan atau tidak memberikan izin nya</td>
  </tr>
</table>

<h5>3.2.6 Fungsi 6: Administrator Memberi Izin Peminjaman Ruangan</h5>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-006</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Administrator Memberi Izin Peminjaman Ruangan</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>Administrator</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini bertujuan untuk menunjukkan bagaimana izin peminjaman oleh Administrator diberikan kepada peminjam</td>
  </tr>
  <tr>
    <td>Kondisi Awal</td>
    <td>Ketua Jurusan telah memberikan perizinan peminjaman ruangan</td>
  </tr>
  <tr>
    <td>
      Alur Normal:<br>
      1. User masuk ke halaman untuk memberi perizinan<br>
      2. Sistem menampilkan halaman yang menunjukkan semua jadwal dan ruangan yang telah disetujui oleh Ketua Jurusan<br>
      3. User memilih jadwal dan ruangan yang telah disetujui oleh Ketua Jurusan untuk dikonfirmasi"<br>
      4. Sistem menunjukkan detail dari jadwal dan ruangan yang dipilih<br>
      5. User menekan tombol untuk menunjukkan proposal mahasiswa<br>
      6. Sistem menampilkan proposal<br>
      7. User membaca dan memeriksa proposal<br>
      8. User memberikan izin pada mahasiswa tersebut<br>
      9. Selesai melakukan pemberian perizinan
    </td>
    <td>
      Informasi yang terkait:<br>
      1. -<br>
      2. jadwal dan ruangan yang dipinjam<br>
      3. jadwal dan ruangan yang dipinjam<br>
      4. detail ruangan<br>
      5. -<br>
      6. proposal<br>
      7. proposal<br>
      8. -<br>
      9. -<br>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      Alur Alternatif:<br>
      8b. User tidak memberikan izin peminjaman ruangan<br>
      8.b.1. User memberikan alasan terkait tidak memberikan izin peminjaman ruangan <br>
      8.b.2. Sistem mengirimkan notifikasi ke mahasiswa bahwa proposal tidak diterima <br>
      8.b.3. Sistem kembali ke alur nomor 2
    </td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Administrator memberikan atau tidak memberikan izin nya</td>
  </tr>
</table>

<h5>3.2.7 Fungsi 7: Mahasiswa Mendapatkan Perizinan</h5>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-007</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Mahasiswa Mendapatkan Perizinan</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>Mahasiswa Teknik Informatika<br>Mahasiswa Non Teknik Informatika</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini bertujuan untuk menunjukkan bagaimana user mendapatkan perizinan</td>
  </tr>
  <tr>
    <td>Kondisi Awal</td>
    <td>Ketua Jurusan dan Administrator telah memberikan perizinan peminjaman ruangan</td>
  </tr>
  <tr>
    <td>
      Alur Normal:<br>
      1. User masuk ke halaman untuk memeriksa status perizinan<br>
      2. Sistem menampilkan status peminjaman ruangan<br>
    </td>
    <td>
      Informasi yang terkait:<br>
      1. -<br>
      2. jadwal, status, dan ruangan yang dipinjam<br>
    </td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Mahasiswa melihat bahwa perizinan telah atau tidak diberikan</td>
  </tr>
</table>

<h5>3.2.8 Fungsi 8: Mahasiswa Selesai Meminjam Ruangan</h5>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-008</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Mahasiswa Selesai Meminjam Ruangan</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>Mahasiswa Teknik Informatika<br>Mahasiswa Non Teknik Informatika</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini bertujuan untuk menunjukkan bagaimana user menyatakan bahwa telah selesai meminjam ruangan</td>
  </tr>
  <tr>
    <td>Kondisi Awal</td>
    <td>Mahasiswa telah meminjam ruangan</td>
  </tr>
  <tr>
    <td>
      Alur Normal:<br>
      1. User masuk ke halaman untuk menghentikan peminjaman ruangan<br>
      2. Sistem menampilkan halaman untuk user selesai meminjam ruangan<br>
      3. User menekan tombol "Selesai" yang menunjukkan bahwa ruangan telah selesai dipinjam<br>
      4. Sistem mengubah status peminjaman ruangan menjadi selesai dipinjam<br>
    </td>
    <td>
      Informasi yang terkait:<br>
      1. -<br>
      2. status dan detail ruangan<br>
      1. -<br>
      2. status dan detail ruangan<br>
    </td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Mahasiswa telah selesai meminjam ruangan</td>
  </tr>
</table>