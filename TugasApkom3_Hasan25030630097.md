# EMT untuk Perhitungan Aljabar
EMT untuk melakukan berbagai perhitungan terkait dengan materi atau
topik dalam Aljabar


## Contoh pertama

Menyederhanakan bentuk aljabar:


\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


$$-\frac{42}{x\,y^4}$$Menjabarkan:


\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


$${\it expand}\left(\left(-\frac{1}{y^9}-7\,x^2\right)\,\left(y^5+
 \frac{6}{x^3}\right)\right)=-7\,x^2\,y^5-\frac{1}{y^4}-\frac{6}{x^3
 \,y^9}-\frac{42}{x}$$## Baris Perintah

Baris perintah Euler terdiri atas satu atau beberapa perintah. Setiap
perintah diakhiri dengan tanda titik koma (;) atau koma (,).


Tanda titik koma mencegah hasil perhitungan ditampilkan. Koma pada
perintah terakhir boleh dihilangkan.


Perintah berikut hanya menampilkan hasil perhitungan. Penetapan
variabel dan pengaturan format tidak ditampilkan.


\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Perintah harus dipisahkan dengan spasi. Satu baris perintah dapat
menampilkan beberapa hasil.


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

Tanda % menunjukkan hasil perhitungan terakhir sebelumnya.


Perintah dijalankan setiap kali pengguna menekan Enter. Nilai variabel
dapat berubah setelah perintah dijalankan kembali.


\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

If two lines are connected with "..." both lines will always execute
simultaneously.


\>x := 1.5; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.41666666667
    1.41421568627
    1.41421356237

Jika dua baris dihubungkan dengan tanda ..., keduanya akan dijalankan
secara bersamaan.


Tanda ... juga dapat digunakan untuk membagi perintah panjang menjadi
beberapa baris. Tekan Ctrl+Return untuk membagi baris. Tekan Ctrl+Back
untuk menggabungkannya.


Tekan Ctrl+L untuk melipat seluruh baris yang saling terhubung. Untuk
melipat satu baris, awali dengan %+ .


Baris yang diawali dengan %% tidak akan ditampilkan.


Euler mendukung perulangan (loop) dalam baris perintah. Perulangan
dapat digunakan selama masih sesuai dengan batas satu baris atau
beberapa baris yang terhubung.


Contoh berikut menghitung nilai akar kuadrat dari 2 secara berulang.


x=1; for i=1 to 5; x := (x+2/x)/2, end;


Perintah juga dapat ditulis dalam beberapa baris. Setiap baris yang
terhubung harus diakhiri dengan ....


Euler juga mendukung struktur kondisi (conditional). Struktur ini
digunakan untuk menjalankan perintah berdasarkan suatu kondisi.


\>%+ x=4+5; ...  
\>    // This line will not be visible once the cursor is off the line


A line starting with %% will be completely invisible.


    81

Euler supports loops in command lines, as long as they fit into one single
line or a multi-line. In programs, this restrictions does not hold, of
course. For more information consult the following introduction.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

It is okay to use a multi-line. Make sure the line ends with " ...".


\>x := 1.5; // comments go here before the ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Conditional structures do also work.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

When you execute a command, the cursor can be at any position in the command
line. You can go back to a previous command or skip to the next command with
the arrow keys. Or you can click into the comment section above the command
to go to the command.


When you move the cursor along the line the opening and closing pairs of
brackets or parentheses will highlight. Also, watch the status line. After
the opening bracket of the sqrt() function, the status line will display a
help text for the function. Execute the command with the return key.


\>sqrt(sin(10°)/cos(20°))


    0.429875017772

To see help for the most recent command, open the help window with F1. There,
you can enter text to search for. On an empty line, the help for the help
window will be displayed. You can press escape to clear the line, or to close
the help window.


You can double click on any command to open the help for this command. Try
double clicking the exp command below in the command line.


\>exp(log(2.5))


    2.5

You can copy and paste in Euler too. Use Ctrl-C and Ctrl-V for this. To mark
a text, drag the mouse or use shift together with any cursor key. Moreover,
you can copy the highlighted brackets.


## Basic Syntax

Euler mengenali fungsi-fungsi matematika yang umum digunakan. Seperti
yang telah kamu lihat sebelumnya, fungsi trigonometri dapat
menggunakan satuan radian maupun derajat. Untuk mengubah suatu nilai
menjadi derajat, tambahkan simbol derajat (dengan tombol F7) pada
nilai tersebut, atau gunakan fungsi rad(x). Fungsi akar kuadrat dalam
Euler disebut sqrt. Tentu saja, penggunaan x^(1/2) juga dapat
dilakukan.


Untuk menetapkan nilai variabel, gunakan = atau :=. Demi kejelasan,
pengantar ini menggunakan bentuk yang kedua, yaitu :=. Spasi tidak
memengaruhi perhitungan. Namun, spasi di antara perintah tetap
diperlukan.


Beberapa perintah dalam satu baris dipisahkan dengan tanda , atau ;.
Tanda titik koma akan menyembunyikan keluaran dari perintah tersebut.
Jika tanda ; tidak digunakan, pada akhir baris perintah akan dianggap
terdapat tanda ,.


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaks pemrograman untuk menuliskan ekspresi
matematika. Untuk memasukkan ekspresi berikut:


kamu harus menggunakan tanda kurung yang tepat dan menggunakan / untuk
menyatakan pecahan. Perhatikan tanda kurung yang disorot untuk
membantu penulisan. Perlu diketahui bahwa konstanta Euler, yaitu (e),
dalam EMT ditulis sebagai E.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

Untuk menghitung ekspresi yang rumit seperti:


kamu perlu memasukkannya dalam bentuk satu baris.


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Letakkan tanda kurung dengan hati-hati pada subekspresi yang perlu
dihitung terlebih dahulu. EMT membantu kamu dengan menyorot ekspresi
yang diakhiri oleh tanda kurung penutup. Kamu juga harus memasukkan
nama pi untuk menyatakan huruf Yunani p.


Hasil perhitungan ini berupa bilangan titik mengambang (floating point
number). Secara bawaan, hasil tersebut ditampilkan dengan ketelitian
sekitar 12 digit.


Pada baris perintah berikut, kita juga mempelajari cara merujuk hasil
perhitungan sebelumnya dalam baris yang sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Sebuah perintah Euler dapat berupa ekspresi atau perintah dasar
(primitive command). Ekspresi tersusun atas operator dan fungsi. Jika
diperlukan, ekspresi harus menggunakan tanda kurung untuk memastikan
urutan pengerjaan yang benar. Jika ragu, menggunakan tanda kurung
merupakan pilihan yang baik. Perhatikan bahwa EMT menampilkan tanda
kurung buka dan tutup ketika kamu sedang mengedit baris perintah.


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik dalam Euler meliputi:


+ : operator penjumlahan, baik sebagai operator biner maupun unary.


* 
: operator pengurangan, baik sebagai operator biner maupun unary.


# : operator perkalian.

/ : operator pembagian.


. : perkalian matriks.


a^b : pemangkatan untuk nilai positif a atau nilai bulat b. Bentuk
a**b juga dapat digunakan.


n! : operator faktorial.


Dan masih banyak operator lainnya.


Berikut beberapa fungsi yang mungkin kamu perlukan. Masih terdapat
banyak fungsi lainnya.


\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30°)


    0.5

Pastikan untuk menggunakan tanda kurung biasa () setiap kali kamu ragu
mengenai urutan pengerjaan! Contoh berikut tidak sama dengan (2^3)^4,
karena dalam EMT, bentuk 2^3^4 secara bawaan dihitung dengan urutan
seperti yang ditunjukkan pada contoh berikut. Beberapa sistem numerik
lainnya menggunakan urutan yang berbeda.


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Real Numbers

Tipe data utama dalam Euler adalah bilangan real. Bilangan real
direpresentasikan dalam format IEEE dengan ketelitian sekitar 16 digit
desimal.


\>longest 1/3


         0.3333333333333333 

Representasi internal bilangan real menggunakan 8 byte.


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## Strings

Sebuah string dalam Euler didefinisikan menggunakan tanda kutip "...".


\>"A string can contain anything."


    A string can contain anything.

Sebuah string dapat berisi apa saja.


String dapat digabungkan menggunakan operator | atau +. Hal ini juga
berlaku untuk bilangan, yang dalam kasus tersebut akan diubah menjadi
string.


\>"The area of the circle with radius " + 2 + " cm is " + pi\*4 + " cm^2."


    The area of the circle with radius 2 cm is 12.5663706144 cm^2.

Fungsi print juga dapat mengubah sebuah bilangan menjadi string.
Fungsi ini dapat menerima jumlah digit dan jumlah tempat (gunakan 0
untuk keluaran yang rapat), serta secara opsional dapat menerima
satuan.


\>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)


    Golden Ratio : 1.61803

Terdapat string khusus bernama none, yang tidak menghasilkan keluaran
ketika ditampilkan. String ini dikembalikan oleh beberapa fungsi
ketika hasilnya tidak diperlukan. String none juga akan dikembalikan
secara otomatis jika suatu fungsi tidak memiliki pernyataan return.


\>none


Untuk mengubah sebuah string menjadi bilangan, cukup evaluasi string
tersebut. Cara ini juga dapat digunakan untuk ekspresi (lihat
pembahasan berikutnya).


\>"1234.5"()


    1234.5

