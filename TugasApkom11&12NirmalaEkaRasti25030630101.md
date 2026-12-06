{% raw %}
# Visualisasi dan Perhitungan Geometri dengan EMT
Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan perhitungan geometri, baik
secara numerik maupun analitik (seperti biasanya tentunya, menggunakan Maxima).
Fungsi-fungsi untuk visualisasi dan perhitungan geometri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum menggunakan
fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
  setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang koordinat  
  setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas sumbu-x dan y adalah -r sd r  
  plotPoint (P, "P"): menggambar titik P dan diberi label "P"  
  plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label "AB" sejauh d  
  plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d  
  plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"  
  plotLabel (label, P, V, d): menuliskan label pada posisi P  

Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
  turnLeft(v):   memutar vektor v ke kiri  
  turnRight(v):  memutar vektor v ke kanan  
  normalize(v): vektor satuan searah v  
  crossProduct(v, w): hasil kali silang vektor v dan w.  
  lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sehingga ax+by=c.  
  lineWithDirection(A,v): garis melalui A searah vektor v  
  getLineDirection(g): vektor arah (gradien) garis g  
  getNormal(g): vektor normal (tegak lurus) garis g  
  getPointOnLine(g):  titik pada garis g  
  perpendicular(A, g):  garis melalui A tegak lurus garis g  
  parallel (A, g):  garis melalui A sejajar garis g  
  lineIntersection(g, h):  titik potong garis g dan h  
  projectToLine(A, g):   proyeksi titik A pada garis g  
  distance(A, B):  jarak titik A dan B  
  distanceSquared(A, B):  kuadrat jarak A dan B  
  quadrance(A, B): kuadrat jarak A dan B  
  areaTriangle(A, B, C):  luas segitiga ABC  
  computeAngle(A, B, C):   besar sudut &lt;ABC  
  angleBisector(A, B, C): garis bagi sudut &lt;ABC  
  circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r  
  getCircleCenter(c):  pusat lingkaran c  
  getCircleRadius(c):  jari-jari lingkaran c  
  circleThrough(A,B,C):  lingkaran melalui A, B, C  
  middlePerpendicular(A, B): garis sumbu (tegak lurus di titik tengah) ruas AB  
  lineCircleIntersections(g, c): titik potong garis g dan lingkaran c  
  circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan c2  
  planeThrough(A, B, C):  bidang melalui titik A, B, C  

Fungsi-fungsi Khusus Untuk Geometri Simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  
  getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan y dengan titik A pada  
  sisi positif (kanan/atas) garis  
  quad(A,B): kuadrat jarak AB  
  spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni sin(alpha)^2 dengan  
  alpha sudut yang menghadap sisi a.  
  crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga dengan panjang sisi a, b, c.  
  triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang membentuk suatu segitiga  
  doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan sa=sin(phi)^2 spread a.  

## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah menentukan rentang sumbu-sumbu
koordinat. Semua objek geometri akan digambar pada satu bidang koordinat, sampai didefinisikan
bidang koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Sekarang tentukan tiga titik dan gambarlah.


\>A=[1,0]; plotPoint(A,"A"): // definisi dan gambar tiga titik


![images/TugasApkom11&12NirmalaEkaRasti25030630101-001.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-001.png)

\>B=[0,1]; plotPoint(B,"B"):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-002.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-002.png)

\>C=[2,2]; plotPoint(C,"C"):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-003.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-003.png)

Kemudian gambar tiga ruas garis.


\>plotSegment(A,B,"c"): // c=AB


![images/TugasApkom11&12NirmalaEkaRasti25030630101-004.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-004.png)

\>plotSegment(B,C,"a"): // a=BC


![images/TugasApkom11&12NirmalaEkaRasti25030630101-005.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-005.png)

\>plotSegment(A,C,"b"): // b=AC


![images/TugasApkom11&12NirmalaEkaRasti25030630101-006.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-006.png)

Fungsi-fungsi geometri mencakup fungsi untuk membuat garis dan lingkaran. Format garis adalah
[a,b,c], yang menyatakan garis dengan persamaan ax+by=c.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Hitung garis yang melalui A dan tegak lurus BC.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Kemudian titik potongnya dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Gambar hasilnya.


\>plotPoint(D,value=1): // koordinat D ditampilkan


![images/TugasApkom11&12NirmalaEkaRasti25030630101-007.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-007.png)

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


![images/TugasApkom11&12NirmalaEkaRasti25030630101-008.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-008.png)

Hitung luas ABC:


\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langsung dengan fungsi


    1.5

Cara lain menghitung luas segitiga ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Besar sudut di C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang lingkaran luar segitiga.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-009.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-009.png)

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16667,  1.16667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat lingkaran dalam adalah
titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.86038,  0.86038]

Tambahkan semuanya ke dalam gambar.


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"): // gambar titik potongnya


![images/TugasApkom11&12NirmalaEkaRasti25030630101-010.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-010.png)

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


![images/TugasApkom11&12NirmalaEkaRasti25030630101-011.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-011.png)

## Latihan

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik pusat lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC. Adakah hubungan antara luas kedua lingkaran tersebut
dengan luas segitiga ABC?


## Penyelesaian Latihan Contoh 1

Titik pusat lingkaran dalam adalah P. Titik singgung lingkaran dalam dengan setiap sisi adalah
proyeksi P pada sisi tersebut (jari-jari lingkaran dalam tegak lurus sisi di titik singgung).


\>T1=projectToLine(P,lineThrough(A,B)); // titik singgung pada sisi AB

\>T2=projectToLine(P,lineThrough(B,C)); // titik singgung pada sisi BC

\>T3=projectToLine(P,lineThrough(C,A)); // titik singgung pada sisi CA

\>T1, T2, T3


    [0.5,  0.5]
    [0.632456,  1.31623]
    [1.31623,  0.632456]

Hasil yang diharapkan: T1=[0.5,0.5], T2=[0.632456,1.316228], T3=[1.316228,0.632456].
Gambar segitiga T1T2T3 (segitiga kontak) beserta jari-jari lingkaran dalam ke ketiga titik singgung.


\>plotPoint(T1,"T1"); plotPoint(T2,"T2"); plotPoint(T3,"T3");

\>plotSegment(T1,T2,""); plotSegment(T2,T3,""); plotSegment(T3,T1,"");

\>plotSegment(P,T1,"r"); plotSegment(P,T2,""); plotSegment(P,T3,""): // jari-jari lingkaran dalam


![images/TugasApkom11&12NirmalaEkaRasti25030630101-012.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-012.png)

Jenis segitiga T1T2T3: hitung panjang sisi-sisinya.


\>distance(T1,T2), distance(T2,T3), distance(T3,T1)


    0.826905214631
    0.966999966873
    0.826905214631

Hasil: 0.8269, 0.9670, 0.8269. Dua sisi sama panjang, sehingga T1T2T3 adalah segitiga sama kaki.
Hal ini wajar, karena segitiga ABC sendiri sama kaki (BC = CA = akar(5)) dan garis bagi sudut C
(garis y=x) merupakan sumbu simetri seluruh gambar.
Luas segitiga T1T2T3 (nilai mutlak luas determinan):


\>abs(areaTriangle(T1,T2,T3))


    0.324341649025

Hasil: 0.32434. Sebagai pemeriksaan: luas T1T2T3 = luas ABC * r/(2R).


\>abs(areaTriangle(A,B,C))\*r/(2\*R)


    0.324341649025

Garis bagi sudut ketiga (di B) juga melalui P: substitusikan P ke persamaan garis bagi,
hasilnya harus (hampir) nol.


\>m=angleBisector(A,B,C); // garis bagi <ABC

\>m[1]\*P[1]+m[2]\*P[2]-m[3] // sisa persamaan, sekitar 0


    0

\>plotLine(m,"garis bagi B"):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-013.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-013.png)

Luas lingkaran luar, lingkaran dalam, dan hubungannya dengan luas segitiga ABC:


\>pi\*R^2, pi\*r^2, abs(areaTriangle(A,B,C))


    4.36332312999
    0.81601903655
    1.5

\>s=(distance(A,B)+distance(B,C)+distance(C,A))/2; // setengah keliling

\>abs(areaTriangle(A,B,C))/s, r // r = Luas/s


    0.509653732104
    0.509653732104

\>distance(A,B)\*distance(B,C)\*distance(C,A)/(4\*abs(areaTriangle(A,B,C))), R // R = abc/(4 Luas)


    1.17851130198
    1.17851130198

Hasil: luas lingkaran luar = 4.3633, luas lingkaran dalam = 0.8160, luas segitiga = 1.5.
Tidak ada hubungan langsung antara luas kedua lingkaran dan luas segitiga, tetapi keduanya
dihubungkan melalui rumus L = r*s dan R = abc/(4L). Di sini R/r = 2.3124 (selalu R &gt;= 2r,
pertidaksamaan Euler; sama hanya untuk segitiga sama sisi).


