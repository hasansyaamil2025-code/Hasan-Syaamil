# Menggambar Plot 3D dengan EMT
Ini adalah pengenalan tentang plot 3D di Euler.


Kita membutuhkan plot 3D untuk memvisualisasikan suatu fungsi dengan
dua variabel.


Euler menggambar fungsi-fungsi tersebut menggunakan algoritma
pengurutan untuk menyembunyikan bagian-bagian yang berada di belakang.
Secara umum, Euler menggunakan proyeksi pusat (central projection).
Secara default, tampilan dilihat dari kuadran positif x-y menuju titik
asal x=y=z=0. Namun, ketika angle=0°, tampilan mengarah dari sisi
sumbu y. Sudut pandang dan ketinggian tampilan dapat diubah.


Euler dapat menggambar:


- Permukaan dengan bayangan (shading) dan garis level atau rentang
level.


- Kumpulan titik (clouds of points).


- Kurva parametrik (parametric curves).


- Permukaan implisit (implicit surfaces).


Plot 3D dari suatu fungsi menggunakan plot3d. Cara termudah adalah
menggambar suatu ekspresi dalam variabel x dan y. Parameter r
menentukan rentang plot di sekitar titik (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


![images/TugasApkom5_Hasan25030630097-001.png](images/TugasApkom5_Hasan25030630097-001.png)

\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


![images/TugasApkom5_Hasan25030630097-002.png](images/TugasApkom5_Hasan25030630097-002.png)

Silakan lakukan modifikasi agar gambar "talang bergelombang" tersebut tidak lurus melainkan melengkung/melingkar, baik
melingkar secara mendatar maupun melingkar turun/naik (seperti papan peluncur pada kolam renang. Temukan rumusnya.


# Fungsi dengan Dua Variabel (Functions of Two Variables)

Untuk membuat grafik suatu fungsi, kita dapat menggunakan:


* 
Ekspresi sederhana dalam variabel x dan y.

* 
Nama dari suatu fungsi dengan dua variabel.

* 
Matriks data (data matrices).


Secara default, grafik menggunakan kisi-kisi kawat yang terisi (filled
wire grid) dengan warna berbeda pada kedua sisinya. Perlu diperhatikan
bahwa jumlah interval kisi secara default adalah 10, tetapi plot
menggunakan 40 × 40 persegi panjang untuk membentuk permukaan.
Pengaturan ini dapat diubah.


* 
n=40, n=[40,40]: jumlah garis kisi dalam setiap arah.

* 
grid=10, grid=[10,10]: jumlah garis kisi dalam setiap arah.


Kita menggunakan nilai default, yaitu n=40 dan grid=10.


\>plot3d("x^2+y^2"):


![images/TugasApkom5_Hasan25030630097-003.png](images/TugasApkom5_Hasan25030630097-003.png)

Interaksi pengguna dapat dilakukan menggunakan parameter &gt;user.
Pengguna dapat menekan tombol-tombol berikut.


* 
left, right, up, down: mengubah sudut pandang.

* 
+, -: memperbesar atau memperkecil tampilan (zoom in/out).
* -a: menghasilkan anaglif (anaglyph), lihat pembahasan selanjutnya.

* 
l: mengaktifkan atau menonaktifkan sumber cahaya, lihat pembahasan
* selanjutnya.
* -space: mengembalikan tampilan ke pengaturan default.
* -return: mengakhiri interaksi.


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Turn with the vector keys (press return to finish)"):


![images/TugasApkom5_Hasan25030630097-004.png](images/TugasApkom5_Hasan25030630097-004.png)

Rentang plot untuk fungsi dapat ditentukan menggunakan:


* 
a,b: rentang pada sumbu x.

* 
c,d: rentang pada sumbu y.

* 
r: persegi simetris di sekitar titik (0,0).

* 
n: jumlah subinterval untuk plot.


Terdapat beberapa parameter untuk mengatur skala fungsi atau mengubah
tampilan grafik.


fscale: mengatur skala nilai fungsi (default adalah &lt;fscale).


scale: angka atau vektor berukuran 1 × 2 untuk mengatur skala pada
arah x dan y.


frame: jenis bingkai grafik (default adalah 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


![images/TugasApkom5_Hasan25030630097-005.png](images/TugasApkom5_Hasan25030630097-005.png)

Tampilan grafik dapat diubah dengan berbagai cara.


* 
distance: jarak pandang terhadap plot.

* 
zoom: nilai pembesaran tampilan.

* 
angle: sudut pandang terhadap arah sumbu y negatif, dalam radian.

* 
height: ketinggian sudut pandang, dalam radian.


Nilai default dari parameter tersebut dapat diperiksa atau diubah
menggunakan fungsi view(). Fungsi ini mengembalikan
parameter-parameter tersebut sesuai urutan di atas.


\>view


    [5,  2.6,  2,  0.4]

Jarak pandang yang lebih dekat membutuhkan nilai zoom yang lebih
kecil. Efeknya lebih menyerupai penggunaan lensa sudut lebar
(wide-angle lens).


Pada contoh berikutnya, angle=0 dan height=0 membuat tampilan dilihat
dari arah sumbu y negatif. Label sumbu y tidak ditampilkan dalam
kondisi ini.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


![images/TugasApkom5_Hasan25030630097-006.png](images/TugasApkom5_Hasan25030630097-006.png)

Tampilan plot selalu mengarah ke pusat kubus plot. Kita dapat
memindahkan pusat tersebut menggunakan parameter center.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


![images/TugasApkom5_Hasan25030630097-007.png](images/TugasApkom5_Hasan25030630097-007.png)

Plot diskalakan agar sesuai dengan kubus satuan (unit cube) untuk
keperluan tampilan. Dengan demikian, kita tidak perlu mengubah jarak
pandang atau zoom berdasarkan ukuran plot. Namun, label yang
ditampilkan tetap mengacu pada ukuran sebenarnya.


Jika pengaturan ini dinonaktifkan menggunakan scale=false, kita perlu
memastikan bahwa plot tetap sesuai dengan jendela tampilan. Hal ini
dapat dilakukan dengan mengubah jarak pandang atau zoom serta
memindahkan pusat plot.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


![images/TugasApkom5_Hasan25030630097-008.png](images/TugasApkom5_Hasan25030630097-008.png)

Plot polar juga tersedia. Parameter polar=true digunakan untuk
menggambar plot polar. Fungsi yang digunakan tetap harus berupa fungsi
dari x dan y. Parameter fscale mengatur skala fungsi menggunakan skala
tersendiri. Jika tidak digunakan, fungsi akan diskalakan agar sesuai
dengan sebuah kubus.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


![images/TugasApkom5_Hasan25030630097-009.png](images/TugasApkom5_Hasan25030630097-009.png)

\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


![images/TugasApkom5_Hasan25030630097-010.png](images/TugasApkom5_Hasan25030630097-010.png)

Parameter rotate digunakan untuk memutar suatu fungsi terhadap sumbu
tertentu.


* 
rotate=1: menggunakan sumbu x.

* 
rotate=2: menggunakan sumbu z.


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


![images/TugasApkom5_Hasan25030630097-011.png](images/TugasApkom5_Hasan25030630097-011.png)

\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


![images/TugasApkom5_Hasan25030630097-012.png](images/TugasApkom5_Hasan25030630097-012.png)

\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


![images/TugasApkom5_Hasan25030630097-013.png](images/TugasApkom5_Hasan25030630097-013.png)

\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


![images/TugasApkom5_Hasan25030630097-014.png](images/TugasApkom5_Hasan25030630097-014.png)

Berikut adalah plot dengan tiga fungsi.


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/TugasApkom5_Hasan25030630097-015.png](images/TugasApkom5_Hasan25030630097-015.png)

# Plot Kontur (Contour Plots)

Untuk membuat plot, Euler menambahkan garis-garis kisi. Sebagai
gantinya, kita dapat menggunakan garis level dengan satu warna
(one-color hue) atau warna spektral (spectral colored hue).Euler dapat
menggambarkan ketinggian fungsi pada suatu plot menggunakan bayangan
(shading). Pada semua plot 3D, Euler juga dapat menghasilkan anaglif
merah/sian (red/cyan anaglyphs).


* 
&gt;hue: mengaktifkan bayangan cahaya (light shading)sebagai pengganti
* garis-garis kisi.

* 
&gt;contour: menggambar garis kontur otomatis pada plot.

* 
level=... atau levels: vektor nilai yang digunakan untuk menentukan
* garis-garis kontur.


Pengaturan default adalah level="auto", yang secara otomatis
menghitung beberapa garis level. Seperti yang terlihat pada plot,
level tersebut sebenarnya berupa rentang-rentang level.


Gaya default dapat diubah. Untuk plot kontur berikut, kita menggunakan
kisi yang lebih rapat dengan 100 × 100 titik, mengatur skala fungsi
dan plot, serta menggunakan sudut pandang yang berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):


![images/TugasApkom5_Hasan25030630097-016.png](images/TugasApkom5_Hasan25030630097-016.png)

\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


![images/TugasApkom5_Hasan25030630097-017.png](images/TugasApkom5_Hasan25030630097-017.png)

Bayangan default menggunakan warna abu-abu. Namun, rentang warna
spektral juga tersedia.


* 
&gt;spectral: menggunakan skema spektral default.

* 
color=...: menggunakan warna khusus atau skema warna spektral.


Untuk plot berikut, kita menggunakan skema spektral default dan
meningkatkan jumlah titik agar menghasilkan tampilan yang sangat
halus.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/TugasApkom5_Hasan25030630097-018.png](images/TugasApkom5_Hasan25030630097-018.png)

