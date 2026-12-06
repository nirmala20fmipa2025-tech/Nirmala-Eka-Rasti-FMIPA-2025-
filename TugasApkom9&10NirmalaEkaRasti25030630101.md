{% raw %}
# Catatan Kalkulus dengan EMT
Nama: ...   NIM: ...


Materi: Fungsi, Limit, Turunan, Integral, Aplikasi Integral, Barisan dan Deret.
Tekan ENTER pada setiap baris perintah (diawali &gt;) untuk melihat hasilnya. Edit perintah lalu ENTER lagi untuk mencoba variasi.
Perintah yang bertanda (baru) adalah tambahan; hasilnya sudah saya cocokkan dengan Python, tetapi belum dijalankan di EMT.


# Fungsi

Fungsi dapat didefinisikan dengan := (numerik), &amp;= (simbolik, dapat dihitung numerik), &amp;&amp;= (simbolik murni), atau sebagai program (function ... endfunction).


\>function f(x) := 2\*x^2+exp(sin(x))

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

\>f(0:10)


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>function g(x) := sqrt(x^2-3\*x)/(x+1)

\>g(3), g(0)


    0
    0

\>f(g(5)), g(f(5))


    2.20920171961
    0.950898070639

\>function h(x) := f(g(x))

\>h(5)


    2.20920171961

\>aspect(1.5); plot2d("f(x)",-3,3):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-001.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-001.png)

Di x=1 nilai x^2-3x negatif sehingga g(1) kompleks dan fungsi numerik memberi galat. Komposisi tidak komutatif: f(g(5)) tidak sama dengan g(f(5)).


Fungsi bercabang harus ditulis sebagai program; kata map membuat fungsi menerima vektor.


\>function map f(x) ...


    
    endfunction
</pre>
\>f(1), f(-2), f(-5:5)

\>plot2d("f(x)",-5,5):


    A function returned no value. Cannot assign this to a variable.
    %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

\>function f(x) &= 2\*E^x


    
                                        x
                                     2 E
    

\>function g(x) &= 3\*x+1


    
                                   3 x + 1
    

\>function h(x) &= f(g(x))


    
                                     3 x + 1
                                  2 E
    

## Latihan: enam fungsi berbeda jenis (baru)

\>function p(x) := x^3-6\*x^2+11\*x-6

\>function r(x) := (x+1)/(x^2-4)

\>function t(x) := sin(2\*x)+cos(x)

\>function e2(x) := 2^x

\>function l(x) := log(x^2+1)

\>p(1:4), t(0), t(pi/2), e2(-2:3), l(0), l(1), r(0), r(3)


    [0,  0,  0,  6]
    1
    0
    [0.25,  0.5,  1,  2,  4,  8]
    0
    0.69314718056
    -0.25
    0.8

\>plot2d("x^3-6\*x^2+11\*x-6",-0.5,4):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-002.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-002.png)

\>plot2d("(x+1)/(x^2-4)",-6,6,-8,8):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-003.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-003.png)

\>plot2d("sin(2\*x)+cos(x)",-2\*pi,2\*pi):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-004.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-004.png)

\>plot2d("2^x",-3,4):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-005.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-005.png)

\>plot2d("log(x^2+1)",-5,5):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-006.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-006.png)

p(x)=(x-1)(x-2)(x-3) sehingga akarnya 1, 2, 3. r tidak terdefinisi di x=2 dan x=-2 (asimtot tegak). l(x) selalu terdefinisi karena x^2+1&gt;0.


## Fungsi dua variabel (baru)

\>function F(x,y) := sin(x)\*cos(y)

\>F(0,0), F(pi/2,0), F(pi/2,pi), F(1,2)


    0
    1
    -1
    -0.350175488374

\>plot3d("sin(x)\*cos(y)",-3,3,-3,3):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-007.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-007.png)

\>plot2d("sin(x)\*cos(y)",-3,3,-3,3,level=-1:0.2:1):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-008.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-008.png)

F(pi/2,0)=1 maksimum dan F(pi/2,pi)=-1 minimum. F(1,2)=sin 1 cos 2 = -0.350176.


# Menghitung Limit

Gunakan limit(f,x,a) dengan opsi plus (limit kanan) atau minus (limit kiri). Titik tak hingga: inf dan minf. Hasil dapat berupa nilai, und (tak terdefinisi), ind (tak tentu terbatas), atau infinity (tak hingga kompleks). showev menampilkan perhitungan lengkap.


\>$limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


$$-\frac{4}{5}$$\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-010.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-010.png)

\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


$$4$$\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-012.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-012.png)

