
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













