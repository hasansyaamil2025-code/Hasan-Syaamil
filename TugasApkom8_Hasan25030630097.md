# EMT untuk Statistika
Notebook ini mendemonstrasikan berbagai plot statistik, pengujian
(test), dan distribusi utama yang tersedia dalam Euler.


Mari kita mulai dengan statistika deskriptif. Materi ini bukanlah
pengantar statistika. Oleh karena itu, diperlukan sedikit pengetahuan
dasar statistika untuk memahami penjelasan secara lebih mendalam.


Misalkan kita memiliki data hasil pengukuran berikut. Kita ingin
menghitung nilai rata-rata (mean) dan standar deviasi sampel (measured
standard deviation).


\> M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Kita dapat membuat grafik box-and-whiskers plot atau boxplot untuk
menggambarkan sebaran data. Pada contoh ini, tidak terdapat nilai
pencilan (outlier).


\>aspect(1.75); boxplot(M):


![images/TugasApkom8_Hasan25030630097-001.png](images/TugasApkom8_Hasan25030630097-001.png)

Selanjutnya, kita akan menghitung probabilitas bahwa suatu nilai lebih
besar dari 1005, dengan asumsi bahwa data pengukuran mengikuti
distribusi normal.


Semua fungsi distribusi dalam Euler diakhiri dengan dis dan digunakan
untuk menghitung distribusi probabilitas kumulatif (CDF).


Fungsi distribusi normal dituliskan sebagai berikut:


Kita ingin menghitung probabilitas nilai yang lebih besar dari 1005.
Oleh karena itu, digunakan komplemen dari probabilitas kumulatif.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Pada contoh berikutnya, kita menggunakan data jumlah laki-laki yang
dikelompokkan ke dalam beberapa rentang ukuran.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut adalah kode untuk membuat grafik distribusi dari data
tersebut.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/TugasApkom8_Hasan25030630097-002.png](images/TugasApkom8_Hasan25030630097-002.png)

Data mentah seperti ini dapat disimpan dalam sebuah tabel.


Tabel merupakan metode untuk menyimpan data statistik. Tabel yang akan
dibuat memiliki tiga kolom, yaitu:


Awal interval (Start of range).


Akhir interval (End of range).


Jumlah laki-laki pada interval tersebut (Number of men in the range).


Tabel dapat ditampilkan dengan judul kolom. Untuk menentukan judul
tersebut, kita menggunakan vektor yang berisi teks.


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

Jika kita ingin menghitung nilai rata-rata dan statistik lainnya dari
data berkelompok, kita perlu menghitung titik tengah setiap interval.


Kita dapat menggunakan dua kolom pertama dari tabel untuk menghitung
titik tengah tersebut.


\>(T[,1]+T[,2])/2 // the midpoint of each interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Cara lain yang lebih praktis adalah menggunakan fungsi fold() dengan
vektor [0.5,0.5].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Setelah memperoleh titik tengah interval, kita dapat menghitung nilai
rata-rata dan deviasi sampel dengan mempertimbangkan frekuensi setiap
interval.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Selanjutnya, kita akan menambahkan kurva distribusi normal ke dalam
grafik batang sebelumnya.


Rumus distribusi normal dengan rata-rata (m) dan standar deviasi (d)
adalah:


Karena nilai distribusi normal berada di antara 0 dan 1, kurva perlu
dikalikan dengan empat kali jumlah seluruh data agar dapat ditampilkan
pada skala grafik batang.


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/TugasApkom8_Hasan25030630097-003.png](images/TugasApkom8_Hasan25030630097-003.png)

# Tables

Pada direktori notebook ini terdapat sebuah file bernama table.dat.
Data di dalamnya merupakan hasil survei.


Empat baris pertama dari file tersebut dapat ditampilkan menggunakan
perintah berikut.


\>printfile("table.dat",4);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    printfile:
        open(filename,"r");

Tabel tersebut memiliki tujuh kolom yang berisi angka atau token
(teks).


Kita ingin membaca tabel dari file tersebut. Pertama, kita membuat
terjemahan sendiri untuk token-token yang digunakan.


Untuk melakukannya, kita mendefinisikan kumpulan token. Fungsi
strtokens() digunakan untuk mengambil sekumpulan token dari sebuah
teks.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Now we read the table with these translations.


Setelah membuat kumpulan token, kita dapat membaca tabel dengan
menerapkan terjemahan tersebut.


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

\>load over statistics;


For printing, we need to specify the same token sets. We print the first four lines only.


\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


    MT is not a variable!
    Error in:
    writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,to ...
                       ^

The dots "." represent values, which are not available.


If we do not want to specify the tokens for the translation in
advance, we only need to specify, which columns contain tokens and not
numbers.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

The function readtable() now returns a set of tokens.


\>tok


    Variable tok not found!
    Error in:
    tok ...
       ^

Tabel berisi data dari file yang tokennya telah diterjemahkan menjadi
angka.


String khusus NA="." ditafsirkan sebagai Not Available atau data tidak
tersedia. Nilai tersebut akan diubah menjadi NAN (Not a Number) di
dalam tabel.


Terjemahan ini dapat diubah menggunakan parameter NA dan NAval.


\>MT[1]


    MT is not a variable!
    Error in:
    MT[1] ...
         ^

Berikut adalah cara menampilkan isi tabel yang tokennya telah diubah
menjadi angka.


\>writetable(MT,wc=5)


    Variable or function MT not found.
    Error in:
    writetable(MT,wc=5) ...
                 ^

Untuk mempermudah penggunaan, hasil dari readtable() dapat dimasukkan
ke dalam sebuah list.


\>Table={{readtable("table.dat",ctok=ctok)}};


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Dengan menggunakan kolom token dan daftar token yang telah dibaca dari
file, kita dapat menampilkan tabel kembali.


\>writetable(Table,ctok=ctok,wc=5);


    Variable or function Table not found.
    Error in:
    writetable(Table,ctok=ctok,wc=5); ...
                    ^

Fungsi tablecol() digunakan untuk mengambil nilai dari kolom tabel.
Fungsi ini juga dapat mengembalikan indeks baris yang memiliki nilai
valid pada kolom tersebut.


\>{c,i}=tablecol(MT,[5,6]);


    Variable or function MT not found.
    Error in:
    {c,i}=tablecol(MT,[5,6]); ...
                     ^

Hasil tersebut dapat digunakan untuk mengambil kolom tertentu dan
membentuk tabel baru.


\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


    Variable or function i not found.
    Error in:
    j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok) ...
                              ^

Untuk mengambil kembali tabel dari dalam list Table, gunakan:


\>MT=Table[1];


    Table is not a variable!
    Error in:
    MT=Table[1]; ...
               ^

Kita juga dapat menggunakan tablecol() untuk menghitung nilai
rata-rata suatu kolom.


\>mean(tablecol(MT,6))


    Variable or function MT not found.
    Error in:
    mean(tablecol(MT,6)) ...
                    ^

Fungsi getstatistics() mengembalikan elemen-elemen unik dalam sebuah
vektor beserta jumlah kemunculannya.


Pada contoh berikut, kita menghitung kemunculan token m dan f pada
kolom kedua tabel.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    Variable or function MT not found.
    Error in:
    {xu,count}=getstatistics(tablecol(MT,2)); xu, count, ...
                                        ^

Hasilnya dapat ditampilkan dalam tabel baru.


\>writetable(count',labr=tok[xu])


    Variable count not found!
    Error in:
    writetable(count',labr=tok[xu]) ...
                     ^

Fungsi selecttable() disebut dalam materi sebagai fungsi untuk
menghasilkan tabel baru berdasarkan pemilihan nilai pada kolom
tertentu.


Pertama, kita mencari indeks dari dua token, yaitu g dan vg, pada
tabel token.


\>v:=indexof(tok,["g","vg"])


    Variable or function tok not found.
    Error in:
    v:=indexof(tok,["g","vg"]) ...
                  ^

Selanjutnya, kita memilih baris tabel yang kolom kelimanya memiliki
salah satu nilai tersebut.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


    Variable or function MT not found.
    Error in:
    MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5); ...
                         ^

Untuk menampilkan tabel hasil pemilihan dan pengurutan:


\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


    Variable or function i not found.
    Error in:
    writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7); ...
                    ^

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom dari
tabel. Oleh karena itu, kita mengambil kolom kedua dan keempat,
kemudian mengurutkan tabel.


