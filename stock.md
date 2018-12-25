Stok Modülü
===========

Alım-Satımı yapılan ticari malların takip edildiği modüldür.

#### Stok Kart Tanımları

Hareketlerini takip etmek istediğiniz ticari mallarınızın detaylı olarak tanımlandığı kısımdır. Her stoğun benzersiz (tekil) bir Stok Kodu ve Adı olabilir.

**Kodlama**

Kodlama sisteminiz belirli bir düzende artıyorsa Stok Kodu alanının yanında bulunan butonu ile son kullanılan kod değerinin bir fazlasını bulabilirsiniz.

*   Daha önceden eklenmiş herhangi bir kayıt yoksa boş gelecektir.
*   Kayıtlı son kod değerinin 00123 olduğunu varsayarak; Stok Kodu alanını boş bırakıp bu butona basarsanız yeni elde edeceğiniz kod 0012**4** olacaktır.
*   Kayıtlı son kod değerinin TM.123 olduğunu varsayarak; Stok Kodu alanına TM yazıp bu butona basarsanız yeni elde edeceğiniz kod TM.12**4** olacaktır.

**Barkodlar**

Barkodlu çalışabilmek için herhangi bir özel işlem yapmanız gerekmez. Her stok kartı biri ana olmak üzere ve pek çok barkoda sahip olabilir. Stok Adı alının altında bulunan Barkod alanını kullanarak stoğun birincil barkodunu tanımlayabilirsiniz. Bununla beraber alt kısımda bulunan Barkod tabından da, istediğiniz kadar barkodu stoğunuzla ilişkilendirebilirsiniz. Stoğunuza bağlayacağınız barkodlar tekil olmalıdır, daha önceden kullanılan bir barkod başka bir kart için kullanılamaz. Barkod tabındaki kolonların görevleri;

*   Barkod : Ürünün barkodu.
*   Ön Ek : Stok fişlerinde bu barkod kullanılarak seçilen ürünün adının önüne gelmesini istediğiniz ön ek için bu alanı kullanabilirsiniz.
*   Son Ek : Stok fişlerinde seçilen ürünün adının sonuna gelmesini istediğiniz son ek için bu alanı kullanabilirsiniz.
*   Birim No : Yine stok fişlerinde seçilen ürünün farklı bir birimden işlem görmesi için bu alanı kullanabilirsiniz.

Barkod tablosunu daha iyi anlayabilmek için örnek olarak yeni bir stok kartı tanımladığımızı varsayalım ve tanımlarken verdiğimiz değerler de:

*   Kodu : 001
*   Adı : Bisküvi
*   Barkodu : 123
*   Birim 1 : Adet
*   Birim 2 : Paket
*   Barkod tablosunda ise;
    
    *   Barkodu : 1231, Ön Ek : Çikolatalı, Birim No : 1
    *   Barkodu : 1232, Son Ek : Özel Sunum, Birim No : 2

şeklinde olsun. Bu durumda bir ürün için üç adet barkod ataması yapmış olduk. Stok fişlerinde bu ürünü farklı barkodlarından seçmek istersek tablolara yansıması şu şekilde olacaktır:

*   Barkodu : 123 girersek;
    Adı : Gofret, Birimi : Adet olur.
    
*   Barkodu : 1231 girersek;
    Adı : Çikolatalı Gofret, Birimi : Adet olur.
    
*   Barkodu : 1232 girersek;
    Adı : Gofret Özel Sunum, Birimi : Paket olur.

dikkat ederseniz her üç durumda da aynı stok işlem görmüş oldu.

#### Barkodlu arama için özel durum!

Barkod okuturken bir kerede aynı üründen birden fazla okutma yapacaksanız bunun için barkodu okutmadan önce adet**x** yazıp sonra barkodu okutursanız, stoğun miktarı otomatik olarak vermiş olduğunuz adet kadar olacaktır.

Barkodu 89614532 olan bir stoktan 7 adet giriş/çıkış yapacaksanız, barkodu okutmadan önce 7x yazıp sonra barkodu okutursanız miktar olarak 7 gelecektir. Barkod okutma alanının görünümü 7x89614532 olacaktır.

**Diğer Alanlar**

