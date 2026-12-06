{% raw %}
# Menggambar Plot 3D dengan EMT
Nama: [isi nama]   NIM: [isi NIM]   Kelas: [isi kelas]


Catatan ini adalah pengantar plot 3D di Euler Math Toolbox (EMT). Plot 3D diperlukan untuk memvisualisasikan fungsi
dua variabel z = f(x,y).


Euler menggambar fungsi semacam ini dengan algoritma pengurutan (sorting) untuk menyembunyikan bagian yang berada di
belakang. Pada umumnya Euler memakai proyeksi sentral. Pandangan bawaan (default) adalah dari kuadran x-y positif
menuju titik asal x=y=z=0, tetapi angle=0° memandang searah sumbu y. Sudut pandang dan tinggi pandang dapat diubah.


Euler dapat menggambar:


* 
permukaan (surface) dengan bayangan (shading), garis ketinggian (level lines) atau rentang ketinggian (level ranges),

* 
awan titik (point cloud),

* 
kurva parametrik,

* 
permukaan implisit.


Grafik fungsi 3D digambar dengan perintah plot3d. Cara termudah adalah memplot ekspresi dalam x dan y. Parameter r
menentukan rentang plot di sekitar (0,0).


## Landasan Teori: Fungsi Dua Variabel dan Grafiknya

Fungsi dua variabel f memetakan setiap pasangan (x,y) di daerah asal D (subhimpunan bidang-xy) ke satu bilangan real
z. Grafiknya adalah himpunan titik di ruang berikut, yang umumnya berupa sebuah permukaan.


Kurva ketinggian (kurva kontur) dari f pada tinggi k adalah himpunan semua titik (x,y) yang memenuhi f(x,y)=k. Kurva
ini adalah proyeksi ke bidang-xy dari perpotongan permukaan dengan bidang z=k. Pada EMT, kurva ini digambar dengan
opsi &gt;contour atau level=....


Rujukan umum: bab fungsi dua peubah / fungsi multivariabel pada buku Kalkulus (misalnya Purcell atau Stewart).


## Contoh Awal: Fungsi x^2+sin(y)

\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-001.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-001.png)

Hasil: permukaan berbentuk 'talang' dengan penampang parabola terhadap x dan bergelombang sinus terhadap y. Karena
pada bentuk ini tinggi z = x^2 + sin(y) hanya menambah sinus pada parabola, setiap irisan sejajar sumbu-x berupa
parabola yang sama, hanya digeser naik-turun mengikuti sin(y).


\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-002.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-002.png)

Hasil: pada fungsi z = x^2 + x sin(y), suku x sin(y) membuat dasar parabola (titik terendahnya) bergeser ke kiri-kanan
secara periodik mengikuti y. Titik terendah untuk y tetap berada di x = -sin(y)/2, sehingga talangnya tampak
'berkelok' bergelombang.


## Tugas: Talang Bergelombang yang Melengkung

Soal: modifikasi gambar talang bergelombang di atas agar tidak lurus, melainkan melengkung/melingkar, baik melingkar
mendatar maupun melingkar turun/naik (seperti papan peluncur di kolam renang). Temukan rumusnya.


Gagasan: pandang u = x sebagai koordinat lebar (melintang talang) dan v = y sebagai koordinat panjang (sepanjang
talang). Bentuk penampang talang tetap diberikan oleh tinggi h(u,v) = u^2 + u sin(v). Agar talang melengkung, titik
(u,v) tidak lagi dipetakan ke (x,y) = (u,v), melainkan ke lintasan melingkar berjari-jari R yang sudutnya sebanding
dengan v.


(a) Melengkung mendatar (seperti busur lingkaran pada bidang-xy). Dengan R jari-jari lintasan pusat talang dan a
konstanta yang mengatur kelengkungan (sudut = v/a):


Untuk 0 = v = 6p dan a = 6, sudutnya berjalan dari 0 sampai p (setengah lingkaran). Agar talang tidak 'menabrak'
dirinya sendiri, pilih R &gt; 5 (lebar talang: -5 = u = 5).


\>R=15; a=6;

\>u=linspace(-5,5,40); v=linspace(0,6pi,300)';

\>X=(R+u)\*cos(v/a); Y=(R+u)\*sin(v/a); Z=u^2+u\*sin(v);

\>plot3d(X,Y,Z,\>hue,color=green,zoom=3.5,height=50°,angle=-30°):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-003.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-003.png)

(b) Melingkar turun/naik (spiral seperti papan peluncur kolam renang). Tambahkan suku linear k·v pada tinggi. Jika k &lt;
0 talang menurun sepanjang lintasan, jika k &gt; 0 talang menanjak. Untuk satu putaran penuh gunakan a = 3 (sudut v/3
berjalan dari 0 sampai 2p).


\>R=15; a=3; k=-0.8;

\>u=linspace(-5,5,40); v=linspace(0,6pi,400)';

\>X=(R+u)\*cos(v/a); Y=(R+u)\*sin(v/a); Z=u^2+u\*sin(v)+k\*v;

\>plot3d(X,Y,Z,\>hue,color=blue,zoom=3.5,height=40°,angle=-30°):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-004.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-004.png)

Hasil yang diharapkan: pada (a) talang bergelombang tampak melengkung membentuk busur setengah lingkaran di bidang
mendatar; pada (b) talang membentuk spiral satu putaran yang tingginya turun seiring bertambahnya v. Ubah k menjadi
+0.8 untuk versi menanjak, ubah a untuk mengatur seberapa besar belokannya, dan ubah R untuk mengatur lebar putaran.
(Catatan: plot3d menskalakan gambar ke dalam kubus satuan, sehingga perbandingan tinggi terhadap lebar pada gambar
bisa tampak berubah.)


# Fungsi Dua Variabel

Untuk menggambar grafik fungsi, gunakan:


* 
ekspresi sederhana dalam x dan y,

* 
nama fungsi dua variabel,

* 
atau matriks data.