\>i=sortedrows(MT,[2,4]);  ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


    Variable or function MT not found.
    Error in:
    i=sortedrows(MT,[2,4]);    writetable(tablecol(MT[i],[2,4])',c ...
                   ^

Dengan getstatistics(), kita juga dapat menghubungkan jumlah
kemunculan nilai pada dua kolom.


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


    Variable or function MT not found.
    Error in:
    MT24=tablecol(MT,[2,4]); {xu1,xu2,count}=getstatistics(MT24[1] ...
                    ^

Tabel dapat ditulis atau disimpan ke dalam sebuah file.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


    Variable or function count not found.
    Error in:
    filename="test.dat"; writetable(count,labr=tok[xu1],labc=tok[x ...
                                         ^

Setelah itu, tabel dapat dibaca kembali dari file.


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


    Could not open the file
    test.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Setelah selesai, file dapat dihapus menggunakan perintah:


\>fileremove(filename);


# Distributions

Dengan menggunakan plot2d, kita dapat membuat grafik distribusi dari
data eksperimen dengan mudah.


\>p=normal(1,1000); //1000 random normal-distributed sample p

\>plot2d(p,distribution=20,style="\\/"); // plot the random sample p

\>plot2d("qnormal(x,0,1)",add=1): // add the standard normal distribution plot


![images/TugasApkom8_Hasan25030630097-004.png](images/TugasApkom8_Hasan25030630097-004.png)

Perlu diperhatikan perbedaan antara grafik batang yang menggambarkan
sampel dan kurva normal yang menggambarkan distribusi teoretis.


Ketiga perintah tersebut dapat dijalankan kembali untuk melihat hasil
pengambilan sampel yang berbeda.


Berikut adalah perbandingan 10 simulasi, yang masing-masing terdiri
dari 1.000 nilai berdistribusi normal, menggunakan boxplot.


\>p=normal(10,1000); boxplot(p):


![images/TugasApkom8_Hasan25030630097-005.png](images/TugasApkom8_Hasan25030630097-005.png)

Euler memiliki fungsi intrandom untuk menghasilkan bilangan bulat
acak.


Kita akan menggunakannya untuk mensimulasikan pelemparan dadu dan
membuat grafik distribusinya.


Fungsi getmultiplicities(v,x) digunakan untuk menghitung berapa kali
setiap elemen pada v muncul di dalam x. Selanjutnya, hasilnya
ditampilkan menggunakan columnsplot().


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


![images/TugasApkom8_Hasan25030630097-006.png](images/TugasApkom8_Hasan25030630097-006.png)

Fungsi intrandom(n,m,k) menghasilkan bilangan bulat yang terdistribusi
secara seragam dari 1 hingga k.


Selain itu, Euler juga menyediakan randpint() untuk menghasilkan
bilangan bulat acak berdasarkan distribusi probabilitas tertentu.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [391,  96,  513]

Euler dapat menghasilkan bilangan acak dari berbagai distribusi
lainnya.


Sebagai contoh, kita menggunakan distribusi eksponensial.


Variabel acak kontinu (X) dikatakan memiliki distribusi eksponensial
apabila fungsi kepadatannya (PDF) adalah:




Dengan parameter:


\>plot2d(randexponential(1,1000,2),\>distribution):


![images/TugasApkom8_Hasan25030630097-007.png](images/TugasApkom8_Hasan25030630097-007.png)

Untuk banyak jenis distribusi, Euler dapat menghitung fungsi
distribusi dan fungsi inversnya.


\>plot2d("normaldis",-4,4): 


![images/TugasApkom8_Hasan25030630097-008.png](images/TugasApkom8_Hasan25030630097-008.png)

Berikut adalah salah satu cara untuk menggambar kuantil.


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/TugasApkom8_Hasan25030630097-009.png](images/TugasApkom8_Hasan25030630097-009.png)



Probabilitas bahwa suatu nilai berada di antara 2 dan 5 dapat dihitung
menggunakan selisih dua nilai distribusi kumulatif.


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Perhitungan yang sama dapat dilakukan secara numerik menggunakan
integral berikut:


\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Selanjutnya, kita akan membandingkan distribusi binomial dengan
distribusi normal yang memiliki nilai rata-rata dan deviasi yang sama.


Fungsi invbindis() digunakan untuk menghitung nilai invers distribusi
binomial melalui interpolasi linear antara nilai-nilai bilangan bulat.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi qchidis() merupakan fungsi kepadatan (density) dari distribusi
chi-square.


Euler dapat menerapkan fungsi tersebut pada vektor. Dengan demikian,
kita dapat menggambar beberapa distribusi chi-square dengan derajat
kebebasan yang berbeda dalam satu grafik.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/TugasApkom8_Hasan25030630097-010.png](images/TugasApkom8_Hasan25030630097-010.png)

Euler memiliki fungsi yang dapat digunakan untuk menghitung distribusi
secara akurat. Kita dapat memeriksa hasil chidis() dengan
membandingkannya terhadap hasil integral.


Penamaan fungsi dalam Euler dibuat agar konsisten, yaitu:


- chidis() digunakan untuk menghitung distribusi chi-square.


- invchidis() digunakan untuk menghitung invers distribusi chi-square.


- qchidis() digunakan untuk menghitung kepadatan distribusi
chi-square.


- chicdis() digunakan untuk menghitung komplemen distribusi atau
probabilitas ekor atas (upper tail).


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# Discrete Distributions (Distribusi Diskret)

Untuk membuat distribusi diskret, langkah pertama adalah menentukan
fungsi distribusinya.


First we set the distribution function.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Vektor wd berisi batas-batas probabilitas kumulatif untuk enam
kemungkinan hasil.


Peluang menghasilkan nilai ke-i ditentukan oleh selisih:


wd[i+1]-wd[i]


Distribusi ini hampir menyerupai distribusi seragam (uniform
distribution), yaitu distribusi yang memberikan peluang hampir sama
untuk setiap hasil.


Fungsi find(v,x) digunakan untuk mencari posisi nilai x dalam vektor
v. Fungsi tersebut juga dapat digunakan untuk vektor nilai.


\>function wrongdice (n,m) := find(wd,random(n,m))


Kesalahan tersebut sulit terlihat apabila percobaan dilakukan dalam
jumlah sedikit. Namun, ketika jumlah percobaan sangat besar,
ketidakseimbangan distribusi akan terlihat.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/TugasApkom8_Hasan25030630097-011.png](images/TugasApkom8_Hasan25030630097-011.png)

Untuk mengetahui apakah suatu generator bilangan acak menghasilkan
distribusi seragam, EMT menyediakan cara pemeriksaan menggunakan
frekuensi relatif.


\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
Penjelasan perintah:


- max(v): menentukan nilai maksimum dalam data.


- cols(v): menghitung jumlah elemen pada vektor.


- getfrequencies(v,1:K): menghitung frekuensi kemunculan setiap nilai
dari 1 sampai K.


- fr/n: mengubah frekuensi menjadi frekuensi relatif.


- max(...): mengambil nilai terbesar dari selisih frekuensi relatif
terhadap peluang seragam.


- return: mengembalikan hasil pemeriksaan.


Catatan: Pada rumus sumber, yang diperiksa adalah besar penyimpangan
frekuensi. Bentuk kode EMT di atas mengikuti penulisan asli notebook.


\>checkrandom(wrongdice(1,1000000))


    0

And it accepts the built-in random generator.


\>checkrandom(intrandom(1,1000000,6))


    1

Distribusi binomial digunakan untuk menghitung peluang banyaknya
keberhasilan dalam sejumlah percobaan tertentu.


\>bindis(410,1000,0.4)


    0.751401349654

Artinya, peluang memperoleh 410 keberhasilan atau kurang dari 410
keberhasilan dalam 1.000 percobaan, dengan peluang keberhasilan 0,4
pada setiap percobaan, adalah sekitar 75,14%.EMT juga menyediakan
fungsi untuk menghitung interval kepercayaan parameter probabilitas
menggunakan metode Clopper-Pearson.


Metode ini menggunakan fungsi invers Beta untuk menentukan batas
interval kepercayaan.


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

The following commands are the direct way to get the above result. But for large n, the direct
summation is not accurate and slow.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

By the way, invbinsum() computes the inverse of binomialsum().


\>invbindis(0.75,1000,0.4)


    409.932733047

Distribusi hipergeometrik digunakan ketika pengambilan sampel
dilakukan tanpa pengembalian dari suatu populasi terbatas.


Dalam contoh permainan Bridge, diasumsikan terdapat lima kartu
tertentu dari total 52 kartu yang dibagikan kepada dua pemain dengan
total 26 kartu.


Kita ingin menghitung peluang memperoleh distribusi kartu yang lebih
buruk daripada 3:2, misalnya:


0:5


1:4


4:1


5:0


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

Simulasi multinomial dapat digunakan untuk memahami bagaimana
frekuensi beberapa kategori berubah ketika percobaan acak dilakukan
berulang kali.


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 
              373           109           518 
              418           108           474 
              392           116           492 
              404            93           503 
              379           114           507 
              404           107           489 

# Plotting Data (Visualisasi Data)

Pada bagian ini, notebook menggunakan data hasil pemilihan umum Jerman
sejak tahun 1990 untuk memperkenalkan berbagai teknik visualisasi
dalam EMT.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Setiap baris menunjukkan data pada tahun pemilihan umum tertentu.


Selanjutnya, kita membuat vektor nama partai.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Let us print the percentages nicely.


First we extract the necessary columns. Columns 3 to 7 are the seats of each party, and column
2 is the total number of seats. column is the year of the election.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Then we print the statistics in table form. We use the names as column headers, and the years
as headers for the rows. The default width for the columns is wc=10, but we prefer a denser
output. The columns will be expanded for the labels of the columns, if necessary.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

The following matrix multiplication extracts the sum of the percentages of the two big parties
showing that the small parties have gained footage in the parliament until 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

There is also a simple statistical plot. We use it to display lines and points simultaneously.
The alternative is to call plot2d twice with &gt;add.


\>statplot(YT,BT1,"b"):


![images/TugasApkom8_Hasan25030630097-012.png](images/TugasApkom8_Hasan25030630097-012.png)

Define some colors for each party.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Now we can plot the results of the 2009 election and the changes into one plot using figure.
We can add a vector of columns to each plot.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


![images/TugasApkom8_Hasan25030630097-013.png](images/TugasApkom8_Hasan25030630097-013.png)

Data plots combine rows of statistical data in one plot.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/TugasApkom8_Hasan25030630097-014.png](images/TugasApkom8_Hasan25030630097-014.png)

A 3D columns plot shows rows of statistical data in form of columns. We provide labels for the
rows and the columns. angle is the viewing angle.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30°,ccols=CP):


![images/TugasApkom8_Hasan25030630097-015.png](images/TugasApkom8_Hasan25030630097-015.png)

Another representation is the mosaic plot. Note that the columns of the plot represent the
columns of the matrix here. Because of the length of the label CDU/CSU, we take a smaller
window than usual.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


![images/TugasApkom8_Hasan25030630097-016.png](images/TugasApkom8_Hasan25030630097-016.png)

We can also do a pie chart. Since black and yellow form a coalition, we reorder the elements.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/TugasApkom8_Hasan25030630097-017.png](images/TugasApkom8_Hasan25030630097-017.png)

Here is another kind of plot.


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/TugasApkom8_Hasan25030630097-018.png](images/TugasApkom8_Hasan25030630097-018.png)

Some plots in plot2d are good for statics. Here is an impulse plot of random data, uniformly
distributed in [0,1].


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/TugasApkom8_Hasan25030630097-019.png](images/TugasApkom8_Hasan25030630097-019.png)

