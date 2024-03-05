# SIMPLE SEARCH DAN BINAR SEARCH 

Algoritma adalah serangkaian langkah atau instruksi yang dirancang untuk menyelesaikan suatu task atau tugas tertentu. Kemungkinan pemilihan algoritma sendiri berdasarkan pada penekankan implementasi dengan menggunakan Bahasa pemrograman phyton. Namun, implementasi dalam bahasa lain seperti Java, C, atau Pascal juga mudah ditemukan.

Dalam hal ini penting bagi kita untuk memahami perbandingan antara algoritma-algoritma yang ada karena implementasi dari suatu algoritma dapat dianggap tidak berguna jika kita tidak dapat memahami kelebihan dan kekurangannya dibandingkan dengan algoritma lain yang tersedia. Oleh karena itu, memahami karakteristik dan perbedaan antara algoritma-algoritma tersebut menjadi kunci untuk memilih yang paling sesuai dengan kebutuhan dan tujuan yang ingin dicapai.

### BINARY SEARCH 
Binary search adalah sebuah algoritma yang menggunakan inputan berupa list yang terdiri dari sebuah elemen yang terurut. Dalam konteks pencarian kata pada dictionary, Binary Search bisa menjadi solusi yang efektif. Algoritma ini bekerja dengan menggunakan list yang sudah diurutkan sebagai input. Ketika kata yang dicari ada dalam list tersebut, Binary Search akan memberikan posisi kata tersebut. Namun, jika kata tidak ditemukan, algoritma ini akan mengembalikan nilai null atau kosong.

> contohnya : 
* Pencarian sebuah kata dalam suatu dictionary dengan awalan huruf "K" dapat dilakukan dengan menggunakan binary search. Langkah-langkahnya adalah sebagai berikut:

1. Langkah pertama, kita mencari kata dalam dictionary secara urut dari awal sampai akhir.
2. Langkah kedua, karena kata yang dicari dimulai dengan huruf "K", kita memulai pencarian dari bagian tengah dictionary. Hal ini disebabkan karena huruf "K" termasuk dalam jajaran huruf-huruf akhir dalam alphabet.
3. Kasus ini dikenal sebagai "search problem", dan salah satu solusi penyelesaiannya adalah dengan menggunakan binary search.
4. Jika elemen yang dicari terdapat dalam list, binary search akan mengembalikan posisi dari kata tersebut. Namun, jika tidak ditemukan, binary search akan mengembalikan nilai null (nilai kosong).

### SIMPLE SEARCH WAY 
menebak angka urut sesuai range yang di punya 

> contoh soal :
* Saya memikirkan sebuah list angka antara 1 sampai 100, cobalah untuk menebak angka yang ada dalam fikiran saya dengan jumlah tebakan yang paling sedikit. Untuk setiap tebakan yang kalian berikan, saya akan menjawab tebakan dengan memberitahu apakah tebakan tersebut terlalu rendah, terlalu tinggi, atau justru tepat. 
* Cara : missal kalian akan menebak dengan [1,2,3,4] lalu kemudian saya akan memberikan sebuah jawaban yaitu missal “too low” itu menandakan angka 1 di eleminasi dan kalian dapat menggunakan 99 angka lainnya untuk menebak angka yang saya pikirkan. Saya akan terus melakukan perulangan jawaban secara sequential, sampai jawaban anda sama dengan jawaban saya. 
* Algoritma pencarian seperti ini disebut juga dengan simple search (stupid search)

### A better way to search (binary search)
* Cara yang lebih baik dalam memecahkan masalah yang sama 
* Dari 1 – 100 kita mulai dengan angka tengah yaitu 50, lalu kemudian saya akan memberikan sebuah jawaban yaitu missal “too low” itu menandakan 50 angka pertama sudah di eleminasi dan kalian dapat menggunakan 50 angka lainnya untuk menebak angka yang saya pikirkan. 
* Lalu tebakan kedua misalnya kita memilih “75” kemudian saya memberikan sebuah jawaban, misalnya “too hight” itu berarti mulai angka 75 ke atas sudah dapat kita eleminasi dan menggunakan sisa angka yang ada untuk menebak angka yang hendak di tebak. 
* Angka yang tersisa adalah 50 – 75. Melihat beberapa cara di atas, dimana kita memilih nilai tengah dari tiap list angka yang ada, dalam penebakan selanjutnya pun kita mencoba untuk menebak melalui nilai tengah yang ada di antara 50 – 75. Lalu kita mendapat 63 sebagai nilai tengahnya, lakukan pengandaian nilai tengah lagi, yaitu 57. Dan akhirnya saya mengucapkan “tepat” 

### Binary Search Performance Explained 