Bawaan EMT adalah kerangka kawat (wire grid) berisi warna berbeda pada kedua sisi. Jumlah interval grid bawaan adalah
10, tetapi plot memakai 40x40 persegi panjang untuk membangun permukaan. Hal ini dapat diubah:


* 
n=40, n=[40,40]: jumlah subinterval (persegi panjang) pada tiap arah,

* 
grid=10, grid=[10,10]: jumlah garis grid pada tiap arah.


Pada contoh berikut dipakai n=40 dan grid=10 (bawaan).


\>plot3d("x^2+y^2"):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-005.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-005.png)

Hasil: paraboloid z = x^2 + y^2 yang terbuka ke atas, dengan titik terendah (0,0,0) pada rentang bawaan -1 = x,y = 1.


Interaksi pengguna dapat dilakukan dengan parameter &gt;user. Tombol yang dapat ditekan:


* 
kiri, kanan, atas, bawah: memutar sudut pandang,

* 
+, -: memperbesar/memperkecil (zoom),

* 
a: membuat anaglif (lihat bagian bawah),

* 
l: mengaktifkan/mengubah sumber cahaya (lihat bagian bawah),

* 
spasi: kembali ke pengaturan awal,

* 
return (enter): mengakhiri interaksi.


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Putar dengan tombol panah (tekan enter untuk selesai)"):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-006.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-006.png)

Rentang plot fungsi dapat ditentukan dengan:


* 
a,b: rentang x,

* 
c,d: rentang y,

* 
r: persegi simetris di sekitar (0,0),

* 
n: banyaknya subinterval plot.


Ada beberapa parameter untuk menskalakan fungsi atau mengubah tampilan grafik:


* 
fscale: menskalakan nilai fungsi (bawaan &lt;fscale, yaitu skala otomatis),

* 
scale: bilangan atau vektor 1x2 untuk menskalakan arah x dan y,

* 
frame: jenis bingkai (bawaan 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-007.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-007.png)

Hasil: fungsi Gauss berbentuk bukit lonceng dengan puncak di (0,0). Pembagi 5 pada eksponen membuat bukit lebih
melebar; n=80 membuat permukaan lebih halus.


Sudut pandang dapat diubah dengan berbagai cara:


* 
distance: jarak pandang ke plot,

* 
zoom: nilai pembesaran,

* 
angle: sudut terhadap sumbu-y negatif (dalam radian),

* 
height: tinggi pandang (dalam radian).


Nilai bawaan dapat dilihat atau diubah dengan fungsi view(). Fungsi ini mengembalikan parameter menurut urutan di
atas.


\>view


    [5,  2.6,  2,  0.4]

Jarak yang lebih dekat memerlukan zoom yang lebih kecil; efeknya mirip lensa sudut lebar. Pada contoh berikut,
angle=pi/2 dan height=0 memandang dari arah sumbu-y negatif; label sumbu-y disembunyikan pada keadaan ini.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-008.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-008.png)

Plot selalu memandang ke pusat kubus plot. Pusat ini dapat digeser dengan parameter center.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-009.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-009.png)

Plot diskalakan agar muat dalam kubus satuan, sehingga jarak atau zoom tidak perlu diubah menurut ukuran plot. Label
sumbu tetap menunjukkan ukuran sebenarnya. Jika penskalaan dimatikan dengan scale=false (ditulis &lt;scale), kita harus
memastikan sendiri bahwa plot muat di jendela dengan mengubah distance, zoom, dan center.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-010.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-010.png)

## Plot Kutub (Polar)

Plot kutub juga tersedia. Parameter polar=true (ditulis &gt;polar) menggambar plot kutub: daerah asalnya berupa cakram
(lingkaran), bukan persegi. Fungsi tetap harus berupa fungsi x dan y. Parameter fscale menskalakan fungsi dengan skala
sendiri; jika tidak, fungsi diskalakan agar muat di kubus.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-011.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-011.png)

\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-012.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-012.png)

## Rotasi Fungsi

Parameter rotate memutar fungsi satu peubah x mengelilingi sumbu:


* 
rotate=1: memakai sumbu-x,

* 
rotate=2: memakai sumbu-z.


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-013.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-013.png)

\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-014.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-014.png)

\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-015.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-015.png)

\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-016.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-016.png)

Hasil: sqrt(25-x^2) diputar mengelilingi sumbu-x menghasilkan belahan bola berjari-jari 5. x sin(x) diputar
mengelilingi sumbu-z menghasilkan permukaan bergelombang yang simetri putar terhadap sumbu-z.


Berikut plot dengan tiga ekspresi (x, y, dan z), yaitu permukaan parametrik (x, x^2+y^2, y).


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-017.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-017.png)

# Plot Kontur

Secara bawaan Euler menambahkan garis grid pada plot. Sebagai gantinya dapat dipakai garis ketinggian dan warna satu-
warna (hue) atau warna spektral. Euler dapat menggambar ketinggian fungsi dengan bayangan. Pada semua plot 3D, Euler
dapat membuat anaglif merah/cyan.


* 
&gt;hue: mengaktifkan bayangan cahaya sebagai pengganti kawat,

* 
&gt;contour: menggambar garis kontur otomatis pada plot,

* 
level=... (atau levels): vektor nilai untuk garis kontur.


Bawaan level="auto" menghitung beberapa garis ketinggian secara otomatis. Seperti terlihat pada plot, 'level'
sebenarnya berupa rentang-rentang ketinggian. Gaya bawaan dapat diubah. Pada plot kontur berikut dipakai grid lebih
halus 100x100, fungsi dan plot diskalakan, serta sudut pandang yang berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>     \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-018.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-018.png)

\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-019.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-019.png)

Pewarnaan bawaan memakai abu-abu. Rentang warna spektral juga tersedia:


* 
&gt;spectral: memakai skema spektral bawaan,

* 
color=...: memakai warna khusus atau skema spektral.