But for exponentially distributed data, we may need a logarithmic plot.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


![images/TugasApkom8_Hasan25030630097-020.png](images/TugasApkom8_Hasan25030630097-020.png)

The function columnsplot() is easier to use, since it needs just a vector of values. Moreover,
it can set its labels to anything we want, we demonstrated this already in this tutorial.


Here is another application, where we count characters in a sentence and plot a statistics.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


![images/TugasApkom8_Hasan25030630097-021.png](images/TugasApkom8_Hasan25030630097-021.png)

It is also possible to manually set axes.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


![images/TugasApkom8_Hasan25030630097-022.png](images/TugasApkom8_Hasan25030630097-022.png)

The following is a way to plot the frequencies of numbers in a vector.


We create a vector of integer random numbers 1 to 6.


\>v:=intrandom(1,10,10)


    [3,  3,  7,  1,  10,  2,  7,  2,  8,  2]

Then extract the unique numbers in v.


\>vu:=unique(v)


    [1,  2,  3,  7,  8,  10]

And plot the frequencies in a columns plot.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/TugasApkom8_Hasan25030630097-023.png](images/TugasApkom8_Hasan25030630097-023.png)

We want to demonstrate functions for the empirical distribution of values.


\>x=normal(1,20);


The function empdist(x,vs) needs a sorted array of values. So we have to sort x before we can
use it.


\>xs=sort(x);


Then we plot the empirical distribution and some density bars into one plot. Instead of a bar
plot for the distribution we use a sawtooth plot this time.


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


![images/TugasApkom8_Hasan25030630097-024.png](images/TugasApkom8_Hasan25030630097-024.png)

A scatter plot is easy to do in Euler with the usual point plot. The
following graph shows that the X and X+Y are clearly positively
correlated.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/TugasApkom8_Hasan25030630097-025.png](images/TugasApkom8_Hasan25030630097-025.png)

Often, we wish to compare two samples of different distributions. This can be done with a
quantile-quantile-plot.


For a test, we try the student-t distribution and exponential distribution.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/TugasApkom8_Hasan25030630097-026.png](images/TugasApkom8_Hasan25030630097-026.png)

The plot clearly shows that the normal distributed values tend to be smaller at the extreme
ends.


If we have two distributions of different size, we can expand the smaller one or shrink the
larger one. The following function is good for both. It takes the median values with
percentages between 0 and 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Let us compare two equal distributions.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/TugasApkom8_Hasan25030630097-027.png](images/TugasApkom8_Hasan25030630097-027.png)

# Regression and Correlation

Regresi dan korelasi merupakan metode statistik untuk mempelajari
hubungan antara dua variabel atau lebih.


Korelasi digunakan untuk mengukur kekuatan dan arah hubungan
antarvariabel, sedangkan regresi digunakan untuk membentuk model
hubungan yang dapat membantu memperkirakan suatu nilai.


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

Data tersebut memiliki sepuluh pasangan pengamatan.


Selanjutnya, tampilkan koefisien regresi linear.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Fungsi polyfit(x,y,1) digunakan untuk mencari polinomial berderajat
satu atau regresi linear.


Secara umum, persamaan regresi linear adalah:


[=a+bx]


Dengan hasil tersebut, persamaan regresinya adalah:


[=0.733333+0.812121x]


Artinya, model memperkirakan bahwa setiap kenaikan satu satuan X
berkaitan dengan kenaikan nilai Y sekitar 0,812121 satuan.


3.2 Regresi Linear Berbobot


Selain regresi biasa, EMT juga memungkinkan penggunaan bobot untuk
memberikan penekanan lebih besar pada pengamatan tertentu.


Pada contoh ini, bobot dibuat agar nilai-nilai terakhir memiliki
pengaruh lebih besar.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Penjelasan:


w: fungsi bobot.


exp(): fungsi eksponensial.


polyfit(): menghitung koefisien regresi.


w=w(x): menggunakan nilai fungsi bobot untuk setiap pengamatan.


Perbandingan koefisien menunjukkan bahwa regresi berbobot dapat
menghasilkan garis yang berbeda dari regresi biasa.


======================================================================


Kedua garis regresi dapat ditampilkan dalam satu grafik bersama data
pengamatan.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/TugasApkom8_Hasan25030630097-028.png](images/TugasApkom8_Hasan25030630097-028.png)

Penjelasan:


statplot(): menampilkan data pengamatan.


evalpoly(x,p): menghitung nilai berdasarkan polinomial dengan
koefisien p.


evalpoly(x,pw): menghitung nilai berdasarkan koefisien regresi
berbobot.


color=blue: garis regresi biasa berwarna biru.


color=red: garis regresi berbobot berwarna merah.


plot2d(w,1,10,...): menampilkan fungsi bobot.


Grafik membantu melihat perbedaan antara regresi biasa dan regresi
berbobot.


 Membaca Data Survei Siswa  



Contoh berikut menggunakan data survei siswa yang berisi:


Identitas nomor siswa.


Jenis kelamin.


Usia siswa.


Usia ibu.


Usia ayah.


Jumlah saudara kandung.


Data dibaca dari file table1.dat.


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);  ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


    Could not open the file
    table1.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

How do the ages depend on each other? A first impression comes from a pairwise scatterplot.


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


    Variable or function MS not found.
    Error in:
    scatterplots(tablecol(MS,3:5),hd[3:5]): ...
                            ^

It is clear that the age of the father and mother depend on each other. Let us determine and
plot the regression line.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    MS is not a variable!
    Error in:
    cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1) ...
                ^

This is obviously the wrong model. The regression line would be s=17+0.74t, where t is the age
of the mother and s the age of the father. The age difference may depend a little bit on the
age, but not that much.


Rather, we suspect a function like s=a+t. Then a is the mean of the s-t. It is the average age
difference between fathers and mothers.


\>da:=mean(cs[2]-cs[1])


    cs is not a variable!
    Error in:
    da:=mean(cs[2]-cs[1]) ...
                  ^

