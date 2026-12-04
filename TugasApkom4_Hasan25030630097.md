# Menggambar Grafik 2D dengan EMT
Notebook ini menjelaskan tentang cara menggambar berbagaikurva dan
grafik 2D dengan software EMT. EMT menyediakan fungsi plot2d() untuk
menggambar berbagai kurva dan grafik dua dimensi (2D).


## Plot Dasar (Basic Plots)

Terdapat beberapa fungsi dasar untuk menggambar grafik.


Ada koordinat layar (screen coordinates), yang selalu memiliki rentang
0 sampai 1024 pada setiap sumbu. Rentang ini tetap sama, baik layar
berbentuk persegi maupun tidak.


Selain itu, terdapat koordinat plot (plot coordinates), yang dapat
diatur menggunakan setplot().


Pemetaan antara kedua jenis koordinat tersebut bergantung pada jendela
plot yang sedang digunakan.


Sebagai contoh, fungsi shrinkwindow() secara default menyisakan ruang
untuk label sumbu dan judul plot.


Pada contoh berikut, kita menggambar beberapa garis acak dengan
berbagai warna. Untuk mengetahui lebih lanjut tentang fungsi-fungsi
tersebut, pelajari fungsi inti EMT (core functions of EMT).


\>clg; // clear screen

\>window(0,0,1024,1024); // use all of the window

\>setplot(0,1,0,1); // set plot coordinates

\>hold on; // start overwrite mode

\>n=100; X=random(n,2); Y=random(n,2);  // get random points

\>colors=rgb(random(n),random(n),random(n)); // get random colors

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot

\>hold off; // end overwrite mode

\>insimg; // insert to notebook


![images/TugasApkom4_Hasan25030630097-001.png](images/TugasApkom4_Hasan25030630097-001.png)

\>reset;


Perintah hold diperlukan untuk mempertahankan gambar grafik karena
perintah plot() akan menghapus jendela plot sebelumnya.


Untuk menghapus semua yang telah kita lakukan, kita menggunakan
perintah reset().


Untuk menampilkan gambar hasil plot di layar notebook, perintah
plot2d() dapat diakhiri dengan titik dua (:). Cara lain adalah
perintah plot2d() diakhiri dengan titik koma (;), kemudian menggunakan
perintah insimg() untuk menampilkan gambar hasil plot.


Sebagai contoh lainnya, kita menggambar sebuah plot sebagai sisipan
(inset) di dalam plot lainnya.


Hal ini dilakukan dengan mendefinisikan jendela plot yang lebih kecil.


Perhatikan bahwa jendela ini tidak menyediakan ruang untuk label sumbu
di luar area plot. Oleh karena itu, kita perlu menambahkan margin
sesuai kebutuhan.


Perhatikan juga bahwa kita menyimpan dan mengembalikan jendela secara
keseluruhan, serta mempertahankan plot yang sedang aktif ketika
menggambar plot sisipan.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/TugasApkom4_Hasan25030630097-002.png](images/TugasApkom4_Hasan25030630097-002.png)

\>hold off;

\>window(ow);


Beberapa gambar dalam satu plot dapat dibuat dengan cara yang sama.


EMT menyediakan fungsi utilitas figure() untuk keperluan tersebut.


## Aspek Plot (Plot Aspect)

Secara default, plot menggunakan jendela berbentuk persegi.


Kamu dapat mengubahnya menggunakan fungsi aspect().


Jangan lupa untuk mengatur ulang aspek tersebut setelahnya.


Kamu juga dapat mengubah pengaturan default ini melalui menu "Set
Aspect". Kamu dapat menentukan rasio aspek tertentu atau
menyesuaikannya dengan ukuran jendela grafik saat ini.


Namun, kamu juga dapat mengubahnya hanya untuk satu plot.


Untuk melakukannya, ukuran area plot saat ini akan diubah. Kemudian,
jendela diatur agar label-label memiliki ruang yang cukup.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/TugasApkom4_Hasan25030630097-003.png](images/TugasApkom4_Hasan25030630097-003.png)

\>aspect();

\>reset;


Fungsi reset() mengembalikan pengaturan plot ke pengaturan default,
termasuk rasio aspek.


## Plot 2D dalam Euler (2D Plots in Euler)

EMT Math Toolbox menyediakan fungsi plot 2D, baik untuk data maupun
fungsi.


EMT menggunakan fungsi plot2d() untuk keperluan tersebut.


Fungsi ini dapat menggambar fungsi dan data.


Plot juga dapat dibuat menggunakan Maxima dengan Gnuplot atau
menggunakan Python dengan Math Plot Lib.


Euler dapat menggambar berbagai jenis plot 2D, yaitu:


- Ekspresi.


- Fungsi, variabel, atau kurva berparameter.


- Vektor yang berisi nilai-nilai x dan y.


- Kumpulan titik pada bidang.


- Kurva implisit dengan level atau daerah level.


- Fungsi kompleks.


Gaya plot mencakup berbagai jenis garis dan titik, diagram batang,
serta plot dengan arsiran.


## Plot Ekspresi atau Variabel

Satu ekspresi dalam variabel x (misalnya "4*x^2") atau nama suatu
fungsi (misalnya "f") akan menghasilkan grafik dari fungsi tersebut.


Berikut adalah contoh paling dasar. Contoh ini menggunakan rentang
default dan mengatur rentang nilai y yang sesuai dengan grafik fungsi.


Catatan: Jika kamu mengakhiri baris perintah dengan tanda titik dua
(:), plot akan dimasukkan ke dalam jendela teks. Jika tidak, tekan
tombol TAB untuk melihat plot apabila jendela plot tertutup oleh
jendela lain.


\>plot2d("x^2"):


![images/TugasApkom4_Hasan25030630097-004.png](images/TugasApkom4_Hasan25030630097-004.png)

\>aspect(1.5); plot2d("x^3-x"):


![images/TugasApkom4_Hasan25030630097-005.png](images/TugasApkom4_Hasan25030630097-005.png)

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 25 baris


![images/TugasApkom4_Hasan25030630097-006.png](images/TugasApkom4_Hasan25030630097-006.png)

Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya
gambar plot menggunakan sumbu X dengan rentang nilai dari -2 sampai
dengan 2. Untuk mengubah rentang nilai X dan Y, Anda dapat menambahkan
nilai-nilai batas X (dan Y) di belakang ekspresi yang digambar.


Rentang plot diatur menggunakan parameter berikut:


* 
a,b: rentang x (default: -2 sampai 2).

* 
c,d: rentang y (default: disesuaikan dengan nilai-nilai fungsi).

* 
r: sebagai alternatif, menentukan radius di sekitar pusat plot.

* 
cx,cy: koordinat pusat plot (default: 0,0).


\>plot2d("x^3-x",-1,2):


![images/TugasApkom4_Hasan25030630097-007.png](images/TugasApkom4_Hasan25030630097-007.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]


![images/TugasApkom4_Hasan25030630097-008.png](images/TugasApkom4_Hasan25030630097-008.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


![images/TugasApkom4_Hasan25030630097-009.png](images/TugasApkom4_Hasan25030630097-009.png)

Alternatif dari penggunaan tanda titik dua (:) adalah perintah
insimg(lines). Perintah ini menyisipkan plot dengan menggunakan
sejumlah baris teks yang telah ditentukan.


Pada bagian opsi, plot dapat diatur agar ditampilkan:


* 
Dalam jendela terpisah yang ukurannya dapat diubah.

* 
Dalam jendela notebook.


Gaya lainnya dapat diperoleh dengan menggunakan perintah plot
tertentu.


Dalam kondisi apa pun, tekan tombol TAB untuk melihat plot jika plot
tersebut tersembunyi.


Untuk membagi jendela menjadi beberapa plot, gunakan perintah
figure().


Pada contoh berikut, kita menggambar fungsi x^1 sampai x^4 ke dalam
empat bagian jendela.


Perintah figure(0) mengembalikan jendela ke pengaturan default.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


![images/TugasApkom4_Hasan25030630097-010.png](images/TugasApkom4_Hasan25030630097-010.png)

Dalam plot2d(), tersedia beberapa gaya alternatif yang dapat digunakan
melalui grid=x.


Untuk melihat berbagai gaya grid, kita menampilkannya dalam satu
gambar (lihat penjelasan perintah figure() di bawah).


Gaya grid=0 tidak disertakan. Gaya ini tidak menampilkan grid maupun
bingkai.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


![images/TugasApkom4_Hasan25030630097-011.png](images/TugasApkom4_Hasan25030630097-011.png)

Jika argumen dalam plot2d() berupa sebuah ekspresi yang diikuti oleh
empat angka, angka-angka tersebut menentukan rentang x dan y untuk
plot.


Sebagai alternatif, nilai a, b, c, dan d dapat ditentukan sebagai
parameter dengan penugasan, seperti a=... dan seterusnya.


Pada contoh berikut, kita mengubah gaya grid, menambahkan label, dan
menggunakan label vertikal untuk sumbu y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/TugasApkom4_Hasan25030630097-012.png](images/TugasApkom4_Hasan25030630097-012.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/TugasApkom4_Hasan25030630097-013.png](images/TugasApkom4_Hasan25030630097-013.png)