# Contoh 2: Geometri Simbolik

Kita dapat menghitung geometri secara eksak dan simbolik menggunakan Maxima.


File geometry.e menyediakan fungsi-fungsi yang sama (dan lebih banyak lagi) di Maxima. Dengan
demikian, sekarang kita dapat melakukan komputasi simbolik.


\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi-fungsi untuk garis dan lingkaran bekerja seperti fungsi-fungsi Euler, tetapi
menghasilkan komputasi simbolik.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Persamaan suatu garis dapat diperoleh dengan mudah.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c


$$2\,y-x=2$$$$\left[ y=\frac{x}{2}+1 \right] $$\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)


$$x\,\left({\it y_1}-{\it y_2}\right)+\left({\it x_2}-{\it x_1}
 \right)\,y={\it x_1}\,\left({\it y_1}-{\it y_2}\right)+\left(
 {\it x_2}-{\it x_1}\right)\,{\it y_1}$$$$\left[ y=\frac{-\left({\it x_1}-x\right)\,{\it y_2}-\left(x-
 {\it x_2}\right)\,{\it y_1} } { {\it x_2}-{\it x_1} } \right] $$\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)


$$\left({\it x_1}-1\right)\,y-x\,{\it y_1}=-{\it y_1}$$\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC


$$\left[ \frac{2}{5} , \frac{6}{5} \right] $$\>$distance(A,Q) // jarak AQ


$$\frac{3}{\sqrt{5}}$$\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C


$$\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right] $$\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari


$$\frac{5}{3\,\sqrt{2}}$$$$1.178511301977579$$\>$computeAngle(A,C,B) // nilai <ACB


$$\arccos \left(\frac{4}{5}\right)$$\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB


$$y=x$$\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut


$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2
 }{6} \right] $$\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.86038,  0.86038]

## Perpotongan Garis dan Lingkaran

Tentu saja, kita juga dapat memotongkan garis dengan lingkaran, dan lingkaran dengan
lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-027.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-027.png)

Perpotongan garis dengan lingkaran menghasilkan dua titik dan banyaknya titik potong.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-028.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-028.png)

Hal yang sama di Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}
  , \sqrt{7}+1 \right]  \right] $$Akan ditunjukkan bahwa sudut-sudut yang menghadap busur yang sama adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


![images/TugasApkom11&12NirmalaEkaRasti25030630101-030.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-030.png)

## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melalui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan
garis sumbu (melalui titik tengah dan tegak lurus) AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-031.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-031.png)

Selanjutnya, kita lakukan hal yang sama di Maxima dengan koordinat umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan titik-titik potongnya cukup rumit. Namun kita dapat menyederhanakannya jika
diselesaikan untuk y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$Ini memang sama dengan garis sumbu, yang dihitung dengan cara yang sama sekali berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,
 {\it b_2}+{\it a_2}\,{\it b_1} } { {\it b_1}-{\it a_1} } \right] $$Perhatikan hasil kali gradien garis g dan h adalah:


Artinya kedua garis tegak lurus.


## Catatan Contoh 2

Pada bagian ini fungsi geometri dipanggil dengan operator "&amp;=" sehingga hasilnya eksak (pecahan dan
akar) dan dihitung oleh Maxima. Tanda "$" di depan perintah menampilkan hasil sebagai rumus.
Contoh: lingkaran luar ABC memiliki jari-jari 5/(3 akar(2)) = 1.1785 dan sudut ACB = arccos(4/5).


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a, b dan c adalah:


atau bisa ditulis dalam bentuk lain:


Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y), b=AC, c=AB. Luas segitiga
ABC adalah


Nilai y didapat dengan menyelesaikan sistem persamaan:


Catatan: variabel a, b, c, x, y dari contoh sebelumnya (mis. c=[1,0,4]) harus dihapus dahulu
agar dapat dipakai sebagai variabel simbolik pada Contoh 3.


\>&remvalue(); // hapus semua nilai variabel simbolik dari contoh sebelumnya

\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-035.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-035.png)

\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                                      []
    

Ambil solusi untuk y.


\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ysol &amp;= y with sol[2][2]; $'y=sqrt(factor(ysol^2)) ...
                            ^

Kita memperoleh rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , \left[ 1 , 0 , 4 \right] \right)=\frac{a\,\left| 
 {\it ysol}\right| }{2}$$\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


$${\it Luas}=\left| {\it ysol}\right| $$Tentu saja, segitiga siku-siku adalah kasus yang sudah sangat dikenal.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    Variable or function ysol not found.
    Try "trace errors" to inspect local variables after errors.
    H:
        useglobal; return a*abs(ysol)/2 
    Error in:
    H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5 ...
            ^

Jelas pula bahwa ini adalah segitiga dengan luas maksimal untuk dua sisi 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga dengan panjang sisi 3, 4, x (1<= x <=7)


    Variable or function ysol not found.
    Error in expression: 3*abs(ysol)/2
    %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

Kasus umum juga dapat dikerjakan.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


    Maxima said:
    diff: second argument must be a variable; found [1,0,4]
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $solve(diff(H(a,b,c)^2,c)=0,c) ...
                                  ^

Sekarang kita cari himpunan semua titik dengan b+c=d untuk suatu konstanta d. Sudah diketahui
bahwa himpunan tersebut berupa elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    s1 &amp;= subst(d-c,b,sol[2]); $s1 ...
                             ^

Buat fungsi dari hasil ini.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


$$0$$$$0$$Sekarang himpunan tersebut dapat digambar. Sisi b bervariasi dari 1 sampai 4. Seperti yang
telah diketahui, hasilnya berupa elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-040.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-040.png)

Kita dapat memeriksa persamaan umum elips ini, yaitu


dengan (xm,ym) adalah pusat, dan u serta v adalah setengah sumbu-sumbunya.


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


$$\frac{a^2}{d^2}$$Kita lihat bahwa tinggi, dan dengan demikian luas segitiga, maksimal untuk x=0. Jadi luas
segitiga dengan a+b+c=d maksimal jika segitiga tersebut sama sisi. Kita ingin menurunkan hal
ini secara analitik.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


$$\left[ \frac{a\,{\it ysol}^2}{2}=0 , 0=0 \right] $$Kita memperoleh beberapa nilai minimum, yang berkaitan dengan segitiga yang salah satu sisinya
0, dan solusi a=b=c=d/3.


\>$solve(eqns,[a,b])


$$\left[ \left[ a=0 , b={\it \%r_1} \right]  \right] $$Ada pula metode Lagrange, yaitu memaksimalkan H(a,b,c)^2 dengan kendala a+b+c=d.


\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    Maxima said:
    diff: second argument must be a variable; found [1,0,4]
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... la,    diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la]) ...
                                                         ^

Kita dapat membuat gambar situasi ini.


Pertama, tentukan titik-titik di Maxima.


\>A &= at([x,y],sol[2]); $A


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    A &amp;= at([x,y],sol[2]); $A ...
                         ^

\>B &= [0,0]; $B, C &= [a,0]; $C


$$\left[ 0 , 0 \right] $$$$\left[ a , 0 \right] $$Kemudian atur rentang gambar, dan gambar titik-titiknya.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


    Variable a1 not found!
    Use global variables or parameters for string evaluation.
    Error in Evaluate, superfluous characters found.
    Try "trace errors" to inspect local variables after errors.
    mxmeval:
        return evaluate(mxm(s));
    Error in:
    ... otPoint(mxmeval("C"),"C"); plotPoint(mxmeval("A"),"A"): ...
                                                         ^

