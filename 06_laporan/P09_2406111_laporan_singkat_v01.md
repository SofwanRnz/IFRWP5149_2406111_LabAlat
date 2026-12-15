# Laporan Singkat Pertemuan 9: Component Diagram

| Bagian    | Isi                                                                                  |
|---        |---                                                                                   |
| Nama      | Sofwan Robyansah Nur Zaman                                                           |
| NIM       | 2406111                                                                              |
| Praktikum | Analisis dan Desain Berorientasi Objek (IFRWP5149)                                   |
| Pertemuan | 9                                                                                    |
| Topik     | Component Diagram (LAB: Peminjaman dan Pengembalian Peralatan; SIA: Mahasiswa dan Nilai Mata Kuliah) |

## 1. Tujuan Pembelajaran

1. Menentukan komponen dari class Pertemuan 8 dan objek antarmuka pada sequence diagram Pertemuan 7, serta mengelompokkan class ke dalam komponen pengelola dengan alasan tertulis.
2. Menggambar provided interface (bola) dan required interface (soket) beserta nama interface dan operasinya, dengan nama operasi sama persis dengan method Pertemuan 8.
3. Menghubungkan soket ke bola dengan assembly connector, menggambar port pada batas komponen penyedia, dan menggambar dependency putus-putus `<<dependency>>` dari komponen pemakai ke komponen penyedia beserta alasan tertulis.
4. Menjelaskan mengapa dokumen keluaran (KHS) dan keputusan terbuka (Kalender Akademik) tidak digambar sebagai komponen, dan mengapa artifact dan manifestation tidak digambar pada tugas ini.
5. Memeriksa component diagram dengan checklist Bagian C.4, lalu mencatat hasil pemeriksaan dan alasan keputusan desain pada logbook.

## 2. Hasil Pengerjaan

| Bagian | Diagram | Berkas | Keterangan |
|--------|---------|--------|------------|
| LAB | Component diagram LAB | `04_model_analisis/P09/LAB/P09_2406111_LAB_component_v01.drawio` dan `.png` | Tiga komponen (Antarmuka Peminjaman, Pengelola Peminjaman, Pengelola Peralatan), dua interface, dua assembly connector, dua dependency; masih ada butir yang belum sesuai checklist (lihat bagian 5) |
| SIA | Component diagram SIA | `04_model_analisis/P09/SIA/P09_2406111_SIA_component_v01.drawio` dan `.png` | Tiga komponen (Antarmuka Sistem Hasil Studi, Pengelola Mahasiswa, Pengelola Nilai), dua interface, dua assembly connector, satu dependency, package Akademik |

### 2.1 Diagram LAB

![Component Diagram LAB](../04_model_analisis/P09/LAB/P09_2406111_LAB_component_v01.png)

### 2.2 Ringkasan Komponen LAB (sesuai berkas .drawio)

| Komponen | Isi (sumber) | Package | Provided interface | Required interface |
|----------|--------------|---------|--------------------|--------------------|
| Antarmuka Peminjaman | Objek antarmuka :Sistem Peminjaman (sequence Pertemuan 7) | - | - | Layanan Peminjaman |
| Pengelola Peminjaman | Class Peminjaman dan Pengembalian (Pertemuan 8) | LabAlat | Layanan Peminjaman | Layanan Peralatan |
| Pengelola Peralatan | Class Peralatan (Pertemuan 8) | LabAlat | Layanan Peralatan | - |

### 2.3 Interface dan Operasi LAB

| Interface | Disediakan oleh | Dibutuhkan oleh | Operasi |
|-----------|-----------------|-----------------|---------|
| Layanan Peminjaman | Pengelola Peminjaman | Antarmuka Peminjaman | `ajukan()`, `prosesKeputusan()`, `catatPengembalian()` |
| Layanan Peralatan | Pengelola Peralatan | Pengelola Peminjaman | `tambah()`, `ubah()`, `hapus()`, `periksaKetersediaan()`, `periksaKondisi()` |

### 2.4 Connector, Port, dan Dependency LAB