Pada plot berikut dipakai skema spektral bawaan dan jumlah titik diperbanyak (n=100) agar tampak sangat halus.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-020.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-020.png)

Alih-alih level otomatis, kita juga dapat menentukan sendiri nilai garis ketinggian. Hasilnya garis ketinggian tipis,
bukan rentang ketinggian.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-021.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-021.png)

Pada plot berikut dipakai dua pita ketinggian yang sangat lebar: dari -0.1 sampai 0.9, dan dari 0 sampai 1. Batas
level dimasukkan sebagai matriks dengan tiap baris berupa satu pita. Selain itu ditumpangkan grid dengan 10 interval
pada tiap arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-022.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-022.png)

Pada contoh berikut kita menggambar himpunan titik yang memenuhi persamaan implisit:


Dipakai satu garis ketinggian tipis (level=0).


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-023.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-023.png)

Dapat juga ditampilkan bidang kontur di bawah plot; warna dan jaraknya terhadap plot dapat ditentukan (cp, cpcolor,
cpdelta).


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-024.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-024.png)

Berikut beberapa gaya lain. Bingkai dimatikan (&lt;frame) dan dipakai berbagai skema warna untuk plot dan grid. Perintah
figure(2,2) membagi jendela menjadi 4 bagian.


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1);  ...  
\>     plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2);  ...  
\>     plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3);  ...  
\>     plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4);  ...  
\>     plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-025.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-025.png)

Ada beberapa skema spektral lain bernomor 1 sampai 9. Dapat pula dipakai color=nilai, dengan nilai berupa:


* 
spectral: rentang dari biru ke merah,

* 
white: rentang yang lebih pudar,

* 
yellowblue, purplegreen, blueyellow, greenred,

* 
blueyellow, greenpurple, yellowblue, redgreen.


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-026.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-026.png)

Sumber cahaya dapat diubah dengan tombol l dan tombol panah saat interaksi pengguna, atau dengan parameter:


* 
light: arah cahaya,

* 
amb: cahaya sekitar (ambient) antara 0 dan 1.


Perhatikan bahwa program tidak membedakan sisi-sisi plot dan tidak ada bayangan. Untuk bayangan diperlukan Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Tekan l dan tombol panah (enter untuk keluar)"):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-027.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-027.png)

Parameter color mengubah warna permukaan. Warna garis ketinggian juga dapat diubah.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-028.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-028.png)

Warna 0 memberikan efek pelangi khusus.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-029.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-029.png)

Permukaan juga dapat dibuat transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-030.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-030.png)

# Plot Implisit

Terdapat pula plot implisit tiga dimensi. Euler membuat irisan-irisan melalui objek. Fitur plot3d mencakup plot
implisit, yang menunjukkan himpunan nol dari fungsi tiga variabel. Penyelesaian persamaan


dapat divisualisasikan sebagai irisan sejajar bidang-xy, bidang-xz, dan bidang-yz:


* 
implicit=1: irisan sejajar bidang-yz,

* 
implicit=2: irisan sejajar bidang-xz,

* 
implicit=4: irisan sejajar bidang-xy.


Nilai-nilai ini dapat dijumlahkan (misalnya implicit=3 berarti irisan sejajar bidang-yz dan bidang-xz). Pada contoh
ini kita memplot himpunan


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-031.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-031.png)

Contoh berikut (permukaan dengan tiga faktor) pada percobaan sebelumnya menghasilkan pesan kesalahan 'Cannot combine a
41x41 and a 1x81 matrix'. Dugaan saya (belum teruji): nama c dan d bentrok dengan parameter c,d milik plot3d
(rentang-y), sehingga konstanta sebaiknya ditulis langsung sebagai angka. Silakan coba versi di bawah ini di EMT dan
catat hasilnya.


\>plot3d("((x^2+y^2-1)^2+(z^2-1)^2)\*((y^2+z^2-1)^2+(x^2-1)^2)\*((z^2+x^2-1)^2+(y^2-1)^2)-1",r=2,<frame,\>implicit,\>user):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-032.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-032.png)

\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-033.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-033.png)

# Plot Data 3D

Seperti plot2d, plot3d dapat menerima data. Untuk objek 3D kita perlu memberikan matriks nilai x, y, dan z, atau tiga
fungsi/ekspresi fx(x,y), fy(x,y), fz(x,y):


Karena x, y, z berupa matriks, diasumsikan (t,s) menelusuri sebuah grid persegi. Dengan demikian kita dapat menggambar
bayangan persegi panjang di ruang. Bahasa matriks Euler dapat dipakai untuk membuat koordinat secara efisien.


Pada contoh berikut dipakai vektor baris nilai t dan vektor kolom nilai s untuk memparameterkan permukaan bola. Pada
gambar kita dapat menandai daerah tertentu, di sini daerah kutub.


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-034.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-034.png)

Berikut contoh yang merupakan grafik suatu fungsi (z = t·s).


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-035.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-035.png)

Kita dapat membuat berbagai permukaan. Berikut permukaan yang sama tetapi dinyatakan sebagai fungsi x = y z:


\>plot3d(t\*s,t,s,angle=180°,grid=10):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-036.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-036.png)

Dengan usaha lebih, banyak permukaan dapat dibuat. Pada contoh berikut dibuat tampilan berbayang dari bola yang
terdistorsi. Koordinat bola yang biasa adalah


(Catatan: pada notebook asli komponen kedua tertulis sin(t) sin(s) dan komponen ketiga cos(s), padahal kode di bawah
memakai sin(t)cos(s) dan sin(s). Rumus di atas sudah disesuaikan dengan kode.) Bola ini kita distorsi dengan faktor


\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-037.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-037.png)

Awan titik juga dapat digambar. Untuk memplot titik data di ruang, diperlukan tiga vektor koordinat titik. Gaya titik
sama seperti pada plot2d dengan points=true.


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-038.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-038.png)