> contoh : 
kita mempertimbangkan pencarian kata dalam sebuah dictionary yang berisi 240.000 kata. Dalam kondisi terburuk, simple search akan memerlukan 240.000 langkah, karena setiap kata perlu diperiksa satu per satu. Namun, dengan adanya binary search, pada setiap tebakan, jumlah kata yang perlu diperiksa dikurangi setengahnya. Oleh karena itu, hanya diperlukan 18 langkah untuk menyelesaikan pencarian kata tersebut. Secara umum, untuk a elemen, Binary Search memerlukan log2 a langkah, sedangkan simple search memerlukan a langkah pencarian.

### Logaritma

Logaritma merupakan kebalikan dari pemangkatan (exponential) dimana 2^4 = 16 sama dengan log 2 dari 16 = 4, atau 2^6 = 32 sama dengan log 4 dari 32 = 5. Dari sini kita tau bahwa ketika menggunakan simple search, dalam kondisi terburuk, kita harus memeriksa setiap elemen satu per satu. Namun, dalam Binary Search, dalam kondisi terburuk, kita hanya perlu melakukan pencarian dengan logaritma basis 2 dari jumlah elemen tersebut.

### Binary Search in Python

Dalam indeksasi, posisi pertama dalam suatu list memiliki indeks 0, posisi kedua memiliki indeks 1, dan seterusnya. Ada sebuah fungsi bernama `binary_search` yang menerima dua parameter, yaitu list yang sudah terurut dan item yang dicari. Jika item tersebut ada dalam list, fungsi akan mengembalikan posisi item dalam list tersebut. Pada setiap tahap pencarian, fungsi akan memantau arraynya.

# Running Time and Big O Nation

### Running Time (Waktu Berjalan):

Dalam perbandingan antara Simple Search dan Binary Search berdasarkan Run Times for search algorithms, kita dapat melihat perbedaan signifikan dalam efisiensi keduanya:

1. **Simple Search (Pencarian Linear):**
   - Jika terdapat 100 item, memerlukan 100 langkah untuk menyelesaikan pencarian.
   - Jika terdapat 4.000.000.000 item, memerlukan 4.000.000.000 langkah untuk menyelesaikan pencarian.
   - Dalam hal ini, kompleksitas waktu Simple Search adalah O(n) (Linear Time), di mana jumlah langkah yang dibutuhkan sebanding dengan ukuran list.

2. **Binary Search (Pencarian Biner):**
   - Jika terdapat 100 item, hanya memerlukan sekitar 7 langkah untuk menyelesaikan pencarian.
   - Jika terdapat 4.000.000.000 item, hanya memerlukan sekitar 32 langkah untuk menyelesaikan pencarian.
   - Dalam hal ini, kompleksitas waktu Binary Search adalah O(log n) (Logarithmic Time), di mana jumlah langkah yang dibutuhkan tumbuh secara logaritmik seiring dengan pertumbuhan ukuran list.
Jadi, secara umum, Binary Search jauh lebih efisien dibandingkan dengan Simple Search karena menggunakan strategi pembagian setengah untuk mencari elemen yang dicari. Dengan demikian, Binary Search mampu menyelesaikan pencarian dengan jumlah langkah yang jauh lebih sedikit, bahkan pada ukuran list yang sangat besar sekalipun.

### Big O Notation
Big O Notation merupakan special notation (notasi Khusus) yang di gunakan untuk mendeskripsikan kecepatan suatu algoritma.
1. Algoritma Running Times Grow at Different Rates 
> Contoh : 
* Seorang bernama Bob diminta untuk menulis algoritma untuk NASA.
Algoritma ini digunakan untuk pendaratan di bulan, dan algoritma ini digunakan untuk menentukan posisi pendaratan.
 Bob hanya punya waktu 10 detik  untuk melakukan ini.
 Bob memiliki dua algoritma yaitu pencarian sederhana dan pencarian biner.
 Dengan asumsi bahwa pemeriksaan satu elemen memerlukan waktu 1 milidetik, Bob kemudian melakukan penghitungan pada 100 elemen.
 Jika Bob menggunakan penelusuran sederhana, penghitungannya memerlukan waktu  100 milidetik, namun jika ia menggunakan penelusuran biner, ia hanya perlu memeriksa 7 elemen dalam 7 milidetik.
 Kenyataannya, ada sekitar 1 miliar item yang harus dicari.
 Jika Bob melakukan pencarian biner, ia hanya membutuhkan 30 milidetik.
 Karena pencarian biner 15 kali lebih cepat dibandingkan pencarian sederhana.
 30 ms x 15 = 450 ms masih jauh dari batas 10 detik, jadi Bob juga menggunakan pencarian sederhana.
 namun ternyata Bob memilih metode pencarian yang salah, karena pencarian sederhana terhadap 1.000.000.000 akan memakan waktu 11 hari.
 Ternyata runtime pencarian biner dan runtime pencarian sederhana tidak tumbuh/berkembang pada tingkat/kecepatan yang sama.