| Hubungan | Assembly connector | Dependency (pemakai ke penyedia) | Keterangan |
|----------|--------------------|----------------------------------|------------|
| Antarmuka Peminjaman ke Pengelola Peminjaman | Soket Layanan Peminjaman ke bolanya | Antarmuka Peminjaman ke Pengelola Peminjaman | Port ada pada batas Pengelola Peminjaman; alasan dependency belum ditulis |
| Pengelola Peminjaman ke Pengelola Peralatan | Soket Layanan Peralatan ke bolanya | Pengelola Peminjaman ke Pengelola Peralatan | Port belum ada pada batas Pengelola Peralatan; alasan dependency belum ditulis |

### 2.5 Pemenuhan Langkah 1-6

Keterangan: ✓ terpenuhi, ✗ belum.

| Langkah | Ketentuan | Pemenuhan pada diagram |
|---------|-----------|------------------------|
| Langkah 1 | Komponen antarmuka dan komponen pengelola ditentukan, alasan pengelompokan ditulis pada logbook | ✓ tiga komponen dan pengelompokan class (Peminjaman dan Pengembalian dalam satu komponen, Peralatan dalam komponen lain); ✗ alasan pengelompokan belum ditulis |
| Langkah 2 | Kotak komponen berjajar dari kiri ke kanan mulai dari antarmuka, dengan stereotype, nama, ikon, isi class atau sumber, dan package pada komponen pengelola | ✓ urutan kiri ke kanan, ikon, isi class, dan baris package LabAlat pada kedua pengelola; ✗ stereotype tertulis `<<Component>>` (huruf besar) |
| Langkah 3 | Bola provided dan soket required beserta nama interface dan operasinya, nama operasi sama persis dengan Pertemuan 8, alasan nama interface pada logbook | ✓ dua pasang bola dan soket, nama, dan lima plus tiga operasi; ✗ alasan nama interface belum ditulis |
| Langkah 4 | Assembly connector, port pada batas komponen penyedia, dependency putus-putus `<<dependency>>` beserta alasan | ✓ assembly connector dan dua dependency; ✗ port hanya ada pada Pengelola Peminjaman, ✗ alasan dependency belum ditulis |
| Langkah 5 | Pemeriksaan dengan checklist Bagian C.4 | ✓ dilakukan (lihat bagian 4) |
| Langkah 6 | Penamaan berkas resmi dan penyimpanan di folder P09 beserta PNG | ✗ berkas masih bernama `P09_2406111_LAB_component_v01_.drawio` (ada garis bawah di akhir nama); PNG belum diekspor |

## 3. Hasil Tugas Mandiri

Tugas: menyusun satu component diagram Sistem Informasi Akademik (SIA) dari package Akademik, class Mahasiswa dan Nilai Mata Kuliah Pertemuan 8, dan objek antarmuka :Sistem Hasil Studi sequence Pertemuan 7.

### 3.1 Diagram

![Component Diagram SIA: package Akademik](../04_model_analisis/P09/SIA/P09_2406111_SIA_component_v01.png)

### 3.2 Ringkasan Komponen SIA

| Komponen | Isi (sumber) | Package | Provided interface | Required interface |
|----------|--------------|---------|--------------------|--------------------|
| Antarmuka Sistem Hasil Studi | Objek :Sistem Hasil Studi (sequence Pertemuan 7) | - | - | IKelolaMahasiswa, IKelolaNilai |
| Pengelola Mahasiswa | Class Mahasiswa (Pertemuan 8) | Akademik | IKelolaMahasiswa | - |
| Pengelola Nilai | Class Nilai Mata Kuliah (Pertemuan 8) | Akademik | IKelolaNilai | - |

| Interface | Operasi (sama persis dengan Pertemuan 8) |
|-----------|-------------------------------------------|
| IKelolaMahasiswa | `tambah()`, `ubah()`, `hapus()` |
| IKelolaNilai | `inputNilai(nilai: int)`, `publikasikan()` |

Connector: dua assembly connector dari soket Antarmuka Sistem Hasil Studi ke bola IKelolaMahasiswa dan IKelolaNilai, dengan port pada batas Pengelola Mahasiswa dan Pengelola Nilai. Satu dependency putus-putus `<<dependency>>` dari Pengelola Nilai ke Pengelola Mahasiswa, beralasan: association Pertemuan 8 dari Nilai Mata Kuliah ke Mahasiswa (nilai milik mahasiswa).

