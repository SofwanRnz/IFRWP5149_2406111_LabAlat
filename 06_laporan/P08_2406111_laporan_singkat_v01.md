# Laporan Singkat Pertemuan 8: Class Diagram Desain

| Bagian    | Isi                                                                                  |
|---        |---                                                                                   |
| Nama      | Sofwan Robyansah Nur Zaman                                                           |
| NIM       | 2406111                                                                              |
| Praktikum | Analisis dan Desain Berorientasi Objek (IFRWP5149)                                   |
| Pertemuan | 8                                                                                    |
| Topik     | Class Diagram Desain (LAB: Peminjaman dan Pengembalian Peralatan; SIA: Mahasiswa dan Nilai Mata Kuliah) |

## 1. Tujuan Pembelajaran

1. Menentukan class, atribut, method, dan visibility dari kebutuhan dan tabel skenario (Pertemuan 3-5) serta sequence diagram Pertemuan 7, dengan atribut private (-) dan method public (+).
2. Menentukan relasi association dan composition beserta multiplisitasnya, dengan alasan tertulis untuk setiap keputusan relasi dan multiplisitas.
3. Membedakan association, aggregation, dan composition dengan uji ketergantungan daur hidup, dan menjelaskan mengapa tidak ada aggregation pada kasus LAB.
4. Menjelaskan mengapa tidak ada generalization class pada kasus LAB, dan mengapa generalization aktor serta generalization use case Pertemuan 4 tidak disalin menjadi generalization class.
5. Mengelompokkan class ke dalam package dan menulis satu baris responsibility untuk setiap class.
6. Merevisi class diagram LAB sendiri berdasarkan checklist Bagian C.4 dan review, lalu mencatat perubahan pada logbook.

## 2. Hasil Pengerjaan

| Bagian | Diagram | Berkas | Keterangan |
|--------|---------|--------|------------|
| LAB | Class diagram desain LAB | `04_model_analisis/P08/LAB/P08_2406111_LAB_class_v01.drawio` dan `.png` | Tiga class inti (Peralatan, Peminjaman, Pengembalian) dengan association, composition, dan dua enumeration; ditambah class PetugasLab dan Kepala Lab yang belum sesuai checklist (lihat bagian 5) |
| SIA | Class diagram desain SIA | `04_model_analisis/P08/SIA/P08_2406111_SIA_class_v01.drawio` dan `.png` | Dua class (Mahasiswa, Nilai Mata Kuliah) dalam package Akademik, satu association, satu enumeration |

### 2.1 Diagram LAB

![Class Diagram LAB](../04_model_analisis/P08/LAB/P08_2406111_LAB_class_v01.png)

### 2.2 Ringkasan Class LAB (sesuai berkas .drawio)

| Class | Atribut (private) | Method (public) |
|-------|-------------------|-----------------|
| Peralatan | `id: int`, `nama: string`, `Ketersediaan: boolean`, `Kondisi: KonsisiPeralatan`, `Keadaan: Boolean` | `tambah()`, `ubah()`, `hapus()`: void; `periksaKetersediaan(): boolean`; `periksaKondisi(): kondisiPeralatan` |
| Peminjaman | `id: int`, `nomorPengajuan: string`, `status: StatusPeminjaman`; aturan: pengembalian hanya bila status Dipinjam; berakhir selesai | `ajukan(): void`, `prosesKeputusan(): void` |
| Pengembalian | `id: int`, `tanggalKembali: date`, `kondisiSaatKembali: KondisiPeralatan` | `catatPengembalian(): void` |
| status peminjaman (enumeration) | Menunggu Keputusan, Ditolak, Dipinjam, Selesai | - |
| KondisiPeralatan (enumeration) | Baik, Rusak Ringan, Rusak Berat | - |
| PetugasLab (tambahan) | `id: int`, `nama: string`, `nomerIndukKaryawan: string` | `tambah()`, `ubah()`, `hapus()`, `periksaKetersediaan()`, `periksaKondisi()`, `prosesKeputusan()`, `catatPengembalian()` |
| Kepala Lab (tambahan) | `id: int`, `nama: string`, `nip: string`, `jabatan: string` | `prosesKeputusanPeminjaman()`, `lihatRiwayatPeminjaman()`, `lihatLaporanPeminjamanDanKondisi()` |