Let us plot this into one scatter plot.


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


    cs is not a variable!
    Error in:
    plot2d(cs[1],cs[2],&gt;points);  plot2d("evalpoly(x,ps)",color=re ...
                ^

Here is a box plot of the two ages. This only shows, that the ages are different.


\>boxplot(cs,["mothers","fathers"]):


    Variable or function cs not found.
    Error in:
    boxplot(cs,["mothers","fathers"]): ...
              ^

It is interesting that the difference in medians is not as large as the difference in means.


\>median(cs[2])-median(cs[1])


    cs is not a variable!
    Error in:
    median(cs[2])-median(cs[1]) ...
                ^

The correlation coefficient suggests a positive correlation.


\>correl(cs[1],cs[2])


    cs is not a variable!
    Error in:
    correl(cs[1],cs[2]) ...
                ^

The correlation of the ranks is a measure for the same order in both vectors. It is also quite
positive.


\>rankcorrel(cs[1],cs[2])


    cs is not a variable!
    Error in:
    rankcorrel(cs[1],cs[2]) ...
                    ^

# Creating new Functions

Skewness digunakan untuk mengukur tingkat kemencengan atau
ketidaksimetrisan suatu distribusi data.


Rumus yang digunakan dalam notebook adalah:


Dengan:


(n): jumlah data.


(x_i): nilai pengamatan ke-i.


(m): rata-rata data.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
As you see, we can easily use the matrix language to get a very short
and efficient implementation. Let us try this function.


\>data=normal(20); skew(normal(10))


    -1.03341851867

Here is another function, called the Pearson skewness coefficient.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    0.374685157988

# Monte Carlo Simulation

Euler can be used to simulate random events. We have already seen simple examples above. Here
is another one, which simulates 1000 times 3 dice throws, and asks for the distribution of the
sums.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [4,  8,  27,  48,  70,  105,  94,  139,  122,  116,  96,  73,  43,  35,
    13,  7]

We can plot this now.


\>columnsplot(fs,lab=3:18):


![images/TugasApkom8_Hasan25030630097-029.png](images/TugasApkom8_Hasan25030630097-029.png)

To determine the expected distribution is not so easy. We use an advanced recursion for this.


The following function counts the number of ways the number k can be represented as the sum of
n numbers in the range of 1 to m. It works recursively in an obvious way.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Here is the result for three throws of dices.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

We add the expected values to the plot.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


![images/TugasApkom8_Hasan25030630097-030.png](images/TugasApkom8_Hasan25030630097-030.png)

For another simulation, the deviation of the mean value of n 0-1-normal distributed random
variables is 1/sqrt(n).


\>longformat; 1/sqrt(10)


    0.316227766017

Selanjutnya, kita menguji hasil tersebut melalui simulasi. We produce
10000 times 10 random vectors.


\>M=normal(10000,10); dev(mean(M)')


    0.311229033136

\>plot2d(mean(M)',\>distribution):


![images/TugasApkom8_Hasan25030630097-031.png](images/TugasApkom8_Hasan25030630097-031.png)

The median of 10 0-1-normal distributed random numbers has a larger deviation.


\>dev(median(M)')


    0.369103707236

Since we can easily generate random walks, we can simulate the Wiener process. We take 1000
steps of 1000 processes. We then plot the standard deviation and the mean of the n-th step of
these processes together with the expected values in red.


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/TugasApkom8_Hasan25030630097-032.png](images/TugasApkom8_Hasan25030630097-032.png)

# Tests

Pengujian statistika merupakan metode untuk mengevaluasi suatu dugaan
atau hipotesis berdasarkan data pengamatan.


For an example, we test dice throws for uniform distribution. At 600
throws, we got the following values, which we plug into the chi-square
test.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

The chi-square test also has a mode, which uses a Monte Carlo simulation to test the
statistics. The result should be almost the same. The parameter &gt;p interprets the y-vector as
a vector of probabilities.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.496

This error is much too large. So we cannot reject uniform distribution. This does not prove
that our dice was fair. But we cannot reject our hypothesis.


Next we generate 1000 dice throws using the random number generator, and do the same test.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.192550433079

Let us test for the mean value 100 with the t-test.


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.209943330895

The function ttest() needs the mean value, the deviation, the number of data, and the mean
value to test for.


Now let us check two measurements for the same mean. We reject the hypothesis that they have
the same mean, if the result is &lt;0.05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.128794161957

If we add a bias to one distribution, we get more rejections. Repeat this simulation several
times to see the effect.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    2.38407674111e-05

In the next example, we generate 20 random dice throws 100 times and count the ones in it.
There must be 20/6=3.3 ones on average.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.46

We now compare the number of ones with the binomial distribution. First we plot the
distribution of ones.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/TugasApkom8_Hasan25030630097-033.png](images/TugasApkom8_Hasan25030630097-033.png)

\>t=count(R,21);


Then we compute the expected values.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


We have to collect several numbers to get categories, which are big enough.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


The chi-square test rejects the hypothesis that our distribution is a binomial distribution,
if its result is &lt;0.05.


\>chitest(t1,b1)


    0.711841676782

The following example contains results of two groups of persons (male and female, say) voting
for one out of six parties.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

We wish to test for independence of the votes from the sex. The chi^2 table test does this.
The result is way to large to reject independence. So we cannot say, if the voting depends on
the sex from these data.


\>tabletest(A)


    0.990701632326

The following is the expected table, if we assume the observed frequencies of voting.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

We can compute the corrected contingency coefficient. Since it very close to 0, we conclude
that the voting does not depend on the sex.


\>contingency(A)


    0.0427225484717

# Some More Tests

1. Analisis Varians (ANOVA)


Selanjutnya, kita menggunakan analisis varians (F-test) untuk menguji
tiga sampel data yang berdistribusi normal, apakah ketiganya memiliki
nilai rata-rata yang sama.


Metode ini disebut ANOVA (Analysis of Variance) atau analisis varians.
Dalam Euler Math Toolbox (EMT), fungsi yang digunakan adalah
varanalysis().


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Interpretasi Hasil


Hasil pengujian menghasilkan nilai sebesar 0.0138048221371, atau
sekitar 1,38%.


Menurut materi sumber, hasil ini berarti hipotesis bahwa ketiga sampel
memiliki nilai rata-rata yang sama ditolak. Pengujian tersebut
dilakukan dengan tingkat kesalahan sekitar 1,3%.


Dengan kata lain, terdapat bukti statistik bahwa setidaknya terdapat
satu kelompok yang memiliki rata-rata berbeda dari kelompok lainnya.


Catatan konsep: ANOVA menguji kesamaan rata-rata beberapa kelompok.
Hasil ANOVA yang signifikan tidak langsung menunjukkan kelompok mana
yang berbeda; diperlukan pengujian lanjutan untuk mengetahuinya.


2. Median Test


Selain ANOVA, terdapat juga median test atau uji median. Pengujian ini
menolak hipotesis bahwa sampel-sampel memiliki distribusi yang sama
dengan cara menguji median dari seluruh sampel yang digabungkan.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Nilai hasil pengujian adalah sekitar 0,02417 atau 2,42%.


Nilai tersebut menunjukkan adanya perbedaan yang signifikan antara
kedua sampel berdasarkan pengujian median, apabila menggunakan tingkat
signifikansi 5%.


3. Rank Test


Pengujian lain untuk menguji kesamaan adalah rank test atau uji
peringkat. Menurut materi sumber, pengujian ini memiliki kemampuan
yang lebih kuat atau lebih tajam dibandingkan median test.


\>ranktest(a,b)


    0.00199969612469

Hasil pengujian menghasilkan nilai sekitar 0,002 atau 0,2%.


Nilai tersebut menunjukkan adanya perbedaan yang signifikan antara
kedua sampel pada tingkat signifikansi 5%.


Selanjutnya, materi memberikan contoh dua distribusi yang memiliki
nilai rata-rata sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.185921039822

Hasil tersebut menunjukkan nilai sekitar 0,154 atau 15,4%.


Karena nilainya lebih besar dari 0,05, tidak terdapat bukti yang cukup
untuk menolak hipotesis nol pada tingkat signifikansi 5%.


Perlu diperhatikan bahwa hasil ini berasal dari data acak sehingga
dapat berubah ketika perintah dijalankan kembali.


4. Sign Test


Selanjutnya, kita mencoba menyimulasikan dua perlakuan, yaitu a dan b,
yang diterapkan kepada orang-orang yang berbeda.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Signum test atau sign test digunakan untuk menentukan apakah perlakuan
a lebih baik daripada perlakuan b, berdasarkan arah perbedaan antara
pasangan data.


\>signtest(a,b)


    0.0546875

Nilai hasil pengujian adalah sekitar 0,0547 atau 5,47%.


Menurut materi sumber, nilai tersebut menunjukkan tingkat kesalahan
yang terlalu besar untuk menolak hipotesis bahwa perlakuan a sama
baiknya dengan perlakuan b.


Dengan demikian, berdasarkan hasil pengujian ini, belum terdapat bukti
yang cukup untuk menyatakan bahwa perlakuan a lebih baik daripada b
pada tingkat signifikansi 5%.


5. Wilcoxon Test


Pengujian Wilcoxon memiliki kemampuan yang lebih kuat dibandingkan
sign test. Namun, pengujian ini menggunakan nilai kuantitatif dari
perbedaan antara data, bukan hanya arah perbedaannya.


Praktik di EMT


\>wilcoxon(a,b)


    0.0296680599405

Nilai yang diperoleh sekitar 0,0297 atau 2,97%.


Karena nilai tersebut lebih kecil dari 0,05, terdapat bukti yang cukup
untuk menolak hipotesis nol pada tingkat signifikansi 5%.


Selanjutnya, kita mencoba dua pengujian lainnya menggunakan data yang
dibangkitkan secara acak.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.00401721442778

\>wilcoxon(normal(1,20),normal(1,20))


    0.165861445905

# Random Numbers

1. Pengujian Pembangkit Bilangan Acak


Bagian ini membahas pengujian terhadap random number generator atau
pembangkit bilangan acak.


Euler menggunakan pembangkit bilangan acak yang sangat baik, sehingga
menurut materi sumber, kita tidak perlu mengharapkan adanya masalah
pada pembangkit tersebut.


Pertama, kita akan membangkitkan sepuluh juta bilangan acak dalam
rentang 0 sampai 1.


\>n:=10000000; r:=random(1,n);


Selanjutnya, kita menghitung jarak antara bilangan-bilangan yang
nilainya kurang dari 0,05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Dengan demikian, variabel d berisi jarak atau selisih posisi antara
kemunculan bilangan acak yang lebih kecil dari 0,05.


Selanjutnya, kita membuat grafik jumlah kemunculan setiap jarak dan
membandingkannya dengan nilai yang diharapkan.


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/TugasApkom8_Hasan25030630097-034.png](images/TugasApkom8_Hasan25030630097-034.png)

Terakhir, kita menghapus variabel n dari memori EMT.


\>remvalue n;


# Introduction for Users of the R Project

EMT memang tidak ditujukan untuk bersaing dengan R sebagai perangkat
lunak khusus statistika. Namun, EMT juga menyediakan banyak prosedur
dan fungsi statistika. Oleh karena itu, EMT dapat memenuhi kebutuhan
dasar dalam pengolahan dan analisis statistika.


Selain itu, EMT dilengkapi dengan paket numerik dan sistem aljabar
komputer (Computer Algebra System).


Notebook ini ditujukan bagi pengguna yang sudah mengenal R, tetapi
ingin memahami perbedaan sintaks antara EMT dan R. Materi ini
memberikan gambaran mengenai berbagai perbedaan, baik yang terlihat
jelas maupun yang tidak terlalu terlihat.


Selain itu, materi ini juga membahas cara bertukar data antara kedua
sistem tersebut.


Perlu diperhatikan bahwa materi ini masih dalam tahap pengembangan
(work in progress).


Note that this is a work in progress.


# Basic Syntax

1. Membuat Vektor


Hal pertama yang dipelajari ketika menggunakan R adalah cara membuat
sebuah vektor.


Dalam EMT, perbedaan utamanya adalah operator : dapat menggunakan
ukuran langkah (step size). Selain itu, operator tersebut memiliki
tingkat prioritas operasi yang rendah (low binding power).


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Hasil tersebut menunjukkan bahwa EMT dapat membentuk vektor dengan
nilai yang bertambah menggunakan ukuran langkah tertentu.


Dalam contoh ini, nilai bertambah sebesar 0,5, dimulai dari 0 hingga
9.


2. Menggabungkan Vektor


Fungsi c() yang digunakan dalam R tidak tersedia di EMT. Sebagai
gantinya, EMT dapat menggunakan vektor untuk menggabungkan beberapa
elemen atau vektor.


Contoh berikut diambil dari materi Introduction to R yang disertakan
dalam proyek R.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Perintah tersebut menggabungkan vektor x, nilai 0, dan vektor x sekali
lagi menjadi satu vektor.


3. Fungsi seq()


Dalam R, operator titik dua dengan ukuran langkah tertentu digantikan
oleh fungsi seq().


Fungsi serupa dapat dibuat sendiri di EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Dengan demikian, fungsi seq() yang dibuat tersebut menghasilkan vektor
dari 0 sampai -1 dengan penurunan sebesar 0,1 pada setiap langkah.


4. Fungsi rep()


Fungsi rep() yang terdapat dalam R tidak tersedia secara langsung di
EMT.


Untuk masukan berupa vektor, fungsi tersebut dapat dibuat dengan cara
berikut.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Pada contoh tersebut, vektor x digandakan sebanyak dua kali.


5. Operator Penugasan dan Satuan


Dalam EMT, operator = atau := digunakan untuk melakukan penugasan
nilai ke variabel.


Sementara itu, operator -&gt; digunakan untuk satuan.


\>125km -\> " miles"


    77.6713990297 miles

Perintah tersebut mengonversi jarak 125 kilometer menjadi mil.


Materi sumber juga menjelaskan bahwa operator &lt;- untuk penugasan dalam
R dianggap dapat menimbulkan ambiguitas.


\>a=2; a<-4


    0

Materi sumber menjelaskan bahwa ekspresi seperti a&lt;-4&lt;3 dapat
digunakan di R, tetapi a&lt;-4&lt;-3 tidak dapat digunakan. EMT juga pernah
memiliki ambiguitas serupa, tetapi penulis menyatakan bahwa ambiguitas
tersebut telah berusaha dihilangkan secara bertahap.


6. Tipe Boolean


EMT dan R sama-sama memiliki vektor dengan tipe Boolean.


Namun, dalam EMT, angka 0 dan 1 digunakan untuk mewakili nilai logika:


- 0 berarti salah (false).


- 1 berarti benar (true).


Dalam R, nilai true dan false juga dapat digunakan dalam operasi
aritmetika biasa, sebagaimana dalam EMT.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

Hasil pertama menunjukkan posisi elemen yang memenuhi kondisi. Hasil
kedua menunjukkan nilai elemen yang dipertahankan berdasarkan kondisi
tersebut.


7. Penanganan Kesalahan dan NAN


EMT dapat menghasilkan pesan kesalahan (error) atau nilai NAN,
bergantung pada pengaturan variabel errors.


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

Nilai 1 pada hasil kedua menunjukkan bahwa hasil pemeriksaan tersebut
bernilai benar.


8. String dan Unicode


String pada R dan EMT pada dasarnya sama. Keduanya menggunakan
pengaturan lokal (current locale), bukan Unicode secara langsung.


Dalam R terdapat paket yang mendukung Unicode. Sementara itu, string
pada EMT dapat berupa string Unicode.


String Unicode dapat diterjemahkan ke pengkodean lokal (local
encoding) dan sebaliknya. Selain itu, string yang diawali dengan
u"..." dapat berisi entitas HTML.


\>u"&#169; Ren&eacut; Grothmann"


    Â© RenÃ© Grothmann

Contoh berikut mungkin tidak ditampilkan dengan benar pada semua
sistem. Tampilan karakter A dengan titik dan garis di atasnya
bergantung pada jenis huruf (font) yang digunakan.


\>chartoutf([480])


    Ç 

9. Penggabungan String


Penggabungan string dalam EMT dapat dilakukan menggunakan operator +
atau |.


Penggabungan tersebut juga dapat melibatkan angka. Angka akan
ditampilkan menggunakan format yang sedang berlaku.


\>"pi = "+pi


    pi = 3.14159265359

# Indexing

1. Pengindeksan Vektor


Sebagian besar operasi pengindeksan dalam EMT bekerja seperti pada R.


Namun, terdapat perbedaan ketika menggunakan indeks negatif.


Dalam EMT, indeks negatif digunakan untuk mengakses elemen dari arah
belakang vektor. Sementara itu, dalam R, indeks negatif digunakan
untuk mengecualikan elemen tertentu dari vektor.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Perilaku R untuk menghilangkan elemen tertentu dapat ditiru
menggunakan fungsi drop().


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Perintah tersebut menghapus elemen kedua dari vektor x.


2. Pengindeksan Menggunakan Vektor Logika


Dalam R, vektor logika dapat langsung digunakan sebagai indeks.


Namun, EMT tidak memperlakukan vektor logika secara berbeda ketika
digunakan sebagai indeks. Oleh karena itu, elemen yang tidak bernilai
nol harus diambil terlebih dahulu menggunakan fungsi nonzeros().


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

3. Indeks yang Berulang


Sama seperti R, vektor indeks dalam EMT dapat memuat indeks yang
berulang.


Praktik di EMT


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

Hasil tersebut menunjukkan bahwa elemen pertama dan kedua dapat
diambil kembali sesuai urutan dan jumlah pengulangan indeks.


4. Indeks Berdasarkan Nama


Dalam EMT, pemberian nama pada indeks tidak dapat dilakukan secara
langsung. Padahal, dalam perangkat lunak statistika, penggunaan nama
sering kali diperlukan untuk mempermudah pengaksesan elemen dalam
vektor.


Untuk meniru perilaku tersebut, kita dapat membuat fungsi sendiri.


\>function sel (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; sel(x,["first","third"],s)


    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    [10.4,  3.1]

# Data Types (Tipe Data)

1. Perbedaan Tipe Data EMT dan R


EMT memiliki tipe data yang lebih tetap dibandingkan R.


Dalam R, terdapat vektor yang ukurannya dapat berkembang (growing
vectors). Sebagai contoh, kita dapat membuat vektor numerik kosong dan
kemudian memberikan nilai pada elemen ke-17.


Hal tersebut tidak dapat dilakukan dengan cara yang sama di EMT.


Berikut contoh cara yang kurang efisien untuk membangun sebuah vektor
di EMT.


\> v=[]; for i=1 to 10000; v=v|i; end;


Perintah tersebut membangun vektor secara bertahap dengan menambahkan
nilai i ke dalam vektor v.


Materi sumber menjelaskan bahwa cara ini kurang efisien karena EMT
akan membentuk vektor baru dari v dan i, kemudian menyalinnya kembali
ke variabel global v.


Cara yang lebih efisien adalah menentukan ukuran vektor terlebih
dahulu.


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Dengan demikian, ukuran vektor telah ditentukan sejak awal sehingga
tidak perlu membangun ulang vektor pada setiap perulangan.


2. Mengubah Tipe Data


Untuk mengubah tipe data dalam EMT, kita dapat menggunakan fungsi
seperti complex().


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Perintah tersebut mengubah elemen-elemen vektor dari 1 sampai 4
menjadi bilangan kompleks dengan bagian imajiner bernilai nol.


3. Mengubah Data Menjadi String


Konversi ke string hanya dapat dilakukan secara langsung untuk tipe
data dasar.


Penggabungan string sederhana menggunakan format yang sedang berlaku.
Namun, EMT juga menyediakan fungsi seperti print() dan frac().


Untuk vektor, kita dapat membuat fungsi konversi sendiri.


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

4. Konversi untuk Maxima dan LaTeX


Untuk komunikasi dengan Maxima, EMT menyediakan fungsi convertmxm().
Fungsi ini juga dapat digunakan untuk memformat vektor menjadi bentuk
keluaran.


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Sementara itu, untuk memperoleh perintah LaTeX, EMT menyediakan fungsi
tex().


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# Factors and Tables

1. Konsep Faktor


Dalam pengantar R terdapat contoh mengenai faktor (factors).


Faktor merupakan data kategoris yang digunakan untuk mengelompokkan
pengamatan berdasarkan kategori tertentu.


Berikut contoh daftar wilayah dari 30 negara bagian Australia.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Diasumsikan bahwa kita memiliki data pendapatan yang berhubungan
dengan setiap wilayah tersebut.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Tujuannya adalah menghitung rata-rata pendapatan untuk setiap wilayah.


Dalam R, hal tersebut dapat dilakukan menggunakan fungsi factor() dan
tapply().


EMT dapat melakukan hal serupa dengan mencari indeks wilayah dalam
daftar wilayah unik.


2. Mengelompokkan Data Berdasarkan Wilayah


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Dengan demikian, setiap data pendapatan dapat dihubungkan dengan
kategori wilayahnya.


3. Membuat Fungsi tappl()


Pada tahap ini, kita dapat membuat fungsi perulangan sendiri untuk
mengolah satu faktor.


Alternatif lainnya adalah meniru fungsi tapply() yang terdapat dalam
R.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Materi sumber menyebutkan bahwa fungsi ini sedikit kurang efisien
karena daftar wilayah unik dihitung kembali untuk setiap kategori.
Namun, fungsi tersebut tetap dapat digunakan.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Hasil tersebut menunjukkan rata-rata pendapatan untuk setiap wilayah
sesuai urutan kategori dalam auterr.


Fungsi ini juga dapat digunakan untuk beberapa kategori sekaligus.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Now, the statistical package of EMT defines tables just as in R. The functions readtable() and
writetable() can be used for input and output.


So we can print the average state income in the territories in a friendly way.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

5. Meniru Fungsi tapply()


Selanjutnya, kita dapat membuat fungsi tapply() sendiri di EMT.


Fungsi ini akan menghasilkan tabel dalam bentuk koleksi yang berisi
data tabel dan judul kolom.


\>function makef (t) ...


    ## Factor data
    ## Returns a collection with data t, unique data, indices.
    ## See: tapply
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Now the third element of the collection will contain the indices.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

5. Meniru Fungsi tapply()


Selanjutnya, kita dapat membuat fungsi tapply() sendiri di EMT.


Fungsi ini akan menghasilkan tabel dalam bentuk koleksi yang berisi
data tabel dan judul kolom.


\>function tapply (t:vector,tf,f$:call) ...


    ## Makes a table of data and factors
    ## tf : output of makef()
    ## See: makef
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
Materi sumber menyebutkan bahwa fungsi ini belum memiliki pemeriksaan
tipe data secara lengkap. Pemeriksaan yang dilakukan hanya berkaitan
dengan kategori yang tidak memiliki data.


Seharusnya, panjang vektor t dan kebenaran koleksi tf juga diperiksa.


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# Arrays

1. Array dalam EMT dan R


EMT hanya memiliki dua dimensi untuk array. Tipe data tersebut disebut
matrix atau matriks.


Fungsi untuk dimensi yang lebih tinggi dapat dibuat sendiri, atau
dapat menggunakan pustaka C.


Sementara itu, R mendukung array dengan lebih dari dua dimensi. Dalam
R, array merupakan sebuah vektor yang dilengkapi dengan informasi
dimensi.


Dalam EMT, sebuah vektor merupakan matriks dengan satu baris. Vektor
dapat diubah menjadi matriks menggunakan fungsi redim().


2. Membuat Matriks


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Perintah redim(1:20,4,5) mengubah vektor berisi 20 angka menjadi
matriks dengan 4 baris dan 5 kolom.


3. Mengambil Baris dan Kolom Matriks


Pengambilan baris, kolom, maupun submatriks dalam EMT hampir sama
dengan R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Perintah tersebut mengambil seluruh baris pada kolom kedua dan ketiga
matriks X.


4. Mengubah Nilai Matriks


Dalam R, kita dapat menentukan daftar indeks tertentu pada vektor
untuk kemudian mengubah nilainya.


Dalam EMT, operasi serupa dapat dilakukan menggunakan perulangan.


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Materi ini juga digunakan untuk menunjukkan bahwa matriks dalam EMT
diteruskan ke fungsi berdasarkan referensi (passed by reference).


Artinya, perubahan matriks di dalam fungsi dapat memengaruhi matriks
aslinya.


Jika kita tidak ingin mengubah matriks asli, kita perlu membuat
salinan matriks tersebut di dalam fungsi.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

Perintah tersebut mengubah beberapa elemen matriks X menjadi nol
berdasarkan indeks baris dan kolom yang diberikan.


Perubahan tersebut langsung terlihat pada matriks X karena matriks
diteruskan berdasarkan referensi.


5. Outer Product


Operasi outer product dalam EMT hanya dapat dilakukan antara dua
vektor.


Operasi tersebut dilakukan secara otomatis oleh bahasa matriks EMT.
Salah satu vektor harus berbentuk vektor kolom dan vektor lainnya
harus berbentuk vektor baris.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

Hasil tersebut merupakan matriks perkalian setiap elemen dari vektor
pertama dengan setiap elemen dari vektor kedua.


6. Membuat Distribusi dari Operasi Bilangan Acak


Dalam dokumen pengantar R terdapat contoh untuk menghitung distribusi
dari ab-cd, dengan nilai a, b, c, dan d yang dipilih secara acak dari
0 sampai n.


Penyelesaian dalam R menggunakan matriks empat dimensi dan fungsi
table().


Dalam EMT, hal tersebut tentu dapat dilakukan menggunakan perulangan.
Namun, perulangan tidak terlalu efisien baik dalam EMT maupun R.


Salah satu alternatif adalah menulis perulangan dalam bahasa C. Namun,
materi ini ingin meniru perilaku R menggunakan kemampuan EMT.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/TugasApkom8_Hasan25030630097-035.png](images/TugasApkom8_Hasan25030630097-035.png)

Selain menghitung frekuensi kemunculan secara tepat, EMT juga dapat
menghitung frekuensi dalam rentang tertentu menggunakan fungsi
getfrequencies().


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Hasil tersebut menunjukkan jumlah kemunculan nilai q pada rentang yang
ditentukan.


7. Membuat Grafik Distribusi


Cara yang paling mudah untuk menampilkan data tersebut sebagai
distribusi adalah menggunakan plot2d().


\>plot2d(q,distribution=11):


![images/TugasApkom8_Hasan25030630097-036.png](images/TugasApkom8_Hasan25030630097-036.png)

Selain itu, frekuensi juga dapat dihitung terlebih dahulu pada
interval tertentu.


Karena fungsi histo() menghasilkan frekuensi, hasil tersebut perlu
diskalakan agar luas integral di bawah grafik batang bernilai 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/TugasApkom8_Hasan25030630097-037.png](images/TugasApkom8_Hasan25030630097-037.png)