Gambar yang dihasilkan dengan menyisipkan plot ke dalam jendela teks
akan disimpan dalam direktori yang sama dengan notebook.


Secara default, gambar tersebut disimpan dalam subdirektori bernama
"images".


Gambar-gambar tersebut juga digunakan dalam proses ekspor ke HTML.


Kamu dapat memilih gambar apa pun, kemudian menyalinnya ke clipboard
dengan menekan Ctrl-C.


Tentu saja, kamu juga dapat mengekspor grafik yang sedang aktif
menggunakan fungsi-fungsi pada menu File.


Fungsi atau ekspresi dalam plot2d() dievaluasi secara adaptif.


Untuk meningkatkan kecepatan, kamu dapat menonaktifkan plot adaptif
menggunakan &lt;adaptive dan menentukan jumlah subinterval dengan n=....


Hal ini biasanya hanya diperlukan dalam kasus-kasus tertentu.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):


![images/TugasApkom4_Hasan25030630097-014.png](images/TugasApkom4_Hasan25030630097-014.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1):


![images/TugasApkom4_Hasan25030630097-015.png](images/TugasApkom4_Hasan25030630097-015.png)

Perhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0.


Fungsi plot2d() menangani kesalahan ini dan mulai menggambar plot
ketika fungsi tersebut sudah terdefinisi.


Hal ini berlaku untuk semua fungsi yang menghasilkan NAN di luar
daerah definisinya.


\>plot2d("log(x)",-0.1,2):


![images/TugasApkom4_Hasan25030630097-016.png](images/TugasApkom4_Hasan25030630097-016.png)

Parameter square=true (atau &gt;square) memilih rentang y secara otomatis
sehingga menghasilkan jendela plot berbentuk persegi.


Perhatikan bahwa secara default, Euler menggunakan area berbentuk
persegi di dalam jendela plot.


\>plot2d("x^3-x",\>square):


![images/TugasApkom4_Hasan25030630097-017.png](images/TugasApkom4_Hasan25030630097-017.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


![images/TugasApkom4_Hasan25030630097-018.png](images/TugasApkom4_Hasan25030630097-018.png)

Jika kamu membutuhkan ruang yang lebih besar untuk label sumbu y,
panggil shrinkwindow() dengan parameter yang lebih kecil. Sebagai
alternatif, atur nilai positif untuk parameter "smaller" dalam
plot2d().


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


![images/TugasApkom4_Hasan25030630097-019.png](images/TugasApkom4_Hasan25030630097-019.png)

Ekspresi simbolik juga dapat digunakan karena ekspresi tersebut
disimpan sebagai ekspresi string sederhana.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):


![images/TugasApkom4_Hasan25030630097-020.png](images/TugasApkom4_Hasan25030630097-020.png)

\>a:=5.6; expr &= exp(-a\*x^2)/a; // define expression

\>plot2d(expr,-2,2): // plot from -2 to 2


![images/TugasApkom4_Hasan25030630097-021.png](images/TugasApkom4_Hasan25030630097-021.png)

\>plot2d(expr,r=1,thickness=2): // plot in a square around (0,0)


![images/TugasApkom4_Hasan25030630097-022.png](images/TugasApkom4_Hasan25030630097-022.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // add another plot


![images/TugasApkom4_Hasan25030630097-023.png](images/TugasApkom4_Hasan25030630097-023.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot in rectangle


![images/TugasApkom4_Hasan25030630097-024.png](images/TugasApkom4_Hasan25030630097-024.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // keep plot square


![images/TugasApkom4_Hasan25030630097-025.png](images/TugasApkom4_Hasan25030630097-025.png)

\>plot2d("x^2",0,1,steps=1,color=red,n=10):


![images/TugasApkom4_Hasan25030630097-026.png](images/TugasApkom4_Hasan25030630097-026.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


![images/TugasApkom4_Hasan25030630097-027.png](images/TugasApkom4_Hasan25030630097-027.png)

## Fungsi dengan Satu Parameter (Functions in one Parameter)

Fungsi plotting yang paling penting untuk plot bidang adalah plot2d().


Fungsi ini diimplementasikan dalam bahasa Euler pada file "plot.e",
yang dimuat saat program pertama kali dijalankan.


Berikut beberapa contoh penggunaan fungsi.


Seperti fungsi EMT lainnya yang bekerja dengan fungsi atau ekspresi
lain, kita dapat memberikan parameter tambahan (selain x) kepada
fungsi tersebut. Parameter ini bukan variabel global.


Parameter tambahan dapat diberikan menggunakan parameter titik koma
(;) atau call collection.


\>function f(x,a) := x^2/a+a\*x^2-x; // define a function

\>a=0.3; plot2d("f",0,1;a): // plot with a=0.3


![images/TugasApkom4_Hasan25030630097-028.png](images/TugasApkom4_Hasan25030630097-028.png)

\>plot2d("f",0,1;0.4): // plot with a=0.4


![images/TugasApkom4_Hasan25030630097-029.png](images/TugasApkom4_Hasan25030630097-029.png)

\>plot2d({{"f",0.2}},0,1): // plot with a=0.2


![images/TugasApkom4_Hasan25030630097-030.png](images/TugasApkom4_Hasan25030630097-030.png)

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot with 0.1


![images/TugasApkom4_Hasan25030630097-031.png](images/TugasApkom4_Hasan25030630097-031.png)

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


![images/TugasApkom4_Hasan25030630097-032.png](images/TugasApkom4_Hasan25030630097-032.png)

Berikut adalah ringkasan fungsi yang dapat diterima:


* 
Ekspresi atau ekspresi simbolik dalam variabel x.

* 
Fungsi atau fungsi simbolik berdasarkan nama, seperti "f".

* 
Fungsi simbolik yang hanya menggunakan nama f.


Fungsi plot2d() juga menerima fungsi simbolik.


Untuk fungsi simbolik, kita cukup menggunakan namanya saja.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


![images/TugasApkom4_Hasan25030630097-033.png](images/TugasApkom4_Hasan25030630097-033.png)

Tentu saja, untuk ekspresi atau ekspresi simbolik, nama variabelnya
saja sudah cukup untuk menggambarkannya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):


![images/TugasApkom4_Hasan25030630097-034.png](images/TugasApkom4_Hasan25030630097-034.png)

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


![images/TugasApkom4_Hasan25030630097-035.png](images/TugasApkom4_Hasan25030630097-035.png)

Untuk gaya garis, tersedia beberapa pilihan berikut:


* 
style="...": Pilih salah satu dari "-", "–", "-.", ".", ".-.", atau
* "-.-".

* 
color: Mengatur warna.

* 
Penjelasan lebih lanjut terdapat di bawah.


thickness: Mengatur ketebalan garis. Nilai default-nya adalah 1.


Warna dapat dipilih dari warna default atau menggunakan warna RGB.


* 
0..15: Indeks warna default.

* 
Konstanta warna: white, black, red, green, blue, cyan, olive,
* lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue,
* lightorange, dan yellow.

* 
rgb(red,green,blue): Parameternya berupa bilangan real dalam
* interval [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/TugasApkom4_Hasan25030630097-036.png](images/TugasApkom4_Hasan25030630097-036.png)

Berikut adalah tampilan warna-warna yang telah ditentukan dalam EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


![images/TugasApkom4_Hasan25030630097-037.png](images/TugasApkom4_Hasan25030630097-037.png)

Namun, kamu juga dapat menggunakan warna apa pun.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


![images/TugasApkom4_Hasan25030630097-038.png](images/TugasApkom4_Hasan25030630097-038.png)

## Menggambar Beberapa Kurva pada bidang koordinat yang sama

Menggambar lebih dari satu fungsi (multiple functions) dalam satu
jendela dapat dilakukan dengan beberapa cara.


Salah satu caranya adalah menggunakan &gt;add pada beberapa pemanggilan
plot2d(), kecuali pada pemanggilan pertama.


Kita telah menggunakan fitur ini pada beberapa contoh sebelumnya.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/TugasApkom4_Hasan25030630097-039.png](images/TugasApkom4_Hasan25030630097-039.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/TugasApkom4_Hasan25030630097-040.png](images/TugasApkom4_Hasan25030630097-040.png)

Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


![images/TugasApkom4_Hasan25030630097-041.png](images/TugasApkom4_Hasan25030630097-041.png)

Kita menambahkan titik perpotongan dengan sebuah label (pada posisi
"cl" yang berarti center left atau tengah kiri).


Kemudian, kita menyisipkan hasilnya ke dalam notebook.


Kita juga menambahkan judul pada plot.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/TugasApkom4_Hasan25030630097-042.png](images/TugasApkom4_Hasan25030630097-042.png)

Pada contoh berikut, kita menggambar fungsi sinc(x)=sin(x)/x serta
pengembangan Taylor orde ke-8 dan orde ke-16.


Kita menghitung pengembangan tersebut menggunakan Maxima melalui
ekspresi simbolik.


Plot ini dibuat menggunakan perintah beberapa baris berikut, yang
berisi tiga pemanggilan plot2d().


Pemanggilan kedua dan ketiga menggunakan tanda &gt;add. Hal ini membuat
plot menggunakan rentang yang sama dengan plot sebelumnya.


Kita juga menambahkan kotak label yang menjelaskan fungsi-fungsi
tersebut.


\>$taylor(sin(x)/x,x,0,4)


$$\frac{x^4}{120}-\frac{x^2}{6}+1$$\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


![images/TugasApkom4_Hasan25030630097-044.png](images/TugasApkom4_Hasan25030630097-044.png)

Pada contoh berikut, kita membuat Polinomial Bernstein.


\>plot2d("(1-x)^10",0,1); // plot first function

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


![images/TugasApkom4_Hasan25030630097-045.png](images/TugasApkom4_Hasan25030630097-045.png)

Metode kedua menggunakan pasangan matriks nilai-nilai x dan matriks
nilai-nilai y yang memiliki ukuran sama.


Kita membuat sebuah matriks nilai yang berisi satu Polinomial
Bernstein pada setiap baris.


Untuk melakukannya, kita cukup menggunakan vektor kolom dari i.


Pelajari bagian pengantar tentang bahasa matriks untuk mengetahui
lebih banyak detail.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n is row vector, k is column vector

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y is a matrix then

\>plot2d(x,y):


![images/TugasApkom4_Hasan25030630097-046.png](images/TugasApkom4_Hasan25030630097-046.png)

Perhatikan bahwa parameter color dapat berupa sebuah vektor.


Dalam hal ini, setiap warna digunakan untuk setiap baris matriks.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/TugasApkom4_Hasan25030630097-047.png](images/TugasApkom4_Hasan25030630097-047.png)

