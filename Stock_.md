# Stock Module

You can define your stock cards and also track your goods' transactions with the help of this module.

## Stock Cards
In this section, You can define your goods and services in detail. Each stock card must have a unique name and code.

### Coding Standards
If you have a specifically increasing coding pattern, you can find the next possible code value by clicking the button next to `Stock Code` input. When you click the button, the code value;<br/>
* will be empty, if this is your first stock definition
* will be `00124`, with the assumption of that the last recorded stock has a code like `00123`
* will be `TM.123` even if you type only two characters `TM`, with the assumption of that the last recorded stock has a code like `TM.123`

### Barcodes
You do not need to do anything special to work with barcodes. Each stock card can have multiple barcodes, and one of those barcodes will be considered as the primary barcode. You can specify it by entering the value in to Barcode field which is located under Stock Name field. In addition, you can link as many as barcodes you want to the stock card by clicking Barcode tab which is located in bottom. <br/>
Barcode values you will define must be unique, a barcode which is used for another stock card cannot be associated with any stock. The meanings of the columns in Barcode tab;
* _Barcode_ : Barcode value.
* _Prefix_ : This filed is used for adding given characters just beginning of the product's name when this barcode is read in Stock receipts.
* _Postfix_ : This filed is used for adding given characters just ending of the product's name when this barcode is read in Stock receipts.
* _Unit No_ : You can use this when you need to use a different unit value when this barcode is read in Stock receipts.

In order to understand better the Barcode table, let's assume that we define a new stock card and the followings are the values we input:
    Code : 001
    Name : Biscuit
    Barcode : 123
    Unit 1 : Package
    Unit 2 : Box
    In the Barcode table;
        Barcode : 1231, Prefix  : Strawberry, Unit : 1
        Barcode : 1232, Postfix : Special offer, Unit : 2

In this way, we have assigned three barcodes for a stock. If we would like to search this stock in stock receipts or invoices by using these three barcodes, tablolara the result would be like that

    if barcode is 123;
    Name : Biscuit, Unit : Package

    if barcode is 1231;
    Name : Strawberry Biscuit, Unit : Package

    if barcode is 1232;
    Name : Special offer Biscuit, Unit : Box

please notice that in every case we selected the same stock but different unit and names.

### A special case for searching with barcode
If you would like to enter the same barcode more than one, you can do this once by typing `number x` just before you read barcode. With this way, you can read a barcode only once instead of many. The number of the stock will automaticly be reduced or increased by the `number` you typed.

Let's say you want to input/output 7 piece of a stock with the barcode 89614532. The input/output number will be 7 if you type `7x` just before read the barcode. And the barcode field will look like `7x89614532`.

### Other fields

    Pirim Oranı : Satıcılarınıza sattıkları ürünlere göre pirim vermek istiyorsanız bu alanı kullanabilirsiniz.
    Limitler : Bir stoğun bulundurma maliyetlerini düşürmek için alım ve satım miktarlarına bu alanlar yardımı ile sınırlama getirebilrisiniz. Limitleme işleminin yapılabilmesi için Genel>Profil Tanımları::Stok tabından Limit Kontrolü değerini değiştirebilirsiniz.
    Limit Kontrolü aktif hale getirirseniz ekstra denetimler ve veritabanı sorguları olacağı için sisteminizde biraz yavaşlama yaşarsınız!

Stok Fişleri

Stok Fişleri altı kısımdan oluşmaktadır.

    Stok girişi yapmak istediğinizde Stok Giriş Fişi kısmını,
    Stok çıkışı yapmak istediğinizde Stok Çıkış Fişi kısmını,
    Stok çıkışının iadesini yapmak istediğinizde Stok Çıkış İade Fişi kısmını (bu fişi kullanırsanız depoya giriş işlemi yansıyacaktır),
    Stok girişinin iadesini yapmak istediğinizde Stok Giriş İade Fişi kısmını (bu fişi kullanırsanız depodan çıkış işlemi olacaktır),
    Stoklarınızı iki deponuz arasında transfer etmek istediğinizde Transfer Fişi kısmını,
    Daha önceden var olan stok miktarlarını ilk kullanımda sisteme aktarmak için de Stok Açılış Fişi kısmını kullanırsınız.

Stok fişlerindeki tablolu giriş hakkında detaylı bilgi için
kısmına, kaydettiğiniz stok fişlerini yazdırma hakkında detaylı bilgi için de

kısmına bakabilirsiniz.

Fiş Kaynakları

