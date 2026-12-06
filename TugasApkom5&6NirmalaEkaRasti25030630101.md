{% raw %}
# Menggambar Grafik 2D dengan EMT
Notebook ini menjelaskan cara menggambar berbagai kurva dan grafik 2D dengan software
EMT (Euler Math Toolbox). EMT menyediakan fungsi plot2d() untuk menggambar berbagai
kurva dan grafik dua dimensi (2D). Catatan ini disusun sebagai terjemahan dan pengembangan
dari notebook EMT4Plot2D, dilengkapi uraian teori, contoh soal, dan penjelasan hasil.


Cara memakai: tekan ENTER pada setiap baris perintah yang diawali tanda "&gt;" untuk
melihat hasilnya. Ubah nilai parameter lalu tekan ENTER lagi untuk melihat perubahannya.


# Plot Dasar

Ada fungsi-fungsi dasar untuk menggambar. Pertama, ada koordinat layar yang selalu
berkisar dari 0 sampai 1024 pada setiap sumbu, baik layar berbentuk persegi maupun tidak.
Kedua, ada koordinat plot yang dapat diatur dengan setplot(). Pemetaan antara kedua
koordinat bergantung pada jendela plot saat ini. Misalnya, shrinkwindow() bawaan menyisakan
ruang untuk label sumbu dan judul plot.


Pada contoh berikut kita menggambar beberapa garis acak dengan warna acak.


\>clg; // bersihkan layar

\>window(0,0,1024,1024); // gunakan seluruh jendela

\>setplot(0,1,0,1); // atur koordinat plot

\>hold on; // mulai mode menimpa (overwrite)

\>n=100; X=random(n,2); Y=random(n,2); // titik-titik acak

\>colors=rgb(random(n),random(n),random(n)); // warna acak

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // gambar garis

\>hold off; // akhiri mode menimpa

\>insimg; // sisipkan gambar ke notebook


![images/TugasApkom5&6NirmalaEkaRasti25030630101-001.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-001.png)

\>reset;


Grafik perlu "ditahan" (hold) karena perintah plot() akan menghapus jendela plot.
Untuk menghapus semua pengaturan, gunakan reset().


Untuk menampilkan gambar di notebook, perintah plot2d() dapat diakhiri dengan titik dua
(:). Cara lain: akhiri dengan titik koma (;) lalu panggil insimg().


Contoh lain: plot sebagai inset (sisipan) di dalam plot lain. Caranya dengan menentukan
jendela plot yang lebih kecil. Jendela ini tidak menyediakan ruang untuk label sumbu di
luarnya, sehingga perlu margin tambahan. Jendela penuh disimpan dan dikembalikan, dan plot
utama ditahan saat inset digambar.


\>plot2d("x^3-x"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-002.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-002.png)

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-003.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-003.png)

\>hold off;

\>window(ow);


Plot dengan beberapa gambar sekaligus dapat dibuat dengan cara serupa, yaitu dengan
fungsi figure().


## Aspek Plot

Plot bawaan memakai jendela persegi. Rasio ini dapat diubah dengan aspect(). Jangan lupa
mengembalikannya setelah selesai. Rasio juga dapat diatur lewat menu "Set Aspect".


\>aspect(2); // rasio panjang : lebar = 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-004.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-004.png)

\>aspect();

\>reset;


Fungsi reset() mengembalikan semua pengaturan awal, termasuk rasio aspek.


# Plot 2D di Euler

EMT Math Toolbox dapat menggambar plot 2D untuk data maupun fungsi dengan fungsi plot2d.
Selain itu, plot dapat dibuat di Maxima memakai Gnuplot atau di Python memakai Matplotlib.


Euler dapat menggambar plot 2D dari:
- ekspresi,
- fungsi, variabel, atau kurva parametrik,
- vektor nilai x-y,
- awan titik pada bidang,
- kurva implisit dengan level atau daerah level,
- fungsi kompleks.


Gaya plot meliputi berbagai gaya garis dan titik, plot batang, dan plot berarsir.


Teori singkat: grafik fungsi y=f(x) adalah himpunan semua titik (x,f(x)) pada bidang
Cartesius untuk x di daerah asal fungsi. EMT menghitung f di banyak titik x lalu
menghubungkan titik-titiknya dengan garis lurus kecil.


# Plot Ekspresi atau Variabel

Satu ekspresi dalam "x" (misalnya "4*x^2") atau nama fungsi (misalnya "f") menghasilkan
grafik fungsi tersebut. Contoh paling dasar memakai rentang bawaan dan menyesuaikan
rentang y agar grafik tampak utuh.


Catatan: jika baris perintah diakhiri titik dua ":", plot disisipkan ke jendela teks.
Jika tidak, tekan TAB untuk melihat plot bila jendela plot tertutup.


\>plot2d("x^2"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-005.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-005.png)

\>aspect(1.5); plot2d("x^3-x"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-006.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-006.png)

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // gambar setinggi 30 baris


![images/TugasApkom5&6NirmalaEkaRasti25030630101-007.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-007.png)

Dari contoh sebelumnya terlihat bahwa sumbu X bawaan berkisar dari -2 sampai 2. Untuk
mengubah rentang X dan Y, tambahkan batas-batas di belakang ekspresi. Parameter rentang:
- a,b: rentang x (bawaan -2,2)
- c,d: rentang y (bawaan: menyesuaikan nilai fungsi)
- r: alternatif berupa radius di sekitar pusat plot
- cx,cy: koordinat pusat plot (bawaan 0,0)