Kurva di ruang juga dapat digambar. Sebaiknya titik-titik kurva dihitung lebih dulu. Untuk kurva, gunakan barisan
koordinat dan parameter wire=true.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-039.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-039.png)

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-040.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-040.png)

\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-041.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-041.png)

Kurva pertama dan kedua adalah heliks (spiral); yang ketiga adalah lintasan acak (random walk) tiga dimensi.


EMT juga dapat memplot dalam mode anaglif. Untuk melihatnya diperlukan kacamata merah/cyan.


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-042.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-042.png)

Skema warna spektral sering dipakai karena menonjolkan ketinggian fungsi.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-043.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-043.png)

## Permukaan Parametrik

Euler juga dapat memplot permukaan parametrik, ketika parameternya adalah nilai x, y, dan z dari bayangan grid persegi
panjang di ruang. Pada demo berikut dibuat parameter u dan v, lalu koordinat ruang dibangkitkan darinya (pita Möbius).


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-044.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-044.png)

Berikut contoh yang lebih rumit, yang tampak megah dengan kacamata merah/cyan (simpul).


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-045.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-045.png)

# Plot Statistik

Plot batang (bar) juga dapat dibuat. Untuk itu diperlukan:


* 
x: vektor baris dengan n+1 elemen,

* 
y: vektor kolom dengan n+1 elemen,

* 
z: matriks nilai berukuran nxn.


z boleh lebih besar, tetapi hanya nxn nilai yang dipakai. Pada contoh, nilai dihitung dulu, lalu x dan y disesuaikan
agar vektornya berpusat pada nilai yang dipakai.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-046.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-046.png)

Permukaan dapat dipecah menjadi dua bagian atau lebih dengan disconnect.


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-047.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-047.png)

Jika kita memuat atau membangkitkan matriks data M dari berkas dan ingin memplotnya di 3D, kita dapat menskalakan
matriks ke [-1,1] dengan scale(M), atau memakai &gt;zscale. Ini dapat digabung dengan faktor skala individual yang
diterapkan tambahan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-048.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-048.png)

Contoh plot batang untuk data frekuensi: lima kali pelemparan dadu 100 kali, masing-masing dihitung banyaknya muncul
angka 1 sampai 6.


\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-049.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-049.png)

# Permukaan Benda Putar

Landasan teori: jika kurva bidang diputar mengelilingi sebuah sumbu, diperoleh permukaan benda putar. Untuk kurva y =
f(x), a = x = b, yang diputar mengelilingi sumbu-x, permukaannya dapat ditulis parametrik sebagai berikut. Volume
benda putarnya (metode cakram) adalah V = p?f(x)^2 dx.


Berikut kurva hati yang akan diputar. Gambar kurva hati dibuat dengan plot2d.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-050.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-050.png)

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


$$\left(y^2+x^2-1\right)^3-x^2\,y^3$$Kita ingin memutar kurva hati mengelilingi sumbu-y. Berikut ekspresi yang mendefinisikan hati tersebut:


Selanjutnya kita misalkan koordinat kutub x = r cos(a), y = r sin(a).


\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


$$\left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(
 3\,a\right)-2\,\sin a\right)\,r^5}{16}$$Ini memungkinkan kita mendefinisikan fungsi numerik yang menyelesaikan r jika a diberikan (dengan metode bisection).
Dengan fungsi itu kita dapat memplot hati yang diputar sebagai permukaan parametrik.


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-053.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-053.png)

Berikut plot 3D dari bentuk di atas yang diputar mengelilingi sumbu-z. Kita mendefinisikan fungsi yang menggambarkan
objeknya (permukaan implisit).


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
    endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-054.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-054.png)

# Plot 3D Khusus

Fungsi plot3d memang berguna, tetapi tidak memenuhi semua kebutuhan. Selain rutin yang lebih dasar, tersedia pula plot
berbingkai dari objek apa pun. Meskipun Euler bukan program 3D, ia dapat menggabungkan beberapa objek dasar. Kita
mencoba memvisualisasikan paraboloid beserta bidang singgungnya.


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Sekarang framedplot() memberikan bingkai dan mengatur sudut pandang.


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-055.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-055.png)

Dengan cara yang sama bidang kontur dapat digambar secara manual. Perhatikan bahwa plot3d() mengatur jendela menjadi
fullwindow() secara bawaan, sedangkan plotcontourplane() mengandaikan hal itu.


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplot(x,y,z):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-056.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-056.png)

# Animasi

Euler dapat memakai frame untuk menghitung animasi terlebih dahulu. Salah satu fungsi yang memakai teknik ini adalah
rotate. Fungsi ini mengubah sudut pandang dan menggambar ulang plot 3D, memanggil addpage() untuk setiap plot baru,
lalu menganimasikan seluruh plot. Silakan pelajari kode sumber rotate untuk detail lebih lanjut.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-057.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-057.png)

# Menggambar dengan Povray

Dengan berkas povray.e, Euler dapat membuat berkas Povray. Hasilnya sangat indah. Anda perlu memasang Povray (32bit
atau 64bit) dari http://www.povray.org/, lalu menaruh sub-direktori "bin" Povray di path lingkungan, atau mengisi
variabel "defaultpovray" dengan path lengkap ke "pvengine.exe".


Antarmuka Povray pada Euler membuat berkas Povray di direktori rumah pengguna dan memanggil Povray untuk memprosesnya.
Nama berkas bawaan adalah current.pov dan direktori bawaan adalah eulerhome(), biasanya c:\Users\NamaPengguna\Euler.
Povray menghasilkan berkas PNG yang dapat dimuat Euler ke dalam notebook. Untuk membersihkan berkas-berkas ini gunakan
povclear().


Fungsi pov3d sejiwa dengan plot3d. Fungsi ini dapat menggambar grafik fungsi f(x,y), atau permukaan dengan koordinat
X,Y,Z dalam matriks, termasuk garis ketinggian opsional. Fungsi ini menjalankan raytracer secara otomatis dan memuat
hasilnya ke notebook.


