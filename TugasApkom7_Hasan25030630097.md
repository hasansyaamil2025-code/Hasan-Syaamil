# Visualisasi dan Perhitungan Geometri dengan EMT
Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan perhitungan geometri, baik
secara numerik maupun analitik (seperti biasanya tentunya, menggunakan Maxima).
Fungsi-fungsi untuk visualisasi dan perhitungan geometeri tersebut disimpan di dalam file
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
  normalize(v): normal vektor v  
  crossProduct(v, w): hasil kali silang vektorv dan w.  
  lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sdh. ax+by=c.  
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
  middlePerpendicular(A, B): titik tengah AB  
  lineCircleIntersections(g, c): titik potong garis g dan lingkran c  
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
  triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang memebntuk suatu segitiga  
  doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan sa=sin(phi)^2 spread a.  

## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah menentukan rentang sumbu-sumbu
koordinat. Semua objek geometri akan digambar pada satu bidang koordinat, sampai didefinisikan
bidang koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Menentukan dan menggambar tiga titik:


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Menggambar tiga ruas garis:


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi-fungsi geometri mencakup fungsi untuk membuat garis dan
lingkaran. Format garis dinyatakan dalam bentuk [a,b,c], yang
merepresentasikan garis dengan persamaan: ax+by=c.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Selanjutnya, tentukan garis yang melalui titik A dan tegak lurus
terhadap BC.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Kemudian, tentukan titik potong garis tersebut dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Menggambar titik D:


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


![images/TugasApkom7_Hasan25030630097-001.png](images/TugasApkom7_Hasan25030630097-001.png)

Menghitung Luas Segitiga ABC:


\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Menghitung luas menggunakan fungsi areaTriangle:


\>areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fungsi


    1.5

Cara lain menghitung luas segitigas ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Menghitung Besar Sudut di Titik C


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Menentukan lingkaran luar, jari-jari, dan titik pusatnya:


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/TugasApkom7_Hasan25030630097-002.png](images/TugasApkom7_Hasan25030630097-002.png)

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

Menggambar kedua garis bagi sudut:


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


![images/TugasApkom7_Hasan25030630097-003.png](images/TugasApkom7_Hasan25030630097-003.png)

## Latihan 1 – Lingkaran Dalam Segitiga

Diketahui koordinat titik-titik segitiga ABC:


A = (1, 0)


B = (0, 1)


C = (2, 2)


Titik pusat lingkaran dalam adalah P, yaitu titik potong garis-garis
bagi sudut segitiga ABC.


1. Menentukan ketiga titik singgung lingkaran dalam


Ketiga titik singgung diperoleh dengan memproyeksikan titik pusat P
secara tegak lurus ke masing-masing sisi segitiga.


Misalkan:


D adalah titik singgung pada sisi AB.


E adalah titik singgung pada sisi BC.


F adalah titik singgung pada sisi AC.


Hasil koordinatnya:


D = (0.5, 0.5)


E ˜ (0.6325, 1.3162)


F ˜ (1.3162, 0.6325)


2. Menggambar segitiga dengan ketiga titik singgung sebagai titik
sudut


Segitiga DEF dibentuk dengan menghubungkan ketiga titik singgung D, E,
dan F.


Dengan demikian, diperoleh segitiga baru yang berada di dalam segitiga
ABC.


3. Membuktikan bahwa garis bagi sudut ketiga juga melalui titik pusat
lingkaran dalam


Dua garis bagi sudut segitiga ABC telah berpotongan di titik P.


Selanjutnya, buat garis bagi sudut ketiga, yaitu garis bagi sudut B.
Hasilnya menunjukkan bahwa garis tersebut juga melewati titik P.


Hal ini membuktikan bahwa ketiga garis bagi sudut segitiga berpotongan
di satu titik yang sama, yaitu pusat lingkaran dalam.


4. Menggambar jari-jari lingkaran dalam


Jari-jari lingkaran dalam merupakan garis yang menghubungkan titik
pusat P dengan titik singgung pada salah satu sisi segitiga.


Jadi, jari-jari dapat digambar sebagai ruas garis PD, PE, dan PF.
Ketiganya memiliki panjang yang sama karena merupakan jari-jari
lingkaran yang sama.


\>load geometry


    Numerical and symbolic geometry.

\>setPlotRange(-0.5,2.5,-0.5,2.5);

\>A=[1,0];

\>B=[0,1];

\>C=[2,2];

\>plotPoint(A,"A");

\>plotPoint(B,"B");

\>plotPoint(C,"C");

\>plotSegment(A,B,"c");

\>plotSegment(A,C,"a");

\>plotSegment(A,C,"b");

\>l=angleBisector(A,C,B);

\>g=angleBisector(C,A,B);

\>P=lineIntersection(l,g);

\>color(5);

\>plotLine(l);

\>plotLine(g);

\>color(1);

\>plotPoint(P,"P");

\>r=norm(P-projectToLine(P,lineThrough(A,B)));

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam");

\>D=projectToLine(P,lineThrough(A,B));

\>E=projectToLine(P,lineThrough(B,C));

\>F=projectToLine(P,lineThrough(A,C));

\>plotPoint(D,"D");

\>plotPoint(E,"E");

\>plotPoint(F,"F");

\>plotSegment(D,E,"DE");

\>plotSegment(E,F,"EF");

\>plotSegment(F,D,"FD");

\>k=angleBisector(A,B,C);

\>color(5);

\>plotLine(k);

\>color(3);

\>plotSegment(P,D,"PD");

\>plotSegment(P,E,"PE");

\>plotSegment(P,F,"PF");

\>color(1);

\>aspect(1):


![images/TugasApkom7_Hasan25030630097-004.png](images/TugasApkom7_Hasan25030630097-004.png)

# Contoh 2: Geometri Smbolik

Kita dapat melakukan perhitungan geometri secara eksak dan simbolik
menggunakan Maxima.


File geometry.e menyediakan fungsi-fungsi yang sama (dan bahkan lebih
banyak) di Maxima. Namun, sekarang kita dapat menggunakan perhitungan
simbolik.


\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi-fungsi untuk garis dan lingkaran bekerja seperti fungsi Euler,
tetapi menghasilkan perhitungan simbolik.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Kita dapat memperoleh persamaan suatu garis dengan mudah.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c


$$2\,y-x=2$$$$\left[ y=\frac{x}{2}+1 \right] $$\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)