Metode lainnya adalah menggunakan vektor ekspresi (string).


Dengan cara ini, kamu dapat menggunakan array warna, array gaya garis,
dan array ketebalan garis yang memiliki panjang sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 


![images/TugasApkom4_Hasan25030630097-048.png](images/TugasApkom4_Hasan25030630097-048.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vector of expressions


![images/TugasApkom4_Hasan25030630097-049.png](images/TugasApkom4_Hasan25030630097-049.png)

Kita dapat memperoleh vektor seperti itu dari Maxima menggunakan
makelist() dan mxm2str().


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // make list


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // get a vector of strings from the symbolic vector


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

\>plot2d(mxm2str(v),0,1): // plot functions


![images/TugasApkom4_Hasan25030630097-050.png](images/TugasApkom4_Hasan25030630097-050.png)

Alternatif lainnya adalah menggunakan bahasa matriks Euler.


Jika sebuah ekspresi menghasilkan matriks fungsi, dengan satu fungsi
pada setiap baris, semua fungsi tersebut akan digambar dalam satu
plot.


Untuk melakukannya, gunakan vektor parameter dalam bentuk vektor
kolom.


Jika ditambahkan array warna, setiap warna akan digunakan untuk setiap
baris plot.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/TugasApkom4_Hasan25030630097-051.png](images/TugasApkom4_Hasan25030630097-051.png)

Ekspresi dan fungsi satu baris dapat mengakses variabel global.


Jika kamu tidak dapat menggunakan variabel global, kamu perlu
menggunakan fungsi dengan parameter tambahan. Kemudian, berikan
parameter tersebut sebagai parameter titik koma (;).


Pastikan semua parameter yang diberikan melalui penugasan diletakkan
di bagian akhir perintah plot2d().


Pada contoh berikut, kita memberikan nilai a=5 kepada fungsi f, yang
akan kita gambar pada rentang -10 sampai 10.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/TugasApkom4_Hasan25030630097-052.png](images/TugasApkom4_Hasan25030630097-052.png)

Sebagai alternatif, gunakan sebuah collection yang berisi nama fungsi
dan semua parameter tambahannya.


Daftar khusus ini disebut call collections.


Cara ini merupakan metode yang lebih disarankan untuk memberikan
argumen kepada suatu fungsi yang digunakan sebagai argumen bagi fungsi
lainnya.


Pada contoh berikut, kita menggunakan perulangan untuk menggambar
beberapa fungsi.


Lihat tutorial tentang pemrograman untuk mempelajari perulangan.


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


![images/TugasApkom4_Hasan25030630097-053.png](images/TugasApkom4_Hasan25030630097-053.png)

Kita dapat memperoleh hasil yang sama dengan cara berikut menggunakan
bahasa matriks EMT.


Setiap baris dari matriks f(x,a) merupakan satu fungsi.


Selain itu, kita dapat mengatur warna untuk setiap baris matriks.


Klik dua kali pada fungsi getspectral() untuk melihat penjelasannya.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/TugasApkom4_Hasan25030630097-054.png](images/TugasApkom4_Hasan25030630097-054.png)

# Label Teks (Text Labels)

Dekorasi sederhana yang dapat ditambahkan adalah:


- Judul dengan title="...".


- Label sumbu x dan y dengan xl="..." dan yl="...".


- Label teks lainnya dengan label("...",x,y).


Perintah label() akan menggambar teks pada plot yang sedang aktif,
tepatnya pada koordinat plot (x,y).