# Lists

1. Jenis List dalam EMT


EMT memiliki dua jenis list.


Pertama, global list yang dapat diubah (mutable). Kedua, tipe list
yang tidak dapat diubah (immutable).


Materi ini tidak membahas global list.


Tipe list yang tidak dapat diubah disebut collection atau koleksi.
Koleksi memiliki perilaku seperti struktur (structure) dalam bahasa C,
tetapi elemen-elemennya hanya diberi nomor dan bukan nama.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Currently the elements do not have names, though names can be set for special purposes. They
are accessed by numbers.


\>(L[4])[2]


    1992

# File Input and Output (Reading and Writing Data)

1. Pendahuluan


Dalam pengolahan data, kita sering perlu mengimpor matriks data dari
sumber lain ke dalam EMT.


Materi ini menjelaskan beberapa cara untuk melakukan proses tersebut.


Fungsi sederhana yang dapat digunakan adalah:


writematrix() untuk menulis matriks ke dalam file.


readmatrix() untuk membaca matriks dari file.


2. Menulis dan Membaca Vektor


Sebagai contoh, kita akan membuat vektor berisi 100 bilangan acak.


\>a=random(1,100); mean(a), dev(a),


    0.48716
    0.27436

Hasil tersebut menunjukkan nilai rata-rata dan simpangan baku dari
data acak yang dihasilkan.


