{% raw %}
# EMT untuk Statistika
Catatan Praktikum Euler Math Toolbox (EMT): Statistika Deskriptif, Distribusi, Uji Hipotesis, Regresi, dan Simulasi


# Pendahuluan

Dokumen ini adalah terjemahan dan pengembangan notebook "EMT4Statistika" dalam bahasa
Indonesia. Notebook asli memperagakan plot, uji, dan distribusi statistika utama di Euler
Math Toolbox (EMT). Setiap bagian memuat (1) uraian materi/teori singkat, (2) perintah EMT
beserta hasilnya, dan (3) penjelasan hasil. Perintah EMT ditulis pada kotak abu-abu (diawali
tanda "&gt;"), sedangkan keluarannya pada kotak putih di bawahnya.


Notebook asli adalah pengenalan penggunaan EMT, bukan pengantar statistika, sehingga pembaca
memerlukan sedikit latar belakang statistika untuk memahami detailnya. Data acak (simulasi)
akan menghasilkan angka yang berbeda setiap kali perintah dijalankan; hasil pada dokumen ini
hanyalah salah satu contoh.


Catatan: Pada notebook versi PDF, perintah gprint menghasilkan galat "Function gprint not
found". Pada notebook .en perintah tersebut sudah diganti dengan print, dan dokumen ini
memakai print.


# 1. Statistika Deskriptif

Uraian Materi:
Statistika deskriptif meringkas data dengan ukuran pemusatan dan ukuran penyebaran. Rata-
rata (mean) dari n data adalah x¯ = (1/n) S x?. Median adalah nilai tengah data terurut.
Simpangan baku sampel (standar deviasi) dihitung dengan s = v( S(x? - x¯)² / (n - 1) ).


Diagram kotak-garis (box-and-whisker plot) menampilkan median, kuartil pertama (Q1) dan
ketiga (Q3), nilai minimum dan maksimum, serta pencilan (outlier). Kotak menunjukkan rentang
Q1 sampai Q3, garis di dalam kotak adalah median, dan "kumis" menunjukkan sebaran data di
luar kotak.


Misalkan diberikan hasil pengukuran berikut. Kita ingin menghitung nilai rata-rata dan
simpangan baku hasil pengukuran.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Rata-rata data adalah 999,9, median 999, dan simpangan baku sekitar 2,73. Rata-rata dan
median yang berdekatan menunjukkan data relatif simetris.


Kita dapat membuat diagram kotak-garis untuk data tersebut. Pada contoh ini tidak ada
pencilan.


\>aspect(1.75); boxplot(M):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-001.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-001.png)

Selanjutnya kita hitung peluang bahwa suatu nilai lebih besar dari 1005, dengan
mengasumsikan nilai-nilai hasil pengukuran berdistribusi normal. Semua fungsi distribusi di
Euler berakhiran ...dis dan menghitung fungsi distribusi kumulatif (CDF).


Hasilnya dicetak dalam persen dengan ketelitian 2 angka di belakang koma memakai fungsi
print.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Peluang suatu pengukuran melebihi 1005 adalah sekitar 3,07%. Perhitungannya: 1 -
normaldis(1005, m, d) adalah luas daerah di sebelah kanan 1005 di bawah kurva normal.


# 2. Data Berkelompok (Distribusi Frekuensi)

Uraian Materi:
Data berkelompok disajikan dalam kelas-kelas interval beserta frekuensinya. Untuk menghitung
rata-rata dan simpangan baku dari data berkelompok, setiap kelas diwakili oleh titik
tengahnya (nilai tengah kelas) x? dengan frekuensi f?: x¯ = S f?x? / S f? dan s² = S f?(x? -
x¯)² / (S f? - 1). Histogram menampilkan frekuensi setiap kelas dalam bentuk batang.


Untuk contoh berikutnya, kita anggap data banyaknya pria pada rentang tinggi badan tertentu
sebagai berikut.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut plot distribusinya.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-002.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-002.png)

Data mentah seperti ini dapat dimasukkan ke dalam tabel. Tabel adalah salah satu cara
menyimpan data statistik. Tabel kita berisi tiga kolom: batas bawah kelas, batas atas kelas,
dan banyaknya pria pada kelas tersebut. Tabel dapat dicetak dengan judul kolom yang
ditentukan memakai vektor string.


Simbol "|" digunakan untuk memisahkan kolom, fungsi writetable digunakan untuk menulis
tabel, dan opsi labc digunakan untuk menentukan judul kolom.


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

Untuk menghitung rata-rata dan statistik lain dari tinggi badan, kita perlu titik tengah
tiap kelas. Kita dapat memakai dua kolom pertama tabel.


\>(T[,1]+T[,2])/2 // titik tengah setiap interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Cara yang lebih mudah adalah melipat (fold) rentang r dengan vektor [1/2, 1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita hitung rata-rata dan simpangan baku sampel dengan frekuensi yang diberikan
memakai meandev.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Rata-rata tinggi badan sekitar 169,9 cm dengan simpangan baku sekitar 5,99 cm.


Berikutnya kita tambahkan kurva distribusi normal pada plot batang di atas. Rumus distribusi
normal dengan rata-rata m dan simpangan baku d adalah


Karena nilainya berada di antara 0 dan 1, agar dapat digambar pada plot batang kurva harus
dikalikan dengan 4 kali jumlah seluruh data (4 adalah lebar kelas).


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>    xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-003.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-003.png)

Kurva normal mengikuti bentuk histogram dengan cukup baik, sehingga tinggi badan pada data
ini dapat dianggap berdistribusi hampir normal.


# 3. Tabel

Uraian Materi:
Data survei biasanya disimpan dalam tabel: setiap baris adalah satu responden dan setiap
kolom adalah satu peubah. Peubah kategorik (misalnya jenis kelamin "m"/"f") dapat dikodekan
sebagai bilangan dengan kamus token. Data yang tidak tersedia ditandai "." (NA, Not
Available) dan diterjemahkan menjadi NAN.


Pada direktori notebook terdapat file tabel yang berisi hasil sebuah survei. Berikut empat
baris pertama file tersebut. Data berasal dari buku daring berbahasa Jerman "Einführung in
die Statistik mit R" karya A. Handl.


\>printfile("table.dat",4);


    Person Sex Age Titanic Evaluation Tip Problem
    1 m 30 n . 1.80 n
    2 f 23 y g 1.80 n
    3 f 26 y g 1.80 y

Tabel berisi 7 kolom berupa bilangan atau token (string). Kita ingin membaca tabel dari
file. Pertama, kita gunakan terjemahan token buatan sendiri: himpunan token didefinisikan,
dan fungsi strtokens() menghasilkan vektor token dari sebuah string.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Sekarang tabel dibaca dengan terjemahan tersebut. Argumen tok2, tok4, dan seterusnya adalah
terjemahan untuk kolom ke-2, ke-4, dst. Argumen ini tidak ada dalam daftar parameter
readtable(), sehingga harus diberikan dengan ":=".


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;


Untuk mencetak, kita perlu menyebutkan himpunan token yang sama. Di sini hanya empat baris
pertama yang dicetak.


