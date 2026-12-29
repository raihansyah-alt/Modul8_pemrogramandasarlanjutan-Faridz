# Modul 8 - Enkapsulasi dalam Python

Project ini berisi contoh dan latihan pemrograman dasar lanjutan dengan Python. Materi utamanya adalah **enkapsulasi**, yaitu cara mengelompokkan data dan fungsi di dalam class serta mengatur cara data tersebut dibaca atau diubah.

Contoh-contoh menggunakan class mahasiswa, pengguna, dan rekening bank. Beberapa program meminta input melalui terminal agar konsepnya bisa dicoba langsung.

## Daftar file

| File | Materi |
|---|---|
| `KonsepEnkapsulasi.py` | Class, object, attribute, method, dan pengenalan enkapsulasi |
| `AccessModifiers.py` | Penamaan attribute public, protected (`_`), dan private-style (`__`) |
| `SingleDoubleUnderscore.py` | Perbedaan satu dan dua garis bawah serta name mangling |
| `PropertyDecorators.py` | `@property`, getter, setter, dan validasi nilai |
| `StudiKasusEnkapsulasi.py` | Validasi nomor telepon melalui property setter |
| `LatihanAccessModifiers.py` | Simulasi rekening bank, deposit, penarikan, dan saldo |
| `TugasAccessModifiers.py` | Pewarisan class, `super()`, dan method overriding |

## Konsep penting

- **Class** adalah cetak biru untuk membuat object. **Object** adalah instance yang dibuat dari class.
- **Attribute** menyimpan data object; **method** adalah fungsi yang berada di dalam class.
- `__init__` dijalankan ketika object dibuat. Parameter `self` merujuk pada object yang sedang digunakan.
- Nama biasa seperti `nama` bersifat public dan dapat diakses dari luar class.
- Awalan satu garis bawah seperti `_nilai` menandakan bahwa attribute sebaiknya dianggap sebagai bagian internal class. Python tetap mengizinkan aksesnya.
- Awalan dua garis bawah seperti `__saldo` memicu **name mangling**. Ini membantu mencegah akses atau benturan nama yang tidak disengaja, tetapi bukan pengamanan data yang kuat.
- `@property` menyediakan akses attribute dengan sintaks biasa, sementara getter dan setter dapat mengatur cara data dibaca atau diubah.
- Setter dapat memvalidasi data dan mengangkat `ValueError` jika aturan tidak dipenuhi.
- **Pewarisan** memungkinkan class turunan memakai fitur class induk. `super()` memanggil implementasi dari class induk; **overriding** berarti class turunan menyediakan implementasi method sendiri.

> Dalam Python, istilah protected dan private lebih merupakan konvensi penamaan daripada pembatas akses yang ketat.

## Persiapan

Pastikan Python sudah terpasang dan bisa dijalankan dari terminal. Periksa dengan:

```text
python --version
```

Jalankan file dari folder project, satu per satu:

```text
python .\KonsepEnkapsulasi.py
python .\AccessModifiers.py
python .\SingleDoubleUnderscore.py
python .\PropertyDecorators.py
python .\StudiKasusEnkapsulasi.py
python .\LatihanAccessModifiers.py
python .\TugasAccessModifiers.py
```

Program interaktif akan meminta data di terminal. Coba masukkan nilai yang valid dan tidak valid untuk melihat cara validasi bekerja. Misalnya, `PropertyDecorators.py` hanya menerima nilai antara 0 dan 100.

## Catatan saat mencoba

- File yang menggunakan `input()` mengharapkan masukan yang sesuai. Masukan bukan angka pada bagian yang memanggil `int()` atau `float()` dapat menyebabkan `ValueError`.
- Pada latihan rekening bank, saldo awal belum divalidasi di constructor, meskipun perubahan saldo melalui setter menolak nilai negatif.
- Contoh-contoh ini dibuat untuk pembelajaran dasar; program rekening bank dan validasi lainnya bukan aplikasi siap produksi.