Selain menggunakan garis level otomatis, kita juga dapat menentukan
sendiri nilai-nilai garis level. Cara ini akan menghasilkan garis
level tipis, bukan rentang-rentang level.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


![images/TugasApkom5_Hasan25030630097-019.png](images/TugasApkom5_Hasan25030630097-019.png)

Pada plot berikut, kita menggunakan dua pita level yang sangat lebar,
yaitu dari -0.1 hingga 1 dan dari 0.9 hingga 1. Pengaturan ini
dimasukkan sebagai sebuah matriks dengan batas-batas level sebagai
kolom.


Selain itu, kita menambahkan kisi dengan 10 interval dalam setiap
arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


![images/TugasApkom5_Hasan25030630097-020.png](images/TugasApkom5_Hasan25030630097-020.png)

Pada contoh berikut, kita menggambar himpunan yang memenuhi:


Kita menggunakan satu garis tipis untuk garis level tersebut.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/TugasApkom5_Hasan25030630097-021.png](images/TugasApkom5_Hasan25030630097-021.png)

Kita dapat menampilkan bidang kontur (contour plane) di bawah plot.
Warna dan jarak bidang tersebut terhadap plot dapat ditentukan.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/TugasApkom5_Hasan25030630097-022.png](images/TugasApkom5_Hasan25030630097-022.png)