Perintah ini juga dapat menerima argumen posisi.


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/TugasApkom4_Hasan25030630097-055.png](images/TugasApkom4_Hasan25030630097-055.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


![images/TugasApkom4_Hasan25030630097-056.png](images/TugasApkom4_Hasan25030630097-056.png)

Terdapat juga fungsi labelbox() yang dapat menampilkan fungsi dan
sebuah teks.


Fungsi ini menerima vektor string dan warna, dengan satu elemen untuk
setiap fungsi.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


![images/TugasApkom4_Hasan25030630097-057.png](images/TugasApkom4_Hasan25030630097-057.png)

Secara default, kotak label ditempatkan pada bagian kanan atas.


Namun, &gt;left akan menempatkannya pada bagian kiri atas.


Kamu dapat memindahkannya ke posisi mana pun yang diinginkan.


Posisi jangkar merupakan sudut kanan atas kotak.


Angka-angka yang digunakan merupakan pecahan dari ukuran jendela
grafik.


Lebar kotak akan diatur secara otomatis.


Untuk plot titik, labelbox() juga dapat digunakan.


Tambahkan parameter &gt;points atau sebuah vektor tanda, dengan satu
tanda untuk setiap label.


Pada contoh berikut, hanya terdapat satu fungsi.


Oleh karena itu, kita dapat menggunakan string biasa sebagai pengganti
vektor string.


Pada contoh ini, kita mengatur warna teks menjadi hitam


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


![images/TugasApkom4_Hasan25030630097-058.png](images/TugasApkom4_Hasan25030630097-058.png)

Gaya plot ini juga tersedia dalam fungsi statplot().


Seperti pada plot2d(), warna dapat diatur untuk setiap baris plot.


Terdapat juga plot khusus lainnya untuk keperluan statistik.


Lihat tutorial tentang statistik untuk mempelajarinya.


\>statplot(1:10,random(2,10),color=[red,blue]):


![images/TugasApkom4_Hasan25030630097-059.png](images/TugasApkom4_Hasan25030630097-059.png)

Fungsi lainnya yang memiliki fitur serupa adalah textbox().


Secara default, lebar kotak ditentukan berdasarkan baris teks yang
paling panjang.


Namun, lebarnya juga dapat diatur oleh pengguna.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


![images/TugasApkom4_Hasan25030630097-060.png](images/TugasApkom4_Hasan25030630097-060.png)

Label teks, judul, kotak label, dan teks lainnya dapat memuat string
Unicode.


Lihat bagian sintaks EMT untuk mengetahui lebih lanjut tentang string
Unicode.


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


![images/TugasApkom4_Hasan25030630097-061.png](images/TugasApkom4_Hasan25030630097-061.png)

Label pada sumbu x dan y dapat ditampilkan secara vertikal, begitu
juga dengan sumbunya.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


![images/TugasApkom4_Hasan25030630097-062.png](images/TugasApkom4_Hasan25030630097-062.png)

## LaTeX

Kamu juga dapat menggambar rumus LaTeX jika telah menginstal sistem
LaTeX.


Saya merekomendasikan MiKTeX.


Lokasi file program "latex" dan "dvipng" harus dimasukkan ke dalam
system path. Jika tidak, kamu harus mengatur LaTeX melalui menu
pengaturan.


Perhatikan bahwa proses penguraian LaTeX (parsing) membutuhkan waktu
yang cukup lama.


Jika kamu ingin menggunakan LaTeX dalam plot animasi, sebaiknya
panggil latex() satu kali sebelum perulangan (loop). Kemudian, gunakan
hasilnya berupa gambar dalam bentuk matriks RGB.


Pada plot berikut, kita menggunakan LaTeX untuk label sumbu x dan y,
sebuah label, kotak label, serta judul plot.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


![images/TugasApkom4_Hasan25030630097-063.png](images/TugasApkom4_Hasan25030630097-063.png)

Sering kali, kita menginginkan jarak antarbagian yang tidak seragam
(non-conformal spacing) dan label teks pada sumbu x.


Untuk melakukannya, kita dapat menggunakan xaxis() dan yaxis(),
seperti yang akan ditunjukkan nanti.


Cara termudah adalah membuat plot kosong dengan bingkai menggunakan
grid=4. Kemudian, tambahkan grid menggunakan ygrid() dan xgrid().


Pada contoh berikut, kita menggunakan tiga string LaTeX untuk label
pada sumbu x dengan xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


![images/TugasApkom4_Hasan25030630097-064.png](images/TugasApkom4_Hasan25030630097-064.png)

Tentu saja, fungsi juga dapat digunakan.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter "map" membantu agar fungsi dapat digunakan untuk vektor.


Untuk keperluan plot, parameter ini sebenarnya tidak diperlukan.


Namun, untuk menunjukkan bahwa vectorization berguna, kita menambahkan
beberapa titik penting pada plot, yaitu pada x=-1, x=0, dan x=1.


Pada plot berikut, kita juga memasukkan beberapa kode LaTeX.


Kita menggunakannya untuk dua label dan sebuah kotak teks.


Tentu saja, kamu hanya dapat menggunakan LaTeX jika telah
menginstalnya dengan benar.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


![images/TugasApkom4_Hasan25030630097-065.png](images/TugasApkom4_Hasan25030630097-065.png)

## Interaksi Pengguna (User Interaction)

Ketika menggambar suatu fungsi atau ekspresi, parameter &gt;user
memungkinkan pengguna untuk memperbesar, memperkecil, dan menggeser
plot menggunakan tombol panah atau mouse.


Pengguna dapat melakukan hal-hal berikut:


* 
Memperbesar atau memperkecil plot menggunakan tombol + atau -.

* 
Menggeser plot menggunakan tombol panah.

* 
Memilih jendela plot menggunakan mouse.

* 
Mengembalikan tampilan ke kondisi awal menggunakan tombol spasi.

* 
Keluar menggunakan tombol Enter.


Tombol spasi akan mengembalikan plot ke jendela plot semula.


Ketika menggambar data, tanda &gt;user hanya akan membuat program
menunggu penekanan tombol.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):


![images/TugasApkom4_Hasan25030630097-066.png](images/TugasApkom4_Hasan25030630097-066.png)

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


![images/TugasApkom4_Hasan25030630097-067.png](images/TugasApkom4_Hasan25030630097-067.png)

Contoh berikut menunjukkan cara interaksi pengguna yang lebih lanjut.


Lihat tutorial tentang pemrograman untuk mengetahui detailnya.


Fungsi bawaan mousedrag() menunggu peristiwa dari mouse atau keyboard.


Fungsi ini melaporkan kejadian seperti penekanan tombol mouse,
pergerakan mouse, pelepasan tombol mouse, dan penekanan tombol
keyboard.


Fungsi dragpoints() menggunakan fitur tersebut sehingga pengguna dapat
menggeser titik mana pun pada plot.


Pertama, kita membutuhkan sebuah fungsi plot.


Sebagai contoh, kita melakukan interpolasi pada lima titik menggunakan
polinomial.


Fungsi tersebut harus menggambar plot pada area plot yang tetap.


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter titik koma dalam plot2d(), yaitu d dan xp, yang
diteruskan ke proses evaluasi fungsi interpval().


Tanpa parameter tersebut, kita harus terlebih dahulu menulis fungsi
plotinterp() yang mengakses nilai-nilai tersebut secara global.


Sekarang, kita membuat beberapa nilai acak dan membiarkan pengguna
menggeser titik-titik tersebut.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/TugasApkom4_Hasan25030630097-068.png](images/TugasApkom4_Hasan25030630097-068.png)

Terdapat juga fungsi yang dapat menggambar fungsi lain berdasarkan
sebuah vektor parameter dan memungkinkan pengguna untuk mengatur
parameter tersebut.


Pertama, kita membutuhkan fungsi plot.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Selanjutnya, kita membutuhkan nama parameter, nilai awal, dan sebuah
matriks berukuran n×2 yang berisi rentang nilai.


Kita juga dapat menambahkan baris judul secara opsional.


Tersedia slider interaktif yang memungkinkan pengguna mengatur
nilai-nilai tersebut.


Fungsi dragvalues() menyediakan fitur ini.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


![images/TugasApkom4_Hasan25030630097-069.png](images/TugasApkom4_Hasan25030630097-069.png)

Nilai yang digeser juga dapat dibatasi agar hanya berupa bilangan
bulat.


Sebagai contoh, kita membuat fungsi plot yang menggambar polinomial
Taylor berderajat n untuk fungsi cosinus.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Sekarang, kita memungkinkan derajat n berubah dari 0 sampai 20 dengan
20 langkah.


Hasil dari dragvalues() digunakan untuk menggambar sketsa dengan nilai
n tersebut dan menyisipkan plot ke dalam notebook.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


![images/TugasApkom4_Hasan25030630097-070.png](images/TugasApkom4_Hasan25030630097-070.png)

Berikut adalah demonstrasi sederhana dari fungsi tersebut.


Pengguna dapat menggambar pada area jendela plot sehingga meninggalkan
jejak berupa titik-titik.


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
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


## Gaya Plot 2D (Styles of 2D Plots)

