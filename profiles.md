Profiller
=========

Program parametrelerin tanımlandığı bölümdür. Bu bölümdeki parametreler yardımı ile programın kısmi olarak firmanıza özel davranmasını sağlayabilirsiniz.

### Ön Bilgilendirme

Profil tanımını wi-fi tanımı gibi düşünebilirsiniz; farklı ortamlarda daha önceden kaydoluğunuz kablosuz ağlara bağlanıp kullanırsınız. Başka bir değişle; parametre tanımlarınızı bir kere yapmak yerine sayısız kere tanımlayıp, duruma göre geçiş yapabilirsiniz. Anlık olarak Profiller arası geçişi ana formun sağ üst köşesinde bulunan ve simgesi olan Settings panelinden yapabilirsiniz. İlk kurulumla beraber ön tanımlı olarak default profili gelir. Burdaki ayarları değiştirip kullanabilirsiniz.

Tüm modüllerin parametreleri arasında bulunan `Arama Paneli` alanı hakkında ortak tanımlama; fiş ve tanım ekranlarında ilk etapta gelen arama ve listeleme formları için Detaylı Arama Paneli' nin olup olmayacağı bu değer ile belirlenir.

### Stok modülü

*   `Depo` Stok giriş tablolarında depo alanı için ön tanımlı olarak bu değer kullanılır.
*   `Birim` Stok kartlarını tanımlarken, birinci birim bilgisi için ön tanımlı olarak bu değer kullanılır.
*   `KDV%` Stok kartlarını tanımlarken, kdv alanı için ön tanımlı olarak bu değer kullanılır.
*   `Yuvarlama` Stok fişlerinde kullanılır. Bir değer seçilmezse yuvarlama yapılmaz. 0 seçilirse sadece kuruşlar yuvarlanır. 1 seçilirse ilk haneye kadar yuvarlanır.
*   `KDV Durumu` Stok giriş tablolarındaki KDV durumunu belirlemek için ön tanımlı olarak bu değer kullanılır.
*   `Satır Birleşimi` Stok girişi yapılan fişlerde aynı koda ve fiyata sahip stokların tek satır halinde kaydedilmesini belirlemek için ön tanımlı olarak bu değer kullanılır.
*   `Arama Paneli` Stok fiş ve tanım ekranlarında ilk etapta gelen arama ve listeleme formları için Detaylı Arama Paneli' nin olup olmayacağı bu değer ile belirlenir.
*   `Alanların Görünürlüğü` Ftok fişlerinde ekstra olarak üç alan daha kullanabilirsiniz; Seri No, ÖTV ve ÖİV. Bu kısımdan bu alanların görünürlüğünü belirleyebilirsiniz.
*   `Limit Kontrolü?` Stok giriş-çıkış işlemleri esnasında depo miktarlarının kart tanıtımındaki minimum ve maksimum değerler dışında olmasını engellemek için bu değer kullanılır. Limit kontrolleri ekstra veritabanı sorguları yapacağı için yavaşlamalar yaşanabilir.

### Sipariş modülü

*   `Fiyatlı Çalışma?` Sipariş fişlerinde fiyat alanlarının çıkıp-çıkmayacağı bu değere göre belirlenir.
*   `Oluşum Tipi` Sipariş onaylama formunda fişlerin nasıl oluşacağı burdan belirlenir.
    *   Her bir Fiş olduğu gibi onaylansın seçilmişse, onaylama işlemi sonucunda seçilen sipariş fişleri için birer adet irsaliye/fatura oluşturulur.
    *   Fişler Cari Hesap bazında guruplansın seçilmişse, onaylama işlemi sonucunda seçilen sipariş fişleri cariler bazında tek bir irsaliye/fatura şeklinde guruplanarak onaylanır.

### İrsaliye modülü

