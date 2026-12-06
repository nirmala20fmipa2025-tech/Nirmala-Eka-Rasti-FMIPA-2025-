{% raw %}
# Pendahuluan dan Pengenalan Cara Kerja Euler Math Toolbox
Nama: Nirmala Eka Rasti
NIM: 25030630101
Kelas: Matematika F


## 1. Pendahuluan

Euler Math Toolbox (EMT) adalah sistem terintegrasi yang merupakan perpaduan
kernel numerik Euler dan program komputer aljabar Maxima.


Bagian numerik, GUI, dan komunikasi dengan Maxima telah dikembangkan oleh R.
Grothmann, seorang profesor matematika di Universitas Eichstätt, Jerman.
Banyak algoritma numerik dan pustaka software open source yang digunakan di
dalamnya.


Maxima adalah program open source yang matang dan sangat kaya untuk
perhitungan simbolik dan aritmatika tak terbatas. Software ini dikelola oleh
sekelompok pengembang di internet.


Beberapa program lain (LaTeX, Povray, Tiny C Compiler, Python) dapat digunakan
di Euler untuk memungkinkan perhitungan yang lebih cepat maupun tampilan atau
grafik yang lebih baik.


Berkas kerja EMT disebut notebook dan berekstensi .en. Notebook bawaan EMT dapat
dibuka melalui menu File -&gt; Open Tutorials and Example -&gt; 00 First Steps.en.
Notebook ini berisi teks penjelasan berwarna hijau, baris perintah EMT berwarna
merah yang ditandai simbol &gt;, hasil perintah berupa angka, ekspresi matematika,
atau grafik, serta gambar pendukung.


Tekan [F11] untuk menampilkan atau menyembunyikan jendela grafik, sedangkan
[Ctrl]+[G] digunakan untuk menyembunyikan jendela grafik. Perpindahan antara
grafik dan teks dapat dilakukan dengan tombol [TAB]. Teks penjelasan dapat
diedit melalui Edit -&gt; Edit Comment atau tombol [F5], sedangkan untuk
menambahkan baris perintah baru, tekan [Shift]+[Ctrl]+[Enter].


## 2. Komentar (Teks Uraian)

Komentar dapat memuat markup berikut. Tanda * Judul membuat judul, ** Sub-Judul
membuat subjudul, latex: dan mathjax: menampilkan rumus, maxima: menampilkan
rumus dari Maxima, URL ditulis langsung atau dengan format "See: url | teks",
image: nama.png menyisipkan gambar dari folder images, dan --- membuat garis
pemisah. Paragraf dipisahkan dengan baris kosong, baris perintah diawali &gt; dan
komentar diawali //.


# Judul : membuat judul utama, contoh: * Pengenalan EMT

## Sub-Judul : membuat subjudul, contoh: ** Perhitungan Matematika

$$\frac{x^2-1}{x-1} = x + 1 : menampilkan persamaan matematika$$


maxima: 'integrate(x^3,x) = integrate(x^3,x) + C : menampilkan perintah
simbolik


  <a href="http://www.euler-math-toolbox.de : menampilkan tautan situs web">http://www.euler-math-toolbox.de : menampilkan tautan situs web</a>


  <a href="http://www.google.de">Google : menampilkan tautan dengan nama tertentu</a>


image: hati.png : menampilkan gambar dari folder images


---

Hasil sintaks-sintaks di atas adalah sebagai berikut.


$$\frac{x^2-1}{x-1} = x + 1$$
maxima: 'integrate(x^3,x) = integrate(x^3,x) + C
  <a href="http://www.euler-math-toolbox.de">http://www.euler-math-toolbox.de</a>
  <a href="http://www.google.de">Google</a>


---

\>// baris perintah diawali dengan \>, komentar (keterangan) diawali dengan //


# 3. Baris Perintah

EMT berorientasi pada baris perintah. Anda dapat menuliskan satu atau lebih
perintah dalam satu baris perintah. Setiap perintah harus diakhiri dengan koma
atau titik koma.


