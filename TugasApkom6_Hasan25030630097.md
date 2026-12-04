# Kalkulus dengan EMT
Materi Kalkulus mencakup di antaranya:


* 
Fungsi (fungsi aljabar, trigonometri, eksponensial, logaritma, komposisi fungsi)

* 
Limit Fungsi,

* 
Turunan Fungsi,

* 
Integral Tak Tentu,

* 
Integral Tentu dan Aplikasinya,

* 
Barisan dan Deret (kekonvergenan barisan dan deret).


EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan di dalam kalkulus, baik secara numerik maupun analitik
(eksak).


## Mendefinisikan Fungsi

Terdapat beberapa cara mendefinisikan fungsi pada EMT, yakni:


* 
Menggunakan format nama_fungsi := rumus fungsi (untuk fungsi numerik),

* 
Menggunakan format nama_fungsi &amp;= rumus fungsi (untuk fungsi simbolik, namun dapat dihitung secara numerik),

* 
Menggunakan format nama_fungsi &amp;&amp;= rumus fungsi (untuk fungsi simbolik murni, tidak dapat dihitung langsung),

* 
Fungsi sebagai program EMT.


Setiap format harus diawali dengan perintah function (bukan sebagai ekspresi).


Berikut adalah adalah beberapa contoh cara mendefinisikan fungsi:


\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

\>f(a) // tidak dapat dihitung nilainya


    Variable or function a not found.
    Error in:
    f(a) // tidak dapat dihitung nilainya ...
       ^

Silakan Anda plot kurva fungsi di atas!


Berikutnya kita definisikan fungsi:


\>function g(x) := sqrt(x^2-3\*x)/(x+1)

\>g(3)


    0

\>g(0)


    0

\>g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik


    Floating point error!
    Error in sqrt
    Try "trace errors" to inspect local variables after errors.
    g:
        useglobal; return sqrt(x^2-3*x)/(x+1) 
    Error in:
    g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik ...
        ^

Silakan Anda plot kurva fungsi di atas!


\>f(g(5)) // komposisi fungsi


    2.20920171961

\>g(f(5))


    0.950898070639

\>function h(x) := f(g(x)) // definisi komposisi fungsi 

\>h(5) // sama dengan f(g(5))


    2.20920171961

Silakan Anda plot kurva fungsi komposisi fungsi f dan g:


dan


bersama-sama kurva fungsi f dan g dalam satu bidang koordinat.


\>f(0:10) // nilai-nilai f(0), f(1), f(2), ..., f(10)


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>fmap(0:10) // sama dengan f(0:10), berlaku untuk semua fungsi


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>gmap(200:210)


    [0.987534,  0.987596,  0.987657,  0.987718,  0.987778,  0.987837,
    0.987896,  0.987954,  0.988012,  0.988069,  0.988126]

Misalkan kita akan mendefinisikan fungsi


Fungsi tersebut tidak dapat didefinisikan sebagai fungsi numerik secara "inline" menggunakan
format :=, melainkan didefinisikan sebagai program. Perhatikan, kata "map" digunakan agar fungsi
dapat menerima vektor sebagai input, dan hasilnya berupa vektor. Jika tanpa kata "map" fungsinya
hanya dapat menerima input satu nilai.


\>function map f(x) ...


      if x>0 then return x^3
      else return x^2
      endif;
    endfunction
</pre>
\>f(1)


    1

\>f(-2)


    4

\>f(-5:5)


    [25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]

\>aspect(1.5); plot2d("f(x)",-5,5):

\>function f(x) &= 2\*E^x // fungsi simbolik


    
                                        x
                                     2 E
    

\>$f(a) // nilai fungsi secara simbolik

\>f(E) // nilai fungsi berupa bilangan desimal


    30.308524483

\>$f(E), $float(%)

\>function g(x) &= 3\*x+1


    
                                   3 x + 1
    

\>function h(x) &= f(g(x)) // komposisi fungsi


    
                                     3 x + 1
                                  2 E
    

\>plot2d("h(x)",-1,1):


# Latihan

 ==========================================  
 LATIHAN: MENDEFINISIKAN FUNGSI  
 Sumber: Calculus, Varberg, Purcell, Rigdon  
 ==========================================  
  1. Fungsi kuadrat  

\>function f1(x) := x^2+1

\>f1(2)


    5

\>f1(-2)


    5

\>f1(0:5)


    [1,  2,  5,  10,  17,  26]

\>plot2d("f1(x)",-5,5):


  2. Fungsi polinomial kubik  

\> function f2(x) := (x+2)\*(x-1)\*(x-4)

\> f2(0)


    8

\> f2(2)


    -8

\> f2(-3:5)


    [-28,  0,  10,  8,  0,  -8,  -10,  0,  28]

\> plot2d("f2(x)",-5,5):


  3. Fungsi sinus  

\> function f3(x) := sin(x)

\> f3(0) 


    0

\> f3(pi/2)


    1

\> f3(0:5) 


    [0,  0.841471,  0.909297,  0.14112,  -0.756802,  -0.958924]

\> plot2d("f3(x)",-2\*pi,2\*pi):


  4. Fungsi kosinus  

\> function f4(x) := cos(x)

\> f4(0)


    1

\> f4(pi)


    -1

\> f4(0:5)


    [1,  0.540302,  -0.416147,  -0.989992,  -0.653644,  0.283662]

\> plot2d("f4(x)",-2\*pi,2\*pi):


  5. Fungsi rasional  

\> function f5(x) := (x^2-1)/(x+2)

\> f5(0)


    -0.5

\> f5(1)


    0

\> f5(1:5)


    [0,  0.75,  1.6,  2.5,  3.42857]

\> plot2d("f5(x)",-5,5):


 ==========================================  
  FUNGSI DUA VARIABEL  
 ==========================================  
  1. Fungsi dua variabel  

\> function z(x,y) := x^2+y^2

\> z(1,2)


    5

\> z(2,3)


    13

\> z(0:5,1)


    [1,  2,  5,  10,  17,  26]

\> plot3d("z(x,y)",-5,5,-5,5):


 2. Fungsi dua variabel  

\> function w(x,y) := x^2-y^2

\> w(1,2)


    -3

\> w(2,3)


    -5

\> w(0:5,1)


    [-1,  0,  3,  8,  15,  24]

\> plot3d("w(x,y)",-5,5,-5,5):


 ==========================================  
  KOMPOSISI FUNGSI  
 ==========================================  

\> function h(x) := f1(f2(x))

\> h(0)


    65

\> h(1)


    1

\> h(2)


    65

\> plot2d("h(x)",-1,3):


# Menghitung Limit

Perhitungan limit pada EMT dapat dilakukan dengan menggunakan fungsi Maxima, yakni "limit".
Fungsi "limit" dapat digunakan untuk menghitung limit fungsi dalam bentuk ekspresi maupun fungsi
yang sudah didefinisikan sebelumnya. Nilai limit dapat dihitung pada sebarang nilai atau pada tak
hingga (-inf, minf, dan inf). Limit kiri dan limit kanan juga dapat dihitung, dengan cara memberi
opsi "plus" atau "minus". Hasil limit dapat berupa nilai, "und" (tak definisi), "ind" (tak tentu
namun terbatas), "infinity" (kompleks tak hingga).


Perhatikan beberapa contoh berikut. Perhatikan cara menampilkan perhitungan secara lengkap, tidak
hanya menampilkan hasilnya saja.


\>$showev('limit(sqrt(x^2-3\*x)/(x+1),x,inf))

\>$limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


maxima: 'limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)=limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)


Fungsi tersebut diskontinu di titik x=3. Berikut adalah grafik fungsinya.


\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):

\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


maxima: 'limit(2*x*sin(x)/(1-cos(x)),x,0)=limit(2*x*sin(x)/(1-cos(x)),x,0)


Fungsi tersebut diskontinu di titik x=0. Berikut adalah grafik fungsinya.


\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):

\>$limit(cot(7\*h)/cot(5\*h),h,0)


maxima: showev('limit(cot(7*h)/cot(5*h),h,0))


Fungsi tersebut juga diskontinu (karena tidak terdefinisi) di x=0. Berikut adalah grafiknya.


\>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):

\>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(1/(2\*x-1),x,0))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((x^2-3\*x-10)/(x-5),x,5))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(sqrt(x^2+x)-x,x,inf))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(abs(x-1)/(x-1),x,1,minus))


Hitung limit di atas untuk x menuju 1 dari kanan.


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(sin(x)/x,x,0))

\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):