$$x\,\left({\it y_1}-{\it y_2}\right)+\left({\it x_2}-{\it x_1}
 \right)\,y={\it x_1}\,\left({\it y_1}-{\it y_2}\right)+\left(
 {\it x_2}-{\it x_1}\right)\,{\it y_1}$$$$\left[ y=\frac{-\left({\it x_1}-x\right)\,{\it y_2}-\left(x-
 {\it x_2}\right)\,{\it y_1}}{{\it x_2}-{\it x_1}} \right] $$\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)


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

## Garis dan Lingkaran yang Berpotongan

Kita juga dapat menentukan titik potong antara garis dan lingkaran,
serta antara dua lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Perpotongan suatu garis dengan lingkaran menghasilkan dua titik potong
dan jumlah titik potong tersebut.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/TugasApkom7_Hasan25030630097-018.png](images/TugasApkom7_Hasan25030630097-018.png)

The same in Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}
  , \sqrt{7}+1 \right]  \right] $$Akan ditunjukkan bahwa sudut-sudut yang menghadap bsuusr yang sama adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


![images/TugasApkom7_Hasan25030630097-020.png](images/TugasApkom7_Hasan25030630097-020.png)

## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melallui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan
garis sumbu (melalui titik tengah dan tegak lurus) AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/TugasApkom7_Hasan25030630097-021.png](images/TugasApkom7_Hasan25030630097-021.png)

Selanjutnya, kita melakukan hal yang sama di Maxima menggunakan
koordinat umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan titik-titik perpotongan tersebut cukup rumit. Namun, kita
dapat menyederhanakannya dengan menyelesaikan persamaan terhadap y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$Hasilnya ternyata sama dengan garis sumbu yang dihitung menggunakan
cara berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,
 {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] $$Perhatikan hasil kali gradien garis g dan h adalah:


Artinya kedua garis tegak lurus.


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a, b dan c adalah:


atau bisa ditulis dalam bentuk lain:


Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y), b=AC, c=AB. Luas segitiga
ABC adalah


Nilai y didapat dengan menyelesaikan sistem persamaan:


\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/TugasApkom7_Hasan25030630097-025.png](images/TugasApkom7_Hasan25030630097-025.png)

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

Kita mendapatkan rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , \left[ 1 , 0 , 4 \right] \right)=\frac{a\,\left| 
 {\it ysol}\right| }{2}$$\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


$${\it Luas}=\left| {\it ysol}\right| $$Tentu saja, segitiga siku-siku merupakan kasus yang sudah dikenal.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    Variable or function ysol not found.
    Try "trace errors" to inspect local variables after errors.
    H:
        useglobal; return a*abs(ysol)/2 
    Error in:
    H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5 ...
            ^

Jelas bahwa segitiga tersebut memiliki luas maksimum untuk dua sisi
yang panjangnya 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga sengan panjang sisi 3, 4, x (1<= x <=7)


    Variable or function ysol not found.
    Error in expression: 3*abs(ysol)/2
    %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

Kasus umum juga dapat dihitung.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


    Maxima said:
    diff: second argument must be a variable; found [1,0,4]
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $solve(diff(H(a,b,c)^2,c)=0,c) ...
                                  ^

Selanjutnya, kita mencari himpunan semua titik yang memenuhi b + c = d
untuk suatu konstanta d. Telah diketahui bahwa himpunan titik tersebut
merupakan sebuah elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    s1 &amp;= subst(d-c,b,sol[2]); $s1 ...
                             ^

Selanjutnya, kita membuat fungsi-fungsi dari hasil tersebut.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


$$0$$$$0$$Sekarang kita dapat menggambar himpunan titik tersebut. Sisi b berubah
dari 1 sampai 4. Telah diketahui bahwa bentuk yang dihasilkan adalah
elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


![images/TugasApkom7_Hasan25030630097-030.png](images/TugasApkom7_Hasan25030630097-030.png)

Kita dapat memeriksa persamaan umum elips tersebut, yaitu:


dengan:


- (xm, ym) merupakan pusat elips.


- u dan v merupakan setengah panjang sumbu-sumbu elips.


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


$$\frac{a^2}{d^2}$$Kita melihat bahwa tinggi, dan dengan demikian luas segitiga, mencapai
nilai maksimum ketika x = 0. Oleh karena itu, luas segitiga dengan
keliling tetap a + b + c = d mencapai nilai maksimum jika segitiga
tersebut sama sisi.


Kita ingin membuktikannya secara analitis.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


$$\left[ \frac{a\,{\it ysol}^2}{2}=0 , 0=0 \right] $$Kita memperoleh beberapa nilai minimum yang berkaitan dengan segitiga
yang salah satu sisinya bernilai 0. Solusi lainnya adalah:


\>$solve(eqns,[a,b])


$$\left[ \left[ a=0 , b={\it \%r_1} \right]  \right] $$Ada juga metode Lagrange untuk memaksimalkan H(a,b,c)² dengan syarat a
+ b + c = d.


\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    Maxima said:
    diff: second argument must be a variable; found [1,0,4]
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... la,    diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la]) ...
                                                         ^

Kita dapat membuat gambar dari situasi tersebut.


Pertama, tentukan titik-titik di Maxima.


\>A &= at([x,y],sol[2]); $A


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    A &amp;= at([x,y],sol[2]); $A ...
                         ^

\>B &= [0,0]; $B, C &= [a,0]; $C


$$\left[ 0 , 0 \right] $$$$\left[ a , 0 \right] $$Kemudian, atur rentang gambar dan tampilkan titik-titiknya.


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

Gambarkan ruas-ruas garisnya.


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


Kemudian, tentukan pusat lingkaran luar.


\>U &= lineIntersection(h,g);


Kita memperoleh rumus untuk jari-jari lingkaran luar.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


