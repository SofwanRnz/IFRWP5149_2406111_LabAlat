# Laporan Singkat Pertemuan 7: Sequence Diagram


|---        |---                                                                                   |
| Nama      | Sofwan Robyansah Nur Zaman                                                           |
| NIM       | 2406111                                                                              |
| Praktikum | Analisis dan Desain Berorientasi Objek (IFRWP5149)                                   |
| Pertemuan | 7                                                                                    |
| Topik     | Sequence Diagram (LAB dan SIA: Input Nilai Mata Kuliah sampai Lihat KHS)             |

## 1. Tujuan Pembelajaran

<!-- TODO: samakan dengan butir tujuan pembelajaran pada jobsheet P07 -->

1. Memahami unsur sequence diagram: lifeline, aktor, objek, pesan sinkron, pesan balikan (return), dan fragmen alt.
2. Menurunkan sequence diagram dari tabel skenario use case (Pertemuan 5) dan activity diagram (Pertemuan 6).
3. Menentukan peserta sequence (aktor, objek antarmuka, objek domain) yang konsisten dengan kandidat class.
4. Menggambarkan alur bersyarat dengan fragmen alt beserta guard-nya.
5. Memeriksa kelengkapan dan kebenaran diagram memakai checklist Bagian C.4.

## 2. Hasil Pengerjaan

<!-- TODO: isi keterangan tiap diagram LAB sesuai hasil pengerjaan (Tugas praktikum terbimbing dan Langkah 6-7 bagian LAB) -->

| Bagian | Diagram                  | Berkas                                                        | Keterangan |
|--------|--------------------------|---------------------------------------------------------------|------------|
| LAB    | Peminjaman               | `04_model_analisis/P07/LAB/P07_2406111_LAB_sequence_peminjaman_v01.drawio` dan `.png`  | ... |
| LAB    | Pengembalian (LAB-UC11)  | `04_model_analisis/P07/LAB/P07_2406111_LAB_sequence_pengembalian_v01.drawio` dan `.png` | ... |
| LAB    | Keputusan (LAB-UC06)     | `04_model_analisis/P07/LAB/P07_2406111_LAB_sequence_keputusan_v01.drawio` dan `.png`    | ... |

## 3. Hasil Tugas Mandiri

Tugas : menyusun satu sequence diagram Sistem Informasi Akademik (SIA) yang mengalir dari **Input Nilai Mata Kuliah sampai Lihat KHS**, diturunkan dari skenario SIA-UC08 dan SIA-UC09 (Pertemuan 5) serta alur pengesahan dan publikasi pada activity SIA (Pertemuan 6).

### 3.1 Diagram

<!-- TODO: pastikan PNG sudah diekspor dari draw.io dan disimpan dengan nama ini -->

![Sequence Diagram SIA: Input Nilai sampai Lihat KHS](../04_model_analisis/P07/SIA/P07_2406111_SIA_sequence_v01.png)

### 3.2 Ringkasan Alur

**Input Nilai (SIA-UC08)**

1. Dosen membuka fungsi Input Nilai; sistem mengambil mata kuliah yang diampu dari `:Nilai Mata Kuliah` dan menampilkan daftarnya.
2. Dosen memilih mata kuliah; sistem memeriksa dosen pengampu, mengambil peserta mata kuliah, lalu menampilkan daftar mahasiswa.
3. Dosen memilih mahasiswa; sistem menampilkan formulir nilai.
4. Dosen mengisi nilai; sistem memeriksa rentang nilai ke `:Nilai Mata Kuliah`.
5. Fragmen alt:
   - **[nilai di luar rentang yang sah]**: sistem meminta dosen memperbaiki nilai.
   - **[nilai dalam rentang yang sah]**: Dosen menyimpan nilai, `inputNilai()` menyimpan dengan status belum terpublikasi, sistem menampilkan konfirmasi penyimpanan beserta ringkasan nilai.

**Pengesahan dan publikasi (activity SIA, Pertemuan 6)**

6. Admin Akademik memeriksa nilai yang belum terpublikasi dan mengesahkannya.
7. Sistem memanggil `publikasikan()` pada `:Nilai Mata Kuliah`, menampilkan konfirmasi pengesahan, lalu mengirim pemberitahuan hasil studi kepada Mahasiswa.

**Lihat KHS (SIA-UC09)**

<!-- TODO: isi setelah Langkah 5 selesai digambar (daftar semester terpublikasi, ambil nilai semester dari :Nilai Mata Kuliah, tampil KHS, fragmen alt semester belum dipublikasikan) -->

8. ...

### 3.3 Pemenuhan Ketentuan Tugas (Tabel 7.3)

Keterangan: ✓ terpenuhi, ✗ belum.