Alasan pengelompokan: Mahasiswa dan Nilai Mata Kuliah dipisah ke dua komponen karena berubah oleh alasan yang berbeda. Mahasiswa menangani data mahasiswa (SIA-UC10 sampai SIA-UC13), sedangkan Nilai Mata Kuliah menangani siklus nilai (SIA-UC08 dan SIA-UC09). Nama interface diambil dari tanggung jawab pengelola, bukan dari nama class.

### 3.3 Pemenuhan Ketentuan Tugas (Tabel 9.2)

Keterangan: ✓ terpenuhi, ✗ belum.

| Unsur wajib | Ketentuan | Pemenuhan pada diagram |
|-------------|-----------|------------------------|
| Sumber komponen | Package Akademik, class Mahasiswa dan Nilai Mata Kuliah Pertemuan 8, objek :Sistem Hasil Studi sequence Pertemuan 7 | ✓ ketiga sumber dipakai |
| Komponen wajib | Satu komponen antarmuka dan komponen pengelola, pengelompokan beralasan tertulis | ✓ satu komponen antarmuka dan dua pengelola terpisah; alasan ditulis pada catatan diagram |
| Interface wajib | Provided dan required interface untuk setiap hubungan, operasi sama persis dengan Pertemuan 8, nama interface beralasan | ✓ IKelolaMahasiswa (`tambah()`, `ubah()`, `hapus()`) dan IKelolaNilai (`inputNilai(nilai: int)`, `publikasikan()`), alasan nama ada pada catatan diagram |
| Connector dan dependensi wajib | Assembly connector soket ke bola, dependency `<<dependency>>` pemakai ke penyedia beralasan, port pada batas penyedia utama | ✓ dua assembly connector, satu dependency beralasan, port pada kedua pengelola |
| Larangan | KHS dan Kalender Akademik tidak digambar sebagai komponen, atribut Mahasiswa tidak dirinci, artifact dan manifestation tidak digambar | ✓ tidak ada komponen KHS dan Kalender Akademik, tidak ada atribut, tidak ada artifact dan manifestation; catatan KHS dan Kalender Akademik ada pada diagram |

### 3.4 Keterlacakan Komponen dan Interface SIA ke Pertemuan 7 dan 8

| Unsur pada diagram | Sumber |
|--------------------|--------|
| Antarmuka Sistem Hasil Studi | Objek :Sistem Hasil Studi pada sequence SIA Pertemuan 7 |
| Pengelola Mahasiswa dan package Akademik | Class Mahasiswa dalam package Akademik, class diagram SIA Pertemuan 8 |
| Pengelola Nilai | Class Nilai Mata Kuliah dalam package Akademik, class diagram SIA Pertemuan 8 |
| `tambah()`, `ubah()`, `hapus()` | Method Mahasiswa Pertemuan 8; SIA-UC11, SIA-UC12, SIA-UC13 |
| `inputNilai(nilai: int)` | Method Nilai Mata Kuliah Pertemuan 8; sequence Pertemuan 7 pesan `inputNilai(nim, nilai, status = belum terpublikasi)` |
| `publikasikan()` | Method Nilai Mata Kuliah Pertemuan 8; sequence Pertemuan 7 pesan `publikasikan()` |
| Dependency Pengelola Nilai ke Pengelola Mahasiswa | Association Nilai Mata Kuliah ke Mahasiswa berlabel "nilai milik mahasiswa", Pertemuan 8 |
| Soket IKelolaMahasiswa pada Antarmuka | Tanggung jawab Mahasiswa pada Pertemuan 8 (SIA-UC10 sampai SIA-UC13) |

### 3.5 Artefak

Folder `04_model_analisis/P09/LAB`:

- `P09_2406111_LAB_component_v01.drawio`
- `P09_2406111_LAB_component_v01.png`

Folder `04_model_analisis/P09/SIA`:

- `P09_2406111_SIA_component_v01.drawio`
- `P09_2406111_SIA_component_v01.png`

## 4. Ceklis Kelengkapan Diagram

Keterangan: ✓ terpenuhi, ✗ belum, – tidak berlaku.

