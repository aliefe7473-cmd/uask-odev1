Bu satır commit denemesi için eklendi.

# UASK Ödev 1 — Otonom Tarım İlaçlama Dronu

## 1. Proje Tanıtımı

**Drone türü:** Multikopter (altı rotorlu).

**Amacı:** Tarlaları önceden planlanan bir rota üzerinde otonom olarak gezip bitkilere ilaç püskürtmek.

**Çözdüğü problem:** Tarlanın elle veya sırt pompasıyla ilaçlanması hem uzun sürer hem de çiftçiyi ilaçla doğrudan temas ettirir. Elle yapılan işte ilaç dağılımı da düzensizdir: bazı yerler fazla, bazı yerler eksik ilaçlanır. Drone aynı işi daha kısa sürede, insan teması olmadan ve düzenli bir şekilde yapar.

**Nasıl çalışır:**
1. Operatör, yer kontrol istasyonunda (GCS) tarla sınırını çizer ve program tarlayı şeritler halinde gezen bir rota üretir.
2. Rota drone'a yüklenir ve drone otonom olarak kalkış yapar.
3. Drone rotadaki noktaları sırayla izler. Tarla sınırları içindeyken pompa açılır, dışındayken kapanır.
4. Uçuş boyunca batarya, konum ve ilaç seviyesi telemetri ile yer istasyonuna aktarılır.
5. Batarya azalırsa, ilaç biterse veya sinyal kaybolursa drone ilaçlamayı durdurup kalkış noktasına döner. Rota bitince de aynı şekilde eve dönüp iner.

## 2. MVP Özellikleri

### MVP 1: Otonom kalkış, rota takibi ve iniş
- **Ne yapabilmeli?** Operatörün yüklediği rota noktalarını sırayla izleyerek kalkış, görev ve iniş adımlarını kumanda kullanmadan tamamlayabilmeli.
- **Neden gerekli?** Projenin temel amacı insansız ve otonom ilaçlamadır. Bunu yapamayan bir drone sadece uzaktan kumandalı bir araç olur.
- **Yazılımsal olarak nasıl?** Uçuş kontrolcüsünde ArduPilot (ya da PX4) uçuş yazılımının otonom görev (AUTO) modu kullanılır. Rota noktaları (waypoint) Mission Planner veya QGroundControl ile yüklenir. Konum için GPS ve barometre kullanılır.

### MVP 2: Tarlayı şeritler halinde tarama
- **Ne yapabilmeli?** Operatörün çizdiği tarla sınırının içini, paralel şeritler halinde eksiksiz gezebilmeli.
- **Neden gerekli?** Tüm alanın ilaçlanması ve aynı yerin gereksiz yere tekrar ilaçlanmaması için rotanın düzenli olması gerekir.
- **Yazılımsal olarak nasıl?** GCS yazılımlarındaki alan tarama (grid / survey) aracı ile tarla sınırından otomatik şerit rotası üretilir. Şerit aralığı pompa nozullarının kapsama genişliğine göre ayarlanır.

### MVP 3: Konuma bağlı ilaç püskürtme
- **Ne yapabilmeli?** Pompa sadece drone tarla sınırı içindeyken çalışmalı, tarla dışında veya dönüş yaparken kapanmalı.
- **Neden gerekli?** İlaç boşa harcanmaz, tarla dışındaki alanlara ve çevreye ilaç bulaşmaz.
- **Yazılımsal olarak nasıl?** Pompa, uçuş kontrolcüsünün röle (yardımcı) çıkışına bağlanır. Rotadaki komutlarla (örneğin görev içinde röle aç/kapat komutları) pompa belirli noktalarda açılıp kapatılır. ArduPilot'un püskürtme (sprayer) özelliği de bu iş için kullanılabilir.

### MVP 4: Canlı telemetri ve izleme
- **Ne yapabilmeli?** Uçuş sırasında konum, yükseklik, hız, batarya durumu ve ilaç seviyesini yer istasyonuna anlık göndermeli.
- **Neden gerekli?** Operatör, drone görüş alanının dışındayken de durumu bilmeli ve gerekirse müdahale edebilmelidir.
- **Yazılımsal olarak nasıl?** Drone ve yer istasyonu arasında telemetri modülleri (433 veya 915 MHz radyo) kullanılır. Veriler MAVLink protokolü ile taşınır ve GCS ekranında gösterilir. İlaç seviyesi, bir seviye sensörünün verisinin uçuş kontrolcüsüne bağlanmasıyla eklenir.

### MVP 5: Otomatik güvenlik önlemleri (Failsafe)
- **Ne yapabilmeli?** Batarya kritik seviyeye düştüğünde, ilaç bittiğinde veya kumanda/telemetri sinyali kesildiğinde pompayı kapatıp kalkış noktasına dönmeli ve inmeli.
- **Neden gerekli?** Drone havada kontrolsüz kalıp düşerse hem araç hem tarla hem de çevredeki insanlar zarar görebilir.
- **Yazılımsal olarak nasıl?** Uçuş yazılımının failsafe ayarları kullanılır: düşük batarya eşiği, sinyal kaybında eve dönüş (RTL) ve GPS kaybı için güvenli iniş gibi parametreler önceden tanımlanır.