\>plot2d("x^3-x",-1,2):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-008.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-008.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // sin(x) pada interval [-2pi, 2pi]


![images/TugasApkom5&6NirmalaEkaRasti25030630101-009.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-009.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-010.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-010.png)

Alternatif tanda titik dua adalah insimg(baris), yang menyisipkan plot setinggi sekian
baris teks. Plot dapat ditampilkan di jendela terpisah yang bisa diubah ukurannya atau di
jendela notebook. Jika plot tersembunyi, tekan tombol TAB.


Untuk membagi jendela menjadi beberapa plot, gunakan figure(). Pada contoh, x^1 sampai x^4
digambar pada 4 bagian jendela. figure(0) mengembalikan jendela bawaan.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-011.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-011.png)

Pada plot2d() tersedia berbagai gaya grid dengan grid=x. Gaya grid=0 (tanpa grid dan
bingkai) tidak ditampilkan pada gambar ringkasan berikut.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-012.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-012.png)

Jika argumen plot2d() berupa ekspresi diikuti empat bilangan, keempatnya adalah rentang
x dan y. Alternatifnya, a, b, c, d diberikan sebagai parameter bernama (a=... dst.).
Contoh berikut mengubah gaya grid, menambah label, dan memakai label vertikal untuk sumbu y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-013.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-013.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-014.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-014.png)

Gambar yang disisipkan ke jendela teks disimpan di folder yang sama dengan notebook,
bawaannya pada subfolder "images", dan dipakai juga saat ekspor HTML. Gambar dapat
disalin dengan Ctrl-C atau diekspor lewat menu File.


Fungsi atau ekspresi pada plot2d dievaluasi secara adaptif. Agar lebih cepat, matikan
mode adaptif dengan &lt;adaptive dan tentukan jumlah subinterval dengan n=... Ini hanya
perlu pada kasus yang jarang.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-015.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-015.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-016.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-016.png)

Perhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0. Fungsi plot2d menangkap galat ini dan
mulai menggambar begitu fungsi terdefinisi. Hal ini berlaku untuk semua fungsi yang
menghasilkan NAN di luar daerah asalnya.


\>plot2d("log(x)",-0.1,2):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-017.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-017.png)

Parameter square=true (atau &gt;square) memilih rentang y secara otomatis agar jendela plot
berbentuk persegi.


\>plot2d("x^3-x",\>square):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-018.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-018.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


![images/TugasApkom5&6NirmalaEkaRasti25030630101-019.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-019.png)

Jika label sumbu y memerlukan ruang lebih, panggil shrinkwindow() dengan parameter
smaller, atau beri nilai positif pada "smaller" di plot2d().


\>plot2d("gamma(x)",1,10,yl="nilai y",smaller=6,<vertical):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-020.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-020.png)

Ekspresi simbolik juga dapat dipakai karena disimpan sebagai string ekspresi biasa.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-021.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-021.png)

\>a:=5.6; expr &= exp(-a\*x^2)/a; // definisikan ekspresi

\>plot2d(expr,-2,2): // plot dari -2 sampai 2


![images/TugasApkom5&6NirmalaEkaRasti25030630101-022.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-022.png)

\>plot2d(expr,r=1,thickness=2): // persegi di sekitar (0,0)


![images/TugasApkom5&6NirmalaEkaRasti25030630101-023.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-023.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // tambah plot turunan


![images/TugasApkom5&6NirmalaEkaRasti25030630101-024.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-024.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // dalam persegi panjang


![images/TugasApkom5&6NirmalaEkaRasti25030630101-025.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-025.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // jaga agar tetap persegi


![images/TugasApkom5&6NirmalaEkaRasti25030630101-026.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-026.png)

\>plot2d("x^2",0,1,steps=1,color=red,n=10):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-027.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-027.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-028.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-028.png)

Penjelasan: steps=1 dan steps=2 menggambar fungsi sebagai fungsi tangga. Kedua tangga
(merah dan biru) mengapit kurva x^2 sehingga dapat dipakai untuk menggambarkan jumlah
Riemann atas dan bawah pada materi integral.


# Fungsi dengan Satu Parameter

Fungsi plot paling penting untuk plot bidang adalah plot2d(). Fungsi ini ditulis dalam
bahasa Euler pada berkas "plot.e" yang dimuat saat program dimulai.


Seperti biasa di EMT, untuk fungsi yang bekerja pada fungsi atau ekspresi lain, parameter
tambahan (selain x) yang bukan variabel global dapat diteruskan dengan parameter titik
koma atau dengan koleksi pemanggilan (call collection).


\>function f(x,a) := x^2/a+a\*x^2-x; // definisikan fungsi

\>a=0.3; plot2d("f",0,1;a): // plot dengan a=0.3


![images/TugasApkom5&6NirmalaEkaRasti25030630101-029.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-029.png)

\>plot2d("f",0,1;0.4): // plot dengan a=0.4


![images/TugasApkom5&6NirmalaEkaRasti25030630101-030.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-030.png)

\>plot2d({{"f",0.2}},0,1): // plot dengan a=0.2


![images/TugasApkom5&6NirmalaEkaRasti25030630101-031.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-031.png)

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot dengan b=0.1


![images/TugasApkom5&6NirmalaEkaRasti25030630101-032.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-032.png)

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-033.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-033.png)

Ringkasan bentuk yang diterima plot2d:
- ekspresi atau ekspresi simbolik dalam x,
- fungsi atau fungsi simbolik dengan nama berupa string "f",
- fungsi simbolik cukup dengan namanya f.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-034.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-034.png)