Gambar ruas-ruas garisnya.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


    Variable a1 not found!
    Use global variables or parameters for string evaluation.
    Error in Evaluate, superfluous characters found.
    Try "trace errors" to inspect local variables after errors.
    mxmeval:
        return evaluate(mxm(s));
    Error in:
    plotSegment(mxmeval("A"),mxmeval("C")); plotSegment(mxmeval("B ...
                            ^

Hitung garis sumbu di Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Kemudian titik pusat lingkaran luar.


\>U &= lineIntersection(h,g);


Kita memperoleh rumus jari-jari lingkaran luar.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


$$\frac{\sqrt{{\it a_2}^2+{\it a_1}^2}\,\sqrt{{\it a_2}^2+{\it a_1}^2
 -2\,a\,{\it a_1}+a^2}}{2\,\left| {\it a_2}\right| }$$Tambahkan ini ke dalam gambar.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


    Variable a2 not found!
    Use global variables or parameters for string evaluation.
    Error in ^
    Error in expression: [a/2,(a2^2+a1^2-a*a1)/(2*a2)]
    Error in:
    plotPoint(U()); plotCircle(circleWithCenter(mxmeval("U"),mxmev ...
                 ^

Dengan geometri, kita turunkan rumus sederhana


untuk jari-jari. Kita dapat memeriksa kebenarannya dengan Maxima. Maxima hanya akan
memfaktorkannya jika kita kuadratkan.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


$$\left[ \frac{{\it a_2}^2+{\it a_1}^2}{{\it a_2}^2} , 0 , \frac{16\,
 \left({\it a_2}^2+{\it a_1}^2\right)}{{\it a_2}^2} \right] $$## Catatan Contoh 3

Dengan menyelesaikan sistem x^2+y^2=b^2 dan (x-a)^2+y^2=c^2 untuk y, lalu memakai L = a*y/2,
diperoleh rumus Heron. Untuk sisi 2, 5, 6 luasnya 3 akar(39)/4 = 4.68. Himpunan titik A dengan
b+c=d (a tetap) adalah elips dengan fokus B dan C, dan untuk keliling a+b+c=d tetap, luas segitiga
maksimal saat a=b=c=d/3, yaitu segitiga sama sisi.


# Contoh 4: Garis Euler dan Parabola

Garis Euler adalah garis yang ditentukan dari sebarang segitiga yang tidak sama sisi. Garis
ini merupakan garis pusat segitiga, dan melalui beberapa titik penting segitiga, antara lain
titik tinggi (ortosentrum), pusat lingkaran luar, titik berat (sentroid), titik Exeter, dan
pusat lingkaran sembilan titik.


Sebagai demonstrasi, kita hitung dan gambar garis Euler pada suatu segitiga.


Pertama, kita definisikan titik-titik sudut segitiga di Euler. Kita gunakan definisi yang
dapat dilihat dalam ekspresi simbolik.


\>&remvalue(); // bersihkan variabel simbolik dari Contoh 3

\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk menggambar objek-objek geometri, kita atur bidang gambar, lalu tambahkan titik-titik ke
dalamnya. Semua gambar objek geometri ditambahkan ke gambar yang sedang aktif.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi segitiga.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-048.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-048.png)

Berikut luas segitiga dengan rumus determinan. Tentu saja kita harus mengambil nilai mutlak
hasil ini.


\>$areaTriangle(A,B,C)


$$-\frac{7}{2}$$Kita dapat menghitung koefisien-koefisien sisi c.


\>c &= lineThrough(A,B)


    
                                [- 1, 3, - 2]
    

Kita juga dapat memperoleh persamaan garis ini.


\>$getLineEquation(c,x,y)


$$3\,y-x=-2$$Untuk bentuk Hesse, kita perlu menentukan suatu titik yang berada pada sisi positif bentuk
Hesse. Memasukkan titik tersebut menghasilkan jarak positif ke garis.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


$$\frac{3\,y-x+2}{\sqrt{10}}$$$$\frac{7}{\sqrt{10}}$$Sekarang kita hitung lingkaran luar segitiga ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{
 325}{98}$$\>O &= getCircleCenter(LL); $O


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$Gambar lingkaran dan pusatnya. Ekspresi-ekspresi tersebut bersifat simbolik, sehingga kita
evaluasi untuk Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-055.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-055.png)

Titik potong garis-garis tinggi segitiga ABC (titik tinggi/ortosentrum) dapat dihitung secara
numerik dengan perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$Sekarang kita dapat menghitung garis Euler segitiga tersebut.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$Tambahkan ke gambar kita.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-058.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-058.png)

Titik berat seharusnya terletak pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


$$-\frac{1}{2}=-\frac{1}{2}$$\>plotPoint(M(),"M"): // titik berat


![images/TugasApkom11&12NirmalaEkaRasti25030630101-060.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-060.png)

Menurut teori, MH=2*MO. Kita perlu menyederhanakan dengan radcan untuk membuktikannya.


\>$distance(M,H)/distance(M,O)|radcan


$$2$$Fungsi-fungsi geometri juga mencakup fungsi untuk sudut.


\>$computeAngle(A,C,B), degprint(%())


$$\arccos \left(\frac{4}{\sqrt{5}\,\sqrt{13}}\right)$$    60°15'18.43''

Persamaan untuk pusat lingkaran dalam tidak terlalu sederhana.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


$$\left[ \frac{\left(2^{\frac{3}{2}}+1\right)\,\sqrt{5}\,\sqrt{13}-15
 \,\sqrt{2}+3}{14} , \frac{\left(\sqrt{2}-3\right)\,\sqrt{5}\,\sqrt{
 13}+5\,2^{\frac{3}{2}}+5}{14} \right] $$Hitung pula ekspresi untuk jari-jari lingkaran dalam.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r


$$\frac{\sqrt{\left(-41\,\sqrt{2}-31\right)\,\sqrt{5}\,\sqrt{13}+115
 \,\sqrt{2}+614}}{7\,\sqrt{2}}$$\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Tambahkan ini ke dalam gambar.


\>color(5); plotCircle(LD()):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-065.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-065.png)

## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C
dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x
 \right)^2}=0$$Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-067.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-067.png)

Seharusnya ini berupa suatu fungsi, tetapi solver bawaan Maxima hanya dapat menemukan solusi
jika persamaannya dikuadratkan. Akibatnya, kita mendapatkan solusi palsu.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Solusi pertamanya adalah


maxima: akar[1]


Menambahkan solusi pertama ke gambar menunjukkan bahwa kurva tersebut memang tempat kedudukan
yang kita cari. Menurut teori, kurva ini adalah parabola yang diputar.


\>plot2d(&rhs(akar[1]),add=1):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-068.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-068.png)

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas


$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 


$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,
 \sqrt{70}}{10} \right] $$\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jarak T ke AB


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik T yang lain dan
ulangi perhitungan-perhitungan di atas untuk menunjukkan bahwa hasilnya juga sama.


## Catatan Contoh 4

Garis Euler melalui titik tinggi H, titik berat M, dan pusat lingkaran luar O, dengan MH = 2 MO.
Pada contoh ini H=[11/7,2/7], O=[3/14,5/14], M=[2/3,1/3]. Kurva dengan jarak sama ke titik C dan garis AB
adalah parabola (titik C sebagai fokus dan garis AB sebagai direktriks).


Mencoba titik T yang lain pada parabola (T dengan x=1):


\>T &= [1, g(1)]; // titik lain pada kurva

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C


$$\sqrt{7}\,\sqrt{70}-21$$$$1.135943621178658$$\>U &= projectToLine(T,lineThrough(A,B)); dU2AB &= distance(T,U);

\>$fullratsimp(dU2AB), $float(%) // jarak T ke AB


$$\sqrt{931-6\,7^{\frac{3}{2}}\,\sqrt{70}}$$$$1.135943621178597$$Kedua jarak harus sama (sekitar 1.1359), sehingga T memang berada pada parabola.


# Contoh 5: Trigonometri Rasional

Bagian ini terinspirasi oleh ceramah N.J. Wildberger. Dalam bukunya "Divine Proportions",
Wildberger mengusulkan untuk mengganti pengertian klasik jarak dan sudut dengan quadrance dan
spread. Dengan keduanya, banyak contoh yang memang dapat diselesaikan tanpa fungsi
trigonometri dan tetap "rasional".


Berikut ini diperkenalkan konsep-konsepnya dan diselesaikan beberapa masalah. Di sini
digunakan komputasi simbolik Maxima, yang menyembunyikan keunggulan utama trigonometri
rasional, yaitu bahwa perhitungannya dapat dilakukan hanya dengan kertas dan pensil. Silakan
memeriksa hasil-hasilnya tanpa komputer.


Intinya, komputasi rasional simbolik sering menghasilkan hasil yang sederhana. Sebaliknya,
trigonometri klasik menghasilkan hasil trigonometri yang rumit, yang hanya dapat dievaluasi
sebagai hampiran numerik.


\>load geometry;


Sebagai pengantar, kita gunakan segitiga siku-siku dengan perbandingan Mesir yang terkenal,
yaitu 3, 4, dan 5. Perintah-perintah berikut adalah perintah Euler untuk menggambar geometri
bidang yang terdapat dalam file Euler "geometry.e".


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


![images/TugasApkom11&12NirmalaEkaRasti25030630101-079.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-079.png)

Tentu saja,


dengan wa adalah sudut di A. Cara biasa untuk menghitung sudut ini adalah dengan mengambil
invers fungsi sinus. Hasilnya berupa sudut yang "sulit dicerna" dan hanya dapat dicetak secara
hampiran.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional berusaha menghindari hal ini.


Konsep pertama trigonometri rasional adalah quadrance, yang menggantikan jarak. Sebenarnya,
quadrance hanyalah kuadrat jarak. Selanjutnya, a, b, dan c menyatakan quadrance sisi-sisi
segitiga.


Dengan demikian, teorema Pythagoras cukup menjadi a+b=c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

Konsep kedua trigonometri rasional adalah spread. Spread mengukur bukaan antara dua garis.
Nilainya 0 jika kedua garis sejajar, dan 1 jika kedua garis saling tegak lurus. Spread adalah
kuadrat sinus sudut antara kedua garis.


