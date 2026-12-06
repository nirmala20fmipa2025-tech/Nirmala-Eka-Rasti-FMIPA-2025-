{% raw %}
# EMT untuk Perhitungan Aljabar
Pada notebook ini Anda belajar menggunakan EMT untuk melakukan berbagai perhitungan
terkait dengan materi atau topik dalam Aljabar. Kegiatan yang harus Anda lakukan
adalah sebagai berikut:


* 
Membaca secara cermat dan teliti notebook ini;

* 
Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;

* 
Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara meng-ENTER setiap
* perintah EMT yang ada (pindahkan kursor ke baris perintah)

* 
Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan
* keterangan/penjelasan tambahan terkait hasilnya.

* 
Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal Aljabar dari
* file PDF yang saya berikan;

* 
Memberi catatan hasilnya.

* 
Jika perlu tuliskan soalnya pada teks notebook (menggunakan format LaTeX).

* 
Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik dengan format
* LaTeX. (Seperti contoh-contoh pada notebook ini.)


## Contoh pertama

Menyederhanakan bentuk aljabar:


\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


$$-\frac{42}{x\,y^4}$$Menjabarkan:


\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


$${\it expand}\left(\left(-\frac{1}{y^9}-7\,x^2\right)\,\left(y^5+
 \frac{6}{x^3}\right)\right)=-7\,x^2\,y^5-\frac{1}{y^4}-\frac{6}{x^3
 \,y^9}-\frac{42}{x}$$## Baris Perintah (The Command Line)

Satu baris perintah Euler terdiri dari satu atau beberapa perintah Euler yang
diakhiri dengan titik koma ";" atau koma ",". Titik koma mencegah hasilnya dicetak.
Koma setelah perintah terakhir boleh dihilangkan.


Baris perintah berikut hanya akan mencetak hasil ekspresi, bukan hasil penugasan
(assignment) atau perintah format.


\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Perintah-perintah harus dipisahkan dengan spasi. Baris perintah berikut mencetak
kedua hasilnya.


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

Baris perintah dieksekusi menurut urutan pengguna menekan ENTER. Jadi Anda
mendapatkan nilai baru setiap kali Anda mengeksekusi baris kedua.


\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

Jika dua baris dihubungkan dengan "...", kedua baris tersebut selalu dieksekusi
secara bersamaan.


\>x := 1.5; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.41666666667
    1.41421568627
    1.41421356237

Ini juga cara yang baik untuk memecah perintah yang panjang menjadi dua baris atau
lebih. Anda dapat menekan Ctrl+Return untuk membagi satu baris menjadi dua pada
posisi kursor, atau Ctrl+Back untuk menggabungkan kembali baris-baris tersebut.


Untuk melipat semua baris majemuk (multi-line), tekan Ctrl+L. Setelah itu,
baris-baris lanjutan hanya akan terlihat jika salah satunya sedang difokuskan. Untuk
melipat satu multi-line saja, awali baris pertamanya dengan "%+ ".


\>%+ x=4+5; ...  
\>    // This line will not be visible once the cursor is off the line


Baris yang diawali dengan %% akan disembunyikan sepenuhnya.


    81

Euler mendukung perulangan (loop) pada baris perintah, selama masih muat dalam satu
baris atau satu multi-line. Di dalam program, pembatasan ini tentu tidak berlaku.
Untuk informasi lebih lanjut, baca pengantar berikut.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

Boleh menggunakan multi-line. Pastikan baris diakhiri dengan " ...".


\>x := 1.5; // comments go here before the ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Struktur kondisional (percabangan) juga dapat digunakan.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

Ketika Anda mengeksekusi perintah, kursor dapat berada di posisi mana pun pada baris
perintah. Anda dapat kembali ke perintah sebelumnya atau melompat ke perintah
berikutnya dengan tombol panah. Anda juga dapat mengklik bagian komentar di atas
perintah untuk berpindah ke perintah tersebut.


Ketika Anda menggerakkan kursor sepanjang baris, pasangan tanda kurung buka dan
tutup akan disorot. Perhatikan juga baris status: setelah kurung buka fungsi sqrt(),
baris status menampilkan teks bantuan untuk fungsi tersebut. Eksekusi perintah
dengan tombol ENTER.


\>sqrt(sin(10°)/cos(20°))


    0.429875017772

Untuk melihat bantuan bagi perintah terakhir, buka jendela bantuan dengan F1. Di
sana Anda dapat mengetik teks yang ingin dicari. Pada baris kosong, akan ditampilkan
bantuan tentang jendela bantuan itu sendiri. Tekan Escape untuk mengosongkan baris
atau menutup jendela bantuan.


Anda dapat mengklik dua kali pada perintah mana pun untuk membuka bantuannya.
Cobalah mengklik dua kali perintah exp pada baris perintah di bawah ini.


\>exp(log(2.5))


    2.5

Anda juga dapat menyalin dan menempel (copy-paste) di Euler. Gunakan Ctrl-C dan
Ctrl-V. Untuk menandai teks, seret dengan mouse atau gunakan Shift bersama tombol
panah. Selain itu, Anda dapat menyalin tanda kurung yang sedang disorot.


## Sintaks Dasar

Euler mengenal fungsi-fungsi matematika yang biasa digunakan. Seperti yang telah
Anda lihat di atas, fungsi trigonometri dapat bekerja dalam radian maupun derajat.
Untuk mengubah ke derajat, tambahkan simbol derajat (dengan tombol F7) pada
nilainya, atau gunakan fungsi rad(x). Fungsi akar kuadrat di Euler bernama sqrt.
Tentu saja, x^(1/2) juga dapat digunakan.


Untuk mengisi variabel, gunakan "=" atau ":=". Demi kejelasan, pengantar ini
menggunakan bentuk yang kedua. Spasi tidak berpengaruh, tetapi spasi antar-perintah
diperlukan.


Beberapa perintah dalam satu baris dipisahkan dengan "," atau ";". Titik koma
menyembunyikan keluaran perintah. Pada akhir baris perintah, "," dianggap ada jika
";" tidak ditulis.


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaks pemrograman untuk ekspresi. Untuk memasukkan


Anda harus memasang tanda kurung dengan benar dan menggunakan / untuk pecahan.
Perhatikan kurung yang disorot sebagai petunjuk. Perhatikan pula bahwa konstanta
Euler e dinamai E di EMT.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

Untuk menghitung ekspresi yang rumit seperti


Anda perlu memasukkannya dalam bentuk satu baris (line form).


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Pasanglah tanda kurung dengan hati-hati di sekeliling sub-ekspresi yang harus
dihitung terlebih dahulu. EMT membantu dengan menyorot ekspresi yang diselesaikan
oleh kurung penutup. Anda juga harus menulis nama "pi" untuk huruf Yunani pi.


Hasil perhitungan ini berupa bilangan floating point (desimal). Secara default,
hasil dicetak dengan akurasi sekitar 12 digit. Pada baris perintah berikut, kita
juga belajar bagaimana merujuk hasil sebelumnya dalam baris yang sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Perintah Euler dapat berupa ekspresi atau perintah primitif. Ekspresi tersusun dari
operator dan fungsi. Jika perlu, ekspresi harus memuat tanda kurung untuk memaksa
urutan eksekusi yang benar. Jika ragu, memasang kurung adalah ide yang baik.
Perhatikan bahwa EMT menampilkan pasangan kurung buka dan tutup saat Anda menyunting
baris perintah.


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik Euler meliputi


+ unary atau operator plus
- unary atau operator minus
*, /
. perkalian matriks
a^b pangkat untuk a positif atau b bilangan bulat (a**b juga dapat digunakan)
n! operator faktorial


dan masih banyak lagi.


Berikut beberapa fungsi yang mungkin Anda perlukan. Masih banyak fungsi lainnya.


sin,cos,tan,atan,asin,acos,rad,deg
log,exp,log10,sqrt,logbase
bin,logbin,logfac,mod,floor,ceil,round,abs,sign
conj,re,im,arg,conj,real,complex
beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle
bitand,bitor,bitxor,bitnot


Beberapa perintah memiliki alias, misalnya ln untuk log.


\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30°)


    0.5

Pastikan menggunakan tanda kurung (kurung bulat) setiap kali ada keraguan tentang
urutan eksekusi! Bentuk berikut tidak sama dengan (2^3)^4, yang merupakan default
untuk 2^3^4 di EMT (beberapa sistem numerik melakukannya dengan cara sebaliknya).


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Bilangan Real

Tipe data utama di Euler adalah bilangan real. Bilangan real direpresentasikan dalam
format IEEE dengan akurasi sekitar 16 digit desimal.


\>longest 1/3


         0.3333333333333333 

Representasi dual internalnya memakai 8 byte.


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## String

String di Euler didefinisikan dengan "...".


\>"A string can contain anything."


    A string can contain anything.

String dapat digabungkan dengan | atau dengan +. Ini juga berlaku untuk bilangan,
yang dalam hal ini diubah menjadi string.


\>"The area of the circle with radius " + 2 + " cm is " + pi\*4 + " cm^2."


    The area of the circle with radius 2 cm is 12.5663706144 cm^2.

Fungsi print juga mengubah bilangan menjadi string. Fungsi ini dapat menerima jumlah
digit dan jumlah tempat desimal (0 untuk keluaran padat), serta, secara opsional,
satuan.


\>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)


    Golden Ratio : 1.61803

Ada string khusus none, yang tidak dicetak. String ini dikembalikan oleh beberapa
fungsi ketika hasilnya tidak penting. (Nilai ini dikembalikan secara otomatis jika
fungsi tidak memiliki pernyataan return.)


\>none


Untuk mengubah string menjadi bilangan, cukup evaluasi string tersebut. Ini juga
berlaku untuk ekspresi (lihat di bawah).


\>"1234.5"()


    1234.5

Untuk mendefinisikan vektor string, gunakan notasi vektor [...].


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor string kosong dinotasikan dengan [none]. Vektor string dapat digabungkan.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

String dapat memuat karakter Unicode. Secara internal, string ini berisi kode UTF-8.
Untuk membuat string seperti itu, gunakan u"..." dan salah satu entitas HTML.


String Unicode dapat digabungkan seperti string lainnya.


\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    Î± = 45Â°

Pada komentar, entitas yang sama seperti α, β dan sebagainya dapat
digunakan. Ini dapat menjadi alternatif cepat untuk LaTeX. (Keterangan lebih lanjut
tentang komentar ada di bawah).


Ada beberapa fungsi untuk membuat atau menganalisis string Unicode. Fungsi
strtochar() mengenali string Unicode dan menerjemahkannya dengan benar.


\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

Hasilnya berupa vektor bilangan Unicode. Fungsi kebalikannya adalah chartoutf().


\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ãœ is a German letter

Fungsi utf() dapat menerjemahkan string yang memuat entitas dalam suatu variabel
menjadi string Unicode.


\>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    We have Î±=Î².

Entitas numerik juga dapat digunakan.


\>u"&#196;hnliches"


    Ã„hnliches

## Nilai Boolean

Nilai Boolean direpresentasikan dengan 1=benar (true) atau 0=salah (false) di Euler.
String dapat dibandingkan, sama seperti bilangan.


\>2<1, "apel"<"banana"


    0
    1

"and" adalah operator "&amp;&amp;" dan "or" adalah operator "||", seperti pada bahasa C.
(Kata "and" dan "or" hanya dapat digunakan pada kondisi untuk "if".)


\>2<E && E<3


    1

Operator Boolean mengikuti aturan bahasa matriks.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Anda dapat menggunakan fungsi nonzeros() untuk mengambil elemen tertentu dari suatu
vektor. Pada contoh ini, kita menggunakan kondisi isprime(n).


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Format Keluaran

Format keluaran default EMT mencetak 12 digit. Untuk memastikan bahwa kita melihat
format default, kita atur ulang format tersebut.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk bilangan double dengan sekitar
16 digit desimal. Untuk melihat seluruh digitnya, gunakan perintah "longestformat",
atau gunakan operator "longest" untuk menampilkan hasil dalam format terpanjang.


\>longest pi


          3.141592653589793 

Berikut representasi heksadesimal internal dari sebuah bilangan double.


\>printhex(pi)


    3.243F6A8885A30*16^0

Format keluaran dapat diubah secara permanen dengan perintah format.


\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Defaultnya adalah format(12).


\>format(12); 1/3


         0.333333333333 

Fungsi seperti "shortestformat", "shortformat", "longformat" bekerja untuk vektor
dengan cara berikut.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format default untuk skalar adalah format(12). Tetapi ini dapat diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi "longestformat" juga mengatur format skalar.


\>longestformat; pi


    3.141592653589793

Sebagai referensi, berikut daftar format keluaran yang terpenting.


