# Renk Oynama Teknikleri: Nasıl Löve Üretilir?

> Kartı seçmeden önce löve hedefimizi belirliyoruz.
> Basit empas, çift empas ve renk geliştirme
>
> *Briç Atölyesi*

---

## İçindekiler

1. [Bu derste nasıl çalışacağız?](#bu-derste-nasıl-çalışacağız)
2. [Temel kavramlar](#temel-kavramlar)
3. [Örnekler (1–31)](#örnekler)
4. [Dağılım olasılıkları](#dağılım-olasılıkları)
5. [Oyun planımızı kontrol edelim](#oyun-planımızı-kontrol-edelim)

---

## Bu derste nasıl çalışacağız?

- Önce elimizle yerdeki kartları birlikte okuyacağız.
- Kaç löveye ihtiyacımız olduğunu söyleyeceğiz.
- İlk kartı ve devam planını seçeceğiz.
- Sonra farklı rakip dağılımlarında sonucu kontrol edeceğiz.

---

## Temel kavramlar

### Kartları birlikte okuyalım

| A | R | D | V | T | x |
|:---:|:---:|:---:|:---:|:---:|:---:|
| As | Rua | Dam | Vale | Onlu | Değeri belirtilmeyen küçük kart |

- Kuzey üstte, Güney altta. Örneklerde Güneyden başlıyoruz.
- Aksi yazmadıkça gerekli yan renk geçişleri var, rakipler çakmıyor.

### Hedefimiz kaç löve?

- Bir renkten en fazla löveyi almak ile kontrata yetecek löveyi almak farklı oyunlar gerektirebilir.
- Empastan önce eksik onörü ve geçişleri belirleriz.
- Rakibin küçük vermesi, onörünün olmadığını kanıtlamaz.

### Çatal ve destek

- A–D arasında R eksiktir. A–D bir **çataldır**.
- Küçük kartı çatala doğru oynarız.
- D–V–T gibi bir dizi, onörle başlamamızı destekler.
- D–x–x gibi bir elde D ile başlamak rakibin ara kartını büyütebilir.

---

## Örnekler

> Her örnekte tek bir rengin Kuzey ve Güney kartları gösterilir. Batı ve Doğunun kartları bilinmez.

### Örnek 1: Basit empas

**Hedef: 2 löve**

```
      KUZEY
      AD
BATI        DOĞU
      GÜNEY
      xx
```

**Nasıl oynarız?** Asımız zaten bir löve alır. İkinci löve için damımızın da kazanmasını istiyoruz. Bu yüzden Güneyden küçük oynar, Batı küçük verirse yerden dam koyarız.

**Neden bu yolu seçiyoruz?** Rua Batıdaysa damımızı ezemez, çünkü bu lövede kartını daha önce oynadı. Batı rua koyarsa asla alırız. Rua Doğudaysa dam kaybeder. İşte bu denemeye empas diyoruz.

### Örnek 2: Onörü oynayarak empas

**Hedef: 2 löve**

```
      KUZEY
      Ax
BATI        DOĞU
      GÜNEY
      DV
```

**Nasıl oynarız?** Bu kez Güneyde damın arkasında vale var. Damı oynayarak Batıya bir seçim yaptırırız. Batı küçük verirse yerden de küçük verir, damımızın kazanmasını bekleriz.

**Neden bu yolu seçiyoruz?** Batı rua koyarsa asla alırız ve vale büyür. Böylece rua Batıdayken iki löve alırız. Onörle başlayabilmemizin nedeni, damın arkasındaki valenin devamı desteklemesidir.

### Örnek 3: Önce tek onör şansı

**Hedef: 3 löve**

```
      KUZEY
      ARV
BATI        DOĞU
      GÜNEY
      xx
```

**Nasıl oynarız?** As ve rua ile iki lövemiz hazır. Üçüncü löveyi valeden almak istiyoruz. Önce ası çekeriz. Doğuda dam tek ise bu turda düşer.

**Neden bu yolu seçiyoruz?** Dam görünmezse başka renkten Güneye geçeriz. Küçük oynar, Batı küçük verirse vale koyarız. Dam Batıdaysa vale kazanır. Ası çektikten sonra Güneye nasıl döneceğimizi baştan düşünürüz.

### Örnek 4: Empası tekrarlamak

**Hedef: 4 löve**

```
      KUZEY
      ARVT
BATI        DOĞU
      GÜNEY
      xxxx
```

**Nasıl oynarız?** As, rua ve vale yanındaki onlu bize devam gücü verir. Önce ası çekeriz. Sonra Güneye geçip küçük oynar, Batı küçük verirse vale koyarız.

**Neden bu yolu seçiyoruz?** Vale kazanırken Doğu renge uymazsa damın Batıda kaldığını anlarız. Ruayı hemen çekmek yerine Güneye dönüp bir kez daha empas yaparız. Dört löve için bu geçiş gerekli olabilir.

### Örnek 5: İki eksik onör

**Hedef: 1 löve**

```
      KUZEY
      RV
BATI        DOĞU
      GÜNEY
      xxx
```

**Nasıl oynarız?** Rua ve valemiz var, fakat as ile dam rakiplerde. Küçük kartı bu iki onöre doğru oynayınca Batının kartını görerek karar veririz.

**Neden bu yolu seçiyoruz?** Asın Batıda olduğunu düşünüyorsak rua koyarız. Damın Batıda olduğunu düşünüyorsak vale koyup ası çıkarmaya çalışırız. İki eksik onör Doğudaysa savunma iki kartımızı da ezebilir.

### Örnek 6: Ası çıkarmak

**Hedef: 2 löve**

```
      KUZEY
      RVT
BATI        DOĞU
      GÜNEY
      xxx
```

**Nasıl oynarız?** Rakiplerin ası mutlaka bir löve alacak. Bizim işimiz damın ayrıca löve almasını engellemek. Güneyden küçük oynar, Batı küçük verirse vale koyarız.

**Neden bu yolu seçiyoruz?** Doğu asla alırsa Güneye döner, bu kez onluya doğru oynarız. Dam Batıdaysa iki löve geliştiririz. Doğunun as oynaması tek başına damın yerini kesin olarak göstermez.

### Örnek 7: Çift empas

**Hedef: 2 löve**

```
      KUZEY
      AVT
BATI        DOĞU
      GÜNEY
      xxx
```

**Nasıl oynarız?** Asla bir lövemiz hazır. İkinci löve için eksik rua ve damdan en az birini uygun tarafta yakalamak istiyoruz. Küçük oynayıp vale koyarız.

**Neden bu yolu seçiyoruz?** Doğu bir onörle alırsa denemeyi bırakmayız. Güneye dönüp onluya doğru tekrar oynarız. R ve D’ın en az biri Batıdaysa ikinci löveyi geliştiririz. Bu iki denemeye çift empas diyoruz.

### Örnek 8: Destekli vale

**Hedef: 3 löve**

```
      KUZEY
      Axxx
BATI        DOĞU
      GÜNEY
      VT9x
```

**Nasıl oynarız?** Vale, onlu ve dokuzlu birbirini destekliyor. Bu nedenle Güneyden vale ile başlayabiliriz. Batı küçük verirse yerden küçük veririz.

**Neden bu yolu seçiyoruz?** Batı rua veya dam koyarsa asla alırız. Ardından kalan onörü çıkarmak için onluyla devam ederiz. Renk 3–2 ve eksik onörlerden en az biri Batıdaysa küçük kartımız da büyüyerek üç löve sağlar.

### Örnek 9: Ara kartların gücü

**Hedef: 3 löve**

```
      KUZEY
      Axxx
BATI        DOĞU
      GÜNEY
      DT98
```

**Nasıl oynarız?** Burada yalnız büyük kartlara bakmayalım. Onlu, dokuzlu ve sekizli de löve geliştirmemize yardım eder. Güneyden dam oynar, Batı küçük verirse yerden küçük veririz.

**Neden bu yolu seçiyoruz?** Batı rua veya vale koyarsa asla alırız. Sonra Güneydeki ara kartlarla devam ederiz. İki eksik onörden en az biri Batıdaysa üç löve geliştirebiliriz. Ara kartları gereksiz yere harcamayız.

### Örnek 10: Aynı empası iki kez yapmak

**Hedef: 3 löve**

```
      KUZEY
      ADV
BATI        DOĞU
      GÜNEY
      xxx
```

**Nasıl oynarız?** Üç löve için rua Batıda olmalı. Güneyden küçük oynarız. Batı küçük verirse damı koyarız. Dam kazanınca aynı işlemi bir kez daha yapmamız gerekir.

**Neden bu yolu seçiyoruz?** Başka renkten Güneye döner, bu kez valeye doğru küçük oynarız. Rua yine Batının elinde kalır. Kuzeyde kalıp ası çekmek, aynı empası tekrar etme fırsatımızı kaçırabilir.

### Örnek 11: Destekli dam

**Hedef: 3 löve**

```
      KUZEY
      Axx
BATI        DOĞU
      GÜNEY
      DVT
```

**Nasıl oynarız?** Damın arkasında vale ve onlu bulunduğu için damla başlayabiliriz. Batı küçük verirse yerden küçük verir, sonra vale ile devam ederiz.

**Neden bu yolu seçiyoruz?** Batı rua koyarsa asla alırız. Güneyde kalan onörlerimiz büyür. Buradaki önemli fark onludur. Onlu yerine küçük bir kart olsaydı aynı başlangıç üç löveyi sağlamayabilirdi.

### Örnek 12: Desteksiz dam

**Hedef: 3 löve**

```
      KUZEY
      AVx
BATI        DOĞU
      GÜNEY
      Dxx
```

**Nasıl oynarız?** Damımız var ama arkasında onu destekleyen vale ve onlu yok. Damla başlarsak Batı rua koyup iki büyük kartımızı aynı lövede harcatabilir.

**Neden bu yolu seçiyoruz?** Bu yüzden Güneyden küçük oynar, Batı küçük verirse vale koyarız. Vale kazanırsa ası çekeriz. Rua Batıda tek veya ikiliyse düşer ve damımız üçüncü löveyi alır.

### Örnek 13: Desteksiz vale

**Hedef: 5 löve**

```
      KUZEY
      ADxxx
BATI        DOĞU
      GÜNEY
      Vxx
```

**Nasıl oynarız?** Beş löve istiyoruz. Güneydeki valeyi hemen oynamak cazip görünebilir. Fakat Batı rua ile örterse asımızla valemiz aynı lövede gider, rakibin ara kartı büyür.

**Neden bu yolu seçiyoruz?** Küçük oynayıp Batı küçük verince dam koyarız. Dam kazanırsa ası çekeriz. Rua Batıda ikiliyse düşer. Ardından vale ve Kuzeydeki uzun kartlar beş lövemizi tamamlar.

### Örnek 14: Löve hedefi yönü değiştirir

**Hedef: 3 löve**

```
      KUZEY
      Vx
BATI        DOĞU
      GÜNEY
      ADxx
```

**Nasıl oynarız?** Önce hedefi soralım: Üç löve mi istiyoruz, rakibe el vermeden iki löve mi? Üç löve için Güneyden küçük oynayıp Kuzeydeki valeyi denemeye çalışırız.

**Neden bu yolu seçiyoruz?** Batı rua koyarsa büyük kartlarımız büyür. Vale kazanırsa ası çeker, gerekirse bir löve vererek rengi geliştiririz. Rua Batıda en fazla üç kartlıysa üç löveye ulaşırız. Hedef değişince oyun yolu da değişebilir.

### Örnek 15: Aynı renk, iki ayrı hedef

**Hedef: 4 veya 3 löve**

```
      KUZEY
      RVxx
BATI        DOĞU
      GÜNEY
      Axx
```

**Nasıl oynarız?** Dört löve gerekiyorsa Güneydeki ası çeker, sonra küçük kartı valeye doğru oynarız. Başarı için damın Batıda üçlü, rengin de 3–3 olması gerekir.

**Neden bu yolu seçiyoruz?** Yalnız üç löve gerekiyorsa önce rua ve ası çekeriz. İkili dam hangi tarafta olursa olsun düşer. Sonra valeye doğru oynarız. Daha çok löve aramak yerine kontrata yetecek yolu seçeriz.

### Örnek 16: Uzun renkte tekrarlı empas

**Hedef: 5 löve**

```
      KUZEY
      RVTxx
BATI        DOĞU
      GÜNEY
      Axx
```

**Nasıl oynarız?** Beş löve için uzun rengi çalıştıracağız. Önce Güneydeki ası çekeriz. Sonra küçük oynayıp Batı küçük verirse Kuzeyden vale koyarız.

**Neden bu yolu seçiyoruz?** Vale kazanırsa dam hâlâ dışarıda olabilir. Güneye dönüp onluya doğru yeniden oynarız. Dam Doğuda tek veya Batıda en fazla dört kartlıysa beş löve alabiliriz. Yan renk geçişlerini bunun için saklarız.

### Örnek 17: Onluyu yerinde tutmak

**Hedef: 5 löve**

```
      KUZEY
      AT
BATI        DOĞU
      GÜNEY
      RVxxx
```

**Nasıl oynarız?** Onlu Kuzeyde dururken Güneyden küçük oynarsak Batının kartını görme şansımız olur. Batı küçük verirse onluyu koyarız. Kazanınca ası, ardından ruayı alırız.

**Neden bu yolu seçiyoruz?** Beş löve için dam Batıda üçlü olmalı ve renk 3–3 dağılmalıdır. Kuzeyden onluyu oynamak farklıdır. Doğu damla örterse iki büyük kartımız aynı lövede harcanabilir ve rakibin dokuzlusu büyür.

### Örnek 18: Damın yönüne karar vermek

**Hedef: 3 löve**

```
      KUZEY
      Axx
BATI        DOĞU
      GÜNEY
      DVxx
```

**Nasıl oynarız?** Üç löve için dam ile valenin ayrı ayrı işe yaramasını istiyoruz. Önce ası alır, sonra Kuzeyden Güneydeki dama doğru küçük oynarız. Doğu küçük verirse dam koyarız.

**Neden bu yolu seçiyoruz?** Dam kazanırsa yeniden Kuzeye geçip valeye doğru oynarız. Rua Doğudaysa üç löve geliştiririz. Rakibe el vermeden iki löve gerekiyorsa damla başlayıp ruayı Batıda aramak ayrı bir seçenektir.

### Örnek 19: Onluyla başlayan çift empas

**Hedef: 2 veya 3 löve**

```
      KUZEY
      ADT
BATI        DOĞU
      GÜNEY
      xxx
```

**Nasıl oynarız?** Asımızın yanında dam ve onlu var. Eksik kartlar rua ile vale. Önce Güneyden küçük oynar, Batı küçük verirse onluyu deneriz.

**Neden bu yolu seçiyoruz?** Onlu valeye kaybederse Güneye dönüp dama doğru oynarız. Ruaya kaybederse as ve damımız büyür. İki eksik onör Batıdaysa üç, ayrı rakiplerdeyse iki löve alırız. İkisi Doğudaysa yalnız as kalır.

### Örnek 20: Dokuzlunun katkısı

**Hedef: 2 löve**

```
      KUZEY
      AD9
BATI        DOĞU
      GÜNEY
      xxx
```

**Nasıl oynarız?** Dokuzlu küçük görünebilir ama rakibin büyük kartını çıkarmaya yarar. Güneyden küçük oynar, Batı küçük verirse dokuzluyu koyarız.

**Neden bu yolu seçiyoruz?** Doğu vale veya onluyla alırsa sonraki tur dama doğru oynarız. Batı vale ya da onlu koyarsa damla örteriz. Her tur çıkan kartları izleriz. Hangi kartın büyüdüğünü bilmeden otomatik devam etmeyiz.

### Örnek 21: Dokuzluyla derin empas

**Hedef: 2 löve şansı**

```
      KUZEY
      AV9
BATI        DOĞU
      GÜNEY
      xxx
```

**Nasıl oynarız?** Eksik rua, dam ve onluya karşı dokuzluyu deniyoruz. Güneyden küçük oynar, Batı küçük verirse dokuzlu koyarız. Onlu Batıdaysa Doğu kazanmak için bir onör harcayabilir.

**Neden bu yolu seçiyoruz?** Sonraki tur Güneye dönüp valeye doğru oynarız. Böylece ikinci löve için yeni bir şans yaratırız. Rua ve dam ayrı rakiplerde, onlu Doğudaysa savunma bizi tek lövede tutabilir. Dokuzlu her dağılımda kazandırmaz.

### Örnek 22: Çift taraflı empas

**Hedef: 4 löve**

```
      KUZEY
      RTxx
BATI        DOĞU
      GÜNEY
      AV98
```

**Nasıl oynarız?** Dam eksik ama iki elde de ona karşı kullanılabilecek kartlarımız var. Damı Batıda düşünüyorsak önce ası çeker, sonra Güneyden vale oynarız. Batı küçük verirse yerden küçük veririz.

**Neden bu yolu seçiyoruz?** Damı Doğuda düşünüyorsak önce ruayı çeker, Kuzeyden onlu oynarız. Doğu küçük verirse Güneyden küçük veririz. Yönü konuşma ve görülen kartlarla seçeriz. Olağan dışı 5–0 dağılımında planı yeniden değerlendiririz.

### Örnek 23: Küçük ara kartla löve geliştirmek

**Hedef: 1 löve**

```
      KUZEY
      Dxx
BATI        DOĞU
      GÜNEY
      V9x
```

**Nasıl oynarız?** Bu renkte bir löve bile işimize yarayabilir. Önce Güneyden küçük oynayıp Kuzeydeki damı deneriz. Amaç, rakibin as veya ruasından birini çıkarmaktır.

**Neden bu yolu seçiyoruz?** Dam kaybederse daha sonra Kuzeyden küçük oynarız. Doğu küçük verince Güneyden dokuzlu koyarız. A ile R aynı rakipteyse veya ayrı olup T Doğudaysa bir löve geliştirebiliriz. Dokuzluyu erken harcamayız.

### Örnek 24: Önce ruaya doğru

**Hedef: 2 löve**

```
      KUZEY
      Rxx
BATI        DOĞU
      GÜNEY
      DTx
```

**Nasıl oynarız?** İki löve için önce Güneyden küçük oynayıp Kuzeyden rua koyarız. As çıkarsa ruanın kaybı, Güneydeki kartlarımızı geliştirmek için attığımız ilk adım olur.

**Neden bu yolu seçiyoruz?** Daha sonra Kuzeyden küçük oynar, Doğu küçük verirse onlu koyarız. Vale Doğudaysa iki löve geliştirebiliriz. Doğu ilk tur asını tutmuş da olabilir. Tek bir küçük karttan kesin sonuç çıkarmayız.

### Örnek 25: Uzunluk lövesi

**Hedef: 2 löve şansı**

```
      KUZEY
      RT9x
BATI        DOĞU
      GÜNEY
      xxx
```

**Nasıl oynarız?** Burada ikinci lövemiz küçük bir karttan gelebilir. Önce Güneyden küçük oynar, Batı küçük verirse onluyu koyarız. Doğu dam veya vale ile alırsa sonraki tur dokuzluya doğru oynarız.

**Neden bu yolu seçiyoruz?** Renk 3–3 ve D ile V’ın en az biri Batıdaysa iki löve geliştiririz. Rakiplerin üçer kartı bitince Kuzeyin dördüncü kartı büyür. Yalnız onörleri değil, her tur kaç kart çıktığını da sayarız.

### Örnek 26: Ruadan sonraki karar

**Hedef: 2 löve şansı**

```
      KUZEY
      RDT
BATI        DOĞU
      GÜNEY
      xxx
```

**Nasıl oynarız?** İlk tur Güneyden küçük oynayıp Kuzeyden rua koyarız. Doğu asla alırsa sonraki tur onluya doğru oynar, valenin Batıda olmasını umarız.

**Neden bu yolu seçiyoruz?** Rua kazanırsa karar henüz bitmez. Asın Batıda olduğunu düşünüyorsak ikinci tur dam koyarız. Valenin Batıda olduğunu düşünüyorsak onluyu deneriz. Konuşma ve önceki kartlar bu seçime yardım eder.

### Örnek 27: Dokuz kartla damı düşürmek

**Hedef: 5 löve**

```
      KUZEY
      Rxxx
BATI        DOĞU
      GÜNEY
      AVxxx
```

**Nasıl oynarız?** İki elimizde toplam dokuz kart var. Demek ki rakiplerde yalnız dört kart kaldı. Özel bir bilgi yoksa önce kısa taraftaki ruayı, sonra ası çekeriz.

**Neden bu yolu seçiyoruz?** Amacımız eksik damın bu iki turda düşmesi. Dokuz kartta bu yol genellikle empastan biraz daha iyidir. Ama rakiplerden birinin bu renkte uzun olduğunu biliyorsak kararımızı değiştirebiliriz.

### Örnek 28: Sekiz kartla dama empas

**Hedef: 6 löve**

```
      KUZEY
      ARVTxx
BATI        DOĞU
      GÜNEY
      xx
```

**Nasıl oynarız?** Bu kez toplam sekiz kartımız var. Rakiplerde beş kart kaldığı için damın iki büyük kart çekilince düşmesi daha az olasıdır. Genel planımız dama empastır.

**Neden bu yolu seçiyoruz?** Geçişimiz varsa önce bir büyük onör çekeriz. Sonra Güneyden küçük oynar, Batı küçük verirse vale koyarız. Dam Batıdaysa devamını yakalayabiliriz. Sekizle empas önerisini yeni bilgi yokken kullanırız.

### Örnek 29: Valeye çift taraflı empas

**Hedef: 3 löve**

```
      KUZEY
      R97x
BATI        DOĞU
      GÜNEY
      DT8x
```

**Nasıl oynarız?** As rakiplerde olduğu için bir löveyi vermeyi bekliyoruz. Üç löve için asın yanında valeye de löve kaptırmamaya çalışırız. Empası iki yönde yapma imkânımız var.

**Neden bu yolu seçiyoruz?** V Doğuda düşünülüyorsa önce ruaya doğru, sonra Güneydeki T–8’e doğru oynarız. V Batıda düşünülüyorsa önce dama doğru, sonra Kuzeydeki 9–7’ye doğru gideriz. Yönü eldeki bilgilere göre seçeriz.

### Örnek 30: Valeyi korumak

**Hedef: 4 löve şansı**

```
      KUZEY
      RTxxx
BATI        DOĞU
      GÜNEY
      Vxx
```

**Nasıl oynarız?** Güneydeki vale yalnız. Valeyle başlarsak Batı dam koyarak onu örtebilir. Bu yüzden küçük oynar, Batı küçük verirse Kuzeyden onlu koyarız.

**Neden bu yolu seçiyoruz?** Dam Batıda ikili veya üçlüyse dört löve geliştirebiliriz. Amacımız valeyi damla aynı lövede harcamamaktır. Önce rakibin onörlerini çıkarır, sonra uzun kartlarımızın büyümesini bekleriz.

### Örnek 31: Aynı elde iki oyun yolu

**Hedef: 3 löve şansı**

```
      KUZEY
      ATxx
BATI        DOĞU
      GÜNEY
      Vxxx
```

**Nasıl oynarız?** Eksik rua ile damı nasıl yakalayacağımızı düşünelim. Batıda üçlü onör bekliyorsak Kuzeyden valeye doğru küçük oynarız. Sonra ası çekip Doğunun ikili onörünü düşürmeyi planlarız.

**Neden bu yolu seçiyoruz?** Batıda ikili onör bekliyorsak Güneyden onluya doğru küçük oynarız. Ardından asla Batının kalan onörünü toplamayı amaçlarız. Aynı kartlarla farklı oyun yolları seçebiliriz. Kararı dağılım bilgisi belirler.

---

## Dağılım olasılıkları

| Rakiplerdeki kart sayısı | Dağılım | Yaklaşık olasılık |
|:---:|---|---|
| 7 kart | 4–3 · 5–2 | %62 · %31 |
| 6 kart | 4–2 · 3–3 | %48 · %36 |
| 5 kart | 3–2 · 4–1 | %68 · %28 |
| 4 kart | 3–1 · 2–2 | %50 · %41 |
| 3 kart | 2–1 | %78 |
| 2 kart | 1–1 | %52 |

> Bunlar ön bilgi yokken kullanılan yaklaşık oranlardır.

---

## Oyun planımızı kontrol edelim

- Kaç löve gerekiyor? Hangi onörler eksik?
- Onörle başlamak için yeterli ara kartımız var mı?
- Empası tekrar etmek için doğru ele dönebiliyor muyuz?
- Rakip renge uymayınca planımız nasıl değişiyor?
- Sekiz ve dokuz kart önerilerini yeni bilgiye göre değerlendiririz.

---

*Kaynak: `0c-Bric_Atolyesi_Renk_Oynama_Teknikleri.pdf` (38 slayt)*
