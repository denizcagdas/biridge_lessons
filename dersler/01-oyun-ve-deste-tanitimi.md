# Brice Başlangıç: Oyun ve Deste Tanıtımı

> Briç masasını, kartları ve oyunun temel akışını tanıyalım.
>
> *Ankara Briç Spor Kulübü*

---

## İçindekiler

1. [Briç nedir?](#briç-nedir)
2. [Masa düzeni](#masa-düzeni)
3. [Deste](#deste)
4. [Kartların dağıtılması](#kartların-dağıtılması)
5. [Oyun akışı](#oyun-akışı)
6. [Kart oyunu](#kart-oyunu)
7. [Roller](#roller)
8. [Deklarasyon](#deklarasyon)
9. [Özet](#özet)

---

## Briç nedir?

### Dört kişi, iki ortaklık, tek ortak hedef

Şans aynı elde kalır; farkı ortaklık kararı ve kart oyunu yaratır.

| 4 | 2 | 52 | 13 |
|:---:|:---:|:---:|:---:|
| **Oyuncu** | **Ortaklık** | **Kart** | **Löve** |

Briç, ortağınızla konuşmadan bilgi paylaşmayı ve birlikte doğru kararı vermeyi öğreten bir strateji oyunudur.

---

## Masa düzeni

### Yönler ve ortaklıklar

```
              KUZEY
                │
   BATI ────────┼──────── DOĞU
                │
              GÜNEY
```

- **Kuzey–Güney** bir ortaklıktır.
- **Doğu–Batı** diğer ortaklıktır.

---

## Deste

### 52 kart, 4 renk

| Sembol | Renk | Briç adı | Grup |
|:---:|---|---|---|
| ♠ | Maça | **Pik** | Majör |
| ♥ | Kupa | **Kör** | Majör |
| ♦ | Karo | **Karo** | Minör |
| ♣ | Sinek | **Trefl** | Minör |

- Her renkte **13 kart** vardır.
- Pik ve kör **majör** renkler, karo ve trefl **minör** renklerdir.

### Kartların büyüklük sırası

**BÜYÜK** → `A K Q J 10 9 8 7 6 5 4 3 2` → **KÜÇÜK**

| Onör kartlar | Markalar |
|---|---|
| A • K • Q • J | 10'dan 2'ye |

**Türkçe kullanım:** As (A) • Rua (R) • Dam (D) • Vale (V)

---

## Kartların dağıtılması

### Kartlar nasıl dağıtılır?

| Kuzey | Doğu | Güney | Batı |
|:---:|:---:|:---:|:---:|
| 13 kart | 13 kart | 13 kart | 13 kart |

**52 kart → saat yönünde → herkesin elinde 13 kart**

---

## Oyun akışı

### Oyunun iki ana aşaması

1. **Deklarasyon** — Hangi kontratın oynanacağını belirleriz.
2. **Kart oyunu** — Ofans kontratı yapmaya, defans engellemeye çalışır.

> Deklarasyon biter → ilk kart oynanır → kart oyunu başlar

---

## Kart oyunu

### Löve nedir?

```
              ♦3
              (N)
   ♦7  (W)          (E)  ♦K
   ↑                    
   İlk oynanan kart
              (S)
              ♦A
```

- 4 oyuncunun oynadığı 4 kart = **1 löve**
- Toplam **13 löve**
- İstenilen renkteki en büyük kart löveyi kazanır.

### Mini karar: Doğu hangi kartı oynamalı?

Löveyi Güney ♦7 ile başlatıyor. Batı ♦K, Kuzey ♦3 oynuyor.

```
              ♦3
   ♦K                     ?
              ♦7
```

**Doğunun elinde:** ♦4 · ♠A · ♣2

<details>
<summary>Cevabı göster</summary>

**CEVAP: ♦4**

Çünkü elinde istenilen renkten karo vardır. Renge uymak zorunludur.

</details>

### Koz nedir ve ne işe yarar?

- Deklarasyon sırasında 4 renkten biri özel bir renk olarak atanabilir.
- Atanan renk **koz** olur.
- Koz renginin gücü, istenilen renk kalmadığında küçük bir koz bile vererek löveyi kazanabilmesinden gelir.
- İstenilen renk elinizde yoksa, koz oynayarak löveyi kazanabilirsiniz.

**Koz kuralları:**

- Kozlamak bir haktır; zorunlu değildir.
- İki oyuncu kozlarsa daha büyük koz löveyi kazanır.
- Koz çıkmadan koz oynanabilir.
- Koz büyütmek zorunlu değildir.

### Temel kural: Renge uymak zorunludur

Karar ağacı: Önce elinizde istenilen renk var mı diye bakın.

```
            İstenilen renk elimde var mı?
                  /              \
               EVET              HAYIR
                 |                  |
     O renkten bir kart oyna   Kozlayabilir veya defos edebilirsin
```

> Bir sonraki löveyi, önceki löveyi kazanan başlatır.

### Defos nedir?

İstenilen renk elinizde yok → başka bir renk oynarsınız → **DEFOS**

- Defos kartı löveyi kazanmaz.
- Genellikle işimize yaramayan bir kartı seçeriz.

### Koz ve defos: Renge uyamıyorsanız iki seçeneğiniz vardır

Koz, diğer renkleri geçebilir. Defos ise löveyi kazanmaz.

| ♠ Kozla | ♦ Defos et |
|---|---|
| Koz renginden kart oynarsınız. | Başka bir renkten kart atarsınız. |
| Küçük bir koz bile löveyi kazanabilir. | Genellikle işinize yaramayan kart seçilir. |

> **Önemli:** Kozlamak bir haktır, zorunluluk değildir.

### Uygulama: Koz ♠ ise löveyi kim kazanır?

Güney ♦3 başlıyor; Batı ♦7, Kuzey ♦A, Doğu ♠2 oynuyor.

| Güney | Batı | Kuzey | Doğu |
|:---:|:---:|:---:|:---:|
| ♦3 | ♦7 | ♦A | ♠2 |

<details>
<summary>Cevabı göster</summary>

**KAZANAN: DOĞU ♠2**

Doğunun karosu olmadığı için koz oynayabilir. Koz, istenilen renkteki ası bile geçer.

</details>

---

## Roller

### Kart oyunundaki roller

| Rol | Açıklama |
|---|---|
| **Deklaran** | Kontratı oynayan ekibin, kontrat rengini ilk söyleyen oyuncusu |
| **Atakçı** | Deklaranın solundaki rakip oyuncu; ilk kartı oynar |
| **Yer (Dummy)** | Deklaranın ortağı; ataktan sonra kartlarını masaya açar. Bu kartları deklaran yönetir |
| **Defans** | Kontratın yapılmasını engellemeye çalışan rakip ekip |

### Örnek: kontrat 4♥

```
                 N
              ATAKÇI

   W                        E
DEKLARAN                   YER

                 S
              DEFANS
```

| Ofans: Doğu – Batı | Defans: Kuzey – Güney |
|---|---|
| 4♥ için hedef: **10 löve** | Defansın batırma hedefi: **4 löve** |

---

## Deklarasyon

### Ortaklığın kodlanmış konuşması

Amaç, kart oyununun hedefini ve varsa koz rengini belirlemektir.

**Bir teklif = SEVİYE + CİNS** (Örnek: 1♥)

| Söz | Anlamı |
|---|---|
| Teklif | 1♣ … 7NT |
| Pas | Şimdilik teklif yok |
| Kontur | X |
| Sürkontur | XX |

### Pas ne demektir?

> **PASS** — "Şu an için söylemek istediğim bir şey yok."

- Pas geçmek, yükseltme yapmak zorunda olmadığınız anlamına gelir.
- Herkes ilk turda pas geçerse kart oyununa geçilmez.

### Teklif anatomisi: Seviye + cins = hedef

Seviye, 6 taban lövenin üzerine kaç löve taahhüt edildiğini söyler.

**1** (seviye) **+ ♥** (cins) **= 7 löve** (hedef)

> **Formül:** Seviye + 6 = hedef löve

### Cins sırası: Aynı seviyede hangi teklif daha büyüktür?

Deklarasyonda sıralama:

**EN YÜKSEK** → `NT > ♠ > ♥ > ♦ > ♣` → **EN DÜŞÜK**

### Kontrat: Son teklif nasıl kesinleşir?

Son tekliften sonra üç oyuncu sırayla pas geçerse deklarasyon biter.

**1NT → PAS → PAS → PAS**

> **SON TEKLİF = KONTRAT = 1NT**

---

## Özet

### Bugün ne öğrendik?

- [x] 4 oyuncu, 2 ortaklık
- [x] 52 kart, 4 renk, 13'er kart
- [x] Löve ve renge uyma kuralı
- [x] Koz ve defos
- [x] NT / SA ve cins sırası
- [x] Yükseltme, pas ve kontrat
- [x] Deklaran, atakçı, yer ve defans

---

*Kaynak: `01-Bric_Atolyesi_Modern_Oyun_Tanitimi.pdf` (22 slayt)*
