# Genel Konuşma Akışı

> Ders 01–09'da öğrenilen anlaşmaların tek sayfalık özeti. Her bölümün sonunda hangi dersten geldiği yazılıdır.
>
> **Kısaltmalar:** OP = Onör Puanı · UP = Uzunluk Puanı · TP = Toplam Puan · M = majör (♥/♠) · m = minör (♣/♦) · `*` = yapay konuşma

---

## İçindekiler

0. [Adım 0 — Elini değerlendir](#adım-0--elini-değerlendir)
1. [Adım 1 — Açış](#adım-1--açış)
2. [Adım 2a — 1NT açışından sonra](#adım-2a--1nt-açışından-sonra)
3. [Adım 2b — 2NT açışından sonra](#adım-2b--2nt-açışından-sonra)
4. [Adım 2c — 1♥ / 1♠ açışından sonra](#adım-2c--1--1-açışından-sonra)
5. [Adım 2d — 1♣ / 1♦ açışından sonra](#adım-2d--1--1-açışından-sonra)
6. [Adım 3 — Hedef kontrat](#adım-3--hedef-kontrat)
7. [Henüz işlenmeyen konular](#henüz-işlenmeyen-konular)

---

## Adım 0 — Elini değerlendir

```mermaid
flowchart LR
    A["Onörleri say<br/>A=4 · R=3 · D=2 · V=1"] --> B["Renk kalitesi<br/>Kaliteli 5+ renkte<br/>5. karttan itibaren +1 UP"]
    B --> C["TP = OP + UP"]
    C --> D["Dağılımı tanımla"]
    D --> E["Dengeli<br/>4333 · 4432 · 5332"]
    D --> F["Yarı dengeli (melez)<br/>5422 · 6322"]
    D --> G["Dengesiz<br/>tek / iki / üç renkli"]
```

- **Kaliteli renk:** 5+ kart ve A, R, D'den en az 2'si **veya** A, R, D, V, T'den en az 3'ü.
- İlk değerlendirmede **kısalık puanı = 0**.

*Kaynak: Ders 02*

---

## Adım 1 — Açış

Sırayla kontrol et; ilk uyan açışı yap.

```mermaid
flowchart TD
    S(["İlk konuşma sende"]) --> Q1{"23+ TP ve<br/>en az 20 OP?"}
    Q1 -- Evet --> A1["2♣*<br/>çok güçlü, herhangi bir dağılım"]
    Q1 -- Hayır --> Q2{"Dengeli el?"}
    Q2 -- "15–17 OP<br/>5+ majör yok" --> A2["1NT"]
    Q2 -- "20–22 OP" --> A3["2NT<br/>5332 ise 5'li majör olabilir"]
    Q2 -- "Hayır / aralık dışı" --> Q3{"12–22 TP<br/>en az 10 OP?"}
    Q3 -- Evet --> Q4{"5+ majör var mı?"}
    Q4 -- Evet --> A4["1♥ veya 1♠"]
    Q4 -- Hayır --> A5["1♣ veya 1♦<br/>en az 3 kart"]
    Q3 -- Hayır --> Q5{"6–9 OP ve<br/>kaliteli 6+ kart?<br/>yanında onörlü 4+ majör yok"}
    Q5 -- Evet --> A6["Zayıf açış"]
    Q5 -- Hayır --> A7["PAS"]
```

**Renk seçimi (eşitlik yasası):**

| Durum | Açılan renk |
|---|---|
| Majör + minör | Majör önce |
| 3–3 eşitlik | Ucuz renk |
| 4–4 ve daha uzun | Pahalı renk |

- 1NT için 5422 / 6322 yalnızca onörler kısa renklerdeyse uygundur.
- 1♦ genellikle 4+ karttır; yalnızca 4♠–4♥–3♦–2♣ dağılımında 3 kart olabilir. 1♣ sıklıkla 3 kart olabilir.

**Zayıf açış seviyesi:**

| Uzun renk | Seviye |
|---|---|
| 6 kart | 2 seviyesi (2♣* hariç) |
| 7 kart | 3 seviyesi |
| 8+ ♥ / ♠ | 4 seviyesi |
| 8+ ♣ / ♦ | 3 veya 5 seviyesi |

*Kaynak: Ders 04*

---

## Adım 2a — 1NT açışından sonra

Açıcı limit (15–17) olduğu için **kaptan cevapçıdır**. Önce majör uzunluğuna, sonra puana bak.

```mermaid
flowchart TD
    S(["Ortak 1NT açtı"]) --> Q{"Majör uzunluğun?"}
    Q -- "4+ majör yok" --> N{"Puan?"}
    N -- "0–7" --> N1["PAS"]
    N -- "8–9" --> N2["2NT davet<br/>açıcı: 15 → Pas · 16–17 → 3NT"]
    N -- "10–14" --> N3["3NT"]
    Q -- "4'lü majör<br/>8+ puan" --> ST["2♣* Stayman"]
    Q -- "5+ majör" --> JT["Jacoby Transfer<br/>2♦ → ♥ · 2♥ → ♠"]
    Q -- "6+ majör<br/>zon gücü" --> TX["Texas Transfer<br/>4♦ → 4♥ · 4♥ → 4♠"]
    Q -- "5-4 majör" --> F54["Aşağıdaki 5-4 tablosu"]
    Q -- "5-5 majör" --> F55["Aşağıdaki 5-5 tablosu"]
```

**Stayman (1NT — 2♣*):** açıcı 2♦ = 4'lü majör yok · 2♥ = 4 kör (4 pik olabilir) · 2♠ = 4 pik, 4 kör yok.

| Cevapçının gücü | Fit bulundu | Fit yok |
|---|---|---|
| 8–9 (davet) | 3♥ / 3♠ | 2NT |
| 10–14 (zon) | 4♥ / 4♠ | 3NT (2♥'den sonra 3NT dolaylı olarak 4 pik vaat eder) |

**Jacoby sonrası cevapçının ikinci konuşması:**

| Puan | 5'li majör | 6'lı majör |
|---|---|---|
| 0–7 | Pas | Pas |
| 8–9 | 2NT | 3M (davet) |
| 10–14 | 3NT (açıcı 3+ kartla 4M seçer) | Texas ile doğrudan 4M |

**5-4 ve 5-5 majör elleri:**

| | 0–7 (zayıf) | 8–9 (davet) | 10+ (zon) |
|---|---|---|---|
| **5-4** | 5'liye transfer, pas | Stayman; 2♦ gelirse 5'li majörü 2 seviyesinde söyle | Stayman; 2♦ gelirse **Smolen**: 3 seviyesinde **4'lü** majörü söyle |
| **5-5** | Birine transfer, pas | 1NT–2♦–2♥–2♠ | 1NT–2♥–2♠–3♥ |

*Kaynak: Ders 05, 06*

---

## Adım 2b — 2NT açışından sonra

Açıcı 20–22 gösterdiği için eşikler düşer: **zon için 4+ puan yeter.**

```mermaid
flowchart TD
    S(["Ortak 2NT açtı"]) --> Q{"Majör uzunluğun?"}
    Q -- "4+ majör yok" --> N{"Puan?"}
    N -- "0–3" --> N1["PAS"]
    N -- "4–9" --> N2["3NT"]
    Q -- "4'lü majör<br/>4+ puan" --> ST["3♣* Stayman<br/>3♦ / 3♥ / 3♠"]
    Q -- "5+ majör" --> JT["Jacoby: 3♦ → ♥ · 3♥ → ♠<br/>sonra 0–3 Pas · 4–9 3NT"]
    Q -- "6+ majör<br/>4+ puan" --> TX["Texas: 4♦ → 4♥ · 4♥ → 4♠"]
    Q -- "5-4 majör<br/>4+ puan" --> SM["Stayman, sonra Smolen"]
    Q -- "5-5 majör<br/>4+ puan" --> F55["2NT–3♦–3♥–3♠"]
```

*Kaynak: Ders 05, 06*

---

## Adım 2c — 1♥ / 1♠ açışından sonra

**Önce ortağın majörüne desteğini say.** 0–5 puanla genel olarak pas.

```mermaid
flowchart TD
    S(["Ortak 1♥ / 1♠ açtı"]) --> D{"Kaç kart destek?"}
    D -- "3 kart" --> T3{"Puan?"}
    T3 -- "6–10" --> T3a["2M · Basit fit"]
    T3 -- "11–12" --> T3b["Ters Majör<br/>1♥–2♠ · 1♠–3♥"]
    T3 -- "13–15" --> T3c["Önce 2♣ (veya kaliteli 5'li ile 2♦)<br/>sonra 4M"]
    T3 -- "16+" --> T3d["Önce 2♣ / 2♦<br/>sonra 3M (zona forsing)"]
    D -- "4 kart" --> T4{"Puan / dağılım?"}
    T4 -- "3–5" --> T4a["3M · Blokatif"]
    T4 -- "6–9" --> T4b["3♣ · Küçük Bergen"]
    T4 -- "10–12 dengeli" --> T4c["3♦ · Büyük Bergen"]
    T4 -- "10–12 OP<br/>tek / şikan" --> T4d["Splinter<br/>kısa renge çift sıçrama"]
    D -- "5+ kart<br/>3–5 puan" --> T5["4M · Gambling"]
    D -- "Fit yok" --> NF["Aşağıdaki 'fit yoksa' tablosu"]
```

**Splinter:** 1♥ üzerine 3♠ / 4♣ / 4♦ · 1♠ üzerine 4♣ / 4♦ / 4♥ — söylenen renk kısalıktır.

**Açıcının devamı:**

| Cevap | Açıcı |
|---|---|
| 2M (basit fit) | Pas, davet veya doğrudan zon |
| Ters Majör / Büyük Bergen (davet) | Reddederse 3M, kabul ederse 4M |
| Küçük Bergen 3♣ | Minimumsa 3M, yeterliyse 4M |
| Splinter | Şlemle ilgilenmiyorsa 4M |

*Kaynak: Ders 07, 08*

---

## Adım 2d — 1♣ / 1♦ açışından sonra

**Önce 4'lü majör göstermeyi ara**, sonra minör fit, en son NT.

```mermaid
flowchart TD
    S(["Ortak 1♣ / 1♦ açtı"]) --> M{"Bir seviyesinde<br/>gösterilecek 4+ majör?"}
    M -- Evet --> M1["1♥ / 1♠<br/>6+ puan, üst sınır açık"]
    M -- Hayır --> F{"Minör desteği?"}
    F -- "1♣ üzerine 5+ trefl<br/>1♦ üzerine uygun karo" --> P{"Puan?"}
    P -- "13+" --> P1["Inverted<br/>1♣–2♣ (5+ trefl)<br/>1♦–2♦ (4+ karo)"]
    P -- "11–12" --> P2["Ters-minör<br/>1♣–2♦ (5+ trefl)<br/>1♦–3♣ (5+ karo)"]
    P -- "6–9" --> P3["Basit fit<br/>1♣–3♣ · 1♦–3♦ (5+ kart)"]
    F -- "Uygun fit yok" --> N{"Puan / dağılım?"}
    N -- "6–10" --> N1["1NT"]
    N -- "11–12 dengeli" --> N2["2NT davet"]
    N -- "13–15 dengeli" --> N3["3NT"]
    N -- "16+ dengeli" --> N4["Yeni renkle başla<br/>(üst sınır açık)"]
```

- 10 puanlık ellerde fit kalitesine ve onörlerin yerine bak: zayıfsa basit fit (6–9), iyiyse ters-minör (11–12).

**Fitten sonra (her iki minörde de):** önce kısa renk, sonra durdurucu ve kontrat kararı.

```mermaid
flowchart LR
    A["Açıcı yeni renk söyledi<br/>= o renk kısa, zon gücü"] --> B{"Cevapçının da<br/>başka kısa rengi var mı?"}
    B -- Evet --> B1["3NT'yi geçmeden onu söyle"]
    B -- Hayır --> C{"Ortağın kısa rengini<br/>durdurabiliyor musun?"}
    C -- Evet --> C1["3NT"]
    C -- Hayır --> C2["Ortak minöre dön"]
```

| Önce | Açıcının 2NT'si |
|---|---|
| Inverted (1m–2m) | Dengeli 12–14 puan |
| Ters-minör | Daveti kabul ediyorum, elim dengeli |

*Kaynak: Ders 07, 09*

### Fit yoksa — majör ve minör açışlarına ortak cevaplar

| Cevap | Şart |
|---|---|
| 1 seviyesinde yeni renk | 6+ puan, 4+ kart, üst sınır açık. 4-4'te ucuz, 5-5'te pahalı renk önce |
| 2 seviyesinde yeni renk (sıçramasız) | 11+ puan, 4+ kart · 1♠–2♥ için 5+ kör · kaliteli 6+ renkle 9+ puan yeter |
| Doğal zayıf sıçrama | 6–9 puan · 6 kartla 2, 7 kartla 3 seviyesi |
| 1NT | 6–10 puan · majör açışında 3 kart destek yok · 1♣ üzerine dengeli; 1♦ ve majör açışları üzerine dengesiz de olabilir |
| 2NT | 11–12 puan, dengeli |
| 3NT | 13–15 puan, dengeli |

*Kaynak: Ders 07*

---

## Adım 3 — Hedef kontrat

İki elin toplam puanı ve fit birlikte kontratı belirler.

```mermaid
flowchart TD
    S(["Toplam puan?"]) --> P1["18–24 · Part-skor"]
    S --> P2["25–31 · Zon"]
    S --> P3["32–35 · Şlem"]
    S --> P4["36–40 · Grand-şlem"]
    P1 --> P1a["8+ ortak renk → 2 seviyesi<br/>yoksa 1NT"]
    P2 --> P2a["8+ ♥/♠ → 4♥ / 4♠<br/>yoksa 3NT (minör fitte de çoğu zaman 3NT)"]
    P3 --> P3a["8+ ortak renk → 6 seviyesi<br/>yoksa 6NT"]
    P4 --> P4a["8+ ortak renk → 7 seviyesi<br/>yoksa 7NT"]
```

> **Önce toplam güç, sonra fit.**

*Kaynak: Ders 03*

---

## Henüz işlenmeyen konular

Şu ana kadarki derslerde aşağıdakiler anlatılmadı; akışa ders geldikçe eklenecek:

- 2♣* açışına cevaplar ve devamı
- Zayıf açışlara cevaplar
- Açıcının 1 renk açışından sonraki ikinci konuşması (rebid)
- Rakip konuşmaya girdiğinde (müdahale) yapılacaklar
- Şlem araştırması (as sorma vb.)