Untuk ekspresi atau ekspresi simbolik, nama variabelnya saja sudah cukup.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-035.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-035.png)

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-036.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-036.png)

Pilihan gaya garis:
- style="...": pilih dari "-", "--", "-.", ".", ".-.", "-.-".
- color: warna (lihat di bawah).
- thickness: ketebalan, bawaan 1.


Warna dapat dipilih dari warna bawaan atau sebagai warna RGB:
- 0..15: indeks warna bawaan,
- konstanta warna: white, black, red, green, blue, cyan, olive, lightgray, gray,
  darkgray, orange, lightgreen, turquoise, lightblue, lightorange, yellow,
- rgb(merah,hijau,biru): parameter berupa bilangan real di [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-037.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-037.png)

Tampilan warna bawaan EMT:


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-038.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-038.png)

Warna apa pun dapat dipakai:


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-039.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-039.png)

# Menggambar Beberapa Kurva pada Bidang Koordinat yang Sama

Beberapa fungsi dapat digambar dalam satu jendela dengan beberapa cara. Salah satunya
memakai &gt;add pada setiap pemanggilan plot2d kecuali yang pertama.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-040.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-040.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-041.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-041.png)

Salah satu kegunaan &gt;add adalah menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-042.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-042.png)

Berikut titik potong ditambahkan beserta label (posisi "cl" = center left) dan judul.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Demo Titik Potong");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-043.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-043.png)

Pada demo berikut kita menggambar sinc(x)=sin(x)/x beserta ekspansi Taylor orde 8 dan 16
yang dihitung dengan Maxima. Tiga pemanggilan plot2d dipakai; yang kedua dan ketiga
memakai &gt;add sehingga mengikuti rentang sebelumnya. Kotak label menjelaskan fungsinya.


\>$taylor(sin(x)/x,x,0,4)


$$\frac{x^4}{120}-\frac{x^2}{6}+1$$\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-045.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-045.png)

Penjelasan: semakin tinggi orde Taylor, semakin lebar interval di sekitar x=0 yang
hampir berimpit dengan sinc(x); di luar interval itu, polinomial menyimpang tajam.


Contoh berikut menghasilkan polinomial Bernstein.


\>plot2d("(1-x)^10",0,1); // gambar fungsi pertama

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


![images/TugasApkom5&6NirmalaEkaRasti25030630101-046.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-046.png)

Cara kedua: memakai pasangan matriks nilai x dan matriks nilai y berukuran sama. Kita
membuat matriks dengan satu polinomial Bernstein pada setiap baris, cukup memakai
vektor kolom i. (Lihat pengantar bahasa matriks untuk rinciannya.)


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n skalar, k vektor kolom

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y menjadi matriks

\>plot2d(x,y):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-047.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-047.png)

Parameter color dapat berupa vektor; setiap warna dipakai untuk satu baris matriks.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-048.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-048.png)

Cara lain: vektor ekspresi (string). Array warna, array gaya, dan array ketebalan
dengan panjang yang sama dapat dipakai.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-049.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-049.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vektor ekspresi


![images/TugasApkom5&6NirmalaEkaRasti25030630101-050.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-050.png)

Vektor seperti itu dapat diperoleh dari Maxima dengan makelist() dan mxm2str().


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // buat daftar


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // vektor string dari vektor simbolik


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // plot fungsi-fungsinya


![images/TugasApkom5&6NirmalaEkaRasti25030630101-051.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-051.png)

Alternatif lain adalah bahasa matriks Euler. Jika suatu ekspresi menghasilkan matriks
fungsi (satu fungsi per baris), semuanya digambar dalam satu plot. Untuk itu gunakan
vektor parameter berbentuk vektor kolom.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-052.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-052.png)

Ekspresi dan fungsi satu baris dapat melihat variabel global. Jika variabel global tidak
bisa dipakai, gunakan fungsi dengan parameter tambahan dan teruskan sebagai parameter
titik koma. Letakkan semua parameter bernama di akhir perintah plot2d. Pada contoh,
a=5 diteruskan ke fungsi f yang digambar dari -10 sampai 10.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-053.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-053.png)

Alternatif: koleksi dengan nama fungsi dan semua parameter tambahan (call collection),
cara yang disarankan untuk meneruskan argumen ke fungsi yang menjadi argumen fungsi lain.


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


![images/TugasApkom5&6NirmalaEkaRasti25030630101-054.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-054.png)

Hasil yang sama dengan bahasa matriks: setiap baris matriks f(x,a) adalah satu fungsi,
dan warna dapat diatur per baris.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-055.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-055.png)

## Label Teks

Hiasan sederhana dapat berupa:
- judul dengan title="...",
- label sumbu x dan y dengan xl="...", yl="...",
- label teks lain dengan label("...",x,y).
Perintah label menaruh teks pada koordinat plot (x,y) dan dapat menerima argumen posisi.


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-056.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-056.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Maks",E,expr(E),pos="lc"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-057.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-057.png)