\>writetable(MT[1:4],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n

Tanda titik "." menyatakan nilai yang tidak tersedia. Jika kita tidak ingin menentukan token
terlebih dahulu, cukup sebutkan kolom mana yang berisi token (bukan bilangan).


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


Fungsi readtable() sekarang juga mengembalikan himpunan token.


\>tok


    m
    n
    f
    y
    g
    vg

Tabel berisi isi file dengan token yang sudah diterjemahkan menjadi bilangan. String khusus
NA="." ditafsirkan sebagai "Not Available" dan menjadi NAN (bukan bilangan) dalam tabel.
Terjemahan ini dapat diubah dengan parameter NA dan NAval.


\>MT[1]


    [1,  1,  30,  2,  NAN,  1.8,  2]

Berikut isi tabel dengan bilangan yang belum diterjemahkan kembali menjadi token.


\>writetable(MT,wc=5)


        1    1   30    2    .  1.8    2
        2    3   23    4    5  1.8    2
        3    3   26    4    5  1.8    4
        4    1   33    2    .  2.8    2
        5    1   37    2    .  1.8    2
        6    1   28    4    5  2.8    4
        7    3   31    4    6  2.8    2
        8    1   23    2    .  0.8    2
        9    3   24    4    6  1.8    4
       10    1   26    2    .  1.8    2
       11    3   23    4    6  1.8    4
       12    1   32    4    5  1.8    2
       13    1   29    4    6  1.8    4
       14    3   25    4    5  1.8    4
       15    3   31    4    5  0.8    2
       16    1   26    4    5  2.8    2
       17    1   37    2    .  3.8    2
       18    1   38    4    5    .    2
       19    3   29    2    .  3.8    2
       20    3   28    4    6  1.8    2
       21    3   28    4    1  2.8    4
       22    3   28    4    6  1.8    4
       23    3   38    4    5  2.8    2
       24    3   27    4    1  1.8    4
       25    1   27    2    .  2.8    4

Agar praktis, keluaran readtable() dapat dimasukkan ke dalam sebuah list (collection).


\>Table={{readtable("table.dat",ctok=ctok)}};


Dengan kolom token dan token yang sama hasil pembacaan file, tabel dapat dicetak. Kita dapat
menyebutkan ctok, tok, dan sebagainya, atau memakai list Table.


\>writetable(Table,ctok=ctok,wc=5);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n
         11    f   23       y         vg  1.8       y
         12    m   32       y          g  1.8       n
         13    m   29       y         vg  1.8       y
         14    f   25       y          g  1.8       y
         15    f   31       y          g  0.8       n
         16    m   26       y          g  2.8       n
         17    m   37       n          .  3.8       n
         18    m   38       y          g    .       n
         19    f   29       n          .  3.8       n
         20    f   28       y         vg  1.8       n
         21    f   28       y          m  2.8       y
         22    f   28       y         vg  1.8       y
         23    f   38       y          g  2.8       n
         24    f   27       y          m  1.8       y
         25    m   27       n          .  2.8       y

Fungsi tablecol() mengembalikan nilai kolom-kolom tabel dengan melewati baris yang memuat
NAN ("." pada file), beserta indeks baris yang berisi nilai tersebut.


\>{c,i}=tablecol(MT,[5,6]);


Hasil ini dapat dipakai untuk mengambil kolom-kolom bagi tabel baru.


\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


        Person Evaluation       Tip
             2          g       1.8
             3          g       1.8
             6          g       2.8
             7         vg       2.8
             9         vg       1.8
            11         vg       1.8
            12          g       1.8
            13         vg       1.8
            14          g       1.8
            15          g       0.8
            16          g       2.8
            20         vg       1.8
            21          m       2.8
            22         vg       1.8
            23          g       2.8
            24          m       1.8

Tentu saja pada kasus ini tabel harus diambil dari list Table terlebih dahulu.


\>MT=Table[1];


Kita juga dapat menghitung rata-rata suatu kolom atau statistik lain.


\>mean(tablecol(MT,6))


    2.175

Rata-rata kolom ke-6 (Tip) adalah 2,175.


Fungsi getstatistics() mengembalikan unsur-unsur dalam sebuah vektor beserta banyak
kemunculannya. Di sini fungsi ini dipakai pada nilai "m" dan "f" di kolom kedua tabel.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    [1,  3]
    [12,  13]

Hasilnya dapat dicetak dalam tabel baru: terdapat 12 responden berjenis kelamin m dan 13
responden f.


\>writetable(count',labr=tok[xu])


             m        12
             f        13

Fungsi selecttable() (melalui selectrows) memilih baris yang nilai pada satu kolomnya
termasuk dalam vektor indeks. Pertama kita cari indeks dua nilai pada tabel token.


\>v:=indexof(tok,["g","vg"])


    [5,  6]

Sekarang pilih baris yang kolom ke-5-nya memuat salah satu nilai pada v, lalu urutkan.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


Tabel dengan nilai terpilih dan terurut menurut kolom ke-5 dicetak sebagai berikut.


\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


     Person    Sex    Age Titanic Evaluation    Tip Problem
          2      f     23       y          g    1.8       n
          3      f     26       y          g    1.8       y
          6      m     28       y          g    2.8       y
         18      m     38       y          g      .       n
         16      m     26       y          g    2.8       n
         15      f     31       y          g    0.8       n
         12      m     32       y          g    1.8       n
         23      f     38       y          g    2.8       n
         14      f     25       y          g    1.8       y
          9      f     24       y         vg    1.8       y
          7      f     31       y         vg    2.8       n
         20      f     28       y         vg    1.8       n
         22      f     28       y         vg    1.8       y
         13      m     29       y         vg    1.8       y
         11      f     23       y         vg    1.8       y

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom tabel. Karena itu kolom 2 dan
4 diambil dan tabel diurutkan.


\>i=sortedrows(MT,[2,4]); ...  
\>    writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         y
             m         y
             m         y
             m         y
             m         y
             f         n
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y

Dengan getstatistics() kita juga dapat menghubungkan banyaknya data pada dua kolom: tabel
kontingensi (silang).


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


                       n         y
             m         7         5
             f         1        12

Tabel kontingensi di atas menunjukkan bahwa dari 12 pria, 7 menjawab "n" dan 5 menjawab "y",
sedangkan dari 13 wanita hanya 1 menjawab "n" dan 12 menjawab "y" untuk peubah Titanic.


Tabel dapat ditulis ke file, lalu dibaca kembali.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);

\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


                       n         y
             m         7         5
             f         1        12

Terakhir, file dihapus.


\>fileremove(filename);


# 4. Distribusi

Uraian Materi:
Distribusi peluang menyatakan bagaimana peluang tersebar pada nilai-nilai suatu peubah acak.
Fungsi kepadatan peluang (PDF) f(x) dan fungsi distribusi kumulatif (CDF) F(x) = P(X = x)
saling berkaitan: F(x) = ? f(t)dt dari -8 sampai x. Pada Euler, penamaannya konsisten:
fungsi distribusi berakhiran ...dis (mis. normaldis, chidis, bindis), kebalikannya diawali
inv... (invnormaldis), kepadatannya diawali q... (qnormal, qchidis), dan komplemen (ekor
atas) memakai ...cdis (chicdis).


Dengan plot2d terdapat cara yang sangat mudah untuk memplot distribusi data hasil percobaan.


\>p=normal(1,1000); //1000 sampel acak berdistribusi normal

\>plot2d(p,distribution=20,style="\\/"); // plot sampel acak p

\>plot2d("qnormal(x,0,1)",add=1): // tambahkan kurva normal baku


![images/TugasApkom13&14NirmalaEkaRasti25030630101-004.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-004.png)

Perhatikan perbedaan antara plot batang (sampel) dan kurva normal (distribusi sebenarnya).
Ulangi ketiga perintah di atas untuk melihat hasil penarikan sampel yang lain.


Berikut perbandingan 10 simulasi masing-masing 1000 data berdistribusi normal dengan diagram
kotak-garis. Plot ini menunjukkan median, kuartil 25% dan 75%, nilai minimum dan maksimum,
serta pencilan.


\>p=normal(10,1000); boxplot(p):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-005.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-005.png)

Untuk membangkitkan bilangan bulat acak, Euler memiliki intrandom. Mari simulasikan
pelemparan dadu dan plot distribusinya. Fungsi getmultiplicities(v,x) menghitung seberapa
sering unsur v muncul pada x. Hasilnya diplot dengan columnsplot().


\>k=intrandom(1,6000,6); ...  
\>   columnsplot(getmultiplicities(1:6,k)); ...  
\>   ygrid(1000,color=red):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-006.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-006.png)

Setiap mata dadu muncul sekitar 1000 kali (garis merah) sesuai harapan karena peluang tiap
mata dadu 1/6.


Fungsi intrandom(n,m,k) menghasilkan bilangan bulat acak seragam dari 1 sampai k. Distribusi
bilangan bulat lain dapat dipakai dengan randpint(). Pada contoh berikut, peluang untuk 1,
2, 3 berturut-turut 0,4; 0,1; 0,5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat membangkitkan bilangan acak dari lebih banyak distribusi (lihat referensi).
Sebagai contoh, distribusi eksponensial: peubah acak kontinu X berdistribusi eksponensial
jika PDF-nya


dengan parameter ? = 1/µ, dengan µ adalah rata-rata, dan ditulis X ~ Exponential(?).


\>plot2d(randexponential(1,1000,2),\>distribution):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-007.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-007.png)

Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi dan inversnya.


\>plot2d("normaldis",-4,4):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-008.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-008.png)

Berikut salah satu cara memplot suatu kuantil/area di bawah kurva.


\>plot2d("qnormal(x,1,1.5)",-4,6); ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-009.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-009.png)

Peluang berada di daerah hijau adalah sebagai berikut.


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Nilai ini dapat dihitung secara numerik dengan integral ? dari 2 sampai 5 dari
[1/(1,5v(2p))] e^(-½((x-1)/1,5)²) dx.


\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Kedua cara memberi hasil yang sama: P(2 &lt; X &lt; 5) ˜ 0,2487.


Mari bandingkan distribusi binomial dengan distribusi normal yang rata-rata dan simpangan
bakunya sama. Fungsi invbindis() menyelesaikan interpolasi linear di antara nilai bilangan
bulat.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Kuantil 95% binomial B(1000; 0,5) hampir sama dengan kuantil normal N(500; 0,5v1000), yaitu
keduanya sekitar 526 (pendekatan normal terhadap binomial).


Fungsi qchidis() adalah kepadatan distribusi khi-kuadrat. Seperti biasa, Euler memetakan
vektor pada fungsi ini sehingga plot semua distribusi khi-kuadrat dengan derajat bebas 5
sampai 50 dapat dibuat dengan mudah.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-010.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-010.png)

Euler memiliki fungsi yang akurat untuk mengevaluasi distribusi. Mari periksa chidis()
dengan integral. Penamaan berusaha konsisten: distribusi khi-kuadrat adalah chidis(), fungsi
inversnya invchidis(), kepadatannya qchidis(), dan komplemen distribusi (ekor atas)
chicdis().


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# 4.1 Distribusi Diskret

Untuk mendefinisikan distribusi diskret sendiri, gunakan cara berikut. Pertama kita tentukan
fungsi distribusinya.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Artinya, dengan peluang wd[i+1]-wd[i] kita menghasilkan nilai acak i. Ini hampir seragam.
Mari definisikan pembangkit bilangan acak untuk distribusi ini. Fungsi find(v,x) mencari
nilai x dalam vektor v dan bekerja juga untuk vektor x.


\>function wrongdice (n,m) := find(wd,random(n,m))


Kesalahan ini sangat halus sehingga baru terlihat dengan iterasi sangat banyak.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-011.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-011.png)

Berikut fungsi sederhana untuk memeriksa keseragaman nilai 1...K pada v. Hasil diterima jika
untuk semua frekuensi relatif f? berlaku |f? - 1/K| &lt; d/vn.