Berikut adalah beberapa gaya lainnya. Kita selalu menonaktifkan
bingkai dan menggunakan berbagai skema warna untuk plot dan kisi.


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


![images/TugasApkom5_Hasan25030630097-023.png](images/TugasApkom5_Hasan25030630097-023.png)

Terdapat beberapa skema spektral lainnya yang diberi nomor dari 1
hingga 9. Kita juga dapat menggunakan color=value, dengan pilihan
nilai sebagai berikut:


* 
spectral: menggunakan rentang warna dari biru hingga merah.

* 
white: menggunakan rentang warna yang lebih lembut.

* 
yellowblue, purplegreen, blueyellow, greenred.

* 
blueyellow, greenpurple, yellowblue, redgreen.


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


![images/TugasApkom5_Hasan25030630097-024.png](images/TugasApkom5_Hasan25030630097-024.png)

Sumber cahaya dapat diubah menggunakan tombol l dan tombol panah
selama interaksi pengguna. Sumber cahaya juga dapat diatur menggunakan
parameter berikut.


* 
light: arah datangnya cahaya.

* 
amb: intensitas cahaya sekitar (ambient light) dengan nilai antara 0
* dan 1.


Perlu diperhatikan bahwa program tidak membedakan sisi-sisi permukaan
plot. Tidak terdapat bayangan (shadows). Untuk menghasilkan bayangan,
kita memerlukan Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Press l and cursor keys (return to exit)"):


![images/TugasApkom5_Hasan25030630097-025.png](images/TugasApkom5_Hasan25030630097-025.png)

Parameter color digunakan untuk mengubah warna permukaan. Warna garis
level juga dapat diubah.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


![images/TugasApkom5_Hasan25030630097-026.png](images/TugasApkom5_Hasan25030630097-026.png)

Warna dengan nilai 0 menghasilkan efek pelangi khusus (special rainbow
effect).


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


![images/TugasApkom5_Hasan25030630097-027.png](images/TugasApkom5_Hasan25030630097-027.png)

Permukaan juga dapat dibuat transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


![images/TugasApkom5_Hasan25030630097-028.png](images/TugasApkom5_Hasan25030630097-028.png)

# Implicit Plots

Terdapat juga plot implisit dalam tiga dimensi. Euler menghasilkan
irisan melalui objek tersebut. Fitur plot3d mencakup plot implisit.
Plot ini menunjukkan himpunan titik nol dari suatu fungsi dengan tiga
variabel. Solusi dari


dapat divisualisasikan melalui irisan yang sejajar dengan bidang x-y,
x-z, dan y-z.


* 
implicit=1: irisan sejajar dengan bidang y-z.

* 
implicit=2: irisan sejajar dengan bidang x-z.

* 
implicit=4: irisan sejajar dengan bidang x-y.


Nilai-nilai tersebut dapat dijumlahkan jika diperlukan. Pada contoh
berikut, kita menggambar


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/TugasApkom5_Hasan25030630097-029.png](images/TugasApkom5_Hasan25030630097-029.png)

\>c=1; d=1;

\>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)\*((y^2+z^2-c^2)^2+(x^2-1)^2)\*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,\>implicit,\>user): 


![images/TugasApkom5_Hasan25030630097-030.png](images/TugasApkom5_Hasan25030630097-030.png)

\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/TugasApkom5_Hasan25030630097-031.png](images/TugasApkom5_Hasan25030630097-031.png)

# Plotting 3D Data

Sama seperti plot2d, plot3d juga menerima data. Untuk objek 3D, kita
perlu menyediakan matriks yang berisi nilai-nilai x, y, dan z, atau
tiga fungsi maupun ekspresi fx(x,y), fy(x,y), dan fz(x,y).


Karena x, y, dan z merupakan matriks, kita mengasumsikan bahwa t dan s
bergerak melalui suatu kisi persegi. Hasilnya, kita dapat menggambar
citra dari persegi panjang di dalam ruang.




Kita dapat menggunakan bahasa matriks Euler untuk menghasilkan
koordinat secara efisien. 


Pada contoh berikut, kita menggunakan vektor nilai t dan vektor kolom
nilai s untuk memparametrisasikan permukaan bola. Pada gambar, kita
dapat menandai wilayah tertentu, dalam contoh ini adalah wilayah
kutub.


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


![images/TugasApkom5_Hasan25030630097-032.png](images/TugasApkom5_Hasan25030630097-032.png)

Berikut adalah contoh grafik dari suatu fungsi.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


![images/TugasApkom5_Hasan25030630097-033.png](images/TugasApkom5_Hasan25030630097-033.png)