shortestformat shortformat longformat, longestformat
format(length,digits) goodformat(length)
fracformat(length)
defformat


Akurasi internal EMT sekitar 16 tempat desimal, yaitu standar IEEE. Bilangan
disimpan dalam format internal ini.


Tetapi format keluaran EMT dapat diatur secara fleksibel.


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Defaultnya adalah defformat().


\>defformat; // default


Ada operator pendek yang hanya mencetak satu nilai. Operator "longest" akan mencetak
semua digit valid dari suatu bilangan.


\>longest pi^2/2


          4.934802200544679 

Ada juga operator pendek untuk mencetak hasil dalam format pecahan. Kita sudah
menggunakannya di atas.


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menyimpan bilangan secara biner, nilai 0,1 tidak dapat
direpresentasikan secara tepat. Galatnya sedikit demi sedikit bertambah, seperti
terlihat pada perhitungan berikut.


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Tetapi dengan "longformat" default, Anda tidak akan melihatnya. Demi kenyamanan,
keluaran bilangan yang sangat kecil ditampilkan sebagai 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Ekspresi

String atau nama dapat digunakan untuk menyimpan ekspresi matematika, yang dapat
dievaluasi oleh EMT. Untuk itu, gunakan tanda kurung setelah ekspresi. Jika Anda
ingin memakai string sebagai ekspresi, gunakan konvensi menamainya "fx" atau "fxy"
dan seterusnya. Ekspresi diprioritaskan di atas fungsi.


Variabel global dapat digunakan dalam evaluasi.


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter ditetapkan ke x, y, dan z menurut urutan tersebut. Parameter tambahan
dapat ditambahkan menggunakan parameter bernilai (assigned parameters).


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perhatikan bahwa ekspresi selalu menggunakan variabel global, meskipun di dalam
fungsi ada variabel dengan nama yang sama. (Jika tidak, evaluasi ekspresi di dalam
fungsi dapat memberikan hasil yang sangat membingungkan bagi pengguna yang memanggil
fungsi tersebut.)


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // computes 4\*3^2 not 5\*3^2


    36

Jika Anda ingin memakai nilai "at" yang lain dari nilai globalnya, Anda perlu
menambahkan "at=nilai".


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai catatan, koleksi pemanggilan (call collections, dibahas di tempat lain)
dapat memuat ekspresi. Jadi contoh di atas dapat dibuat sebagai berikut.


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Ekspresi dalam x sering digunakan seperti fungsi.
Perhatikan bahwa mendefinisikan fungsi dengan nama yang sama seperti ekspresi
simbolik global akan menghapus variabel tersebut, untuk menghindari kerancuan antara
ekspresi simbolik dan fungsi.


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Menurut konvensi, ekspresi simbolik atau numerik sebaiknya dinamai fx, fxy, dan
seterusnya. Skema penamaan ini sebaiknya tidak digunakan untuk fungsi.


\>fx &= diff(x^x,x); $&fx


$$x^{x}\,\left(\log x+1\right)$$Bentuk khusus ekspresi memungkinkan variabel apa pun sebagai parameter tak bernama
pada evaluasi ekspresi, tidak hanya "x", "y", dan seterusnya. Untuk itu, awali
ekspresi dengan "@(variabel) ...".


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Ini memungkinkan manipulasi ekspresi dalam variabel lain untuk fungsi-fungsi EMT
yang memerlukan ekspresi dalam "x".


Cara paling elementer untuk mendefinisikan fungsi sederhana adalah menyimpan
rumusnya dalam ekspresi simbolik atau numerik. Jika variabel utamanya adalah x,
ekspresi tersebut dapat dievaluasi seperti fungsi.


Seperti terlihat pada contoh berikut, variabel global tampak (dapat dipakai) selama
evaluasi.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Semua variabel lain dalam ekspresi dapat ditentukan saat evaluasi menggunakan
parameter bernilai.


\>fx(0.5,a=1.1)


    -0.425

Ekspresi tidak harus simbolik. Ini diperlukan jika ekspresi memuat fungsi yang hanya
dikenal oleh kernel numerik, bukan oleh Maxima.


# Matematika Simbolik

EMT melakukan matematika simbolik dengan bantuan Maxima. Untuk keterangan rinci,
mulailah dengan tutorial berikut, atau telusuri referensi Maxima. Bagi yang sudah
ahli Maxima, perhatikan bahwa ada perbedaan sintaks antara sintaks asli Maxima dan
sintaks default ekspresi simbolik di EMT.


Matematika simbolik terintegrasi secara mulus ke dalam Euler dengan &amp;. Setiap
ekspresi yang diawali dengan &amp; adalah ekspresi simbolik. Ekspresi tersebut
dievaluasi dan dicetak oleh Maxima.


Pertama-tama, Maxima memiliki aritmetika "tak hingga" yang dapat menangani bilangan
yang sangat besar.


\>$&44!


$$2658271574788448768043625811014615890319638528000000000$$Dengan cara ini, Anda dapat menghitung hasil yang besar secara eksak. Mari kita
hitung


\>$& 44!/(34!\*10!) // nilai C(44,10)


$$2481256778$$Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk ini (demikian pula
bagian numerik EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


$$2481256778$$Untuk mempelajari lebih lanjut suatu fungsi tertentu, klik dua kali pada fungsi
tersebut. Misalnya, coba klik dua kali pada "&amp;binomial" di baris perintah
sebelumnya. Ini membuka dokumentasi Maxima yang disediakan oleh penulis program
tersebut.


Anda akan mengetahui bahwa yang berikut ini juga berlaku.


\>$binomial(x,3) // C(x,3)


$$\frac{\left(x-2\right)\,\left(x-1\right)\,x}{6}$$Jika Anda ingin mengganti x dengan nilai tertentu, gunakan "with".


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


$$120$$Dengan cara itu Anda dapat menggunakan penyelesaian suatu persamaan pada persamaan
lain.


Ekspresi simbolik dicetak oleh Maxima dalam bentuk 2D. Alasannya adalah adanya flag
simbolik khusus dalam string tersebut.


Seperti yang telah Anda lihat pada contoh-contoh sebelumnya dan berikutnya, jika
LaTeX terpasang, Anda dapat mencetak ekspresi simbolik dengan LaTeX. Jika tidak,
perintah berikut akan menampilkan pesan galat (error).


Untuk mencetak ekspresi simbolik dengan LaTeX, gunakan $ di depan &amp; (atau &amp; boleh
dihilangkan) sebelum perintah. Jangan jalankan perintah Maxima dengan $ jika LaTeX
tidak terpasang.


\>$(3+x)/(x^2+1)


$$\frac{x+3}{x^2+1}$$Ekspresi simbolik di-parse (diurai) oleh Euler. Jika Anda memerlukan sintaks
kompleks dalam satu ekspresi, Anda dapat mengapit ekspresi itu dengan "...".
Menggunakan lebih dari sekadar ekspresi sederhana dimungkinkan, tetapi sangat tidak
dianjurkan.


\>&"v := 5; v^2"


    
                                      25
    

Untuk kelengkapan, perlu dicatat bahwa ekspresi simbolik dapat digunakan dalam
program, tetapi harus diapit tanda kutip. Selain itu, jauh lebih efektif memanggil
Maxima pada saat kompilasi jika memungkinkan.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


$$x^4+4\,x^3+6\,x^2+4\,x+1$$$$4\,\left(x+1\right)^3$$Sekali lagi, % merujuk pada hasil sebelumnya.


Agar lebih mudah, kita simpan penyelesaian ke variabel simbolik. Variabel simbolik
didefinisikan dengan "&amp;=".


\>fx &= (x+1)/(x^4+1); $&fx


$$\frac{x+1}{x^4+1}$$Ekspresi simbolik dapat digunakan dalam ekspresi simbolik lainnya.


\>$&factor(diff(fx,x))


$$\frac{-3\,x^4-4\,x^3+1}{\left(x^4+1\right)^2}$$Masukan langsung perintah Maxima juga tersedia. Awali baris perintah dengan "::".
Sintaks Maxima disesuaikan dengan sintaks EMT (disebut "mode kompatibilitas").


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda ahli Maxima, Anda mungkin ingin memakai sintaks asli Maxima. Anda dapat
melakukannya dengan ":::".


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

$$x^3\,e^{x}$$Variabel seperti itu dapat digunakan dalam ekspresi simbolik lainnya. Perhatikan
bahwa pada perintah berikut, ruas kanan &amp;= dievaluasi sebelum penugasan ke fx.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    

$$125\,e^5$$    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk mengevaluasi ekspresi dengan nilai-nilai variabel tertentu, Anda dapat
menggunakan operator "with".


Baris perintah berikut juga menunjukkan bahwa Maxima dapat mengevaluasi ekspresi
secara numerik dengan float().


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


$$x\,\left(x^2+6\,x+6\right)\,e^{x}$$Untuk mendapatkan kode LaTeX suatu ekspresi, Anda dapat menggunakan perintah tex.


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi seperti ekspresi numerik.


\>fx(0.5)


    0.206090158838

Pada ekspresi simbolik, cara ini tidak berfungsi karena Maxima tidak mendukungnya.
Sebagai gantinya, gunakan sintaks "with" (bentuk yang lebih bagus dari perintah
at(...) pada Maxima).


\>$&fx with x=1/2


$$\frac{\sqrt{e}}{8}$$Penugasan juga dapat berupa simbolik.


\>$&fx with x=1+t


$$\left(t+1\right)^3\,e^{t+1}$$Perintah solve menyelesaikan ekspresi simbolik terhadap suatu variabel di Maxima.
Hasilnya berupa vektor penyelesaian.


\>$&solve(x^2+x=4,x)


$$\left[ x=\frac{-\sqrt{17}-1}{2} , x=\frac{\sqrt{17}-1}{2} \right] $$Bandingkan dengan perintah "solve" numerik di Euler, yang memerlukan nilai awal, dan
secara opsional nilai target.


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari penyelesaian simbolik dapat dihitung dengan mengevaluasi hasil
simboliknya. Euler akan melewati penugasan seperti x= dan sebagainya. Jika Anda
tidak memerlukan hasil numerik untuk perhitungan lebih lanjut, Anda juga dapat
meminta Maxima mencari nilai numeriknya.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


$$\left[ x=-\sqrt{5}-1 , x=\sqrt{5}-1 \right] $$    [-3.23607,  1.23607]

$$\left[ x=-3.23606797749979 , x=1.23606797749979 \right] $$Untuk mendapatkan penyelesaian simbolik tertentu, dapat digunakan "with" dan indeks.


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


$$\left[ x=\frac{-\sqrt{5}-1}{2} , x=\frac{\sqrt{5}-1}{2} \right] $$$$\frac{\sqrt{5}-1}{2}$$Untuk menyelesaikan sistem persamaan, gunakan vektor persamaan. Hasilnya berupa
vektor penyelesaian.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


$$\left[ \left[ x=2 , y=1 \right]  , \left[ x=1 , y=2 \right] 
  \right] $$$$2$$Ekspresi simbolik dapat memiliki flag, yang menunjukkan perlakuan khusus di Maxima.
Beberapa flag dapat digunakan juga sebagai perintah, yang lain tidak. Flag
ditambahkan dengan "|" (bentuk yang lebih bagus dari "ev(...,flags)").


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan


$$\frac{3\,x^2}{x+1}-\frac{x^3-1}{\left(x+1\right)^2}$$\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan


$$\frac{2\,x^3+3\,x^2+1}{x^2+2\,x+1}$$\>$&factor(%)


$$\frac{2\,x^3+3\,x^2+1}{\left(x+1\right)^2}$$# Fungsi

Di EMT, fungsi adalah program yang didefinisikan dengan perintah "function". Fungsi
dapat berupa fungsi satu baris atau fungsi multibaris.
Fungsi satu baris dapat berupa numerik atau simbolik. Fungsi satu baris numerik
didefinisikan dengan ":=".


\>function f(x) := x\*sqrt(x^2+1)


Sebagai gambaran umum, kami tunjukkan semua definisi yang mungkin untuk fungsi satu
baris. Fungsi dapat dievaluasi seperti fungsi bawaan Euler lainnya.


\>f(2)


    4.472135955

Fungsi ini juga bekerja untuk vektor, mengikuti bahasa matriks Euler, karena
ekspresi yang digunakan dalam fungsi tersebut sudah tervektorisasi.


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi dapat digambar grafiknya. Sebagai ganti ekspresi, kita hanya perlu memberikan
nama fungsinya.


Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus diberikan dalam
bentuk string.


\>solve("f",1,y=1)


    0.786151377757

Secara default, jika Anda perlu menimpa (overwrite) fungsi bawaan, Anda harus
menambahkan kata kunci "overwrite". Menimpa fungsi bawaan berbahaya dan dapat
menimbulkan masalah bagi fungsi lain yang bergantung padanya.


Anda masih dapat memanggil fungsi bawaan tersebut sebagai "_...", jika fungsi itu
merupakan fungsi inti Euler.


\>function overwrite sin (x) := \_sin(x°) // redine sine in degrees

\>sin(45)


    0.707106781187

Sebaiknya kita hapus definisi ulang sin ini.


\>forget sin; sin(pi/4)


    0.707106781187

## Parameter Default

Fungsi numerik dapat memiliki parameter default.


\>function f(x,a=1) := a\*x^2


Jika parameter ini dihilangkan, nilai default yang digunakan.


\>f(4)


    16

Jika parameter diisi, nilai default ditimpa.


\>f(4,5)


    80

Parameter bernilai (assigned parameter) juga menimpanya. Ini digunakan oleh banyak
fungsi Euler seperti plot2d dan plot3d.


\>f(4,a=1)


    16

Jika suatu variabel bukan parameter, variabel itu harus global. Fungsi satu baris
dapat melihat variabel global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Tetapi parameter bernilai menimpa nilai global.


Jika argumen tidak ada dalam daftar parameter yang sudah ditentukan, argumen itu
harus dideklarasikan dengan ":="!


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan dengan "&amp;=". Fungsi ini didefinisikan di Euler dan
Maxima, dan bekerja di kedua dunia. Ekspresi pendefinisinya diproses lewat Maxima
sebelum didefinisikan.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


$$x^3-x\,e^ {- x }$$Fungsi simbolik dapat digunakan dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


$$x\,e^ {- x }-e^ {- x }+3\,x^2$$$$\frac{e^ {- \frac{4}{3} }}{3}+\frac{16}{3}$$Fungsi simbolik juga dapat digunakan dalam ekspresi numerik. Tentu saja, ini hanya
berfungsi jika EMT dapat menafsirkan semua yang ada di dalam fungsi.


\>g(5+g(1))


    178.635099908

Fungsi simbolik dapat digunakan untuk mendefinisikan fungsi atau ekspresi simbolik
lainnya.


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


$$\frac{e^ {- c }\,\left(c^4\,e^{c}+4\,c+4\right)}{4}$$\>solve(&g(x),0.5)


    0.703467422498

Yang berikut ini juga berfungsi, karena Euler menggunakan ekspresi simbolik dalam
fungsi g jika tidak menemukan variabel simbolik g, dan jika ada fungsi simbolik g.


\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)


