# Odunpazarı Hafıza Atlası — Kurulum ve Kullanım Kılavuzu

Odunpazarı Hafıza Atlası, TÜBİTAK 2204-A projesi için hazırlanan mobil uyumlu bir web prototipidir. Proje; Odunpazarı'ndaki geleneksel zanaatların mekânsal değişimini, izinli sözlü tarih kayıtlarını ve anonim farkındalık araştırmasını sunmayı hedefler.

> **Mevcut sürüm hakkında:** Bu klasördeki uygulama tek bir `index.html` dosyasından oluşur. Haritada OpenStreetMap taban haritası ile Atlıhan El Sanatları Çarşısı ve Odunpazarı Evleri kamusal referans noktaları yer alır. Bunlar araştırma kapsamında doğrulanmış atölye veya lületaşı çıkarım sahası kayıtları değildir. Görüşme ve anket bulguları eklenmemiştir; örnek sonuç üretilmez. Sayfanın başındaki durum özeti, hazır arayüzü, araştırma verisi bekleyen modülleri ve henüz geliştirilmemiş işlevleri ayırır.

## 1. Gereksinimler

| Gereksinim | Açıklama |
|---|---|
| Tarayıcı | Güncel Chrome, Edge, Firefox veya Safari |
| Kurulacak program | Gerekmez |
| İnternet | Sayfanın kendisi yerel açılır. Leaflet kütüphanesi ve OpenStreetMap harita döşemeleri internet bağlantısı gerektirir. |
| Sunucu / veritabanı | Mevcut prototip için gerekmez |

## 2. En hızlı başlangıç

1. Proje klasörünü bilgisayarınıza çıkarın veya kopyalayın.
2. Klasördeki `index.html` dosyasına çift tıklayın.
3. Sayfa varsayılan tarayıcıda açılır.

Harita görünmüyorsa internet bağlantınızı kontrol edin. İnternet olmadan metin ve sayfanın geri kalanı açılabilir; çevrimiçi harita altlığı ve Leaflet dosyası yüklenmeyebilir.

## 3. Yerel sunucuyla çalıştırma

Tarayıcınız `file://` adresinde sorun çıkarırsa, Windows'ta PowerShell veya Komut İstemi'ni proje klasöründe açıp şu komutu çalıştırın:

```powershell
py -m http.server 8000
```

Tarayıcıda `http://localhost:8000` adresini açın. Sunucuyu durdurmak için komut penceresinde `Ctrl+C` tuşlarına basın.

### Telefonda görüntüleme

Bilgisayar ve telefon aynı Wi-Fi ağına bağlı olmalıdır. Bilgisayarın yerel IP adresini bulup telefonda `http://BILGISAYAR-IP-ADRESI:8000` adresini açın. Ağ güvenlik duvarı bağlantıyı engellerse ağ yöneticinizden yardım alın.

## 4. İnternette yayınlama

Uygulama statik bir HTML sayfası olduğundan, `index.html` dosyası GitHub Pages veya Netlify gibi statik barındırma servislerinde yayımlanabilir. Yayımlanan sayfanın çevrimiçi harita ve Leaflet dosyalarını yükleyebilmesi için ziyaretçilerin internet erişimi gerekir.

Bu sürümde otomatik QR kod üretimi veya yayımlama adresini köy/atölye kartlarına bağlayan bir özellik bulunmamaktadır.

## 5. Mevcut bölümler

| Bölüm | Mevcut işlev |
|---|---|
| Etkileşimli harita | Leaflet ve OpenStreetMap altlığı üzerinde iki kamusal referans noktasını gösterir. İşaret seçildiğinde OSM kaydı açılabilir. |
| Zanaat kartları | Lületaşı işçiliği, bakırcılık/kalaycılık ve keçecilik hakkında genel tanıtım metinleri sunar. |
| Araştırma planı | Proje problemi, amacı, soruları, hipotezleri, yöntem, değişkenler, veri toplama/analiz çerçevesi ve takvim teyit notlarını gösterir. |
| Sözlü tarih | Henüz yayımlanabilir kayıt yoktur. Arşivde bulunması gereken alanları ve danışman incelemesine sunulacak soru taslağını gösterir. Taslak, kaynak rapordaki EK-1'in birebir metni değildir. |
| Farkındalık anketi | Henüz yanıt verisi yoktur. Anket kapsamını ve resmî EK-2 yerine geçmeyen örnek soru çerçevesini gösterir. |
| Analiz paneli | Planlanan grafik türlerini ve gereken veri alanlarını açıklar; doğrulanmış veri girilene kadar bulgu göstermez. |
| Kültürel miras rotası | İki kamusal OSM referansını başlangıç bağlamı olarak listeler. Bu liste saha ekibince onaylanmış yürüyüş rotası veya doğrulanmış zanaat durakları değildir. |
| Proje künyesi ve etik | Projenin ana/tematik alanını ve araştırma etiği kontrol listesini gösterir. |