Untuk mendefinisikan sebuah vektor string, gunakan notasi vektor
[...].


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor string kosong dinyatakan dengan [none]. Vektor string juga
dapat digabungkan.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

String dapat berisi karakter Unicode. Secara internal, string tersebut
menggunakan kode UTF-8. Untuk menghasilkan string seperti itu, gunakan
u"..." dan salah satu entitas HTML.


String Unicode dapat digabungkan seperti string lainnya.


\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    Î± = 45Â°

I


Dalam komentar, entitas yang sama juga dapat digunakan. Cara ini dapat
menjadi alternatif cepat untuk LaTeX. (Informasi lebih lanjut mengenai
komentar akan dibahas di bagian berikutnya.)


Terdapat beberapa fungsi untuk membuat atau menganalisis string
Unicode. Fungsi strtochar() dapat mengenali string Unicode dan
menerjemahkannya dengan benar.


There are some functions to create or analyze unicode strings. The function
strtochar() will recognize Unicode strings, and translate them correctly.


\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ãœ is a German letter

Fungsi utf() dapat menerjemahkan sebuah string yang mengandung entitas
dalam suatu variabel menjadi string Unicode.


\>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    We have Î±=Î².

Kamu juga dapat menggunakan entitas numerik.


\>u"&#196;hnliches"


    Ã„hnliches

## Boolean Values

Nilai Boolean direpresentasikan dengan 1 untuk benar (true) atau 0
untuk salah (false) dalam Euler. String dapat dibandingkan, sama
seperti bilangan.


\>2<1, "apel"<"banana"


    0
    1

Operator "and" adalah &amp;&amp; dan operator "or" adalah ||, seperti dalam
bahasa C. (Kata "and" dan "or" hanya dapat digunakan dalam kondisi
pada pernyataan if.)


\>2<E && E<3


    1

Operator Boolean mengikuti aturan bahasa matriks.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Kamu dapat menggunakan fungsi nonzeros() untuk mengambil elemen-elemen
tertentu dari sebuah vektor. Dalam contoh ini, kita menggunakan
kondisi isprime(n).


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Output Formats

Format keluaran bawaan EMT menampilkan 12 digit. Untuk memastikan
bahwa kita menggunakan format bawaan, kita atur ulang format tersebut.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk bilangan double
dengan ketelitian sekitar 16 digit desimal. Untuk melihat seluruh
digit bilangan, gunakan perintah longestformat, atau gunakan operator
longest untuk menampilkan hasil dalam format terpanjang.


\>longest pi


          3.141592653589793 

Berikut adalah representasi heksadesimal internal dari sebuah bilangan
double.


\>printhex(pi)


    3.243F6A8885A30*16^0

Format keluaran dapat diubah secara permanen menggunakan perintah
format.


\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Format bawaan adalah format(12).


\>format(12); 1/3


         0.333333333333 

Fungsi seperti shortestformat, shortformat, dan longformat bekerja
pada vektor dengan cara berikut.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format bawaan untuk bilangan skalar adalah format(12). Namun, format
ini dapat diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi longestformat juga mengatur format bilangan skalar.


\>longestformat; pi


    3.141592653589793

Sebagai referensi, berikut adalah daftar format keluaran yang paling
penting.


shortestformat


hortformat


ongformat


ongestformat


format(length,digits)


oodformat(length)


fracformat(length)


defformat


Ketelitian internal EMT adalah sekitar 16 tempat desimal, sesuai
dengan standar IEEE. Bilangan disimpan menggunakan format internal
ini.


Namun, format keluaran EMT dapat diatur dengan cara yang fleksibel.


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Format bawaan adalah defformat().


\>defformat; // default


Terdapat operator singkat yang hanya menampilkan satu nilai. Operator
longest akan menampilkan seluruh digit valid dari sebuah bilangan.


\>longest pi^2/2


          4.934802200544679 

Terdapat juga operator singkat untuk menampilkan hasil dalam format
pecahan. Kita telah menggunakannya sebelumnya.


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menggunakan sistem biner untuk menyimpan
bilangan, nilai 0.1 tidak dapat direpresentasikan secara tepat.
Kesalahan tersebut akan sedikit terakumulasi, seperti yang dapat kamu
lihat pada perhitungan berikut.


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Namun, dengan format bawaan longformat, kamu tidak akan menyadari
kesalahan tersebut. Sebagai kemudahan, keluaran dari bilangan yang
sangat kecil ditampilkan sebagai 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Expressions

String atau nama dapat digunakan untuk menyimpan ekspresi matematika
yang dapat dievaluasi oleh EMT. Untuk melakukannya, gunakan tanda
kurung setelah ekspresi. Jika kamu bermaksud menggunakan sebuah string
sebagai ekspresi, gunakan kebiasaan penamaan seperti fx, fxy, dan
sebagainya. Ekspresi memiliki prioritas lebih tinggi daripada fungsi.


Variabel global dapat digunakan dalam proses evaluasi.


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter ditetapkan secara berurutan pada x, y, dan z. Parameter
tambahan dapat ditambahkan menggunakan parameter yang diberi nilai
(assigned parameters).


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perhatikan bahwa ekspresi akan selalu menggunakan variabel global,
meskipun terdapat variabel dalam suatu fungsi yang memiliki nama sama.
(Jika tidak demikian, evaluasi ekspresi di dalam fungsi dapat
menghasilkan perilaku yang sangat membingungkan bagi pengguna yang
memanggil fungsi tersebut.)


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // computes 4\*3^2 not 5\*3^2


    36

Jika kamu ingin menggunakan nilai at yang berbeda dari nilai
globalnya, kamu perlu menambahkan at=value.


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai referensi, perlu diketahui bahwa kumpulan pemanggilan (call
collections), yang dibahas di bagian lain, dapat berisi ekspresi.
Dengan demikian, contoh sebelumnya dapat dibuat sebagai berikut.


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Ekspresi dalam variabel x sering kali digunakan seperti fungsi.


Perlu diperhatikan bahwa mendefinisikan sebuah fungsi dengan nama yang
sama seperti ekspresi simbolik global akan menghapus variabel
tersebut. Hal ini dilakukan untuk menghindari kebingungan antara
ekspresi simbolik dan fungsi.


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Berdasarkan konvensi, ekspresi simbolik atau numerik sebaiknya diberi
nama fx, fxy, dan sebagainya. Pola penamaan ini tidak boleh digunakan
untuk fungsi.


\>fx &= diff(x^x,x); $&fx


$$x^{x}\,\left(\log x+1\right)$$Bentuk khusus dari sebuah ekspresi memungkinkan variabel apa pun
digunakan sebagai parameter tanpa nama dalam evaluasi ekspresi, tidak
hanya x, y, dan sebagainya. Untuk melakukannya, awali ekspresi dengan
@(variables) ....


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Hal ini memungkinkan manipulasi ekspresi dengan variabel lain pada
fungsi-fungsi EMT yang memerlukan sebuah ekspresi dalam variabel x.


Cara paling sederhana untuk mendefinisikan fungsi sederhana adalah
dengan menyimpan rumusnya dalam sebuah ekspresi simbolik atau numerik.
Jika variabel utamanya adalah x, ekspresi tersebut dapat dievaluasi
seperti sebuah fungsi.


Seperti yang terlihat pada contoh berikut, variabel global dapat
digunakan selama proses evaluasi.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Semua variabel lain dalam ekspresi dapat ditentukan pada saat evaluasi
menggunakan parameter yang diberi nilai (assigned parameter).


\>fx(0.5,a=1.1)


    -0.425

Sebuah ekspresi tidak harus selalu bersifat simbolik. Hal ini
diperlukan jika ekspresi tersebut mengandung fungsi-fungsi yang hanya
dikenal oleh kernel numerik, bukan oleh Maxima.


# Symbolic Mathematics

EMT melakukan perhitungan matematika simbolik dengan bantuan Maxima.
Untuk informasi lebih lanjut, mulailah dengan tutorial berikut atau
lihat dokumentasi referensi Maxima. Pengguna yang sudah ahli dalam
Maxima perlu memperhatikan bahwa terdapat perbedaan sintaks antara
sintaks asli Maxima dan sintaks bawaan ekspresi simbolik dalam EMT.


Matematika simbolik terintegrasi secara langsung ke dalam Euler
menggunakan tanda &amp;. Setiap ekspresi yang diawali dengan &amp; merupakan
ekspresi simbolik. Ekspresi tersebut dievaluasi dan ditampilkan oleh
Maxima.


Pertama-tama, Maxima memiliki sistem aritmetika yang tidak terbatas
(infinite arithmetic) sehingga dapat menangani bilangan yang sangat
besar.


\>$&44!


$$2658271574788448768043625811014615890319638528000000000$$Dengan cara ini, kamu dapat menghitung hasil yang besar secara eksak.
Mari kita hitung:


\>$& 44!/(34!\*10!) // nilai C(44,10)