$$\left(2\,x-1\right)^{n}$$\>function Q(x,n) &= (x+2)^n; $&Q(x,n)


$$\left(x+2\right)^{n}$$\>$&P(x,4), $&expand(%)


$$\left(2\,x-1\right)^4$$$$16\,x^4-32\,x^3+24\,x^2-8\,x+1$$\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)


$$\left(2\,x-1\right)^4+\left(x+2\right)^3$$$$16\,x^4-31\,x^3+30\,x^2+4\,x+9$$\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)


$$\left(2\,x-1\right)^4-\left(x+2\right)^3$$$$16\,x^4-33\,x^3+18\,x^2-20\,x-7$$$$16\,x^4-33\,x^3+18\,x^2-20\,x-7$$\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)


$$\left(x+2\right)^3\,\left(2\,x-1\right)^4$$$$16\,x^7+64\,x^6+24\,x^5-120\,x^4-15\,x^3+102\,x^2-52\,x+8$$$$\left(x+2\right)^3\,\left(2\,x-1\right)^4$$\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)


$$\frac{\left(2\,x-1\right)^4}{x+2}$$$$\frac{16\,x^4}{x+2}-\frac{32\,x^3}{x+2}+\frac{24\,x^2}{x+2}-\frac{8
 \,x}{x+2}+\frac{1}{x+2}$$$$\frac{\left(2\,x-1\right)^4}{x+2}$$\>function f(x) &= x^3-x; $&f(x)


$$x^3-x$$Dengan &amp;=, fungsi bersifat simbolik dan dapat digunakan dalam ekspresi simbolik
lainnya.


\>$&integrate(f(x),x)


$$\frac{x^4}{4}-\frac{x^2}{2}$$Dengan :=, fungsi bersifat numerik. Contoh yang baik adalah integral tentu seperti


yang tidak dapat dievaluasi secara simbolik.


Jika kita mendefinisikan ulang fungsi dengan kata kunci "map", fungsi tersebut dapat
digunakan untuk vektor x. Secara internal, fungsi dipanggil sekali untuk setiap
nilai x, dan hasilnya disimpan dalam vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi dapat memiliki nilai default untuk parameter.


\>function mylog (x,base=10) := ln(x)/ln(base);


Sekarang fungsi dapat dipanggil dengan atau tanpa parameter "base".


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, parameter bernilai juga dapat digunakan.


\>mylog(E^2,base=E)


    2

Sering kali kita ingin menggunakan fungsi untuk vektor di satu tempat, dan untuk
elemen individual di tempat lain. Ini dimungkinkan dengan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


$$b^2-a\,b+b+a^2$$$$y^2-x\,y+y+x^2$$Fungsi simbolik seperti ini dapat digunakan untuk variabel simbolik.


Tetapi fungsi tersebut juga dapat digunakan untuk vektor numerik.


\>v=[3,4]; f(v)


    17

Ada juga fungsi simbolik murni, yang tidak dapat digunakan secara numerik.


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


$$y^4-6\,x^2\,y^2+x^4$$$$0$$Tetapi tentu saja, fungsi tersebut dapat digunakan dalam ekspresi simbolik atau
dalam definisi fungsi simbolik.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


$$10\,\left(y^2+x\right)^3\,\left(9\,y^2+x+2\right)$$Ringkasnya


* 
&amp;= mendefinisikan fungsi simbolik,

* 
:= mendefinisikan fungsi numerik,

* 
&amp;&amp;= mendefinisikan fungsi simbolik murni.


# Menyelesaikan Ekspresi

Ekspresi dapat diselesaikan secara numerik maupun simbolik.


Untuk menyelesaikan ekspresi sederhana dengan satu variabel, kita dapat menggunakan
fungsi solve(). Fungsi ini memerlukan nilai awal untuk memulai pencarian. Secara
internal, solve() menggunakan metode secant.


\>solve("x^2-2",1)


    1.41421356237

Ini juga berlaku untuk ekspresi simbolik. Perhatikan fungsi berikut.


\>$&solve(x^2=2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(x^2-2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(a\*x^2+b\*x+c=0,x)


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,
 a\,c}-b}{2\,a} \right] $$\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


$$\left[ \left[ x=-\frac{c\,e}{b\,\left(d-5\right)-a\,e} , y=\frac{c
 \,\left(d-5\right)}{b\,\left(d-5\right)-a\,e} \right]  \right] $$\>px &= 4\*x^8+x^7-x^4-x; $&px


$$4\,x^8+x^7-x^4-x$$Sekarang kita cari titik di mana polinomial bernilai 2. Pada solve(), target default
y=0 dapat diubah dengan variabel bernilai.
Kita gunakan y=2 dan memeriksanya dengan mengevaluasi polinomial pada hasil
sebelumnya.


\>solve(px,1,y=2), px(%)


    0.966715594851
    2

Menyelesaikan ekspresi simbolik dalam bentuk simbolik menghasilkan daftar
penyelesaian. Kita menggunakan solver simbolik solve() yang disediakan oleh Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


$$\left[ x=\frac{1-\sqrt{5}}{2} , x=\frac{\sqrt{5}+1}{2} \right] $$Cara termudah untuk mendapatkan nilai numeriknya adalah mengevaluasi penyelesaian
secara numerik seperti ekspresi.


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Untuk menggunakan penyelesaian secara simbolik dalam ekspresi lain, cara termudah
adalah "with".


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


$$\frac{\left(\sqrt{5}-1\right)^2}{4}$$$$0$$Menyelesaikan sistem persamaan secara simbolik dapat dilakukan dengan vektor
persamaan dan solver simbolik solve(). Jawabannya berupa daftar dari daftar
persamaan.


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


$$\left[ \left[ x=-1 , y=3 \right]  , \left[ x=1 , y=1 \right]  , 
 \left[ x=0 , y=2 \right]  \right] $$Fungsi f() dapat melihat variabel global. Tetapi sering kali kita ingin menggunakan
parameter lokal.


dengan a=3.


\>function f(x,a) := x^a-a^x;


Satu cara untuk meneruskan parameter tambahan ke f() adalah dengan menggunakan
daftar (list) berisi nama fungsi dan parameternya (cara lainnya adalah parameter
titik koma).


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Ini juga berlaku untuk ekspresi. Tetapi dalam hal ini, elemen daftar bernama harus
digunakan. (Keterangan lebih lanjut tentang daftar ada pada tutorial tentang sintaks
EMT).


\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    2.54116291558

# Menyelesaikan Pertidaksamaan

Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya, melainkan
dengan bantuan Maxima, artinya secara eksak (simbolik). Perintah Maxima yang
digunakan adalah fourier_elim(), yang harus dipanggil dengan perintah
"load(fourier_elim)" terlebih dahulu.


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0


$$\left[ 1<x \right] \lor \left[ x<-1 \right] $$\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0


$$\left[ -1<x , x<1 \right] $$\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0


$$\left[ -1<x , x<1 \right] \lor \left[ 1<x \right] \lor \left[ x<-1
  \right] $$\>$&fourier\_elim([x # 6],[x])


$$\left[ x<6 \right] \lor \left[ 6<x \right] $$\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian


$${\it emptyset}$$\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R


$${\it universalset}$$\>$&fourier\_elim([x^3 - 1 \> 0],[x])


$$\left[ 1<x , x^2+x+1>0 \right] \lor \left[ x<1 , -x^2-x-1>0
  \right] $$\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


$$\left[ 1-2\,\cos x>0 \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan


$$\left[ y-5<x , x<y+7 , 10<y \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])


$$\left[ {\it max}\left(10 , x-7\right)<y , y<x+5 , 5<x \right] $$\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])


$$\left[ y+8<x , x<5-y , y<-\frac{3}{2} \right] $$\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])


$$\left[ y+8<x \right] \lor \left[ x<{\it min}\left(1 , 5-y\right)
  \right] $$\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


$$\left[ x=12 \right] \lor \left[ 12<x \right] \lor \left[ x<9
  \right] $$# Bahasa Matriks

Dokumentasi inti EMT memuat pembahasan rinci tentang bahasa matriks Euler.


Vektor dan matriks dimasukkan dengan kurung siku, elemen-elemen dipisahkan dengan
koma, dan baris-baris dipisahkan dengan titik koma.


\>A=[1,2;3,4]


                1             2 
                3             4 

Perkalian matriks dinotasikan dengan titik.


\>b=[3;4]


                3 
                4 

\>b' // transpose b


    [3,  4]

\>inv(A) //inverse A


               -2             1 
              1.5          -0.5 

\>A.b //perkalian matriks


               11 
               25 

\>A.inv(A)


                1             0 
                0             1 

Inti dari bahasa matriks adalah bahwa semua fungsi dan operator bekerja elemen demi
elemen.


\>A.A


                7            10 
               15            22 

\>A^2 //perpangkatan elemen2 A


                1             4 
                9            16 

\>A.A.A


               37            54 
               81           118 

\>power(A,3) //perpangkatan matriks


               37            54 
               81           118 

\>A/A //pembagian elemen-elemen matriks yang seletak


                1             1 
                1             1 

\>A/b //pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor kolom)


         0.333333      0.666667 
             0.75             1 

\>A\\b // hasilkali invers A dan b, A^(-1)b 


               -2 
              2.5 

\>inv(A).b


               -2 
              2.5 

\>A\\A   //A^(-1)A


                1             0 
                0             1 

\>inv(A).A


                1             0 
                0             1 

\>A\*A //perkalin elemen-elemen matriks seletak


                1             4 
                9            16 

Ini bukan perkalian matriks, melainkan perkalian elemen demi elemen. Hal yang sama
berlaku untuk vektor.


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Jika salah satu operand berupa vektor atau skalar, operand tersebut diperluas dengan
cara yang wajar.


\>2\*A


                2             4 
                6             8 

Misalnya, jika operandnya vektor kolom, elemen-elemennya diterapkan pada semua baris
A.


\>[1,2]\*A


                1             4 
                3             8 

Jika operandnya vektor baris, vektor tersebut diterapkan pada semua kolom A.


\>A\*[2,3]


                2             6 
                6            12 

Kita dapat membayangkan perkalian ini seolah-olah vektor baris v digandakan hingga
membentuk matriks yang berukuran sama dengan A.


\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Hal ini juga berlaku untuk dua vektor, yang satu vektor baris dan yang lain vektor
kolom. Kita hitung i*j untuk i,j dari 1 sampai 5. Triknya adalah mengalikan 1:5
dengan transposnya. Bahasa matriks Euler secara otomatis menghasilkan tabel nilai.