Namun, kita dapat membuat berbagai macam permukaan. Berikut adalah
permukaan yang sama dalam bentuk fungsi


\>plot3d(t\*s,t,s,angle=180°,grid=10):


![images/TugasApkom5_Hasan25030630097-034.png](images/TugasApkom5_Hasan25030630097-034.png)

Dengan usaha lebih lanjut, kita dapat menghasilkan banyak jenis
permukaan. 


Pada contoh berikut, kita membuat tampilan bola yang terdistorsi
dengan efek bayangan. Koordinat biasa untuk bola adalah


dengan


Kita mendistorsinya dengan faktor


\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


![images/TugasApkom5_Hasan25030630097-035.png](images/TugasApkom5_Hasan25030630097-035.png)

Tentu saja, kumpulan titik (point cloud) juga dapat dibuat. Untuk
menggambar data titik di dalam ruang, kita memerlukan tiga vektor yang
berisi koordinat titik-titik tersebut.




Pengaturan gayanya sama seperti pada plot2d, yaitu dengan menggunakan
points=true.


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


![images/TugasApkom5_Hasan25030630097-036.png](images/TugasApkom5_Hasan25030630097-036.png)

Kita juga dapat menggambar kurva dalam tiga dimensi. Dalam hal ini,
lebih mudah untuk menghitung terlebih dahulu titik-titik pada kurva
tersebut. Untuk kurva di bidang, kita menggunakan urutan koordinat dan
parameter wire=true.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


![images/TugasApkom5_Hasan25030630097-037.png](images/TugasApkom5_Hasan25030630097-037.png)

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


![images/TugasApkom5_Hasan25030630097-038.png](images/TugasApkom5_Hasan25030630097-038.png)

\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


![images/TugasApkom5_Hasan25030630097-039.png](images/TugasApkom5_Hasan25030630097-039.png)

EMT juga dapat menggambar plot dalam mode anaglif (anaglyph). Untuk
melihat plot seperti ini, kita memerlukan kacamata merah-sian.


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


![images/TugasApkom5_Hasan25030630097-040.png](images/TugasApkom5_Hasan25030630097-040.png)

Sering kali, skema warna spektral digunakan untuk plot. Skema ini
menonjolkan ketinggian fungsi.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


![images/TugasApkom5_Hasan25030630097-041.png](images/TugasApkom5_Hasan25030630097-041.png)

Euler juga dapat menggambar permukaan yang diparametrisasikan, ketika
parameternya berupa nilai-nilai x, y, dan z dari suatu citra kisi
persegi panjang di dalam ruang. 


Untuk demonstrasi berikut, kita menentukan parameter u dan v, kemudian
menghasilkan koordinat ruang berdasarkan parameter tersebut.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


![images/TugasApkom5_Hasan25030630097-042.png](images/TugasApkom5_Hasan25030630097-042.png)

Berikut adalah contoh yang lebih rumit, yang tampak megah ketika
dilihat menggunakan kacamata merah-sian.


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


![images/TugasApkom5_Hasan25030630097-043.png](images/TugasApkom5_Hasan25030630097-043.png)

# Statistical Plots

Plot batang juga dapat dibuat. Untuk itu, kita harus menyediakan:


* 
x: vektor baris dengan n+1 elemen.

* 
y: vektor kolom dengan n+1 elemen.

* 
z: matriks berukuran n×n yang berisi nilai-nilai.


Matriks z dapat berukuran lebih besar, tetapi hanya n×n nilai yang
akan digunakan.


Pada contoh berikut, pertama-tama kita menghitung nilai-nilainya.
Kemudian, kita menyesuaikan x dan y agar vektor-vektor tersebut berada
di tengah nilai yang digunakan.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


![images/TugasApkom5_Hasan25030630097-044.png](images/TugasApkom5_Hasan25030630097-044.png)

Kita dapat membagi plot suatu permukaan menjadi dua bagian atau lebih.


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


![images/TugasApkom5_Hasan25030630097-045.png](images/TugasApkom5_Hasan25030630097-045.png)

Jika kita memuat atau menghasilkan matriks data M dari suatu berkas
dan perlu menggambarkannya dalam tiga dimensi, kita dapat menskalakan
matriks tersebut ke interval [-1,1] menggunakan scale(M), atau
menskalakan matriks dengan &gt;zscale. Hal ini dapat dikombinasikan
dengan faktor penskalaan individual yang diterapkan sebagai tambahan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):


![images/TugasApkom5_Hasan25030630097-046.png](images/TugasApkom5_Hasan25030630097-046.png)

\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/TugasApkom5_Hasan25030630097-047.png](images/TugasApkom5_Hasan25030630097-047.png)

# Permukaan Benda Putar

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


![images/TugasApkom5_Hasan25030630097-048.png](images/TugasApkom5_Hasan25030630097-048.png)

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


$$\left(y^2+x^2-1\right)^3-x^2\,y^3$$Kita ingin memutar kurva berbentuk hati terhadap sumbu y. Berikut
adalah ekspresi yang mendefinisikan bentuk hati tersebut:


Selanjutnya, kita menetapkan


\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