### 2.3 Relasi dan Multiplisitas LAB

| Relasi | Jenis | Label | Multiplisitas | Keterangan |
|--------|-------|-------|---------------|------------|
| Peminjaman ke Peralatan | Association | merujuk peralatan yang dipinjam | 1 di ujung Peralatan, 0..* di ujung Peminjaman | Sesuai keputusan contoh jobsheet; catatan alasan belum ditulis |
| Peminjaman ke Pengembalian | Composition (belah ketupat penuh di Peminjaman) | mencatat pengembalian peralatan | 1 di ujung Peminjaman, 0..1 di ujung Pengembalian | Sesuai jobsheet; catatan alasan uji daur hidup belum ditulis |
| PetugasLab dan Kepala Lab ke Peralatan, Peminjaman, Pengembalian | Association (enam garis) | mengelola data peralatan, memproses keputusan, mencatat pengembalian, melihat laporan, dan sejenisnya | 1 di ujung PetugasLab atau Kepala Lab, 0..* di ujung lainnya | Relasi tambahan di luar bahan Pertemuan 7 |

Aggregation tidak dipakai: tidak ada pasangan class LAB yang memenuhi hubungan keseluruhan dan bagian yang longgar. Generalization class tidak dipakai pada tiga class inti.

### 2.4 Pemenuhan Langkah 2-4 (Tahap 1-3)

Keterangan: ✓ terpenuhi, ✗ belum.

| Tahap | Ketentuan | Pemenuhan pada diagram |
|-------|-----------|------------------------|
| Tahap 1 | Tiga kotak class, atribut private (-), method public (+), nilai status dan kondisi lengkap, baris aturan pada Peminjaman, atribut nomorPengajuan | ✓ tiga class, visibility, empat nilai status, tiga nilai kondisi, baris aturan, dan nomorPengajuan ada; ✗ atribut `id` dan `nama` bukan dari dokumen |
| Tahap 2 | Association Peminjaman ke Peralatan, label merujuk peralatan yang dipinjam, 1 dan 0..*, beserta catatan alasan | ✓ relasi, label, dan multiplisitas; ✗ catatan alasan |
| Tahap 3 | Composition Peminjaman ke Pengembalian, label mencatat pengembalian, 1 dan 0..1, alasan daur hidup, package LabAlat berisi tiga class dan satu baris responsibility per class | ✓ composition, label, dan multiplisitas; ✗ package masih bernama SistemPeminjaman, ✗ catatan alasan dan baris responsibility |

## 3. Hasil Tugas Mandiri

Tugas: menyusun satu class diagram desain Sistem Informasi Akademik (SIA) dengan package Akademik dari tabel skenario SIA Pertemuan 5 (SIA-UC08, SIA-UC09, dan SIA-UC10 sampai SIA-UC13).

### 3.1 Diagram

![Class Diagram SIA: package Akademik](../04_model_analisis/P08/SIA/P08_2406111_SIA_class_v01.png)

### 3.2 Ringkasan Class SIA

| Class | Atribut (private) | Method (public) | Keterangan |
|-------|-------------------|-----------------|------------|
| Mahasiswa | `nim: String`, `nama: String`, `programStudi: String` | `tambah(): void`, `ubah(): void`, `hapus(): void` | Data mahasiswa yang dikelola Admin Akademik |
| Nilai Mata Kuliah | `nilai: int`, `statusPublikasi: StatusPublikasi` | `inputNilai(nilai: int): void`, `publikasikan(): void` | Nilai yang diinput dosen dan dipublikasikan |
| StatusPublikasi (enumeration) | Belum Terpublikasi, Terpublikasi | - | Tipe nilai tetap untuk statusPublikasi |