\>$limit(cot(7\*h)/cot(5\*h),h,0)


$$\frac{5}{7}$$\>$showev('limit(1/(2\*x-1),x,0))


$$\lim_{x\rightarrow 0}{\frac{1}{2\,x-1}}=-1$$\>$showev('limit((x^2-3\*x-10)/(x-5),x,5))


$$\lim_{x\rightarrow 5}{\frac{x^2-3\,x-10}{x-5}}=7$$\>$showev('limit(sqrt(x^2+x)-x,x,inf))


$$\lim_{x\rightarrow \infty }{\sqrt{x^2+x}-x}=\frac{1}{2}$$\>$showev('limit(abs(x-1)/(x-1),x,1,minus))


$$\lim_{x\uparrow 1}{\frac{\left| x-1\right| }{x-1}}=-1$$\>$showev('limit(sin(x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x}{x}}=1$$\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-019.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-019.png)

\>$showev('limit(sin(x^3)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x^3}{x}}=0$$\>$showev('limit((1+1/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{1}{x}+1\right)^{x}}=e$$\>$showev('limit((1+k/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{k}{x}+1\right)^{x}}=e^{k}$$\>$showev('limit((1+x)^(1/x),x,0))


$$\lim_{x\rightarrow 0}{\left(x+1\right)^{\frac{1}{x}}}=e$$\>$showev('limit((E^x-E^2)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{e^{x}-e^2}{x-2}}=e^2$$\>$showev('limit(sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)}={\it ind}$$\>$showev('limit(sin(1/x),x,inf))


$$\lim_{x\rightarrow \infty }{\sin \left(\frac{1}{x}\right)}=0$$\>plot2d("sin(1/x)",-5,5):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-027.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-027.png)

Koreksi: limit x sin x/(1-cos x) di x=0 bernilai 2 (hasil 4 adalah untuk 2x sin x/(1-cos x)); fungsi diskontinu di x=0, bukan x=3.
Limit log(x) di minf dan (-2)^x di inf dilaporkan 'infinity', yaitu tak hingga kompleks.


## Latihan limit (baru)

\>$showev('limit((x^2-1)/(x-1),x,1))


$$\lim_{x\rightarrow 1}{\frac{x^2-1}{x-1}}=2$$\>$showev('limit(sin(5\*x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin \left(5\,x\right)}{x}}=5$$\>$showev('limit((sqrt(x+4)-2)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sqrt{x+4}-2}{x}}=\frac{1}{4}$$\>$showev('limit((3\*x^2+2\*x)/(x^2+1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{3\,x^2+2\,x}{x^2+1}}=3$$\>$showev('limit((1+2/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{2}{x}+1\right)^{x}}=e^2$$\>$showev('limit((1-cos(2\*x))/x^2,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos \left(2\,x\right)}{x^2}}=2$$\>$showev('limit(1/(x-2),x,2,plus))


$$\lim_{x\downarrow 2}{\frac{1}{x-2}}=\infty $$\>$showev('limit(1/(x-2),x,2,minus))


$$\lim_{x\uparrow 2}{\frac{1}{x-2}}= -\infty $$\>plot2d("(x^2-1)/(x-1)",-1,3); plot2d(1,2,\>points,style="ow",\>add):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-036.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-036.png)

\>plot2d("sin(5\*x)/x",-1,1); plot2d(0,5,\>points,style="ow",\>add):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-037.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-037.png)

\>plot2d("(1+2/x)^x",1,200); plot2d("E^2",1,200,\>add):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-038.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-038.png)

Hasil yang benar: 2, 5, 1/4, 3, e^2, 2, +inf (kanan), -inf (kiri).


# Turunan Fungsi

\>$showev('limit(((x+h)^n-x^n)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{n}-x^{n}}{h}}=n\,x^{n
 -1}$$Bukti: (x+h)^n = x^n + n x^(n-1) h + C(n,2) x^(n-2) h^2 + ... + h^n. Bagi dengan h lalu h menuju 0, tersisa n x^(n-1).


\>$showev('limit((sin(x+h)-sin(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\sin \left(x+h\right)-\sin x}{h}}=\cos 
 x$$Bukti: sin(x+h)=sin x cos h + cos x sin h. Maka hasil bagi = sin x (cos h-1)/h + cos x (sin h)/h menuju cos x, sebab (cos h-1)/h menuju 0 dan sin h/h menuju 1.


\>$showev('limit((log(x+h)-log(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\log \left(x+h\right)-\log x}{h}}=
 \frac{1}{x}$$Bukti: (1/h) ln(1+h/x) = (1/x) ln[(1+h/x)^(x/h)] menuju (1/x) ln e = 1/x.


\>$showev('limit((1/(x+h)-1/x)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{x+h}-\frac{1}{x}}{h}}=-\frac{1
 }{x^2}$$\>$showev('limit((E^(x+h)-E^x)/h,h,0))


    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Maxima is asking
    Acceptable answers are: yes, y, Y, no, n, N, unknown, uk
    Is x an integer?
    
    Use assume!
    Error in:
    $showev('limit((E^(x+h)-E^x)/h,h,0)) ...
                                        ^

Baris terakhir gagal di Maxima (menanyakan apakah x bilangan bulat). Trik: keluarkan faktor e^x.


\>$showev('limit((E^h-1)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}=1$$\>$factor(E^(x+h)-E^x)


$$\left(e^{h}-1\right)\,e^{x}$$\>$showev('limit(factor((E^(x+h)-E^x)/h),h,0))


$$\left(\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}\right)\,e^{x}=e^{x}$$\>function f(x) &= x^x


    
                                       x
                                      x
    

\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=x^{x}
 \,\left(\log x+1\right)$$\>&forget(x\>0)


    
                                   [x &gt; 0]
    

\>$showev('limit((asin(x+h)-asin(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\arcsin \left(x+h\right)-\arcsin x}{h}}=
 \frac{1}{\sqrt{1-x^2}}$$\>$showev('limit((tan(x+h)-tan(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\tan \left(x+h\right)-\tan x}{h}}=
 \frac{1}{\cos ^2x}$$\>function f(x) &= sinh(x)


    
                                   sinh(x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x)


$$\frac{e^ {- x }\,\left(e^{2\,x}+1\right)}{2}$$\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-050.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-050.png)

Turunan x^x memerlukan asumsi x&gt;0; hasilnya x^x (ln x + 1). Turunan sinh x adalah cosh x.


## diff dan diffc

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>diff(f,3), diffc(f,3)


    1198.32948904
    1198.72863721

\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right)=30\,x^4\,\cos \left(3
 \,x^5+7\right)\,\sin \left(3\,x^5+7\right)$$\>$% with x=3


$${\it \%at}\left(\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right) , x=3
 \right)=2430\,\cos 736\,\sin 736$$\>$float(%)


$${\it \%at}\left(\frac{d^{1.0}}{d\,x^{1.0}}\,\sin ^2\left(3.0\,x^5+
 7.0\right) , x=3.0\right)=1198.728637211748$$diff menghitung turunan numerik dengan beda hingga biasa, diffc dengan beda pusat (lebih akurat). Nilai eksak 1198.728637211748; diffc (1198.7286) lebih dekat daripada diff (1198.3295).


\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x)


    
                          5 cos(2 x) - 2 x sin(2 x)
    

\>function df(x) &=diff(f(x),x)


    
                         - 12 sin(2 x) - 4 x cos(2 x)
    

\>xp=solve("df(x)",1,2,0)


    1.35822987384

\>df(xp), f(xp)


    0
    -5.67530133759

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-054.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-054.png)

Di xp = 1.35823 terdapat titik minimum lokal f = -5.6753 dan f'(xp)=0.


## Latihan turunan dari definisi (baru)

\>$showev('limit(((x+h)^3-2\*(x+h)-(x^3-2\*x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^3-x^3-2\,\left(x+h
 \right)+2\,x}{h}}=3\,x^2-2$$\>$showev('limit((cos(x+h)-cos(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\cos \left(x+h\right)-\cos x}{h}}=-
 \sin x$$\>$showev('limit((sqrt(x+h)-sqrt(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\sqrt{x+h}-\sqrt{x}}{h}}=\frac{1}{2\,
 \sqrt{x}}$$\>$showev('limit((1/(x+h)^2-1/x^2)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{\left(x+h\right)^2}-\frac{1}{x
 ^2}}{h}}=-\frac{2}{x^3}$$\>$showev('limit(factor((E^(2\*(x+h))-E^(2\*x))/h),h,0))


$$\left(\lim_{h\rightarrow 0}{\frac{\left(e^{h}-1\right)\,\left(e^{h}
 +1\right)}{h}}\right)\,e^{2\,x}=2\,e^{2\,x}$$Hasil yang benar: 3x^2-2, -sin x, 1/(2 sqrt x), -2/x^3, 2 e^(2x).


# Integral

\>$showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"

$$\int {x^{n}}{\;dx}=\frac{x^{n+1}}{n+1}$$\>$showev('integrate(1/(1+x),x))


$$\int {\frac{1}{x+1}}{\;dx}=\log \left(x+1\right)$$\>$showev('integrate(1/(1+x^2),x))


$$\int {\frac{1}{x^2+1}}{\;dx}=\arctan x$$\>$showev('integrate(1/sqrt(1-x^2),x))


$$\int {\frac{1}{\sqrt{1-x^2}}}{\;dx}=\arcsin x$$\>$showev('integrate(sin(x),x,0,pi))


$$\int_{0}^{\pi}{\sin x\;dx}=2$$\>$showev('integrate(sin(x),x,a,b))


$$\int_{a}^{b}{\sin x\;dx}=\cos a-\cos b$$\>$showev('integrate(x^n,x,a,b))


    Answering "Is n positive, negative or zero?" with "positive"

$$\int_{a}^{b}{x^{n}\;dx}=\frac{b^{n+1}}{n+1}-\frac{a^{n+1}}{n+1}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x))


$$\int {x^2\,\sqrt{2\,x+1}}{\;dx}=\frac{\left(2\,x+1\right)^{\frac{7
 }{2}}}{28}-\frac{\left(2\,x+1\right)^{\frac{5}{2}}}{10}+\frac{\left(
 2\,x+1\right)^{\frac{3}{2}}}{12}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2))


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{5}{2}}}{21}-
 \frac{2}{105}$$\>$ratsimp(%)


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{7}{2}}-2}{
 105}$$\>$showev('integrate(x\*exp(-x),x,0,1))


$$\int_{0}^{1}{x\,e^ {- x }\;dx}=1-2\,e^ {- 1 }$$## Contoh tambahan (baru)

Hasil yang benar: e-2, pi/2, 1, (ln 5)/2.


\>$showev('integrate(x^2\*exp(x),x,0,1))


$$\int_{0}^{1}{x^2\,e^{x}\;dx}=e-2$$\>$showev('integrate(sin(x)^2,x,0,pi))


$$\int_{0}^{\pi}{\sin ^2x\;dx}=\frac{\pi}{2}$$\>$showev('integrate(log(x),x,1,E))


$$\int_{1}^{e}{\log x\;dx}=1$$\>$showev('integrate(x/(x^2+1),x,0,2))


$$\int_{0}^{2}{\frac{x}{x^2+1}\;dx}=\frac{\log 5}{2}$$## Fungsi tanpa antiturunan elementer

\>function map f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>$showev('integrate(f(x),x))


$$\int {e^ {- x^2 }}{\;dx}=\frac{\sqrt{\pi}\,\mathrm{erf}\left(x
 \right)}{2}$$\>$showev('integrate(f(x),x,0,inf))


$$\int_{0}^{\infty }{e^ {- x^2 }\;dx}=\frac{\sqrt{\pi}}{2}$$\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-077.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-077.png)

\>0.1\*sum(f(x+0.1))


    0.836219610253

\>integrate("f(x)",0,pi)


    0.886219059173

Jumlah Riemann kanan (lebar 0.1) = 0.836219610253; integral numerik = 0.886219059173. Coba lebar 0.001 agar hampiran mendekati nilai sebenarnya.


\>function f(x) &= x^x


    
                                       x
                                      x
    

\>integrate("x^x",0,1)


    0.783430510712

\>integrate("sin(x)/x",1e-10,pi)


    1.85193705188

\>integrate("sqrt(1+x^3)",0,2)


    3.2413092632

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>integrate(f,0,1)


    0.542581176074

Nilai yang benar: 0.783430510712, 1.851937 (Si(pi)), 3.241309, 0.542581176074.


# Aplikasi Integral Tentu

## Luas daerah di antara dua kurva

\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-078.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-078.png)

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1)


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",a,b)


    0.0758191713542

\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2))


$$\int_{0}^{\frac{\sqrt{5}-1}{2}}{-x^3-x^2+x\;dx}=\frac{13-5^{\frac{3
 }{2}}}{24}$$Soal (baru): luas daerah antara y=4-x^2 dan y=x+2. Titik potong x=-2 dan x=1, luas = 9/2.


\>plot2d("4-x^2",-2.5,1.5); plot2d("x+2",\>add):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-080.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-080.png)

\>integrate("(4-x^2)-(x+2)",-2,1)


    4.5

## Volume benda putar

Soal: y=sin x, 0&lt;=x&lt;=pi, diputar terhadap sumbu x. V = pi^2/2 = 4.9348.


\>$showev('integrate(pi\*sin(x)^2,x,0,pi))


$$\pi\,\int_{0}^{\pi}{\sin ^2x\;dx}=\frac{\pi^2}{2}$$\>integrate("pi\*sin(x)^2",0,pi), pi^2/2


    4.93480220054
    4.93480220054

\>$showev('integrate(pi\*(sqrt(x))^2,x,0,4))


$$\pi\,\int_{0}^{4}{x\;dx}=8\,\pi$$## Panjang kurva

\>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))


$$\int_{-1}^{1}{\sqrt{4\,x^2+1}\;dx}=\frac{{\rm asinh}\; 2+2\,\sqrt{5
 }}{2}$$\>$float(%)


$$\int_{-1.0}^{1.0}{\sqrt{4.0\,x^2+1.0}\;dx}=2.957885715089195$$\>x=-1:0.2:1; y=x^2; plot2d(x,y); plot2d(x,y,points=1,style="o#",add=1):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-085.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-085.png)

\>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95191957027

\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-086.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-086.png)

\>function r(t) &= 1+sin(3\*t)/2


    
                                 sin(3 t)
                                 -------- + 1
                                    2
    

\>function fx(t) &= r(t)\*cos(t); function fy(t) &= r(t)\*sin(t);

\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2)))


    
                      sqrt(4 cos(6 t) + 4 sin(3 t) + 9)
                      ---------------------------------
                                      2
    