$$2481256778$$Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk melakukan
perhitungan ini (begitu juga dengan bagian numerik EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


$$2481256778$$Untuk mempelajari lebih lanjut tentang fungsi tertentu, klik dua kali
pada fungsi tersebut. Sebagai contoh, cobalah klik dua kali pada
&amp;binomial di baris perintah sebelumnya. Tindakan ini akan membuka
dokumentasi Maxima yang disediakan oleh pengembang program tersebut.


Kamu akan mengetahui bahwa perintah berikut juga dapat digunakan.


\>$binomial(x,3) // C(x,3)


$$\frac{\left(x-2\right)\,\left(x-1\right)\,x}{6}$$Jika ingin mengganti x dengan nilai tertentu, gunakan perintah with.


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


$$120$$Dengan cara tersebut, kamu dapat menggunakan solusi dari suatu
persamaan ke dalam persamaan lainnya.


Ekspresi simbolik ditampilkan oleh Maxima dalam bentuk dua dimensi
(2D). Hal ini disebabkan oleh adanya tanda khusus (symbolic flag)
dalam string.


Seperti yang telah kamu lihat pada contoh sebelumnya dan contoh
berikutnya, jika LaTeX telah terpasang, kamu dapat menampilkan
ekspresi simbolik menggunakan LaTeX. Jika tidak, perintah berikut akan
menghasilkan pesan kesalahan.


Untuk menampilkan ekspresi simbolik menggunakan LaTeX, gunakan $ di
depan &amp; (atau kamu dapat menghilangkan &amp;) sebelum perintah. Jangan
menjalankan perintah Maxima dengan $ jika LaTeX belum terpasang.


\>$(3+x)/(x^2+1)


$$\frac{x+3}{x^2+1}$$Ekspresi simbolik diuraikan oleh Euler. Jika kamu memerlukan sintaks
yang kompleks dalam satu ekspresi, kamu dapat mengapit ekspresi
tersebut dengan tanda kutip "...". Penggunaan lebih dari satu ekspresi
sederhana sebenarnya memungkinkan, tetapi sangat tidak disarankan.


\>&"v := 5; v^2"


    
                                      25
    

Sebagai pelengkap, perlu diketahui bahwa ekspresi simbolik dapat
digunakan dalam program, tetapi harus diapit dengan tanda kutip.
Selain itu, pemanggilan Maxima pada waktu kompilasi (compile time)
jauh lebih efektif jika memungkinkan.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


$$x^4+4\,x^3+6\,x^2+4\,x+1$$$$4\,\left(x+1\right)^3$$Sekali lagi, % merujuk pada hasil sebelumnya.


Untuk mempermudah penggunaan, kita menyimpan solusi ke dalam sebuah
variabel simbolik. Variabel simbolik didefinisikan menggunakan &amp;=.


\>fx &= (x+1)/(x^4+1); $&fx


Ekspresi simbolik dapat digunakan dalam ekspresi simbolik lainnya.


\>$&factor(diff(fx,x))


$$3\,x^2-a$$Perintah Maxima juga dapat dimasukkan secara langsung. Awali baris
perintah dengan ::. Sintaks Maxima disesuaikan dengan sintaks EMT.
Mode ini disebut compatibility mode atau mode kompatibilitas.


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika kamu ingin menggunakan sintaks asli Maxima, kamu dapat
melakukannya dengan menggunakan :::.


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

$$x^3\,e^{x}$$Variabel seperti itu dapat digunakan dalam ekspresi simbolik lainnya.
Perhatikan bahwa dalam perintah berikut, ruas kanan dari &amp;= dievaluasi
sebelum dilakukan penugasan ke Fx.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    

$$125\,e^5$$    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk mengevaluasi suatu ekspresi dengan nilai variabel tertentu, kamu
dapat menggunakan operator with.


Baris perintah berikut juga menunjukkan bahwa Maxima dapat
mengevaluasi suatu ekspresi secara numerik menggunakan float().


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


$$x\,\left(x^2+6\,x+6\right)\,e^{x}$$Untuk memperoleh kode LaTeX dari suatu ekspresi, kamu dapat
menggunakan perintah tex.


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi sama seperti ekspresi numerik.


\>fx(0.5)


    0.206090158838

Dalam ekspresi simbolik, cara tersebut tidak dapat digunakan karena
Maxima tidak mendukungnya. Sebagai gantinya, gunakan sintaks with
(bentuk yang lebih sederhana dari perintah at(...) pada Maxima).


\>$&fx with x=1/2


$$\frac{\sqrt{e}}{8}$$Penugasan juga dapat dilakukan secara simbolik.


\>$&fx with x=1+t


$$\left(t+1\right)^3\,e^{t+1}$$Perintah solve digunakan untuk menyelesaikan ekspresi simbolik
terhadap suatu variabel dalam Maxima. Hasilnya berupa sebuah vektor
yang berisi solusi-solusi.


\>$&solve(x^2+x=4,x)


$$\left[ x=\frac{-\sqrt{17}-1}{2} , x=\frac{\sqrt{17}-1}{2} \right] $$Bandingkan dengan perintah numerik solve dalam Euler, yang memerlukan
nilai awal dan secara opsional dapat menerima nilai target.


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari solusi simbolik dapat dihitung dengan mengevaluasi
hasil simbolik tersebut. Euler akan mengabaikan bagian penugasan
seperti x=. Jika kamu tidak memerlukan hasil numerik untuk perhitungan
selanjutnya, kamu juga dapat meminta Maxima mencari nilai numeriknya.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


$$\left[ x=-\sqrt{5}-1 , x=\sqrt{5}-1 \right] $$    [-3.23607,  1.23607]

$$\left[ x=-3.23606797749979 , x=1.23606797749979 \right] $$Untuk mendapatkan solusi simbolik tertentu, kamu dapat menggunakan
with dan indeks.


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


$$\left[ x=\frac{-\sqrt{5}-1}{2} , x=\frac{\sqrt{5}-1}{2} \right] $$$$\frac{\sqrt{5}-1}{2}$$Untuk menyelesaikan suatu sistem persamaan, gunakan sebuah vektor yang
berisi persamaan-persamaan. Hasilnya berupa sebuah vektor yang berisi
solusi-solusi.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


$$\left[ \left[ x=2 , y=1 \right]  , \left[ x=1 , y=2 \right] 
  \right] $$$$2$$Ekspresi simbolik dapat memiliki flag atau penanda yang menunjukkan
perlakuan khusus dalam Maxima. Beberapa flag juga dapat digunakan
sebagai perintah, sedangkan yang lainnya tidak. Flag ditambahkan
menggunakan tanda | (bentuk yang lebih sederhana dari ev(...,flags)).


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan


$$\frac{3\,x^2}{x+1}-\frac{x^3-1}{\left(x+1\right)^2}$$\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan


$$\frac{2\,x^3+3\,x^2+1}{x^2+2\,x+1}$$\>$&factor(%)


$$\frac{2\,x^3+3\,x^2+1}{\left(x+1\right)^2}$$# Functions

Di dalam EMT, fungsi merupakan program yang didefinisikan menggunakan
perintah function. Fungsi dapat berupa fungsi satu baris (one-line
function) atau fungsi beberapa baris (multiline function).


Fungsi satu baris dapat berupa fungsi numerik atau simbolik. Fungsi
satu baris numerik didefinisikan menggunakan :=.


\>function f(x) := x\*sqrt(x^2+1)


Untuk memberikan gambaran, berikut ditunjukkan berbagai kemungkinan
definisi fungsi satu baris. Fungsi dapat dievaluasi seperti fungsi
bawaan Euler lainnya.


\>f(2)


    4.472135955

Fungsi ini juga dapat digunakan untuk vektor karena ekspresi yang
digunakan di dalam fungsi telah mendukung operasi vektor sesuai dengan
bahasa matriks Euler.


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi juga dapat digambarkan dalam grafik. Sebagai pengganti
ekspresi, kita hanya perlu memberikan nama fungsi.


Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus
diberikan dalam bentuk string.


\>solve("f",1,y=1)


    0.786151377757

Secara bawaan, jika kita ingin mengganti fungsi bawaan, kita harus
menambahkan kata kunci overwrite. Mengganti fungsi bawaan dapat
berbahaya dan menyebabkan masalah pada fungsi lain yang bergantung
padanya.


Kita tetap dapat memanggil fungsi bawaan menggunakan awalan _..., jika
fungsi tersebut merupakan bagian dari inti Euler.


\>function overwrite sin (x) := \_sin(x°) // redine sine in degrees

\>sin(45)


    0.707106781187

Sebaiknya kita menghapus redefinisi fungsi sin tersebut.


\>forget sin; sin(pi/4)


    0.707106781187

## Default Parameters

Fungsi numerik dapat memiliki parameter bawaan.


\>function f(x,a=1) := a\*x^2


Jika parameter tersebut tidak dicantumkan, fungsi akan menggunakan
nilai bawaannya.


\>f(4)


    16

Jika kita memberikan nilai pada parameter tersebut, nilai bawaan akan
digantikan.


\>f(4,5)


    80

Parameter yang diberi nilai secara langsung (assigned parameter) juga
dapat menggantikan nilai bawaan. Cara ini digunakan oleh banyak fungsi
Euler, seperti plot2d dan plot3d.


\>f(4,a=1)


    16

Jika suatu variabel bukan merupakan parameter, variabel tersebut harus
bersifat global. Fungsi satu baris dapat mengakses variabel global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Namun, parameter yang diberi nilai secara langsung dapat menggantikan
nilai global.


Jika argumen tidak terdapat dalam daftar parameter yang telah
ditentukan sebelumnya, argumen tersebut harus dideklarasikan
menggunakan :=!


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan menggunakan &amp;=. Fungsi ini didefinisikan
di dalam Euler dan Maxima sehingga dapat digunakan pada keduanya.


Ekspresi definisinya diproses oleh Maxima sebelum fungsi tersebut
didefinisikan.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


$$x^3-x\,e^ {- x }$$Fungsi simbolik dapat digunakan dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


$$x\,e^ {- x }-e^ {- x }+3\,x^2$$$$\frac{e^ {- \frac{4}{3} }}{3}+\frac{16}{3}$$Fungsi tersebut juga dapat digunakan dalam ekspresi numerik. Tentu
saja, hal ini hanya dapat dilakukan jika EMT mampu menginterpretasikan
seluruh bagian di dalam fungsi.


\>g(5+g(1))


    178.635099908

Fungsi tersebut juga dapat digunakan untuk mendefinisikan fungsi
simbolik atau ekspresi lainnya.


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


$$\frac{e^ {- c }\,\left(c^4\,e^{c}+4\,c+4\right)}{4}$$\>solve(&g(x),0.5)


    0.703467422498

Perintah berikut juga dapat digunakan. Hal ini karena Euler
menggunakan ekspresi simbolik di dalam fungsi g jika tidak menemukan
variabel simbolik bernama g, dan jika terdapat fungsi simbolik bernama
g.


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


$$x^3-x$$Dengan menggunakan &amp;=, fungsi tersebut bersifat simbolik dan dapat
digunakan dalam ekspresi simbolik lainnya.


\>$&integrate(f(x),x)


$$\frac{x^4}{4}-\frac{x^2}{2}$$Dengan menggunakan :=, fungsi tersebut bersifat numerik. Salah satu
contohnya adalah integral tentu berikut:


Integral tersebut tidak dapat dievaluasi secara simbolik.


Jika kita mendefinisikan ulang fungsi dengan kata kunci map, fungsi
tersebut dapat digunakan untuk vektor (x). Secara internal, fungsi
akan dipanggil satu kali untuk setiap nilai (x), kemudian hasilnya
disimpan dalam sebuah vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi juga dapat memiliki nilai bawaan untuk parameternya.


\>function mylog (x,base=10) := ln(x)/ln(base);


Sekarang fungsi tersebut dapat dipanggil dengan atau tanpa parameter
base.


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, kita juga dapat menggunakan parameter yang diberi nilai
secara langsung (assigned parameters).


\>mylog(E^2,base=E)


    2

Sering kali, kita ingin menggunakan fungsi untuk vektor secara
keseluruhan pada suatu tempat, tetapi menggunakannya untuk
elemen-elemen secara individual pada tempat lain. Hal ini dapat
dilakukan menggunakan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


$$b^2-a\,b+b+a^2$$$$y^2-x\,y+y+x^2$$Fungsi simbolik seperti ini dapat digunakan untuk variabel simbolik.


Namun, fungsi tersebut juga dapat digunakan untuk vektor numerik.


\>v=[3,4]; f(v)


    17

Terdapat pula fungsi yang sepenuhnya simbolik (purely symbolic
functions), yaitu fungsi yang tidak dapat digunakan secara numerik.


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


$$y^4-6\,x^2\,y^2+x^4$$$$0$$Namun, tentu saja fungsi tersebut tetap dapat digunakan dalam ekspresi
simbolik atau dalam definisi fungsi simbolik lainnya.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


$$10\,\left(y^2+x\right)^3\,\left(9\,y^2+x+2\right)$$Ringkasan


&amp;= digunakan untuk mendefinisikan fungsi simbolik.


:= digunakan untuk mendefinisikan fungsi numerik.


&amp;&amp;= digunakan untuk mendefinisikan fungsi yang sepenuhnya simbolik
(purely symbolic functions).


# Solving Expressions

Ekspresi dapat diselesaikan secara numerik maupun simbolik.


Untuk menyelesaikan ekspresi sederhana dengan satu variabel, kita
dapat menggunakan fungsi solve(). Fungsi ini membutuhkan nilai awal
(start value) untuk memulai pencarian. Secara internal, solve()
menggunakan metode sekan (secant method).


\>solve("x^2-2",1)


    1.41421356237

Perintah ini juga dapat digunakan untuk ekspresi simbolik. Perhatikan
contoh berikut.


\>$&solve(x^2=2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(x^2-2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(a\*x^2+b\*x+c=0,x)


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,
 a\,c}-b}{2\,a} \right] $$\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