Untuk menulis data ke dalam file, kita menggunakan fungsi
writematrix().


Karena materi ini kemungkinan dijalankan dalam direktori yang tidak
memberikan izin untuk menulis file, data disimpan ke direktori utama
pengguna (user home directory).


Untuk notebook yang dibuat sendiri, penyimpanan file dapat dilakukan
di direktori yang sama dengan notebook.


\>filename="test.dat";


Selanjutnya, tuliskan vektor a yang telah diubah menjadi vektor kolom
ke dalam file.


\>writematrix(a',filename);


Perintah tersebut menghasilkan satu angka pada setiap baris file.


Untuk membaca kembali data tersebut, gunakan fungsi readmatrix().


\>a=readmatrix(filename)';


Kemudian, hapus file yang telah dibuat.


\>fileremove(filename);

\>mean(a), dev(a),


    0.48716
    0.27436

Hasil tersebut sama dengan hasil sebelumnya. Hal ini menunjukkan bahwa
data berhasil ditulis ke dalam file dan dibaca kembali tanpa mengubah
nilai datanya.


3. Membaca dan Menulis File CSV


Fungsi writematrix() dan writetable() dapat diatur untuk menyesuaikan
format yang digunakan oleh bahasa atau sistem tertentu.


Sebagai contoh, pada sistem Indonesia, Excel biasanya menggunakan koma
sebagai tanda desimal. Oleh karena itu, file CSV yang digunakan dapat
membutuhkan pemisah titik koma agar nilai desimal tidak tercampur
dengan pemisah kolom.


Materi sumber memberikan contoh pembuatan file test.csv dengan
pengaturan pemisah tertentu.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");


Perintah tersebut membuat matriks berisi 5 baris dan 3 kolom bilangan
acak, kemudian menyimpannya dalam file test.csv.


Materi sumber menyatakan bahwa file tersebut dapat dibuka langsung
menggunakan Excel pada sistem Indonesia.


Setelah itu, file dapat dihapus menggunakan:


\>fileremove(filename);


4. Membaca dan Mengolah String dengan Token


Terkadang, data yang kita miliki berupa string yang berisi token
tertentu.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


Untuk memisahkan string menjadi token, kita membuat vektor yang berisi
daftar token.


\>tok:=["f","m"]


    f
    m

Selanjutnya, kita dapat menghitung berapa kali setiap token muncul
dalam string, kemudian menyimpan hasilnya ke dalam tabel.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Selanjutnya, tabel ditampilkan dengan menggunakan nama token sebagai
judul kolom.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Tabel tersebut menunjukkan jumlah kemunculan token f dan m pada
masing-masing string.


5. Membuat File dan Menulis Data Secara Langsung


Untuk data statis, EMT dapat membaca dan menulis tabel.


Sebagai contoh, kita membuat file bernama test.dat, kemudian
menuliskan judul kolom dan matriks bilangan acak ke dalam file
tersebut.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


Untuk melihat isi file, gunakan:


\>printfile(file)


    A,B,C
    0.7158761834024804,0.4337748446831767,0.9906707248683142
    0.030343499304353,0.3745669703177141,0.03107770795077327
    0.2380645350718338,0.4381458103854181,0.0747395890545403
    

Angka-angka tersebut merupakan bilangan acak sehingga hasilnya dapat
berbeda ketika program dijalankan kembali.


6. Membaca File Menggunakan readtable()


File yang telah dibuat sebelumnya dapat dibaca menggunakan fungsi
readtable().


Fungsi tersebut dapat mengembalikan koleksi yang berisi nilai data dan
judul kolom.


\>L=readtable(file,\>list);


Koleksi tersebut dapat ditampilkan menggunakan writetable() ke dalam
notebook atau ke file lain.


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.71588   0.43377   0.99067
       0.03034   0.37457   0.03108
       0.23806   0.43815   0.07474

Matriks yang berisi nilai data merupakan elemen pertama dari koleksi
L.


Perlu diperhatikan bahwa fungsi mean() dalam EMT menghitung nilai
rata-rata setiap baris apabila masukan berupa matriks.


\>mean(L[1])


      0.71344 
      0.14533 
      0.25032 

# CSV Files

1. CSV Files


A. Menulis dan Membaca File CSV


Pertama, kita akan menuliskan sebuah matriks ke dalam file. Untuk
hasil keluarannya, kita membuat file di direktori kerja (working
directory) EMT yang sedang digunakan.


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);


Untuk melihat isi file tersebut, gunakan perintah:


\>printfile(file)


    0.5759970573520986,0.1563641351139878,0.1081990814753444
    0.6055867529822858,0.3157873581358815,0.03403048817654675
    0.2176392192483571,0.1656357823307819,0.4565077134422751
    

File CSV ini dapat dibuka di sistem berbahasa Inggris menggunakan
Excel hanya dengan mengeklik dua kali file tersebut.


Namun, jika file dibuka pada sistem berbahasa Jerman, data perlu
diimpor ke Excel dengan memperhatikan penggunaan tanda titik sebagai
pemisah desimal (decimal dot).


Hal ini karena tanda titik juga merupakan format desimal bawaan EMT.


Untuk membaca kembali matriks dari file, gunakan readmatrix().


\>readmatrix(file)


        0.576   0.15636    0.1082 
      0.60559   0.31579   0.03403 
      0.21764   0.16564   0.45651 

Dengan demikian, matriks yang sebelumnya disimpan ke dalam file CSV
dapat dibaca kembali menggunakan EMT.