Ada juga labelbox() yang menampilkan fungsi dan teks; ia menerima vektor string dan
warna, satu butir untuk setiap fungsi.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["fungsi","turunan"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-058.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-058.png)

Kotak berlabuh di kanan atas secara bawaan; &gt;left menjangkarkannya di kiri atas. Posisi
jangkar adalah sudut kanan atas kotak, dinyatakan sebagai pecahan ukuran jendela grafik.
Lebar ditentukan otomatis. Untuk plot titik, tambahkan &gt;points.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomial",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-059.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-059.png)

Gaya plot ini juga tersedia di statplot(). Seperti plot2d(), warna dapat diatur per baris.


\>statplot(1:10,random(2,10),color=[red,blue]):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-060.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-060.png)

Fungsi serupa adalah textbox(). Lebarnya bawaan sebesar baris teks terpanjang, tetapi
dapat diatur sendiri.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Contoh osilasi teredam}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-061.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-061.png)

Label, judul, kotak label, dan teks lain dapat memuat string Unicode.


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-062.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-062.png)

Label pada sumbu x dan y dapat dibuat vertikal.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-063.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-063.png)

## LaTeX

Rumus LaTeX juga dapat digambar jika sistem LaTeX terpasang (disarankan MiKTeX). Jalur ke
program "latex" dan "dvipng" harus ada di path sistem, atau LaTeX diatur di menu opsi.
Parsing LaTeX lambat. Untuk plot animasi, panggil latex() sekali sebelum loop lalu pakai
hasilnya (gambar dalam matriks RGB).


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Fungsi $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-064.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-064.png)

Sering kita menginginkan jarak tak seragam dan label teks pada sumbu x. Caranya: buat
plot kosong berbingkai dengan grid=4, lalu tambahkan grid dengan ygrid() dan xgrid().
Di sini tiga string LaTeX dipakai sebagai label sumbu x lewat xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-065.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-065.png)

Fungsi bercabang juga dapat dipakai. Kata kunci "map" membuat fungsi bekerja pada vektor.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-066.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-066.png)

## Interaksi Pengguna

Saat menggambar fungsi atau ekspresi, parameter &gt;user memungkinkan pengguna memperbesar
dan menggeser plot dengan tombol kursor atau mouse:
- zoom dengan + atau -,
- geser dengan tombol kursor,
- pilih jendela plot dengan mouse,
- tombol spasi mengembalikan tampilan awal,
- tekan Enter untuk keluar.
Untuk plot data, &gt;user hanya menunggu penekanan tombol.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Tekan sembarang tombol!"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-067.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-067.png)

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- atau tombol kursor (Enter untuk keluar)"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-068.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-068.png)

Berikut cara interaksi yang lebih lanjut. Fungsi mousedrag() menunggu peristiwa mouse
atau keyboard, sedangkan dragpoints() memakainya agar pengguna dapat menyeret titik pada
plot. Kita interpolasi 5 titik dengan polinomial, pada area plot tetap.


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Seret satu titik, atau tekan spasi atau Enter!");
    endfunction
</pre>
\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-069.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-069.png)

Fungsi dragvalues() menggambar fungsi yang bergantung pada vektor parameter dan memberi
slider interaktif. Diperlukan nama parameter, nilai awal, dan matriks rentang nx2.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);

\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Seret nilai-nilai ini:",hcolor=black):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-070.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-070.png)

Nilai yang diseret dapat dibatasi ke bilangan bulat. Contoh: polinomial Taylor derajat n
untuk kosinus, dengan n bervariasi 0 sampai 20 dalam 20 langkah.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Polinomial Taylor derajat "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
\>nd=dragvalues("plotf","derajat",2,[0,20],20,y=0.8, ...  
\>      heading="Seret nilainya:"); ...  
\>   plotf(nd):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-071.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-071.png)

Demonstrasi sederhana: pengguna menggambar di atas jendela plot dan meninggalkan jejak titik.


\>function dragtest ...


      plot2d(none,r=1,title="Seret dengan mouse, atau tekan sembarang tombol!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


## Gaya Plot 2D

Secara bawaan EMT menghitung tanda sumbu otomatis dan memberi label. Hal ini dapat diubah
dengan parameter grid. Gaya sumbu dan label dapat dimodifikasi, dan label serta judul
dapat ditambah manual. Untuk kembali ke bawaan, gunakan reset().


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // tanpa grid, bingkai, sumbu

\> figure(2); plot2d("x^3-x",grid=1); ... // sumbu x-y

\> figure(3); plot2d("x^3-x",grid=2); ... // tanda bawaan

\> figure(4); plot2d("x^3-x",grid=3); ... // sumbu x-y dengan label di dalam

\> figure(5); plot2d("x^3-x",grid=4); ... // tanpa tanda, hanya label

\> figure(6); plot2d("x^3-x",grid=5); ... // bawaan, tanpa margin

\> figure(7); plot2d("x^3-x",grid=6); ... // hanya sumbu

\> figure(8); plot2d("x^3-x",grid=7); ... // hanya sumbu, tanda pada sumbu

\> figure(9); plot2d("x^3-x",grid=8); ... // hanya sumbu, tanda lebih rapat

\> figure(10); plot2d("x^3-x",grid=9); ... // bawaan, tanda kecil di dalam

\> figure(11); plot2d("x^3-x",grid=10); ...// tanpa tanda, hanya sumbu

\> figure(0):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-072.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-072.png)