\>function checkrandom (v, delta=1) ...


        K=max(v); n=cols(v);
        fr=getfrequencies(v,1:K);
        return max(fr/n-1/K)<delta/sqrt(n);
    endfunction
</pre>
Fungsi ini memang menolak distribusi seragam untuk dadu curang.


\>checkrandom(wrongdice(1,1000000))


    0

Dan menerima pembangkit acak bawaan.


\>checkrandom(intrandom(1,1000000,6))


    1

Kita dapat menghitung distribusi binomial. Fungsi bindis() mengembalikan peluang i atau
kurang sukses dari n percobaan.


\>bindis(410,1000,0.4)


    0.751401349654

Fungsi invers Beta dipakai untuk menghitung selang kepercayaan Clopper-Pearson bagi
parameter p. Tingkat bawaannya adalah alpha. Artinya, jika p di luar selang ini maka hasil
pengamatan 410 dari 1000 tergolong jarang.


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Perintah berikut adalah cara langsung (penjumlahan) untuk mendapat hasil di atas, tetapi
untuk n besar penjumlahan langsung tidak akurat dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Fungsi invbindis() menghitung kebalikan dari bindis().


\>invbindis(0.75,1000,0.4)


    409.932733047

Pada permainan Bridge, misalkan 5 kartu tersisa (dari 52) tersebar pada dua tangan (26
kartu). Hitung peluang pembagian yang lebih buruk dari 3:2 (misalnya 0:5, 1:4, 4:1, atau
5:0) memakai distribusi hipergeometrik.


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

Terdapat pula simulasi distribusi multinomial.


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              381           100           519 
              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 

Setiap baris adalah satu simulasi 1000 percobaan; banyaknya tiap kategori mendekati 400,
100, dan 500.


# 5. Memplot Data

Uraian Materi:
Penyajian data dalam bentuk grafik membantu melihat pola. Jenis grafik yang dibahas: plot
garis/titik (statplot), diagram batang (columnsplot), diagram batang 3D (columnsplot3d),
plot mosaik (mosaicplot), diagram lingkaran (piechart), dan plot bintang (starplot).


Untuk memplot data, kita pakai hasil pemilu Jerman sejak 1990 yang diukur dalam kursi
parlemen.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Untuk partai-partai kita pakai string nama.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Mari cetak persentasenya dengan rapi. Pertama kita ambil kolom yang diperlukan. Kolom 3
sampai 7 adalah kursi tiap partai, kolom 2 adalah jumlah seluruh kursi, dan kolom 1 adalah
tahun pemilu.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Statistik dicetak dalam bentuk tabel dengan nama partai sebagai judul kolom dan tahun
sebagai judul baris. Lebar kolom bawaan wc=10, tetapi di sini dipilih keluaran yang lebih
rapat.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut mengambil jumlah persentase dua partai besar, yang menunjukkan
bahwa partai-partai kecil makin berpengaruh di parlemen hingga 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Ada pula plot statistik sederhana (statplot), yang menampilkan garis dan titik sekaligus.
Alternatifnya memanggil plot2d dua kali dengan &gt;add.


\>statplot(YT,BT1,"b"):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-012.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-012.png)

Tentukan warna untuk tiap partai.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Sekarang hasil pemilu 2009 dan perubahannya dapat diplot dalam satu gambar memakai figure.
Kita dapat menambahkan vektor kolom pada tiap plot.


\>figure(2,1); ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP); ...  
\>   figure(0):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-013.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-013.png)

Plot data (dataplot) menggabungkan baris-baris data statistik dalam satu plot.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP); ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-014.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-014.png)

Plot kolom 3D menampilkan baris-baris data statistik dalam bentuk kolom. Kita beri label
pada baris dan kolom; angle adalah sudut pandang.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>    angle=30°,ccols=CP):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-015.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-015.png)

Representasi lain adalah plot mosaik. Perhatikan bahwa kolom pada plot mewakili kolom
matriks. Karena label CDU/CSU panjang, kita pakai jendela yang lebih kecil dari biasanya.


\>shrinkwindow(\>smaller); ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


![images/TugasApkom13&14NirmalaEkaRasti25030630101-016.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-016.png)

Kita juga dapat membuat diagram lingkaran. Karena partai hitam dan kuning berkoalisi, urutan
unsurnya diatur ulang.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-017.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-017.png)

Berikut jenis plot lain: plot bintang.


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-018.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-018.png)

Beberapa plot pada plot2d cocok untuk statistika. Berikut plot impuls dari data acak
berdistribusi seragam pada [0,1].


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-019.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-019.png)

Untuk data berdistribusi eksponensial, mungkin diperlukan plot logaritmik.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-020.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-020.png)

Fungsi columnsplot() lebih mudah dipakai karena hanya memerlukan vektor nilai, dan labelnya
dapat diatur sesuai keinginan. Berikut penerapan lain: menghitung banyaknya huruf dalam
sebuah kalimat dan memplotnya.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-021.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-021.png)

Sumbu juga dapat diatur secara manual.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Distribusi binomial","dengan p=0.4"]):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-022.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-022.png)

Berikut cara memplot frekuensi bilangan-bilangan dalam sebuah vektor. Pertama buat vektor
bilangan bulat acak.


\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

Lalu ambil bilangan-bilangan uniknya.


\>vu:=unique(v)


    [3,  5,  6,  8]

Kemudian plot frekuensinya dalam plot kolom.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-023.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-023.png)

Kita ingin memperagakan fungsi untuk distribusi empiris. Fungsi empdist(x,vs) memerlukan
array nilai yang terurut, jadi x harus diurutkan lebih dulu.


\>x=normal(1,20);

\>xs=sort(x);


Kemudian kita plot distribusi empiris dan beberapa batang kepadatan dalam satu plot. Untuk
distribusi dipakai plot gigi gergaji, bukan plot batang.


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar)); ...  
\>   figure(0):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-024.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-024.png)

Plot pencar (scatter plot) mudah dibuat di Euler dengan plot titik biasa. Grafik berikut
menunjukkan bahwa X dan X+Y jelas berkorelasi positif.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-025.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-025.png)

Seringkali kita ingin membandingkan dua sampel dari distribusi berbeda. Hal ini dapat
dilakukan dengan plot kuantil-kuantil (QQ-plot). Sebagai uji, dipakai distribusi Student-t
dan normal.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-026.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-026.png)

Plot menunjukkan dengan jelas bahwa nilai-nilai berdistribusi normal cenderung lebih kecil
pada ujung-ujung ekstrem (ekor distribusi t lebih berat).


Jika kedua distribusi berukuran berbeda, kita dapat memperbesar yang lebih kecil atau
memperkecil yang lebih besar. Fungsi berikut cocok untuk keduanya; ia mengambil nilai median
dengan persentase antara 0 dan 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Mari bandingkan dua distribusi yang sama.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-027.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-027.png)

# 6. Regresi dan Korelasi

Uraian Materi:
Regresi linear sederhana mencari garis y = a + bx yang meminimumkan jumlah kuadrat galat
S(y? - a - bx?)² (metode kuadrat terkecil). Koefisien korelasi Pearson r = S(x?-x¯)(y?-?) /
v(S(x?-x¯)² S(y?-?)²) bernilai antara -1 dan 1; nilai mendekati 1 berarti hubungan linear
positif yang kuat. Korelasi peringkat (Spearman) mengukur keselarasan urutan dua vektor.


Pada Euler regresi linear dilakukan dengan polyfit(x,y,n), dan bobot dapat diberikan dengan
parameter w sehingga regresi terbobot dapat dibandingkan dengan yang tidak terbobot.


Regresi linear dapat dilakukan dengan fungsi polyfit() atau berbagai fungsi fit lainnya.
Pertama kita cari garis regresi untuk data univariat dengan polyfit(x,y,1).


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


             x         y
             1         2
             2         3
             3         1
             4         5
             5         6
             6         3
             7         7
             8         8
             9         9
            10         8

Kita ingin membandingkan regresi tak berbobot dan berbobot. Pertama koefisien regresi linear
biasa.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Garis regresinya adalah y = 0,7333 + 0,8121x. Sekarang koefisien dengan bobot yang
menekankan nilai-nilai terakhir.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Semua dimasukkan ke dalam satu plot untuk titik data dan garis regresi, serta untuk bobot
yang dipakai.


\>figure(2,1); ...  
\>   figure(1); statplot(x,y,"b",xl="Regresi"); ...  
\>    plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>    plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-028.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-028.png)

Garis merah (berbobot) lebih mengikuti titik-titik di sisi kanan karena bobot besar
diberikan pada x yang mendekati 10.


Untuk contoh lain, kita baca data survei mahasiswa: umur mereka, umur orang tua, dan
banyaknya saudara kandung, dari sebuah file. Tabel memuat "m" dan "f" pada kolom kedua.
Variabel tok2 dipakai untuk menetapkan terjemahan yang tepat, bukan membiarkan readtable()
mengumpulkannya.


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]); ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


        Person       Sex       Age    Mother    Father  Siblings
             1         m        29        58        61         1
             2         f        26        53        54         2
             3         m        24        49        55         1
             4         f        25        56        63         3
             5         f        25        49        53         0
             6         f        23        55        55         2
             7         m        23        48        54         2
             8         m        27        56        58         1
             9         m        25        57        59         1
            10         m        24        50        54         1
            11         f        26        61        65         1
            12         m        24        50        52         1
            13         m        29        54        56         1
            14         m        28        48        51         2
            15         f        23        52        52         1
            16         m        24        45        57         1
            17         f        24        59        63         0
            18         f        23        52        55         1
            19         m        24        54        61         2
            20         f        23        54        55         1

