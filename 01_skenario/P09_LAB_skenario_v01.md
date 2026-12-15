Tugas: Sistem Peminjaman Peralatan Laboratorium, Component Diagram LAB
a. Tujuan dan cakupan
Tugas ini melanjutkan kasus LAB yang sama dari pertemuan sebelumnya, tetapi
produknya berbeda dari tugas pertemuan sebelumnya yang menulis skenario,
menggambar activity, sequence, dan class: pada pertemuan ini mahasiswa
menggambar component diagram dari package LabAlat dan objek antarmuka
:Sistem Peminjaman. Tujuan tugas adalah menyusun satu component diagram
Sistem Peminjaman Peralatan Laboratorium dengan pengelompokan komponen,
interface, dan dependensi yang beralasan tertulis. Jawaban tugas ini tidak
ada pada jobsheet.


# Tabel 9.1 Cakupan Tugas LAB Pertemuan 9

| Unsur Wajib | Ketentuan |
|---|---|
| **Sumber komponen** | Package LabAlat dan class Peminjaman, Pengembalian, serta Peralatan Jobsheet Pertemuan 8, dan objek antarmuka :Sistem Peminjaman sequence Jobsheet Pertemuan 7. |
| **Komponen wajib** | Satu komponen antarmuka dari :Sistem Peminjaman dan komponen pengelola untuk class LAB. Pengelompokan class ke dalam komponen adalah keputusan desain mahasiswa, misalnya Pengelola Peminjaman (class Peminjaman dan Pengembalian) dan Pengelola Peralatan (class Peralatan) terpisah, asalkan alasan tertulisnya tertelusur ke tanggung jawab class pada dokumen. |
| **Interface wajib** | Provided interface dan required interface untuk setiap hubungan antar komponen, dengan operasi sama persis dengan nama method Pertemuan 8, yaitu ajukan(), prosesKeputusan(), dan catatPengembalian() untuk komponen pengelola peminjaman serta tambah(), ubah(), hapus(), periksaKetersediaan(), dan periksaKondisi() untuk komponen pengelola peralatan. Nama interface adalah keputusan desain beralasan tertulis. |
| **Connector dan dependensi wajib** | Assembly connector menghubungkan setiap soket ke bola pasangannya. Dependency putus-putus berlabel <<dependency>> digambar dari komponen pemakai ke komponen penyedia beserta alasan tertulisnya. Port digambar pada batas komponen penyedia utama tugas ini. |
| **Larangan** | Artifact dan manifestation tidak digambar pada tugas ini. |
