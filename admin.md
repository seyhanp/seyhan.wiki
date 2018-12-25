Admin/Yönetici Modülü
=====================

Sadece Admin yetkisine sahip kullanıcılara açık olan ve yönetimsel işlerinin yapıldığı üst modüldür.

#### Genel Ayarlar

Bu kısımda tüm modüllerin üzerinde olan işlemlerin ön değerleri verilir;

*   `Firma Bilgisi` : Raporların üst kısmında çıkacak olan Firma Adı değeridir.
*   `Kaynak` : Döviz kurlarının çekileceği kaynak bilgisidir. TC Merkez Bankası'nın Döviz ve Efektif kurlarından birisini seçebilirsiniz.
*   `Periyodu` : Döviz kurlarının hangi sıklıkla çekileceği bilgisidir. Alabileceği değerler;
    *   `El ile` : Kur çekme işlemi otomatik olmaz bunun yerine günlük kurlarınızı kendiniz girersiniz.
    *   `Günde bir kez otomatik` : Otomatik olarak hergün saat 16:00 da kurlar çekilir.
    *   `Her saatte bir kez otomatik` : Bu parametre sonraki sürümlerde gelecek olan "serbest piyasa döviz kuru çekme" işlemlerinde kullanılacaktır.
    *   `Her 3 saatte bir kez otomatik` : Bu parametre sonraki sürümlerde gelecek olan "serbest piyasa döviz kuru çekme" işlemlerinde kullanılacaktır.
*   `Fark Yüzdesi` : Döviz kurlarını çekerken, değerlerinin olduğu gibi değil de belli bir yüzde kadar eksik ya da fazla olmasını istiyorsanız bu alanı kullanarak yapabilirsiniz. Birinci Fark Yüzdesi değeri ALIŞ fiyatını, ikincisi ise SATIŞ fiyatını etkiler. Gireceğiniz yüzdeyi Negatif verirseniz azalışa neden olur.

#### Kullanıcı Tanımları

Programınızı kullanacak olan kişileri bu kısımda tanıtırsınız. Her kullanıcının benzersiz bir Kullanıcı Adı olmalıdır. Gurup alanı ile kullanıcızı bir guruba bağlayarak gurubun haklarını verebilirsiniz ya da gurupsuz olarak tanımlamak istiyorsanız Admin seçeneğini EVET yapabilirsiniz.

#### Kullanıcı Gurupları

Tanımlayacağınız kullanıcılarınız için ortak guruplar tanımlayabilirsiniz. Bu sayede; yetkilendirmelerinizi kullanıcılarınıza birer birer değil de topluca yapabilirsiniz. Guruba ait özellikler;

*   `Düzenleme Sınırı` : Kullanıcının kayıtları düzenleme sınırını belirler, iki tip sınır verilebilir;
    *   Sınırsız : Tüm kullanıcıların kayıtlarını düzenleyebilir
    *   Sınırlı : Sadece kendi oluşturduğu kayıtları düzenleyebilir
*   `Zamanaşımı` : Bu kısımda girilen değer Gün kabul edilir. 0' dan farklı bir değer verilirse kullanıcı o kadar günden önceki kayıtları düzenleyemez. 0 verilirse kısıtlama olmaz!
*   `Farklı Gün` : Bu değer HAYIR seçilirse kullanıcı sadece işlem yaptığı güne ait işlemleri düzenleyebilir aksi halde sadece inceleyebilir.
*   `Firmalar Tablosu` : Kullanıcıların tanımlı firmalarda hangi Rollerle çalışacakları bu tablo ile belirlenir.

#### Kullanıcı Rolleri

Kullanıcıların modüllerde bulunan işlemler üzerindeki hakları/rolleri bu kısımda belirtilir. Bu kısmı kullanarak farklı roller tanımlayıp, Kullanıcı Guruplarınıza firmalarınız üzerindeki yetkilerini belirtebilirsiniz. Tanımlamak istediğiniz role Hazır Haklar alanını kullanarak ön tanımlı hak ataması yapabilirsiniz. Rol atama işlemi sadece ekranda kolay bir şekilde hak verme işlemini yapmanız için sağlanan bir özelliktir. Rol/Hak seçenekleri modüllere göre tablara ayrılmıştır. İki tür hak vardır;