\>integrate("ds(x)",0,2\*pi)


    9.0749467823

\>&kill(a)


    
                                     done
    

\>function fx(t) &= exp(a\*t)\*cos(t); function fy(t) &= exp(a\*t)\*sin(t);

\>function df(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2)))


    
                                    2       a t
                              sqrt(a  + 1) E
    

\>S &=integrate(df(t),t,0,2\*%pi); $S


$$\sqrt{a^2+1}\,\left(\frac{e^{2\,\pi\,a}}{a}-\frac{1}{a}\right)$$\>S(a=0.1)


    8.78817491636

Folium Descartes x^3+y^3-3xy=0: substitusi y=l*x memberi x=3l/(l^3+1).


\>z &= x^3+y^3-3\*x\*y;

\>plot2d(z,r=2,level=0,n=100):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-088.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-088.png)

\>function f(l) &= 3\*l/(l^3+1)


    
                                     3 l
                                    ------
                                     3
                                    l  + 1
    

\>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l\*f(l),l)^2))


    
                        8       6       5       3       2
                sqrt(9 l  + 36 l  - 36 l  - 36 l  + 36 l  + 9)
                ----------------------------------------------
                            12      9      6      3
                      sqrt(l   + 4 l  + 6 l  + 4 l  + 1)
    