*   `Fiyatlı Çalışma?` İrsaliye fişlerinde fiyat alanlarının çıkıp-çıkmayacağı bu değere göre belirlenir.
*   `Oluşum Tipi` İrsaliye onaylama formunda irsaliyelerin nasıl oluşacağı burdan belirlenir.
    *   Her bir Fiş olduğu gibi onaylansın seçilmişse, onaylama işlemi sonucunda seçilen irsaliyeler için birer adet fatura oluşturulur.
    *   Fişler Cari Hesap bazında guruplansın seçilmişse, onaylama işlemi sonucunda seçilen irsaliyeler cariler bazında tek bir fatura şeklinde guruplanarak onaylanır.

### Fatura modülü

*   `Peşin?` Faturaların peşin olup-olmayacağı bu değere göre belirlenir.
*   `Tevkifat Oranı` Faturalarda tevkifat olup-olmayacağı, olacaksa da oranı bu değere göre belirlenir.
*   `Alanların Görünürlüğü` Faturalarda ekstra olarak üç alan daha kullanabilirsiniz; Seri No, ÖTV ve ÖİV. Bu kısımdan bu alanların görünürlüğünü belirleyebilirsiniz.

### Cari modülü

*   `Kategori Denetimi?` Cari hesapları etkileyen borç-alacak işlemleri esnasında bakiye miktarlarının kategori tanıtımındaki borç-alacak limitleri dışında olmasını engellemek için bu değer kullanılır. Kategori denetimleri ekstra veritabanı sorguları yapacağı için yavaşlamalar yaşanabilir.

### Çek/Senet modülü

*   `Kefil Bilgileri?` Senet giriş kısmında kefil bilgilerinin de olup-olmayacağı bu değere göre belirlenir.

### Kasa modülü

*   `Kasa` Para giriş-çıkışlarında kasa alanı için ön tanımlı olarak bu değer kullanılır.

### Genel

*   `Fiş No Yenileme` Fiş girişlerinde bulunan Fiş No alanın arttırım şekli bu alan ile belirlenir.
    *   Serbest Herhangi bir yenileme olmadan sürekli artan
    *   Günlük Günlük olarak yeniden başlayan
    *   Aylık Aylık olarak yeniden başlayan
*   `Belge No Artışı` Hareket işlemlerinde bulunan Belge No alanın arttırım şekli bu alan ile belirlenir.
    *   Manuel Herhangi bir artış olmaz, manuel olarak istediğiniz değeri kullanabilirsiniz.
    *   Yarı Otomatik Belge No alanının yanına son belge numarasını bulup arttırabilmeniz için simgesi olan bir buton çıkar.
    *   Tam Otomatik Her yeni bir işlem formu açıldığında bu alana son belge numarası bir arttırılarak getirilir.
*   `Liste Satır Sayısı` Fiş ve tanım ekranlarında ilk etapta gelen arama ve listeleme formlarının listeleyeceği maksimum satır sayısı bu değer ile belirlenir.
*   `Sürekli Kayıt` Ekleme işleminde her kayıt işleminden sonra formun yeni bir ekleme durumuna gelip-gelmeyeceği bu değer ile belirlenir.
*   `Kuruş Sayısı` Parasal alanlarda bulunacak kuruş hane sayısı bu değer ile belirlenir.
*   `Dövizli Çalışma?` Farklı para birimleri ile çalışılıp-çalışılmayacağı bu değer ile belirlenir.
*   `Para Birimi` Sistemin tamamında birincil para birimi bu değer ile belirlenir. Burda belirlenen para biriminin karşılığı her zaman 1 kabul edilir.
*   `Belge Yazdırma` Hareket formlarınıza ait belgelerin basım davranışı bu değer ile belirlenir.
    *   Yok Belge basımı yapılmayacak
    *   Manuel Belge basımını el ile tetikleyeceksiniz
    *   Otomatik Her kayıt işleminden sonra belge basım formu otomatik açılacak
*   `Çıkış Birimi` Rapor formlarında bulunan çıkış birimi için bu değer kullanılır.
    *   Html Web sayfası formatında basım yapar
    *   Pdf Taşınabilir döküman formatında basım yapar
    *   Excel MS Excel formatında basım yapar
    *   Csv Virgül ayrımlı veri dosyası formatında basım yapar
    *   Text Düz metin dosyası formatında basım yapar
    *   DotMatrix Metin tabanlı yazıcıya basım yapar