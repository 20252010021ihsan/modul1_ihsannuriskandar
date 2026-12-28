# Modul 1 — Fungsi pada Python

Kumpulan contoh program praktikum untuk mempelajari dasar-dasar fungsi dalam
Python. Contoh-contoh di folder ini berdiri sendiri dan dapat dijalankan satu
per satu.

## Tujuan pembelajaran

Setelah mempelajari contoh-contoh ini, diharapkan Anda memahami cara:

- membuat dan memanggil fungsi;
- mengirim data melalui parameter dan argumen;
- menggunakan argumen posisional dan keyword;
- mengembalikan nilai dengan `return`;
- menerima jumlah argumen yang bervariasi dengan `*args`;
- membaca masukan pengguna dan mengolahnya; serta
- membedakan variabel global dan lokal.

## Daftar contoh

| File | Materi |
|---|---|
| `NotFungsi.py` | Contoh instruksi salam berulang tanpa fungsi. Bandingkan dengan `Fuungsi_SalamPagi.py`. |
| `FungsiPython.py` | Membuat dan memanggil fungsi tanpa parameter. |
| `Fuungsi_SalamPagi.py` | Fungsi dengan satu parameter untuk menampilkan salam bagi beberapa nama. |
| `Fungsi_2Parameter.py` | Fungsi dengan dua parameter untuk menghitung luas persegi panjang dan menampilkan hasilnya. |
| `Fungsi_Keyword.py` | Mengirim argumen berdasarkan nama parameter (keyword argument). |
| `FungsiReturn.py` | Menghitung luas dan mengembalikan hasil dari fungsi menggunakan `return`. |
| `Fungsi_ArgFleksibel.py` | Menjumlahkan banyak argumen menggunakan `*args` dan perulangan. |
| `FungsiInput_ArgFleksibel.py` | Membaca beberapa bilangan yang dipisahkan spasi, lalu menjumlahkannya. |
| `FungsiInput2_ArgFleksibel.py` | Meminta jumlah bilangan, membaca satu per satu, lalu menjumlahkannya. |
| `FungsiVar_GlobalLocal.py` | Melihat perbedaan variabel global dan lokal, termasuk nama lokal yang menutupi nama global di dalam fungsi. |
| `FungsiVar_GlobalLocal2.py` | Membaca variabel lokal di dalam fungsi dan variabel global dari dalam fungsi. |

## Menjalankan program

Pastikan Python sudah terpasang. Buka terminal di folder ini, kemudian jalankan
satu file dengan perintah:

```text
python FungsiPython.py
```

Ganti `FungsiPython.py` dengan nama file contoh lain yang ingin dicoba. Pada
sebagian sistem, perintah untuk menjalankan Python adalah `py` atau `python3`.

Contoh yang memakai `input()` akan menunggu Anda memasukkan data di terminal.
Masukkan bilangan bulat yang valid; pada `FungsiInput_ArgFleksibel.py`,
pisahkan bilangan dengan spasi, misalnya `2 5 10`.

## Konsep penting

### Fungsi, parameter, dan argumen

Fungsi adalah kumpulan instruksi bernama yang bisa digunakan kembali.
`def nama_fungsi(...):` digunakan untuk mendefinisikannya. Parameter adalah
nama tempat fungsi menerima data, sedangkan argumen adalah nilai yang diberikan
saat fungsi dipanggil.

### Argumen posisional dan keyword

Argumen posisional dipasangkan dengan parameter berdasarkan urutannya, seperti
`hitung_luas_persegipanjang(10, 8)`. Argumen keyword menyebut nama parameternya,
seperti `hitung_luas_persegipanjang(panjang=10, lebar=8)`, sehingga urutan
penulisannya dapat berbeda.

### `print` dan `return`

`print()` menampilkan informasi ke layar. `return` mengirimkan nilai kembali
dari fungsi supaya pemanggil dapat menyimpan atau menggunakan nilai tersebut
untuk operasi lain.

### `*args`

`*args` memungkinkan fungsi menerima sejumlah argumen posisional. Di contoh
penjumlahan, setiap nilai dijumlahkan ke variabel `total`. Bentuk `*bilangan`
saat memanggil fungsi membongkar isi list menjadi argumen-argumen terpisah.

### Variabel lokal dan global

Variabel yang dibuat di luar fungsi disebut global. Variabel yang dibuat di
dalam fungsi disebut lokal dan hanya tersedia di dalam fungsi itu. Jika sebuah
fungsi membuat variabel lokal dengan nama yang sama seperti variabel global,
di dalam fungsi nama tersebut merujuk ke variabel lokal. Contoh-contoh di
folder ini membaca variabel global; contoh `FungsiVar_GlobalLocal.py` tidak
mengubah nilai globalnya.

### Masukan pengguna

`input()` membaca teks dari pengguna. `int()` mengubah teks angka menjadi
bilangan bulat. Pada `FungsiInput_ArgFleksibel.py`, `split()` memisahkan teks
berdasarkan spasi. Pada `FungsiInput2_ArgFleksibel.py`, `append()` menambahkan
setiap bilangan ke dalam list.

## Urutan belajar yang disarankan

1. Bandingkan `NotFungsi.py` dengan `Fuungsi_SalamPagi.py`.
2. Pelajari fungsi sederhana di `FungsiPython.py`.
3. Lanjutkan ke parameter dan argumen di `Fungsi_2Parameter.py` dan
   `Fungsi_Keyword.py`.
4. Bandingkan `print` dan `return` di `FungsiReturn.py`.
5. Pelajari `*args` di `Fungsi_ArgFleksibel.py`, lalu coba dua contoh input.
6. Tutup dengan variabel global dan lokal di kedua file `FungsiVar_GlobalLocal`.

## Latihan

- Ubah panjang dan lebar, lalu periksa hasil luasnya.
- Tambahkan nama lain ketika memanggil `salam_pagi`.
- Coba jumlahkan lebih banyak atau lebih sedikit angka dengan `jumlahkan`.
- Di `FungsiVar_GlobalLocal.py`, ubah nilai lokal dan global secara terpisah,
  lalu amati bagian keluaran yang berubah.
- Sebelum menjalankan setiap contoh, tebak hasilnya terlebih dahulu.
