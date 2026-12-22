# Modul 3 - Pengelolaan File dengan Python

Project ini berisi contoh dan latihan dasar untuk mempelajari cara Python bekerja dengan file teks. Materinya meliputi membaca, menulis, menambahkan isi, mengganti nama, dan menghapus file.

## Tujuan pembelajaran

Setelah mencoba program-program di folder ini, diharapkan Anda memahami:

- Cara menentukan lokasi file menggunakan `pathlib.Path`.
- Cara membuka file dengan `open()` dan menutupnya secara otomatis menggunakan `with`.
- Perbedaan mode file `"r"` (baca), `"w"` (tulis ulang), dan `"a"` (tambah di akhir).
- Cara membaca semua isi file dengan `.read()` atau membacanya baris demi baris dengan `for`.
- Cara menulis teks menggunakan `.write()` dan menambahkan baris baru menggunakan `\n`.
- Cara memeriksa keberadaan file serta mengganti nama dan menghapus file.

## Daftar program

| Program | Kegunaan |
|---|---|
| `BacaFile.py` | Membaca dan menampilkan seluruh isi `Latihan1.txt`. |
| `BacaFile2.py` | Contoh lain membaca seluruh isi `Latihan1.txt`. |
| `BacaFile3.py` | Contoh membaca seluruh isi `Latihan1.txt` dengan nama variabel path yang berbeda. |
| `LoopFile.py` | Membaca `Latihan1.txt` baris demi baris menggunakan perulangan `for`. |
| `Latihan.py` | Membandingkan pembacaan dengan `.read()` dan perulangan pada `data.txt`. |
| `TulisFile.py` | Menulis dua baris ke `data_baru.txt` menggunakan mode `"w"`. |
| `AppendFile.py` | Menambahkan satu baris ke akhir `data_baru.txt` menggunakan mode `"a"`. |
| `BacaTulisFile.py` | Menulis ulang `data.txt`, lalu membaca dan menampilkan isinya. |
| `RenameFile.py` | Mengganti nama `Latihan1.txt` menjadi `LatihanSaya.txt` jika file tujuan belum ada. |
| `HapusFile.py` | Menghapus `data_baru.txt` jika file tersebut tersedia. |
| `Tugas.py` | Mendemonstrasikan menulis, membaca, mengganti nama, lalu menghapus file output. |

## Berkas teks

- `Latihan1.txt` adalah contoh file sumber untuk program pembaca.
- `LatihanSaya.txt` adalah file tujuan yang digunakan dalam contoh penggantian nama.
- `data.txt` digunakan oleh `Latihan.py` dan `BacaTulisFile.py`.
- `data_baru.txt` digunakan oleh program menulis, menambahkan, dan menghapus file.
- `output.txt` dan `new_output.txt` digunakan sementara oleh `Tugas.py`.

## Cara menjalankan

Pastikan Python sudah terpasang, lalu buka terminal di folder project ini. Jalankan salah satu program, misalnya:

```powershell
python .\BacaFile.py
```

Ganti `BacaFile.py` dengan nama program lain yang ingin dicoba. Program-program ini menggunakan file teks yang berada di folder yang sama dengan file `.py`-nya.

## Perhatian sebelum menjalankan

Beberapa program mengubah file, bukan hanya membacanya:

- `TulisFile.py` dan `BacaTulisFile.py` menggunakan mode `"w"`. Jika file sudah ada, isinya akan diganti.
- `AppendFile.py` menambahkan teks ke isi lama. Menjalankannya berkali-kali akan menambahkan baris berkali-kali.
- `RenameFile.py` mengubah nama file sumber; proses ini bukan membuat salinan. Jika file tujuan sudah ada, program melewati proses rename.
- `HapusFile.py` menghapus `data_baru.txt`.
- `Tugas.py` membuat, mengganti nama, dan menghapus file output.

Sebelum mencoba program yang mengubah atau menghapus file, baca kodenya terlebih dahulu dan buat salinan file penting jika diperlukan.