| Unsur wajib    | Ketentuan | Pemenuhan pada diagram |
|----------------|-----------|------------------------|
| Sumber alur    | SIA-UC08, SIA-UC09 (P5) dan activity SIA (P6) | ✓ alur Input Nilai dan pengesahan sudah dari sumber; bagian Lihat KHS ✗ (menunggu Langkah 5) |
| Peserta wajib  | Dosen, `:Sistem Hasil Studi`, `:Nilai Mata Kuliah`, Admin Akademik, Mahasiswa | ✓ kelima lifeline ada |
| Alur wajib     | Input nilai dosen pengampu, pemeriksaan rentang, simpan status belum terpublikasi, pengesahan Admin, publikasi, pemberitahuan, penampilan KHS | ✓ kecuali penampilan KHS oleh Mahasiswa ✗ (menunggu Langkah 5) |
| Fragmen alt    | Nilai di luar rentang yang sah; semester yang nilainya belum dipublikasikan | ✓ nilai di luar rentang; ✗ semester belum dipublikasikan (menunggu Langkah 5) |
| Larangan       | KHS tidak digambar sebagai lifeline | ✓ KHS tidak menjadi lifeline |

### 3.4 Keterlacakan Pesan ke Skenario P05

<!-- TODO: cocokkan nama pesan dengan bunyi langkah pada tabel SIA-UC08 dan SIA-UC09 milik sendiri -->

| Pesan pada diagram                                    | Pengirim → Penerima        | Sumber langkah                            |
|-------------------------------------------------------|----------------------------|-------------------------------------------|
| `bukaFungsiInputNilai()`                              | Dosen → Sistem             | SIA-UC08, langkah 1                       |
| `ambilMataKuliahDiampu(idDosen)`, `tampilDaftarMataKuliah()` | Sistem → Nilai, Dosen | SIA-UC08, langkah 2                       |
| `pilihMataKuliah(kodeMK)`                             | Dosen → Sistem             | SIA-UC08, langkah 3                       |
| `periksaPengampu(...)`, `ambilPesertaMataKuliah(...)`, `tampilDaftarMahasiswa()` | Sistem → Nilai, Dosen | SIA-UC08, langkah 4 |
| `pilihMahasiswa(nim)`, `tampilFormulirNilai()`        | Dosen → Sistem, Sistem → Dosen | Jobsheet P07, Langkah 3 (memilih mata kuliah dan mahasiswa) |
| `isiNilai(nim, nilai)`                                | Dosen → Sistem             | SIA-UC08, langkah 5                       |
| `periksaRentang(nilai)`                               | Sistem → Nilai             | SIA-UC08, langkah 6                       |
| alt `[nilai di luar rentang yang sah]`, `mintaPerbaikiNilai()` | Sistem → Dosen    | SIA-UC08, langkah 11 dan 12               |
| `simpanNilai()`                                       | Dosen → Sistem             | SIA-UC08, langkah 7                       |
| `inputNilai(..., belum terpublikasi)`, `tampilKonfirmasiPenyimpanan(ringkasanNilai)` | Sistem → Nilai, Dosen | SIA-UC08, langkah 8 |
| `periksaNilai(...)`, `sahkanNilai(...)`               | Admin → Sistem             | Activity SIA P06, "Memeriksa dan mengesahkan nilai" |
| `publikasikan()`, `tampilKonfirmasiPengesahan()`      | Sistem → Nilai, Admin      | Activity SIA P06, "Menyiapkan publikasi hasil studi" dan "Menerbitkan KHS" |
| `kirimPemberitahuanHasilStudi()`                      | Sistem → Mahasiswa         | Activity SIA P06, "Mengirim pemberitahuan hasil studi kepada mahasiswa" |
| ...                                                   | ...                        | SIA-UC09, langkah ... (menunggu Langkah 5) |

### 3.5 Artefak

Folder `04_model_analisis/P07/SIA`:

- `P07_2406111_SIA_sequence_v01.drawio`
- `P07_2406111_SIA_sequence_v01.png`

## 4. Ceklis Kelengkapan Diagram

Keterangan: ✓ terpenuhi, ✗ belum, – tidak berlaku.

<!-- TODO: salin butir pemeriksaan dari checklist Bagian C.4 pada jobsheet P07, lalu isi kolom SIA dan LAB setelah semua diagram diperiksa (Langkah 6 dan 8) -->

| No  | Butir pemeriksaan (Bagian C.4) | SIA | LAB |
|-----|--------------------------------|-----|-----|
| 1   | ...                            | ... | ... |
| 2   | ...                            | ... | ... |

## 5. Kendala dan Catatan

<!-- TODO: tulis kendala yang benar-benar dialami saat mengerjakan; untuk LAB-UC06, sertakan ringkasan logbook perbedaan dan perbaikan Langkah 7 -->

-