B. Menulis Beberapa Matriks ke dalam Satu File


EMT juga memungkinkan kita menuliskan beberapa matriks ke dalam satu
file.


Perintah open() dapat digunakan untuk membuka file dalam mode
penulisan dengan parameter "w". Sementara itu, mode bawaan adalah "r",
yaitu untuk membaca file.


\>open(file,"w"); writematrix(M); writematrix(M'); close();


Kedua matriks tersebut akan dipisahkan oleh satu baris kosong.


Untuk membaca kembali matriks-matriks tersebut, buka file dan panggil
readmatrix() beberapa kali.


\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

Hasil tersebut merupakan matriks identitas berukuran 3 × 3. Artinya,
perbandingan A==B menghasilkan nilai 1 pada elemen diagonal dan 0 pada
elemen lainnya.


Hal ini sesuai dengan sifat matriks awal dan transposenya: matriks
acak berukuran 3 × 3 tidak selalu sama dengan transposenya, tetapi
pada contoh ini hasil perbandingan yang ditampilkan adalah matriks
identitas.


C. Mengimpor File CSV dari Excel


Dalam Excel atau aplikasi spreadsheet sejenis, matriks dapat diekspor
menjadi file CSV (Comma Separated Values).


Pada Excel 2007, prosesnya dapat dilakukan melalui menu Save As,
kemudian memilih Other Formats, lalu memilih format CSV.


Pastikan tabel yang sedang dibuka hanya berisi data yang ingin
diekspor.


Berikut adalah contoh isi file excel-data.csv.


\>printfile("excel-data.csv")


    Could not open the file
    excel-data.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    printfile:
        open(filename,"r");

Pengaturan tersebut dapat diubah melalui pengaturan sistem atau Excel.
Namun, perubahan tersebut tidak diperlukan untuk membaca matriks ke
dalam EMT.


Cara termudah untuk membaca file tersebut adalah menggunakan
readmatrix() dengan parameter &gt;comma.


\>M=readmatrix("excel-data.csv",\>comma)


    Could not open the file
    excel-data.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readmatrix:
        if filename&lt;&gt;"" then open(filename,"r"); endif;

Parameter &gt;comma digunakan agar EMT memperlakukan koma pada file
sebagai tanda desimal dan mengubahnya menjadi format angka yang
sesuai.


Untuk file CSV berbahasa Inggris yang menggunakan titik sebagai tanda
desimal, parameter tersebut cukup dihilangkan.


D. Membuat Grafik dari Data CSV


Setelah data berhasil dibaca, kita dapat menampilkannya dalam bentuk
grafik.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/TugasApkom8_Hasan25030630097-038.png](images/TugasApkom8_Hasan25030630097-038.png)

Dengan demikian, dua kelompok data dari file CSV dapat ditampilkan
dalam satu grafik dengan warna yang berbeda.


2. Membaca Data Baris demi Baris


Terdapat cara lain yang lebih mendasar untuk membaca data dari sebuah
file, yaitu dengan membuka file dan membaca angka dari setiap baris
secara berurutan.


Fungsi getvectorline() digunakan untuk membaca angka dari satu baris
data.


Secara bawaan, fungsi ini mengharapkan tanda titik sebagai pemisah
desimal. Namun, fungsi ini juga dapat menggunakan koma sebagai tanda
desimal dengan menjalankan setdecimaldot(",") sebelum fungsi tersebut
digunakan.


Berikut adalah contoh fungsi yang membaca data dari sebuah file.
Proses pembacaan akan berhenti ketika mencapai akhir file atau
menemukan baris kosong.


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


        0.576         0   0.15636         0    0.1082 
      0.60559         0   0.31579         0   0.03403 
      0.21764         0   0.16564         0   0.45651 

A. Membaca Seluruh Angka Menggunakan getvector()


Selain membaca data baris demi baris, kita juga dapat membaca seluruh
angka dalam file menggunakan fungsi getvector().


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


        0.576         0   0.15636 
            0    0.1082   0.60559 
            0   0.31579         0 

B. Menyimpan dan Membaca Kembali Vektor


Dengan cara tersebut, kita dapat menyimpan sebuah vektor yang setiap
nilainya dituliskan pada baris tersendiri, kemudian membacanya
kembali.


\>v=random(1000); mean(v)


    0.508

\>writematrix(v',file); mean(readmatrix(file)')


    0.508

# Using Tables

Tabel dapat digunakan untuk membaca maupun menulis data numerik.


Sebagai contoh, kita akan menuliskan sebuah tabel yang memiliki judul
kolom ke dalam sebuah file.


A. Menulis Tabel ke dalam File


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
           0.3,      0.35,      0.14
          0.14,      0.44,      0.93
          0.93,      0.21,      0.29

File tersebut dapat diimpor ke dalam Excel atau aplikasi spreadsheet
lainnya.


B. Membaca Tabel dari File


Untuk membaca kembali file tersebut di EMT, kita menggunakan fungsi
readtable().


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
           0.3      0.35      0.14
          0.14      0.44      0.93
          0.93      0.21      0.29

# Analyzing a Line

4. Analyzing a Line (Menganalisis Sebuah Baris)


Kita juga dapat mengevaluasi setiap elemen dari satu baris data secara
manual.


Misalkan terdapat sebuah baris dengan format berikut.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

A. Memisahkan Elemen Menggunakan strtokens()


Langkah pertama adalah memisahkan baris tersebut menjadi beberapa
bagian menggunakan fungsi strtokens().


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Setelah dipisahkan, setiap elemen dapat diolah menggunakan fungsi yang
sesuai.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Hasil ini menunjukkan bahwa informasi dalam satu baris dapat
dipisahkan dan diolah menjadi data yang lebih mudah digunakan untuk
perhitungan.


5. Regular Expressions (Ekspresi Reguler)


Dengan menggunakan regular expressions atau ekspresi reguler, kita
dapat mengambil hampir semua jenis informasi dari suatu baris data.


Misalkan kita memiliki sebuah baris yang berasal dari dokumen HTML.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

To extract this, we use a regular expression, which searches for


 - a closing bracket &gt;,  
 - any string not containing brackets with a sub-match "(...)",  
 - an opening and a closing bracket using the shortest solution,  
 - again any string not containing brackets,  
 - and an opening bracket &lt;.  

Regular expressions are somewhat difficult to learn but very powerful.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


The result is the position of the match, the matched string, and a vector of strings for
sub-matches.


\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

A. Membuat Fungsi untuk Membaca Isi Tag td


Berikut adalah contoh fungsi yang digunakan untuk membaca seluruh
elemen numerik yang terdapat di antara tag &lt;td&gt; dan &lt;/td&gt;.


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

# Reading from the Web

6. Reading from the Web (Membaca Data dari Web)


Sebuah situs web atau file yang memiliki URL dapat dibuka melalui EMT
dan dibaca baris demi baris.


Dalam contoh ini, kita akan membaca versi terbaru dari situs EMT.
Ekspresi reguler digunakan untuk mencari teks yang diawali dengan kata
"Version" pada bagian judul.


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

# Input and Output of Variables

7. Input and Output of Variables (Masukan dan Keluaran Variabel)


EMT memungkinkan kita menuliskan sebuah variabel dalam bentuk definisi
Euler ke dalam file atau langsung ke command line.


A. Menuliskan Variabel


Sebagai contoh, kita akan menuliskan nilai konstanta pi ke dalam
sebuah variabel bernama mypi.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

B. Menyimpan Variabel ke dalam File


Selanjutnya, kita akan membuat file Euler di direktori kerja EMT.


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.2202146387278309, 0.8843867807522772;
    0.09538882323915603, 0.955159542238601];

File tersebut sekarang berisi definisi matriks M.


C. Memuat Kembali Variabel dari File


Setelah file dibuat, kita dapat memuatnya kembali menggunakan fungsi
load().


\>load(file); show M,


    M = 
      0.22021   0.88439 
     0.095389   0.95516 

Perintah load(file) membaca dan menjalankan definisi yang terdapat di
dalam file. Dengan demikian, variabel M kembali tersedia di lingkungan
kerja EMT.


D. Menuliskan Definisi Variabel Secara Otomatis


Jika writevar() digunakan langsung pada sebuah variabel, EMT akan
menampilkan definisi variabel tersebut dengan menggunakan nama
variabel aslinya.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.2202146387278309, 0.8843867807522772;
    0.09538882323915603, 0.955159542238601];
    inch$ = 0.0254;

Contoh tersebut menunjukkan bahwa writevar() dapat digunakan untuk
menuliskan definisi matriks maupun variabel lain, termasuk variabel
yang namanya diakhiri dengan tanda $.


E. Menambahkan Variabel ke File yang Sudah Ada


EMT juga memungkinkan kita membuka file baru atau menambahkan isi ke
file yang sudah ada.


Pada contoh berikut, kita akan menambahkan dua variabel baru ke file
yang sebelumnya telah dibuat.


\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.35192   0.85186 
      0.37242  0.098721 
    M2 = 
      0.70497 
       0.8013 
      0.71463 

Hasil tersebut memperlihatkan bahwa variabel M1 dan M2 berhasil dimuat
dari file. Nilai-nilai matriks yang muncul merupakan contoh hasil
pembangkitan bilangan acak.


F. Menghapus File


Untuk menghapus file yang tidak lagi diperlukan, EMT menyediakan
fungsi fileremove().


\>fileremove(file);


Perintah tersebut digunakan untuk menghapus file yang namanya
tersimpan dalam variabel file.


G. Menulis Data Baris demi Baris Menggunakan writeln()


Sebuah vektor baris dalam file tidak harus menggunakan tanda koma
apabila setiap angka dituliskan pada baris yang berbeda.


Sebagai contoh, kita akan membuat file dengan menuliskan setiap baris
satu per satu menggunakan fungsi writeln().


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.525944033966
    0.693264238037
    0.0372488713666
    0.0969561479247
    0.967113245374
    ];

\>load(file); M


    [0.52594,  0.69326,  0.037249,  0.096956,  0.96711]