Relasi: association Nilai Mata Kuliah ke Mahasiswa berlabel "nilai milik mahasiswa", multiplisitas 1 di ujung Mahasiswa dan 0..* di ujung Nilai Mata Kuliah. Alasan: satu nilai adalah nilai satu mahasiswa, dan satu mahasiswa mempunyai banyak nilai dari mata kuliah yang diambilnya.

### 3.3 Pemenuhan Ketentuan Tugas (Tabel 9.5)

Keterangan: ✓ terpenuhi, ✗ belum.

| Unsur wajib | Ketentuan | Pemenuhan pada diagram |
|-------------|-----------|------------------------|
| Skenario dan class sumber | Mahasiswa dan Nilai Mata Kuliah, dari SIA-UC08, SIA-UC09, dan SIA-UC10 sampai SIA-UC13 | ✓ kedua class diturunkan dari skenario P05 milik sendiri |
| Class wajib | Mahasiswa dan Nilai Mata Kuliah, masing-masing satu kotak class, ditambah package Akademik | ✓ dua kotak class di dalam package Akademik |
| Atribut dan method wajib | Mahasiswa: atribut data mahasiswa, method tambah(), ubah(), hapus(). Nilai Mata Kuliah: atribut nilai dan statusPublikasi (dua nilai), method inputNilai() dan publikasikan() | ✓ atribut private (-), method public (+), statusPublikasi memakai enumeration dua nilai |
| Relasi wajib | Association Nilai Mata Kuliah ke Mahasiswa, label nilai milik mahasiswa, 1 di ujung Mahasiswa dan 0..* di ujung Nilai Mata Kuliah, beserta alasan tertulis | ✓ relasi, label, multiplisitas, dan catatan alasan ada pada diagram |
| Responsibility wajib | Satu baris responsibility untuk Mahasiswa dan satu baris untuk Nilai Mata Kuliah | ✓ ditulis pada catatan tanggung jawab di dalam package |
| Larangan | KHS tidak digambar sebagai kotak class; Kalender Akademik tetap keputusan terbuka | ✓ KHS bukan class; catatan KHS dan Kalender Akademik ada pada diagram |

### 3.4 Keterlacakan Atribut dan Method SIA ke Skenario dan Sequence

| Unsur pada diagram | Sumber |
|--------------------|--------|
| `nim`, `nama`, `programStudi` (Mahasiswa) | SIA-UC11, langkah 3 (mengisi NIM, nama, dan program studi) |
| `tambah()` | SIA-UC11 Tambah Data Mahasiswa |
| `ubah()` | SIA-UC12 Ubah Data Mahasiswa |
| `hapus()` | SIA-UC13 Hapus Data Mahasiswa |
| `nilai` (Nilai Mata Kuliah) | SIA-UC08, langkah 5 dan 6 (mengisi dan memeriksa nilai); sequence P07 pesan `isiNilai(nim, nilai)` |
| `statusPublikasi` | SIA-UC08, langkah 8 (status belum dipublikasikan); SIA-UC09 (hanya nilai terpublikasi yang tampil); state machine Pertemuan 10 |
| `inputNilai()` | Sequence P07, pesan `inputNilai(nim, nilai, status = belum terpublikasi)` |
| `publikasikan()` | Sequence P07, pesan `publikasikan()` |
| Association dan multiplisitas | Jobsheet P08 Tabel 9.5 dan Langkah 3 |

### 3.5 Artefak

Folder `04_model_analisis/P08/LAB`:

- `P08_2406111_LAB_class_v01.drawio`
- `P08_2406111_LAB_class_v01.png`

Folder `04_model_analisis/P08/SIA`:

- `P08_2406111_SIA_class_v01.drawio`
- `P08_2406111_SIA_class_v01.png`

## 4. Ceklis Kelengkapan Diagram

Keterangan: ✓ terpenuhi, ✗ belum, – tidak berlaku.