$$\left[ \left[ x=-\frac{c\,e}{b\,\left(d-5\right)-a\,e} , y=\frac{c
 \,\left(d-5\right)}{b\,\left(d-5\right)-a\,e} \right]  \right] $$\>px &= 4\*x^8+x^7-x^4-x; $&px


$$4\,x^8+x^7-x^4-x$$Sekarang kita mencari titik ketika nilai polinomial tersebut sama
dengan 2. Pada fungsi solve(), nilai target bawaan (y=0) dapat diubah
menggunakan variabel yang diberi nilai secara langsung (assigned
variable).


Kita menggunakan (y=2), kemudian memeriksanya dengan mengevaluasi
polinomial pada hasil sebelumnya.


\>solve(px,1,y=2), px(%)


    0.966715594851
    2

Menyelesaikan ekspresi simbolik dalam bentuk simbolik akan
menghasilkan daftar penyelesaian. Kita menggunakan pemecah simbolik
solve() yang disediakan oleh Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


$$\left[ x=\frac{1-\sqrt{5}}{2} , x=\frac{\sqrt{5}+1}{2} \right] $$Cara termudah untuk mendapatkan nilai numeriknya adalah dengan
mengevaluasi penyelesaian tersebut secara numerik, seperti
mengevaluasi sebuah ekspresi.


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Untuk menggunakan penyelesaian tersebut secara simbolik dalam ekspresi
lain, cara termudah adalah menggunakan perintah with.


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


$$\frac{\left(\sqrt{5}-1\right)^2}{4}$$$$0$$Sistem persamaan juga dapat diselesaikan secara simbolik menggunakan
vektor yang berisi persamaan dan pemecah simbolik solve(). Jawabannya
berupa daftar yang berisi daftar-daftar persamaan.


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


$$\left[ \left[ x=-1 , y=3 \right]  , \left[ x=1 , y=1 \right]  , 
 \left[ x=0 , y=2 \right]  \right] $$Fungsi f() dapat mengakses variabel global. Namun, sering kali kita
ingin menggunakan parameter lokal.


Sebagai contoh, perhatikan persamaan berikut:


dengan (a=3).


\>function f(x,a) := x^a-a^x;


Salah satu cara untuk memberikan parameter tambahan kepada f() adalah
dengan menggunakan daftar yang berisi nama fungsi dan parameternya.
Cara lainnya adalah menggunakan parameter yang dipisahkan dengan titik
koma (semicolon parameters).


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Cara ini juga dapat digunakan untuk ekspresi. Namun, dalam hal
tersebut, elemen daftar harus diberi nama. (Penjelasan lebih lanjut
tentang daftar terdapat dalam tutorial mengenai sintaks EMT.)


\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    2.54116291558

# Menyelesaikan Pertidaksamaan

Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya,
melainkan dengan bantuan Maxima, artinya secara eksak (simbolik).
Perintah Maxima yang digunakan adalah fourier_elim(), yang harus
dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.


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
  \right] $$# The Matrix Language

Dokumentasi inti EMT membahas secara terperinci mengenai bahasa
matriks Euler.


Vektor dan matriks dimasukkan menggunakan tanda kurung siku [].
Elemen-elemen dipisahkan dengan koma, sedangkan baris-baris dipisahkan
dengan titik koma.


\>A=[1,2;3,4]


                1             2 
                3             4 

Perkalian matriks dinyatakan menggunakan tanda titik ..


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

Hal utama dari bahasa matriks adalah bahwa semua fungsi dan operator
bekerja pada setiap elemen secara terpisah.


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

Operasi tersebut bukan merupakan perkalian matriks, melainkan
perkalian elemen demi elemen. Cara yang sama juga berlaku untuk
vektor.


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Jika salah satu operand merupakan vektor atau skalar, operand tersebut
akan diperluas dengan cara yang sesuai.


\>2\*A


                2             4 
                6             8 

Sebagai contoh, jika operand berupa vektor kolom, elemen-elemennya
akan diterapkan pada setiap baris matriks A.


\>[1,2]\*A


                1             4 
                3             8 

Jika operand berupa vektor baris, elemen-elemennya akan diterapkan
pada setiap kolom matriks A.


\>A\*[2,3]


                2             6 
                6            12 

Kita dapat membayangkan perkalian ini seolah-olah vektor baris (v)
diduplikasi sehingga membentuk matriks dengan ukuran yang sama seperti
A.


\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Hal ini juga berlaku untuk dua vektor, ketika salah satunya merupakan
vektor baris dan yang lainnya merupakan vektor kolom.


Kita akan menghitung (i \times j), dengan (i,j) dari 1 sampai 5.
Caranya adalah mengalikan vektor 1:5 dengan transposenya. Bahasa
matriks Euler secara otomatis menghasilkan tabel nilai.


\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


                1             2             3             4             5 
                2             4             6             8            10 
                3             6             9            12            15 
                4             8            12            16            20 
                5            10            15            20            25 

Sekali lagi, ingat bahwa operasi ini bukan merupakan perkalian
matriks!


\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    55

\>sum((1:5)\*(1:5)) // sama hasilnya


    55

&lt;text color="secondary" size="xs"&gt;Catatan: Keluaran matriks pada
bagian ini tidak terbaca utuh dalam teks sumber yang diberikan.&lt;/text&gt;


\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    [1,  1,  1,  1,  1,  0,  0,  0,  0,  0]

