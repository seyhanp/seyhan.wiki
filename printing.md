Belge Basımları
===============

Hareket formlarında girdiğiniz fiş, dekont ve bordro belgelerinin dökümlerini nasıl alacağınız bu kısımda anlatılır.

### Belge Hedefleri

seyhan gibi tarayıcılarda açılan web projeleri işletim sisteminizin kaynaklarını kullanamazlar. Sisteminize bağlı lokal yazıcınız ya da ağınızı üzerinde bulunan uzak bir noktadaki yazıcınız da buna dahildir. Tasarladığınız belgelerinizi yazdırabilmeniz ya da ağınızda herhangi bir noktaya dosya olarak kaydedebilmeniz için seyhan kuyruk yapılarını kullanır. Belge hedefleri temel olarak iki kısma ayrılır; dosya, yazıcı.

Bu kısımda tanımlayacağınız Belge Hedefleri ile belge basımlarınızı farklı noktalara gönderebilirsiniz. Hedefiniz aynı bilgisayar üzerindeki bir yazıcı veya dosya/ağ sisteminiz üzerinde bir dosya ya da uzakta bulunan bir sunucuya bağlı bir yazıcı ya da dosya yolu olabilir. Hedefleriniz tanımlarken şu özelliklerini düzenleyebilirsiniz;

*   Konum Bu alan **Yerel** ya da **Uzak** değerlerinde birisi olabilir.
    *   Yerel : Kendi bilgisayarınıza bağlı bir yazıcı / dosya yolu ya da dahil olduğunuz bir ağda bulunan yazıcı / dosya yolunu kullanacağınız zaman seçersiniz.
    *   Uzak : Ağınızdan bağımsız, uzak bir noktadaki bir sunucu üzerinde bulunan bir yazıcı / dosya yolunu kullanacağınız zaman seçersiniz.
*   Hedef Bu alan **Dosyaya, Dot Matrix Yazıcıya** ya da **Lazer/InkJet yazıcıya** değerlerinde birisi olabilir.
    *   Dosyaya : Belge basımınızı dosya olarak saklamak istediğinizde bu seçeneği,
    *   Dot Matrix Yazıcıya : Belge basımınızı metin tabanlı / nokta vuruşlu bir yazıcıdan çıkarmak istediğinizde bu seçeneği,
    *   Lazer/InkJet yazıcıya : Belge basımınızı lazer/inkjet/termal... gibi bir yazıcıdan çıkarmak istediğinizde de bu seçeneği kullanırsınız.
*   Yol Burası serbest metin girişi yapabildiğiniz bir alandır. Hedefiniz;
    *   Dosyaya olduğunda, dosya yolu ve adı olarak,
    *   Dot Matrix yazıcıya olduğunda, yazıcı yolu olarak,
    *   Lazer/InkJet yazıcıya olduğunda da yazıcı adı olarak kullanılır.

Aynı anda birden fazla Hedef'e sahip olabilirsiniz böylece farklı firma, fiş, dekont ve bordrolar için farklı hedefleri kullanabilirsiniz. İlk kurulumla beraber ön tanımlı olarak üç adet hedef tanımlı gelir;

*   to\_file : Dosyaya
*   to\_lazer: Lazer yazıcıya
*   to\_printer: Dot Matrix yazıcıya

### Belge Tasarımları

Basımını yapmak istediğiniz fiş, dekont ve bordrolara ait tasarımları bu kısımda yaparsınız. Tasarımlar temel olarak iki guruba ayrılır; tek bölümden oluşan (sadece detay bandına sahip olanlar), birden çok bölümden oluşan (rapor başı, sayfa başı, detay, sayfa sonu ve rapor sonu bandına sahip olan) tasarımlar.

Cari, Kasa ve Banka dekontlarının belge tasarımları tek bölümden oluşurken Stok, Fatura, Çek/Senet Bordosu, Parçalı Çek Tahsilatı... gibi tablolu girişler birden çok bölümden oluşurlar.

#### Belge Tasarımındaki bölümler

##### Bölümler için ortak bilgiler

*   Satır Sayısı 0 dan büyük bir değer olursa bu bölüm yazdırılır.
*   Etiketler? belge basımınızı matbuu bir form üzerine yapacaksanız ya da template kısmını kullanacaksanız bu değeri **HAYIR** yapmalısınız böylece dökümü yapılacak alan için ayrıca etiketi yazdırılmaz.
*   Bölümler 3 kısımdan oluşur;
    *   Seçilebilir Alanlar bölümünde kullanabileceğiniz alanlar bu kısımda listelenir.
    *   Seçilmiş Alanlar bölümünde seçtiğiniz alanlar listelenir.
    *   Özellikler Seçilmiş Alanların özelliklerini bu kısımda belirtirsiniz. Satır, sütun, format... gibi.

##### Bölümler

| Kısım | Açıklaması |
|-|-|
| Rapor Başı | Sadece döküm işlemi başlarken bir kereliğine en üst kısımda yazdırılır. |
| Sayfa Başı | Her yeni sayfa dökümü başlarken üst kısımda bir kereliğine yazdırılır. İlk sayfada Rapor Başı bölümü varsa bundan sonra yazdırılacaktır. |
| Detay | Diğer bölümlerin (rapor ile sayfa başı ve sonu bölümleri) kapladıkları alanlardan arta kalan alanın tamamı detay satırları yazdırmak için kullanılır. |
| Sayfa Sonu | Her sayfanın alt kısımda bir kereliğine yazdırılır. |
| Rapor Sonu | Tüm döküm işlemi bittikten sonra bir kereliğine en alt kısımda yazdırılır. |

