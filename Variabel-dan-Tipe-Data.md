Variabel diibaratkan sebagai sebuah kontainer/kotak/wadah yang didalamnya berisi data-data yang kita isi. Variabel berfungsi untuk memudahkan pada saat kita akan menjalankan program agar tidak kepanjangan.

***
![](https://github.com/LoSer15/python-learning/blob/main/boxes.png)

Ilustrasi bagaimana variabel bekerja. 

Sumber: https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/Variables
***
## Tipe Data di Python
* **Integer**: tipe data yang berupa angka bulat seperti 0, 1, 2, 3, 4, 5, dst.
* **Float**: tipe data yang berupa angka berkoma seperti 1.2, 2.4, 3.4, dsb (note: di bahasa program simbol "koma" ditulis dengan titik)
* **String**:  sebuah karakter yang menyusun sebuah kata atau kalimat baik berupa huruf maupun angka yg pada penulisan kodenya diapit dengan tanda kutip dua (" ")
* **Boolean**: tipe data yg hanya menghasilkan nilai "True/False"

Dari empat tipe data di atas, masih ada tipe-tipe data yang lainnya salah satu sumbernya di https://www.geeksforgeeks.org/python-data-types/

***

## Ketentuan Dalam Penamaan Variabel di Python
* Boleh diawali dengan simbol garis bawah ("_")
* Tidak diawali dengan angka
* Hanya mengandung karakter alpha-numerik (campuran antara huruf dengan angka) -contoh: test123
* Python bersifat case-sensitive dimana huruf kapital atau tidak sangat berpengaruh. Seperti variabel "a" dengan "A" merupakan variabel yang berbeda
* tidak boleh menggunakan simbol dash ("-")

    
       Contoh penamaan variabel:
                               ____test
                               test123
                               Test_123
                               test_123
                               myName

***
       Contoh program pada variabel:
                                    animals = "Elephant"
                                    print(animals)

                                    height = 3.2
                                    print(height,"m") 

                                    weight = 4000
                                    print(weight,"kg") 

                                    is_Animal = True
                                    print(is_Animal) 