Spread garis AB dan AC pada gambar di atas didefinisikan sebagai


dengan a dan c adalah quadrance dari sebarang segitiga siku-siku yang salah satu titik
sudutnya di A.


\>sa &= a/c; $sa


$$\frac{9}{25}$$Tentu saja ini lebih mudah dihitung daripada sudutnya. Namun, sifat bahwa sudut dapat
dijumlahkan dengan mudah menjadi hilang.


Tentu saja, nilai hampiran sudut wa dapat diubah menjadi spread, lalu dicetak sebagai pecahan.


\>fracprint(sin(wa)^2)


    9/25

Hukum kosinus pada trigonometri klasik berubah menjadi "hukum silang" (cross law) berikut.


Di sini a, b, dan c adalah quadrance sisi-sisi segitiga, dan sa adalah spread di titik sudut
A. Seperti biasa, sisi a berhadapan dengan titik sudut A.


Hukum-hukum ini telah diimplementasikan dalam file geometry.e yang kita muat ke Euler.


\>$crosslaw(aa,bb,cc,saa)


$$\left[ \left({\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left(
 {\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left({\it bb}-{\it aa}+
 \frac{5}{3\,\sqrt{2}}\right)^2 \right] =\left[ \frac{14\,{\it bb}\,
 \left(1-{\it saa}\right)}{3} , \frac{14\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} , \frac{5\,2^{\frac{3}{2}}\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} \right] $$Dalam kasus kita, diperoleh


\>$crosslaw(a,b,c,sa)


$$1024=1024$$Mari kita gunakan hukum silang ini untuk mencari spread di A. Untuk itu, kita buat hukum
silang untuk quadrance a, b, dan c, lalu kita selesaikan untuk spread sa yang belum diketahui.


Hal ini mudah dikerjakan dengan tangan, tetapi di sini digunakan Maxima. Tentu saja, hasilnya
sama dengan yang telah kita peroleh.


\>$crosslaw(a,b,c,x), $solve(%,x)


$$1024=1600\,\left(1-x\right)$$$$\left[ x=\frac{9}{25} \right] $$Hal ini sudah kita ketahui. Definisi spread merupakan kasus khusus dari hukum silang.


Kita juga dapat menyelesaikannya untuk a,b,c umum. Hasilnya adalah rumus yang menghitung
spread suatu sudut segitiga jika diketahui quadrance ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


$$\left[ \left[ \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,
 {\it aa}-84\right)\,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , 
 \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,{\it aa}-84\right)
 \,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , \frac{15\,2^{\frac{
 5}{2}}\,{\it bb}\,x+18\,{\it bb}^2+\left(-36\,{\it aa}-15\,2^{\frac{
 3}{2}}\right)\,{\it bb}+18\,{\it aa}^2-15\,2^{\frac{3}{2}}\,{\it aa}
 +25}{18} \right] =0 \right] $$Hasil tersebut dapat dijadikan fungsi. Fungsi seperti itu sudah didefinisikan dalam file
geometry.e milik Euler.


\>$spread(a,b,c)


$$\frac{9}{25}$$Sebagai contoh, kita dapat menggunakannya untuk menghitung sudut segitiga dengan sisi-sisi


Hasilnya rasional, yang tidak mudah diperoleh jika kita menggunakan trigonometri klasik.


\>$spread(a,a,4\*a/7)


$$\frac{6}{7}$$Ini adalah sudutnya dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lain

Sekarang, mari kita coba contoh yang lebih sulit.


Kita tentukan tiga titik sudut segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasApkom11&12NirmalaEkaRasti25030630101-088.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-088.png)

Dengan teorema Pythagoras, jarak antara dua titik mudah dihitung. Pertama digunakan fungsi
distance dari file Euler untuk geometri. Fungsi distance menggunakan geometri klasik.


\>$distance(A,B)


$$\sqrt{10}$$Euler juga memiliki fungsi untuk menghitung quadrance antara dua titik.


Pada contoh berikut, karena c+b tidak sama dengan a, segitiga tersebut bukan segitiga siku-
siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


$$10$$$$5$$$$17$$Pertama, hitung sudut dengan cara tradisional. Fungsi computeAngle menggunakan metode biasa
berdasarkan hasil kali titik (dot product) dua vektor. Hasilnya berupa hampiran bilangan
floating point.


\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)$$    32.4711922908

Dengan kertas dan pensil, kita dapat melakukan hal yang sama menggunakan hukum silang. Kita
masukkan quadrance a, b, dan c ke dalam hukum silang dan selesaikan untuk x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


$$4=200\,\left(1-x\right)$$$$\left[ x=\frac{49}{50} \right] $$Itulah yang dilakukan fungsi spread yang didefinisikan dalam "geometry.e".


\>sb &= spread(b,a,c); $sb


$$\frac{49}{170}$$Maxima memperoleh hasil yang sama dengan trigonometri biasa jika dipaksa. Maxima dapat
menyederhanakan bentuk sin(arccos(...)) menjadi pecahan. Kebanyakan mahasiswa tidak dapat
melakukan ini.


\>$sin(computeAngle(A,B,C))^2


$$\frac{49}{170}$$Setelah spread di B diperoleh, kita dapat menghitung tinggi ha pada sisi a. Ingat bahwa


menurut definisi.


\>ha &= c\*sb; $ha


$$\frac{49}{17}$$Gambar berikut dibuat dengan program geometri C.a.R., yang dapat menggambar quadrance dan
spread.


image: (20) Rational_Geometry_CaR.png


Menurut definisi, panjang ha adalah akar kuadrat dari quadrance-nya.


\>$sqrt(ha)


$$\frac{7}{\sqrt{17}}$$Sekarang kita dapat menghitung luas segitiga. Jangan lupa bahwa kita sedang bekerja dengan
quadrance!


\>$sqrt(ha)\*sqrt(a)/2


$$\frac{7}{2}$$Rumus determinan yang biasa menghasilkan hasil yang sama.


\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$## Rumus Heron

Sekarang, mari kita selesaikan masalah ini secara umum!


\>&remvalue(a,b,c,sb,ha);


Pertama kita hitung spread di B untuk segitiga dengan sisi a, b, dan c. Kemudian kita hitung
kuadrat luas ("quadrea"?), memfaktorkannya dengan Maxima, dan diperoleh rumus Heron yang
terkenal.


Harus diakui, hal ini sulit dikerjakan dengan kertas dan pensil.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


$$\frac{-c^4-\left(-2\,b^2-2\,a^2\right)\,c^2-b^4+2\,a^2\,b^2-a^4}{4
 \,a^2\,c^2}$$$$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,
 \left(c+b+a\right)}{16}$$## Aturan Triple Spread

Kelemahan spread adalah bahwa spread tidak lagi dijumlahkan secara sederhana seperti sudut.


Namun, ketiga spread suatu segitiga memenuhi aturan "triple spread" berikut.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+
 {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$Aturan ini berlaku untuk tiga sudut mana pun yang jumlahnya 180°.


Karena spread dari


sama, aturan triple spread juga berlaku jika


Karena spread sudut negatif sama dengan spread sudut semula, aturan triple spread juga berlaku
jika


Sebagai contoh, kita dapat menghitung spread sudut 60°, yaitu 3/4. Persamaan ini memiliki
solusi kedua, yaitu semua spread sama dengan 0.


\>$solve(triplespread(x,x,x),x)


$$\left[ x=\frac{3}{4} , x=0 \right] $$Spread sudut 90° jelas sama dengan 1. Jika dua sudut berjumlah 90°, spread keduanya
menyelesaikan persamaan triple spread dengan a,b,1. Dari perhitungan berikut diperoleh a+b=1.


\>$triplespread(x,y,1), $solve(%,x)


$$\left(y+x+1\right)^2=2\,\left(y^2+x^2+1\right)+4\,x\,y$$$$\left[ x=1-y \right] $$Karena spread 180°-t sama dengan spread t, rumus triple spread juga berlaku jika salah satu
sudut adalah jumlah atau selisih dua sudut lainnya.


Dengan demikian kita dapat mencari spread sudut rangkap. Perhatikan bahwa lagi-lagi ada dua
solusi. Kita jadikan ini sebuah fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$    
                                - 4 (a - 1) a
    

## Garis Bagi Sudut

Ini adalah situasi yang sudah kita kenal.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasApkom11&12NirmalaEkaRasti25030630101-109.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-109.png)

Mari kita hitung panjang garis bagi sudut di A, tetapi untuk a,b,c umum.


\>&remvalue(a,b,c);


Pertama kita hitung spread sudut yang dibagi dua di A dengan rumus triple spread.


Masalah pada rumus ini muncul lagi: ada dua solusi, dan kita harus memilih yang benar. Solusi
yang lain berkaitan dengan sudut hasil pembagian dua dari 180°-wa.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


