Genel Modülü
============

Diğer tüm modüller için ortak tanımlara sahiptir ve bu kısım kendi başına bir modül değildir.

#### İşlem Noktaları

İşlem Noktası tanımları ile tüm modüllerdeki hareket/işlem kayıtlarınızın, işlem gördükleri yerleri belirleyerek, rapor ve listelerde daha fazla kontrol sağlayabilirsiniz. İşlem Noktaları basamaklı olarak tanımlanabilir. Bir İşlem Noktası başka bir İşlem Noktasının altında ya da üstünde olabilir.

#### Özel Kodlar

İşlem Noktası tanımıyla tamamen aynı özelliklere sahiptir. Ekstra olarak bu tanımlamanın olmasının nedeni; hareket/işlem kayıtlarınızı bulurken ya da raporlarken daha fazka kontrol sağlayabilmenize olana sağlamaktır.

#### Döviz Birimleri

Kullanacağınız para birimleri bu kısımda tanımlanır. İlk kurulumla beraber genelde kullanılan para birimleri hazır gelir ve bunlarda USD ile EUR olanlarının dışındakiler pasif durumdadır. Standart para birimleri dışında bu kısımda, ALTIN, PETROL... gibi farklı değerler de tanımlanabilir.

#### Otomatik çekilen kur bilgileri için uyarı

TC Merkez Bankası döviz kurlarından otomatik çekilen kur bilgileri tanımlanan para biriminin Kodu alanına göre olmaktadır. Bu alanın farklı olması durumunda kur bilgisi gelmeyecektir.

#### Döviz Kurları

Döviz Kurları kısmında tanımlı ve aktif durumda olan para birimleri için alış ve satış değerlerini iki şekilde girebilirsiniz;

**1 - Otomatik** ( Otomatik kur çekim işlemi için internet bağlantınızın olması gerekiyor! )

Kullanacağınız döviz kur değerlerini (şuan için sadece) TC Merkez Bankası efektif ve döviz kurlarından çekebilirsiniz. Kurları çekerken size ait özel durumlar varsa, örneğin:

*   Merkez Bankasının hangi kur tablosunun kullanılacağını (Efektif | Döviz)
*   Alış - Satış fiyatlarının doğrudan değil de biraz az/fazla gelmesini
*   Kur bilgilerinin çekim zamanını ve sıklığını

belirlemek istiyorsanız Admin>Genel Ayarlar kısmını kullanabilirsiniz.

**2 - Manuel**

Döviz Kurları Listesini açtıktan sonra Yeni bir Döviz Kuru ekle butonunu kliklerseniz döviz kurlarını el ile belirleyebilirsiniz.

Tatil günlerine denk gelen günlerde, sisteme alınmış en son döviz bilgileri kullanılır!

#### Profil Tanımları

Bu bölümün detaylı ayrıntıları için [Profiller ve Sistem Parametreleri](profiles) kısmına bakabilirsiniz.