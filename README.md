# BookAtlas web sitesi ve hukuki metinler

Açılış sayfası (İngilizce ve Türkçe) ile uygulamanın bağlantı verdiği hukuki metinler.

## Güncelleme

Sayfalar `build.py` ile üretilir; HTML dosyalarını elle düzenleme.

```bash
python3 build.py
```

- Ad, adres, e-posta, mağaza ve Instagram bağlantıları: `build.py` içindeki `CONFIG`.
- Türkçe hukuki metinler: `legal_tr.py`. İngilizce metinler: `legal_en.py`.
- Açılış sayfası metinleri: `build.py` içindeki `LANDING`.
- Görünüm: `assets/site.css`. Renkler: yeşil `#014421`, lacivert `#1a1a2e` / `#16213e`, altın `#D4A853` (yalnız lacivert zeminde; açık zeminde metin altını `#7a5c14`).
- `build.py` ayrıca `404.html`, `sitemap.xml` ve `robots.txt` üretir. Canonical, hreflang ve Open Graph adresleri `SITE` sabitinden gelir.

## Arşiv

`tr/arsiv/` ve `archive/`: üyelerin daha önce onayladığı metinlerin değişmez kopyaları (rıza kaydının ispatı). `build.py` bu dosyalara dokunmaz; elle değiştirme ve silme. Rıza metni değişmeden önce eski sayfayı buraya ekle; dosya adında uygulamadaki rıza sürümü yer alır.

## Görseller

- `assets/mark-192.png`, `mark-512.png`, `apple-touch-icon.png`, `favicon-32.png`: uygulama ikonundan (iOS 1024 px) kırpılmış kare logo.
- `assets/og-en.png`, `og-tr.png`: paylaşım görseli (1200×630). Metin değişirse yeniden üretilmeli (headless Chrome ile HTML'den ekran görüntüsü).
- `assets/icon.png`, `assets/logo.png`: eski görseller; sayfalar artık kullanmıyor, dışarıdan bağlantı verilmiş olabileceği için duruyor.

`CONFIG` içinde değeri `None` olan alanlar sayfada sarı işaretli yer tutucu olarak görünür. Bunlar doldurulmadan ve hukuki metinler bir hukukçu tarafından onaylanmadan site yayımlanmamalıdır. Onaydan sonra `CONFIG["draft"]` değerini `False` yap.

## Adresler

Uygulama `privacy_policy.html` ve `terms_of_use.html` adreslerini açar; bu dosya adları değiştirilmemelidir. Türkçe cihazlar bu sayfalardan Türkçe metinlere (`tr/`) yönlendirilir. Eski `kvkk.html` adresi yeni aydınlatma metnine yönlenir.

Site çerez, analiz aracı veya dış kaynak (font, betik) kullanmaz. Yeni bir dış kaynak eklenmeden önce KVKK değerlendirmesi gerekir (misafir aydınlatma metni "çerez / analiz aracı yok" diyor).
