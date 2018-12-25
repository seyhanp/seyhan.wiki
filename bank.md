Banka Modülü
============

Banka hesap hareketlerinin takip edildiği modüldür.

#### Banka Hesap Tanımları

Kullanacağınız banka hesaplarını bu kısımda tanıtırsınız. Her hesabın benzersiz (tekil) bir Hesap Numarası ve Adı olabilir. Banka hesabını tanımlarken para birimi seçilmezse, hesap tüm para birimleri ile çalışabilir. Herhangi bir para birimi seçilirse bu, hesabın sadece seçilen para birimi ile çalışacağı anlamına gelir.

#### İşlemler

Banka İşlemleri üç kısımdan oluşmaktadır.

*   Para Yatırma Fişi,
*   Para Çekme Fişi,
*   Ve daha önceden var olan hesap bakiyelerini ilk kullanımda sisteme aktarmak için de Banka Açılış Fişini kullanırsınız.

İşlemleri yazdırma hakkında detaylı bilgi için [Belge Basımları](printing) kısmına bakabilirsiniz.

#### Masraf Tanımları

Banka işlemleri sırasında yaptığınız masrafları bu kısımda tanıtabilirsiniz. Raporlarda, işlemlerinizi yapmış olduğunuz Masraf Tanımlarına göre guruplayabilirsiniz.

#### İşlem Kaynakları

Banka hareketlerinizi işlem türüne göre guruplamak isterseniz bu kısmı kullanabilirsiniz. İşlem Kaynakları'nın hangi tür fişlerde kullanılabileceğini belirleyerek de daha fazla kontrol sağlayabilirsiniz.

Tüm veri giriş formları özel alanları için [Özel Alanlar](special-fields) kısmına ve arama formları hakkında detaylı bilgi için de [Liste Formları](list-forms) kısmına bakabilirsiniz.

#### Raporlar Listeler

Rapor ve Liste formları hakkında genel bilgi edinmek için [Rapor ve Liste Formları](report-forms) kısmına bakabilirsiniz.

*   Günlük Durum Raporu : Verilen tarihler arasında her bir banka için bir günlük olacak şekilde Dünden Devir, Borç, Alacak, Bakiye ve Yarına Devir bilgilerini listeler.
*   Bakiye Raporu : Banka hesaplarının belirli bir tarihe göre bakiyelerini verir.
*   İşlem Listesi : Bankalara ait gerçekleşmiş işlemlerin listesini verir. Bu rapordaki işlemler, başka modüllerden kaynaklanan işlemler de olabilir!
*   Hareket Raporu : Bankaların belirli tarihler arasındaki hareketlerini verir. Rapor Tipi filtresini kullanarak raporlarınızı;
    
    *   Banka Hesabı
    *   Yıl
    *   Yıl/Ay
    *   Gün
    *   Özel Kod
    *   İşlem Noktası
    *   Fiş Tipi
    *   İşlem Kaynağı
    
    bazında guruplayarak alabilirsiniz. Ayrıca döküm şekli olarak Detay ve Özet seçeneklerini de kullanabilirsiniz.

#### İnceleme Formu

Bir banka hesabına ait pek çok bilgiyi özet olarak gösteren formdur. Bu forma Hesap Tanımları Listesi kısmından, üzerinde simgesi olan butonu klikleyerek erişebilirsiniz. İki kısımdan oluşur;

*   İşlemler : Banka hesabının tüm hareketleri özet olarak yer alır.
*   Toplamlar : İşlemler kısmındaki hareketlerin, para birimi ve aylara göre toplam borç, alacak ve bakiye dağılımlarını gösteren tablo yer alır.