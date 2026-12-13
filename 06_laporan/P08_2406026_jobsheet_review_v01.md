No	| Kesimpulan
----------------------------------------------------------------------------------------------------------------------------------------
1	| Pertemuan 9 berfokus pada penyusunan class diagram desain Sistem Informasi Akademik berdasarkan tabel skenario SIA-UC08 Input Nilai Mata Kuliah, SIA-UC09 Lihat KHS, dan SIA-UC10 sampai SIA-UC13 Kelola Data Mahasiswa dari Pertemuan 5.
2	| Class diagram dibuat sebagai satu diagram dengan package Akademik yang memuat dua class wajib, yaitu Mahasiswa dan Nilai Mata Kuliah.
3	| Class Mahasiswa memiliki atribut private dataMahasiswa dan method public tambah(), ubah(), dan hapus() sesuai SIA-UC10 sampai SIA-UC13. Atribut ditulis generik karena skenario tidak merinci data mahasiswa.
4	| Class Nilai Mata Kuliah memiliki atribut private nilai dan statusPublikasi bertipe StatusPublikasi, serta method public inputNilai() dan publikasikan().
5	| Method inputNilai() dan publikasikan() konsisten dengan label pesan pada Sequence Diagram SIA-UC08 Pertemuan 7.
6	| Enumeration StatusPublikasi berisi dua nilai, yaitu Belum Terpublikasi dan Terpublikasi, sesuai state machine Pertemuan 10, dan ditampilkan terpisah dari package.
7	| Association dari Nilai Mata Kuliah ke Mahasiswa diberi label nilai milik mahasiswa dengan multiplicity 1 di ujung Mahasiswa dan 0..* di ujung Nilai Mata Kuliah.
8	| Alasan multiplicity dituliskan pada note: satu nilai adalah nilai satu mahasiswa, dan satu mahasiswa dapat memiliki banyak nilai dari mata kuliah yang diambilnya.
9	| Setiap class memiliki satu baris responsibility yang ditampilkan dalam note tersendiri.
10	| KHS tidak digambar sebagai class karena merupakan dokumen keluaran hasil pembacaan data Mahasiswa dan Nilai Mata Kuliah. Kalender Akademik tetap menjadi keputusan terterbuka seperti pada Pertemuan 7.
11	| Pemeriksaan akhir meliputi checklist C.4, yaitu hanya dua class wajib, visibility atribut dan method benar, nama method sama dengan sequence, dua nilai enumeration, multiplicity tidak tertukar, serta tidak ada class KHS.
12	| Berkas disimpan dengan nama P08_2406026_SIA_class_v01.drawio dan .png pada folder 04_model_analisis/P08/SIA, kemudian hasil pemeriksaan dicatat dalam logbook.