## 6. Harita ve konum verisi

- Harita altlığı © OpenStreetMap katkıda bulunanlar verisini kullanır. Atıf ve lisans bilgisi uygulamada gösterilir.
- Atlıhan El Sanatları Çarşısı ve Odunpazarı Evleri işaretleri, OpenStreetMap'te bulunan kamusal yer kayıtlarına dayanır. Bunlar yön bulma ve kültürel bağlam içindir; saha araştırmasıyla doğrulanmış atölye konumu anlamına gelmez.
- Lületaşı çıkarım sahaları, tarihsel atölyeler ve güncel üretim noktaları doğrulanmış kaynak ve saha çalışması sağlanana kadar haritaya eklenmemiştir.
- Özel mülk konumları izin alınmadan yayımlanmamalı; tarihsel konum belirsizlikleri ayrıca belirtilmelidir.
- Görüşme ve anket soru taslakları araştırma aracı hazırlığı içindir; saha uygulaması öncesinde danışman öğretmen tarafından incelenmelidir.

Harita işaretlerinin kaynak bağlantıları:

- [Atlıhan El Sanatları Çarşısı — OpenStreetMap](https://www.openstreetmap.org/node/11958098969)
- [Odunpazarı Evleri — OpenStreetMap](https://www.openstreetmap.org/node/5298913021)

## 7. Veri girişi ve gizlilik

Mevcut prototipte araştırma paneli, dosya yükleme/indirme, QGIS GeoJSON içe aktarma, anket girişi, CSV dışa aktarma, yedekleme, PIN koruması veya tarayıcıda veri saklama özellikleri henüz yoktur. Form veya anket üzerinden kişisel veri toplanmaz.

Araştırma verileri ekleneceği zaman:

- Gerçekleşmemiş görüşme veya anket sonuçları oluşturulmamalıdır.
- Katılım gönüllülük esasına dayanmalı, gerekli izin ve onamlar alınmalıdır.
- 18 yaş altındaki katılımcılar için gerekli veli onamı alınmalıdır.
- Görüşme, ses ve fotoğraf kayıtları yalnızca paylaşım izni varsa yayımlanmalıdır.
- Katılımcılar anonimleştirilmeli; özel mülk konumları izinsiz paylaşılmamalıdır.
- Harita katmanlarında kaynak, doğrulama durumu ve konum hassasiyeti belirtilmelidir.

## 8. Dosya yapısı

```text
hacerluletası/
├── index.html       Web arayüzü, stiller, harita ve prototip etkileşimleri
├── manifest.webmanifest
└── KURULUM.md       Bu kılavuz
```

Leaflet 1.9.4 bu sürümde CDN üzerinden yüklenir; `vendor/` klasöründe çevrimdışı kopyası bulunmaz.

## 9. Sorun giderme

| Sorun | Çözüm |
|---|---|
| Harita gri/boş görünüyor | İnternet bağlantısını kontrol edin; OpenStreetMap döşemeleri çevrimiçi yüklenir. |
| Harita kontrolleri görünmüyor veya işaretler yüklenmiyor | Leaflet dosyasının `unpkg.com` üzerinden yüklenebildiğini kontrol edin. |
| `file://` ile açarken tarayıcı kısıtlaması oluşuyor | Bölüm 3'teki yerel sunucu komutuyla açın. |
| Haritada araştırma atölyesi göremiyorum | Bu sürümde doğrulanmış saha atölyesi verisi yoktur; yalnızca kamusal OSM referansları gösterilir. |
| Grafikler boş | Gerçek ve doğrulanmış araştırma verisi henüz eklenmediği için grafikler boş durum gösterir. |

## 10. Açık kaynak ve harita atıfları

- [Leaflet 1.9.4](https://leafletjs.com/) — etkileşimli harita kütüphanesi.
- [OpenStreetMap](https://www.openstreetmap.org/copyright) — harita verisi ve katkıcı atıfları.