$$\left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(
 3\,a\right)-2\,\sin a\right)\,r^5}{16}$$Hal ini memungkinkan kita untuk mendefinisikan fungsi numerik yang
menyelesaikan nilai r jika a diberikan. Dengan fungsi tersebut, kita
dapat menggambar bentuk hati yang telah diputar sebagai suatu
permukaan parametrik.


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


![images/TugasApkom5_Hasan25030630097-051.png](images/TugasApkom5_Hasan25030630097-051.png)

Berikut adalah plot 3D dari gambar di atas yang diputar mengelilingi
sumbu z. Kita mendefinisikan fungsi yang menggambarkan objek tersebut.


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
     endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


![images/TugasApkom5_Hasan25030630097-052.png](images/TugasApkom5_Hasan25030630097-052.png)

# Special 3D Plots

Fungsi plot3d memang berguna, tetapi tidak dapat memenuhi semua
kebutuhan. Selain menyediakan rutinitas dasar lainnya, kita juga dapat
memperoleh plot berbingkai dari objek apa pun yang diinginkan. 


Meskipun Euler bukan program khusus untuk 3D, Euler dapat
menggabungkan beberapa objek dasar. Kita akan mencoba
memvisualisasikan paraboloid dan garis singgungnya.


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Selanjutnya, framedplot() menyediakan bingkai dan mengatur sudut
pandang.


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


![images/TugasApkom5_Hasan25030630097-053.png](images/TugasApkom5_Hasan25030630097-053.png)

Dengan cara yang sama, kita dapat menggambar bidang kontur secara
manual. Perhatikan bahwa plot3d() secara default mengatur jendela ke
fullwindow(), sedangkan plotcontourplane() mengasumsikan bahwa
pengaturan tersebut sudah diterapkan.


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


![images/TugasApkom5_Hasan25030630097-054.png](images/TugasApkom5_Hasan25030630097-054.png)

# Animation

Euler dapat menggunakan bingkai (frames) untuk menghitung terlebih
dahulu animasi. 


Salah satu fungsi yang menggunakan teknik ini adalah rotate. Fungsi
ini dapat mengubah sudut pandang dan menggambar ulang plot 3D. Fungsi
tersebut memanggil addpage() untuk setiap plot baru. Terakhir, fungsi
ini menganimasikan seluruh plot tersebut. 


Pelajari kode sumber rotate untuk melihat detail lebih lanjut.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/TugasApkom5_Hasan25030630097-055.png](images/TugasApkom5_Hasan25030630097-055.png)

# Menggambar Povray

Dengan bantuan berkas Euler povray.e, Euler dapat menghasilkan berkas
Povray. Hasilnya sangat menarik untuk dilihat.


Kita perlu menginstal Povray (32-bit atau 64-bit) dari


  <a href="http://www.povray.org/, ">http://www.povray.org/, </a>


kemudian menambahkan subdirektori bin dari Povray ke dalam environment
path, atau mengatur variabel defaultpovray dengan lokasi lengkap yang
mengarah ke pvengine.exe.


Antarmuka Povray pada Euler menghasilkan berkas Povray di direktori
utama pengguna, kemudian memanggil Povray untuk memproses berkas
tersebut. Nama berkas secara default adalah current.pov, sedangkan
direktori default-nya adalah eulerhome(), biasanya
c:\Users\Username\Euler.


Povray menghasilkan berkas PNG yang dapat dimuat oleh Euler ke dalam
notebook. Untuk membersihkan berkas-berkas tersebut, gunakan
povclear().


Fungsi pov3d memiliki prinsip kerja yang sama dengan plot3d. Fungsi
ini dapat menghasilkan grafik suatu fungsi (f(x,y)), atau suatu
permukaan dengan koordinat X, Y, Z dalam bentuk matriks, termasuk
garis-garis level opsional. Fungsi ini secara otomatis menjalankan
raytracer dan memuat hasil visualisasi ke dalam notebook Euler.


Selain pov3d(), terdapat banyak fungsi lain yang dapat menghasilkan
objek Povray. Fungsi-fungsi tersebut mengembalikan string yang berisi
kode Povray untuk objek terkait.


Untuk menggunakan fungsi-fungsi tersebut, mulailah berkas Povray
dengan povstart(). Kemudian, gunakan writeln(...) untuk menuliskan
objek ke dalam berkas scene. Terakhir, akhiri berkas dengan povend().
Secara default, raytracer akan dijalankan dan gambar PNG akan
dimasukkan ke dalam notebook Euler.


Fungsi-fungsi objek memiliki parameter bernama look, yang memerlukan
string berisi kode Povray untuk tekstur dan karakteristik permukaan
objek. Fungsi povlook() dapat digunakan untuk menghasilkan string
tersebut. Fungsi ini memiliki parameter untuk warna, transparansi,
Phong Shading, dan sebagainya.


Perhatikan bahwa lingkungan Povray menggunakan sistem koordinat yang
berbeda. Antarmuka ini menerjemahkan seluruh koordinat ke dalam sistem
Povray. Dengan demikian, kita tetap dapat menggunakan sistem koordinat
Euler, dengan sumbu z mengarah vertikal ke atas serta sumbu x, y, dan
z mengikuti orientasi tangan kanan.


Kita perlu memuat berkas Povray terlebih dahulu.