## 3. Flowchart

![Flowchart](flowchart.png)

## 4. Pseudocode

```text
GÖREV BAŞLA

Tarla sınırını ve şerit rotasını planla
Rotayı drone'a yükle

Eğer batarya yeterli DEĞİLSE veya GPS hazır DEĞİLSE veya ilaç deposu boşsa:
    Eksiği gider ve kontrolleri tekrar et
Değilse:
    Otonom kalkış yap, görev yüksekliğine çık

Tüm rota noktaları bitmediği sürece:
    Sıradaki rota noktasına git

    Eğer drone tarla sınırlarının içindeyse:
        Pompayı aç
    Değilse:
        Pompayı kapat

    Eğer batarya kritik seviyedeyse veya ilaç bittiyse veya sinyal kesildiyse:
        Pompayı kapat
        Kalkış noktasına dön
        Otonom iniş yap
        Görevi sonlandır
        Döngüden çık

Eğer görev normal şekilde bittiyse:
    Pompayı kapat
    Kalkış noktasına dön
    Otonom iniş yap

GÖREV BİTTİ
```

## 5. Sistem ve Veri Akış Diyagramı

![Sistem ve veri akış diyagramı](sistem-diyagrami.png)

**Bileşenler ve aktarılan veriler:**
- **Operatör ve GCS:** Operatör tarla ve rota planını GCS'ye girer, GCS de canlı uçuş durumunu operatöre gösterir.
- **Telemetri modülleri:** Yer ve drone tarafındaki iki modül, MAVLink protokolü ile rota, komutlar ve telemetri verisini radyo üzerinden taşır.
- **Uçuş kontrolcüsü:** Sistemin beynidir. Tüm sensör verilerini toplar, kararları verir ve ESC'lere ve pompaya komut gönderir.
- **GPS ve pusula:** Konum ve hız bilgisini uçuş kontrolcüsüne verir.
- **Güç modülü:** Batarya voltajını ve akımını ölçüp uçuş kontrolcüsüne bildirir.
- **İlaç seviye sensörü:** Depodaki ilaç miktarını uçuş kontrolcüsüne bildirir.
- **Kumanda alıcısı:** Acil durumda operatörün manuel müdahale komutlarını uçuş kontrolcüsüne iletir.
- **ESC'ler ve motorlar:** Uçuş kontrolcüsünden motor sinyali alır, bataryadan gelen gücü 3 fazlı güce çevirip motorları döndürür.
- **Pompa ve nozullar:** Uçuş kontrolcüsünün röle çıkışından açma/kapama komutu alır.
- **Batarya:** Güç modülüne, ESC'lere ve pompaya güç sağlar.

## 6. Olası Sorunlar ve Çözüm Önerileri

| # | Sorun | Nedeni | Sistem üzerindeki etkisi | Çözüm önerisi |
|---|-------|--------|--------------------------|---------------|
| 1 | GPS sinyalinin zayıflaması veya kaybı | Yüksek binalar, ağaçlar, hava koşulları veya sinyal karışması | Drone konumunu bilemez, rotadan sapar, yanlış yerde ilaçlama yapabilir | Uçuş öncesi uydu sayısı kontrolü, GPS kaybında failsafe ile güvenli iniş, daha doğru konum için RTK GPS kullanımı |
| 2 | Telemetri veya kumanda bağlantısının kopması | Mesafe, engeller, radyo parazitleri | Operatör drone'u izleyemez ve müdahale edemez | Sinyal kaybında otomatik eve dönüş (RTL), uçuşu operatörün görüş mesafesinde yapma, daha güçlü antenler |
| 3 | Bataryanın beklenenden erken bitmesi | İlaç yükünün ağırlığı, soğuk hava, bataryanın eskimesi | Görev yarım kalır, drone düşebilir | Kullanılabilir kapasitenin en çok %80'ini planlama, düşük batarya failsafe'i, görevi iki uçuşa bölme |
| 4 | Rüzgârda ilacın savrulması ve rotadan sapma | Güçlü rüzgâr, ince damlacıklı püskürtme | İlaç komşu alanlara gider, dağılım düzensiz olur, drone rotayı zor takip eder | Rüzgâr hızı sınırı belirleme ve üstünde uçmama, uçuş yüksekliğini düşürme, daha iri damla veren nozullar |
| 5 | Pompa veya nozulların tıkanması | Tortu, kötü karışmış ilaç, filtre eksikliği | İlaçlama yapılamaz veya eksik yapılır, pompa zarar görebilir | Tankta filtre kullanma, uçuş sonrası sistemi temiz suyla yıkama, akış sensörü ile ilaç akışını izleyip anormal durumda uyarı verme |