Sebagai contoh, kita dapat menghitung banyaknya elemen yang memenuhi
suatu kondisi menggunakan fungsi sum().


\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

Euler memiliki operator perbandingan, seperti ==, yang digunakan untuk
memeriksa kesamaan.


Hasilnya berupa vektor yang berisi angka 0 dan 1, dengan angka 1
menyatakan benar (true).


\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

Dari vektor tersebut, fungsi nonzeros memilih elemen-elemen yang tidak
bernilai nol.


Dalam contoh ini, kita memperoleh indeks dari semua elemen yang lebih
besar dari 50.


\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

Tentu saja, kita dapat menggunakan vektor indeks tersebut untuk
memperoleh nilai-nilai yang bersesuaian di dalam t.


\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Sebagai contoh, kita akan mencari semua bilangan dari 1 sampai 1000
yang kuadratnya memiliki sisa 5 ketika dibagi 11 dan sisa 3 ketika
dibagi 13.


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

EMT tidak sepenuhnya efektif untuk perhitungan bilangan bulat. Hal ini
karena EMT menggunakan bilangan titik mengambang presisi ganda (double
precision floating point) secara internal.


Namun, EMT sering kali tetap sangat berguna.


Kita dapat memeriksa apakah suatu bilangan merupakan bilangan prima.
Sebagai contoh, kita akan mencari tahu berapa banyak bilangan kuadrat
ditambah 1 yang merupakan bilangan prima.


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

Fungsi nonzeros() hanya bekerja untuk vektor. Untuk matriks, kita
dapat menggunakan fungsi mnonzeros().


\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 

Fungsi tersebut mengembalikan indeks elemen-elemen yang tidak bernilai
nol.


\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

Indeks-indeks tersebut dapat digunakan untuk mengatur elemen-elemen
matriks menjadi suatu nilai tertentu.


\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

Fungsi mset() juga dapat mengatur elemen-elemen pada indeks tertentu
menggunakan nilai dari matriks lain.


\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

Kita juga dapat memperoleh elemen-elemen tersebut dalam bentuk vektor
menggunakan fungsi mget().


\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

Fungsi lain yang berguna adalah extrema. Fungsi ini mengembalikan
nilai minimum dan maksimum pada setiap baris matriks beserta posisi
indeksnya.


\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

Kita dapat menggunakan hasil tersebut untuk mengambil nilai maksimum
pada setiap baris.


\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

Hal ini tentu saja memberikan hasil yang sama dengan fungsi max().


\>max(A)'


    [0.765761,  0.952814,  0.548138]

Namun, dengan mget(), kita dapat mengambil indeks dan menggunakan
informasi tersebut untuk mengambil elemen-elemen pada posisi yang sama
dari matriks lain.


\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

# Other Matrix Functions (Building Matrix)

Untuk membangun sebuah matriks, kita dapat menumpuk satu matriks di
atas matriks lainnya. Jika keduanya tidak memiliki jumlah kolom yang
sama, matriks yang lebih pendek akan diisi dengan angka 0.


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

Dengan cara yang sama, kita dapat menggabungkan sebuah matriks dengan
matriks lainnya secara berdampingan, jika keduanya memiliki jumlah
baris yang sama.


\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

Jika keduanya tidak memiliki jumlah baris yang sama, matriks yang
lebih pendek akan diisi dengan angka 0.


Terdapat pengecualian terhadap aturan ini. Bilangan real yang
digabungkan dengan suatu matriks akan digunakan sebagai kolom yang
seluruh elemennya berisi bilangan real tersebut.


\>A|1


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             1 
        0.0257573      0.658585      0.629832      0.770895             1 

Kita juga dapat membuat matriks dari vektor baris dan vektor kolom.


\>[v;v]


                1             2             3 
                1             2             3 

\>[v',v']


                1             1 
                2             2 
                3             3 

Tujuan utama dari operasi ini adalah untuk menginterpretasikan sebuah
vektor yang berisi ekspresi terhadap vektor kolom.