Secara default, EMT menghitung tanda skala sumbu (axis ticks) secara
otomatis dan menambahkan label pada setiap tanda skala.


Pengaturan ini dapat diubah menggunakan parameter grid.


Gaya default sumbu dan label juga dapat dimodifikasi.


Selain itu, label dan judul dapat ditambahkan secara manual.


Untuk mengembalikan gaya ke pengaturan default, gunakan reset().


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or axis

\> figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis

\> figure(3); plot2d("x^3-x",grid=2); ... // default ticks

\> figure(4); plot2d("x^3-x",grid=3); ... // x-y- axis with labels inside

\> figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels

\> figure(6); plot2d("x^3-x",grid=5); ... // default, but no margin

\> figure(7); plot2d("x^3-x",grid=6); ... // axes only

\> figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at axis

\> figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer ticks at axis

\> figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks inside

\> figure(11); plot2d("x^3-x",grid=10); ...// no ticks, axes only

\> figure(0):


![images/TugasApkom4_Hasan25030630097-071.png](images/TugasApkom4_Hasan25030630097-071.png)

Parameter &lt;frame menonaktifkan bingkai, sedangkan framecolor=blue
mengatur warna bingkai menjadi biru.


Jika kamu ingin menggunakan tanda skala sendiri, kamu dapat
menggunakan style=0, kemudian menambahkan semua elemen lainnya secara
terpisah.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid


![images/TugasApkom4_Hasan25030630097-072.png](images/TugasApkom4_Hasan25030630097-072.png)

Untuk judul plot dan label sumbu, perhatikan contoh berikut.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // set the text color to black

\>title(latex("y=e^x")); // title above the plot

\>xlabel(latex("x")); // "x" for x-axis

\>ylabel(latex("y"),\>vertical); // vertical "y" for y-axis

\>label(latex("(0,1)"),0,1,color=blue): // label a point


![images/TugasApkom4_Hasan25030630097-073.png](images/TugasApkom4_Hasan25030630097-073.png)

Sumbu juga dapat digambar secara terpisah menggunakan xaxis() dan
yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


![images/TugasApkom4_Hasan25030630097-074.png](images/TugasApkom4_Hasan25030630097-074.png)

Teks pada plot dapat diatur menggunakan label().


Pada contoh berikut, "lc" berarti lower center atau tengah bawah.


Parameter ini menentukan posisi label berdasarkan koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // compute point of minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there


![images/TugasApkom4_Hasan25030630097-075.png](images/TugasApkom4_Hasan25030630097-075.png)

Terdapat juga kotak teks.


\>plot2d(&f(x),-1,1,-2,2); // function

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // derivative

\>labelbox(["f","f'"],["-","--"],[black,red]): // label box


![images/TugasApkom4_Hasan25030630097-076.png](images/TugasApkom4_Hasan25030630097-076.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/TugasApkom4_Hasan25030630097-077.png](images/TugasApkom4_Hasan25030630097-077.png)

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


![images/TugasApkom4_Hasan25030630097-078.png](images/TugasApkom4_Hasan25030630097-078.png)

Untuk mendapatkan pengaturan yang lebih bebas, sumbu x dan sumbu y
dapat dibuat secara manual.


Perintah fullwindow() memperluas jendela plot karena kita tidak lagi
membutuhkan ruang untuk label di luar jendela plot.


Gunakan shrinkwindow() atau reset() untuk mengembalikan pengaturan ke
kondisi default.


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


![images/TugasApkom4_Hasan25030630097-079.png](images/TugasApkom4_Hasan25030630097-079.png)

Berikut adalah contoh lainnya yang menggunakan string Unicode dan
sumbu di luar area plot.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/TugasApkom4_Hasan25030630097-080.png](images/TugasApkom4_Hasan25030630097-080.png)

# Menggambar Data 2D (Plotting 2D Data)

Jika x dan y merupakan vektor data, data tersebut akan digunakan
sebagai koordinat x dan y dari sebuah kurva.


Dalam hal ini, nilai a, b, c, dan d, atau radius r, dapat ditentukan.


Jika tidak ditentukan, jendela plot akan menyesuaikan secara otomatis
dengan data.


Sebagai alternatif, &gt;square dapat digunakan untuk mempertahankan rasio
aspek berbentuk persegi.


Menggambar sebuah ekspresi sebenarnya merupakan bentuk singkat dari
menggambar data.


Untuk plot data, kamu membutuhkan satu atau beberapa baris nilai x dan
satu atau beberapa baris nilai y.


Berdasarkan rentang dan nilai-nilai x, fungsi plot2d() akan menghitung
data yang akan digambar.


Secara default, fungsi dievaluasi secara adaptif.


Untuk menggambar titik, gunakan &gt;points.


Untuk menggambar garis dan titik secara bersamaan, gunakan &gt;addpoints.


Namun, kamu juga dapat memasukkan data secara langsung.


- Gunakan vektor baris untuk x dan y jika hanya terdapat satu fungsi.


- Matriks x dan y akan digambar baris demi baris.


Berikut adalah contoh yang menggunakan satu baris untuk x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/TugasApkom4_Hasan25030630097-081.png](images/TugasApkom4_Hasan25030630097-081.png)

Data juga dapat digambar sebagai titik.


Untuk melakukannya, gunakan points=true.


Plot ini bekerja seperti poligon, tetapi hanya menggambar titik-titik
sudutnya.


Pilihan gaya titik dapat ditentukan menggunakan style="...".


Pilih salah satu dari "[]", "&lt;&gt;", "o", ".", "..", "+", "*", "[]",
"&lt;&gt;", "o", "..", "", atau "|".


Untuk menggambar kumpulan titik, gunakan &gt;points.


Jika color berupa vektor warna, setiap titik akan mendapatkan warna
yang berbeda.


Untuk matriks koordinat dan sebuah vektor kolom, warna akan diterapkan
pada setiap baris matriks.


Parameter &gt;addpoints menambahkan titik pada segmen garis dalam plot
data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // add points


![images/TugasApkom4_Hasan25030630097-082.png](images/TugasApkom4_Hasan25030630097-082.png)

\>p=polyfit(xdata,ydata,1); // get regression line

\>plot2d("polyval(p,x)",\>add,color=red): // add plot of line


![images/TugasApkom4_Hasan25030630097-083.png](images/TugasApkom4_Hasan25030630097-083.png)

# Menggambar Daerah yang Dibatasi Kurva

Plot data sebenarnya merupakan poligon. Kita juga dapat menggambar
kurva atau kurva yang diisi.


* 
filled=true: Mengisi area plot.

* 
style="...": Memilih pola pengisian dari "", "/", "\\", atau "\\/".

* 
fillcolor: Menentukan warna pengisian.


Lihat pilihan warna yang tersedia sebelumnya.


Warna pengisian ditentukan oleh argumen fillcolor. Parameter opsional
&lt;outline mencegah garis batas digambar pada semua gaya, kecuali gaya
default.


\>t=linspace(0,2pi,1000); // parameter for curve

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) and y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot curve

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // fill curve

\>figure(0):


![images/TugasApkom4_Hasan25030630097-084.png](images/TugasApkom4_Hasan25030630097-084.png)

Pada contoh berikut, kita menggambar sebuah elips yang diisi dan dua
buah segi enam yang diisi. Kita menggunakan kurva tertutup dengan 6
titik dan pola pengisian yang berbeda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):


![images/TugasApkom4_Hasan25030630097-085.png](images/TugasApkom4_Hasan25030630097-085.png)

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/TugasApkom4_Hasan25030630097-086.png](images/TugasApkom4_Hasan25030630097-086.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/TugasApkom4_Hasan25030630097-087.png](images/TugasApkom4_Hasan25030630097-087.png)

Contoh lainnya adalah segi tujuh. Kita membuatnya menggunakan 7 titik
pada lingkaran satuan.


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


![images/TugasApkom4_Hasan25030630097-088.png](images/TugasApkom4_Hasan25030630097-088.png)

Berikut ini adalah himpunan nilai maksimum dari empat kondisi linear
yang kurang dari atau sama dengan 3. Kondisi tersebut adalah (A[k].v
\leq 3) untuk semua baris pada matriks A.