\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


                1             2             3             4             5 
                2             4             6             8            10 
                3             6             9            12            15 
                4             8            12            16            20 
                5            10            15            20            25 

Sekali lagi, ingat bahwa ini bukan perkalian matriks!


\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    55

\>sum((1:5)\*(1:5)) // sama hasilnya


    55

Bahkan operator seperti &lt; atau == bekerja dengan cara yang sama.


\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    [1,  1,  1,  1,  1,  0,  0,  0,  0,  0]

Misalnya, kita dapat menghitung banyaknya elemen yang memenuhi syarat tertentu
dengan fungsi sum().


\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

Euler memiliki operator pembanding, seperti "==", yang memeriksa kesamaan.


Kita mendapatkan vektor berisi 0 dan 1, dengan 1 berarti benar.


\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

Dari vektor seperti itu, "nonzeros" memilih elemen-elemen yang tidak nol.


Dalam hal ini, kita mendapatkan indeks semua elemen yang lebih besar dari 50.


\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

Tentu saja, kita dapat menggunakan vektor indeks ini untuk mendapatkan nilai-nilai
yang bersesuaian di t.


\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Sebagai contoh, mari kita cari semua kuadrat dari bilangan 1 sampai 1000 yang
bersisa 5 modulo 11 dan bersisa 3 modulo 13.


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

EMT tidak sepenuhnya efektif untuk perhitungan bilangan bulat. EMT menggunakan
floating point presisi ganda secara internal. Namun, sering kali ini sangat berguna.


Kita dapat memeriksa keprimaan. Mari kita cari tahu berapa banyak bilangan kuadrat
ditambah 1 yang merupakan bilangan prima.


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

Fungsi nonzeros() hanya bekerja untuk vektor. Untuk matriks, ada mnonzeros().


\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 

Fungsi ini mengembalikan indeks elemen-elemen yang tidak nol.


\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

Indeks-indeks ini dapat digunakan untuk mengubah elemen-elemen menjadi suatu nilai.


\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

Fungsi mset() juga dapat mengisi elemen-elemen pada indeks tersebut dengan entri
dari matriks lain.


\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

Dan dimungkinkan pula mengambil elemen-elemen tersebut dalam bentuk vektor.


\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

Fungsi lain yang berguna adalah extrema, yang mengembalikan nilai minimum dan
maksimum pada setiap baris matriks beserta posisinya.


\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

Kita dapat menggunakannya untuk mengambil nilai maksimum pada setiap baris.


\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

Ini, tentu saja, sama dengan fungsi max().


\>max(A)'


    [0.765761,  0.952814,  0.548138]

Tetapi dengan mget(), kita dapat mengambil indeks dan menggunakan informasi ini
untuk mengambil elemen pada posisi yang sama dari matriks lain.


\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

# Fungsi Matriks Lainnya (Membangun Matriks)

Untuk membangun matriks, kita dapat menumpuk satu matriks di atas matriks lain. Jika
banyak kolomnya berbeda, matriks yang lebih pendek akan diisi dengan 0.


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

Demikian pula, kita dapat menempelkan matriks ke sisi matriks lain, jika keduanya
memiliki banyak baris yang sama.


\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

Jika banyak barisnya berbeda, matriks yang lebih pendek diisi dengan 0.


Ada satu pengecualian untuk aturan ini. Bilangan real yang ditempelkan pada matriks
akan digunakan sebagai kolom yang seluruhnya berisi bilangan real tersebut.


\>A|1


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             1 
        0.0257573      0.658585      0.629832      0.770895             1 

Matriks juga dapat dibuat dari vektor baris dan vektor kolom.


\>[v;v]


                1             2             3 
                1             2             3 

\>[v',v']


                1             1 
                2             2 
                3             3 

Tujuan utamanya adalah menafsirkan vektor ekspresi untuk vektor kolom.


\>"[x,x^2]"(v')


                1             1 
                2             4 
                3             9 

Untuk mengetahui ukuran A, kita dapat menggunakan fungsi-fungsi berikut.


\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    2
    4
    [2,  4]
    4

Untuk vektor, ada length().


\>length(2:10)


    9

Ada banyak fungsi lain yang menghasilkan matriks.


\>ones(2,2)


                1             1 
                1             1 

Ini juga dapat digunakan dengan satu parameter. Untuk mendapatkan vektor berisi
bilangan selain 1, gunakan cara berikut.


\>ones(5)\*6


    [6,  6,  6,  6,  6]

Matriks bilangan acak juga dapat dibangkitkan dengan random (distribusi seragam)
atau normal (distribusi Gauß).


\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

Berikut fungsi berguna lainnya, yang menyusun ulang elemen-elemen suatu matriks
menjadi matriks lain.


\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


                1             2             3 
                4             5             6 
                7             8             9 

Dengan fungsi berikut, kita dapat menggunakan fungsi ini dan fungsi dup untuk
menulis fungsi rep(), yang mengulang vektor sebanyak n kali.


\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


Mari kita uji.


\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

Fungsi multdup() menggandakan elemen-elemen suatu vektor.


\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

Fungsi flipx() dan flipy() membalik urutan baris atau kolom suatu matriks. Artinya,
fungsi flipx() membalik secara horizontal.


\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

Untuk rotasi, Euler memiliki rotleft() dan rotright().


\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

Fungsi khusus drop(v,i) menghapus elemen-elemen dengan indeks i dari vektor v.


\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

Perhatikan bahwa vektor i pada drop(v,i) merujuk pada indeks elemen di v, bukan
nilai elemennya. Jika Anda ingin menghapus elemen berdasarkan nilainya, Anda perlu
mencari elemen tersebut terlebih dahulu. Fungsi indexof(v,x) dapat digunakan untuk
mencari elemen x dalam vektor v yang terurut.


\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

Seperti yang Anda lihat, tidak masalah menyertakan indeks di luar jangkauan (seperti
0), indeks ganda, atau indeks yang tidak terurut.


\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

Ada beberapa fungsi khusus untuk mengatur diagonal atau membuat matriks diagonal.


Kita mulai dengan matriks identitas.


\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

Kemudian kita atur diagonal bawah (-1) menjadi 1:4.


\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

Perhatikan bahwa kita tidak mengubah matriks A. Kita mendapatkan matriks baru
sebagai hasil setdiag().


Berikut fungsi yang mengembalikan matriks tridiagonal.


\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

Diagonal suatu matriks juga dapat diambil dari matriks tersebut. Sebagai contoh,
kita susun ulang vektor 1:9 menjadi matriks 3x3.


\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

Sekarang kita dapat mengambil diagonalnya.


\>d=getdiag(A,0)


    [1,  5,  9]

Misalnya, kita dapat membagi matriks dengan diagonalnya. Bahasa matriks memastikan
bahwa vektor kolom d diterapkan pada matriks baris demi baris.


\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

# Vektorisasi

Hampir semua fungsi di Euler juga bekerja untuk masukan berupa matriks dan vektor,
selama masuk akal.


Misalnya, fungsi sqrt() menghitung akar kuadrat semua elemen vektor atau matriks.


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

Dengan demikian Anda dapat dengan mudah membuat tabel nilai. Ini salah satu cara
untuk menggambar grafik fungsi (alternatifnya menggunakan ekspresi).


\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan


Dengan ini dan operator titik dua a:delta:b, vektor nilai fungsi dapat dibangkitkan
dengan mudah.


Pada contoh berikut, kita bangkitkan vektor nilai t[i] dengan jarak 0,1 dari -1
sampai 1. Kemudian kita bangkitkan vektor nilai fungsi


\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

EMT memperluas operator untuk skalar, vektor, dan matriks dengan cara yang wajar.


Misalnya, vektor kolom dikali vektor baris diperluas menjadi matriks, jika suatu
operator diterapkan. Pada contoh berikut, v' adalah vektor yang ditranspos (vektor
kolom).


\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

Perhatikan bahwa ini sangat berbeda dari perkalian matriks. Perkalian matriks
dinotasikan dengan titik "." di EMT.


\>(1:5).(1:5)'


    55

Secara default, vektor baris dicetak dalam format yang ringkas.


\>[1,2,3,4]


    [1,  2,  3,  4]

Untuk matriks, operator khusus . menyatakan perkalian matriks, dan A' menyatakan
transpos. Matriks 1x1 dapat digunakan seperti bilangan real.


\>v:=[1,2]; v.v', %^2


    5
    25

Untuk mentranspos matriks, kita gunakan tanda apostrof.


\>v=1:4; v'


                1 
                2 
                3 
                4 

Jadi kita dapat menghitung matriks A dikali vektor b.


\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

Perhatikan bahwa v masih berupa vektor baris. Jadi v'.v berbeda dari v.v'.


\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

v.v' menghitung kuadrat norma v untuk vektor baris v. Hasilnya berupa vektor 1x1,
yang bekerja seperti bilangan real.


\>v.v'


    30

Ada juga fungsi norm (bersama banyak fungsi Aljabar Linear lainnya).


\>norm(v)^2


    30

Operator dan fungsi mengikuti bahasa matriks Euler.


Berikut ringkasan aturannya.


* 
Fungsi yang diterapkan pada vektor atau matriks diterapkan pada setiap elemen.


* 
Operator yang bekerja pada dua matriks berukuran sama diterapkan secara
* berpasangan pada elemen-elemen matriks.


* 
Jika kedua matriks berbeda ukuran, keduanya diperluas dengan cara yang wajar
* sehingga berukuran sama.


Misalnya, nilai skalar dikali vektor mengalikan nilai tersebut dengan setiap elemen
vektor. Atau matriks dikali vektor (dengan *, bukan .) memperluas vektor ke ukuran
matriks dengan menggandakannya.


Berikut kasus sederhana dengan operator ^.


\>[1,2,3]^2


    [1,  4,  9]

Berikut kasus yang lebih rumit. Vektor baris dikali vektor kolom memperluas keduanya
dengan menggandakan.


\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

Perhatikan bahwa hasilkali skalar menggunakan perkalian matriks, bukan *!


\>v.v'


    14

Ada banyak fungsi untuk matriks. Kami berikan daftar singkat. Anda sebaiknya membaca
dokumentasi untuk informasi lebih lanjut tentang perintah-perintah ini.


sum,prod menghitung jumlah dan hasil kali baris
cumsum,cumprod melakukan hal yang sama secara kumulatif
menghitung nilai ekstrem setiap baris
extrema mengembalikan vektor berisi informasi ekstrem
diag(A,i) mengembalikan diagonal ke-i
setdiag(A,i,v) mengatur diagonal ke-i
id(n) matriks identitas
det(A) determinan
charpoly(A) polinomial karakteristik
eigenvalues(A) nilai-nilai eigen


\>v\*v, sum(v\*v), cumsum(v\*v)


    [1,  4,  9]
    14
    [1,  5,  14]

Operator : membangkitkan vektor baris dengan jarak yang sama, dan secara opsional
dengan ukuran langkah tertentu.


\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

Untuk menggabungkan matriks dan vektor, tersedia operator "|" dan "_".


\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

Elemen matriks dirujuk dengan "A[i,j]".


\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6

Untuk vektor baris atau vektor kolom, v[i] adalah elemen ke-i vektor tersebut. Untuk
matriks, ini mengembalikan baris ke-i secara lengkap.


\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

Indeks juga dapat berupa vektor baris berisi indeks. Tanda : menyatakan semua
indeks.


\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

Bentuk singkat untuk : adalah menghilangkan indeks sepenuhnya.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Untuk keperluan vektorisasi, elemen-elemen matriks dapat diakses seolah-olah elemen
vektor.


\>A{4}


    4

Matriks juga dapat diratakan (flatten) menggunakan fungsi redim(). Ini
diimplementasikan pada fungsi flatten().


\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

Untuk menggunakan matriks sebagai tabel, mari kita atur ulang ke format default, dan
hitung tabel nilai sinus dan kosinus. Perhatikan bahwa sudut secara default dalam
radian.


\>defformat; w=0°:45°:360°; w=w'; deg(w)


                0 
               45 
               90 
              135 
              180 
              225 
              270 
              315 
              360 

Sekarang kita tambahkan kolom-kolom ke matriks.


\>M = deg(w)|w|cos(w)|sin(w)


                0             0             1             0 
               45      0.785398      0.707107      0.707107 
               90        1.5708             0             1 
              135       2.35619     -0.707107      0.707107 
              180       3.14159            -1             0 
              225       3.92699     -0.707107     -0.707107 
              270       4.71239             0            -1 
              315       5.49779      0.707107     -0.707107 
              360       6.28319             1             0 

Dengan bahasa matriks, kita dapat membangkitkan beberapa tabel dari beberapa fungsi
sekaligus.