$$\frac{\sqrt{{\it a_2}^2+{\it a_1}^2}\,\sqrt{{\it a_2}^2+{\it a_1}^2
 -2\,a\,{\it a_1}+a^2}}{2\,\left| {\it a_2}\right| }$$Tambahkan hasil tersebut ke gambar.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


    Variable a2 not found!
    Use global variables or parameters for string evaluation.
    Error in ^
    Error in expression: [a/2,(a2^2+a1^2-a*a1)/(2*a2)]
    Error in:
    plotPoint(U()); plotCircle(circleWithCenter(mxmeval("U"),mxmev ...
                 ^

Dengan menggunakan geometri, kita memperoleh rumus sederhana untuk
jari-jari lingkaran luar:


Kita dapat memeriksa apakah rumus tersebut benar menggunakan Maxima.
Maxima akan menyederhanakan faktornya jika persamaan tersebut
dikuadratkan.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


$$\left[ \frac{{\it a_2}^2+{\it a_1}^2}{{\it a_2}^2} , 0 , \frac{16\,
 \left({\it a_2}^2+{\it a_1}^2\right)}{{\it a_2}^2} \right] $$# Contoh 4: Garis Euler dan Parabola

Garis Euler merupakan garis yang ditentukan oleh setiap segitiga yang
bukan segitiga sama sisi.


Garis ini merupakan salah satu garis penting pada segitiga dan
melewati beberapa titik khusus yang ditentukan oleh segitiga tersebut,
antara lain:


- Ortosenter.


- Pusat lingkaran luar.


- Titik berat.


- Titik Exeter.


- Pusat lingkaran sembilan titik.


Sebagai demonstrasi, kita menghitung dan menggambar garis Euler pada
sebuah segitiga.


Pertama, kita menentukan titik-titik sudut segitiga di Euler. Kita
menggunakan definisi yang dapat ditampilkan dalam bentuk ekspresi
simbolik.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk menggambar objek geometri, kita mengatur bidang gambar dan
menambahkan titik-titik ke dalamnya. Semua gambar objek geometri akan
ditambahkan ke bidang gambar yang sedang aktif.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi segitiga.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/TugasApkom7_Hasan25030630097-038.png](images/TugasApkom7_Hasan25030630097-038.png)

Berikut adalah luas segitiga yang dihitung menggunakan rumus
determinan. Tentu saja, kita harus mengambil nilai mutlak dari hasil
tersebut.


\>$areaTriangle(A,B,C)


$$-\frac{7}{2}$$Kita dapat menghitung koefisien garis yang mewakili sisi c.


\>c &= lineThrough(A,B)


    
                                [- 1, 3, - 2]
    

Kemudian, kita dapat memperoleh persamaan garis tersebut.


\>$getLineEquation(c,x,y)


$$3\,y-x=-2$$Untuk bentuk Hesse, kita perlu menentukan sebuah titik yang berada
pada sisi positif bentuk Hesse tersebut.


Dengan memasukkan titik tersebut, kita memperoleh jarak positif
terhadap garis.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


$$\frac{3\,y-x+2}{\sqrt{10}}$$$$\frac{7}{\sqrt{10}}$$Sekarang kita menghitung lingkaran luar segitiga ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{
 325}{98}$$\>O &= getCircleCenter(LL); $O


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$Gambarkan lingkaran tersebut beserta titik pusatnya. Variabel O dan U
bersifat simbolik. Kita mengevaluasi ekspresi tersebut untuk Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


![images/TugasApkom7_Hasan25030630097-045.png](images/TugasApkom7_Hasan25030630097-045.png)

Kita dapat menghitung titik potong garis-garis tinggi segitiga ABC,
yaitu ortosenter, secara numerik dengan perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$Sekarang kita dapat menghitung garis Euler dari segitiga tersebut.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$Tambahkan garis Euler dan titik ortosenter ke dalam gambar.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


Titik berat segitiga seharusnya terletak pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


$$-\frac{1}{2}=-\frac{1}{2}$$\>plotPoint(M(),"M"): // titik berat


![images/TugasApkom7_Hasan25030630097-049.png](images/TugasApkom7_Hasan25030630097-049.png)

Secara teori, berlaku hubungan:


[H=2MO]


Kita perlu menyederhanakannya menggunakan radcan untuk memperoleh
hasil tersebut.


\>$distance(M,H)/distance(M,O)|radcan


$$2$$Fungsi-fungsi yang tersedia juga mencakup perhitungan sudut.


\>$computeAngle(A,C,B), degprint(%())


$$\arccos \left(\frac{4}{\sqrt{5}\,\sqrt{13}}\right)$$    60°15'18.43''

Persamaan untuk menentukan pusat lingkaran dalam tidak terlalu
sederhana.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


$$\left[ \frac{\left(2^{\frac{3}{2}}+1\right)\,\sqrt{5}\,\sqrt{13}-15
 \,\sqrt{2}+3}{14} , \frac{\left(\sqrt{2}-3\right)\,\sqrt{5}\,\sqrt{
 13}+5\,2^{\frac{3}{2}}+5}{14} \right] $$Selanjutnya, kita menghitung ekspresi untuk jari-jari lingkaran dalam.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r


$$\frac{\sqrt{\left(-41\,\sqrt{2}-31\right)\,\sqrt{5}\,\sqrt{13}+115
 \,\sqrt{2}+614}}{7\,\sqrt{2}}$$\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Tambahkan lingkaran tersebut ke dalam gambar.


\>color(5); plotCircle(LD()):


![images/TugasApkom7_Hasan25030630097-054.png](images/TugasApkom7_Hasan25030630097-054.png)

## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C
dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x
 \right)^2}=0$$Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


![images/TugasApkom7_Hasan25030630097-056.png](images/TugasApkom7_Hasan25030630097-056.png)

Persamaan ini seharusnya menggambarkan suatu fungsi. Namun, pemecah
persamaan bawaan Maxima hanya dapat menemukan solusinya jika persamaan
tersebut dikuadratkan. Akibatnya, kita memperoleh solusi tambahan yang
sebenarnya tidak memenuhi persamaan awal.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Solusi pertama adalah:


maxima: akar[1]


Dengan menambahkan solusi pertama ke dalam gambar, kita dapat melihat
bahwa solusi tersebut memang merupakan lintasan yang sedang dicari.


Secara teori, bentuk tersebut merupakan parabola yang telah diputar.


\>plot2d(&rhs(akar[1]),add=1):


![images/TugasApkom7_Hasan25030630097-057.png](images/TugasApkom7_Hasan25030630097-057.png)

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas


$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 


$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,
 \sqrt{70}}{10} \right] $$\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jatak T ke AB


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik T yang lain dan
ulangi perhitungan-perhitungan di atas untuk menunjukkan bahwa hasilnya juga sama.


# Contoh 5: Trigonometri Rasional

Materi ini terinspirasi dari sebuah presentasi oleh N. J. Wildberger.
Dalam bukunya yang berjudul Divine Proportions, Wildberger mengusulkan
untuk mengganti konsep klasik jarak dan sudut dengan konsep quadrance
dan spread.


Dengan menggunakan kedua konsep tersebut, kita dapat menghindari
fungsi-fungsi trigonometri dalam banyak contoh dan tetap menggunakan
perhitungan yang bersifat rasional.