Titik koma menyembunyikan output (hasil) dari perintah.


Sebuah koma mencetak hasilnya.


Setelah perintah terakhir, koma diasumsikan secara otomatis (boleh tidak
ditulis).


Dalam contoh berikut, kita mendefinisikan variabel r yang diberi nilai 1.25.
Output dari definisi ini adalah nilai variabel, tetapi karena tanda titik koma
nilai ini tidak ditampilkan. Pada kedua perintah di belakangnya, hasil
perhitungan ditampilkan: luas lingkaran (pi*r^2) dan keliling lingkaran
(2*pi*r).


\>r=1.25; pi\*r^2, 2\*pi\*r


    4.90873852123
    7.85398163397

Beberapa catatan tentang penulisan sintaks perintah EMT.


Pastikan menggunakan titik desimal, bukan koma desimal untuk bilangan!


Gunakan * untuk perkalian dan ^ untuk eksponen (pangkat).


Seperti biasa, * dan / bersifat lebih kuat daripada + atau -.


^ mengikat lebih kuat dari *, sehingga pi*r^2 merupakan rumus luas lingkaran.


Jika perlu, tambahkan tanda kurung, seperti pada 2^(2^3).


Perintah r = 1.25 menyimpan nilai ke variabel di EMT. Anda juga dapat menulis r
:= 1.25, menggunakan spasi sesuka Anda, dan mengakhiri baris perintah dengan
komentar yang diawali dua garis miring (//).


\>r := 1.25 // Komentar: Menggunakan := sebagai ganti =


    1.25

Argumen atau input untuk fungsi ditulis di dalam tanda kurung. Fungsi
trigonometri bekerja dengan radian, dan derajat dapat ditulis dengan simbol °.


\>sin(45°), cos(pi), log(sqrt(E))


    0.707106781187
    -1
    0.5

Untuk merujuk ke hasil sebelumnya dalam baris perintah yang sama, gunakan "%".


\>(sqrt(5)+1)/2, %^2-%+1 // Memeriksa solusi x^2-x+1=0


    1.61803398875
    2

## Latihan 1: Perhitungan Dasar

Contoh 1: Menghitung luas segitiga dengan alas 12 dan tinggi 7. Rumus luas
segitiga adalah setengah hasil kali alas dan tinggi.


\>alas=12; tinggi=7; luas=alas\*tinggi/2, luas


    42
    42

Contoh 2: Menghitung nilai fungsi kuadrat f(x)=x^2-4x+5 untuk x = 3. Diperoleh
3^2 - 4(3) + 5 = 2.


\>x=3; f=x^2-4\*x+5, f


    2
    2

# 4. Satuan

EMT dapat mengubah unit satuan menjadi sistem standar internasional (SI).
Tambahkan satuan di belakang angka untuk konversi sederhana. Untuk konversi ke
dan antar unit, EMT menggunakan operator -&gt;.


\>1miles // 1 mil = 1609,344 m


    1609.344

\>4km -\> miles, 4inch -\> " mm"


    2.48548476895
    101.6 mm

## Latihan 2: Konversi Satuan

Contoh 1: Mengubah kilometer menjadi meter (1 km = 1000 m).


\>5km


    5000

Contoh 2: Mengubah mil menjadi meter (1 mil = 1609,344 m).


\>2miles


    3218.688

Contoh 3: Mengubah kilometer menjadi mil.


\>10km -\> miles


    6.21371192237

Contoh 4: Mengubah inci menjadi milimeter (1 inci = 25,4 mm).


\>5inch -\> " mm"


    127 mm

# 5. Format Tampilan Nilai

EMT menyediakan perintah untuk mengatur banyaknya digit yang ditampilkan.
Perintah pi menampilkan format standar, long pi lebih panjang, short pi lebih
sedikit digit, dan fraction pi mencoba menampilkan nilai dalam bentuk pecahan.


\>pi


    3.14159265359

\>longest pi


          3.141592653589793 

\>long pi


    3.14159265359

\>short pi


    3.1416

\>shortest pi


       3.1 

\>fraction pi


    312689/99532

\>short 1200\*1.03^10, long E, longest pi


    1612.7
    2.71828182846
          3.141592653589793 

Format tampilan dapat diatur untuk semua perintah selanjutnya. Untuk
mengembalikan ke format asli gunakan "defformat" atau "reset".


\>longestformat; pi, defformat; pi


    3.141592653589793
    3.14159265359

\>1/7+1/4, fraction %


    0.392857142857
    11/28

# 6. Perintah Multibaris

Perintah multi-baris membentang di beberapa baris yang terhubung dengan "..." di
setiap akhir baris, kecuali baris terakhir. Gunakan [Ctrl]+[Enter] untuk
menghasilkan tanda pindah baris tersebut, dan [Ctrl]+[Backspace] untuk
menggabungkan suatu baris ke baris sebelumnya. Tanda ... harus berada di akhir
baris meskipun baris tersebut memuat komentar.


\>a=4; b=15; c=2; // menyelesaikan a\*x^2+b\*x+c=0 secara manual ...  
\>   D=sqrt(b^2/(a^2\*4)-c/a); ...  
\>   -b/(2\*a) + D, ...  
\>   -b/(2\*a) - D


    -0.138444501319
    -3.61155549868

# 7. Daftar Variabel

Gunakan perintah "listvar" untuk menampilkan semua variabel yang sudah
didefinisikan.


\>listvar


    tinggi              7
    r                   1.25
    alas                12
    luas                42
    x                   3
    f                   2
    a                   4
    b                   15
    c                   2
    D                   1.73655549868123

listvar hanya menampilkan variabel buatan pengguna. EMT membedakan huruf besar
dan kecil, sehingga variabel "d" berbeda dengan "D". Contoh berikut menampilkan
semua unit yang berakhiran "m" dengan mencari variabel yang berisi "m$".


\>listvar m$


    km$                 1000
    cm$                 0.01
    mm$                 0.001
    nm$                 1853.24496
    gram$               0.001
    m$                  1
    hquantum$           6.62606957e-34
    atm$                101325

Untuk menghapus variabel tanpa memulai ulang EMT gunakan perintah "remvalue".


\>remvalue a,b,c,D

\>D


    Variable D not found!
    Error in:
    D ...
     ^

# 8. Menampilkan Panduan

Panduan fungsi EMT dapat dibuka dengan menekan [F1] atau melalui menu Help -&gt;
Reference. Klik dua kali pada nama fungsi untuk membuka panduannya. EMT juga
menyediakan fungsi bilangan acak: random(n) menghasilkan n bilangan acak uniform
antara 0 dan 1, dan normal(n) menghasilkan n bilangan berdistribusi normal.
Keluaran fungsi acak dapat berubah pada setiap pelaksanaan.


\>intrandom(10,6)


    [4,  2,  6,  2,  4,  2,  3,  2,  2,  6]

\>random(10)


    [0.270906,  0.704419,  0.217693,  0.445363,  0.308411,  0.914541,
    0.193585,  0.463387,  0.095153,  0.595017]

\>normal(10)


    [-0.495418,  1.6463,  -0.390056,  -1.98151,  3.44132,  0.308178,
    -0.733427,  -0.526167,  1.10018,  0.108453]

# 9. Matriks dan Vektor

Vektor dan matriks ditulis dengan tanda kurung siku. Elemen dalam satu baris
dipisahkan dengan koma, baris matriks dipisahkan dengan titik koma. Rentang
bilangan dibuat dengan tanda titik dua (:).


\>v=[4,5,6,3,2,1]


    [4,  5,  6,  3,  2,  1]

\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

\>c=1:5


    [1,  2,  3,  4,  5]

\>w=0:0.1:1


    [0,  0.1,  0.2,  0.3,  0.4,  0.5,  0.6,  0.7,  0.8,  0.9,  1]

\>mean(w^2)


    0.35

Perintah mean(w^2) menghitung rata-rata kuadrat elemen-elemen vektor w.
* 10. Bilangan Kompleks


Satuan imajiner ditulis dengan huruf I kapital (ditampilkan sebagai i). Fungsi
re(z), im(z), conj(z), arg(z), dan deg() digunakan untuk memperoleh bagian riil,
bagian imajiner, konjugat, argumen, dan sudut dalam derajat.


\>z=2+3\*I, re(z), im(z), conj(z), arg(z), deg(arg(z)), deg(arctan(3/2))


    2+3i
    2
    3
    2-3i
    0.982793723247
    56.309932474
    56.309932474

\>deg(arg(I)) // 90°


    90

\>sqrt(-1) // Error!


    Floating point error!
    Error in sqrt
    Error in:
    sqrt(-1) // Error! ...
            ^

\>sqrt(complex(-1))


    0+1i

EMT menganggap semua hasil perhitungan berupa bilangan riil, sehingga akar
kuadrat -1 perlu dinyatakan dengan complex(-1) agar menghasilkan bilangan
kompleks.


\>complex(-1), sqrt(%)


    -1+0i 
    0+1i

# 11. Matematika Simbolik dengan Maxima

EMT melakukan perhitungan simbolik (eksak) melalui Maxima. Ekspresi simbolik
diawali dengan tanda &amp;. Perintah expand menjabarkan bentuk aljabar, factor
memfaktorkan, solve menyelesaikan persamaan, diff menghitung turunan, dan
integrate menghitung integral.


\>&(a+b)^2


    
                                          2
                                   (b + a)
    

\>&expand((a+b)^2), &factor(x^2+5\*x+6)


    
                                2            2
                               b  + 2 a b + a
    
    
                               (x + 2) (x + 3)
    

\>&solve(a\*x^2+b\*x+c,x) // rumus abc


    
                         2                         2
                 - sqrt(b  - 4 a c) - b      sqrt(b  - 4 a c) - b
            [x = ----------------------, x = --------------------]
                          2 a                        2 a
    

\>&(a^2-b^2)/(a+b), &ratsimp(%) // ratsimp menyederhanakan pecahan


    
                                    2    2
                                   a  - b
                                   -------
                                    b + a
    
    
                                    a - b
    

\>10! // nilai faktorial (modus EMT)


    3628800

\>&10! // nilai faktorial (simbolik dengan Maxima)


    
                                   3628800
    

Untuk menggunakan perintah Maxima secara langsung, awali dengan "::" (modus
kompatibilitas) atau ":::" (sintaks asli Maxima; harus ada spasi setelahnya).


\>factor(1000) // faktor 1000 (EMT)


    [2,  2,  2,  5,  5,  5]

\>:: factor(1000) // faktorisasi prima (Maxima)


    
                                     3  3
                                    2  5
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

\>::: binomial(5,2); // nilai C(5,2)


    
                                      10
    

\>::: binomial(m,4); // C(m,4)=m!/(4!(m-4)!)


    
                          (m - 3) (m - 2) (m - 1) m
                          -------------------------
                                     24
    

\>::: trigexpand(cos(x+y)); // rumus cos(x+y)


    
                        cos(x) cos(y) - sin(x) sin(y)
    

\>::: trigexpand(sin(x+y));


    
                        cos(x) sin(y) + sin(x) cos(y)
    

Untuk menyimpan ekspresi simbolik ke dalam variabel gunakan "&amp;=", dan untuk
mensubstitusikan nilai gunakan "with".


\>p1 &= (x^3+1)/(x+1)


    
                                     3
                                    x  + 1
                                    ------
                                    x + 1
    

\>&ratsimp(p1)


    
                                   2
                                  x  - x + 1
    

\>&p1 with x=3 // (3^3+1)/(3+1)


    
                                      7
    

\>&p1 with x=a+b, &ratsimp(%) // substitusi dengan variabel baru


    
                                        3
                                 (b + a)  + 1
                                 ------------
                                  b + a + 1
    
    
                         2                  2
                        b  + (2 a - 1) b + a  - a + 1
    

\>&diff(p1,x) // turunan p1 terhadap x


    
                                  2      3
                               3 x      x  + 1
                               ----- - --------
                               x + 1          2
                                       (x + 1)
    

\>&integrate(p1,x) // integral p1 terhadap x


    
                                 3      2
                              2 x  - 3 x  + 6 x
                              -----------------
                                      6
    

# 12. Tampilan LaTeX dan Perintah Maxima

Tampilan simbolik dapat dibuat lebih rapi dengan LaTeX (jika LaTeX terpasang)
dengan menambahkan tanda $ di depan tanda &amp; pada setiap perintah Maxima.


\>$&(a+b)^2


$$\left(b+a\right)^2$$\>$&expand((a+b)^2), $&factor(x^2+5\*x+6)


$$\left(x+2\right)\,\left(x+3\right)$$![images/TugasApkom2NirmalaEkaRasti25030630101-003.png](images/TugasApkom2NirmalaEkaRasti25030630101-003.png)

\>$&solve(a\*x^2+b\*x+c,x) // rumus abc


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,  a\,c}-b}{2\,a} \right] $$\>$&(a^2-b^2)/(a+b), $&ratsimp(%)