Stok hareketlerinizi işlem türüne göre guruplamak isterseniz bu kısmı kullanabilirsiniz. Fiş Kaynakları'nın hangi tür fişlerde kullanılabileceğini belirleyerek de daha fazla kontrol sağlayabilirsiniz. Ayrıca (bu işlem kaynağını kullanan) fişlerin maliyet hesaplamalarına yansıyıp yansımayacağını da belirleyebilirsiniz (devir, konsinye, transfer ... fişleri).
Basit Tanımlar

    Her işletmenin stok kartlarını tutma yönteminde bazı farklılıklar olabilir. Bu farklılıklar daha çok Ek Bilgi girişlerinde ortaya çıkar. Firmadan firmaya değişiklik gösteren bu ek bilgileri Admin>Ekstra Alanlar>Stok Alanları menüsünden ekleyip çıkarabilirsiniz. İlk kurulumda Stok kartları için Gurup, Marka, Model, Raf... gibi tanımlar hazır olarak gelir.
    Kategori Tanımları ile stoklarınızı kategorilere ayırıp rapor ve listelerde daha fazla kontrol sağlayabilirsiniz. Stok kategorileri basamaklı olarak tanımlanabilir. Bir kategori başka bir kategorinin altında ya da üstünde olabilir.
    En az bir depo tanımlı olmak zorundadır, stok hareketlerinin tamamı depo tanımı üzerine yapılır.
    Birim Tanımları

    Stok hareketlerini birimli yapabilmek için Birim Tanımları kısmını kullanırsınız. Her stoğun en az bir tane birimi olmak zorundadır. Bir stoğun tüm hareketleri birinci birimine göre olur yani rapor, liste ve analizler birinci birimden hesaplanır. Bu yüzden birinci birim alanına stoğun herzaman kullanılan birimini yazmanız doğru olacaktır.

    Dikkat; 6'lı soda alım-satımı yapan bir firmada hiçbir zaman 1 Adet soda satışı olmayacaksa, stok kartını tanıtırken birinci birim olarak Adet yerine Paket kullanmalıdır.

    Stok tanımındaki Birimi Katsayıları : Ürün birimleri her zaman birinci birime göre katsayı alırlar. Birinci birimi Adet olan bir ürünün Paketinde 6 Adet, Kolisinde de 5 Paket varsa, Katsayılar şu şekilde olmalıdır: Katsayı 1 = 6 (Adet), Katsayı 2 = 30 (Adet)

Diğer İşlemler

Maliyet Hesaplamaları
Stok Envanter, Kar/Zarar Raporu ve Stok Devir Fişi gibi bazı yerler maliyet hesaplamaları üzerine hareket ederler. Bu gibi yerlerde işlem yapmadan (rapor almadan) önce mutlaka bu kısımdan maliyetlendirme yapılmış olması gerekir. Beş farklı maliyetlendirme yapabilirsiniz;

    Basit Ortalama : Satın alınan malların birim alış fiyatlarının toplanarak, toplam miktarlarına bölünmesiyle bulunur.
    Ağırlıklı Ortalama : Satın alınan mal miktarı ile birim fiyatı çarpılarak miktarlara göre ağırlık verilir. Mal miktarları ile birim fiyatları çarpımı olan mal alış değerleri toplamının alınan toplam mal miktarına bölünmesiyle bulunur.
    Hareketli Ortalama : Her yeni alış ve satış durumunda işletmede bulunan mal mevcutlarının ortalama birim maliyeti hesaplanır. Böylece, her yeni işlemde mevcut mal stoklarının maliyet değeri ve her satış işleminde satılan malın ortalama birim maliyeti ve toplam maliyet değeri bulunur.
    FIFO : İlk alınan malların ilk satılacakları varsayımı üzerine, satılan malların maliyeti ilk giriş maliyetinden hesaplanarak bulunur.
    LIFO : Son alınan malların ilk satılacakları varsayımı üzerine, satılan malların maliyeti son giriş maliyetinden hesaplanarak bulunur.

Maliyet Faktörleri
Stok ve Fatura girişlerinizde alınan-satılan mallar için fazladan maliyet, indirim ya da vergi (kargo, hamaliye, özel indirimler... gibi) oluşuyorsa ve bunları mallarınızın kar/zarar hesaplamalarında kullanacaksanız bu faktörleri buradan tanımlayabilirsiniz. Faktörleri tanımlarken kullanacağınız alanlar;

    Hesaplama : Dahil veya Hariç olabilir. Dahil olması durumunda, bu faktörün toplam mal bedeli içerisinde olduğu kabul edilir. KDV dahil/hariç hesaplaması gibi işlem görür.
    Faktör Tipi : Vergi, İndirim ve Masraf olabilir. Bunlardan sadece İndirim seçeneği maliyeti azaltır.
    Etki Tipi : Yüzde veya Tutar olabilir. Yüzde seçilirse toplam üzerinde yine toplamın yüzdesi kadar etkisi olur. Tutar seçeneğinde ise doğrudan tutar yansıtılır.
    Etki : Toplama etki edecek Yüzde ya da Tutardır.

Toplu Fiyat Güncelleme
Bu kısımda, stok kartlarınızın alış/satış fiyatlarını topluca (ya da belli kritere uyanları) arttırıp-azaltabilirsiniz. Yaptığınız işlem hatalı olursa "Yapılan son işlemi geri al!" butonu ile son fiyat güncelleme(leri)nizi geri alabilirsiniz.

    Etki Tipi : Yüzde veya Tutar olabilir. Yüzde seçilirse fiyatlar üzerinde yine fiyatların yüzdesi kadar etkisi olur. Tutar seçeneğinde ise doğrudan tutar yansıtılır.
    Etki : Fiyata etki edecek Yüzde ya da Tutardır.
    Etki Yönü : Etkinin Artış-Azalış yönünü belirtir.