\>load povray;


Pastikan direktori bin Povray sudah berada di dalam path. Jika belum,
ubah variabel berikut agar berisi lokasi program Povray.


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Untuk mendapatkan gambaran awal, kita akan menggambar sebuah fungsi
sederhana. Perintah berikut menghasilkan berkas Povray di direktori
pengguna, kemudian menjalankan Povray untuk melakukan ray tracing
terhadap berkas tersebut. 


Jika perintah berikut dijalankan, antarmuka grafis Povray seharusnya
terbuka, menjalankan berkas, kemudian menutup secara otomatis. Karena
alasan keamanan, kita akan ditanya apakah ingin mengizinkan berkas exe
tersebut dijalankan. Kita dapat menekan tombol Cancel untuk
menghentikan pertanyaan selanjutnya. Kita mungkin juga perlu menekan
tombol OK pada jendela Povray untuk mengonfirmasi dialog awal saat
Povray dijalankan.


\>plot3d("x^2+y^2",zoom=2):


![images/TugasApkom5_Hasan25030630097-056.png](images/TugasApkom5_Hasan25030630097-056.png)

\>pov3d("x^2+y^2",zoom=3);


![images/TugasApkom5_Hasan25030630097-057.png](images/TugasApkom5_Hasan25030630097-057.png)

Kita dapat membuat fungsi menjadi transparan dan menambahkan
karakteristik permukaan lainnya. Kita juga dapat menambahkan
garis-garis level pada plot fungsi.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


![images/TugasApkom5_Hasan25030630097-058.png](images/TugasApkom5_Hasan25030630097-058.png)

Terkadang, penskalaan fungsi perlu dinonaktifkan agar kita dapat
mengatur skala fungsi secara manual. 


Kita menggambar himpunan titik pada bidang kompleks, di mana hasil
kali jarak setiap titik terhadap 1 dan -1 sama dengan 1.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


![images/TugasApkom5_Hasan25030630097-059.png](images/TugasApkom5_Hasan25030630097-059.png)

# Plotting with Coordinates

Selain menggunakan fungsi, kita juga dapat menggambar menggunakan
koordinat. Seperti pada plot3d, kita memerlukan tiga matriks untuk
mendefinisikan objek. 


Pada contoh berikut, kita memutar suatu fungsi terhadap sumbu z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


![images/TugasApkom5_Hasan25030630097-060.png](images/TugasApkom5_Hasan25030630097-060.png)

Pada contoh berikut, kita menggambar gelombang teredam. Kita
menghasilkan gelombang tersebut menggunakan bahasa matriks Euler. 


Kita juga menunjukkan cara menambahkan objek lain ke dalam suatu scene
pov3d. Untuk pembuatan objek, lihat contoh-contoh berikutnya. 


Perhatikan bahwa plot3d melakukan penskalaan pada plot agar sesuai
dengan kubus satuan (unit cube).


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


![images/TugasApkom5_Hasan25030630097-061.png](images/TugasApkom5_Hasan25030630097-061.png)

Dengan metode shading tingkat lanjut dari Povray, jumlah titik yang
sangat sedikit dapat menghasilkan permukaan yang sangat halus.
Ketidaksempurnaan teknik ini mungkin hanya terlihat pada bagian batas
dan bayangan. 


Untuk melakukan hal tersebut, kita perlu menambahkan vektor normal
pada setiap titik matriks.


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

Persamaan permukaannya adalah [x,y,Z]. Kita menghitung dua turunan
terhadap x dan y, kemudian mengambil hasil perkalian silang (cross
product) dari keduanya sebagai vektor normal.


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Kita mendefinisikan vektor normal sebagai hasil perkalian silang dari
kedua turunan tersebut, kemudian mendefinisikan fungsi koordinatnya.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

Kita hanya menggunakan 25 titik.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


![images/TugasApkom5_Hasan25030630097-062.png](images/TugasApkom5_Hasan25030630097-062.png)

Berikut adalah Trefoil Knot yang dibuat oleh A. Busser menggunakan
Povray. Terdapat versi yang telah disempurnakan dalam kumpulan contoh.


  <a href="Examples\Trefoil Knot.html">Trefoil Knot</a>  

Agar hasilnya terlihat bagus tanpa menggunakan terlalu banyak titik,
kita menambahkan vektor normal. Kita menggunakan Maxima untuk
menghitung vektor normal tersebut. Pertama, kita mendefinisikan tiga
fungsi koordinat sebagai ekspresi simbolik.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Selanjutnya, kita menentukan dua vektor turunan terhadap x dan y.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Kemudian, kita menentukan vektor normal, yaitu hasil perkalian silang
dari kedua vektor turunan tersebut.


\>dn &= crossproduct(dx,dy);


Sekarang kita menghitung seluruh nilai tersebut secara numerik.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Vektor-vektor normal diperoleh dengan mengevaluasi ekspresi simbolik
dn[i] untuk i=1,2,3. 


Sintaks yang digunakan adalah &amp;"expression"(parameters). Ini merupakan
alternatif dari metode pada contoh sebelumnya, yaitu dengan terlebih
dahulu mendefinisikan ekspresi simbolik NX, NY, dan NZ.


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