| No | Butir pemeriksaan (Bagian C.4) | SIA | LAB |
|----|--------------------------------|-----|-----|
| 1 | Setiap class tertelusur ke tabel skenario dan sequence diagram dengan nama yang sama persis | ✓ | ✗ tiga class inti ✓; PetugasLab, Kepala Lab, dan sisa class Mahasiswa, Dosen, Peminjam tidak tertelusur ke Tabel 7.2 |
| 2 | Atribut hanya dari data yang disebut dokumen; status Peminjaman persis empat nilai dan kondisi Peralatan persis tiga nilai | ✓ | ✗ empat nilai status ✓ dan tiga nilai kondisi ✓; atribut `id` dan `nama` tidak dari dokumen |
| 3 | Method setiap class sama dengan label pesan sequence Pertemuan 7 | ✓ | ✗ tiga class inti ✓; method pada class tambahan tidak ada di sequence |
| 4 | Atribut private (-) dan method public (+) pada seluruh class | ✓ | ✓ |
| 5 | Relasi association dan composition benar jenis dan arahnya, dengan alasan tertulis untuk composition | ✓ association; composition – | ✗ jenis dan arah ✓; alasan tertulis composition belum ada |
| 6 | Multiplisitas setiap ujung relasi diisi beserta alasan tertulis dan konsisten dengan keputusan Pertemuan 7 | ✓ | ✗ angka ✓; alasan tertulis belum ada |
| 7 | Tidak ada generalization class dari generalization aktor atau use case Pertemuan 4 | ✓ | ✗ masih ada sisa generalization (Mahasiswa dan Dosen ke Peminjam) di area kerja |
| 8 | Bukti Pengajuan, Laporan Peminjaman, dan KHS tidak digambar sebagai kotak class | ✓ | ✓ |
| 9 | Setiap class berada dalam package yang benar dan mempunyai satu baris responsibility | ✓ package Akademik | ✗ package bernama SistemPeminjaman (seharusnya LabAlat); responsibility belum ada; PetugasLab dan Kepala Lab di luar package |
| 10 | Nama berkas dan folder sesuai pola P08, ekspor PNG menyertai berkas .drawio | ✓ | ✗ nama berkas ✓; PNG diekspor ulang setelah revisi |

## 5. Kendala dan Catatan

Catatan hasil pemeriksaan checklist pada diagram LAB. Butir berikut perlu direvisi sebelum diunggah ke LMS (Langkah 6 dan 7), lalu kolom LAB pada bagian 4 diperbarui:

- Class PetugasLab dan Kepala Lab (beserta enam association-nya) tidak ada pada bahan Tabel 7.2 dan Tabel 7.3 Pertemuan 7; Tabel 7.3 menetapkan aktor berada di luar sistem, dan jobsheet menyatakan tidak ada class keempat.
- Di area kerja sebelah kiri kanvas masih ada sisa class Mahasiswa, Dosen, dan Peminjam, aktor, serta panah generalization dari draft; semuanya perlu dihapus dari berkas.
- Atribut `id` dan `nama` pada Peralatan serta `id` pada Peminjaman dan Pengembalian tidak berasal dari dokumen.
- Penulisan perlu diseragamkan dengan jobsheet: `ketersediaan`, `kondisi`, `keadaan` (huruf kecil), tipe `KondisiPeralatan` (tertulis `KonsisiPeralatan` dan `kondisiPeralatan`), `boolean`, `String`, `Date`, dan baris aturan "berakhir Selesai".
- Package perlu diberi nama LabAlat, dan kotak enumeration diberi stereotype `<<enumeration>>` dengan nama StatusPeminjaman dan KondisiPeralatan.
- Catatan alasan multiplisitas dan composition serta satu baris responsibility untuk setiap class belum ada pada diagram LAB.

Catatan pada diagram SIA:

- Label pesan sequence P07 menulis `inputNilai(nim, nilai, status = belum terpublikasi)`, sedangkan jobsheet P08 menetapkan `inputNilai(nilai: int)`. Nama method sama; diagram mengikuti jobsheet karena nim sudah menjadi atribut Mahasiswa dan status awal dicatat pada statusPublikasi.
- Tipe nilai dipilih `int` mengikuti jobsheet; alternatif huruf mutu dicatat sebagai keputusan desain karena rentang nilai belum ditetapkan dokumen.
- Atribut Mahasiswa dibatasi pada tiga data yang disebut SIA-UC11.