$$\left(2\,x+\frac{a}{b+a}\right)^2=2\,\left(2\,x^2+\frac{a^2}{\left(
 b+a\right)^2}\right)+\frac{4\,a\,x^2}{b+a}$$$$\left[ x=\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} , x=\frac{
 \sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} \right] $$$$\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a}$$Mari kita periksa untuk segitiga Mesir (3, 4, 5).


\>$sa2 with [a=3^2,b=4^2]


$$\frac{1}{10}$$Kita dapat mencetak sudutnya di Euler setelah mengubah spread menjadi radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P adalah titik potong garis bagi sudut dengan sumbu-y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-114.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-114.png)

Mari kita periksa besar sudut pada contoh kita.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang kita hitung panjang garis bagi AP.


Kita gunakan aturan sinus pada segitiga APC. Aturan ini menyatakan bahwa


berlaku pada sebarang segitiga. Jika dikuadratkan, diperoleh yang disebut "hukum spread"


dengan a,b,c menyatakan quadrance.


Karena spread CPA adalah 1-sa2, dari sini diperoleh bisa/1=b/(1-sa2) sehingga kita dapat
menghitung bisa (quadrance garis bagi sudut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


$$\frac{2\,b\,\left(b+a\right)}{\sqrt{b}\,\sqrt{b+a}+b+a}$$Mari kita periksa rumus ini untuk nilai-nilai segitiga Mesir.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Kita juga dapat menghitung P dengan rumus spread.


\>py&=factor(ratsimp(sa2\*bisa)); $py


$$-\frac{b\,\left(\sqrt{b}\,\sqrt{b+a}-b-a\right)}{\sqrt{b}\,\sqrt{b+
 a}+b+a}$$Nilainya sama dengan yang diperoleh dengan rumus trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Keliling

Perhatikan situasi berikut.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


![images/TugasApkom11&12NirmalaEkaRasti25030630101-117.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-117.png)

Kita dapat menggunakan Maxima untuk menyelesaikan rumus triple spread bagi sudut-sudut di
pusat O untuk r. Dengan demikian diperoleh rumus kuadrat jari-jari lingkaran luar dalam
quadrance sisi-sisinya.


Kali ini Maxima menghasilkan beberapa akar kompleks, yang kita abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


$$-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2}$$Kita dapat menjadikannya fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasilnya untuk titik-titik A,B,C kita.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang 1.


\>periradius(a,b,c)


    1

Faktanya, spread CBA hanya bergantung pada b dan c. Inilah teorema sudut keliling (chord angle
theorem).


\>$spread(b,a,c)\*rabc | ratsimp


$$\frac{b}{4}$$Sebenarnya spread tersebut adalah b/(4r), dan kita lihat bahwa sudut keliling yang menghadap
tali busur b adalah setengah sudut pusat.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


$$0$$## Catatan Contoh 5

Trigonometri rasional memakai quadrance (kuadrat jarak) dan spread (kuadrat sinus sudut) sehingga
hampir semua perhitungan menjadi bilangan rasional. Aturan utamanya: hukum silang
(c+b-a)^2 = 4bc(1-sa), hukum spread a/sa = b/sb = c/sc, dan aturan triple spread.
Pada segitiga ABC dengan A=[1,2], B=[4,3], C=[0,4], spread di B = 49/170 dan luasnya 7/2.


# Contoh 6: Jarak Minimal pada Bidang

## Catatan Pendahuluan

Fungsi yang memetakan titik M pada bidang ke jarak AM antara titik tetap A dan M memiliki
garis-garis tingkat yang cukup sederhana, yaitu lingkaran-lingkaran dengan pusat A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="Jika tampak elips, atur jendela menjadi persegi"):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-121.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-121.png)

dan grafiknya juga cukup sederhana: bagian atas sebuah kerucut:


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-122.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-122.png)

Tentu saja nilai minimum 0 dicapai di A.


## Dua Titik

Sekarang kita tinjau fungsi MA+MB dengan A dan B dua titik tetap. Sudah "diketahui umum" bahwa
kurva-kurva tingkatnya berupa elips dengan titik fokus A dan B, kecuali untuk nilai minimum AB
yang konstan pada ruas garis [AB]:


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-123.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-123.png)

Grafiknya lebih menarik:


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-124.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-124.png)

Pembatasan pada garis (AB) lebih terkenal:


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-125.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-125.png)

## Tiga Titik

Sekarang masalahnya tidak sesederhana itu: agak kurang dikenal bahwa MA+MB+MC mencapai minimum
di satu titik pada bidang, tetapi menentukannya tidak sederhana:


1) Jika salah satu sudut segitiga ABC lebih dari 120° (misalkan di A), maka minimum dicapai
tepat di titik tersebut (yaitu AB+AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;


![images/TugasApkom11&12NirmalaEkaRasti25030630101-126.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-126.png)

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="Minimum berada di A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasApkom11&12NirmalaEkaRasti25030630101-127.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-127.png)

2) Tetapi jika semua sudut segitiga ABC kurang dari 120°, minimum berada di sebuah titik F di
dalam segitiga, yaitu satu-satunya titik yang melihat sisi-sisi ABC dengan sudut yang sama
(masing-masing 120°):


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-128.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-128.png)

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="Titik Fermat");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasApkom11&12NirmalaEkaRasti25030630101-129.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-129.png)

Merealisasikan gambar di atas dengan perangkat lunak geometri adalah kegiatan yang menarik;
misalnya, ada perangkat lunak berbasis Java yang memiliki perintah "garis kontur"...


Semua hal di atas ditemukan oleh seorang hakim Prancis bernama Pierre de Fermat; ia
berkorespondensi dengan para amatir lain seperti pastor Marin Mersenne dan Blaise Pascal.
Titik tunggal F sehingga FA+FB+FC minimal disebut titik Fermat segitiga. Namun tampaknya
beberapa tahun sebelumnya, Torricelli dari Italia telah menemukan titik ini lebih dulu
daripada Fermat. Bagaimanapun, tradisi menamai titik ini F...


## Empat Titik

Langkah berikutnya adalah menambahkan titik keempat D dan meminimalkan MA+MB+MC+MD. Misalkan
Anda operator TV kabel dan ingin menentukan lokasi antena agar dapat melayani empat desa
dengan kabel sesingkat mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-130.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-130.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


![images/TugasApkom11&12NirmalaEkaRasti25030630101-131.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-131.png)

Masih ada nilai minimum, dan nilai itu tidak dicapai di titik sudut A, B, C, maupun D:


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Tampaknya pada kasus ini, koordinat titik optimal berupa bilangan rasional atau hampir
rasional...


Sekarang ABCD berupa persegi, sehingga kita perkirakan titik optimalnya adalah pusat ABCD:


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-132.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-132.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


![images/TugasApkom11&12NirmalaEkaRasti25030630101-133.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-133.png)

## Catatan Contoh 6

Fungsi jumlah jarak MA+MB+MC+... dari titik M ke beberapa titik tetap selalu cembung. Untuk dua titik
kurva tingkatnya elips; untuk tiga titik minimumnya titik Fermat (sudut 120 derajat) bila semua sudut
segitiga &lt; 120 derajat; untuk empat titik pada persegi, minimum di pusat persegi.


# Contoh 7: Bola Dandelin dengan Povray

Anda dapat menjalankan demonstrasi ini jika Povray sudah terpasang dan pvengine.exe berada di
path program.


Pertama kita hitung jari-jari bola-bola tersebut.


Pada gambar di bawah, kita membutuhkan dua lingkaran yang menyinggung kedua garis pembentuk
kerucut, dan satu garis yang membentuk bidang pemotong kerucut.


Untuk ini kita gunakan file geometry.e milik Euler.


\>load geometry;


Pertama, dua garis yang membentuk kerucut.


\>&remvalue(); // bersihkan variabel simbolik dari Contoh 6

\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Kemudian garis ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

Kita gambar semua yang sudah ada.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-134.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-134.png)

Sekarang kita ambil sebarang titik pada sumbu-y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jaraknya ke g1.


\>d1 &= distance(P,projectToLine(P,g1)); $d1


$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a
 ^2+1\right)^2}}$$Hitung jaraknya ke g.


\>d &= distance(P,projectToLine(P,g)); $d


$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{
 25}}$$Kemudian cari pusat kedua lingkaran, yaitu saat kedua jarak sama.


\>sol &= solve(d1^2=d^2,u); $sol


$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=
 \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$Ada dua solusi.


Kita evaluasi solusi simbolik tersebut, dan cari kedua pusat serta kedua jarak (jari-jari).


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Gambar kedua lingkaran ke dalam gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


![images/TugasApkom11&12NirmalaEkaRasti25030630101-138.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-138.png)

## Menggambar dengan Povray

Selanjutnya kita gambar semuanya dengan Povray. Perhatikan bahwa Anda dapat mengubah perintah
apa pun dalam rangkaian perintah Povray berikut, lalu menjalankan ulang semua perintah dengan
Shift-Return.


