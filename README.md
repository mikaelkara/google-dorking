# DorkStudio — Görsel Google Dorking Oluşturucu

**DorkStudio**, Google arama operatörlerini (Google Dorking) teknik sözdizimini ezberlemeden görsel bir arayüz veya adım adım rehber üzerinden oluşturup tek tıkla Google'da aratmanızı sağlayan tek dosyalı, açık kaynaklı bir web uygulamasıdır.

🔗 **Canlı Demo:** [mikaelkara.github.io/google-dorking](https://mikaelkara.github.io/google-dorking/)

## Öne Çıkan Özellikler

- **İki Farklı Kullanım Modu:**
  - **Adım Adım Rehber (Yeni Başlayanlar):** Kod bilmeden 7 farklı amaç kartından (PDF/belge bulma, kişi/marka araştırma, tez/makale, site içi arama, temiz arama, açık dizinler, OSINT güvenlik kontrolü) birini seçerek 3 adımda sorgu oluşturma ve tek tıkla örnek senaryoları deneme.
  - **Uzman Paneli:** 13 Google operatörü (`site:`, `inurl:`, `allinurl:`, `related:`, `cache:`, `intitle:`, `allintitle:`, `intext:`, `allintext:`, `define:`, `source:`, `filetype:`, `ext:`), `AND` / `OR` / `|` bağlaçları ve parantez `(...)` gruplama destekli çoklu kural oluşturucu.
- **Canlı Önizleme & Türkçe Çevirici:** Sözdizimi renklendirmeli canlı sorgu önizlemesi, Google'ın 32 kelime sınırı uyarısı ve oluşturulan sorgunun sade Türkçe anlamını anlık gösteren açıklama kutusu.
- **Hassas Eşleştirme & Aralıklar:** Tam eşleşme (`"..."`), hariç tutma (`-`), joker karakter (`*`), kelime yakınlığı (`AROUND(n)`), tarih aralığı (`after:` / `before:`) ve sayı aralığı (`..`) desteği.
- **Hazır Şablonlar & OSINT (GHDB Tarzı) Kütüphanesi:** Akademik araştırma, doküman avı, açık dizinler (`Index of`), hassas dosyalar, giriş panelleri, yapılandırma/log dosyaları ve hedef alan adıyla otomatik birleşen alt alan adı keşif şablonları.
- **Yerel Depolama, Paylaşım & Yedekleme:**
  - Tamamen tarayıcıda (`localStorage`) çalışan arama geçmişi ve etiketli favoriler.
  - URL hash (`#dork=...`) ile oluşturulan sorguyu tek tıkla paylaşma.
  - Şema doğrulamalı (`dorkstudio-v1`) JSON dışa/içe aktarma.
- **Sıfır Bağımlılık:** Tek bir `index.html` dosyasından oluşur; sunucu veya kurulum gerektirmez, çevrimdışı da çalışır.

## Kullanım

1. [Canlı siteyi](https://mikaelkara.github.io/google-dorking/) açın veya `index.html` dosyasını indirip doğrudan tarayıcınızda çalıştırın.
2. **Adım Adım Rehber** modunda amacınızı seçin ya da **Uzman Paneli**'ne geçerek operatörleri ve hazır şablonları birleştirin.
3. **Tamam / Google'da Ara** butonuna basarak sorguyu doğrudan Google'da çalıştırın.

## Etik ve Yasal Kullanım Notu

Bu araç yalnızca açık kaynak istihbaratı (OSINT), akademik araştırma, eğitim ve yazılı izne dayalı yetkili güvenlik testleri için tasarlanmıştır. Yetkisiz erişim veya kötüye kullanım sorumluluğu tamamen kullanıcıya aittir.

## Geliştirici

**Mikael KARA** ([@Klavyelibey](https://instagram.com/klavyelibey))
