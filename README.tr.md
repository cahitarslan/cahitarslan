[English](README.md) | **Türkçe**

<img src="banner.tr.png" alt="Cahit Arslan: yapay zeka entegrasyonu, otomasyon, .NET. Şirketlerin sorunlarını çözen yazılımlar yapıyorum. Açık kaynak: payment-core, dayanak, aldanma, evrakci ve diğer canlı demolar." width="100%">

<p>
  <a href="https://cahitarslan.com"><img alt="cahitarslan.com" src="https://img.shields.io/badge/site-cahitarslan.com-e8894b?labelColor=12100e"></a>
  <a href="https://cahitarslan.com/blog/"><img alt="Blog" src="https://img.shields.io/badge/blog-cahitarslan.com%2Fblog-e8894b?labelColor=12100e"></a>
  <a href="https://link.cahitarslan.com"><img alt="Bağlantılar" src="https://img.shields.io/badge/ba%C4%9Flant%C4%B1lar-link.cahitarslan.com-e8894b?labelColor=12100e"></a>
  <a href="https://www.linkedin.com/in/cahit-arslan/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-cahit--arslan-e8894b?labelColor=12100e"></a>
</p>

# Merhaba, ben Cahit.

Şirketlerin sorunlarını çözen yazılımlar yapıyorum: yapay zeka entegrasyonu, iş akışı otomasyonu ve .NET backend. Ankara'dan, sözleşmeli ya da kapsamı belli projelerle çalışıyorum.

İki buçuk yıl boyunca Paranumus'ta kurumsal bir finans yönetim sisteminin backend'inde çalıştım. Şirketlerin her gün kullandığı yapay zeka özellikleri geliştirdim: banka kredi belgelerini okuyup taksit planını sisteme yükleyen bir okuyucu, kredi kartı ekstre satırlarını muhasebe hesaplarına ayıran bir aktarıcı ve bir nakit akışı dönemini somut adımlara çeviren bir yapay zeka finans analisti. Bunların çevresinde kredi ve taksit yönetimi, iş günü kurallı tekrarlayan işlemler, 50'den fazla finans raporu ve canlı paneller kurdum. Toplu içe aktarmayı dakikalardan saniyelere indirdim ve 200'den fazla kurumsal kullanıcıyı kesinti olmadan yeni mimariye taşıdım.

Öncesinde Synesthesia Games'te Unity geliştiricisi, Kahraman Yazılım'da full stack geliştirici olarak çalıştım. Toplamda yaklaşık dört yıllık profesyonel deneyim. Bülent Ecevit Üniversitesi Bilgisayar Mühendisliği'ni fakülte birincisi olarak bitirdim.

## Öne çıkan: Payment Core

<a href="https://payment-core.cahitarslan.com/demo/"><img src="https://github.com/cahitarslan/payment-core/raw/main/docs/assets/demo.tr.gif" alt="Payment Core canlı demo: aynı ödeme aynı anda 20 kez gönderiliyor, para yalnızca bir kez hareket ediyor" width="100%"></a>

**Aynı ödemeyi aynı anda 20 kez gönder. Para bir kez hareket eder.** Çift taraflı hesap defteri, tekrar koruması (idempotency), satır kilitleri, banka hata verse de güvenli para çekme, outbox ve gün sonu mutabakatı olan küçük bir ödeme çekirdeği. .NET 10, PostgreSQL, RabbitMQ, OpenTelemetry. Gerçek PostgreSQL üzerinde 87 test.

<a href="https://payment-core.cahitarslan.com/demo/"><img alt="Canlı dene: payment-core.cahitarslan.com" src="https://img.shields.io/badge/Canlı_dene-payment--core.cahitarslan.com-6cc0ae?labelColor=12100e"></a>
<a href="https://github.com/cahitarslan/payment-core"><img alt="Kaynak kod" src="https://img.shields.io/badge/Kaynak_kod-GitHub-e8894b?labelColor=12100e&logo=github&logoColor=white"></a>

## Sizin için neler yapabilirim

