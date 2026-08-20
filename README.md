# urban-optimizer-showcase
# Urban Optimizer

Harita üzerinden seçilen bir bölgenin kamusal donatı eksiğini ölçen ve yeni park,
okul veya sağlık ocağı için en uygun konumları öneren karar destek sistemi.
Beş kişilik ekip projesi — aktif geliştirme aşamasında. Bu depo tanıtım amaçlıdır,
kaynak kod içermez.

## Ne yapıyor

- Kullanıcı haritada bir bölge çiziyor
- Sistem mevcut donatı arzını nüfusa oranlıyor, erişim boşluklarını haritalıyor
- Yerleşime uygun aday konumları çok kriterli analizle skorluyor ve gerekçesiyle
  sunuyor

## Ekip

5 kişilik ekip, her geliştirici kendi servisinden sorumlu: veri, mekânsal analiz,
optimizasyon, backend/LLM, arayüz. `main`'e doğrudan push yok, her değişiklik PR
ve sözleşme onayı gerektiriyor.

## Teknolojiler

| Katman | Teknoloji |
|---|---|
| API ve orkestrasyon | Java 21, Spring Boot 3 |
| Analiz ve optimizasyon | Python 3.11 |
| Veritabanı | PostgreSQL 16, PostGIS 3.4, pgRouting |
| Arayüz | Leaflet, Geoman |
| Dış veri | Overpass API (OpenStreetMap), WorldPop nüfus rasteri |
| Coğrafi kütüphaneler | GeoPandas, Shapely, pyproj, rasterio |

## Mimari (özet)

Servis odaklı yapı: 5 bağımsız servis, PostGIS üzerinden haberleşiyor. Dikkat
çeken bir tasarım kararı — alan ve mesafe hesapları coğrafi koordinatlarda değil,
jeodezik fonksiyonlarla veya yerel UTM diliminde yapılıyor. Aksi halde enleme
bağlı sistematik bir alan hatası (Ankara'da ~%70) hiçbir hata vermeden yanlış
sonuç üretebiliyor.

## Benim katkım — Veri Servisi

~2.250 satır üretim kodu, 1.540 satır test, 100+ birim test.

Dış veri entegrasyonunu (Overpass API istemcisi, önbellekleme), nüfus
modellemesini (WorldPop raster'den alan ağırlıklı nüfus dağıtımı) ve PostGIS
kalıcılık katmanını geliştirdim.

Üç farklı yoğunlukta bölgeyle yaptığım uçtan uca doğrulamada, birim testlerini
geçtiği halde sessizce yanlış sonuç üreten 4 hata buldum ve düzelttim — örneğin
park/su/otopark katmanlarını hiç getirmeyen bir sorgu hatası ve askeri alanları
eleme listesine hiç almayan bir sınıflandırma kopukluğu.

---

*Ticari potansiyeli nedeniyle private tutulmaktadır, kod ve canlı demo talep
halinde mülakatta paylaşılabilir.*