Parameter &lt;frame mematikan bingkai, dan framecolor=blue mewarnai bingkai biru. Jika ingin
tanda sendiri, gunakan style=0 lalu tambahkan semuanya kemudian.


\>aspect(1.5);

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // tambah bingkai dan grid


![images/TugasApkom5&6NirmalaEkaRasti25030630101-073.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-073.png)

Judul plot dan label sumbu:


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // warna teks hitam

\>title(latex("y=e^x")); // judul di atas plot

\>xlabel(latex("x")); // "x" untuk sumbu x

\>ylabel(latex("y"),\>vertical); // "y" vertikal untuk sumbu y

\>label(latex("(0,1)"),0,1,color=blue): // label sebuah titik


![images/TugasApkom5&6NirmalaEkaRasti25030630101-074.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-074.png)

Sumbu dapat digambar terpisah dengan xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-075.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-075.png)

Teks pada plot dibuat dengan label(). "lc" berarti lower center, yaitu posisi label
relatif terhadap koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // hitung titik minimum

\>label("Min. Relatif",x0,f(x0),pos="lc"): // tambah label di sana


![images/TugasApkom5&6NirmalaEkaRasti25030630101-076.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-076.png)

Kotak teks:


\>plot2d(&f(x),-1,1,-2,2); // fungsi

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // turunan

\>labelbox(["f","f'"],["-","--"],[black,red]): // kotak label


![images/TugasApkom5&6NirmalaEkaRasti25030630101-077.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-077.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-078.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-078.png)

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


![images/TugasApkom5&6NirmalaEkaRasti25030630101-079.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-079.png)

Untuk kendali lebih jauh, sumbu x dan y dapat dibuat manual. Perintah fullwindow()
memperluas jendela plot karena label di luar jendela tidak lagi diperlukan. Gunakan
shrinkwindow() atau reset() untuk mengembalikan.


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


![images/TugasApkom5&6NirmalaEkaRasti25030630101-080.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-080.png)

Contoh lain dengan string Unicode dan sumbu di luar area plot.


\>aspect(1.5);

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-081.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-081.png)

# Menggambar Data 2D

Jika x dan y adalah vektor data, data tersebut dipakai sebagai koordinat x dan y sebuah
kurva. Parameter a, b, c, d atau radius r dapat ditentukan, atau jendela plot menyesuaikan
diri dengan data. Alternatifnya, &gt;square menjaga rasio persegi.


Menggambar ekspresi sebenarnya hanyalah singkatan dari plot data. Untuk plot data
diperlukan satu baris atau lebih nilai x dan nilai y. Untuk plot titik pakai &gt;points,
untuk campuran garis dan titik pakai &gt;addpoints.
- Gunakan vektor baris x dan y untuk satu fungsi.
- Matriks x dan y digambar baris demi baris.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-082.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-082.png)

Data juga dapat digambar sebagai titik (points=true). Plot bekerja seperti poligon tetapi
hanya menggambar titik sudutnya.
- style="...": "[]", "&lt;&gt;", "o", ".", "..", "+", "*", "[]#", "&lt;&gt;#", "o#", "..#", "#", "|".
Bila warna berupa vektor, tiap titik mendapat warna berbeda. Parameter &gt;addpoints menambah
titik pada ruas garis.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // garis

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // tambah titik


![images/TugasApkom5&6NirmalaEkaRasti25030630101-083.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-083.png)

\>p=polyfit(xdata,ydata,1); // garis regresi

\>plot2d("polyval(p,x)",\>add,color=red): // tambah garis regresi


![images/TugasApkom5&6NirmalaEkaRasti25030630101-084.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-084.png)

# Menggambar Daerah yang Dibatasi Kurva

Plot data pada dasarnya adalah poligon. Kita dapat menggambar kurva atau kurva berarsir.
- filled=true mengisi plot,
- style="...": "#", "/", "\", "\/",
- fillcolor: warna isian.
Opsi &lt;outline mencegah penggambaran batas untuk semua gaya selain gaya bawaan.


\>t=linspace(0,2pi,1000); // parameter kurva

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) dan y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // gambar kurva

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // isi kurva

\>figure(0):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-085.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-085.png)

Berikut elips berarsir dan dua segi enam berarsir yang dibuat dari kurva tertutup dengan
6 titik dan gaya isian berbeda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-086.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-086.png)

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-087.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-087.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-088.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-088.png)

Contoh lain: segi tujuh dari 7 titik pada lingkaran satuan.


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-089.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-089.png)

Himpunan nilai maksimum empat kondisi linear yang kurang dari atau sama dengan 3, yaitu
A[k].v&lt;=3 untuk semua baris A. Agar sudutnya tajam, n dibuat besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-090.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-090.png)

Inti bahasa matriks adalah kemudahan membuat tabel fungsi.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);


Kini kita punya vektor x dan y. plot2d() dapat menggambarnya sebagai kurva. Kurva ini
dapat diarsir; hasilnya indah karena aturan lilitan (winding rule) pada pengisian.


\>plot2d(x,y,<grid,<frame,\>filled):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-091.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-091.png)