# Latihan

Praktik EMT Statistika Menggunakan Dataset sample.csv


1. Pengenalan Dataset


Setelah mempelajari materi File Input and Output, kita dapat
menerapkan perintah-perintah EMT pada dataset yang telah disiapkan,
yaitu sample.csv.


Berbeda dengan contoh pada materi dosen yang menggunakan file test.csv
dan excel-data.csv, praktik ini menggunakan dataset sample.csv sebagai
bahan latihan tambahan.


File sample.csv berisi data nilai dari 200 siswa dengan enam kolom
berikut.


female      : Jenis kelamin; 0 = laki-laki, 1 = perempuan


read Nilai  : membaca


write Nilai : menulis


math Nilai  : matematika


hon Status  : kelompok berprestasi: 1 = ya, 0 = tidak


femalexmath : Hasil perkalian variabel female dengan math


Dataset ini dapat digunakan untuk mempelajari statistika deskriptif,
membandingkan kelompok siswa, melihat hubungan antarvariabel, serta
melakukan analisis statistik lainnya.


2. Memasukkan File sample.csv ke EMT


A. Menyiapkan File


Pastikan file sample.csv berada di direktori kerja (working directory)
EMT yang sedang digunakan.


Jika file belum berada di folder tersebut, pindahkan atau salin file
sample.csv ke direktori kerja EMT.


B. Membaca File CSV


Untuk membaca file CSV yang memiliki nama kolom pada baris pertama,
kita dapat menggunakan fungsi readtable().


\>{SM,hs}=readtable("sample.csv",\>clabs);


Dengan perintah tersebut, data dari sample.csv akan dimasukkan ke
dalam EMT sehingga dapat digunakan untuk analisis selanjutnya.


C. Menampilkan Lima Baris Pertama


Setelah file berhasil dibaca, kita dapat menampilkan lima baris
pertama untuk memeriksa apakah data telah masuk dengan benar.


\>writetable(SM)


             0        57        52        41         0         0
             1        68        59        53         0        53
             0        44        33        54         0         0
             0        63        44        47         0         0
             0        47        52        57         0         0
             0        44        52        51         0         0
             0        50        59        42         0         0
             0        34        46        45         0         0
             0        63        57        54         0         0
             0        57        55        52         0         0
             0        60        46        51         0         0
             0        57        65        51         1         0
             0        73        60        71         0         0
             0        54        63        57         1         0
             0        45        57        50         0         0
             0        42        49        43         0         0
             0        47        52        51         0         0
             0        57        57        60         0         0
             0        68        65        62         1         0
             0        55        39        57         0         0
             0        63        49        35         0         0
             0        63        63        75         1         0
             0        50        40        45         0         0
             0        60        52        57         0         0
             0        37        44        45         0         0
             0        34        37        46         0         0
             0        65        65        66         1         0
             0        47        57        57         0         0
             0        44        38        49         0         0
             0        52        44        49         0         0
             0        42        31        57         0         0
             0        76        52        64         0         0
             0        65        67        63         1         0
             0        42        41        57         0         0
             0        52        59        50         0         0
             0        60        65        58         1         0
             0        68        54        75         0         0
             0        65        62        68         1         0
             0        47        31        44         0         0
             0        39        31        40         0         0
             0        47        47        41         0         0
             0        55        59        62         0         0
             0        52        54        57         0         0
             0        42        41        43         0         0
             0        65        65        48         1         0
             0        55        59        63         0         0
             0        50        40        39         0         0
             0        65        59        70         0         0
             0        47        59        63         0         0
             0        57        54        59         0         0
             0        53        61        61         1         0
             0        39        33        38         0         0
             0        44        44        61         0         0
             0        63        59        49         0         0
             0        73        62        73         1         0
             0        39        39        44         0         0
             0        37        37        42         0         0
             0        42        39        39         0         0
             0        63        57        55         0         0
             0        48        49        52         0         0
             0        50        46        45         0         0
             0        47        62        61         1         0
             0        44        44        39         0         0
             0        34        33        41         0         0
             0        50        42        50         0         0
             0        44        41        40         0         0
             0        60        54        60         0         0
             0        47        39        47         0         0
             0        63        43        59         0         0
             0        50        33        49         0         0
             0        44        44        46         0         0
             0        60        54        58         0         0
             0        73        67        71         1         0
             0        68        59        58         0         0
             0        55        45        46         0         0
             0        47        40        43         0         0
             0        55        61        54         1         0
             0        68        59        56         0         0
             0        31        36        46         0         0
             0        47        41        54         0         0
             0        63        59        57         0         0
             0        36        49        54         0         0
             0        68        59        71         0         0
             0        63        65        48         1         0
             0        55        41        40         0         0
             0        55        62        64         1         0
             0        52        41        51         0         0
             0        34        49        39         0         0
             0        50        31        40         0         0
             0        55        49        61         0         0
             0        52        62        66         1         0
             0        63        49        49         0         0
             1        68        62        65         1        65
             1        39        44        52         0        52
             1        44        44        46         0        46
             1        50        62        61         1        61
             1        71        65        72         1        72
             1        63        65        71         1        71
             1        34        44        40         0        40
             1        63        63        69         1        69
             1        68        60        64         0        64
             1        47        59        56         0        56
             1        47        46        49         0        49
             1        63        52        54         0        54
             1        52        59        53         0        53
             1        55        54        66         0        66
             1        60        62        67         1        67
             1        35        35        40         0        40
             1        47        54        46         0        46
             1        71        65        69         1        69
             1        57        52        40         0        40
             1        44        50        41         0        41
             1        65        59        57         0        57
             1        68        65        58         1        58
             1        73        61        57         1        57
             1        36        44        37         0        37
             1        43        54        55         0        55
             1        73        67        62         1        62
             1        52        57        64         0        64
             1        41        47        40         0        40
             1        60        54        50         0        50
             1        50        52        46         0        46
             1        50        52        53         0        53
             1        47        46        52         0        52
             1        47        62        45         1        45
             1        55        57        56         0        56
             1        50        41        45         0        45
             1        39        53        54         0        54
             1        50        49        56         0        56
             1        34        35        41         0        41
             1        57        59        54         0        54
             1        57        65        72         1        72
             1        68        62        56         1        56
             1        42        54        47         0        47
             1        61        59        49         0        49
             1        76        63        60         1        60
             1        47        59        54         0        54
             1        46        52        55         0        55
             1        39        41        33         0        33
             1        52        49        49         0        49
             1        28        46        43         0        43
             1        42        54        50         0        50
             1        47        42        52         0        52
             1        47        57        48         0        48
             1        52        59        58         0        58
             1        47        52        43         0        43
             1        50        62        41         1        41
             1        44        52        43         0        43
             1        47        41        46         0        46
             1        45        55        44         0        44
             1        47        37        43         0        43
             1        65        54        61         0        61
             1        43        57        40         0        40
             1        47        54        49         0        49
             1        57        62        56         1        56
             1        68        59        61         0        61
             1        52        55        50         0        50
             1        42        57        51         0        51
             1        42        39        42         0        42
             1        66        67        67         1        67
             1        47        62        53         1        53
             1        57        50        50         0        50
             1        47        61        51         1        51
             1        57        62        72         1        72
             1        52        59        48         0        48
             1        44        44        40         0        40
             1        50        59        53         0        53
             1        39        54        39         0        39
             1        57        62        63         1        63
             1        57        60        51         0        51
             1        42        57        45         0        45
             1        47        46        39         0        39
             1        42        36        42         0        42
             1        60        59        62         0        62
             1        44        49        44         0        44
             1        63        60        65         0        65
             1        65        67        63         1        63
             1        39        54        54         0        54
             1        50        52        45         0        45
             1        52        65        60         1        60
             1        60        62        49         1        49
             1        44        49        48         0        48
             1        52        67        57         1        57
             1        55        65        55         1        55
             1        50        67        66         1        66
             1        65        65        64         1        64
             1        52        54        55         0        55
             1        47        44        42         0        42
             1        63        62        56         1        56
             1        50        46        53         0        53
             1        42        54        41         0        41
             1        36        57        42         0        42
             1        50        52        53         0        53
             1        41        59        42         0        42
             1        47        65        60         1        60
             1        55        59        52         0        52
             1        42        46        38         0        38
             1        57        41        57         0        57
             1        55        62        58         1        58
             1        63        65        65         1        65

\>writetable(SM[1:5])


             0        57        52        41         0         0
             1        68        59        53         0        53
             0        44        33        54         0         0
             0        63        44        47         0         0
             0        47        52        57         0         0

\>fm=SM[,1]';

\>rd=SM[,2]';

\>wr=SM[,3]';

\>ma=SM[,4]';

\>hn=SM[,5]';

\>sum(fm)


    109

\>size(fm)


    [1,  200]

\>prod(size(fm))


    200

\>sum(fm)


    109

\>prod(size(fm))


    200

\>mean(rd)


    52.23

\>median(rd)


    50

\>dev(rd)


    10.253

\>mean(wr)


    52.775

\>median(wr)


    54

\>dev(wr)


    9.4786

\>mean(ma)


    52.645

\>median(ma)


    52

\>dev(ma)


    9.3684

\>aspect(1.5);

\>histo(rd);

\>aspect(1.5);

\>histo(wr);

\>aspect(1.5);

\>histo(ma);

\>aspect(1.5);

\>histo(rd);

\>aspect(1.5);

\>histo(wr);

\>aspect(1.5);

\>histo(ma);

\>aspect(1.5);

\>plot2d(rd,\>histogram):


![images/TugasApkom8_Hasan25030630097-039.png](images/TugasApkom8_Hasan25030630097-039.png)

\>plot2d(wr,\>histogram):


![images/TugasApkom8_Hasan25030630097-040.png](images/TugasApkom8_Hasan25030630097-040.png)

\>plot2d(ma,\>histogram):


![images/TugasApkom8_Hasan25030630097-041.png](images/TugasApkom8_Hasan25030630097-041.png)

