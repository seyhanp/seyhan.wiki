Satış Modülü
============

Stok satış hareketlerine ve satıcı bilgisine dayalı satışların takip edildiği modüldür.

#### Satıcı Tanımları

Çalışanlarınıza yaptıkları satışlar üzerinden pirim vermek istediğinizde onları bir satıcı olarak bu kısımda tanıtırsınız. Satıcınıza ait genel pirim oranını satıcı tanıtımında verebilirsiniz. Bunun yanında, her stoğa ait farklı oranlarda pirim sistemi uyguluyorsanız bunun için stok kartlarındaki Pirim Orn. alanını kullanabilirsiniz.

#### Kampanya Tanımları

Mal satışı yaparken belli tarihler arasında ve sadece belli ürünlerinize yönelik kampanyalı satış yapmak isterseniz bu kısmı kullanırsınız. Burada önemli olan bilgiler;

*   Aktif? : Bu değer EVET olursa,
*   Tarih Aralığı : Başlama ve Bitiş ikilisinden oluşur, bugünün tarihi bu iki tarih arasında ise,
*   Kategori, Gurup,... gibi alanlar verilirse eğer, bu alanları uyan mal satışlarınızda bu kampanyanın indirimleri uygulanır.

#### Kampanyalara Öncelik Verme

Tarih aralığı kesişen birden fazla kampanya olduğu durumlarda, içlerinden bir kampanyanın daha öncelikli değerlendirilmesini isterseniz, bu kampanyanın Önceliği değerini yüksek vermeniz gerekir.

İki farklı kampanyamız var diyelim ve tanımlarken alanlara verdiğimiz değerlerin de,

*   Kampanya 1 için:
    *   Tarih Aralığı : 01/01/2014 - 31-12-2014
    *   Önceliği : 0
    *   İsk.1 : 10
*   Kampanya 2 için:
    *   Tarih Aralığı : 01/01/2014 - 31-12-2014
    *   Önceliği : 5
    *   İsk.1 : 5

olduğunu varsayarsak, satış işlemi yaparken herhangi bir stoğu seçtiğimizde, öncelik değeri 5 olan Kampanya 2' ye ait iskonto oranları uygulanacaktır.

#### Raporlar Listeler

Rapor ve Liste formları hakkında genel bilgi edinmek için [Rapor ve Liste Formları](report-forms) kısmına bakabilirsiniz.

*   Satış Raporu : Verilen tarihler arasında satıcının stoklara göre yaptığı satış, iade miktarları ve tutarları ile alacağı pirimi listeler.
    *   Stok
    *   Cari
    *   Depo
    *   Yıl/Ay
    *   İşlem Kaynağı
    *   Gurup
    *   Bölge
bazında guruplayarak alabilirsiniz.