Untuk mendapatkan sudut-sudut yang bagus, kita menggunakan nilai n
yang relatif besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/TugasApkom4_Hasan25030630097-089.png](images/TugasApkom4_Hasan25030630097-089.png)

Tujuan utama bahasa matriks adalah memungkinkan kita membuat tabel
fungsi dengan mudah.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);


Sekarang kita memiliki vektor x dan y yang berisi nilai-nilai.
plot2d() dapat menggambar nilai-nilai tersebut sebagai sebuah kurva
yang menghubungkan titik-titiknya.


Plot tersebut juga dapat diisi. Dalam kasus ini, hasilnya terlihat
bagus karena adanya winding rule (aturan pengisian), yang digunakan
untuk mengisi area.


\>plot2d(x,y,<grid,<frame,\>filled):


![images/TugasApkom4_Hasan25030630097-090.png](images/TugasApkom4_Hasan25030630097-090.png)

Sebuah vektor interval dapat digambar terhadap nilai-nilai x sebagai
daerah yang diisi di antara batas bawah dan batas atas interval.


Hal ini dapat berguna untuk menggambarkan kesalahan perhitungan.
Namun, cara ini juga dapat digunakan untuk menggambarkan kesalahan
statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


![images/TugasApkom4_Hasan25030630097-091.png](images/TugasApkom4_Hasan25030630097-091.png)

Jika x merupakan vektor yang terurut dan y merupakan vektor interval,
maka plot2d() akan menggambar rentang interval yang diisi pada bidang.


Pola pengisiannya sama dengan pola pengisian poligon.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/TugasApkom4_Hasan25030630097-092.png](images/TugasApkom4_Hasan25030630097-092.png)

Kita dapat mengisi daerah yang berisi nilai-nilai dari suatu fungsi
tertentu.


Untuk melakukannya, level harus berupa matriks berukuran 2×n. Baris
pertama berisi batas bawah, sedangkan baris kedua berisi batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasApkom4_Hasan25030630097-093.png](images/TugasApkom4_Hasan25030630097-093.png)

Kita juga dapat mengisi rentang nilai seperti berikut:


\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):


![images/TugasApkom4_Hasan25030630097-094.png](images/TugasApkom4_Hasan25030630097-094.png)

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


![images/TugasApkom4_Hasan25030630097-095.png](images/TugasApkom4_Hasan25030630097-095.png)

# Grafik Fungsi Parametrik

Nilai-nilai x tidak harus terurut. Pasangan ((x,y)) hanya
menggambarkan sebuah kurva. Jika x terurut, kurva tersebut merupakan
grafik dari suatu fungsi.


Pada contoh berikut, kita menggambar spiral


Kita membutuhkan banyak titik agar kurva terlihat halus. Sebagai
alternatif, kita dapat menggunakan fungsi adaptive() untuk
mengevaluasi ekspresi secara adaptif.


Lihat fungsi adaptive() untuk penjelasan lebih lanjut.


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


![images/TugasApkom4_Hasan25030630097-096.png](images/TugasApkom4_Hasan25030630097-096.png)

Sebagai alternatif, kita dapat menggunakan dua ekspresi untuk
menggambarkan kurva. Contoh berikut menggambarkan kurva yang sama
seperti sebelumnya.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):


![images/TugasApkom4_Hasan25030630097-097.png](images/TugasApkom4_Hasan25030630097-097.png)

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


![images/TugasApkom4_Hasan25030630097-098.png](images/TugasApkom4_Hasan25030630097-098.png)

Pada contoh berikutnya, kita menggambar kurva


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/TugasApkom4_Hasan25030630097-099.png](images/TugasApkom4_Hasan25030630097-099.png)

# Menggambar Grafik Bilangan Kompleks

Sebuah array yang berisi bilangan kompleks juga dapat digambar. Dalam
hal ini, titik-titik pada grid akan dihubungkan.


Jika jumlah garis grid ditentukan melalui argumen cgrid, baik berupa
satu bilangan maupun vektor berukuran 1×2, hanya garis-garis grid
tersebut yang akan terlihat.


Matriks bilangan kompleks secara otomatis akan digambar sebagai sebuah
grid pada bidang kompleks.


Pada contoh berikut, kita menggambar hasil pemetaan lingkaran satuan
oleh fungsi eksponensial. Parameter cgrid menyembunyikan beberapa
kurva grid.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):


![images/TugasApkom4_Hasan25030630097-100.png](images/TugasApkom4_Hasan25030630097-100.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


![images/TugasApkom4_Hasan25030630097-101.png](images/TugasApkom4_Hasan25030630097-101.png)

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


![images/TugasApkom4_Hasan25030630097-102.png](images/TugasApkom4_Hasan25030630097-102.png)

Sebuah vektor bilangan kompleks secara otomatis digambar sebagai kurva
pada bidang kompleks, dengan bagian real dan bagian imajiner.


Pada contoh berikut, kita menggambar lingkaran satuan dengan


\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


![images/TugasApkom4_Hasan25030630097-103.png](images/TugasApkom4_Hasan25030630097-103.png)

# Plot Statistik

Terdapat banyak fungsi yang dikhususkan untuk membuat plot statistik.
Salah satu jenis plot yang sering digunakan adalah plot kolom.


Jumlah kumulatif dari nilai-nilai yang berdistribusi normal 0-1
menghasilkan suatu random walk (langkah acak).


\>plot2d(cumsum(randnormal(1,1000))):


![images/TugasApkom4_Hasan25030630097-104.png](images/TugasApkom4_Hasan25030630097-104.png)

Menggunakan dua baris akan menghasilkan langkah acak dalam dua
dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):


![images/TugasApkom4_Hasan25030630097-105.png](images/TugasApkom4_Hasan25030630097-105.png)

\>columnsplot(cumsum(random(10)),style="/",color=blue):


![images/TugasApkom4_Hasan25030630097-106.png](images/TugasApkom4_Hasan25030630097-106.png)

Plot tersebut juga dapat menampilkan string sebagai label.


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):


![images/TugasApkom4_Hasan25030630097-107.png](images/TugasApkom4_Hasan25030630097-107.png)

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):


![images/TugasApkom4_Hasan25030630097-108.png](images/TugasApkom4_Hasan25030630097-108.png)

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):


![images/TugasApkom4_Hasan25030630097-109.png](images/TugasApkom4_Hasan25030630097-109.png)

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):


![images/TugasApkom4_Hasan25030630097-110.png](images/TugasApkom4_Hasan25030630097-110.png)

\>plot2d(normal(1,1000),\>distribution,style="O"):


![images/TugasApkom4_Hasan25030630097-111.png](images/TugasApkom4_Hasan25030630097-111.png)

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


![images/TugasApkom4_Hasan25030630097-112.png](images/TugasApkom4_Hasan25030630097-112.png)

Untuk menggambar distribusi statistik hasil eksperimen, kamu dapat
menggunakan distribution=n pada plot2d().


\>w=randexponential(1,1000); // exponential distribution

\>plot2d(w,\>distribution): // or distribution=n with n intervals


![images/TugasApkom4_Hasan25030630097-113.png](images/TugasApkom4_Hasan25030630097-113.png)

Sebagai alternatif, kamu dapat menghitung distribusi dari data,
kemudian menggambarkan hasilnya menggunakan &gt;bar pada plot3d() atau
menggunakan plot kolom.


\>w=normal(1000); // 0-1-normal distribution

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds v

\>plot2d(x,y,\>bar):


![images/TugasApkom4_Hasan25030630097-114.png](images/TugasApkom4_Hasan25030630097-114.png)

Fungsi statplot() mengatur gaya plot menggunakan sebuah string
sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):


![images/TugasApkom4_Hasan25030630097-115.png](images/TugasApkom4_Hasan25030630097-115.png)

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


![images/TugasApkom4_Hasan25030630097-116.png](images/TugasApkom4_Hasan25030630097-116.png)

Selain itu, data juga dapat digambarkan sebagai batang (bars).


Dalam hal ini, x harus terurut dan memiliki satu elemen lebih banyak
daripada y.