* Peningkatan jumlah item pada Binary Search menghasilkan peningkatan waktu yang jauh lebih sedikit daripada Simple Search, menjadikan Binary Search jauh lebih cepat. Ini menyoroti pentingnya memahami bagaimana waktu komputasi suatu algoritma berkembang seiring dengan peningkatan ukuran masukan. Dengan demikian, Big O Notation menjadi relevan untuk membandingkan kinerja antar algoritma, karena memungkinkan kita untuk memprediksi bagaimana waktu eksekusi akan berubah ketika ukuran masukan meningkat.

2. Big O Notation Explained 
> Big O Notation adalah penggambaran suatu kecepatan berdasarkan sebuah algoritma. 
* Big O Notation tidak memperhitungkan kecepatan absolut suatu algoritma dalam satuan waktu seperti detik, tetapi memberikan kemampuan untuk membandingkan jumlah operasi yang dilakukan. Ini menggambarkan bagaimana kecepatan suatu algoritma berkembang seiring dengan pertumbuhan ukuran masukan, dinyatakan sebagai tingkat pertumbuhan.
* Misalnya, Binary Search memerlukan jumlah operasi logaritmik (log n) untuk memeriksa daftar dengan ukuran (n), sehingga Running Time Binary Search dengan Big O Notation adalah O(Log n). Notasi ini umumnya ditulis sebagai O(n), dengan huruf "O" besar mengindikasikan bahwa kita memperhatikan tingkat pertumbuhan algoritma dalam hal operasi yang diperlukan. 

3. Visualizing Diffrent Big O Run Times (Another Simple Case Study)
> Contoh : ada 16 kotak bernomor 1 sampai 16. Algoritma manakah yang cocok untuk menjelaskan kondisi ini?
* Simple search : Jika dijelaskan secara manual satu per satu sebanyak 16 kali, waktu yang dibutuhkan algoritma ini untuk dijalankan Tentu saja jumlah operasinya berbanding lurus dengan jumlah kotak yang diwakili, sehingga waktu eksekusi algoritma ini linier O(n).
* Binary search : Lipat kertas untuk melambangkan sebuah kotak. Dengan pendekatan ini, melipat kertas sekali =  1 operasi menghasilkan 2 kotak dalam 1 operasi. Lipatan keempat akan memberi kamu 16 grid yang kamu butuhkan O(log n)

4. Big O Establishes a Worst-Case Run Time
> Contoh: Mencari seseorang di buku telepon. Seperti mencari Adit.
 Namun data Adit ternyata tercantum pertama dalam phonebook, sehingga  tidak perlu  mencari semuanya. Jadi apakah algoritmanya menggunakan waktu O(n)? atau sebenarnya waktu O(1)?

* melalui kasus ini, kami langsung menemukan bahwa algoritma itu masih O(n) dan menjadi skenario terbaik dalam pemilihan algoritma. Sementara untuk Notasi Big O, di sisi lain, menangani skenario terburuk. Yang kemudian, misalnya, skenario terburuk, Anda akan mencari seluruhnya (setiap entri di buku telepon). Ini dapat digunakan untuk memastikan bahwa pencarian sederhana tidak  lebih lambat/lebih buruk dari waktu O(n).

5. Some Common Big O Run Times
Berikut adalah daftar Big O Notation yang umum ditemui (dari yang cepat ke lambat) :
- O(Log n), dikenal juga dengan long time. Contohnya yaitu Binary Search.
•	O(n), dikenal juga dengan linear time. Contohnya yaitu Simple Search.
•	O(n * Log n), contohnya yaitu Quicksort.
•	O(n^2), contohnya Selection Short.
•	O(n!), contohnya yaitu A really slow algorithm, like the traveling sales person.

6. Big O Notation (RECAP)
* Kecepatan algoritma tidak diukur dalam hitungan detik, tetapi dengan jumlah operasi yang diperlukan. Dengan kata lain, kita ingin memahami bagaimana waktu eksekusi suatu algoritma berkembang seiring dengan peningkatan jumlah input. 
* Waktu eksekusi suatu algoritma direkam atau diungkapkan menggunakan notasi Big-O. O(Log n) lebih cepat daripada O(n), tetapi perbedaan kecepatannya menjadi lebih nyata seiring dengan bertambahnya jumlah elemen.

### Tujuan 
Memberikan pemahaman dasar tentang konsep kecepatan algoritma, kompleksitas waktu, dan penerapan Big O Notation untuk memilih algoritma yang efisien dalam pemrograman komputer.
