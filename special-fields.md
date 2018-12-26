Özel alanlar
============

Tüm tanıtım, işlem ve rapor formlarında bulunan özel alanlar ile ilgili ekstra bilgiler sayfasıdır.

### Cari ve Stok seçim alanları

*   Cari seçim alanı : ![](http://seyhanproject.com/docs/img/contact-selector.png)
    
    Cari Adı alanını kullanarak işlem yapmak istediğiniz hesabı adından / kodundan bulabilirsiniz. Ayrıca, Cari Adı etiketi, aramalarınızı **Cari Adından** yapacağınız anlamına gelir. Eğer aramanızı değiştirip Cari Kodundan yapacaksanız Cari Adı etiketi üzerine bir kez kliklemeniz yeterli olacaktır. Bulmak istediğiniz cari için input alanına birşeyler yazın. Aşağıya doğru açılacak listede yazdığınız bilgiye uygun carilerin bir kısmı gelecektir. Bu listeden aradığınız cariyi mouse ile seçebilir ya da üzerine gelip enter tuşuna basabilirsiniz. Bir cari hesabı seçtikten sonra input alanına çift kliklerseniz seçilmiş cari hesabın tanıtım formu yeni bir tab olarak açılacaktır. Cari seçmeden çift klik yaparsanız yeni bir cari tanıtımı yapabilirsiniz. En sağdaki inceleme butonunu klikleyerek de hesabın tüm detaylarını görebilirsiniz.
    
*   Stok seçim alanı : ![](http://seyhanproject.com/docs/img/stock-selector.png)
    
    Tıpkı Cari hesap bulma işleminde olduğu gibi stok kartları aramalarınızı da adından, kodundan veya barkodundan yapabilirsiniz. Stok Adı etiketi, aramalarınızı **Stok Adından** yapacağınız anlamına gelir. Eğer aramanızı değiştirip Kodundan veya Barkodundan yapacaksanız Stok Adı etiketi üzerine bir kez kliklemeniz yeterli olacaktır.
    

### İşlem formları

*   Fiş No alanı her yeni bir dekontta sistem tarafından otomatik olarak bir arttırılır ve bu alan kullanıcı tarafından değiştirilemez.
*   Belge No her işlem kaydı için işlemin kaynağı olan matbu evrakın belge numarasını bu alana girebilirsiniz. Belge numaralarını Genel>Profil Tanımları::Genel tabından üç şekilde yönetebilirsiniz;
    *   Manuel : Herhangi bir artış olmaz, manuel olarak istediğiniz değeri kullanabilirsiniz.
    *   Yarı Otomatik : Belge No alanının yanına son belge numarasını bulup arttırabilmeniz için simgesi olan bir buton çıkar.
    *   Tam Otomatik : Her yeni bir işlem formu açıldığında bu alana son belge numarası bir arttırılarak getirilir.
*   İşlem Kaynağı alanını kullanarak, rapor alırken işlemlerinizi guruplayabilirsiniz. Örneğin: Personellerinize verdiğiniz avansları **Personel Avansı** adı altında guruplamak için;
    *   Öncelikle bu işlem kaynağını tanıtın
    *   Yapacağınız işlemde (Borç Dekontu olabilir) kaynak olarak bunu seçin.
    *   Artık rapor / listelerinizi İşlem Kaynağını seçerek sadece belli türdeki işlemlere göre alabilirsiniz.
    *   İşlem Kaynakları her modül için ayrı ayrı tanımlanır.
*   İşlem Noktası ve Özel Kod alanları da rapor alırken size ekstra filtreleme olanağı sağlar. Bu iki alan tüm modüllerde ortaktır, tek bir noktadan tanıtıp tüm modüllerden kullanabilirsiniz. **İşlem Noktası**' nı kullanarak Şubelerinizi ya da ayrı ele almak istediğiniz işlem birimlerinizi takip edebilirsiniz.

#### Para Birimi

İşlemin Para Birimini bu alandan belirleyebilirsiniz. Hazır olarak aktif Profil tanımındaki para birimi gelir ve değeri 1 kabul edilir. Üç kısımdan oluşur;

*   Döviz Türü : Para birimlerini listeler
*   Değeri : Default para biriminin kur değeri
*   Karşılığı : Default para birimine göre karşılığı

![](http://seyhanproject.com/docs/img/currency-selector.png) alt kısmındaki kırmızı ibare, döviz kurlarının hangi tarihte ve hangi kaynaktan çekildiğini gösterir.

Default para birimi TL, seçilen para birimi TL ve işlem bedelinin 100 TL olduğu durumda, yukarıdaki değerler;

*   Döviz Türü : TL
*   Değeri : 1
*   Karşılığı : 100

olacaktır.

Default para birimi TL, seçilen para birimi USD ve işlem bedelinin 100 USD olduğu durumda, yukarıdaki değerler;

*   Döviz Türü : USD
*   Değeri : 2.2545
*   Karşılığı : 225.45

olacaktır.

#### Yansı Hesap

Bir işlem yaparaken cari, kasa ya da banka hesaplarından birisine borç veya alacak kaydı işlediğinizde aynı anda başka bir hesaba da tersine işlem kaydı oluşturmak isterseniz bu kısmı kullanabilirsiniz. Başka bir deyiş ile; bir cari hesabı borçlandırırken başka bir hesabı aynı tutarda alacaklandırabilirsiniz (virman bunun için en iyi örnektir). Dört kısımdan oluşur;

*   Yansı Hesap : Yansımanın yapılacağı hesap seçilir, 4 seçeneği vardır:
    *   Yok : Herhangi bir yansıma olmayacağı anlamına gelir.
    *   Cari : Yansımanın bir Cari Hesaba olacağı anlamına gelir.
    *   Kasa : Yansımanın bir Kasa Hesabına olacağı anlamına gelir.
    *   Banka : Yansımanın bir Banka Hesabına olacağı anlamına gelir.
*   Yukarıdaki Yanı Hesap seçeneğine bağlı olarak, Cari, Kasa ya da Banka seçim alanı gelir.
*   İşlem Kaynağı : Yansı hareket kaydının İşlem Kaynağı belirtilebilir.
*   Para Birimi : Bu alan kullanılarak, farklı para birimleri ile yansıma yapılabilir.
**Not :** Virman işlemlerinde asıl işlem hesabı ile yansıyan hesap aynı olamaz!

XYZ hesabından ABC hesabına 100 TL Borç virmanı, Borç Dekontu kısmından şu şekilde olacaktır;

*   Yansı Hesap : Cari
*   Cari Adı : ABC Ltd.Şti.
*   İşlem Kaynağı : Virman
*   ParaB. : TL

Bu işlem kaydedildiğinde; XYZ hesabı 100 TL borçlanırken ABC hesabı 100 TL alacaklanacaktır.

### Genel

#### Basit Seçim Alanları

Tanım ya da İşem formlarında bulunan ve ilgili kayıt için ekstra bilgi girebilmemizi sağlayan alanlardır. Daha sonra rapor, liste ve analizlerde bu alanlar kullanılarak filtrelemeler yapılabilir.

Cari Hesap Tanımı formundaki ![](http://seyhanproject.com/docs/img/field-region.png) alanı ile cari hesabın bölgesini belirleyebilirsiniz. Bulunduğunuz formu değiştirmeden yeni bir bölge eklemek isterseniz, sağdaki ... simgesi olan butonu klikleyebilirsiniz.

### Not Alanları

Cari ve Stok kartlarında bulunan Notlar tabı ile istediğiniz açıklama satırlarını girebilirsiniz. Bu alan [WYSIWYG](http://tr.wikipedia.org/wiki/WYSIWYG) özelliğindedir.