Vektor interval digambar terhadap nilai x sebagai daerah berarsir di antara batas bawah
dan batas atas interval. Berguna untuk galat komputasi maupun galat statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-092.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-092.png)

Jika x terurut dan y vektor interval, plot2d menggambar rentang interval berarsir.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-093.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-093.png)

Daerah nilai suatu fungsi dapat diarsir; level harus berupa matriks 2xn. Baris pertama
adalah batas bawah dan baris kedua batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // definisikan ekspresi f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasApkom5&6NirmalaEkaRasti25030630101-094.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-094.png)

Kita juga dapat mengarsir daerah


\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-095.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-095.png)

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-096.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-096.png)

# Grafik Fungsi Parametrik

Nilai x tidak harus terurut; (x,y) hanya menggambarkan sebuah kurva. Jika x terurut,
kurva tersebut adalah grafik fungsi. Berikut spiral


Diperlukan sangat banyak titik agar tampak mulus, atau fungsi adaptive().


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-097.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-097.png)

Alternatif: dua ekspresi untuk kurva. Berikut kurva yang sama dengan di atas.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-098.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-098.png)

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-099.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-099.png)

Contoh berikutnya, kurva


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-100.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-100.png)

# Menggambar Grafik Bilangan Kompleks

Larik bilangan kompleks juga dapat digambar; titik-titik grid akan dihubungkan. Jika
jumlah garis grid ditentukan pada argumen cgrid (atau vektor 1x2), hanya garis itu yang
tampak. Matriks bilangan kompleks otomatis tergambar sebagai grid pada bidang kompleks.
Berikut citra lingkaran satuan di bawah fungsi eksponensial; cgrid menyembunyikan
sebagian kurva grid.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-101.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-101.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-102.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-102.png)

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-103.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-103.png)

Vektor bilangan kompleks otomatis digambar sebagai kurva pada bidang kompleks dengan
bagian real dan imajiner sebagai koordinat. Contoh berikut menggambar


\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-104.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-104.png)

# Plot Statistika

Banyak fungsi khusus untuk plot statistika. Salah satu yang sering dipakai adalah plot
kolom. Jumlah kumulatif nilai berdistribusi normal 0-1 menghasilkan jalan acak.


\>plot2d(cumsum(randnormal(1,1000))):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-105.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-105.png)

Dua baris menampilkan jalan acak dua dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-106.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-106.png)

\>columnsplot(cumsum(random(10)),style="/",color=blue):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-107.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-107.png)

Plot kolom juga dapat memakai string sebagai label.


\>months=["Jan","Feb","Mar","Apr","Mei","Jun", ...  
\>     "Jul","Agu","Sep","Okt","Nov","Des"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Suhu"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-108.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-108.png)

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-109.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-109.png)

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-110.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-110.png)

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-111.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-111.png)

\>plot2d(normal(1,1000),\>distribution,style="O"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-112.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-112.png)

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-113.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-113.png)

Untuk menggambar distribusi statistik hasil percobaan, gunakan distribution=n.


\>w=randexponential(1,1000); // distribusi eksponensial

\>plot2d(w,\>distribution): // atau distribution=n dengan n interval


![images/TugasApkom5&6NirmalaEkaRasti25030630101-114.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-114.png)

Atau hitung distribusi dari data, lalu gambar dengan &gt;bar atau plot kolom.


\>w=normal(1000); // distribusi normal 0-1

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // batas interval v

\>plot2d(x,y,\>bar):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-115.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-115.png)

\>statplot(1:10,cumsum(random(10)),"b"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-116.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-116.png)

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-117.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-117.png)

Data juga dapat digambar sebagai batang. Di sini x harus terurut dan satu elemen lebih
panjang dari y; batang membentang dari x[i] ke x[i+1] dengan tinggi y[i]. Jika x sama
panjang dengan y, x diperpanjang satu elemen dengan jarak terakhir.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-118.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-118.png)

Data plot batang (bar=1) dan histogram (histogram=1) dapat diberikan eksplisit pada xv
dan yv, atau dihitung dari distribusi empiris xv dengan &gt;distribution (atau
distribution=n). Histogram dihitung otomatis dengan &gt;histogram. Jika &gt;even diberikan,
nilai xv dihitung pada interval bilangan bulat.


\>plot2d(normal(10000),distribution=50):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-119.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-119.png)

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-120.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-120.png)

\>columnsplot(m,k):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-121.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-121.png)

\>plot2d(random(600)\*6,histogram=6):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-122.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-122.png)

\>plot2d(normal(1,1000),distribution=10,style="\\/"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-123.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-123.png)

\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-124.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-124.png)

\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-125.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-125.png)

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-126.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-126.png)

Diagram kotak (boxplot) menunjukkan kuartil distribusi dan pencilan. Menurut definisi,
pencilan adalah data yang melebihi 1,5 kali rentang 50% data tengah.


\>M=normal(5,1000); boxplot(quartiles(M)):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-127.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-127.png)

# Fungsi Implisit

Plot implisit menampilkan garis level penyelesaian f(x,y)=level, dengan level berupa satu
nilai atau vektor nilai. Jika level="auto", akan ada nc garis level yang tersebar merata
antara minimum dan maksimum fungsi. Warna lebih gelap/terang dapat ditambah dengan &gt;hue
untuk menunjukkan nilai fungsi. Untuk fungsi implisit, xv harus berupa fungsi atau
ekspresi dalam x dan y, atau matriks nilai.