Pada contoh berikut, kita hitung t[j]^i untuk i dari 1 sampai n. Kita mendapatkan
matriks yang setiap barisnya adalah tabel t^i untuk satu nilai i. Artinya, matriks
tersebut memiliki elemen-elemen


Fungsi yang tidak bekerja untuk masukan vektor perlu "divektorisasi". Ini dapat
dilakukan dengan kata kunci "map" pada definisi fungsi. Dengan demikian fungsi akan
dievaluasi untuk setiap elemen parameter vektor.


Integral numerik integrate() hanya bekerja untuk batas interval skalar. Jadi kita
perlu memvektorisasinya.


\>function map f(x) := integrate("x^x",1,x)


Kata kunci "map" memvektorisasi fungsi. Fungsi sekarang akan bekerja untuk vektor
bilangan.


\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

# Submatriks dan Elemen Matriks

Untuk mengakses elemen matriks, gunakan notasi kurung siku.


\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

Kita dapat mengakses satu baris matriks secara lengkap.


\>A[2]


    [4,  5,  6]

Pada vektor baris atau vektor kolom, ini mengembalikan elemen vektor tersebut.


\>v=1:3; v[2]


    2

Untuk memastikan Anda mendapatkan baris pertama dari matriks 1xn maupun mxn,
tentukan semua kolom dengan indeks kedua yang kosong.


\>A[2,]


    [4,  5,  6]

Jika indeks berupa vektor indeks, Euler akan mengembalikan baris-baris matriks yang
bersesuaian.


Di sini kita ingin baris pertama dan kedua dari A.


\>A[[1,2]]


                1             2             3 
                4             5             6 

Kita bahkan dapat mengurutkan ulang A menggunakan vektor indeks. Lebih tepatnya, di
sini kita tidak mengubah A, tetapi menghitung versi A yang sudah diurutkan ulang.


\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

Trik indeks ini juga berlaku untuk kolom.


Contoh ini memilih semua baris A serta kolom kedua dan ketiga.


\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

Sebagai singkatan, ":" menyatakan semua indeks baris atau kolom.


\>A[:,3]


                3 
                6 
                9 

Atau, biarkan indeks pertama kosong.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Kita juga dapat mengambil baris terakhir A.


\>A[-1]


    [7,  8,  9]

Sekarang mari kita ubah elemen-elemen A dengan memberi nilai pada submatriks A. Ini
benar-benar mengubah matriks A yang tersimpan.


\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

Kita juga dapat memberi nilai pada satu baris A.


\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

Kita bahkan dapat memberi nilai pada submatriks jika ukurannya sesuai.


\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

Selain itu, beberapa jalan pintas diperbolehkan.


\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

Peringatan: indeks di luar batas menghasilkan matriks kosong atau pesan galat,
tergantung pengaturan sistem. Defaultnya adalah pesan galat. Namun ingat bahwa
indeks negatif dapat digunakan untuk mengakses elemen matriks dengan menghitung dari
belakang.


\>A[4]


    Row index 4 out of bounds!
    Error in:
    A[4] ...
        ^

# Pengurutan dan Pengacakan

Fungsi sort() mengurutkan vektor baris.


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Sering kali kita perlu mengetahui indeks vektor yang telah terurut terhadap vektor
asalnya. Ini dapat digunakan untuk mengurutkan ulang vektor lain dengan cara yang
sama.


Mari kita acak sebuah vektor.


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

Indeks tersebut memuat urutan yang benar dari v.


\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Ini juga berlaku untuk vektor string.


\>s=["a","d","e","a","aa","e"]


    a
    d
    e
    a
    aa
    e

\>{ss,ind}=sort(s); ss


    a
    a
    aa
    d
    e
    e

Seperti yang Anda lihat, posisi entri ganda agak acak.


\>ind


    [4,  1,  5,  2,  6,  3]

Fungsi unique mengembalikan daftar terurut dari elemen-elemen unik suatu vektor.


\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

Ini juga berlaku untuk vektor string.


\>unique(s)


    a
    aa
    d
    e

# Aljabar Linear

EMT memiliki banyak fungsi untuk menyelesaikan sistem linear, sistem jarang
(sparse), atau masalah regresi.


Untuk sistem linear Ax=b, Anda dapat menggunakan algoritma Gauss, matriks invers,
atau fit linear. Operator A\b menggunakan versi algoritma Gauss.


\>A=[1,2;3,4]; b=[5;6]; A\\b


               -4 
              4.5 

Sebagai contoh lain, kita bangkitkan matriks 200x200 dan jumlah baris-barisnya.
Kemudian kita selesaikan Ax=b menggunakan matriks invers. Kita ukur galatnya sebagai
deviasi maksimal semua elemen dari 1, yang tentu saja merupakan penyelesaian yang
benar.


\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      8.790745908981989e-13 

Jika sistem tidak memiliki penyelesaian, fit linear meminimalkan norma galat Ax-b.


\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Determinan matriks ini adalah 0.


\>det(A)


    0

# Matriks Simbolik

Maxima memiliki matriks simbolik. Tentu saja, Maxima dapat digunakan untuk masalah
aljabar linear sederhana seperti ini. Kita dapat mendefinisikan matriks untuk Euler
dan Maxima dengan &amp;:=, kemudian menggunakannya dalam ekspresi simbolik. Bentuk [...]
yang biasa untuk mendefinisikan matriks dapat digunakan di Euler untuk
mendefinisikan matriks simbolik.


\>A &= [a,1,1;1,a,1;1,1,a]; $A


$$\begin{pmatrix}a & 1 & 1 \\ 1 & a & 1 \\ 1 & 1 & a \\ \end{pmatrix}$$\>$&det(A), $&factor(%)


$$a\,\left(a^2-1\right)-2\,a+2$$$$\left(a-1\right)^2\,\left(a+2\right)$$\>$&invert(A) with a=0


$$\begin{pmatrix}-\frac{1}{2} & \frac{1}{2} & \frac{1}{2} \\ \frac{1
 }{2} & -\frac{1}{2} & \frac{1}{2} \\ \frac{1}{2} & \frac{1}{2} & -
 \frac{1}{2} \\ \end{pmatrix}$$\>A &= [1,a;b,2]; $A


$$\begin{pmatrix}1 & a \\ b & 2 \\ \end{pmatrix}$$Seperti semua variabel simbolik, matriks-matriks ini dapat digunakan dalam ekspresi
simbolik lainnya.


\>$&det(A-x\*ident(2)), $&solve(%,x)


$$\left(1-x\right)\,\left(2-x\right)-a\,b$$$$\left[ x=\frac{3-\sqrt{4\,a\,b+1}}{2} , x=\frac{\sqrt{4\,a\,b+1}+3
 }{2} \right] $$Nilai eigen juga dapat dihitung secara otomatis. Hasilnya berupa vektor yang berisi
dua vektor: nilai-nilai eigen dan multiplisitasnya.


\>$&eigenvalues([a,1;1,a])


$$\left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right]  \right] $$Untuk mengambil vektor eigen tertentu diperlukan pengindeksan yang cermat.


\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


$$\left[ \left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right] 
  \right]  , \left[ \left[ \left[ 1 , -1 \right]  \right]  , \left[ 
 \left[ 1 , 1 \right]  \right]  \right]  \right] $$    
                                   [1, - 1]
    

Matriks simbolik dapat dievaluasi secara numerik di Euler seperti ekspresi simbolik
lainnya.


\>A(a=4,b=5)


                1             4 
                5             2 

Dalam ekspresi simbolik, gunakan with.


\>$&A with [a=4,b=5]


$$\begin{pmatrix}1 & 4 \\ 5 & 2 \\ \end{pmatrix}$$Akses ke baris matriks simbolik bekerja seperti pada matriks numerik.


\>$&A[1]


$$\left[ 1 , a \right] $$Ekspresi simbolik dapat memuat penugasan. Dan itu mengubah matriks A.


\>&A[1,1]:=t+1; $&A


$$\begin{pmatrix}t+1 & a \\ b & 2 \\ \end{pmatrix}$$Ada fungsi-fungsi simbolik di Maxima untuk membuat vektor dan matriks. Untuk itu,
lihat dokumentasi Maxima atau tutorial tentang Maxima di EMT.


\>v &= makelist(1/(i+j),i,1,3); $v


$$\left[ \frac{1}{j+1} , \frac{1}{j+2} , \frac{1}{j+3} \right] $$\>B &:= [1,2;3,4]; $B, $&invert(B)


$$\begin{pmatrix}1 & 2 \\ 3 & 4 \\ \end{pmatrix}$$$$\begin{pmatrix}-2 & 1 \\ \frac{3}{2} & -\frac{1}{2} \\ 
 \end{pmatrix}$$Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi lebih lanjut
tentang Maxima, lihat pengantar Maxima.


\>$&invert(B)()


               -2             1 
              1.5          -0.5 

Euler juga memiliki fungsi xinv() yang andal, yang berusaha lebih keras dan
mendapatkan hasil yang lebih eksak.


Perhatikan bahwa dengan &amp;:=, matriks B didefinisikan sebagai simbolik dalam ekspresi
simbolik dan sebagai numerik dalam ekspresi numerik. Jadi kita dapat menggunakannya
di sini.


\>longest B.xinv(B)


                          1                       0 
                          0                       1 

Misalnya, nilai eigen A dapat dihitung secara numerik.


\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    [16.1168,  -1.11684,  0]

Atau secara simbolik. Lihat tutorial tentang Maxima untuk keterangan lebih lanjut.


\>$&eigenvalues(@A)


$$\left[ \left[ \frac{15-3\,\sqrt{33}}{2} , \frac{3\,\sqrt{33}+15}{2}
  , 0 \right]  , \left[ 1 , 1 , 1 \right]  \right] $$# Nilai Numerik dalam Ekspresi Simbolik

Ekspresi simbolik hanyalah string yang memuat ekspresi. Jika kita ingin
mendefinisikan nilai untuk ekspresi simbolik sekaligus ekspresi numerik, kita harus
menggunakan "&amp;:=".


\>A &:= [1,pi;4,5]


                1       3.14159 
                4             5 

Masih ada perbedaan antara bentuk numerik dan bentuk simbolik. Ketika matriks
dipindahkan ke bentuk simbolik, hampiran pecahan untuk bilangan real akan digunakan.


\>$&A


$$\begin{pmatrix}1 & \frac{1146408}{364913} \\ 4 & 5 \\ \end{pmatrix}$$Untuk menghindari hal ini, ada fungsi "mxmset(variabel)".


\>mxmset(A); $&A


$$\begin{pmatrix}1 & 3.141592653589793 \\ 4 & 5 \\ \end{pmatrix}$$Maxima juga dapat menghitung dengan bilangan floating point, bahkan dengan bilangan
floating besar (big float) 32 digit. Namun evaluasinya jauh lebih lambat.


\>$&bfloat(sqrt(2)), $&float(sqrt(2))


$$1.4142135623730950488016887242097_B \times 10^{0}$$$$1.414213562373095$$Presisi bilangan floating besar dapat diubah.


\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

Variabel numerik dapat digunakan dalam ekspresi simbolik apa pun menggunakan "@var".


Perhatikan bahwa ini hanya diperlukan jika variabel didefinisikan dengan ":=" atau
"=" sebagai variabel numerik.


\>B:=[1,pi;3,4]; $&det(@B)


$$-5.424777960769379$$# Demo - Suku Bunga

Di bawah ini, kita menggunakan Euler Math Toolbox (EMT) untuk menghitung suku bunga.
Kita lakukan secara numerik dan simbolik untuk menunjukkan bagaimana Euler dapat
digunakan untuk menyelesaikan masalah kehidupan nyata.


Misalkan Anda memiliki modal awal 5000 (katakanlah dalam dolar).


\>K=5000


    5000

Sekarang kita asumsikan suku bunga 3% per tahun. Mari kita tambahkan satu kali bunga
sederhana dan hitung hasilnya.


\>K\*1.03


    5150

Euler juga memahami sintaks berikut.


\>K+K\*3%


    5150

Tetapi lebih mudah menggunakan faktor


\>q=1+3%, K\*q


    1.03
    5150

Untuk 10 tahun, kita cukup mengalikan faktor-faktornya dan mendapatkan nilai akhir
dengan bunga majemuk.


\>K\*q^10


    6719.58189672

Untuk keperluan kita, format dapat diatur menjadi 2 digit di belakang titik desimal.


\>format(12,2); K\*q^10


        6719.58 

Mari kita cetak hasil yang dibulatkan 2 digit dalam kalimat lengkap.


\>"Starting from " + K + "$ you get " + round(K\*q^10,2) + "$."


    Starting from 5000$ you get 6719.58$.