![images/TugasApkom5_Hasan25030630097-063.png](images/TugasApkom5_Hasan25030630097-063.png)

Kita juga dapat menghasilkan kisi dalam tiga dimensi.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


![images/TugasApkom5_Hasan25030630097-064.png](images/TugasApkom5_Hasan25030630097-064.png)

Dengan povgrid(), kita juga dapat membuat kurva.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


![images/TugasApkom5_Hasan25030630097-065.png](images/TugasApkom5_Hasan25030630097-065.png)

# Povray Objects

Pada bagian sebelumnya, kita menggunakan pov3d untuk menggambar
permukaan. Antarmuka Povray pada Euler juga dapat menghasilkan
objek-objek Povray. Objek-objek tersebut disimpan sebagai string di
dalam Euler dan perlu dituliskan ke dalam berkas Povray. 


Kita memulai keluaran dengan povstart().


\>povstart(zoom=4);


Pertama, kita mendefinisikan tiga silinder dan menyimpannya sebagai
string di dalam Euler.




Fungsi povx() dan fungsi sejenisnya hanya mengembalikan vektor
[1,0,0], sehingga kita sebenarnya dapat menggunakan vektor tersebut
secara langsung.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
String tersebut berisi kode Povray yang pada tahap ini tidak perlu
kita pahami.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

Seperti yang dapat dilihat, kita menambahkan tekstur pada objek-objek
tersebut dengan tiga warna yang berbeda. 


Hal ini dilakukan menggunakan povlook(), yang mengembalikan string
berisi kode Povray terkait. Kita dapat menggunakan warna bawaan Euler
atau menentukan warna sendiri. Kita juga dapat menambahkan
transparansi atau mengubah cahaya sekitar (ambient light).


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Sekarang kita mendefinisikan objek irisan (intersection) dan
menuliskan hasilnya ke dalam berkas.


\>writeln(povintersection([c1,c2,c3]));


Irisan dari tiga silinder cukup sulit divisualisasikan jika kita belum
pernah melihatnya sebelumnya.


\>povend;


![images/TugasApkom5_Hasan25030630097-066.png](images/TugasApkom5_Hasan25030630097-066.png)

Fungsi-fungsi berikut menghasilkan fraktal secara rekursif.




Fungsi pertama menunjukkan bagaimana Euler menangani objek Povray
sederhana. Fungsi povbox() mengembalikan string yang berisi koordinat
kotak, tekstur, dan karakteristik permukaannya.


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


![images/TugasApkom5_Hasan25030630097-067.png](images/TugasApkom5_Hasan25030630097-067.png)

Operasi selisih (difference) memungkinkan kita memotong satu objek
dari objek lainnya. Seperti operasi irisan, operasi ini merupakan
bagian dari objek CSG (Constructive Solid Geometry) pada Povray.


\>povstart(light=[5,-5,5],fade=10);


Untuk demonstrasi ini, kita mendefinisikan objek langsung di Povray,
bukan menggunakan string di Euler. Definisi tersebut langsung
dituliskan ke dalam berkas.


Koordinat kotak bernilai -1 berarti [-1,-1,-1].


\>povdefine("mycube",povbox(-1,1));


Kita dapat menggunakan objek ini di dalam povobject(), yang
mengembalikan string seperti biasanya.


\>c1=povobject("mycube",povlook(red));


Kita membuat kubus kedua, kemudian sedikit memutar dan mengubah
skalanya.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);


Selanjutnya, kita mengambil selisih dari kedua objek tersebut.


\>writeln(povdifference(c1,c2));


Sekarang tambahkan tiga sumbu.


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


![images/TugasApkom5_Hasan25030630097-068.png](images/TugasApkom5_Hasan25030630097-068.png)

# Implicit Functions

Povray dapat menggambar himpunan titik yang memenuhi (f(x,y,z)=0),
sama seperti parameter implicit pada plot3d. Namun, hasilnya terlihat
jauh lebih baik.


Sintaks untuk fungsi-fungsi tersebut sedikit berbeda. Kita tidak dapat
menggunakan keluaran dari Maxima atau ekspresi Euler secara langsung.


\>povstart(angle=70°,height=50°,zoom=4);

\>c=0.1; d=0.1; ...  
\>   writeln(povsurface("(pow(pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d",povlook(red))); ...  
\>   povend();


    Error : Povray error!
    
    Error generated by error() command
    
    povray:
        error("Povray error!");
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(angle=25°,height=10°); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


![images/TugasApkom5_Hasan25030630097-069.png](images/TugasApkom5_Hasan25030630097-069.png)

\>povstart(angle=70°,height=50°,zoom=4);


Buat permukaan implisit. Perhatikan bahwa sintaks ekspresinya berbeda.


\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


![images/TugasApkom5_Hasan25030630097-070.png](images/TugasApkom5_Hasan25030630097-070.png)

# Mesh Object

Pada contoh ini, kita menunjukkan cara membuat objek mesh dan
menggambarnya dengan informasi tambahan. 


Kita ingin memaksimumkan (xy) dengan syarat (x+y=1), sekaligus
menunjukkan persinggungan garis-garis level secara tangensial.


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