Selain pov3d(), banyak fungsi lain yang membuat objek Povray. Fungsi-fungsi ini mengembalikan string berisi kode
Povray untuk objek tersebut. Untuk memakainya, mulai berkas Povray dengan povstart(), tulis objek ke berkas adegan
dengan writeln(...), lalu akhiri dengan povend(). Secara bawaan raytracer berjalan dan PNG disisipkan ke notebook.


Fungsi objek memiliki parameter "look" yang berisi string kode Povray untuk tekstur dan hasil akhir (finish) objek.
Fungsi povlook() dapat dipakai untuk membuat string ini, dengan parameter warna, transparansi, Phong shading, dan
lain-lain.


Perhatikan bahwa Povray memakai sistem koordinat yang berbeda. Antarmuka ini menerjemahkan semua koordinat ke sistem
Povray, sehingga kita tetap dapat berpikir dalam sistem koordinat Euler, dengan sumbu-z mengarah vertikal ke atas dan
sumbu x,y,z mengikuti kaidah tangan kanan. Berkas povray harus dimuat lebih dulu.


\>load povray;


Pastikan direktori bin Povray ada di path. Jika tidak, ubah variabel berikut agar berisi path ke program Povray
(sesuaikan dengan lokasi pemasangan di komputer Anda).


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Sebagai kesan pertama, kita plot fungsi sederhana. Perintah berikut membuat berkas povray di direktori pengguna dan
menjalankan Povray untuk ray tracing. Jendela Povray akan terbuka, menjalankan berkas, lalu menutup sendiri. Karena
alasan keamanan, Anda akan ditanya apakah mengizinkan berkas exe dijalankan; tekan Cancel untuk menghentikan
pertanyaan berikutnya. Mungkin perlu menekan OK pada jendela Povray untuk menutup dialog awal.


\>plot3d("x^2+y^2",zoom=2):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-058.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-058.png)

\>pov3d("x^2+y^2",zoom=3);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Fungsi dapat dibuat transparan dengan hasil akhir lain, dan garis ketinggian dapat ditambahkan.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Kadang perlu mencegah penskalaan fungsi dan menskalakannya secara manual. Kita plot himpunan titik di bidang kompleks
yang hasil kali jaraknya ke 1 dan -1 sama dengan 1 (oval Cassini/lemniskat).


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

## Plot dengan Koordinat

Sebagai ganti fungsi, kita dapat memplot dengan koordinat. Seperti pada plot3d, diperlukan tiga matriks untuk
mendefinisikan objek. Pada contoh ini kita memutar sebuah fungsi mengelilingi sumbu-z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Pada contoh berikut kita memplot gelombang teredam yang dibangkitkan dengan bahasa matriks Euler. Ditunjukkan pula
bagaimana objek tambahan (bola) ditambahkan ke adegan pov3d. Perhatikan bahwa plot3d menskalakan plot agar muat dalam
kubus satuan.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Dengan metode shading lanjutan Povray, sangat sedikit titik pun dapat menghasilkan permukaan yang sangat mulus; trik
ini hanya tampak pada tepi dan bayangan. Untuk itu diperlukan vektor normal pada setiap titik matriks. Permukaan z =
x^2 y^3 memiliki persamaan [x,y,Z]. Kita hitung dua turunan terhadap x dan y, lalu hasil kali silangnya menjadi
normal.


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);

\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

Kita hanya memakai 25 titik.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Berikut simpul trefoil karya A. Busser di Povray (ada versi yang lebih baik di contoh bawaan: Examples\Trefoil Knot).
Untuk tampilan bagus dengan titik tidak terlalu banyak, ditambahkan vektor normal yang dihitung dengan Maxima.
Pertama, tiga fungsi koordinat sebagai ekspresi simbolik.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Kemudian dua vektor turunan terhadap x dan y, lalu normal sebagai hasil kali silang keduanya.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);

\>dn &= crossproduct(dx,dy);


Kita evaluasi semuanya secara numerik. Vektor normal adalah evaluasi ekspresi simbolik dn[i] untuk i=1,2,3 dengan
sintaks &amp;"ekspresi"(parameter). Ini alternatif dari cara pada contoh sebelumnya yang mendefinisikan dahulu ekspresi
simbolik NX, NY, NZ.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';

\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Kita juga dapat membuat grid di 3D dan kurva dengan povgrid().


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

# Objek Povray

Di atas kita memakai pov3d untuk memplot permukaan. Antarmuka povray pada Euler juga dapat membuat objek Povray.
Objek-objek ini disimpan sebagai string di Euler dan perlu ditulis ke berkas Povray. Keluaran dimulai dengan
povstart().


\>povstart(zoom=4);


Pertama kita definisikan tiga silinder dan simpan dalam string di Euler. Fungsi povx() dan sejenisnya hanya
mengembalikan vektor [1,0,0] (dan seterusnya).


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
String tersebut berisi kode Povray yang belum perlu kita pahami pada tahap ini.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

Seperti terlihat, tiap objek diberi tekstur dengan tiga warna berbeda. Hal itu dilakukan povlook(), yang mengembalikan
string berisi kode Povray yang relevan. Kita dapat memakai warna bawaan Euler atau mendefinisikan warna sendiri,
menambah transparansi, atau mengubah cahaya sekitar.


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Sekarang kita definisikan objek irisan (intersection) dan tulis hasilnya ke berkas. Irisan tiga silinder yang saling
tegak lurus sulit dibayangkan jika belum pernah melihatnya.


\>writeln(povintersection([c1,c2,c3]));

\>povend;


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Fungsi-fungsi berikut membangkitkan fraktal secara rekursif. Fungsi pertama menunjukkan cara Euler menangani objek
Povray sederhana. Fungsi povbox() mengembalikan string yang berisi koordinat kotak, tekstur, dan finish.


