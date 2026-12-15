Tugas: Sistem Informasi Akademik, Component Diagram SIA
a. Tujuan dan cakupan
Tugas ini melanjutkan kasus SIA yang sama sejak Pertemuan 4, tetapi
produknya berbeda dari tugas pertemuan sebelumnya yang menulis skenario,
menggambar activity, sequence, class, dan state machine: pada pertemuan ini
mahasiswa menggambar component diagram dari package Akademik dan objek
antarmuka :Sistem Hasil Studi. Tujuan tugas adalah menyusun satu component
diagram Sistem Informasi Akademik dengan pengelompokan komponen, interface,
dan dependensi yang beralasan tertulis. Jawaban tugas ini tidak ada pada
jobsheet.


# Tabel 9.2 Cakupan Tugas SIA Pertemuan 9

| Unsur Wajib | Ketentuan |
|---|---|
| **Sumber komponen** | Package Akademik dan class Mahasiswa serta Nilai Mata Kuliah Jobsheet Pertemuan 8, dan objek antarmuka :Sistem Hasil Studi sequence Jobsheet Pertemuan 7. |
| **Komponen wajib** | Satu komponen antarmuka dari :Sistem Hasil Studi dan komponen pengelola untuk class SIA. Pengelompokan class ke dalam komponen adalah keputusan desain mahasiswa, misalnya Pengelola Nilai dan Pengelola Mahasiswa terpisah, asalkan alasan tertulisnya tertelusur ke tanggung jawab class pada dokumen. |
| **Interface wajib** | Provided interface dan required interface untuk setiap hubungan antar komponen, dengan operasi sama persis dengan nama method Pertemuan 8, yaitu tambah(), ubah(), dan hapus() pada Mahasiswa serta inputNilai(nilai: int) dan publikasikan() pada Nilai Mata Kuliah. Nama interface adalah keputusan desain beralasan tertulis. |
| **Connector dan dependensi wajib** | Assembly connector menghubungkan setiap soket ke bola pasangannya. Dependency putus-putus berlabel <<dependency>> digambar dari komponen pemakai ke komponen penyedia beserta alasan tertulisnya. Port digambar pada batas komponen penyedia utama tugas ini. |
| **Larangan** | KHS tidak digambar sebagai komponen, karena KHS adalah dokumen keluaran hasil baca atas data Mahasiswa dan Nilai Mata Kuliah. Kalender Akademik tetap keputusan terbuka seperti pada pertemuan sebelumnya dan tidak digambar sebagai komponen. Rincian atribut Mahasiswa tidak disebut dokumen sehingga tidak dikarang pada diagram ini. Artifact dan manifestation tidak digambar pada tugas ini. |