*   Pirim Oranı : Satıcılarınıza sattıkları ürünlere göre pirim vermek istiyorsanız bu alanı kullanabilirsiniz.
*   Limitler : Bir stoğun bulundurma maliyetlerini düşürmek için alım ve satım miktarlarına bu alanlar yardımı ile sınırlama getirebilrisiniz. Limitleme işleminin yapılabilmesi için Genel>Profil Tanımları::Stok tabından Limit Kontrolü değerini değiştirebilirsiniz.
    
*_Lütfen Dikkat :_*
Limit Kontrolü aktif hale getirirseniz ekstra denetimler ve veritabanı sorguları olacağı için sisteminizde biraz yavaşlama yaşarsınız!

#### Stok Fişleri

Stok Fişleri altı kısımdan oluşmaktadır.

*   Stok girişi yapmak istediğinizde Stok Giriş Fişi kısmını,
*   Stok çıkışı yapmak istediğinizde Stok Çıkış Fişi kısmını,
*   Stok çıkışının iadesini yapmak istediğinizde Stok Çıkış İade Fişi kısmını (bu fişi kullanırsanız depoya giriş işlemi yansıyacaktır),
*   Stok girişinin iadesini yapmak istediğinizde Stok Giriş İade Fişi kısmını (bu fişi kullanırsanız depodan çıkış işlemi olacaktır),
*   Stoklarınızı iki deponuz arasında transfer etmek istediğinizde Transfer Fişi kısmını,
*   Daha önceden var olan stok miktarlarını ilk kullanımda sisteme aktarmak için de Stok Açılış Fişi kısmını kullanırsınız.

*_Lütfen Dikkat :_*
Stok fişlerindeki tablolu giriş hakkında detaylı bilgi için [Stok Tabları](stock-tabs) kısmına, kaydettiğiniz stok fişlerini yazdırma hakkında detaylı bilgi için de [Belge Basımları](printing) kısmına bakabilirsiniz.

#### Fiş Kaynakları

Stok hareketlerinizi işlem türüne göre guruplamak isterseniz bu kısmı kullanabilirsiniz. Fiş Kaynakları'nın hangi tür fişlerde kullanılabileceğini belirleyerek de daha fazla kontrol sağlayabilirsiniz. Ayrıca (bu işlem kaynağını kullanan) fişlerin maliyet hesaplamalarına yansıyıp yansımayacağını da belirleyebilirsiniz (devir, konsinye, transfer ... fişleri).

#### Basit Tanımlar

*   Her işletmenin stok kartlarını tutma yönteminde bazı farklılıklar olabilir. Bu farklılıklar daha çok Ek Bilgi girişlerinde ortaya çıkar. Firmadan firmaya değişiklik gösteren bu ek bilgileri Admin>Ekstra Alanlar>Stok Alanları menüsünden ekleyip çıkarabilirsiniz. İlk kurulumda Stok kartları için Gurup, Marka, Model, Raf... gibi tanımlar hazır olarak gelir.
*   Kategori Tanımları ile stoklarınızı kategorilere ayırıp rapor ve listelerde daha fazla kontrol sağlayabilirsiniz. Stok kategorileri basamaklı olarak tanımlanabilir. Bir kategori başka bir kategorinin altında ya da üstünde olabilir.
*   En az bir depo tanımlı olmak zorundadır, stok hareketlerinin tamamı depo tanımı üzerine yapılır.

#### Birim Tanımları

Stok hareketlerini birimli yapabilmek için Birim Tanımları kısmını kullanırsınız. Her stoğun en az bir tane birimi olmak zorundadır. Bir stoğun tüm hareketleri birinci birimine göre olur yani rapor, liste ve analizler birinci birimden hesaplanır. Bu yüzden birinci birim alanına stoğun herzaman kullanılan birimini yazmanız doğru olacaktır.

*_Lütfen Dikkat :_*
6'lı soda alım-satımı yapan bir firmada hiçbir zaman 1 Adet soda satışı olmayacaksa, stok kartını tanıtırken birinci birim olarak Adet yerine Paket kullanmalıdır.

*_Stok tanımındaki Birimi Katsayıları :_*
Ürün birimleri her zaman birinci birime göre katsayı alırlar. Birinci birimi Adet olan bir ürünün Paketinde 6 Adet, Kolisinde de 5 Paket varsa, Katsayılar şu şekilde olmalıdır: Katsayı 1 = 6 (Adet), Katsayı 2 = 30 (Adet)