Pada bagian berikut, saya akan memperkenalkan konsep-konsep tersebut
dan menyelesaikan beberapa permasalahan. Di sini saya menggunakan
perhitungan simbolik Maxima. Penggunaan Maxima sebenarnya
menyembunyikan keunggulan utama trigonometri rasional, yaitu
perhitungannya dapat dilakukan hanya menggunakan kertas dan pensil.
Anda dipersilakan memeriksa hasil-hasilnya tanpa menggunakan komputer.


\>load geometry;


Sebagai pengenalan pertama, kita menggunakan segitiga siku-siku dengan
perbandingan sisi terkenal dari Mesir, yaitu 3, 4, dan 5. 


Perintah-perintah berikut merupakan perintah Euler untuk menggambar
geometri bidang yang terdapat dalam file Euler geometry.e.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


![images/TugasApkom7_Hasan25030630097-064.png](images/TugasApkom7_Hasan25030630097-064.png)

Tentu saja, berlaku hubungan:


dengan (w_a) merupakan sudut di titik A. 


Cara biasa untuk menghitung sudut tersebut adalah dengan menggunakan
fungsi invers sinus. Hasilnya merupakan nilai sudut yang cukup rumit
dan hanya dapat ditampilkan dalam bentuk pendekatan.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional berusaha menghindari perhitungan seperti ini.


Konsep pertama dalam trigonometri rasional adalah quadrance, yang
menggantikan konsep jarak.


Pada dasarnya, quadrance merupakan kuadrat dari jarak.


Dalam pembahasan berikut, a, b, dan c menyatakan quadrance dari
sisi-sisi segitiga.


Dengan demikian, teorema Pythagoras menjadi sangat sederhana:


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

Konsep kedua dalam trigonometri rasional adalah spread. 


Spread mengukur besar bukaan antara dua garis. Nilainya adalah 0 jika
kedua garis sejajar dan 1 jika kedua garis saling tegak lurus.


Spread merupakan kuadrat sinus dari sudut antara kedua garis tersebut.


dengan a dan c merupakan quadrance dari sisi-sisi segitiga siku-siku
yang memiliki salah satu sudut di titik A.


\>sa &= a/c; $sa


$$\frac{9}{25}$$Perhitungan ini tentu lebih mudah daripada menghitung sudut. Namun,
kita kehilangan sifat bahwa sudut dapat dijumlahkan dengan mudah.


Kita juga dapat mengubah nilai pendekatan sudut (w_a) menjadi spread
dan menampilkannya sebagai pecahan.


\>fracprint(sin(wa)^2)


    9/25

Hukum cosinus dalam trigonometri klasik diterjemahkan menjadi hukum
yang disebut Cross Law.


Dalam hukum ini, a, b, dan c merupakan quadrance dari sisi-sisi
segitiga, sedangkan (s_a) merupakan spread pada sudut A. Sisi a,
seperti biasanya, merupakan sisi yang berhadapan dengan sudut A.


Hukum ini telah diimplementasikan dalam file geometry.e yang telah
kita muat ke dalam Euler.


\>$crosslaw(aa,bb,cc,saa)


$$\left[ \left({\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left(
 {\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left({\it bb}-{\it aa}+
 \frac{5}{3\,\sqrt{2}}\right)^2 \right] =\left[ \frac{14\,{\it bb}\,
 \left(1-{\it saa}\right)}{3} , \frac{14\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} , \frac{5\,2^{\frac{3}{2}}\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} \right] $$Dalam contoh kita, hasilnya adalah:


\>$crosslaw(a,b,c,sa)


$$1024=1024$$Mari kita gunakan Cross Law untuk menentukan spread pada sudut A.


Caranya adalah dengan memasukkan quadrance a, b, dan c ke dalam Cross
Law, kemudian menyelesaikan persamaan tersebut terhadap variabel
spread yang belum diketahui, yaitu sa.


Kita sebenarnya dapat melakukannya secara manual dengan mudah, tetapi
di sini saya menggunakan Maxima. Tentu saja, kita memperoleh hasil
yang sama seperti sebelumnya.


\>$crosslaw(a,b,c,x), $solve(%,x)


$$1024=1600\,\left(1-x\right)$$$$\left[ x=\frac{9}{25} \right] $$Kita sudah mengetahui hasil tersebut. Definisi spread merupakan kasus
khusus dari Cross Law.


Kita juga dapat menyelesaikan persamaan ini untuk nilai umum a, b, dan
c. Hasilnya adalah sebuah rumus yang dapat digunakan untuk menghitung
spread suatu sudut segitiga berdasarkan quadrance ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


$$\left[ \left[ \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,
 {\it aa}-84\right)\,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , 
 \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,{\it aa}-84\right)
 \,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , \frac{15\,2^{\frac{
 5}{2}}\,{\it bb}\,x+18\,{\it bb}^2+\left(-36\,{\it aa}-15\,2^{\frac{
 3}{2}}\right)\,{\it bb}+18\,{\it aa}^2-15\,2^{\frac{3}{2}}\,{\it aa}
 +25}{18} \right] =0 \right] $$Kita dapat membuat sebuah fungsi dari hasil tersebut. Fungsi seperti
ini sebenarnya sudah tersedia dalam file geometry.e milik Euler.


\>$spread(a,b,c)


$$\frac{9}{25}$$Sebagai contoh, kita dapat menggunakannya untuk menghitung sudut
segitiga dengan panjang sisi:


Hasil perhitungannya berupa nilai rasional, sesuatu yang tidak mudah
diperoleh jika menggunakan trigonometri klasik.


\>$spread(a,a,4\*a/7)


$$\frac{6}{7}$$Berikut adalah besar sudut tersebut dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lain

Sekarang, mari kita mencoba contoh yang lebih lanjut.


Kita menentukan tiga titik sudut sebuah segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasApkom7_Hasan25030630097-073.png](images/TugasApkom7_Hasan25030630097-073.png)

Dengan menggunakan teorema Pythagoras, kita dapat menghitung jarak
antara dua titik dengan mudah. 


Pertama, saya menggunakan fungsi distance dari file geometri Euler.
Fungsi distance menggunakan geometri klasik.


\>$distance(A,B)


$$\sqrt{10}$$Euler juga memiliki fungsi untuk menghitung quadrance antara dua
titik.


Pada contoh berikut, karena c + b tidak sama dengan a, segitiga
tersebut bukan segitiga siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


$$10$$$$5$$$$17$$Pertama, mari kita menghitung sudut menggunakan metode tradisional.
Fungsi computeAngle menggunakan metode biasa yang didasarkan pada
hasil kali titik atau dot product dari dua vektor.


Hasilnya berupa pendekatan bilangan desimal.


\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)$$    32.4711922908