\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
<pre class="udf">     if n==1 then writeln(onebox(x,y,z,h));
     else
       h=h/3;
       fractal(x,y,z,h,n-1);
       fractal(x+2*h,y,z,h,n-1);
       fractal(x,y+2*h,z,h,n-1);
       fractal(x,y,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z,h,n-1);
       fractal(x+2*h,y,z+2*h,h,n-1);
       fractal(x,y+2*h,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z+2*h,h,n-1);
       fractal(x+h,y+h,z+h,h,n-1);
     endif;
    endfunction
</pre>
\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Selisih (difference) memungkinkan kita memotong satu objek dari objek lain. Seperti irisan, ia termasuk objek CSG pada
Povray. Untuk demonstrasi ini kita mendefinisikan objek di Povray, bukan string di Euler; definisi langsung ditulis ke
berkas. Koordinat kotak -1 berarti [-1,-1,-1].


\>povstart(light=[5,-5,5],fade=10);

\>povdefine("mycube",povbox(-1,1));

\>c1=povobject("mycube",povlook(red));

\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);

\>writeln(povdifference(c1,c2));

\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

## Fungsi Implisit di Povray

Povray dapat memplot himpunan f(x,y,z)=0, seperti parameter implicit pada plot3d, tetapi hasilnya jauh lebih bagus.
Sintaks fungsinya sedikit berbeda: keluaran ekspresi Maxima atau Euler tidak dapat dipakai (gunakan pow(x,2), bukan
x^2).


\>povstart(angle=25°,height=10°); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(angle=70°,height=50°,zoom=4);

\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Percobaan dengan persamaan tiga faktor (versi Povray) pada notebook awal menghasilkan 'Povray error!'. Kemungkinan
penyebabnya (dugaan, perlu diuji) adalah sintaks ekspresi yang terlalu panjang atau variabel c dan d yang tidak
dikenal Povray. Catat hasil percobaan Anda sendiri di sini.


## Objek Mesh

Pada contoh ini ditunjukkan cara membuat objek mesh dan menggambarnya dengan informasi tambahan. Kita ingin
memaksimumkan xy dengan kendala x+y=1 dan memperlihatkan bahwa garis ketinggian menyinggung kendala di titik optimum
(metode pengali Lagrange). Objek terlalu besar untuk disimpan sebagai string, sehingga didefinisikan dalam berkas
Povray dengan #declare; fungsi povtriangles() melakukannya otomatis dan dapat menerima vektor normal seperti pov3d().


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);

\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);

\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);

\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));

\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));

\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));

\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

## Anaglif di Povray

Untuk membuat anaglif bagi kacamata merah/cyan, Povray harus berjalan dua kali dari posisi kamera berbeda. Ia membuat
dua berkas Povray dan dua berkas PNG yang dimuat dengan loadanaglyph(). Tentu saja diperlukan kacamata merah/cyan.
Fungsi pov3d() memiliki sakelar sederhana untuk anaglif.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Jika membuat adegan dengan objek, pembuatan adegan harus ditaruh dalam sebuah fungsi dan dijalankan dua kali dengan
nilai parameter anaglyph yang berbeda. Fungsi povanaglyph() melakukan semuanya; parameternya seperti gabungan
povstart() dan povend().


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90°));
      cly=povobject(cl,rotate=yrotate(90°));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
\>povanaglyph("myscene",zoom=4.5);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povanaglyph:
        povray(currentfile,w,h,aspect,exit); 

## Mendefinisikan Objek Sendiri

Antarmuka povray Euler memuat banyak objek, tetapi kita tidak dibatasi olehnya. Kita dapat membuat objek sendiri yang
menggabungkan objek lain atau objek yang sepenuhnya baru. Sebagai contoh, torus (donat). Perintah Povray untuk torus
adalah "torus", sehingga kita mengembalikan string berisi perintah itu beserta parameternya. Torus selalu berpusat di
titik asal.


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Sekarang kedua objek ditempatkan dalam satu adegan, dengan Phong shading.


\>load povray;

\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>   povend(h=320,w=480);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Catatan: povend() memanggil Povray, tetapi jika ada kesalahan, galatnya tidak ditampilkan. Karena itu gunakan
povend(&lt;exit) bila ada yang tidak berhasil; jendela Povray akan tetap terbuka. Pada percobaan awal muncul pesan
'Function povstart not found', yang berarti berkas povray belum dimuat; jalankan load povray; lebih dulu (sudah
ditambahkan di atas).


Berikut contoh yang lebih rumit: program linear. Kita selesaikan


lalu menampilkan titik-titik layak (feasible) dan titik optimum dalam plot 3D.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];

\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Hasilnya x = (0, 1, 0.5), jadi soal ini memiliki penyelesaian dengan nilai maksimum c·x = 1.5. Selanjutnya
didefinisikan dua objek. Yang pertama adalah bidang/setengah ruang a·x = b.


\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
Fungsi adm membentuk irisan semua setengah ruang dan sebuah kubus; hasilnya adalah daerah layak. Sekarang adegan dapat
digambar. Lingkaran di sekitar titik optimum, panah arah optimum, dan teks ditambahkan.


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>   writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));

\>writeln(povarrow(x,c\*0.5,povlook(red)));