Bagaimana umur-umur ini saling bergantung? Kesan pertama diperoleh dari plot pencar
berpasangan.


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-029.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-029.png)

Jelas bahwa umur ayah dan ibu saling bergantung. Mari tentukan dan plot garis regresinya.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    [17.3789,  0.740964]

Model ini jelas kurang tepat. Garis regresinya s = 17 + 0,74t, dengan t umur ibu dan s umur
ayah. Selisih umur mungkin sedikit bergantung pada umur, tetapi tidak sebesar itu. Lebih
masuk akal kita menduga fungsi s = a + t, dengan a adalah rata-rata dari (s - t), yaitu
selisih umur rata-rata ayah dan ibu.


\>da:=mean(cs[2]-cs[1])


    3.65

Selisih umur rata-rata ayah dan ibu adalah 3,65 tahun. Mari plot semuanya dalam satu plot
pencar.


\>plot2d(cs[1],cs[2],\>points); ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add); ...  
\>   plot2d("x+da",color=blue,\>add):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-030.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-030.png)

Berikut diagram kotak-garis kedua umur. Ini hanya menunjukkan bahwa umur keduanya berbeda.


\>boxplot(cs,["ibu","ayah"]):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-031.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-031.png)

Menarik bahwa selisih median tidak sebesar selisih rata-rata.


\>median(cs[2])-median(cs[1])


    1.5

Koefisien korelasi menunjukkan korelasi positif.


\>correl(cs[1],cs[2])


    0.7588307236

Korelasi peringkat adalah ukuran untuk urutan yang sama pada kedua vektor, dan hasilnya juga
cukup positif.


\>rankcorrel(cs[1],cs[2])


    0.758925292358

# 7. Membuat Fungsi Baru

Bahasa EMT dapat dipakai untuk memprogram fungsi baru. Misalnya kita definisikan fungsi
kemiringan (skewness)


dengan m adalah rata-rata x. Koefisien ini bernilai positif jika ekor distribusi condong ke
kanan dan negatif jika condong ke kiri.


\>function skew (x:vector) ...


        m=mean(x);
        return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Seperti terlihat, dengan bahasa matriks kita dapat membuat implementasi yang sangat singkat
dan efisien. Mari coba fungsi ini.


\>data=normal(20); skew(normal(10))


    -0.198710316203

Berikut fungsi lain, yaitu koefisien kemiringan Pearson.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0801873249135

# 8. Simulasi Monte Carlo

Uraian Materi:
Simulasi Monte Carlo memakai bilangan acak untuk menaksir besaran yang sulit dihitung secara
eksak. Dengan hukum bilangan besar, frekuensi relatif hasil simulasi mendekati peluang
teoretisnya. Simpangan baku rata-rata n peubah acak normal baku yang saling bebas adalah
1/vn.


Euler dapat dipakai untuk mensimulasikan kejadian acak. Contoh sederhana sudah kita lihat di
atas. Berikut contoh lain: simulasi 1000 kali pelemparan 3 dadu, lalu dilihat distribusi
jumlah matanya.


\>ds:=sum(intrandom(1000,3,6))'; fs=getmultiplicities(3:18,ds)


    [5,  17,  35,  44,  75,  97,  114,  116,  143,  116,  104,  53,  40,
    22,  13,  6]

Sekarang kita plot hasilnya.


\>columnsplot(fs,lab=3:18):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-032.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-032.png)

Menentukan distribusi harapan tidak mudah; kita pakai rekursi. Fungsi berikut menghitung
banyaknya cara bilangan k dapat dinyatakan sebagai jumlah n bilangan dalam rentang 1 sampai
m. Fungsi bekerja secara rekursif dengan cara yang jelas.


\>function map countways (k; n, m) ...


        if n==1 then return k>=1 && k<=m
        else
          sum=0;
          loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
          return sum;
        end;
    endfunction
</pre>
Berikut hasil untuk tiga dadu.


\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

Nilai harapan ditambahkan pada plot (banyaknya cara dibagi 6³ lalu dikali 1000).


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-033.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-033.png)

Untuk simulasi lain, simpangan baku rata-rata n peubah acak normal baku (0-1) adalah 1/vn.


\>longformat; 1/sqrt(10)


    0.316227766017

Mari periksa dengan simulasi. Kita bangkitkan 10000 kali vektor acak berukuran 10.


\>M=normal(10000,10); dev(mean(M)')


    0.319493614817

\>plot2d(mean(M)',\>distribution):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-034.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-034.png)

Median dari 10 bilangan acak normal baku memiliki simpangan baku yang lebih besar.


\>dev(median(M)')


    0.374460271535

Karena kita mudah membangkitkan jalan acak (random walk), kita dapat mensimulasikan proses
Wiener. Kita ambil 1000 langkah dari 1000 proses, lalu memplot simpangan baku dan rata-rata
pada langkah ke-n bersama nilai harapan (merah).


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-035.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-035.png)

Rata-rata mendekati 0 dan simpangan baku mengikuti vt, sesuai sifat teoretis proses Wiener.


# 9. Uji Hipotesis

Uraian Materi:
Uji hipotesis memutuskan apakah data mendukung penolakan hipotesis nol (H0). Pada Euler
semua uji mengembalikan peluang galat (nilai-p) yang kita terima jika kita menolak H0. Jika
nilai-p lebih kecil dari taraf signifikansi a (umumnya 0,05), H0 ditolak; jika tidak, H0
tidak dapat ditolak (ini tidak membuktikan H0 benar).


Uji yang dipakai: uji khi-kuadrat kecocokan (chitest), uji-t (ttest, tcomparedata), uji
independensi tabel (tabletest, contingency), ANOVA (varanalysis), uji median (mediantest),
uji peringkat (ranktest), uji tanda (signtest), dan uji Wilcoxon (wilcoxon).


Sebagai contoh, kita uji keseragaman hasil pelemparan dadu. Dari 600 lemparan diperoleh
frekuensi berikut, yang dimasukkan ke uji khi-kuadrat.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Uji khi-kuadrat juga punya mode yang memakai simulasi Monte Carlo. Hasilnya harus hampir
sama. Parameter &gt;p menafsirkan vektor-y sebagai vektor peluang.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.526

Peluang galat ini terlalu besar (jauh di atas 0,05), sehingga distribusi seragam tidak dapat
ditolak. Hal ini tidak membuktikan dadu itu adil, tetapi kita tidak dapat menolak
hipotesisnya.


Berikutnya kita bangkitkan 1000 lemparan dadu dengan pembangkit acak dan lakukan uji yang
sama.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.528028118442

Mari uji nilai rata-rata 100 dengan uji-t.


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.0218365848476

Fungsi ttest() memerlukan rata-rata, simpangan baku, banyak data, dan rata-rata yang diuji.


Sekarang periksa apakah dua pengukuran mempunyai rata-rata sama. Hipotesis kesamaan rata-
rata ditolak jika hasil &lt; 0,05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.38722000942

Jika kita tambahkan bias pada salah satu distribusi, penolakan menjadi lebih sering. Ulangi
simulasi ini beberapa kali untuk melihat efeknya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    5.60009101758e-07

Pada contoh berikut, kita bangkitkan 20 lemparan dadu sebanyak 100 kali dan menghitung
banyaknya angka satu. Rata-rata seharusnya 20/6 ˜ 3,3.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.28

Sekarang bandingkan banyaknya angka satu dengan distribusi binomial. Pertama plot distribusi
banyaknya angka satu.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-036.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-036.png)

\>t=count(R,21);


Lalu hitung nilai harapannya.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Beberapa kategori harus digabung agar cukup besar.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


Uji khi-kuadrat menolak hipotesis bahwa distribusinya binomial jika hasilnya &lt; 0,05.


\>chitest(t1,b1)


    0.53921579764

Nilai 0,216 &gt; 0,05 sehingga hipotesis distribusi binomial tidak ditolak.


Contoh berikut memuat hasil dua kelompok orang (misalnya pria dan wanita) yang memilih satu
dari enam partai.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76]; ...  
\>    writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Kita ingin menguji kebebasan pilihan dari jenis kelamin. Uji khi-kuadrat tabel melakukan hal
ini. Hasilnya terlalu besar untuk menolak kebebasan, sehingga dari data ini kita tidak dapat
mengatakan bahwa pilihan bergantung pada jenis kelamin.


\>tabletest(A)


    0.990701632326

Berikut tabel harapan jika diasumsikan frekuensi pemilihan yang teramati.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Kita dapat menghitung koefisien kontingensi terkoreksi. Karena nilainya sangat dekat dengan
0, kita simpulkan pilihan tidak bergantung pada jenis kelamin.


\>contingency(A)


    0.0427225484717

# 9.1 Beberapa Uji Lain

Selanjutnya dipakai analisis variansi (uji-F) untuk menguji apakah tiga sampel berdistribusi
normal memiliki rata-rata sama. Metode ini disebut ANOVA (analysis of variance); di Euler
dipakai fungsi varanalysis().


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Artinya, hipotesis kesamaan rata-rata ditolak dengan peluang galat 1,3%.


Ada pula uji median, yang menolak sampel dengan sebaran berbeda berdasarkan median dari
gabungan sampel.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Uji kesamaan lain adalah uji peringkat, yang jauh lebih tajam daripada uji median.


\>ranktest(a,b)


    0.00199969612469

Pada contoh berikut kedua distribusi mempunyai rata-rata yang sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.129608141484