\>2\*integrate("ds(x)",0,1)


    4.91748872168

\>2\*romberg(&ds(x),0,1)


    4.91748872168

\>function panjangkurva(fx,fy,a,b) ...


    
    endfunction
</pre>
\>panjangkurva("x","x^2",-1,1)

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi)


Sikloid: x=r(t-sin t), y=r(1-cos t). Panjang satu busur = 8r.


\>ex &= x-sin(x); ey &= 1-cos(x); aspect(1);

\>plot2d(ex,ey,xmin=0,xmax=4pi,square=1):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-089.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-089.png)

\>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); ds &= trigsimp(ds); $ds


$$\sqrt{2-2\,\cos x}$$\>$showev('integrate(ds,x,0,2\*pi))


$$\int_{0}^{2\,\pi}{\sqrt{2-2\,\cos x}\;dx}=8$$\>integrate(mxm("ds"),0,2\*pi)


    8

Soal tambahan (baru): panjang y=x^(3/2) pada [0,4] = (80 sqrt(10)-8)/27 = 9.0734; y=cosh x pada [0,1] = sinh 1 = 1.1752; kardioid r=1+cos(theta) = 8.


\>$showev('integrate(sqrt(1+diff(x^(3/2),x)^2),x,0,4))


$$\int_{0}^{4}{\sqrt{\frac{9\,x}{4}+1}\;dx}=\frac{8\,10^{\frac{3}{2}}
 }{27}-\frac{8}{27}$$\>$showev('integrate(sqrt(1+sinh(x)^2),x,0,1))


$$\int_{0}^{1}{\sqrt{\sinh ^2x+1}\;dx}=\frac{e^ {- 1 }\,\left(e^2-1
 \right)}{2}$$\>2\*romberg("sqrt((1+cos(x))^2+sin(x)^2)",0,pi)


    8

## Kurvatur (kelengkungan) kurva

Kurvatur kappa=1/R dengan R jari-jari lingkaran oskulasi.
Parametrik: kappa=(x'y''-x''y')/(x'^2+y'^2)^(3/2). Fungsi y=f(x): kappa=y''/(1+y'^2)^(3/2).
Kutub (koreksi): kappa=(r^2+2r'^2-r r'')/(r^2+r'^2)^(3/2). Implisit: kappa=(Fy^2 Fxx-2 Fx Fy Fxy+Fx^2 Fyy)/(Fx^2+Fy^2)^(3/2).


\>function f(x) &= x^2+x+1


    
                                   2
                                  x  + x + 1
    

\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x)


$$k\left(x\right)=\frac{2}{\left(\left(2\,x+1\right)^2+1\right)^{
 \frac{3}{2}}}$$\>k(-1/2), 1/k(-1/2)


    2
    0.5

\>plot2d(["f(x)","k(x)"],-2,1,color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,\>add)

\>plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-095.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-095.png)

\>function F(x,y) &=a\*x^2+b\*x+c-y; $F(x,y)


$$-y+a\,x^2+b\,x+c$$\>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)


    
                                  2 a x + b
    
    
                                     2 a
    
    
                                     - 1
    
    
                                      0
    
    
                                      0
    

\>function k(x) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); $'k(x)=k(x)