| No | Butir pemeriksaan (Bagian C.4) | SIA | LAB |
|----|--------------------------------|-----|-----|
| 1 | Setiap komponen tertelusur ke class Pertemuan 8 dan objek antarmuka sequence Pertemuan 7 dengan nama yang sama persis | ✓ | ✓ |
| 2 | Setiap komponen memuat stereotype `<<component>>`, nama, ikon komponen, isi class atau sumber, dan package pada komponen pengelola | ✓ | ✗ isi, ikon, dan baris package ✓; stereotype ditulis `<<Component>>`; kotak di sekeliling diagram belum diberi nama package LabAlat |
| 3 | Provided dan required interface ada untuk setiap hubungan antar komponen, lengkap dengan nama interface | ✓ | ✓ |
| 4 | Nama operasi pada interface sama persis dengan method Pertemuan 8, termasuk parameter `inputNilai(nilai: int)` | ✓ | ✓ |
| 5 | Assembly connector menghubungkan setiap soket ke bola pasangannya | ✓ | ✓ |
| 6 | Port digambar pada batas komponen penyedia | ✓ | ✗ port ada pada Pengelola Peminjaman; belum ada pada Pengelola Peralatan |
| 7 | Dependency putus-putus `<<dependency>>` dari komponen pemakai ke komponen penyedia, arah benar | ✓ | ✗ arah ✓; kedua panah belum terhubung ke kotak komponen |
| 8 | Alasan tertulis untuk pengelompokan, nama interface, dan dependency | ✓ | ✗ belum ada pada diagram maupun logbook |
| 9 | KHS dan Kalender Akademik tidak digambar sebagai komponen; artifact dan manifestation tidak digambar | ✓ | ✓ artifact dan manifestation tidak ada; KHS dan Kalender Akademik – |
| 10 | Nama berkas dan folder sesuai pola P09, ekspor PNG menyertai berkas .drawio | ✗ nama berkas ✓; PNG belum diekspor | ✗ nama berkas memuat garis bawah tambahan; PNG belum diekspor |

## 5. Kendala dan Catatan

Catatan hasil pemeriksaan checklist pada diagram LAB. Butir berikut perlu direvisi sebelum diunggah ke LMS, lalu kolom LAB pada bagian 4 diperbarui:

- Port belum ada pada batas Pengelola Peralatan sebagai komponen penyedia Layanan Peralatan; hanya Pengelola Peminjaman yang mempunyai port.
- Alasan tertulis belum ada untuk pengelompokan class (Peminjaman dan Pengembalian dalam satu komponen, Peralatan dalam komponen lain), untuk nama interface Layanan Peminjaman dan Layanan Peralatan, dan untuk kedua dependency.
- Kotak besar di sekeliling diagram belum diberi nama package LabAlat; nama package baru tertulis di dalam teks kedua komponen pengelola.
- Stereotype pada tiga komponen tertulis `<<Component>>`; perlu diseragamkan dengan jobsheet menjadi `<<component>>`.
- Kedua panah dependency tidak terhubung ke kotak komponen (tidak memakai sumber dan tujuan), sehingga tidak ikut bergerak bila kotak dipindah; perlu dihubungkan ulang dan diberi alasan.
- Berkas `P09_2406111_LAB_component_v01_.drawio` perlu diganti nama menjadi `P09_2406111_LAB_component_v01.drawio`, lalu PNG diekspor ke `04_model_analisis/P09/LAB`.

Catatan pada diagram SIA:

- Label pesan sequence Pertemuan 7 menulis `inputNilai(nim, nilai, status = belum terpublikasi)`, sedangkan class diagram Pertemuan 8 menetapkan `inputNilai(nilai: int)`. Nama method sama; interface IKelolaNilai mengikuti Pertemuan 8 sesuai ketentuan jobsheet, karena nim dan status adalah rincian level interaksi pada sequence.
- Pada sequence Pertemuan 7, objek yang dipanggil dari :Sistem Hasil Studi adalah :Nilai Mata Kuliah; Mahasiswa pada sequence itu berperan aktor. Soket IKelolaMahasiswa pada Antarmuka Sistem Hasil Studi karena itu didasarkan pada tanggung jawab Mahasiswa di Pertemuan 8 (SIA-UC10 sampai SIA-UC13), bukan pada pesan sequence.
- Arah dependency dari Pengelola Nilai ke Pengelola Mahasiswa mengikuti arah association Pertemuan 8 dari Nilai Mata Kuliah ke Mahasiswa.
- PNG kedua diagram perlu diekspor dari draw.io ke folder P09 sebelum diunggah.