\>$showev('limit(sin(x^3)/x,x,0))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(log(x), x, minf))

\>$showev('limit((-2)^x,x, inf))

\>$showev('limit(t-sqrt(2-t),t,2,minus))

\>$showev('limit(t-sqrt(2-t),t,2,plus))

\>$showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya

\>plot2d("x-sqrt(2-x)",0,2):

\>$showev('limit((x^2-9)/(2\*x^2-5\*x-3),x,3))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((1-cos(x))/x,x,0))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((1+1/x)^x,x,inf))

\>plot2d("(1+1/x)^x",0,1000):

\>$showev('limit((1+k/x)^x,x,inf))

\>$showev('limit((1+x)^(1/x),x,0))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((x/(x+k))^x,x,inf))

\>$showev('limit((E^x-E^2)/(x-2),x,2))


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(sin(1/x),x,0))

\>$showev('limit(sin(1/x),x,inf))

\>plot2d("sin(1/x)",-0.001,0.001):


# Latihan 2 — Menghitung Limit dengan EMT

Sumber utama: Gilbert Strang, Calculus, Third Edition.


Pendahuluan


Perhitungan limit dilakukan menggunakan perintah limit. Limit dapat
dihitung ketika variabel mendekati suatu nilai tertentu maupun ketika
variabel menuju tak hingga.


Selain menghitung nilai limit, grafik setiap fungsi juga dibuat
menggunakan perintah plot2d. Grafik tersebut digunakan untuk mengamati
perilaku fungsi dan mengonfirmasi hasil perhitungan limit.


Berdasarkan buku Calculus karya Gilbert Strang, dipilih lima fungsi
dengan bentuk berbeda, yaitu fungsi pangkat, trigonometri,
eksponensial, logaritma, dan akar.


 ==========================================  
 1. FUNGSI PANGKAT  
 ==========================================  

\> function f1(x) := x^2

\> $showev('limit(x^2,x,0))

\> $showev('limit(x^2,x,2))

\> $showev('limit(x^2,x,inf))

\> $showev('limit(x^2,x,minf))

\> plot2d("f1(x)",-3,3):


 ==========================================  
 2. FUNGSI TRIGONOMETRI  
 ==========================================  

\> function f2(x) := sin(x)

\> $showev('limit(sin(x),x,0))

\> $showev('limit(sin(x),x,pi/2))

\> $showev('limit(sin(x),x,pi))

\> $showev('limit(sin(x),x,inf))

\> plot2d("f2(x)",-2\*pi,2\*pi):


 ==========================================  
 3. FUNGSI EKSPONENSIAL  
 ==========================================  

\> function f3(x) := exp(x)

\> $showev('limit(exp(x),x,0))

\> $showev('limit(exp(x),x,1))

\> $showev('limit(exp(x),x,inf))

\> $showev('limit(exp(x),x,minf))

\> plot2d("f3(x)",-3,3):


 ==========================================  
 4. FUNGSI LOGARITMA  
 ==========================================  

\> function f4(x) := log(x)

\> $showev('limit(log(x),x,1))

\> $showev('limit(log(x),x,E))

\> $showev('limit(log(x),x,0,plus))

\> $showev('limit(log(x),x,inf))

\> plot2d("f4(x)",0.01,5):


 ==========================================  
 5. FUNGSI AKAR  
 ==========================================  

\> function f5(x) := sqrt(x-1)

\> $showev('limit(sqrt(x-1),x,1,plus))

\> $showev('limit(sqrt(x-1),x,2))

\> $showev('limit(sqrt(x-1),x,5))

\> $showev('limit(sqrt(x-1),x,inf))

\> plot2d("f5(x)",1,10):


# Turunan Fungsi

Definisi turunan:


Berikut adalah contoh-contoh menentukan turunan fungsi dengan menggunakan definisi turunan
(limit).


\>$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2

\>p &= expand((x+h)^2-x^2)|simplify; $p //pembilang dijabarkan dan disederhanakan

\>q &=ratsimp(p/h); $q // ekspresi yang akan dihitung limitnya disederhanakan

\>$limit(q,h,0) // nilai limit sebagai turunan

\>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n


Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut
benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar
ini.


Sebagai petunjuk, ekspansikan (x+h)^n dengan menggunakan teorema binomial.


\>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)


Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar
ini.


Sebagai petunjuk, ekspansikan sin(x+h) dengan menggunakan rumus jumlah dua sudut.


\>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)


Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar
ini.


Sebagai petunjuk, gunakan sifat-sifat logaritma dan hasil limit pada bagian
sebelumnya di atas.


\>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x

\>$showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x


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
     $showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x ...
                                         ^

Maxima bermasalah dengan limit:


Oleh karena itu diperlukan trik khusus agar hasilnya benar.


\>$showev('limit((E^h-1)/h,h,0))

\>$showev('factor(E^(x+h)-E^x))

\>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x

\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('limit(f(x),x,0))


Silakan Anda gambar kurva


\>$showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


Di sini Maxima juga bermasalah terkait limit:


Dalam hal ini diperlukan asumsi nilai x.


\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga benar turunan fungsinya benar.
Tulis penjelasan Anda di komentar ini.


\>&forget(x\>0) // jangan lupa, lupakan asumsi untuk kembali ke semula


    
                                   [x &gt; 0]
    

\>&forget(x<0)


    
                                   [x &lt; 0]
    

\>&facts()


    
                                      []
    

\>$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)


Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga
benar turunan fungsinya benar. Tulis penjelasan Anda di komentar ini.


\>$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)


Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga
benar turunan fungsinya benar. Tulis penjelasan Anda di komentar ini.


\>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)


    
                                   sinh(x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x) // df(x) = f'(x)


Hasilnya adalah cosh(x), karena


\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>diff(f,3), diffc(f,3)


    1198.32948904
    1198.72863721

Apakah perbedaan diff dan diffc?


\>$showev('diff(f(x),x))

\>$% with x=3

\>$float(%)

\>plot2d(f,0,3.1):

\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x) // mendifinisikan fungsi f


    
                          5 cos(2 x) - 2 x sin(2 x)
    

\>function df(x) &=diff(f(x),x) // fd(x) = f'(x)


    
                         - 12 sin(2 x) - 4 x cos(2 x)
    

\>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2)) // nilai f(1) dan f(2)

\>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1, 2]


    1.35822987384

\>df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut


    0
    -5.67530133759

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]): //grafik fungsi dan turunannya


Perhatikan titik-titik "puncak" grafik y=f(x) dan nilai turunan pada saat grafik fungsinya mencapai titik "puncak" tersebut.


# Latihan 3 — Menentukan Turunan Fungsi dengan Definisi Limit

Sumber utama: Gilbert Strang, Calculus, Third Edition.


Pendahuluan


Turunan merupakan salah satu konsep dasar dalam kalkulus yang
digunakan untuk mengetahui laju perubahan suatu fungsi terhadap
variabelnya.


 ==========================================  
 1. FUNGSI PANGKAT  
 ==========================================  

\> function f1(x) &= x^3


    
                                       3
                                      x
    

\> function df1(x) &= limit(((x+h)^3-x^3)/h,h,0)


    
                                        2
                                     3 x
    

\> $showev('limit(((x+h)^3-x^3)/h,h,0))

\> df1(x)


    Variable or function x not found.
    Error in:
     df1(x) ...
          ^

\> plot2d(["f1(x)","df1(x)"],-3,3,color=[blue,red]):


 ==========================================  
 2. FUNGSI TRIGONOMETRI  
 ==========================================  

\> function f2(x) &= sin(x)


    
                                    sin(x)
    

\> function df2(x) &= limit((sin(x+h)-sin(x))/h,h,0)


    
                                    cos(x)
    

\> $showev('limit((sin(x+h)-sin(x))/h,h,0))

\> df2(x)


    Variable or function x not found.
    Error in:
     df2(x) ...
          ^

\> plot2d(["f2(x)","df2(x)"],-2\*pi,2\*pi,color=[blue,red]):


 ==========================================  
 3. FUNGSI LOGARITMA  
 ==========================================  

\> &assume(x\>0)


    
                                   [x &gt; 0]
    

\> function f3(x) &= log(x)


    
                                    log(x)
    

\> function df3(x) &= limit((log(x+h)-log(x))/h,h,0)


    
                                      1
                                      -
                                      x
    

\> $showev('limit((log(x+h)-log(x))/h,h,0))

\> df3(x)


    Variable or function x not found.
    Error in:
     df3(x) ...
          ^

\> plot2d(["f3(x)","df3(x)"],0.1,5,color=[blue,red]):

\> &forget(x\>0)


    
                                   [x &gt; 0]
    

 ==========================================  
 4. FUNGSI RASIONAL  
 ==========================================  

\> function f4(x) &= 1/x


    
                                      1
                                      -
                                      x
    

\> function df4(x) &= limit((1/(x+h)-1/x)/h,h,0)


    
                                       1
                                     - --
                                        2
                                       x
    

\> $showev('limit((1/(x+h)-1/x)/h,h,0))

\> df4(x)


    Variable or function x not found.
    Error in:
     df4(x) ...
          ^

\> plot2d(["f4(x)","df4(x)"],-5,-0.2,color=[blue,red]);

\> plot2d(["f4(x)","df4(x)"],0.2,5,color=[blue,red],\>add):


 ==========================================  
 5. FUNGSI EKSPONENSIAL  
 ==========================================  

\> function f5(x) &= exp(x)


    
                                       x
                                      E
    

\> function df5(x) &= limit(exp(x)\*(exp(h)-1)/h,h,0)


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
    ... function df5(x) &amp;= limit(exp(x)*(exp(h)-1)/h,h,0) ...
                                                         ^

\> $showev('limit((exp(h)-1)/h,h,0))

\> df5(x)


    Variable or function x not found.
    Error in:
     df5(x) ...
          ^

\> plot2d(["f5(x)","df5(x)"],-3,3,color=[blue,red]):


    Function df5 not found.
    Try list ... to find functions!
    Error in expression: df5(x)
     %ploteval:
        y0=f$(x[1],args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        u=u_(%ploteval(xx[#],t;args()));

# Integral

EMT dapat digunakan untuk menghitung integral, baik integral tak tentu maupun
integral tentu. Untuk integral tak tentu (simbolik) sudah tentu EMT menggunakan
Maxima, sedangkan untuk perhitungan integral tentu EMT sudah menyediakan beberapa
fungsi yang mengimplementasikan algoritma kuadratur (perhitungan integral tentu
menggunakan metode numerik).


Pada notebook ini akan ditunjukkan perhitungan integral tentu dengan menggunakan
Teorema Dasar Kalkulus:


Fungsi untuk menentukan integral adalah integrate. Fungsi ini dapat digunakan untuk
menentukan, baik integral tentu maupun tak tentu (jika fungsinya memiliki
antiderivatif). Untuk perhitungan integral tentu fungsi integrate menggunakan metode
numerik (kecuali fungsinya tidak integrabel, kita tidak akan menggunakan metode ini).


\>$showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"

\>$showev('integrate(1/(1+x),x))

\>$showev('integrate(1/(1+x^2),x))

\>$showev('integrate(1/sqrt(1-x^2),x))

\>$showev('integrate(sin(x),x,0,pi))

\>plot2d("sin(x)",0,2\*pi):

\>$showev('integrate(sin(x),x,a,b))

\>$showev('integrate(x^n,x,a,b))


    Answering "Is n positive, negative or zero?" with "positive"

\>$showev('integrate(x^2\*sqrt(2\*x+1),x))

\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2))

\>$ratsimp(%)

\>$showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2))

\>$factor(%)

\>function map f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>$showev('integrate(f(x),x))


Fungsi f tidak memiliki antiturunan, integralnya masih memuat integral lain.


Kita tidak dapat menggunakan teorema Dasar kalkulus untuk menghitung integral tentu fungsi tersebut jika semua batasnya berhingga.
Dalam hal ini dapat digunakan metode numerik (rumus kuadratur).


Misalkan kita akan menghitung:


maxima: 'integrate(f(x),x,0,pi)


\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


Integral tentu


maxima: 'integrate(f(x),x,0,pi)


dapat dihampiri dengan jumlah luas persegi-persegi panjang di bawah kurva y=f(x)
tersebut. Langkah-langkahnya adalah sebagai berikut.


\>t &= makelist(a,a,0,pi-0.1,0.1); // t sebagai list untuk menyimpan nilai-nilai x

\>fx &= makelist(f(t[i]+0.1),i,1,length(t)); // simpan nilai-nilai f(x)

\>// jangan menggunakan x sebagai list, kecuali Anda pakar Maxima!


Hasilnya adalah:


maxima: 'integrate(f(x),x,0,pi) = 0.1*sum(fx[i],i,1,length(fx))


Jumlah tersebut diperoleh dari hasil kali lebar sub-subinterval (=0.1) dan jumlah nilai-nilai f(x) untuk
x = 0.1, 0.2, 0.3, ..., 3.2.


\>0.1\*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT


    0.836219610253

Untuk mendapatkan nilai integral tentu yang mendekati nilai sebenarnya, lebar
sub-intervalnya dapat diperkecil lagi, sehingga daerah di bawah kurva tertutup
semuanya, misalnya dapat digunakan lebar subinterval 0.001. (Silakan dicoba!)


Meskipun Maxima tidak dapat menghitung integral tentu fungsi tersebut untuk
batas-batas yang berhingga, namun integral tersebut dapat dihitung secara eksak jika
batas-batasnya tak hingga. Ini adalah salah satu keajaiban di dalam matematika, yang
terbatas tidak dapat dihitung secara eksak, namun yang tak hingga malah dapat
dihitung secara eksak.


\>$showev('integrate(f(x),x,0,inf))


Tunjukkan kebenaran hasil di atas!


Berikut adalah contoh lain fungsi yang tidak memiliki antiderivatif, sehingga integral tentunya hanya
dapat dihitung dengan metode numerik.


\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('integrate(f(x),x,0,1))

\>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),\>bar); plot2d("f(x)",0,1,\>add):


Maxima gagal menghitung integral tentu tersebut secara langsung menggunakan perintah
integrate. Berikut kita lakukan seperti contoh sebelumnya untuk mendapat hasil atau
pendekatan nilai integral tentu tersebut.


\>t &= makelist(a,a,0,1-0.01,0.01);

\>fx &= makelist(f(t[i]+0.01),i,1,length(t));


maxima: 'integrate(f(x),x,0,1) = 0.01*sum(fx[i],i,1,length(fx))


Apakah hasil tersebut cukup baik? perhatikan gambarnya.


\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>integrate(f,0,1)


    0.542581176074

\>&showev('integrate(f(x),x,0,1))


    
             1                           1              pi
            /                      gamma(-) sin(14) sin(--)
            [     2    5                 5              10
            I  sin (3 x  + 7) dx = ------------------------
            ]                                  1/5
            /                              10 6
             0
           4/5                  1          4/5                  1
     - (((6    gamma_incomplete(-, 6 I) + 6    gamma_incomplete(-, - 6 I))
                                5                               5
                 4/5                    1
     sin(14) + (6    I gamma_incomplete(-, 6 I)
                                        5
        4/5                    1                       pi
     - 6    I gamma_incomplete(-, - 6 I)) cos(14)) sin(--) - 60)/120
                               5                       10
    

\>&float(%)


    
             1.0
            /
            [       2      5
            I    sin (3.0 x  + 7.0) dx = 
            ]
            /
             0.0
    0.09820784258795788 - 0.008333333333333333
     (0.3090169943749474 (0.1367372182078336
     (4.192962712629476 I gamma__incomplete(0.2, 6.0 I)
     - 4.192962712629476 I gamma__incomplete(0.2, - 6.0 I))
     + 0.9906073556948704 (4.192962712629476 gamma__incomplete(0.2, 6.0 I)
     + 4.192962712629476 gamma__incomplete(0.2, - 6.0 I))) - 60.0)
    

\>$showev('integrate(x\*exp(-x),x,0,1)) // Integral tentu (eksak)


# Aplikasi Integral Tentu

\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add);  ...  
\>   b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x); ...  
\>   plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1,\>add): // Plot daerah antara 2 kurva

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // absis titik-titik potong kedua kurva


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir


    0.0758191713542

Hasil tersebut akan kita bandingkan dengan perhitungan secara analitik.


\>a &= solve((-x^2)-(x^3-x),x); $a // menentukan absis titik potong kedua kurva secara eksak

\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara eksak

\>$float(%)


## Panjang Kurva

Hitunglah panjang kurva berikut ini dan luas daerah di dalam kurva tersebut.


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya terlebih dahulu

\>function r(t) &= 1+sin(3\*t)/2; $'r(t)=r(t)

\>function fx(t) &= r(t)\*cos(t); $'fx(t)=fx(t)

\>function fy(t) &= r(t)\*sin(t); $'fy(t)=fy(t)

\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... e(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t ...
                                                         ^

\>$integrate(ds(x),x,0,2\*pi) //panjang (keliling) kurva


Maxima gagal melakukan perhitungan eksak integral tersebut.


Berikut kita hitung integralnya secara umerik dengan perintah EMT.


\>integrate("ds(x)",0,2\*pi)


    Function ds not found.
    Try list ... to find functions!
    Error in expression: ds(x)
     %mapexpression1:
        return expr(x,args());
    Error in map.
     %evalexpression:
        if maps then return %mapexpression1(x,f$;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

Spiral Logaritmik


\>a=0.1; plot2d("exp(a\*x)\*cos(x)","exp(a\*x)\*sin(x)",r=2,xmin=0,xmax=2\*pi):

\>&kill(a) // hapus expresi a


    
                                     done
    

\>function fx(t) &= exp(a\*t)\*cos(t); $'fx(t)=fx(t)

\>function fy(t) &= exp(a\*t)\*sin(t); $'fy(t)=fy(t)

\>function df(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... e(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t ...
                                                         ^

\>S &=integrate(df(t),t,0,2\*%pi); $S // panjang kurva (spiral)


    Maxima said:
    defint: variable of integration cannot be a constant; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    S &amp;=integrate(df(t),t,0,2*%pi); $S // panjang kurva (spiral) ...
                                  ^

\>S(a=0.1) // Panjang kurva untuk a=0.1


    Function S not found.
    Try list ... to find functions!
    Error in:
    S(a=0.1) // Panjang kurva untuk a=0.1 ...
            ^

Soal:


Tunjukkan bahwa keliling lingkaran dengan jari-jari r adalah K=2.pi.r.


Berikut adalah contoh menghitung panjang parabola.


\>plot2d("x^2",xmin=-1,xmax=1):

\>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))

\>$float(%)

\>x=-1:0.2:1; y=x^2; plot2d(x,y);  ...  
\>     plot2d(x,y,points=1,style="o#",add=1):


Panjang tersebut dapat dihampiri dengan menggunakan jumlah panjang ruas-ruas garis yang menghubungkan titik-titik pada parabola
tersebut.


\>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95191957027

Hasilnya mendekati panjang yang dihitung secara eksak. Untuk mendapatkan hampiran yang cukup akurat, jarak antar titik dapat
diperkecil, misalnya 0.1, 0.05, 0.01, dan seterusnya. Cobalah Anda ulangi perhitungannya dengan nilai-nilai tersebut.


## Koordinat Kartesius

Berikut diberikan contoh perhitungan panjang kurva menggunakan koordinat Kartesius. Kita akan hitung panjang kurva dengan
persamaan implisit:


\>z &= x^3+y^3-3\*x\*y; $z

\>plot2d(z,r=2,level=0,n=100):


Kita tertarik pada kurva di kuadran pertama.


\>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):


Kita selesaikan persamaannya untuk x.


\>$z with y=l\*x, sol &= solve(%,x); $sol


Kita gunakan solusi tersebut untuk mendefinisikan fungsi dengan Maxima.


\>function f(l) &= rhs(sol[1]); $'f(l)=f(l)


Fungsi tersebut juga dapat digunaka untuk menggambar kurvanya. Ingat, bahwa fungsi tersebut adalah nilai x dan nilai y=l*x, yakni
x=f(l) dan y=l*f(l).


\>plot2d(&f(x),&x\*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):


Elemen panjang kurva adalah:


\>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l\*f(l),l)^2)); $'ds(l)=ds(l)

\>$integrate(ds(l),l,0,1)


Integral tersebut tidak dapat dihitung secara eksak menggunakan Maxima. Kita hitung integral etrsebut secara numerik dengan Euler.
Karena kurva simetris, kita hitung untuk nilai variabel integrasi dari 0 sampai 1, kemudian hasilnya dikalikan 2. 


\>2\*integrate("ds(x)",0,1)


    4.91748872168

\>2\*romberg(&ds(x),0,1)// perintah Euler lain untuk menghitung nilai hampiran integral yang sama


    4.91748872168

Perhitungan di datas dapat dilakukan untuk sebarang fungsi x dan y dengan mendefinisikan fungsi EMT, misalnya kita beri nama
panjangkurva. Fungsi ini selalu memanggil Maxima untuk menurunkan fungsi yang diberikan.


\>function panjangkurva(fx,fy,a,b) ...


    ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
    return romberg(ds,a,b);
    endfunction
</pre>
\>panjangkurva("x","x^2",-1,1) // cek untuk menghitung panjang kurva parabola sebelumnya


    2.95788571509

Bandingkan dengan nilai eksak di atas.


\>2\*panjangkurva(mxm("f(x)"),mxm("x\*f(x)"),0,1) // cek contoh terakhir, bandingkan hasilnya!


    4.91748872168

Kita hitung panjang spiral Archimides berikut ini dengan fungsi tersebut.


\>plot2d("x\*cos(x)","x\*sin(x)",xmin=0,xmax=2\*pi,square=1):

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi)


    21.2562941482

Berikut kita definisikan fungsi yang sama namun dengan Maxima, untuk perhitungan eksak.


\>&kill(ds,x,fx,fy)


    
                                     done
    

\>function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)


    
                               2              2
                      sqrt(diff (fy, x) + diff (fx, x))
    

\>sol &= ds(x\*cos(x),x\*sin(x)); $sol // Kita gunakan untuk menghitung panjang kurva terakhir di atas

\>$sol | trigreduce | expand, $integrate(%,x,0,2\*pi), %()


    21.2562941482

Hasilnya sama dengan perhitungan menggunakan fungsi EMT.


Berikut adalah contoh lain penggunaan fungsi Maxima tersebut.


\>plot2d("3\*x^2-1","3\*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):

\>sol &= radcan(ds(3\*x^2-1,3\*x^3-1)); $sol

\>$showev('integrate(sol,x,0,1/sqrt(3))), $2\*float(%) // panjang kurva di atas


## Sikloid

Berikut kita akan menghitung panjang kurva lintasan (sikloid) suatu titik pada lingkaran yang berputar ke kanan pada permukaan
datar. Misalkan jari-jari lingkaran tersebut adalah r. Posisi titik pusat lingkaran pada saat t adalah:


Misalkan posisi titik pada lingkaran tersebut mula-mula (0,0) dan posisinya pada saat t adalah:


Berikut kita plot lintasan tersebut dan beberapa posisi lingkaran ketika t=0, t=pi/2, t=r*pi.


\>x &= r\*(t-sin(t))


    
            [0, 1.66665833335744e-7 r, 1.33330666692022e-6 r, 
    4.499797504338432e-6 r, 1.066581336583994e-5 r, 
    2.083072932167196e-5 r, 3.599352055540239e-5 r, 
    5.71526624672386e-5 r, 8.530603082730626e-5 r, 
    1.214508019889565e-4 r, 1.665833531718508e-4 r, 
    2.216991628251896e-4 r, 2.877927110806339e-4 r, 
    3.658573803051457e-4 r, 4.568853557635201e-4 r, 
    5.618675264007778e-4 r, 6.817933857540259e-4 r, 
    8.176509330039827e-4 r, 9.704265741758145e-4 r, 
    0.001141105023499428 r, 0.001330669204938795 r, 
    0.001540100153900437 r, 0.001770376919130678 r, 
    0.002022476464811601 r, 0.002297373572865413 r, 
    0.002596040745477063 r, 0.002919448107844891 r, 
    0.003268563311168871 r, 0.003644351435886262 r, 
    0.004047774895164447 r, 0.004479793338660443 r, 0.0049413635565565 r, 
    0.005433439383882244 r, 0.005956971605131645 r, 
    0.006512907859185624 r, 0.007102192544548636 r, 
    0.007725766724910044 r, 0.00838456803503801 r, 
    0.009079530587017326 r, 0.009811584876838586 r, 0.0105816576913495 r, 
    0.01139067201557714 r, 0.01223954694042984 r, 0.01312919757078923 r, 
    0.01406053493400045 r, 0.01503446588876983 r, 0.01605189303448024 r, 
    0.01711371462093175 r, 0.01822082445851714 r, 0.01937411182884202 r, 
    0.02057446139579705 r, 0.02182275311709253 r, 0.02311986215626333 r, 
    0.02446665879515308 r, 0.02586400834688696 r, 0.02731277106934082 r, 
    0.02881380207911666 r, 0.03036795126603076 r, 0.03197606320812652 r, 
    0.0336389770872163 r, 0.03535752660496472 r, 0.03713253989951881 r, 
    0.03896483946269502 r, 0.0408552420577305 r, 0.04280455863760801 r, 
    0.04481359426396048 r, 0.04688314802656623 r, 0.04901401296344043 r, 
    0.05120697598153157 r, 0.05346281777803219 r, 0.05578231276230905 r, 
    0.05816622897846346 r, 0.06061532802852698 r, 0.0631303649963022 r, 
    0.06571208837185505 r, 0.06836123997666599 r, 0.07107855488944881 r, 
    0.07386476137264342 r, 0.07672058079958999 r, 0.07964672758239233 r, 
    0.08264390910047736 r, 0.0857128256298576 r, 0.08885417027310427 r, 
    0.09206862889003742 r, 0.09535688002914089 r, 0.0987195948597075 r, 
    0.1021574371047232 r, 0.1056710629744951 r, 0.1092611211010309 r, 
    0.1129282524731764 r, 0.1166730903725168 r, 0.1204962603100498 r, 
    0.1243983799636342 r, 0.1283800591162231 r, 0.1324418995948859 r, 
    0.1365844952106265 r, 0.140808431699002 r, 0.1451142866615502 r, 
    0.1495026295080298 r, 0.1539740213994798 r]
    

\>y &= r\*(1-cos(t))


    
            [0, 4.999958333473664e-5 r, 1.999933334222437e-4 r, 
    4.499662510124569e-4 r, 7.998933390220841e-4 r, 
    0.001249739605033717 r, 0.00179946006479581 r, 
    0.002448999746720415 r, 0.003198293697380561 r, 
    0.004047266988005727 r, 0.004995834721974179 r, 
    0.006043902043303184 r, 0.00719136414613375 r, 0.00843810628521191 r, 
    0.009784003787362772 r, 0.01122892206395776 r, 0.01277271662437307 r, 
    0.01441523309043924 r, 0.01615630721187855 r, 0.01799576488272969 r, 
    0.01993342215875837 r, 0.02196908527585173 r, 0.02410255066939448 r, 
    0.02633360499462523 r, 0.02866202514797045 r, 0.03108757828935527 r, 
    0.03361002186548678 r, 0.03622910363410947 r, 0.03894456168922911 r, 
    0.04175612448730281 r, 0.04466351087439402 r, 0.04766643011428662 r, 
    0.05076458191755917 r, 0.0539576564716131 r, 0.05724533447165381 r, 
    0.06062728715262111 r, 0.06410317632206519 r, 0.06767265439396564 r, 
    0.07133536442348987 r, 0.07509094014268702 r, 0.07893900599711501 r, 
    0.08287917718339499 r, 0.08691105968769186 r, 0.09103425032511492 r, 
    0.09524833678003664 r, 0.09955289764732322 r, 0.1039475024744748 r, 
    0.1084317118046711 r, 0.113005077220716 r, 0.1176671413898787 r, 
    0.1224174381096274 r, 0.1272554923542488 r, 0.1321808203223502 r, 
    0.1371929294852391 r, 0.1422913186361759 r, 0.1474754779404944 r, 
    0.152744888986584 r, 0.1580990248377314 r, 0.1635373500848132 r, 
    0.1690593208998367 r, 0.1746643850903219 r, 0.1803519821545206 r, 
    0.1861215433374662 r, 0.1919724916878484 r, 0.1979042421157076 r, 
    0.2039162014509444 r, 0.2100077685026351 r, 0.216178334119151 r, 
    0.2224272812490723 r, 0.2287539850028937 r, 0.2351578127155118 r, 
    0.2416381240094921 r, 0.2481942708591053 r, 0.2548255976551299 r, 
    0.2615314412704124 r, 0.2683111311261794 r, 0.2751639892590951 r, 
    0.2820893303890569 r, 0.2890864619877229 r, 0.2961546843477643 r, 
    0.3032932906528349 r, 0.3105015670482534 r, 0.3177787927123868 r, 
    0.3251242399287333 r, 0.3325371741586922 r, 0.3400168541150183 r, 
    0.3475625318359485 r, 0.3551734527599992 r, 0.3628488558014202 r, 
    0.3705879734263036 r, 0.3783900317293359 r, 0.3862542505111889 r, 
    0.3941798433565377 r, 0.4021660177127022 r, 0.4102119749689023 r, 
    0.418316910536117 r, 0.4264800139275439 r, 0.4347004688396462 r, 
    0.4429774532337832 r, 0.451310139418413 r]
    

Berikut kita gambar sikloid untuk r=1.


\>ex &= x-sin(x); ey &= 1-cos(x); aspect(1);

\>plot2d(ex,ey,xmin=0,xmax=4pi,square=1); ...  
\>     plot2d("2+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2,ex(2)],[1,ey(2)],color=red,\>add); ...  
\>     plot2d(ex(2),ey(2),\>points,\>add,color=red); ...  
\>     plot2d("2pi+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2pi,ex(2pi)],[1,ey(2pi)],color=red,\>add);  ...  
\>     plot2d(ex(2pi),ey(2pi),\>points,\>add,color=red):


    Error : [0,1.66665833335744e-7*r-sin(1.66665833335744e-7*r),1.33330666692022e-6*r-sin(1.33330666692022e-6*r),4.499797504338432e-6*r-sin(4.499797504338432e-6*r),1.066581336583994e-5*r-sin(1.066581336583994e-5*r),2.083072932167196e-5*r-sin(2.083072932167196e-5*r),3.599352055540239e-5*r-sin(3.599352055540239e-5*r),5.71526624672386e-5*r-sin(5.71526624672386e-5*r),8.530603082730626e-5*r-sin(8.530603082730626e-5*r),1.214508019889565e-4*r-sin(1.214508019889565e-4*r),1.665833531718508e-4*r-sin(1.665833531718508e-4*r),2.216991628251896e-4*r-sin(2.216991628251896e-4*r),2.877927110806339e-4*r-sin(2.877927110806339e-4*r),3.658573803051457e-4*r-sin(3.658573803051457e-4*r),4.5688535576352e-4*r-sin(4.5688535576352e-4*r),5.618675264007778e-4*r-sin(5.618675264007778e-4*r),6.817933857540259e-4*r-sin(6.817933857540259e-4*r),8.176509330039827e-4*r-sin(8.176509330039827e-4*r),9.704265741758145e-4*r-sin(9.704265741758145e-4*r),0.001141105023499428*r-sin(0.001141105023499428*r),0.001330669204938795*r-sin(0.001330669204938795*r),0.001540100153900437*r-sin(0.001540100153900437*r),0.001770376919130678*r-sin(0.001770376919130678*r),0.002022476464811601*r-sin(0.002022476464811601*r),0.002297373572865413*r-sin(0.002297373572865413*r),0.002596040745477063*r-sin(0.002596040745477063*r),0.002919448107844891*r-sin(0.002919448107844891*r),0.003268563311168871*r-sin(0.003268563311168871*r),0.003644351435886262*r-sin(0.003644351435886262*r),0.004047774895164447*r-sin(0.004047774895164447*r),0.004479793338660443*r-sin(0.004479793338660443*r),0.0049413635565565*r-sin(0.0049413635565565*r),0.005433439383882244*r-sin(0.005433439383882244*r),0.005956971605131645*r-sin(0.005956971605131645*r),0.006512907859185624*r-sin(0.006512907859185624*r),0.007102192544548636*r-sin(0.007102192544548636*r),0.007725766724910044*r-sin(0.007725766724910044*r),0.00838456803503801*r-sin(0.00838456803503801*r),0.009079530587017326*r-sin(0.009079530587017326*r),0.009811584876838586*r-sin(0.009811584876838586*r),0.0105816576913495*r-sin(0.0105816576913495*r),0.01139067201557714*r-sin(0.01139067201557714*r),0.01223954694042984*r-sin(0.01223954694042984*r),0.01312919757078923*r-sin(0.01312919757078923*r),0.01406053493400045*r-sin(0.01406053493400045*r),0.01503446588876983*r-sin(0.01503446588876983*r),0.01605189303448024*r-sin(0.01605189303448024*r),0.01711371462093175*r-sin(0.01711371462093175*r),0.01822082445851714*r-sin(0.01822082445851714*r),0.01937411182884202*r-sin(0.01937411182884202*r),0.02057446139579705*r-sin(0.02057446139579705*r),0.02182275311709253*r-sin(0.02182275311709253*r),0.02311986215626333*r-sin(0.02311986215626333*r),0.02446665879515308*r-sin(0.02446665879515308*r),0.02586400834688696*r-sin(0.02586400834688696*r),0.02731277106934082*r-sin(0.02731277106934082*r),0.02881380207911666*r-sin(0.02881380207911666*r),0.03036795126603076*r-sin(0.03036795126603076*r),0.03197606320812652*r-sin(0.03197606320812652*r),0.0336389770872163*r-sin(0.0336389770872163*r),0.03535752660496472*r-sin(0.03535752660496472*r),0.03713253989951881*r-sin(0.03713253989951881*r),0.03896483946269502*r-sin(0.03896483946269502*r),0.0408552420577305*r-sin(0.0408552420577305*r),0.04280455863760801*r-sin(0.04280455863760801*r),0.04481359426396048*r-sin(0.04481359426396048*r),0.04688314802656623*r-sin(0.04688314802656623*r),0.04901401296344043*r-sin(0.04901401296344043*r),0.05120697598153157*r-sin(0.05120697598153157*r),0.05346281777803219*r-sin(0.05346281777803219*r),0.05578231276230905*r-sin(0.05578231276230905*r),0.05816622897846346*r-sin(0.05816622897846346*r),0.06061532802852698*r-sin(0.06061532802852698*r),0.0631303649963022*r-sin(0.0631303649963022*r),0.06571208837185505*r-sin(0.06571208837185505*r),0.06836123997666599*r-sin(0.06836123997666599*r),0.07107855488944881*r-sin(0.07107855488944881*r),0.07386476137264342*r-sin(0.07386476137264342*r),0.07672058079958999*r-sin(0.07672058079958999*r),0.07964672758239233*r-sin(0.07964672758239233*r),0.08264390910047736*r-sin(0.08264390910047736*r),0.0857128256298576*r-sin(0.0857128256298576*r),0.08885417027310427*r-sin(0.08885417027310427*r),0.09206862889003742*r-sin(0.09206862889003742*r),0.09535688002914089*r-sin(0.09535688002914089*r),0.0987195948597075*r-sin(0.0987195948597075*r),0.1021574371047232*r-sin(0.1021574371047232*r),0.1056710629744951*r-sin(0.1056710629744951*r),0.1092611211010309*r-sin(0.1092611211010309*r),0.1129282524731764*r-sin(0.1129282524731764*r),0.1166730903725168*r-sin(0.1166730903725168*r),0.1204962603100498*r-sin(0.1204962603100498*r),0.1243983799636342*r-sin(0.1243983799636342*r),0.1283800591162231*r-sin(0.1283800591162231*r),0.1324418995948859*r-sin(0.1324418995948859*r),0.1365844952106265*r-sin(0.1365844952106265*r),0.140808431699002*r-sin(0.140808431699002*r),0.1451142866615502*r-sin(0.1451142866615502*r),0.1495026295080298*r-sin(0.1495026295080298*r),0.1539740213994798*r-sin(0.1539740213994798*r)] does not produce a real or column vector
    
    Error generated by error() command
    
    adaptiveeval:
        error(f$|" does not produce a real or column vector"); 
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n;args());

Berikut dihitung panjang lintasan untuk 1 putaran penuh. (Jangan salah menduga bahwa panjang lintasan 1 putaran penuh sama dengan
keliling lingkaran!)


\>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds) // elemen panjang kurva sikloid


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ds &amp;= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds ...
                                                 ^

\>ds &= trigsimp(ds); $ds

\>$showev('integrate(ds,x,0,2\*pi)) // hitung panjang sikloid satu putaran penuh


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found errexp1
    #0: showev(f='integrate(ds,[0,1.66665833335744e-7*r,1.33330666692022e-6*r,4.499797504338432e-6*r,1.06658133658399...)
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate(ds,x,0,2*pi)) // hitung panjang sikloid sat ...
                                     ^

\>integrate(mxm("ds"),0,2\*pi) // hitung secara numerik


    Illegal function result in map.
     %evalexpression:
        if maps then return %mapexpression1(x,f$;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

\>romberg(mxm("ds"),0,2\*pi) // cara lain hitung secara numerik


    Wrong argument!
    
    Cannot combine a symbolic expression here.
    Did you want to create a symbolic expression?
    Then start with &amp;.
    
    Try "trace errors" to inspect local variables after errors.
    romberg:
        if cols(y)==1 then return y*(b-a); endif;
    Error in:
    romberg(mxm("ds"),0,2*pi) // cara lain hitung secara numerik ...
                             ^

Perhatikan, seperti terlihat pada gambar, panjang sikloid lebih besar daripada keliling lingkarannya, yakni:


## Kurvatur (Kelengkungan) Kurva

image: Osculating.png


Aslinya, kelengkungan kurva diferensiabel (yakni, kurva mulus yang tidak lancip) di titik P didefinisikan melalui lingkaran
oskulasi (yaitu, lingkaran yang melalui titik P dan terbaik memperkirakan, paling banyak menyinggung kurva di sekitar P). Pusat
dan radius kelengkungan kurva di P adalah pusat dan radius lingkaran oskulasi. Kelengkungan adalah kebalikan dari radius
kelengkungan:


dengan R adalah radius kelengkungan. (Setiap lingkaran memiliki kelengkungan ini pada setiap titiknya, dapat diartikan, setiap
lingkaran berputar 2pi sejauh 2piR.)


Definisi ini sulit dimanipulasi dan dinyatakan ke dalam rumus untuk kurva umum. Oleh karena itu digunakan definisi lain yang
ekivalen.


## Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva



Setiap kurva diferensiabel dapat dinyatakan dengan persamaan parametrik terhadap panjang kurva s:


dengan x dan y adalah fungsi riil yang diferensiabel, yang memenuhi:


Ini berarti bahwa vektor singgung


memiliki norm 1 dan merupakan vektor singgung satuan.


Apabila kurvanya memiliki turunan kedua, artinya turunan kedua x dan y ada, maka T'(s) ada. Vektor ini merupakan normal kurva yang
arahnya menuju pusat kurvatur, norm-nya merupakan nilai kurvatur (kelengkungan):


Nilai


disebut jari-jari (radius) kelengkungan kurva.


Bilangan riil


disebut nilai kelengkungan bertanda.


Contoh:


Akan ditentukan kurvatur lingkaran


\>fx &= r\*cos(t); fy &=r\*sin(t);

\>&assume(t\>0,r\>0); s &=integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t); s // elemen panjang kurva, panjang busur lingkaran (s)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... =integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t); s // elemen ...
                                                         ^

\>&kill(s); fx &= r\*cos(s/r); fy &=r\*sin(s/r); // definisi ulang persamaan parametrik terhadap s dengan substitusi t=s/r

\>k &= trigsimp(sqrt(diff(fx,s,2)^2+diff(fy,s,2)^2)); $k // nilai kurvatur lingkaran dengan menggunakan definisi di atas


Untuk representasi parametrik umum, misalkan


merupakan persamaan parametrik untuk kurva bidang yang terdiferensialkan dua kali. Kurvatur untuk kurva tersebut didefinisikan
sebagai


Selanjutnya, pembilang pada persamaan di atas dapat dicari sebagai berikut.


Jadi, rumus kurvatur untuk kurva parametrik


adalah


Jika kurvanya dinyatakan dengan persamaan parametrik pada koordinat kutub


maka rumus kurvaturnya adalah


(Silakan Anda turunkan rumus tersebut!)


Contoh:


Lingkaran dengan pusat (0,0) dan jari-jari r dapat dinyatakan dengan persamaan parametrik


Nilai kelengkungan lingkaran tersebut adalah


Hasil cocok dengan definisi kurvatur suatu kelengkungan.


Kurva


dapat dinyatakan ke dalam persamaan parametrik


sehingga kurvaturnya adalah


Contoh:


Akan ditentukan kurvatur parabola


\>function f(x) &= a\*x^2+b\*x+c; $y=f(x)

\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... (x) &amp;= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x)  ...
                                                         ^

\>function f(x) &= x^2+x+1; $y=f(xk a=b=c=1


    Closing bracket missing.
    Found: y=f(xk a=b=c=1
    Brackets: 1 (, 0 [
    Symbolic expression expected.
    Error in:
    function f(x) &amp;= x^2+x+1; $y=f(xk a=b=c=1 ...
                                             ^

\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... (x) &amp;= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x)  ...
                                                         ^

Berikut kita gambar parabola tersebut beserta kurva kelengkungan, kurva jari-jari kelengkungan dan salah satu lingkaran oskulasi
di titik puncak parabola. Perhatikan, puncak parabola dan jari-jari lingkaran oskulasi di puncak parabola adalah


sehingga pusat lingkaran oskulasi adalah (-1/2, 5/4).


\>plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,\>add); ...  
\>   plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


    Error : f(x) does not produce a real or column vector
    
    Error generated by error() command
    
     %ploteval:
        error(f$|" does not produce a real or column vector"); 
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

Untuk kurva yang dinyatakan dengan fungsi implisit


dengan turunan-turunan parsial


berlaku


sehingga kurvaturnya adalah


(Silakan Anda turunkan sendiri!)


Contoh 1:


Parabola 


dapat dinyatakan ke dalam persamaan implisit


\>function F(x,y) &=a\*x^2+b\*x+c-y; $F(x,y)

\>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)  


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    Fx &amp;= diff(F(x,y),x), Fxx &amp;=diff(F(x,y),x,2), Fy &amp;=diff(F(x,y) ...
                        ^

\>function k(x) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); $'k(x)=k(x) // kurvatur parabola tersebut


Hasilnya sama dengan sebelumnya yang menggunakan persamaan parabola biasa.


# LATIHAN 4-Integral dan Kurvatur (Kelengkungan) Kurva dengan(EMT)

 ==========================================  
 A. Menghitung Integral Fungsi  
 ==========================================  
 A.1 Fungsi Polinomial  

\> function f1(x) &= x^2


    
                                     2                         2
            [0, 2.7777500001498e-14 r , 1.777706668053906e-12 r , 
                           2                         2
    2.024817758005038e-11 r , 1.137595747549299e-10 r , 
                           2                        2
    4.339192840727639e-10 r , 1.295533521972174e-9 r , 
                          2                        2
    3.266426827094104e-9 r , 7.277118895509326e-9 r , 
                          2                        2
    1.475029730376073e-8 r , 2.775001355397757e-8 r , 
                          2                       2
    4.915051879738995e-8 r , 8.28246445511412e-8 r , 
                         2                        2
    1.33851622723744e-7 r , 2.087442283111582e-7 r , 
                          2                       2
    3.156951172237287e-7 r , 4.64842220857938e-7 r , 
                          2                        2
    6.685530482422835e-7 r , 9.417277358666075e-7 r , 
                         2                        2
    1.30212067465563e-6 r , 1.770680532972444e-6 r , 
                          2                        2
    2.371908484044149e-6 r , 3.134234435790633e-6 r , 
                          2                        2
    4.090411050716832e-6 r , 5.277925333300395e-6 r , 
                          2                        2
    6.739427552177103e-6 r , 8.523177254399114e-6 r , 
                          2                        2
    1.068350611911921e-5 r , 1.328129738824626e-5 r , 
                          2                        2
    1.638448160192355e-5 r , 2.006854835710647e-5 r , 
                         2                        2
    2.44170737980647e-5 r , 2.952226353832265e-5 r , 
                          2                        2
    3.548551070434468e-5 r , 4.241796878224187e-5 r , 
                          2                        2
    5.044113893984222e-5 r , 5.968747148772726e-5 r , 
                          2                        2
    7.030098113418114e-5 r , 8.243787568058321e-5 r , 
                          2                       2
    9.626719779540763e-5 r , 1.11971479496896e-4 r , 
                          2                        2
    1.297474089664522e-4 r , 1.498065093069853e-4 r , 
                          2                        2
    1.723758288528179e-4 r , 1.976986426302469e-4 r , 
                          2                        2
    2.260351645605837e-4 r , 2.576632699903951e-4 r , 
                          2                        2
    2.928792281266932e-4 r , 3.319984439480964e-4 r , 
                          2                        2
    3.753562091564763e-4 r , 4.233084617271431e-4 r , 
                          2                       2
    4.762325536095718e-4 r , 5.34528026124617e-4 r , 
                          2                        2
    5.986173925984417e-4 r , 6.689469277678383e-4 r , 
                          2                        2
    7.459874634862211e-4 r , 8.302351902545073e-4 r , 
                          2                        2
    9.222124640960191e-4 r , 0.001022468618290102 r , 
                          2                        2
    0.001131580779474263 r , 0.001250154687620788 r , 
                          2                        2
    0.001378825519389357 r , 0.001518258714353595 r , 
                          2                        2
    0.001669150803595751 r , 0.001832230240160423 r , 
                          2                        2
    0.002008258230854871 r , 0.002198029568880921 r , 
                          2                        2
    0.002402373466780307 r , 0.002622154389173151 r , 
                          2                        2
    0.002858272884767075 r , 0.003111666417112067 r , 
                          2                        2
    0.003383310193575043 r , 0.003674217992005929 r , 
                          2                        2
    0.003985442984566339 r , 0.004318078558190487 r , 
                          2                        2
    0.004673259131147316 r , 0.005052160965172387 r , 
                          2                        2
    0.005456002972637555 r , 0.005886047518226416 r , 
                          2                        2
    0.006343601214583815 r , 0.006830015711407966 r , 
                          2                        2
    0.007346688477454374 r , 0.007895063574921807 r , 
                          2                        2
    0.008476632425691433 r , 0.009092934568891969 r , 
                          2                       2
    0.009745558409264787 r , 0.01043614195580549 r , 
                         2                       2
    0.01116637355015972 r , 0.01193799258425414 r , 
                         2                       2
    0.01275279020664547 r , 0.01361261001707348 r , 
                         2                       2
    0.01451934874870728 r , 0.01547495693757671 r , 
                         2                       2
    0.01648143957868493 r , 0.01754085676830185 r , 
                         2                       2
    0.01865532433194167 r , 0.01982701443753252 r , 
                         2                       2
    0.02105815619329058 r , 0.02235103622981523 r , 
                         2
    0.02370799926592746 r ]
    

\> $showev('integrate(x^2,x))


    
    Maxima output too long!
    Error in:
     $showev('integrate(x^2,x)) ...
                               ^

\> integrate(f1,0,2)


    Illegal function result in map.
     %evalexpression:
        if maps then return map(f$,x;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

\> plot2d("x^2",0,2,\>filled):


A.2 Fungsi Trigonometri Sinus


\> function f2(x) &= sin(x)


    
            [0, sin(1.66665833335744e-7 r), sin(1.33330666692022e-6 r), 
    sin(4.499797504338432e-6 r), sin(1.066581336583994e-5 r), 
    sin(2.083072932167196e-5 r), sin(3.599352055540239e-5 r), 
    sin(5.71526624672386e-5 r), sin(8.530603082730626e-5 r), 
    sin(1.214508019889565e-4 r), sin(1.665833531718508e-4 r), 
    sin(2.216991628251896e-4 r), sin(2.877927110806339e-4 r), 
    sin(3.658573803051457e-4 r), sin(4.568853557635201e-4 r), 
    sin(5.618675264007778e-4 r), sin(6.817933857540259e-4 r), 
    sin(8.176509330039827e-4 r), sin(9.704265741758145e-4 r), 
    sin(0.001141105023499428 r), sin(0.001330669204938795 r), 
    sin(0.001540100153900437 r), sin(0.001770376919130678 r), 
    sin(0.002022476464811601 r), sin(0.002297373572865413 r), 
    sin(0.002596040745477063 r), sin(0.002919448107844891 r), 
    sin(0.003268563311168871 r), sin(0.003644351435886262 r), 
    sin(0.004047774895164447 r), sin(0.004479793338660443 r), 
    sin(0.0049413635565565 r), sin(0.005433439383882244 r), 
    sin(0.005956971605131645 r), sin(0.006512907859185624 r), 
    sin(0.007102192544548636 r), sin(0.007725766724910044 r), 
    sin(0.00838456803503801 r), sin(0.009079530587017326 r), 
    sin(0.009811584876838586 r), sin(0.0105816576913495 r), 
    sin(0.01139067201557714 r), sin(0.01223954694042984 r), 
    sin(0.01312919757078923 r), sin(0.01406053493400045 r), 
    sin(0.01503446588876983 r), sin(0.01605189303448024 r), 
    sin(0.01711371462093175 r), sin(0.01822082445851714 r), 
    sin(0.01937411182884202 r), sin(0.02057446139579705 r), 
    sin(0.02182275311709253 r), sin(0.02311986215626333 r), 
    sin(0.02446665879515308 r), sin(0.02586400834688696 r), 
    sin(0.02731277106934082 r), sin(0.02881380207911666 r), 
    sin(0.03036795126603076 r), sin(0.03197606320812652 r), 
    sin(0.0336389770872163 r), sin(0.03535752660496472 r), 
    sin(0.03713253989951881 r), sin(0.03896483946269502 r), 
    sin(0.0408552420577305 r), sin(0.04280455863760801 r), 
    sin(0.04481359426396048 r), sin(0.04688314802656623 r), 
    sin(0.04901401296344043 r), sin(0.05120697598153157 r), 
    sin(0.05346281777803219 r), sin(0.05578231276230905 r), 
    sin(0.05816622897846346 r), sin(0.06061532802852698 r), 
    sin(0.0631303649963022 r), sin(0.06571208837185505 r), 
    sin(0.06836123997666599 r), sin(0.07107855488944881 r), 
    sin(0.07386476137264342 r), sin(0.07672058079958999 r), 
    sin(0.07964672758239233 r), sin(0.08264390910047736 r), 
    sin(0.0857128256298576 r), sin(0.08885417027310427 r), 
    sin(0.09206862889003742 r), sin(0.09535688002914089 r), 
    sin(0.0987195948597075 r), sin(0.1021574371047232 r), 
    sin(0.1056710629744951 r), sin(0.1092611211010309 r), 
    sin(0.1129282524731764 r), sin(0.1166730903725168 r), 
    sin(0.1204962603100498 r), sin(0.1243983799636342 r), 
    sin(0.1283800591162231 r), sin(0.1324418995948859 r), 
    sin(0.1365844952106265 r), sin(0.140808431699002 r), 
    sin(0.1451142866615502 r), sin(0.1495026295080298 r), 
    sin(0.1539740213994798 r)]
    

\> $showev('integrate(sin(x),x))


    
    Maxima output too long!
    Error in:
     $showev('integrate(sin(x),x)) ...
                                  ^

\> integrate(f2,0,pi)


    Illegal function result in map.
     %evalexpression:
        if maps then return map(f$,x;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

\> plot2d("sin(x)",0,pi,\>filled):


A.3 Fungsi Trigonometri Kosinus


\> function f3(x) &= cos(x)


    
            [1, cos(1.66665833335744e-7 r), cos(1.33330666692022e-6 r), 
    cos(4.499797504338432e-6 r), cos(1.066581336583994e-5 r), 
    cos(2.083072932167196e-5 r), cos(3.599352055540239e-5 r), 
    cos(5.71526624672386e-5 r), cos(8.530603082730626e-5 r), 
    cos(1.214508019889565e-4 r), cos(1.665833531718508e-4 r), 
    cos(2.216991628251896e-4 r), cos(2.877927110806339e-4 r), 
    cos(3.658573803051457e-4 r), cos(4.568853557635201e-4 r), 
    cos(5.618675264007778e-4 r), cos(6.817933857540259e-4 r), 
    cos(8.176509330039827e-4 r), cos(9.704265741758145e-4 r), 
    cos(0.001141105023499428 r), cos(0.001330669204938795 r), 
    cos(0.001540100153900437 r), cos(0.001770376919130678 r), 
    cos(0.002022476464811601 r), cos(0.002297373572865413 r), 
    cos(0.002596040745477063 r), cos(0.002919448107844891 r), 
    cos(0.003268563311168871 r), cos(0.003644351435886262 r), 
    cos(0.004047774895164447 r), cos(0.004479793338660443 r), 
    cos(0.0049413635565565 r), cos(0.005433439383882244 r), 
    cos(0.005956971605131645 r), cos(0.006512907859185624 r), 
    cos(0.007102192544548636 r), cos(0.007725766724910044 r), 
    cos(0.00838456803503801 r), cos(0.009079530587017326 r), 
    cos(0.009811584876838586 r), cos(0.0105816576913495 r), 
    cos(0.01139067201557714 r), cos(0.01223954694042984 r), 
    cos(0.01312919757078923 r), cos(0.01406053493400045 r), 
    cos(0.01503446588876983 r), cos(0.01605189303448024 r), 
    cos(0.01711371462093175 r), cos(0.01822082445851714 r), 
    cos(0.01937411182884202 r), cos(0.02057446139579705 r), 
    cos(0.02182275311709253 r), cos(0.02311986215626333 r), 
    cos(0.02446665879515308 r), cos(0.02586400834688696 r), 
    cos(0.02731277106934082 r), cos(0.02881380207911666 r), 
    cos(0.03036795126603076 r), cos(0.03197606320812652 r), 
    cos(0.0336389770872163 r), cos(0.03535752660496472 r), 
    cos(0.03713253989951881 r), cos(0.03896483946269502 r), 
    cos(0.0408552420577305 r), cos(0.04280455863760801 r), 
    cos(0.04481359426396048 r), cos(0.04688314802656623 r), 
    cos(0.04901401296344043 r), cos(0.05120697598153157 r), 
    cos(0.05346281777803219 r), cos(0.05578231276230905 r), 
    cos(0.05816622897846346 r), cos(0.06061532802852698 r), 
    cos(0.0631303649963022 r), cos(0.06571208837185505 r), 
    cos(0.06836123997666599 r), cos(0.07107855488944881 r), 
    cos(0.07386476137264342 r), cos(0.07672058079958999 r), 
    cos(0.07964672758239233 r), cos(0.08264390910047736 r), 
    cos(0.0857128256298576 r), cos(0.08885417027310427 r), 
    cos(0.09206862889003742 r), cos(0.09535688002914089 r), 
    cos(0.0987195948597075 r), cos(0.1021574371047232 r), 
    cos(0.1056710629744951 r), cos(0.1092611211010309 r), 
    cos(0.1129282524731764 r), cos(0.1166730903725168 r), 
    cos(0.1204962603100498 r), cos(0.1243983799636342 r), 
    cos(0.1283800591162231 r), cos(0.1324418995948859 r), 
    cos(0.1365844952106265 r), cos(0.140808431699002 r), 
    cos(0.1451142866615502 r), cos(0.1495026295080298 r), 
    cos(0.1539740213994798 r)]
    

\> $showev('integrate(cos(x),x))


    
    Maxima output too long!
    Error in:
     $showev('integrate(cos(x),x)) ...
                                  ^

\> integrate(f3,0,pi/2)


    Illegal function result in map.
     %evalexpression:
        if maps then return map(f$,x;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

\> plot2d("cos(x)",0,pi/2,\>filled):


A.4 Fungsi Eksponensial


\> function f4(x) &= exp(x)


    
                 1.66665833335744e-7 r   1.33330666692022e-6 r
            [1, E                     , E                     , 
     4.499797504338432e-6 r   1.066581336583994e-5 r
    E                      , E                      , 
     2.083072932167196e-5 r   3.599352055540239e-5 r
    E                      , E                      , 
     5.71526624672386e-5 r   8.530603082730626e-5 r
    E                     , E                      , 
     1.214508019889565e-4 r   1.665833531718508e-4 r
    E                      , E                      , 
     2.216991628251896e-4 r   2.877927110806339e-4 r
    E                      , E                      , 
     3.658573803051457e-4 r   4.568853557635201e-4 r
    E                      , E                      , 
     5.618675264007778e-4 r   6.817933857540259e-4 r
    E                      , E                      , 
     8.176509330039827e-4 r   9.704265741758145e-4 r
    E                      , E                      , 
     0.001141105023499428 r   0.001330669204938795 r
    E                      , E                      , 
     0.001540100153900437 r   0.001770376919130678 r
    E                      , E                      , 
     0.002022476464811601 r   0.002297373572865413 r
    E                      , E                      , 
     0.002596040745477063 r   0.002919448107844891 r
    E                      , E                      , 
     0.003268563311168871 r   0.003644351435886262 r
    E                      , E                      , 
     0.004047774895164447 r   0.004479793338660443 r
    E                      , E                      , 
     0.0049413635565565 r   0.005433439383882244 r
    E                    , E                      , 
     0.005956971605131645 r   0.006512907859185624 r
    E                      , E                      , 
     0.007102192544548636 r   0.007725766724910044 r
    E                      , E                      , 
     0.00838456803503801 r   0.009079530587017326 r
    E                     , E                      , 
     0.009811584876838586 r   0.0105816576913495 r
    E                      , E                    , 
     0.01139067201557714 r   0.01223954694042984 r
    E                     , E                     , 
     0.01312919757078923 r   0.01406053493400045 r
    E                     , E                     , 
     0.01503446588876983 r   0.01605189303448024 r
    E                     , E                     , 
     0.01711371462093175 r   0.01822082445851714 r
    E                     , E                     , 
     0.01937411182884202 r   0.02057446139579705 r
    E                     , E                     , 
     0.02182275311709253 r   0.02311986215626333 r
    E                     , E                     , 
     0.02446665879515308 r   0.02586400834688696 r
    E                     , E                     , 
     0.02731277106934082 r   0.02881380207911666 r
    E                     , E                     , 
     0.03036795126603076 r   0.03197606320812652 r
    E                     , E                     , 
     0.0336389770872163 r   0.03535752660496472 r
    E                    , E                     , 
     0.03713253989951881 r   0.03896483946269502 r
    E                     , E                     , 
     0.0408552420577305 r   0.04280455863760801 r
    E                    , E                     , 
     0.04481359426396048 r   0.04688314802656623 r
    E                     , E                     , 
     0.04901401296344043 r   0.05120697598153157 r
    E                     , E                     , 
     0.05346281777803219 r   0.05578231276230905 r
    E                     , E                     , 
     0.05816622897846346 r   0.06061532802852698 r
    E                     , E                     , 
     0.0631303649963022 r   0.06571208837185505 r
    E                    , E                     , 
     0.06836123997666599 r   0.07107855488944881 r
    E                     , E                     , 
     0.07386476137264342 r   0.07672058079958999 r
    E                     , E                     , 
     0.07964672758239233 r   0.08264390910047736 r
    E                     , E                     , 
     0.0857128256298576 r   0.08885417027310427 r
    E                    , E                     , 
     0.09206862889003742 r   0.09535688002914089 r
    E                     , E                     , 
     0.0987195948597075 r   0.1021574371047232 r   0.1056710629744951 r
    E                    , E                    , E                    , 
     0.1092611211010309 r   0.1129282524731764 r   0.1166730903725168 r
    E                    , E                    , E                    , 
     0.1204962603100498 r   0.1243983799636342 r   0.1283800591162231 r
    E                    , E                    , E                    , 
     0.1324418995948859 r   0.1365844952106265 r   0.140808431699002 r
    E                    , E                    , E                   , 
     0.1451142866615502 r   0.1495026295080298 r   0.1539740213994798 r
    E                    , E                    , E                    ]
    

\> $showev('integrate(exp(x),x))


    
    Maxima output too long!
    Error in:
     $showev('integrate(exp(x),x)) ...
                                  ^

\> integrate(f4,0,1)


    Illegal function result in map.
     %evalexpression:
        if maps then return map(f$,x;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

\> plot2d("exp(x)",0,1,\>filled):


A.5 Fungsi Logaritma Natural


\> function f5(x) &= log(x)


    Maxima said:
    log: encountered log(0).
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     function f5(x) &amp;= log(x) ...
                             ^

\> $showev('integrate(log(x),x))


    Maxima said:
    log: encountered log(0).
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate(log(x),x)) ...
                                  ^

\> integrate(f5,1,exp(1))


    Variable or function f5 not found.
    Error in:
     integrate(f5,1,exp(1)) ...
                 ^

\> plot2d("log(x)",1,exp(1),\>filled):


 ==========================================  
 B. Menghitung Integral Fungsi yang Tidak Memiliki Antiturunan  

Elementer


 ==========================================


 Tidak semua fungsi dapat diintegralkan menggunakan fungsi-fungsi
elementer. Beberapa fungsi tidak memiliki antiturunan elementer,
sehingga perhitungan integral tentunya dilakukan menggunakan metode
numerik.


 Perlu diperhatikan bahwa istilah tidak dapat diintegralkan pada
bagian   ini bukan berarti nilai integral tentu tidak dapat dihitung.
Integral   tentu tetap dapat dihampiri menggunakan metode numerik.


 B.1 Fungsi Eksponensial Gaussian  

\> function f6(x) &= exp(-x^2)


    
                                        2                            2
                 - 2.7777500001498e-14 r    - 1.777706668053906e-12 r
            [1, E                        , E                          , 
                              2                            2
     - 2.024817758005038e-11 r    - 1.137595747549299e-10 r
    E                          , E                          , 
                              2                           2
     - 4.339192840727639e-10 r    - 1.295533521972174e-9 r
    E                          , E                         , 
                             2                           2
     - 3.266426827094104e-9 r    - 7.277118895509326e-9 r
    E                         , E                         , 
                             2                           2
     - 1.475029730376073e-8 r    - 2.775001355397757e-8 r
    E                         , E                         , 
                             2                          2
     - 4.915051879738995e-8 r    - 8.28246445511412e-8 r
    E                         , E                        , 
                            2                           2
     - 1.33851622723744e-7 r    - 2.087442283111582e-7 r
    E                        , E                         , 
                             2                          2
     - 3.156951172237287e-7 r    - 4.64842220857938e-7 r
    E                         , E                        , 
                             2                           2
     - 6.685530482422835e-7 r    - 9.417277358666075e-7 r
    E                         , E                         , 
                            2                           2
     - 1.30212067465563e-6 r    - 1.770680532972444e-6 r
    E                        , E                         , 
                             2                           2
     - 2.371908484044149e-6 r    - 3.134234435790633e-6 r
    E                         , E                         , 
                             2                           2
     - 4.090411050716832e-6 r    - 5.277925333300395e-6 r
    E                         , E                         , 
                             2                           2
     - 6.739427552177103e-6 r    - 8.523177254399114e-6 r
    E                         , E                         , 
                             2                           2
     - 1.068350611911921e-5 r    - 1.328129738824626e-5 r
    E                         , E                         , 
                             2                           2
     - 1.638448160192355e-5 r    - 2.006854835710647e-5 r
    E                         , E                         , 
                            2                           2
     - 2.44170737980647e-5 r    - 2.952226353832265e-5 r
    E                        , E                         , 
                             2                           2
     - 3.548551070434468e-5 r    - 4.241796878224187e-5 r
    E                         , E                         , 
                             2                           2
     - 5.044113893984222e-5 r    - 5.968747148772726e-5 r
    E                         , E                         , 
                             2                           2
     - 7.030098113418114e-5 r    - 8.243787568058321e-5 r
    E                         , E                         , 
                             2                          2
     - 9.626719779540763e-5 r    - 1.11971479496896e-4 r
    E                         , E                        , 
                             2                           2
     - 1.297474089664522e-4 r    - 1.498065093069853e-4 r
    E                         , E                         , 
                             2                           2
     - 1.723758288528179e-4 r    - 1.976986426302469e-4 r
    E                         , E                         , 
                             2                           2
     - 2.260351645605837e-4 r    - 2.576632699903951e-4 r
    E                         , E                         , 
                             2                           2
     - 2.928792281266932e-4 r    - 3.319984439480964e-4 r
    E                         , E                         , 
                             2                           2
     - 3.753562091564763e-4 r    - 4.233084617271431e-4 r
    E                         , E                         , 
                             2                          2
     - 4.762325536095718e-4 r    - 5.34528026124617e-4 r
    E                         , E                        , 
                             2                           2
     - 5.986173925984417e-4 r    - 6.689469277678383e-4 r
    E                         , E                         , 
                             2                           2
     - 7.459874634862211e-4 r    - 8.302351902545073e-4 r
    E                         , E                         , 
                             2                           2
     - 9.222124640960191e-4 r    - 0.001022468618290102 r
    E                         , E                         , 
                             2                           2
     - 0.001131580779474263 r    - 0.001250154687620788 r
    E                         , E                         , 
                             2                           2
     - 0.001378825519389357 r    - 0.001518258714353595 r
    E                         , E                         , 
                             2                           2
     - 0.001669150803595751 r    - 0.001832230240160423 r
    E                         , E                         , 
                             2                           2
     - 0.002008258230854871 r    - 0.002198029568880921 r
    E                         , E                         , 
                             2                           2
     - 0.002402373466780307 r    - 0.002622154389173151 r
    E                         , E                         , 
                             2                           2
     - 0.002858272884767075 r    - 0.003111666417112067 r
    E                         , E                         , 
                             2                           2
     - 0.003383310193575043 r    - 0.003674217992005929 r
    E                         , E                         , 
                             2                           2
     - 0.003985442984566339 r    - 0.004318078558190487 r
    E                         , E                         , 
                             2                           2
     - 0.004673259131147316 r    - 0.005052160965172387 r
    E                         , E                         , 
                             2                           2
     - 0.005456002972637555 r    - 0.005886047518226416 r
    E                         , E                         , 
                             2                           2
     - 0.006343601214583815 r    - 0.006830015711407966 r
    E                         , E                         , 
                             2                           2
     - 0.007346688477454374 r    - 0.007895063574921807 r
    E                         , E                         , 
                             2                           2
     - 0.008476632425691433 r    - 0.009092934568891969 r
    E                         , E                         , 
                             2                          2
     - 0.009745558409264787 r    - 0.01043614195580549 r
    E                         , E                        , 
                            2                          2
     - 0.01116637355015972 r    - 0.01193799258425414 r
    E                        , E                        , 
                            2                          2
     - 0.01275279020664547 r    - 0.01361261001707348 r
    E                        , E                        , 
                            2                          2
     - 0.01451934874870728 r    - 0.01547495693757671 r
    E                        , E                        , 
                            2                          2
     - 0.01648143957868493 r    - 0.01754085676830185 r
    E                        , E                        , 
                            2                          2
     - 0.01865532433194167 r    - 0.01982701443753252 r
    E                        , E                        , 
                            2                          2
     - 0.02105815619329058 r    - 0.02235103622981523 r
    E                        , E                        , 
                            2
     - 0.02370799926592746 r
    E                        ]
    

\> $showev('integrate(exp(-x^2),x))


    
    Maxima output too long!
    Error in:
     $showev('integrate(exp(-x^2),x)) ...
                                     ^

\> integrate(f6,0,pi)


    Illegal function result in map.
     %evalexpression:
        if maps then return map(f$,x;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

\> plot2d("exp(-x^2)",0,pi,\>filled):


B.2 Fungsi (x^x)


\> function f7(x) &= x^x


    
            expt([0, 1.66665833335744e-7 r, 1.33330666692022e-6 r, 
    4.499797504338432e-6 r, 1.066581336583994e-5 r, 
    2.083072932167196e-5 r, 3.599352055540239e-5 r, 
    5.71526624672386e-5 r, 8.530603082730626e-5 r, 
    1.214508019889565e-4 r, 1.665833531718508e-4 r, 
    2.216991628251896e-4 r, 2.877927110806339e-4 r, 
    3.658573803051457e-4 r, 4.568853557635201e-4 r, 
    5.618675264007778e-4 r, 6.817933857540259e-4 r, 
    8.176509330039827e-4 r, 9.704265741758145e-4 r, 
    0.001141105023499428 r, 0.001330669204938795 r, 
    0.001540100153900437 r, 0.001770376919130678 r, 
    0.002022476464811601 r, 0.002297373572865413 r, 
    0.002596040745477063 r, 0.002919448107844891 r, 
    0.003268563311168871 r, 0.003644351435886262 r, 
    0.004047774895164447 r, 0.004479793338660443 r, 0.0049413635565565 r, 
    0.005433439383882244 r, 0.005956971605131645 r, 
    0.006512907859185624 r, 0.007102192544548636 r, 
    0.007725766724910044 r, 0.00838456803503801 r, 
    0.009079530587017326 r, 0.009811584876838586 r, 0.0105816576913495 r, 
    0.01139067201557714 r, 0.01223954694042984 r, 0.01312919757078923 r, 
    0.01406053493400045 r, 0.01503446588876983 r, 0.01605189303448024 r, 
    0.01711371462093175 r, 0.01822082445851714 r, 0.01937411182884202 r, 
    0.02057446139579705 r, 0.02182275311709253 r, 0.02311986215626333 r, 
    0.02446665879515308 r, 0.02586400834688696 r, 0.02731277106934082 r, 
    0.02881380207911666 r, 0.03036795126603076 r, 0.03197606320812652 r, 
    0.0336389770872163 r, 0.03535752660496472 r, 0.03713253989951881 r, 
    0.03896483946269502 r, 0.0408552420577305 r, 0.04280455863760801 r, 
    0.04481359426396048 r, 0.04688314802656623 r, 0.04901401296344043 r, 
    0.05120697598153157 r, 0.05346281777803219 r, 0.05578231276230905 r, 
    0.05816622897846346 r, 0.06061532802852698 r, 0.0631303649963022 r, 
    0.06571208837185505 r, 0.06836123997666599 r, 0.07107855488944881 r, 
    0.07386476137264342 r, 0.07672058079958999 r, 0.07964672758239233 r, 
    0.08264390910047736 r, 0.0857128256298576 r, 0.08885417027310427 r, 
    0.09206862889003742 r, 0.09535688002914089 r, 0.0987195948597075 r, 
    0.1021574371047232 r, 0.1056710629744951 r, 0.1092611211010309 r, 
    0.1129282524731764 r, 0.1166730903725168 r, 0.1204962603100498 r, 
    0.1243983799636342 r, 0.1283800591162231 r, 0.1324418995948859 r, 
    0.1365844952106265 r, 0.140808431699002 r, 0.1451142866615502 r, 
    0.1495026295080298 r, 0.1539740213994798 r], 
    [0, 1.66665833335744e-7 r, 1.33330666692022e-6 r, 
    4.499797504338432e-6 r, 1.066581336583994e-5 r, 
    2.083072932167196e-5 r, 3.599352055540239e-5 r, 
    5.71526624672386e-5 r, 8.530603082730626e-5 r, 
    1.214508019889565e-4 r, 1.665833531718508e-4 r, 
    2.216991628251896e-4 r, 2.877927110806339e-4 r, 
    3.658573803051457e-4 r, 4.568853557635201e-4 r, 
    5.618675264007778e-4 r, 6.817933857540259e-4 r, 
    8.176509330039827e-4 r, 9.704265741758145e-4 r, 
    0.001141105023499428 r, 0.001330669204938795 r, 
    0.001540100153900437 r, 0.001770376919130678 r, 
    0.002022476464811601 r, 0.002297373572865413 r, 
    0.002596040745477063 r, 0.002919448107844891 r, 
    0.003268563311168871 r, 0.003644351435886262 r, 
    0.004047774895164447 r, 0.004479793338660443 r, 0.0049413635565565 r, 
    0.005433439383882244 r, 0.005956971605131645 r, 
    0.006512907859185624 r, 0.007102192544548636 r, 
    0.007725766724910044 r, 0.00838456803503801 r, 
    0.009079530587017326 r, 0.009811584876838586 r, 0.0105816576913495 r, 
    0.01139067201557714 r, 0.01223954694042984 r, 0.01312919757078923 r, 
    0.01406053493400045 r, 0.01503446588876983 r, 0.01605189303448024 r, 
    0.01711371462093175 r, 0.01822082445851714 r, 0.01937411182884202 r, 
    0.02057446139579705 r, 0.02182275311709253 r, 0.02311986215626333 r, 
    0.02446665879515308 r, 0.02586400834688696 r, 0.02731277106934082 r, 
    0.02881380207911666 r, 0.03036795126603076 r, 0.03197606320812652 r, 
    0.0336389770872163 r, 0.03535752660496472 r, 0.03713253989951881 r, 
    0.03896483946269502 r, 0.0408552420577305 r, 0.04280455863760801 r, 
    0.04481359426396048 r, 0.04688314802656623 r, 0.04901401296344043 r, 
    0.05120697598153157 r, 0.05346281777803219 r, 0.05578231276230905 r, 
    0.05816622897846346 r, 0.06061532802852698 r, 0.0631303649963022 r, 
    0.06571208837185505 r, 0.06836123997666599 r, 0.07107855488944881 r, 
    0.07386476137264342 r, 0.07672058079958999 r, 0.07964672758239233 r, 
    0.08264390910047736 r, 0.0857128256298576 r, 0.08885417027310427 r, 
    0.09206862889003742 r, 0.09535688002914089 r, 0.0987195948597075 r, 
    0.1021574371047232 r, 0.1056710629744951 r, 0.1092611211010309 r, 
    0.1129282524731764 r, 0.1166730903725168 r, 0.1204962603100498 r, 
    0.1243983799636342 r, 0.1283800591162231 r, 0.1324418995948859 r, 
    0.1365844952106265 r, 0.140808431699002 r, 0.1451142866615502 r, 
    0.1495026295080298 r, 0.1539740213994798 r])
    

\> integrate(f7,0,1)


    Illegal function result in map.
     %evalexpression:
        if maps then return map(f$,x;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

\> plot2d("x^x",0,1,\>filled):


B.3 Fungsi Trigonometri dengan Komposisi Polinomial


\> function f8(x) &= sin(3\*x^5+7)^2


    
                2        2                        5
            [sin (7), sin (3.857928241984252e-34 r  + 7), 
       2                        5
    sin (1.264071117369734e-29 r  + 7), 
       2                        5
    sin (5.534598323932662e-27 r  + 7), 
       2                        5
    sin (4.140865788349747e-25 r  + 7), 
       2                        5
    sin (1.176640067174869e-23 r  + 7), 
       2                        5
    sin (1.812353420702142e-22 r  + 7), 
       2                        5
    sin (1.829378577899295e-21 r  + 7), 
       2                        5
    sin (1.355251607920358e-20 r  + 7), 
       2                        5
    sin (7.927261589391743e-20 r  + 7), 
       2                        5
    sin (3.848391561406479e-19 r  + 7), 
       2                        5
    sin (1.606724886280612e-18 r  + 7), 
       2                        5
    sin (5.922706430403385e-18 r  + 7), 
       2                        5
    sin (1.966438444926739e-17 r  + 7), 
       2                        5
    sin (5.972517698531353e-17 r  + 7), 
       2                        5
    sin (1.679928959568682e-16 r  + 7), 
       2                        5
    sin (4.419622473786581e-16 r  + 7), 
       2                        5
    sin (1.096379579300723e-15 r  + 7), 
       2                        5
    sin (2.581871707303932e-15 r  + 7), 
       2                        5
    sin (5.804293182204869e-15 r  + 7), 
       2                        5
    sin (1.251617959779806e-14 r  + 7), 
       2                        5
    sin (2.599357872032985e-14 r  + 7), 
       2                        5
    sin (5.217349730801036e-14 r  + 7), 
       2                        5          2                      5
    sin (1.015169677716456e-13 r  + 7), sin (1.9199033201535e-13 r  + 7), 
       2                       5
    sin (3.53735606461862e-13 r  + 7), 
       2                        5
    sin (6.362459865941665e-13 r  + 7), 
       2                        5
    sin (1.119195003037803e-12 r  + 7), 
       2                        5
    sin (1.928512721307568e-12 r  + 7), 
       2                        5
    sin (3.259890537530715e-12 r  + 7), 
       2                        5
    sin (5.412665053214709e-12 r  + 7), 
       2                        5
    sin (8.838026394825634e-12 r  + 7), 
       2                        5
    sin (1.420677121368262e-11 r  + 7), 
       2                        5
    sin (2.250343962315998e-11 r  + 7), 
       2                        5
    sin (3.515571419086806e-11 r  + 7), 
       2                       5          2                       5
    sin (5.42105065269614e-11 r  + 7), sin (8.25713163932381e-11 r  + 7), 
       2                        5
    sin (1.243153394347951e-10 r  + 7), 
       2                        5          2                      5
    sin (1.851135607682476e-10 r  + 7), sin (2.7278286125595e-10 r  + 7), 
       2                        5
    sin (3.980061623597386e-10 r  + 7), 
       2                        5
    sin (5.752650497791658e-10 r  + 7), 
       2                        5
    sin (8.240393785975726e-10 r  + 7), 
       2                       5          2                       5
    sin (1.170340336056673e-9 r  + 7), sin (1.648657617393293e-9 r  + 7), 
       2                       5          2                       5
    sin (2.304418085581079e-9 r  + 7), sin (3.197072905534091e-9 r  + 7), 
       2                       5          2                      5
    sin (4.403953076583591e-9 r  + 7), sin (6.02505998720235e-9 r  + 7), 
       2                       5          2                       5
    sin (8.188988583715194e-9 r  + 7), sin (1.106021653139266e-8 r  + 7), 
       2                       5          2                       5
    sin (1.484803395715922e-8 r  + 7), sin (1.981743566080698e-8 r  + 7), 
       2                       5          2                       5
    sin (2.630235178964736e-8 r  + 7), sin (3.472165467790206e-8 r  + 7), 
       2                       5          2                       5
    sin (4.559844971273112e-8 r  + 7), sin (5.958323763108241e-8 r  + 7), 
       2                       5          2                       5
    sin (7.748162557801914e-8 r  + 7), sin (1.002873656491318e-7 r  + 7), 
       2                     5          2                       5
    sin (1.2922161366027e-7 r  + 7), sin (1.657794287864104e-7 r  + 7), 
       2                       5          2                       5
    sin (2.117846778257662e-7 r  + 7), sin (2.694546676059425e-7 r  + 7), 
       2                       5          2                       5
    sin (3.414760069817971e-7 r  + 7), sin (4.310933976044147e-7 r  + 7), 
       2                       5          2                       5
    sin (5.422132718931149e-7 r  + 7), sin (6.795244392485226e-7 r  + 7), 
       2                       5          2                       5
    sin (8.486381694408711e-7 r  + 7), sin (1.056250437340941e-6 r  + 7), 
       2                      5          2                       5
    sin (1.31032937788846e-6 r  + 7), sin (1.620331356684433e-6 r  + 7), 
       2                       5          2                       5
    sin (1.997449452236024e-6 r  + 7), sin (2.454898573173933e-6 r  + 7), 
       2                       5          2                       5
    sin (3.008241900322126e-6 r  + 7), sin (3.675763852060344e-6 r  + 7), 
       2                       5          2                       5
    sin (4.478895324833735e-6 r  + 7), sin (5.442697561899192e-6 r  + 7), 
       2                       5          2                       5
    sin (6.596411655537407e-6 r  + 7), sin (7.974081394203433e-6 r  + 7), 
       2                       5          2                       5
    sin (9.615257929748426e-6 r  + 7), sin (1.156579556434297e-5 r  + 7), 
       2                       5          2                       5
    sin (1.387874884559973e-5 r  + 7), sin (1.661538211526619e-5 r  + 7), 
       2                       5          2                       5
    sin (1.984630368547185e-5 r  + 7), sin (2.365273792070429e-5 r  + 7), 
       2                       5          2                       5
    sin (2.812794968737494e-5 r  + 7), sin (3.337883690003698e-5 r  + 7), 
       2                       5          2                      5
    sin (3.952770824811069e-5 r  + 7), sin (4.67142646335361e-5 r  + 7), 
       2                       5          2                       5
    sin (5.509780439231647e-5 r  + 7), sin (6.485967401573982e-5 r  + 7), 
       2                       5          2                       5
    sin (7.620598783449127e-5 r  + 7), sin (8.937064198526321e-5 r  + 7), 
       2                       5          2                       5
    sin (1.046186499492426e-4 r  + 7), sin (1.222498290394089e-4 r  + 7), 
       2                       5          2                       5
    sin (1.426028694233221e-4 r  + 7), sin (1.660598196044561e-4 r  + 7), 
       2                       5          2                       5
    sin (1.930510247525017e-4 r  + 7), sin (2.240605568757864e-4 r  + 7), 
       2                       5
    sin (2.596321785713566e-4 r  + 7)]
    

\> integrate(f8,0,1)


    Illegal function result in map.
     %evalexpression:
        if maps then return map(f$,x;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

\> plot2d("sin(3\*x^5+7)^2",0,1,\>filled):


 ==========================================  
 C. Aplikasi Integral Tentu  
 ==========================================  
 Integral tentu tidak hanya digunakan untuk menghitung luas daerah di  

bawah kurva, tetapi juga dapat digunakan untuk menentukan luas daerah
yang dibatasi dua kurva, volume benda putar, serta panjang suatu
kurva.


 C.1 Menghitung Luas Daerah yang Dibatasi Dua Kurva  

\> function f(x) &= x^3-x


    
                                       3
            [0, 4.629560185733296e-21 r  - 1.66665833335744e-7 r, 
                           3
    2.370228152344803e-18 r  - 1.33330666692022e-6 r, 
                           3
    9.111269894211209e-17 r  - 4.499797504338432e-6 r, 
                           3
    1.213338392913399e-15 r  - 1.066581336583994e-5 r, 
                           3
    9.038855153973427e-15 r  - 2.083072932167196e-5 r, 
                           3
    4.663081245331832e-14 r  - 3.599352055540239e-5 r, 
                           3
    1.866849899228425e-13 r  - 5.71526624672386e-5 r, 
                           3
    6.207821288342913e-13 r  - 8.530603082730626e-5 r, 
                           3
    1.791435437117283e-12 r  - 1.214508019889565e-4 r, 
                           3
    4.622690308385893e-12 r  - 1.665833531718508e-4 r, 
                          3
    1.08966288698051e-11 r  - 2.216991628251896e-4 r, 
                           3
    2.383632899966278e-11 r  - 2.877927110806339e-4 r, 
                          3
    4.89706040393017e-11 r  - 3.658573803051457e-4 r, 
                           3
    9.537218101552495e-11 r  - 4.568853557635201e-4 r, 
                        3
    1.773788346113e-10 r  - 5.618675264007778e-4 r, 
                           3
    3.169263516001543e-10 r  - 6.817933857540259e-4 r, 
                           3
    5.466430236579597e-10 r  - 8.176509330039827e-4 r, 
                           3
    9.138776205233783e-10 r  - 9.704265741758145e-4 r, 
                          3
    1.485856443052004e-9 r  - 0.001141105023499428 r, 
                          3
    2.356190057011044e-9 r  - 0.001330669204938795 r, 
                          3
    3.652976621314145e-9 r  - 0.001540100153900437 r, 
                        3
    5.5487763042683e-9 r  - 0.001770376919130678 r, 
                          3
    8.272760081480085e-9 r  - 0.002022476464811601 r, 
                         3
    1.21253661802812e-8 r  - 0.002297373572865413 r, 
                          3
    1.749582852664251e-8 r  - 0.002596040745477063 r, 
                         3
    2.48829737081821e-8 r  - 0.002919448107844891 r, 
                          3
    3.491971613560118e-8 r  - 0.003268563311168871 r, 
                         3
    4.84017152072877e-8 r  - 0.003644351435886262 r, 
                          3
    6.632069329854989e-8 r  - 0.004047774895164447 r, 
                          3
    8.990294924675056e-8 r  - 0.004479793338660443 r, 
                          3
    1.206536386235075e-7 r  - 0.0049413635565565 r, 
                          3
    1.604074294104731e-7 r  - 0.005433439383882244 r, 
                          3
    2.113861796593763e-7 r  - 0.005956971605131645 r, 
                          3
    2.762643222525535e-7 r  - 0.006512907859185624 r, 
                          3
    3.582426809170893e-7 r  - 0.007102192544548636 r, 
                          3
    4.611314811139003e-7 r  - 0.007725766724910044 r, 
                          3
    5.894433592494652e-7 r  - 0.00838456803503801 r, 
                         3
    7.48497213770587e-7 r  - 0.009079530587017326 r, 
                          3
    9.445337820250508e-7 r  - 0.009811584876838586 r, 
                          3
    1.184843867230113e-6 r  - 0.0105816576913495 r, 
                         3
    1.47791018040781e-6 r  - 0.01139067201557714 r, 
                          3
    1.833563802644786e-6 r  - 0.01223954694042984 r, 
                          3
    2.263156313437196e-6 r  - 0.01312919757078923 r, 
                          3
    2.779748671107057e-6 r  - 0.01406053493400045 r, 
                          3
    3.398317971248571e-6 r  - 0.01503446588876983 r, 
                          3
    4.135983248800223e-6 r  - 0.01605189303448024 r, 
                          3
    5.012251528558996e-6 r  - 0.01711371462093175 r, 
                          3
    6.049285367679105e-6 r  - 0.01822082445851714 r, 
                         3
    7.27219317184779e-6 r  - 0.01937411182884202 r, 
                          3
    8.709343604319338e-6 r  - 0.02057446139579705 r, 
                          3
    1.039270544374422e-5 r  - 0.02182275311709253 r, 
                          3
    1.235821428266067e-5 r  - 0.02311986215626333 r, 
                          3
    1.464616749355027e-5 r  - 0.02446665879515308 r, 
                          3
    1.730164892341175e-5 r  - 0.02586400834688696 r, 
                         3
    2.03749848107974e-5 r  - 0.02731277106934082 r, 
                          3
    2.392223245111114e-5 r  - 0.02881380207911666 r, 
                          3
    2.800570316659405e-5 r  - 0.03036795126603076 r, 
                          3
    3.269452116677009e-5 r  - 0.03197606320812652 r, 
                          3
    3.806521991306911e-5 r  - 0.0336389770872163 r, 
                          3
    4.420237762787336e-5 r  - 0.03535752660496472 r, 
                          3
    5.119929361320005e-5 r  - 0.03713253989951881 r, 
                          3
    5.915870706762558e-5 r  - 0.03896483946269502 r, 
                          3
    6.819356011175979e-5 r  - 0.0408552420577305 r, 
                          3
    7.842780675254545e-5 r  - 0.04280455863760801 r, 
                          3
    8.999726953478927e-5 r  - 0.04481359426396048 r, 
                          3
    1.030505456446138e-4 r  - 0.04688314802656623 r, 
                          3
    1.177499642437953e-4 r  - 0.04901401296344043 r, 
                          3
    1.342725968262571e-4 r  - 0.05120697598153157 r, 
                          3
    1.528113223981925e-4 r  - 0.05346281777803219 r, 
                          3
    1.735759492913189e-4 r  - 0.05578231276230905 r, 
                          3
    1.967943954246555e-4 r  - 0.05816622897846346 r, 
                          3
    2.227139288337551e-4 r  - 0.06061532802852698 r, 
                          3
    2.516024702876249e-4 r  - 0.0631303649963022 r, 
                          3
    2.837499598124257e-4 r  - 0.06571208837185505 r, 
                          3
    3.194697889375073e-4 r  - 0.06836123997666599 r, 
                          3
    3.591003004733362e-4 r  - 0.07107855488944881 r, 
                          3
    4.030063576223061e-4 r  - 0.07386476137264342 r, 
                         3
    4.51580984212316e-4 r  - 0.07672058079958999 r, 
                          3
    5.052470778292902e-4 r  - 0.07964672758239233 r, 
                          3
    5.644591976084321e-4 r  - 0.08264390910047736 r, 
                          3
    6.297054284249308e-4 r  - 0.0857128256298576 r, 
                          3
    7.015093232030855e-4 r  - 0.08885417027310427 r, 
                          3
    7.804319250382422e-4 r  - 0.09206862889003742 r, 
                          3
    8.670738707986594e-4 r  - 0.09535688002914089 r, 
                         3
    9.62077577844235e-4 r  - 0.0987195948597075 r, 
                          3
    0.001066129515466162 r  - 0.1021574371047232 r, 
                          3
    0.001179962562615664 r  - 0.1056710629744951 r, 
                          3
    0.001304358453451401 r  - 0.1092611211010309 r, 
                          3
    0.001440150312193511 r  - 0.1129282524731764 r, 
                          3
    0.001588225278727842 r  - 0.1166730903725168 r, 
                          3
    0.001749527226356628 r  - 0.1204962603100498 r, 
                          3
    0.001925059573041546 r  - 0.1243983799636342 r, 
                         3
    0.00211588818743203 r  - 0.1283800591162231 r, 
                          3
    0.002323144390915709 r  - 0.1324418995948859 r, 
                          3
    0.002548028056868771 r  - 0.1365844952106265 r, 
                          3
    0.002791810808222425 r  - 0.140808431699002 r, 
                          3
    0.003055839314396869 r  - 0.1451142866615502 r, 
                          3
    0.003341538688586619 r  - 0.1495026295080298 r, 
                          3
    0.003650415986310767 r  - 0.1539740213994798 r]
    

\> function g(x) &= -x^2


    
                                       2                           2
            [0, - 2.7777500001498e-14 r , - 1.777706668053906e-12 r , 
                             2                           2
    - 2.024817758005038e-11 r , - 1.137595747549299e-10 r , 
                             2                          2
    - 4.339192840727639e-10 r , - 1.295533521972174e-9 r , 
                            2                          2
    - 3.266426827094104e-9 r , - 7.277118895509326e-9 r , 
                            2                          2
    - 1.475029730376073e-8 r , - 2.775001355397757e-8 r , 
                            2                         2
    - 4.915051879738995e-8 r , - 8.28246445511412e-8 r , 
                           2                          2
    - 1.33851622723744e-7 r , - 2.087442283111582e-7 r , 
                            2                         2
    - 3.156951172237287e-7 r , - 4.64842220857938e-7 r , 
                            2                          2
    - 6.685530482422835e-7 r , - 9.417277358666075e-7 r , 
                           2                          2
    - 1.30212067465563e-6 r , - 1.770680532972444e-6 r , 
                            2                          2
    - 2.371908484044149e-6 r , - 3.134234435790633e-6 r , 
                            2                          2
    - 4.090411050716832e-6 r , - 5.277925333300395e-6 r , 
                            2                          2
    - 6.739427552177103e-6 r , - 8.523177254399114e-6 r , 
                            2                          2
    - 1.068350611911921e-5 r , - 1.328129738824626e-5 r , 
                            2                          2
    - 1.638448160192355e-5 r , - 2.006854835710647e-5 r , 
                           2                          2
    - 2.44170737980647e-5 r , - 2.952226353832265e-5 r , 
                            2                          2
    - 3.548551070434468e-5 r , - 4.241796878224187e-5 r , 
                            2                          2
    - 5.044113893984222e-5 r , - 5.968747148772726e-5 r , 
                            2                          2
    - 7.030098113418114e-5 r , - 8.243787568058321e-5 r , 
                            2                         2
    - 9.626719779540763e-5 r , - 1.11971479496896e-4 r , 
                            2                          2
    - 1.297474089664522e-4 r , - 1.498065093069853e-4 r , 
                            2                          2
    - 1.723758288528179e-4 r , - 1.976986426302469e-4 r , 
                            2                          2
    - 2.260351645605837e-4 r , - 2.576632699903951e-4 r , 
                            2                          2
    - 2.928792281266932e-4 r , - 3.319984439480964e-4 r , 
                            2                          2
    - 3.753562091564763e-4 r , - 4.233084617271431e-4 r , 
                            2                         2
    - 4.762325536095718e-4 r , - 5.34528026124617e-4 r , 
                            2                          2
    - 5.986173925984417e-4 r , - 6.689469277678383e-4 r , 
                            2                          2
    - 7.459874634862211e-4 r , - 8.302351902545073e-4 r , 
                            2                          2
    - 9.222124640960191e-4 r , - 0.001022468618290102 r , 
                            2                          2
    - 0.001131580779474263 r , - 0.001250154687620788 r , 
                            2                          2
    - 0.001378825519389357 r , - 0.001518258714353595 r , 
                            2                          2
    - 0.001669150803595751 r , - 0.001832230240160423 r , 
                            2                          2
    - 0.002008258230854871 r , - 0.002198029568880921 r , 
                            2                          2
    - 0.002402373466780307 r , - 0.002622154389173151 r , 
                            2                          2
    - 0.002858272884767075 r , - 0.003111666417112067 r , 
                            2                          2
    - 0.003383310193575043 r , - 0.003674217992005929 r , 
                            2                          2
    - 0.003985442984566339 r , - 0.004318078558190487 r , 
                            2                          2
    - 0.004673259131147316 r , - 0.005052160965172387 r , 
                            2                          2
    - 0.005456002972637555 r , - 0.005886047518226416 r , 
                            2                          2
    - 0.006343601214583815 r , - 0.006830015711407966 r , 
                            2                          2
    - 0.007346688477454374 r , - 0.007895063574921807 r , 
                            2                          2
    - 0.008476632425691433 r , - 0.009092934568891969 r , 
                            2                         2
    - 0.009745558409264787 r , - 0.01043614195580549 r , 
                           2                         2
    - 0.01116637355015972 r , - 0.01193799258425414 r , 
                           2                         2
    - 0.01275279020664547 r , - 0.01361261001707348 r , 
                           2                         2
    - 0.01451934874870728 r , - 0.01547495693757671 r , 
                           2                         2
    - 0.01648143957868493 r , - 0.01754085676830185 r , 
                           2                         2
    - 0.01865532433194167 r , - 0.01982701443753252 r , 
                           2                         2
    - 0.02105815619329058 r , - 0.02235103622981523 r , 
                           2
    - 0.02370799926592746 r ]
    

\> a=0


    0

\> b=(sqrt(5)-1)/2


    0.61803398875

\> plot2d("f(x)",0,1,\>square):


    Error : f(x) does not produce a real or column vector
    
    Error generated by error() command
    
     %ploteval:
        error(f$|" does not produce a real or column vector"); 
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

\> plot2d("g(x)",\>add):


    Error : g(x) does not produce a real or column vector
    
    Error generated by error() command
    
     %ploteval:
        error(f$|" does not produce a real or column vector"); 
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

\> $showev('integrate((-x^2)-(x^3-x),x,a,b))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found errexp1
    #0: showev(f='integrate([0,-4.629560185733296e-21*r^3-2.7777500001498e-14*r^2+1.66665833335744e-7*r,-2.3702281523...)
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate((-x^2)-(x^3-x),x,a,b)) ...
                                              ^

\> plot2d("x^3-x",-0.1,1.1);

\> plot2d("-x^2",\>add):

\> a=0;

\> b=(sqrt(5)-1)/2;

\> x=linspace(a,b,200);

\> xi=flipx(x);

\> plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1):

\> a=0;

\> b=(sqrt(5)-1)/2;

\> integrate("(-x^2)-(x^3-x)",a,b)


    0.0758191713542

C.2 Menghitung Volume Benda Putar


\> function f9(x) &= x^2+1


    
                                     2                             2
            [1, 2.7777500001498e-14 r  + 1, 1.777706668053906e-12 r  + 1, 
                           2                             2
    2.024817758005038e-11 r  + 1, 1.137595747549299e-10 r  + 1, 
                           2                            2
    4.339192840727639e-10 r  + 1, 1.295533521972174e-9 r  + 1, 
                          2                            2
    3.266426827094104e-9 r  + 1, 7.277118895509326e-9 r  + 1, 
                          2                            2
    1.475029730376073e-8 r  + 1, 2.775001355397757e-8 r  + 1, 
                          2                           2
    4.915051879738995e-8 r  + 1, 8.28246445511412e-8 r  + 1, 
                         2                            2
    1.33851622723744e-7 r  + 1, 2.087442283111582e-7 r  + 1, 
                          2                           2
    3.156951172237287e-7 r  + 1, 4.64842220857938e-7 r  + 1, 
                          2                            2
    6.685530482422835e-7 r  + 1, 9.417277358666075e-7 r  + 1, 
                         2                            2
    1.30212067465563e-6 r  + 1, 1.770680532972444e-6 r  + 1, 
                          2                            2
    2.371908484044149e-6 r  + 1, 3.134234435790633e-6 r  + 1, 
                          2                            2
    4.090411050716832e-6 r  + 1, 5.277925333300395e-6 r  + 1, 
                          2                            2
    6.739427552177103e-6 r  + 1, 8.523177254399114e-6 r  + 1, 
                          2                            2
    1.068350611911921e-5 r  + 1, 1.328129738824626e-5 r  + 1, 
                          2                            2
    1.638448160192355e-5 r  + 1, 2.006854835710647e-5 r  + 1, 
                         2                            2
    2.44170737980647e-5 r  + 1, 2.952226353832265e-5 r  + 1, 
                          2                            2
    3.548551070434468e-5 r  + 1, 4.241796878224187e-5 r  + 1, 
                          2                            2
    5.044113893984222e-5 r  + 1, 5.968747148772726e-5 r  + 1, 
                          2                            2
    7.030098113418114e-5 r  + 1, 8.243787568058321e-5 r  + 1, 
                          2                           2
    9.626719779540763e-5 r  + 1, 1.11971479496896e-4 r  + 1, 
                          2                            2
    1.297474089664522e-4 r  + 1, 1.498065093069853e-4 r  + 1, 
                          2                            2
    1.723758288528179e-4 r  + 1, 1.976986426302469e-4 r  + 1, 
                          2                            2
    2.260351645605837e-4 r  + 1, 2.576632699903951e-4 r  + 1, 
                          2                            2
    2.928792281266932e-4 r  + 1, 3.319984439480964e-4 r  + 1, 
                          2                            2
    3.753562091564763e-4 r  + 1, 4.233084617271431e-4 r  + 1, 
                          2                           2
    4.762325536095718e-4 r  + 1, 5.34528026124617e-4 r  + 1, 
                          2                            2
    5.986173925984417e-4 r  + 1, 6.689469277678383e-4 r  + 1, 
                          2                            2
    7.459874634862211e-4 r  + 1, 8.302351902545073e-4 r  + 1, 
                          2                            2
    9.222124640960191e-4 r  + 1, 0.001022468618290102 r  + 1, 
                          2                            2
    0.001131580779474263 r  + 1, 0.001250154687620788 r  + 1, 
                          2                            2
    0.001378825519389357 r  + 1, 0.001518258714353595 r  + 1, 
                          2                            2
    0.001669150803595751 r  + 1, 0.001832230240160423 r  + 1, 
                          2                            2
    0.002008258230854871 r  + 1, 0.002198029568880921 r  + 1, 
                          2                            2
    0.002402373466780307 r  + 1, 0.002622154389173151 r  + 1, 
                          2                            2
    0.002858272884767075 r  + 1, 0.003111666417112067 r  + 1, 
                          2                            2
    0.003383310193575043 r  + 1, 0.003674217992005929 r  + 1, 
                          2                            2
    0.003985442984566339 r  + 1, 0.004318078558190487 r  + 1, 
                          2                            2
    0.004673259131147316 r  + 1, 0.005052160965172387 r  + 1, 
                          2                            2
    0.005456002972637555 r  + 1, 0.005886047518226416 r  + 1, 
                          2                            2
    0.006343601214583815 r  + 1, 0.006830015711407966 r  + 1, 
                          2                            2
    0.007346688477454374 r  + 1, 0.007895063574921807 r  + 1, 
                          2                            2
    0.008476632425691433 r  + 1, 0.009092934568891969 r  + 1, 
                          2                           2
    0.009745558409264787 r  + 1, 0.01043614195580549 r  + 1, 
                         2                           2
    0.01116637355015972 r  + 1, 0.01193799258425414 r  + 1, 
                         2                           2
    0.01275279020664547 r  + 1, 0.01361261001707348 r  + 1, 
                         2                           2
    0.01451934874870728 r  + 1, 0.01547495693757671 r  + 1, 
                         2                           2
    0.01648143957868493 r  + 1, 0.01754085676830185 r  + 1, 
                         2                           2
    0.01865532433194167 r  + 1, 0.01982701443753252 r  + 1, 
                         2                           2
    0.02105815619329058 r  + 1, 0.02235103622981523 r  + 1, 
                         2
    0.02370799926592746 r  + 1]
    

\> plot2d("x^2+1",0,1):

\> integrate("pi\*(x^2+1)^2",0,1)


    5.8643062867

\> plot3d("x","(x^2+1)\*cos(y)","(x^2+1)\*sin(y)",0,1,0,2\*pi):


C.3 Menghitung Panjang Kurva


\> function f10(x) &= x^2


    
                                     2                         2
            [0, 2.7777500001498e-14 r , 1.777706668053906e-12 r , 
                           2                         2
    2.024817758005038e-11 r , 1.137595747549299e-10 r , 
                           2                        2
    4.339192840727639e-10 r , 1.295533521972174e-9 r , 
                          2                        2
    3.266426827094104e-9 r , 7.277118895509326e-9 r , 
                          2                        2
    1.475029730376073e-8 r , 2.775001355397757e-8 r , 
                          2                       2
    4.915051879738995e-8 r , 8.28246445511412e-8 r , 
                         2                        2
    1.33851622723744e-7 r , 2.087442283111582e-7 r , 
                          2                       2
    3.156951172237287e-7 r , 4.64842220857938e-7 r , 
                          2                        2
    6.685530482422835e-7 r , 9.417277358666075e-7 r , 
                         2                        2
    1.30212067465563e-6 r , 1.770680532972444e-6 r , 
                          2                        2
    2.371908484044149e-6 r , 3.134234435790633e-6 r , 
                          2                        2
    4.090411050716832e-6 r , 5.277925333300395e-6 r , 
                          2                        2
    6.739427552177103e-6 r , 8.523177254399114e-6 r , 
                          2                        2
    1.068350611911921e-5 r , 1.328129738824626e-5 r , 
                          2                        2
    1.638448160192355e-5 r , 2.006854835710647e-5 r , 
                         2                        2
    2.44170737980647e-5 r , 2.952226353832265e-5 r , 
                          2                        2
    3.548551070434468e-5 r , 4.241796878224187e-5 r , 
                          2                        2
    5.044113893984222e-5 r , 5.968747148772726e-5 r , 
                          2                        2
    7.030098113418114e-5 r , 8.243787568058321e-5 r , 
                          2                       2
    9.626719779540763e-5 r , 1.11971479496896e-4 r , 
                          2                        2
    1.297474089664522e-4 r , 1.498065093069853e-4 r , 
                          2                        2
    1.723758288528179e-4 r , 1.976986426302469e-4 r , 
                          2                        2
    2.260351645605837e-4 r , 2.576632699903951e-4 r , 
                          2                        2
    2.928792281266932e-4 r , 3.319984439480964e-4 r , 
                          2                        2
    3.753562091564763e-4 r , 4.233084617271431e-4 r , 
                          2                       2
    4.762325536095718e-4 r , 5.34528026124617e-4 r , 
                          2                        2
    5.986173925984417e-4 r , 6.689469277678383e-4 r , 
                          2                        2
    7.459874634862211e-4 r , 8.302351902545073e-4 r , 
                          2                        2
    9.222124640960191e-4 r , 0.001022468618290102 r , 
                          2                        2
    0.001131580779474263 r , 0.001250154687620788 r , 
                          2                        2
    0.001378825519389357 r , 0.001518258714353595 r , 
                          2                        2
    0.001669150803595751 r , 0.001832230240160423 r , 
                          2                        2
    0.002008258230854871 r , 0.002198029568880921 r , 
                          2                        2
    0.002402373466780307 r , 0.002622154389173151 r , 
                          2                        2
    0.002858272884767075 r , 0.003111666417112067 r , 
                          2                        2
    0.003383310193575043 r , 0.003674217992005929 r , 
                          2                        2
    0.003985442984566339 r , 0.004318078558190487 r , 
                          2                        2
    0.004673259131147316 r , 0.005052160965172387 r , 
                          2                        2
    0.005456002972637555 r , 0.005886047518226416 r , 
                          2                        2
    0.006343601214583815 r , 0.006830015711407966 r , 
                          2                        2
    0.007346688477454374 r , 0.007895063574921807 r , 
                          2                        2
    0.008476632425691433 r , 0.009092934568891969 r , 
                          2                       2
    0.009745558409264787 r , 0.01043614195580549 r , 
                         2                       2
    0.01116637355015972 r , 0.01193799258425414 r , 
                         2                       2
    0.01275279020664547 r , 0.01361261001707348 r , 
                         2                       2
    0.01451934874870728 r , 0.01547495693757671 r , 
                         2                       2
    0.01648143957868493 r , 0.01754085676830185 r , 
                         2                       2
    0.01865532433194167 r , 0.01982701443753252 r , 
                         2                       2
    0.02105815619329058 r , 0.02235103622981523 r , 
                         2
    0.02370799926592746 r ]
    

\> function ds(x) &= sqrt(1+diff(f10(x),x)^2)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     function ds(x) &amp;= sqrt(1+diff(f10(x),x)^2) ...
                                               ^

\> integrate(ds,-1,1)


    Variable or function ds not found.
    Error in:
     integrate(ds,-1,1) ...
                 ^

\> $showev('integrate(sqrt(1+4\*x^2),x,-1,1))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found errexp1
    #0: showev(f='integrate([1,sqrt(1.11110000005992e-13*r^2+1),sqrt(7.110826672215623e-12*r^2+1),sqrt(8.099271032020...)
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate(sqrt(1+4*x^2),x,-1,1)) ...
                                              ^

\> plot2d("x^2",-1,1):


 ==========================================  
 D. Kurvatur (Kelengkungan) Kurva  
 ==========================================  
 D.1 Pengertian Kurvatur  
 Kurvatur merupakan ukuran tingkat kelengkungan suatu kurva pada titik  

tertentu. Semakin besar nilai kurvatur, semakin besar tingkat
kelengkungan kurva pada titik tersebut.


 Secara geometris, kurvatur berhubungan dengan lingkaran oskulasi,
yaitu lingkaran yang paling baik mendekati kurva di sekitar suatu
titik.


 D.2 Kurva yang Dipilih: Elips


 D.3 Representasi Kartesius


\> function y(x) &= sqrt(1-x^2/4)


    
                                                2
            [1, sqrt(1 - 6.944375000374501e-15 r ), 
                                    2
    sqrt(1 - 4.444266670134765e-13 r ), 
                                    2
    sqrt(1 - 5.062044395012595e-12 r ), 
                                    2
    sqrt(1 - 2.843989368873246e-11 r ), 
                                   2
    sqrt(1 - 1.08479821018191e-10 r ), 
                                    2
    sqrt(1 - 3.238833804930436e-10 r ), 
                                    2
    sqrt(1 - 8.166067067735261e-10 r ), 
                                   2                                  2
    sqrt(1 - 1.819279723877331e-9 r ), sqrt(1 - 3.687574325940182e-9 r ), 
                                   2                                  2
    sqrt(1 - 6.937503388494393e-9 r ), sqrt(1 - 1.228762969934749e-8 r ), 
                                  2                                2
    sqrt(1 - 2.07061611377853e-8 r ), sqrt(1 - 3.3462905680936e-8 r ), 
                                   2                                  2
    sqrt(1 - 5.218605707778955e-8 r ), sqrt(1 - 7.892377930593217e-8 r ), 
                                   2                                  2
    sqrt(1 - 1.162105552144845e-7 r ), sqrt(1 - 1.671382620605709e-7 r ), 
                                   2                                  2
    sqrt(1 - 2.354319339666519e-7 r ), sqrt(1 - 3.255301686639075e-7 r ), 
                                  2                                  2
    sqrt(1 - 4.42670133243111e-7 r ), sqrt(1 - 5.929771210110372e-7 r ), 
                                   2                                  2
    sqrt(1 - 7.835586089476583e-7 r ), sqrt(1 - 1.022602762679208e-6 r ), 
                                   2                                  2
    sqrt(1 - 1.319481333325098e-6 r ), sqrt(1 - 1.684856888044276e-6 r ), 
                                   2                                  2
    sqrt(1 - 2.130794313599778e-6 r ), sqrt(1 - 2.670876529779803e-6 r ), 
                                   2                                  2
    sqrt(1 - 3.320324347061565e-6 r ), sqrt(1 - 4.096120400480887e-6 r ), 
                                   2                                  2
    sqrt(1 - 5.017137089276619e-6 r ), sqrt(1 - 6.104268449516175e-6 r ), 
                                   2                                  2
    sqrt(1 - 7.380565884580662e-6 r ), sqrt(1 - 8.871377676086171e-6 r ), 
                                   2                                  2
    sqrt(1 - 1.060449219556047e-5 r ), sqrt(1 - 1.261028473496056e-5 r ), 
                                   2                                  2
    sqrt(1 - 1.492186787193182e-5 r ), sqrt(1 - 1.757524528354529e-5 r ), 
                                  2                                  2
    sqrt(1 - 2.06094689201458e-5 r ), sqrt(1 - 2.406679944885191e-5 r ), 
                                   2                                  2
    sqrt(1 - 2.799286987422401e-5 r ), sqrt(1 - 3.243685224161306e-5 r ), 
                                   2                                  2
    sqrt(1 - 3.745162732674633e-5 r ), sqrt(1 - 4.309395721320446e-5 r ), 
                                   2                                  2
    sqrt(1 - 4.942466065756173e-5 r ), sqrt(1 - 5.650879114014592e-5 r ), 
                                   2                                 2
    sqrt(1 - 6.441581749759877e-5 r ), sqrt(1 - 7.32198070316733e-5 r ), 
                                   2                                  2
    sqrt(1 - 8.299961098702409e-5 r ), sqrt(1 - 9.383905228911907e-5 r ), 
                                   2                                  2
    sqrt(1 - 1.058271154317858e-4 r ), sqrt(1 - 1.190581384023929e-4 r ), 
                                   2                                  2
    sqrt(1 - 1.336320065311543e-4 r ), sqrt(1 - 1.496543481496105e-4 r ), 
                                   2                                  2
    sqrt(1 - 1.672367319419596e-4 r ), sqrt(1 - 1.864968658715553e-4 r ), 
                                   2                                  2
    sqrt(1 - 2.075587975636268e-4 r ), sqrt(1 - 2.305531160240048e-4 r ), 
                                   2                                  2
    sqrt(1 - 2.556171545725255e-4 r ), sqrt(1 - 2.828951948685658e-4 r ), 
                                  2                                  2
    sqrt(1 - 3.12538671905197e-4 r ), sqrt(1 - 3.447063798473392e-4 r ), 
                                   2                                  2
    sqrt(1 - 3.795646785883988e-4 r ), sqrt(1 - 4.172877008989378e-4 r ), 
                                   2                                  2
    sqrt(1 - 4.580575600401057e-4 r ), sqrt(1 - 5.020645577137179e-4 r ), 
                                   2                                  2
    sqrt(1 - 5.495073922202305e-4 r ), sqrt(1 - 6.005933666950767e-4 r ), 
                                   2                                  2
    sqrt(1 - 6.555385972932876e-4 r ), sqrt(1 - 7.145682211917687e-4 r ), 
                                   2                                  2
    sqrt(1 - 7.779166042780167e-4 r ), sqrt(1 - 8.458275483937606e-4 r ), 
                                   2                                  2
    sqrt(1 - 9.185544980014821e-4 r ), sqrt(1 - 9.963607461415844e-4 r ), 
                                   2                                  2
    sqrt(1 - 0.001079519639547622 r ), sqrt(1 - 0.001168314782786829 r ), 
                                   2                                  2
    sqrt(1 - 0.001263040241293097 r ), sqrt(1 - 0.001364000743159389 r ), 
                                   2                                  2
    sqrt(1 - 0.001471511879556604 r ), sqrt(1 - 0.001585900303645954 r ), 
                                   2                                  2
    sqrt(1 - 0.001707503927851991 r ), sqrt(1 - 0.001836672119363594 r ), 
                                   2                                  2
    sqrt(1 - 0.001973765893730452 r ), sqrt(1 - 0.002119158106422858 r ), 
                                   2                                  2
    sqrt(1 - 0.002273233642222992 r ), sqrt(1 - 0.002436389602316197 r ), 
                                   2                                  2
    sqrt(1 - 0.002609035488951372 r ), sqrt(1 - 0.002791593387539929 r ), 
                                   2                                  2
    sqrt(1 - 0.002984498146063536 r ), sqrt(1 - 0.003188197551661367 r ), 
                                  2                                 2
    sqrt(1 - 0.00340315250426837 r ), sqrt(1 - 0.00362983718717682 r ), 
                                   2                                  2
    sqrt(1 - 0.003868739234394178 r ), sqrt(1 - 0.004120359894671233 r ), 
                                   2                                  2
    sqrt(1 - 0.004385214192075462 r ), sqrt(1 - 0.004663831082985417 r ), 
                                  2                                  2
    sqrt(1 - 0.00495675360938313 r ), sqrt(1 - 0.005264539048322645 r ), 
                                   2                                  2
    sqrt(1 - 0.005587759057453809 r ), sqrt(1 - 0.005926999816481866 r )]
    

\> function ky(x) &= abs(diff(y(x),x,2))/(1+diff(y(x),x)^2)^(3/2)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... ) &amp;= abs(diff(y(x),x,2))/(1+diff(y(x),x)^2)^(3/2) ...
                                                         ^

 D.4 Representasi Koordinat Polar  

\> function r(theta) &= 2/sqrt(cos(theta)^2+4\*sin(theta)^2)


    
                                      2
                      ---------------------------------
                                2             2
                      sqrt(4 sin (theta) + cos (theta))
    

\> function kp(theta) &= abs(


    Closing bracket missing.
    Found: abs(
    Brackets: 1 (, 0 [
    Function body missing!
    Error in:
     function kp(theta) &amp;= abs( ...
                               ^

\> (r(theta)^2


    Variable or function theta not found.
    Error in:
     (r(theta)^2 ...
             ^

\> +2\*diff(r(theta),theta)^2


    Variable or function theta not found.
    Error in:
     +2*diff(r(theta),theta)^2 ...
                    ^

\> -r(theta)\*diff(r(theta),theta,2))


    Variable or function theta not found.
    Error in:
     -r(theta)*diff(r(theta),theta,2)) ...
             ^

\> /


    Syntax error in expression, or unfinished expression!
    Error in:
     / ...
     ^

\> (r(theta)^2+diff(r(theta),theta)^2)^(3/2)


    Variable or function theta not found.
    Error in:
     (r(theta)^2+diff(r(theta),theta)^2)^(3/2) ...
             ^

\> )


    Syntax error in expression, or unfinished expression!
    Error in:
     ) ...
     ^

D.5 Representasi Parametrik


\> function fx(t) &= 2\*cos(t)


    
            [2, 1.999900000833331, 1.999600013333156, 1.999100067497975, 
    1.998400213321956, 1.997500520789933, 1.996401079870408, 
    1.995102000506559, 1.993603412605239, 1.991905466023989, 
    1.990008330556052, 1.987912195913394, 1.985617271707733, 
    1.983123787429576, 1.980431992425274, 1.977542155872084, 
    1.974454566751254, 1.971169533819122, 1.967687385576243, 
    1.964008470234541, 1.960133155682483, 1.956061829448297, 
    1.951794898661211, 1.94733279001075, 1.942675949704059, 
    1.937824843421289, 1.932779956269026, 1.927541792731781, 
    1.922110876621542, 1.916487751025394, 1.910672978251212, 
    1.904667139771427, 1.898470836164882, 1.892084687056774, 
    1.885509331056692, 1.878745425694758, 1.87179364735587, 
    1.864654691212069, 1.85732927115302, 1.849818119714626, 
    1.84212198800577, 1.83424164563321, 1.826177880624616, 
    1.81793149934977, 1.809503326439927, 1.800894204705354, 
    1.79210499505105, 1.783136576390658, 1.773989845558568, 
    1.764665717220243, 1.755165123780745, 1.745489015291502, 
    1.7356383593553, 1.725614141029522, 1.715417362727648, 
    1.705049044119011, 1.694510222026832, 1.683801950324537, 
    1.672925299830374, 1.661881358200327, 1.650671229819356, 
    1.639296035690959, 1.627756913325068, 1.616055016624303, 
    1.604191515768585, 1.592167597098111, 1.57998446299473, 
    1.567643331761698, 1.555145437501855, 1.542492029994213, 
    1.529684374568976, 1.516723751981016, 1.503611458281789, 
    1.49034880468974, 1.476937117459175, 1.463377737747641, 
    1.44967202148181, 1.435821339221886, 1.421827076024554, 
    1.407690631304471, 1.39341341869433, 1.378996865903493, 
    1.364442414575226, 1.349751520142533, 1.334925651682616, 
    1.319966291769963, 1.304874936328103, 1.289653094480002, 
    1.27430228839716, 1.258824053147393, 1.243219936541328, 
    1.227491498977622, 1.211640313286925, 1.195667964574596, 
    1.179576050062195, 1.163366178927766, 1.147039972144912, 
    1.130599062320708, 1.114045093532434, 1.097379721163174]
    

\> function fx(t) &= sin(t)


    
            [0, 0.009999833334166664, 0.01999866669333308, 
    0.02999550020249566, 0.03998933418663416, 0.04997916927067833, 
    0.0599640064794446, 0.06994284733753277, 0.0799146939691727, 
    0.08987854919801104, 0.09983341664682814, 0.1097783008371748, 
    0.1197122072889193, 0.1296341426196948, 0.1395431146442365, 
    0.1494381324735992, 0.159318206614246, 0.169182349066996, 
    0.1790295734258242, 0.1888588949765006, 0.1986693307950612, 
    0.2084598998460996, 0.2182296230808694, 0.2279775235351885, 
    0.2377026264271347, 0.247403959254523, 0.2570805518921552, 
    0.2667314366888312, 0.2763556485641138, 0.2859522251048356, 
    0.2955202066613397, 0.3050586364434436, 0.3145665606161179, 
    0.3240430283948685, 0.3334870921408145, 0.3428978074554515, 
    0.3522742332750901, 0.3616154319649622, 0.3709204694129828, 
    0.3801884151231616, 0.3894183423086507, 0.3986093279844231, 
    0.4077604530595704, 0.416870802429211, 0.4259394650659998, 
    0.4349655341112304, 0.44394810696552, 0.4528862853790685, 
    0.4617791755414831, 0.4706258881711582, 0.4794255386042032, 
    0.4881772468829077, 0.4968801378437369, 0.5055333412048472, 
    0.5141359916531133, 0.5226872289306594, 0.5311861979208836, 
    0.5396320487339695, 0.5480239367918738, 0.556361022912784, 
    0.5646424733950356, 0.5728674601004815, 0.5810351605373053, 
    0.5891447579422698, 0.5971954413623923, 0.6051864057360399, 
    0.6131168519734341, 0.6209859870365599, 0.6287930240184688, 
    0.6365371822219682, 0.6442176872376913, 0.651833771021537, 
    0.6593846719714734, 0.6668696350036982, 0.6742879116281454, 
    0.6816387600233345, 0.6889214451105516, 0.696135238627357, 
    0.7032794192004105, 0.7103532724176082, 0.7173560908995231, 
    0.7242871743701429, 0.7311458297268962, 0.7379313711099631, 
    0.7446431199708596, 0.751280405140293, 0.7578425628952773, 
    0.7643289370255054, 0.7707388788989696, 0.7770717475268242, 
    0.7833269096274837, 0.7895037396899508, 0.7956016200363664, 
    0.8016199408837775, 0.8075581004051147, 0.8134155047893741, 
    0.8191915683009986, 0.8248857133384504, 0.8304973704919708, 
    0.8360259786005209]
    

\> function kparam(t) &= abs(


    Closing bracket missing.
    Found: abs(
    Brackets: 1 (, 0 [
    Function body missing!
    Error in:
     function kparam(t) &amp;= abs( ...
                               ^

\> (diff(fx(t),t)\*diff(fy(t),t,2)


    Function diff needs a function name, an expression,
       or a collection (with a function name) for f$
    Error in:
     (diff(fx(t),t)*diff(fy(t),t,2) ...
                   ^

\> -diff(fx(t),t,2)\*diff(fy(t),t))


    Function diff needs a function name, an expression,
       or a collection (with a function name) for f$
    Error in:
     -diff(fx(t),t,2)*diff(fy(t),t)) ...
                     ^

\> /


    Syntax error in expression, or unfinished expression!
    Error in:
     / ...
     ^

\> (diff(fx(t),t)^2+diff(fy(t),t)^2)^(3/2)


    Function diff needs a function name, an expression,
       or a collection (with a function name) for f$
    Error in:
     (diff(fx(t),t)^2+diff(fy(t),t)^2)^(3/2) ...
                   ^

\> )


    Syntax error in expression, or unfinished expression!
    Error in:
     ) ...
     ^

D.6 Representasi Persamaan Implisit


\> function F(x,y) &= x^2/4+y^2-1


    
                                        2
            [- 1, 2.499965278022274e-9 r  - 1, 
                          2                            2
    3.999777784000774e-8 r  - 1, 2.024746890946004e-7 r  - 1, 
                          2                           2
    6.398577937055875e-7 r  - 1, 1.56195756021085e-6 r  - 1, 
                          2                           2
    3.238380408175435e-6 r  - 1, 5.99841636614343e-6 r  - 1, 
                         2                            2
    1.02309018544281e-5 r  - 1, 1.638405764652689e-5 r  - 1, 
                          2                            2
    2.496530207267132e-5 r  - 1, 3.654103953874376e-5 r  - 1, 
                          2                            2
    5.173642444343578e-5 r  - 1, 7.123510058621372e-5 r  - 1, 
                          2                            2
    9.577891616820686e-5 r  - 1, 1.261676144977433e-4 r  - 1, 
                          2                           2
    1.632585005217507e-4 r  - 1, 2.07966083313755e-4 r  - 1, 
                          2                            2
    2.612616946585655e-4 r  - 1, 3.241730838831511e-4 r  - 1, 
                          2                            2
    3.977839890925224e-4 r  - 1, 4.832336849786564e-4 r  - 1, 
                          2                            2
    5.817165073796762e-4 r  - 1, 6.944813547756298e-4 r  - 1, 
                          2                            2
    8.228311669162155e-4 r  - 1, 9.681223807848374e-4 r  - 1, 
                        2                            2
    0.0011317643641121 r  - 1, 0.001315218826660824 r  - 1, 
                          2                            2
    0.001519999209513233 r  - 1, 0.001747670052599611 r  - 1, 
                          2                            2
    0.001999846340716389 r  - 1, 0.002278192828289686 r  - 1, 
                          2                            2
    0.002584423343149156 r  - 1, 0.002920300069584698 r  - 1, 
                          2                            2
    0.003287632810967076 r  - 1, 0.003688278232221337 r  - 1, 
                          2                            2
    0.004124139082449711 r  - 1, 0.004597163398008661 r  - 1, 
                         2                            2
    0.00510934368635225 r  - 1, 0.005662716090961458 r  - 1, 
                          2                            2
    0.006259359537686783 r  - 1, 0.006901394862838195 r  - 1, 
                          2                           2
    0.007590983923364283 r  - 1, 0.00833032868946889 r  - 1, 
                          2                           2
    0.009121670320020842 r  - 1, 0.00996728822111856 r  - 1, 
                         2                           2
    0.01086949908817855 r  - 1, 0.01183065593192293 r  - 1, 
                       2                           2
    0.012853147088647 r  - 1, 0.01393939521515481 r  - 1, 
                         2                           2
    0.01509185626875623 r  - 1, 0.01631301847272467 r  - 1, 
                         2                          2
    0.01760540126762059 r  - 1, 0.0189715542488914 r  - 1, 
                         2                           2
    0.02041405609116371 r  - 1, 0.02193551345964882 r  - 1, 
                        2                           2
    0.0235385599090875 r  - 1, 0.02522585477066562 r  - 1, 
                         2                           2
    0.02700008202733527 r  - 1, 0.02886394917798252 r  - 1, 
                         2                           2
    0.03082018609088546 r  - 1, 0.03287154384691187 r  - 1, 
                         2                           2
    0.03502079357290871 r  - 1, 0.03727072526573994 r  - 1, 
                        2                           2
    0.0396241466074327 r  - 1, 0.04208388177189584 r  - 1, 
                         2                           2
    0.04465277022367663 r  - 1, 0.04733366550922636 r  - 1, 
                        2                           2
    0.0501294340411472 r  - 1, 0.05304295387589588 r  - 1, 
                         2                           2
    0.05607711348542176 r  - 1, 0.05923481052322047 r  - 1, 
                        2                           2
    0.0625189505852844 r  - 1, 0.06593244596643573 r  - 1, 
                         2                           2
    0.06947821441252679 r  - 1, 0.07315917786899669 r  - 1, 
                         2                          2
    0.07697826122627252 r  - 1, 0.0809383910625059 r  - 1, 
                         2                           2
    0.08504249438413577 r  - 1, 0.08929349736476984 r  - 1, 
                       2                           2
    0.093694324082877 r  - 1, 0.09824789525878459 r  - 1, 
                        2                          2
    0.1029571269914726 r  - 1, 0.1078249294956594 r  - 1, 
                        2                          2
    0.1128542058396714 r  - 1, 0.1180478506845898 r  - 1, 
                        2                          2
    0.1234087490251661 r  - 1, 0.1289397749329993 r  - 1, 
                        2                         2
    0.1346437903024634 r  - 1, 0.140523643599876 r  - 1, 
                        2                          2
    0.1465821686163962 r  - 1, 0.1528221832251371 r  - 1, 
                        2                          2
    0.1592464881429788 r  - 1, 0.1658578656975647 r  - 1, 
                        2                          2
    0.1726590785999628 r  - 1, 0.1796528687234671 r  - 1, 
                        2                          2
    0.1868419558890211 r  - 1, 0.1942290366577309 r  - 1, 
                        2                          2
    0.2018167831309424 r  - 1, 0.2096078417583493 r  - 1]
    

\> Fx &= diff(F(x,y),x)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     Fx &amp;= diff(F(x,y),x) ...
                         ^

\> Fy &= diff(F(x,y),y)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     Fy &amp;= diff(F(x,y),y) ...
                         ^

\> Fxx &= diff(F(x,y),x,2)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     Fxx &amp;= diff(F(x,y),x,2) ...
                            ^

\> Fyy &= diff(F(x,y),y,2)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     Fyy &amp;= diff(F(x,y),y,2) ...
                            ^

\> Fxy &= diff(diff(F(x,y),x),y)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     Fxy &amp;= diff(diff(F(x,y),x),y) ...
                                  ^

\> function kimplicit(x,y) &= abs(


    Closing bracket missing.
    Found: abs(
    Brackets: 1 (, 0 [
    Function body missing!
    Error in:
     function kimplicit(x,y) &amp;= abs( ...
                                    ^

\> (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)


    Variable Fy not found!
    Error in ^
    Error in:
     (Fy^2*Fxx-2*Fx*Fy*Fxy+Fx^2*Fyy) ...
          ^

\> /


    Syntax error in expression, or unfinished expression!
    Error in:
     / ...
     ^

\> (Fx^2+Fy^2)^(3/2)


    Variable Fx not found!
    Error in ^
    Error in:
     (Fx^2+Fy^2)^(3/2) ...
          ^

\> )


    Syntax error in expression, or unfinished expression!
    Error in:
     ) ...
     ^

 D.7 Membandingkan Hasil Kurvatur  
 Untuk representasi polar, parameter yang digunakan adalah sudut polar  

(\theta), bukan parameter elips (t). Hasil yang sama menunjukkan bahwa
kurvatur merupakan sifat geometris kurva dan tidak bergantung pada
bentuk persamaan yang digunakan untuk menyatakannya.


 D.8 Menggambar Kurva, Kurvatur, dan Jari-Jari Kelengkungan


\> plot2d("2\*cos(x)","sin(x)",xmin=0,xmax=2\*pi,square=1):

\> function k(t) &= 2/(4\*sin(t)^2+cos(t)^2)^(3/2)


    
            [2, 1.999100367359028, 1.996405870987784, 1.991929665035173, 
    1.985693505773058, 1.977727504252301, 1.968069787141845, 
    1.95676607259643, 1.943869169575692, 1.929438410354668, 
    1.913539026990041, 1.896241483217539, 1.877620773645967, 
    1.857755702187342, 1.836728151436759, 1.814622354216198, 
    1.791524177757763, 1.767520430064095, 1.742698196890667, 
    1.717144216591835, 1.6909442988045, 1.664182791652586, 
    1.636942100880669, 1.609302263099905, 1.581340574181809, 
    1.55313127278759, 1.52474527808866, 1.496249979927917, 
    1.467709078996251, 1.439182474054747, 1.410726192816256, 
    1.382392362803436, 1.354229218314322, 1.32628113953973, 
    1.298588719876929, 1.271188857558111, 1.244114867847629, 
    1.217396612246038, 1.19106064136048, 1.165130348348896, 
    1.139626130110647, 1.11456555367006, 1.089963525475032, 
    1.065832461604436, 1.042182457140768, 1.019021453214793, 
    0.9963554004640081, 0.9741884178647877, 0.9525229460979153, 
    0.9313598947883212, 0.9106987831221531, 0.8905378734882903, 
    0.8708742979176204, 0.8517041772028672, 0.8330227326754924, 
    0.8148243906954489, 0.7971028799755292, 0.7798513219160361, 
    0.7630623141687467, 0.746728007682838, 0.7308401775107771, 
    0.715390287670213, 0.7003695503696717, 0.6857689799122415, 
    0.6715794415933339, 0.6577916959067074, 0.6443964383679966, 
    0.631384335257522, 0.618746055574755, 0.6064722994858842, 
    0.5945538235338992, 0.5829814628678083, 0.5717461507342964, 
    0.5608389354616027, 0.5502509951517877, 0.5399736502840822, 
    0.5299983744187772, 0.5203168031782257, 0.510920741669056, 
    0.501802170497745, 0.4929532505202572, 0.4843663264555762, 
    0.4760339294826752, 0.4679487789307523, 0.4601037831634433, 
    0.4524920397491718, 0.4451068350018162, 0.437941642968439, 
    0.4309901239339096, 0.4242461225058481, 0.4177036653373931, 
    0.4113569585398235, 0.405200384832022, 0.3992285004691383, 
    0.3934360319885455, 0.3878178728072863, 0.3823690797016363, 
    0.3770848691961463, 0.3719606138865491, 0.3669918387182133]
    

\> plot2d("k(x)",0,2\*pi):


    Error : k(x) does not produce a real or column vector
    
    Error generated by error() command
    
     %ploteval:
        error(f$|" does not produce a real or column vector"); 
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

\> function R(t) &= 1/k(t)


    
             1
            [-, 0.5002250093731313, 0.5009001498804543, 
             2
    0.5020257580140723, 0.5036023923594826, 0.505630830258418, 
    0.5081120631663489, 0.5110472907336856, 0.5144379136473882, 
    0.5182855252768502, 0.5225919021745693, 0.5273589934881089, 
    0.5325889093452021, 0.5382839082784614, 0.5444463837600364, 
    0.5510788499196775, 0.5581839265220415, 0.5657643232806862, 
    0.5738228235871284, 0.5823622677335668, 0.591385535707475, 
    0.6008955296352804, 0.6108951559508449, 0.6213873073624829, 
    0.6323748446898628, 0.6438605786394223, 0.6558472515839151, 
    0.668337519408472, 0.6813339334821641, 0.6948389228105342, 
    0.7088547764209889, 0.723383626029328, 0.7384274290321035, 
    0.7539879518659506, 0.7700667537715659, 0.7866651709966598, 
    0.8037843014689166, 0.8214249899669495, 0.8395878138142131, 
    0.8582730691180589, 0.8774807575734591, 0.8972105738484231, 
    0.9174618935658203, 0.9382337618941199, 0.959524882757578, 
    0.9813336086744942, 1.003657931230457, 1.026495472191905, 
    1.049843475263854, 1.073698798494302, 1.098057907326608, 
    1.122916868299986, 1.148271343397247, 1.174116585037965, 
    1.200447431714393, 1.227258304266647, 1.254543202792969, 
    1.282295704190223, 1.310508960319138, 1.339175696788295, 
    1.368288212350304, 1.397838378903166, 1.427817642089346, 
    1.458217022484702, 1.489027117368993, 1.520238103069375, 
    1.5518397378679, 1.583821365463765, 1.616171918980715, 
    1.648879925509731, 1.681933511176863, 1.715320406725781, 
    1.749027953604401, 1.783043110544639, 1.817352460624171, 
    1.851942218798818, 1.886798239893943, 1.921906027043041, 
    1.957250740561518, 1.992817207243415, 2.028589930068645, 
    2.064553098308157, 2.100690598014178, 2.136986022882605, 
    2.173422685474352, 2.209983628782346, 2.246651638130697, 
    2.28340925339239, 2.320238781511721, 2.357122309317548, 
    2.3940417166133, 2.430978689529546, 2.467914734124834, 
    2.504831190220357, 2.541709245453945, 2.578529949538757, 
    2.615274228711963, 2.651922900358633, 2.688456687796004, 
    2.724856235203171]
    

\> plot2d("R(x)",0,2\*pi):


    Error : R(x) does not produce a real or column vector
    
    Error generated by error() command
    
     %ploteval:
        error(f$|" does not produce a real or column vector"); 
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

 D.9 Menggambar Salah Satu Lingkaran Oskulasi  

\> plot2d("1.5+0.5\*cos(x)","0.5\*sin(x)",


    Syntax error in expression, or unfinished expression!
    Error in:
     plot2d("1.5+0.5*cos(x)","0.5*sin(x)", ...
                                          ^

\> xmin=0,xmax=2\*pi,\>add):


    0
    Space between commands expected!
    Found: xmax=2*pi,&gt;add): (character 120)
    You can disable this in the Options menu.
    Error in:
     xmin=0,xmax=2*pi,&gt;add): ...
            ^

# Barisan dan Deret

(Catatan: bagian ini belum lengkap. Anda dapat membaca contoh-contoh pengguanaan EMT dan
Maxima untuk menghitung limit barisan, rumus jumlah parsial suatu deret, jumlah tak hingga
suatu deret konvergen, dan sebagainya. Anda dapat mengeksplor contoh-contoh di EMT atau
perbagai panduan penggunaan Maxima di software Maxima atau dari Internet.)


Barisan dapat didefinisikan dengan beberapa cara di dalam EMT, di antaranya:


* 
dengan cara yang sama seperti mendefinisikan vektor dengan elemen-elemen beraturan
* (menggunakan titik dua ":");

* 
menggunakan perintah "sequence" dan rumus barisan (suku ke -n);

* 
menggunakan perintah "iterate" atau "niterate";

* 
menggunakan fungsi Maxima "create_list" atau "makelist" untuk menghasilkan barisan
* simbolik;

* 
menggunakan fungsi biasa yang inputnya vektor atau barisan;

* 
menggunakan fungsi rekursif.


EMT menyediakan beberapa perintah (fungsi) terkait barisan, yakni:


* 
sum: menghitung jumlah semua elemen suatu barisan

* 
cumsum: jumlah kumulatif suatu barisan

* 
differences: selisih antar elemen-elemen berturutan


EMT juga dapat digunakan untuk menghitung jumlah deret berhingga maupun deret tak hingga,
dengan menggunakan perintah (fungsi) "sum". Perhitungan dapat dilakukan secara numerik
maupun simbolik dan eksak.


Berikut adalah beberapa contoh perhitungan barisan dan deret menggunakan EMT.


\>1:10 // barisan sederhana


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>1:2:30


    [1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]

# Iterasi dan Barisan

EMT menyediakan fungsi iterate("g(x)", x0, n) untuk melakukan iterasi


Berikut ini disajikan contoh-contoh penggunaan iterasi dan rekursi dengan EMT. Contoh
pertama menunjukkan pertumbuhan dari nilai awal 1000 dengan laju pertambahan 5%, selama 10
periode.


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

Contoh berikutnya memperlihatkan bahaya menabung di bank pada masa sekarang! Dengan bunga
tabungan sebesar 6% per tahun atau 0.5% per bulan dipotong pajak 20%, dan biaya administrasi
10000 per bulan, tabungan sebesar 1 juta tanpa diambil selama sekitar 10 tahunan akan habis
diambil oleh bank!


\>r=0.005; plot2d(iterate("(1+0.8\*r)\*x-10000",1000000,n=130)):


Silakan Anda coba-coba, dengan tabungan minimal berapa agar tidak akan habis diambil oleh
bank dengan ketentuan bunga dan biaya administrasi seperti di atas.


Berikut adalah perhitungan minimal tabungan agar aman di bank dengan bunga sebesar r dan
biaya administrasi a, pajak bunga 20%.


\>$solve(0.8\*r\*A-a,A), $% with [r=0.005, a=10] 


Berikut didefinisikan fungsi untuk menghitung saldo tabungan, kemudian dilakukan iterasi.


\>function saldo(x,r,a) := round((1+0.8\*r)\*x-a,2);

\>iterate({{"saldo",0.005,10}},1000,n=6)


    [1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]

\>iterate({{"saldo",0.005,10}},2000,n=6)


    [2000,  1998,  1995.99,  1993.97,  1991.95,  1989.92,  1987.88]

\>iterate({{"saldo",0.005,10}},2500,n=6)


    [2500,  2500,  2500,  2500,  2500,  2500,  2500]

Tabungan senilai 2,5 juta akan aman dan tidak akan berubah nilai (jika tidak ada penarikan),
sedangkan jika tabungan awal kurang dari 2,5 juta, lama kelamaan akan berkurang meskipun
tidak pernah dilakukan penarikan uang tabungan.


\>iterate({{"saldo",0.005,10}},3000,n=6)


    [3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]

Tabungan yang lebih dari 2,5 juta baru akan bertambah jika tidak ada penarikan.


Untuk barisan yang lebih kompleks dapat digunakan fungsi "sequence()". Fungsi ini menghitung
nilai-nilai x[n] dari semua nilai sebelumnya, x[1],...,x[n-1] yang diketahui.


Berikut adalah contoh barisan Fibonacci.


\>sequence("x[n-1]+x[n-2]",[1,1],15)


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

Barisan Fibonacci memiliki banyak sifat menarik, salah satunya adalah akar pangkat ke-n suku
ke-n akan konvergen ke pecahan emas:


\>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)

\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


Barisan yang sama juga dapat dihasilkan dengan menggunakan loop.


\>x=ones(500); for k=3 to 500; x[k]=x[k-1]+x[k-2]; end;


Rekursi dapat dilakukan dengan menggunakan rumus yang tergantung pada semua elemen
sebelumnya. Pada contoh berikut, elemen ke-n merupakan jumlah (n-1) elemen sebelumnya,
dimulai dengan 1 (elemen ke-1). Jelas, nilai elemen ke-n adalah 2^(n-2), untuk n=2, 4, 5,
....


\>sequence("sum(x)",1,10)


    [1,  1,  2,  4,  8,  16,  32,  64,  128,  256]

Selain menggunakan ekspresi dalam x dan n, kita juga dapat menggunakan fungsi.


Pada contoh berikut, digunakan iterasi


dengan A suatu matriks 2x2, dan setiap x[n] merupakan matriks/vektor 2x1.


\>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]

\>sequence("suku",[1;1],6)


    Real 2 x 6 matrix
    
                1             2             5            13     ...
                1             3             8            21     ...

Hasil yang sama juga dapat diperoleh dengan menggunakan fungsi perpangkatan matriks
"matrixpower()". Cara ini lebih cepat, karena hanya menggunakan perkalian matriks sebanyak
log_2(n).


\>sequence("matrixpower(A,n).[1;1]",1,6)


    Real 2 x 6 matrix
    
                1             5            13            34     ...
                1             8            21            55     ...

# Spiral Theodorus

image: Spiral_of_Theodorus.png


Spiral Theodorus (spiral segitiga siku-siku) dapat digambar secara rekursif. Rumus
rekursifnya adalah:


yang menghasilkan barisan bilangan kompleks.


\>function g(n) := 1+I/sqrt(n)


Rekursinya dapat dijalankan sebanyak 17 untuk menghasilkan barisan 17 bilangan kompleks,
kemudian digambar bilangan-bilangan kompleksnya.


\>x=sequence("g(n-1)\*x[n-1]",1,17); plot2d(x,r=3.5); textbox(latex("Spiral\\ Theodorus"),0.4):


Selanjutnya dihubungan titik 0 dengan titik-titik kompleks tersebut menggunakan loop.


\>for i=1:cols(x); plot2d([0,x[i]],\>add); end:

\> 


Spiral tersebut juga dapat didefinisikan menggunakan fungsi rekursif, yang tidak memmerlukan
indeks dan bilangan kompleks. Dalam hal ini diigunakan vektor kolom pada bidang.


\>function gstep (v) ...


    w=[-v[2];v[1]];
    return v+w/norm(w);
    endfunction
</pre>
Jika dilakukan iterasi 16 kali dimulai dari [1;0] akan didapatkan matriks yang memuat
vektor-vektor dari setiap iterasi.


\>x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,\>points):


# Kekonvergenan

Terkadang kita ingin melakukan iterasi sampai konvergen. Apabila iterasinya tidak konvergen
setelah ditunggu lama, Anda dapat menghentikannya dengan menekan tombol [ESC].


\>iterate("cos(x)",1) // iterasi x(n+1)=cos(x(n)), dengan x(0)=1.


    0.739085133216

Iterasi tersebut konvergen ke penyelesaian persamaan


Iterasi ini juga dapat dilakukan pada interval, hasilnya adalah barisan interval yang memuat
akar tersebut.


\>hasil := iterate("cos(x)",~1,2~) //iterasi x(n+1)=cos(x(n)), dengan interval awal (1, 2)


    ~0.739085133211,0.7390851332133~

Jika interval hasil tersebut sedikit diperlebar, akan terlihat bahwa interval tersebut
memuat akar persamaan x=cos(x).


\>h=expand(hasil,100), cos(h) << h


    ~0.73908513309,0.73908513333~
    1

Iterasi juga dapat digunakan pada fungsi yang didefinisikan.


\>function f(x) := (x+2/x)/2


Iterasi x(n+1)=f(x(n)) akan konvergen ke akar kuadrat 2.


\>iterate("f",2), sqrt(2)


    1.41421356237
    1.41421356237

Jika pada perintah iterate diberikan tambahan parameter n, maka hasil iterasinya akan
ditampilkan mulai dari iterasi pertama sampai ke-n.


\>iterate("f",2,5)


    [2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]

Untuk iterasi ini tidak dapat dilakukan terhadap interval.


\>niterate("f",~1,2~,5)


    [ ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~ ]

Perhatikan, hasil iterasinya sama dengan interval awal. Alasannya adalah perhitungan dengan
interval bersifat terlalu longgar. Untuk meingkatkan perhitungan pada ekspresi dapat
digunakan pembagian intervalnya, menggunakan fungsi ieval().


\>function s(x) := ieval("(x+2/x)/2",x,10)


Selanjutnya dapat dilakukan iterasi hingga diperoleh hasil optimal, dan intervalnya tidak
semakin mengecil. Hasilnya berupa interval yang memuat akar persamaan:


Satu-satunya solusi adalah


\>iterate("s",~1,2~)


    ~1.41421356236,1.41421356239~

Fungsi "iterate()" juga dapat bekerja pada vektor. Berikut adalah contoh fungsi vektor, yang
menghasilkan rata-rata aritmetika dan rata-rata geometri.


Iterasi ke-n disimpan pada vektor kolom x[n].


\>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]\*x[2])]


Iterasi dengan menggunakan fungsi tersebut akan konvergen ke rata-rata aritmetika dan
geometri dari nilai-nilai awal. 


\>iterate("g",[1;5])


          2.60401 
          2.60401 

Hasil tersebut konvergen agak cepat, seperti kita cek sebagai berikut.


\>iterate("g",[1;5],4)


                1             3       2.61803       2.60403       2.60401 
                5       2.23607       2.59002       2.60399       2.60401 

Iterasi pada interval dapat dilakukan dan stabil, namun tidak menunjukkan bahwa limitnya
pada batas-batas yang dihitung.


\>iterate("g",[~1~;~5~],4)


    Interval 2 x 5 matrix
    
    ~0.999999999999999778,1.00000000000000022~     ...
    ~4.99999999999999911,5.00000000000000089~     ...

Iterasi berikut konvergen sangat lambat.


\>iterate("sqrt(x)",2,10)


    [2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
    1.00543,  1.00271,  1.00135,  1.00068]

Kekonvergenan iterasi tersebut dapat dipercepatdengan percepatan Steffenson:


\>steffenson("sqrt(x)",2,10)


    [1.04888,  1.00028,  1,  1]

# Iterasi menggunakan Loop yang ditulis Langsung

Berikut adalah beberapa contoh penggunaan loop untuk melakukan iterasi yang ditulis langsung
pada baris perintah.


\>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,


    1.41421356237

Penggabungan matriks menggunakan tanda "|" dapat digunakan untuk menyimpan semua hasil
iterasi.


\>v=[1]; for i=2 to 8; v=v|(v[i-1]\*i); end; v,


    [1,  2,  6,  24,  120,  720,  5040,  40320]

hasil iterasi juga dapat disimpan pada vektor yang sudah ada.


\>v=ones(1,100); for i=2 to cols(v); v[i]=v[i-1]\*i; end; ...  
\>   plot2d(v,logplot=1); textbox(latex(&log(n)),x=0.5):

\>A =[0.5,0.2;0.7,0.1]; b=[2;2]; ...  
\>   x=[1;1]; repeat xnew=A.x-b; until all(xnew~=x); x=xnew; end; ...  
\>   x,


         -7.09677 
         -7.74194 

# Iterasi di dalam Fungsi

Fungsi atau program juga dapat menggunakan iterasi dan dapat digunakan untuk melakukan iterasi. Berikut adalah beberapa contoh
iterasi di dalam fungsi.


Contoh berikut adalah suatu fungsi untuk menghitung berapa lama suatu iterasi konvergen. Nilai fungsi tersebut adalah hasil akhir
iterasi dan banyak iterasi sampai konvergen.


\>function map hiter(f$,x0) ...


    x=x0;
    maxiter=0;
    repeat
      xnew=f$(x);
      maxiter=maxiter+1;
      until xnew~=x;
      x=xnew;
    end;
    return maxiter;
    endfunction
</pre>
Misalnya, berikut adalah iterasi untuk mendapatkan hampiran akar kuadrat 2, cukup cepat,
konvergen pada iterasi ke-5, jika dimulai dari hampiran awal 2.


\>hiter("(x+2/x)/2",2)


    5

Karena fungsinya didefinisikan menggunakan "map". maka nilai awalnya dapat berupa vektor.


\>x=1.5:0.1:10; hasil=hiter("(x+2/x)/2",x); ...  
\>     plot2d(x,hasil):


Dari gambar di atas terlihat bahwa kekonvergenan iterasinya semakin lambat, untuk nilai awal
semakin besar, namun penambahnnya tidak kontinu. Kita dapat menemukan kapan maksimum
iterasinya bertambah.


\>hasil[1:10]


    [4,  5,  5,  5,  5,  5,  6,  6,  6,  6]

\>x[nonzeros(differences(hasil))]


    [1.5,  2,  3.4,  6.6]

maksimum iterasi sampai konvergen meningkat pada saat nilai awalnya 1.5, 2, 3.4, dan 6.6.


Contoh berikutnya adalah metode Newton pada polinomial kompleks berderajat 3.


\>p &= x^3-1; newton &= x-p/diff(p,x); $newton


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    p &amp;= x^3-1; newton &amp;= x-p/diff(p,x); $newton ...
                                       ^

Selanjutnya didefinisikan fungsi untuk melakukan iterasi (aslinya 10 kali).


\>function iterasi(f$,x,n=10) ...


    loop 1 to n; x=f$(x); end;
    return x;
    endfunction
</pre>
Kita mulai dengan menentukan titik-titik grid pada bidang kompleksnya.


\>r=1.5; x=linspace(-r,r,501); Z=x+I\*x'; W=iterasi(newton,Z);


    Function newton needs at least 3 arguments!
    Use: newton (f$: call, df$: call, x: scalar complex {, y: number, eps: none}) 
    Error in:
    ...  x=linspace(-r,r,501); Z=x+I*x'; W=iterasi(newton,Z); ...
                                                         ^

Berikut adalah akar-akar polinomial di atas.


\>z=&solve(p)()


    Maxima said:
    solve: more equations than unknowns.
    Unknowns given :  
    [r]
    Equations given:  
    errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    z=&amp;solve(p)() ...
               ^

Untuk menggambar hasil iterasinya, dihitung jarak dari hasil iterasi ke-10 ke masing-masing
akar, kemudian digunakan untuk menghitung warna yang akan digambar, yang menunjukkan limit
untuk masing-masing nilai awal. 


Fungsi plotrgb() menggunakan jendela gambar terkini untuk menggambar warna RGB sebagai
matriks.


\>C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1)); ...  
\>     plot2d(none,-r,r,-r,r); plotrgb(C):


    Variable W not found!
    Error in:
    C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1) ...
                        ^

# Iterasi Simbolik

Seperti sudah dibahas sebelumnya, untuk menghasilkan barisan ekspresi simbolik dengan Maxima
dapat digunakan fungsi makelist().


\>&powerdisp:true // untuk menampilkan deret pangkat mulai dari suku berpangkat terkecil


    
                                     true
    

\>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // barisan deret Taylor untuk e^x


    Maxima said:
    taylor: 0.1539740213994798*r cannot be a variable.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    deret &amp;= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // baris ...
                                                 ^

Untuk mengubah barisan deret tersebut menjadi vektor string di EMT digunakan fungsi
mxm2str(). Selanjutnya, vektor string/ekspresi hasilnya dapat digambar seperti menggambar
vektor eskpresi pada EMT.


\>plot2d("exp(x)",0,3); // plot fungsi aslinya, e^x

\>plot2d(mxm2str("deret"),\>add,color=4:6): // plot ketiga deret taylor hampiran fungsi tersebut


    Maxima said:
    length: argument cannot be a symbol; found deret
     -- an error. To debug this try: debugmode(true);
    
    mxmeval:
        return evaluate(mxm(s));
    Try "trace errors" to inspect local variables after errors.
    mxm2str:
        n=mxmeval("length(VVV)");

Selain cara di atas dapat juga dengan cara menggunakan indeks pada vektor/list yang
dihasilkan.


\>$deret[3]

\>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):


    deret is not a variable!
    Error in expression: deret[1]
     %ploteval:
        y0=f$(x[1],args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        u=u_(%ploteval(xx[#],t;args()));

\>$sum(sin(k\*x)/k,k,1,5)


Berikut adalah cara menggambar kurva


\>plot2d(&sum(sin((2\*k+1)\*x)/(2\*k+1),k,0,20),0,2pi):


    
    Maxima output too long!
    Error in:
    plot2d(&amp;sum(sin((2*k+1)*x)/(2*k+1),k,0,20),0,2pi): ...
                                              ^

Hal serupa juga dapat dilakukan dengan menggunakan matriks, misalkan kita akan menggambar
kurva


\>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k\*x')/k)'; plot2d(x,y):


# Tabel Fungsi

Terdapat cara menarik untuk menghasilkan barisan dengan ekspresi Maxima. Perintah
mxmtable() berguna untuk menampilkan dan menggambar barisan dan menghasilkan barisan sebagai
vektor kolom. 


Sebagai contoh berikut adalah barisan turunan ke-n x^x di x=1.


\>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);


    Maxima said:
    diff: second argument must be a variable; found errexp1
    #0: diffat(expr=[0,1.66665833335744e-7*r,1.33330666692022e-6*r,4.499797504338432e-6*r,1.066581336583994e-5*r,2.08307...,x=[[0,1.66665833335744e-7*r,1.33330666692022e-6*r,4.499797504338432e-6*r,1.066581336583994e-5*r,2.0830...)
     -- an error. To debug this try: debugmode(true);
    
     %mxmevtable:
        return mxm("@expr,@var=@value")();
    Try "trace errors" to inspect local variables after errors.
    mxmtable:
        y[#,1]=%mxmevtable(expr,var,x[#]);

\>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true)) // simpsum:menghitung deret secara simbolik

\>$'sum(1/(3^k+k), k, 0, inf) = factor(ev(sum(1/(3^k+k), k, 0, inf),simpsum=true))


Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true) // ev: menghitung nilai ekspresi

\>$'sum((-1)^(k-1)/k, k, 1, inf) = factor(ev(sum((-1)^(x-1)/x, x, 1, inf),simpsum=true))


Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum((-1)^k/(2\*k-1), k, 1, inf) = factor(ev(sum((-1)^k/(2\*k-1), k, 1, inf),simpsum=true))

\>$ev(sum(1/n!, n, 0, inf),simpsum=true)


Di sini masih gagal, hasilnya tidak dihitung, harusnya hasilnya e.


\>&assume(abs(x)<1); $'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1);


    Answering "Is -94914474571+15819*r positive, negative or zero?" with "positive"
    Maxima said:
    sum: sum is divergent.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... k, 0, inf)=ev(sum(a*x^k, k, 0, inf),simpsum=true), &amp;forget(abs ...
                                                         ^

Deret geometri tak hingga, dengan asumsi rasional antara -1 dan 1.


\>$'sum(x^k/k!,k,0,inf)=ev(sum(x^k/k!,k,0,inf),simpsum=true)

\>$limit(sum(x^k/k!,k,0,n),n,inf)

\>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)

\>$d(10)=ev(d(10),simpsum=true)

\>$d(100)=ev(d(100),simpsum=true)


# Deret Taylor

Deret Taylor suatu fungsi f yang diferensiabel sampai tak hingga di sekitar x=a adalah:


\>$'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x=0, sampai suku ke-11


    Maxima said:
    taylor: 0.1539740213994798*r cannot be a variable.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x= ...
                                 ^

\>$'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1


    Maxima said:
    log: encountered log(0).
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1 ...
                                  ^