$$k\left(x\right)=\frac{2\,a}{\left(\left(2\,a\,x+b\right)^2+1\right)
 ^{\frac{3}{2}}}$$Contoh (baru): y=x^3 di x=1 memberi kappa=3 sqrt(10)/50=0.18974 dan R=5.2705. Elips x^2/4+y^2=1 (parametrik x=2cos t, y=sin t): kappa(t)=2/(4 sin^2 t+cos^2 t)^(3/2); di (2,0) kappa=2, di (0,1) kappa=1/4 (R=4, pusat (0,-3)).


\>function f(x) &= x^3


    
                                       3
                                      x
    

\>function k(x) &= diff(f(x),x,2)/(1+diff(f(x),x)^2)^(3/2)


    
                                     6 x
                                -------------
                                    4     3/2
                                (9 x  + 1)
    

\>k(1), 1/k(1)


    0.18973665961
    5.27046276695

\>fx &= 2\*cos(t); fy &= sin(t);

\>kt &= (diff(fx,t)\*diff(fy,t,2)-diff(fx,t,2)\*diff(fy,t))/(diff(fx,t)^2+diff(fy,t)^2)^(3/2); $kt


$$\frac{2\,\sin ^2t+2\,\cos ^2t}{\left(4\,\sin ^2t+\cos ^2t\right)^{
 \frac{3}{2}}}$$\>$kt with t=0, $kt with t=pi/2


