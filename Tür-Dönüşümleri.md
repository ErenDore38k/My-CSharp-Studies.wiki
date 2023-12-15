
# Tür Dönüşümü Nedir Nasıl Kullanılır
```
string x = " 123";
```
* Console.WriteLine(Sayı1*5 ); denersek hata verir çünkü string bir ifadeyle aritmetik bir işlem yapamayız. 
* Çünkü tür dönüşümü yapmak gerek. 

```
int x2 = int.Parse(x);
Console.WriteLine(x2 * 5);
```
* Yukarıdaki kod bloğunda olduğu gibi parse metodunu kullanabiliriz. 
* Console.WriteLine(int. parse(x) *5 ); Şeklinde de kullanım yapabiliriz.
* Yukarıda yapmış olduğum örnek parse metoduna göre yapılmıştır.

* Tür dönüşümü hakkında daha fazla örnek görmek için [TürDönüsümleri](https://github.com//ErenDore38k//My-CSharp-Studies//blob//master//TurDonusumleri//TürDönüsümleri//Program.cs) den bakabilirsiniz.


# Tür Dönüşümü Örnek 
```
string basharf = "e";
char harf = Convert.ToChar(basharf);
Console.WriteLine(harf);
```




# Tür Dönüşümü Örnek2
```
string number = " 1905";
int number1 = int.Parse(number);
Console.WriteLine((number1 * 2));
```
* Yukarıda yapmış olduğum örnek metinsel bir sayının int türüne çevrişip üzerinde aritmetik işlem yapmamı sağlamıştır.


# Convert Fonksiyon Örneği
```
string tt = " 155";
int tt1 = Convert.ToInt32(tt);
Convert.ToInt32(tt1 + 36 - 25 - 35);
Console.WriteLine(tt1);
```



# Bilinçsiz Tür Dönüşümü
* Bir sayısal türün kendisinden daha geniş (büyük) aralıktaki bir başka sayısal türe atanması bilinçsiz tür dönüşümüdür.
```
int aa = 300;
float f = aa;
```
* Yukarıda yapmış olduğum örnek bilinçsiz tür dönüşümüne örnektir. Çünkü Float'ın değer aralığı int dan daha geniştir.
* Burada developer ın iradesi söz konusu değildir bizim sorumluluk alanımıza girmiyor.
* Çünkü burada float int dan gelen değeri her türlü karşılama yapabilir yani burada %100 oran/güvence var ve hiç veri kaybı riski yok bu sebepten ötürü
bilinçsiz tür dönüşümü deriz.

* Bilinçsiz tür dönüşümü hakkında daha fazla örnek görmek için [TürDönüsümleri5](https://github.com//ErenDore38k//My-CSharp-Studies//blob//master//TurDonusumleri//TürDönüsümleri5//Program.cs) den bakabilirsiniz.


# Bilinçli Tür Dönüşümü
```
int xx = 3000;
short yy = (short)xx;
```
* Yukarıda yapmış olduğum örnek bilinçli tür dönüşümüne örnek verme amacıyla yapılmıştır.
* Bilinçli türdeki mantık bilinçsizdekine göre tam tersidir bilinçli de değer aralığı daha küçük/az olana yolluyoruz.
* Ama burda sorumluluk bize ait çünkü bu dönüşümü yaparken veri kaybı yaşama ihtimalimiz var bu yüzden mesuliyet bize yani developer'a ait.
* Herhangi bir veri kaybı olması sorumluluğunu göz önüne alarak yaptığımızdan dolayı bilinçli diyorız. 

* Bilinçli tür dönüşümüne dair daha fazla örnek için [TürDönüsümleri6](https://github.com//ErenDore38k//My-CSharp-Studies//blob//master//TurDonusumleri//TürDönüsümleri6//Program.cs) den bakabilirsiniz.



# checked 
```
﻿checked
{
 int ar = 1200;
 byte br = (byte)ar;
 Console.WriteLine(br);
}
```
* Checked bloğu bilinçli tür dönüşümü esnasında bir veri kaybı söz konusu olursa eğer runtime de bizleri uyaracak olan bir kontrol mekanizmasıdır.
* Yani bir veri kaybı olursa bizi bilgilendirecek uyaracak. 
* Bir nevi hata yapma aşamasında isek bizi yanlış yoldan alır da diyebiliriz.





# unchecked
```
﻿
unchecked
{
    int ar = 1200;
    byte br = (byte)ar;
    Console.WriteLine(br);
}
```
* Unchecked ile veri kaybını göz arde ederek çalışmaya devam eder yani veri kaybı olması çalışma durumunu etkilemez.
* Normal bir kod bloğu default(varsayılan) olarak unchecked dir.
* Bilinçsiz tür dönüşümündeki mantık bir sayısal değerin kendisinden daha geniş bir aralığa dönüştürmektedir ve burada bizim herhangi bir sorumluluğumuz
olmayacağı için bilinçsiz tür dönüşümü olmuş olacaktır. 
* Bilinçsiz tür dönüşümünde herhangi bir veri kaybı yaşanmaz. 
* Bilinçi tür dönüşümünde ise sayısal değer kendisinden daha küçük daha dar bir aralığa sığdırılmaya dönüştürülmeye çalışılmaktadır.
* Bilinçli tür dönüşümünde sorumluluk bizdedir kendi irademizle yaparız. Veri kaybı yaşama ihtimalimiz vardır ama illaki yaşayacağız diye bir kural da 
yoktur.

# Bool Türünün Sayısal Türe Dönüştürülmesi
```
bool b = true;
int i = Convert.ToInt32(b);
Console.WriteLine(i);
```
* Elimizdeki mantıksal bir değeri herhangi bir sayısal değere convert ederek ilgili değerin mantıksal karşılığını elde edebiliriz. 
* Bool da bir değerin doğru(True) olduğunu göstermek adına True = 1 kullanırız.
* Yanlış olduğunu göstermek ifade etmek adına da false = 0 kullanırız.


# Tür Dönüşümlerinde İstisna

```

int t = 1;
bool c = convert.toboolean(t);
Console.WriteLine(c);
```
* Tür dönüşümlerinde dönüştürülecek türün hedef türe uygun olması gerekiyordu.
* Bir istisna var normalde 1 -> true  0 -> false eşit olması ve geri kalanın mümkün olmaması gerekmekteydi burada 0'ın dışındaki tümm değerler true olarak kabul edilmesi bir istisnadır.



# char Türünün Sayısal Türe Dönüştürülmesi | ASCII
```
char a = 'a';
int _a = (int)a;
Console.WriteLine(_a);
```


# Sayısal Türlerin char Türüne Dönüştürülmesi
```

int num = 111;
Console.WriteLine((char)num);
```
