$$a-b$$![images/TugasApkom2NirmalaEkaRasti25030630101-006.png](images/TugasApkom2NirmalaEkaRasti25030630101-006.png)

Bentuk penulisan dan keluaran perintah Maxima dapat berbeda bergantung pada mode
yang digunakan (&amp;, ::, atau :::). Jika suatu perintah tidak berjalan, periksa
kembali tanda awalan dan sintaksnya.
* 13. Latihan Soal Tambahan EMT


Soal latihan tambahan mencakup perhitungan dasar, fungsi matematika, konversi
satuan, vektor dan matriks, bilangan kompleks, serta matematika simbolik.


Aritmetika: hitung 25+17, 50-23, dan 8*9.


\>25+17, 50-23, 8\*9


    42
    27
    72

Logaritma: hitung logaritma natural dari e^3.


\>log(E^3)


    3

Lingkaran: hitung luas lingkaran dengan jari-jari 7 (49p ˜ 153.94).


\>r=7; pi\*r^2


    153.938040026

Fungsi kuadrat: hitung f(4) untuk f(x)=x^2+2x+1.


\>x=4; x^2+2\*x+1


    25

Bilangan kompleks: tentukan bagian riil dan imajiner dari z=4+5i.


\>z=4+5\*I; re(z), im(z)


    4
    5

Faktorisasi: faktorkan x^2-16.


\>&factor(x^2-16)


    
                               (x - 4) (x + 4)
    

Turunan: tentukan turunan f(x)=x^3+4x^2.


\>&diff(x^3+4\*x^2,x)


    
                                     2
                                  3 x  + 8 x
    

Integral: hitung integral 3x^2 dx.


\>&integrate(3\*x^2,x)


    
                                       3
                                      x
    

Konversi satuan: ubah 3 mil menjadi meter.


\>3miles


    4828.032

Trigonometri: hitung nilai sin 30°.


\>sin(30°)


    0.5

# 14. Kesimpulan

Euler Math Toolbox dapat digunakan untuk berbagai kebutuhan matematika, mulai
dari operasi aritmetika dasar, fungsi matematika, konversi satuan, pengolahan
vektor dan matriks, bilangan kompleks, hingga perhitungan simbolik dengan
Maxima. Penguasaan EMT dapat ditingkatkan dengan mencoba perintah secara
langsung, membaca bantuan fungsi, serta memeriksa keluaran setiap perintah.


{% endraw %}