Pertama kita muat fungsi-fungsi povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Kita atur adegan (scene) dengan sesuai.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Selanjutnya kita tulis kedua bola ke file Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Kemudian kerucutnya, transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kita buat bidang yang dibatasi pada kerucut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita buat dua titik pada lingkaran-lingkaran, yaitu tempat bola menyinggung kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian kita buat dua titik tempat bola menyinggung bidang. Kedua titik ini adalah fokus
elips.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya kita hitung titik potong P1P2 dengan bidang.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita hubungkan titik-titik dengan ruas garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang kita buat pita abu-abu di tempat bola menyinggung kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Jalankan program Povray.


\>povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Untuk memperoleh anaglif dari gambar ini, kita perlu memasukkan semuanya ke dalam sebuah
fungsi scene. Fungsi ini akan dipakai dua kali nanti.


\>function scene () ...


    global a,u,dd,g,g1,defaultpointsize;
    writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
    writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
    writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
    gp=g();
    pc=povcone([0,0,0],0,[0,0,a],1,"");
    vp=[gp[1],0,gp[2]]; dp=gp[3];
    writeln(povplane(vp,dp,povlook(blue,0.5),pc));
    P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
    writeln(povpoint(P1,povlook(yellow)));
    P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
    writeln(povpoint(P2,povlook(yellow)));
    P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
    writeln(povpoint(P3,povlook(yellow)));
    P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
    writeln(povpoint(P4,povlook(yellow)));
    t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
    writeln(povpoint(P5,povlook(yellow)));
    writeln(povsegment(P1,P2,povlook(yellow)));
    writeln(povsegment(P5,P3,povlook(yellow)));
    writeln(povsegment(P5,P4,povlook(yellow)));
    pcw=povcone([0,0,0],0,[0,0,a],1.01);
    pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc1],povlook(gray)));
    pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc2],povlook(gray)));
    endfunction
</pre>
Anda memerlukan kacamata merah/cyan untuk menikmati efek berikut.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povanaglyph:
        povray(currentfile,w,h,aspect,exit); 

## Catatan Contoh 7

Dua bola Dandelin menyinggung kerucut dan bidang pemotong. Titik-titik singgung bola dengan bidang
adalah fokus elips irisan kerucut tersebut. Jari-jari kedua bola diperoleh dari kondisi jarak titik
pusat (pada sumbu kerucut) ke garis kerucut sama dengan jaraknya ke bidang, yaitu dengan a=2 diperoleh
pusat u=[1/3, 1] dan jari-jari [0.149071, 0.447214]. Bagian ini memerlukan Povray.


# Contoh 8: Geometri Bumi

Pada notebook ini, kita akan melakukan beberapa perhitungan pada bola. Fungsi-fungsinya
terdapat dalam file "spherical.e" di folder examples. Kita perlu memuat file tersebut terlebih
dahulu.


\>load "spherical.e";


Untuk memasukkan posisi geografis, kita gunakan vektor dengan dua koordinat dalam radian
(utara dan timur; nilai negatif untuk selatan dan barat). Berikut adalah koordinat Kampus
FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Posisi ini dapat dicetak dengan sposprint (spherical position print).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Mari kita tambahkan dua kota lagi, Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama kita hitung vektor dari satu titik ke titik lain pada bola ideal. Vektor ini berbentuk
[arah,jarak] dalam radian. Untuk menghitung jarak di bumi, kita kalikan dengan jari-jari bumi
pada lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Ini hampiran yang baik. Rutin-rutin berikut menggunakan hampiran yang lebih baik lagi. Pada
jarak sependek ini hasilnya hampir sama.


\>esdist(FMIPA,Semarang)-\>" km" // perkiraan jarak FMIPA-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak FMIPA-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(FMIPA,Semarang)-&gt;" km" // perkiraan jarak FMIPA-Semaran ...
                                 ^

Ada fungsi untuk arah (heading) yang memperhitungkan bentuk bumi yang elips. Sekali lagi,
hasilnya dicetak dengan cara yang lebih baik.


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut segitiga pada bola melebihi 180°.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Hal ini dapat digunakan untuk menghitung luas segitiga. Catatan: untuk segitiga kecil,
hasilnya tidak akurat karena kesalahan pengurangan pada asum-pi.


\>(asum-pi)\*rearth(48°)^2-\>" km^2" // perkiraan luas segitiga FMIPA-Solo-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan luas segitiga FMIPA-Solo-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    (asum-pi)*rearth(48°)^2-&gt;" km^2" // perkiraan luas segitiga FM ...
                                    ^

Ada fungsi untuk ini, yang menggunakan lintang rata-rata segitiga untuk menghitung jari-jari
bumi, dan menangani kesalahan pembulatan untuk segitiga yang sangat kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor pada posisi. Vektor memuat arah dan jarak, keduanya dalam
radian. Untuk memperoleh vektor digunakan svector, dan untuk menambahkan vektor ke posisi
digunakan saddvector.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi ini mengasumsikan bola ideal. Berikut hal yang sama pada bumi.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Mari kita beralih ke contoh yang lebih besar, Tugu Jogja dan Monas Jakarta (menggunakan Google
Earth untuk mencari koordinatnya).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya 429,66 km. Kita memperoleh hampiran yang baik.


