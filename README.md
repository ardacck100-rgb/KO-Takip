# ⚔️ KO Takip — Knight Online Karakter Gelişim & Günlük Görev Takibi

Knight Online oyuncuları için **tek dosyalık, mobil öncelikli** günlük görev / etkinlik / hedef takip uygulaması.
Tüm HTML, CSS ve JavaScript `index.html` içindedir; internet olmadan da (Tailwind CDN yüklenmese bile) çalışır.

## Özellikler

- **Canlı ilerleme çubuğu** — o günün görevlerinin yüzde kaçının bittiğini üstte gösterir, %100'de altın parıltısıyla vurgular.
- **4 sekmeli alt gezinme barı** (Bottom Nav): Günlük · PK & Etkinlik · Hedefler · Profil.
- **Hazır KO içeriği**
  - Günlük Görevler: 70 Quest, JR (Juraid Mountain), BDW, FT, Chaos, Draki (3/3 sayaç), Ronark Land Farm
  - Etkinlikler & PK: CZ Kill (0–100 sayaç, +10 adım), Monthly NP Kasma, Castle Siege / Lunar War, Bifrost, Bulut / Anur Kill
  - Hedefler: Level atla, skill kitapları, item hedefi + **aylık NP takibi** (mevcut/hedef NP, ay başında otomatik sıfırlanır)
- **Büyük dokunmatik checkbox'lar**, titreşimli (haptic) geri bildirim, `:active` basma efekti.
- **Günü Sıfırla** — tek dokunuşla günlük ve PK tiklerini temizler (hedefler ve NP korunur). Gün değiştiğinde otomatik de sıfırlanır.
- **Kendi görevini ekle / sil** — her sekmenin altındaki alandan ekle, çöp kutusu ikonuyla sil (onay penceresi ile).
- **Seri (streak) ve istatistikler** — üst üste tamamlanan gün sayısı, tam gün sayısı, son 7 günün mini grafiği.
- **Kalıcı kayıt** — her dokunuş anında `localStorage`'a yazılır; uygulama kapatılıp açılsa da veriler durur.
- Metin seçimi kapalı, çift dokunuşla yakınlaştırma engellenmiş, `safe-area` destekli (çentikli ekranlar) app-like arayüz.
- **Bilgisayar uyumlu** — 900px ve üzeri ekranlarda alt bar yerini sol yan menüye bırakır, içerik ortalanır,
  fare için hover efektleri ve özel kaydırma çubuğu devreye girer. Telefon, tablet ve masaüstünde aynı veriyle çalışır.

## Kullanım

`index.html` dosyasını tarayıcıda aç. Telefonda "Ana ekrana ekle" dendiğinde tam ekran uygulama gibi açılır (PWA manifest gömülüdür).

## APK'ya çevirme

Depoda paketleyici araçlar için ayrıca `manifest.webmanifest`, `icon-192.png` ve `icon.svg` bulunur.
Site barındırıldığında uygulama otomatik olarak dosya tabanlı manifest'e geçer.

1. **PWABuilder (en kolay)** — dosyaları herhangi bir statik hosting'e (GitHub Pages, Netlify, Vercel) yükle →
   [pwabuilder.com](https://www.pwabuilder.com) adresine adresi gir → *Android > Generate Package* → çıkan `.apk` / `.aab` dosyasını indir.
2. **Bubblewrap (TWA)** — `npm i -g @bubblewrap/cli` → `bubblewrap init --manifest https://siteadresin/manifest.webmanifest` → `bubblewrap build`.
3. **WebView tabanlı** (Median, WebIntoApp, Android Studio WebView) — `index.html` dosyasını `assets/` klasörüne koyup
   `webView.loadUrl("file:///android_asset/index.html")` ile yükle. `index.html` tek başına çalıştığı için ek dosya gerekmez;
   WebView'da `domStorageEnabled = true` yapmayı unutma (localStorage için).

## Veri

Veriler yalnızca cihazda, `localStorage` içinde `ko_takip_v1` anahtarıyla saklanır. Sunucuya hiçbir şey gönderilmez.
"Tüm Verileri Sil" (Profil sekmesi) her şeyi sıfırlar.