#### Diğer İşlemler

**Maliyet Hesaplamaları**

Stok Envanter, Kar/Zarar Raporu ve Stok Devir Fişi gibi bazı yerler maliyet hesaplamaları üzerine hareket ederler. Bu gibi yerlerde işlem yapmadan (rapor almadan) önce mutlaka bu kısımdan maliyetlendirme yapılmış olması gerekir. Beş farklı maliyetlendirme yapabilirsiniz;

*   Basit Ortalama : Satın alınan malların birim alış fiyatlarının toplanarak, toplam miktarlarına bölünmesiyle bulunur.
*   Ağırlıklı Ortalama : Satın alınan mal miktarı ile birim fiyatı çarpılarak miktarlara göre ağırlık verilir. Mal miktarları ile birim fiyatları çarpımı olan mal alış değerleri toplamının alınan toplam mal miktarına bölünmesiyle bulunur.
*   Hareketli Ortalama : Her yeni alış ve satış durumunda işletmede bulunan mal mevcutlarının ortalama birim maliyeti hesaplanır. Böylece, her yeni işlemde mevcut mal stoklarının maliyet değeri ve her satış işleminde satılan malın ortalama birim maliyeti ve toplam maliyet değeri bulunur.
*   FIFO : İlk alınan malların ilk satılacakları varsayımı üzerine, satılan malların maliyeti ilk giriş maliyetinden hesaplanarak bulunur.
*   LIFO : Son alınan malların ilk satılacakları varsayımı üzerine, satılan malların maliyeti son giriş maliyetinden hesaplanarak bulunur.

**Maliyet Faktörleri**

Stok ve Fatura girişlerinizde alınan-satılan mallar için fazladan maliyet, indirim ya da vergi (kargo, hamaliye, özel indirimler... gibi) oluşuyorsa ve bunları mallarınızın kar/zarar hesaplamalarında kullanacaksanız bu faktörleri buradan tanımlayabilirsiniz. Faktörleri tanımlarken kullanacağınız alanlar;

*   Hesaplama : Dahil veya Hariç olabilir. Dahil olması durumunda, bu faktörün toplam mal bedeli içerisinde olduğu kabul edilir. KDV dahil/hariç hesaplaması gibi işlem görür.
*   Faktör Tipi : Vergi, İndirim ve Masraf olabilir. Bunlardan sadece İndirim seçeneği maliyeti azaltır.
*   Etki Tipi : Yüzde veya Tutar olabilir. Yüzde seçilirse toplam üzerinde yine toplamın yüzdesi kadar etkisi olur. Tutar seçeneğinde ise doğrudan tutar yansıtılır.
*   Etki : Toplama etki edecek Yüzde ya da Tutardır.

**Toplu Fiyat Güncelleme**

Bu kısımda, stok kartlarınızın alış/satış fiyatlarını topluca (ya da belli kritere uyanları) arttırıp-azaltabilirsiniz. Yaptığınız işlem hatalı olursa "Yapılan son işlemi geri al!" butonu ile son fiyat güncelleme(leri)nizi geri alabilirsiniz.

*   Etki Tipi : Yüzde veya Tutar olabilir. Yüzde seçilirse fiyatlar üzerinde yine fiyatların yüzdesi kadar etkisi olur. Tutar seçeneğinde ise doğrudan tutar yansıtılır.
*   Etki : Fiyata etki edecek Yüzde ya da Tutardır.
*   Etki Yönü : Etkinin Artış-Azalış yönünü belirtir.

**Fiyat Listesi**

Cari hesaplarınızla alım-satım işlemleri yaparken stoklarınızın özel bir fiyat listesi üzerinden işlem görmesini isterseniz bu kısmı kullanabilirsiniz. Bu kısımda tanıttığınız Fiyat Listesi'ni daha sonra kullanmak istediğiniz Cari Hesapların kart tanımlarında belirtmelisiniz. Fiyat listelerindeki fiyatlar kalıcı değil, formül yapısındadır; stok kartlarınızın fiyatını değiştirdiğinizde fiyat listelerinizi de güncellemeniz gerekmez. Fiyat listelerinizi oluştururken belirlediğiniz kriterler her zaman stokların aktif fiyatları üzerdinden anlık olarak hesaplanır.