\>writeln(povtext("Masalah Linear",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

## Contoh Lain

Contoh Povray lain di Euler dapat dilihat pada berkas: Examples/Dandelin Spheres, Examples/Donat Math,
Examples/Trefoil Knot, dan Examples/Optimization by Affine Scaling.


# Tambahan: Teori dan Contoh Soal Kurva/Permukaan 3D

Bagian ini melengkapi catatan dengan uraian teori dari buku Kalkulus (fungsi multivariabel, permukaan kuadrik, bidang
singgung, dan permukaan parametrik) dan contoh soal beserta penyelesaiannya dengan EMT. Sebelum dijalankan, setiap
contoh sebaiknya dicoba dan hasil pengamatan Anda dicatat di bawah perintahnya.


## 1. Permukaan Kuadrik

Permukaan kuadrik adalah grafik persamaan derajat dua dalam x, y, z. Bentuk-bentuk bakunya (a, b, c &gt; 0):


* 
Elipsoid: x^2/a^2 + y^2/b^2 + z^2/c^2 = 1

* 
Paraboloid elips: z = x^2/a^2 + y^2/b^2

* 
Paraboloid hiperbolik (pelana): z = x^2/a^2 - y^2/b^2

* 
Kerucut elips: z^2 = x^2/a^2 + y^2/b^2

* 
Hiperboloid berdaun satu: x^2/a^2 + y^2/b^2 - z^2/c^2 = 1

* 
Hiperboloid berdaun dua: z^2/c^2 - x^2/a^2 - y^2/b^2 = 1


Teknik menggambar: irisan permukaan dengan bidang z = k menghasilkan kurva ketinggian; irisan dengan bidang x = k atau
y = k menghasilkan parabola, hiperbola, atau elips (disebut jejak/trace).


*** Soal 1.1 Paraboloid elips


Soal: Gambarlah paraboloid elips berikut dan jelaskan bentuk irisan-irisannya.


\>plot3d("x^2/4+y^2/9",r=3,\>hue,\>contour,\>spectral,zoom=3):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-059.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-059.png)

Penjelasan: irisan dengan bidang z = k &gt; 0 berupa elips x^2/(4k) + y^2/(9k) = 1 sehingga garis kontur pada plot berupa
elips sepusat dengan sumbu panjang searah sumbu-y (karena 9 &gt; 4). Irisan dengan x = 0 adalah parabola z = y^2/9 yang
lebih 'lebar' daripada irisan y = 0 yaitu z = x^2/4. Titik terendah di (0,0,0).


*** Soal 1.2 Paraboloid hiperbolik (pelana)


Soal: Gambarlah permukaan pelana z = x^2 - y^2 beserta garis ketinggiannya.


\>plot3d("x^2-y^2",r=2,\>hue,\>contour,\>spectral,n=80,angle=30°,height=30°):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-060.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-060.png)

Penjelasan: sepanjang sumbu-x permukaan melengkung ke atas (parabola z = x^2), sedangkan sepanjang sumbu-y melengkung
ke bawah (z = -y^2). Titik (0,0,0) adalah titik pelana: gradien nol tetapi bukan maksimum maupun minimum. Garis kontur
z = k berupa hiperbola; untuk k = 0 berupa dua garis lurus y = ±x.


*** Soal 1.3 Kerucut


Soal: Gambarlah kerucut z = sqrt(x^2+y^2) untuk -2 = x,y = 2.


\>plot3d("sqrt(x^2+y^2)",r=2,\>hue,\>contour,n=60,color=orange):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-061.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-061.png)

Penjelasan: ini adalah setengah atas kerucut z^2 = x^2 + y^2. Garis kontur berupa lingkaran sepusat dengan jari-jari
k. Di titik (0,0) fungsi tidak terdiferensialkan (ujung kerucut lancip), tampak sebagai puncak runcing di dasar.


*** Soal 1.4 Elipsoid (bentuk parametrik)


Soal: Gambarlah elipsoid dengan setengah sumbu 2, 3, dan 1.


Pemecahan: elipsoid tidak berupa grafik fungsi tunggal, sehingga dipakai parametrisasi koordinat bola (t sudut azimut,
s sudut lintang):


\>t=linspace(0,2pi,120); s=linspace(-pi/2,pi/2,60)'; ...  
\>   plot3d(2\*cos(s)\*cos(t),3\*cos(s)\*sin(t),sin(s),\>hue,color=green,<frame,zoom=3.5):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-062.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-062.png)

Penjelasan: dengan mensubstitusi ke persamaan elipsoid diperoleh cos²s cos²t + cos²s sin²t + sin²s = 1, sehingga semua
titik berada pada permukaan. Karena plot3d menskalakan ke kubus satuan, perbandingan sumbu 2:3:1 mungkin tampak
berubah; gunakan scale=[...] atau &lt;scale bila ingin proporsi asli.


*** Soal 1.5 Hiperboloid berdaun satu


Soal: Gambarlah hiperboloid berdaun satu x^2 + y^2 - z^2 = 1 untuk -2 = z = 2.


\>u=linspace(-2,2,60)'; t=linspace(0,2pi,100); ...  
\>   plot3d(sqrt(1+u^2)\*cos(t),sqrt(1+u^2)\*sin(t),u,\>hue,color=blue,zoom=3.5,height=20°):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-063.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-063.png)

Penjelasan: setiap irisan z = u berupa lingkaran berjari-jari sqrt(1+u^2), minimum 1 di z = 0 (pinggang hiperboloid),
membesar ke arah atas dan bawah. Permukaan ini juga merupakan permukaan bergaris (ruled surface).


## 2. Bidang Singgung dan Pendekatan Linear

Jika f terdiferensialkan di (x0,y0), bidang singgung pada grafik z = f(x,y) di titik (x0,y0,f(x0,y0)) adalah


Vektor normalnya (f_x, f_y, -1). Bidang ini adalah pendekatan linear terbaik bagi f di sekitar titik itu.


*** Soal 2.1


Soal: Tentukan bidang singgung pada permukaan z = (x^2+y^2)/2 di titik (0.5, 0.5), lalu gambarlah keduanya.


Penyelesaian: f(0.5,0.5) = 0.25, f_x = x = 0.5, f_y = y = 0.5. Jadi bidang singgungnya:


\>function myplot ...


      y=0:0.01:1; x=(0:0.01:1)';
      plot3d(x,y,0.5*x+0.5*y-0.25,<scale,<frame,>hue,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
\>framedplot("myplot",[0,1,0,1,0,1],angle=-45°, ...  
\>     center=[0,0,-0.7],zoom=6):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-064.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-064.png)

Penjelasan: bidang oranye menyinggung paraboloid di (0.5, 0.5, 0.25) dan berada di bawah permukaan di titik-titik lain
(karena paraboloid cembung). Untuk memeriksa hasil hitungan, gunakan Maxima di EMT:


\>&diff((x^2+y^2)/2,x), &diff((x^2+y^2)/2,y)


    
                                      x
    
    
                                      y
    

## 3. Permukaan Parametrik

Permukaan parametrik dinyatakan sebagai r(u,v) = (x(u,v), y(u,v), z(u,v)) dengan (u,v) di suatu daerah D. Vektor
normalnya adalah hasil kali silang r_u × r_v, dan luas permukaannya A = ? |r_u × r_v| du dv.


*** Soal 3.1 Torus


Soal: Gambarlah torus dengan jari-jari besar R = 3 dan jari-jari tabung r = 1.


\>t=linspace(0,2pi,100); s=linspace(0,2pi,50)'; ...  
\>   plot3d((3+cos(s))\*cos(t),(3+cos(s))\*sin(t),sin(s),\>hue,color=red,<frame,zoom=4,height=45°):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-065.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-065.png)

Penjelasan: parameter t memutar lingkaran penampang mengelilingi sumbu-z, sedangkan s menelusuri lingkaran penampang
berjari-jari 1 yang pusatnya berjarak 3 dari sumbu-z. Luas permukaan torus A = 4p²Rr = 12p² ˜ 118,4.


*** Soal 3.2 Helikoid


Soal: Gambarlah helikoid (permukaan tangga spiral) berikut.


\>u=linspace(-2,2,40); v=linspace(0,4pi,200)'; ...  
\>   plot3d(u\*cos(v),u\*sin(v),v,\>hue,color=blue,zoom=3.5,height=30°):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-066.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-066.png)

Penjelasan: untuk v tetap, u menelusuri garis lurus mendatar yang berputar sambil naik ketika v bertambah. Permukaan
ini juga bergaris (ruled), mirip tangga spiral atau mata bor.


*** Soal 3.3 Permukaan benda putar: fungsi gelombang teredam


Soal: Gambarlah permukaan yang terjadi jika kurva z = e^(-r) cos(3r) diputar mengelilingi sumbu-z.


\>plot3d("exp(-sqrt(x^2+y^2))\*cos(3\*sqrt(x^2+y^2))",r=4,n=100,\>hue,\>contour,\>spectral,zoom=3.5,height=40°):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-067.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-067.png)

Penjelasan: fungsi hanya bergantung pada jarak ke sumbu-z, sehingga permukaannya simetri putar: riak lingkaran yang
amplitudonya mengecil secara eksponensial. Garis kontur berupa lingkaran sepusat.


## 4. Titik Kritis dan Nilai Ekstrem

Titik kritis fungsi f(x,y) adalah titik yang memenuhi f_x = 0 dan f_y = 0. Uji turunan kedua: D = f_xx f_yy -
(f_xy)^2. Jika D &gt; 0 dan f_xx &gt; 0 maka minimum lokal; D &gt; 0 dan f_xx &lt; 0 maksimum lokal; D &lt; 0 titik pelana.


*** Soal 4.1


Soal: Tentukan dan klasifikasikan titik kritis fungsi berikut, lalu gambar grafiknya.


Penyelesaian: f_x = 3x^2 - 3 = 0 ? x = ±1; f_y = 2y = 0 ? y = 0. Titik kritis (1,0) dan (-1,0). f_xx = 6x, f_yy = 2,
f_xy = 0 sehingga D = 12x. Di (1,0): D = 12 &gt; 0 dan f_xx = 6 &gt; 0, minimum lokal f = -2. Di (-1,0): D = -12 &lt; 0, titik
pelana, f = 2.


\>plot3d("x^3-3\*x+y^2",a=-2,b=2,c=-2,d=2,\>hue,\>contour,\>spectral,n=80,angle=40°):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-068.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-068.png)

\>&solve([diff(x^3-3\*x+y^2,x)=0,diff(x^3-3\*x+y^2,y)=0],[x,y])


    
                      [[x = 1, y = 0], [x = - 1, y = 0]]
    

Penjelasan: pada plot tampak lembah di sekitar (1,0) dan titik pelana di (-1,0). Perintah Maxima kedua memeriksa titik
kritis secara simbolik.


## 5. Volume di Bawah Permukaan

Volume benda di bawah grafik z = f(x,y) di atas daerah persegi panjang R = [a,b]×[c,d] adalah integral lipat dua.


*** Soal 5.1


Soal: Hitunglah volume di bawah paraboloid z = 4 - x^2 - y^2 di atas persegi [-1,1]×[-1,1], dan gambarlah daerahnya.


Penyelesaian: integral dalam: ?(4-x^2-y^2)dy dari -1 sampai 1 = 8 - 2x^2 - 2/3. Integral luar: ?(22/3 - 2x^2)dx dari
-1 sampai 1 = 44/3 - 4/3 = 40/3 ˜ 13,33. Jadi V = 40/3.


\>plot3d("4-x^2-y^2",a=-1,b=1,c=-1,d=1,\>hue,\>contour,\>spectral,zoom=3.5):


![images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-069.png](images/TugasApkom7&8NirmalaEkaRasti25030630101%20(2)-069.png)

\>&integrate(integrate(4-x^2-y^2,y,-1,1),x,-1,1)


    
                                      40
                                      --
                                      3
    

Penjelasan: grafik menunjukkan atap berbentuk kubah di atas persegi; perintah Maxima mengembalikan 40/3 sehingga cocok
dengan hitungan manual.


# Catatan Akhir

Daftar periksa sebelum mengumpulkan: (1) isi Nama, NIM, dan Kelas; (2) jalankan seluruh perintah di EMT dan catat
pengamatan di bawah masing-masing perintah; (3) simpan notebook dengan NIM pada nama berkas, lalu ekspor ke PDF; (4)
rapikan dalam MS Word dan unggah ke Google Drive sesuai aturan penamaan berkas.


{% endraw %}