\>"[x,x^2]"(v')


                1             1 
                2             4 
                3             9 

Untuk mendapatkan ukuran matriks A, kita dapat menggunakan
fungsi-fungsi berikut.


\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    2
    4
    [2,  4]
    4

Untuk vektor, terdapat fungsi length().


\>length(2:10)


    9

Terdapat banyak fungsi lain yang dapat digunakan untuk menghasilkan
matriks.


\>ones(2,2)


                1             1 
                1             1 

Fungsi ini juga dapat digunakan dengan satu parameter. Untuk
mendapatkan vektor yang berisi bilangan selain 1, gunakan perintah
berikut.


\>ones(5)\*6


    [6,  6,  6,  6,  6]

Matriks yang berisi bilangan acak juga dapat dibuat menggunakan
random() dengan distribusi seragam (uniform distribution) atau
normal() dengan distribusi Gauss (Gaussian distribution).


\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

Berikut adalah fungsi lain yang berguna untuk menyusun ulang
elemen-elemen suatu matriks ke dalam bentuk matriks yang berbeda.


\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


                1             2             3 
                4             5             6 
                7             8             9 

Dengan fungsi berikut, kita dapat menggunakan redim() dan fungsi dup()
untuk membuat fungsi rep(), yang mengulang sebuah vektor sebanyak (n)
kali.


\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


Mari kita uji fungsi tersebut.


\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

Fungsi multdup() digunakan untuk menggandakan setiap elemen dari suatu
vektor.


\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

Fungsi flipx() dan flipy() membalik urutan baris atau kolom suatu
matriks. Dengan kata lain, fungsi flipx() membalik matriks secara
horizontal.


\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

Untuk melakukan rotasi, Euler menyediakan fungsi rotleft() dan
rotright().


\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

Fungsi khusus lainnya adalah drop(v,i), yang digunakan untuk menghapus
elemen-elemen dengan indeks tertentu dari vektor v.


\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

Fungsi khusus lainnya adalah drop(v,i), yang digunakan untuk menghapus
elemen-elemen dengan indeks tertentu dari vektor v.


\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

Seperti yang dapat kita lihat, tidak masalah jika indeks yang
digunakan berada di luar rentang (seperti 0), memiliki indeks yang
berulang, atau tidak diurutkan.


\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

Terdapat beberapa fungsi khusus untuk mengatur diagonal atau
menghasilkan matriks diagonal.


Kita mulai dengan matriks identitas.


\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

Selanjutnya, kita mengatur diagonal bawah dengan indeks (-1) menjadi
nilai dari 1 sampai 4.


\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

Perhatikan bahwa kita tidak mengubah matriks A. Fungsi setdiag()
menghasilkan sebuah matriks baru.


Berikut adalah fungsi untuk menghasilkan matriks tridiagonal.


\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

Diagonal suatu matriks juga dapat diambil dari matriks tersebut.


Untuk memperlihatkannya, kita menyusun ulang vektor 1:9 menjadi
matriks berukuran (3\times3).


\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

Sekarang kita dapat mengambil elemen-elemen diagonalnya.


\>d=getdiag(A,0)


    [1,  5,  9]

Sebagai contoh, kita dapat membagi matriks tersebut dengan vektor
diagonalnya. Bahasa matriks akan memastikan bahwa vektor kolom
diterapkan pada matriks baris demi baris.


\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

# Vectorization

Hampir semua fungsi di Euler dapat bekerja dengan masukan berupa
matriks dan vektor, jika hal tersebut memungkinkan.


Sebagai contoh, fungsi sqrt() menghitung akar kuadrat dari setiap
elemen vektor atau matriks.


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

Dengan demikian, kita dapat dengan mudah membuat tabel nilai. Berikut
adalah salah satu cara untuk menggambar grafik suatu fungsi (cara
lainnya menggunakan sebuah ekspresi).


\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan


Dengan menggunakan operator titik dua a:delta:b, vektor yang berisi
nilai-nilai suatu fungsi dapat dibuat dengan mudah.


Pada contoh berikut, kita membuat vektor nilai t[i] dengan jarak 0.1,
mulai dari -1 hingga 1. Kemudian, kita membuat vektor nilai fungsi


\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

EMT memperluas operator untuk skalar, vektor, dan matriks dengan cara
yang sesuai.


Sebagai contoh, perkalian vektor kolom dengan vektor baris akan
menghasilkan sebuah matriks jika operator * digunakan. Pada contoh
berikut, v' adalah vektor yang ditransposisikan (vektor kolom).


\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

Perhatikan bahwa hasil ini sangat berbeda dari perkalian matriks.
Dalam EMT, perkalian matriks dinyatakan dengan tanda titik ..


\>(1:5).(1:5)'


    55

Secara default, vektor baris ditampilkan dalam format ringkas.


\>[1,2,3,4]


    [1,  2,  3,  4]

Untuk matriks, operator khusus . menyatakan perkalian matriks,
sedangkan A' menyatakan transpose. Matriks berukuran 1×1 dapat
digunakan seperti bilangan real.


\>v:=[1,2]; v.v', %^2


    5
    25

Untuk mentransposisikan sebuah matriks, kita menggunakan tanda
apostrof (').


\>v=1:4; v'


                1 
                2 
                3 
                4 

Dengan demikian, kita dapat menghitung perkalian matriks A dengan
vektor v.


\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

Perhatikan bahwa v masih merupakan vektor baris. Oleh karena itu, v'.v
berbeda dengan v.v'.


\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

Untuk vektor baris v, v.v' menghitung kuadrat norma dari v. Hasilnya
adalah sebuah vektor berukuran 1×1, yang dapat digunakan seperti
bilangan real.


\>v.v'


    30

Terdapat pula fungsi norm() (bersama dengan banyak fungsi Aljabar
Linear lainnya).


\>norm(v)^2


    30

Operator dan fungsi mengikuti aturan bahasa matriks Euler.


Berikut adalah ringkasan aturannya.


Fungsi yang diterapkan pada sebuah vektor atau matriks akan diterapkan
pada setiap elemennya.


Operator yang bekerja pada dua matriks dengan ukuran yang sama akan
diterapkan pada setiap pasangan elemen yang bersesuaian.


Jika kedua matriks memiliki dimensi yang berbeda, keduanya akan
diperluas dengan cara yang sesuai sehingga memiliki ukuran yang sama.


Sebagai contoh, sebuah skalar yang dikalikan dengan vektor akan
mengalikan setiap elemen vektor tersebut dengan nilai skalar. Atau,
sebuah matriks yang dikalikan dengan vektor (menggunakan *, bukan .)
akan memperluas vektor hingga memiliki ukuran yang sama dengan matriks
melalui penggandaan elemen.


Berikut adalah contoh sederhana menggunakan operator ^.


\>[1,2,3]^2


    [1,  4,  9]

Berikut adalah contoh yang lebih rumit. Perkalian vektor baris dengan
vektor kolom akan memperluas keduanya melalui penggandaan elemen.


\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

Perhatikan bahwa hasil kali skalar menggunakan perkalian matriks,
bukan operator *!


\>v.v'


    14

Terdapat banyak fungsi untuk matriks. Berikut adalah daftar
singkatnya. Untuk informasi lebih lanjut mengenai perintah-perintah
ini, silakan lihat dokumentasi.


Fungsi


Keterangan


sum, prod


Menghitung jumlah dan hasil kali elemen pada setiap baris.


cumsum, cumprod


Melakukan perhitungan jumlah dan hasil kali secara kumulatif.


extrema


Mengembalikan sebuah vektor yang berisi informasi nilai ekstrem.


diag(A,i)


Mengembalikan diagonal ke-i.


setdiag(A,i,v)


Mengatur diagonal ke-i.


id(n)


Menghasilkan matriks identitas.


det(A)


Menghitung determinan.


charpoly(A)


Menghasilkan polinomial karakteristik.


eigenvalues(A)


Menghitung nilai eigen.


\>v\*v, sum(v\*v), cumsum(v\*v)


    [1,  4,  9]
    14
    [1,  5,  14]

Operator : menghasilkan vektor baris dengan jarak antarelemen yang
sama, dan secara opsional dapat menggunakan ukuran langkah tertentu.


\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

Untuk menggabungkan matriks dan vektor, terdapat operator | dan _.


\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

Elemen-elemen sebuah matriks diakses menggunakan A[i,j].


\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6

Untuk vektor baris atau kolom, v[i] merupakan elemen ke-i dari vektor
tersebut. Untuk matriks, perintah ini mengembalikan seluruh baris ke-i
dari matriks.


\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

Indeks juga dapat berupa vektor baris yang berisi indeks. Tanda :
menyatakan seluruh indeks.


\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

Bentuk singkat untuk : adalah dengan menghilangkan indeks sepenuhnya.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Untuk keperluan vektorisasi, elemen-elemen matriks dapat diakses
seolah-olah elemen tersebut merupakan sebuah vektor.


\>A{4}


    4

Sebuah matriks juga dapat diubah menjadi vektor menggunakan fungsi
redim(). Hal ini juga diterapkan dalam fungsi flatten().


\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

Untuk menggunakan matriks sebagai tabel, mari kita kembalikan format
ke pengaturan awal dan menghitung tabel nilai sinus dan kosinus.


Perhatikan bahwa secara default, sudut dinyatakan dalam radian.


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

Sekarang kita menambahkan kolom-kolom ke dalam sebuah matriks.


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

Dengan menggunakan bahasa matriks, kita dapat menghasilkan beberapa
tabel dari beberapa fungsi sekaligus.


Pada contoh berikut, kita menghitung t[j]^i untuk i mulai dari 1
hingga n. Kita memperoleh sebuah matriks, dengan setiap baris
merupakan tabel nilai t^i untuk satu nilai i.


Dengan kata lain, matriks tersebut memiliki elemen-elemen:


Sebuah fungsi yang tidak dapat bekerja dengan masukan berupa vektor
harus dibuat menjadi vectorized (tervektorisasi). Hal ini dapat
dilakukan dengan kata kunci map pada definisi fungsi. Dengan demikian,
fungsi tersebut akan dievaluasi untuk setiap elemen dari parameter
vektor.


Fungsi integrasi numerik integrate() hanya bekerja dengan batas
interval berupa skalar. Oleh karena itu, kita perlu membuatnya menjadi
fungsi terv ektorisasi.


\>function map f(x) := integrate("x^x",1,x)


Kata kunci map membuat fungsi menjadi terv ektorisasi. Fungsi tersebut
sekarang dapat bekerja dengan vektor bilangan.


\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

# Sub-Matrices and Matrix-Elements

Untuk mengakses elemen matriks, gunakan notasi tanda kurung siku.


\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

Kita dapat mengakses satu baris lengkap dari sebuah matriks.


&gt;A[2]


\>A[2]


    [4,  5,  6]

Untuk vektor baris atau kolom, perintah ini akan mengembalikan sebuah
elemen dari vektor tersebut.


\>v=1:3; v[2]


    2

Untuk memastikan bahwa kita mendapatkan baris pertama dari matriks
berukuran 1×n maupun m×n, tentukan seluruh kolom dengan membiarkan
indeks kedua kosong.


\>A[2,]


    [4,  5,  6]

Jika indeks berupa sebuah vektor yang berisi beberapa indeks, Euler
akan mengembalikan baris-baris matriks yang bersesuaian.


Pada contoh berikut, kita mengambil baris pertama dan kedua dari
matriks A.


\>A[[1,2]]


                1             2             3 
                4             5             6 

Kita bahkan dapat mengubah urutan baris A menggunakan vektor indeks.
Lebih tepatnya, kita tidak mengubah matriks A di sini, tetapi
menghitung versi matriks A yang urutan barisnya telah diubah.


\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

Teknik penggunaan indeks ini juga berlaku untuk kolom.


\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

Contoh berikut memilih seluruh baris matriks A serta kolom kedua dan
ketiga.


\>A[:,3]


                3 
                6 
                9 

Cara lainnya adalah dengan membiarkan indeks pertama kosong.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Kita juga dapat mengambil baris terakhir dari matriks A.


\>A[-1]


    [7,  8,  9]

Sekarang, mari kita mengubah elemen-elemen matriks A dengan memberikan
suatu nilai pada submatriks A. Perintah ini benar-benar mengubah
matriks A yang tersimpan.


\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

Kita juga dapat memberikan nilai pada sebuah baris dari matriks A.


\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

Kita bahkan dapat memberikan nilai pada sebuah submatriks, asalkan
ukurannya sesuai.


\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

Selain itu, beberapa bentuk penulisan singkat juga diperbolehkan.


\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

Peringatan: Indeks yang berada di luar batas matriks akan
mengembalikan matriks kosong atau pesan kesalahan, bergantung pada
pengaturan sistem. Pengaturan bawaan akan menampilkan pesan kesalahan.
Namun, perlu diingat bahwa indeks negatif dapat digunakan untuk
mengakses elemen matriks dengan menghitung dari bagian akhir.


\>A[4]


    Row index 4 out of bounds!
    Error in:
    A[4] ...
        ^

# Sorting and Shuffling

Fungsi sort() mengurutkan sebuah vektor baris.


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Sering kali kita perlu mengetahui indeks dari vektor yang telah
diurutkan pada vektor aslinya. Indeks tersebut dapat digunakan untuk
mengurutkan vektor lain dengan cara yang sama.


Mari kita acak sebuah vektor.


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

Indeks tersebut menunjukkan urutan elemen yang tepat dari vektor v.


\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Hal ini juga berlaku untuk vektor string.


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

Seperti yang dapat dilihat, posisi elemen-elemen yang memiliki nilai
sama ditentukan dengan urutan yang tidak tetap.


\>ind


    [4,  1,  5,  2,  6,  3]

Fungsi unique() mengembalikan daftar elemen unik dari sebuah vektor
dalam urutan yang telah diurutkan.


\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

Hal ini juga berlaku untuk vektor string.


\>unique(s)


    a
    aa
    d
    e

# Linear Algebra

EMT memiliki banyak fungsi untuk menyelesaikan sistem linear, sistem
jarang (sparse systems), maupun masalah regresi.


Untuk sistem linear (Ax=b), kita dapat menggunakan algoritma Gauss,
matriks invers, atau linear fit. Operator A\b menggunakan salah satu
versi dari algoritma Gauss.


\>A=[1,2;3,4]; b=[5;6]; A\\b


               -4 
              4.5 

Sebagai contoh lainnya, kita membuat sebuah matriks berukuran 200×200
dan menghitung jumlah setiap barisnya. Kemudian, kita menyelesaikan
(Ax=b) menggunakan matriks invers. Kita mengukur kesalahan sebagai
penyimpangan maksimum seluruh elemen dari nilai 1, yang tentu saja
merupakan solusi yang benar.


\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      8.790745908981989e-13 

Jika suatu sistem tidak memiliki solusi, linear fit akan meminimalkan
norma dari kesalahan (Ax-b).


\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Determinan matriks ini adalah 0.


\>det(A)


    0

# Symbolic Matrices

Maxima memiliki kemampuan untuk menangani matriks simbolik. Tentu
saja, Maxima dapat digunakan untuk menyelesaikan masalah aljabar
linear sederhana seperti ini.


Kita dapat mendefinisikan matriks untuk Euler dan Maxima menggunakan
&amp;:=, kemudian menggunakannya dalam ekspresi simbolik. Bentuk umum
[...] untuk mendefinisikan matriks juga dapat digunakan di Euler untuk
membuat matriks simbolik.


\>A &= [a,1,1;1,a,1;1,1,a]; $A


$$\begin{pmatrix}a & 1 & 1 \\ 1 & a & 1 \\ 1 & 1 & a \\ \end{pmatrix}$$\>$&det(A), $&factor(%)


$$a\,\left(a^2-1\right)-2\,a+2$$$$\left(a-1\right)^2\,\left(a+2\right)$$\>$&invert(A) with a=0


$$\begin{pmatrix}-\frac{1}{2} & \frac{1}{2} & \frac{1}{2} \\ \frac{1
 }{2} & -\frac{1}{2} & \frac{1}{2} \\ \frac{1}{2} & \frac{1}{2} & -
 \frac{1}{2} \\ \end{pmatrix}$$\>A &= [1,a;b,2]; $A


$$\begin{pmatrix}1 & a \\ b & 2 \\ \end{pmatrix}$$Seperti semua variabel simbolik lainnya, matriks-matriks ini dapat
digunakan dalam ekspresi simbolik lainnya.


\>$&det(A-x\*ident(2)), $&solve(%,x)


$$\left(1-x\right)\,\left(2-x\right)-a\,b$$$$\left[ x=\frac{3-\sqrt{4\,a\,b+1}}{2} , x=\frac{\sqrt{4\,a\,b+1}+3
 }{2} \right] $$Nilai eigen juga dapat dihitung secara otomatis. Hasilnya berupa
sebuah vektor yang berisi dua vektor, yaitu vektor nilai eigen dan
vektor multiplisitasnya.


\>$&eigenvalues([a,1;1,a])


$$\left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right]  \right] $$Untuk mengambil vektor eigen tertentu, kita perlu menggunakan indeks
secara hati-hati.