*   Fiyat : Hangi fiyatlarda dikkate alınacağı belirtilir.
*   Etki Tipi : Yüzde veya Tutar olabilir. Yüzde seçilirse fiyatlar üzerinde yine fiyatların yüzdesi kadar etkisi olur. Tutar seçeneğinde ise doğrudan tutar yansıtılır.
*   Etki : Fiyata etki edecek Yüzde ya da Tutardır.
*   Etki Yönü : Etkinin Artış-Azalış yönünü belirtir.

#### Raporlar Listeler

Rapor ve Liste formları hakkında genel bilgi edinmek için [Rapor ve Liste Formları](report-forms) kısmına bakabilirsiniz.

*   Stok Listesi : Tanımlı stokların listesini verir.
*   Fiş Listesi : Stok Fişleri listesini verir. Bu rapordaki fişler, başka modüllerden kaynaklanan işlemler de olabilir! Özet ve Detay şeklinde alınabilir.
*   Top N Raporu : En fazla ya da En az satılan-alınan-iadesi olan stokların belli sayıda gösterildiği bir analiz raporudur, bu rapora özel kriterler;
    *   İlk : Raporda toplam kaç satır stok buluncağı bu değer ile belirlenir. Top N ismindeki N harfinin karşılığıdır.
    *   Sıralama Alanı : Giriş, Çıkış ve bunların iade hareketlerinin tutarları veya miktarlarıdır.
    *   Sıralama Yönü : Azalan seçilirse En fazladan En aza doğru, Artan seçilirsede En azdan En fazlaya doğru sıralanır.
*   İcmal Raporu : Stokların belirli tarihler arasındaki giriş, çıkış ve bunların iadelerinin tutar ve miktar toplamlarını verir. Rapor Tipi filtresini kullanarak raporlarınızı;
    *   Stok
    *   Yıl
    *   Yıl/Ay
    *   İşlem Kaynağı
    *   Cari
    *   Satıcı
    *   Depo
    *   Gurupbazında guruplayarak alabilirsiniz.
*   Hareket Raporu : Stokların belirli tarihler arasındaki hareketlerini verir. Rapor Tipi filtresini kullanarak raporlarınızı;
    
    *   Stok
    *   Cari
    *   Satıcı
    *   Yıl
    *   Yıl/Ay
    *   Gün
    *   Teslim Tarihi
    *   Özel Kod
    *   İşlem Noktası
    *   Fiş Tipi
    *   İşlem Kaynağı
    *   Kategori
    *   Depo
    *   Gurup
bazında guruplayarak alabilirsiniz. Ayrıca döküm şekli olarak Detay ve Özet seçeneklerini de kullanabilirsiniz.
*   Durum Raporu : Stokların belirli tarihler arasındaki giriş, çıkış ve kalan miktarı ile seçilen fiyata göre ederlerini gösteren rapordur.
*   Envanter Raporu : Durum Raporu gibi çalışır, farklı olarak stok ederlerini maliyetlendirme üzerinden yapar.
*   Kar/Zarar Raporu : Satılan malların maliyetlendirme seçeneğine göre kar/zarar durumlarını gösteren rapordur.
    *   Stok
    *   Yıl
    *   Yıl/Aybazında guruplayarak alabilirsiniz.
*   Son İşlem Raporu : Belirli tarihler arasında, stoklarla yapılan en son işlemleri listeler.
*   Bekleyen Stoklar Raporu : Belirli tarihler arasında, (seçilen maliyetlendirme seçeneğine göre) satışı olmayan stokları listeler.
*   Hareketsiz Stoklar Raporu : Bu rapor da belirli tarihler arasında, hiç işlem görmeyen stokları listeler.

#### İnceleme Formu

Bir stoğa ait pek çok bilgiyi özet olarak gösteren formdur. Bu forma Stok giriş tablolaları kısmından, üzerinde simgesi olan butonu klikleyerek erişebilirsiniz. Üç kısımdan oluşur;

*   İşlemler : Stoğun tüm hareketleri özet olarak yer alır.
*   Bilgi : Stok kartındaki detaylar yer alır.
*   Toplamlar : İşlemler kısmındaki hareketlerin, para birimi ve aylara göre toplam giriş ve çıkışları ile bunlara ait iade tutar ve miktarların depo bazında dağılımlarını gösteren tablo yer alır.
