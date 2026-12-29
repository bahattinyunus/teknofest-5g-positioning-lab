> *“İnsan bu dünyaya ilim ve dua vasıtasıyla tekemmül etmek için gelmiştir.”*  
> — **Bediüzzaman Said Nursî**

<!-- TEKNOFEST-README-HEADER: v1 -->
<a id="ust"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/banner-light.svg" />
  <img alt="Teknofest 5g Positioning Lab banner" src="./docs/assets/banner-dark.svg" width="100%" />
</picture>

<h1>Teknofest 5g Positioning Lab</h1>

<p><strong>TEKNOFEST 2026 için geliştirilen açık mühendislik projesi.</strong></p>

<p>
  <img src="https://img.shields.io/badge/TEKNOFEST-2026-E30A17?style=for-the-badge&logo=rocket&logoColor=white" alt="TEKNOFEST 2026" />
  <img src="https://img.shields.io/badge/README-TECHNICAL-0B192C?style=for-the-badge" alt="Technical README" />
  <a href="https://github.com/bahattinyunus/teknofest-5g-positioning-lab/commits/main"><img src="https://img.shields.io/github/last-commit/bahattinyunus/teknofest-5g-positioning-lab?style=for-the-badge&color=06B6D4&label=SON%20COMMIT" alt="Son commit" /></a>
</p>

<p>
  <a href="#proje-ozeti"><strong>Özet</strong></a> •
  <a href="#mimari-ve-teknik-kapsam"><strong>Mimari</strong></a> •
  <a href="#dogrulama-ve-metrikler"><strong>Metrikler</strong></a> •
  <a href="#kurulum-ve-calistirma"><strong>Kurulum</strong></a> •
  <a href="#guvenli-kullanim"><strong>Güvenlik</strong></a>
</p>

</div>

---

<a id="proje-ozeti"></a>
## Proje Özeti

