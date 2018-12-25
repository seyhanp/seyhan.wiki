Fatura Modülü
=============

Alış-Satış faturaları ve bunlara iade faturalarının takip edildiği modüldür.

#### Faturalar

Faturalar dört kısımdan oluşmaktadır: Alış, Satış, Alış İade ve Satış İade faturası. Faturalardaki tablolu giriş hakkında detaylı bilgi için [Stok Tabları](stock-tabs) kısmına ve faturaları yazdırma hakkında detaylı bilgi için de [Belge Basımları](printing) kısmına bakabilirsiniz.

#### Fatura Kaynakları

Fatura hareketlerinizi işlem türüne göre guruplamak isterseniz bu kısmı kullanabilirsiniz. Fatura Kaynakları'nın hangi tür faturalarda kullanılabileceğini belirleyerek de daha fazla kontrol sağlayabilirsiniz.

#### Lütfen Dikkat

Bazı fatura kayıtlarının stok yansıması yapması veya maliyetleri etkilemesi istenmeyebilir! Bu durumlar için Fatura Kaynaklarını kullanabilirsiniz. Tanımlayacağınız kaynağın,

*   Maliyetlere etkisini istemiyorsanız Maliyetlere etkisi var mı? değerini HAYIR,
*   Stoklara yansımasını (artış/azalış) istemiyorsanız Stok Yansıması? değerini HAYIR yapabilirsiniz.

#### Fatura Durumları

Fatura Alma/Verme süreçlerinize ait farklı evre / durumların tanıtıldığı kısımdır. Fatura belgelerinizi Alındı, Üretim, Paketleme, Sevkiyat... gibi bir sıralama ile takip etmek istiyorsanız bu adımları bu kısımda tanıtmalısınız. Bir birini izleyen durumları tanımlayabilmek için;

*   Öncelikle ilk durumu tanıtın
*   Sırasıyla diğer adımları tanıtın, bunu yaparken **Bir Önceki Durum**' u belirtirsiniz
*   Bir önceki durumu belirterek durumlar arası hiyerarşiyi tanımlamış olursunuz
*   Sıralamasını değiştirmek istediğiniz bir adım olursa, Sıralama alını değerini arttırabilirsiniz. Tüm durumlarınız için serbest bir şekilde Sıralama değerleri verebilirsiniz.

Örnek tanımlama tablosu;

| Durum  | Bir Önceki Durum |
|-|-|
| Alındı | -- |
| Üretim | Alındı |
| Paketleme | Üretim |
| Sevkiyat | Paketleme |

Bu tablo yapısına göre oluşacak adımlar; Alındı --> Üretim --> Paketleme --> Sevkiyat şeklinde olacaktır

#### Fatura Onaylama Adımları

Faturalarınızın durumlarını değiştirmek için bu kısmı kullanırsınız. Onaylama işlemi 2 adımdan oluşmaktadır; arama-bulma ve onaylama.

**1\. Arama-Bulma adımı**

Durumunu değiştirmek istediğiniz faturaları öncelikle bu kısımdan (cari hesabına, teslim tarihine, durumuna, fiş tipine... göre) bulmalısınız.

**2\. Onaylama adımı**

1\. adımda bulduğunuz faturalar aşağıda, Arama Sonuçları kısmında listelenir. Burdan istediğiniz faturayı seçip, üst kısımda bulunan Durum Değiştir butonu ile faturanın durumunu değiştirebilirsiniz.

**Durumu değişen faturaların geri alınması**

Yine Fatura Onaylama Adımları kısmında arama yaparak faturanızı bulun, ilgili fatura satırının en sağında Geri Al butonu çıkacaktır. Bu butonu kullanarak faturanızı bir önceki duruma getirebilirsiniz.

#### Raporlar Listeler

Rapor ve Liste formları hakkında genel bilgi edinmek için [Rapor ve Liste Formları](report-forms) kısmına bakabilirsiniz.

*   Fatura Listesi : Fatura listesini verir. Özet ve Detay şeklinde alınabilir.