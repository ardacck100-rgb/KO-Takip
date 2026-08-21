<div align="center">

# ⚔️ KO Takip

**Knight Online için günlük görev, etkinlik ve karakter gelişim takibi.**
Tek dosyalık, kurulum gerektirmeyen, telefon ve bilgisayarda çalışan bir checklist uygulaması.

<img src="docs/ekran-telefon.png" alt="Telefon görünümü" width="260">&nbsp;&nbsp;
<img src="docs/ekran-masaustu.png" alt="Bilgisayar görünümü" width="560">

</div>

---

## Neden?

Her gün aynı soruları soruyoruz: *"70 quest'i aldım mı? Draki 3/3 bitti mi? BDW'yi kaçırdım mı?"*
KO Takip bunları tek ekranda tutar, tik attıkça üstteki ilerleme çubuğu dolar, gece yarısı görevler kendi kendine sıfırlanır.

## Özellikler

| | |
|---|---|
| 📊 **Canlı ilerleme çubuğu** | O günün görevlerinin yüzde kaçı bitti, kaç görev kaldı, kaç gündür seri sürüyor — hepsi üstte |
| ✅ **Hazır KO görev listesi** | 70 Quest, JR, BDW, FT, Chaos, Draki (3/3 sayaç), Ronark Land Farm |
| ⚔️ **Etkinlikler & PK** | CZ Kill (0–100 sayaç, +10 adım), Monthly NP, Castle Siege / Lunar War, Bifrost, Bulut / Anur |
| 🎯 **Hedefler + aylık NP** | Sıfırlanmayan uzun vadeli hedefler ve mevcut/hedef NP takibi (ay başında otomatik sıfırlanır) |
| ➕ **Kendi görevin** | Her sekmeye kendi görevini ekle, çöp kutusu ikonuyla sil (onaylı) |
| 🔄 **Günü Sıfırla** | Tek dokunuşla günlük ve PK tikleri temizlenir; hedefler ve NP korunur. Gün değişince otomatik de sıfırlanır |
| 🔥 **Seri & istatistik** | Üst üste tamamlanan gün sayısı, toplam tam gün, son 7 günün mini grafiği |
| 💾 **Yedekle / geri yükle** | Tüm verini JSON olarak dışa aktar, başka cihazda içe aktar |
| 📱 **Mobil uygulama hissi** | Büyük dokunma hedefleri, titreşimli geri bildirim, metin seçimi ve çift dokunuş zoom'u kapalı, çentikli ekran desteği |
| 🖥️ **Bilgisayar uyumlu** | 900px üzerinde alt bar sol yan menüye dönüşür, fare için hover efektleri devreye girer |
| 🔌 **İnternetsiz çalışır** | Tüm stil ve kod dosyanın içinde; CDN yüklenmese de arayüz eksiksiz görünür |

## Kullanım

`index.html` dosyasını tarayıcıda aç — hepsi bu. Kurulum, hesap, sunucu yok.

Telefonda tarayıcı menüsünden **"Ana ekrana ekle"** dersen tam ekran, uygulama gibi açılır (PWA manifest'i dosyanın içine gömülüdür).

## Yedekleme (dışa / içe aktarma)

**Profil → Yedekleme** bölümünden:

- **Dışa Aktar** → yedeğin `ko-takip-yedek-YYYY-AA-GG.json` olarak iner, aynı anda kutuya yazılır ve panoya kopyalanır.
- **İçe Aktar** → elindeki yedek metnini kutuya yapıştır, bas.
- **Dosyadan Yükle (.json)** → indirdiğin yedek dosyasını seç.

Yedek; karakter bilgisi, seri, günlük/PK/hedef görevleri, aylık NP ve 7 günlük geçmişi içerir.
Telefon değiştirirken tek yapman gereken bu metni taşımak. İçe aktarma öncesi onay sorulur, mevcut veri üzerine yazılır.

## APK'ya çevirme

Depoda paketleyici araçlar için `manifest.webmanifest`, `icon-192.png` ve `icon.svg` da bulunur;
uygulama bir sunucuda barındırıldığında otomatik olarak bu dosya tabanlı manifest'e geçer.

1. **PWABuilder (en kolay)** — dosyaları statik bir hosting'e (GitHub Pages, Netlify, Vercel) yükle →
   [pwabuilder.com](https://www.pwabuilder.com) adresine adresini gir → *Android → Generate Package* → `.apk` / `.aab` indir.
2. **Bubblewrap (TWA)** — `npm i -g @bubblewrap/cli` → `bubblewrap init --manifest https://siteadresin/manifest.webmanifest` → `bubblewrap build`
3. **WebView tabanlı** (Median, WebIntoApp, Android Studio) — `index.html` dosyasını `assets/` klasörüne koy,
   `webView.loadUrl("file:///android_asset/index.html")` ile yükle. Tek dosya çalıştığı için başka bir şey gerekmez;
   `settings.domStorageEnabled = true` yapmayı unutma (localStorage için).

## Dosya yapısı

```
index.html              # Uygulamanın tamamı: HTML + CSS + JS + gömülü PWA manifest
manifest.webmanifest    # APK/PWA paketleyiciler için dosya tabanlı manifest
icon-192.png, icon.svg  # Uygulama ikonları
docs/                   # README ekran görüntüleri
```

## Veri ve gizlilik

Veriler yalnızca cihazda, tarayıcının `localStorage` alanında `ko_takip_v1` anahtarıyla saklanır.
Hiçbir sunucuya veri gönderilmez, hesap açılmaz. **Profil → Tüm Verileri Sil** her şeyi kalıcı olarak siler —
öncesinde yedek almak istersen **Dışa Aktar**'ı kullan.

## Not

Görevler cihazın yerel saatiyle gece 00:00'da sıfırlanır. Sunucu saatin farklıysa üstteki **Günü Sıfırla**
butonuyla kendi resetine göre elle sıfırlayabilirsin.