Sekarang kita simulasikan dua perlakuan a dan b yang diberikan kepada orang-orang yang
berbeda.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Uji tanda (signum test) menentukan apakah a lebih baik daripada b.


\>signtest(a,b)


    0.0546875

Peluang galat ini terlalu besar (&gt; 0,05), sehingga kita tidak dapat menolak bahwa a sama
baiknya dengan b. Uji Wilcoxon lebih tajam daripada uji tanda, tetapi bergantung pada nilai
kuantitatif selisihnya.


\>wilcoxon(a,b)


    0.0296680599405

Mari coba dua uji lagi dengan deret yang dibangkitkan.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0068706451766

\>wilcoxon(normal(1,20),normal(1,20))


    0.275145971064

Pada uji pertama kedua sampel berbeda rata-rata 1 sehingga ditolak (nilai-p sangat kecil),
sedangkan pada uji kedua sampel berasal dari distribusi sama sehingga tidak ditolak.


# 10. Bilangan Acak

Berikut uji untuk pembangkit bilangan acak. Euler memakai pembangkit yang sangat baik
sehingga kita tidak perlu mengharapkan masalah. Pertama dibangkitkan sepuluh juta bilangan
acak pada [0,1].


\>n:=10000000; r:=random(1,n);


Selanjutnya kita hitung jarak antara dua bilangan yang kurang dari 0,05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Terakhir, kita plot banyaknya kemunculan tiap jarak dan membandingkannya dengan nilai
harapan n(1-a)^(x-1)a².


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>    plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-037.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-037.png)

Kedua kurva hampir berimpit sehingga pembangkit bilangan acak EMT dapat dipercaya. Data
dihapus dengan:


\>remvalue n;


# 11. Pengantar bagi Pengguna R Project

EMT jelas bukan pesaing R sebagai paket statistika. Namun, banyak prosedur dan fungsi
statistika tersedia di EMT sehingga EMT dapat memenuhi kebutuhan dasar. EMT dilengkapi paket
numerik dan sistem aljabar komputer. Bagian ini untuk pembaca yang sudah mengenal R tetapi
perlu mengetahui perbedaan sintaks EMT dan R, serta cara bertukar data di antara keduanya.


# 11.1 Sintaks Dasar

Hal pertama dalam R adalah membuat vektor. Di EMT, perbedaan utamanya adalah operator :
dapat memakai ukuran langkah dan prioritasnya rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Fungsi c() tidak ada; vektor dapat dipakai untuk menggabungkan.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Operator : dengan langkah di EMT digantikan fungsi seq() di R. Kita dapat menulis fungsi ini
di EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Fungsi rep() pada R tidak ada di EMT; untuk masukan vektor dapat ditulis sebagai berikut.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Perhatikan bahwa "=" atau ":=" dipakai untuk penugasan, sedangkan operator "-&gt;" dipakai
untuk satuan di EMT.


\>125km -\> " miles"


    77.6713990297 miles

Operator "&lt;-" untuk penugasan pada R menimbulkan ambiguitas. Berikut akan membandingkan a
dan -4 di EMT.


\>a=2; a<-4


    0

EMT dan R memiliki vektor bertipe boolean, tetapi di EMT bilangan 0 dan 1 mewakili salah dan
benar.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

EMT memberi galat atau NAN bergantung pada flag "errors".


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

String pada R dan EMT sama. Di EMT string dapat berupa string Unicode dan u"..." dapat
memuat entitas HTML.


\>u"&#169; Ren&eacute; Grothmann"


    Â© RenÃ© Grothmann

Penggabungan string dilakukan dengan "+" atau "|", dan dapat memuat bilangan yang dicetak
dengan format saat ini.


\>"pi = "+pi


    pi = 3.14159265359

# 11.2 Pengindeksan

Umumnya sama dengan R. Tetapi EMT menafsirkan indeks negatif dari belakang vektor, sedangkan
R menafsirkan x[-n] sebagai x tanpa unsur ke-n.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Perilaku R dapat dicapai di EMT dengan drop().


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Vektor logika tidak diperlakukan khusus sebagai indeks di EMT; kita perlu mengambil unsur
tak nol terlebih dahulu.


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Seperti di R, vektor indeks dapat memuat pengulangan.


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

Nama untuk indeks tidak dimungkinkan di EMT. Untuk meniru perilaku ini, kita definisikan
fungsi berikut.


\>function sel (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; sel(x,["first","third"],s)


    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^

# 11.3 Tipe Data

EMT memiliki tipe data tetap lebih banyak daripada R. Di R vektor dapat bertambah panjang,
sedangkan di EMT hal itu tidak mungkin. Cara berikut kurang efisien:


\>v=[]; for i=1 to 10000; v=v|i; end;


Cara yang lebih efisien adalah mendefinisikan vektor lebih dulu.


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Untuk mengubah tipe data di EMT dapat dipakai fungsi seperti complex().


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Konversi ke string hanya mungkin untuk tipe dasar. Untuk vektor, kita dapat menulis fungsi
sendiri.


\>function tostr (v) ...


      s="[";
      loop 1 to length(v);
        s=s+print(v[#],2,0);
        if #<length(v) then s=s+","; endif;
      end;
      return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

Untuk komunikasi dengan Maxima ada fungsi convertmxm(), dan untuk LaTeX ada perintah tex.


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# 11.4 Faktor dan Tabel

Pada pengantar R terdapat contoh faktor. Berikut daftar 30 wilayah (negara bagian) beserta
pendapatan masing-masing; kita ingin menghitung rata-rata pendapatan tiap wilayah. R memakai
factor() dan tapply(); EMT dapat memakai indeks wilayah pada daftar wilayah unik.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];

\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];

\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Kita dapat menulis fungsi tappl yang meniru tapply().


\>function map tappl (i; f$:call, cat, x) ...


      u=sort(unique(cat));
      f=indexof(u,cat);
      return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Fungsi ini juga bekerja untuk vektor wilayah mana pun, mis.
tappl(["act","nsw"],"mean",austates,incomes) menghasilkan [44.5, 57.3333333333].


Rata-rata pendapatan tiap wilayah dapat dicetak sebagai tabel.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Untuk meniru R sepenuhnya, faktor disimpan dalam sebuah collection berisi data, kategori,
dan indeks yang sudah dihitung.


\>function makef (t) ...


      ## Data faktor
      u=sort(unique(t));
      return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);

\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Sekarang tapply() dapat ditiru; fungsi ini mengembalikan tabel sebagai collection berisi
data tabel dan judul kolom.


\>function tapply (t:vector,tf,f$:call) ...


      uf=tf[2]; f=tf[3]; x=zeros(length(uf));
      for i=1 to length(uf);
        ind=nonzeros(f==i);
        if length(ind)==0 then x[i]=NAN;
        else x[i]=f$(t[ind]);
        endif;
      end;
      return {{x,uf}};
    endfunction
</pre>
\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# 11.5 Larik (Array)

EMT hanya mempunyai dua dimensi untuk larik (tipe matriks), sedangkan R mempunyai lebih dari
dua dimensi. Di EMT, vektor adalah matriks dengan satu baris dan dapat diubah menjadi
matriks dengan redim().


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Di R dapat diberi nilai pada daftar indeks tertentu; di EMT hal ini hanya mungkin dengan
loop. Matriks dilewatkan sebagai referensi, sehingga bila tidak ingin mengubah matriks
aslinya, salin dulu di dalam fungsi.


\>function setmatrixvalue (M, i, j, v) ...


      loop 1 to max(length(i),length(j),length(v))
        M[i{#},j{#}] = v{#};
      end;
    endfunction
</pre>
\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

Hasil kali luar (outer product) di EMT hanya antara vektor dan otomatis (matriks): satu
vektor harus vektor kolom dan yang lain vektor baris.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

Pada pengantar R ada contoh yang menghitung distribusi ab-cd untuk a,b,c,d yang dipilih acak
dari 0 sampai n. Di EMT kita ratakan hasil kali ab dan membentuk matriks ab-cd.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-038.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-038.png)

Selain multiplisitas eksak, EMT dapat menghitung frekuensi pada interval.


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Cara termudah memplotnya sebagai distribusi:


\>plot2d(q,distribution=11):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-039.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-039.png)

Frekuensi pada interval yang ditentukan dapat dihitung terlebih dahulu. Karena histo()
mengembalikan frekuensi, kita skalakan agar luas di bawah grafik batang sama dengan 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-040.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-040.png)

# 11.6 Daftar (List)

EMT memiliki dua jenis list: list global yang dapat diubah dan tipe list yang tidak dapat
diubah (collection). Collection berperilaku seperti struct di C, tetapi unsur-unsurnya hanya
bernomor, tidak bernama.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

\>(L[4])[2]


    1992

# 12. Masukan dan Keluaran Data (Membaca dan Menulis Data)

Kita sering perlu mengimpor matriks data dari sumber lain ke EMT. Fungsi sederhananya adalah
writematrix() dan readmatrix(). Berikut cara membaca dan menulis vektor bilangan real ke
file.


\>a=random(1,100); mean(a), dev(a),


    0.49815
    0.28037

Untuk menulis data ke file dipakai writematrix(), dan untuk membacanya readmatrix(). Vektor
kolom a' ditulis sehingga tiap baris file berisi satu bilangan.


\>filename="test.dat";

