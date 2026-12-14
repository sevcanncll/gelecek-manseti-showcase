<div align="center">

# 📰 Gelecek Manşeti

**Teknoloji Fuarları ve Marka Stantları İçin İnteraktif Gelecek Gazetesi Deneyimi**

*Ziyaretçilerin seçimleriyle anında basılan kurgusal gelecek manşetleri, QR ile telefona taşınan hatıra kartları ve canlı büyük ekran yayını.*

![Durum](https://img.shields.io/badge/Durum-MVP%20Tamamland%C4%B1-0F5C4D?style=for-the-badge)
![Odak](https://img.shields.io/badge/Kullan%C4%B1m-Fuar%20%26%20Etkinlik%20Kiosku-B83227?style=for-the-badge)
![Tasarım](https://img.shields.io/badge/Tasar%C4%B1m-Editoryal%20Gazete-111111?style=for-the-badge)

</div>

---

## 🎯 Proje Nedir?

**Gelecek Manşeti**, teknoloji fuarlarında, inovasyon zirvelerinde ve marka stantlarında ziyaretçi etkileşimini artırmak için tasarlanmış interaktif bir kiosk ve büyük ekran deneyimidir.

Ziyaretçi stant ekranından **yıl**, **şehir**, **gelecek teması** ve isteğe bağlı olarak **kendi adını** seçer. Saniyeler içinde kendisine özel bir gelecek gazetesi manşeti basılır; QR kodu okutarak kişisel veri paylaşmadan kartı telefonuna alır ve PNG olarak indirir. Aynı anda stant büyük ekranında klasik film efektiyle dönerek giren manşet tüm fuar alanına yayınlanır.

---

## 🖼️ Uygulama Görünümleri

### Kiosk Ekranı ve Kişiselleştirilmiş Manşet
> Yalnızca önceden tanımlı yıl, şehir ve tema seçenekleriyle güvenli üretim; isteğe bağlı isim girişi ve rastgele sürpriz baskı seçeneği.

![Kiosk Ekranı](assets/img/anasayfa.png)

### Büyük Ekran Yayını (Stant TV / LED Ekran)
> Uzaktan okunabilir büyük tipografi, film usulü dönerek giren gazete animasyonu, canlı baskı sayacı ve otomatik manşet döngüsü.

![Büyük Ekran](assets/img/manset.png)

### Etkinlik ve Marka Yönetim Paneli
> Şifre korumalı panel üzerinden etkinlik adı, logo, tek marka vurgu rengi ve seçilebilir listelerin anlık yönetimi.

![Yönetim Paneli](assets/img/yonetim.png)

---

## 💡 Deneyim Akışı

```
[1. Kiosk Seçimi]  ──▶  [2. Animasyonlu Gazete Kartı]  ──▶  [3. QR & PNG İndirme]
(Yıl, Şehir, Tema,       ("Kurgusal gelecek senaryosu"       (Kişisel verisiz mobil
 İsteğe Bağlı İsim)       ibaresi ve editör notu ile)         paylaşım sayfası)
                                    │
                                    ▼
                        [4. Büyük Ekran Yayını]
                     (Farklı cihazda canlı senkronizasyon,
                      8 sn’lik otomatik döngü ve film efekti)
```

---

## 🧩 Temel Tasarım ve Ürün İlkeleri

- **Editoryal Gazete Estetiği:** Krem kâğıt zemini, siyah başlıklar, güçlü serif tipografi ve her etkinliğe özel tek bir marka vurgu rengi.
- **Kişisel Verisiz Paylaşım:** QR kod ile açılan mobil sayfa çerez veya kişisel veri toplamaz; ziyaretçi hatırasını tek tıkla PNG olarak indirir.
- **Çoklu Etkinlik İzolasyonu:** Her fuar veya marka etkinliği kendi logosu, rengi, seçenekleri ve ayrı manşet arşiviyle yönetilir.
- **Kesintisiz Fuar Modu:** Harici AI servisi olmasa bile binlerce özgün kombinasyon üretebilen Türkçe senaryo motoru ve çevrimdışı çalışan QR üretici ile internet kesintilerinden etkilenmez.
- **Erişilebilirlik:** Azaltılmış hareket (`prefers-reduced-motion`) tercihi desteklenir.