- **Yapay zeka entegrasyonu.** Belge okuyan, işlemleri sınıflandıran ve verinizi yorumlayan özellikler: kredi PDF'inden çıkarılan taksit planı, doğru hesaplara dağıtılan ekstre satırları, önerilen adımlara dönüşen nakit akışı. Modelin emin olmadığı alanlar onay için bir kişiye gider.
- **İş akışı otomasyonu.** Tablolarda elle birleştirilmek yerine kendi kendine çalışan tekrarlayan işlemler, veri aktarımları, raporlar ve paneller.
- **.NET backend ve web.** API'ler, entegrasyonlar ve veri taşımaları; küçük işletmeler için hızlı web siteleri ve yönetim panelleri.

## Projeler

[cahitarslan.com/projeler](https://cahitarslan.com/projeler/) sayfasındakiyle aynı ayrım: gerçek veriyle kullanılan uygulamalar, bir yeteneği gösteren demolar ve kodu ile verisi açık ölçümler; en sonda oyunlar. Uygulamalar, demolar ve ölçümlerin hepsi açık kaynak.

### 🟢 Kullanımda: gerçek veriyle çalışan uygulamalar

| Proje | Ne | Ölçüm |
|---|---|---|
| **[Aldanma](https://github.com/cahitarslan/aldanma)** · [**▶ canlı**](https://aldanma.cahitarslan.com) | Türkiye için açık kaynak dolandırıcılık kontrolü. Telefon numarası, IBAN, link ya da mesajın tamamını yapıştır; ne kadar riskli olduğunu ve kaç kişinin ihbar ettiğini gör. .NET 10, PostgreSQL. | 21 dolandırıcılık türü; C# ve JS motorları 304 test girdisinde aynı sonucu veriyor |
| **[Evrakçı](https://github.com/cahitarslan/evrakci)** · [**site**](https://evrakci.cahitarslan.com) | Arabulucular için ücretsiz Windows uygulaması. Tek form, arabuluculuk dosyasının bütün evrakını doldurur ve Word ile UYAP (.udf) olarak kaydeder. Müvekkil bilgileri bilgisayardan çıkmaz. .NET 10, WPF, AGPL-3.0. | 9 arabuluculuk türü, her birinde 7 şablon |

### 🔵 Demolar: bir yeteneği göstermek için, örnek veriyle

| Proje | Ne | Ölçüm |
|---|---|---|
| **[payment-core](https://github.com/cahitarslan/payment-core)** · [**▶ canlı demo**](https://payment-core.cahitarslan.com/demo/) | Küçük bir ödeme çekirdeği: çift taraflı defter, tekrar korumalı ödeme, güvenli para çekme, outbox ve mutabakat. .NET 10, PostgreSQL, RabbitMQ. | 87 test; aynı 20 istek, para bir kez hareket eder |
| **[Dayanak](https://github.com/cahitarslan/dayanak)** · [**▶ canlı demo**](https://dayanak.cahitarslan.com) | Şirket belgeleri için kendi sunucunuzda çalışan arama kutusu. Türkçe sorun, cevabın her cümlesi kaynağını gösterir. Varsayılan yerel modelle veri sunucudan çıkmaz. .NET 10, pgvector, Ollama / Claude / OpenAI. | 2 çekirdekte 1B'lik modelle %81 doğru; arama 36 sorunun 36'sında doğru pasajı buluyor |

### ⚪ Ölçümler: blog yazılarının arkasındaki açık kod ve veri

| Proje | Neyi ölçüyor | Sonuç |
|---|---|---|
| **[payment-failure-lab](https://github.com/cahitarslan/payment-failure-lab)** · [yazı](https://cahitarslan.com/blog/odeme-sisteminde-para-nerede-kaybolur/) | Ödeme sistemlerinde paranın kaybolduğu dokuz yol; gerçek PostgreSQL üzerinde yeniden üretildi, ölçüldü ve düzeltildi. | Korumasız: 1.000 tekrarda 950 fazla çekim. Korumalı: 0 |
| **[agent-fanout-lab](https://github.com/cahitarslan/agent-fanout-lab)** · [yazı](https://cahitarslan.com/blog/tek-ajan-mi-on-ajan-mi/) | Aynı iş bir yapay zeka ajanına ve 3, 5, 10 paralel işçiye verildi. | Basit işte 2,7 kat hız; kod incelemesinde bölünmüş işçiler 10 hatadan 4,8'ini, tek ajan 8,4'ünü buldu |
| **[turkish-token-cost](https://github.com/cahitarslan/turkish-token-cost)** · [yazı](https://cahitarslan.com/blog/turkce-token-maliyeti/) | Aynı metin Türkçe ve İngilizce. | Türkçe, tokenizer'a göre 1,43 ile 1,94 kat token tutuyor |
| **[grounded-qa-benchmark](https://github.com/cahitarslan/grounded-qa-benchmark)** · [yazı](https://cahitarslan.com/blog/kaynaksiz-yapay-zeka-eski-kanunu-anlatiyor/) | Tüketici hukuku soruları, ezberden ve kanuna dayanarak soruldu. | Kaynağa bağlanınca yanlış cevap sıfıra indi |
| **[dev-benchmarks](https://github.com/cahitarslan/dev-benchmarks)** | Tekrar üretilebilir .NET ve veritabanı ölçümleri. | PostgreSQL'e 1 milyon satır: döngüde EF Core SaveChanges ile 10 dk 23 sn, binary COPY ile 5,5 sn |

### 🎮 Oyunlar: mağazada yayında

<img src="https://cahitarslan.com/img/oyunlar/jetjam-icon-v2-192.webp" alt="" width="64" height="64" align="left">

**[Jet Jam: Uçak Bulmacası](https://arengames.net/games/jetjam/)** · Aren Games · Android ve iOS  
Havalimanında sıkışan uçakları doğru sırayla kaldır, aynı renk yolcuları bindir, her uçağı havalandır. 50 şehir, 500 seviye, 14 dil. Ücretsiz. Unity ile geliştirdim ve 30 Kasım 2026'da iki mağazada yayına aldım.

<a href="https://play.google.com/store/apps/details?id=com.arengames.jetjam"><img alt="Google Play'den indir" src="https://img.shields.io/badge/Google_Play-Jet_Jam-6cc0ae?labelColor=12100e&logo=googleplay&logoColor=white"></a>
<a href="https://apps.apple.com/app/jet-jam-plane-puzzle/id6834893118"><img alt="App Store'dan indir" src="https://img.shields.io/badge/App_Store-Jet_Jam-6cc0ae?labelColor=12100e&logo=apple&logoColor=white"></a>

Daha fazlası [blogda](https://cahitarslan.com/blog/). 2021-2022 yıllarından kalan repolarım salt okunur bir öğrenme arşivi olarak duruyor.

## Diğer işler

- **[Mega İnşaat & Emlak](https://megainsaatemlak.com)**: Ankara'da inşaat, iç mimari ve emlak firması için web sitesi; maliyet hesaplayıcı, inşaat ilerleme takibi ve tek dokunuşla WhatsApp teklif isteği.
- **[I Bring The Chaos](https://store.steampowered.com/app/2674230)**: 5 Ocak 2024'te Steam'de çıkan 2D aksiyon RPG. Oynanış sistemlerini Unity'de yazdım.

## Teknolojiler

**Backend:** C#, ASP.NET Core, EF Core, SQL Server, T-SQL, PostgreSQL, Redis  
**Mimari:** mikroservisler, RabbitMQ, Kafka, CQRS, Clean Architecture, Saga ve Outbox  
**Yapay zeka:** OpenAI ve Anthropic API'leri, OCR ve LLM ile belge okuma  
**Teslimat:** Docker, Kubernetes, GitHub Actions, Azure DevOps, OpenTelemetry, Grafana  
**Ön yüz:** React, TypeScript, Astro

## İletişim

Sorunu anlatın, çözümü birlikte bulalım.

[cahitarslan.com](https://cahitarslan.com) · [Blog](https://cahitarslan.com/blog/) · [link.cahitarslan.com](https://link.cahitarslan.com) · [contact@cahitarslan.com](mailto:contact@cahitarslan.com) · [LinkedIn](https://www.linkedin.com/in/cahit-arslan/)