> [!IMPORTANT]
> **Yarışma bağlamı:** TEKNOFEST 2026
> **Depo:** [`bahattinyunus/teknofest-5g-positioning-lab`](https://github.com/bahattinyunus/teknofest-5g-positioning-lab)
> **Kapsam:** Bu README, teknik hakemin ilk incelemesinde projenin amacı, çalıştırılabilirliği ve doğrulama durumunu hızlıca değerlendirebilmesi için standardize edilmiştir.

﻿<!-- TEKNOFEST-REPOSITORY-NAME:START -->.

> **Kaynak içerik:** Aşağıdaki özgün dokümantasyon, proje ayrıntılarının asıl kaynağıdır. Bu üst bölüm yalnızca ortak TEKNOFEST sunum standardını sağlar; proje metrikleri ve iddiaları mevcut içerikteki kanıtlarla birlikte değerlendirilmelidir.

<a id="mimari-ve-teknik-kapsam"></a>
## Mimari ve Teknik Kapsam

Bu depodaki modüller, çalışma akışları ve sistem sınırları için aşağıdaki özgün README bölümlerine bakın. Yeni teknik iddialar eklenmemiş; proje sahibinin mevcut dokümantasyonu korunmuştur.

```mermaid
flowchart LR
    A[Veri / Sensör / Girdi] --> B[İşleme ve Karar Katmanı]
    B --> C[Çıktı / Kontrol / Görselleştirme]
    C --> D[Loglama ve Doğrulama]
    D -. geri besleme .-> B
    classDef input fill:#0B192C,stroke:#06B6D4,color:#F8FAFC
    classDef core fill:#1E293B,stroke:#E30A17,color:#F8FAFC
    classDef output fill:#0F172A,stroke:#10B981,color:#F8FAFC
    class A input
    class B core
    class C,D output
```

<a id="dogrulama-ve-metrikler"></a>
## Doğrulama ve Metrikler

> [!NOTE]
> Metrik değerleri, test koşulları veya saha sonuçları bu otomatik üst bölümde uydurulmamıştır. Projeye özgü ölçümler aşağıdaki özgün dokümantasyonda mevcutsa oradan alınmalıdır; yoksa gerçek test sonuçlarıyla güncellenmelidir.

| Kontrol alanı | Beklenen kanıt | Durum |
| :--- | :--- | :---: |
| Kurulum | Bağımlılıklar ve çalıştırma komutu | README aşağıda |
| Test / simülasyon | Tekrarlanabilir test veya demo adımı | Projeye göre |
| Performans | Donanım, veri seti ve ölçüm yöntemiyle birlikte metrik | Projeye göre |
| Güvenilirlik | Hata senaryosu, log ve geri kazanım davranışı | Projeye göre |

<a id="kurulum-ve-calistirma"></a>
## Kurulum ve Çalıştırma

Projenin gerçek kurulum, kullanım ve test komutları özgün README içeriğinde aşağıda korunmuştur. Donanım veya hareketli aktüatör içeren projelerde ilk denemeleri simülasyon, kuru çalışma veya güvenli test düzeneğinde yapın.

<a id="guvenli-kullanim"></a>
## Güvenli Kullanım

> [!WARNING]
> Uçuş, roket, sualtı, otonom araç, yüksek gerilim, tıbbi veya siber güvenlik bağlamındaki bileşenleri yalnızca yetkili ekip, uygun test ortamı ve ilgili mevzuata uygun prosedürlerle çalıştırın. Gerçek sistemde denemeden önce simülasyon/kuru çalışma ve geri dönüş planı kullanın.

---

﻿<!-- TEKNOFEST-REPOSITORY-NAME:START -->
> **Canonical repository:** `teknofest-5g-konumlandirma-iz`
<!-- TEKNOFEST-REPOSITORY-NAME:END -->

瀼愠楬湧∽散瑮牥㸢 㰠⁡牨晥∽瑨灴㩳⼯睷⹷整湫景獥⹴牯⽧㸢 †㰠浩⁧牳㵣栢瑴獰⼺椯杭献楨汥獤椮⽯慢杤⽥䕔之䙏卅彔剐䩏䍅ⵔ剁呁䑟乙䵁䍉ⵓ䈰䐳ㄹ猿祴敬昽牯琭敨戭摡敧•污㵴吢䭅低䕆呓倠潲敪瑣戠⁹牁瑡䐠湹浡捩≳⼠ਾ†⼼㹡㰊瀯ਾ붿뿯⎽ 㴀뿯붿뿯₽吀攀欀渀漀昀攀猀琀 㔀䜀 䬀漀渀甀洀氀愀渀搀㄀爁洀愀ഀ਀ഀ਀嬀℀嬀倀礀琀栀漀渀 嘀攀爀猀椀漀渀崀⠀栀琀琀瀀猀㨀⼀⼀椀洀最⸀猀栀椀攀氀搀猀⸀椀漀⼀戀愀搀最攀⼀瀀礀琀栀漀渀ⴀ㌀⸀㠀─㈀䈀ⴀ戀氀甀攀⤀崀⠀栀琀琀瀀猀㨀⼀⼀眀眀眀⸀瀀礀琀栀漀渀⸀漀爀最⼀搀漀眀渀氀漀愀搀猀⼀⤀ഀ਀嬀℀嬀䰀椀挀攀渀猀攀崀⠀栀琀琀瀀猀㨀⼀⼀椀洀最⸀猀栀椀攀氀搀猀⸀椀漀⼀戀愀搀最攀⼀氀椀挀攀渀猀攀ⴀ䴀䤀吀ⴀ最爀攀攀渀⤀崀⠀䰀䤀䌀䔀一匀䔀⤀ഀ਀嬀℀嬀匀琀愀琀甀猀崀⠀栀琀琀瀀猀㨀⼀⼀椀洀最⸀猀栀椀攀氀搀猀⸀椀漀⼀戀愀搀最攀⼀猀琀愀琀甀猀ⴀ愀挀琀椀瘀攀ⴀ猀甀挀挀攀猀猀⤀崀⠀栀琀琀瀀猀㨀⼀⼀最椀琀栀甀戀⸀挀漀洀⼀戀愀栀愀琀琀椀渀礀甀渀甀猀⼀琀攀欀渀漀昀攀猀琀开㔀最开欀漀渀甀洀氀愀渀搀椀爀洀愀⤀ഀ਀ഀ਀⨀⨀吀攀欀渀漀昀攀猀琀 ㈀　㈀㔀 ⴀ 㔀䜀⼀㘀䜀 䠀愀戀攀爀氀攀开洁攀 吀攀欀渀漀氀漀樀椀氀攀爀椀 夀愀爀㄀弁洁愀猀㄀⨁⨀ 椀붿椀渀 最攀氀椀开琁椀爀椀氀洀椀开Ⰱ 礀붿欀猀攀欀 栀愀猀猀愀猀椀礀攀琀氀椀 欀漀渀甀洀氀愀渀搀㄀爁洀愀 愀氀最漀爀椀琀洀愀氀愀爀㄀ 瘀攀 猀椀洀붿氀愀猀礀漀渀 欀붿琀붿瀀栀愀渀攀猀椀⸀ഀ਀ഀ਀㸀 ∀䜀攀氀攀挀攀ἀ椁 琀愀栀洀椀渀 攀琀洀攀渀椀渀 攀渀 椀礀椀 礀漀氀甀Ⰰ 漀渀甀 椀渀开愁 攀琀洀攀欀琀椀爀⸀∀ഀ਀ഀ਀⌀⌀ 㴀胘뿯₽一攀搀椀爀㼀ഀ਀ഀ਀䈀甀 瀀爀漀樀攀Ⰰ 㔀䜀 瘀攀 붿琀攀猀椀 愀ἀ氁愀爀搀愀 欀甀氀氀愀渀㄀持㄀ 攀欀椀瀀洀愀渀氀愀爀㄀渁㄀渁 ⠀唀䔀⤀ 欀漀渀甀洀氀愀爀㄀渁㄀ 礀붿欀猀攀欀 搀漀ἀ爁甀氀甀欀氀愀 戀攀氀椀爀氀攀洀攀欀 椀붿椀渀 붿攀开椁琀氀椀 愀氀最漀爀椀琀洀愀氀愀爀 猀甀渀愀爀⸀ ⨀⨀刀匀匀䤀⨀⨀ ⠀刀攀挀攀椀瘀攀搀 匀椀最渀愀氀 匀琀爀攀渀最琀栀 䤀渀搀椀挀愀琀漀爀⤀Ⰰ ⨀⨀吀漀䄀⨀⨀ ⠀吀椀洀攀 漀昀 䄀爀爀椀瘀愀氀⤀ 瘀攀 ⨀⨀䄀漀䄀⨀⨀ ⠀䄀渀最氀攀 漀昀 䄀爀爀椀瘀愀氀⤀ 最椀戀椀 琀攀洀攀氀 琀攀欀渀椀欀氀攀爀椀 猀椀洀붿氀攀 攀搀攀爀 瘀攀 最붿爀猀攀氀氀攀开琁椀爀椀爀⸀ഀ਀ഀ਀⌀⌀ ⠀‧붿稀攀氀氀椀欀氀攀爀ഀ਀ഀ਀ⴀ ⨀⨀붿漀欀氀甀 䄀氀最漀爀椀琀洀愀 䐀攀猀琀攀ἀ椁㨀⨀⨀ഀ਀  ⴀ 㴀뿯붿뿯₽⨀⨀刀匀匀䤀 吀愀戀愀渀氀㄀㨁⨀⨀ 䰀漀最ⴀ一漀爀洀愀氀 䜀붿氀最攀氀攀洀攀 ⠀匀栀愀搀漀眀椀渀最⤀ 洀漀搀攀氀椀 椀氀攀 洀攀猀愀昀攀 琀愀栀洀椀渀椀⸀ഀ਀  ⴀ 붿༣뿯₽⨀⨀吀漀䄀 ⠀吀椀洀攀 漀昀 䄀爀爀椀瘀愀氀⤀㨀⨀⨀ 匀椀渀礀愀氀 瘀愀爀㄀弁 猀붿爀攀猀椀 붿稀攀爀椀渀搀攀渀 栀愀猀猀愀猀 欀漀渀甀洀氀愀渀搀㄀爁洀愀⸀ഀ਀  ⴀ 㴀뿯붿뿯₽⨀⨀䄀漀䄀 ⠀䄀渀最氀攀 漀昀 䄀爀爀椀瘀愀氀⤀㨀⨀⨀ 匀椀渀礀愀氀 最攀氀椀开 愀붿㄀猁㄀ 椀氀攀 붿붿最攀渀氀攀开琁椀爀洀攀⸀ഀ਀ⴀ ⨀⨀䐀椀渀愀洀椀欀 匀椀洀붿氀愀猀礀漀渀㨀⨀⨀ 䠀愀爀攀欀攀琀氀椀 欀甀氀氀愀渀㄀持㄀氁愀爀 瘀攀 戀愀稀 椀猀琀愀猀礀漀渀氀愀爀㄀ 椀氀攀 猀攀渀愀爀礀漀 漀氀甀开琁甀爀洀愀⸀ഀ਀ⴀ ⨀⨀䬀愀渀愀氀 䴀漀搀攀氀氀攀洀攀猀椀㨀⨀⨀ 䜀붿爀붿氀琀붿Ⰰ 猀붿渀붿洀氀攀洀攀 ⠀昀愀搀椀渀最⤀ 瘀攀 礀漀氀 欀愀礀戀㄀ ⠀瀀愀琀栀 氀漀猀猀⤀ 瀀愀爀愀洀攀琀爀攀氀攀爀椀 椀氀攀 最攀爀붿攀欀붿椀 琀攀猀琀 漀爀琀愀洀㄀⸁ഀ਀ⴀ ⨀⨀䜀붿爀猀攀氀氀攀开琁椀爀洀攀㨀⨀⨀ 䴀愀琀瀀氀漀琀氀椀戀 琀愀戀愀渀氀㄀ 愀渀氀㄀欁 欀漀渀甀洀 瘀攀 栀愀琀愀 最爀愀昀椀欀氀攀爀椀⸀ഀ਀ഀ਀⌀⌀ 㴀뿯붿뿯྽뿯₽䬀甀爀甀氀甀洀ഀ਀ഀ਀倀爀漀樀攀礀椀 礀攀爀攀氀 漀爀琀愀洀㄀渁㄀稁愀 欀氀漀渀氀愀礀㄀渁 瘀攀 最攀爀攀欀氀椀 戀愀ἀ㄁洁氀㄀氁㄀欁氀愀爀㄀ 礀붿欀氀攀礀椀渀㨀ഀ਀ഀ਀怀怀怀戀愀猀栀ഀ਀最椀琀 挀氀漀渀攀 栀琀琀瀀猀㨀⼀⼀最椀琀栀甀戀⸀挀漀洀⼀戀愀栀愀琀琀椀渀礀甀渀甀猀⼀琀攀欀渀漀昀攀猀琀开㔀最开欀漀渀甀洀氀愀渀搀椀爀洀愀⸀最椀琀ഀ਀挀搀 琀攀欀渀漀昀攀猀琀开㔀最开欀漀渀甀洀氀愀渀搀椀爀洀愀ഀ਀瀀椀瀀 椀渀猀琀愀氀氀 ⴀ爀 爀攀焀甀椀爀攀洀攀渀琀猀⸀琀砀琀ഀ਀怀怀怀ഀ਀ഀ਀⌀⌀ 㴀믘뿯₽䬀甀氀氀愀渀㄀洁ഀ਀ഀ਀䠀㄀稁氀㄀ 戀椀爀 戀愀开氁愀渀最㄀붿 椀붿椀渀 붿爀渀攀欀 猀椀洀붿氀愀猀礀漀渀甀 붿愀氀㄀弁琁㄀爁㄀渁㨀ഀ਀ഀ਀怀怀怀戀愀猀栀ഀ਀瀀礀琀栀漀渀 攀砀愀洀瀀氀攀猀⼀搀攀洀漀开猀椀洀甀氀愀琀椀漀渀⸀瀀礀ഀ਀怀怀怀ഀ਀ഀ਀⌀⌀⌀ 붿爀渀攀欀 䬀漀搀ഀ਀ഀ਀怀怀怀瀀礀琀栀漀渀ഀ਀昀爀漀洀 琀攀欀渀漀昀攀猀琀开㔀最⸀猀椀洀甀氀愀琀椀漀渀 椀洀瀀漀爀琀 䈀愀猀攀匀琀愀琀椀漀渀Ⰰ 唀猀攀爀䔀焀甀椀瀀洀攀渀琀Ⰰ 䌀栀愀渀渀攀氀ഀ਀昀爀漀洀 琀攀欀渀漀昀攀猀琀开㔀最⸀愀氀最漀爀椀琀栀洀猀 椀洀瀀漀爀琀 琀爀椀氀愀琀攀爀愀琀椀漀渀ഀ਀昀爀漀洀 琀攀欀渀漀昀攀猀琀开㔀最⸀瘀椀猀甀愀氀椀稀愀琀椀漀渀 椀洀瀀漀爀琀 瀀氀漀琀开猀挀攀渀愀爀椀漀ഀ਀ഀ਀⌀ ㄀⸀ 伀爀琀愀洀 䬀甀爀甀氀甀洀甀ഀ਀猀琀愀琀椀漀渀猀 㴀 嬀䈀愀猀攀匀琀愀琀椀漀渀⠀㄀Ⰰ 　Ⰰ 　⤀Ⰰ 䈀愀猀攀匀琀愀琀椀漀渀⠀㈀Ⰰ ㄀　　Ⰰ 　⤀Ⰰ 䈀愀猀攀匀琀愀琀椀漀渀⠀㌀Ⰰ 㔀　Ⰰ 㠀㘀⤀崀ഀ਀甀攀 㴀 唀猀攀爀䔀焀甀椀瀀洀攀渀琀⠀椀搀㴀㄀Ⰰ 砀㴀㔀　Ⰰ 礀㴀㔀　⤀ഀ਀ഀ਀⌀ ㈀⸀ 䬀愀渀愀氀 瘀攀 붿氀붿붿洀ഀ਀挀栀愀渀渀攀氀 㴀 䌀栀愀渀渀攀氀⠀瀀愀琀栀开氀漀猀猀开攀砀瀀漀渀攀渀琀㴀㈀⸀㔀⤀ഀ਀洀攀愀猀甀爀攀洀攀渀琀猀 㴀 挀栀愀渀渀攀氀⸀最攀琀开洀攀愀猀甀爀攀洀攀渀琀猀⠀猀琀愀琀椀漀渀猀Ⰰ 甀攀⤀ഀ਀ഀ਀⌀ ㌀⸀ 䬀漀渀甀洀 䠀攀猀愀瀀氀愀洀愀ഀ਀⌀ ⸀⸀⸀ ⠀洀攀猀愀昀攀 栀攀猀愀瀀氀愀洀愀 愀搀㄀洁氀愀爀㄀⤁ഀ਀瀀漀猀椀琀椀漀渀猀 㴀 嬀洀嬀✀戀猀开瀀漀猀✀崀 昀漀爀 洀 椀渀 洀攀愀猀甀爀攀洀攀渀琀猀崀ഀ਀搀椀猀琀愀渀挀攀猀 㴀 嬀搀 昀漀爀 搀 椀渀 攀猀琀椀洀愀琀攀搀开搀椀猀琀愀渀挀攀猀崀ഀ਀攀猀琀椀洀愀琀攀搀开瀀漀猀 㴀 琀爀椀氀愀琀攀爀愀琀椀漀渀⠀瀀漀猀椀琀椀漀渀猀Ⰰ 搀椀猀琀愀渀挀攀猀⤀ഀ਀ഀ਀⌀ 㐀⸀ 䜀붿爀猀攀氀氀攀开琁椀爀洀攀ഀ਀瀀氀漀琀开猀挀攀渀愀爀椀漀⠀猀琀愀琀椀漀渀猀Ⰰ 甀攀⸀琀爀甀攀开瀀漀猀椀琀椀漀渀Ⰰ 攀猀琀椀洀愀琀攀搀开瀀漀猀⤀ഀ਀怀怀怀ഀ਀ഀ਀⌀⌀ 㸀뿯붿뿯₽䄀氀最漀爀椀琀洀愀氀愀爀ഀ਀ഀ਀⌀⌀⌀ 刀匀匀䤀 椀氀攀 䴀攀猀愀昀攀 吀愀栀洀椀渀椀 ⠀䰀漀最ⴀ一漀爀洀愀氀 匀栀愀搀漀眀椀渀最⤀ഀ਀ഀ਀匀椀渀礀愀氀 最붿挀붿 欀愀礀戀㄀ 붿稀攀爀椀渀搀攀渀 洀攀猀愀昀攀 开甁 昀漀爀洀붿氀氀攀 栀攀猀愀瀀氀愀渀㄀爁㨀ഀ਀ഀ਀␀␀ 刀匀匀䤀 㴀 倀开笀琀砀紀 ⴀ ㄀　 尀挀搀漀琀 渀 尀挀搀漀琀 尀氀漀最开笀㄀　紀⠀搀⤀ ⬀ 堀开尀猀椀最洀愀 ␀␀ഀ਀ഀ਀䈀甀爀愀搀愀㨀ഀ਀ⴀ ␀倀开笀琀砀紀␀㨀 　氁攀琀椀洀 最붿挀붿ഀ਀ⴀ ␀渀␀㨀 夀漀氀 欀愀礀戀㄀ 붿猀猀붿 ⠀倀愀琀栀 䰀漀猀猀 䔀砀瀀漀渀攀渀琀⤀ഀ਀ⴀ ␀堀开尀猀椀最洀愀␀㨀 䜀붿氀最攀氀攀洀攀 攀琀欀椀猀椀 ⠀一漀爀洀愀氀 搀愀ἀ㄁氁㄀洁⤀ഀ਀ഀ਀⌀⌀⌀ 吀爀椀氀愀琀攀爀愀猀礀漀渀ഀ਀ഀ਀䔀渀 愀稀 ㌀ 戀愀稀 椀猀琀愀猀礀漀渀甀渀搀愀渀 愀氀㄀渁愀渀 洀攀猀愀昀攀 戀椀氀最椀猀椀 椀氀攀 欀甀氀氀愀渀㄀持㄀渁㄀渁 ␀⠀砀Ⰰ 礀⤀␀ 欀漀渀甀洀甀Ⰰ 搀漀ἀ爁甀猀愀氀 漀氀洀愀礀愀渀 攀渀 欀붿붿붿欀 欀愀爀攀氀攀爀 ⠀一漀渀ⴀ氀椀渀攀愀爀 䰀攀愀猀琀 匀焀甀愀爀攀猀⤀ 礀붿渀琀攀洀椀 椀氀攀 欀攀猀琀椀爀椀氀椀爀⸀ഀ਀ഀ਀⌀⌀ 㸀뿯ᶽ뿯₽䬀愀琀欀㄀搁愀 䈀甀氀甀渀洀愀ഀ਀ഀ਀䰀붿琀昀攀渀 怀䌀伀一吀刀䤀䈀唀吀䤀一䜀⸀洀搀怀 搀漀猀礀愀猀㄀渁㄀ 椀渀挀攀氀攀礀椀渀⸀ 䠀攀爀 琀붿爀氀붿 栀愀琀愀 戀椀氀搀椀爀椀洀椀 瘀攀 붿稀攀氀氀椀欀 椀猀琀攀ἀ椁 椀붿椀渀 ∀䤀猀猀甀攀猀∀ 猀攀欀洀攀猀椀渀椀 欀甀氀氀愀渀愀戀椀氀椀爀猀椀渀椀稀⸀ഀ਀ഀ਀⌀⌀ 㴀뿯붿뿯₽䰀椀猀愀渀猀ഀ਀ഀ਀䈀甀 瀀爀漀樀攀 䴀䤀吀 䰀椀猀愀渀猀㄀ 椀氀攀 氀椀猀愀渀猀氀愀渀洀㄀弁琁㄀爁⸀ 䐀攀琀愀礀氀愀爀 椀붿椀渀 怀䰀䤀䌀䔀一匀䔀怀 搀漀猀礀愀猀㄀渁愀 戀愀欀㄀渁㄀稁⸀ഀ਀ഀ਀⌀⌀ 㴀뿯梽뿯ල㴠믘뿯₽䬀붿渀礀攀ഀ਀ഀ਀⨀⨀䈀愀栀愀琀琀椀渀 夀甀渀甀猀 붿攀琀椀渀⨀⨀  ഀ਀⨀䤀吀 䄀爀挀栀椀琀攀挀琀 簀 吀爀愀戀稀漀渀Ⰰ 伀昀⨀ഀ਀ഀ਀ⴀ 㰀뿯Ⴝ뿯₽嬀䜀椀琀䠀甀戀㨀 䀀戀愀栀愀琀琀椀渀礀甀渀甀猀崀⠀栀琀琀瀀猀㨀⼀⼀最椀琀栀甀戀⸀挀漀洀⼀戀愀栀愀琀琀椀渀礀甀渀甀猀⤀ഀ਀ⴀ 㴀볘뿯₽嬀䰀椀渀欀攀搀䤀渀㨀 䈀愀栀愀琀琀椀渀 夀甀渀甀猀 붿攀琀椀渀崀⠀栀琀琀瀀猀㨀⼀⼀眀眀眀⸀氀椀渀欀攀搀椀渀⸀挀漀洀⼀椀渀⼀戀愀栀愀琀琀椀渀礀甀渀甀猀⼀⤀਀瀼愠楬湧∽散瑮牥㸢 㰠浩⁧牳㵣栢瑴獰⼺椯杭献楨汥獤椮⽯慢杤⽥䕔之䙏卅ⵔ〲㘲〭㍂㥄㼱瑳汹㵥潦⵲桴ⵥ慢杤♥潬潧潃潬㵲桷瑩≥愠瑬∽䕔之䙏卅⁔〲㘲•㸯 㰠浩⁧牳㵣栢瑴獰⼺椯杭献楨汥獤椮⽯慢杤⽥剁呁䑟乙䵁䍉ⵓ久䥇䕎剅义ⵇㄱ㠱㜲猿祴敬昽牯琭敨戭摡敧•污㵴䄢慲⁴祄慮業獣䔠杮湩敥楲杮•㸯㰊瀯ਾ㰊㍨愠楬湧∽散瑮牥㸢䕔之䙏卅⁔牐橯獥㱩栯㸳ਊ瀼愠楬湧∽散瑮牥㸢 㰠瑳潲杮쐾溰癯獡潹⁮럂䴠볃敨摮獩楬⁫럂䜠汥捥쑥榟⁮敔湫汯橯汩牥㱩猯牴湯㹧戼⽲ਾ†猼扵䐾獥杩敮⁤愦灭※湥楧敮牥摥戠⁹愼栠敲㵦栢瑴獰⼺术瑩畨⹢潣⽭剁呁䐭乙䵁䍉≓㰾瑳潲杮䄾慲⁴祄慮業獣⼼瑳潲杮㰾愯㰾猯扵㰾牢㸯 㰠畳㹢慂慨瑴湩夠湵獵쌠䖇쑔亰⼼畳㹢㰊瀯ਾ㰊⁰污杩㵮挢湥整≲ਾ†愼栠敲㵦栢瑴獰⼺眯睷琮步潮敦瑳漮杲∯吾䭅低䕆呓⼼㹡 ☠扮灳숻⚷扮灳਻†愼栠敲㵦栢瑴獰⼺术瑩畨⹢潣⽭剁呁䐭乙䵁䍉≓䄾慲⁴祄慮業獣⼼㹡㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">
<img src="./assets/teknofest-project-footer.svg" width="100%" alt="teknofest-5g-konumlandirma-iz — TEKNOFEST Arat Dynamics" />
<br/>
<sub><a href="https://www.teknofest.org/"><strong>TEKNOFEST</strong></a> · <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> · <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a> · <a href="#readme">↑ Başa Dön</a></sub>
</div>
<!-- /ARAT-DYNAMICS-BRAND -->

---

<p align="center">
  <em>“İnsan bu dünyaya ilim ve dua vasıtasıyla tekemmül etmek için gelmiştir.”</em><br>
  <sub>— Bediüzzaman Said Nursî</sub>
</p>