\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


$$\left[ \left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right] 
  \right]  , \left[ \left[ \left[ 1 , -1 \right]  \right]  , \left[ 
 \left[ 1 , 1 \right]  \right]  \right]  \right] $$    
                                   [1, - 1]
    

Matriks simbolik dapat dievaluasi secara numerik di Euler, sama
seperti ekspresi simbolik lainnya.


\>A(a=4,b=5)


                1             4 
                5             2 

Dalam ekspresi simbolik, gunakan with.


\>$&A with [a=4,b=5]


$$\begin{pmatrix}1 & 4 \\ 5 & 2 \\ \end{pmatrix}$$Akses ke baris-baris matriks simbolik bekerja sama seperti pada
matriks numerik.


\>$&A[1]


$$\left[ 1 , a \right] $$Sebuah ekspresi simbolik dapat memuat suatu penugasan nilai. Penugasan
tersebut akan mengubah matriks A.


\>&A[1,1]:=t+1; $&A


$$\begin{pmatrix}t+1 & a \\ b & 2 \\ \end{pmatrix}$$Maxima memiliki fungsi-fungsi simbolik untuk membuat vektor dan
matriks. Untuk hal ini, silakan lihat dokumentasi Maxima atau tutorial
mengenai Maxima di EMT.


\>v &= makelist(1/(i+j),i,1,3); $v


$$\left[ \frac{1}{j+1} , \frac{1}{j+2} , \frac{1}{j+3} \right] $$\>B &:= [1,2;3,4]; $B, $&invert(B)


$$\begin{pmatrix}1 & 2 \\ 3 & 4 \\ \end{pmatrix}$$$$\begin{pmatrix}-2 & 1 \\ \frac{3}{2} & -\frac{1}{2} \\ 
 \end{pmatrix}$$Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi
lebih lanjut mengenai Maxima, lihat bagian pengantar Maxima.


\>$&invert(B)()


               -2             1 
              1.5          -0.5 

Euler juga memiliki fungsi xinv() yang lebih kuat. Fungsi ini
melakukan perhitungan lebih lanjut untuk memperoleh hasil yang lebih
eksak.


Perhatikan bahwa dengan &amp;:=, matriks B didefinisikan sebagai matriks
simbolik dalam ekspresi simbolik dan sebagai matriks numerik dalam
ekspresi numerik. Oleh karena itu, kita dapat menggunakannya di sini.


\>longest B.xinv(B)


                          1                       0 
                          0                       1 

Sebagai contoh, nilai eigen dari A dapat dihitung secara numerik.


\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    [16.1168,  -1.11684,  0]

Atau, kita dapat menghitungnya secara simbolik. Lihat tutorial
mengenai Maxima untuk penjelasan lebih lanjut.


\>$&eigenvalues(@A)


$$\left[ \left[ \frac{15-3\,\sqrt{33}}{2} , \frac{3\,\sqrt{33}+15}{2}
  , 0 \right]  , \left[ 1 , 1 , 1 \right]  \right] $$# Numerical Values in symbolic Expressions

Sebuah ekspresi simbolik pada dasarnya hanyalah sebuah string yang
berisi suatu ekspresi. Jika kita ingin mendefinisikan sebuah nilai
yang dapat digunakan baik dalam ekspresi simbolik maupun ekspresi
numerik, kita harus menggunakan &amp;:=.


\>A &:= [1,pi;4,5]


                1       3.14159 
                4             5 

Masih terdapat perbedaan antara bentuk numerik dan bentuk simboliknya.
Ketika matriks diubah ke bentuk simbolik, nilai real akan menggunakan
pendekatan pecahan.


\>$&A


$$\begin{pmatrix}1 & \frac{1146408}{364913} \\ 4 & 5 \\ \end{pmatrix}$$Untuk menghindari hal ini, terdapat fungsi mxmset(variable).


\>mxmset(A); $&A


$$\begin{pmatrix}1 & 3.141592653589793 \\ 4 & 5 \\ \end{pmatrix}$$Maxima juga dapat melakukan perhitungan menggunakan bilangan titik
mengambang (floating-point numbers), bahkan bilangan titik mengambang
berukuran besar dengan 32 digit. Namun, proses evaluasinya jauh lebih
lambat.


\>$&bfloat(sqrt(2)), $&float(sqrt(2))


$$1.4142135623730950488016887242097_B \times 10^{0}$$$$1.414213562373095$$Ketelitian bilangan titik mengambang berukuran besar dapat diubah.


\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

Variabel numerik dapat digunakan dalam ekspresi simbolik apa pun
dengan menggunakan @var.


Perhatikan bahwa hal ini hanya diperlukan jika variabel tersebut telah
didefinisikan sebagai variabel numerik menggunakan := atau =.


\>B:=[1,pi;3,4]; $&det(@B)


$$-5.424777960769379$$# Demo - Interest Rates

Di bawah ini, kita menggunakan Euler Math Toolbox (EMT) untuk
menghitung suku bunga. Kita melakukannya secara numerik dan simbolik
untuk menunjukkan bagaimana Euler dapat digunakan dalam menyelesaikan
permasalahan kehidupan nyata.


Misalkan kita memiliki modal awal sebesar 5000 (misalnya dalam dolar).


\>K=5000


    5000

Sekarang, kita mengasumsikan suku bunga sebesar 3% per tahun. Mari
kita tambahkan satu kali bunga sederhana dan hitung hasilnya.


\>K\*1.03


    5150

Euler juga dapat memahami sintaks berikut.


\>K+K\*3%


    5150

Namun, lebih mudah jika kita menggunakan faktor pengali.


\>q=1+3%, K\*q


    1.03
    5150

Untuk jangka waktu 10 tahun, kita cukup mengalikan faktor tersebut dan
memperoleh nilai akhir dengan menggunakan bunga majemuk.


\>K\*q^10


    6719.58189672

Untuk keperluan kita, kita dapat mengatur format agar menampilkan 2
angka di belakang tanda desimal.


\>format(12,2); K\*q^10


        6719.58 

Mari kita tampilkan hasil yang telah dibulatkan menjadi 2 angka di
belakang koma dalam sebuah kalimat lengkap.


\>"Starting from " + K + "$ you get " + round(K\*q^10,2) + "$."


    Starting from 5000$ you get 6719.58$.

Bagaimana jika kita ingin mengetahui hasil sementara dari tahun
pertama hingga tahun kesembilan? Untuk hal ini, bahasa matriks Euler
sangat membantu. Kita tidak perlu menulis perulangan, tetapi cukup
memasukkan perintah berikut.


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Bagaimana cara kerja ini? Pertama, ekspresi 0:10 menghasilkan sebuah
vektor bilangan bulat.


\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Kemudian, semua operator dan fungsi di Euler dapat diterapkan pada
setiap elemen vektor. Jadi,


\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

merupakan sebuah vektor yang berisi faktor-faktor dari (q^0) hingga
(q^{10}). Vektor tersebut kemudian dikalikan dengan K, sehingga kita
memperoleh vektor nilai-nilainya.