*   Rapor ve sadece tek bir işlemden oluşan formlar için hak seçenekleri; `Var` ve `Yok` tur.
*   Tanıtım ve İşlem formları için hak seçenekleri; `Yok`, `Okur`, `Ekler`, `Günceller` ve `Siler` dir.

#### Kullanıcı Hareketleri

Kullanıcılarınızın hareketlerini bu kısımdan inceleyebilirsiniz. Detaylı bir şekilde arama yapmak için de [Liste Formları](list-forms) kısmına bakabilirsiniz.

#### Firma Tanımları

Farklı firma, şube ya da hesap bilgilerinizi tek bir seyhan uygulaması içinde firma(lar) tanıtarak tutabilirsiniz. Firma tanımı ile ilgili olarak dikkat edilmesi gereken konular;

*   İlk kurulumla beraber hazır olarak seyhan isimli bir firma tanımı gelir.
*   seyhan, bilindik firma tanımlaması yerine **çalışma alanı (workspace)** kavramını kullanır.
*   seyhan projesinde tanımlanan workspace ler fiziksel değil, mantıksaldır. Bunun anlamı; tanımlanan workspace lerin her birisi için ayrı bir veritabanı / şeması oluşturulmaz. Aynı veritabanı / şeması içerisinde workspace kolonu ile ayrıma gidilir. Fiziksel olarak tamamen farklı workspace lerde çalışmak istiyorsanız, farklı bir lokasyona yeni bir seyhan kurup (aynı sunucudaysa farklı bir port ve) farklı veritabanı ayarı ile çalıştırabilirsiniz.
*   bir workspace tanımlandığında tarih aralığı kısıtlaması olmaz. İsterseniz, tarih aralığı verip workspace in çalışma dönemini belirleyebilirsiniz. Tarih aralığı verildiğinde, workspace başlama tarihinden önceki ya da bitiş tarihinden sonraki tarihlere ait işlemleri kabul etmeyecektir.

#### İki firma (workspace) arasında veri transferi

Tanımlamış olduğunuz iki workspace arasında sadece tanım tablolarını ya da hem tanım hem de hareketlerin devirlerini bu kısımdan yapabilirsiniz. Aktarım işlemlerini seçimlik olarak belirleyebilirsiniz, "sadece stok tanımları olsun", "cari tanımları ile beraber çek devirleri de olsun", "cari, kasa, banka tanımları ile beraber devirleri de olsun" ... gibi. Aktarım yaparken Kaynak Firma bilgilerin okunacağı workspace olurken Hedef Firma bilgilerin yazılacağı workspace olacaktır.

#### Ekstra Alanlar

Her işletme stok ve cari kartlarını tutarken ekstra olarak farklı bazı bilgileri tutmak isteyebilir. Bazı işletmeler stok kartlarında renk, beden, boy... (tekstil) gibi alanları görmek isterken bazı işletmeler de raf kodu, üreticisi... (yedek parça) gibi alanları görmek isteyebilir. Benzer şekilde cari hesapları tutarken de bu ihtiyaç ortaya çıkabilir. seyhan projesi bu ihtiyaçları karşılamak için stok ve cari kartlarına özel Ekstra Alan tanımlama yapısı sunuyor. Bu alanlar stok ve cari için 10'ar adettir. Bu alanların her biri hem tanımlama ekranlarında hem de rapor ve listelerdeki filtreleme formlarında kullanılabilir. İlk kurulumla beraber Cari modülü için Gurup ve Bölge ek alanları hazır gelirken, Stok için Gurup ek alanı hazır gelir. İsterseniz bu kısmı kullanarak işletmenize özel ek alanları tanımlayabilirsiniz. Kulllanmak istemediğiniz bir ek alanın Aktif? alanını **HAYIR** yapabilirsiniz. Yeni bir ek alan tanımı için, var olan ek alanlardan birisinin adını ve aktifliğini (**EVET**) değiştirmelisiniz.

#### Profiller

Profiller hakkında bilgiye Ayarlar menüsünden ya da doğrudan [Buradan](profiles) erişebilirsiniz.