Batang akan membentang dari x[i] hingga x[i+1] dengan nilai y[i].


Jika x memiliki ukuran yang sama dengan y, satu elemen akan
ditambahkan pada x menggunakan jarak terakhir.


Pola pengisian dapat digunakan seperti pada contoh sebelumnya.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


![images/TugasApkom4_Hasan25030630097-117.png](images/TugasApkom4_Hasan25030630097-117.png)

Data untuk plot batang (bar=1) dan histogram (histogram=1) dapat
diberikan secara langsung melalui xv dan yv. Data tersebut juga dapat
dihitung dari distribusi empiris pada xv menggunakan &gt;distribution
atau distribution=n.


Histogram dari nilai-nilai xv akan dihitung secara otomatis
menggunakan &gt;histogram.


Jika &gt;even ditentukan, nilai-nilai xv akan dihitung dalam interval
bilangan bulat.


\>plot2d(normal(10000),distribution=50):


![images/TugasApkom4_Hasan25030630097-118.png](images/TugasApkom4_Hasan25030630097-118.png)

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):


![images/TugasApkom4_Hasan25030630097-119.png](images/TugasApkom4_Hasan25030630097-119.png)

\>columnsplot(m,k):


![images/TugasApkom4_Hasan25030630097-120.png](images/TugasApkom4_Hasan25030630097-120.png)

\>plot2d(random(600)\*6,histogram=6):


![images/TugasApkom4_Hasan25030630097-121.png](images/TugasApkom4_Hasan25030630097-121.png)

Untuk distribusi, terdapat parameter distribution=n. Parameter ini
secara otomatis menghitung nilai-nilai dan menampilkan distribusi
relatif menggunakan n subinterval.


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


![images/TugasApkom4_Hasan25030630097-122.png](images/TugasApkom4_Hasan25030630097-122.png)

Dengan parameter even=true, perhitungan akan menggunakan interval
bilangan bulat.


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


![images/TugasApkom4_Hasan25030630097-123.png](images/TugasApkom4_Hasan25030630097-123.png)

Perhatikan bahwa terdapat banyak jenis plot statistik lainnya yang
mungkin berguna. Lihat tutorial tentang statistik untuk
mempelajarinya.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):


![images/TugasApkom4_Hasan25030630097-124.png](images/TugasApkom4_Hasan25030630097-124.png)

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


![images/TugasApkom4_Hasan25030630097-125.png](images/TugasApkom4_Hasan25030630097-125.png)

Terdapat juga banyak jenis plot khusus untuk statistik.


Boxplot menunjukkan kuartil dari suatu distribusi serta banyak
pencilan (outliers).


Secara definisi, pencilan dalam boxplot adalah data yang nilainya
melebihi 1,5 kali rentang 50% bagian tengah dari plot.


\>M=normal(5,1000); boxplot(quartiles(M)):


![images/TugasApkom4_Hasan25030630097-126.png](images/TugasApkom4_Hasan25030630097-126.png)

# Fungsi Implisit (Implicit Functions)

Plot implisit menampilkan garis-garis level yang memenuhi persamaan
(f(x,y)=\text{level}). Nilai level dapat berupa satu nilai atau sebuah
vektor nilai.


Jika level="auto", akan dibuat sebanyak nc garis level. Garis-garis
tersebut akan tersebar secara merata di antara nilai minimum dan
maksimum fungsi.


Warna yang lebih gelap atau lebih terang dapat ditambahkan menggunakan
&gt;hue untuk menunjukkan nilai fungsi.


Untuk fungsi implisit, xv harus berupa fungsi atau ekspresi dari
parameter x dan y. Sebagai alternatif, xv dapat berupa matriks nilai.


Euler dapat menandai garis-garis level


dari sembarang fungsi.


Untuk menggambar himpunan (f(x,y)=c) dengan satu atau beberapa
konstanta c, kamu dapat menggunakan plot2d() dengan plot implisit pada
bidang.


Parameter untuk c adalah level=c. Nilai c dapat berupa vektor garis
level.


Selain itu, skema warna dapat ditampilkan pada latar belakang untuk
menunjukkan nilai fungsi pada setiap titik dalam plot.


Parameter n menentukan tingkat kehalusan plot.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):


![images/TugasApkom4_Hasan25030630097-127.png](images/TugasApkom4_Hasan25030630097-127.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=0): // Solutions of f(x,y)=0


![images/TugasApkom4_Hasan25030630097-128.png](images/TugasApkom4_Hasan25030630097-128.png)

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // nice


![images/TugasApkom4_Hasan25030630097-129.png](images/TugasApkom4_Hasan25030630097-129.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // nicer


![images/TugasApkom4_Hasan25030630097-130.png](images/TugasApkom4_Hasan25030630097-130.png)

Cara ini juga dapat digunakan untuk plot data. Namun, kamu harus
menentukan rentang untuk label sumbu.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):


![images/TugasApkom4_Hasan25030630097-131.png](images/TugasApkom4_Hasan25030630097-131.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):


![images/TugasApkom4_Hasan25030630097-132.png](images/TugasApkom4_Hasan25030630097-132.png)

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):


![images/TugasApkom4_Hasan25030630097-133.png](images/TugasApkom4_Hasan25030630097-133.png)

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):


![images/TugasApkom4_Hasan25030630097-134.png](images/TugasApkom4_Hasan25030630097-134.png)

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


![images/TugasApkom4_Hasan25030630097-135.png](images/TugasApkom4_Hasan25030630097-135.png)

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):


![images/TugasApkom4_Hasan25030630097-136.png](images/TugasApkom4_Hasan25030630097-136.png)

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


![images/TugasApkom4_Hasan25030630097-137.png](images/TugasApkom4_Hasan25030630097-137.png)

Kita juga dapat mengisi daerah yang memenuhi


menggunakan rentang level.


Daerah yang berisi nilai-nilai dari suatu fungsi tertentu dapat diisi.


Untuk melakukannya, level harus berupa matriks berukuran 2×n. Baris
pertama berisi batas bawah, sedangkan baris kedua berisi batas atas.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasApkom4_Hasan25030630097-138.png](images/TugasApkom4_Hasan25030630097-138.png)

Plot implisit juga dapat menampilkan rentang level.


Dalam hal ini, level harus berupa matriks berukuran 2×n yang berisi
interval level. Baris pertama berisi nilai awal, sedangkan baris kedua
berisi nilai akhir dari setiap interval.


Sebagai alternatif, vektor baris sederhana dapat digunakan untuk
level. Parameter dl kemudian memperluas nilai-nilai level tersebut
menjadi interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):


![images/TugasApkom4_Hasan25030630097-139.png](images/TugasApkom4_Hasan25030630097-139.png)

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):


![images/TugasApkom4_Hasan25030630097-140.png](images/TugasApkom4_Hasan25030630097-140.png)

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):


![images/TugasApkom4_Hasan25030630097-141.png](images/TugasApkom4_Hasan25030630097-141.png)

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


![images/TugasApkom4_Hasan25030630097-142.png](images/TugasApkom4_Hasan25030630097-142.png)

Kita juga dapat menandai suatu daerah.


Hal ini dilakukan dengan menambahkan sebuah level yang memiliki dua
baris, yaitu


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


![images/TugasApkom4_Hasan25030630097-143.png](images/TugasApkom4_Hasan25030630097-143.png)

Kita dapat menentukan level tertentu secara khusus.


Sebagai contoh, kita dapat menggambar solusi dari persamaan seperti


\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


![images/TugasApkom4_Hasan25030630097-144.png](images/TugasApkom4_Hasan25030630097-144.png)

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
Tidak terdapat grid maupun tanda skala sumbu pada plot ini.


Selain itu, kita menggunakan seluruh area jendela untuk plot.


Kita memanggil reset sebelum menguji plot ini untuk mengembalikan
pengaturan grafik ke kondisi default.


Hal ini tidak diperlukan jika kamu yakin bahwa plot yang dibuat sudah
berfungsi dengan baik.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


![images/TugasApkom4_Hasan25030630097-145.png](images/TugasApkom4_Hasan25030630097-145.png)