Parameter n menentukan kehalusan plot.


\>aspect(1.5);

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-128.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-128.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // definisikan ekspresi f(x,y)

\>plot2d(expr,level=0): // solusi f(x,y)=0


![images/TugasApkom5&6NirmalaEkaRasti25030630101-129.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-129.png)

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // bagus


![images/TugasApkom5&6NirmalaEkaRasti25030630101-130.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-130.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // lebih bagus


![images/TugasApkom5&6NirmalaEkaRasti25030630101-131.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-131.png)

Ini juga berlaku untuk plot data, tetapi rentang label sumbu harus ditentukan.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-132.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-132.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-133.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-133.png)

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-134.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-134.png)

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-135.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-135.png)

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-136.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-136.png)

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-137.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-137.png)

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-138.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-138.png)

Himpunan


dapat diarsir dengan rentang level. Matriks level berukuran 2xn: baris pertama batas
bawah, baris kedua batas atas. Alternatifnya vektor baris biasa untuk level dengan
parameter dl yang memperlebar nilai level menjadi interval.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasApkom5&6NirmalaEkaRasti25030630101-139.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-139.png)

\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-140.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-140.png)

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-141.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-141.png)

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-142.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-142.png)

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-143.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-143.png)

Daerah a &lt;= f(x,y) &lt;= b ditandai dengan level dua baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-144.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-144.png)

Penyelesaian persamaan tertentu, misalnya


\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-145.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-145.png)

\>function starplot1 (v, style="/", color=green, lab=none) ...


      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Di sini tidak ada grid atau tanda sumbu, dan seluruh jendela dipakai. Kita panggil reset
sebelum uji agar pengaturan grafis kembali ke bawaan.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-146.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-146.png)

Kadang kita ingin menggambar sesuatu yang hampir bisa dilakukan plot2d. Fungsi berikut
membuat plot impuls logaritmik; plot2d bisa plot logaritmik tetapi tidak untuk batang impuls.


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-147.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-147.png)

Animasi kurva 2D dengan plot langsung. plot(x,y) menggambar kurva pada jendela plot,
setplot(a,b,c,d) mengatur jendelanya, dan wait(0) memaksa plot tampil.


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan sembarang tombol untuk menghentikan animasi.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Plot Logaritmik

EMT memakai parameter "logplot" untuk skala logaritmik:
- logplot=1: logaritmik pada y,
- logplot=2: logaritmik pada x dan y,
- logplot=3: logaritmik pada x.
Teori: pada skala log, fungsi eksponensial y=C*e^(kx) tampak sebagai garis lurus pada
plot y-log, dan fungsi pangkat y=C*x^p tampak lurus pada plot x-y-log.


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-148.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-148.png)

\>plot2d("exp(x+sin(x))",0,100,logplot=1):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-149.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-149.png)

\>plot2d("exp(x+sin(x))",10,100,logplot=2):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-150.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-150.png)

\>plot2d("gamma(x)",1,10,logplot=1):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-151.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-151.png)

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-152.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-152.png)

Ini juga berlaku untuk plot data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-153.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-153.png)

# Contoh Tambahan: Soal Kalkulus, Aljabar, dan Trigonometri

Bagian ini memuat soal tambahan beserta penyelesaian dengan EMT dan penjelasan hasilnya.
Catatan: kode di bawah disusun dari sintaks yang telah dicontohkan di atas; jalankan
sendiri di EMT dan cocokkan hasilnya dengan penjelasan.


## Soal 1: Parabola dan Titik Puncak (Aljabar)

Teori: grafik fungsi kuadrat y=ax^2+bx+c berbentuk parabola dengan titik puncak
(-b/(2a), -D/(4a)) dan D=b^2-4ac. Parabola terbuka ke atas jika a&gt;0 dan ke bawah jika a&lt;0.
Soal: gambarlah grafik


beserta titik puncak dan titik potong sumbu x.


\>plot2d("x^2-4\*x+3",-1,5,title="y=x^2-4x+3",grid=3); ...  
\>     plot2d([2],[-1],\>points,\>add); ...  
\>     plot2d([1,3],[0,0],\>points,\>add,color=red); ...  
\>     label("Puncak (2,-1)",2,-1,pos="lc"):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-154.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-154.png)

Penjelasan: a=1&gt;0 sehingga parabola terbuka ke atas. Puncaknya (2,-1) karena -b/(2a)=2
dan y(2)=4-8+3=-1. Akar-akarnya x=1 dan x=3 (titik merah) karena (x-1)(x-3)=0.


## Soal 2: Transformasi Grafik Sinus (Trigonometri)

Teori: grafik y=A sin(B(x-C))+D memiliki amplitudo |A|, periode 2*pi/|B|, pergeseran
fase C, dan pergeseran vertikal D.
Soal: bandingkan


\>plot2d("sin(x)",0,2pi,color=black,title="Perbandingan Sinus"); ...  
\>     plot2d("2\*sin(2\*x)",\>add,color=red,style="--"); ...  
\>     labelbox(["sin(x)","2 sin(2x)"],styles=["-","--"],colors=[black,red]):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-155.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-155.png)