$$2$$$$\frac{1}{4}$$# Barisan dan Deret

Barisan dapat dibuat dengan 1:10, sequence(), iterate(), makelist(). Perintah terkait: sum, cumsum, differences.


\>1:10


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>1:2:30


    [1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]

\>q=1.05; iterate("x\*q",1000,n=10)'


             1000 
             1050 
           1102.5 
          1157.63 
          1215.51 
          1276.28 
           1340.1 
           1407.1 
          1477.46 
          1551.33 
          1628.89 

\>r=0.005; plot2d(iterate("(1+0.8\*r)\*x-10000",1000000,n=130)):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-101.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-101.png)

\>$solve(0.8\*r\*A-a,A), $% with [r=0.005, a=10]


$$\left[ A=\frac{5\,a}{4\,r} \right] $$$$\left[ A=2500.0 \right] $$\>function saldo(x,r,a) := round((1+0.8\*r)\*x-a,2);

\>iterate({{"saldo",0.005,10}},1000,n=6)


    [1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]

\>iterate({{"saldo",0.005,10}},2500,n=6)


    [2500,  2500,  2500,  2500,  2500,  2500,  2500]

\>iterate({{"saldo",0.005,10}},3000,n=6)


    [3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]

\>sequence("x[n-1]+x[n-2]",[1,1],15)


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-104.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-104.png)

\>sequence("sum(x)",1,10)


    [1,  1,  2,  4,  8,  16,  32,  64,  128,  256]

\>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]

\>sequence("suku",[1;1],6)


    Real 2 x 6 matrix
    
                1             2             5            13     ...
                1             3             8            21     ...

\>sequence("matrixpower(A,n).[1;1]",1,6)


    Real 2 x 6 matrix
    
                1             5            13            34     ...
                1             8            21            55     ...

\>function g(n) := 1+I/sqrt(n)

\>x=sequence("g(n-1)\*x[n-1]",1,17); plot2d(x,r=3.5);

\>for i=1:cols(x); plot2d([0,x[i]],\>add); end:


![images/TugasApkom9&10NirmalaEkaRasti25030630101-105.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-105.png)