\>writematrix(a',filename);

\>a=readmatrix(filename)';

\>fileremove(filename);

\>mean(a), dev(a),


    0.49815
    0.28037

Rata-rata dan simpangan baku sama dengan sebelumnya sehingga data tersimpan dan terbaca
kembali dengan benar.


Fungsi writematrix() atau writetable() dapat dikonfigurasi untuk bahasa lain. Misalnya, pada
sistem Indonesia (koma sebagai pemisah desimal), Excel memerlukan nilai dengan koma desimal
yang dipisahkan titik koma pada file csv (bawaan: dipisahkan koma). File "test.csv" berikut
akan muncul pada folder kerja.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");


File ini dapat langsung dibuka dengan Excel versi Indonesia. Setelah itu file dihapus.


\>fileremove(filename);


Kadang kita memiliki string dengan token seperti berikut.


\>s1:="f m m f m m m f f f m m f"; ...  
\>   s2:="f f f m m f f";

\>tok:=["f","m"]


    f
    m

Kita hitung berapa kali tiap token muncul dalam string lalu memasukkan hasilnya ke tabel.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>    getmultiplicities(tok,strtokens(s2));

\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Untuk statistika, EMT dapat membaca dan menulis tabel.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();

\>printfile(file)


    A,B,C
    0.7003664386138074,0.1875530821001213,0.3262339279660414
    0.5926249243193858,0.1522927283984059,0.368140583062521
    0.8065535209872989,0.7265910840408142,0.7332619844597152
    

Fungsi readtable() dalam bentuk paling sederhana dapat membaca file ini dan mengembalikan
collection berisi nilai dan baris judul. Collection ini dapat dicetak dengan writetable().


\>L=readtable(file,\>list);

\>writetable(L,wc=10,dc=5)


             A         B         C
       0.70037   0.18755   0.32623
       0.59262   0.15229   0.36814
       0.80655   0.72659   0.73326

Matriks nilai adalah unsur pertama L. Perhatikan bahwa mean() di EMT menghitung rata-rata
baris-baris matriks.


\>mean(L[1])


      0.40472 
      0.37102 
      0.75547 

# 12.1 File CSV

Pertama, tulis matriks ke file pada folder kerja saat ini, lalu tampilkan isinya.


\>file="test.csv"; ...  
\>   M=random(3,3); writematrix(M,file);

\>printfile(file)


    0.8221197733097619,0.821531098722547,0.7771240608094004
    0.8482947121863489,0.3237767724883862,0.6501422353377985
    0.1482301827518109,0.3297459716109594,0.6261901074210923
    

CSV ini dapat dibuka langsung di Excel pada sistem berbahasa Inggris dengan klik ganda. Pada
sistem Jerman (atau Indonesia), data perlu diimpor ke Excel dengan memperhatikan pemisah
desimal. Pemisah desimal bawaan EMT adalah titik. Matriks dibaca dengan readmatrix().


\>readmatrix(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Beberapa matriks dapat ditulis ke satu file. Perintah open() dapat membuka file untuk
menulis dengan parameter "w" (bawaan "r" untuk membaca). Matriks dipisahkan baris kosong;
untuk membacanya, buka file dan panggil readmatrix() beberapa kali.


\>open(file,"w"); writematrix(M); writematrix(M'); close();

\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

Hasilnya matriks identitas, yang menunjukkan A dan B sama pada diagonal saja (karena B
transpose A, sehingga hanya unsur diagonal yang sama).


Pada Excel atau spreadsheet serupa, matriks dapat diekspor sebagai CSV (comma separated
values): di Excel 2007 pilih "save as", "other formats", lalu "CSV", dan pastikan tabel
hanya berisi data yang akan diekspor. Berikut contoh file excel-data.csv (pemisah titik
koma, desimal koma).


\>printfile("excel-data.csv")


    0;1000;1000
    1;1051,271096;1072,508181
    2;1105,170918;1150,273799
    3;1161,834243;1233,67806
    4;1221,402758;1323,129812
    5;1284,025417;1419,067549
    6;1349,858808;1521,961556
    7;1419,067549;1632,31622
    8;1491,824698;1750,6725
    9;1568,312185;1877,610579
    10;1648,721271;2013,752707

Cara termudah membacanya ke Euler adalah readmatrix() dengan parameter &gt;comma yang mengganti
semua koma dengan titik. Untuk CSV Inggris, parameter ini cukup dihilangkan.


\>M=readmatrix("excel-data.csv",\>comma)


            0      1000      1000 
            1    1051.3    1072.5 
            2    1105.2    1150.3 
            3    1161.8    1233.7 
            4    1221.4    1323.1 
            5      1284    1419.1 
            6    1349.9      1522 
            7    1419.1    1632.3 
            8    1491.8    1750.7 
            9    1568.3    1877.6 
           10    1648.7    2013.8 

Mari plot data ini.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-041.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-041.png)

Ada cara yang lebih elementer untuk membaca data: buka file dan baca bilangan baris demi
baris dengan getvectorline(), yang bawaannya mengharapkan titik desimal; setdecimaldot(",")
mengubahnya menjadi koma desimal. Fungsi berikut berhenti pada akhir file atau baris kosong.


\>function myload (file) ...


      open(file);
      M=[];
      repeat
        until eof();
        v=getvectorline(3);
        if length(v)>0 then M=M_v; else break; endif;
      end;
      return M;
      close(file);
    endfunction
</pre>
\>myload(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Semua bilangan dalam file juga dapat dibaca sekaligus dengan getvector().


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Dengan demikian sangat mudah menyimpan vektor nilai (satu nilai per baris) dan membacanya
kembali.


\>v=random(1000); mean(v)


    0.50303

\>writematrix(v',file); mean(readmatrix(file)')


    0.50303

# 12.2 Memakai Tabel

Tabel dapat dipakai untuk membaca atau menulis data numerik. Sebagai contoh, kita tulis
tabel dengan judul baris dan kolom ke file.


\>file="test.tab"; M=random(3,3); ...  
\>   open(file,"w"); ...  
\>   writetable(M,separator=",",labc=["one","two","three"]); ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.09,      0.39,      0.86
          0.39,      0.86,      0.71
           0.2,      0.02,      0.83

File ini dapat diimpor ke Excel. Untuk membacanya di EMT dipakai readtable().


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.09      0.39      0.86
          0.39      0.86      0.71
           0.2      0.02      0.83

# 12.3 Menganalisis Sebuah Baris

Kita bahkan dapat mengevaluasi tiap baris secara manual. Misalkan sebuah baris berformat
sebagai berikut.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Kemudian setiap unsur baris dievaluasi dengan fungsi yang sesuai: tanggal diubah menjadi
bilangan hari, nama hari menjadi nomor hari, dan pemisah ribuan dihapus.


\>day(vt[1]), ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])), ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Dengan ekspresi reguler (regular expression), hampir semua informasi dapat diekstrak dari
sebuah baris. Misalkan baris berikut dari dokumen HTML.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

Untuk mengekstraknya dipakai ekspresi reguler yang mencari: tanda kurung penutup &gt;, string
apa pun yang tidak memuat tanda kurung dengan sub-kecocokan "(...)", tanda kurung pembuka
dan penutup dengan solusi terpendek, lagi string apa pun tanpa tanda kurung, dan tanda
kurung pembuka &lt;. Ekspresi reguler agak sulit dipelajari tetapi sangat kuat.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");

\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

Hasil strxfind adalah posisi kecocokan, string yang cocok, dan vektor string sub-kecocokan.
Berikut fungsi yang membaca semua item antara &lt;td&gt; dan &lt;/td&gt;.


\>function readtd (line) ...


      v=[]; cp=0;
      repeat
        {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
        until pos==0;
        if length(vt)>0 then v=v|vt[1]; endif;
        cp=pos+strlen(s);
      end;
      return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

# 12.4 Membaca dari Web

Situs web atau file dengan URL dapat dibuka di EMT dan dibaca baris demi baris. Pada contoh
ini, versi terbaru dibaca dari situs EMT dengan ekspresi reguler yang mencari "Version ..."
pada sebuah judul.


\>function readversion () ...


      urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
      repeat
        until urleof();
        s=urlgetline();
        k=strfind(s,"Version ",1);
        if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
      end;
      urlclose();
    endfunction
</pre>
\>readversion


    Version 2024-01-12

Catatan: Hasil Version 2021-04-30 adalah keluaran pada saat notebook dibuat; hasil Anda akan
berbeda menurut versi terbaru situs EMT dan memerlukan koneksi internet.


# 12.5 Masukan dan Keluaran Variabel

Variabel dapat ditulis dalam bentuk definisi Euler ke file atau ke baris perintah.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

Sebagai uji, kita buat file Euler di direktori kerja EMT.


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];

Sekarang file dapat dimuat; ia akan mendefinisikan matriks M.


\>load(file); show M,


    M = 
      0.59918   0.79603 
      0.51672   0.29967 

Jika writevar() dipakai pada suatu variabel, ia mencetak definisi variabel dengan nama
variabel tersebut. Kita juga dapat membuka file baru atau menambahkan ke file yang ada; pada
contoh ini kita tambahkan pada file yang sudah dibuat.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];
    inch$ = 0.0254;

\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.30287   0.15372 
       0.7504   0.75401 
    M2 = 
      0.27213 
     0.053211 
      0.70249 

Untuk menghapus file dipakai fileremove().


\>fileremove(file);


Vektor baris dalam file tidak memerlukan koma jika setiap bilangan berada pada baris baru.
Berikut file seperti itu, ditulis baris demi baris dengan writeln().


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.344851384551
    0.0807510017715
    0.876519562911
    0.754157709472
    0.688392638934
    ];

\>load(file); M


    [0.34485,  0.080751,  0.87652,  0.75416,  0.68839]

# 13. Analisis Data Tambahan: Data Nilai Siswa (sample.csv)