\>VK=K\*q^(0:10);


Tentu saja, cara yang lebih realistis untuk menghitung bunga tersebut
adalah dengan membulatkan hasil ke satuan sen terdekat setelah setiap
tahun. Mari kita tambahkan sebuah fungsi untuk melakukan hal ini.


\>function oneyear (K) := round(K\*q,2)


Mari kita bandingkan kedua hasil tersebut, yaitu dengan dan tanpa
pembulatan.


\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Sekarang, tidak ada lagi rumus sederhana untuk tahun ke-(n), sehingga
kita harus melakukan perulangan setiap tahun. Euler menyediakan banyak
cara untuk melakukan hal ini.


Cara termudah adalah menggunakan fungsi iterate, yang mengulangi suatu
fungsi sebanyak jumlah tertentu.


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Kita dapat menampilkannya dengan cara yang lebih mudah dibaca
menggunakan format kita yang memiliki jumlah angka desimal tetap.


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

Untuk mendapatkan elemen tertentu dari vektor, kita menggunakan indeks
di dalam tanda kurung siku.


\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

Menariknya, kita juga dapat menggunakan sebuah vektor indeks. Ingat
bahwa 1:3 menghasilkan vektor [1,2,3].


Mari kita bandingkan elemen terakhir dari nilai yang telah dibulatkan
dengan nilai penuh.


\>VKr[-1], VK[-1]


        6719.60 
        6719.58 

Perbedaannya sangat kecil.


\>function onepay (K) := K\*q+R


Kita tidak perlu menentukan q atau R saat mendefinisikan fungsi. Kita
hanya perlu mendefinisikan nilai-nilai tersebut ketika menjalankan
perintah. Kita memilih R=200.


\>R=200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5350.00     5710.50     6081.82     ...

Bagaimana jika kita mengambil sejumlah uang yang sama setiap tahun?


\>R=-200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Bagaimana jika kita mengambil sejumlah uang yang sama setiap tahun?


&gt;R=-200;iterate("onepay",5000,10)


eal1x11matrix


000.00 4950.00 4898.50 4845.45 ...


Kita melihat bahwa jumlah uang tersebut berkurang. Jelas, jika kita
hanya memperoleh bunga sebesar 150 pada tahun pertama, tetapi
mengambil 200, maka kita akan kehilangan uang setiap tahun.


Bagaimana kita dapat menentukan berapa lama uang tersebut akan
bertahan? Untuk hal ini, kita perlu menulis sebuah perulangan. Cara
termudah adalah melakukan iterasi dalam jumlah yang cukup banyak.


\>VKR=iterate("onepay",5000,50)


    Real 1 x 51 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Dengan menggunakan bahasa matriks, kita dapat menentukan nilai negatif
pertama dengan cara berikut.


\>min(nonzeros(VKR<0))


          48.00 

Alasannya adalah karena nonzeros(VKR&lt;0) mengembalikan sebuah vektor
indeks i, dengan kondisi VKR[i]&lt;0, sedangkan min menghitung indeks
terkecil.


Karena vektor selalu dimulai dari indeks 1, jawabannya adalah 47
tahun.


Fungsi iterate() memiliki satu kemampuan tambahan. Fungsi ini dapat
menerima kondisi akhir sebagai argumen. Kemudian, fungsi tersebut akan
mengembalikan nilai dan jumlah iterasi.


\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


         -19.83 
          47.00 

Mari kita coba menjawab pertanyaan yang lebih tidak langsung. Misalkan
kita mengetahui bahwa nilai uang menjadi 0 setelah 50 tahun. Berapakah
suku bunganya?


Pertanyaan ini hanya dapat dijawab secara numerik. Di bawah ini, kita
akan menurunkan rumus-rumus yang diperlukan. Kemudian, kita akan
melihat bahwa tidak ada rumus sederhana untuk menentukan suku bunga.
Namun, untuk saat ini, kita akan mencari solusi numerik.


Langkah pertama adalah mendefinisikan fungsi yang melakukan iterasi
sebanyak n kali. Kita menambahkan semua parameter ke dalam fungsi ini.


\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]


Proses iterasinya sama seperti sebelumnya:


Namun, sekarang kita tidak lagi menggunakan nilai global R dalam
ekspresi tersebut. Fungsi seperti iterate() memiliki kemampuan khusus
di Euler. Kita dapat meneruskan nilai variabel yang digunakan dalam
ekspresi sebagai parameter setelah tanda titik koma. Dalam kasus ini,
variabel tersebut adalah P dan R.


Selain itu, kita hanya tertarik pada nilai terakhir. Oleh karena itu,
kita mengambil elemen dengan indeks [-1].


Mari kita coba mengujinya.


\>f(5000,-200,3,47)


         -19.83 

Sekarang, kita dapat menyelesaikan permasalahan tersebut.


\>solve("f(5000,-200,x,50)",3)


           3.15 

Perintah solve menyelesaikan persamaan ekspresi=0 terhadap variabel x.
Jawabannya adalah 3.15% per tahun. Kita menggunakan nilai awal 3%
untuk algoritma tersebut. Fungsi solve() selalu membutuhkan nilai
awal.


Kita dapat menggunakan fungsi yang sama untuk menyelesaikan pertanyaan
berikut: Berapa banyak uang yang dapat kita ambil setiap tahun agar
modal awal habis setelah 20 tahun, dengan asumsi suku bunga sebesar 3%
per tahun?


\>solve("f(5000,x,3,20)",-200)


        -336.08 

Perhatikan bahwa kita tidak dapat menyelesaikan persoalan untuk jumlah
tahun, karena fungsi kita mengasumsikan bahwa n merupakan bilangan
bulat.


## Symbolic Solutions to the Interest Rate Problem

Kita dapat menggunakan bagian simbolik dari Euler untuk mempelajari
permasalahan ini. Pertama, kita mendefinisikan fungsi onepay() secara
simbolik.


\>function op(K) &= K\*q+R; $&op(K)


$$R+q\,K$$Sekarang, kita dapat melakukan iterasi terhadap fungsi tersebut.


\>$&op(op(op(op(K)))), $&expand(%)


$$q\,\left(q\,\left(q\,\left(R+q\,K\right)+R\right)+R\right)+R$$$$q^3\,R+q^2\,R+q\,R+R+q^4\,K$$Kita melihat suatu pola. Setelah (n) periode, kita memperoleh:


Rumus tersebut merupakan rumus jumlah deret geometri, yang sudah
dikenal oleh Maxima.


\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


$$\sum_{k=0}^{n-1}{q^{k}}=\frac{q^{n}-1}{q-1}$$Hal ini sedikit rumit. Jumlah tersebut dievaluasi menggunakan tanda
simpsum untuk menyederhanakannya menjadi bentuk pecahan.


Mari kita membuat sebuah fungsi untuk rumus tersebut.


\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K
 \,\left(\frac{P}{100}+1\right)^{n}$$Fungsi ini melakukan hal yang sama seperti fungsi f sebelumnya. Namun,
fungsi ini lebih efisien.


\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


         -19.82504734650985 
         -19.82504734652684 

Sekarang, kita dapat menggunakannya untuk mencari waktu n. Kapan modal
kita habis? Perkiraan awal yang kita gunakan adalah 30 tahun.


\>solve("fs(5000,-330,3,x)",30)


          20.51 

Jawaban ini menunjukkan bahwa nilainya akan menjadi negatif setelah 21
tahun.


Kita juga dapat menggunakan bagian simbolik Euler untuk menghitung
rumus pembayaran.


Misalkan kita memperoleh pinjaman sebesar K, kemudian melakukan n kali
pembayaran sebesar R (dimulai setelah tahun pertama), sehingga masih
tersisa utang sebesar Kn pada saat pembayaran terakhir. Rumus untuk
keadaan ini adalah:


\>equ &= fs(K,R,P,n)=Kn; $&equ


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K
 \,\left(\frac{P}{100}+1\right)^{n}={\it Kn}$$Biasanya, rumus ini dinyatakan menggunakan:


\>equ &= (equ with P=100\*i); $&equ


$$\frac{\left(\left(i+1\right)^{n}-1\right)\,R}{i}+\left(i+1\right)^{
 n}\,K={\it Kn}$$Kita dapat menyelesaikan persamaan tersebut secara simbolik untuk R.


\>$&solve(equ,R)


$$\left[ R=\frac{i\,{\it Kn}-i\,\left(i+1\right)^{n}\,K}{\left(i+1
 \right)^{n}-1} \right] $$Seperti yang dapat dilihat dari rumus tersebut, fungsi ini
menghasilkan kesalahan floating point untuk i=0. Meskipun demikian,
Euler tetap dapat menggambarkan grafiknya.


Tentu saja, kita memiliki limit berikut.


\>$&limit(R(5000,0,x,10),x,0)


$$\lim_{x\rightarrow 0}{R\left(5000 , 0 , x , 10\right)}$$Jelas bahwa tanpa bunga, kita harus membayar kembali pinjaman tersebut
dalam 10 kali pembayaran sebesar 500.


Persamaan tersebut juga dapat diselesaikan untuk n. Bentuknya akan
terlihat lebih sederhana jika kita menerapkan beberapa penyederhanaan.


\>fn &= solve(equ,n) | ratsimp; $&fn


$$\left[ n=\frac{\log \left(\frac{R+i\,{\it Kn}}{R+i\,K}\right)}{
 \log \left(i+1\right)} \right] $$