Dengan menggunakan kertas dan pensil, kita dapat melakukan hal yang
sama menggunakan Cross Law.


Kita memasukkan nilai quadrance a, b, dan c ke dalam Cross Law,
kemudian menyelesaikannya terhadap x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


$$4=200\,\left(1-x\right)$$$$\left[ x=\frac{49}{50} \right] $$Itulah yang dilakukan oleh fungsi spread yang telah didefinisikan
dalam file geometry.e.


\>sb &= spread(b,a,c); $sb


$$\frac{49}{170}$$Maxima juga memperoleh hasil yang sama menggunakan trigonometri biasa
jika kita memaksanya melakukan perhitungan tersebut.


 Maxima dapat menyederhanakan bentuk (\sin(\arccos(\ldots))) menjadi
hasil pecahan. Kebanyakan siswa mungkin tidak dapat melakukan
penyederhanaan tersebut dengan mudah.


\>$sin(computeAngle(A,B,C))^2


$$\frac{49}{170}$$Setelah kita mengetahui spread pada sudut B, kita dapat menghitung
tinggi (h_a) pada sisi a. Ingat bahwa berdasarkan definisinya:


by definition.


\>ha &= c\*sb; $ha


$$\frac{49}{17}$$Gambar berikut dibuat menggunakan program geometri C.a.R., yang dapat
menggambarkan quadrance dan spread.


image: (20) Rational_Geometry_CaR.png


Berdasarkan definisi, panjang tinggi (h_a) merupakan akar kuadrat dari
quadrance-nya.


\>$sqrt(ha)


$$\frac{7}{\sqrt{17}}$$Sekarang kita dapat menghitung luas segitiga. Jangan lupa bahwa kita
sedang menggunakan quadrance!


\>$sqrt(ha)\*sqrt(a)/2


$$\frac{7}{2}$$Rumus determinan yang biasa juga menghasilkan nilai yang sama.


\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$## Rumus Heron

Sekarang, mari kita selesaikan permasalahan ini secara umum.


\>&remvalue(a,b,c,sb,ha);


Pertama, kita menghitung spread pada sudut B untuk segitiga dengan
sisi-sisi a, b, dan c.


 Kemudian, kita menghitung kuadrat luasnya (yang dapat disebut sebagai
quadrea), menyederhanakannya menggunakan Maxima, dan memperoleh rumus
Heron yang terkenal.


Harus diakui bahwa perhitungan ini cukup sulit jika dilakukan hanya
menggunakan kertas dan pensil.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


$$\frac{-c^4-\left(-2\,b^2-2\,a^2\right)\,c^2-b^4+2\,a^2\,b^2-a^4}{4
 \,a^2\,c^2}$$$$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,
 \left(c+b+a\right)}{16}$$## Aturan Triple Spread

Kelemahan dari spread adalah bahwa spread tidak lagi dapat dijumlahkan
secara sederhana seperti sudut.


Namun, ketiga spread pada suatu segitiga memenuhi aturan yang disebut
Triple Spread Rule atau Aturan Triple Spread.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+
 {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$Aturan ini berlaku untuk sembarang tiga sudut yang jumlahnya 180°.


Since the spreads of


Karena spread dari sudut (\alpha) dan sudut (180^\circ-\alpha) adalah
sama, aturan Triple Spread juga tetap berlaku dalam kondisi tersebut.


Selain itu, karena spread dari sudut negatif sama dengan spread dari
sudut positifnya, aturan Triple Spread juga berlaku ketika:


Sebagai contoh, kita dapat menghitung spread dari sudut 60°. Nilainya
adalah 3/4. 


Namun, persamaan tersebut juga memiliki solusi kedua, yaitu ketika
semua spread bernilai 0.


\>$solve(triplespread(x,x,x),x)


$$\left[ x=\frac{3}{4} , x=0 \right] $$Spread dari sudut 90° jelas bernilai 1.


Jika dua sudut berjumlah 90°, spread keduanya memenuhi persamaan
Triple Spread dengan nilai a, b, dan 1.


Melalui perhitungan berikut, kita memperoleh hubungan a + b = 1.


\>$triplespread(x,y,1), $solve(%,x)


$$\left(y+x+1\right)^2=2\,\left(y^2+x^2+1\right)+4\,x\,y$$$$\left[ x=1-y \right] $$Karena spread dari sudut (180^\circ-t) sama dengan spread dari sudut
t, rumus Triple Spread juga berlaku jika salah satu sudut merupakan
jumlah atau selisih dari dua sudut lainnya.


Dengan demikian, kita dapat mencari spread dari sudut ganda.


Perhatikan bahwa terdapat dua solusi lagi. Kita kemudian menjadikannya
sebuah fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$    
                                - 4 (a - 1) a
    

## Garis Bagi Sudut

Berikut adalah situasi yang sudah kita kenal sebelumnya.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasApkom7_Hasan25030630097-094.png](images/TugasApkom7_Hasan25030630097-094.png)

Mari kita menghitung panjang garis bagi sudut di titik A. Namun, kita
ingin memperoleh rumus umum berdasarkan a, b, dan c.


\>&remvalue(a,b,c);


Pertama, kita menghitung spread dari sudut yang dibagi dua di titik A
dengan menggunakan rumus Triple Spread.


Masalah dari rumus ini muncul kembali. Terdapat dua solusi, sehingga
kita harus memilih solusi yang benar.


Solusi lainnya mengacu pada sudut bagi dari (180^\circ-w_a).


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


$$\left(2\,x+\frac{a}{b+a}\right)^2=2\,\left(2\,x^2+\frac{a^2}{\left(
 b+a\right)^2}\right)+\frac{4\,a\,x^2}{b+a}$$$$\left[ x=\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} , x=\frac{
 \sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} \right] $$$$\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a}$$Mari kita periksa hasilnya untuk segitiga siku-siku dengan
perbandingan sisi Mesir.


\>$sa2 with [a=3^2,b=4^2]


$$\frac{1}{10}$$Kita dapat menampilkan sudut tersebut di Euler setelah mengubah spread
menjadi radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P merupakan titik potong garis bagi sudut dengan sumbu y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


![images/TugasApkom7_Hasan25030630097-099.png](images/TugasApkom7_Hasan25030630097-099.png)

Mari kita periksa sudut-sudut pada contoh khusus ini.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang kita menghitung panjang garis bagi sudut AP.


Kita menggunakan aturan sinus pada segitiga APC. Aturan ini menyatakan
bahwa:


Aturan ini berlaku untuk setiap segitiga.