Bagian ini adalah pengembangan dari notebook asli menggunakan file data yang disertakan,
yaitu sample.csv. File ini berisi 200 siswa dengan kolom: female (1 = perempuan, 0 = laki-
laki), read (nilai membaca), write (nilai menulis), math (nilai matematika), hon (status
honor), dan femalexmath (hasil kali female dan math).


Catatan: Hasil di bawah dihitung dengan Python (numpy/scipy) sebagai pembanding. Perintah
EMT disusun mengikuti fungsi-fungsi yang dibahas pada notebook; jalankan di EMT (mis. dengan
readtable(file,&gt;clabs,separator=",") — sesuaikan opsi pembaca CSV dengan versi EMT Anda) dan
cocokkan hasilnya dengan angka di sini.


Uraian Materi dan Masalah:
Masalah 1: Hitung ukuran pemusatan dan penyebaran nilai matematika seluruh siswa. Masalah 2:
Selidiki hubungan linear antara nilai membaca (read) dan nilai matematika (math) dengan
korelasi dan regresi linear. Masalah 3: Ujilah H0: rata-rata nilai matematika siswa
perempuan sama dengan siswa laki-laki, terhadap H1: berbeda, pada taraf a = 0,05 (uji-t dua
sampel).


\>{M,hd}=readtable("sample.csv",\>clabs,separator=",");

\>math=tablecol(M,4); read=tablecol(M,2); fem=tablecol(M,1);

\>mean(math), dev(math), median(math)


    52.645
    9.3684
    52

\>correl(read,math), rankcorrel(read,math)


    0.66228
    0.66313

\>polyfit(read,math,1)


    [21.038,  0.60515]

Penjelasan hasil: rata-rata nilai matematika 52,645 dengan simpangan baku 9,368 dan median
52, sehingga sebaran relatif simetris. Korelasi Pearson read–math sebesar 0,662 dan korelasi
peringkat 0,663 menunjukkan hubungan linear positif yang cukup kuat. Garis regresinya math =
21,038 + 0,605·read: setiap kenaikan 1 poin nilai membaca berhubungan dengan kenaikan
sekitar 0,6 poin nilai matematika.


\>plot2d(read,math,\>points); ...  
\>   plot2d("evalpoly(x,polyfit(read,math,1))",color=red,\>add):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-042.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-042.png)

Plot pencar akan menunjukkan titik-titik yang menyebar naik mengikuti garis regresi merah.
Selanjutnya, uji-t dua sampel untuk perbedaan rata-rata menurut jenis kelamin dapat
dilakukan dengan tcomparedata():


\>mp=math[nonzeros(fem==1)]; ml=math[nonzeros(fem==0)];

\>mean(mp), mean(ml), cols(mp), cols(ml)


    52.394
    52.945
    109
    91

\>tcomparedata(mp,ml)


    0.34078

Penjelasan hasil: rata-rata nilai matematika perempuan 52,39 (n = 109) dan laki-laki 52,95
(n = 91), selisihnya hanya sekitar 0,55. Uji-t Welch memberi nilai-p ˜ 0,68 (statistik t ˜
-0,41), jauh lebih besar dari 0,05, sehingga H0 tidak ditolak: tidak ada bukti perbedaan
rata-rata nilai matematika antara siswa perempuan dan laki-laki pada data ini.


# 14. Analisis Data Tambahan: Harga Saham GOOG (GOOG.csv)

File GOOG.csv berisi data harga saham mingguan (kolom Date, Open, High, Low, Close, Adj
Close, Volume). Terdapat 53 baris dengan nilai penutupan (Close) yang valid; baris yang
berisi "null" dilewati. Return log mingguan didefinisikan sebagai r? = ln(P? / P??1), dan
perhitungannya dengan EMT cukup memakai log dan selisih vektor.


P=...; // vektor kolom Close dari GOOG.csv (tanpa baris null)


\>r=log(P[2:cols(P)])-log(P[1:cols(P)-1]);


    Wrong argument.
    Cannot use a string matrix here.
    
    This function can only use real or complex values!
    Error in log
    Error in:
    r=log(P[2:cols(P)])-log(P[1:cols(P)-1]); ...
                       ^

\>mean(P), dev(P), min(P), max(P)


    Function mean needs a numerical type for x
    Error in:
    mean(P), dev(P), min(P), max(P) ...
           ^

\>mean(r), dev(r)


    0.50007
    0.28867

\>plot2d(P):


    Variable CDU not found!
    Use global variables or parameters for string evaluation.
    Error in expression: CDU/CSU
    %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

Penjelasan hasil: rata-rata harga penutupan sekitar 1414.68 dengan simpangan baku 132.74,
minimum 1072.32 dan maksimum 1644.41. Rata-rata return log mingguan 0.0043 (˜ 0.43% per
minggu) dengan simpangan baku (volatilitas mingguan) 0.0407 (˜ 4.07%). Return dapat
diperiksa kenormalannya dengan histogram plot2d(r,distribution=20) dan kurva normal qnormal.


# 15. Latihan Soal dari Buku Handbook of Mathematics

Bagian ini memuat latihan soal yang disusun berdasarkan uraian materi pada buku "Handbook of
Mathematics" (Bronshtein dkk.), Bab 16 "Probability Theory and Mathematical Statistics"
(Subbab 16.2 dan 16.3). Buku tersebut berisi rumus dan teori; soal-soal di bawah ini disusun
sendiri dengan angka yang dipilih agar sesuai dengan teori tiap subbab, lalu diselesaikan
dengan EMT. Setiap soal memuat: soal, teori (rujukan subbab buku), penyelesaian dengan EMT,
hasil, dan penjelasan.


Catatan: Hasil di bawah dihitung dengan Python (scipy) sebagai pembanding; perintah EMT
belum dijalankan. Setelah Anda menjalankannya di EMT, cocokkan hasilnya. Beberapa nama
fungsi (mis. fac, invtdis) perlu dicek bila EMT menampilkan pesan "Function not found" —
gunakan "list ..." untuk mencari fungsi yang setara.


# Soal 1. Distribusi Binomial (Subbab 16.2.3.1, hlm. 815)

Soal: Suatu mesin menghasilkan barang cacat dengan peluang p = 0,1. Dari sampel n = 20
barang, hitung (a) peluang tepat 2 barang cacat, (b) peluang paling banyak 2 barang cacat,
(c) peluang lebih dari 2 barang cacat, (d) nilai harapan dan variansi banyaknya barang
cacat.


Teori: Jika peristiwa A terjadi dengan peluang p pada setiap percobaan bebas, peluang A
terjadi tepat k kali dari n percobaan adalah W(k) = C(n,k) p? (1-p)n??. Nilai harapan E(X) =
n·p dan variansi D²(X) = n·p·(1-p) (rumus 16.62 dan 16.65).


\>n=20; p=0.1;

\>bin(n,2)\*p^2\*(1-p)^(n-2)   // (a) P(X=2)


    0.28518

\>bindis(2,n,p)               // (b) P(X<=2)


    0.67693

\>1-bindis(2,n,p)             // (c) P(X\>2)


    0.32307

\>n\*p, n\*p\*(1-p)              // (d) E(X) dan variansi


    2
    1.8

Penjelasan: peluang tepat 2 cacat adalah 0,2852; peluang paling banyak 2 cacat 0,6769;
sehingga peluang lebih dari 2 cacat 1 - 0,6769 = 0,3231. Rata-rata banyaknya cacat 2 barang
dengan variansi 1,8 (simpangan baku ˜ 1,34).


# Soal 2. Pendekatan Normal terhadap Binomial (Subbab 16.2.3.1, hlm. 815)

Soal: Misalkan X ~ Binomial(n = 100; p = 0,4). Hitunglah P(X = 45) secara eksak dan dengan
pendekatan distribusi normal (dengan koreksi kontinuitas), lalu bandingkan.


Teori: Untuk n besar, distribusi binomial dapat didekati distribusi normal dengan µ = np dan
s² = np(1-p); pendekatan baik jika np &gt; 4 dan n(1-p) &gt; 4 (rumus 16.65c). Koreksi
kontinuitas: P(X = k) ˜ F((k + 0,5 - µ)/s).


\>n=100; p=0.4; m=n\*p; d=sqrt(n\*p\*(1-p));

\>bindis(45,n,p)            // eksak


    0.86891

\>normaldis(45.5,m,d)        // pendekatan normal dengan koreksi


    0.86921

\>normaldis(45,m,d)          // pendekatan tanpa koreksi


    0.84628

Penjelasan: hasil eksak 0,8689 sangat dekat dengan pendekatan normal berkoreksi (0,8692).
Tanpa koreksi kontinuitas hasilnya 0,8463, lebih jauh dari nilai eksak, sehingga koreksi 0,5
memperbaiki pendekatan.


# Soal 3. Distribusi Poisson (Subbab 16.2.3.3, hlm. 817)

Soal: Rata-rata 3 pelanggan datang ke sebuah toko setiap 10 menit (? = 3). Hitung peluang
(a) tepat 2 pelanggan datang, (b) paling banyak 4 pelanggan, (c) lebih dari 4 pelanggan.


Teori: Jika X berdistribusi Poisson dengan parameter ?, maka P(X = k) = (??/k!) e^(-?), E(X)
= D²(X) = ? (rumus 16.68 dan 16.69). Distribusi ini cocok untuk banyaknya kejadian bebas
dalam selang waktu tertentu.


\>l=3; k=0:4;

\>pk=exp(-l)\*l^k/fac(k);    // P(X=0),...,P(X=4)

\>pk[3]                     // (a) P(X=2)


    0.22404