Terkadang, kamu mungkin ingin menggambar sesuatu yang tidak dapat
dilakukan secara langsung oleh plot2d().


Namun, fungsi tersebut hampir dapat melakukannya.


Pada fungsi berikut, kita membuat plot impuls logaritmik.


plot2d() dapat membuat plot logaritmik, tetapi tidak untuk batang
impuls.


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
Mari kita mengujinya menggunakan nilai-nilai yang berdistribusi
eksponensial.


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


![images/TugasApkom4_Hasan25030630097-146.png](images/TugasApkom4_Hasan25030630097-146.png)

Sekarang, mari kita membuat animasi kurva 2D menggunakan plot langsung
(direct plots).


Perintah plot(x,y) secara langsung menggambar sebuah kurva ke dalam
jendela plot.


setplot(a,b,c,d) mengatur jendela plot tersebut.


Fungsi wait(0) memaksa plot untuk ditampilkan pada jendela grafik.


Jika tidak, proses penggambaran ulang akan berlangsung pada interval
waktu yang jarang.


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
Tekan sembarang tombol untuk menghentikan animasi ini.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Plot Logaritmik (Logarithmic Plots)

EMT menggunakan parameter logplot untuk skala logaritmik.


Plot logaritmik dapat dibuat dengan beberapa cara:


* 
logplot=1: menggunakan skala logaritmik pada sumbu y.

* 
logplot=2: menggunakan skala logaritmik pada sumbu x dan y.

* 
logplot=3: menggunakan skala logaritmik pada sumbu x.


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):


![images/TugasApkom4_Hasan25030630097-147.png](images/TugasApkom4_Hasan25030630097-147.png)

\>plot2d("exp(x+sin(x))",0,100,logplot=1):


![images/TugasApkom4_Hasan25030630097-148.png](images/TugasApkom4_Hasan25030630097-148.png)

\>plot2d("exp(x+sin(x))",10,100,logplot=2):


![images/TugasApkom4_Hasan25030630097-149.png](images/TugasApkom4_Hasan25030630097-149.png)

\>plot2d("gamma(x)",1,10,logplot=1):


![images/TugasApkom4_Hasan25030630097-150.png](images/TugasApkom4_Hasan25030630097-150.png)

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


![images/TugasApkom4_Hasan25030630097-151.png](images/TugasApkom4_Hasan25030630097-151.png)

Hal ini juga dapat digunakan pada plot data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


![images/TugasApkom4_Hasan25030630097-152.png](images/TugasApkom4_Hasan25030630097-152.png)

# Rujukan Lengkap Fungsi plot2d()

  function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..  
  logplot, grid, frame, framecolor, square, color, thickness, style, ..  
  auto, add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..  
  distribution, even, steps, own, adaptive, hue, level, contour,  ..  
  nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor, ..  
  contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..  
  cgrid, vertical, smaller, dl, niveau, levels)  

Multipurpose plot function for plots in the plane (2D plots). This function can do
plots of functions of one variables, data plots, curves in the plane, bar plots, grids
of complex numbers, and implicit plots of functions of two variables.


Parameters




x,y       : equations, functions or data vectors


a,b,c,d   : Plot area (default a=-2,b=2)


r         : if r is set, then a=cx-r, b=cx+r, c=cy-r, d=cy+r


            r can be a vector [rx,ry] or a vector [rx1,rx2,ry1,ry2].


xmin,xmax : range of the parameter for curves


auto      : Determine y-range automatically (default)


square    : if true, try to keep square x-y-ranges


n         : number of intervals (default is adaptive)


grid      : 0 = no grid and labels,


            1 = axis only,


            2 = normal grid (see below for the number of grid lines)


            3 = inside axis


            4 = no grid


            5 = full grid including margin


            6 = ticks at the frame


            7 = axis only


            8 = axis only, sub-ticks


frame     : 0 = no frame


framecolor: color of the frame and the grid


margin    : number between 0 and 0.4 for the margin around the plot


color     : Color of curves. If this is a vector of colors,


            it will be used for each row of a matrix of plots. In the case of


            point plots, it should be a column vector. If a row vector or a


            full matrix of colors is used for point plots, it will be used for


            each data point.


thickness : line thickness for curves


            This value can be smaller than 1 for very thin lines.


style     : Plot style for lines, markers, and fills.


            For points use


            "[]", "&lt;&gt;", ".", "..", "...",


            "*", "+", "|", "-", "o"


            "[]#", "&lt;&gt;#", "o#" (filled shapes)


            "[]w", "&lt;&gt;w", "ow" (non-transparent)


            For lines use


            "-", "--", "-.", ".", ".-.", "-.-", "-&gt;"


            For filled polygons or bar plots use


            "#", "#O", "O", "/", "\", "\/",


            "+", "|", "-", "t"


points    : plot single points instead of line segments


addpoints : if true, plots line segments and points


add       : add the plot to the existing plot


user      : enable user interaction for functions


delta     : step size for user interaction


bar       : bar plot (x are the interval bounds, y the interval values)


histogram : plots the frequencies of x in n subintervals


distribution=n : plots the distribution of x with n subintervals


even      : use inter values for automatic histograms.


steps     : plots the function as a step function (steps=1,2)


adaptive  : use adaptive plots (n is the minimal number of steps)


level     : plot level lines of an implicit function of two variables


outline   : draws boundary of level ranges.




If the level value is a 2xn matrix, ranges of levels will be drawn


in the color using the given fill style. If outline is true, it


will be drawn in the contour color. Using this feature, regions of


f(x,y) between limits can be marked.




hue       : add hue color to the level plot to indicate the function


            value


contour   : Use level plot with automatic levels


nc        : number of automatic level lines


title     : plot title (default "")


xl, yl    : labels for the x- and y-axis


smaller   : if &gt;0, there will be more space to the left for labels.


vertical  :


  Turns vertical labels on or off. This changes the global variable


  verticallabels locally for one plot. The value 1 sets only vertical


  text, the value 2 uses vertical numerical labels on the y axis.


filled    : fill the plot of a curve


fillcolor : fill color for bar and filled curves


outline   : boundary for filled polygons


logplot   : set logarithmic plots


            1 = logplot in y,


            2 = logplot in xy,


            3 = logplot in x


own       :


  A string, which points to an own plot routine. With &gt;user, you get


  the same user interaction as in plot2d. The range will be set


  before each call to your function.


maps      : map expressions (0 is faster), functions are always mapped.


contourcolor : color of contour lines


contourwidth : width of contour lines


clipping  : toggles the clipping (default is true)


title     :


  This can be used to describe the plot. The title will appear above


  the plot. Moreover, a label for the x and y axis can be added with


  xl="string" or yl="string". Other labels can be added with the


  functions label() or labelbox(). The title can be a unicode


  string or an image of a Latex formula.


cgrid     :


  Determines the number of grid lines for plots of complex grids.


  Should be a divisor of the the matrix size minus 1 (number of


  subintervals). cgrid can be a vector [cx,cy].


Overview


The function can plot


* 
expressions, call collections or functions of one variable,

* 
parametric curves,

* 
x data against y data,

* 
implicit functions,

* 
bar plots,

* 
complex grids,

* 
polygons.


If a function or expression for xv is given, plot2d() will compute


values in the given range using the function or expression. The


expression must be an expression in the variable x. The range must


be defined in the parameters a and b unless the default range


[-2,2] should be used. The y-range will be computed automatically,


unless c and d are specified, or a radius r, which yields the range


[-r,r] for x and y. For plots of functions, plot2d will use an


adaptive evaluation of the function by default. To speed up the


plot for complicated functions, switch this off with &lt;adaptive, and


optionally decrease the number of intervals n. Moreover, plot2d()


will by default use mapping. I.e., it will compute the plot element


for element. If your expression or your functions can handle a


vector x, you can switch that off with &lt;maps for faster evaluation.


Note that adaptive plots are always computed element for element. 


If functions or expressions for both xv and for yv are specified,


plot2d() will compute a curve with the xv values as x-coordinates


and the yv values as y-coordinates. In this case, a range should be


defined for the parameter using xmin, xmax. Expressions contained


in strings must always be expressions in the parameter variable x.