Bagaimana jika kita ingin mengetahui hasil antara dari tahun ke-1 sampai tahun ke-9?
Untuk ini, bahasa matriks Euler sangat membantu. Anda tidak perlu menulis
perulangan, cukup masukkan


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Bagaimana keajaiban ini bekerja? Pertama, ekspresi 0:10 menghasilkan vektor bilangan
bulat.


\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Kemudian semua operator dan fungsi di Euler dapat diterapkan pada vektor elemen demi
elemen. Jadi


\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

adalah vektor faktor q^0 sampai q^10. Vektor ini dikalikan dengan K, dan kita
mendapatkan vektor nilai.


\>VK=K\*q^(0:10);


Tentu saja, cara realistis untuk menghitung bunga ini adalah membulatkan ke sen
terdekat setiap tahun. Mari kita tambahkan fungsi untuk itu.


\>function oneyear (K) := round(K\*q,2)


Mari kita bandingkan kedua hasil, dengan dan tanpa pembulatan.


\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Sekarang tidak ada rumus sederhana untuk tahun ke-n, dan kita harus melakukan
perulangan sepanjang tahun. Euler menyediakan banyak solusi untuk ini.


Cara termudah adalah fungsi iterate, yang mengiterasi suatu fungsi sebanyak beberapa
kali.


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Kita dapat mencetaknya dengan cara yang ramah, menggunakan format kita dengan tempat
desimal tetap.


\>VKr'


        5000.00 
        5150.00 
        5304.50 
        5463.64 
        5627.55 
        5796.38 
        5970.27 
        6149.38 
        6333.86 
        6523.88 
        6719.60 

Untuk mengambil elemen tertentu dari vektor, kita gunakan indeks dalam kurung siku.


\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

Yang mengejutkan, kita juga dapat menggunakan vektor indeks. Ingat bahwa 1:3
menghasilkan vektor [1,2,3].


Mari kita bandingkan elemen terakhir dari nilai yang dibulatkan dengan nilai penuh.


\>VKr[-1], VK[-1]


        6719.60 
        6719.58 

Selisihnya sangat kecil.


# Menyelesaikan Persamaan

Sekarang kita ambil fungsi yang lebih lanjut, yang menambahkan sejumlah uang
tertentu setiap tahun.


\>function onepay (K) := K\*q+R


Kita tidak perlu menentukan q atau R pada definisi fungsi. Hanya ketika menjalankan
perintah, kita harus mendefinisikan nilai-nilai tersebut. Kita pilih R=200.


\>R=200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5350.00     5710.50     6081.82     ...

Bagaimana jika kita mengambil jumlah yang sama setiap tahun?


\>R=-200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Kita lihat bahwa uangnya berkurang. Jelas, jika kita hanya mendapat bunga 150 pada
tahun pertama, tetapi mengambil 200, kita kehilangan uang setiap tahun.


Bagaimana kita menentukan berapa tahun uang tersebut akan bertahan? Kita harus
menulis perulangan untuk ini. Cara termudah adalah mengiterasi cukup lama.


\>VKR=iterate("onepay",5000,50)


    Real 1 x 51 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Dengan bahasa matriks, kita dapat menentukan nilai negatif pertama dengan cara
berikut.


\>min(nonzeros(VKR<0))


          48.00 

Alasannya, nonzeros(VKR&lt;0) mengembalikan vektor indeks i di mana VKR[i]&lt;0, dan min
menghitung indeks minimal.


Karena vektor selalu dimulai dengan indeks 1, jawabannya adalah 47 tahun.


Fungsi iterate() memiliki satu trik lagi. Fungsi ini dapat menerima kondisi akhir
sebagai argumen. Kemudian fungsi akan mengembalikan nilai dan banyaknya iterasi.


\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


         -19.83 
          47.00 

Mari kita coba menjawab pertanyaan yang lebih ambigu. Misalkan kita tahu bahwa
nilainya 0 setelah 50 tahun. Berapakah suku bunganya?


Ini adalah pertanyaan yang hanya dapat dijawab secara numerik. Di bawah, kita akan
menurunkan rumus-rumus yang diperlukan. Kemudian Anda akan melihat bahwa tidak ada
rumus mudah untuk suku bunga. Tetapi untuk sekarang, kita menargetkan penyelesaian
numerik.


Langkah pertama adalah mendefinisikan fungsi yang melakukan iterasi sebanyak n kali.
Kita tambahkan semua parameter ke fungsi ini.


\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]


Iterasinya sama seperti di atas


Tetapi kita tidak lagi menggunakan nilai global R dalam ekspresi kita. Fungsi
seperti iterate() memiliki trik khusus di Euler. Anda dapat meneruskan nilai
variabel dalam ekspresi sebagai parameter titik koma. Dalam kasus ini P dan R.


Selain itu, kita hanya tertarik pada nilai terakhir. Jadi kita ambil indeks [-1].


Mari kita coba uji.


\>f(5000,-200,3,47)


         -19.83 

Sekarang kita dapat menyelesaikan masalah kita.


\>solve("f(5000,-200,x,50)",3)


           3.15 

Rutin solve menyelesaikan ekspresi=0 untuk variabel x. Jawabannya adalah 3,15% per
tahun. Kita ambil nilai awal 3% untuk algoritma. Fungsi solve() selalu memerlukan
nilai awal.


Kita dapat menggunakan fungsi yang sama untuk menyelesaikan pertanyaan berikut:
berapa banyak yang dapat kita ambil per tahun sehingga modal awal habis setelah 20
tahun dengan suku bunga 3% per tahun.


\>solve("f(5000,x,3,20)",-200)


        -336.08 

Perhatikan bahwa Anda tidak dapat menyelesaikan untuk banyaknya tahun, karena fungsi
kita mengasumsikan n bilangan bulat.


## Penyelesaian Simbolik Masalah Suku Bunga

Kita dapat menggunakan bagian simbolik Euler untuk mempelajari masalah ini. Pertama
kita definisikan fungsi onepay() secara simbolik.


\>function op(K) &= K\*q+R; $&op(K)


$$R+q\,K$$Sekarang kita dapat mengiterasinya.


\>$&op(op(op(op(K)))), $&expand(%)


$$q\,\left(q\,\left(q\,\left(R+q\,K\right)+R\right)+R\right)+R$$$$q^3\,R+q^2\,R+q\,R+R+q^4\,K$$Kita melihat suatu pola. Setelah n periode kita mendapatkan


Rumus tersebut adalah rumus jumlah deret geometri, yang dikenal oleh Maxima.


\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


$$\sum_{k=0}^{n-1}{q^{k}}=\frac{q^{n}-1}{q-1}$$Ini agak rumit. Jumlah dievaluasi dengan flag "simpsum" untuk menyederhanakannya
menjadi hasil bagi.


Mari kita buat fungsi untuk ini.


\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K
 \,\left(\frac{P}{100}+1\right)^{n}$$Fungsi ini melakukan hal yang sama seperti fungsi f kita sebelumnya. Tetapi lebih
efisien.


\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


         -19.82504734650985 
         -19.82504734652684 

Sekarang kita dapat menggunakannya untuk menanyakan waktu n. Kapan modal kita habis?
Tebakan awal kita adalah 30 tahun.


\>solve("fs(5000,-330,3,x)",30)


          20.51 

Jawaban ini mengatakan bahwa nilainya akan negatif setelah 21 tahun.


Kita juga dapat menggunakan sisi simbolik Euler untuk menghitung rumus-rumus
pembayaran.


Misalkan kita mendapat pinjaman K, dan membayar n kali angsuran R (mulai setelah
tahun pertama) dengan sisa utang Kn (pada saat pembayaran terakhir). Rumusnya jelas


\>equ &= fs(K,R,P,n)=Kn; $&equ


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K
 \,\left(\frac{P}{100}+1\right)^{n}={\it Kn}$$Biasanya rumus ini diberikan dalam bentuk


\>equ &= (equ with P=100\*i); $&equ


$$\frac{\left(\left(i+1\right)^{n}-1\right)\,R}{i}+\left(i+1\right)^{
 n}\,K={\it Kn}$$Kita dapat menyelesaikan untuk besar angsuran R secara simbolik.


\>$&solve(equ,R)


$$\left[ R=\frac{i\,{\it Kn}-i\,\left(i+1\right)^{n}\,K}{\left(i+1
 \right)^{n}-1} \right] $$Seperti yang Anda lihat dari rumus, fungsi ini menghasilkan galat floating point
untuk i=0. Namun Euler tetap menggambarkannya.


Tentu saja, kita memiliki limit berikut.


\>$&limit(R(5000,0,x,10),x,0)


$$\lim_{x\rightarrow 0}{R\left(5000 , 0 , x , 10\right)}$$Jelas, tanpa bunga kita harus membayar kembali 10 angsuran sebesar 500.


Persamaan tersebut juga dapat diselesaikan untuk n. Tampilannya lebih bagus jika
kita terapkan penyederhanaan.


\>fn &= solve(equ,n) | ratsimp; $&fn


$$\left[ n=\frac{\log \left(\frac{R+i\,{\it Kn}}{R+i\,K}\right)}{
 \log \left(i+1\right)} \right] $$# Catatan Tambahan: Uraian Materi, Grafik, dan Latihan Soal Aljabar

Bagian ini ditambahkan setelah seluruh catatan terjemahan di atas. Isinya: (1)
uraian materi (teori) singkat, (2) contoh penyelesaian soal dan penggambaran grafik
dengan EMT, dan (3) penjelasan hasilnya. Soal-soal diambil dari file latihan Aljabar
(Bab R sampai Bab 4), sebagian besar dari soal yang diblok, masing-masing 5 soal
untuk setiap tipe. Jalankan setiap baris perintah dengan ENTER agar hasilnya muncul;
angka hasil yang tertulis pada teks penjelasan telah diperiksa secara terpisah.


Catatan: perintah Maxima yang diawali dengan $&amp; menampilkan hasil dalam format
LaTeX. Satuan sudut default adalah radian. Variabel yang dipakai pada fungsi
simbolik sebaiknya tidak bentrok dengan definisi sebelumnya di notebook ini.


# 1. Eksponen Bulat dan Notasi Ilmiah

Uraian materi. Untuk bilangan real a dan b yang tidak nol serta bilangan bulat m dan
n berlaku sifat-sifat eksponen berikut:


Notasi ilmiah menuliskan bilangan sebagai m × 10n dengan 1 &lt;= m &lt; 10 dan n bilangan
bulat. Di EMT, bilangan seperti 4.2e7 berarti 4,2× 107. Urutan operasi: kurung,
pangkat, kali/bagi (dari kiri ke kanan), lalu tambah/kurang.


## Soal 1 (Latihan R.2, soal 49)

Sederhanakan, tanpa eksponen negatif:


\>$&ratsimp(((24\*a^10\*b^(-8)\*c^7)/(12\*a^6\*b^(-3)\*c^5))^(-5))


$$\frac{b^{25}}{32\,a^{20}\,c^{10}}$$Penjelasan: bagian dalam kurung menjadi 2a4b?5c². Jika dipangkatkan -5 diperoleh
2?5a?²°b²5c?¹°, yaitu b²5/(32a²°c¹°). Itulah hasil yang ditampilkan Maxima.


## Soal 2 (Latihan R.2, soal 50)

\>$&ratsimp(((125\*p^12\*q^(-14)\*r^22)/(25\*p^8\*q^6\*r^(-15)))^(-4))


$$\frac{q^{80}}{625\,p^{16}\,r^{148}}$$Penjelasan: bagian dalam kurung menjadi 5p4q?²°r³7; dipangkatkan -4 menghasilkan
q8°/(625 p¹6r¹48).


## Soal 3 (Latihan R.2, soal 71)

Hitung dan tuliskan dalam notasi ilmiah:


\>longest 4.2e7\*3.2e-2


                    1344000 

Penjelasan: 4,2· 3,2=13,44 dan 107·10?²=105, sehingga hasilnya 13,44×105=1,344×106
(EMT mencetak 1344000).


## Soal 4 (Latihan R.2, soal 75)

\>longest 6.4e-7/8.0e6


                      8e-14 

Penjelasan: 6,4/8,0=0,8 dan 10?7/106=10?¹³, jadi hasilnya 0,8×10?¹³=8×10?¹4.


## Soal 5 (Latihan R.2, soal 90)

\>$&2^6\*2^(-3)/2^10/2^(-8)


$$2$$Penjelasan: dihitung dari kiri ke kanan, eksponennya menjadi 6-3-10+8=1, sehingga
hasilnya 2¹=2.


# 2. Bunga Majemuk dan Tabungan Berkala

Uraian materi. Jika modal P diinvestasikan dengan suku bunga tahunan r yang
dimajemukkan n kali per tahun, maka setelah t tahun nilainya adalah