\>esdist(Tugu,Monas)-\>" km" // perkiraan jarak Tugu Jogja - Monas Jakarta


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak Tugu Jogja - Monas Jakarta (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(Tugu,Monas)-&gt;" km" // perkiraan jarak Tugu Jogja - Mona ...
                             ^

Arahnya sama dengan yang dihitung di Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Namun, kita tidak lagi memperoleh posisi tujuan yang tepat jika arah dan jarak ditambahkan ke
posisi awal. Hal ini karena fungsi invers tidak dihitung secara eksak, melainkan memakai
hampiran jari-jari bumi di sepanjang lintasan.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Meskipun demikian, kesalahannya tidak besar.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja, kita tidak dapat berlayar dengan arah yang sama dari satu tujuan ke tujuan lain
jika ingin menempuh lintasan terpendek. Bayangkan Anda terbang ke arah timur laut dari
sebarang titik di bumi; Anda akan berputar spiral menuju kutub utara. Lingkaran besar tidak
mengikuti arah yang konstan!


Perhitungan berikut menunjukkan bahwa kita akan jauh melenceng dari tujuan yang benar jika
arah yang sama dipakai selama perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang kita tambahkan 10 kali sepersepuluh jarak, dengan arah ke Monas yang kita peroleh di
Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya jauh meleset.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, ambil dua titik di bumi pada lintang yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Lintasan terpendek dari P1 ke P2 bukan lingkaran lintang 30°, melainkan lintasan yang lebih
pendek yang pada P1 dimulai 10° lebih ke utara.


\>sdegprint(esdir(P1,P2))


         79.69°

Tetapi jika kita mengikuti arah kompas ini terus-menerus, kita akan berputar spiral menuju
kutub utara! Jadi arah harus disesuaikan sepanjang perjalanan. Untuk keperluan kasar, kita
sesuaikan setiap 1/10 jarak total.


\>p=P1;  dist=esdist(P1,P2); ...  
\>     loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;


         79.69°
         81.67°
         83.71°
         85.78°
         87.89°
         90.00°
         92.12°
         94.22°
         96.29°
         98.33°

Jaraknya belum tepat, karena akan muncul sedikit kesalahan jika kita mengikuti arah yang sama
terlalu lama.


\>skmprint(esdist(p,P2))


         0.203km

Kita memperoleh hampiran yang baik jika arah disesuaikan setiap 1/100 jarak total dari Tugu ke
Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk keperluan navigasi, kita dapat memperoleh urutan posisi GPS sepanjang lingkaran besar
menuju Monas dengan fungsi navigate.


\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>     loop 1 to rows(v); sposprint(v[#]), end;


    S 7°46.998' E 110°21.966'
    S 7°37.422' E 110°0.573'
    S 7°27.829' E 109°39.196'
    S 7°18.219' E 109°17.834'
    S 7°8.592' E 108°56.488'
    S 6°58.948' E 108°35.157'
    S 6°49.289' E 108°13.841'
    S 6°39.614' E 107°52.539'
    S 6°29.924' E 107°31.251'
    S 6°20.219' E 107°9.977'
    S 6°10.500' E 106°48.717'

Kita tulis fungsi yang menggambar bumi, kedua posisi, dan posisi-posisi di antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Sekarang gambar semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-139.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-139.png)

Atau gunakan plot3d untuk memperoleh tampilan anaglif. Hasilnya sangat bagus jika dilihat
dengan kacamata merah/cyan.


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-140.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-140.png)

## Catatan Contoh 8

Bumi didekati dengan bola (dan elipsoid untuk fungsi berawalan "es"). Lintasan terpendek antara dua
titik adalah busur lingkaran besar, sehingga arah (heading) harus terus diperbarui. Jarak Tugu Jogja -
Monas menurut EMT 431.57 km (Google Earth: 429.66 km), selisih sekitar 0.4 persen.


# Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan jarak titik pusat ke
titik-titik sudut segi-n tersebut (jari-jari lingkaran luar segi-n), r.


Petunjuk:


* 
Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah (360/n).

* 
Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n dan garis-garis yang
* melalui pusat dan saling membentuk sudut sebesar kelipatan (360/n).

* 
Untuk n ganjil, pilih salah satu titik sudut adalah di atas.

* 
Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik pusat.

* 
Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.


2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


- Misalkan persamaan parabolanya y= ax^2+bx+c.


- Substitusikan koordinat titik-titik yang diketahui ke persamaan tersebut.


- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya, misalnya A, B, C, D.


   - Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung (sisi-sisinya
merupakan garis singgung lingkaran yang sama yakni lingkaran dalam segi-4 tersebut).


   - Suatu segi-4 merupakan segi-4 garis singgung apabila keempat garis bagi sudutnya
bertemu di satu titik.


   - Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar lingkaran dalamnya.


   - Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis singgung apabila hasil kali
panjang sisi-sisi yang berhadapan sama.


4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya, misalnya P dan Q. Ingat
ellips dengan fokus P dan Q adalah tempat kedudukan titik-titik yang jumlah jarak ke P dan
ke Q selalu sama (konstan).


5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya, misalnya P dan Q. Ingat
ellips dengan fokus P dan Q adalah tempat kedudukan titik-titik yang selisih jarak ke P dan
ke Q selalu sama (konstan).


## Penyelesaian Latihan Akhir

## Soal 1: Segi-n beraturan

Titik sudut ke-k adalah O + r*(cos t_k, sin t_k) dengan t_k = a0 + 2*pi*k/n. Untuk n ganjil, a0 = pi/2
(satu titik sudut di atas); untuk n genap, a0 = 0 (dua titik sudut di kanan dan kiri sejajar pusat).


\>function segiN (O,n,r) ...


     if mod(n,2)==1 then a0=pi/2; else a0=0; endif;
     t=a0+2*pi*(0:n-1)/n;
     X=O[1]+r*cos(t); Y=O[2]+r*sin(t);
     setPlotRange(O[1]-1.4*r,O[1]+1.4*r,O[2]-1.4*r,O[2]+1.4*r);
     aspect(1);
     plotCircle(circleWithCenter(O,r),"");
     loop 1 to n
       j=mod(#,n)+1;
       plotSegment([X[#],Y[#]],[X[j],Y[j]],"");
       plotPoint([X[#],Y[#]],"");
     end;
     plotPoint(O,"O");
     return X_Y;
    endfunction
</pre>
\>V=segiN([0,0],3,3): // segitiga sama sisi


![images/TugasApkom11&12NirmalaEkaRasti25030630101-141.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-141.png)

\>V=segiN([0,0],4,3): // persegi


![images/TugasApkom11&12NirmalaEkaRasti25030630101-142.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-142.png)

\>V=segiN([0,0],5,3): // segi-5 beraturan


![images/TugasApkom11&12NirmalaEkaRasti25030630101-143.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-143.png)

\>V=segiN([0,0],6,3): // segi-6 beraturan


![images/TugasApkom11&12NirmalaEkaRasti25030630101-144.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-144.png)

\>V=segiN([0,0],7,3): // segi-7 beraturan


![images/TugasApkom11&12NirmalaEkaRasti25030630101-145.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-145.png)

Pemeriksaan: panjang sisi segi-n beraturan harus 2*r*sin(pi/n). Untuk n=7, r=3 nilainya 2.6061.


\>distance([V[1,1],V[2,1]],[V[1,2],V[2,2]]), 2\*3\*sin(pi/7)


    2.60330243471
    2.60330243471

## Soal 2: Parabola melalui tiga titik

Misalkan titik-titik (-2,3), (0,-1), (3,2) dan parabola y = qa*x^2+qb*x+qc. Substitusi titik-titik itu
memberi sistem persamaan linear 3x3 yang diselesaikan dengan operator "\".


\>X1=[-2,0,3]; Y1=[3,-1,2];

\>M3=[X1[1]^2,X1[1],1; X1[2]^2,X1[2],1; X1[3]^2,X1[3],1];

\>v3=M3\\Y1'; qa=v3[1]; qb=v3[2]; qc=v3[3]; v3'


    [0.6,  -0.8,  -1]

\>$solve([4\*qa-2\*qb+qc=3,qc=-1,9\*qa+3\*qb+qc=2],[qa,qb,qc]) // penyelesaian eksak


$$\left[ \left[ {\it qa}=\frac{3}{5} , {\it qb}=-\frac{4}{5} , 
 {\it qc}=-1 \right]  \right] $$Hasil: qa=3/5, qb=-4/5, qc=-1, jadi y = 0.6x^2 - 0.8x - 1 dengan titik puncak di x=2/3.


\>setPlotRange(-4,5,-3,8); aspect(1);

\>xx=linspace(-4,5,300); plot2d(xx,qa\*xx^2+qb\*xx+qc,add=1);

\>plotPoint([X1[1],Y1[1]],"P1"); plotPoint([X1[2],Y1[2]],"P2"); plotPoint([X1[3],Y1[3]],"P3"):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-147.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-147.png)

## Soal 3: Segi-4 garis singgung

Syarat: keempat garis bagi sudutnya bertemu di satu titik (pusat lingkaran dalam). Teorema Pitot:
segi-4 cembung adalah segi-4 garis singgung jika dan hanya jika AB+CD = BC+DA (jumlah sisi-sisi yang
berhadapan sama). Catatan: pada soal tertulis "hasil kali", padahal syarat yang benar adalah hasil JUMLAH.
Contoh trapesium siku-siku berikut menunjukkan hasil kali tidak berlaku sebagai syarat.


\>function tes4gs (A,B,C,D) ...


     g1=angleBisector(D,A,B); g2=angleBisector(A,B,C);
     g3=angleBisector(B,C,D); g4=angleBisector(C,D,A);
     Q1=lineIntersection(g1,g2); Q2=lineIntersection(g2,g3); Q3=lineIntersection(g3,g4);
     e=max(distance(Q1,Q2),distance(Q2,Q3));
     return [Q1[1],Q1[2],e];
    endfunction
</pre>
\>A=[0,0]; B=[6,0]; C=[3,4]; D=[0,4];

\>w=tes4gs(A,B,C,D) // [x,y,e]: pusat lingkaran dalam dan ukuran ketidaksesuaian


    [2,  2,  0]

\>sisi=[distance(A,B),distance(B,C),distance(C,D),distance(D,A)]


    [6,  5,  3,  4]

\>sisi[1]+sisi[3], sisi[2]+sisi[4] // jumlah sisi berhadapan (Pitot)


    9
    9

\>sisi[1]\*sisi[3], sisi[2]\*sisi[4] // hasil kali sisi berhadapan


    18
    20

Hasil: e=0 (keempat garis bagi sekutu), pusat [2,2]; jumlah 9 = 9; tetapi hasil kali 18 dan 20 tidak sama.
Gambar segi-4 beserta lingkaran dalamnya (jari-jari 2):


\>Pq=[w[1],w[2]]; rq=distance(Pq,projectToLine(Pq,lineThrough(A,B)));

\>setPlotRange(-1,7,-1,5); aspect(1);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,D,""); plotSegment(D,A,"");

\>plotPoint(Pq,"I"); plotCircle(circleWithCenter(Pq,rq),"Lingkaran dalam"):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-148.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-148.png)

Pembanding yang bukan segi-4 garis singgung: A=[0,0], B=[6,0], C=[5,4], D=[0,3].


\>w2=tes4gs([0,0],[6,0],[5,4],[0,3]) // e \> 0: garis bagi tidak sekutu


    [2.63068,  2.63068,  1.42324]

## Soal 4: Elips dengan fokus P dan Q

Elips adalah himpunan titik dengan jumlah jarak ke P dan Q sama dengan s (konstan). Pusat M=(P+Q)/2,
c=|PQ|/2, a=s/2, b=akar(a^2-c^2). Dengan vektor satuan u searah PQ dan v=turnLeft(u), titik elips adalah
M + a cos(t) u + b sin(t) v.


\>function elips (P,Q,s) ...


     M=(P+Q)/2; c=distance(P,Q)/2; a=s/2; b=sqrt(a^2-c^2);
     u=(Q-P)/norm(Q-P); v=turnLeft(u);
     t=linspace(0,2*pi,300);
     X=M[1]+a*cos(t)*u[1]+b*sin(t)*v[1];
     Y=M[2]+a*cos(t)*u[2]+b*sin(t)*v[2];
     plot2d(X,Y,add=1);
     plotPoint(P,"P"); plotPoint(Q,"Q"); plotPoint(M,"M");
     return X_Y;
    endfunction
</pre>
\>F1=[-1,-1]; F2=[3,2]; setPlotRange(-6,7,-6,7); aspect(1);

\>K=elips(F1,F2,8):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-149.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-149.png)

\>Tt=[K[1,50],K[2,50]]; distance(Tt,F1)+distance(Tt,F2) // harus 8


    8

Untuk F1=[-1,-1], F2=[3,2], s=8: c=2.5, a=4, b=3.1225. Jumlah jarak ke kedua fokus selalu 8.


## Soal 5: Hiperbola dengan fokus P dan Q

Hiperbola adalah himpunan titik dengan selisih jarak ke P dan Q (mutlak) sama dengan d (konstan). Di sini
a=d/2, c=|PQ|/2, b=akar(c^2-a^2), dan titik hiperbola adalah M +- a cosh(t) u + b sinh(t) v.
Asimtotnya adalah garis melalui M dengan arah a u +- b v. (Catatan: kalimat "Ingat ellips" pada soal
seharusnya "Ingat hiperbola".)


\>function hiperbola (P,Q,d) ...


     M=(P+Q)/2; c=distance(P,Q)/2; a=d/2; b=sqrt(c^2-a^2);
     u=(Q-P)/norm(Q-P); v=turnLeft(u);
     t=linspace(-2,2,300);
     X1=M[1]+a*cosh(t)*u[1]+b*sinh(t)*v[1]; Y1=M[2]+a*cosh(t)*u[2]+b*sinh(t)*v[2];
     X2=M[1]-a*cosh(t)*u[1]+b*sinh(t)*v[1]; Y2=M[2]-a*cosh(t)*u[2]+b*sinh(t)*v[2];
     plot2d(X1,Y1,add=1); plot2d(X2,Y2,add=1);
     color(5); plotLine(lineWithDirection(M,a*u+b*v),""); plotLine(lineWithDirection(M,a*u-b*v),""); color(1);
     plotPoint(P,"P"); plotPoint(Q,"Q"); plotPoint(M,"M");
     return [X1;Y1];
    endfunction
</pre>
\>F1=[-5,0]; F2=[5,0]; setPlotRange(-12,12,-10,10); aspect(1);

\>H1=hiperbola(F1,F2,6):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-150.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-150.png)

\>Th=[H1[1,200],H1[2,200]]; abs(distance(Th,F1)-distance(Th,F2)) // harus 6


    6

Untuk fokus [-5,0] dan [5,0] dengan d=6: a=3, b=4, persamaan x^2/9 - y^2/16 = 1, asimtot y = +-(4/3)x.


# Uraian Materi dan Soal dari Buku Teks

Sumber: D.C. Alexander dan G.M. Koeberlein, Elementary Geometry for College Students, Bab 8 (Luas
Poligon dan Lingkaran), Bagian 8.2 (Keliling dan Luas Poligon).


## Teori Singkat

Setengah keliling segitiga dengan sisi a, b, c adalah s = (a+b+c)/2.
Teorema (Rumus Heron): luas segitiga adalah L = akar( s(s-a)(s-b)(s-c) ).
Teorema (Rumus Brahmagupta): untuk segi-4 talibusur (siklik) dengan sisi a, b, c, d dan setengah
keliling s=(a+b+c+d)/2, luasnya L = akar( (s-a)(s-b)(s-c)(s-d) ). Rumus Heron adalah kasus d -&gt; 0.
Tripel Heron adalah tiga bilangan bulat sisi segitiga yang luasnya juga bilangan bulat.


## Penyelesaian dengan EMT

Pertama kita definisikan dua fungsi.


\>function luasHeron (a,b,c) ...


     s=(a+b+c)/2;
     return sqrt(s*(s-a)*(s-b)*(s-c));
    endfunction
</pre>
\>function luasBrahmagupta (a,b,c,d) ...


     s=(a+b+c+d)/2;
     return sqrt((s-a)*(s-b)*(s-c)*(s-d));
    endfunction
</pre>
Soal 9: segitiga bersisi 13 in, 14 in, 15 in. Soal 10: segitiga bersisi 10 cm, 17 cm, 21 cm.


\>luasHeron(13,14,15) // Soal 9, hasil 84 in^2


    84

\>luasHeron(10,17,21) // Soal 10, hasil 84 cm^2


    84

Soal 11: segi-4 talibusur ABCD, AB=39 mm, BC=52 mm, CD=25 mm, DA=60 mm.
Soal 12: segi-4 talibusur ABCD, AB=6 cm, BC=7 cm, CD=2 cm, DA=9 cm.


\>luasBrahmagupta(39,52,25,60) // Soal 11, hasil 1764 mm^2


    1764

\>luasBrahmagupta(6,7,2,9) // Soal 12, hasil 30 cm^2


    30

Soal 43: layang-layang bersisi 5 in, 12 in, 12 in, 5 in (talibusur). Soal 44: trapesium sama kaki
dengan alas 12 cm dan 28 cm serta kaki 10 cm (talibusur).


\>luasBrahmagupta(5,12,12,5) // Soal 43, hasil 60 in^2


    60

\>luasBrahmagupta(12,10,28,10) // Soal 44, hasil 120 cm^2


    120

Soal 45 dan 46: tripel Heron adalah sisi bulat dengan luas bulat.


\>h=[luasHeron(5,6,7),luasHeron(13,14,15),luasHeron(9,10,17),luasHeron(8,10,12)]


    [14.6969,  84,  36,  39.6863]

\>abs(h-floor(h+0.5))<1e-9 // 1 jika luas bulat


    [0,  1,  1,  0]

Hasil: (5,6,7) luas 14.697 bukan tripel Heron; (13,14,15) luas 84 tripel Heron;
(9,10,17) luas 36 tripel Heron; (8,10,12) luas 39.686 bukan tripel Heron.


## Verifikasi Geometris dengan Koordinat

Segitiga 13-14-15: C=[0,0], B=[14,0], A=[5,12] (CA=13, AB=15, BC=14). Luasnya dapat dibandingkan
dengan determinan, dan jari-jari lingkaran dalam serta lingkaran luarnya adalah r=L/s=4 dan R=abc/(4L)=65/8.


\>Ct=[0,0]; Bt=[14,0]; At=[5,12];

\>setPlotRange(-2,16,-2,14); aspect(1);

\>plotPoint(At,"A"); plotPoint(Bt,"B"); plotPoint(Ct,"C");

\>plotSegment(At,Bt,""); plotSegment(Bt,Ct,""); plotSegment(Ct,At,"");

\>abs(areaTriangle(At,Bt,Ct)) // 84


    84

\>cl=circleThrough(At,Bt,Ct); getCircleRadius(cl) // 8.125


    8.125

\>plotCircle(cl,"Lingkaran luar"):


![images/TugasApkom11&12NirmalaEkaRasti25030630101-151.png](images/TugasApkom11&12NirmalaEkaRasti25030630101-151.png)

Soal 44 secara koordinat: trapesium sama kaki A=[0,0], B=[28,0], C=[20,6], D=[8,6]. Titik D harus
terletak pada lingkaran luar segitiga ABC (bukti bahwa trapesium sama kaki adalah talibusur), dan luasnya
sama dengan (28+12)/2*6 = 120.


\>At=[0,0]; Bt=[28,0]; Ct=[20,6]; Dt=[8,6];

\>cl=circleThrough(At,Bt,Ct); O2=getCircleCenter(cl); R2=getCircleRadius(cl);

\>distance(O2,Dt)-R2 // sekitar 0, jadi ABCD talibusur


    0

\>abs(areaTriangle(At,Bt,Ct))+abs(areaTriangle(At,Ct,Dt)) // 120


    120

\>distance(At,Bt),distance(Bt,Ct),distance(Ct,Dt),distance(Dt,At) // 28, 10, 12, 10


    28
    Space between commands expected!
    Found: distance(Bt,Ct),distance(Ct,Dt),distance(Dt,At) // 28, 10, 12, 10 (character 100)
    You can disable this in the Options menu.
    Error in:
    distance(At,Bt),distance(Bt,Ct),distance(Ct,Dt),distance(Dt,At ...
                    ^

Soal 43 secara koordinat: layang-layang A=[0,0], B=[25/13,60/13], C=[13,0], D=[25/13,-60/13];
AB=AD=5, CB=CD=12, sudut di B dan D siku-siku, sehingga A, B, C, D terletak pada lingkaran berdiameter AC=13.


\>Ak=[0,0]; Bk=[25/13,60/13]; Ck=[13,0]; Dk=[25/13,-60/13];

\>distance(Ak,Bk), distance(Bk,Ck) // 5 dan 12


    5
    12

\>abs(areaTriangle(Ak,Bk,Ck))+abs(areaTriangle(Ak,Ck,Dk)) // 60


    60

\>getCircleRadius(circleThrough(Ak,Bk,Ck)) // 6.5


    6.5

{% endraw %}
