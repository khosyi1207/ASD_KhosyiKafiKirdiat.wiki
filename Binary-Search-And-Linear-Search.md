# Binary Search 
Ikhtisar Algoritma Algoritma adalah sekumpulan instruksi untuk memecahkan suatu masalah.

Contoh: Saya mencari  kata yang dimulai dengan huruf "K" di kamus.
Di manakah letak kata tersebut dalam  kamus dengan urutan dari a sampai z?

### Bagaimana cara menemukannya?
- Pencarian biner adalah algoritma yang dapat digunakan dalam masalah pencarian. Pencarian biner adalah algoritma yang masukannya berisi daftar berurutan. Jika nomor yang Anda masukkan ada dalam daftar, pencarian biner akan mengembalikan nilai nomor tersebut. Jika angkanya tidak terpenuhi, nilai NULL dikembalikan.
- Dalam kasus lain, Anda dapat menebak angka dari 1 hingga 100. Setelah menebak suatu angka, Anda akan diberi tahu apakah tebakan Anda terlalu tinggi atau terlalu rendah. Dan untuk memecahkan masalah ini menggunakan dua contoh algoritma.
     1.  Pencarian Sederhana Pencarian sederhana adalah pencarian sampai angka yang dicari ditemukan pada angka terkecil. Jika angka yang mewakili jawaban adalah 100, maka algoritma  akan menghapus angka-angka yang bukan jawaban secara berurutan dari 1 hingga 99, namun cara ini memakan  waktu karena harus menghapusnya satu per satu hingga jawabannya benar. 
     2. Semakin besar daftar datanya maka semakin lama pula proses pencarian datanya. Pencarian Biner Di sini, algoritma pencarian biner dimulai dengan mencari nomor pusat 50.
 Jika salah, Anda akan diberi tahu bahwa ukurannya terlalu besar atau terlalu kecil. Misalnya, jika nilainya terlalu kecil, algoritma pencarian biner menghilangkan angka 1 hingga 50, menyisakan angka 50 hingga 100, memilih angka 75 sebagai nilai rata-rata, dan melanjutkan daftar hingga nilai rata-rata mencapai nilai berikutnya.
     3. Lanjutkan pencarian. Nomor yang dicari akan ditemukan. Dengan menggunakan pencarian biner, setengah dari angka yang ditebak akan dihilangkan.
 Jika totalnya 100, tebak hingga 7 kali.
 Jadi, secara umum, saat menggunakan penelusuran biner pada elemen 'N', langkah terburuk log2 memerlukan N langkah.
 Pencarian biner hanya dapat digunakan ketika elemen daftar berurutan.
Mungkin ini sebagian code phyton yang bisa aku bagikan:
```python
def binary_search(x, y):
    low = 0
    high = len(x) - 1

    while low <= high:
        mid = (low + high) // 2
        guess = x[mid]
        if guess == y:
            return mid
        elif guess > y:
            high = mid - 1
        else:
            low = mid + 1
    return None

my_list = [1, 3, 5, 7, 9]
print(binary_search(my_list, 1))
```
Output: 
```
0
```

# Runningtime Algoritma 
     Runtime Algoritma yang paling efisien dalam hal waktu dan ukuran harus dipilih.
## Bagaimana kita bisa mengoptimalkan algoritma pencarian biner?
 Pendekatan Notasi Big O  adalah notasi khusus yang memungkinkan kita menggambarkan seberapa cepat suatu algoritma. Notasi Big-O berguna untuk membandingkan beberapa algoritma. 
- Contoh: Bob mungkin menulis algoritma yang dijalankan di bulan untuk menghitung pendaratan di bulan. Item yang dicari berjumlah 1.000.000.000 item.
 Jadi, jika penelusuran sederhana memerlukan pengecekan 1.000.000.000 item, namun penelusuran biner hanya memerlukan 30 pengecekan dan 30 milidetik.
- Bob memerlukan waktu 11 hari. Seiring bertambahnya ukuran elemen, peningkatan waktu pencarian biner tetap relatif kecil atau  jauh lebih cepat dibandingkan pencarian sederhana, yang  memakan waktu lebih lama.
 
### Notasi Big-O tidak mewakili waktu, melainkan waktu yang diperlukan untuk mengembangkan suatu algoritma.
- Notasi  O besar adalah O(log n) atau O(n).
- Algoritma 1 menarik 16 kotak satu demi satu.
- Untuk 16 operasi, waktu pelaksanaan yang dibutuhkan sejajar dengan kotak yang digambar, sehingga linier.
- Algoritma 2 mendeskripsikan kotak dengan  melipat kertas.
- Proses melipat satu kertas sama dengan membuat dua karton.
- Lipat empat kali lagi untuk membentuk 16 karton.


Karena proses pelipatan satu kertas menghasilkan dua lipatan  dari karton sebelumnya, maka notasi O besar untuk algoritma kedua adalah O (log n ).

### Berikut daftar Big O Notation dari yang tercepat sampai yang paling lambat.

1. O(log n) contoh Binary Search
2. O(n) contoh Simple Search
3. O(n*log n) contoh quicksort
4. O(n^2) contoh selection sort
5. O(n!) contoh the traveling seles person

### Kesimpulan Big O Notation 
Jadi kecepatan algoritma tidak diukur dengan detik tetapi di ukur dengan berdasarkan pertumbuhan dari operasinya.




