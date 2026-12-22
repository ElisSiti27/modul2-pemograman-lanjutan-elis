# Modul 2 - Pemrograman Python Lanjutan

Repositori ini berisi latihan dasar dan lanjutan menggunakan **string** dalam bahasa Python. String adalah teks, misalnya `"Nama"`, `"Python"`, atau `"Pemrograman"`.

Materinya dibuat dalam file kecil agar pemula dapat mempelajari satu konsep pada satu waktu.

## Materi yang dipelajari

- Membuat dan menggabungkan string
- Mengambil bagian string dengan slicing
- Mengubah huruf menjadi huruf besar atau kecil
- Menghitung panjang dan kemunculan karakter
- Memeriksa awal dan akhir string
- Mencari teks dengan `find()`
- Mengganti teks dengan `replace()`
- Memecah dan menyambung string
- Menggunakan input dari pengguna
- Menggunakan f-string dan format string
- Escape character seperti `\n` untuk baris baru dan `\t` untuk tab

## Persyaratan

Sebelum menjalankan proyek ini, siapkan:

1. **Python 3**
2. **Terminal** atau Command Prompt
3. **Editor kode**, misalnya Visual Studio Code

Tidak ada library atau paket tambahan yang perlu dipasang. Semua contoh menggunakan fitur bawaan Python.

## Mendapatkan proyek

Jika proyek belum ada di komputer, unduh dengan perintah berikut:

```powershell
git clone https://github.com/ElisSiti27/modul2-pemograman-lanjutan-elis.git
cd modul2-pemograman-lanjutan-elis
```

Jika sudah membuka folder proyek di VS Code, buka terminal dengan menu **Terminal > New Terminal**.

## Cara menjalankan file

Gunakan salah satu perintah berikut:

```powershell
py NamaFile.py
```

atau:

```powershell
python NamaFile.py
```

Contoh:

```powershell
py .\ManipulasiString.py
py .\Latihan1.py
py .\StringUpperCase.py
```

Untuk file yang meminta input, ketik jawaban di terminal lalu tekan **Enter**.

## Daftar file latihan

### Contoh manipulasi string

| File | Pembahasan |
|---|---|
| `ManipulasiString.py` | Kumpulan contoh string dalam satu file |
| `String.py` | Pengenalan string |
| `StringCombine.py` | Menggabungkan string |
| `StringPerkalian.py` | Mengulang string |
| `StringSlicing.py` | Mengambil bagian string |
| `StringLEN.py` | Menghitung panjang string |
| `StringUpperCase.py` | Mengubah menjadi huruf besar |
| `StringLowerCase.py` | Mengubah menjadi huruf kecil |
| `StringReverseCase.py` | Membalik kapitalisasi huruf |
| `StringFind.py` | Mencari posisi teks |
| `StringIn.py` | Memeriksa keberadaan teks |
| `StringReplace.py` | Mengganti teks |
| `StringStrip.py` | Menghapus spasi di tepi string |
| `StringCount.py` | Menghitung kemunculan karakter |
| `StringStartswith.py` | Memeriksa awal string |
| `StringEndswith.py` | Memeriksa akhir string |
| `StringSplitJoin.py` | Memecah dan menyambung string |
| `StringEscape.py` | Karakter escape |
| `StringFormat.py` | Fungsi `format()` |
| `StringFormatSpecifiers.py` | Format specifier lama |
| `StringF-Strings.py` | Penggunaan f-string |

### Latihan dan contoh aplikasi

| File | Pembahasan |
|---|---|
| `Latihan1.py` | Meminta nama dan alamat |
| `Latihan2.py` | Memanipulasi input pengguna |
| `Latihan3.py` | Operasi string lanjutan |
| `Latihan4.py` | Operasi string lanjutan |
| `Latihan5.py` | Operasi string lanjutan |
| `Latihan6.py` | Mengganti kata dalam sebuah kalimat |
| `RegisterApps.py` | Contoh validasi panjang password dan peran pengguna |

> `RegisterApps.py` hanya merupakan latihan pembelajaran. Tidak menyimpan data atau password secara permanen.

## Struktur folder

```text
Modul2_Elis/
├── Latihan1.py
├── Latihan2.py
├── Latihan3.py
├── Latihan4.py
├── Latihan5.py
├── Latihan6.py
├── ManipulasiString.py
├── RegisterApps.py
├── String*.py
└── README.md
```

## Contoh penggunaan

Mengubah teks menjadi huruf besar:

```python
teks = "python"
print(teks.upper())
# Hasil: PYTHON
```

Menggabungkan nilai ke dalam teks:

```python
nama = "Elis"
print(f"Nama saya {nama}")
```

Mengganti kata:

```python
teks = "Saya belajar Java"
teks_baru = teks.replace("Java", "Python")
print(teks_baru)
```

## Tips belajar

- Jalankan satu file setiap kali dan baca hasilnya.
- Baca komentar atau penjelasan yang ada di dalam kode.
- Ubah nilai variabel, lalu jalankan kembali untuk melihat perbedaan hasil.
- Coba beberapa nilai input yang berbeda.
- Jika muncul error, periksa nama file, letak folder, dan tanda baca pada kode.

## Menyimpan perubahan ke GitHub

Setelah mengubah atau menambah file, perubahan dapat disimpan dan dikirim ke GitHub:

```powershell
git add .
git commit -m "Update materi pemrograman Python"
git push origin main
```