Kita tidak dapat menyimpan objek tersebut dalam sebuah string seperti
sebelumnya karena ukurannya terlalu besar. Oleh karena itu, kita
mendefinisikan objek di dalam berkas Povray menggunakan declare. 


Fungsi povtriangle() melakukan hal ini secara otomatis. Fungsi
tersebut juga dapat menerima vektor normal, seperti pada pov3d().




Perintah berikut mendefinisikan objek mesh dan langsung menuliskannya
ke dalam berkas.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Sekarang kita mendefinisikan dua cakram yang akan diiris dengan
permukaan tersebut.


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Tuliskan permukaan dikurangi kedua cakram tersebut.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Tuliskan kedua hasil irisannya.


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Tuliskan sebuah titik pada nilai maksimum.


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Tambahkan sumbu dan akhiri proses.


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


![images/TugasApkom5_Hasan25030630097-071.png](images/TugasApkom5_Hasan25030630097-071.png)

# Anaglyphs in Povray

Untuk menghasilkan anaglif yang dapat dilihat menggunakan kacamata
merah-sian, Povray harus dijalankan dua kali dari posisi kamera yang
berbeda. Povray akan menghasilkan dua berkas Povray dan dua berkas
PNG, yang kemudian dimuat menggunakan fungsi loadanaglyph().




Tentu saja, kita memerlukan kacamata merah-sian agar dapat melihat
contoh-contoh berikut dengan benar.




Fungsi pov3d() memiliki opsi sederhana untuk menghasilkan anaglif.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


![images/TugasApkom5_Hasan25030630097-072.png](images/TugasApkom5_Hasan25030630097-072.png)

Jika kita membuat scene yang berisi objek-objek, pembuatan scene
tersebut perlu ditempatkan di dalam sebuah fungsi. Kemudian, fungsi
tersebut dijalankan dua kali dengan nilai parameter anaglif yang
berbeda.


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
Fungsi povanaglyph() melakukan seluruh proses tersebut. Parameternya
merupakan gabungan dari parameter povstart() dan povend().


\>povanaglyph("myscene",zoom=4.5);


![images/TugasApkom5_Hasan25030630097-073.png](images/TugasApkom5_Hasan25030630097-073.png)

Antarmuka Povray pada Euler menyediakan banyak objek. Namun, kita
tidak terbatas pada objek-objek tersebut. Kita dapat membuat objek
sendiri, baik dengan menggabungkan objek lain maupun dengan membuat
objek yang sepenuhnya baru.




Kita akan mendemonstrasikan sebuah torus. Perintah Povray untuk objek
ini adalah "torus". Oleh karena itu, kita mengembalikan sebuah string
yang berisi perintah tersebut beserta parameternya. 


Perhatikan bahwa torus selalu berpusat di titik asal koordinat.


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Berikut adalah torus pertama kita.


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Mari kita gunakan objek ini untuk membuat torus kedua yang digeser dan
diputar.


\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Sekarang kita tempatkan objek-objek tersebut ke dalam sebuah scene.
Untuk tampilannya, kita menggunakan Phong Shading.


\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>  
 &gt;povend();  

Perintah tersebut akan menjalankan program Povray. Namun, jika terjadi
kesalahan, pesan kesalahan tidak akan ditampilkan. Oleh karena itu,
sebaiknya gunakan.


 &gt;povend(&lt;exit);  

jika ada sesuatu yang tidak berjalan dengan benar. Perintah ini akan
membiarkan jendela Povray tetap terbuka.


\>povend(h=320,w=480);


![images/TugasApkom5_Hasan25030630097-074.png](images/TugasApkom5_Hasan25030630097-074.png)

Berikut adalah contoh yang lebih rumit. Kita menyelesaikan masalah


Kemudian, kita menampilkan titik-titik layak dan nilai optimum dalam
plot 3D.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Pertama, mari kita periksa apakah contoh ini memiliki solusi.


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Ya, contoh ini memiliki solusi. 


Selanjutnya, kita mendefinisikan dua objek. Objek pertama adalah
bidang 


\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Kemudian, kita mendefinisikan irisan dari seluruh setengah ruang dan
sebuah kubus.


\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
Sekarang kita dapat menggambar scene tersebut.


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>  
Berikutnya adalah sebuah lingkaran di sekitar titik optimum.


\>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));


Kemudian, sebuah panah yang menunjukkan arah menuju titik optimum.


\>writeln(povarrow(x,c\*0.5,povlook(red)));


Kita menambahkan teks pada layar. Teks merupakan objek 3D. Oleh karena
itu, kita perlu menempatkan dan memutarnya sesuai dengan sudut pandang
kita.


\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


![images/TugasApkom5_Hasan25030630097-075.png](images/TugasApkom5_Hasan25030630097-075.png)

# More Examples

Kita dapat menemukan beberapa contoh Povray lainnya pada Euler di
dalam berkas-berkas berikut.


  <a href="Examples/Dandelin Spheres.html">Examples/Dandelin Spheres</a>  

  <a href="Examples/Donat Math.html">Examples/Donat Math</a>  

  <a href="Examples/Trefoil Knot.html">Examples/Trefoil Knot</a>  

  <a href="Examples/Optimization by Affine Scaling.html">Examples/Optimization by Affine Scaling</a>  