Pada rencana tabungan dengan setoran bulanan P, jumlah tabungan setelah t tahun
adalah


## Soal 6 (Latihan R.2, soal 93)

Uang $3225 diinvestasikan dengan bunga 3,1% yang dimajemukkan setiap semester.
Berapa saldo setelah 4 tahun?


\>format(12,2); 3225\*(1+0.031/2)^(2\*4)


        3647.28 

Penjelasan: dengan n=2 dan t=4 diperoleh pangkat 8. Hasilnya sekitar $3647,28.


## Soal 7 (Latihan R.2, soal 99)

Sue dan Richard ingin dana kuliah $120.000 setelah 18 tahun dengan bunga 3% (majemuk
bulanan). Berapa setoran bulanannya? Dari rumus S, P = S dibagi suku pembagi di
atas.


\>r=0.03/12; 120000/(((1+r)^(12\*18)-1)/r)


         419.67 

Penjelasan: setoran bulanannya sekitar $419,67.


## Latihan pelengkap (Latihan R.2, soal 100)

Lamont ingin memiliki $200.000 pada usia 70 jika mulai menabung pada usia 30 dengan
bunga 4,5% (majemuk bulanan), jadi t=40 tahun.


\>r=0.045/12; 200000/(((1+r)^(12\*40)-1)/r)


         149.13 

Penjelasan: setoran bulanan sekitar $149,13. Perhatikan bahwa waktu yang lebih
panjang membuat setoran jauh lebih kecil.


# 3. Faktorisasi Polinomial

Uraian materi. Faktorisasi adalah menuliskan polinomial sebagai hasil kali
faktor-faktor yang lebih sederhana. Rumus yang sering dipakai:


Selain itu dipakai faktor persekutuan terbesar, pengelompokan suku, dan pemisalan
(substitusi) untuk bentuk kuadrat tersembunyi. Perintah Maxima factor() melakukannya
secara eksak.


## Soal 8 (Latihan R.4, soal 79)

\>$&factor(x^3-4\*x^2+5\*x-20)


$$\left(x-4\right)\,\left(x^2+5\right)$$Penjelasan: dengan pengelompokan, x²(x-4)+5(x-4)=(x-4)(x²+5).


## Soal 9 (Latihan R.4, soal 80)

\>$&factor(z^3+3\*z^2-3\*z-9)


$$\left(z+3\right)\,\left(z^2-3\right)$$Penjelasan: z²(z+3)-3(z+3)=(z+3)(z²-3). Faktor z²-3 tidak dapat difaktorkan lagi
atas bilangan rasional.


## Soal 10 (Latihan R.4, soal 81)

\>$&factor(8\*x^2-32)


$$8\,\left(x-2\right)\,\left(x+2\right)$$Penjelasan: faktor persekutuan 8, lalu selisih kuadrat: 8(x²-4)=8(x-2)(x+2).


## Soal 11 (Latihan R.4, soal 106)

\>$&factor(24\*a^2\*x^4-375\*a^8\*x)


$$3\,a^2\,x\,\left(2\,x-5\,a^2\right)\,\left(4\,x^2+10\,a^2\,x+25\,a^
 4\right)$$Penjelasan: faktor persekutuan 3a²x menyisakan 8x³-125a6, yaitu selisih pangkat tiga
(2x)³-(5a²)³. Hasilnya 3a²x(2x-5a²)(4x²+10a²x+25a4).


## Soal 12 (Latihan R.4, soal 118)

\>$&factor(x^4-37\*x^2+36)


$$\left(x-6\right)\,\left(x-1\right)\,\left(x+1\right)\,\left(x+6
 \right)$$Penjelasan: misalkan u=x², maka u²-37u+36=(u-1)(u-36). Jadi
(x²-1)(x²-36)=(x-1)(x+1)(x-6)(x+6).


# 4. Persamaan Kuadrat dan Grafiknya

Uraian materi. Persamaan kuadrat ax²+bx+c=0 (a?0) mempunyai penyelesaian


Nilai D=b²-4ac disebut diskriminan. Jika D&gt;0 ada dua akar real berbeda, jika D=0 ada
satu akar real kembar, dan jika D&lt;0 ada dua akar kompleks sekawan. Grafik y=ax²+bx+c
berupa parabola, dan akar-akar real adalah titik potongnya dengan sumbu-x.


\>$&solve(a\*x^2+b\*x+c=0,x)


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,
 a\,c}-b}{2\,a} \right] $$## Soal 13 (Latihan 3.2, soal 37)

\>$&solve(x^2-2\*x=15,x)


$$\left[ x=-3 , x=5 \right] $$Penjelasan: bentuk standarnya x²-2x-15=(x-5)(x+3)=0, sehingga x=5 atau x=-3.


## Soal 14 (Latihan 3.2, soal 38)

\>$&solve(x^2+4\*x=5,x)


$$\left[ x=-5 , x=1 \right] $$Penjelasan: x²+4x-5=(x+5)(x-1)=0, sehingga x=-5 atau x=1.


## Soal 15 (Latihan 3.2, soal 39)

\>$&solve(5\*m^2+3\*m=2,m)


$$\left[ m=\frac{2}{5} , m=-1 \right] $$Penjelasan: 5m²+3m-2=(5m-2)(m+1)=0, sehingga m=2/5 atau m=-1. Diskriminannya 49,
kuadrat sempurna, sehingga akarnya rasional.


## Soal 16 (Latihan 3.2, soal 40)

\>$&solve(2\*y^2-3\*y-2=0,y)


$$\left[ y=-\frac{1}{2} , y=2 \right] $$Penjelasan: 2y²-3y-2=(2y+1)(y-2)=0, sehingga y=-1/2 atau y=2.


## Soal 17 (Latihan 3.2, soal 43)

\>$&solve(x^2+x+2=0,x)


$$\left[ x=\frac{-\sqrt{7}\,i-1}{2} , x=\frac{\sqrt{7}\,i-1}{2}
  \right] $$\>$&1^2-4\*1\*2


$$-7$$Penjelasan: diskriminannya 1-8=-7&lt;0, sehingga akarnya kompleks: x=(-1± i\sqrt7)/(2).
Grafik parabola tidak memotong sumbu-x, seperti terlihat di bawah.


\>plot2d("x^2+x+2",-3,2,grid=1)


## Grafik: akar sebagai titik potong sumbu-x

Fungsi f(x)=5x²+3x-2 dari Soal 15 memotong sumbu-x di x=-1 dan x=0,4 (titik merah).


\>plot2d("5\*x^2+3\*x-2",-2,1.5,grid=1); plot2d([-1,0.4],[0,0],\>points,\>add,color=red):


![images/TugasApkom3&4Nirmala%20Eka%20Rasti25030630101-123.png](images/TugasApkom3&4Nirmala%20Eka%20Rasti25030630101-123.png)

Penjelasan grafik: parabola membuka ke atas karena a=5&gt;0. Titik puncak terletak di
x=-b/(2a)=-0,3, tepat di tengah kedua akar. Nilai fungsi negatif di antara kedua
akar, dan positif di luarnya; fakta ini dipakai pada pertidaksamaan kuadrat.


## Grafik tambahan (Latihan 3.2, soal 64 dan 65)

Fungsi f(x)=x²-x-2 mempunyai nol -1 dan 2, sedangkan g(x)=x²-3x-3 mempunyai nol
eksak (3±v21)/(2)˜ -0,791 dan 3,791.


\>$&solve(x^2-x-2=0,x), $&solve(x^2-3\*x-3=0,x), $&float(%)


$$\left[ x=2 , x=-1 \right] $$$$\left[ x=\frac{3-\sqrt{21}}{2} , x=\frac{\sqrt{21}+3}{2} \right] $$$$\left[ x=-0.7912878474779199 , x=3.79128784747792 \right] $$\>plot2d(["x^2-x-2","x^2-3\*x-3"],-2,4,grid=1):


![images/TugasApkom3&4Nirmala%20Eka%20Rasti25030630101-127.png](images/TugasApkom3&4Nirmala%20Eka%20Rasti25030630101-127.png)

# 5. Persamaan yang Dapat Dijadikan Bentuk Kuadrat

Uraian materi. Persamaan berderajat empat berbentuk ax4+bx²+c=0 diselesaikan dengan
pemisalan u=x², sehingga menjadi persamaan kuadrat dalam u. Setelah u diperoleh,
selesaikan x²=u (nilai u negatif memberi akar imajiner).


## Soal 18 (Latihan 3.2, soal 79)

\>$&solve(u^2-3\*u+2=0,u), $&solve(x^4-3\*x^2+2=0,x)


$$\left[ u=1 , u=2 \right] $$$$\left[ x=-\sqrt{2} , x=\sqrt{2} , x=-1 , x=1 \right] $$Penjelasan: u=1 atau u=2, sehingga x=±1 atau x=±\sqrt2 (empat akar real).


## Soal 19 (Latihan 3.2, soal 81)

\>$&solve(x^4+3\*x^2-10=0,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} , x=-\sqrt{5}\,i , x=\sqrt{5}\,i
  \right] $$Penjelasan: (u+5)(u-2)=0, sehingga u=2 atau u=-5. Akarnya x=±\sqrt2 dan x=± i\sqrt5
(dua real, dua imajiner).


## Soal 20 (Latihan 3.2, soal 82)

\>$&solve(x^4-8\*x^2-9=0,x)


$$\left[ x=-i , x=i , x=-3 , x=3 \right] $$Penjelasan: (u-9)(u+1)=0, sehingga x=±3 dan x=± i.


## Soal 21 (Latihan 3.2, soal 83)

\>$&solve(y^4+4\*y^2-5=0,y)


$$\left[ y=-1 , y=1 , y=-\sqrt{5}\,i , y=\sqrt{5}\,i \right] $$Penjelasan: (u+5)(u-1)=0, sehingga y=±1 dan y=± i\sqrt5.


## Soal 22 (Latihan 3.2, soal 84)

\>$&solve(y^4-15\*y^2-16=0,y)


$$\left[ y=-i , y=i , y=-4 , y=4 \right] $$Penjelasan: (u-16)(u+1)=0, sehingga y=±4 dan y=± i.


Grafik: akar real adalah titik potong sumbu-x. Pada y=x4-3x²+2 terdapat empat titik
potong, sedangkan pada y=x4+3x²-10 hanya dua.


\>plot2d(["x^4-3\*x^2+2","x^4+3\*x^2-10"],-2.5,2.5,-12,6,grid=1):


![images/TugasApkom3&4Nirmala%20Eka%20Rasti25030630101-134.png](images/TugasApkom3&4Nirmala%20Eka%20Rasti25030630101-134.png)

# 6. Bilangan Kompleks

Uraian materi. Satuan imajiner i memenuhi i²=-1, dan v(-a)=i\sqrt a untuk a&gt;0.
Bilangan kompleks berbentuk a+bi. Penjumlahan dan pengurangan dilakukan pada bagian
real dan imajiner secara terpisah. Pembagian dilakukan dengan mengalikan penyebut
dan pembilang dengan sekawan (konjugat) penyebut. Di EMT/Maxima satuan imajiner
ditulis I (dicetak sebagai %i atau i).


## Soal 23 (Latihan 3.1, soal 11)

\>$&(-5+3\*I)+(7+8\*I)


$$11\,i+2$$Penjelasan: bagian real -5+7=2 dan bagian imajiner 3+8=11, jadi 2+11i.


## Soal 24 (Latihan 3.1, soal 21)

\>$&(10+7\*I)-(5+3\*I)


$$4\,i+5$$Penjelasan: 10-5=5 dan 7-3=4, jadi 5+4i.


## Soal 25 (Latihan 3.1, soal 27)

\>$&(-5+2\*I)-(-4-3\*I)


$$5\,i-1$$Penjelasan: -5+4=-1 dan 2+3=5, jadi -1+5i.


## Soal 26 (Latihan 3.1, soal 29)

\>$&(4-9\*I)-(2+3\*I)


$$2-12\,i$$Penjelasan: 4-2=2 dan -9-3=-12, jadi 2-12i.


## Soal 27 (Latihan 3.1, soal 31)

\>$&sqrt(-4)\*sqrt(-36)


$$-12$$Penjelasan: v(-4)=2i dan v(-36)=6i, sehingga hasilnya 12i²=-12. Perhatikan bahwa
hasil ini bukan v144=12; sifat \sqrt a\sqrt b=v(ab) hanya berlaku untuk a,b tidak
negatif.


## Contoh pembagian (Contoh 6 pada Subbab 3.1)

\>$&rectform((2-5\*I)/(1-6\*I))


$$\frac{7\,i}{37}+\frac{32}{37}$$Penjelasan: kalikan dengan (1+6i)/(1+6i). Pembilang menjadi 32+7i dan penyebut 37,
sehingga hasilnya (32)/(37)+(7)/(37)i.