Jika persamaan tersebut dikuadratkan, kita memperoleh aturan yang
disebut Spread Law atau Hukum Spread.


Dalam hukum tersebut, a, b, dan c menyatakan quadrance.


Since the spread CPA is 1-sa2, we get from it bisa/1=b/(1-sa2) and can
compute bisa (quadrance of the angle bisector).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


$$\frac{2\,b\,\left(b+a\right)}{\sqrt{b}\,\sqrt{b+a}+b+a}$$Mari kita periksa rumus tersebut menggunakan nilai-nilai pada segitiga
Mesir.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Kita juga dapat menghitung titik P menggunakan rumus spread.


\>py&=factor(ratsimp(sa2\*bisa)); $py


$$-\frac{b\,\left(\sqrt{b}\,\sqrt{b+a}-b-a\right)}{\sqrt{b}\,\sqrt{b+
 a}+b+a}$$Nilainya sama dengan hasil yang kita peroleh menggunakan rumus
trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Tali Busur



Perhatikan situasi berikut.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


![images/TugasApkom7_Hasan25030630097-102.png](images/TugasApkom7_Hasan25030630097-102.png)

Kita dapat menggunakan Maxima untuk menyelesaikan persamaan Triple
Spread terhadap sudut-sudut di pusat O untuk memperoleh r.


Dengan demikian, kita mendapatkan rumus untuk kuadrat jari-jari
lingkaran luar berdasarkan quadrance sisi-sisinya.


Kali ini Maxima menghasilkan beberapa akar kompleks yang dapat kita
abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


$$-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2}$$Kita dapat menjadikannya sebagai fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasilnya untuk titik-titik A, B, dan C.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang bernilai 1.


\>periradius(a,b,c)


    1

Faktanya, spread CBA hanya bergantung pada b dan c. Inilah yang
disebut Chord Angle Theorem atau Teorema Sudut Tali Busur.


\>$spread(b,a,c)\*rabc | ratsimp


$$\frac{b}{4}$$Sebenarnya, spread tersebut adalah:




b/(4r), 


Kita melihat bahwa sudut tali busur dari tali busur b adalah setengah
dari sudut pusatnya.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


$$0$$# Contoh 6: Jarak Minimal pada Bidang

## Preliminary remark

Fungsi yang memberikan jarak AM kepada setiap titik M pada bidang,
dengan A sebagai titik tetap, memiliki garis-garis level yang cukup
sederhana, yaitu lingkaran-lingkaran yang berpusat di A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="If you see ellipses, please set your window square"):


![images/TugasApkom7_Hasan25030630097-106.png](images/TugasApkom7_Hasan25030630097-106.png)

Grafiknya juga cukup sederhana, yaitu bagian atas dari sebuah kerucut.


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/TugasApkom7_Hasan25030630097-107.png](images/TugasApkom7_Hasan25030630097-107.png)

Tentu saja, nilai minimum 0 dicapai di titik A.


## Dua Titik

Sekarang kita melihat fungsi MA + MB, dengan A dan B sebagai dua titik
tetap.


Merupakan fakta yang sudah dikenal bahwa kurva-kurva levelnya
berbentuk elips dengan titik fokus A dan B.


Pengecualiannya adalah nilai minimum AB, yang memiliki nilai konstan
pada ruas garis [AB].


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


![images/TugasApkom7_Hasan25030630097-108.png](images/TugasApkom7_Hasan25030630097-108.png)

Grafik tiga dimensinya lebih menarik.


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


![images/TugasApkom7_Hasan25030630097-109.png](images/TugasApkom7_Hasan25030630097-109.png)

Pembatasan fungsi pada garis AB lebih terkenal.


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


![images/TugasApkom7_Hasan25030630097-110.png](images/TugasApkom7_Hasan25030630097-110.png)

## Tiga Titik

Sekarang permasalahannya menjadi lebih rumit.


Tidak banyak orang mengetahui bahwa fungsi MA + MB + MC mencapai nilai
minimum pada satu titik di bidang. Namun, menentukan titik tersebut
tidaklah sederhana.


1. Jika salah satu sudut segitiga ABC lebih dari 120°, misalnya sudut
A, maka nilai minimum dicapai tepat di titik tersebut.


Dengan kata lain, titik minimumnya adalah A dan nilai minimumnya
adalah AB + AC.


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;


![images/TugasApkom7_Hasan25030630097-111.png](images/TugasApkom7_Hasan25030630097-111.png)

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="The minimum is on A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasApkom7_Hasan25030630097-112.png](images/TugasApkom7_Hasan25030630097-112.png)

2. Namun, jika semua sudut segitiga ABC kurang dari 120°, nilai
minimum berada pada suatu titik F di bagian dalam segitiga.


Titik F merupakan satu-satunya titik yang melihat ketiga sisi segitiga
ABC dengan sudut yang sama, yaitu masing-masing 120°.


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/TugasApkom7_Hasan25030630097-113.png](images/TugasApkom7_Hasan25030630097-113.png)

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="The Fermat point");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasApkom7_Hasan25030630097-114.png](images/TugasApkom7_Hasan25030630097-114.png)

Merupakan kegiatan yang menarik untuk membuat ulang gambar di atas
menggunakan perangkat lunak geometri. Sebagai contoh, saya mengetahui
sebuah perangkat lunak yang ditulis menggunakan Java dan memiliki
perintah untuk membuat garis-garis kontur.


Semua hal di atas telah ditemukan oleh seorang hakim Prancis bernama
Pierre de Fermat.


Ia menulis surat kepada beberapa orang yang memiliki minat terhadap
matematika, seperti seorang pendeta bernama Marin Mersenne dan Blaise
Pascal, yang bekerja di bidang perpajakan.


Oleh karena itu, satu-satunya titik F yang membuat jumlah FA + FB + FC
menjadi minimum disebut Titik Fermat dari segitiga.


Namun, tampaknya beberapa tahun sebelum Fermat menemukannya, seorang
ilmuwan Italia bernama Torricelli telah menemukan titik tersebut
terlebih dahulu.


Bagaimanapun, tradisi matematika menggunakan huruf F untuk menyatakan
titik ini.


## Empat Titik

Langkah berikutnya adalah menambahkan titik keempat D dan mencoba
meminimalkan jumlah:


[A+MB+MC+MD]


Misalnya, bayangkan bahwa Anda adalah seorang operator televisi kabel
dan ingin menentukan lokasi untuk memasang antena agar dapat
menjangkau empat desa dengan menggunakan panjang kabel sesedikit
mungkin.


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):


