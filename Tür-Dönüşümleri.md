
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
string no = " 125";
int no1 = int.Parse(no);
Console.WriteLine(no1 * 6);
```