Saldo 2500 adalah titik tetap (A = a/(0.8 r)). Di bawah 2500 saldo terus turun, di atasnya terus naik. Fibonacci: F_n^(1/n) dan F_(n+1)/F_n menuju bilangan emas (1+sqrt 5)/2 = 1.618034.


## Kekonvergenan

\>iterate("cos(x)",1)


    0.739085133216

\>hasil := iterate("cos(x)",~1,2~)


    ~0.739085133211,0.7390851332133~

\>function f(x) := (x+2/x)/2

\>iterate("f",2), sqrt(2)


    1.41421356237
    1.41421356237

\>iterate("f",2,5)


    [2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]

\>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]\*x[2])]

\>iterate("g",[1;5],4)


                1             3       2.61803       2.60403       2.60401 
                5       2.23607       2.59002       2.60399       2.60401 

\>iterate("sqrt(x)",2,10)


    [2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
    1.00543,  1.00271,  1.00135,  1.00068]

\>steffenson("sqrt(x)",2,10)


    [1.04888,  1.00028,  1,  1]

\>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,


    1.41421356237

\>v=[1]; for i=2 to 8; v=v|(v[i-1]\*i); end; v,


    [1,  2,  6,  24,  120,  720,  5040,  40320]

\>function map hiter(f$,x0) ...


    
    endfunction
</pre>
\>hiter("(x+2/x)/2",2)


cos(x) konvergen ke 0.739085 (x=cos x). Iterasi Newton untuk sqrt 2 konvergen kuadratik. Pasangan (a_n,b_n) menuju rata-rata aritmetika-geometri 2.60401. Percepatan Steffensen mempercepat iterasi sqrt(x) menuju 1.


## Iterasi simbolik dan deret

\>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret


$$\left[ x+1 , \frac{x^2}{2}+x+1 , \frac{x^3}{6}+\frac{x^2}{2}+x+1
  \right] $$\>plot2d("exp(x)",0,3):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-107.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-107.png)

\>plot2d(mxm2str("deret"),\>add,color=4:6):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-108.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-108.png)

\>$sum(sin(k\*x)/k,k,1,5)


$$\frac{\sin \left(5\,x\right)}{5}+\frac{\sin \left(4\,x\right)}{4}+
 \frac{\sin \left(3\,x\right)}{3}+\frac{\sin \left(2\,x\right)}{2}+
 \sin x$$\>plot2d(&sum(sin((2\*k+1)\*x)/(2\*k+1),k,0,20),0,2pi):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-110.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-110.png)

\>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k\*x')/k)'; plot2d(x,y):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-111.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-111.png)

\>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);


            1 
            2 
            3 
            8 
           10 
           54 
          -42 
          944 

![images/TugasApkom9&10NirmalaEkaRasti25030630101-112.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-112.png)

\>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true))


$$\sum_{k=1}^{n}{k}=\frac{n\,\left(n+1\right)}{2}$$\>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true)


$$\sum_{x=1}^{\infty }{\frac{1}{x^2}}=\frac{\pi^2}{6}$$\>&assume(abs(x)<1); $'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true)


$$a\,\sum_{k=0}^{\infty }{x^{k}}=\frac{a}{1-x}$$\>&forget(abs(x)<1)


    
                                [mabs(x) &lt; 1]
    

\>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)


$$d\left(n\right)=\sum_{k=2}^{n}{\frac{1}{k^2-k}}$$\>$d(10)=ev(d(10),simpsum=true)


$$\sum_{k=2}^{10}{\frac{1}{k^2-k}}=\frac{9}{10}$$\>$d(100)=ev(d(100),simpsum=true)


$$\sum_{k=2}^{100}{\frac{1}{k^2-k}}=\frac{99}{100}$$Deret teleskopik: 1/(k^2-k)=1/(k-1)-1/k sehingga d(n)=(n-1)/n menuju 1.
Beberapa deret gagal dihitung eksak oleh Maxima (1/(3^k+k), (-1)^(k-1)/k, 1/n!). Hampiri dengan jumlah parsial (baru):


\>n=1:1000; sum(1/n^2), pi^2/6


    1.64393456668
    1.64493406685

\>sum((-1)^(n-1)/n), log(2)


    0.69264743056
    0.69314718056

\>1+sum(1/cumprod(1:20)), E


    2.71828182846
    2.71828182846

Hasil yang benar: 1.643935 (pi^2/6=1.644934), 0.692647 (ln 2=0.693147), 2.718281828459 (e).


## Deret Taylor

\>$'e^x =taylor(exp(x),x,0,10)