![images/TugasApkom7_Hasan25030630097-115.png](images/TugasApkom7_Hasan25030630097-115.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


![images/TugasApkom7_Hasan25030630097-116.png](images/TugasApkom7_Hasan25030630097-116.png)

Ternyata, masih terdapat sebuah nilai minimum dan titik tersebut tidak
berada pada salah satu titik sudut A, B, C, maupun D.


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Tampaknya, dalam kasus ini koordinat titik optimal merupakan bilangan
rasional atau mendekati bilangan rasional.


Sekarang, ABCD merupakan sebuah persegi. Kita memperkirakan bahwa
titik optimalnya akan berada di pusat persegi ABCD.


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):


![images/TugasApkom7_Hasan25030630097-117.png](images/TugasApkom7_Hasan25030630097-117.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


![images/TugasApkom7_Hasan25030630097-118.png](images/TugasApkom7_Hasan25030630097-118.png)

# Contoh 7: Bola Dandelin dengan Povray

Kamu dapat menjalankan demonstrasi ini jika sudah menginstal Povray
dan memiliki file pvengine.exe di dalam jalur program (program path).


Pertama, kita menghitung jari-jari kedua bola.


Jika melihat gambar di bawah, kita membutuhkan dua lingkaran yang
masing-masing menyinggung dua garis pembentuk kerucut, serta satu
garis yang membentuk bidang pemotong kerucut.


Untuk melakukan hal ini, kita menggunakan file geometry.e dari Euler.


\>load geometry;


Pertama, kita tentukan dua garis yang membentuk kerucut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Kemudian, kita tentukan garis ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

Selanjutnya, kita gambarkan semua garis yang telah dibuat.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/TugasApkom7_Hasan25030630097-119.png](images/TugasApkom7_Hasan25030630097-119.png)

Sekarang, kita ambil sebuah titik umum pada sumbu-y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jarak titik tersebut ke garis g1.


\>d1 &= distance(P,projectToLine(P,g1)); $d1


$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a
 ^2+1\right)^2}}$$Hitung jaraknya ke garis g.


\>d &= distance(P,projectToLine(P,g)); $d


$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{
 25}}$$Selanjutnya, kita mencari pusat kedua lingkaran ketika jarak-jarak
tersebut sama.


\>sol &= solve(d1^2=d^2,u); $sol


$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=
 \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$Terdapat dua solusi.


Kita menghitung nilai dari solusi simbolis tersebut, kemudian
menentukan kedua pusat lingkaran beserta jarak masing-masing.


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Gambarkan kedua lingkaran pada gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


![images/TugasApkom7_Hasan25030630097-123.png](images/TugasApkom7_Hasan25030630097-123.png)

## Menggambar dengan Povray

Selanjutnya, kita menggambarkan semuanya menggunakan Povray.


Perhatikan bahwa jika kamu mengubah salah satu perintah dalam
rangkaian perintah Povray berikut, jalankan kembali seluruh perintah
dengan menekan Shift + Return.


Pertama, kita memuat fungsi-fungsi Povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Kita mengatur tampilan adegan (scene) sesuai kebutuhan.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Selanjutnya, kita menuliskan kedua bola ke dalam file Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Kemudian, kita membuat kerucut dengan tampilan transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kita membuat sebuah bidang yang dibatasi oleh kerucut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang, kita membuat dua titik pada lingkaran, yaitu titik tempat
bola menyinggung kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian, kita membuat dua titik tempat bola menyinggung bidang. Kedua
titik ini merupakan fokus dari elips.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya, kita menghitung titik potong garis P1P2 dengan bidang.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita menghubungkan titik-titik tersebut dengan ruas garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang, kita membuat pita berwarna abu-abu pada bagian tempat bola
menyinggung kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Jalankan program Povray.


\>povend();


![images/TugasApkom7_Hasan25030630097-124.png](images/TugasApkom7_Hasan25030630097-124.png)

Untuk mendapatkan tampilan anaglif dari gambar ini, kita perlu
memasukkan semuanya ke dalam sebuah fungsi scene. Fungsi ini akan
digunakan dua kali pada tahap berikutnya.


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
Kamu memerlukan kacamata merah-sian (red/cyan glasses) untuk menikmati
efek tampilan berikut.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


![images/TugasApkom7_Hasan25030630097-125.png](images/TugasApkom7_Hasan25030630097-125.png)

# Contoh 8: Geometri Bumi

Dalam notebook ini, kita akan melakukan beberapa perhitungan pada
permukaan bola.


Fungsi-fungsi yang diperlukan terdapat dalam file spherical.e di
folder contoh (examples). Kita harus memuat file tersebut terlebih
dahulu.


\>load "spherical.e";


Untuk memasukkan posisi geografis, kita menggunakan sebuah vektor
dengan dua koordinat dalam satuan radian. Nilai negatif menunjukkan
arah selatan dan barat.


Berikut adalah koordinat Kampus FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Kita dapat menampilkan posisi ini menggunakan sposprint (spherical
position print).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Selanjutnya, kita tambahkan dua kota lainnya, yaitu Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama, kita menghitung vektor dari satu lokasi ke lokasi lainnya
pada sebuah bola ideal. Vektor ini berbentuk [arah, jarak] dalam
satuan radian.


Untuk menghitung jarak pada permukaan Bumi, kita mengalikan jarak
tersebut dengan jari-jari Bumi pada garis lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Hasil ini merupakan pendekatan yang cukup baik.


Fungsi-fungsi berikut menggunakan pendekatan yang lebih akurat. Untuk
jarak yang relatif pendek seperti ini, hasilnya hampir sama.


\>esdist(FMIPA,Semarang)-\>" km" // perkiraan jarak FMIPA-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak FMIPA-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(FMIPA,Semarang)-&gt;" km" // perkiraan jarak FMIPA-Semaran ...
                                 ^

Terdapat fungsi untuk menentukan arah dengan memperhitungkan bentuk
elips Bumi. Sekali lagi, kita menampilkan hasilnya dalam format yang
lebih rinci.


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut sebuah segitiga pada permukaan bola lebih besar dari
180°.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Hal ini dapat digunakan untuk menghitung luas segitiga.


Catatan: Untuk segitiga berukuran kecil, perhitungan ini kurang akurat
karena adanya kesalahan pengurangan pada operasi asum-pi.


\>(asum-pi)\*rearth(48°)^2-\>" km^2" // perkiraan luas segitiga FMIPA-Solo-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan luas segitiga FMIPA-Solo-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    (asum-pi)*rearth(48°)^2-&gt;" km^2" // perkiraan luas segitiga FM ...
                                    ^