Fiyat Listesi
Cari hesaplarınızla alım-satım işlemleri yaparken stoklarınızın özel bir fiyat listesi üzerinden işlem görmesini isterseniz bu kısmı kullanabilirsiniz. Bu kısımda tanıttığınız Fiyat Listesi'ni daha sonra kullanmak istediğiniz Cari Hesapların kart tanımlarında belirtmelisiniz. Fiyat listelerindeki fiyatlar kalıcı değil, formül yapısındadır; stok kartlarınızın fiyatını değiştirdiğinizde fiyat listelerinizi de güncellemeniz gerekmez. Fiyat listelerinizi oluştururken belirlediğiniz kriterler her zaman stokların aktif fiyatları üzerdinden anlık olarak hesaplanır.

    Fiyat : Hangi fiyatlarda dikkate alınacağı belirtilir.
    Etki Tipi : Yüzde veya Tutar olabilir. Yüzde seçilirse fiyatlar üzerinde yine fiyatların yüzdesi kadar etkisi olur. Tutar seçeneğinde ise doğrudan tutar yansıtılır.
    Etki : Fiyata etki edecek Yüzde ya da Tutardır.
    Etki Yönü : Etkinin Artış-Azalış yönünü belirtir.

Raporlar Listeler

Rapor ve Liste formları hakkında genel bilgi edinmek için

kısmına bakabilirsiniz.

    Stok Listesi : Tanımlı stokların listesini verir.
    Fiş Listesi : Stok Fişleri listesini verir. Bu rapordaki fişler, başka modüllerden kaynaklanan işlemler de olabilir! Özet ve Detay şeklinde alınabilir.
    Top N Raporu : En fazla ya da En az satılan-alınan-iadesi olan stokların belli sayıda gösterildiği bir analiz raporudur, bu rapora özel kriterler;
        İlk : Raporda toplam kaç satır stok buluncağı bu değer ile belirlenir. Top N ismindeki N harfinin karşılığıdır.
        Sıralama Alanı : Giriş, Çıkış ve bunların iade hareketlerinin tutarları veya miktarlarıdır.
        Sıralama Yönü : Azalan seçilirse En fazladan En aza doğru, Artan seçilirsede En azdan En fazlaya doğru sıralanır.
    İcmal Raporu : Stokların belirli tarihler arasındaki giriş, çıkış ve bunların iadelerinin tutar ve miktar toplamlarını verir. Rapor Tipi filtresini kullanarak raporlarınızı;
        Stok
        Yıl
        Yıl/Ay
        İşlem Kaynağı
        Cari
        Satıcı
        Depo
        Gurup
    bazında guruplayarak alabilirsiniz.
    Hareket Raporu : Stokların belirli tarihler arasındaki hareketlerini verir. Rapor Tipi filtresini kullanarak raporlarınızı;
        Stok
        Cari
        Satıcı
        Yıl
        Yıl/Ay
        Gün
        Teslim Tarihi
        Özel Kod
        İşlem Noktası
        Fiş Tipi
        İşlem Kaynağı
        Kategori
        Depo
        Gurup
    bazında guruplayarak alabilirsiniz. Ayrıca döküm şekli olarak Detay ve Özet seçeneklerini de kullanabilirsiniz.
    Durum Raporu : Stokların belirli tarihler arasındaki giriş, çıkış ve kalan miktarı ile seçilen fiyata göre ederlerini gösteren rapordur.
    Envanter Raporu : Durum Raporu gibi çalışır, farklı olarak stok ederlerini maliyetlendirme üzerinden yapar.
    Kar/Zarar Raporu : Satılan malların maliyetlendirme seçeneğine göre kar/zarar durumlarını gösteren rapordur.
        Stok
        Yıl
        Yıl/Ay
    bazında guruplayarak alabilirsiniz.
    Son İşlem Raporu : Belirli tarihler arasında, stoklarla yapılan en son işlemleri listeler.
    Bekleyen Stoklar Raporu : Belirli tarihler arasında, (seçilen maliyetlendirme seçeneğine göre) satışı olmayan stokları listeler.
    Hareketsiz Stoklar Raporu : Bu rapor da belirli tarihler arasında, hiç işlem görmeyen stokları listeler.

İnceleme Formu

Bir stoğa ait pek çok bilgiyi özet olarak gösteren formdur. Bu forma Stok giriş tablolaları kısmından, üzerinde simgesi olan butonu klikleyerek erişebilirsiniz. Üç kısımdan oluşur;

    İşlemler : Stoğun tüm hareketleri özet olarak yer alır.
    Bilgi : Stok kartındaki detaylar yer alır.
    Toplamlar : İşlemler kısmındaki hareketlerin, para birimi ve aylara göre toplam giriş ve çıkışları ile bunlara ait iade tutar ve miktarların depo bazında dağılımlarını gösteren tablo yer alır.
