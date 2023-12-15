
# Değişken
Bir yazılımda kullanılan verilerin; işlenebilmesi için RAM’de yani geçici hafızada tutulmalıdır. Bu işlem için de programlama da değişkenler kullanılır. 




# Değişken Tanımlama Örneği
 Metinsel Değişken Tanımlama  Örneği 

```
string AdSoyad = "Eren Döre"; 
```

Karaktersel Değişken Tanımlama Örneği
```
char başharf = 'g';  
```

Mantıksal Değişken Tanımlama Örneği
```
bool medenihal = false;
```

Sayısal Değişken Tanımlama Örneği 
```
int x = 3;
```
* int tam sayı değişkenleri tanımlarken kullanılır.<br>
* double , decimal float bunlar ondalıklı sayıları tanımlamak için kullanılır.
* double değişken tanımlarken sonuna harf eklememiz gerekmiyor ekleyeceksek de d veya D ekleriz.
* float değişken tanımlarken sonuna f veya F ekleriz.
* decimal değişken tanımlarken ise m veya M eklememiz gerekiyor.
* Ondalıklı değişken tanımlarken _ kullanırsak sayının okunabilirliğini arttırmış oluruz.
```

int sayı = 1_000_000; 
```
* Değişken nedir hakkında daha fazla kod örneği görmek için [DegiskenTanimlamaOrnegi](https://github.com//ErenDore38k//My-CSharp-Studies//blob//master//DegiskenTanimlama//DegiskenTanimlamaOrnegi//Program.cs) den bakabilirsiniz.



# Scope Kullanımı
* {} Alt Gr 7 İle açar Alt Gr 0 ile kapatırız ve bu 2 süslü parantezin birleşimine Scope deriz.
* Scope içerisindekideğişkenin nerede tanımlandığı önemlidir ona göre çağırabiliriz. 
* Herhangi bir koda yani if , while gibi konuların dışında kendimiz hiçbir kod yokken scope açıp kapatırsak örn {}
buna Custom Scope denir. İstediğimiz kadar Custom scope oluşturabiliriz herhangi bir şart yok.

# Const kullanımı
* Bir değişkeni  tanımlarken başına const koyarsak o değişkenin değerinin değişilmeyeceğini yani sabit olduğunu belirtmiş 
oluruz.
* const değişkenler tanımlama aşamasında kendilerine değer 
verilmelerini isterler.
```
const int a = 38;
```
* Yukarıdaki örnekte int a değişkenine verilen 38 değeri sabittir değiştirilemez.



# Derin Kopyalama (Copy) 

```
int p = 5;
int h = p;
p = p * 5;
Console.WriteLine(p);
Console.WriteLine(h);
```
* Yukarıda ki kod bloğunda  yapmış olduğum deep Copy yani derin kopyalama yöntemi olmuş oluyor.

# Boxing

```
int yas = 28;
```
* Yukarıdaki  kod satırı, "yaş" adlı bir tamsayı değişkeni oluşturur ve ona 28 değerini atar.


# Cast Operatörü 
* Boxing edilmiş bir veriyi kendi türünde elde etmemizi sağlayan bir operatördür.
* () Cast öperatörünün şekilsel hali. 



# var Keywordü
```
int yaş = 42; 
object boxedYaş = yaş;
Console.WriteLine(yaş * 5);
```
* var bir keyworddür.
* Türünü bilmediğimiz değişkenlerde kullanım yapabiliriz.
* var y = 38; Bu örnekte var int türüne büründü adeta bükalemün mantığı.
* Türünü bildiğmiz değişkenlerde kullanım yaparsak bu bize azda olsa maliyet açısından zarar verir maliyeti arttırır. 