Terdapat fungsi khusus untuk menghitung luas segitiga. Fungsi ini
menggunakan garis lintang rata-rata segitiga untuk menghitung
jari-jari Bumi serta memperhitungkan kesalahan pembulatan pada
segitiga yang sangat kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor pada suatu posisi geografis.


Sebuah vektor berisi arah dan jarak, keduanya dalam satuan radian.
Untuk mendapatkan vektor, kita menggunakan fungsi svector. Untuk
menambahkan vektor ke suatu posisi, kita menggunakan fungsi
saddvector.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi tersebut mengasumsikan Bumi berbentuk bola ideal.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Sekarang, kita beralih ke contoh yang lebih besar, yaitu jarak antara
Tugu Jogja dan Monas Jakarta. Koordinat kedua lokasi ini diperoleh
menggunakan Google Earth.


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jarak antara kedua lokasi tersebut adalah 429,66
km. Kita mendapatkan perkiraan yang cukup baik.


\>esdist(Tugu,Monas)-\>" km" // perkiraan jarak Tugu Jogja - Monas Jakarta


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak Tugu Jogja - Monas Jakarta (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(Tugu,Monas)-&gt;" km" // perkiraan jarak Tugu Jogja - Mona ...
                             ^

Arah yang diperoleh juga sama dengan arah yang dihitung oleh Google
Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Namun, kita tidak lagi mendapatkan posisi tujuan yang benar-benar
tepat jika kita menambahkan arah dan jarak tersebut ke posisi awal.


Hal ini terjadi karena kita tidak menghitung fungsi invers secara
tepat, melainkan menggunakan pendekatan jari-jari Bumi sepanjang jalur
perjalanan.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

The error is not large, however.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja, kita tidak dapat berlayar dengan arah kompas yang sama
dari satu tujuan ke tujuan lainnya jika ingin menempuh jalur
terpendek.


Bayangkan kamu terbang ke arah timur laut (NE) dari sembarang titik di
Bumi. Jika terus mengikuti arah tersebut, kamu akan bergerak melingkar
menuju Kutub Utara.


Lingkaran besar (great circles) tidak mengikuti arah kompas yang
konstan!


Perhitungan berikut menunjukkan bahwa kita akan melenceng jauh dari
tujuan yang sebenarnya jika menggunakan arah yang sama sepanjang
perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang, kita menambahkan jarak sebanyak 10 kali, dengan
masing-masing langkah sebesar sepersepuluh dari total jarak. Kita
menggunakan arah menuju Monas yang diperoleh dari posisi Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya ternyata cukup jauh dari tujuan.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, kita mengambil dua titik di Bumi yang berada pada
garis lintang yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Jalur terpendek dari P1 ke P2 bukanlah mengikuti lingkaran garis
lintang 30°, melainkan jalur yang dimulai sekitar 10° lebih ke utara
dari titik P1.


\>sdegprint(esdir(P1,P2))


         79.69°

But, if we follow this compass reading, we will spiral to the north
pole! So we must adjust our heading along the way. For rough purposes,
we adjust it at 1/10 of the total distance.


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

Namun, jika kita terus mengikuti arah kompas tersebut, kita akan
bergerak melingkar menuju Kutub Utara!


Oleh karena itu, kita harus menyesuaikan arah perjalanan selama
perjalanan berlangsung. Untuk mendapatkan perkiraan sederhana, kita
menyesuaikan arah setiap menempuh sepersepuluh dari total jarak.


\>skmprint(esdist(p,P2))


         0.203km

Jarak yang diperoleh belum sepenuhnya tepat karena akan muncul sedikit
kesalahan jika kita mengikuti arah yang sama terlalu lama.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk keperluan navigasi, kita dapat memperoleh serangkaian posisi GPS
sepanjang lingkaran besar menuju Monas menggunakan fungsi navigate.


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

Selanjutnya, kita membuat sebuah fungsi untuk menggambarkan Bumi,
kedua posisi, serta posisi-posisi di antara keduanya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Sekarang, tampilkan semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


![images/TugasApkom7_Hasan25030630097-126.png](images/TugasApkom7_Hasan25030630097-126.png)

Atau, gunakan plot3d untuk mendapatkan tampilan anaglif. Tampilan ini
terlihat sangat bagus jika menggunakan kacamata merah-sian.


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


![images/TugasApkom7_Hasan25030630097-127.png](images/TugasApkom7_Hasan25030630097-127.png)

# Latihan 2: Menggambar Parabola melalui Tiga Titik 

Tujuan:


Menggambar sebuah parabola yang melalui tiga titik yang telah
diketahui dengan menentukan persamaan parabolanya terlebih dahulu.


Langkah-langkah Penyelesaian:


Misalkan persamaan umum parabola adalah:


[y=ax^2+bx+c]


Diketahui tiga titik:


(A(0,1))


(B(1,3))


(C(2,7))


1. Substitusikan ketiga titik ke persamaan parabola.


Untuk titik A(0,1):


[y=a(0)^2+b(0)+c]


[c=1]


Untuk titik B(1,3):


[3=a(1)^2+b(1)+c]


[a+b+c=3]


Untuk titik C(2,7):


[7=a(2)^2+b(2)+c]


[4a+2b+c=7]


2. Selesaikan sistem persamaan linear (SPL).


Diperoleh tiga persamaan:


[begin{cases}


=1\


+b+c=3\


a+2b+c=7


end{cases}


Substitusikan (c=1):


[


begin{cases}


+b=2\


a+2b=6


end{cases}


Dari persamaan tersebut diperoleh:


[


=1,\quad b=1,\quad c=1


3. Tentukan persamaan parabola.


Masukkan nilai (a), (b), dan (c) ke persamaan umum:


[


=ax^2+bx+c


Sehingga diperoleh:


[


boxed{y=x^2+x+1}


4. Menggambar parabola menggunakan Euler/Maxima.


Masukkan kode berikut untuk menggambarkan ketiga titik dan parabola
yang telah diperoleh.


\>setPlotRange(-1,3,0,9);

\>A=[0,1];

\>B=[1,3];

\>C=[2,7];

\>plotPoint(A,"A");

\>plotPoint(B,"B");

\>plotPoint(C,"C");

\>P1=[-1,1];

\>P2=[0,1];

\>P3=[1,3];

\>P4=[2,7];

\>P5=[3,13];

\>plotSegment(P1,P2,"");

\>plotSegment(P2,P3,"");

\>plotSegment(P3,P4,"");

\>plotSegment(P4,P5,"");