# 7. Persamaan Rasional dan Persamaan Radikal

Uraian materi. Persamaan rasional diselesaikan dengan mengalikan kedua ruas dengan
KPK penyebut (dengan syarat penyebut tidak nol), lalu menyelesaikan persamaan yang
dihasilkan. Persamaan radikal diselesaikan dengan mengisolasi akar, mengkuadratkan
kedua ruas, lalu WAJIB memeriksa semua penyelesaian pada persamaan asal karena
pengkuadratan dapat memunculkan akar asing (extraneous).


## Soal 28 (Latihan 3.4, soal 3)

\>$&solve((x+2)/4-(x-1)/5=15,x)


$$\left[ x=286 \right] $$Penjelasan: dikalikan 20 menjadi 5(x+2)-4(x-1)=300, yaitu x+14=300, sehingga x=286.


## Soal 29 (Latihan 3.4, soal 5)

\>$&solve(1/2+2/x=1/3+3/x,x)


$$\left[ x=6 \right] $$Penjelasan: \frac12-\frac13=\frac3x-\frac2x, yaitu \frac16=\frac1x, sehingga x=6.


## Soal 30 (Latihan 3.4, soal 7)

\>$&solve(5/(3\*x+2)=3/(2\*x),x)


$$\left[ x=6 \right] $$Penjelasan: kali silang 10x=9x+6, sehingga x=6. Syarat x?0 dan x?-2/3 terpenuhi.


## Soal 31 (Latihan 3.4, soal 8)

\>$&solve(2/(x-1)=3/(x+2),x)


$$\left[ x=7 \right] $$Penjelasan: 2(x+2)=3(x-1) menghasilkan x=7.


## Soal 32 (Latihan 3.4, soal 9)

\>$&solve(x+6/x=5,x)


$$\left[ x=3 , x=2 \right] $$Penjelasan: dikalikan x menjadi x²-5x+6=0, yaitu (x-2)(x-3)=0; akarnya x=2 dan x=3.


## Soal 33 (Latihan 3.4, soal 44)

\>$&solve(sqrt(x-4)+1=5,x)


$$\left[ x=20 \right] $$Penjelasan: v(x-4)=4, jadi x-4=16 dan x=20.


## Soal 34 (Latihan 3.4, soal 53)

\>$&solve((x-2)^2=x+4,x)


$$\left[ x=0 , x=5 \right] $$\>fx &= sqrt(x+4)+2-x; fx(0), fx(5)


           4.00 
           0.00 

Penjelasan: setelah mengisolasi akar, v(x+4)=x-2 dan dikuadratkan menjadi x²-5x=0,
sehingga x=0 atau x=5. Pemeriksaan: fx(5)=0 (benar), tetapi fx(0)=4 (bukan 0). Jadi
x=0 adalah akar asing, dan penyelesaiannya hanya x=5.


## Soal 35 (Latihan 3.4, soal 57)

\>$&solve((x+1)^2=x+7,x)


$$\left[ x=-3 , x=2 \right] $$\>gx &= sqrt(x+7)-(x+1); gx(2), gx(-3)


           0.00 
           4.00 

Penjelasan: x²+x-6=0 menghasilkan x=2 atau x=-3. Untuk x=2, \sqrt9=3 benar. Untuk
x=-3, \sqrt4=2?-2, jadi x=-3 asing. Penyelesaiannya x=2.


## Soal 36 (Latihan 3.4, soal 60)

\>$&solve(2\*x+5=(x-5)^2,x)


$$\left[ x=10 , x=2 \right] $$\>hx &= sqrt(2\*x+5)-(x-5); hx(2), hx(10)


           6.00 
           0.00 

Penjelasan: x²-12x+20=0 menghasilkan x=2 atau x=10. hx(10)=0 (benar), sedangkan
hx(2)=6 (asing). Penyelesaiannya x=10.


## Soal 37 (Latihan 3.4, soal 72)

\>solve("sqrt(x+7)+sqrt(x+16)-9",5)


           9.00 

Penjelasan: dengan nilai awal 5, solve() numerik menemukan x=9 (pada soal
variabelnya y). Pemeriksaan: v16+v25=4+5=9. Dengan cara aljabar, isolasi satu akar
lalu kuadratkan dua kali.


\>plot2d("sqrt(x+7)+sqrt(x+16)",-7,20,grid=1); plot2d("9",-7,20,\>add,color=red):


![images/TugasApkom3&4Nirmala%20Eka%20Rasti25030630101-150.png](images/TugasApkom3&4Nirmala%20Eka%20Rasti25030630101-150.png)

Penjelasan grafik: kurva memotong garis y=9 tepat satu kali, di x=9.


# 8. Persamaan dan Pertidaksamaan Nilai Mutlak

Uraian materi. Nilai mutlak |x| adalah jarak x dari 0. Untuk c&gt;0 berlaku |u|=c ? u=c
atau u=-c; |u|&lt;c ? -c&lt;u&lt;c; dan |u|&gt;c ? u&lt;-c atau u&gt;c. Jika c&lt;0, persamaan |u|=c
tidak mempunyai penyelesaian.


## Soal 38 (Latihan 3.5, soal 13)

\>$&solve(abs(x-1)=4,x)


$$\left[ \left| x-1\right| =4 \right] $$Penjelasan: x-1=4 atau x-1=-4, sehingga x=5 atau x=-3.


## Soal 39 (Latihan 3.5, soal 17)

\>$&solve(abs(3\*x+2)=1,x)


$$\left[ \left| 3\,x+2\right| =1 \right] $$Penjelasan: 3x+2=±1, sehingga x=-1/3 atau x=-1.


## Soal 40 (Latihan 3.5, soal 25)

\>$&solve(abs(3\*x+1)-4=-1,x)


$$\left[ \left| 3\,x+1\right| =3 \right] $$Penjelasan: |3x+1|=3, sehingga 3x+1=3 atau 3x+1=-3; x=2/3 atau x=-4/3.


## Soal 41 (Latihan 3.5, soal 29)

\>$&solve(12-abs(x+6)=5,x)


$$\left[ \left| x+6\right| =7 \right] $$Penjelasan: |x+6|=7, sehingga x=1 atau x=-13.


## Soal 42 (Latihan 3.5, soal 45 dan 47)

\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([abs(x+8)<9],[x])


$$\left[ -17<x , x<1 \right] $$\>$&fourier\_elim([abs(x+8)\>=9],[x])


$$\left[ x=1 \right] \lor \left[ x=-17 \right] \lor \left[ x<-17
  \right] \lor \left[ 1<x \right] $$Penjelasan: |x+8|&lt;9 berarti -17&lt;x&lt;1, yaitu selang (-17,1). Kebalikannya |x+8|=9
berarti x=-17 atau x=1, yaitu (-8,-17]?[1,8).


\>plot2d("abs(x+8)",-25,9,grid=1); plot2d("9",-25,9,\>add,color=red):


![images/TugasApkom3&4Nirmala%20Eka%20Rasti25030630101-157.png](images/TugasApkom3&4Nirmala%20Eka%20Rasti25030630101-157.png)

Penjelasan grafik: bagian kurva V yang berada di bawah garis y=9 adalah penyelesaian
|x+8|&lt;9, yaitu x di antara -17 dan 1; bagian yang berada di atas garis merupakan
penyelesaian |x+8|&gt;9.


# 9. Polinomial: Pembagian Sintetik, Teorema Sisa, dan Teorema Faktor

Uraian materi. Pembagian sintetik adalah cara ringkas membagi polinomial P(x) dengan
x-c (metode Horner): koefisien teratas diturunkan, lalu setiap koefisien berikutnya
ditambah c dikali hasil sebelumnya. Hasil terakhir adalah sisa. Teorema sisa: sisa
pembagian P(x) oleh x-c sama dengan P(c). Teorema faktor: x-c faktor P(x) jika dan
hanya jika P(c)=0.


Berikut fungsi sintetik(p,c) yang menerapkan metode tersebut pada vektor koefisien p
(dari pangkat tertinggi). Elemen terakhir hasilnya adalah sisa, dan elemen-elemen
sebelumnya adalah koefisien hasil bagi.


\>function sintetik (p,c)


      q=p;
      for i=2 to cols(p);
        q[i]=p[i]+c*q[i-1];
      end;
      return q;
    endfunction
</pre>
## Soal 43 (Latihan 4.3, soal 11)

\>sintetik([2,7,0,1,-12],-3)


           2.00        1.00       -3.00       10.00      -42.00 

\>$&divide(2\*x^4+7\*x^3+x-12,x+3,x)


$$\left[ 2\,x^3+x^2-3\,x+10 , -42 \right] $$Penjelasan: karena pembagi x+3=x-(-3), maka c=-3 (koefisien x² nol harus ditulis 0).
Hasil [2, 1, -3, 10, -42] berarti hasil bagi 2x³+x²-3x+10 dengan sisa -42. Perintah
divide() Maxima memberi hasil yang sama.


## Soal 44 (Latihan 4.3, soal 12)

\>sintetik([1,-7,13,3],2)


           1.00       -5.00        3.00        9.00 

\>$&divide(x^3-7\*x^2+13\*x+3,x-2,x)


$$\left[ x^2-5\,x+3 , 9 \right] $$Penjelasan: hasil [1, -5, 3, 9], yaitu hasil bagi x²-5x+3 dan sisa 9.


## Soal 45 (Latihan 4.3, soal 13)

\>sintetik([1,-2,0,-8],-2)


           1.00       -4.00        8.00      -24.00 

\>$&divide(x^3-2\*x^2-8,x+2,x)


$$\left[ x^2-4\,x+8 , -24 \right] $$Penjelasan: hasil [1, -4, 8, -24], yaitu hasil bagi x²-4x+8 dan sisa -24.


## Soal 46 (Latihan 4.3, soal 14)

\>sintetik([1,0,-3,10],2)


           1.00        2.00        1.00       12.00 

\>$&divide(x^3-3\*x+10,x-2,x)


$$\left[ x^2+2\,x+1 , 12 \right] $$Penjelasan: hasil [1, 2, 1, 12], yaitu hasil bagi x²+2x+1=(x+1)² dan sisa 12.


## Soal 47 (Latihan 4.3, soal 15)

\>sintetik([3,-1,4,-10],-1)


           3.00       -4.00        8.00      -18.00 

\>$&divide(3\*x^3-x^2+4\*x-10,x+1,x)


$$\left[ 3\,x^2-4\,x+8 , -18 \right] $$Penjelasan: hasil [3, -4, 8, -18], yaitu hasil bagi 3x²-4x+8 dan sisa -18.


## Teorema sisa dan faktor (Latihan 4.3, soal 23)

\>function P3(x) &= x^3-6\*x^2+11\*x-6; P3(1), P3(-2), P3(3)


           0.00 
         -60.00 
           0.00 

\>$&factor(P3(x))


$$\left(x-3\right)\,\left(x-2\right)\,\left(x-1\right)$$Penjelasan: f(1)=0 dan f(3)=0, sehingga x-1 dan x-3 adalah faktor (teorema faktor),
sedangkan f(-2)=-60 adalah sisa pembagian oleh x+2. Faktorisasi lengkapnya
(x-1)(x-2)(x-3), sehingga grafik memotong sumbu-x di 1, 2, dan 3.


\>plot2d("x^3-6\*x^2+11\*x-6",0,4,grid=1); plot2d([1,2,3],[0,0,0],\>points,\>add,color=red):


![images/TugasApkom3&4Nirmala%20Eka%20Rasti25030630101-164.png](images/TugasApkom3&4Nirmala%20Eka%20Rasti25030630101-164.png)

Penjelasan grafik: kurva kubik melewati ketiga titik merah. Derajat ganjil dengan
koefisien utama positif membuat kurva turun di kiri dan naik di kanan.


# 10. Ringkasan dan Catatan Penutup

Ringkasan perintah EMT/Maxima yang dipakai pada bagian tambahan: factor() untuk
faktorisasi, expand() untuk menjabarkan, ratsimp() untuk menyederhanakan bentuk
pecahan dan eksponen, solve() untuk persamaan dan sistem persamaan (simbolik),
solve("ekspresi",nilai awal) untuk penyelesaian numerik, divide() untuk pembagian
polinomial, fourier_elim() untuk pertidaksamaan, rectform() untuk bentuk a+bi, serta
plot2d() untuk grafik.


Catatan penting: (1) selalu periksa penyelesaian persamaan radikal dan rasional pada
persamaan asal; (2) nilai diskriminan menentukan jenis akar dan banyaknya titik
potong grafik dengan sumbu-x; (3) hasil numerik EMT berupa hampiran desimal (sekitar
12 digit), sedangkan hasil simbolik Maxima bersifat eksak.


{% endraw %}