#### Sayfa bilgileri

Bölümlerin dışında belgenin sayfa yapısının nasıl olacağı bu kısımdan belirlenir, kullanabileceğiniz alanlar;

*   Sayfalama Bu alan **EVET** ya da **HAYIR** değerlerinde birisi olabilir. Hayır seçeneğinde her döküm işleminde sayfa sayısına bakmaksızın rapor başı, sayfa başı, sayfa sonu ve rapor sonu bölümleri sadece bir kereliğine yazdırılır. Evet seçeneğinde ise, sayfadaki satır sayısı kadar satır yazdırıldıktan sonra sayfa sonu ve başı yazdırılır.
*   Satır Sayısı Bir sayfada toplam kaç satır olduğunun bilgisidir. Her bir bölümdeki satır sayısının toplamı sayfanın satır sayısını geçemez. Ayrıca detay bölümünün kaç satıra yazdırılacağı da sayfanın satır sayısından sayfa başı ve sayfa sonu bölümlerinin toplam satır sayısı çıkarılarak bulunur.
*   Marj Alanları Döküm işlemine, Sol: sol kenardan, Sağ: sağ kenardan, Üst: üst kenardan ne kadar içeriden başlanılacağını belirtir.
*   Nakli Yekün Alanı Stok Fişleri veya Alış-Satış Faturaları gibi stok işlemlerinde döküm işlemi bir sayfadan uzun sürdüğü zaman, ikinci sayfanın ilk satırı olarak bir önceki sayfalardan gelen Nakli Yekün Toplamı yazdırılır. Bu alan ile toplamı alınacak alanı belirtebilirsiniz.
*   Başlık Tipi Detay bölümde kullandığınız alanlar için her sayfa başı bölümü yazdırıldıktan sonra yazdırılacak olan kolon başlıklarının nasıl görüneceğini bu kısımda belirtirsiniz. Dört kısımdan oluşur;
    *   **YOK** : Kolon başlığı çıkarılmaz.
    *   **SADE** : Her sayfada detay satırları başlamadan önce (sayfa başı yazdırıldıktan hemen sonra) kolon başlığı eklenir.
    *   **ÇİZGİLİ** : Kolon başlığını iki çizgi arasına ekler bu şekilde sayfa başı bölümünden sonra 3 satır eklenmiş olur.
    *   **ÇİZGİSİZ** : Kolon başlığını iki boş satırın arasına ekler yine 3 satır eklenmiş olur.

#### Template kullanımı

Sayfa tasarımınız için hazır olarak belirli bir şablon kullanmak isterseniz bu kısmı kullanabilirsiniz. Bu kısımda metin tabanlı olarak tasarlayacağınız şablon otomatik olarak belgenin alt kısmına, kullandığınız alanlar ise bu şablon tasarımının üstüne yerleştirilecektir.

### Yeni bir tasarım eklerken

Hangi tür belge tasarlayacağınız (cari, kasa, stok, çek...) ekle butonuna bastığınızda sorulur. Böylece temel tasarım ayrımına gidilir. Tasarım kısmında ise fiş, dekont, bordro... türü (borç dekonto, giriş fişi, çek çıkış bordrosu...) bilgisi sizden istenir.

### Belgelerin dışa aktarılması

Bu özellik Belge Tasarımları liste formunun alt kısmında bulunur. Tasarladığınız belgelerinizi dışa aktararak başka bir seyhan uygulamasında kullanabilirsiniz. Ürettiği dosyanın formatı json' dur. Üretilen dosyayı herhangi bir metin editöründe açıp düzenleyebilirsiniz. Kullanmak istediğinizde tarayıcınız Dosya Kaydet diyalogu açacaktır.

### Belgelerin içe aktarılması

Dosya sisteminizde bulunan ve daha önceden dışa akatrmış olduğunuz belge tasarımlarınızı burayı kullanarak içe aktarabilirsiniz. Kullanmak istediğinizde hemen alt kısımda dosya seçim kutucuğu çıkacaktır. Bu kutucuğu kullanmadan kapatmak isterseniz tekrar İçe Aktar butonuna basabilirsiniz.

### Gelişmiş belge basımları için Yazdırma Servisi

Yazıcılarnız ile kullandığınız bilgisayarlarınız farklı ağlarda (ülke, şehir ya da bina gibi) bulunuyorsa Yazdırma Servisini kullanarak belgelerinizi bastırabilirsiniz. Detaylı bilgi için [Yazdırma Servisi](pservice) kısmına bakabilirsiniz.


### Hazır belge tasarımları

Sıfırdan belge tasarlamak ilk kullanım için zorlayıcı olabilir. Bu sorunu yaşamamanız için aşağıda bulunan ve size uygun olan hazır belge tasarımlarından birini indirip kendi sisteminize aktardıktan sonra düzenleyerek kullanabilirsiniz.

Örnek 1: [Stok Çıkış Fişi](sample_doc_1) <br/>
Örnek 2: [Satış Faturası (Basit)](sample_doc_2) <br/>
Örnek 3: [Satış Faturası (Kur tablolu)](sample_doc_3) <br/>
Örnek 4: [Satış Faturası (KDV dağılım tablolu)](sample_doc_4) <br/>
Örnek 5: [Cari Borç Dekontu](sample_doc_5) <br/>
Örnek 6: [Firma Çek Çıkış Bordrosu](sample_doc_6) <br/>