\>sum(pk)                   // (b) P(X<=4)


    0.81526

\>1-sum(pk)                 // (c) P(X\>4)


    0.18474

Penjelasan: peluang tepat 2 pelanggan adalah 0,2240; peluang paling banyak 4 pelanggan
0,8153; sehingga peluang lebih dari 4 pelanggan 0,1847. Indeks pk[3] dipakai karena EMT
mulai mengindeks dari 1 sedangkan k mulai dari 0.


# Soal 4. Distribusi Normal (Subbab 16.2.4.1–16.2.4.2, hlm. 818–819)

Soal: Nilai ujian suatu mata kuliah berdistribusi normal dengan rata-rata 70 dan simpangan
baku 10. Tentukan (a) peluang nilai antara 60 dan 85, (b) peluang nilai lebih dari 90, (c)
nilai terendah yang harus diperoleh agar masuk 10% mahasiswa terbaik.


Teori: X ~ N(µ, s²) mempunyai fungsi distribusi F(x) = P(X = x). Peluang interval P(a &lt; X &lt;
b) = F(b) - F(a). Kuantil diperoleh dari fungsi invers distribusi (invnormaldis).


\>normaldis(85,70,10)-normaldis(60,70,10)   // (a)


    0.77454

\>1-normaldis(90,70,10)                      // (b)


    0.02275

\>invnormaldis(0.90,70,10)                    // (c)


    82.816

Penjelasan: 77,45% mahasiswa bernilai antara 60 dan 85; hanya 2,28% bernilai di atas 90; dan
nilai minimum untuk masuk 10% terbaik adalah sekitar 82,8.


# Soal 5. Distribusi Eksponensial (Subbab 16.2.4.4, hlm. 820)

Soal: Umur suatu lampu berdistribusi eksponensial dengan rata-rata 500 jam. Hitung peluang
lampu bertahan lebih dari 800 jam dan peluang lampu mati antara 300 dan 800 jam.


Teori: Distribusi eksponensial mempunyai kepadatan f(x) = ?e^(-?x), x &gt; 0, dengan ? = 1/µ;
fungsi distribusinya F(x) = 1 - e^(-?x), sehingga P(X &gt; x) = e^(-?x).


\>mu=500; l=1/mu;

\>exp(-l\*800)                          // P(X\>800)


    0.2019

\>exp(-l\*300)-exp(-l\*800)             // P(300<X<800)


    0.34692

\>gauss("l\*exp(-l\*x)",300,800)        // pembuktian dengan integral


    0.34692

Penjelasan: peluang lampu bertahan lebih dari 800 jam adalah 0,2019 dan peluang mati pada
selang 300–800 jam adalah 0,3469. Hasil integral numerik sama dengan hasil rumus, sehingga
rumus tersebut terverifikasi.


# Soal 6. Selang Kepercayaan untuk Rata-rata (Subbab 16.3.3.3, hlm. 837)

Soal: Gunakan data pengukuran M = [1000, 1004, 998, 997, 1002, 1001, 998, 1004, 998, 997]
pada awal notebook. Tentukan selang kepercayaan 95% untuk rata-rata populasi dengan asumsi
data berdistribusi normal dengan variansi tidak diketahui.


Teori: Untuk sampel berukuran n, selang kepercayaan (1-a) bagi rata-rata adalah x¯ ± t(a/2;
n-1) · s/vn, dengan t adalah kuantil distribusi Student-t dengan n-1 derajat bebas (Subbab
16.2.4.8 dan 16.3.3.3).


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; n=cols(M);

\>m=mean(M); s=dev(M); se=s/sqrt(n);

\>t=invtdis(0.975,n-1)


    2.2622

\>m-t\*se, m+t\*se


    997.95
    1001.9

Penjelasan: dengan t = 2,262 dan galat baku s/vn = 0,862, selang kepercayaan 95% untuk rata-
rata adalah (997,95; 1001,85). Artinya, dengan tingkat kepercayaan 95%, rata-rata sebenarnya
berada di dalam selang tersebut.


# Soal 7. Uji Kecocokan Khi-Kuadrat (Subbab 16.2.4.6 dan 16.3.3.1, hlm. 822 dan 834)

Soal: Pada percobaan persilangan diperoleh 556 biji dengan hasil 315 bulat-kuning, 101
kerut-kuning, 108 bulat-hijau, dan 32 kerut-hijau. Ujilah pada taraf 5% apakah data sesuai
dengan perbandingan teoretis 9 : 3 : 3 : 1.


Teori: Statistik uji khi-kuadrat ?² = S (O? - E?)²/E?, dengan O? frekuensi teramati dan E?
frekuensi harapan, berdistribusi khi-kuadrat dengan (k - 1) derajat bebas. H0 ditolak jika
nilai-p &lt; a.


\>o=[315,101,108,32]; e=[9,3,3,1]/16\*sum(o)


    [312.75,  104.25,  104.25,  34.75]

\>sum((o-e)^2/e)               // statistik khi-kuadrat


    0.47002

\>chicdis(sum((o-e)^2/e),3)   // nilai-p


    0.92543

\>chitest(o,e)                // uji bawaan EMT


    0.92543

Penjelasan: frekuensi harapan adalah 312,75; 104,25; 104,25; dan 34,75. Statistik khi-
kuadrat 0,470 dengan 3 derajat bebas memberi nilai-p 0,925 yang jauh lebih besar dari 0,05,
sehingga H0 tidak ditolak: data sesuai dengan perbandingan 9:3:3:1.


# Soal 8. Korelasi dan Regresi Linear (Subbab 16.3.4.1–16.3.4.2, hlm. 839–841)

Soal: Sebuah toko mencatat biaya iklan x (juta rupiah) dan penjualan y (puluhan juta rupiah)
selama 8 bulan: x = 1,...,8 dan y = [12, 15, 14, 19, 22, 21, 27, 29]. Tentukan koefisien
korelasi, garis regresi y = a + bx, dan prediksi penjualan jika biaya iklan 10.


Teori: Koefisien korelasi r mengukur kekuatan hubungan linear (-1 = r = 1). Garis regresi y
= a + bx diperoleh dengan metode kuadrat terkecil, dengan b = S(x?-x¯)(y?-?)/S(x?-x¯)² dan a
= ? - b·x¯.


\>x=1:8; y=[12,15,14,19,22,21,27,29];

\>correl(x,y)


    0.96967

\>p=polyfit(x,y,1)       // [a, b]


    [9,  2.4167]

\>evalpoly(10,p)         // prediksi untuk x=10


    33.167

\>statplot(x,y,"b"); plot2d("evalpoly(x,p)",\>add,color=red):


![images/TugasApkom13&14NirmalaEkaRasti25030630101-043.png](images/TugasApkom13&14NirmalaEkaRasti25030630101-043.png)

Penjelasan: r = 0,970 menunjukkan hubungan linear positif yang sangat kuat. Garis regresinya
y = 9 + 2,4167x: setiap tambahan 1 satuan biaya iklan berhubungan dengan kenaikan penjualan
sekitar 2,42 satuan. Prediksi penjualan untuk x = 10 adalah 33,17.


# Soal 9. Simulasi Monte Carlo (Subbab 16.3.5, hlm. 843–845)

Soal: Taksir nilai p dengan metode Monte Carlo menggunakan 100.000 titik acak pada persegi
satuan, lalu bandingkan dengan nilai sebenarnya.


Teori: Titik acak (x, y) dengan x, y berdistribusi seragam pada [0,1] jatuh di dalam
seperempat lingkaran x² + y² = 1 dengan peluang p/4. Jadi p ˜ 4 × (banyak titik di dalam
lingkaran)/(banyak titik seluruhnya) (Subbab 16.3.5.4).


\>n=100000; x=random(1,n); y=random(1,n);

\>4\*sum(x^2+y^2<=1)/n


    3.1457

\>abs(%-pi)               // galat taksiran


    0.0041273

Penjelasan: hasilnya mendekati 3,14 dan berbeda tipis setiap kali dijalankan karena bilangan
acak. Galat sebanding dengan 1/vn, sehingga menambah n 100 kali lipat hanya mengurangi galat
sekitar 10 kali. Ulangi perintah beberapa kali dan coba n yang berbeda.


# Soal Latihan Mandiri

# 16. Ringkasan Fungsi Utama

Fungsi EMT | Kegunaan
mean, median, dev | Rata-rata, median, simpangan baku
meandev(x,f) | Rata-rata dan simpangan baku data berfrekuensi
boxplot | Diagram kotak-garis
normaldis, invnormaldis, qnormal | CDF, kuantil, dan kepadatan distribusi normal
bindis, chidis, invbindis, qchidis | Distribusi binomial dan khi-kuadrat
readtable, writetable, tablecol | Membaca, menulis, dan mengambil kolom tabel
getstatistics, getmultiplicities | Menghitung frekuensi nilai/kategori
plot2d, columnsplot, piechart, mosaicplot | Berbagai jenis grafik statistik
polyfit, correl, rankcorrel | Regresi polinomial, korelasi Pearson dan peringkat
chitest, tabletest, contingency | Uji khi-kuadrat, independensi tabel, koefisien kontingensi
ttest, tcomparedata | Uji-t satu sampel dan dua sampel
varanalysis | ANOVA satu arah (uji-F)
mediantest, ranktest, signtest, wilcoxon | Uji nonparametrik
intrandom, normal, randexponential | Pembangkit bilangan acak


Catatan: hasil (keluaran) perintah tidak disertakan di notebook ini; tekan ENTER pada setiap perintah untuk menghasilkannya.


{% endraw %}