$$e^{x}=\frac{x^{10}}{3628800}+\frac{x^9}{362880}+\frac{x^8}{40320}+
 \frac{x^7}{5040}+\frac{x^6}{720}+\frac{x^5}{120}+\frac{x^4}{24}+
 \frac{x^3}{6}+\frac{x^2}{2}+x+1$$\>$'log(x)=taylor(log(x),x,1,10)


$$\log x=x-\frac{\left(x-1\right)^{10}}{10}+\frac{\left(x-1\right)^9
 }{9}-\frac{\left(x-1\right)^8}{8}+\frac{\left(x-1\right)^7}{7}-
 \frac{\left(x-1\right)^6}{6}+\frac{\left(x-1\right)^5}{5}-\frac{
 \left(x-1\right)^4}{4}+\frac{\left(x-1\right)^3}{3}-\frac{\left(x-1
 \right)^2}{2}-1$$\>$taylor(sin(x),x,0,7)


$$-\frac{x^7}{5040}+\frac{x^5}{120}-\frac{x^3}{6}+x$$# Soal-soal Tambahan dari Buku Kalkulus (baru)

Soal 1. latex: \lim_{x\to 2}\frac{x^3-8}{x^2-4}. Jawab: 3.


\>$showev('limit((x^3-8)/(x^2-4),x,2))


$$\lim_{x\rightarrow 2}{\frac{x^3-8}{x^2-4}}=3$$Soal 2. latex: \lim_{x\to\infty}\left(\sqrt{x^2+3x}-x\right). Jawab: 3/2 (kalikan sekawan).


\>$showev('limit(sqrt(x^2+3\*x)-x,x,inf))


$$\lim_{x\rightarrow \infty }{\sqrt{x^2+3\,x}-x}=\frac{3}{2}$$Soal 3. Garis singgung y=x ln x di x=e. y'=ln x+1, gradien 2, garis: y=2x-e.


\>function f(x) &= x\*log(x)


    
                                   x log(x)
    

\>function df(x) &= diff(f(x),x)


    
                                  log(x) + 1
    

\>f(E), df(E)


    2.71828182846
    2

Soal 4. Kotak tanpa tutup dari karton 12x12 cm dengan memotong persegi sisi x di sudut. V=x(12-2x)^2. V'=0 di x=2, V maksimum 128 cm^3.


\>function V(x) &= x\*(12-2\*x)^2


    
                                          2
                                (12 - 2 x)  x
    

\>function dV(x) &= diff(V(x),x)


    
                                   2
                         (12 - 2 x)  - 4 (12 - 2 x) x
    

\>solve("dV(x)",0.5,5,0)


    6

\>V(2)


    128

Soal 5. latex: \int_0^{\pi/2}\sin^3 x\,dx. Jawab: 2/3.


\>$showev('integrate(sin(x)^3,x,0,pi/2))


$$\int_{0}^{\frac{\pi}{2}}{\sin ^3x\;dx}=\frac{2}{3}$$Soal 6. Luas daerah antara y=sqrt(x) dan y=x^2. Jawab: 1/3.


\>plot2d("sqrt(x)",0,1.2); plot2d("x^2",\>add):


![images/TugasApkom9&10NirmalaEkaRasti25030630101-125.png](images/TugasApkom9&10NirmalaEkaRasti25030630101-125.png)

\>$showev('integrate(sqrt(x)-x^2,x,0,1))


$$\int_{0}^{1}{\sqrt{x}-x^2\;dx}=\frac{1}{3}$$Soal 7. Volume benda putar y=sqrt(x), 0&lt;=x&lt;=4, terhadap sumbu x. Jawab: 8 pi.


\>$showev('integrate(pi\*(sqrt(x))^2,x,0,4))


$$\pi\,\int_{0}^{4}{x\;dx}=8\,\pi$$Soal 8. latex: \sum_{k=1}^{\infty}\frac{1}{k(k+1)} dan \sum_{k=0}^{\infty}(1/2)^k. Jawab: 1 (teleskopik) dan 2 (geometri).


\>&sum(1/(k\*(k+1)),k,1,n), ev(%,simpsum)


    
                                n
                               ====
                               \         1
                                &gt;    ---------
                               /     k (k + 1)
                               ====
                               k = 1
    
    Variable or function simpsum not found.
    Error in:
    &amp;sum(1/(k*(k+1)),k,1,n), ev(%,simpsum) ...
                                         ^

\>$'sum((1/2)^k,k,0,inf)=ev(sum((1/2)^k,k,0,inf),simpsum=true)


$$\sum_{k=0}^{\infty }{\frac{1}{2^{k}}}=2$$
{% endraw %}