Penjelasan: kurva merah beramplitudo 2 (dua kali lebih tinggi) dan berperiode pi (dua
kali lebih rapat) dibanding kurva sinus biasa yang beramplitudo 1 dan berperiode 2*pi.


## Soal 3: Garis Singgung dan Turunan (Kalkulus)

Teori: garis singgung kurva y=f(x) di x=a adalah y=f(a)+f'(a)(x-a).
Soal: gambarlah kurva dan garis singgungnya di x=1 untuk


Di sini f'(x)=3x^2-3, f(1)=-2, f'(1)=0, sehingga garis singgungnya y=-2.


\>function f(x) &= x^3-3\*x;

\>plot2d(f,-2.5,2.5,title="Kurva dan garis singgung di x=1"); ...  
\>     plot2d("-2",\>add,color=red,style="--"); ...  
\>     plot2d([1],[-2],\>points,\>add,color=red):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-156.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-156.png)

Penjelasan: di x=1 gradien kurva nol sehingga garis singgungnya mendatar (y=-2). Titik
(1,-2) adalah minimum relatif kurva.


## Soal 4: Daerah di Antara Dua Kurva (Kalkulus)

Teori: luas daerah di antara y=f(x) dan y=g(x) pada [a,b] dengan f&gt;=g adalah
integral dari a sampai b dari (f(x)-g(x)) dx.
Soal: gambarlah daerah yang dibatasi


Titik potong x=0 dan x=1; luas = 1/2 - 1/3 = 1/6.


\>t=0:0.01:1; y=~t^2,t~; ...  
\>     plot2d(t,y,style="/",color=gray,r=1.2);


    Empty interval
    Error in:
    t=0:0.01:1; y=~t^2,t~;   plot2d(t,y,style="/",color=gray,r=1.2 ...
                         ^

\>  plot2d(["x","x^2"],0,1,\>add,color=[black,blue]):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-157.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-157.png)

Penjelasan: vektor interval y=~t^2,t~ menyimpan batas bawah t^2 dan batas atas t untuk
setiap t (teknik yang sama dengan bagian "Menggambar Daerah yang Dibatasi Kurva").
plot2d mengarsir daerah di antara kedua batas itu, yang luasnya 1/6.


## Soal 5: Lingkaran dan Elips Parametrik (Geometri Analitik)

Teori: lingkaran berjari-jari r berpusat di (h,k) dapat dituliskan x=h+r cos t,
y=k+r sin t. Elips: x=h+a cos t, y=k+b sin t.
Soal: gambarlah lingkaran


dan elips


\>t=linspace(0,2pi,1000); ...  
\>     plot2d(1+2\*cos(t),-1+2\*sin(t),r=4,color=blue,\>square); ...  
\>     plot2d(3\*cos(t),2\*sin(t),\>add,color=red):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-158.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-158.png)

Penjelasan: lingkaran biru berpusat (1,-1) dengan jari-jari 2; elips merah berpusat di
(0,0) dengan setengah sumbu 3 (mendatar) dan 2 (tegak).


## Soal 6: Kurva Implisit dan Himpunan Penyelesaian Pertidaksamaan

Teori: himpunan penyelesaian f(x,y)&lt;=c adalah daerah di salah satu sisi kurva level
f(x,y)=c.
Soal: gambarlah daerah


\>plot2d("x^2+y^2",r=3,level=[0;4],style="/",color=blue); ...  
\>     plot2d("y-x",level=[0;6],style="\\",color=red,\>add):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-159.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-159.png)

Penjelasan: arsiran biru adalah cakram berjari-jari 2, arsiran merah adalah daerah
y-x&gt;=0 (di atas garis y=x). Irisan kedua arsiran adalah setengah cakram di atas garis
y=x, yaitu himpunan penyelesaian sistem pertidaksamaan tersebut.


## Soal 7: Kurva Polar (Trigonometri)

Teori: kurva polar r=f(theta) diubah ke koordinat Cartesius dengan x=r cos(theta) dan
y=r sin(theta).
Soal: gambarlah kardioid


\>t=linspace(0,2pi,1000); r=1+cos(t); ...  
\>     plot2d(r\*cos(t),r\*sin(t),\>filled,style="/",fillcolor=red,r=2.2):


![images/TugasApkom5&6NirmalaEkaRasti25030630101-160.png](images/TugasApkom5&6NirmalaEkaRasti25030630101-160.png)

Penjelasan: bentuk yang dihasilkan menyerupai hati dengan lekukan di titik asal; jarak
terjauh dari titik asal adalah 2 di sumbu x positif.


# Rujukan Lengkap Fungsi plot2d()

Rujukan lengkap parameter plot2d() (xv, yv, a, b, c, d, xmin, xmax, r, n, logplot, grid,
frame, color, thickness, style, add, points, addpoints, bar, histogram, distribution,
even, steps, adaptive, hue, level, contour, nc, filled, fillcolor, outline, title, xl,
yl, contourcolor, contourwidth, cgrid, vertical, smaller, dl, levels, dll.) telah
dijelaskan pada bagian-bagian di atas. Ringkasan jenis plot yang dapat dibuat plot2d():
- ekspresi, call collection, atau fungsi satu variabel,
- kurva parametrik,
- data x terhadap data y,
- fungsi implisit,
- plot batang,
- grid bilangan kompleks,
- poligon.


{% endraw %}
